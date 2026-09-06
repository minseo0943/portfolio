# ADR-0005 Store recipe content in its source language (source-in-base + translation overlay)

- Status: Accepted
- Date: 2026-06-03
- Owners: minseo0943

> **시점 안내** — 이 문서에서 `현재`와 `Follow-up`은 2026-06-03 결정 당시를 뜻합니다. 이후 구현 상태는 포트폴리오 본문을 기준으로 합니다.

## Context

일본어 출시를 위해 레시피 본문(제목/설명/팁/스텝/재료/조리도구)을 다국어로 제공해야 한다.
저장 모델을 어떻게 잡느냐가 표시·검색·확장 전부의 토대가 되므로 먼저 고정한다.

현실 제약:
- 라이브 서비스, MySQL 8, Flyway-only 스키마 변경, hot-table rewrite/긴 락 회피 (`db-safety.md`)
- 기존 **약 3만 건 전부 ko**가 `recipes.title/description/cooking_tips`, `recipe_steps.instruction` 등 **본문 컬럼에 이미 저장**되어 있음
- 원본 출신의 ~99%가 ko (AI 생성·유튜브 추출 파이프라인이 현재 ko를 생산). **ja 수작성은 소수 신규 경로**
- strict locale independence (fallback 없음): 요청 locale L의 표시 텍스트를 항상 해석할 수 있어야 함
- 미래 en은 **스키마 변경 0, `locale='en'` row INSERT만**으로 추가하는 것이 목표
- 2인 백엔드 팀

## Decision Drivers

- 3만 라이브 행 rewrite/락 비용
- **원본(source of truth) 충실도** — 어느 언어가 원본이든 native 품질 보존
- 다국어 표시/검색의 일관성과 복잡도
- en 확장 비용 (목표: row INSERT만)
- 운영 단순성 (2인 팀)

## Considered Options

| Option | Pros | Cons | Why not chosen |
|---|---|---|---|
| **A. 원본을 base에 저장 (source_locale) + 비-source는 translation overlay** | 3만 행 rewrite 0 → 순수 additive expand(최저 락/리스크), 원본은 항상 base에 존재해 쓰기 단순, 원본 언어 native 품질 보존, 롤백=신규 테이블 DROP | 비대칭 해석(`source면 base, 아니면 translation`), 검색 코퍼스=UNION, `SELECT title FROM recipes`가 언어 혼재 | **chosen** |
| B. 항상 ko canonical 강제 (ja 작성분도 ko로 번역해 base에) | base 컬럼이 항상 ko라 분석 단순 | **원본(고품질 ja 수작성)을 기계번역 ko로 격하 → source of truth 훼손** (왕복 번역으로 ja 품질 추가 하락), ko 영구 특권, 결국 비-ko 읽기엔 조건 분기 여전 | 원본 충실도 손상이 치명적 |
| C. base는 언어중립 skeleton, 원본 포함 **모든** 텍스트를 translation 테이블로 | 완전 대칭(`WHERE locale=L` 하나, UNION 없음), 가장 깨끗한 모델, en은 순수 peer | **3만 라이브 행 destructive 마이그레이션**(본문 텍스트를 base→translation 이동 후 컬럼 제거, backfill+contract, hot table 락), 모든 reader 동시 변경, ko가 99%인데 이득은 조건 분기 제거뿐 | 마이그레이션 위험·블라스트 반경 대비 이득 과소 |
| D. A 저장 + 대칭 read/search 투영 (단일 resolver + 선택적 `recipe_search_index`) | 마이그레이션 안전(A) + 필요한 곳(검색)만 대칭(C유사), 조건 분기를 한 곳에 격리 | 투영 동기화 훅 필요, VIEW-over-UNION은 FULLTEXT/인덱스 push-down 제약 | **A의 보완으로 함께 채택** |

## Decision

**Option A를 채택하고, Option D의 규율로 보완한다.**

- `recipes.source_locale VARCHAR(10) NULL` 추가. **NULL은 앱에서 `ko`로 해석**(기존 3만 행 rewrite 없음). 본문 테이블은 *원본 언어 그대로* 저장한다 — ja 수작성이면 ja가 `recipes`에 직접 들어간다.
- 비-source 언어는 `recipe_translations` 등 overlay 테이블에 `UNIQUE(parent_id, locale)`로 저장한다.
- **"locale L의 표시 텍스트 = source_locale=L이면 base, 아니면 translation(L); 둘 다 없으면 strict 404/omit"** 라는 해석 규칙을 **단일 resolver 한 곳**에 두고, **표시·검색·staleness 해시가 전부 그 resolver를 경유**한다. (이 규율이 깨지면 혼재 base가 버그 양산소가 된다 — make-or-break)
- 검색 코퍼스는 resolver와 동일하게 **(base WHERE source_locale=L) ∪ (translations WHERE locale=L)**. UNION 두 FULLTEXT의 랭킹 척도 불일치가 문제되면 `recipe_search_index(recipe_id, locale, text)` 단일 투영으로 통일한다(검색 단계에서 측정 후 결정).

근거: C의 대칭성은 미학적으로 우월하나 3만 hot-table rewrite를 요구하는데, 원본의 99%가 ko라 비용 대비 이득이 작다. B는 가장 충실한 원본을 기계번역으로 격하시켜 데이터 무결성을 해친다. A는 기존 데이터 무손상 additive expand로 끝나고 롤백도 단순하며, 원본 native 품질을 보존한다.

## Consequences

### 얻는 것
- 무중단 additive 배포(`ADD COLUMN ... NULL` + 신규 테이블) — 3만 행 무손상, 롤백=DROP
- 어느 언어가 원본이든 native 품질 보존 (ja 수작성은 ja 원문 그대로 노출)
- en 확장이 스키마 변경 0, `locale='en'` row INSERT만
- 표시·검색·확장이 단일 resolver/공식 위에 정렬

### 잃는 것 / 부담
- **비대칭 해석 비용**: 표시·검색·staleness가 모두 `source면 base, 아니면 translation` 조건을 거친다
- 검색 코퍼스가 UNION이라 base-source 반쪽을 빠뜨리면 ja-원본 레시피가 누락된다
- `SELECT title FROM recipes`가 행마다 언어가 다를 수 있어 분석/익스포트 시 주의

### 규율 (이 ADR이 성립하기 위한 조건)
- locale 표시 텍스트 해석은 **단일 resolver만** 경유한다. 조건 분기를 코드 곳곳에 복제하지 않는다.
- strict 게이트는 visibility/ownership 술어를 **locale보다 먼저** AND한다 (translation 존재가 비공개를 노출하지 않게).
- 검색·staleness가 같은 resolver 규칙을 재사용하는지 테스트로 고정한다.

## Validation / Evidence

- POC (`docs/dev/poc/i18n-translation/`): DeepSeek V3.2 × 16 샘플 × 2 locale, 구조 무결성 64/64, 한글 누출 0, 평균 latency 2.58s, 백필 ~$26 실측
- `db-safety.md`: hot-table rewrite/락 회피 → additive expand 우선. Option C가 위반, Option A가 부합
- ADR-0002 선례: `ADD COLUMN ... DEFAULT/NULL`은 MySQL 8 INSTANT DDL(metadata-only) — 3만 행에 즉시 적용
- 설계 상세: `docs/dev/i18n-translation-plan.md` (§2 테이블, §5 읽기 경로, §0.5 검증 보정)

## Follow-up

- **단일 resolver 위치 확정**: locale 표시 텍스트 resolver를 어디에 둘지(예: 매퍼/서비스 경계) 설계하고, 라이브 상세 경로(`DevRecipeDetailService`, `/api/dev`)가 이를 경유하도록 한다 — 현재 dev는 `contentLocale/sourceLocale=ko` 하드코딩
- **visibility 게이트 합성**: in-flight visibility 이관(`is_private`→lifecycle/visibility/listing, ADR-0002 인덱스에 반영됨)과 정합. i18n 읽기 게이트가 현재 canonical visibility 술어를 AND하는지 담당 개발자와 정렬
- **검색 투영 방식 결정**: UNION 2-FULLTEXT vs `recipe_search_index` — 검색 단계(4)에서 ngram 랭킹 측정 후 선택
- **Testcontainers(MySQL) 도입**: `INSERT IGNORE`/`ON DUPLICATE KEY`/`FOR UPDATE SKIP LOCKED`/native 게이트는 H2로 검증 불가
- **en 활성**: 데이터 row 0 유지, EN 출시 시 `locale='en'` 백필 + english_name 공짜 백필
- ~~`docs/dev/i18n-translation-plan.md` §5-5·§11-4의 search/fineDining deferral 문구를 범위 확대 결정에 맞춰 갱신~~ — ✅ 완료(2026-06-04): 플랜 §0.5-A0 보정 블록으로 SWR·fineDining·검색·읽기경로·마이그레이션 개수 5축 정정 + 인라인 패치(§2-0/§5-0/§5-2/§11-4)

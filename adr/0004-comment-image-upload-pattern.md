# ADR-0004 댓글 이미지 첨부: article 패턴(separate) 채택 + JSON 컬럼 + AFTER_COMMIT 이벤트

- Status: Accepted (2026-05-08) → Amended (2026-05-09)
- Owners: minseo0943

> **시점 안내** — 이 문서의 `현재`, `후속`, `TBD`는 2026-05 작성 시점을 뜻합니다. 이후 구현 상태는 최신 코드와 포트폴리오 본문을 기준으로 합니다.

## Amendment 2026-05-09

본 ADR은 V1=1장 + single presigned endpoint 가정으로 작성됨. 머지 직전 두 항목 변경:

1. **이미지 개수 V1=1 → 최대 4장**: `@Size(max=1)`이 백엔드 N-ready 구조와 일관성을 깨고 사용자 직관과도 맞지 않아 `RecipeComment.MAX_IMAGES = 4` 상수로 풀음. 단일 상수 변경만으로 max 정책 변경 가능한 구조.
2. **presigned 발급 endpoint single → batch**: `POST /image-upload-url` (단일) → `POST /image-upload-urls` (배열). 1장이든 N장이든 같은 contract. recipe 패턴(`files: [...]` 배열)과 일관. frontend는 `Promise.all` 분기 없이 단일 헬퍼로 처리.

핵심 결정(separate 패턴 / JSON 컬럼 / AFTER_COMMIT 이벤트 / userHashId segment / Lambda webp 변환)은 그대로 유지. amendments는 위 두 항목만.

---

## Context

레시피 댓글에 이미지 첨부 기능을 추가하면서, 이 codebase에 이미 공존하던 3가지 이미지 업로드 패턴 중 어느 것을 따를지가 결정 포인트였다.

기존 패턴 현황:
- **Recipe (combined)**: `POST /recipes` 한 번에 레시피 row 생성 + 슬롯별 presigned URL 발급. 이후 별도 finalize. `RecipeWithImageUploadRequest`에 recipe + files + aiRequest 3개 관심사 묶임.
- **Article (separate)**: DRAFT 생성 → 별도 `POST /image-upload-url` (이미지마다) → 별도 finalize.
- **Profile (no-finalize)**: 별도 presigned 발급 → 다음 PATCH에 imageKey 동봉. finalize 없음.

추가로 결정해야 했던 항목:
- 이미지 다중성: V1 1장이지만 미래 N장 가능성을 어떻게 열어둘 것인가?
- 저장 구조: 자식 테이블 vs JSON 컬럼 vs 단일 컬럼
- S3 cleanup 시점: 트랜잭션 안 vs 커밋 후
- 댓글 수정(`PATCH`) endpoint 신규 추가

## Decision Drivers

- **댓글 도메인 특성**:
  - 댓글 row는 등록 시점에 생성됨 → 이미지 업로드 시점엔 commentId 없음 (resource-unknown)
  - 댓글은 등록 즉시 다른 유저에게 노출됨 → broken image 위험 차단 필수
  - 댓글 이미지는 슬롯 개념 없음 (메인/스텝1/스텝2 같은 구조 X)
  - 댓글 이미지에 per-image 메타데이터(상태/신고/alt text) 없음
  - 댓글 이미지를 SQL로 검색할 일 없음 (`WHERE image_key = X` 같은 쿼리 0건)

- **위조 공격 가능성** (article과의 결정적 차이):
  - article은 admin 전용이라 신뢰 가정 가능
  - 댓글은 일반 유저 노출 → 다른 유저 imageKey를 첨부할 수 있는 위협 존재 → prefix 매칭 강제 필요

- **트랜잭션 룰** (`code-style.md`): 외부 API 호출을 긴 트랜잭션 안에 넣지 않는다.

- **YAGNI**: 미래에 등장하지 않을 가능성도 있는 요구사항(N장, per-image 메타)을 위해 V1 비용을 키우지 않는다.

## Considered Options

### 1. 업로드 흐름 패턴

| Option | 적합성 | Why not chosen |
|---|---|---|
| Recipe combined (POST /comments에 files 묶음) | ❌ | 댓글이 1장이라 슬롯 발급 이점 없음. PENDING 상태 컬럼 추가 필요 → status lifecycle 복잡도 + 영구 PENDING 고아 row 위험 |
| **Article separate** | ✅ chosen | 슬롯 없는 댓글에 자연 fit. status 컬럼 불필요. 댓글 등록 시 한 번에 finalize 검증 가능 |
| Profile no-finalize | ❌ | 댓글이 즉시 공개되므로 Lambda race 시 broken image가 다른 유저 화면에 노출됨. profile은 본인만 봐서 위험 작지만 댓글은 다름 |

**선택**: Article separate. 단, finalize endpoint를 따로 두지 않고 **댓글 생성/수정 service가 직접 S3 HEAD 검증**한다 — 댓글은 imageKey가 곧 결과물이라 분리할 의미 없음.

### 2. 저장 구조 (V1 1장, 미래 N장 대응)

| Option | Pros | Cons | Why not chosen |
|---|---|---|---|
| 단일 컬럼 (`image_key VARCHAR`) | 가장 단순 | 1→N 전환 비용(expand-contract 4단계) | 미래 N장 가능성 있음 + JSON 컬럼이 같은 비용으로 N ready |
| 자식 테이블 (`recipe_comment_images`) | 정통 관계형 | 새 테이블 + FK + batch fetch + OneToMany 페이징 함정 + cascade 설계 | 정당화 조건(SQL 검색 / per-image 메타) 셋 다 해당 안 됨 |
| **JSON 컬럼 (`image_keys JSON`)** | 1→N 전환이 validation 한 줄 / 새 테이블 0 / N+1 함정 0 | DB 차원 무결성 약화, H2 호환 검증 필요 | **chosen** |

**선택**: JSON 컬럼. `StringListConverter`(기존 `FineDiningDetails`에서 검증된 코드) 재사용. V1은 DTO `@Size(max=1)`로 1장 제한, 미래 풀 때 어노테이션 한 줄만 풀면 됨. **모든 레이어가 N장 ready, 단 한 곳(DTO validation)만 1장 잠금**.

### 3. S3 cleanup 시점 (수정/삭제 시)

| Option | Pros | Cons | Why not chosen |
|---|---|---|---|
| 트랜잭션 안 직접 호출 | 단순 | 트랜잭션 롤백 시 S3 객체만 삭제되어 DB row와 불일치 발생 (dangling reference) | 안전성 저해 |
| 트랜잭션 후 직접 호출 (커밋 후 코드 라인) | OK | 트랜잭션 경계 명시적 관리 필요 | 클래스 레벨 `@Transactional`과 충돌 |
| **`@TransactionalEventListener(AFTER_COMMIT)`** | Spring 표준 / 커밋 후 보장 / 클래스 어노테이션 변경 0 | record 1개 + listener 1개 추가 | **chosen** |

**선택**: AFTER_COMMIT 이벤트. `CommentImagesDeletedEvent` (record) 발행 → `CommentImageCleanupListener`가 받아 `s3Util.deleteFiles` 호출. listener 내부 try-catch로 S3 실패 흡수, re-throw 안 함 (트랜잭션 이미 커밋된 상태). V1은 `@Async` 미사용 (단발 짧은 호출이라 동기로 충분).

### 4. CommentService 트랜잭션 정책

기존 클래스 레벨 `@Transactional` 유지 vs 메서드 레벨 분해 + `TransactionTemplate` 도입.

S3 HEAD(~100ms 단발)는 `code-style.md` "긴 트랜잭션" 룰의 진짜 타깃(AI 호출 / 결제 / yt-dlp 같은 수 초 호출)이 아니므로 트랜잭션 안 호출 허용. 클래스 레벨 어노테이션을 건드리면 read/write 메서드 다수의 트랜잭션 의미 변경 → 회귀 위험. **변경 최소화 방향으로 클래스 어노테이션 그대로 유지**.

S3 객체 삭제(`deleteFiles`)만 AFTER_COMMIT으로 분리.

## Consequences

### 좋은 점

- 신규 도메인은 article 패턴(separate)을 표준으로 명문화 → 향후 유사 도메인 추가 시 베끼는 기준 명확
- JSON 컬럼으로 1→N 전환 비용 거의 0
- AFTER_COMMIT 이벤트로 dangling reference 차단
- 기존 CommentService 트랜잭션 의미 유지 → 회귀 위험 최소
- Lambda 분기를 명시 추가(`original/images/comments/` → 500 webp 단일)해 fallback에 의존 안 함

### 받아들이는 비용

- recipe(combined) 패턴과 일관성 깨짐. 다만 **recipe combined가 모범이 아니며**(god DTO + status lifecycle + 다중 흐름 entanglement) 이 ADR이 "신규 도메인은 따라가지 말 것"을 명시.
- JSON 컬럼은 DB 차원 schema 검증이 약함 — 잘못된 JSON 값 박히면 read 시 IllegalStateException. 운영에서 직접 SQL UPDATE를 막으면 충분.
- presigned 발급 + S3 PUT + 댓글 등록 = API 호출 3회 (article과 동일). 프론트 헬퍼로 추상화하면 사용 측 부담 1줄.
- AFTER_COMMIT 이벤트 발행 메서드는 반드시 `@Transactional` 컨텍스트에서 호출되어야 함 — listener 자체가 호출되지 않는 silent 함정 가능성. CommentService 클래스 레벨 어노테이션이 이를 보장.

### 추가 영향

- recipe 통합 패턴 자체는 **본 ADR에서 리팩토링하지 않음**. 동작하고 있고, 비용 대비 가치 작음. 큰 변경(AI 흐름 개편 등) 동반 시 함께 정리 검토.
- AttributeConverter 매핑 컬렉션은 in-place mutation을 dirty로 감지 못 함 → entity에 도우미 메서드(`updateImageKeys`)로 mutation 경로 차단. 향후 댓글 수정 endpoint가 늘어나면 코드 리뷰 항목으로 유지.

## Rejected Future Considerations

- N장 풀기: 운영 데이터 / UX 피드백 보고 결정. validation 한 줄 풀면 백엔드 작업 0.
- Lightbox / detail variant: Lambda에 1024 변형 추가 + 응답 `detailUrls` 필드. 운영에서 댓글 이미지 클릭 수가 의미 있게 잡히면 도입.
- Per-image 메타데이터 (신고/alt/dimensions): JSON 컬럼 → 자식 테이블 expand-contract 마이그레이션. 진짜 요구가 보일 때.
- Rate limiting: 댓글 작성/수정에 도입 (`security.md` 명시 대상). 어뷰징 신호 보면 후속 PR.

## References

- 구현 상태: 적용 완료(비공개 서비스 저장소)
- 계획 문서: `plan-comment-images.md`
- 프론트 핸드오프: `docs/handoff/frontend-comment-images-2026-05-08.md`
- 관련 룰: `.claude/rules/architecture.md`, `.claude/rules/api-design-openapi.md`, `.claude/rules/db-safety.md`, `.claude/rules/code-style.md`
- Lambda 함수: `recipe-image-resizer` (S3 trigger on `original/` prefix, 도메인별 분기)

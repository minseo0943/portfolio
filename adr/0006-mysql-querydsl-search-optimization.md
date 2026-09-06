# ADR-0006: OpenSearch 제거 후 MySQL(QueryDSL) 검색 성능 개선

- **Status**: Accepted — **의사결정 검증 완료** (2026-06-05, 100k c8 MySQL-only: MY-TUNED 456ms < 500ms 합격). 후속 구현에서는 ngram FULLTEXT를 적용하고 별도 `title` B-tree는 제외했다(Implementation Note).
- **Date**: 2026-06-04
- **Owners**: backend
- **Supersedes**: 과거 "검색은 OpenSearch에 위임" 정책 (FULLTEXT 미생성 결정)

---

## Context

- OpenSearch는 **AWS 비용 부담(프리티어 종료)으로 제거**했고, 현재 검색은 **MySQL + QueryDSL 단일 스택**으로 동작한다. 본 ADR은 "OpenSearch를 제거할지"가 아니라 **"이미 querydsl로 넘어온 검색을 어떻게 OS 없이 빠르게 만드는가"** 를 다룬다.
- 그러나 현 querydsl 검색이 느리다:
  - 텍스트 검색(`q`) 시 `title` / `youtube_info.channelName` / `recipe.youtubeChannelName` **3컬럼을 `LIKE '%kw%'` OR로 풀스캔** — 인덱스를 안 탄다(과거 "OpenSearch 위임" 정책으로 FULLTEXT 미생성).
  - **count query가 content와 동일한 무거운 where + leftJoin 2개(yi, cc)를 통째로 반복**.
  - leftJoin 3개: `user`(작성자 표시용), `youtube_info`(검색조건+표시), `creator_country`(검색조건).
- **운영 로그(2026-06-04)**: `/api/dev/recipes/search` 텍스트 검색 p95 **2~4초**(동시 부하 시). 필터-only(q 없음) 검색은 13~22ms로 빠름 → **텍스트 검색이 병목**.

### 제약 (숨기지 않음)
- DB `db.t3.micro` (1GB RAM, **buffer pool ~768MB**) — 인덱스를 추가하면 다른 인덱스가 메모리에서 evict되는 **trade-off**. 사양 증설 불가(비용).
- 동시성 **c=8+ 에서 saturation**.
- 검색 품질: **nori 형태소·동의어·fuzzy는 MySQL 구조적 한계로 감수**(벤치 범위 제외 확정).

---

## Decision Drivers

- 판정 기준 = **동시성 8 p95 (worst-case)**, 단일 요청 아님
- 검색 1초까지 "견딜 만함" UX 임계 허용
- 추가 인프라 비용 0 (Redis는 기존 ElastiCache 재활용)

---

## Considered Options

| Option | Pros | Cons | 판정 |
|---|---|---|---|
| 현 LIKE 풀스캔 유지 | 변경 0 | 텍스트 검색 c8 2092ms | **불가** |
| ngram FULLTEXT | 단일 282ms (OS급) | c8 환경과 인덱스 구성에 민감 | **채택(핵심)** |
| 별도 title B-tree | 일부 실험에서 단일 검색 개선 | 재료·영양 인덱스 evict 위험 | **최종 제외** |
| + Slice | count 제거 | 응답 계약 확인 필요 | **채택·후속 완료** |
| + user join 지연 | 표시 join을 최종 결과로 제한 | 조회 경로 복잡도 증가 | **보류** |
| + 2단계 검색(id-first) | join을 10건만 | yi/cc는 1단계 남음(부분) | **측정 후 결정** |
| + Redis 캐시 | 인기검색어 재사용 | hit rate가 트래픽 분포 의존 | **측정 후 불필요(C)** |
| OpenSearch 재도입 | 품질·속도 우수 | 비용(제거 동기와 모순) | **기각** |

---

## Decision

현 querydsl 검색을 아래 순서로 개선한다.

1. **(확정) ngram FULLTEXT 인덱스** — `LIKE %%` 풀스캔을 `MATCH ... AGAINST` 경로로 전환한다. 별도 `title` B-tree는 후속 검증에서 재료·영양 검색의 buffer-pool evict 위험이 확인돼 제외했다.
2. **(확정) Page → Slice 전환** — 무한스크롤이라 총개수 불요. 무거운 쿼리 2번(content+count)→1번. **위험 ≈ 0, 측정 없이 적용 가능**.
3. **(보류) user join 지연** — 작성자 표시용 join을 최종 결과에만 적용하는 안이다. 현재 조회 경로의 복잡도와 추가 효과를 다시 측정한 뒤 결정한다.
4. **(불필요 — 측정으로 격하) Redis 검색 결과 캐시** — 캐시 없이 c8 456ms 합격이라 도입 명분이 없다. "같은 검색어 8회 반복"은 인기 검색어가 아니라 **프론트가 디바운스 없이 중복 호출**한 것 → 프론트 디바운스 트랙에서 해결. 실제 검색어는 롱테일 분포라 hit rate가 낮아 buffer pool만 점유. 트래픽 집중이 관측되면 재검토. (Validation C)
5. **(조건부) 2단계 검색** — 1단계 `id`+정렬(join 없이) → 2단계 그 10개만 상세 fetch. **`ORDER BY FIELD(id,...)`로 정렬 보존**. yi/cc는 검색조건이라 1단계에 남으므로 **부분 효과** → 측정으로 채택 결정.

---

## Consequences

**얻는 것**
- OS 월 비용 0, 검색 인프라 단순화(MySQL 단일), Redis 재활용
- 텍스트 검색 단일 latency OS급(282ms)

**잃는 것 / 리스크**
- 검색 품질 저하(형태소/동의어/오타) 감수
- 동시성 c=8+ saturation — DB 메모리 제약이 근본
- 인덱스 evict trade-off: 실험에서 별도 `title` B-tree가 재료·영양 인덱스를 압박해 재료 검색 I3가 282→1478ms로 악화됐다. 최종 구현에서 B-tree를 제외한 이유다.

**운영 영향**
- 검색 모니터링 필수(동시성 p95)
- **데이터 규모 추적**: 10만 c8까지 **캐시 없이** 합격(456ms, Validation B). 그 이상 규모는 재측정 후 판단

---

## Validation / Evidence

### A. 초기 측정 (2026-05-18, WithOS 러너) — c8 값은 노이즈로 판명
| engine | c1 Q2 | c8 Q2 |
|---|---:|---:|
| MY-CURRENT (LIKE) | — | 2092ms |
| MY-TUNED (ngram+B-tree+2단계) | 216ms | 1540ms |
| OS (OpenSearch) | — | 18ms |

⚠️ **c8 1540ms는 측정 노이즈.** WithOS 러너가 **OpenSearch nori 컨테이너(1GB)를 같은 호스트에 동시 기동**해 MySQL과 자원 경쟁한 값이다. OS를 제거한 운영에는 그 경쟁이 없다.

### B. 재측정 (2026-06-05, MySQL-only c8 — 운영 재현, **본 결정의 근거**)
OS 컨테이너 없이 동일 buffer_pool(768M)·ngram·동시8로 BenchmarkRunner에 동시성 측정을 이식해 재측정:

| engine (100k, c8) | Q1 | **Q2** | Q4 | 판정 |
|---|---:|---:|---:|---|
| MY-CURRENT (LIKE) | 1867ms | 1902ms | 257ms | 미달 |
| **MY-TUNED** (ngram+2단계, count 有) | 390ms | **456ms** | 312ms | **합격** ✅ |
| **MY-TUNED-SLICE** (count 제거) | 459ms | **408ms** | 258ms | **합격** ✅ |

- **MY-TUNED가 100k c8에서 이미 456ms < 500ms 합격** → **ngram + 2단계(id-first, 기존 구현)만으로 10만 규모도 OS 없이 안전.** 1540ms 미달은 OS 경쟁 노이즈였다.
- **count 제거(Slice) 효과는 marginal(-10%, 456→408)**: `searchByMyTuned`가 이미 2단계라 count가 전체의 작은 비중. (2단계가 없었다면 절반이 줄었을 것.)
- p99는 variance 있음(Q4 최대 967ms) — 부하 spike 모니터링 권장.

**합격선**: critical Q1~Q4 전부 c8 p95 < 500ms → **재측정에서 MY-TUNED·SLICE 모두 충족, "OS 없이 10만까지 안전" 입증.**

### C. 결정 변경 (2026-06-05) — "필수 캐시" → 불필요 격하
초안에서 `(필수)`였던 Redis 검색 캐시는 본 재측정으로 **불필요로 격하**한다. 근거:
1. **캐시 없이 c8 456ms 합격** — 도입 명분 소멸.
2. **"같은 검색어 8회 반복"은 인기 검색어가 아니다** — 프론트가 디바운스 없이 같은 요청을 중복 호출한 것 → 캐시가 아니라 **프론트 디바운스**로 해결할 문제.
3. **검색어 롱테일 분포** — 인기 검색어 집중(Zipf)이 없으면 hit rate가 낮아 buffer pool(768M)만 점유.

→ 캐시 대신 프론트 디바운스로 대응. 트래픽이 늘고 특정 검색어 집중이 관측되면 재검토.

### D. Implementation Note (후속 적용 상태)

- ngram FULLTEXT 경로를 Flyway 마이그레이션과 Hibernate 함수로 적용했다. 이후 레거시 YouTube 컬럼을 분리하면서 현재는 `recipes.title`과 `recipe_youtube_info.channel_name`의 FULLTEXT 인덱스를 사용한다.
- 별도 `title` B-tree는 추가하지 않았다. 후속 검증에서 복합 FULLTEXT만으로 충분한 성능을 확인했고, B-tree의 buffer-pool evict 위험을 피했다.
- 검색 목록은 후속 리팩터링에서 Slice 경로로 단일화했다.
- 따라서 위 456ms는 **OpenSearch 제거 가능성을 판단한 당시 벤치 결과**이며, 현재 운영 응답시간이라고 확대 해석하지 않는다.

---

## Follow-up / 현재 상태

1. **완료 — ngram FULLTEXT 적용**: `V20260606_001`, `V20260702_001` 계열 마이그레이션과 FULLTEXT 함수 적용.
2. **완료 — Page → Slice 전환**: 검색 목록 경로 단일화.
3. **보류 — user join 지연**: 현 조회 경로의 효과를 재측정한 뒤 판단.
4. **프론트 트랙 — 검색 디바운스**: 같은 검색어 반복 호출과 폴링 증폭 억제.
5. **도입 안 함 — Redis 검색 캐시**: Validation C 근거.
6. **선택 과제 — 동의어 테이블·영양 복합 인덱스**: 운영 검색 품질과 EXPLAIN을 보고 판단.

---

## Open Questions (미결정 — 측정/검토 필요)

1. ~~Slice + user지연 후 c8 Q2 < 500ms?~~ → **RESOLVED**: MY-TUNED 456ms 합격(Validation B). 캐시는 불필요로 격하(Validation C).
2. ~~2단계 검색 실익~~ → **RESOLVED**: `searchByMyTuned`가 이미 2단계, 100k c8 합격에 기여.
3. **동의어** 도입 여부 (감수 vs 동의어 테이블 별도 작업) — 현재 **안 함**으로 기운다
4. **프론트 증폭** — 같은 검색어 8회 반복 + 7초 폴링 + retry (프론트 트랙)
5. **영양 필터 복합 인덱스** — 다중 범위라 인덱스 효과 제한, EXPLAIN 검토

---

## Related

- 벤치마크 설계서: `Haemeok-backend-main 2/docs/dev/search-benchmark-plan.md`
- 벤치 최종 리포트: `bench-reports/2026-05-18-final-after-btree-fix.md`
- 추출 용량 측정: `docs/performance/youtube-extraction-capacity.md` (동일 패턴 — DB/JVM 메모리가 근본 제약)
- Rule: `jpa-patterns.md`(Slice 우선), `metrics.md`(p95 기준)

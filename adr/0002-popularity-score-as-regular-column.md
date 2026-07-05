# ADR-0002 Use a regular `popularity_score` column with atomic UPDATE

- Status: Accepted
- Date: 2026-04-14
- Owners: minseo0943

## Context

기능 ②에서 레시피 검색 기본 정렬을 **인기순**(누적 `like_count + favorite_count`)으로 변경한다. "인기"는 두 카운트의 합으로 정의되고, 이는 실시간에 가깝게 반영되어야 한다.

현실 제약:
- MySQL 8, recipes 약 2만 row
- 기존 `RecipeRepository`는 `incrementLikeCount` / `decrementLikeCount` / `increment/decrementFavoriteCount`를 `@Modifying` 원자 UPDATE로 수행한다 (dirty-checking 아님)
- 검색 정렬은 `ORDER BY ... DESC`에 걸릴 복합 인덱스 필요
- 하나의 정렬 키가 아니라 "두 컬럼의 합"으로 정렬하면 인덱스 활용이 어려움

## Decision Drivers

- 정렬 인덱스 활용도
- like/favorite 카운트와의 **drift 가능성**
- 유지보수 단순성
- 2만 row 규모에서의 DDL/쓰기 비용
- 기존 atomic UPDATE 구조와의 자연스러운 확장

## Considered Options

| Option | Pros | Cons | Why not chosen |
|---|---|---|---|
| **A. Regular BIGINT 컬럼 + atomic UPDATE 확장** | 인덱스 명시적, 기존 원자 UPDATE에 `popularity_score = popularity_score ± 1` 한 줄 추가, drift 원천 차단 | backfill 한 번 필요, 모든 쓰기 경로에서 규율 준수 필요 | **chosen** |
| B. STORED generated column (`AS (like_count + favorite_count) STORED`) | DB가 자동 계산, 개발자 규율 불필요 | MySQL 8에서 generated column 추가 시 **테이블 리빌드 가능성** (2만 row면 경계값이지만 예측 어려움), 이후 정의 변경이 더 비쌈 | 예측 불가 DDL 비용 대비 이득 적음 |
| C. VIRTUAL generated column | 테이블 리빌드 없음 | 인덱스 가능하지만 설정 까다롭고 ORDER BY 최적화 불확실 | 이득/복잡도 비율 낮음 |
| D. `ORDER BY like_count + favorite_count DESC` (컬럼 없이) | DDL 0, 구현 최소 | 인덱스 미활용, 전체 스캔 정렬 → 데이터 증가 시 선형 악화 | 확장성 없음 |
| E. Redis sorted set으로 인기 캐시 | 읽기 빠름 | DB-Redis 동기화/만료 설계 필요, 2인 팀 운영 부담 | 현 규모에서 과한 설계 |

## Decision

**Option A를 채택한다.**

- `recipes.popularity_score BIGINT NOT NULL DEFAULT 0` 컬럼 추가
- 복합 인덱스 `(lifecycle_status, visibility, listing_status, popularity_score DESC)` 생성
- 기존 `@Modifying` 원자 UPDATE 4개(like/favorite × inc/dec)를 **같은 SQL 안에서 `popularity_score`도 함께 증감**하도록 확장
- 최초 도입 시 `UPDATE recipes SET popularity_score = COALESCE(like_count, 0) + COALESCE(favorite_count, 0)` 단일 백필

## Consequences

### 얻는 것
- 인덱스가 정렬 쿼리를 효율적으로 지원
- 기존 원자 UPDATE 패턴 확장만으로 drift 원천 차단 (두 컬럼을 **같은 트랜잭션/같은 SQL**에서 갱신)
- DDL이 단순 `ADD COLUMN ... DEFAULT 0` → MySQL 8 INSTANT DDL로 즉시 완료, 테이블 리빌드 없음
- 인기 수식 변경(가중치 도입, 가점 등)이 필요해지면 UPDATE 쿼리만 수정하면 됨

### 잃는 것
- **개발자 규율 의존**: 향후 누군가 like_count나 favorite_count를 다른 경로로 수정하면서 popularity_score를 빼먹으면 drift 발생. → 테스트(`incrementLikeCount_alsoIncrementsPopularityScore` 등)로 구조적으로 고정.
- 수식을 바꾸면 전체 backfill SQL이 또 한 번 필요.

### Drift 방지 수단 (구현 규율)
- 카운트 증감은 `RecipeRepository`의 원자 UPDATE 메서드만을 경유해야 한다.
- 엔티티의 `increaseLikeCount()` 같은 dirty-checking 기반 경로를 **우회로로 쓰지 않는다.**
- 리포지토리 테스트에서 두 컬럼이 같이 움직이는지 검증.

## Validation / Evidence

- 기존 코드 확인: `RecipeRepository.incrementLikeCount`, `decrementLikeCount` 등이 이미 `@Modifying` 원자 UPDATE (dirty-checking 아님) — popularity_score 추가가 한 줄 확장으로 끝남
- MySQL 8 INSTANT DDL 공식 문서: `ADD COLUMN ... DEFAULT <literal>`은 metadata-only 변경, 테이블 리빌드 없음
- 20,000 row × 단일 UPDATE = 수 초 이내 완료 (단일 트랜잭션 락 시간 무시 가능)

## Follow-up

- `popularity_score` 갱신이 누락될 수 있는 추가 쓰기 경로(예: 어드민 데이터 보정 스크립트, 배치 작업)가 생기면 해당 경로에도 규율을 적용한다.
- 장기적으로 인기 점수에 **시간 가중치**(최근 활동일수록 높은 점수)를 도입한다면, 배치로 주기적 재계산하는 구조로 재설계 필요 — 그 시점에 ADR 재검토.
- Redis 기반 실시간 인기 랭킹이 필요해지는 시점(사용자 10만+ 가정)에 이 ADR을 supersede한다.

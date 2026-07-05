# ADR-0003 YouTube recipe remix: prefill-save via unified create endpoint

- Status: Accepted (Supersedes 2026-04-14 initial draft of same ADR)
- Date: 2026-04-14 (revised)
- Owners: minseo0943

## Context

기능 ⑤는 관리자 계정(`OFFICIAL_RECIPE_USER_ID = 90121`) 소유의 YouTube 기반 레시피를 사용자가 **"내 레시피로 만들기"(remix)** 할 수 있게 한다.

초안 설계는 **"버튼 클릭 즉시 서버 복제 저장"** (GitHub fork / Figma duplicate 패턴)이었으나, 도메인을 재검토한 결과 해당 패턴이 레시피 서비스의 사용자 의도와 맞지 않음을 확인.

핵심 제약은 유지:
- 원본과 복제본 모두 DB에 독립 row로 존재
- 원본의 메인 이미지는 S3에 존재하고 `RecipeImageService.deleteImagesByRecipeId`가 S3 객체를 삭제하므로 두 레시피가 같은 S3 키를 공유하면 한쪽 삭제가 다른 쪽 이미지를 파괴
- OpenSearch 색인은 AFTER_COMMIT 이벤트 기반이며 색인 필터가 visibility/listing을 검사하지 않음
- 관리자 계정 레시피 1건을 수천 명이 동시에 복제 시도할 가능성

## Decision Drivers

- **도메인 적합성**: 사용자는 원본을 "소유"하려는 게 아니라 **자기 입맛에 맞게 수정**해서 저장하려고 함
- 원본 이미지 보호 (S3 cascade delete 충돌 회피)
- 비공개 초안의 검색 노출 방지
- 악용(한 사람이 같은 원본을 반복 복제) 차단
- 별도 엔드포인트 증식 방지 — 생성 경로는 이미 `POST /api/recipes`가 존재
- 2인 팀, 단일 MySQL, 기존 S3/OpenSearch 구성 유지

## Considered Options

### UX 플로우

| Option | Pros | Cons | Why not chosen |
|---|---|---|---|
| A. **즉시 복제 저장** (버튼 → 서버 복제 → 상세로 이동, 수정은 별도 수정 페이지) | 1 API 호출, GitHub fork 패턴으로 익숙 | 수정 의도 없는 복제본 양산, "저장되었으니 수정해라"라는 2단계 UX | 레시피 도메인에서 "복제만 원한다"는 유스케이스가 거의 없음. 사용자 피드백으로 기각 |
| B. **prefill-save** (버튼 → 생성 폼 prefill → 수정 → 저장) | 의도와 행동이 일치, 찌꺼기 초안 없음, 기존 생성/수정 UI 재사용 | 저장 전까지 서버 상태 없음 — 사용자가 도중 이탈하면 아무 일도 안 일어남(의도와 일치) | **chosen** |
| C. 프론트 단독 prefill + 전용 clone 엔드포인트 | 플로우 명확 | 생성 엔드포인트 중복, 원본 검증 로직 분기 | 엔드포인트 증식 |

**B를 선택한 근거**: MyFitnessPal, Cookpad 등 레시피/식단 도메인 앱의 지배적 패턴. "fork 먼저, 수정 나중" 순서가 아니라 "수정 먼저, 저장은 결과"가 레시피 도메인의 자연스러운 의도.

### API 설계

| Option | Pros | Cons | Why not chosen |
|---|---|---|---|
| A. 기존 `POST /api/recipes` 확장 (DTO에 optional `originRecipeId`) | 생성 경로 일원화, 테스트 재사용, 프론트 특수 케이스 최소 | request body 검증 분기 약간 증가 | **chosen** |
| B. 전용 `POST /api/recipes/{id}/clone` | 의도 명확 | 생성 로직 중복 (save, S3, 이벤트 발행 등), 유지보수 비용 | 엔드포인트 증식과 코드 중복 |
| C. 전용 `POST /api/recipes?cloneFrom=...` (query) | 중간 | body vs query 혼합 | body 필드가 자연스러움 |

선택된 설계:
- `RecipeCreateRequestDto`에 `originRecipeId: Long?` (Hashid 디코드, optional).
- 서버는 `originRecipeId` **존재 여부**만으로 remix 경로로 분기. 프론트가 조작 가능해도 **서버가 최종 검증자**.

### 이미지 처리

| Option | Pros | Cons | Why not chosen |
|---|---|---|---|
| **A. S3 CopyObject로 새 키 생성** | 원본/복제본 이미지 독립, 삭제 cascade 안전 | S3 비용 소폭 증가 | **chosen** |
| B. `imageKey` 공유 + 삭제 로직 수정 | 스토리지 중복 없음 | 기존 삭제 로직 전면 수정 필요 | 로직 복잡도 폭증 |
| C. 복제본은 이미지 없이 생성 | 단순 | 사용자 경험 저하 | UX 타협 크다 |

S3 비용: 2MB × 월 1,000회 복제 = 2GB/월 ≈ $0.05. 무시 가능.

### 색인 제어 및 악용 방지

- **`UserRecipeCreatedEvent` 발행은 유지**하되 remix의 경우 entity 상태(`visibility=PRIVATE, listingStatus=UNLISTED, isPrivate=true`)가 defense-in-depth로 작동. 색인 필터 개선(Option B)은 후속.
- **DB unique `(origin_recipe_id, user_id)`** — 한 사용자는 원본 1건당 복제 1번. Redis rate limiter 불필요.

## Decision

**최종 전략 — prefill-save:**

1. **API 경로 단일화**: 생성은 `POST /api/recipes` 하나. 리믹스는 body의 `originRecipeId` 유무로 구분.
2. **프론트 플로우**:
   - 상세 페이지에서 "내 레시피로 만들기" 클릭
   - `GET /api/recipes/{id}` 응답을 생성 폼에 prefill
   - 폼 state에 `originRecipeId`를 hidden으로 유지
   - 사용자가 수정 또는 확인 후 저장 → `POST /api/recipes` body에 `originRecipeId` 포함
3. **서버 검증 및 강제값** (remix 분기):
   - `source.user.id == OFFICIAL_RECIPE_USER_ID`
   - `source.source == YOUTUBE`
   - `source.originRecipe == null`
   - `source.lifecycleStatus == ACTIVE`
   - `source.visibility == PUBLIC`
   - 위 조건 중 하나라도 실패 → **403 `RECIPE_REMIX_NOT_ALLOWED`**
4. **강제 덮어쓰기** (body 조작 방어):
   - `visibility = PRIVATE`
   - `listingStatus = UNLISTED`
   - `isPrivate = true`
   - `originRecipe = source`
   - `extractorId = null`
   - `source = YOUTUBE`
   - 모든 카운트/평점 = 0 (entity 기본값)
   - `imageKey`는 S3 CopyObject 결과로 새 키 할당
5. **DB unique `UNIQUE (origin_recipe_id, user_id)`** — race condition 포함 항구 방어. 중복 시 **409 `RECIPE_REMIX_ALREADY_EXISTS`**.
6. **트랜잭션 순서**: DB insert(유니크 제약 검사) → S3 copy → 나머지 자식 엔티티 저장. S3 copy 이후 트랜잭션 롤백 시 `afterCompletion(STATUS_ROLLED_BACK)` 훅으로 orphan 이미지 삭제.
7. **상세 응답 플래그** (V2 static/status 캐싱 분할 유지):
   - `RecipeDetailStaticDto.isCloneable`: 위 cloneable 5조건 모두 만족. 레시피 row의 순수 함수이므로 유저 무관 → static(캐싱 가능).
   - `RecipeDetailStatusDto.clonedByMe`: 현재 요청자가 이미 이 원본을 리믹스했는지. `(origin_recipe_id, current_user_id)` 의존이므로 status(유저별, 캐싱 불가). 비로그인 또는 목록 배치 조회에서는 false.
   - 단건 상세(`recipeIds.size() == 1`)일 때만 `existsByOriginRecipeIdAndUserId` 1회 추가 쿼리. 목록/피드 배치에서는 쿼리 비용 회피 차원에서 false 고정.
   - 프론트는 두 플래그를 각각 `GET /v2/recipes/{id}`(static)와 `GET /v2/recipes/{id}/status`(status)에서 받아 버튼 표시/비활성/라우팅을 결정.

## Consequences

### 얻는 것
- 사용자 의도와 일치하는 UX — "수정하고 저장"이라는 자연스러운 순서
- 저장 전 이탈하면 찌꺼기 초안이 생기지 않음
- 생성 경로가 하나로 유지되어 유지보수 비용 감소 (presigned URL 로직, 색인 이벤트, 액티비티 로그 등이 중복되지 않음)
- 원본 이미지가 복제본 삭제에 영향받지 않음
- 비공개 초안이 검색/목록에 누출되지 않음 (3중 방어)
- 도배·abuse가 DB 레벨에서 원천 차단

### 잃는 것
- "fork만 하고 싶다"는 유스케이스에는 추가 클릭이 필요 — 도메인상 거의 없는 유스케이스로 판단
- 클라이언트가 JSON body를 조작해 `originRecipeId`를 가짜로 넣을 수 있지만, 서버가 모든 invariant를 강제하므로 악용 불가
- S3 스토리지 비용 소폭 증가 (월 $1 미만 예상)
- "원본 1건에 복제 1번" 정책이 UX 제약 — 같은 원본을 두 번 복제하고 싶으면 기존 복제본 삭제 선행. 현 정책상 합리적.

### 운영/보안 영향
- `OFFICIAL_RECIPE_USER_ID` 값은 application.yml 외부화가 후속 (현재는 여러 서비스에 상수 중복)
- `remixCount` 집계 쿼리와 `/remixes` 목록 쿼리의 WHERE는 **동일 predicate** 재사용
- remix 생성은 기존 create 플로우를 타므로 OpenSearch 색인 이벤트가 동일하게 발행됨. entity 상태가 PRIVATE/UNLISTED이므로 실질적으로는 색인 시도는 되나 검색 노출은 없음(색인 필터 개선은 후속 ADR)

## Validation / Evidence

- `RecipeImageService.deleteImagesByRecipeId` (기존 코드): S3 cascade delete 존재 → 키 공유 금지 근거
- `RecipeDetailStaticDto` v2가 프론트 주 소비 DTO이므로 v2에만 `isCloneable/clonedByMe` 추가. v1은 후속 정리.
- MySQL UNIQUE with NULL 동작: NULL은 서로 distinct → 일반 레시피(origin_recipe_id=NULL)에 영향 없음
- 이전 초안의 `POST /{id}/clone` 엔드포인트와 `RecipeCloneService`는 본 ADR 확정과 함께 삭제. 통합/단위 테스트 재작성 필요.

## Follow-up

- `OFFICIAL_RECIPE_USER_ID` 외부화 (4~5곳 상수 중복을 `@Value` 또는 전용 설정 클래스로)
- v1 `RecipeDetailDto`에도 `isCloneable/clonedByMe` 반영 여부 검토
- OpenSearch 색인 레이어에 `visibility = PUBLIC AND listingStatus = LISTED` 필터 추가 (근본 해결)
- 공개된 remix의 플랫폼 정책 검토 (관리자 원본의 "무허가 버전" 노출 이슈)
- 복제 정책 변경 시 unique 제약 교체 마이그레이션 — 본 ADR을 supersede

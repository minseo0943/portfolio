# GET /api/ingredients/{id} Top-N 레시피 조회 쿼리 설계

## Summary

`GET /api/ingredients/{id}` (재료 i버튼 팝업)에서 반환하는 Top 10 인기 레시피 조회를
`Page<>` 기반(SELECT + COUNT)이 아니라 `List<>` + `limit` 기반 단일 SELECT로 구현해
요청당 DB 왕복을 **2회 → 1회**로 줄였다.

- Endpoint: `GET /api/ingredients/{id}`
- Repo method: `RecipeQueryRepositoryImpl#findTopByIngredientId(Long, int)`
- Branch: `feat/recipe-discovery-bundle`

## Problem

- User-visible symptom: 재료 상세 팝업은 상위 N개 레시피만 보여주면 되고 총 개수 / 페이지네이션 UI가 없다.
- Suspected bottleneck: Pageable 기반 구현을 선택하면 `countDistinct()`까지 포함해
  동일 조인(`recipe × recipe_ingredient`)을 두 번 실행하게 된다.
- Target metric: 쿼리당 prepared statement 수.
- Target value: 요청당 SELECT 1회.

## Environment

- Env: local (Testcontainers)
- DB: MySQL 8.0.33 (`mysql:8.0.33` 이미지)
- Dataset: 테스트용 레시피 1건, 재료 1건 (쿼리 수 측정은 dataset 크기에 비의존적)
- Tool: Hibernate `org.hibernate.stat.Statistics#getPrepareStatementCount`
  (`spring.jpa.properties.hibernate.generate_statistics=true`)
- Test: `src/test/java/com/jdc/recipe_service/repository/RecipeQueryRepositoryImplTest.java`

## Method

두 구현을 동일한 Testcontainers MySQL에서 동일한 WHERE/JOIN/GROUP BY/ORDER BY 조건으로
실행하고 `PrepareStatementCount`를 비교한다.

- 각 테스트마다 `stats.clear()` 로 카운터를 0으로 리셋
- JPA 1차 캐시 영향을 제거하기 위해 `em.flush()` + `em.clear()` 후 측정
- 쿼리 수는 dataset 크기와 무관하게 결정적(deterministic)이므로 단회 측정이 근거로 충분

## Before (rejected alternative: `Pageable`-based)

```java
queryFactory.select(recipe.id).from(recipe)
    .join(recipe.ingredients, ri)
    .where(privacy, imageReady, ingredientFilter)
    .groupBy(recipe.id)
    .orderBy(recipe.popularityScore.desc(), recipe.id.desc())
    .offset(0).limit(10)
    .fetch();

queryFactory.select(recipe.countDistinct()).from(recipe)
    .join(recipe.ingredients, ri)
    .where(privacy, imageReady, ingredientFilter)
    .fetchOne();
```

측정 (`findTopByIngredientId_perfBaseline_pageStyleEmitsTwoQueries`):

| Metric | Value |
|---|---:|
| Prepared statements | **2** |
| DB round trips | **2** |
| Join executed | 2회 |

## Change

`Pageable` 대신 순수 `List<RecipeSimpleDto>` 를 반환하고 `.limit(n)` 하나만 적용.
`findTopByIngredientId(Long ingredientId, int limit)` 시그니처에서 호출자가 원하는 N을
직접 지정한다. totalCount, hasNext 같은 페이지 메타는 응답 계약에서 제외한다.

변경 지점:
- `domain/repository/RecipeQueryRepository.java:40` — 인터페이스 메서드 추가
- `domain/repository/RecipeQueryRepositoryImpl.java:589` — limit-only 구현
- `service/IngredientService.java:191` — `findTopByIngredientId(id, 10)` 호출

## After

측정 (`findTopByIngredientId_singleQueryNoCount`):

| Metric | Value |
|---|---:|
| Prepared statements | **1** |
| DB round trips | **1** |
| Join executed | 1회 |

## Comparison

| Metric | Before (Page) | After (List+limit) | Delta |
|---|---:|---:|---:|
| Prepared statements | 2 | 1 | **-50%** |
| DB round trips / request | 2 | 1 | **-1회** |
| 조인 수행 횟수 | 2 | 1 | **-50%** |

실측 방식은 Hibernate Statistics 기반이므로 DB 트래픽/로드 수준에서의 실제 감소와 일치한다.
MySQL slow query log 환경에서도 같은 WHERE + JOIN 조합이 한 번만 기록된다.

## Trade-offs

- **Loss of totalCount**: 클라이언트는 전체 개수를 알 수 없다.
  i버튼 팝업 UX 는 고정 N개만 노출하므로 필요 없다고 판단.
- **No hasNext**: 페이지네이션 불가. 팝업 특성상 후속 페이지 요청이 없다.
- **호출 계약 변경 비용**: 공용 Repository에 `Pageable` 외의 시그니처가 하나 더 늘어난다.
  단, `RecipeQueryRepository` 내에서 용도가 명확히 분리되므로 혼란은 낮다.
- **결과 순서 고정**: `popularityScore DESC, id DESC` 로 tie-break 까지 결정적.
  향후 ranking 기준 변경 시 호출부와 함께 바꿔야 한다.

## Follow-up

- 추천 레시피용 다른 "Top N" 화면이 늘면 `findTopBy{Criterion}` 패턴을 공용화 검토.
- 대용량 레시피/재료 매핑 환경에서는 `recipe_ingredient(ingredient_id, recipe_id)` 복합 인덱스가
  중요해진다. 현재 인덱스는 `db-migration` 작업 시 별도로 검토한다.
- 본 수치는 쿼리 수만 비교했다. 실제 p95 latency는 dataset 규모가 커진 뒤 재측정하고,
  필요 시 본 문서에 추가한다.

## Reproduction

```bash
./gradlew test --tests \
  "com.jdc.recipe_service.repository.RecipeQueryRepositoryImplTest"
```

두 테스트가 함께 통과해야 한다:
- `findTopByIngredientId_singleQueryNoCount` → `PrepareStatementCount == 1`
- `findTopByIngredientId_perfBaseline_pageStyleEmitsTwoQueries` → `PrepareStatementCount == 2`

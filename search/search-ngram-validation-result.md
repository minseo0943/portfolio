# 검색 ngram STEP 1·2 구현 검증 결과

> 계획: `docs/dev/search-opensearch-removal-optimization-plan.md`
> 검증 방식: worktree에서 구현·측정 후 **코드 폐기**(배포·커밋 안 함). 실제 적용은 아래 **§적용 가이드** 참조.
> 검증일: 2026-06-06

---

## 한 줄 결론

ngram 복합 FULLTEXT + **MATCH-only** 전환으로 텍스트 검색이 **10만 건·동시성 8에서 per-query ~4ms**(현행 LIKE ~1,270ms 대비 약 328배). 단 **`titleContains`는 반드시 MATCH-only여야 한다** — `recipe_youtube_info.channelName`을 OR로 붙이면 FULLTEXT가 무력화돼 효과가 0이 된다(실측).

---

## 최종 구현 스탯

| 영역 | 스탯 | 근거 |
|---|---|---|
| STEP1 — 복합 FULLTEXT 마이그레이션 | ✅ 작성 | `V20260605_005__add_search_fulltext_ngram.sql` (`(title, youtube_channel_name)` ngram) |
| STEP2 — dialect FULLTEXT 함수 | ✅ | `FullTextSearchFunctionContributor` + SPI 등록 |
| STEP2 — `titleContains` MATCH-only 전환 | ✅ | LIKE 3컬럼 OR → 복합 MATCH 단일 (yi OR 제거) |
| STEP2 — 1글자 fallback | ✅ | 1글자는 ngram 미지원 → LIKE 처리 (기존 1글자 검색 회귀 방지) |
| STEP2 — count 쿼리 yi join 정리 | ✅ | titleContains가 yi 미사용 → creatorCountry 필터일 때만 join |
| 기능 테스트 | ✅ **통과** | FullText MySQL 6개(1글자 fallback·필터+정렬 포함) + H2 검색 15개 |
| EXPLAIN 인덱스 사용 | ✅ **fulltext** | yi LEFT JOIN 있어도 `type=fulltext`, 300행 |
| 단일 검색 latency (warm) | ✅ **~1ms** (3만) | 아래 측정 표 |
| **10만 c8 부하** | ✅ **~4ms 합격** | MATCH 0.39s vs LIKE 127s (800쿼리 c8), ~328배 |
| **정렬/필터 결합** | ✅ **fulltext 유지 3~10ms** | MATCH+필터+정렬에서 FULLTEXT 안 버림 (아래 측정) |
| **채널명 정합성** | ✅ **0% 누락** | 운영 16,578건 100% 일치 (백필/UNION 불필요) |
| title B-tree | ➖ 안 넣음 | 복합 FULLTEXT만 사용 → 재료검색 evict 리스크 회피 |
| **ja 통합** | ⏳ i18n 머지 후 | 별도 브랜치 (고유 작업) |
| 커밋 / 배포 | ➖ **안 함** | 검증 후 코드 폐기. 적용은 §적용 가이드대로 재작성 |

---

## 측정 — OR 함정 (이번 검증의 핵심)

Testcontainers MySQL 8.0.33 (`--ngram-token-size=2`), 3만 행, 같은 `김치` 검색을 5회 반복(cold→warm).

| 형태 | 1(cold) | 2 | 3 | 4 | 5(warm) | 실행계획 |
|---|---:|---:|---:|---:|---:|---|
| **MATCH-only** (수정 코드) | 68.6 | 11.5 | 3.86 | **1.07** | **1.36ms** | ✅ `fulltext` 인덱스, 300행 |
| **MATCH OR yi.channel LIKE** (첫 코드) | 121 | 71.5 | 69.2 | 70.8 | **74.7ms** | ❌ `idx_access` 풀스캔, 30,000행 |

**해석**
- MATCH-only는 캐시가 데워지며 68→1ms로 수렴.
- OR 함정은 5번을 돌려도 ~70ms에 고정 — **매번 3만 행을 전부 훑어 캐시가 무의미**.
- warm 기준 **약 70배** 차이.
- 즉 "LIKE→MATCH 단순 치환(yi OR 유지)"은 전환해도 현행과 동일한 풀스캔이다. **OR를 제거해야 FULLTEXT가 산다.**

---

## 측정 — 10만 c8 부하

10만 행(매칭 1%), `--innodb-buffer-pool-size=768M`(운영 db.t3.micro 재현), 8개 동시 세션이 각 100회(총 800쿼리) 검색.

| 형태 | 800쿼리 c8 전체 | per-query (c8 부하 중) | 판정 |
|---|---:|---:|---|
| **MATCH-only** (수정 코드) | **0.39초** | **~4ms** | ✅ 합격 (500ms 한참 아래) |
| 현행 LIKE 3컬럼 OR | **127초** | **~1,270ms** | ❌ (운영 2~4초 재현) |

- 약 **328배** 차이. MATCH는 매칭 ~1,000행만, LIKE는 매 쿼리 10만 행 풀스캔.
- **단서**: title FULLTEXT 단일 인덱스 환경(재료/영양 인덱스 buffer evict는 GAP #2 별개), 로컬 컨테이너(RDS gp2 IOPS 차이 가능하나 328배 여유라 안전권), COUNT 비용만 측정(DTO fetch는 LIMIT 20이라 작음).

---

## 측정 — 정렬/필터 결합 (FULLTEXT 유지 확인)

운영 유사 스키마(dish_type/popularity_score/like_count/cost 컬럼 + 복합 인덱스 idx_dishtype_pop 등), 10만 행에서 `MATCH + 필터 + 정렬` 조합 EXPLAIN.

| 조합 | type | 실행시간 |
|---|---|---:|
| MATCH + cost 필터 + likeCount 정렬 | **fulltext** 유지 | ~10ms |
| MATCH + dishType 필터 + popularity 정렬 | **fulltext** 유지 | ~3.5ms |

- **옵티마이저가 정렬 인덱스(idx_dishtype_pop 등)로 갈아타지 않고 FULLTEXT를 유지**한다. WHERE에 MATCH가 있으면 FULLTEXT 없이 평가 불가라 유지됨.
- 흐름: `Full-text index search`로 매칭 행(~1,000)만 → 필터 적용 → filesort(매칭 행만이라 가벼움) → LIMIT 20.
- 기능: 테스트 `matchWithFilterAndSort`(MATCH + cost 필터 + likeCount 정렬)로 결과 정확성 확인.
- 단서: filesort는 매칭 행 수에 비례. 매우 흔한 키워드(매칭 수만 행)는 정렬 비용↑이지만 LIKE 풀스캔보다는 우위.

---

## 핵심 교훈 — `titleContains`는 MATCH-only

MySQL은 `MATCH(...) AGAINST(...) OR <다른 조건>`을 만나면 FULLTEXT 인덱스를 쓰지 못한다(인덱스 머지 불가). 따라서:

- 텍스트 매칭은 복합 FULLTEXT `(title, youtube_channel_name)` **단일 MATCH**로만 한다.
- 채널명 검색은 `recipes.youtube_channel_name`(복합 FULLTEXT에 포함)이 커버한다.
- `recipe_youtube_info.channelName` 에만 있고 `recipes.youtube_channel_name` 엔 없는 채널명은 **검색에서 누락**된다 (테스트 `channelNameOnlyInYoutubeInfo_notMatched`로 명시). → `recipes.youtube_channel_name` 백필 정합성을 데이터로 확인하면 해소.
- 채널명 누락을 0으로 만들려면 `recipe_youtube_info.channel_name`에도 FULLTEXT를 걸고 **UNION**(OR 아님)으로 합치는 방식이 대안(벤치 `searchByMyTuned` 방식, 코드 커짐).

---

## 적용 가이드 (실제 구현 시 만들/수정할 것)

> 아래 검증은 worktree에서 했고 **코드는 폐기**했다. 실제 적용 시 이 가이드대로 재작성한다.

### 1. Flyway 마이그레이션 (신규)
`src/main/resources/db/migration/V{날짜}_{seq}__add_search_fulltext_ngram.sql`
```sql
ALTER TABLE recipes
    ADD FULLTEXT INDEX ft_recipes_title_channel_ngram (title, youtube_channel_name) WITH PARSER ngram;
ANALYZE TABLE recipes;
-- 사전: SHOW VARIABLES LIKE 'ngram_token_size' = 2 (RDS 기본). recipes는 hot table이라 트래픽 적은 창에서.
-- 롤백: ALTER TABLE recipes DROP INDEX ft_recipes_title_channel_ngram;
```

### 2. Hibernate FULLTEXT 함수 등록 (신규 2개)
`src/main/java/.../config/search/FullTextSearchFunctionContributor.java`
```java
public class FullTextSearchFunctionContributor implements FunctionContributor {
    @Override
    public void contributeFunctions(FunctionContributions fc) {
        fc.getFunctionRegistry().registerPattern(
            "fulltext_match",
            "match(?1, ?2) against (?3 in boolean mode)",
            fc.getTypeConfiguration().getBasicTypeRegistry().resolve(StandardBasicTypes.DOUBLE));
    }
}
```
`src/main/resources/META-INF/services/org.hibernate.boot.model.FunctionContributor` (내용 한 줄)
```
com.jdc.recipe_service.config.search.FullTextSearchFunctionContributor
```

### 3. titleContains 전환 (`DevRecipeSearchQueryRepositoryImpl` 수정)
```java
private BooleanExpression titleContains(String keyword, QRecipe recipe) {
    if (!StringUtils.hasText(keyword)) return null;
    // 1글자는 ngram(2-gram)이 토큰을 못 만들어 빈 결과 → 기존 LIKE 동작 보존(회귀 방지)
    if (keyword.trim().length() == 1) {
        return recipe.title.containsIgnoreCase(keyword)
                .or(recipe.youtubeChannelName.containsIgnoreCase(keyword));
    }
    // 2글자+ : 복합 FULLTEXT 단일 MATCH. yi.channelName을 OR로 붙이면 FULLTEXT가 무력화(풀스캔)되므로 금지.
    return Expressions.numberTemplate(Double.class,
            "function('fulltext_match', {0}, {1}, {2})",
            recipe.title, recipe.youtubeChannelName, keyword).gt(0);
}
```
- 호출처 4곳에서 `yi` 인자 제거. count 쿼리의 `yi` LEFT JOIN은 `hasCreatorCountryFilter`일 때만으로 정리(텍스트 검색에 yi 불필요해짐).

### 4. 테스트 (신규/이관)
- ngram MATCH는 H2 불가 → **Testcontainers MySQL**(`--ngram-token-size=2`)로 검증.
- ⚠️ InnoDB FULLTEXT는 **커밋된 행만 매칭** → 셋업을 `TransactionTemplate`으로 커밋한 뒤 검색(`@DataJpaTest` 롤백 트랜잭션 안에서 flush만 한 행은 MATCH에 안 잡힘).
- 기존 H2 테스트의 title 검색(MATCH 유발) 케이스는 MySQL 테스트로 이관.

---

## 채널명 정합성 확인 (배포 전 게이트 — 운영/스테이징에서 사용자가 실행)

MATCH-only는 채널명을 `recipes.youtube_channel_name`(복합 FULLTEXT)으로만 검색한다. `recipe_youtube_info.channel_name`에만 있고 `recipes.youtube_channel_name`엔 없는 채널명은 누락되므로, 그 비중을 배포 전에 확인한다. (AWS 직접 실행 금지 — 콘솔/DB 클라이언트에서 사용자가 실행)

```sql
-- ① yi.channel_name 은 있는데 recipes.youtube_channel_name 이 비어 MATCH에서 누락될 비중
SELECT
  COUNT(*) AS total_with_yi_channel,
  SUM(r.youtube_channel_name IS NULL OR r.youtube_channel_name = '') AS missing_in_recipes,
  ROUND(100.0 * SUM(r.youtube_channel_name IS NULL OR r.youtube_channel_name = '') / COUNT(*), 2) AS missing_pct
FROM recipe_youtube_info yi
JOIN recipes r ON r.id = yi.recipe_id
WHERE yi.channel_name IS NOT NULL AND yi.channel_name <> '';

-- ② 둘 다 있지만 값이 달라 yi 채널명으론 안 잡히는 건수
SELECT COUNT(*) AS mismatch_count
FROM recipe_youtube_info yi
JOIN recipes r ON r.id = yi.recipe_id
WHERE yi.channel_name <> '' AND r.youtube_channel_name <> ''
  AND yi.channel_name <> r.youtube_channel_name;
```

**판정 기준**
- `missing_pct` 가 작으면(대략 < 1~2%) → 무시 가능, **MATCH-only 그대로 배포**.
- 크면 → ⓐ `recipes.youtube_channel_name`을 `yi.channel_name`으로 백필한 뒤 전환, 또는 ⓑ 채널명 검색을 `recipe_youtube_info.channel_name` FULLTEXT + UNION으로 보완.

**측정 결과 (2026-06-06, 운영)**: `total_with_yi_channel=16,578`, `missing_in_recipes=0 (0.00%)`, `mismatch_count=0`. → `recipes.youtube_channel_name`이 `yi.channel_name`과 100% 일치·항상 채워짐. **MATCH-only로 채널명 검색 손실 0. 백필/UNION 불필요. ✅ 게이트 통과.**

---

## 남은 일 (이번 범위 밖)

- **ja 통합** — i18n 머지 후 별도 브랜치. ja는 `coalesce(rt.title, recipe.title)`에 MATCH 불가 → 컬럼별 MATCH 재작성 + `recipe_translations.title` FULLTEXT 필요(고유 작업).
- **실제 적용** — §적용 가이드대로 재작성 후 PR. (성능·정렬/필터·채널명 정합성은 본 문서로 검증 완료)
- **(선택) AND 강제·title B-tree** — 운영 노이즈/재료검색 영향 관측 시 additive로.

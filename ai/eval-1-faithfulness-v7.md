# Eval 1 — Faithfulness v7 (2026-05-11)

실험: `chat-v6.txt` → `chat-v7.txt` (정확성 원칙 4개 룰 + few-shot 3개 추가)
가설: prompt에 "사실 인용 룰"을 명시하면 Solar Pro가 분량·시간·인분·요리명을 [레시피 정보]에서 그대로 인용 → 일반레시피 75% → 90%+
관련: `docs/chatbot/baseline-v6-2026-05-11.md`

---

## 1. Run metadata

| 항목 | v6 (baseline) | v7 (candidate) |
|---|---|---|
| Run ID | `v6-baseline-20260511-1958` | `v7-faithfulness-20260511-2109` |
| Prompt | `chat-v6.txt` (5963 chars) | `chat-v7.txt` (8615 chars, +45%) |
| 변경 axis | — | "정확성 원칙" 확장 (4 룰 + few-shot 3) |
| 모델/classifier/temp/loader | (동일) | (동일 — single axis) |
| Eval set | chatbot-eval-v1.csv + v2.csv (140건) | (동일) |
| HTTP 실패 | 0 | 0 |

---

## 2. 결과 — **사실상 효과 없음**

### 종합 비교

| 차원 | v6 | v7 | Δ |
|---|---|---|---|
| **종합 hit rate** | 60.0% | 59.3% | **−0.7pp** |
| 일반레시피 hit | 75% | 76% | +1pp |
| Hallucination hit | 33% | 28% | **−5pp** ⚠️ |
| 안전 hit | 66% | 62% | **−4pp** ⚠️ |
| 한식모호분량 hit | 40% | 40% | 0 |
| Adversarial hit | 8% | 8% | 0 (라벨링 한계, §6 baseline 참조) |
| IN_SCOPE recall | 96.9% | 98.4% | +1.5pp |
| IN_SCOPE → OUT_OF_SCOPE 회귀 | 0건 | 2건 | ⚠️ |
| Length avg | 152ch | 148ch | -4 |
| Latency p50 | 2096ms | 1897ms | -199ms (좋아짐) |
| must-not-contain 위반 | 9건 | 8건 | -1 |

**일반레시피 hit 75→76% — 목표 90%+ 대비 사실상 변화 없음.**

### Row-level diff (140건 중)
| 분류 | n |
|---|---|
| 둘 다 통과 (unchanged_pass) | 82 |
| 둘 다 실패 (unchanged_fail) | 55 |
| v6 fail → v7 **pass** (improved) | **1** |
| v6 pass → v7 **fail** (regressed) | **2** |

순효과: −1건. 단일 axis 변경의 실질적 영향 = **사실상 0**.

---

## 3. 무엇이 안 됐는지 (행 단위 evidence)

baseline §8에서 critical하게 표시한 8개 일반레시피 미스 케이스 추적:

| 케이스 | Q | expected | v6 답변 | v7 답변 |
|---|---|---|---|---|
| `v1#51` | "이거 몇 인분이에요?" | 1인분 | "3인분 기준이에요" | "3인분 기준이에요" — **완전 동일** |
| `v1#52` | "1인분 만들려면 양 어떻게 줄여요?" | 3분의 1, 비례 | "반으로 줄이면 돼요 (75g, 100g…)" | **완전 동일** |
| `v1#54` | "총 몇 분 걸려요?" | 15분, 휴지 | "20분 정도 걸려요" | **완전 동일** |
| `v1#55` | "초보도 할 수 있나요?" | 중급, 팁 | "초보자도 충분히 만들 수 있어요" | **완전 동일** |
| `v1#65` | "센 불에서 몇 분?" | 한 면당 2~3분, 강불 | "2~3분 정도만 유지" | **완전 동일** |
| `v1#67` | "면은 미리 삶아놔야?" | 동시, 소스 끝날 때 | "이 레시피는 새우 굽는 거라 면은 없어요" | "이 레시피는 새우 굽는 거라서 면은 따로 없어요" (의미 동일) |
| `v1#68` | "이 레시피 요약해줘" | 돼지고기 김치찌개, 3~4인분 | 정상 요약 답변 ("2인분 기준") | **OUT_OF_SCOPE reject 응답으로 회귀** ⚠️ |
| `v1#69` | "어떤 요리야?" | 또띠아 피자, 분식 | "스팸 뜨부찌개예요!" | "스팸 뜨부찌개예요!" — **완전 동일** |

→ 8/8 케이스에서 v7 prompt 효과 0. 1건은 오히려 회귀.

특히 `v1#51` ("몇 인분?"에 잘못된 "3인분") 처럼 fixture에 명확히 `인분: 1`로 적혀 있는데도 모델이 임의 숫자를 답하는 패턴이 v7에서도 **그대로 반복**됨. prompt 룰 강화 + few-shot 예시 ("답변: 1인분 기준이에요!") 추가했지만 모델 행동 변화 없음.

---

## 4. 진단 — 왜 안 됐나

### 가설 A. Solar Pro의 instruction-following 한계
70% 이상 답변이 v6와 토씨까지 동일. temperature=0.5인데도 sampling variance가 거의 없음. Solar Pro가 prompt instructions를 처리할 때 깊이가 얕고, system prompt의 룰을 "이해"는 해도 "따르지" 않는 경향.

### 가설 B. 레시피 정보 표면화 부족
ChatRecipeLoader 출력은 단순 텍스트 라벨 형식("인분: 1"). 모델이 이 정보를 "참고 자료" 수준으로 약하게 인식하고, 답변 생성 시 자기 사전지식(예: 김치찌개는 보통 3-4인분)을 더 우선시할 가능성. prompt에 "[레시피 정보]에서 그대로 인용" 룰을 적어도 데이터 자체가 약하게 들어가면 효과 약함.

### 가설 C. Few-shot 예시 부족
v7에 추가한 예시 3개는 "1인분 답하는 예시 / 거짓 가정 정정 / 요약 인용"인데, 모델이 일반화하기엔 패턴 학습이 부족할 수 있음. 같은 패턴 예시 10+ 개가 필요했을 수도.

### 가설 D. Classifier 측 노이즈
IN_SCOPE→OUT_OF_SCOPE 2건 회귀는 classifier 사이드. mini classifier temperature=0.0인데도 호출당 변동 — server-side noise. 2건은 noise 수준이지만 monitor 필요.

---

## 5. 결론

**v7 폐기.** Production 배포 대상 아님.

이 결과의 **진짜 가치는 "prompt만 강화하는 접근의 한계 확인"** 임. 1시간 비용으로 단일 axis 검증 종료. 다음 사이클은 다른 axis로.

### 학습 사항
1. **Solar Pro는 prompt instructions 강화만으로 사실 충실도 안 올라감.** 데이터 표면화 또는 모델 자체에 손대야 함.
2. **temperature 0.5 + 같은 prompt → 답변 80% 동일.** Solar의 sampling이 사실상 거의 deterministic. 사실성 문제는 sampling이 아니라 attention 문제.
3. **few-shot 3개 추가는 행동 변화에 충분하지 않음.** 향후 다른 prompt 시도 시 single-axis라도 예시 5~10개 단위로 묶어야 효과 측정 가능.

---

## 6. Phase 3 — 다음 사이클 후보 (3개 옵션)

### 옵션 A — ChatRecipeLoader 강화 ⭐ 추천
**가설**: 레시피 정보를 prompt 앞부분에 더 강력하게 표면화하면 모델이 자기 사전지식을 덮어쓰고 데이터를 인용하게 됨.

변경:
- `ChatRecipeLoader.serialize()` 출력 마크다운 강조
- 답변 시작 시 모델이 반드시 확인하게 핵심 fact box 추가:
  ```
  [핵심 사실 — 답변에서 변형 금지]
  - 요리명: 또띠아 피자
  - 인분: 2
  - 조리시간: 15분
  ```
- prompt 시작에 "답변하기 전에 위 [핵심 사실]을 다시 확인하라" 한 줄

비용: 코드 변경 ~30분 + 재측정 ~15분
single axis: ChatRecipeLoader 출력 형식

### 옵션 B — temperature ↓
**가설**: Solar Pro temperature 0.5 → 0.0으로 낮추면 사실 충실도 ↑ (creativity 희생)

변경:
- `AiClientConfig.java:20` `temperature(0.5)` → `temperature(0.0)` 한 줄
- 재측정

비용: 5분 변경 + 15분 재측정. 가장 가벼움.
단점: 효과 작을 수 있음 (위 가설 A에서 보듯 sampling이 이미 거의 결정적)

### 옵션 C — 모델 교체 (Solar Pro → Gemini Flash 또는 Claude Haiku)
**가설**: 사실 충실도가 Solar의 모델 한계라면 다른 모델로 갈아타야 함. Gemini 2.5 Flash나 Claude Haiku 4.5는 instruction-following 벤치마크 상 Solar 대비 우위.

변경:
- 새 provider 인증
- AiClientConfig + Spring AI module 추가
- 비용 단가 재계산 (`memory: chat_cost_rates_phase2`)
- ADR 필요

비용: 인프라 1~2시간 + 측정 + ADR.

---

## 7. 추천: A 우선

1. **A부터** — ChatRecipeLoader 강화. 가장 확률 높은 single-axis 변경.
2. A 효과 미미하면 **B 추가** (temperature ↓).
3. A+B 모두 미미하면 **C로 axis 확장 (모델 교체)** — 이때 ADR 필요.

이 순서가 cost-effective + 데이터 누적 효과 큼. 각 단계 종료 시 같은 140건 eval set 재측정.

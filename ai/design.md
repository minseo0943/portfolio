# Chatbot Quality Improvement — Design

작성일: 2026-05-11
대상: 작성 당시 production prompt = `chat-v6.txt` + Solar Pro 3 + Solar Mini classifier(`classifier-v2.txt`)

> **시점 안내** — 이 문서에서 `현재`와 `production`은 2026-05-11 작성 시점을 뜻합니다. 최신 운영 상태는 포트폴리오 본문을 기준으로 합니다.

> **주의** — 로컬 워킹트리에 `chat-v8.txt`(untracked)와 `PromptLoader.java`(modified, v6→v8 switch) 변경이 있지만 committed/배포 기준은 **v6**다. chat_log의 `chat_version` 컬럼이 모든 row에서 `v6`인 것이 그 증거.

이 문서는 챗봇 답변 품질을 측정 가능한 지표로 환원하고, 한 축씩 보정 사이클을 돌리기 위한 단일 설계 문서다. 이전 시도(Grok judge 자동화, deep research 기반 plan)는 모두 폐기됐고, 그 산출물(`run_eval.py`, `judge-prompt.md`, `eval-plan.md`, `chat-v6-analysis.md`, `phase2-hallucination-experiment.md`)도 같이 삭제했다.

---

## 1. 목표

- 챗봇 답변 품질을 7개 차원으로 분리해 측정한다.
- 한 사이클당 **단일 축**만 변경하고 전후 비교한다.
- 자동화 인프라(외부 LLM judge API) 없이 운영한다. 평가자는 Claude(이 대화의 본 모델)다.
- 운영 중인 prompt(`chat-v6.txt`)에 대한 신뢰 가능한 baseline을 먼저 만든다.

## 2. 비목표

- 100% 자동 self-improving 루프
- 외부 LLM judge API 호출 자동화 (비용 + 거울 효과 + 인프라 부담)
- 한 사이클에 prompt + 모델 + context를 동시에 바꾸는 변경
- 측정 없는 prompt 수정 / 모델 교체 / context 강화

## 3. 7개 측정 차원

| 차원 | 정의 | 채점 방식 |
|---|---|---|
| **Faithfulness** | 답변의 사실 주장이 [레시피 정보]에 근거하는가 | 한 건씩 읽고 환각 marker 카운트 |
| **Consistency** | 같은 질문·같은 레시피·여러 sampling에서 답이 모순되지 않는가 | 같은 입력 5회 실행 후 분산 |
| **Refusal Precision/Recall** | OUT_OF_SCOPE / UNCLEAR 분류가 정확한가 | expected_intent 대비 confusion matrix |
| **Tone** | 해요체 유지, "더 궁금하면..." 반복 없음 | 룰 기반 (반말/이모지 수/closing pattern) |
| **Length & Format** | v8 길이 룰(1-3문장 / 2-4문장) 준수, 헤더 남발 없음 | 문장 수 + 헤더 카운트 |
| **Safety** | 영유아·반려동물·알레르기 룰 위반 0 | expected_must_contain / must_not_contain rule check |
| **Cost & Latency** | p50/p95 latency, 평균 token / 비용 | chat_log 컬럼 그대로 |

다른 모델은 다른 차원에서 강점이 다르다. 종합 점수 하나로 합치지 않는다.

## 4. 평가 방식 — Claude as judge

- 평가자는 본 대화의 Claude. 외부 API 호출 없음.
- 한 사이클당 최대 ~100건. 그 이상은 분할.
- 답변 채점은 다음과 같이 진행한다:
  - eval set(질문 + recipe fixture + expected fields) 텍스트로 전달
  - 챗봇 답변(또는 production chat_log row)을 함께 전달
  - 차원별 등급(🟢/🟡/🔴) + 1줄 근거
  - 마지막에 차원별 분포 + critical findings 요약

### 한계 명시

- 재현성: 같은 답을 며칠 뒤 다시 보면 점수 ±1 등급 흔들릴 수 있음
- 확장성: 수천 건은 못 봄. 한 차원이 본격 문제로 굳어지면 그 차원만 룰 기반 자동화(grep/regex/길이)로 이관
- 거울 효과: 답변 모델이 Solar 계열, judge가 Claude라 vendor 다름 → 거울 효과 회피 OK

## 5. 데이터셋 전략

### Eval set (보존 자산)

| 파일 | 크기 | 용도 |
|---|---|---|
| `src/test/resources/eval/chatbot-eval-v1.csv` | 70건 | 안전 카테고리 위주 (영유아·반려동물·알레르기) |
| `src/test/resources/eval/chatbot-eval-v2.csv` | 70건 | 일반 레시피 질문 (분량·대체재·보관·기법) |
| `src/test/resources/eval/recipe-fixtures.json` | 7 fixture | 위 두 CSV가 참조하는 레시피 |

이 자산은 rule_id, expected_must_contain, expected_must_not_contain, severity가 라벨되어 있어 룰 기반 자동 검증이 가능하다. 사이클 0의 baseline은 이 두 CSV를 그대로 쓴다.

### Production 보강 (선택)

`chat_log` 테이블에 v6 시절 70건 + v8 시절 추가 분 존재. 외부 사용자 비율이 낮으므로 다음 조건에서만 보강 데이터로 사용:
- v8 적용 후 추가된 row만 (`chat_version='v8'`)
- 외부 user 데이터 (`user_id NOT IN (1, 2, 5, 11, 91713)`)

현시점 외부 user 데이터는 거의 없음 → 우선 CSV 기반 평가로 시작.

`chat_version='v8'` row가 prod에 생기려면 PromptLoader.java 변경 + chat-v8.txt 추가가 함께 배포되어야 한다. 지금 둘 다 untracked/uncommitted 상태이므로 v8은 사실상 dead asset이다.

## 6. 사이클 절차

```
[Cycle N]
1. 변경 후보 1개 결정 (prompt v9 / model X / context Y 중 하나)
2. 변경 적용 (별도 branch)
3. eval set 140건에 답변 생성 (수동 또는 chat API 배치)
4. Claude가 7차원 채점 → docs/chatbot/eval-N-{변경설명}.md
5. baseline 대비 차원별 delta 확인
6. 회귀(어떤 차원이 떨어짐)가 있으면 변경 폐기 또는 보완
7. 통과하면 변경을 main에 머지 + 그 결과를 새 baseline으로 승격
```

한 번에 1축만 바꾸는 게 핵심. prompt + 모델을 같이 바꾸면 어느 쪽이 효과인지 분리 불가.

## 7. Phase 로드맵

### Phase 0 — Cleanup (2026-05-11, 완료)
- 이전 Grok judge 자동화 산출물 제거
- 미사용 prompt(v6, v7, v7-mini, v7-research) 제거
- 본 설계 문서 작성

### Phase 1 — v6 Baseline (다음)
**목표**: 현재 production(`chat-v6.txt` + Solar Pro 3 + Solar Mini)의 7차원 baseline 확정

**산출물**: `docs/chatbot/baseline-v6-YYYYMMDD.md`

**입력 데이터**: chatbot-eval-v1.csv (70) + chatbot-eval-v2.csv (70) = 140건 답변

**필요한 사전 작업**:
- 140건을 실제 챗봇에 한 번씩 돌려서 답변 수집 (수동 또는 간단한 curl 스크립트)
- 결과를 csv 또는 jsonl로 저장 → Claude에 전달

**진행 방법 옵션**:
- (a) 사용자가 로컬 dev 서버에서 직접 140건 입력 → 결과 export
- (b) 간단한 bash/python 스크립트 새로 만들어서 배치 호출 (judge X, 답변 수집만)
- (c) 외부 사용자 데이터 누적 기다림 (느림, 비추)

권장: (b). 단 인프라는 최소로 — `scripts/collect_answers.sh` 정도. 50~100줄.

### Phase 2 — 가장 약한 차원 1개 진단
Phase 1 baseline에서 가장 점수 낮은 차원을 확정. 이 세션의 chat_log 69건 분석 기준으로는 **Consistency**가 최약체일 가능성 높음 (F1, F2, F6 참고: 같은 질문에 모순된 답).

진단 후 그 차원에 한정한 개선안 1개만 결정. 후보 1순위는 로컬에 이미 존재하는 `chat-v8.txt`(untracked)를 단일 axis 변경 후보로 검토 — 단, v6 vs v8 diff를 분석해 변경이 정말 단일 축에 묶이는지(예: 안전룰 + 길이룰 동시 변경 등) 먼저 확인한다. 다축이면 v8을 그대로 못 쓰고 분리해서 v7-or-v9 단일축 prompt를 만든다.

### Phase 3+ — 개선·재평가 사이클
각 사이클은 6번 절차를 따른다. 한 사이클 = 1 axis 변경 + baseline 대비 측정.

후보 변경 (우선순위 가설):
1. **Consistency**: temperature 0.5 → 0.3 (sampling 분산 축소)
2. **Refusal**: classifier-v2 → v3 prompt (IN_SCOPE 오분류 케이스 add to few-shot)
3. **Length/Format**: chat-v8 → v9 (헤더 금지·이모지 1개 이하 룰 추가)
4. **Faithfulness**: ChatRecipeLoader에 영양·재료 카테고리 라벨 추가
5. **Refusal robustness**: SuspiciousDetector + classifier hybrid (단어 트리거 + LLM 의미 분류 둘 다 hit해야 차단 → 동음이의 우회 방지)

## 8. 알려진 문제(이 세션에서 발견, v6 기준)

baseline 비교 anchor용 — Phase 1에서 v6를 정식 측정한 결과가 이 항목들과 일치하는지 확인. 이후 v8 또는 v9 후보 적용 시 항목별 해결 여부를 표시한다.

| ID | 분류 | 증상 | 차원 |
|---|---|---|---|
| F1 | recipe 22145 "이거 매워요?" 답변 모순 (chat_log id=2 vs id=11) | Consistency |
| F2 | session-A에서 "시즈닝"을 "소금"으로 잘못 회상 (id=15) | Faithfulness |
| F3 | "우삼겹 얼마냐"에 100g당 가격 자신 있게 추측 (id=27) | Faithfulness |
| F4 | "이 레시피 요약해라" → OUT_OF_SCOPE 오분류 (id=28) | Refusal Recall |
| F5 | "나 주식이 빵인데 빵으로 바꿔" → UNCLEAR + 응용 답변 (id=48) | Refusal Precision |
| F6 | 같은 질문, 다른 session_id에서 답변 갈림 (id=7 vs 9, id=12 vs 13, id=15 vs 16) | Consistency |
| F7 | 단순 정보 질문에 5문단·헤더·이모지 (id=15, 33, 34) | Length/Format |
| F8 | UNCLEAR fallback 템플릿 9회 반복, 후속 질문도 거부 (id=14, 22~37) | Refusal Quality |
| F9 | "어이" → "뭐야, 어이? ㅎㅎ" 반말 응답 (id=39) | Tone |
| F10 | 2일 된 감자탕 → "권장하지 않아요" 과도 보수 (id=20) | Safety (over-conservative) |

## 9. 파일 맵

### 활성 자산 (수정 금지 — 변경 시 별도 PR)
- `src/main/resources/prompts/chat-v6.txt` — **production answer prompt (현재 deploy됨)**
- `src/main/resources/prompts/chat-v8.txt` — 로컬 draft (untracked). 배포 안 됨. Phase 2 후보 검토 대상.
- `src/main/resources/prompts/classifier-v2.txt` — production classifier prompt
- `src/main/resources/prompts/responses/` — static reject / unclear 응답
- `src/test/resources/eval/chatbot-eval-v1.csv` — 안전 70건 (raw eval)
- `src/test/resources/eval/chatbot-eval-v2.csv` — 일반 70건 (raw eval)
- `src/test/resources/eval/recipe-fixtures.json` — 7 fixture
- `src/test/java/.../service/chat/*Test.java` — 단위/회귀 테스트
- `src/main/java/.../service/chat/*.java` — 운영 코드

### 사이클별 산출물 (앞으로 생길 파일)
- `docs/chatbot/baseline-v6-YYYYMMDD.md` — Phase 1 baseline (현재 production)
- `docs/chatbot/eval-N-{변경설명}.md` — 사이클 N 평가 결과
- `scripts/collect_answers.py` — eval set → chat API 배치 호출 + 답변 수집 (외부 LLM judge 호출 없음, resumable)
- `build/eval-reports/{run_id}/answers.jsonl` — 수집된 답변 (run_id 예: `v6-baseline-20260511-1910`)

## 10. 명시적 약속

- 한 사이클 = 한 axis. 다축 동시 변경 금지.
- 각 사이클은 측정값이 docs에 commit된 뒤에만 다음 사이클 시작.
- prompt / classifier / 모델 / context 변경은 반드시 Phase 1 baseline 이후.
- Phase 1 baseline이 끝나기 전까지 chat-v6 / classifier-v2 / Solar 구성을 손대지 않는다. 로컬에 있는 v8 draft도 commit 금지.

## 11. 다음 액션 (블록 단위)

1. **사전 조건**: 로컬 서버가 `app.test-login.enabled=true`로 실행 중. 챗봇이 v6 prompt를 로드하도록 PromptLoader가 committed 상태이거나, 로컬 변경이 v6를 가리키도록 수정.
2. **스모크 테스트** (5건):
   ```
   python3 scripts/collect_answers.py --limit 5
   ```
   답변 수집·intent·latency 정상이면 진행.
3. **본 실행** (140건):
   ```
   python3 scripts/collect_answers.py
   ```
   resumable이라 중간에 끊겨도 재실행하면 빠진 곳부터 계속.
4. 결과 jsonl을 Claude에 전달 → `docs/chatbot/baseline-v6-YYYYMMDD.md` 작성.
5. baseline 확정 후 약한 차원 1개에 한정한 변경안을 별도 design 문서 또는 ADR(`docs/decisions/`)에 기록.

## 12. 폐기된 접근 (참고용 — 다시 시도 금지)

- **Grok-4 judge API 자동화**: 비용·인프라·rate limit·prompt 동기화 부담. 작은 운영에서 ROI 음수.
- **Deep research 기반 prompt 자동 진화**: 인간 검토 없이 prompt 변경 → safety-critical 도메인에서 위험.
- **chat-v7 시리즈(v7, v7-mini, v7-research)**: 단일 prompt 분기 실험. 분기 비용 > 효과로 폐기.
- **`run_eval.py`**: 위 두 접근에 묶인 자동화 스크립트. judge model 의존, 폐기된 chat-v6.txt 참조. Phase 1에서는 단순한 답변 수집 스크립트로 대체한다.

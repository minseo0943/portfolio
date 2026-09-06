# 유튜브 추출 동시성 용량 측정

## Summary

운영 ECS task(1 vCPU / **1.5 GiB**)를 로컬 Docker로 동일 제약 재현해 동시 추출 부하를 측정했다.
강제 동시 부하에서는 **15건 생존·20건 OOM kill**, 분산 투입에서는 **동시 진행 약 15건에서 OOM kill**을 확인했다. 메모리는 동시 5~10건에서도 이미 89~92%였다.
**결론: 1.5GiB 환경의 위험 구간은 동시 15~20건이며, 운영 안전 목표는 약 12건이다.** 현재 스레드풀(core 20 / max 50)은 위험 구간을 포함하므로 동시성을 늘려서는 안 된다.

## Problem

- 질문: 현재 1.5 GiB task에서 동시 추출을 더 늘릴 수 있나? 안전 동시성 상한은?
- 동기: 스레드풀 core 20이 허용하는 동시성이 메모리상 안전한지 미검증.

## Environment

| 항목 | 값 |
|---|---|
| 컨테이너 | `docker --memory=1.5g --memory-swap=1.5g --cpus=1` (운영 ECS task 동일) |
| JVM | `-Xms1024m -Xmx1024m` (운영 동일) |
| AI (step1/step2) | WireMock stub, `fixedDelay 8s`/call (실제 API·비용 0) |
| yt-dlp | 실제 호출 (`--skip-download`, 자막/메타만) |
| DB | 로컬 Docker MySQL 8.0.44, Hikari max 30 |
| 이미지 생성 | dummy key → graceful degrade(기본 이미지) |
| URL | probe-user50에서 자막 필터한 35개 |
| 인증 | test-login(admin) → 쿠키 accessToken |
| 측정 | `collect.sh`(docker stats MemPerc 1s 주기) + `k6`(per-vu-iterations 동시 N) |
| 기준 | OOM = 컨테이너 exit 137 / mem_pct = task 1.5GiB 대비(운영 MemoryUtilization 동일 의미) |

baseline: 추출 1건 = 약 35초(yt-dlp ~10s + WireMock AI 8s×2 + 저장).

## Results

| N | peak_mem% | completed | failed | 결과 |
|---:|---:|---:|---:|---|
| 5 | 89.37 | — | — | OK |
| 6 | 92.17 | 4 | 2 | OK |
| 8 | 89.49 | 6 | 2 | OK |
| 10 | 91.03 | 8 | 2 | OK |
| 15 | 96.68 | 13 | 2 | OK (임계 직전) |
| 20 | 95.43→ | 0 | 20 | **OOMKilled (exit 137)** |
| 30 | — | — | — | 측정 불가 (앱 다운) |

## 해석

- **메모리는 N=5~10에서 89~92%로 평탄**: JVM 힙이 `-Xmx1024m`(1GB) 상한에 막혀 GC로 유지되고, yt-dlp subprocess는 추출 앞 짧은 구간만 떠서 동시 겹침이 적기 때문. 컨테이너 메모리 ≈ 힙 1GB + 비힙 0.3GB + subprocess 소수 ≈ 90%.
- **N=15에서 96.68%, N=20에서 OOM kill**: 동시성이 임계를 넘자 (힙 풀 + subprocess 겹침 증가 + status 응답 적체) 메모리가 1.5GiB를 넘어 cgroup OOM killer 발동. 죽기 직전 status 응답 latency 0.1s→4s로 악화(GC 압박).
- **failed=2 일정**: URL 풀에 자막 없는 비한국 영상 2개가 섞여 Gemini multimodal fallback(WireMock 미적용)으로 실패. 측정 노이즈이며 메모리 결론에 영향 없음.

## 운영 근사 재측정 (분산 투입 + latency 보정)

per-vu(동시 강제)가 worst-case라는 지적에 따라, **constant-arrival-rate**(분당 RATE건 분산 도착) + WireMock delay를 8s→4.5s/call(deepseek-chat 추정)로 재측정. URL 풀 45개(수동 ko 자막).

| 도착률(분/건) | 동시 진행 추정 | peak_mem% | 결과 |
|---:|---:|---:|---|
| 10 | ~5 | 83.44 | 안전 |
| 20 | ~10 | 90.93 | 생존(아슬) |
| 30 | ~15 | 98.83 | **OOMKilled (137)** |

**핵심: 분산 투입도 동시 강제와 거의 동일.** 동시 진행 건수가 같으면 메모리도 같다(arrival~10 91% ≈ per-vu N=10 91%). 분산은 초기 버스트만 완화할 뿐, 정상상태 동시 진행 건수가 메모리를 결정. OOM 임계는 투입 방식 무관하게 **동시 진행 ~15건**.

→ 운영 안전 여부는 **실제 도착률**에 의존: 분당 ≤10건(현실적)이면 83% 평소 안전, 20건이면 91% 아슬, 30건이면 OOM. "20건에서 안 죽었다"는 천천히(분당 20 미만) 요청해 동시 진행이 적었기 때문이고, 같은 20건이 빠르게 몰리면 죽는다.

**남은 한계**: latency 4.5s는 추정(실측 키/운영값 필요), 운영 실제 도착률 미확보.

## Trade-offs / 한계

- **WireMock AI delay=8s/call 가정**: 실제 deepseek가 더 빠르면(예: 3~5s) 스레드 점유가 짧아 메모리 덜 누적 → 실제 OOM 임계 ↑. reasoning 모델(Grok)이면 더 느려 임계 ↓. 측정값은 8s 가정의 보수적 추정.
- **failed 2건이 부하를 약간 낮춤**: 전부 step1 성공 경로였다면 메모리가 더 높아 임계가 더 낮을 수 있음.
- **로컬 CPU ≠ 운영 t3 버스트**: 메모리/OOM 임계는 이식 가능(같은 1.5GiB·힙·subprocess), latency 절대값은 이식 불가.

## 결론 / 권고

- **현재 core 20 / max 50은 관찰된 OOM 위험 구간(동시 15~20건)을 포함한다.**
- 운영 미발생은 평소 동시 추출이 적기 때문(CloudWatch 평소 피크 75.6%)일 뿐, 버스트 시 컨테이너 다운 위험.
- **동시성을 늘리지 말 것.** 안전 목표를 약 12건으로 두고 core를 ~12로 하향하거나, yt-dlp/추출 단계를 세마포어로 동시 12건으로 제한해 메모리 피크를 안전선 아래로 고정.

## Follow-up

- 측정 하니스(`collect.sh`, k6 시나리오, URL 집합)는 비공개 서비스 레포에 보존되어 있다. 이 공개 저장소에는 운영 경로와 테스트 데이터 노출을 피하기 위해 결과 문서만 게시했다.
- WireMock delay를 실측 deepseek latency로 보정 후 재측정 → 임계 정밀화.
- N=16~19 세밀 측정으로 정확한 임계 확정.
- `recipeExtractionExecutor` 메트릭 NaN 수정 → 큐 깊이/거부 관측.
- 측정 URL을 한국어 자막만으로 정제 → failed=2 노이즈 제거.

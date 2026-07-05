# ADR-0001 Adopt Flyway for schema migrations

- Status: Accepted
- Date: 2026-04-14
- Owners: minseo0943

## Context

현재 프로젝트는 `spring.jpa.hibernate.ddl-auto=update`로 운영 중이다. 로컬/프로덕션 모두 동일. 엔티티 변경이 있으면 앱 기동 시 Hibernate가 자동 ALTER를 수행한다.

다음의 현실적 제약과 문제가 있다.

- **감사 추적 부재**: 프로덕션 DB의 "지금 스키마"가 어떻게 만들어졌는지 기록이 없다. git blame으로 엔티티 히스토리를 추적해야 하고, 수동으로 쳤던 ALTER/DROP은 남아있지 않다.
- **위험한 변경의 블라인드 실행**: 컬럼 길이 축소 같은 위험 ALTER도 엔티티 한 줄 수정만으로 프로덕션에 나간다. PR 리뷰에서 포착 불가.
- **update가 안 해주는 것이 많음**: 컬럼 삭제/이름 변경/타입 변경/백필/unique 제약 추가 등은 어차피 수동 SQL 필요. "편리함"이 상상에 그친다.
- **규칙 위배**: `.claude/rules/db-safety.md`는 스키마 변경을 Flyway migration으로 제한하고 `ddl-auto=update` 의존을 금지한다.
- **이번 배포 요구**: 기능 ⑤의 `UNIQUE (origin_recipe_id, user_id)` 제약, 기능 ②의 백필 UPDATE 등은 `update`로는 자동 처리 불가.

## Decision Drivers

- 2인 백엔드 팀, 라이브 서비스, 약 2만 row 규모
- 이번 배포에서 어차피 수동 SQL이 필요한 변경이 포함됨
- 프로덕션 이력 추적과 PR 리뷰 가능성 확보
- 신규 환경 재현 가능성

## Considered Options

| Option | Pros | Cons | Why not chosen |
|---|---|---|---|
| **Flyway** | SQL-first, 파일명에 이력 기록, 리뷰 가능, 경량 Java 라이브러리 | version coordination (머지 시 순서 충돌 관리 필요), baseline 세팅 한 번 필요 | **chosen** |
| Liquibase | 풍부한 DSL, 데이터베이스 중립 XML/YAML 지원 | 2인 팀에 과한 추상화, SQL 외 DSL 학습 비용 | 복잡도 대비 이득 작음 |
| 기존 `ddl-auto: update` 유지 | 설정 변경 없음 | 감사 추적 0, 위험 ALTER 블라인드, 규칙 위배, 이번 배포 요구사항 미충족 | 근본 문제 미해결 |
| 수동 SQL + 문서 | 도구 도입 없음 | 실행 누락/재실행 위험, 환경 간 drift | 자동화 포기 = 사람 실수에 의존 |

## Decision

**Flyway를 모든 환경의 유일한 스키마 변경 수단으로 채택한다.**

초기 도입 설정:
- `baseline-on-migrate: true`, `baseline-version: 0` (기존 스키마를 V0로 인정)
- `ddl-auto: update` → **`none`** (`validate` 아님, 이유는 Consequences 참조)
- 파일 위치: `src/main/resources/db/migration/`
- 네이밍: `VYYYYMMDD_NNN__description.sql`

## Consequences

### 얻는 것
- 스키마 변경이 git 이력에 SQL 파일로 남음
- PR 단계에서 리뷰어가 SQL을 직접 검토 가능
- 새 환경 구축 시 Flyway가 처음부터 순서대로 적용해 동일 스키마 보장
- 이번 배포의 unique 제약·백필 UPDATE 같은 작업을 자연스럽게 수용

### 잃는 것 / 비용
- PR 머지 시 파일 버전 순서 조정 필요 (여러 개발자가 같은 날짜에 파일을 추가하면 `_001`, `_002` 충돌 관리)
- "엔티티 수정 = 끝"이 아니라 "엔티티 수정 + 해당 SQL 파일"이 쌍으로 들어가야 함 → 잊으면 `validate` 미도입 상태에서도 런타임 에러

### 왜 `validate`가 아니라 `none`인가
`ddl-auto=validate`는 스키마-엔티티 불일치 시 앱 기동을 막는 안전장치지만, 기존 `update` 환경에서 쌓인 drift(이름만 남은 잉여 컬럼, 길이 불일치 등)가 있을 경우 첫 배포 자체가 실패할 수 있다. 이번 배포는 `none`으로 조용히 넘기고, drift 탐지·정리는 **ADR 별도 후속 작업**으로 분리한다.

### 운영 영향
- 런타임 성능 영향 없음 (Flyway는 앱 기동 시 한 번만 실행)
- 빌드 크기 ~2MB 증가 (무시 가능)

## Validation / Evidence

- `.claude/rules/db-safety.md` — "스키마 변경은 Flyway migration으로만 수행한다"
- Spring Boot 3.4.x + Flyway 10.x 호환성 (flyway-mysql 별도 의존 필요)
- 이번 배포 SQL 3개(V20260414_001~003)는 모두 ADD 계열 비파괴 변경이라 초기 도입 위험이 낮음

## Follow-up

- drift 탐지: 프로덕션 스키마 덤프를 로컬에서 validate로 검증 (별도 PR)
- drift 정리 후 `ddl-auto: none` → `validate` 승격 (별도 PR)
- Flyway 파일 네이밍/리뷰 가이드를 `.claude/rules/db-safety.md` 또는 git-workflow.md에 한 줄 추가 검토

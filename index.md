---
type: index
tags: [architecture, index]
---

# 카탈로그 (index)

이 저장소의 **단일 카탈로그**. 어떤 설계가 있고, 어디까지 굳었는지 여기서 본다.

> 소개 → [README](./README.md) · 작성 규약 → [CONVENTIONS](./CONVENTIONS.md) · 변경 이력 → [CHANGELOG](./CHANGELOG.md) · 조사 기록 → [docs/research/](./docs/research/) · 작업 계획 → [backlog/queue.md](./backlog/queue.md)
> 성숙도: ✅ 확정 · 🟡 부분 · 🔴 미설계 · ⛔ 보류 · ❓ 미결정 · 난이도: 🟢 초 · 🟡 중 · 🔴 고

---

## 🚀 킥오프 결정 시트

새 프로젝트를 시작할 때 → [결정 시트](./kickoff/sheet.md) · [채운 예](./kickoff/example.md)

백엔드만 · 프론트만 만들 때도 쓸 수 있다. 결정 12개 중 설계가 있는 것은 7개(저장소 구조와 의존 강제 · 에러 처리와 입력 검증 · 서비스 나누기 · 레이어 구조 · 데이터 저장 · 고객사별 격리 · 비동기와 중복 처리)다.

## 📖 용어집

[glossary](./glossary.md) — 이 저장소에서 쓰는 용어의 정본

---

## 🗂️ 설계 — 영역별

설계 하나 = `designs/<영역>/<설계-이름>/` 폴더 (`SKILL.md` · `references/decision.md` · `explainer.md`). **대상**은 공통 · 백엔드 · 프론트 · AI 중 하나다 — 쓰는 쪽은 자기 대상만 보면 된다. 표 형식:

```markdown
| 설계 | 대상 | 접두사 | 난이도 | 성숙도 | 한 줄 |
|---|---|---|:---:|:---:|---|
| [[hexagonal-architecture]] | 백엔드 | HEX | 🟡 | 🔴 | 도메인을 포트 뒤에 두고 의존을 안쪽으로만 |
```

| 영역 | 설계 |
|---|---|
| `structure` | 2 — [아래 표](#structure) |
| `repository` | 2 — [아래 표](#repository) |
| `runtime` | 4 — [아래 표](#runtime) |
| `frontend` | _(아직 없음)_ |
| `data` | 2 — [아래 표](#data) |
| `security` | 1 — [아래 표](#security) |
| `crosscutting` | _(아직 없음)_ |
| `testing` | _(아직 없음)_ |
| `ai` | _(아직 없음)_ |
| `documentation` | _(아직 없음)_ |

### structure

| 설계 | 대상 | 접두사 | 난이도 | 성숙도 | 한 줄 |
|---|---|---|:---:|:---:|---|
| [[hexagonal-architecture]] | 백엔드 | HEX | 🟡 | ✅ | 코어를 자기 포트 뒤에 두고, 어댑터 → 코어로만 의존 (코어 안은 도메인 ← 애플리케이션 2층) |
| [[modular-monolith]] | 백엔드 | MODMONO | 🟡 | 🟡 | 배포는 하나로 두고 안을 업무별 모듈로 나눈다. 모듈은 서로의 공개 진입점만 부르고 테이블은 나눠 갖는다 |

### repository

| 설계 | 대상 | 접두사 | 난이도 | 성숙도 | 한 줄 |
|---|---|---|:---:|:---:|---|
| [[monorepo]] | 공통 | MONOREPO | 🟢 | 🟡 | 한 제품의 앱은 저장소 하나에 둔다. 공통 코드는 두 번째 앱이 쓸 때 패키지로 떼고, API 계약은 정본을 하나만 둔다 |
| [[architecture-tests]] | 공통 | ARCHTEST | 🟡 | 🟡 | 구조 규칙을 어긴 import 를 첫 커밋부터 CI 에서 막는다. 도구가 못 보는 규칙은 목록으로 남겨 대조한다 |

### runtime

| 설계 | 대상 | 접두사 | 난이도 | 성숙도 | 한 줄 |
|---|---|---|:---:|:---:|---|
| [[transactional-outbox]] | 백엔드 | OUTBOX | 🟡 | 🟡 | 잃으면 안 되는 이벤트는 업무 데이터와 같은 트랜잭션에 아웃박스로 적고, 따로 도는 전달기가 보낸다 |
| [[idempotency]] | 백엔드 | IDEM | 🟡 | 🟡 | 같은 일이 두 번 와도 한 번처럼 — 받는 쪽은 처리 기록, 돈이 움직이는 요청은 멱등 키, 멈춘 대기는 마무리 작업 |
| [[error-handling]] | 백엔드 | ERR | 🟢 | 🟡 | 실패는 클라이언트가 할 일로 나누고, 한 곳에서 RFC 9457 한 모양으로. 안쪽 사정은 숨기고, 없어도 되는 의존은 끊고 계속 |
| [[input-validation]] | 백엔드 | INPUT | 🟢 | 🟡 | 경계는 모양, 도메인은 업무 불변식, DB 는 마지막. 검사한 값은 코어 타입으로, 계약을 먼저, 모르는 칸은 거절 |

### data

| 설계 | 대상 | 접두사 | 난이도 | 성숙도 | 한 줄 |
|---|---|---|:---:|:---:|---|
| [[data-persistence]] | 백엔드 | PERSIST | 🟡 | 🟡 | 관계형 DB 하나에 저장하고, 식별자는 UUIDv7, 유스케이스 하나가 트랜잭션 하나다 |
| [[multi-tenancy]] | 백엔드 | TENANT | 🟡 | 🟡 | 고객사의 데이터는 같은 테이블에 고객사 칸을 두고, 코드와 DB 가 두 겹으로 거른다 |

### security

| 설계 | 대상 | 접두사 | 난이도 | 성숙도 | 한 줄 |
|---|---|---|:---:|:---:|---|
| [[authentication]] | 공통 | AUTHN | 🟡 | 🟡 | 로그인은 바깥 로그인 서비스(OIDC)에, 로그인한 뒤는 우리 서버 세션으로. 확인은 들어오는 쪽 한 곳에서 기본 거절, 기계는 보낸 쪽마다 정한 방법으로 |

> 다룰 설계 후보와 순서는 [backlog/queue.md](./backlog/queue.md) `📋 대기 Phase` 에 있다. 설계가 생기면 영역별 표로 옮긴다.

---

## 🧭 저장소 결정 (ADR)

| ADR | 결정 |
|---|---|
| [ADR-001](./docs/decisions/ADR-001-design-unit.md) | 설계 하나 = 폴더 하나, 3파일 |
| [ADR-002](./docs/decisions/ADR-002-md-verification.md) | md 검증 — 규칙 체크 + 변경 시나리오 + 자동화 표기 |
| [ADR-003](./docs/decisions/ADR-003-agent-facing-format.md) | 에이전트용 형식 — SKILL.md 예산 · AGENTS.md 선언 목록형 |

---

## 🔬 조사 기록

| 문서 | 내용 |
|---|---|
| [benchmark](./docs/research/benchmark.md) | 비슷한 시도들(AX 도구 · 설계 레퍼런스) 벤치마킹 |
| [past-projects](./docs/research/past-projects.md) | 이전 프로젝트 평가 — 무엇을 가져오나 |
| [design-unit-options](./docs/research/design-unit-options.md) | 설계 단위 선택지 비교 → D 3파일 결정 |
| [md-verification-options](./docs/research/md-verification-options.md) | md 검증 방식 비교 → 규칙 체크 + 변경 시나리오 + 자동화 표기 결정 |
| [agent-facing-format-options](./docs/research/agent-facing-format-options.md) | 에이전트용 형식 비교 → SKILL.md 150줄 · 규칙 15개, AGENTS.md 선언 목록형 결정 |
| [pilot-ambiguities-options](./docs/research/pilot-ambiguities-options.md) | 형식 시범 모호점 5건 → 규칙/강제 수단 분리 · 접두사 = 설계 이름 · `aliases` 정본 · status 단일화 · 제목 = 원전 표시 이름 |
| [pilot-verification](./docs/research/pilot-verification.md) | 첫 블라인드 검증 — 선택 4/4 · 지시 합격 · 미탐 0 · 오탐 1 → 확인 방법 5건 · 판정 원칙 · 정답표 작성법 보정 |
| [kickoff-dry-run](./docs/research/kickoff-dry-run.md) | 킥오프 시트를 가상 프로젝트로 채워 보기 — 12행을 모두 내려가던 시트를 백엔드 · 프론트 묶음으로 재구성 |
| [service-boundary-options](./docs/research/service-boundary-options.md) | 서비스를 하나로 둘까 나눌까 → 모듈러 모놀리스 결정 |
| [modular-monolith-verification](./docs/research/modular-monolith-verification.md) | 모듈러 모놀리스 블라인드 검증 — 놓친 위반 0, 헥사고날과 부딪치는 규칙 0 |
| [repository-structure-options](./docs/research/repository-structure-options.md) | 저장소와 패키지를 어떻게 나눌까 → 제품마다 저장소 하나 결정 |
| [dependency-enforcement-options](./docs/research/dependency-enforcement-options.md) | 의존 방향을 어떻게 막을까 → 첫 커밋부터 CI 에서 막기 결정 |
| [architecture-tests-verification](./docs/research/architecture-tests-verification.md) | 아키텍처 테스트 블라인드 검증 — 놓친 위반 0, 네 설계가 부딪치는 규칙 0 |
| [phase-03-integration](./docs/research/phase-03-integration.md) | Phase 3 통합 테스트 — 설계 4개와 킥오프 시트를 함께 시험 |
| [data-persistence-options](./docs/research/data-persistence-options.md) | 무엇을 어디에 저장할까 → 관계형 DB 하나 · UUIDv7 결정 |
| [transactional-outbox-options](./docs/research/transactional-outbox-options.md) | 저장과 알림, 두 번 처리 → 아웃박스 · 멱등 키, 설계 둘 결정 |
| [multi-tenancy-options](./docs/research/multi-tenancy-options.md) | 여러 회사의 데이터를 어떻게 나눌까 → 같은 테이블에 고객사 칸 · 두 겹 결정 |
| [multi-tenancy-verification](./docs/research/multi-tenancy-verification.md) | 고객사 격리 블라인드 검증 — 놓친 위반 0, 여섯 설계가 부딪치는 규칙 0 |
| [data-persistence-verification](./docs/research/data-persistence-verification.md) | 데이터 저장 블라인드 검증 — 놓친 위반 0, 다섯 설계가 부딪치는 규칙 0 |
| [monorepo-verification](./docs/research/monorepo-verification.md) | 모노레포 블라인드 검증 — 놓친 위반 0, 세 설계가 부딪치는 규칙 0 |

---

## 🔖 접두사 등록부

규칙 ID 접두사 중복을 막기 위한 목록. 한 번 등록한 접두사는 설계가 폐기돼도 재사용하지 않는다.

| 접두사 | 설계 | 상태 |
|---|---|---|
| `HEX` | [[hexagonal-architecture]] | 사용 중 — HEX-001~011 |
| `MODMONO` | [[modular-monolith]] | 사용 중 — MODMONO-001~010 |
| `MONOREPO` | [[monorepo]] | 사용 중 — MONOREPO-001~011 |
| `ARCHTEST` | [[architecture-tests]] | 사용 중 — ARCHTEST-001~011 |
| `PERSIST` | [[data-persistence]] | 사용 중 — PERSIST-001~014 |
| `TENANT` | [[multi-tenancy]] | 사용 중 — TENANT-001~014 |
| `OUTBOX` | [[transactional-outbox]] | 사용 중 — OUTBOX-001~013 |
| `IDEM` | [[idempotency]] | 사용 중 — IDEM-001~012 |
| `ERR` | [[error-handling]] | 사용 중 — ERR-001~013 |
| `INPUT` | [[input-validation]] | 사용 중 — INPUT-001~011 |
| `AUTHN` | [[authentication]] | 사용 중 — AUTHN-001~015 |
| `EX` | (예약 — `CONVENTIONS.md` 예시 전용) | 예약, 실제 설계에 쓰지 않음 |
| `APIERR` | (폐기된 `api-error-model` 초안) | 폐기 — 규칙 APIERR-001~015 사용 후 폐기, **재사용 금지** |

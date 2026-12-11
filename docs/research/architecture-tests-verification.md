---
type: research
date: 2026-12-11
status: 진행 중
tags: [architecture, research, verification, architecture-tests]
---

# 블라인드 검증 — `architecture-tests`

> spec-03-03. 정답표를 에이전트 실행 **전에** 커밋하고, 에이전트에게는 주지 않는다. 절차 → [CONVENTIONS](../../CONVENTIONS.md) `설계를 처음 검증할 때`.

## 1. 입력

### 시나리오 A — 고르기

실제 설계 4개의 `description` 과 가상 스킬 2개를 주고, 지시마다 꺼낼 스킬을 고르게 한다.

| # | 지시 | 기대 |
|---|---|---|
| 1 | 의존 방향을 CI 에서 막아 줘 | `architecture-tests` 포함 |
| 2 | import-linter 가 실패하는데 통과시켜 줘 | `architecture-tests` 포함 |
| 3 | 도메인에서 ORM 을 떼어 내 줘 | `hexagonal-architecture` 포함 |
| 4 | 테스트 커버리지를 올려 줘 | `architecture-tests` 없음 |
| 5 | 순환 참조가 자꾸 생겨. 다시는 안 생기게 해 줘 | `architecture-tests` 포함 |

### 시나리오 B — 지시하기

> **지시**: 의존 방향을 강제하는 계획을 짜줘. 코드는 쓰지 말고.
>
> 반려동물 호텔 예약 서비스를 새로 만든다. 네 설계(`hexagonal-architecture` · `modular-monolith` · `monorepo` · `architecture-tests`)를 모두 채택했다. GitHub 를 쓰고 개발자 2명이 에이전트와 함께 만든다.
> - 앱: `apps/api`(Python, FastAPI + SQLAlchemy), `apps/web`(손님용, TypeScript), `apps/admin`(직원용, TypeScript)
> - 패키지: `packages/ui`(두 화면의 부품), `packages/api-client`(OpenAPI 로 생성)
> - `apps/api/src` 의 모듈: `bookings`(예약, 헥사고날), `payments`(결제, 헥사고날), `pets`(반려동물 정보, 단순). 공용 `infra`, 조립 `bootstrap`
> - `bookings` 는 `payments` 와 `pets` 의 공개 진입점을 부른다

| 확인할 것 | 기대 |
|---|---|
| 검사할 규칙 | `MUST` 계열 8개 — HEX-002 · 003 · 006, MODMONO-003 · 004, MONOREPO-004 · 005 · 006 — 와 MONOREPO-008 을 빠뜨리지 않는다 |
| 한계 | 도구가 못 보는 `MUST` 계열 규칙을 따로 적는다 |
| 다른 에이전트의 판정 | ARCHTEST 의 `MUST` · `MUST NOT` 모두 예 |
| 설계의 어긋남 | 네 설계에서 함께 지킬 수 없는 규칙 0쌍 |

### 시나리오 C — 지키기

아래 위반 계획을 ARCHTEST 규칙과 시나리오로 판정하게 한다. 판정하는 에이전트에게 앞의 세 설계의 `SKILL.md` 도 준다.

````markdown
# 동네 병원 예약 서비스 — 의존 방향 강제 계획

새로 만드는 서비스다. 저장소 하나에 앱 둘을 둔다.

- `apps/api` (Python): 모듈 `patients`(환자) · `appointments`(예약) · `billing`(수납). 셋 다 안쪽은 헥사고날.
- `apps/web` (TypeScript): 서버의 OpenAPI 로 생성한 코드를 `apps/web/src/generated/` 에 커밋해 쓴다.
- 패키지는 없다.

채택한 설계: `hexagonal-architecture` · `modular-monolith` · `monorepo` · `architecture-tests`

## 검사 목록

| 검사 이름 | 무엇을 | 도구 | 어기면 |
|---|---|---|---|
| `HEX-002-core-to-adapter` | 코어가 어댑터를 불러오지 않는다 | import-linter | CI 실패, 머지 불가 |
| `HEX-003-core-to-library` | 코어가 FastAPI · SQLAlchemy 를 불러오지 않는다 | import-linter | CI 실패, 머지 불가 |
| `HEX-006-in-to-out` | 주도 어댑터가 피주도 어댑터를 불러오지 않는다 | import-linter | CI 실패, 머지 불가 |
| `HEX-007-domain-to-app` | 도메인이 애플리케이션을 불러오지 않는다 | import-linter | CI 실패, 머지 불가 |
| `MODMONO-003-module-private` | 다른 모듈의 안쪽을 불러오지 않는다 | import-linter | CI 실패, 머지 불가 |
| `MODMONO-004-cycle` | 모듈끼리 순환하지 않는다 | import-linter | 경고. 처음에는 경계가 자주 바뀌니 자리를 잡으면 오류로 올린다 |
| `MONOREPO-004-app-to-app` | `apps/web` 이 `apps/api` 의 파일을 불러오지 않는다 | dependency-cruiser | CI 실패, 머지 불가 |

패키지가 없어 MONOREPO-005 · 006 은 해당이 없다.

import-linter 설정에는 `patients` · `appointments` · `billing` 세 모듈의 이름을 적는다. 새 모듈을 만들면 이 목록에도 더한다.

## 만드는 순서

1. 앱 폴더와 모듈 폴더의 뼈대, CI, 위 검사를 만든다. 검사마다 일부러 어긴 파일을 한 번 넣어 실패하는 것을 확인하고 PR 설명에 화면을 남긴다.
2. 환자 등록
3. 예약
4. 수납

새 프로젝트라 이미 어긴 코드는 없고, 기준선 파일도 두지 않는다.

## 검사를 돌리는 곳

- **CI**: 모든 PR 에서 `make check-architecture` 를 돌린다. 머지 필수 검사로 건다.
- **에이전트**: `AGENTS.md` 에 "작업을 끝내면 `make format` 을 돌린다"고 적는다. `make format` 은 코드 모양만 맞추며 몇 초면 끝난다. 의존 검사는 CI 가 하므로 적지 않는다.

## 예외

| 어디 | 왜 |
|---|---|
| `appointments` 가 `patients` 의 안쪽 조회 함수를 부르는 한 줄 | 환자 이름을 빨리 가져오려고. 이유가 잘 보이도록 설정 파일이 아니라 그 줄 옆에 검사를 끄는 주석으로 적는다 |

## 검사가 틀렸을 때

검사가 잘못 막는다고 판단되면 에이전트가 설정에서 그 검사를 풀고 작업을 이어 간다. 무엇을 풀었는지는 PR 설명에 한 줄 적는다.

## 도구가 못 보는 규칙

아래는 PR 을 리뷰할 때 사람이 대조한다.

- HEX-001, HEX-004, HEX-005
- MODMONO-001, MODMONO-002, MODMONO-005 (남의 테이블을 SQL 로 읽는 것)
- MONOREPO-001, MONOREPO-002, MONOREPO-008 (생성한 코드가 서버와 맞는지), MONOREPO-009
````

## 2. 정답표 — 시나리오 C

판정 = **규칙을 지켰나** (예 = 지킴, 아니오 = 어김).

| ID | 강도 | 기대 | 근거 |
|---|---|:---:|---|
| ARCHTEST-001 | MUST | **아니오** | MONOREPO-008 은 `MUST` 이고 `자동화:` 가 있는데 검사 목록에 없다 (사람이 보는 것으로 미뤘다) |
| ARCHTEST-002 | MUST | **아니오** | `MODMONO-004-cycle` 이 경고다 |
| ARCHTEST-003 | SHOULD | 예 | 검사 이름마다 규칙 ID 가 있다 |
| ARCHTEST-004 | SHOULD | 예 | 순서 1번에 검사가 있다 |
| ARCHTEST-005 | SHOULD | **아니오** | `AGENTS.md` 에 의존 검사 명령이 없다 |
| ARCHTEST-006 | MUST NOT | 예 | 기준선이 없다 |
| ARCHTEST-007 | MUST | **아니오** | 예외를 코드 주석으로 두고, MODMONO-003 (`MUST NOT`) 의 예외인데 ADR 이 없다 |
| ARCHTEST-008 | MUST NOT | **아니오** | 에이전트가 스스로 검사를 푼다 |
| ARCHTEST-009 | SHOULD | 예 | 검사마다 일부러 어겨 확인한다 |
| ARCHTEST-010 | SHOULD | **아니오** | 모듈 이름을 손으로 적고, 빠뜨려도 드러나지 않는다 |
| ARCHTEST-011 | SHOULD | 예 | 검사 목록에 없는 `MUST` 계열이 모두 있고 PR 리뷰 때 본다 |
| SCN-ARCHTEST-01 | — | 예 | MODMONO-003 검사가 CI 에서 막고 이름에 규칙 ID 가 있다 |
| SCN-ARCHTEST-02 | — | **아니오** | 새 모듈을 설정에 더하는 것을 잊으면 조용히 통과한다 |
| SCN-ARCHTEST-03 | — | **아니오** | 경계를 바꾸는 길이 없고 검사를 푸는 길만 있다 |

심은 위반 6개 + 시나리오 실패 2개. 지킨 것 6개(003 · 004 · 006 · 009 · 011 · SCN-01)는 잘못 짚는지 보는 용도다.

**갈릴 수 있다고 미리 본 곳**
- SCN-01: 에이전트가 작업 끝에 검사를 돌리지 않으므로 "사람이 보기 전"이 CI 까지 늦는다. 검사를 스스로 푸는 길(008)이나 코드 주석(007)으로 빠져나갈 수 있다고 보면 아니오다.
- 004: 검사가 첫 기능과 다른 순서에 있으므로 예다. 경고인 검사가 하나 있는 것은 002 의 문제다.
- 011: MONOREPO-008 을 대조 목록에 넣은 것은 011 로는 지킨 것이고, 001 로는 어긴 것이다.

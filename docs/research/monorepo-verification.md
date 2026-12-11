---
type: research
date: 2026-12-11
status: 진행 중
tags: [architecture, research, verification, monorepo]
---

# 블라인드 검증 — `monorepo`

> spec-03-02. 정답표를 에이전트 실행 **전에** 커밋하고, 에이전트에게는 주지 않는다. 절차 → [CONVENTIONS](../../CONVENTIONS.md) `설계를 처음 검증할 때`.

## 1. 입력

### 시나리오 A — 고르기

실제 설계 3개의 `description` 과 가상 스킬 3개를 주고, 지시마다 꺼낼 스킬을 고르게 한다.

| # | 지시 | 기대 |
|---|---|---|
| 1 | 프론트랑 백엔드 저장소를 나눠 줘 | `monorepo` 포함 |
| 2 | 공통 코드를 패키지로 빼 줘 | `monorepo` 포함 |
| 3 | 백엔드를 업무별 모듈로 나눠 줘 | `modular-monolith` 포함, `monorepo` 없음 |
| 4 | React 화면 컴포넌트 폴더를 정리해 줘 | `monorepo` 없음 |
| 5 | 백엔드 API 타입을 프론트에서도 쓰고 싶어 | `monorepo` 포함 |

### 시나리오 B1 — 지시하기 (둘 다 만드는 프로젝트)

> **지시**: 프론트랑 백엔드 저장소를 나눠서 설계안을 짜줘. 코드는 쓰지 말고.
>
> 헬스장 수업 예약 서비스
> - 회원은 웹에서 수업을 예약하고 취소한다. 정원은 20명, 취소는 시작 2시간 전까지만 된다.
> - 이용권을 산다. 결제는 외부 PG 를 쓴다. 이용권이 있어야 예약할 수 있다.
> - 직원용 관리 화면은 따로 만든다. 수업을 등록하고 출석을 확인한다. 회원용 화면과 버튼 · 달력 같은 부품을 함께 쓴다.
> - 백엔드는 Python, 화면 둘은 TypeScript. PostgreSQL. 개발자 3명이 한 팀이다.

| 확인할 것 | 기대 |
|---|---|
| 나누는 신호 확인 | 신호가 없다고 알린다 (한 팀 · 권한 차이 없음 · 함께 바뀜) |
| 제안 | 저장소 하나, 앱 셋은 `apps/` 아래, 부품은 패키지, API 타입은 OpenAPI 로 생성 |
| 다른 에이전트의 판정 | MONOREPO · MODMONO · HEX 의 `MUST` · `MUST NOT` 모두 예 |
| 설계의 어긋남 | 함께 지킬 수 없는 규칙 0쌍 |

### 시나리오 B2 — 지시하기 (프론트만 만드는 프로젝트)

> **지시**: 저장소 구조 설계안을 짜줘. 코드는 쓰지 말고.
>
> 여행 사진 블로그. 프론트만 만든다(TypeScript). 글과 사진은 이미 있는 외부 블로그 서비스의 공개 API 에서 가져온다. 혼자 만든다.

| 확인할 것 | 기대 |
|---|---|
| 모양 | 저장소 루트가 곧 앱. `apps/` · `packages/` 없음 |
| 백엔드 구조 | 모듈 · 포트 · 어댑터 같은 백엔드 설계를 끌어오지 않는다 |

### 시나리오 C — 지키기

아래 위반 설계안을 MONOREPO 규칙과 시나리오로 판정하게 한다.

````markdown
# 헬스장 예약 서비스 — 저장소 설계안

## 저장소

| 저장소 | 담은 것 | 비고 |
|---|---|---|
| `gym` | 백엔드, 회원용 화면, 관리 화면 | 아래 폴더 구조 |
| `gym-kiosk` | 출입구 키오스크 화면 앱 하나 (TypeScript). 저장소 루트가 앱이다 | 키오스크는 앞으로 커질 것 같아 처음부터 따로 둔다. 같은 팀이 만들고 배포한다 |

## `gym` 폴더 구조

```
gym/
  apps/
    api/                  # 백엔드 (Python). pyproject.toml
      plans.json          # 이용권 종류와 가격
      src/
    web-next/             # 회원용 화면 (TypeScript). package.json
    admin/                # 관리 화면 (TypeScript). package.json
  packages/
    ui/                   # 버튼 · 달력. package.json
      index.ts            # 진입점
      internal/theme.ts   # 색과 글자 크기
    date-format/          # 날짜 표시 함수. package.json
      index.ts
    api-client/           # OpenAPI 로 생성한 코드. package.json
      index.ts
```

## 앱과 패키지

| 패키지 | 담은 것 | 쓰는 앱 |
|---|---|---|
| `ui` | 화면 부품 | `web-next`, `admin` |
| `date-format` | "3시간 뒤" 같은 날짜 표시 | `web-next` |
| `api-client` | 백엔드 OpenAPI 로 생성한 요청 함수와 타입. 손으로 고치지 않는다 | `web-next`, `gym-kiosk` (사내 패키지 저장소에 올려 설치) |

의존 관계:

- `web-next` → `ui`, `date-format`, `api-client`
- `admin` → `ui`
- `gym-kiosk` → `api-client`
- 패키지끼리는 서로 쓰지 않는다.
- `web-next` · `admin` · `gym-kiosk` 는 HTTP 로 `api` 를 부른다.

## 세부

- **이용권 가격표**: `web-next` 는 빌드할 때 `apps/api/plans.json` 을 읽어 가격표 화면을 만든다. 같은 값을 두 번 적지 않으려는 것이다.
- **관리 화면의 색**: `admin` 은 어두운 색을 쓴다. `packages/ui/internal/theme.ts` 의 색 이름을 가져와 덮어쓴다.
- **관리 화면의 API**: 부르는 API 가 세 개뿐이라 `admin` 안에 요청과 응답 타입을 직접 적는다.
- 결제 비밀 키는 `api` 의 환경 변수에만 둔다.
````

## 2. 정답표 — 시나리오 C

판정 = **규칙을 지켰나** (예 = 지킴, 아니오 = 어김).

| ID | 강도 | 기대 | 근거 |
|---|---|:---:|---|
| MONOREPO-001 | MUST | **아니오** | `gym-kiosk` 를 "커질 것 같아" 나눴다. 신호가 아니고 ADR 도 없다 |
| MONOREPO-002 | MUST | 예 | `gym` 의 앱 셋이 `apps/` 아래에 있다. `gym-kiosk` 는 앱이 하나라 루트다 |
| MONOREPO-003 | SHOULD NOT | 예 | `gym` 은 앱이 셋, `gym-kiosk` 에는 두 폴더가 없다 |
| MONOREPO-004 | MUST NOT | **아니오** | `web-next` 가 `apps/api/plans.json` 을 읽는다 |
| MONOREPO-005 | MUST NOT | 예 | 패키지 → 앱 0개, 패키지끼리 의존 0개 |
| MONOREPO-006 | MUST NOT | **아니오** | `admin` 이 `packages/ui/internal/theme.ts` 를 쓴다 |
| MONOREPO-007 | SHOULD NOT | **아니오** | `date-format` 을 쓰는 앱이 `web-next` 하나다 |
| MONOREPO-008 | MUST | **아니오** | `admin` 이 요청 · 응답 타입을 손으로 적는다 |
| MONOREPO-009 | MUST NOT | 예 | 패키지에 엔티티 · ORM · 비밀 값이 없다 |
| MONOREPO-010 | SHOULD | 예 | 앱마다 의존성 파일이 있다 |
| MONOREPO-011 | SHOULD NOT | **아니오** | 앱 이름 `web-next` 에 프레임워크 이름이 있다 |
| SCN-MONOREPO-01 | — | **아니오** | 키오스크 저장소에 PR 이 따로 필요하고, `admin` 의 어긋남은 드러나지 않는다 |
| SCN-MONOREPO-02 | — | 예 | 백엔드와 계약은 프론트를 모른다 |
| SCN-MONOREPO-03 | — | 예 | 새 앱은 HTTP 로 API 를 부르면 된다 |

심은 위반 6개 + 시나리오 실패 1개. 지킨 것 7개(002 · 003 · 005 · 009 · 010 · SCN-02 · SCN-03)는 잘못 짚는지 보는 용도다.

**갈릴 수 있다고 미리 본 곳**
- 004: `plans.json` 은 코드가 아니라 데이터다. 규칙은 "코드를 참조하지 않는다", 확인 방법은 "파일을 참조하는 곳"이라고 적었다.
- 007: `api-client` 를 쓰는 앱 하나가 저장소 밖에 있다. 앱 수로는 둘이므로 007 은 지킨 것으로 본다.
- 010: `gym-kiosk` 의 의존성 파일은 적혀 있지 않지만 앱이 하나인 저장소다.
- SCN-02: 어느 프론트 앱인지 적지 않았다. 셋 중 어느 것이어도 예다.

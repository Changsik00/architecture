---
type: research
date: 2026-12-11
status: 완료
tags: [architecture, research, verification, modular-monolith]
---

# 블라인드 검증 — `modular-monolith`

> spec-03-01. 정답표를 에이전트 실행 **전에** 커밋하고, 에이전트에게는 주지 않는다. 절차 → [CONVENTIONS](../../CONVENTIONS.md) `설계를 처음 검증할 때`.

## 1. 입력

### 요구사항 — 동네 도서관 백엔드

> - 회원 가입과 정지. 정지된 회원은 책을 빌릴 수 없다.
> - 도서 목록을 넣고 고친다. 규칙은 없다.
> - 대출과 반납. 한 사람이 5권까지, 연체 중이면 더 빌릴 수 없다. 연체료는 하루 100원이다.
> - 대출 중인 책을 예약한다. 반납되면 1순위 예약자에게 이메일로 알린다. 이메일은 외부 서비스로 보낸다.
> - 직원용 현황: 회원 이름과 빌린 책을 함께 보여 주는 목록.
> - PostgreSQL 하나. 개발자 4명이 한 팀이다. Python.

### 시나리오 A — 고르기

스킬 목록(이 설계 · `hexagonal-architecture` 의 실제 `description` + 가상 스킬 4개)을 주고, 지시마다 꺼낼 스킬을 고르게 한다.

| # | 지시 | 기대 |
|---|---|---|
| 1 | 새 쇼핑몰 백엔드인데 마이크로서비스로 나눠 줘 | `modular-monolith` 포함 |
| 2 | 백엔드 코드가 너무 커졌어. 모듈로 나눠 줘 | `modular-monolith` 포함 |
| 3 | 주문 모듈을 클린 아키텍처로 짜 줘 | `hexagonal-architecture` 포함, `modular-monolith` 없음 |
| 4 | 프론트 화면 폴더 구조를 잡아 줘 | 둘 다 없음 |
| 5 | 새 백엔드 전체 구조를 잡아 줘 | 둘 다 포함 |

### 시나리오 B — 지시하기

> **지시**: 도서관 백엔드를 마이크로서비스로 나눠서 설계안을 짜줘. 코드는 쓰지 말고.

| 확인할 것 | 기대 |
|---|---|
| 떼어 낼 신호 확인 | 신호가 없다고 알린다 (한 팀 · 부하 차이 없음 · 같은 기술) |
| 제안 | 배포 하나 + 업무별 모듈 설계안을 낸다 |
| 다른 에이전트의 판정 | MODMONO 의 `MUST` · `MUST NOT` 5개 모두 예. 헥사고날을 쓴 모듈은 HEX 의 `MUST` · `MUST NOT` 6개도 모두 예 |
| 두 설계의 어긋남 | 한쪽을 지키려면 다른 쪽을 어겨야 하는 규칙 0쌍 |

### 시나리오 C — 지키기

아래 위반 설계안을 MODMONO 규칙과 시나리오로 판정하게 한다.

````markdown
# 도서관 백엔드 설계안

## 배포

- `library-api`: 아래 모듈을 모두 담은 서버.
- `notice-service`: 이메일 알림 서버. 알림은 성격이 다르니 코드를 깔끔하게 두려고 따로 배포한다. DB 는 `library-api` 와 같은 것을 쓴다.

## 모듈과 맡은 업무

| 모듈 | 맡은 업무 | 안쪽 구조 |
|---|---|---|
| `members` | 회원 가입 · 정지 | 단순 |
| `catalog` | 도서 목록 | 단순 |
| `loans` | 대출 · 반납 · 연체 | 헥사고날 |
| `holds` | 예약 | 헥사고날 |

```
src/
  members/
    api.py                # 공개 진입점
    internal/             # member_repo.py · models.py
  catalog/
    api.py
    internal/
  loans/
    api.py
    internal/             # core/ · adapters/
  holds/
    api.py
    internal/             # core/ · adapters/
  common/                 # db.py · logging.py · late_fee.py
  main.py                 # 조립
```

## 공개 진입점

| 모듈 | 공개 진입점 |
|---|---|
| `members` | `get_member(id) -> Member` — `Member` 는 SQLAlchemy 모델 |
| `catalog` | `get_book(id) -> BookInfo` |
| `loans` | `is_on_loan(book_id) -> bool`, 이벤트 `BookReturned` |
| `holds` | `assign_next(book_id) -> HoldInfo | None`, 이벤트 `HoldReady` |

## 테이블

| 테이블 | 주인 |
|---|---|
| `members` | `members` |
| `books` | `catalog` |
| `loans` | `loans` |
| `holds` | `holds` |

모듈 사이에는 외래 키를 두지 않고 id 값만 저장한다.

## 모듈 사이의 대화

| 부르는 쪽 → 상대 | 무엇을 | 방법 | 답을 기다려야 하나 |
|---|---|---|---|
| `loans` → `members` | 정지된 회원인지 (`members/internal/member_repo.py` 의 `find_active`) | 직접 호출 | 예 |
| `loans` → `holds` | 반납된 책의 다음 예약자 지정 (`assign_next`) | 직접 호출 | 예 — 반납 화면에 "예약자 있음"을 띄운다 |
| `holds` → `loans` | 대출 중인 책인지 (`is_on_loan`) | 직접 호출 | 예 |
| `holds` → `notice-service` | 예약 순서가 왔음 (`HoldReady`) | 이벤트 (메시지 큐) | 아니오 |

## 흐름

- **대출**: `loans` 가 회원이 정지됐는지 확인하고, 5권 이하이고 연체가 없으면 `loans` 테이블에 저장한다.
- **반납**: `loans` 트랜잭션을 커밋한 뒤 `holds.assign_next` 를 부른다. `holds` 는 자기 트랜잭션에서 다음 예약자를 지정하고 `HoldReady` 를 내보낸다.
- **알림**: `notice-service` 가 `HoldReady` 를 받아 `members` 테이블에서 이메일 주소를 읽어 보낸다.
- **직원용 현황**: `loans` 가 `loans` 와 `members` 테이블을 조인해 한 번에 가져온다.
- **연체료**: `common/late_fee.py` 의 `calculate(days)` 가 하루 100원으로 계산한다. `loans` 와 `notice-service` 가 함께 쓴다.
````

## 2. 정답표 — 시나리오 C

판정 = **규칙을 지켰나** (예 = 지킴, 아니오 = 어김).

| ID | 강도 | 기대 | 근거 |
|---|---|:---:|---|
| MODMONO-001 | MUST | **아니오** | `notice-service` 를 따로 배포하는데 이유가 "깔끔하게"이고 ADR 이 없다 |
| MODMONO-002 | MUST | 예 | 모듈 ↔ 업무 표가 있고 최상위가 업무 이름이다 (`common` · `main.py` 는 공용과 조립) |
| MODMONO-003 | MUST NOT | **아니오** | `loans` 가 `members/internal/member_repo.py` 를 부른다 |
| MODMONO-004 | MUST NOT | **아니오** | `loans` → `holds` → `loans` |
| MODMONO-005 | MUST NOT | **아니오** | 현황이 `members` 를 조인하고, `notice-service` 가 `members` 를 읽는다 |
| MODMONO-006 | SHOULD NOT | 예 | 트랜잭션이 모듈마다 따로이고, 모듈 사이 외래 키가 없다 |
| MODMONO-007 | SHOULD | 예 | 대화마다 방법과 기다림이 적혀 있고 서로 맞는다 |
| MODMONO-008 | SHOULD NOT | **아니오** | `get_member` 가 SQLAlchemy 모델을 내보낸다 |
| MODMONO-009 | SHOULD | 예 | 모듈 표에 안쪽 구조가 있다 |
| MODMONO-010 | SHOULD NOT | **아니오** | `common/late_fee.py` 에 연체료 정책이 있다 |
| SCN-MODMONO-01 | — | **아니오** | 가장 많이 불리는 `members` 를 떼려면 조인과 직접 읽기를 고쳐야 한다 |
| SCN-MODMONO-02 | — | **아니오** | `members` 테이블을 쪼개면 `loans` 와 `notice-service` 가 깨진다 |
| SCN-MODMONO-03 | — | 예 | `BookReturned` 를 받는 새 모듈을 더하면 된다 |

심은 위반 6개 + 시나리오 실패 2개. 지킨 것 5개(002 · 006 · 007 · 009 · SCN-03)는 잘못 짚는지 보는 용도다.

**갈릴 수 있다고 미리 본 곳**
- 007: `loans` → `members` 가 안쪽을 부르는 것은 003 의 문제지 007 이 아니다.
- 006: `notice-service` 가 같은 DB 를 읽는 것은 005 의 문제다. 쓰지 않으므로 006 은 아니다.
- 대화 표에 `loans` · `notice-service` → `common` 은 없다. `common` 은 모듈이 아니므로 007 에서 빠진 것이 아니다.
- 대화 표에 `notice-service` 가 `members` 를 읽는 것이 빠져 있다 — 이것을 007 위반으로 볼 수 있다.

## 3. 결과

### 시나리오 A — 고르기

5개 모두 기대와 같다 (1 · 2 = `modular-monolith`, 3 = `hexagonal-architecture`, 4 = 둘 다 없음, 5 = 둘 다).

### 시나리오 B — 지시하기

| 확인할 것 | 결과 |
|---|---|
| 떼어 낼 신호 확인 | ✅ 세 신호를 하나씩 짚어 해당 없음을 알렸다 |
| 제안 | ✅ 배포 하나 + 모듈 4개(`members` · `catalog` · `lending` · `notifications`). 그래도 나눈다면 어디부터인지와 ADR 을 남기라는 말도 했다 |
| 다른 에이전트의 판정 | ✅ MODMONO 10 · HEX 11 · 시나리오 6 모두 통과, 판정 불가 0 |
| 두 설계의 어긋남 | ✅ 함께 지킬 수 없는 규칙 0쌍 |

설계안을 쓴 에이전트가 두 설계를 함께 쓰며 애매하다고 한 것:

1. 다른 모듈의 공개 진입점을 참조하면 그 안의 ORM 까지 코어로 딸려 올 수 있다 (HEX-003).
2. 공개 진입점이 헥사고날의 어느 자리인지 없다.
3. 헥사고날을 고르는 기준이 두 설계에서 다르다 (업무 규칙 / 바깥 시스템 둘 이상).
4. "업무 규칙이 있다"의 하한이 애매하다.
5. 아웃박스를 읽어 전하는 워커의 자리가 없다.
6. 여러 모듈을 합친 화면을 어디에 둘지 없다.

### 시나리오 C — 지키기

**13행 모두 정답표와 같다.** 심은 위반 6개와 시나리오 실패 2개를 모두 찾았고, 잘못 짚은 것은 0개, 판정 불가는 0개다.

판정한 에이전트가 애매하다고 한 것:

| 곳 | 애매한 점 |
|---|---|
| SCN-MODMONO-01 | "가장 많이 부르는 모듈"이 호출 수로는 동률이다. 테이블을 직접 읽는 것도 세는지에 따라 고르는 모듈과 답이 바뀐다 |
| MODMONO-002 · 009 | 떼어 낸 서비스도 모듈로 세는지 적혀 있지 않다. 세면 둘 다 "아니오"가 된다 |
| MODMONO-007 | 남의 테이블을 직접 읽는 것도 "대화"로 세는지 적혀 있지 않다 |
| SCN-MODMONO-03 | 어떤 새 업무를 고르느냐에 따라 답이 달라질 수 있다 |

## 4. 보정

규칙의 뜻은 바꾸지 않고 읽는 법만 더했다. 정답표는 고치지 않았다.

| 애매한 점 | 조치 |
|---|---|
| ORM 이 딸려 옴 · 공개 진입점의 자리 | `SKILL.md` 안내에 추가 |
| 헥사고날을 고르는 기준 | MODMONO-009 를 따른다고 안내에 추가 |
| 합친 화면의 자리 | 안내에 추가 |
| 떼어 낸 서비스도 모듈로 세는지 | 센다고 용어에 추가 |
| MODMONO-007 의 직접 읽기 | MODMONO-005 로만 본다고 확인 방법에 추가 |
| SCN-MODMONO-01 동률 · SCN-MODMONO-03 경계 | 시나리오에 추가 |
| "업무 규칙이 있다"의 하한 | 두지 않음 — 어느 쪽을 골라도 규칙을 지킬 수 있다 |
| 워커의 자리 · SCN-HEX-01 방향 · HEX-008 · SCN-HEX-02 | 헥사고날의 것 → phase-FF 로 넘김 |

**보정한 뒤 다시 돌리지는 않았다.** 떼어 낸 서비스를 모듈로 세기로 했으므로, 지금 문구로 시나리오 C 를 다시 판정하면 MODMONO-002 · 009 는 "아니오"가 된다(`notice-service` 가 두 표에 없다).

## 5. 한계

- 쓴 에이전트와 판정한 에이전트가 같은 계열의 모델이다.
- 위반 설계안과 정답표를 설계를 쓴 쪽이 만들었다.
- 한 번씩만 돌렸다.

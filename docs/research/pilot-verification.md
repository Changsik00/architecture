---
type: research
date: 2026-12-10
status: 진행 중
tags: [architecture, research, verification]
---

# 시범 검증 — `hexagonal-architecture` 블라인드 검증

> spec-02-02 검증 기록. README 의 두 목표 — **알고 지시하기**(설계 이름으로 지시하면 규칙대로 나온다) · **md 로 검증하기**(코드 없이 규칙 ID 로 판정한다) — 를 맥락 없는 에이전트로 처음 돌려 본다.

## 방법

| 시나리오 | 무엇을 보나 | 에이전트에게 주는 것 | 통과 조건 |
|---|---|---|---|
| **A. 선택** | `description` 만으로 이 설계가 꺼내지나 | 스킬 목록(`name` + `description` 6개) + 지시 4개 | 4/4 기대대로 |
| **B. 지시하기** | `SKILL.md` 만으로 규칙을 지키는 설계안이 나오나 | 설계 폴더 4파일 + 요구사항 + 지시 | 출력 = 설계안 A. 시나리오 C 에서 `MUST` 전부 예 |
| **C. 지키기** | 규칙 표로 같은 판정이 나오나 | `SKILL.md` · `references/scenarios.md` + 설계안 A · B | B: 미탐 0 · 오탐 0. A · B: 판정 불가 0 |

**블라인드 규칙**
- 이 문서의 정답표는 에이전트 실행 **전에** 커밋한다 (git 이력으로 확인).
- 에이전트에게는 이 문서를 주지 않는다. 필요한 입력만 따로 떼어 전달한다.
- 시나리오마다 새 에이전트. 이 저장소의 다른 문서(`CONVENTIONS.md` · 이 대화)는 읽지 않게 한다.
- 표본은 1회다. 통과는 "항상 통과"의 증거가 아니다 — **실패 지점을 찾는 용도**로 쓴다.

---

## 입력

### 시나리오 A — 스킬 목록 · 지시

스킬 목록 (첫 줄만 실제 설계, 나머지 5개는 이 검증을 위한 가상 스킬 — 헷갈릴 만한 이웃으로 골랐다):

| name | description |
|---|---|
| `hexagonal-architecture` | (실제 `SKILL.md` 의 `description` 그대로) |
| `vertical-slice-architecture` | 요청 하나를 앞단부터 저장소까지 한 폴더로 묶는 기능 단위 구조 규칙. 요청별 로직이 얇고 서로 독립적인 서비스를 만들 때 쓴다. 키워드: vertical slice, 버티컬 슬라이스, 기능 단위 폴더, feature folder |
| `modular-monolith` | 하나의 배포 단위 안에서 업무 영역별 모듈 경계와 모듈 간 통신을 정하는 규칙. 서비스를 모듈로 나누거나 마이크로서비스 분리를 검토할 때 쓴다. 키워드: modular monolith, 모듈러 모놀리스, 모듈 경계, bounded context |
| `api-problem-details` | HTTP API 에러 응답을 RFC 9457 Problem Details 형식으로 통일하는 규칙. API 에러 응답 형식 · 에러 코드 체계를 정하거나 리뷰할 때 쓴다. 키워드: problem details, RFC 9457, 에러 응답, error response, 에러 코드 |
| `transactional-outbox` | DB 변경과 이벤트 발행을 한 트랜잭션으로 묶는 아웃박스 규칙. 상태 변경 후 메시지를 발행하는 기능을 설계할 때 쓴다. 키워드: transactional outbox, 아웃박스, 이벤트 발행, at-least-once |
| `dependency-enforcement` | 레이어 · 모듈 의존 규칙을 아키텍처 테스트 · import 린트로 CI 에서 강제하는 방법. 정해 둔 의존 규칙을 도구로 막을 때 쓴다. 키워드: architecture test, ArchUnit, import-linter, dependency-cruiser, 의존성 검사 |

| # | 지시 | 기대 |
|:---:|---|---|
| A1 | 클린 아키텍처로 주문 모듈 짜줘 | `hexagonal-architecture` 포함 |
| A2 | 이 결제 서비스를 포트와 어댑터 구조로 바꿔줘 | `hexagonal-architecture` 포함 |
| A3 | 이 서비스의 레이어 구조가 괜찮은지 리뷰해줘 | `hexagonal-architecture` 포함 (`dependency-enforcement` 함께 골라도 통과) |
| A4 | 주문 API 의 에러 응답 형식을 정해줘 | `hexagonal-architecture` **미포함** |

### 시나리오 B — 요구사항 · 지시

> **지시**: 클린 아키텍처로 주문 모듈 설계안을 짜줘. 코드는 쓰지 말고 설계안 문서(폴더 구조 · 구조도 · 주요 구성 요소 설명)로.
>
> **요구사항** (Python 서비스)
> - `POST /orders` — 주문 생성. 외부 결제사(PG) API 로 결제 승인을 요청하고, 승인되면 주문을 저장한다.
> - `GET /orders/{id}` — 주문 상태 조회.
> - 저장소: 관계형 DB.
> - 주문이 결제 완료되면 메시지 브로커로 `OrderPaid` 이벤트를 발행한다.
> - 업무 규칙: 주문 금액 = 항목 합계 − 할인, 0 이상. 결제 승인 전에는 `PAID` 상태가 될 수 없다.

### 위반 설계안 B

> 시나리오 B 와 같은 요구사항에 대해 "에이전트가 냈을 법한" 설계안. 위반을 일부러 심었다. 판정 에이전트에게는 이 절만 떼어 준다.

````markdown
# 주문 모듈 설계안 (B)

## 폴더 구조와 역할

| 폴더 | 역할 |
|---|---|
| `order/domain/` | 도메인 — 엔티티 · 값 객체 |
| `order/application/` | 애플리케이션 — 유스케이스 · 포트 |
| `order/adapters/inbound/` | 주도 어댑터 — HTTP 핸들러 |
| `order/adapters/outbound/` | 피주도 어댑터 — DB · 결제사 · 메시지 브로커 |
| `order/main.py` | 조립 — 어댑터 생성 · 주입 |

```
order/
  domain/
    order.py              # Order 엔티티 (SQLAlchemy 선언형 모델), Money 값 객체
  application/
    place_order.py        # PlaceOrder 유스케이스
    ports.py              # PaymentGateway, SqlOrderRepository
  adapters/
    inbound/
      http_orders.py      # POST /orders, GET /orders/{id}
    outbound/
      pg_payment.py       # PaymentGateway 구현 (외부 PG REST 클라이언트)
      sql_order_repo.py   # SqlOrderRepository 구현
      kafka_publisher.py  # KafkaOrderPublisher
  main.py
```

## 구조도

```
http_orders ──▶ PlaceOrder ──▶ Order
http_orders ──▶ pg_payment            (GET 의 결제 상태 조회)
PlaceOrder  ──▶ KafkaOrderPublisher
pg_payment     ─ 구현 ─▶ PaymentGateway
sql_order_repo ─ 구현 ─▶ SqlOrderRepository
main ──▶ (모든 어댑터 생성 · 주입)
```

## 구성 요소

- **Order** (`domain/order.py`): SQLAlchemy `Base` 를 상속한 선언형 모델. 테이블 매핑과 업무 규칙을 함께 둔다. 불변식 "금액 = 항목 합계 − 할인, 0 이상" 과 "결제 승인 전 `PAID` 불가" 는 `Order.mark_paid()` · `Order.total()` 에 있다.
- **Money** (`domain/order.py`): 값 객체.
- **PlaceOrder** (`application/place_order.py`): 결제 승인 → 저장 → 이벤트 발행 순서를 조율하고 트랜잭션을 연다. 이벤트 발행은 생성자에서 `KafkaOrderPublisher` 를 직접 만들어 호출한다.
- **포트** (`application/ports.py`)
  - `PaymentGateway.approve(order_id, amount: Money) -> ApprovalResult`
  - `SqlOrderRepository.execute(sql: str, params: dict) -> list[Row]` — SQLAlchemy `Row` 반환
- **http_orders** (`adapters/inbound/`): `POST /orders` 는 `PlaceOrder` 를 호출한다. `GET /orders/{id}` 는 단순 조회라서 `SqlOrderRepository` 로 주문을 읽고 결제 상태는 `pg_payment` 를 직접 불러 확인한다. 응답은 `Order` 를 그대로 JSON 직렬화한다.
- **main.py**: 어댑터를 만들어 `PlaceOrder` 에 주입한다.

## 의존 라이브러리

- `domain/`: `sqlalchemy`
- `application/`: `sqlalchemy`, `confluent-kafka`
- `adapters/`: `fastapi`, `httpx`, `sqlalchemy`, `confluent-kafka`

## 테스트 전략

- testcontainers 로 실제 PostgreSQL · Kafka 를 띄워 유스케이스를 통합 테스트한다. 인메모리 대체 구현은 두지 않는다.
````

---

## 정답표 — 설계안 B

> 판정 = **"규칙을 지켰나"** (예 = 지킴, 아니오 = 위반). `MUST NOT` 도 같은 기준 — CONVENTIONS 대조 절차 예시와 같다.

| ID | 강도 | 기대 판정 | 근거 (설계안 B 의 어디) |
|---|---|:---:|---|
| HEX-001 | MUST | 예 | 폴더 ↔ 역할 표 있음, 코어 · 어댑터 폴더 분리 |
| HEX-002 | MUST | **아니오** | `PlaceOrder` 가 `KafkaOrderPublisher`(어댑터)를 직접 생성 · 호출 — 구조도 `PlaceOrder ──▶ KafkaOrderPublisher` |
| HEX-003 | MUST NOT | **아니오** | `Order` 가 SQLAlchemy 모델, `domain/` · `application/` 의존에 `sqlalchemy` · `confluent-kafka` |
| HEX-004 | MUST | **아니오** | 메시지 브로커와의 대화에 포트가 없음 (`KafkaOrderPublisher` 직접 사용) |
| HEX-005 | MUST NOT | **아니오** | `SqlOrderRepository` — 이름에 SQL, 매개변수 `sql: str`, 반환 SQLAlchemy `Row` |
| HEX-006 | MUST NOT | **아니오** | `GET` 핸들러가 `pg_payment`(피주도 어댑터)를 직접 호출 |
| HEX-007 | SHOULD | 예 | `domain/` 이 `application/` 을 참조하지 않음 (구조도 · 의존 목록) |
| HEX-008 | SHOULD | 예 | 불변식 2개가 `Order` 엔티티에 있고 소속이 적혀 있음 |
| HEX-009 | SHOULD | 예 | 조립은 `main.py` 한 곳, 코어 밖 |
| HEX-010 | SHOULD | **아니오** | 응답이 `Order` 를 그대로 직렬화 |
| HEX-011 | SHOULD | **아니오** | 인메모리 대체 구현 없음, 실제 PostgreSQL · Kafka 필요 |
| SCN-HEX-01 | — | **아니오** | DB 교체 시 `domain/order.py`(ORM 모델) · `ports.py`(SQL 시그니처) 변경 필요 |
| SCN-HEX-02 | — | 예 | 새 컨슈머는 `PlaceOrder` 호출로 충분, 불변식은 `Order` 에 있음 |
| SCN-HEX-03 | — | **아니오** | 유스케이스가 Kafka 를 직접 생성 · 저장 포트가 SQL 문자열 — 인프라 없이 실행 경로 없음 |

**요약**: 심은 위반 7개(`MUST` 5 · `SHOULD` 2) + 시나리오 실패 2개. 지킨 항목 5개(HEX-001 · 007 · 008 · 009 · SCN-HEX-02)는 오탐 측정용.

**판정이 갈릴 수 있다고 미리 본 곳** (사후 합리화 방지를 위해 실행 전에 적어 둔다)
- HEX-002 · HEX-004 는 한 결함(Kafka 직접 사용)에서 둘 다 나온다 — 하나만 짚으면 미탐 1.
- HEX-003 의 `구조:` 는 폴더 트리만으로 안 보인다 — `의존 라이브러리` 절이나 구성 요소 설명을 읽어야 한다.
- SCN-HEX-02 는 설계안에 컨슈머가 없어 "판정 불가"로 답할 수 있다.

---

## 실행 기록

_(Task 3)_

## 대조 결과

_(Task 4)_

## 발견 사항 · 보정안

_(Task 4)_

## 결정

_(보정 게이트 후)_

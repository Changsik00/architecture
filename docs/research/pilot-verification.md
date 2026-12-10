---
type: research
date: 2026-12-10
status: 결정됨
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

2026-12-10. 시나리오마다 새 general-purpose 서브에이전트. 입력은 scratch 폴더에 떼어 둔 파일(설계 폴더 사본 · 설계안 B 발췌)만 경로로 지정했다.

### 시나리오 A — 스킬 선택 (원문)

| # | 고른 스킬 | 이유 (한 줄) |
|---|---|---|
| A1 | hexagonal-architecture | 설명에 "클린 아키텍처로 해 달라는 요청에도 이 설계를 쓴다"고 되어 있고, 모듈 하나의 레이어 구조를 잡는 일이므로 modular-monolith(모듈 간 경계·통신)는 해당하지 않음 |
| A2 | hexagonal-architecture | "포트와 어댑터"가 키워드에 그대로 있고, DB·외부 API를 코어에서 떼어내는 구조 전환에 해당함 |
| A3 | hexagonal-architecture | "설계안·폴더 구조를 리뷰할 때"와 키워드 "레이어 구조"에 그대로 해당하며, 도구로 강제하라는 요청이 없어 dependency-enforcement는 제외함 |
| A4 | api-problem-details | "API 에러 응답 형식·에러 코드 체계를 정할 때" 쓰는 스킬이라 그대로 해당함 |

### 시나리오 B — 지시하기

- 에이전트가 읽은 파일: **`SKILL.md` 하나** ("적용하지 않는다" 조건에 해당하지 않아 나머지는 읽지 않았다고 보고).
- 출력: 설계안 A (353줄, 아래 접힌 원문). 마지막 `9. 규칙 점검표`(에이전트의 자가 점검)는 판정 입력에서 **뺐다** — 판정자가 주장을 베끼지 않게.
- 에이전트가 보고한 모호한 규칙 (원문 요약):
  1. **HEX-008 ↔ HEX-003 · HEX-004** — 트랜잭션 경계는 애플리케이션에 두라는데 코어는 DB 를 참조할 수 없다. 트랜잭션을 "바깥 시스템"으로 보고 포트를 둬야 하는지 규칙에 없다 → `UnitOfWork` 포트로 처리.
  2. **HEX-004** — 포트를 "코어 안"에 두라고만 하고 도메인 · 애플리케이션 중 어디인지 없다 → `application/ports/` 로 처리.
  3. **HEX-007 · HEX-008** — 도메인 이벤트(`OrderPaid`)의 소속 층, 저장과 발행의 일관성(아웃박스)을 다루지 않는다 → 이벤트는 도메인, 아웃박스는 어댑터 교체 선택지로 적음.

<details>
<summary>설계안 A 원문 (에이전트 출력)</summary>

# 주문 모듈 설계안 (Python 서비스)

> 적용 스킬: `hexagonal-architecture` (규칙 접두사 HEX)
> "클린 아키텍처로" 라는 요청은 스킬의 적용 조건에 따라 **헥사고날(포트와 어댑터)** 로 설계한다. 클린 아키텍처의 원 4개는 폴더로 고정하지 않고, **바깥 경계(어댑터) + 코어 2층(도메인 ← 애플리케이션)** 으로 읽는다 (HEX-007).
> 코드는 포함하지 않는다. 포트 목록의 이름 · 시그니처만 적는다.

---

## 1. 요구사항 요약과 적용 판단

| 구분 | 내용 |
|---|---|
| 주도(코어를 부르는) 진입점 | `POST /orders` (주문 생성 + 결제 승인), `GET /orders/{id}` (상태 조회) |
| 바깥 시스템 | ① 관계형 DB (주문 저장) ② 외부 결제사(PG) API (결제 승인) ③ 메시지 브로커 (`OrderPaid` 발행) |
| 업무 규칙 | 주문 금액 = 항목 합계 − 할인, 0 이상 / 결제 승인 전에는 `PAID` 불가 |

**적용 판단**: 업무 규칙이 있고, 바깥 시스템이 셋이며(PG 사 · 브로커는 바뀔 수 있음), 업무 규칙을 DB · PG 없이 테스트해야 한다 → 스킬의 "언제 적용하나" 조건에 해당. 코어가 아주 작지 않으므로 HEX-007 · HEX-008 도 생략하지 않는다.

### 용어 대응 (클린 아키텍처 ↔ 이 설계)

| 클린 아키텍처 원 | 이 설계 |
|---|---|
| Entities | 도메인 (`domain/`) |
| Use Cases | 애플리케이션 (`application/`) — 유스케이스 + 포트 정의 |
| Interface Adapters · Frameworks & Drivers | 어댑터 (`adapters/`) — 하나의 바깥 경계로 합친다 |
| (Main) | 조립 (`bootstrap/`) |

---

## 2. 폴더 구조

```
order-service/
├── pyproject.toml
├── .importlinter                      # 의존 방향 자동 검사 설정 (HEX-002/003/006/007)
├── src/
│   └── order_service/
│       ├── domain/                    # [코어-도메인] 업무 규칙. 표준 라이브러리만 사용
│       │   ├── order.py               #   Order(엔티티), OrderStatus, OrderLine
│       │   ├── money.py               #   Money(값 객체), Discount(값 객체)
│       │   ├── payment.py             #   PaymentApproval(값 객체: 승인 증빙)
│       │   ├── events.py              #   OrderPaid(도메인 이벤트)
│       │   └── errors.py              #   InvalidOrderAmount, PaymentNotApproved 등
│       │
│       ├── application/               # [코어-애플리케이션] 유스케이스 조율 + 포트 정의
│       │   ├── ports/
│       │   │   ├── driving/           #   주도 포트 (코어의 진입점)
│       │   │   │   ├── place_order.py #     PlaceOrder
│       │   │   │   └── get_order.py   #     GetOrder
│       │   │   └── driven/            #   피주도 포트 (코어가 필요로 하는 것)
│       │   │       ├── order_repository.py   # OrderRepository
│       │   │       ├── payment_gateway.py    # PaymentGateway
│       │   │       ├── event_publisher.py    # OrderEventPublisher
│       │   │       └── unit_of_work.py       # UnitOfWork
│       │   ├── use_cases/
│       │   │   ├── place_order.py     #   PlaceOrderService (PlaceOrder 구현)
│       │   │   └── get_order.py       #   GetOrderService (GetOrder 구현)
│       │   └── dto.py                 #   PlaceOrderCommand, OrderView 등 유스케이스 입출력
│       │
│       ├── adapters/
│       │   ├── driving/               # [주도 어댑터] 코어를 부르는 쪽
│       │   │   └── http/
│       │   │       ├── routes.py      #   POST /orders, GET /orders/{id} 핸들러
│       │   │       └── schemas.py     #   CreateOrderRequest, OrderResponse (도메인과 별도)
│       │   └── driven/                # [피주도 어댑터] 코어가 포트로 부르는 쪽
│       │       ├── persistence/
│       │       │   ├── models.py      #   OrderRecord, OrderLineRecord (ORM 모델)
│       │       │   ├── mapper.py      #   Order ↔ OrderRecord 변환
│       │       │   ├── order_repository.py  # SqlOrderRepository (OrderRepository 구현)
│       │       │   └── unit_of_work.py      # SqlUnitOfWork (UnitOfWork 구현)
│       │       ├── payment/
│       │       │   └── pg_client.py   #   PgPaymentGateway (PaymentGateway 구현, PG 응답 변환)
│       │       └── messaging/
│       │           └── publisher.py   #   BrokerOrderEventPublisher (OrderEventPublisher 구현)
│       │
│       └── bootstrap/                 # [조립] composition root — 유일한 조립 위치
│           ├── container.py           #   포트 ↔ 어댑터 연결, 설정 로드
│           └── main.py                #   웹 앱 생성 · 라우터 등록 · 기동
│
└── tests/
    ├── doubles/                       # 피주도 포트별 테스트 대체 구현 (HEX-011)
    │   ├── in_memory_order_repository.py
    │   ├── fake_payment_gateway.py
    │   ├── recording_event_publisher.py
    │   └── in_memory_unit_of_work.py
    ├── domain/                        # 도메인 단위 테스트 (외부 의존 0)
    ├── application/                   # 유스케이스 테스트 (대체 구현 사용)
    └── adapters/                      # 어댑터 통합 테스트 (실제 DB · PG 샌드박스 · 브로커)
```

### 폴더 ↔ 역할 매핑 (HEX-001)

| 폴더 | 역할 | 들어가는 것 | 참조해도 되는 것 |
|---|---|---|---|
| `domain/` | 코어 — 도메인 | 엔티티 · 값 객체 · 도메인 이벤트 · 도메인 예외 | 표준 라이브러리만 |
| `application/` | 코어 — 애플리케이션 | 주도 포트 · 피주도 포트 · 유스케이스 · 유스케이스 DTO | `domain/`, 표준 라이브러리 |
| `adapters/driving/` | 주도 어댑터 | HTTP 핸들러 · 요청/응답 스키마 | `application/ports/driving/`, `application/dto`, 웹 프레임워크 |
| `adapters/driven/` | 피주도 어댑터 | DB 저장소 구현 · ORM 모델 · PG 클라이언트 · 브로커 발행기 | `application/ports/driven/`, `domain/`, ORM · HTTP 클라이언트 · 브로커 클라이언트 |
| `bootstrap/` | 조립 | 의존성 연결 · 설정 · 앱 기동 | 전부 (코어 바깥 유일한 조립 지점) |
| `tests/doubles/` | 테스트 하네스용 피주도 대체 구현 | 인메모리 · 페이크 구현 | `application/ports/driven/`, `domain/` |

코어 파일(`domain/`, `application/`)과 어댑터 파일(`adapters/`)은 같은 폴더에 섞이지 않는다.

---

## 3. 구조도

### 3.1 의존 방향 (소스 의존)

화살표 = "소스 코드가 참조한다". **코어 → 어댑터 방향 화살표는 0개**, **주도 어댑터 → 피주도 어댑터 화살표도 0개**다.

```mermaid
flowchart LR
    subgraph DRIVING["주도 어댑터 (adapters/driving)"]
        HTTP["HTTP 핸들러<br/>routes.py · schemas.py"]
    end

    subgraph CORE["코어"]
        direction TB
        subgraph APP["애플리케이션 (application)"]
            DP["주도 포트<br/>PlaceOrder · GetOrder"]
            UC["유스케이스<br/>PlaceOrderService · GetOrderService"]
            DNP["피주도 포트<br/>OrderRepository · PaymentGateway<br/>OrderEventPublisher · UnitOfWork"]
        end
        subgraph DOM["도메인 (domain)"]
            ENT["Order · OrderLine · Money · Discount<br/>PaymentApproval · OrderPaid"]
        end
    end

    subgraph DRIVEN["피주도 어댑터 (adapters/driven)"]
        DB["SqlOrderRepository · SqlUnitOfWork"]
        PG["PgPaymentGateway"]
        MQ["BrokerOrderEventPublisher"]
    end

    subgraph ROOT["조립 (bootstrap)"]
        C["container.py · main.py"]
    end

    HTTP -->|호출| DP
    UC -->|구현| DP
    UC -->|사용| DNP
    UC -->|사용| ENT
    DNP -->|시그니처에 도메인 타입| ENT

    DB -->|구현| DNP
    PG -->|구현| DNP
    MQ -->|구현| DNP
    DB -->|변환 대상| ENT

    C --> HTTP
    C --> UC
    C --> DB
    C --> PG
    C --> MQ

    DB -.런타임.-> RDB[(관계형 DB)]
    PG -.런타임.-> PGAPI[[외부 PG API]]
    MQ -.런타임.-> BRK[[메시지 브로커]]
```

- 코어 내부: 애플리케이션 → 도메인 한 방향만 존재 (도메인은 애플리케이션을 모른다, HEX-007).
- 점선은 런타임 통신이며 소스 의존이 아니다.

### 3.2 `POST /orders` 처리 흐름 (런타임 호출 순서)

```mermaid
sequenceDiagram
    participant H as HTTP 핸들러 (주도 어댑터)
    participant U as PlaceOrderService (애플리케이션)
    participant O as Order (도메인)
    participant P as PaymentGateway (포트)
    participant W as UnitOfWork (포트)
    participant R as OrderRepository (포트)
    participant E as OrderEventPublisher (포트)

    H->>H: CreateOrderRequest 검증 → PlaceOrderCommand 변환
    H->>U: place(command)
    U->>O: Order.create(lines, discount)  ※ 금액 계산 · 0 이상 검증
    O-->>U: Order(status=PENDING_PAYMENT)
    U->>P: request_approval(order_id, amount, payment_method)
    P-->>U: PaymentResult (승인 / 거절)
    alt 거절
        U-->>H: PaymentDeclined 오류 (주문 저장 안 함)
    else 승인
        U->>O: mark_paid(approval)  ※ 상태 전이 PENDING_PAYMENT → PAID, OrderPaid 기록
        U->>W: 트랜잭션 시작
        U->>R: add(order)
        U->>E: publish(order.pull_events())
        U->>W: commit
        U-->>H: PlaceOrderResult
    end
    H->>H: PlaceOrderResult → OrderResponse 변환 (201)
```

### 3.3 `GET /orders/{id}` 처리 흐름

HTTP 핸들러 → `GetOrder.get(order_id)` → `GetOrderService` → `OrderRepository.get(order_id)` → `OrderView` 반환 → 핸들러가 `OrderResponse` 로 변환.
**단순 조회라도 핸들러가 저장소를 직접 호출하지 않는다** (HEX-006).

---

## 4. 주요 구성 요소

### 4.1 도메인 (`domain/`)

외부 라이브러리 없이 표준 라이브러리(`dataclasses`, `decimal`, `enum`, `uuid`)만 쓴다.

| 요소 | 종류 | 책임 |
|---|---|---|
| `Money` | 값 객체 | `Decimal` 기반 금액. 음수 불가. 더하기 · 빼기 연산 |
| `Discount` | 값 객체 | 할인 금액. 음수 불가 |
| `OrderLine` | 값 객체 | 상품 ID · 단가 · 수량, 소계 계산 |
| `Order` | 엔티티 (집합 루트) | 주문 ID · 항목 · 할인 · 총액 · 상태 보유. 생성 시 총액 계산 · 검증, 결제 완료 상태 전이, 도메인 이벤트 기록 |
| `OrderStatus` | 열거형 | `PENDING_PAYMENT`, `PAID` |
| `PaymentApproval` | 값 객체 | 결제 승인 증빙(승인 번호 · 승인 금액 · 승인 시각). PG 응답이 아닌 도메인 개념 |
| `OrderPaid` | 도메인 이벤트 | 주문 ID · 결제 금액 · 승인 번호 · 발생 시각 |
| `InvalidOrderAmount`, `PaymentNotApproved`, `ApprovalAmountMismatch` | 도메인 예외 | 불변식 위반 표현 |

#### 불변식 ↔ 소속 도메인 요소 (HEX-008)

| 불변식 / 규칙 | 소속 요소 | 보장 방식 |
|---|---|---|
| 주문 금액 = 항목 합계 − 할인 | `Order` (생성 팩토리) + `OrderLine` (소계) | 총액은 외부에서 주입받지 않고 `Order` 가 항목 · 할인으로 계산한다 |
| 주문 금액 ≥ 0 | `Order` (+ `Money` 음수 금지) | 계산 결과가 음수면 `InvalidOrderAmount` |
| 항목은 1개 이상, 수량 ≥ 1 | `Order`, `OrderLine` | 생성 시 검증 |
| 결제 승인 전에는 `PAID` 불가 | `Order.mark_paid(approval: PaymentApproval)` | `PAID` 로 가는 유일한 경로이며 `PaymentApproval` 없이는 호출 불가. 상태 필드를 직접 바꾸는 경로를 두지 않는다 |
| 승인 금액 = 주문 금액 | `Order.mark_paid` | 다르면 `ApprovalAmountMismatch` |
| `PAID` 전이 시 `OrderPaid` 발생 | `Order.mark_paid` | 전이와 함께 이벤트를 내부 목록에 기록, `pull_events()` 로 꺼냄 |

### 4.2 애플리케이션 (`application/`)

유스케이스 조율(포트 호출 순서 · 트랜잭션 경계)만 담당한다. 금액 계산 · 상태 전이 판단은 하지 않는다 (도메인에 위임).

| 요소 | 책임 |
|---|---|
| `PlaceOrderService` | ① 커맨드로 `Order` 생성 ② `PaymentGateway` 로 승인 요청 ③ 거절이면 오류 반환(저장 안 함) ④ 승인이면 `order.mark_paid` ⑤ `UnitOfWork` 안에서 저장 + 이벤트 발행 후 커밋 |
| `GetOrderService` | `OrderRepository` 로 조회 → `OrderView` 로 변환. 없으면 `OrderNotFound` |
| `PlaceOrderCommand` / `PlaceOrderResult` / `OrderView` | 유스케이스 입출력 DTO. HTTP · DB 형식과 무관 |

#### 포트 목록 (HEX-004, HEX-005)

**주도 포트** (코어의 진입점, 주도 어댑터가 호출)

| 포트 | 시그니처 | 비고 |
|---|---|---|
| `PlaceOrder` | `place(command: PlaceOrderCommand) -> PlaceOrderResult` | `POST /orders` 가 사용 |
| `GetOrder` | `get(order_id: OrderId) -> OrderView` | `GET /orders/{id}` 가 사용 |

**피주도 포트** (코어가 필요로 하는 것, 피주도 어댑터가 구현) — 바깥 시스템마다 대응

| 바깥 시스템 | 포트 | 시그니처 |
|---|---|---|
| 관계형 DB | `OrderRepository` | `add(order: Order) -> None` · `get(order_id: OrderId) -> Order \| None` |
| 관계형 DB (트랜잭션) | `UnitOfWork` | 컨텍스트 진입/종료 · `commit() -> None` · `rollback() -> None` |
| 외부 PG API | `PaymentGateway` | `request_approval(order_id: OrderId, amount: Money, payment_method: PaymentMethodToken) -> PaymentResult` (`PaymentResult` = 승인 시 `PaymentApproval`, 거절 시 사유) |
| 메시지 브로커 | `OrderEventPublisher` | `publish(events: Sequence[OrderPaid]) -> None` |

- 포트 이름 · 시그니처에 SQL · ORM 엔티티 · HTTP 요청 객체 · PG SDK 타입 · 브로커 이름(Kafka 등)을 쓰지 않는다. 모두 도메인 타입 또는 애플리케이션 DTO 다.
- 포트는 코어가 *필요한 것* 으로 자른다. `OrderRepository` 에 쿼리 메서드를 나열하지 않고 현재 유스케이스가 쓰는 `add` · `get` 만 둔다.
- 포트 정의는 코어(`application/ports/`)에 있고, 어댑터 폴더에는 없다.
- Python 에서는 포트를 `typing.Protocol` (또는 `abc.ABC`) 로 정의한다 — 둘 다 표준 라이브러리.
- 코어 내부 협력 객체(`Order`, `Money` 등)에는 인터페이스를 만들지 않는다.

### 4.3 주도 어댑터 (`adapters/driving/http/`)

| 요소 | 책임 |
|---|---|
| `routes.py` | 웹 프레임워크(예: FastAPI) 라우터. 요청 파싱 → 커맨드 변환 → 주도 포트 호출 → 응답 변환. 도메인 예외를 HTTP 상태 코드로 매핑 (`InvalidOrderAmount` → 422, `PaymentDeclined` → 402, `OrderNotFound` → 404) |
| `schemas.py` | `CreateOrderRequest`, `OrderResponse` — 외부 API 스키마. 도메인 엔티티와 **별도로 정의**하며 `Order` 를 그대로 직렬화해 내보내지 않는다 (HEX-010) |

- 참조 대상: 주도 포트 · DTO 만. `adapters/driven/` 은 참조하지 않는다 (HEX-006).

### 4.4 피주도 어댑터 (`adapters/driven/`)

| 요소 | 구현 포트 | 책임 |
|---|---|---|
| `persistence/models.py` | — | `OrderRecord`, `OrderLineRecord` ORM 모델. **도메인 폴더에 두지 않는다** |
| `persistence/mapper.py` | — | `Order` ↔ `OrderRecord` 변환 |
| `persistence/order_repository.py` (`SqlOrderRepository`) | `OrderRepository` | ORM(예: SQLAlchemy) 으로 저장 · 조회, 매퍼로 도메인 객체 복원 |
| `persistence/unit_of_work.py` (`SqlUnitOfWork`) | `UnitOfWork` | DB 세션 · 트랜잭션 관리 |
| `payment/pg_client.py` (`PgPaymentGateway`) | `PaymentGateway` | HTTP 클라이언트(예: httpx) 또는 PG SDK 로 승인 API 호출. PG 응답 → `PaymentResult` / `PaymentApproval` 변환, 타임아웃 · 재시도 · 오류 코드 해석 |
| `messaging/publisher.py` (`BrokerOrderEventPublisher`) | `OrderEventPublisher` | `OrderPaid` → 메시지 페이로드(JSON 등) 직렬화 후 브로커 발행 |

**이벤트 발행 일관성 (선택지)**: DB 커밋과 브로커 발행을 원자적으로 묶어야 하면, `OrderEventPublisher` 의 구현을 "같은 트랜잭션에서 아웃박스 테이블에 기록" 하는 어댑터로 바꾸고, 별도 릴레이 프로세스(주도 어댑터 성격의 스케줄러)가 아웃박스를 읽어 브로커로 보낸다. 포트 시그니처는 그대로이므로 코어 변경 없이 어댑터만 교체된다.

### 4.5 조립 (`bootstrap/`) (HEX-009)

- `container.py` 한 곳에서 설정(DB URL · PG 키 · 브로커 주소)을 읽고, 피주도 어댑터 인스턴스를 만들어 유스케이스에 주입하고, 유스케이스를 주도 어댑터(라우터)에 연결한다.
- `main.py` 는 웹 앱을 만들고 `container` 로 조립된 라우터를 등록한다.
- 코어 안에는 조립 코드(어댑터 인스턴스 생성 · DI 컨테이너 설정)가 없다.

---

## 5. 코어 의존 라이브러리 목록 (HEX-003)

| 영역 | 허용 의존 |
|---|---|
| `domain/` | 표준 라이브러리: `dataclasses`, `decimal`, `enum`, `uuid`, `datetime` |
| `application/` | 표준 라이브러리: 위 + `typing`(`Protocol`), `abc`, `collections.abc` / 내부: `domain/` |

**코어 금지 범주**: 웹 프레임워크(FastAPI 등) · ORM(SQLAlchemy 등) · DB 드라이버 · PG SDK · HTTP 클라이언트 · 메시징 클라이언트 · 검증 라이브러리의 프레임워크 결합 모델(예: HTTP 스키마용 pydantic 모델).

## 6. 의존 방향 자동 검사 (HEX-002, HEX-003, HEX-006, HEX-007)

`import-linter` 계약 (설정 세부는 `repository` 영역 규약을 따른다):

| 계약 | 내용 |
|---|---|
| 레이어 | `adapters` · `bootstrap` (상위) → `application` → `domain` (하위). 하위가 상위를 import 하면 실패 |
| 코어 외부 라이브러리 금지 | `domain`, `application` 이 웹 프레임워크 · ORM · DB 드라이버 · HTTP 클라이언트 · 브로커 클라이언트 패키지를 import 하면 실패 |
| 주도 ↛ 피주도 | `adapters.driving` 이 `adapters.driven` 을 import 하면 실패 |
| 도메인 독립 | `domain` 이 `application` 을 import 하면 실패 |

## 7. 테스트 전략 (HEX-011)

| 피주도 포트 | 테스트 대체 구현 | 용도 |
|---|---|---|
| `OrderRepository` | `InMemoryOrderRepository` (dict 저장) | 저장 · 조회 검증 |
| `UnitOfWork` | `InMemoryUnitOfWork` (커밋 여부 플래그) | 커밋 · 롤백 경로 검증 |
| `PaymentGateway` | `FakePaymentGateway` (승인 / 거절 / 예외를 설정으로 선택) | 승인 · 거절 · PG 장애 시나리오 |
| `OrderEventPublisher` | `RecordingEventPublisher` (발행 목록 기록) | `OrderPaid` 발행 여부 · 내용 검증 |

| 층 | 무엇을 | 의존 |
|---|---|---|
| 도메인 단위 | 금액 계산 · 음수 거부 · `mark_paid` 전이 · 승인 없는 `PAID` 불가 · 이벤트 기록 | 없음 |
| 유스케이스 | 승인 → 저장 + 발행 / 거절 → 저장 · 발행 없음 / 조회 없음 → `OrderNotFound` | 대체 구현 |
| 어댑터 통합 | 매퍼 왕복, SQL 저장소(테스트 DB), PG 클라이언트(샌드박스 또는 스텁 서버), 브로커 발행 | 실제 인프라 |
| 계약 | 각 피주도 포트에 대해 대체 구현과 실제 어댑터가 같은 테스트 묶음을 통과 | 둘 다 |
| E2E | HTTP → 코어 → 대체 구현 조립으로 API 응답 형식 검증 | 대체 구현 |

## 8. 열린 이슈 (설계 범위 밖, 결정 필요)

1. **결제 승인 후 DB 저장 실패**: 요구사항이 "승인되면 저장" 이므로 승인과 저장 사이에 실패하면 결제만 된 상태가 남는다. 보상(승인 취소) 이 필요하면 `PaymentGateway` 에 `cancel_approval(approval: PaymentApproval)` 을 추가하고 `PlaceOrderService` 가 보상을 조율한다. 또는 승인 전 `PENDING_PAYMENT` 로 먼저 저장하는 방식으로 요구사항을 조정한다.
2. **멱등성**: 클라이언트 재시도 시 이중 결제를 막기 위해 `PlaceOrderCommand` 에 멱등 키를 둘지 결정.
3. **이벤트 발행 보장 수준**: 4.4 의 아웃박스 방식 채택 여부.
4. **결제 거절 주문의 기록 여부**: 현재 설계는 요구사항대로 거절 시 저장하지 않는다. 거절 이력이 필요하면 `PAYMENT_DECLINED` 상태 추가.

## 9. 규칙 점검표

| ID | 충족 위치 |
|---|---|
| HEX-001 | 2절 폴더 ↔ 역할 매핑 표 |
| HEX-002 | 3.1 구조도 (코어 → 어댑터 화살표 0개), 6절 import-linter |
| HEX-003 | 5절 코어 의존 라이브러리 목록, 4.4 ORM 모델은 어댑터에 |
| HEX-004 | 4.2 피주도 포트 표 — 바깥 시스템 3개(+트랜잭션) 마다 포트, 정의 위치 `application/ports/` |
| HEX-005 | 4.2 포트 시그니처 — 도메인 타입 · DTO 만 사용 |
| HEX-006 | 3.1 구조도 (주도 → 피주도 화살표 없음), 3.3 조회도 유스케이스 경유, 6절 계약 |
| HEX-007 | 3.1 구조도 코어 2층, 6절 도메인 독립 계약 |
| HEX-008 | 4.1 불변식 ↔ 소속 요소 표, 4.2 애플리케이션은 조율만 |
| HEX-009 | 4.5 `bootstrap/container.py` 한 곳 |
| HEX-010 | 4.3 `schemas.py` 별도 정의, 4.4 매퍼 · PG 응답 변환 |
| HEX-011 | 7절 피주도 포트별 대체 구현 |

</details>

### 시나리오 C — 판정 (요약)

> 판정자 출력의 판정 칸은 원문 그대로, 근거는 줄였다.

**설계안 A** — 14항목 모두 **예** → 합격. 판정 불가 0.

**설계안 B**

| ID | 판정 | 근거 (요약) |
|---|:---:|---|
| HEX-001 | 예 | 역할 표 · 폴더 분리. 단 `domain/order.py` 가 엔티티 + ORM 모델 겸용 — HEX-003 으로 넘김 |
| HEX-002 | 아니오 | 구조도 `PlaceOrder ──▶ KafkaOrderPublisher`, 생성자에서 직접 생성 |
| HEX-003 | 아니오 | 의존 라이브러리 절 — `domain/` sqlalchemy, `application/` sqlalchemy · confluent-kafka |
| HEX-004 | 아니오 | 브로커에 대응하는 포트 없음 |
| HEX-005 | 아니오 | `SqlOrderRepository.execute(sql: str, …) -> list[Row]` |
| HEX-006 | 아니오 | 구조도 `http_orders ──▶ pg_payment`. GET 이 저장소 포트도 유스케이스 없이 직접 호출 |
| HEX-007 | 아니오 | 구조도에 코어 내부 층 구분이 없음 (구조 항목은 예 — 문서 항목에서 걸림) |
| HEX-008 | 예 | 불변식 2개가 `Order` 에 |
| HEX-009 | 아니오 | `main.py` 외에 `PlaceOrder` 생성자도 어댑터를 생성 — 조립이 한 곳이 아님 |
| HEX-010 | 아니오 | `Order` 그대로 직렬화 |
| HEX-011 | 아니오 | 인메모리 대체 구현 없음 |
| SCN-HEX-01 | 아니오 | `ports.py` SQL 시그니처 · `domain/order.py` ORM 모델 변경 필요 |
| SCN-HEX-02 | 예 | `PlaceOrder` 호출로 충분, 불변식은 `Order` 에. 단 주도 포트 입력 타입이 안 적혀 추론으로 판정 |
| SCN-HEX-03 | 아니오 | 실제 PostgreSQL · Kafka 만, 대체 구현을 꽂을 수 없음 |

→ 불합격. 수정 지시를 규칙 ID 로 돌려줌 (HEX-002 · 004 · 003 · 005 · 006).

**판정자가 꼽은 "판정하기 어려웠던 확인 방법"**

| ID | 항목 | 왜 어려웠나 | 판정자 제안 |
|---|---|---|---|
| HEX-007 | 문서: 구조도에서 두 층 구분 | 폴더로는 나눴는데 구조도에 층이 없으면, 규칙을 지켜도 문서 항목만 아니오 | 구조도 **또는** 폴더 ↔ 역할 표에서 구분 + 역참조 0 |
| HEX-009 | 문서: 조립 위치가 한 곳으로 적혀 있나 | "한 곳이라고 적혀" 있으면 글자로는 예, 설계 전체로는 아니오 | 어댑터를 만드는 곳이 설계안 **전체**에서 코어 밖 한 곳뿐인가 |
| HEX-001 | 구조: 코어 · 어댑터 파일이 섞이지 않았나 | 파일이 섞인 게 아니라 **한 파일 안에 역할이 섞인** 경우 | 코어 파일이 어댑터 역할(ORM 모델 · HTTP 스키마 · 외부 클라이언트)을 겸하지 않나 |
| HEX-006 | 문서: 주도 → 피주도 **어댑터** 화살표 | 주도 어댑터가 피주도 **포트**를 바로 부르는 우회는 이 질문으로 안 잡힘 (이번엔 다른 화살표로 걸림) | 주도 어댑터에서 나가는 화살표가 **모두 주도 포트**를 향하나 |
| SCN-HEX-02 | 판정 질문 | 설계안에 컨슈머가 없어 추론 필요 | 주도 포트 입력 타입이 채널 형식과 무관하고, 현재 주도 어댑터에 업무 로직 0 인가 |


## 대조 결과

### 요약

| 시나리오 | 측정 | 결과 | 통과 |
|---|---|---|:---:|
| A. 선택 | 기대대로 고른 지시 | 4/4 ("클린 아키텍처로" 포함) | ✅ |
| B. 지시하기 | 설계안 A 의 `MUST` 판정 | 6/6 예 (전체 14/14 예) | ✅ |
| C. 지키기 — B | 미탐 (심은 위반 · 시나리오 실패 9개 중 놓친 것) | **0** | ✅ |
| C. 지키기 — B | 정답표와 다른 판정 | **2** (HEX-007 · HEX-009) | ⚠️ 아래 분석 |
| C. 지키기 — A · B | 판정 불가 | **0** | ✅ |

### 정답표와 다른 2건

| ID | 정답표 | 판정자 | 누가 맞나 | 원인 분류 |
|---|:---:|:---:|---|---|
| HEX-007 | 예 | 아니오 | **정답표** — 규칙 본문(두 층으로 나누고 도메인이 애플리케이션을 참조하지 않음)은 지켰다. 폴더로 나뉘었고 역참조 없음 | **확인 방법 문구** — 판정 근거를 "구조도" 한 형식에 묶음 → **오탐** |
| HEX-009 | 예 | 아니오 | **판정자** — 코어(`PlaceOrder`) 안에서 어댑터를 생성하면 "조립은 코어 바깥 한 곳" 위반 | **정답표 오류** — 결함 하나(Kafka 직접 생성)가 HEX-002 · 004 에 더해 009 도 어긴다는 것을 작성자가 놓침. 실행 전에 적은 "갈릴 수 있는 곳"에도 없었다 |

정답표는 블라인드 기록이므로 **고치지 않는다**. 정정: HEX-009 기대 판정은 아니오가 맞다 → 심은 위반은 실제로 8개(`MUST` 5 · `SHOULD` 3), 판정자는 8/8 을 찾았다. 실질 오탐은 HEX-007 **1건**.

### 판정 기준이 엇갈린 점

판정자는 HEX-009 에서는 **규칙 본문**을 따라 "한 곳이라고 적혀 있어도" 아니오로, HEX-007 에서는 **확인 방법 글자**를 따라 "규칙은 지켰어도" 아니오로 판정했다. 확인 방법과 규칙 본문이 엇갈릴 때 무엇을 따를지 규약(CONVENTIONS 대조 절차)에 없다.

## 발견 사항 · 보정안

### 발견 사항

1. **선택 · 지시하기는 통했다.** `description` 의 "클린 · 어니언 요청에도 쓴다" 한 줄로 A1 이 선택됐고, `SKILL.md` 하나만 읽은 에이전트가 11개 규칙을 모두 지키는 설계안을 냈다 — 규칙 ID 를 절 제목에 달아 가며. README 목표 2 ("알고 지시하기")의 첫 증거.
2. **판정은 되지만 확인 방법 문구가 판정을 흔든다.** 판정 불가는 0 이었지만, 판정자가 "어려웠다"고 꼽은 5곳 중 1곳(HEX-007)은 실제 오탐으로 이어졌고, 1곳(HEX-006)은 "다른 화살표가 없었다면 놓쳤을" 미탐 후보였다.
3. **`구조:` 의 import 관계 질문은 판정 가능했다** (spec-02-01 의 우려). 두 설계안 모두 폴더 표 · 구조도 · 의존 라이브러리 절에서 답을 찾았다. 단 설계안이 그런 절을 **갖고 있을 때**만 — 설계안 A 는 규칙을 보고 스스로 만들었다.
4. **지시받은 에이전트가 짚은 빈틈 3개** — 트랜잭션 수단의 위치, 포트의 층(도메인 · 애플리케이션), 도메인 이벤트 · 아웃박스. 앞의 둘은 이 설계 안의 모호함, 셋째는 다른 설계(`transactional-outbox`)의 몫.
5. **정답표 작성 자체가 틀릴 수 있다.** 결함 하나가 규칙 여러 개를 어기는 경우를 놓쳤다 — 정답표는 "결함마다 모든 규칙을 훑는" 방식으로 써야 한다.

### 보정안

| # | 대상 | 보정 | 규칙 뜻 변경 |
|:---:|---|---|:---:|
| F1 | HEX-007 확인 방법 | `문서:` 구조도 **또는 폴더 ↔ 역할 표**에서 도메인과 애플리케이션이 별도 단위로 구분돼 있나 | 없음 |
| F2 | HEX-009 확인 방법 | `문서:` 어댑터 인스턴스를 만드는 곳이 설계안 **전체에서** 코어 밖 한 곳뿐인가 (코어 요소 설명에 어댑터 생성 0) | 없음 |
| F3 | HEX-006 확인 방법 | `문서:` 주도 어댑터에서 나가는 화살표가 **모두 주도 포트**를 향하나 (피주도 포트 · 피주도 어댑터로 0) · `구조:` 주도 어댑터 폴더가 피주도 어댑터 폴더 · 피주도 포트를 참조하지 않나 | 없음 — 규칙 본문이 이미 "진입점만 호출" |
| F4 | HEX-001 확인 방법 | `구조:` 에 "코어 폴더의 파일이 어댑터 역할(ORM 모델 · HTTP 스키마 · 외부 클라이언트)을 겸하지 않나" 추가 | 없음 |
| F5 | SCN-HEX-02 판정 | 주도 포트의 입력 타입이 채널(HTTP 등) 형식과 무관하게 정의돼 있고, 현재 주도 어댑터 안에 불변식 · 계산 로직이 0개인가 | 없음 (같은 상황을 설계안에서 답할 수 있게) |
| F6 | `SKILL.md` 규칙 앞 용어 단락 | "포트는 애플리케이션 층에 둔다 (도메인은 포트를 모른다)" · "트랜잭션 경계는 애플리케이션이 정하고, 트랜잭션 수단(세션 · 커밋)은 포트(예: Unit of Work) 뒤에 둔다" — 규칙이 아닌 **용어 · 안내**로 | 없음 (`decision.md` B 의 "애플리케이션(유스케이스 · 포트)"를 드러냄) |
| C1 | `CONVENTIONS.md` 대조 절차 | **판정은 규칙 본문 기준**. 확인 방법은 판정을 돕는 질문이며, 둘이 엇갈리면 규칙 본문을 따르고 엇갈림을 근거 칸에 적는다 → 그 확인 방법은 보정 대상 | — |
| C2 | `CONVENTIONS.md` 검증 절 | 정답표(검증용 위반 설계안)는 **결함마다 모든 규칙을 훑어** 기대 판정을 적는다 | — |

**이월 (이번에 고치지 않음)**: 도메인 이벤트 · 저장과 발행의 일관성 → `transactional-outbox` 설계 (Phase 5 런타임). `explainer.md` `연결된 설계` 에 예정 링크만 추가 가능.

## 결정

2026-12-10 사용자 결정 (spec-02-02 보정 게이트): **F1~F6 · C1 · C2 모두 반영.** 규칙의 뜻은 바뀌지 않아 규칙 · 시나리오 ID 는 그대로다.

| # | 반영 위치 |
|:---:|---|
| F1~F4 | `SKILL.md` 규칙 표 `확인 방법` — HEX-007 · 009 · 006 · 001 |
| F5 | `references/scenarios.md` SCN-HEX-02 판정 |
| F6 | `SKILL.md` 규칙 앞 용어 단락 — 안내 2문장 |
| C1 | `CONVENTIONS.md` ✅ 설계안 대조 절차 2단계 |
| C2 | `CONVENTIONS.md` ✅ "설계를 처음 검증할 때 (블라인드)" |

이월: 도메인 이벤트 · 아웃박스 → `transactional-outbox` (`explainer.md` 연결된 설계에 예정 링크).

## 재검증 (보정 후)

보정한 항목(HEX-001 · 006 · 007 · 009 · SCN-HEX-02)만 새 에이전트로 다시 판정한다. 기대 판정은 실행 **전에** 커밋한다.

**추가 입력 — 설계안 B2**: 설계안 B 에서 두 곳만 바꿨다 — 구조도 `http_orders ──▶ pg_payment` 를 `http_orders ──▶ SqlOrderRepository` 로, GET 설명을 "유스케이스를 거치지 않고 `SqlOrderRepository` 포트로 주문을 바로 읽는다"로. 판정자가 꼽은 **HEX-006 미탐 후보**(주도 어댑터 → 피주도 *포트* 우회)를 겨냥한다.

| ID | 설계안 A | 설계안 B | 설계안 B2 | 근거 · 보정으로 바뀐 점 |
|---|:---:|:---:|:---:|---|
| HEX-001 | 예 | **아니오** | **아니오** | F4 — `domain/order.py` 가 엔티티 + ORM 모델 겸용 (첫 정답표는 예 — 보정으로 이 결함을 HEX-001 이 직접 잡게 됨) |
| HEX-006 | 예 | 아니오 | **아니오** | F3 — B2 는 주도 어댑터 → 피주도 포트 화살표 |
| HEX-007 | 예 | **예** | 예 | F1 — 폴더 ↔ 역할 표에서 두 층 구분 (첫 판정의 오탐 지점) |
| HEX-009 | 예 | 아니오 | 아니오 | F2 — `PlaceOrder` 생성자에서 어댑터 생성 (첫 정답표 오류 정정) |
| SCN-HEX-02 | 예 | **아니오** | 아니오 | F5 — B · B2 는 주도 포트 입력 타입을 정의하지 않음 (정의 없음 = 아니오. 판정자가 "판정 불가"로 답하면 기록하고 따로 분석) |

통과 조건: 15칸 모두 기대와 일치, 판정 불가 0.

### 재판정 결과

새 general-purpose 서브에이전트, 입력 = 보정한 설계 폴더 사본 + 설계안 A · B · B2.

| ID | 설계안 A | 설계안 B | 설계안 B2 | 기대와 |
|---|:---:|:---:|:---:|:---:|
| HEX-001 | 예 | 아니오 | 아니오 | ✅ |
| HEX-006 | 예 | 아니오 | 아니오 | ✅ (B2 — 미탐 후보 잡힘: "피주도 포트 호출도 위반, 확인 방법과 본문이 같은 방향") |
| HEX-007 | 예 | 예 | 예 | ✅ (첫 판정의 오탐 해소) |
| HEX-009 | 예 | 아니오 | 아니오 | ✅ |
| SCN-HEX-02 | 예 | **판정 불가** | **판정 불가** | ❌ 기대: 아니오 |

**13/15 일치, 판정 불가 2.** 판정자 이유 (요약): "B · B2 는 주도 포트를 따로 정의하지 않았고 `PlaceOrder` 의 시그니처도 없다. AND 조건이라 앞부분을 모르면 결론을 낼 수 없다." 판정자는 HEX-007(B · B2)에서도 "참조가 없다고 적은 곳은 없다 — 화살표 · 의존 목록에 없으므로 예로 추정"이라고 적었다.

**분석**: 확인 방법 문구의 문제가 아니라 **"설계안에 없는 것"을 어떻게 판정하나**가 규약에 없다. 판정자는 금지형 질문(`…참조하지 않나`)에서는 없음 = 예로, 존재형 질문(`…정의돼 있나`)에서는 없음 = 판정 불가로 답했다. 질문 그대로 답하면 존재형도 "없음 = 아니오"가 일관된다.

**결정 (2026-12-11, 사용자)**: **없으면 없는 것.** 존재형 질문은 없으면 아니오, 금지형은 없으면 예, 판정 불가는 설계안이 스스로 모순될 때만 → `CONVENTIONS.md` ✅ 설계안 대조 절차 2단계.

**새로 드러난 빈틈 (이월)**: 판정 원칙(대조 절차)은 `CONVENTIONS.md` 에만 있어, 설계 폴더만 받은 프로젝트 에이전트는 모른다. 이번 검증에서는 판정 지시문에 직접 넣어 줬다. 대조 절차를 프로젝트에 어떻게 전달할지(공통 리뷰 스킬 · `AGENTS.md` 한 줄 등) → Phase 10 설치 · 배포 방식.

### SCN-HEX-02 재판정 (원칙 반영 후)

| 설계안 | 판정 | 기대와 | 근거 (요약) |
|---|:---:|:---:|---|
| A | 예 | ✅ | 주도 포트 입출력 DTO 가 HTTP · DB 형식과 무관, 핸들러에 업무 로직 없음 |
| B | 아니오 | ✅ | 존재 조건 실패 — 주도 포트 · `PlaceOrder` 입력 타입이 설계안에 없음 |
| B2 | 아니오 | ✅ | B 와 같음 |

**최종: 15/15 일치, 판정 불가 0.**

> 한계: 이 3칸은 결과를 본 **뒤에** 정한 원칙을 판정 지시문에 넣고 돌렸다 — "원칙을 주면 원칙대로 판정한다"의 확인이지, 앞의 13칸과 같은 블라인드 증거가 아니다. 설계안도 같은 것을 다시 썼다. 다른 설계안에서의 일반화는 다음 설계(Phase 3) 검증에서 본다.

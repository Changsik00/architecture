---
type: explainer
design: idempotency
difficulty: 중
aliases: [멱등성, 멱등 키, 중복 처리]
tags: [architecture, explainer, runtime, idempotency, retry]
---

# Idempotency (멱등성)

> **대상**: 결제처럼 두 번 되면 안 되는 일이나 메시지를 받아 처리하는 백엔드를 만드는 개발자 · **원전**: [Stripe, Idempotent requests](https://docs.stripe.com/api/idempotent_requests) · [AWS Builders' Library, Making retries safe with idempotent APIs](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/)

## 상황

공연 예매 서비스를 만든다. 사용자가 좌석을 고르고 결제하면, 서버는 결제사를 불러 승인을 받고 예매를 확정한다. 확정되면 `예매됨` 이벤트로 포인트를 쌓고 메일을 보낸다.

## 문제

인기 공연이 열린 날 이런 일이 생긴다.

1. **결제가 두 번 됐다.** 응답이 늦자 사용자가 버튼을 한 번 더 눌렀고, 앱도 시간이 지나 같은 요청을 다시 보냈다.
2. **다시 보낸 요청에 "이미 결제됨" 오류를 줬더니, 앱이 실패로 알고 새로 결제했다.** 첫 요청이 됐는지 앱은 알 길이 없었다.
3. **포인트가 두 번 쌓였다.** 전달기가 `예매됨` 을 두 번 보냈다.
4. **결제사가 답하지 않은 예매 수십 건이 "결제 대기"로 남았다.** 결제가 됐는지 아무도 모른다. 다음 날 사람이 결제사 화면과 한 건씩 맞췄다.
5. **결제사가 느려지자 서버 전체가 멈췄다.** 시간 제한이 없는 호출이 연결을 모두 잡았고, 층마다 세 번씩 다시 시도해 결제사에 요청이 수십 배로 몰렸다.

## 고려할 힘

- **알 수 없음** — 네트워크가 끊기면 보낸 쪽은 요청이 처리됐는지 알 수 없다. 다시 보내는 수밖에 없다.
- **다시 시도 vs 두 번** — 다시 시도는 실패를 줄이지만, 멱등하지 않은 일에는 사고를 늘린다.
- **어디까지** — 모든 요청에 키를 받으면 비용이 들고, 아무 데도 안 받으면 결제가 두 번 된다.
- **되돌리기** — 바깥 시스템에 일어난 일은 롤백되지 않는다. 되돌리는 것도 새 일이다.

## 해법

```mermaid
flowchart LR
    A["앱<br/>멱등 키를 만들어 보냄"] --> S["결제 요청 받기"]
    S --> K{"이 키를 본 적 있나"}
    K -->|"끝남"| SAME["처음과 같은 결과"]
    K -->|"처리 중"| BUSY["처리 중이라고 답함"]
    K -->|"처음"| T1["① 키 + 예매(결제 대기) 저장"]
    T1 --> PG["② 결제사 호출<br/>시간 제한 · 결제사 멱등 키"]
    PG --> T2["③ 결과 저장 · 확정"]
    J["마무리 작업<br/>기한 지난 대기"] -.->|"결제사에 묻기"| T2
```

### 1. 받는 쪽은 모두 멱등하게

이벤트 · 나중에 할 일 · 웹훅은 두 번 올 수 있다. 받는 쪽은 처리한 메시지 ID 를 **업무와 같은 트랜잭션에** 적어 두 번째를 버리거나, 일 자체를 멱등하게 만든다 — "이미 쌓인 포인트면 그대로", 유일 제약. "처리했는지 보고 안 했으면 처리"를 따로 하면 둘이 동시에 보고 둘 다 처리한다. (IDEM-001)

### 2. 돈이 움직이는 요청은 멱등 키를 받는다

결제 · 주문 · 발송처럼 돈이 움직이거나 되돌릴 수 없는 일을 만드는 요청은 **클라이언트가 만든** 멱등 키를 받는다. 서버가 만들면 다시 시도할 때마다 새 키가 생겨 아무것도 막지 못한다. (IDEM-002)

- 키는 그 요청의 **첫 저장과 같은 트랜잭션**에 적는다. 키만 남고 일이 없거나, 일만 있고 키가 없는 순간이 없게. (IDEM-003)
- 끝난 키가 다시 오면 **처음과 같은 결과**를 준다. "이미 있다" 오류를 주면 앱은 실패로 안다. 같은 키에 내용이 다르면 거절하고, 처리 중이면 처리 중이라고 답한다. (IDEM-004)
- 키는 앱이 다시 시도하는 기간보다 오래, 하루 이상 둔다. (IDEM-005)

### 3. 바깥을 부를 때

- 결제사도 멱등 키를 받는다면 넘긴다. 우리가 다시 불러도 한 번만 청구된다. 받지 않는 곳은 두 번 될 수 있다는 것과 그때 할 일을 적는다. (IDEM-006)
- 모든 바깥 호출에 **시간 제한**을 둔다. (IDEM-007)
- 다시 시도는 **한 곳에서만**, 횟수를 정하고 간격을 늘리며 흔들어서 한다. 다섯 층이 세 번씩 다시 시도하면 바닥에서는 243번이 된다. (IDEM-008)

### 4. 결과를 모르는 대기를 마무리한다

트랜잭션 안에서 결제사를 부르지 않으므로(PERSIST-006) 결제는 "대기 저장 → 부르기 → 결과 저장"으로 나뉜다. 그 사이에 답을 못 받으면 대기가 남는다. 대기마다 **기한과 마무리 작업**을 정해, 기한이 지나면 결제사에 결과를 물어 확정하거나 취소한다. 끝내 알 수 없는 것만 사람에게 간다. (IDEM-009)

### 5. 되돌리기는 새 일이다

결제가 됐는데 좌석이 이미 팔렸다면 결제를 지우지 않고 **환불이라는 새 일**을 한다 — 보상이다. 보상도 두 번 될 수 있으니 멱등하게, 어디까지 했는지 남긴다. 다시 시도로 풀리는 실패에는 보상하지 않고, 메일이 나간 것처럼 되돌릴 수 없는 지점을 흐름마다 적는다. (IDEM-010 · 011)

다른 모듈을 부르다 실패했을 때 내 쪽이 어떤 상태로 남는지도 정한다. 나중에 해도 되는 일이면 직접 부르지 말고 나중에 할 일로 적는다 — 실패해도 전달기가 다시 시도한다. (IDEM-012)

## 결과

**얻는 것**
- 버튼을 두 번 눌러도, 앱이 다시 보내도 결제는 한 번이다 ([SCN-IDEM-01](references/scenarios.md)).
- 결과를 모르는 대기가 사람 손 없이 맞춰진다 ([SCN-IDEM-02](references/scenarios.md)).
- 받는 쪽을 더할 때 중복을 막는 법이 정해져 있다 ([SCN-IDEM-03](references/scenarios.md)).

**잃는 것**
- 받는 모듈마다 처리 기록이나 멱등 키 표가 는다.
- 대기 상태마다 기한과 마무리 규칙을 적어야 한다.
- 앱이 키를 만들어 보내야 한다.

**새로 생기는 결정**
- 멱등 키 오류의 응답 모양 (→ [[error-handling]])
- 마무리 작업을 어디서 돌릴지 (→ 배포)

## 대안과 비교

| 방식 | 핵심 | 언제 |
|---|---|---|
| 막지 않는다 | 다시 시도하면 두 번 | 두 번 돼도 되는 일만 |
| **돈 · 되돌릴 수 없는 일만 멱등 키, 받는 쪽은 모두 멱등** | 필요한 곳에만 | 기본값 |
| 모든 쓰기에 멱등 키 | 고민이 없다 | 앱 SDK 가 키를 저절로 붙여 줄 때 |
| "정확히 한 번" 전달 도구 | 도구를 믿는다 | 고르지 않음 — 웹훅 · 결제사는 그런 약속이 없다 |
| 긴 흐름 엔진 (사가 오케스트레이터) | 여러 단계를 한곳에서 | 단계가 다섯을 넘고 여러 서비스에 걸칠 때 |

AWS 는 다시 온 요청에 "이미 있다"를 주지 말라고 한다 — 부른 쪽은 그것을 자기가 만들었는지 알 수 없다.

## 내 프로젝트에선

> 🗂️ **내 프로젝트에선** (rag-ingestion, 스펙 065 → 072): "같은 문서를 두 번 넣지 않는다"가 문서에만 있고 코드에는 if-elif 로 흩어져 있었다. 리뷰에서 "개념과 코드의 괴리"로 잡혀 다시 만들었다. 여기서는 처음부터 한 곳의 규칙과 DB 제약(IDEM-001)으로 막는다.

## 용어 정리

> 정본은 [용어집](../../../glossary.md)이다.

| 용어 | 정의 |
|---|---|
| 멱등 (Idempotent) | 여러 번 해도 한 번 한 것과 결과가 같은 성질 |
| 멱등 키 (Idempotency Key) | 클라이언트가 요청마다 만들고, 다시 시도할 때 그대로 보내는 값 |
| 보상 (Compensating Transaction) | 앞에서 한 일을 되돌리는 새 일. 취소 · 환불처럼 앞의 기록을 지우지 않고 더한다 |
| 마무리 작업 | 기한이 지난 대기를 찾아 결과를 확인하고 확정하거나 되돌리는 정해진 작업 |

## 더 읽기

- [Stripe, Idempotent requests](https://docs.stripe.com/api/idempotent_requests) — 키를 누가 만들고 얼마나 두고 무엇을 돌려주나
- [Stripe, Designing robust and predictable APIs with idempotency](https://stripe.com/blog/idempotency) — 왜 알 수 없음이 문제인가
- [IETF, The Idempotency-Key HTTP Header Field](https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/) — 헤더와 오류 상태 코드 (초안)
- [AWS Builders' Library, Making retries safe with idempotent APIs](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/) — 같은 뜻의 답, 키와 일을 한 트랜잭션에
- [AWS Builders' Library, Timeouts, retries, and backoff with jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/) — 다시 시도를 한 곳에서
- [microservices.io, Idempotent consumer](https://microservices.io/patterns/communication-style/idempotent-consumer.html) — 처리한 메시지 기록하기
- [Microsoft, Compensating Transaction pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/compensating-transaction) — 보상도 실패할 수 있다

## 내 질문

_아직 없음 — 직접 읽으며 채운다. 이 절이 채워지기 전까지 이 문서는 에이전트 초안이다._

## 연결된 설계

- [[transactional-outbox]] — 한 번 이상 오는 메시지를 만드는 쪽
- [[data-persistence]] — 트랜잭션 안에서 바깥을 부르지 않기, 돈 기록은 더하기만
- [[modular-monolith]] — 처리 기록 표의 주인, 직접 호출과 이벤트
- [[hexagonal-architecture]] — 멱등 키를 받는 주도 어댑터

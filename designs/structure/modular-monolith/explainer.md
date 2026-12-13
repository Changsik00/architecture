---
type: explainer
design: modular-monolith
difficulty: 중
aliases: [모듈러 모놀리스, 모듈형 모놀리스]
tags: [architecture, explainer, structure, modularity, service-boundary]
---

# Modular Monolith (모듈러 모놀리스)

> **대상**: "마이크로서비스로 해야 하나?"를 고민하는 개발자, 커진 서비스 안에서 길을 잃은 개발자 · **원전**: [Martin Fowler, MonolithFirst (2015)](https://martinfowler.com/bliki/MonolithFirst.html) · [Kamil Grzybek, Modular Monolith: A Primer (2019)](https://www.kamilgrzybek.com/blog/posts/modular-monolith-primer)

## 상황

쇼핑몰 백엔드를 새로 만든다. 회원, 상품, 주문, 결제, 알림이 필요하다. 누군가는 "요즘은 마이크로서비스"라고 하고, 누군가는 "일단 하나로 만들자"고 한다. 둘 다 그럴듯해서 프로젝트마다 다시 논쟁한다.

## 문제

어느 쪽을 골라도 흔한 실패가 있다.

1. **처음부터 나눴을 때** — 주문 하나를 보려고 서비스 네 개를 띄운다. 주문과 결제가 다른 DB 에 있으니, 결제는 됐는데 주문이 없는 상황을 손으로 맞춘다. 그러다 "상품과 재고는 한 서비스였어야 했다"는 것을 뒤늦게 안다. 이미 나뉜 것을 다시 합치기는 어렵다.
2. **그냥 하나로 뒀을 때** — 2년 뒤, 알림만 떼어 내려는데 알림 코드가 회원 테이블을 조인하고, 주문 코드가 알림 테이블에 직접 쓴다. 무엇을 들고 나가야 할지 아무도 모른다.

Shopify 가 커진 모놀리스를 분석했더니 **모든 컴포넌트가 나머지의 절반 이상에 의존**하고 있었다. 나누지 않아서가 아니라, **경계가 없어서** 생긴 일이다.

## 고려할 힘

- **단순한 운영 vs 따로 배포** — 배포가 하나면 편하지만, 한 부분의 문제가 전체 배포를 막을 수 있다.
- **빠른 시작 vs 나중에 나누기** — 경계를 그으면 처음에 조금 느리고, 긋지 않으면 나중에 아주 느리다.
- **아는 만큼만 나눌 수 있다** — 업무를 잘 모를 때 그은 경계는 틀리기 쉽다. 코드 안의 경계는 옮기기 쉽지만 서비스 사이의 경계는 옮기기 어렵다.
- **편한 조회 vs 바꿀 자유** — 남의 테이블을 조인하면 화면이 금방 나오지만, 그 순간 그 테이블은 마음대로 바꿀 수 없는 약속이 된다.

## 해법

**배포는 하나로 두고, 안을 업무별 모듈로 나눈다.** 경계는 서비스만큼 또렷하게 긋되, 네트워크는 아직 사이에 두지 않는다.

```mermaid
flowchart LR
    subgraph app["배포 하나"]
        subgraph orders["주문 모듈"]
            OA(["공개 진입점"])
            OI["안쪽"]
        end
        subgraph payments["결제 모듈"]
            PA(["공개 진입점"])
            PI["안쪽"]
        end
        subgraph notices["알림 모듈"]
            NI["안쪽"]
        end
    end
    subgraph db["DB 하나"]
        OT[("주문 테이블")]
        PT[("결제 테이블")]
        NT[("알림 테이블")]
    end
    OI -->|"호출 — 승인됐나?"| PA
    NI -.->|"이벤트 받기 — 주문 완료"| OA
    OI --> OT
    PI --> PT
    NI --> NT
```

> 화살표는 **의존** 방향이다. 알림은 주문을 알지만 주문은 알림을 모른다. 그래서 알림을 없애거나 떼어 내도 주문은 그대로다.

네 가지만 지키면 된다.

1. **업무로 나눈다.** `controllers` · `services` 가 아니라 `orders` · `payments` 로 나눈다. 기능을 고칠 때 한 폴더에서 끝난다. (MODMONO-002)
2. **공개 진입점만 부른다.** 모듈마다 "남이 불러도 되는 것"을 정하고, 나머지는 안쪽으로 숨긴다. (MODMONO-003)
3. **테이블에 주인을 둔다.** DB 는 함께 쓰지만, 테이블마다 주인 모듈이 하나다. 남의 정보가 필요하면 주인에게 묻는다. (MODMONO-005)
4. **돌아오는 길을 만들지 않는다.** 주문이 결제를 부르면 결제는 주문을 부르지 않는다. (MODMONO-004)

### 모듈을 어디서 나누나

같은 낱말의 뜻이 달라지는 곳이 경계다. 주문의 "상품"은 가격이고 배송의 "상품"은 무게라면, 둘은 다른 모듈이다. DDD 에서는 이것을 바운디드 컨텍스트라고 부른다. 확실하지 않으면 **크게** 나눈다 — 나중에 쪼개기는 쉽다.

### 언제 떼어 내나

모듈이 있다고 서비스로 떼어 내야 하는 것은 아니다. 떼어 낼 이유는 세 가지뿐이다 — **부하가 다르거나, 팀이 다르거나, 보안 · 기술이 다를 때**. "코드가 깔끔해져서"는 이유가 아니다. 코드는 모듈로 이미 깔끔해졌다.

웹 서버와 배치 워커를 따로 띄우는 것은 떼어 낸 것이 아니다. 같은 코드를 두 모양으로 실행할 뿐이다.

### 헥사고날과는 어떻게 다른가

헥사고날은 모듈 **안**을, 모듈러 모놀리스는 모듈 **사이**를 정한다. 주문처럼 규칙이 많은 모듈은 안을 헥사고날로 짜고, 공지 등록처럼 넣고 빼는 것뿐인 모듈은 단순하게 둔다. 모든 모듈을 같은 모양으로 맞출 필요는 없다.

## 결과

**얻는 것**
- 배포도 운영도 하나다. 모듈 사이 호출은 함수 호출이라 빠르고, 실패할 일이 적다.
- 떼어 낼 때 무엇을 들고 나갈지 이미 정해져 있다 ([SCN-MODMONO-01](references/scenarios.md)).
- 테이블 모양을 바꿔도 다른 모듈이 깨지지 않는다 ([SCN-MODMONO-02](references/scenarios.md)).

**잃는 것**
- 여러 모듈의 데이터를 합친 화면이 번거로워진다. 각각 불러 합치거나, 주인이 읽기 전용 뷰를 내놓아야 한다.
- 주문과 포인트를 트랜잭션 하나로 묶지 못한다. 이벤트로 이어야 하고, 잠깐 어긋나는 순간이 생긴다.
- 경계는 폴더일 뿐이라 누구나 넘을 수 있다. 도구로 막지 않으면 무너진다.

**새로 생기는 결정**
- 경계를 무엇으로 막을지 (→ `architecture-tests`)
- 저장과 이벤트를 어떻게 함께 보장할지 (→ [[transactional-outbox]])

## 대안과 비교

| 구조 | 핵심 | 언제 |
|---|---|---|
| 경계 없는 모놀리스 | 하나로 만들고 나누지 않는다 | 업무가 하나뿐이거나 곧 버릴 것 |
| **모듈러 모놀리스** | 배포는 하나, 안은 업무별로 나눈다 | 기본값 |
| 마이크로서비스 | 업무마다 따로 배포한다 | 떼어 낼 신호가 실제로 나타났을 때 |
| 처음부터 마이크로서비스 ([Tilkov 2015](https://martinfowler.com/articles/dont-start-monolith.html)) | 모놀리스는 결국 얽히므로 처음부터 나눈다 | 팀이 여럿이고 잘 아는 시스템을 다시 만들 때 |

Tilkov 의 반론은 새겨들을 만하다. 모놀리스로 시작하면 "연결이 많이 생기는 것을 피하기가 극도로 어렵다"고 한다. 모듈러 모놀리스는 그 반론에 대한 답이다 — 연결을 **규칙으로** 막는다. 다만 규칙을 지키지 않으면 그의 말이 맞게 된다.

## 내 프로젝트에선

> 🗂️ **내 프로젝트에선** (RAG 수집 엔진, 스펙 기록): UI 와 백엔드가 섞인 채 시작했다가 중간에 나눴다. 나누는 일이 클린 아키텍처 재작업과 겹쳐 여러 스펙에 걸쳤다. 레퍼런스와 다른 점은 **경계를 처음에 긋지 않았다**는 것이다.

> 🗂️ **내 프로젝트에선** (Node/TS 모노레포 보일러플레이트): API 와 워커를 같은 저장소에서 띄운다. 이것은 이 문서의 기준으로 "배포 하나, 프로세스 둘"에 가깝다. 업무가 아직 없는 보일러플레이트라 업무별 모듈은 없다.

## 용어 정리

> 정본은 [용어집](../../../glossary.md)이다.

| 용어 | 정의 |
|---|---|
| 모놀리스 (Monolith) | 전체를 하나로 배포하는 서비스. 안이 나뉘어 있는지와는 상관없다 |
| 모듈러 모놀리스 (Modular Monolith) | 배포는 하나로 두고 안을 업무별 모듈로 나눈 구조 |
| 마이크로서비스 (Microservices) | 업무마다 따로 배포하고 데이터도 따로 갖는 서비스 여러 개로 나눈 구조 |
| 모듈 (Module) | 업무 하나를 맡은 최상위 폴더 |
| 공개 진입점 | 다른 모듈이 불러도 되는 함수와 그 입출력 타입, 내보내는 이벤트, 그리고 받아 주는 나중에 할 일 |
| 바운디드 컨텍스트 (Bounded Context) | 같은 낱말이 같은 뜻으로 통하는 범위. 모듈 경계를 긋는 기준이 된다 |

## 더 읽기

- [Martin Fowler, MonolithFirst (2015)](https://martinfowler.com/bliki/MonolithFirst.html) — 하나로 시작하라는 주장
- [Stefan Tilkov, Don't start with a monolith (2015)](https://martinfowler.com/articles/dont-start-monolith.html) — 바로 그 반론. 함께 읽어야 한다
- [Kamil Grzybek, Modular Monolith: A Primer (2019)](https://www.kamilgrzybek.com/blog/posts/modular-monolith-primer) — 모듈이란 무엇인가
- [Kamil Grzybek, Integration Styles (2020)](https://www.kamilgrzybek.com/blog/posts/modular-monolith-integration-styles) — 모듈끼리 부르는 네 가지 방법
- [Philip Müller, Under Deconstruction: The State of Shopify's Monolith (2020)](https://shopify.engineering/shopify-monolith) — 이미 커진 모놀리스를 나눈 경험
- [Martin Fowler, MicroservicePrerequisites (2014)](https://martinfowler.com/bliki/MicroservicePrerequisites.html) — 떼어 내기 전에 갖출 것

## 내 질문

_아직 없음 — 직접 읽으며 채운다. 이 절이 채워지기 전까지 이 문서는 에이전트 초안이다._

## 연결된 설계

- [[hexagonal-architecture]] — 모듈 안의 구조
- [[monorepo]] — 저장소와 패키지
- [[architecture-tests]] — 모듈 경계를 도구로 막을 때
- [[data-persistence]] — 테이블을 담는 DB 와 트랜잭션
- [[transactional-outbox]] — 저장과 이벤트 발행을 함께 보장할 때

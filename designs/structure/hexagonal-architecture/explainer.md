---
type: explainer
design: hexagonal-architecture
difficulty: 중
aliases: [헥사고날 아키텍처, 포트와 어댑터, Ports and Adapters, 육각형 아키텍처]
tags: [architecture, explainer, structure, layering, dependency-inversion]
---

# Hexagonal Architecture (헥사고날 아키텍처)

> **대상**: 서비스 구조를 처음 정하거나, "왜 도메인이 DB 를 몰라야 하나"가 와닿지 않는 개발자 · **원전**: [Alistair Cockburn, Hexagonal Architecture (2005)](https://alistair.cockburn.us/hexagonal-architecture/)

## 상황

서비스는 대개 세 종류의 것과 엮인다 — 요청을 보내는 쪽(웹 · CLI · 다른 서비스 · 배치), 업무 규칙 자체, 그리고 데이터를 저장하거나 외부에 알리는 쪽(DB · 외부 API · 메시지 큐). 처음엔 프레임워크가 주는 구조(컨트롤러 → 서비스 → 레포지토리)를 그대로 따라 쓰고, 그때는 아무 문제가 없어 보인다.

## 문제

시간이 지나면 두 증상이 나타난다.

1. **업무 규칙이 바깥으로 샌다** — 할인 계산이 컨트롤러에 한 줄, SQL 쿼리 조건에 한 줄, 배치 스크립트에 한 줄씩 흩어진다. 같은 규칙을 고치려면 세 곳을 찾아야 한다.
2. **업무 규칙이 바깥에 묶인다** — 할인 규칙 하나를 테스트하려는데 DB 를 띄워야 하고, ORM 을 바꾸려니 도메인 클래스 전체가 흔들린다.

Cockburn 은 이 둘을 **같은 설계 실수**, 즉 업무 로직과 외부 요소가 얽힌 것으로 진단했다. 계층 그림(표현 → 도메인 → 데이터)을 그려 두어도 "사람들은 계층 그림의 선을 진지하게 받아들이지 않는다"고 했다 — 선이 왜 거기 있는지 구조가 강제하지 않기 때문이다.

## 고려할 힘

- **교체 가능성 vs 간접 비용** — 바깥 기술을 갈아 끼우려면 사이에 인터페이스가 필요하지만, 인터페이스 하나마다 코드와 이해 비용이 붙는다.
- **테스트 속도 vs 실제와의 거리** — DB 없이 돌면 빠르지만, 대체 구현이 실제 DB 와 다르게 동작할 위험이 있다.
- **프레임워크 편의 vs 독립성** — 프레임워크의 애너테이션 · 모델을 도메인에 바로 쓰면 빠르지만, 도메인이 프레임워크의 수명에 묶인다.
- **구조의 명확성 vs 층의 수** — 층이 많을수록 자리가 분명하지만, 층을 넘을 때마다 데이터 변환이 늘어난다.

## 해법

애플리케이션을 **안(코어)** 과 **밖(어댑터)** 으로 나누고, 둘은 **포트**로만 대화한다.

- **포트** — "목적이 있는 대화" 하나. 코어가 정의하는 인터페이스다. 기술이 아니라 목적으로 자른다 (`주문을 저장한다` 이지 `SQL 을 실행한다` 가 아니다).
- **어댑터** — 포트를 바깥 기술의 신호로 바꾸는 것. 기술마다 하나.
- **주도(driving) 쪽** — 코어를 *부르는* 바깥: 웹 핸들러 · CLI · 컨슈머 · **테스트 하네스**. 어댑터가 코어의 진입 포트를 호출한다.
- **피주도(driven) 쪽** — 코어가 *부르는* 바깥: 저장소 · 외부 API · 메시지 발행. 코어가 정의한 포트를 어댑터가 구현하고, 조립 시점에 주입된다.

어느 쪽이든 **소스 의존은 밖에서 안으로만** 향한다. 피주도 쪽은 호출 방향(코어 → 저장소)과 의존 방향(저장소 어댑터 → 코어의 포트)이 반대가 되는데, 이것이 의존성 역전이다.

```mermaid
flowchart LR
    subgraph driving[주도 어댑터]
        H[HTTP 핸들러]
        C[큐 컨슈머]
        T[테스트 하네스]
    end
    subgraph core[코어]
        subgraph app[애플리케이션]
            IN([주도 포트<br/>유스케이스 진입점])
            OUT([피주도 포트<br/>OrderStore · PaymentGateway])
        end
        subgraph dom[도메인]
            D[엔티티 · 값 객체<br/>도메인 서비스]
        end
    end
    subgraph driven[피주도 어댑터]
        DB[(관계형 DB 저장소)]
        MEM[(인메모리 저장소)]
        PG[결제사 클라이언트]
    end
    H --> IN
    C --> IN
    T --> IN
    app --> D
    DB -. 구현 .-> OUT
    MEM -. 구현 .-> OUT
    PG -. 구현 .-> OUT
```

> 화살표는 모두 **의존** 방향이다. 점선은 "포트를 구현한다". 코어에서 바깥으로 나가는 화살표는 하나도 없다.

우리 기본값은 여기에 **코어 2층**을 더한다 — 업무 규칙이 사는 도메인과, 유스케이스를 조율하고 포트를 가진 애플리케이션. 원전은 코어 내부를 정하지 않지만, 업무 규칙이 자라는 서비스에서는 둘이 섞이지 않게 자리를 나눠 두는 편이 낫다 (규칙: HEX-007, HEX-008).

육각형 모양에는 뜻이 없다. Cockburn 은 "6이라는 숫자가 중요해서 육각형인 게 아니다" — 포트를 그릴 자리를 넉넉히 주려는 그림일 뿐이라고 했다. 실제 포트는 보통 두세 개에서 네 개 정도다.

## 결과

**얻는 것**
- UI · DB 없이 업무 규칙을 테스트한다 — 테스트 하네스가 주도 어댑터, 인메모리 저장소가 피주도 어댑터가 된다 ([SCN-HEX-03](references/scenarios.md)).
- 바깥 기술 교체가 어댑터 교체로 끝난다 ([SCN-HEX-01](references/scenarios.md)). 진입 채널 추가도 어댑터 추가로 끝난다 ([SCN-HEX-02](references/scenarios.md)).
- 지시 · 리뷰할 때 위치를 이름으로 말할 수 있다 — "이건 피주도 어댑터로", "포트를 하나 추가해".

**잃는 것**
- 포트 · 어댑터 · 조립 코드가 늘어난다. 작은 CRUD 에서는 순수한 간접 비용이다.
- 바깥 데이터 ↔ 코어 타입 매핑이 생긴다.
- 인메모리 대체 구현이 실제 저장소와 다르게 동작할 수 있다 — 어댑터 자체는 실제 인프라로 따로 테스트해야 한다.

**새로 생기는 결정**
- 최상위를 기능 모듈로 나눌지 (→ `modular-monolith`)
- 의존 방향을 무엇으로 계속 강제할지 (→ `architecture-tests`)
- 경계를 넘는 데이터의 형식과 에러 표현

## 대안과 비교

| 구조 | 핵심 | 헥사고날과의 관계 | 언제 |
|---|---|---|---|
| 전통 계층형 ([Fowler](https://martinfowler.com/bliki/PresentationDomainDataLayering.html)) | 표현 → 도메인 → 데이터, 위에서 아래로 의존 | 도메인이 데이터 계층에 의존한다. Fowler 도 도메인이 데이터를 모르게 한 변형을 "흔히 헥사고날이라 부른다"고 소개 | 로직이 거의 없는 CRUD |
| Onion ([Palermo 2008](https://jeffreypalermo.com/2008/07/the-onion-architecture-part-1/)) | 도메인 모델이 중심, 바깥 층은 안쪽만 의존, 저장소 인터페이스는 도메인 바로 바깥 | Cockburn 을 인용하며 "인프라를 바깥으로 빼고 어댑터를 쓴다"는 전제를 공유. 코어 안 층을 그린 버전 | 수명이 길고 업무 규칙이 복잡한 앱 |
| Clean ([Martin 2012](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)) | 의존 규칙: 소스 의존은 안쪽으로만. Entities · Use Cases · Interface Adapters · Frameworks | 헥사고날 · Onion 등을 "하나의 실행 가능한 생각"으로 묶은 것. 원 4개는 도식일 뿐 고정이 아니라고 명시 | 같은 계열 — 어휘의 차이 |
| 버티컬 슬라이스 ([Bogard 2018](https://www.jimmybogard.com/vertical-slice-architecture/)) | 요청 단위로 앞단~뒷단을 묶는다. "변경 축을 따라 결합" | 층으로 자르지 않고 기능으로 자른다. 슬라이스 안에서 포트를 쓸 수는 있다 | 요청별 로직이 얇고 독립적일 때 |

[Graça 의 Explicit Architecture](https://herbertograca.com/2017/11/16/explicit-architecture-01-ddd-hexagonal-onion-clean-cqrs-how-i-put-it-all-together/) 는 이 계열을 한 그림으로 합친다 — 바깥은 헥사고날(주도 · 피주도 포트와 어댑터), 안은 Onion · DDD 식 층(애플리케이션 · 도메인). 우리 기본값(바깥 경계 + 코어 2층)이 이 모양이다.

## 내 프로젝트에선

> 🗂️ **내 프로젝트에선** (RAG 수집 엔진, 스펙 기록): 클린 아키텍처로 시작해 인프라 정리 · UI/백엔드 분리 · 의존 규칙 강제 · 3계층 재리팩터링까지, 스펙 78개 중 8개를 구조 재작업에 썼다. 리팩터링 한 번에 import 경로가 바뀌어 테스트 6개가 깨지기도 했다. 레퍼런스와 다른 점은 **구조를 처음에 정하지 않고 문제가 생길 때마다 덧댔다**는 것 — 층 수(4 → 3)가 흔들린 것도 원전이 층 수를 고정하지 않는다는 걸 몰랐기 때문이다.

> 🗂️ **내 프로젝트에선** (멀티 에이전트 토론 서버, 아키텍처 문서): 클린 아키텍처 설명과 "안쪽에서 바깥쪽으로 개발" 가이드를 썼지만, 같은 규칙을 다른 프로젝트 constitution 에 복사했고 둘이 서로 달라졌다. 이 설계를 한 곳에 두고 프로젝트는 가리키게 한 이유다.

## 용어 정리

> 정본은 [용어집](../../../glossary.md)이다.

| 용어 | 정의 |
|---|---|
| 코어 (Core) | 바깥 기술을 모르는 안쪽 — 도메인 + 애플리케이션 |
| 포트 (Port) | 코어가 정의하는, 목적이 있는 대화 하나의 인터페이스 |
| 어댑터 (Adapter) | 포트를 특정 바깥 기술의 신호로 바꾸는 구현 |
| 주도 / 피주도 (Driving / Driven) | 대화를 시작하는 쪽이 바깥이면 주도, 코어면 피주도 (원전의 primary / secondary) |
| 조립 (Composition Root) | 어댑터를 만들어 포트에 꽂는, 코어 바깥의 한 곳 |
| 의존성 역전 (Dependency Inversion) | 상위 정책이 하위 구현에 의존하지 않고, 둘 다 추상(포트)에 의존하게 하는 것 |

## 더 읽기

- [Alistair Cockburn, Hexagonal Architecture (2005)](https://alistair.cockburn.us/hexagonal-architecture/) — 원전. 의도 · 포트 · 어댑터 · 테스트 하네스
- [Robert C. Martin, The Clean Architecture (2012)](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html) — 의존 규칙, 경계를 넘는 데이터
- [Jeffrey Palermo, The Onion Architecture (2008)](https://jeffreypalermo.com/2008/07/the-onion-architecture-part-1/) — 코어 안 층, 저장소 인터페이스의 위치
- [Herberto Graça, Explicit Architecture (2017)](https://herbertograca.com/2017/11/16/explicit-architecture-01-ddd-hexagonal-onion-clean-cqrs-how-i-put-it-all-together/) — 헥사고날 · Onion · Clean · DDD 를 한 그림으로
- [Martin Fowler, Presentation Domain Data Layering (2015)](https://martinfowler.com/bliki/PresentationDomainDataLayering.html) — 계층형의 기본과 헥사고날 변형
- [Jimmy Bogard, Vertical Slice Architecture (2018)](https://www.jimmybogard.com/vertical-slice-architecture/) — 층 대신 기능으로 자르는 대안

## 내 질문

_아직 없음 — 직접 읽으며 채운다. 이 절이 채워지기 전까지 이 문서는 에이전트 초안이다._

## 연결된 설계

- [[modular-monolith]] — 최상위를 업무 모듈로 나눌 때
- [[architecture-tests]] — 의존 방향을 도구로 막을 때
- [[data-persistence]] — 포트 뒤에 둘 저장소와 트랜잭션
- [[transactional-outbox]] — 저장과 이벤트 발행을 함께 보장할 때 (예정)

---
type: research
date: 2026-12-11
status: 결정됨
tags: [architecture, research, structure, modular-monolith]
---

# 서비스를 하나로 둘까, 나눌까 — 선택지 비교

> spec-03-01. 새 백엔드를 시작할 때 배포를 하나로 둘지 여럿으로 나눌지, 하나로 둔다면 안을 어떻게 나눌지 정한다.

## 결론 먼저 (권장안)

**배포는 하나로 시작하고, 안을 업무별 모듈로 나눈다(모듈러 모놀리스).** 따로 떼어 내는 것은 정해 둔 신호가 나타났을 때만 한다.

| # | 정할 것 | 권장안 |
|---|---|---|
| ① | 기본값 | 모듈러 모놀리스 |
| ② | 모듈을 나누는 기준 | 업무 (주문 · 결제 · 회원). 기술 층(컨트롤러 · 서비스 · 저장소)으로 나누지 않는다 |
| ③ | 모듈끼리 부르는 방법 | 상대 모듈의 **공개 진입점만** 직접 호출. 나중에 알려도 되는 일은 이벤트. 서로 물고 물리는 호출은 금지 |
| ④ | 데이터 | DB 는 하나, **테이블은 모듈마다 주인이 있다**. 남의 테이블은 읽지도 쓰지도 않는다 |
| ⑤ | 떼어 내는 때 | 신호 3가지 중 하나가 있고, 준비 2가지가 갖춰졌을 때 |
| ⑥ | 헥사고날과의 관계 | 모듈마다 따로 정한다. 업무 규칙이 있는 모듈은 헥사고날, 넣고 빼는 것뿐인 모듈은 단순하게 |

---

## ① 기본값

| 선택지 | 장점 | 단점 | 언제 고르나 |
|---|---|---|---|
| **A. 모놀리스 (경계 없음)** | 가장 빨리 시작한다 | 모든 것이 서로 얽혀 나중에 떼어 낼 수 없다. Shopify 는 분석해 보니 "모든 컴포넌트가 나머지의 절반 이상에 의존"했다 ([Müller 2020](https://shopify.engineering/shopify-monolith)) | 업무가 하나뿐이거나 곧 버릴 것 |
| **B. 모듈러 모놀리스** | 배포 · 운영은 A 만큼 단순하고, 경계가 있어 나중에 떼어 낼 수 있다 | 경계를 스스로 지켜야 한다 (도구로 막는 것은 spec-03-03) | **권장** |
| **C. 마이크로서비스로 시작** | 팀마다 따로 배포한다. 경계를 넘기가 어려워 저절로 지켜진다 | 비용과 위험이 먼저 붙는다 — "다루기 너무 복잡한 시스템이 아니면 고려하지도 마라" ([Fowler 2015](https://martinfowler.com/bliki/MicroservicePremium.html)) | 팀이 여럿이고, 이미 잘 아는 시스템을 다시 만들 때 |

**A 를 고르지 않는 이유와 C 를 고르지 않는 이유는 다르다.** Fowler 는 "성공한 마이크로서비스는 거의 다 커진 모놀리스를 쪼갠 것"이고 처음부터 나눈 것은 "심각한 문제에 빠졌다"고 한다 ([MonolithFirst 2015](https://martinfowler.com/bliki/MonolithFirst.html)). 반대로 [Tilkov 2015](https://martinfowler.com/articles/dont-start-monolith.html) 는 모놀리스로 시작하면 연결이 너무 많이 생겨 나중에 쪼개기가 "극도로 어렵다"고 한다. B 는 두 주장을 함께 받는다 — 배포는 하나로 두되(Fowler), 조각은 처음부터 나눈다(Tilkov). Fowler 도 "모놀리스 안의 모듈성에는 신경 쓰라"고 덧붙였다.

> **내가 썼던 방식**: service-foundry 는 API 서버 하나와 워커 하나를 한 저장소에서 배포한다. 패키지는 기술 층(core · adapter)으로 나뉘어 있어 업무별 모듈과는 다르다. rag-ingestion 은 나중에 UI 와 백엔드를 분리하면서 구조를 다시 짰다.

## ② 모듈을 나누는 기준

- **업무로 나눈다.** Grzybek 은 층이 "업무 기능이 아니라 기술을 제공한다"며 업무 모듈을 권한다 ([2019](https://www.kamilgrzybek.com/blog/posts/modular-monolith-primer)). Richardson 도 "기술 층이 아니라 업무 도메인"으로 짜라고 한다 ([2023](https://microservices.io/post/architecture/2023/07/31/how-modular-can-your-monolith-go-part-1.html)).
- **경계는 말이 달라지는 곳이다.** 같은 "상품"이 주문에서는 가격이고 배송에서는 무게라면 다른 모듈이다 ([Bounded Context, Fowler 2014](https://martinfowler.com/bliki/BoundedContext.html)).
- **모르겠으면 크게 나눈다.** 나중에 쪼개는 것이 합치는 것보다 쉽다 ([Microsoft](https://learn.microsoft.com/en-us/azure/architecture/microservices/model/microservice-boundaries): "확실하지 않으면 굵게 시작하라").
- **업무가 하나면 나누지 않는다.** 모듈 하나짜리는 헥사고날만으로 충분하다.

## ③ 모듈끼리 부르는 방법

| 선택지 | 장점 | 단점 |
|---|---|---|
| **공개 진입점을 직접 호출** (+ 이벤트) | 단순하다. 호출을 따라가며 읽을 수 있다 | 상대 모듈의 공개 진입점 모양을 안다 |
| **항상 포트로 감싸기** — 부르는 쪽이 포트를 정의하고 어댑터가 상대를 호출 ([Grzybek 2020](https://www.kamilgrzybek.com/blog/posts/modular-monolith-domain-centric-design)) | 떼어 낼 때 어댑터만 바꾸면 된다 | 모듈 사이 호출마다 포트와 어댑터가 하나씩 는다 |
| **이벤트만** | 가장 느슨하다 | 바로 답이 필요한 조회에 맞지 않고, 흐름을 따라가기 어렵다 |

권장은 첫째다. Grzybek 도 "직접 호출과 메시징을 함께 쓰는 것이 대개 최선"이라 한다 ([2020](https://www.kamilgrzybek.com/blog/posts/modular-monolith-integration-styles)). **안쪽을 부르지 않고 공개 진입점만 부른다**는 것이 핵심이고, Spring Modulith 도 이것을 기본 규칙으로 둔다 ([문서](https://docs.spring.io/spring-modulith/reference/fundamentals.html)). 곧 떼어 낼 것이 분명한 모듈만 포트로 감싸면 된다.

## ④ 데이터

| 선택지 | 장점 | 단점 |
|---|---|---|
| **테이블마다 주인 모듈, 남의 것은 읽지도 쓰지도 않음** | 테이블 모양을 바꿔도 다른 모듈이 안 깨진다. 떼어 낼 때 데이터가 따라간다 | 두 모듈의 데이터를 합친 화면은 각각 불러 합쳐야 한다 |
| **쓰기는 주인만, 읽기는 아무나** | 조인 한 번으로 화면을 만든다 | 테이블 모양이 곧 공개 약속이 된다. 바꾸면 남이 깨진다 |
| **모듈마다 DB 를 따로** | 가장 확실히 막는다 | 운영할 DB 가 늘고, 하나로 배포하는 장점이 줄어든다 |

권장은 첫째다. Grzybek 은 "모듈의 데이터는 비공개여야 한다"고 하고([2020](https://www.kamilgrzybek.com/blog/posts/modular-monolith-domain-centric-design)), Richardson 은 테이블 구분이나 스키마 구분이 비용이 가장 낮다고 한다([Database per Service](https://microservices.io/patterns/data/database-per-service.html)). 합친 화면이 꼭 필요하면 **읽기 전용 뷰를 공개 진입점으로** 내놓는 예외를 둔다.

## ⑤ 떼어 내는 때

**신호** — 하나라도 사실이면 떼어 낼 후보다.

1. **부하나 가용성이 다르다** — 이 부분만 따로 늘리거나, 다른 부분이 죽어도 살아 있어야 한다.
2. **배포하는 팀이 다르다** — 다른 팀이 서로 기다리지 않고 배포해야 한다.
3. **보안이나 기술이 다르다** — 따로 격리해야 하거나, 다른 언어로만 할 수 있다.

**준비** — 둘 다 갖춰져야 떼어 낸다.

1. 배포와 감시가 자동이다 ([Fowler 2014](https://martinfowler.com/bliki/MicroservicePrerequisites.html)).
2. 그 모듈이 이미 자기 테이블과 공개 진입점만 쓴다. 데이터를 나누지 못한 채 나누면 "마이크로서비스가 아니다" ([Dehghani 2018](https://martinfowler.com/articles/break-monolith-into-microservices.html)).

**떼어 내는 것이 아닌 것** — 같은 코드를 웹과 워커 두 프로세스로 띄우는 것은 나눈 것이 아니다. 함께 배포되고 데이터도 함께 쓴다. ([12factor](https://12factor.net/concurrency) 가 웹 · 워커를 한 앱의 프로세스 종류로 다룬다는 데서 우리가 내린 해석이다.)

**이유가 되지 않는 것** — "코드가 깔끔해져서", "요즘 다들 그래서".

## ⑥ 헥사고날과의 관계

- 이 설계는 **모듈 사이**, 헥사고날은 **모듈 안**을 정한다. 겹치지 않는다.
- 모듈마다 안쪽 구조를 따로 고른다. Grzybek 은 층 구성이 모듈 전체에 걸친 결정일 필요도 없다고 한다 ([2020](https://www.kamilgrzybek.com/blog/posts/modular-monolith-domain-centric-design)).
- 폴더는 **업무가 먼저, 층이 나중**이다.

```
src/
  orders/          ← 모듈 (업무 규칙 있음 → 헥사고날)
    core/  adapters/
  payments/        ← 모듈
    core/  adapters/
  notices/         ← 모듈 (공지 등록뿐 → 단순 구조)
  main             ← 조립: 모듈을 이어 붙인다
```

---

## 조사 한계

- Prime Video 가 서비스를 하나로 합친 사례는 원문 주소가 바뀌어 읽지 못했고, 근거로 쓰지 않았다.
- 원전 어디에도 "팀 몇 명부터" 같은 숫자 기준은 없다. 그래서 신호를 숫자가 아니라 상황으로 적었다.

## 결정

2026-12-11, 사용자 선택 — 권장안 그대로.

| # | 결정 |
|---|---|
| ① 기본값 | 모듈러 모놀리스 — 하나로 배포 + 업무별 모듈 |
| ③ 호출 | 공개 진입점 직접 호출, 나중에 알려도 되는 일은 이벤트 |
| ④ 데이터 | DB 하나, 남의 테이블은 읽지도 쓰지도 않음 (공개한 읽기 전용 뷰는 예외) |

② · ⑤ · ⑥ 은 권장안대로 두기로 했다.

**반영**: [modular-monolith](../../designs/structure/modular-monolith/SKILL.md) (MODMONO-001 ~ 010)

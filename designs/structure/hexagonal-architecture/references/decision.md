---
type: decision
design: hexagonal-architecture
status: proposed
decided: 2026-12-10
superseded_by: 없음
tags: [architecture, decision, structure]
---

# Hexagonal Architecture — 우리 기본값

## 배경

비즈니스 로직이 UI · DB · 외부 API 와 얽히면 로직을 따로 테스트할 수 없고, 바깥 기술을 바꿀 때마다 로직이 같이 흔들린다. Cockburn 은 이 두 증상을 "같은 설계 실수" — 로직과 외부 요소의 얽힘 — 로 진단했다. 이전 프로젝트(rag-ingestion)는 계층 구조를 미리 정하지 않아 스펙 78개 중 8개를 계층 · 의존 규칙 재작업에 썼다. 무엇을 안에 두고, 바깥과 어떻게 대화하며, 의존이 어느 쪽을 향하는지를 프로젝트 시작 전에 정해 둔다.

## 결정

비즈니스 로직이 있는 서비스는 **헥사고날(포트와 어댑터)** 을 기본으로 한다. 코어(도메인 + 애플리케이션)는 **자기가 소유한 포트**로만 바깥과 대화하고, 어댑터는 포트를 호출(주도)하거나 구현(피주도)하며, 소스 의존은 항상 **어댑터 → 코어** 방향이다. 코어 안은 **도메인 ← 애플리케이션 2층**을 권장한다.

## 선택지 비교

| 선택지 | 장점 | 단점 | 언제 고르나 |
|---|---|---|---|
| **A. 순수 헥사고날** — 안/밖 + 포트 · 어댑터, 코어 내부는 규정 없음 ([Cockburn 2005](https://alistair.cockburn.us/hexagonal-architecture/)) | 원전 그대로, 규칙이 가장 적다. 포트 2~4개면 충분 | 코어 안에서 유스케이스 조율과 업무 규칙이 섞여도 막을 기준이 없다 | 코어가 작고 유스케이스가 몇 개 안 될 때 |
| **B. 헥사고날 + 코어 2층** — 애플리케이션(유스케이스 · 포트) / 도메인(엔티티 · 값 객체 · 도메인 서비스) ([Graça 2017](https://herbertograca.com/2017/11/16/explicit-architecture-01-ddd-hexagonal-onion-clean-cqrs-how-i-put-it-all-together/), [Palermo 2008](https://jeffreypalermo.com/2008/07/the-onion-architecture-part-1/)) | 바깥 경계는 A 와 같고, 안쪽에 업무 규칙의 자리가 생긴다. Onion · Clean 과 어휘가 통한다 | A 보다 규칙 하나 많음. 작은 서비스에선 2층이 과할 수 있다 (그래서 `SHOULD`) | **기본값** — 수명이 길고 업무 규칙이 자라는 서비스 |
| **C. 클린 4원 고정** — Entities · Use Cases · Interface Adapters · Frameworks & Drivers ([Martin 2012](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)) | 층 이름 · 위치가 가장 구체적, 자료가 많다 | Martin 스스로 "원은 도식일 뿐, 4개라는 규칙은 없다" — 4층 고정은 원전보다 엄격. 층 사이 매핑 비용. **내가 썼던 방식**: Thingking · rag-ingestion 이 클린 4계층으로 시작해 3계층으로 재리팩터링 | 팀이 클린 어휘에 익숙하고 경계마다 DTO 변환을 감당할 때 |
| **D. 전통 계층형** — 표현 → 도메인 → 데이터 ([Fowler 2015](https://martinfowler.com/bliki/PresentationDomainDataLayering.html)) | 가장 익숙하고 단순 | 도메인이 데이터 계층에 의존 → DB 없이 로직 테스트가 어렵다. Fowler 도 도메인이 데이터에 의존하지 않는 변형을 "흔히 헥사고날이라 부른다"고 소개 | 로직이 거의 없는 CRUD · 짧은 수명 |
| **E. 버티컬 슬라이스** — 요청 단위로 앞단~뒷단을 묶음 ([Bogard 2018](https://www.jimmybogard.com/vertical-slice-architecture/)) | 변경 축(기능)으로 묶여 한 기능 수정이 한 곳에서 끝난다 | 슬라이스 간 공통 업무 규칙의 자리가 약하다. 리팩터링 역량을 전제 | 요청별 로직이 얇고 서로 독립적일 때. 슬라이스 안에서 포트를 쓸 수도 있다 |

## 결과

- **얻는 것**: UI · DB 없이 코어를 테스트할 수 있다 (Cockburn: 테스트 하네스가 주도 어댑터, 인메모리 저장소가 피주도 어댑터). DB · 메시징 · 외부 API 교체가 어댑터 교체로 끝난다. 지시할 때 "포트를 하나 추가해" · "이건 어댑터에 둬" 처럼 위치를 이름으로 말할 수 있다.
- **잃는 것**: 포트 인터페이스 · 어댑터 · 조립 코드가 늘어난다. 바깥 데이터를 코어 형태로 바꾸는 매핑이 생긴다.
- **새로 생기는 결정**: 최상위를 기능 모듈로 나눌지(→ `modular-monolith`, Phase 3) · 의존 방향을 무엇으로 강제할지(아키텍처 테스트 등, Phase 3) · 경계를 넘는 데이터 형식.

## 벗어나도 되는 경우

- 로직이 거의 없는 CRUD · 관리 화면 · 짧은 수명의 스크립트 — D 또는 프레임워크 기본 구조 (Palermo: "작은 웹사이트에는 맞지 않는다").
- 요청별 로직이 얇고 서로 독립적인 서비스 — E. 단, 슬라이스가 외부 시스템을 직접 부르는 지점은 포트로 감싸는 것을 고려.
- 코어가 아주 작은 서비스 — A (2층 `SHOULD` 를 생략, 이유를 남긴다).

## 재검토 조건

- 포트가 기술 API 를 그대로 흉내 낸다 (포트 이름이 `SqlXxx` · `S3Xxx`) — 포트를 목적이 아닌 기술로 자르고 있다는 신호.
- 포트마다 구현이 하나뿐이고 테스트에서도 대체하지 않는다 — 간접 비용만 내고 있다.
- 기능 하나 고치는 데 매번 층 3개 이상을 건드린다 — E 또는 모듈 분리를 검토.
- 코어가 비대해져 유스케이스끼리 서로 부른다 — 최상위 모듈 분리(`modular-monolith`) 신호.

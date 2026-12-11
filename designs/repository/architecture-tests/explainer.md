---
type: explainer
design: architecture-tests
difficulty: 중
aliases: [아키텍처 테스트, architecture tests]
tags: [architecture, explainer, repository, fitness-function, dependency]
---

# Architecture Tests (아키텍처 테스트)

> **대상**: 정해 둔 구조가 석 달 뒤에도 그대로일지 걱정되는 개발자, 코드를 에이전트에게 맡기는 개발자 · **원전**: [Paul · Wang, Fitness function-driven development (2019)](https://www.thoughtworks.com/insights/articles/fitness-function-driven-development) · [Shopify, A Packwerk Retrospective (2024)](https://railsatscale.com/2024-01-26-a-packwerk-retrospective/)

## 상황

헥사고날로 하기로 했다. 문서에도 적고 에이전트에게도 알렸다. 첫 주에는 모두 잘 지킨다. 석 달 뒤 코드를 열어 보니 도메인 폴더에서 SQLAlchemy 를 불러오고 있다. 언제부터였는지 아무도 모른다.

## 문제

1. **한 줄이면 무너진다.** import 한 줄은 리뷰에서 눈에 띄지 않는다.
2. **한 번 어기면 본보기가 된다.** 다음 사람도, 에이전트도 있는 코드를 보고 따라 한다.
3. **고치는 값이 시간과 함께 커진다.** 첫날 한 줄이던 것이 석 달 뒤에는 파일 40개다.

에이전트가 코드를 쓰면 더 빨라진다. 만드는 양이 많은 만큼 어긴 것도 빨리 쌓이고, 사람이 눈으로 따라가기 어렵다.

## 고려할 힘

- **빨리 만들고 싶다** vs **구조를 지키고 싶다**
- **도구는 지치지 않는다** vs **도구는 뜻을 모른다**
- **엄하면 어길 수 없다** vs **엄하면 예외를 만든다**

## 해법

**구조 규칙을 테스트처럼 만든다.** 어기면 빨간불이 켜지고 합칠 수 없다.

```mermaid
flowchart LR
    A["에이전트가<br/>코드를 쓴다"] --> B{"작업 끝<br/>검사"}
    B -->|"실패 — HEX-003"| A
    B -->|통과| C{"CI<br/>같은 검사"}
    C -->|실패| A
    C -->|통과| D["사람이 리뷰<br/>도구가 못 보는 것"]
```

> 검사가 두 번 있지만 같은 명령이다. 앞의 것은 빨리 알려 주고, 뒤의 것은 빠져나가지 못하게 한다.

1. **첫 커밋부터 켠다.** 어긴 것이 0개일 때가 가장 싸다. (ARCHTEST-004)
2. **경고가 아니라 막는다.** 노란불은 아무도 보지 않는다. (ARCHTEST-002)
3. **실패한 이름에 규칙 ID 를 넣는다.** 에이전트가 `HEX-003` 을 보고 규칙을 찾아 스스로 고친다. (ARCHTEST-003)
4. **한 번은 일부러 어겨 본다.** 폴더 이름을 잘못 적은 검사는 늘 초록불이다. (ARCHTEST-009)

### 도구가 보는 것과 못 보는 것

도구는 **파일이 파일을 불러오는 것**만 본다.

| 어긴 것 | 도구가 보나 |
|---|:---:|
| 도메인에서 SQLAlchemy 를 import 했다 | 본다 |
| 주문 모듈이 결제 모듈의 안쪽 파일을 import 했다 | 본다 |
| 주문과 결제가 서로 import 한다 | 본다 |
| 주문 모듈이 **SQL 로** 결제 테이블을 읽는다 | 못 본다 |
| 연체료 계산이 HTTP 핸들러 안에 있다 | 못 본다 |
| 화면이 서버 폴더의 JSON 파일을 **경로로** 읽는다 | 못 본다 |

그래서 초록불은 "지켰다"가 아니라 "**import 는** 지켰다"는 뜻이다. 나머지는 목록으로 적어 두고 사람이 본다. (ARCHTEST-011)

### 초록불이어야 합칠 수 있게 하려면

GitHub 에서 "검사가 통과해야 머지"를 걸려면 브랜치를 보호해야 한다. **무료 요금제의 비공개 저장소에는 이 기능이 없다.** 검사가 빨간불이어도 머지 단추가 눌린다. 공개 저장소로 두거나 Pro 이상을 쓴다.

### 이미 어긴 코드가 있다면

다 고친 다음에 켜려면 영영 못 켠다. 지금 어긴 것만 목록(**기준선**)에 적어 눈감아 주고, 새로 어기는 것부터 막는다.

Shopify 도 이렇게 했다. 그런데 목록이 아주 커졌다. 도구가 문제를 찾는 속도가 사람이 고치는 속도보다 빨랐다. 그래서 우리는 한 가지를 더한다 — **목록은 줄기만 한다.** (ARCHTEST-006)

### 검사가 자꾸 실패한다면

둘 중 하나다. 코드가 틀렸거나, **경계가 틀렸거나**. 늘 함께 바뀌는 두 모듈을 나눠 놓았다면 검사가 실패하는 것이 당연하다. 그때는 예외를 더할 것이 아니라 경계를 다시 그어야 한다. 다만 그 판단은 사람이 한다. 에이전트가 초록불을 켜려고 스스로 규칙을 고치면 검사가 없는 것과 같다. (ARCHTEST-008)

## 결과

**얻는 것**
- 무너지는 첫 줄에서 막는다 ([SCN-ARCHTEST-01](references/scenarios.md)).
- 리뷰에서 "여기서 이걸 불러오면 안 돼요"를 말하지 않아도 된다.
- 에이전트가 스스로 고친다.

**잃는 것**
- 설정 파일이 하나 늘고, 모듈을 옮길 때 함께 고쳐야 한다.
- 초록불을 믿고 방심하기 쉽다.

**새로 생기는 결정**
- 남의 테이블을 읽는 것까지 도구로 막을지 (→ `data` 영역, 예정)

## 대안과 비교

| 방식 | 핵심 | 언제 |
|---|---|---|
| **처음부터 막는다** | 첫 커밋부터 CI 에서 실패 | 기본값 |
| 경고부터 | 노란불만 켜 둔다 | 쓰지 않는다 |
| 사람이 리뷰한다 | 눈으로 본다 | 도구가 못 보는 규칙 |
| 서비스로 나눈다 | 네트워크를 사이에 둬서 못 부르게 한다 | 경계를 지키려고 이렇게까지 하지는 않는다 → [[modular-monolith]] |

## 내 프로젝트에선

> 🗂️ **내 프로젝트에선** (RAG 수집 엔진, 스펙 기록): 의존 규칙을 나중에 강제했다. 그전까지 구조를 여러 번 다시 정리했고, 스펙 78개 중 약 12개가 여기에 쓰였다.

> 🗂️ **내 프로젝트에선** (Node/TS 모노레포 보일러플레이트): dependency-cruiser 를 CI 필수로 두었다. 패키지가 특정 프레임워크에 묶이지 않는다는 것을 보이려고 앱을 하나 더 유지하고 있었는데, 검사 규칙 한 줄이 같은 것을 더 완전하게 보장한다는 것을 알고 그 앱을 지웠다.

## 용어 정리

> 정본은 [용어집](../../../glossary.md)이다.

| 용어 | 정의 |
|---|---|
| 아키텍처 테스트 (Architecture Test) | 구조 규칙을 어긴 코드를 테스트처럼 자동으로 찾아내는 검사 |
| Fitness Function (적합도 함수) | 아키텍처 규칙이 계속 지켜지는지 자동으로 확인하는 검사. 규칙 표의 `자동화:` 가 가리킨다 |
| 기준선 (Baseline) | 검사를 켜는 날 이미 어기고 있던 곳의 목록 |

## 더 읽기

- [Paula Paul · Rosemary Wang, Fitness function-driven development (2019)](https://www.thoughtworks.com/insights/articles/fitness-function-driven-development) — 아키텍처를 테스트로 적는다는 생각
- [Gannon McGibbon · Chris Salzberg, A Packwerk Retrospective (2024)](https://railsatscale.com/2024-01-26-a-packwerk-retrospective/) — 크게 써 보고 나서의 반성. 도구를 켜기 전에 읽을 것
- [import-linter](https://import-linter.readthedocs.io/en/stable/) · [dependency-cruiser](https://github.com/sverweij/dependency-cruiser) · [ArchUnit](https://www.archunit.org/userguide/html/000_Index.html) — 도구 문서

## 내 질문

_아직 없음 — 직접 읽으며 채운다. 이 절이 채워지기 전까지 이 문서는 에이전트 초안이다._

## 연결된 설계

- [[hexagonal-architecture]] · [[modular-monolith]] · [[monorepo]] — 무엇을 지킬지 정한다

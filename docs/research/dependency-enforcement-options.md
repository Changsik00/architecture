---
type: research
date: 2026-12-11
status: 결정됨
tags: [architecture, research, repository, architecture-tests]
---

# 의존 방향을 어떻게 막을까 — 선택지 비교

> spec-03-03. 킥오프 시트 2번의 뒷부분(의존 방향을 강제하는 수단)에 채울 기본값을 고르기 위한 비교다.

## 1. 원전이 말하는 것

| 출처 | 하는 말 |
|---|---|
| [Paul · Wang (Thoughtworks), Fitness function-driven development (2019)](https://www.thoughtworks.com/insights/articles/fitness-function-driven-development) | 아키텍처가 목표에 얼마나 가까운지를 **테스트로** 적고 배포 파이프라인에 넣는다 |
| [Thoughtworks Radar, Architectural fitness function (2018)](https://www.thoughtworks.com/radar/techniques/architectural-fitness-function) | 아키텍처의 성질을 자동으로, 계속 확인하고 지킨다 |
| [McGibbon · Salzberg (Shopify), A Packwerk Retrospective (2024)](https://railsatscale.com/2024-01-26-a-packwerk-retrospective/) | **써 보고 나서의 반성.** 이미 어긴 것을 목록으로 허용했더니 목록이 아주 커졌다 — 도구가 찾는 속도가 사람이 고치는 속도보다 빨랐다. 어긴 곳이 0개인 패키지도 따로 띄우면 깨졌다. 위반이 나오면 코드가 잘못인지 **경계가 잘못인지** 먼저 따지라고 한다 |
| [Spring Modulith, Verification](https://docs.spring.io/spring-modulith/reference/verification.html) | 모듈에서 검사하는 것은 셋 — 순환, 안쪽 접근, 허락하지 않은 의존. 우리 MODMONO-003 · 004 와 같다 |

**내가 겪은 것**

- rag-ingestion 은 의존 규칙을 나중에 강제했다. 구조 재작업에 스펙 약 12개를 썼고, 그중 하나가 이 강제였다.
- service-foundry 는 dependency-cruiser 를 CI 필수 검사로 두었다. 프론트 앱 하나를 "패키지가 특정 프레임워크에 묶이지 않는다"는 것을 보이려고 유지하다가, **검사 규칙 하나가 더 싸고 완전하다**며 앱을 지웠다(ADR-0025).

## 2. 무엇을 막을 수 있나

도구는 **파일이 파일을 불러오는 것(import)** 을 본다. 거기 드러나지 않는 것은 막지 못한다.

| 설계 | 도구로 막는다 | 다른 자동 검사로 막는다 | 막지 못한다 — 설계안 대조로 본다 |
|---|---|---|---|
| `hexagonal-architecture` | HEX-002 · 003 · 006 · 007 | — | HEX-001 · 004 · 005 · 008 · 009 · 010 · 011 |
| `modular-monolith` | MODMONO-003 · 004 | — | MODMONO-001 · 002 · 005 · 006 · 007 · 008 · 009 · 010 |
| `monorepo` | MONOREPO-004 · 005 · 006 | MONOREPO-008 (다시 생성해 비교) | MONOREPO-001 · 002 · 003 · 007 · 009 · 010 · 011 |

규칙 32개 중 **10개**다. 적어 보이지만 가장 자주, 가장 조용히 어기는 것들이다. 남의 테이블을 읽는 것(MODMONO-005)처럼 **중요한데 도구가 못 보는 것**이 있다는 점이 핵심이다.

## 3. 정해야 할 것과 권장안

### ① 언제부터 막나 — 권장: **첫 커밋부터 막는다**

| 선택지 | 얻는 것 | 잃는 것 |
|---|---|---|
| **처음부터 막는다** | 어긴 것이 0개라 켜는 값이 거의 없다. 한 번도 무너지지 않는다 | 폴더를 만들 때 설정도 만들어야 한다 |
| 경고만 하다가 나중에 막는다 | 시작이 가볍다 | 경고는 아무도 읽지 않는다. 막으려 할 때는 이미 많이 어겼다 |
| 커지면 그때 | 지금은 할 일이 없다 | rag-ingestion 의 길이다 |

> dependency-cruiser 의 규칙은 따로 적지 않으면 **경고**가 기본값이다([rules-reference](https://github.com/sverweij/dependency-cruiser/blob/main/doc/rules-reference.md)). 켜 두고도 막지 않는 일이 생긴다.

### ② 어디서 막나 — 권장: **CI 에서 막고, 에이전트는 작업을 끝낼 때 같은 명령을 돌린다**

| 선택지 | 얻는 것 | 잃는 것 |
|---|---|---|
| CI 만 | 빠져나갈 길이 없다 | 올린 뒤에야 안다 |
| **CI + 작업을 끝낼 때** | 에이전트가 올리기 전에 스스로 고친다 | `AGENTS.md` 에 명령 한 줄을 적어야 한다 |
| CI + 커밋할 때마다 | 가장 빨리 안다 | 커밋이 느려진다. 건너뛰기 쉬워 CI 를 대신하지 못한다 |

> **검증하며 찾은 것**: GitHub 무료 요금제의 비공개 저장소에는 [브랜치 보호가 없어](https://docs.github.com/en/get-started/learning-about-github/githubs-plans) CI 가 실패해도 머지할 수 있다.

### ③ 이미 어긴 코드가 있으면 — 권장: **지금 것만 목록으로 얼리고, 목록은 줄기만 한다**

새로 어기는 것은 바로 막는다. 세 도구가 모두 할 수 있다 — import-linter 의 [`ignore_imports`](https://import-linter.readthedocs.io/en/stable/get_started/configure/), dependency-cruiser 의 [`--baseline`](https://github.com/sverweij/dependency-cruiser/blob/main/doc/cli.md)(줄기만 하는 `shrink-only` 가 있다), ArchUnit 의 [`FreezingArchRule`](https://www.archunit.org/userguide/html/000_Index.html). Shopify 의 실패를 피하려면 **목록을 늘리지 못하게** 하는 것이 핵심이다.

### ④ 예외 — 권장: **설정 파일의 예외 목록 한 곳에만, 이유와 함께**

`MUST` 규칙의 예외는 지금까지와 같이 ADR 을 남긴다. 코드 안에 "이 줄은 무시" 주석을 흩어 두지 않는다.

### ⑤ 언어별 도구 — 권장

| 언어 | 도구 | 확인한 것 |
|---|---|---|
| Python | [import-linter](https://import-linter.readthedocs.io/en/stable/) | 층 · 금지 · 순환 검사. [건너서 불러오는 것과 바깥 라이브러리](https://import-linter.readthedocs.io/en/stable/contract_types/forbidden/)도 잡는다 |
| TypeScript | [dependency-cruiser](https://github.com/sverweij/dependency-cruiser) | 금지 · 순환 · 패키지 종류. 타입만 불러오는 것은 [옵션을 켜야](https://github.com/sverweij/dependency-cruiser/blob/main/doc/options-reference.md) 잡는다 |
| JVM | [ArchUnit](https://www.archunit.org/userguide/html/000_Index.html) | 층 · 육각형 · 순환. 일반 테스트로 돈다 |

### ⑥ 검사가 정말 막는지 — 권장: **일부러 한 번 어겨 본다**

검사를 처음 켤 때 규칙마다 일부러 어긴 코드로 **빨간불이 켜지는 것을 한 번 확인**한다. 폴더 이름을 잘못 적으면 아무것도 검사하지 않고 늘 통과하기 때문이다.

### ⑦ 설계 이름 — 권장: **`architecture-tests`**

| 이름 | 뜻 |
|---|---|
| **`architecture-tests`** | 구조를 테스트로 지킨다. 들으면 무엇인지 안다 |
| `architecture-fitness-functions` | 원전의 이름. 성능 · 보안까지 아우르는 더 넓은 말이라, 의존 방향만 다루는 이 설계보다 크다 |

## 4. 결정

2026-12-11, 사용자 선택 — 권장안 그대로.

| # | 결정 |
|---|---|
| ① 언제부터 | 첫 커밋부터 막는다 |
| ② 어디서 | CI + 에이전트가 작업을 끝낼 때 |
| ⑦ 이름 | `architecture-tests` |

③ · ④ · ⑤ · ⑥ 은 따로 묻지 않고 권장안을 쓴다.

**반영**: [architecture-tests](../../designs/repository/architecture-tests/SKILL.md) (ARCHTEST-001 ~ 011)

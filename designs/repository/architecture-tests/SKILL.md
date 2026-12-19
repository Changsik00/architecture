---
name: architecture-tests
description: >-
  구조 규칙(헥사고날의 의존 방향, 모듈 경계, 패키지 경계)을 어긴 코드를 CI 에서 자동으로 막는 방법. 무엇을 언제부터 어디서 막고, 예외와 이미 어긴 코드를 어떻게 다룰지 정한다.
  새 프로젝트의 폴더를 처음 만들 때, 의존 방향을 강제하거나 린트로 검사해 달라고 할 때, 의존 검사가 실패했을 때, 검사 규칙이나 예외를 바꾸려 할 때 쓴다.
  키워드: architecture tests, 아키텍처 테스트, fitness function, 적합도 함수, 의존성 검사, 의존 방향 강제, 순환 참조, import 규칙, 경계 검사, import-linter, dependency-cruiser, ArchUnit
metadata:
  area: repository
  rule-prefix: ARCHTEST
  target: common
---

# Architecture Tests

> **우리 선택**: 채택한 설계의 규칙 가운데 **import 로 드러나는 것**은 **첫 커밋부터 CI 에서 막는다**. 에이전트는 작업을 끝낼 때 **같은 명령**을 돌린다. 도구가 못 보는 규칙은 **목록으로 남겨** 사람과 에이전트가 대조한다.

## 언제 적용하나

- `hexagonal-architecture` · `modular-monolith` 를 채택했거나, `monorepo` 를 채택하고 앱이 둘 이상일 때
- 의존 방향을 강제해 달라는 지시를 받았을 때
- **의존 검사가 실패했을 때** → [검사가 실패하면](#검사가-실패하면)

**적용하지 않는다**

- 막을 경계가 없을 때 — 앱이 하나이고 구조 설계도 채택하지 않았다 (예: 화면 앱 하나)
- 곧 버릴 도구 · 스크립트

## 무엇을 막나

채택한 설계의 규칙 표에서 **확인 방법 칸에 `자동화:` 가 있는 규칙**을 막는다. `MUST` · `MUST NOT` 은 모두 막고(ARCHTEST-001), `SHOULD` 도 막기를 권한다. 해당이 없는 규칙(앱이 하나인데 앱 사이의 규칙)과 ADR 로 생략한 규칙은 뺀다.

| `자동화:` 칸의 말 | 뜻 | 도구 |
|---|---|---|
| 의존 검사 | 어느 파일이 어느 파일을 불러오는지 본다. 바깥 라이브러리 금지(HEX-003)는 다른 파일을 거쳐 불러오는 것까지 본다. 순환 금지(MODMONO-004 · MONOREPO-005)는 파일이 아니라 모듈 · 패키지 단위로, 여럿을 돌아서 오는 길까지 본다. 나머지는 직접 불러오는 것을 본다 | Python [import-linter](https://import-linter.readthedocs.io/en/stable/) · TypeScript [dependency-cruiser](https://github.com/sverweij/dependency-cruiser) · JVM [ArchUnit](https://www.archunit.org/userguide/html/000_Index.html) |
| 다시 생성해 비교 | CI 에서 코드를 다시 생성해, 저장된 것과 다르면 실패한다 | 프로젝트가 쓰는 생성 도구 |
| 계약 검사 | 계약 파일(OpenAPI 등)을 규칙으로 훑는다 — 상한 없는 문자열 · 목록 같은 것 | OpenAPI 린터 (예: [Spectral](https://github.com/stoplightio/spectral)) |
| 계약 시험 | 서버에 요청을 보내 계약대로 받고 · 거절하고 · 답하는지 본다 | 프로젝트가 쓰는 계약 시험 도구 |

조립과 테스트는 무엇이든 불러와도 된다. 다만 **불러오는 쪽일 때만** 뺀다 — 다른 코드가 조립을 불러오는 것은 막아야 샛길이 생기지 않는다.

**도구가 보지 못하는 것** — 검사를 통과했다고 다 지킨 것이 아니다.

- import 없이 닿는 것: SQL 로 남의 테이블 읽기, 파일 경로로 읽기, HTTP 호출
- 실행할 때 정해지는 것: 이름을 문자열로 만들어 불러오기
- 뜻: 업무 규칙이 알맞은 층에 있는지, 이름이 맞는지

검사하는 규칙도 이런 부분은 비어 있다(예: 문자열 이름으로 받는 이벤트가 만든 MODMONO-004 의 순환). 대조할 때 함께 본다.

**머지를 막을 수 없는 저장소** — GitHub 무료 요금제의 비공개 저장소에는 [머지를 막는 기능이 없다](https://docs.github.com/en/get-started/learning-about-github/githubs-plans). 공개로 두거나 요금제를 올린다. 둘 다 아니면 ADR 에 남기고, `AGENTS.md` 에 "검사가 실패한 PR 은 머지하지 않는다"고 적는다.

## 규칙

용어: **검사** = 규칙 하나를 어겼는지 도구로 보는 것. **막는다** = 어기면 CI 가 실패하고 머지할 수 없다. **기준선** = 검사를 켜는 날 이미 어기고 있던 곳의 목록.

| ID | 강도 | 규칙 | 확인 방법 |
|---|---|---|---|
| ARCHTEST-001 | MUST | 채택한 설계의 `MUST` · `MUST NOT` 규칙 가운데 `자동화:` 가 있는 것은 모두 검사한다 | 문서: 그런 규칙이 모두 검사 목록에 있나 (해당이 없는 규칙은 뺀다. 아직 코드가 없는 앱의 규칙은 그 앱의 첫 코드와 함께 켠다고 적혀 있으면 해당이 없는 것으로 센다) |
| ARCHTEST-002 | MUST | 검사를 어기면 막는다. 경고로 두지 않는다 | 문서: 검사가 실패하면 머지할 수 없다고 적혀 있나 (막을 수 없는 저장소면 ADR 이 있나) · 문서: 경고로만 둔 검사가 0개인가 |
| ARCHTEST-003 | SHOULD | 검사마다 규칙 ID 를 이름에 넣어, 실패했을 때 어느 규칙인지 보이게 한다 | 문서: 검사마다 규칙 ID 가 적혀 있나 |
| ARCHTEST-004 | SHOULD | 새 프로젝트는 첫 기능을 만들기 전에 검사를 켠다 | 문서: 만드는 순서에서 검사를 켜는 것이 첫 기능보다 앞에 있나 (이미 있는 프로젝트면 예) |
| ARCHTEST-005 | SHOULD | CI 와 같은 검사 명령을 `AGENTS.md` 에 적고, 작업을 끝낼 때 돌리게 한다 | 문서: `AGENTS.md` 에 적을 검사 명령이 있고 CI 가 쓰는 것과 같은가 |
| ARCHTEST-006 | MUST NOT | 기준선은 늘리지 않는다 — 켜는 날 이미 어긴 것만 담고, 그 뒤로는 줄기만 한다 | 문서: 기준선이 없거나, 기준선이 늘어나는 것을 무엇으로 막는지 적혀 있나 |
| ARCHTEST-007 | MUST | 예외는 검사 설정 한 곳(도구가 여럿이면 도구마다 한 곳)에 이유와 함께 적는다. `MUST` · `MUST NOT` 규칙의 예외는 ADR 도 남긴다 | 문서: 예외가 없거나, 예외마다 이유가 있고 `MUST` 계열이면 ADR 경로도 있나 · 구조: 코드 안에서 검사를 끄는 주석이 0개인가 |
| ARCHTEST-008 | MUST NOT | 검사를 통과시키려고 규칙을 지우거나 느슨하게 하지 않는다. 경계를 바꾸는 것은 사람이 정한다 | 문서: 검사 설정을 느슨하게 바꿀 때 사람의 승인을 받는다고 적혀 있나 |
| ARCHTEST-009 | SHOULD | 검사를 켤 때 규칙마다 일부러 한 번 어겨, 정말 실패하는지 확인한다 | 문서: 검사마다 실패를 확인했다는 기록이나 확인할 계획이 있나 |
| ARCHTEST-010 | SHOULD | 새로 생긴 모듈 · 앱 · 패키지가 검사에서 빠지지 않게 한다 | 문서: 검사 대상을 이름 규칙으로 정했거나, 해당하는 검사에서 빠진 폴더가 있으면 실패한다고 적혀 있나 (검사 설정 안의 목록이나 이름 규칙이면 된다 — 그것을 지키는 스크립트를 따로 만들지 않는다) |
| ARCHTEST-011 | SHOULD | 도구로 막지 못하는 `MUST` · `MUST NOT` 규칙을 목록으로 적고, 언제 대조할지 정한다 | 문서: 채택한 다른 설계의 `MUST` 계열 규칙 중 검사 목록에 없는 것이 모두 대조할 목록에 있고, 대조하는 때가 적혀 있나 |

## 검사가 실패하면

1. 실패한 검사의 규칙 ID 를 찾아 그 설계의 규칙을 읽는다.
2. **코드가 틀렸으면** 코드를 고친다. 대부분 여기서 끝난다.
3. **경계가 틀렸다고 생각되면** 멈추고 사람에게 알린다. 사람이 동의하면 설계안이나 ADR 을 먼저 고치고 검사를 고친다.
4. 사람의 동의 없이 규칙을 지우거나, 예외를 늘리거나, 파일을 옮겨 검사를 피하지 않는다.

## 하지 말 것

- **경고로 켜 두기** — 아무도 읽지 않는다. dependency-cruiser 는 따로 적지 않으면 경고가 기본값이니 주의한다 (ARCHTEST-002).
- **"통과했으니 설계를 지켰다"고 말하기** — 도구는 import 만 본다. 남의 테이블을 SQL 로 읽어도 통과한다 (ARCHTEST-011).
- **급하니 예외에 한 줄 더하기** — 목록은 한번 늘기 시작하면 줄지 않는다 (ARCHTEST-006 · 007).
- **늘 통과하는 검사를 믿기** — 폴더 이름을 잘못 적으면 아무것도 보지 않고 통과한다 (ARCHTEST-009).
- **타입만 불러오는 것을 빼놓기** — TypeScript 는 타입만 불러와도 묶인다. dependency-cruiser 는 옵션을 켜야 잡는다.
- **검사를 지키는 검사까지 만들기** — 시작은 도구마다 설정 파일 하나와 명령 하나면 된다. 도구의 이름 규칙으로 되는 만큼만 하고, 스크립트를 새로 짜는 것은 실제로 빠뜨린 뒤에 한다.

## 참고

- 결정 · 대안 비교: [references/decision.md](references/decision.md)
- 변경 시나리오: [references/scenarios.md](references/scenarios.md)
- 학습 문서: [explainer.md](explainer.md)
- 원전: [Paul · Wang, Fitness function-driven development (2019)](https://www.thoughtworks.com/insights/articles/fitness-function-driven-development) · [Shopify, A Packwerk Retrospective (2024)](https://railsatscale.com/2024-01-26-a-packwerk-retrospective/)

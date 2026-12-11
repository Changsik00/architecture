---
type: explainer
design: monorepo
difficulty: 하
aliases: [모노레포, monorepo]
tags: [architecture, explainer, repository, packages]
---

# Monorepo (모노레포)

> **대상**: 백엔드와 프론트를 함께 만들며 "저장소를 나눌까?"를 고민하는 개발자 · **원전**: [Dan Luu, Advantages of monorepos](https://danluu.com/monorepo/) · [Turborepo, Structuring a repository](https://turborepo.dev/docs/crafting-your-repository/structuring-a-repository)

## 상황

예약 서비스를 만든다. 서버는 Python, 화면은 TypeScript 다. 저장소를 만들려는데 첫 질문에서 막힌다 — 하나로 둘까, 둘로 나눌까? `apps` 와 `packages` 폴더는 꼭 있어야 하나?

## 문제

1. **저장소를 나눴을 때** — 예약 응답의 `start` 를 `startsAt` 으로 바꾼다. 서버 저장소에 PR 하나, 화면 저장소에 PR 하나. 화면 쪽 PR 을 잊어도 서버 쪽 검사는 모두 통과한다. 화면이 깨진 것은 배포한 뒤에 안다.
2. **하나로 합치면서 멋을 부렸을 때** — 유명한 틀을 따라 `packages/ui`, `packages/utils`, `packages/config`, `packages/types` 를 만든다. 쓰는 앱은 하나뿐이다. 버튼 하나를 고치려고 폴더 세 개를 오간다.
3. **타입을 손으로 베꼈을 때** — 서버의 응답 모양을 화면 쪽에 다시 적는다. 석 달 뒤 둘은 다르고, 아무도 모른다. 사용자가 화면에서 `undefined` 를 볼 때까지.

## 고려할 힘

- **함께 바뀌는 것은 함께 두고 싶다** vs **권한과 배포는 따로 나누고 싶다**
- **미리 나누면 깔끔해 보인다** vs **아직 모르는 것을 나누면 틀린다**
- **타입을 함께 쓰고 싶다** vs **언어가 다르면 코드를 함께 쓸 수 없다**

## 해법

**한 제품은 저장소 하나에 두고, 나눌 이유가 생길 때마다 하나씩 나눈다.**

```mermaid
flowchart TB
    subgraph s1["앱이 하나일 때"]
        R["저장소 루트 = 앱"]
    end
    subgraph s2["앱이 둘일 때"]
        A1["apps/api"]
        W1["apps/web"]
        W1 -->|"API 호출"| A1
    end
    subgraph s3["함께 쓰는 코드가 생겼을 때"]
        A2["apps/api"]
        W2["apps/web"]
        AD["apps/admin"]
        P["packages/ui"]
        W2 -->|"API 호출"| A2
        AD -->|"API 호출"| A2
        W2 --> P
        AD --> P
    end
    s1 ==>|"화면을 더 만든다"| s2
    s2 ==>|"관리자 화면도 같은 부품을 쓴다"| s3
```

> 가는 화살표는 의존, 굵은 화살표는 시간이다. 처음부터 셋째 모양으로 만들지 않는다.

1. **저장소는 제품마다 하나.** 응답 모양을 바꾸는 일이 PR 하나로 끝난다. (MONOREPO-001)
2. **앱이 하나면 루트가 곧 앱이다.** 둘이 되면 그때 `apps/` 로 옮긴다. (MONOREPO-002 · 003)
3. **두 번째 앱이 쓸 때 패키지로 뺀다.** 그전까지는 쓰는 앱 안에 둔다. (MONOREPO-007)
4. **API 계약은 한 곳에만 적는다.** (MONOREPO-008)

### API 계약을 함께 쓰는 두 가지 방법

| 서버 · 화면의 언어 | 정본 | 화면 쪽이 얻는 방법 |
|---|---|---|
| 같다 (TypeScript 둘) | `packages/contracts` | 그 패키지를 가져다 쓴다 |
| 다르다 (Python + TypeScript) | 서버가 내놓는 OpenAPI 문서 | 거기서 코드를 생성한다 |

어느 쪽이든 서버가 응답 모양을 바꾸면 화면이 **빌드할 때** 오류를 낸다. 사용자보다 먼저 안다.

함께 쓰는 것은 주고받는 모양까지다. 서버의 `Reservation` 엔티티를 화면이 가져다 쓰면, 서버 안쪽을 고칠 때마다 화면이 깨진다.

### 도구는 나중에 고른다

모노레포라고 하면 Turborepo 나 Nx 부터 떠올리지만, 없어도 된다. 패키지 매니저의 workspace 기능만으로 앱과 패키지를 잇고, 바뀐 것만 골라 검사할 수 있다.

| 도구 | 하는 일 | 언제 |
|---|---|---|
| pnpm workspace | 저장소 안의 패키지를 서로 잇는다 | TypeScript 앱이 둘 이상일 때 |
| just | 여러 언어의 명령을 한 파일에 모은다 | Python 과 TypeScript 가 함께 있을 때 |
| Turborepo | 한 번 한 빌드와 검사를 캐시한다 | 검사를 오래 기다리게 됐을 때 |
| Nx | 캐시에 경계 규칙, 코드 생성, 여러 언어까지 | 우리는 아직 쓰지 않는다 |

Turborepo 는 나중에 더해도 폴더 구조가 바뀌지 않는다. 그래서 미뤄도 잃는 것이 없다.

### 저장소를 합쳐도 배포는 한순간이 아니다

PR 이 하나여도 서버와 화면은 따로 배포된다. 그 사이 몇 분 동안은 새 서버에 옛 화면이 붙는다. 그래서 응답 모양을 바꿀 때는 서버가 옛 모양을 잠시 함께 내보내고, 화면까지 배포된 뒤에 지운다. 모노레포가 막아 주는 것은 **한쪽을 고치고 다른 쪽을 잊는 것**이다.

### 모노레포는 모놀리스가 아니다

모노레포는 **저장소**가 하나라는 말이고, 모놀리스는 **배포**가 하나라는 말이다. 저장소 하나에 따로 배포하는 앱이 여럿 있을 수 있다. 우리 기본값은 저장소도 하나, 백엔드 배포도 하나지만 둘은 따로 정한 것이다.

### 모듈과 패키지는 다르다

| | 모듈 ([[modular-monolith]]) | 패키지 |
|---|---|---|
| 무엇 | 업무 하나 (주문 · 결제) | 여러 앱이 함께 쓰는 코드 (화면 부품 · 계약) |
| 어디 | 백엔드 앱 안의 폴더 | `packages/` |
| 왜 나누나 | 업무가 섞이지 않게 | 두 앱이 같은 것을 쓰려고 |

## 결과

**얻는 것**
- 서버와 화면을 함께 바꾸는 일이 커밋 하나로 끝난다 ([SCN-MONOREPO-01](references/scenarios.md)).
- 작은 프로젝트는 폴더를 하나도 더 만들지 않는다.
- 코딩 에이전트가 서버와 화면을 한 번에 보고 고친다.

**잃는 것**
- 화면만 맡은 사람에게도 서버 코드가 보인다.
- 앱이 둘이 되는 날 파일을 옮겨야 한다.
- 화면만 고쳐도 서버 시험까지 돈다. 커지면 바뀐 앱만 시험하는 도구가 필요하다.

**새로 생기는 결정**
- 앱과 패키지의 경계를 무엇으로 막을지 (→ `architecture-tests`)
- 계약의 형식과 버전을 어떻게 관리할지 (→ `crosscutting` 영역, 예정)

## 대안과 비교

| 방식 | 핵심 | 언제 |
|---|---|---|
| **제품마다 저장소 하나** | 함께 바뀌는 앱을 모은다 | 기본값 |
| 앱마다 저장소 하나 (폴리레포) | 앱마다 권한과 배포를 나눈다 | 외주가 화면만 맡을 때, 팀이 다를 때 |
| 모든 제품을 한 저장소에 | 회사 전체가 코드를 나눠 쓴다 | 도구를 맡을 팀이 있는 큰 조직 |

나누자는 쪽의 말도 맞다. 저장소 하나에 여러 앱을 두면 **접근 권한을 나누기 어렵고**, 무관한 것까지 묶으면 한쪽 일정이 다른 쪽을 막는다. 그래서 묶는 범위를 "한 제품"으로 잡았다.

## 내 프로젝트에선

> 🗂️ **내 프로젝트에선** (Node/TS 모노레포 보일러플레이트): 패키지를 분류별로 50여 개 나눴다. 여러 프로젝트가 가져다 쓸 틀이라 이유가 있었다. 새 프로젝트를 하나 만들면서 이 모양을 그대로 따라 하면 과하다.

> 🗂️ **내 프로젝트에선** (같은 보일러플레이트): 프론트 앱을 프레임워크별로 둘 두었다가 하나로 합쳤다. 패키지 하나를 고칠 때마다 두 앱을 맞추는 값이 컸다. 이때 앱 이름도 프레임워크 이름(`web-next`)에서 역할(`web`)로 바꿨다. MONOREPO-011 은 여기서 왔다.

## 용어 정리

> 정본은 [용어집](../../../glossary.md)이다.

| 용어 | 정의 |
|---|---|
| 모노레포 (Monorepo) | 관계가 정해진 여러 앱과 패키지를 담은 저장소 하나 |
| 폴리레포 (Polyrepo) | 앱마다 저장소를 따로 두는 방식. 멀티레포라고도 한다 |
| 앱 (Application) | 따로 빌드되어 실행되는 것 |
| 패키지 (Package) | 앱들이 함께 쓰는 코드. 혼자 실행되지 않는다 |
| API 계약 | 앱끼리 주고받는 요청과 응답의 모양 |

## 더 읽기

- [Dan Luu, Advantages of monorepos](https://danluu.com/monorepo/) — 모노레포의 장점. 글쓴이 스스로 한쪽 편만 든다고 밝힌다
- [Francisco Plaza, Monorepo vs. multi-repo (2023)](https://www.thoughtworks.com/insights/blog/agile-engineering-practices/monorepo-vs-multirepo) — 양쪽을 함께 본다
- [Turborepo, Structuring a repository](https://turborepo.dev/docs/crafting-your-repository/structuring-a-repository) — `apps` 와 `packages` 로 나누는 법
- [Sandi Metz, The Wrong Abstraction (2016)](https://sandimetz.com/blog/2016/1/20/the-wrong-abstraction) — 공통 코드를 서둘러 빼지 말라는 글
- [pnpm, Filtering](https://pnpm.io/filtering) — 바뀐 패키지만 골라 돌리는 법
- [FastAPI, Generating SDKs](https://fastapi.tiangolo.com/advanced/generate-clients/) — OpenAPI 로 화면 쪽 코드를 생성하는 예

## 내 질문

_아직 없음 — 직접 읽으며 채운다. 이 절이 채워지기 전까지 이 문서는 에이전트 초안이다._

## 연결된 설계

- [[modular-monolith]] — 백엔드 앱 안의 모듈
- [[hexagonal-architecture]] — 모듈 안의 구조
- [[architecture-tests]] — 앱과 패키지의 경계를 도구로 막을 때

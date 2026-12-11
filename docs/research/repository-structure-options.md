---
type: research
date: 2026-12-11
status: 결정됨
tags: [architecture, research, repository, monorepo]
---

# 저장소와 패키지를 어떻게 나눌까 — 선택지 비교

> spec-03-02. 킥오프 시트 2번의 앞부분(저장소 · 패키지 구조)에 채울 기본값을 고르기 위한 비교다.

## 1. 원전이 말하는 것

| 출처 | 하는 말 |
|---|---|
| [Dan Luu, Advantages of monorepos](https://danluu.com/monorepo/) | 여러 프로젝트에 걸친 변경을 한 커밋으로 끝낸다 — "you just refactor the API and all of its callers in one commit". 다만 어느 쪽도 절대적으로 낫지 않다고 한다 |
| [monorepo.tools](https://monorepo.tools/) (도구 회사 Nx 가 운영) | 모노레포는 관계가 정해진 여러 프로젝트를 담은 저장소 하나다. 코드를 한데 모아 둔 것만으로는 모노레포가 아니다 |
| [Trunk Based Development, Monorepos](https://trunkbaseddevelopment.com/monorepos/) | 여러 앱을 한 번에 커밋한다. 저장소 전체의 폴더 구조를 맞출 수 없다면 하지 말라고 한다 |
| [Plaza (Thoughtworks), Monorepo vs. multi-repo (2023)](https://www.thoughtworks.com/insights/blog/agile-engineering-practices/monorepo-vs-multirepo) | 정답은 없다. 모노레포는 일부만 맡은 사람에게도 전체를 보여 주게 되어 **접근 권한**이 어렵다. 모노레포에서 나누는 비용은 크다 |
| [monorepo-vs-polyrepo](https://github.com/joelparkerhenderson/monorepo-vs-polyrepo) (의견 모음) | 무관한 프로젝트를 묶으면 한쪽 일정이 다른 쪽을 막는다. 너무 잘게 나누면 기능 하나를 한 커밋에 넣지 못한다 |
| [12-Factor, Codebase](https://12factor.net/codebase) | 코드베이스와 앱은 1:1 이다. 여러 앱이 같은 코드를 쓰면 라이브러리로 떼어 낸다 |
| [Turborepo, Structuring a repository](https://turborepo.dev/docs/crafting-your-repository/structuring-a-repository) · [Package types](https://turborepo.dev/docs/core-concepts/package-types) | 앱은 `apps/`, 나머지는 `packages/`. 앱은 의존 그래프의 끝에 두고 다른 패키지에 설치하지 않는다. 패키지 경계를 넘어 파일을 직접 건드리지 않는다 |
| [uv, Workspaces](https://docs.astral.sh/uv/concepts/projects/workspaces/) | 구성원끼리 필요한 버전이 부딪치면 워크스페이스가 맞지 않는다 |
| [Sandi Metz, The Wrong Abstraction (2016)](https://sandimetz.com/blog/2016/1/20/the-wrong-abstraction) | "duplication is far cheaper than the wrong abstraction" |
| [FastAPI, Generating SDKs](https://fastapi.tiangolo.com/advanced/generate-clients/) | 백엔드가 내놓는 OpenAPI 로 프론트 클라이언트를 만들면, 어긋났을 때 빌드에서 오류가 난다 |
| [Fowler, PublishedInterface (2003)](https://martinfowler.com/bliki/PublishedInterface.html) | 부르는 쪽 코드를 함께 고칠 수 있으면 인터페이스를 바꾸기 쉽다. 닿을 수 없으면 훨씬 조심해야 한다 |

**읽지 못해 쓰지 않은 것**: Potvin & Levenberg(Google, CACM), Matt Klein, Adam Jacob(Medium) — 접근이 거부됐다. 모노레포에 **반대하는 대표 글**(Klein)을 직접 읽지 못했으므로, 반대 근거는 Plaza 와 의견 모음에 기댄다.

**내가 겪은 것**: service-foundry 는 `packages/<분류>/<패키지>` 로 50여 개를 나눴다(여러 프로젝트가 함께 쓸 틀이라 이유가 있었다). 프론트 앱을 둘 두었다가 유지 비용 때문에 하나로 합쳤고(ADR-0025), 그때 앱 이름을 `web-next` 에서 `web` 으로 바꿨다 — "앱 이름은 역할, 프레임워크는 구현 디테일".

## 2. 저장소를 하나로 둘까

| | A. 제품마다 하나 | B. 앱마다 하나 | C. 전부 하나 |
|---|---|---|---|
| 무엇 | 한 제품의 백엔드 · 프론트 · 워커를 한 저장소에 | 백엔드 저장소, 프론트 저장소 따로 | 서로 다른 제품까지 한 저장소에 |
| API 를 바꿀 때 | 양쪽을 한 커밋으로 | 저장소 둘, PR 둘 (배포 순서는 A 여도 맞춰야 한다) | 한 커밋으로 |
| 에이전트에게 | 양쪽을 한 번에 본다 | 저장소를 옮겨 가며 본다 | 무관한 것까지 본다 |
| 접근 권한 | 저장소 단위로만 나눈다 | 앱마다 나눈다 | 나누기 어렵다 |
| 도구 | 거의 없어도 된다 | 없다 | 큰 투자가 필요하다 |
| 맞는 때 | **한 팀이 함께 바꾸는 앱들** | 팀 · 공개 범위 · 권한이 다르다 | 도구를 맡을 사람이 있는 큰 조직 |

## 3. 정해야 할 것과 권장안

### ① 저장소 기본값 — 권장: **A. 제품마다 하나**

혼자 또는 한 팀이 백엔드와 프론트를 함께 만든다. 대부분의 기능이 양쪽을 함께 바꾸므로 한 커밋으로 끝나는 것이 가장 크다. 앱이 하나뿐이면 자연히 저장소 하나다.

### ② 최상위 폴더 — 권장: **앱이 둘 이상일 때만 `apps/`**

| 만드는 것 | 모양 |
|---|---|
| 백엔드만 · 프론트만 | 저장소 루트가 곧 앱이다. `apps/` 도 `packages/` 도 없다 |
| 둘 다 | `apps/api` · `apps/web`. 함께 쓰는 것이 생기면 그때 `packages/` |

- 언어가 달라도 `apps/` 아래에 나란히 둔다. 의존성 파일은 앱마다 따로 갖는다.
- 백엔드의 **모듈**(MODMONO)은 앱 안의 폴더이지 패키지가 아니다. 모듈을 서비스로 떼어 내면 그때 `apps/` 에 하나 는다.

### ③ 패키지로 떼어 내는 때 — 권장: **두 번째로 쓰는 앱이 실제로 생겼을 때**

| 선택지 | 얻는 것 | 잃는 것 |
|---|---|---|
| 미리 나눈다 | 처음부터 깔끔해 보인다 | 쓰는 곳이 하나뿐인 패키지가 쌓인다. 경계를 짐작으로 긋는다 |
| **두 번째 앱이 쓸 때** | 실제로 필요한 것만 나뉜다 | 그때 옮기는 수고가 든다 |
| 세 번째가 쓸 때 | 추상화가 더 정확하다 | 같은 코드가 한동안 두 벌이다 |

### ④ 백엔드와 프론트가 함께 쓰는 것 — 권장: **API 계약 하나를 정본으로, 언어에 따라 방법만 다르게**

| 선택지 | 언제 |
|---|---|
| **계약 패키지** (`packages/contracts`) | 양쪽이 같은 언어(TypeScript)일 때 |
| **OpenAPI 로 생성** | 언어가 다를 때(Python + TypeScript). 손으로 고치지 않는다 |
| 손으로 각각 적기 | 쓰지 않는다 — 두 벌이 어긋나도 아무도 모른다 |

함께 쓰는 것은 **계약(요청 · 응답 모양)까지**다. 백엔드의 도메인 엔티티를 프론트로 넘기지 않는다(HEX-010 과 같은 이유).

### ⑤ 이름 — 권장: **앱은 역할로, 패키지는 담은 것으로**

`apps/api` · `apps/web` · `apps/worker` (✕ `apps/next-app`). 패키지는 `contracts` · `ui` 처럼 무엇이 들었는지로 (✕ `common` · `utils` · `shared`).

### ⑥ 저장소를 나누는 때 — 권장: **아래 중 하나가 실제로 나타났을 때**

1. 볼 수 있는 사람이 다르다 (외주 · 공개 저장소)
2. 다른 팀이 다른 일정으로 배포한다
3. 함께 바뀌는 일이 거의 없다 (다른 제품이다)

### ⑦ 도구 — 권장: **패키지 매니저의 workspace 로 시작, 느려지면 Turborepo** (PR 리뷰에서 추가)

| 도구 | 확인한 것 |
|---|---|
| pnpm workspace | 패키지를 잇고, [의존 순서대로 돌리고](https://pnpm.io/cli/recursive), [바뀐 패키지만 고른다](https://pnpm.io/filtering). 캐시는 문서에 없다 |
| Turborepo | 캐시가 중심이다. [나중에 더할 수 있다](https://turborepo.dev/docs/getting-started/add-to-existing-repository). [Python 지원](https://turborepo.dev/docs/guides/tools/python)은 실험 단계이고, 그 밖의 언어는 [`package.json` 스크립트로 감싼다](https://turborepo.dev/docs/guides/multi-language) |
| Nx | [JS/TS 빌드 시스템 + 다른 언어용 플러그인](https://nx.dev/docs/getting-started/intro), 모듈 경계 규칙. Turborepo 와의 비교는 Nx 쪽 글([이전 안내](https://nx.dev/concepts/turbo-and-nx))만 읽었다 |
| just | [명령을 모아 두는 도구](https://just.systems/man/en/). 빌드 시스템이 아니다 |

## 4. 결정

2026-12-11, 사용자 선택 — 권장안 그대로.

| # | 결정 |
|---|---|
| ① 저장소 | 제품마다 하나 |
| ③ 패키지로 떼어 내는 때 | 두 번째 앱이 실제로 쓸 때 |
| ④ API 타입 | 언어가 같으면 계약 패키지, 다르면 OpenAPI 로 생성 |

② · ⑤ · ⑥ 은 따로 묻지 않고 권장안을 쓴다. ⑦ 은 PR 리뷰에서 사용자가 묻고 권장안대로 추가했다.

**반영**: [monorepo](../../designs/repository/monorepo/SKILL.md) (MONOREPO-001 ~ 011). ⑤ 의 예로 든 `apps/worker` 는 별도로 빌드할 때만 앱이다 — 같은 코드를 워커로 띄우는 것은 앱으로 세지 않는다(`modular-monolith` 와 같게).

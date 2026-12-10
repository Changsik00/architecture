---
type: research
date: 2026-12-10
status: 결정됨
tags: [architecture, research, conventions]
---

# 설계 단위 — "설계 하나"는 무엇으로 이루어지나

> spec-01-01 조사 문서. 이 저장소에서 **설계 하나**(예: `hexagonal-architecture`)를 어떤 파일 · 디렉토리 구성으로 담을지 선택지를 비교한다. 검증 형식의 *내용*은 spec-01-02, 에이전트용 문서의 *내용*은 spec-01-03 에서 정한다 — 여기서는 **단위와 배치**만 정한다.

## 결론 먼저

- **권장: D — 설계 폴더 3파일** (`SKILL.md` 규칙 정본 + `references/decision.md` 결정 + `explainer.md` 학습).
- 기존 4파일(A)에서 `checklist.md` 를 없애고, **규칙마다 "확인 방법" 열**을 `SKILL.md` 규칙 표에 붙인다. 규칙과 검증이 한 줄에 있어 어긋날 수 없다.
- 이유 요약: 배포 단위(Agent Skill 폴더)를 유지하면서, 파일 수를 줄이고(킥오프 간소화), 규칙 정본을 한 곳에 둔다(드리프트 방지). 학습 문서는 Diátaxis 원칙대로 분리한다.

---

## 이 결정이 풀어야 하는 것

README 목표 4개에서 나온 요구:

| # | 요구 | 출처 |
|---|---|---|
| R1 | 사람이 **공부**할 문서와 에이전트가 **따를** 문서를 둘 다 만족 (두 독자, 두 밀도) | 목표 2 · 3 |
| R2 | 프로젝트에 **그대로 넘길** 수 있다 (Agent Skills · `AGENTS.md`) | 목표 2 |
| R3 | 같은 사실이 여러 곳에 적혀 **어긋나지 않는다** | 이전 프로젝트 교훈 (Thingking ↔ rag-ingestion 규칙 복사 · 드리프트) |
| R4 | 학습 문서를 **Pages 로 공개**하기 쉽다 | 목표 3 |
| R5 | 결정이 바뀌면 **옛 결정을 남기고 새 결정으로 대체**할 수 있다 | README 원칙 "최신 흐름을 반영" |
| R6 | 설계 하나를 쓰는 비용이 낮다 (킥오프 간소화와 같은 정신) | 목표 4 |

---

## 레퍼런스 — 업계는 어떻게 나누나

| 레퍼런스 | 나누는 방식 | 이 결정에 주는 시사점 |
|---|---|---|
| [Diátaxis](https://diataxis.fr/) | 문서를 독자 필요로 4종 분리 — tutorial · how-to · reference · **explanation**. 섞으면 둘 다 나빠진다 | 학습(explanation)과 지시(reference/how-to)는 **다른 파일**이어야 한다 → R1 |
| [Agent Skills 규격](https://agentskills.io/specification) | 폴더 하나 = 스킬. `SKILL.md`(짧게) + `references/` · `scripts/` · `assets/` 를 필요할 때 펼쳐 읽음 (progressive disclosure) | 폴더 단위면 **설치 도구 그대로 배포** 가능 → R2. 상세는 `references/` 로 |
| [MADR](https://adr.github.io/madr/) · [Nygard ADR](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions) | 결정 하나 = 파일 하나, 상태(proposed · accepted · superseded) | 결정은 **독립 파일**이어야 대체 이력이 남는다 → R5 |
| [Google AIP](https://google.aip.dev/1) | 설계 하나 = 문서 하나. 그 안에 Guidance(MUST/SHOULD) + Rationale | 규칙과 근거를 **한 문서**에 둬도 된다 — 단, 학습용 서술은 얇다 |
| [microservices.io 패턴](https://microservices.io/patterns/) | 패턴 하나 = 페이지 하나 (context · problem · forces · solution · resulting context · related) | 학습 문서의 **흐름**(explainer 구조)의 근거 |
| [Zalando API Guidelines](https://opensource.zalando.com/restful-api-guidelines/) · [FSD Steiger](https://github.com/feature-sliced/steiger) | 규칙마다 번호 + 강도, 규칙 ↔ 검사 도구 연결 | **규칙과 확인 방법을 한 줄에** 붙이는 근거 → R3 |

### 이전 프로젝트 (참고 — 정답 아님)

| 프로젝트 | 방식 | 이 결정에서 본 점 |
|---|---|---|
| design-vault | 층 분리: `core/` · `decisions/` · `explainers/<주제>/` + `glossary` · `index` · `log` | 학습 · 강의에는 강했음. 대신 "설계 하나"를 보려면 3곳을 오가야 함 |
| service-foundry | 3층: `reference/`(무엇) · `adr/`(왜) · `explainers/`(어떻게) — Diátaxis 와 유사 | ADR 29개가 번호순이라 **주제별로 묶여 보이지 않음**(에러 처리 ADR 5편이 0008~0027 에 흩어짐) |
| 이 저장소 (기존 규약) | 설계 폴더 4파일 | 끝까지 쓴 설계가 0개 — 검증 안 됨 |

---

## 선택지

### A. 설계 폴더 4파일 (기존 규약)

```
designs/<영역>/<설계>/
  SKILL.md                  ← 지시 (규칙 ID 표)
  references/decision.md    ← 왜 · 선택지 · 재검토
  references/checklist.md   ← 규칙별 체크 항목
  explainer.md              ← 학습
```
- 근거: [Agent Skills 규격](https://agentskills.io/specification) (폴더 + `references/`)
- 장점: 네 면이 명확히 분리. Agent Skill 폴더라 배포 쉬움.
- 단점: 규칙이 `SKILL.md` 와 `checklist.md` 두 곳에 **ID로 갈라짐** — 규칙을 고치면 두 파일을 같이 고쳐야 함. 설계 하나에 파일 4개는 무겁다(R6).

### B. 층 분리 (design-vault · service-foundry · Diátaxis 식)

```
decisions/<설계>.md
explainers/<영역>/<설계>.md
skills/<설계>/SKILL.md
checklists/<설계>.md
```
- 근거: [Diátaxis](https://diataxis.fr/) (독자 필요별 분리)
- 장점: Pages 공개 시 `explainers/` 만 그대로 사이트가 됨(R4). 층마다 규약이 단순.
- 단점: 설계 하나가 4곳에 흩어짐 → 한 설계를 넘기거나 고칠 때 누락 위험(R2 · R3). service-foundry 에서 본 "주제가 흩어지는" 문제가 그대로.

### C. 단일 문서 (Google AIP · 패턴 페이지 식)

```
designs/<영역>/<설계>.md    ← 상황 · 문제 · 결정 · 규칙 · 확인 방법 · 근거 · 내 질문 전부
```
- 근거: [Google AIP](https://google.aip.dev/1) · [microservices.io 패턴](https://microservices.io/patterns/) (설계 하나 = 문서 하나)
- 장점: 정본이 진짜 한 곳(R3 최고). 쓰기 가장 가벼움(R6).
- 단점: 에이전트에게 학습용 서술까지 통째로 넘어감 — "모델이 모르는 것만 짧게"(2026-12-09 결정)와 충돌(R1). 결정 대체 이력을 남기기 어려움(R5). Agent Skill 폴더가 아니므로 배포 시 변환 필요(R2).

### D. 설계 폴더 3파일 — 규칙 + 확인 방법 통합 (권장)

```
designs/<영역>/<설계>/
  SKILL.md                  ← 지시 + 지키기: 규칙 ID · 강도 · 규칙 · **확인 방법** (규칙 정본)
  references/decision.md    ← 정하기: 왜 · 선택지 비교 · 벗어나는 경우 · 재검토 조건 (ADR 생명주기)
  explainer.md              ← 알기: 패턴 언어 흐름 학습 문서 (Pages 공개 대상)
```
- 근거: [Agent Skills 규격](https://agentskills.io/specification) · [Diátaxis](https://diataxis.fr/) · [Zalando](https://opensource.zalando.com/restful-api-guidelines/) (규칙 번호 + 강도) · [MADR](https://adr.github.io/madr/)
- 장점: 폴더 = Agent Skill 그대로(R2). 규칙과 확인 방법이 **한 행**이라 어긋날 수 없음(R3, Zalando · Steiger 방식). 학습 문서는 분리(R1, Diátaxis). 결정은 독립 파일이라 대체 이력 유지(R5). 파일 3개(R6).
- 단점: `SKILL.md` 가 조금 길어진다(확인 방법 열). 시나리오 같은 **긴 검증**은 행 하나에 안 들어감 → spec-01-02 에서 시나리오가 필요하다고 정하면 `references/scenarios.md` 를 **선택 파일**로 추가한다.
- Pages: `explainer.md` 만 모아 사이트를 만든다(빌드 도구에서 `designs/**/explainer.md` 수집) — 공개 방식은 Phase 10 에서 정한다.

---

## 비교

| 요구 | A 4파일 | B 층 분리 | C 단일 문서 | **D 3파일** |
|---|:---:|:---:|:---:|:---:|
| R1 두 독자 · 두 밀도 | ✅ | ✅ | ❌ | ✅ |
| R2 그대로 넘기기 (Skill 폴더) | ✅ | 🟡 흩어짐 | 🟡 변환 필요 | ✅ |
| R3 드리프트 없음 | 🟡 규칙 · 체크 분리 | ❌ 4곳 | ✅ | ✅ |
| R4 Pages 공개 | 🟡 수집 필요 | ✅ | 🟡 학습 · 규칙 섞임 | 🟡 수집 필요 |
| R5 결정 대체 이력 | ✅ | ✅ | ❌ | ✅ |
| R6 쓰는 비용 | ❌ 4파일 | ❌ 4곳 | ✅ | 🟡 3파일 |

---

## 설계 단위 밖의 공통 층 (선택지와 무관하게 둔다)

| 위치 | 역할 | 이유 |
|---|---|---|
| `kickoff/` | 킥오프 결정 시트 — 결정 순서대로 한 줄씩, 설계로 링크 | 목표 4. 설계가 아니라 **설계를 고르는 순서** |
| `glossary.md` | 용어집 단일 정본 | design-vault · service-foundry 공통, 정의 한 곳 |
| `index.md` | 카탈로그 단일 정본 — 디렉토리별 README 금지 | design-vault · service-foundry 공통 원칙 |
| `CHANGELOG.md` | append-only 변경 · 결정 이력 | 기존 유지 |
| `docs/research/` | 조사 기록 (정본 아님) | 기존 유지 |

---

## 결정

- **선택**: **D — 설계 폴더 3파일** (`SKILL.md` 규칙 + 확인 방법 · `references/decision.md` · `explainer.md`)
- **결정일**: 2026-12-10 (사용자 선택, spec-01-01)
- **이유**: Agent Skill 폴더 배포성(R2)과 규칙 정본 한 곳(R3)을 동시에 만족하는 유일한 안. 학습 문서 분리(R1)와 결정 대체 이력(R5)도 유지한다.
- **반영**: [CONVENTIONS.md](../../CONVENTIONS.md) `설계 단위` 절
- **열린 것**: 긴 검증(시나리오) 선택 파일 형식 → spec-01-02, `SKILL.md` 분량 · 담을 것 → spec-01-03

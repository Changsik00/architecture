---
type: research
date: 2026-12-10
status: 결정됨
tags: [architecture, research, conventions, agents]
---

# 에이전트용 형식 — SKILL.md 에 무엇을 담고, 프로젝트는 설계를 어떻게 선언하나

> spec-01-03 조사 문서. 설계 단위(3파일)와 규칙 표 · 검증은 이미 정해졌다 — [design-unit-options](./design-unit-options.md) · [md-verification-options](./md-verification-options.md). 여기서는 **(가) `SKILL.md` 내용 규칙**과 **(나) 프로젝트 `AGENTS.md` 와의 관계**를 정한다. 설치 · 복사 · 링크 방식은 Phase 10.

## 결론 먼저

- **(가) 권장: 150줄 이하 + 규칙 15개 이하.** 담는 것은 우리 선택 · 규칙 · 흔한 실수뿐이다. `description` 은 "무엇을 정하나 + 언제 꺼내나 + 검색 키워드"로 쓴다.
- **(나) 권장: N1 선언 목록형.** 프로젝트 `AGENTS.md` 에는 "채택한 설계 목록 + 벗어난 것"만 적고 규칙은 복사하지 않는다. Claude Code 는 `CLAUDE.md` 에서 `AGENTS.md` 를 가리킨다.

---

## 확인한 규격 (2026-12-10 원문 기준)

| 규격 | 이 결정에 관련된 내용 |
|---|---|
| [Agent Skills](https://agentskills.io/specification) | `name` 1~64자 · 폴더 이름과 같아야 함. `description` 1~1024자 — "무엇을 하는지 + 언제 쓰는지 + 키워드". 시작 시 모든 스킬의 이름 · 설명(약 100 토큰)만 읽고, 활성화되면 `SKILL.md` 본문 전체를 읽는다 → **본문 500줄 이하 · 5000 토큰 이하 권장**. `references/` 는 필요할 때만 읽고, `SKILL.md` 에서 **한 단계 깊이**까지만 |
| [AGENTS.md](https://agents.md/) | "에이전트를 위한 README". 형식 자유. 하위 폴더에 두면 **가장 가까운 파일이 우선**. Codex · Cursor · Gemini CLI · Copilot 등 20여 도구가 읽음. **Claude Code 는 목록에 없음** → `CLAUDE.md` 에서 가리켜야 함 |

---

## (가) `SKILL.md` 내용 규칙

### 담을 것 / 뺄 것

| 담는다 (모델이 모르는 것) | 빼고 → 어디로 |
|---|---|
| 우리 선택 한 줄 (기본값) | 선택지 비교 · 근거 → `references/decision.md` |
| 언제 적용하나 · **언제 적용하지 않나** | 패턴 원리 · 역사 · 다이어그램 해설 → `explainer.md` |
| 규칙 표 (ID · 강도 · 규칙 · 확인 방법) | 구현 코드 · 프레임워크 API → 참고 구현 링크 |
| 하지 말 것 — 흔한 실수 + 왜 틀렸는지 한 줄 | 내 프로젝트 이야기 → `explainer.md` `내 프로젝트에선` |
| 참고 링크 (`references/` · 참고 구현) | 긴 상황 검증 → `references/scenarios.md` |

근거: 에이전트는 hexagonal 이 무엇인지 이미 안다. 설계가 흔들리는 원인은 지식 부족이 아니라 **선택이 정해지지 않은 것**이다(2026-12-09 결정, README "에이전트마다 설계가 다르다"). [Thoughtworks Radar — curated shared instructions](https://www.thoughtworks.com/radar/techniques/curated-shared-instructions-for-software-teams) 도 지침은 팀이 정한 *선택*을 담으라고 한다.

### 분량 — 선택지

| | G1 규격 상한만 | G2 줄 수 예산 | G3 줄 수 + 규칙 수 예산 |
|---|---|---|---|
| 기준 | 500줄 · 5000 토큰 이하 | 150줄 이하 (2026-12-09 기존 결정) | 150줄 이하 **+ 규칙 15개 이하**, 넘으면 설계를 나눈다 |
| 근거 | [Agent Skills](https://agentskills.io/specification) | 같은 규격 + 한 프로젝트에서 여러 스킬이 함께 활성화됨 | 같음 + [Zalando](https://opensource.zalando.com/restful-api-guidelines/) · Google AIP 가 "너무 커서 회사마다 자체판을 만든다"(benchmark.md §B) |
| 장점 | 제약 최소 | 프로젝트에 설계 5~10개를 넣어도 컨텍스트 부담이 작다 | 분량뿐 아니라 **설계 크기**도 통제 — 하나의 설계가 여러 결정을 삼키는 것을 막는다 |
| 단점 | 설계 여러 개가 겹치면 컨텍스트가 커짐 | 규칙 30개를 짧게 욱여넣을 수 있음 | 경계 사례에서 설계 분리 판단이 필요 |

→ **권장 G3.** 접두사 하나 = 설계 하나 = 결정 하나에 가깝게 유지된다. 폐기된 `api-error-model` 초안은 규칙이 15개(APIERR-001~015)로 이미 상한이었다 — 그 이상이면 결정이 두 개 이상 섞였을 가능성이 높다.

### `description` 작성 기준

```yaml
description: >-
  <무엇을 정하나 한 문장>. <언제 꺼내나 — 트리거 상황>.
  키워드: <원전 이름>, <한글 이름>, <동의어>
```

예: `도메인을 포트 뒤에 두고 의존을 안쪽으로만 향하게 하는 서비스 구조 규칙. 새 서비스 · 모듈의 레이어 구조를 잡거나 리뷰할 때 쓴다. 키워드: hexagonal architecture, ports and adapters, 헥사고날, 포트 어댑터, clean architecture`

- 규격의 나쁜 예("Helps with PDFs.")처럼 **무엇만** 쓰고 **언제**를 빼면 에이전트가 꺼내지 않는다.
- 키워드에 한글 이름을 넣는다 — 한국어로 지시해도 걸리게.

---

## (나) 프로젝트 `AGENTS.md` 와의 관계 — 선택지

### N1. 선언 목록형 (권장)

```markdown
## 아키텍처 설계
이 프로젝트는 아래 설계를 따른다. 규칙은 각 스킬에 있다 — 여기에 복사하지 않는다.

| 설계 | 벗어난 것 |
|---|---|
| hexagonal-architecture | 없음 |
| transactional-outbox | OUTBOX-004 SHOULD 미적용 — docs/adr/0003 |
```
- 근거: [Golden Path](https://redhat.com/en/topics/platform-engineering/golden-paths) (강한 기본값 + 벗어날 길), [GitHub Spec Kit](https://github.github.com/spec-kit/) constitution (프로젝트 원칙을 한 문서에 선언)
- 장점: **정본은 스킬 한 곳** — 프로젝트에는 "무엇을 채택했나"만 남아 드리프트가 없다. 벗어난 것이 규칙 ID 단위로 기록된다. 에이전트가 항상 읽는 `AGENTS.md` 에 목록이 있으므로 스킬을 **확실히** 꺼낸다. 킥오프 시트(Phase 2)의 산출물이 곧 이 표가 된다.
- 단점: 스킬 폴더가 프로젝트에 실제로 있어야 동작 (설치 방식 → Phase 10).

### N2. 규칙 인라인형

```markdown
## 아키텍처 규칙
- LAYER-001 MUST 의존은 바깥 → 안쪽으로만 …
- LAYER-002 MUST NOT 도메인은 프레임워크 · ORM 에 의존하지 않는다 …
(채택 설계의 규칙 전부)
```
- 근거: [ruler](https://github.com/DVisionPRO/ruler) · [rulesync](https://raw.githubusercontent.com/dyoshikawa/rulesync/HEAD/README.md) (정본에서 도구별 파일을 생성)
- 장점: 스킬을 지원하지 않는 도구도 읽는다.
- 단점: 규칙이 프로젝트마다 **복사**된다 — Thingking ↔ rag-ingestion 에서 실제로 갈라진 방식. 생성 도구 없이 손으로 하면 반드시 드리프트. 채택 설계가 늘면 모든 규칙이 **항상** 컨텍스트에 실린다.

### N3. 스킬 단독형

```markdown
(AGENTS.md 에 설계 언급 없음 — 스킬 description 자동 발견에 맡김)
```
- 근거: [Agent Skills](https://agentskills.io/specification) progressive disclosure
- 장점: 프로젝트 쪽 작성이 0.
- 단점: 에이전트가 스킬을 꺼낼지가 `description` 매칭에 달려 **비결정적** — README 문제 1("에이전트마다 · 세션마다 설계가 다르다")을 그대로 남긴다. 벗어난 것을 기록할 자리가 없다.

### 비교

| 축 | N1 선언 목록 | N2 규칙 인라인 | N3 스킬 단독 |
|---|:---:|:---:|:---:|
| 에이전트 중립 | ✅ (`CLAUDE.md` 포인터 1줄 필요) | ✅ | 🟡 스킬 지원 도구만 |
| 드리프트 없음 (정본 한 곳) | ✅ | ❌ | ✅ |
| 벗어남 기록 | ✅ 규칙 ID 단위 | 🟡 복사본을 고침 | ❌ |
| 컨텍스트 비용 | ✅ 목록만 상시, 규칙은 활성화 시 | ❌ 규칙 전부 상시 | ✅ |
| Phase 2 지시 장면 재현 ("이 설계대로") | ✅ 확실 | ✅ | 🟡 매칭에 의존 |

### 이전 프로젝트 (참고 — 정답 아님)

| 프로젝트 | 방식 | 본 점 |
|---|---|---|
| Thingking · rag-ingestion | 규칙을 프로젝트 constitution 에 복사 (N2 수동판) | 두 프로젝트 사이에서 이미 달라짐 → N2 의 실패 사례 |
| service-foundry | `CLAUDE.md` 가 harness-kit fragment 를 import, 구조 정본은 `docs/reference/architecture.md` 한 곳 | "포인터만 두고 정본은 한 곳" — N1 과 같은 방향 |

---

## Claude Code 는 어떻게 하나

Claude Code 는 `AGENTS.md` 를 직접 읽지 않으므로(위 확인), 프로젝트 `CLAUDE.md` 에 한 줄로 가리킨다.

```markdown
@AGENTS.md
```

정본은 `AGENTS.md` 하나로 유지되고, 에이전트 중립 원칙(README)을 지킨다.

---

## 결정

- **선택 (가)**: **G3** — `SKILL.md` 150줄 이하 + 규칙 15개 이하, 넘으면 설계를 나눈다. 담을 것 · 뺄 것 · `description` 기준은 위 표대로
- **선택 (나)**: **N1 선언 목록형** — 프로젝트 `AGENTS.md` 에 채택 설계 + 벗어난 것(규칙 ID · ADR)만. Claude Code 는 `CLAUDE.md` 에 `@AGENTS.md`
- **결정일**: 2026-12-10 (사용자 선택, spec-01-03)
- **이유**: 정본을 스킬 한 곳에 두어 드리프트를 막고(Thingking ↔ rag-ingestion 실패 사례), 에이전트가 설계를 확실히 꺼내며, 벗어남을 규칙 ID 단위로 남길 수 있다. 분량은 여러 스킬 동시 활성화를 고려해 규격 상한보다 작게
- **반영**: [CONVENTIONS.md](../../CONVENTIONS.md) `🤖 에이전트용 형식` 절 · `SKILL.md` 템플릿
- **넘긴 것**: 스킬 폴더를 프로젝트에 넣는 방식 → Phase 10

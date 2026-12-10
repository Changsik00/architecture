---
id: ADR-003
type: convention
date: 2026-12-10
status: accepted
---

# ADR-003: 에이전트용 형식 — SKILL.md 예산 · AGENTS.md 선언 목록형

## 📚 Context

README 목표 2는 "알고 지시한다 — 일괄 적용": 어느 에이전트 · 어느 프로젝트든 같은 설계가 적용돼야 한다. 이전 프로젝트(Thingking · rag-ingestion)는 아키텍처 규칙을 프로젝트마다 복사했고, 두 프로젝트 사이에서 이미 달라졌다. 한 프로젝트에서 설계 스킬 여러 개가 함께 활성화된다.

## 🎯 Decision

- `SKILL.md` 에는 우리 선택 · 언제(적용 안 함 포함) · 규칙 표 · 하지 말 것만 담는다. **본문 150줄 · 규칙 15개 이하**, 넘으면 설계를 나눈다. `description` = 무엇 + 언제 + 키워드(한글 포함).
- 프로젝트 `AGENTS.md` 는 **선언 목록형** — 채택한 설계 목록과 벗어난 것(규칙 ID · 프로젝트 ADR)만 적고 규칙은 복사하지 않는다. `AGENTS.md` 를 직접 읽지 않는 에이전트는 자기 지침 파일에서 가리킨다(Claude Code: `CLAUDE.md` 에 `@AGENTS.md`).

## 📊 Consequences

- **긍정**: 규칙 정본이 스킬 한 곳이라 드리프트가 없다. 목록이 항상 읽히므로 스킬이 확실히 활성화된다. 벗어남이 규칙 ID 단위로 남는다. 선언 표가 킥오프 시트의 산출물이 된다.
- **부정**: 스킬 폴더가 프로젝트에 실제로 있어야 동작한다 — 설치 방식은 Phase 10 에서 정한다.
- **중립**: 분량 예산은 Agent Skills 권고(500줄 · 5000 토큰)보다 작다.

## 🔀 Alternatives

- **규칙 인라인형 (ruler · rulesync 식)**: 스킬 미지원 도구도 읽음 — 비채택: 규칙이 프로젝트마다 복사돼 드리프트, 규칙 전부가 상시 컨텍스트.
- **스킬 단독형**: 프로젝트 작성 0 — 비채택: 활성화가 `description` 매칭에 달려 비결정적, 벗어남 기록 자리가 없음.
- **분량 규격 상한만 (500줄)**: 제약 최소 — 비채택: 여러 스킬 동시 활성화 시 컨텍스트 부담, 설계 크기를 통제하지 못함.

## 📌 Status

Accepted (2026-12-10, spec-01-03 머지 시점, 사용자 선택).

## 🔗 Related

- 비교 · 근거: [agent-facing-format-options](../research/agent-facing-format-options.md)
- 규약 반영: [CONVENTIONS](../../CONVENTIONS.md) `🤖 에이전트용 형식` 절
- 선행: [ADR-001](./ADR-001-design-unit.md) · [ADR-002](./ADR-002-md-verification.md)
- spec: `specs/spec-01-03-agent-facing-format/`

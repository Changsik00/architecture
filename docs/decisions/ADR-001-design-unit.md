---
id: ADR-001
type: decision
date: 2026-12-10
status: accepted
---

# ADR-001: 설계 하나 = 폴더 하나, 3파일

## 📚 Context

이 저장소는 개발 전반의 구조적 설계를 md 가이드로 미리 정해 두고, 사람은 공부하고 에이전트에게는 "이 설계로 해줘"라고 지시한다(README). 이전 규약의 4파일 단위(`SKILL` · `decision` · `checklist` · `explainer`)는 끝까지 써 본 설계가 0개라 검증되지 않았고, 규칙이 `SKILL.md` 와 `checklist.md` 두 곳에 갈라져 있었다.

## 🎯 Decision

설계 하나는 `designs/<영역>/<설계-이름>/` 폴더(Agent Skill 규격)이며 3파일로 이룬다 — `SKILL.md`(규칙 정본: ID · 강도 · 규칙 · **확인 방법**) · 설계 폴더의 references/decision.md(결정 · 대체 이력) · `explainer.md`(학습). `checklist.md` 는 두지 않고 확인 방법을 규칙 표의 열로 둔다.

## 📊 Consequences

- **긍정**: 폴더 그대로 프로젝트에 넣을 수 있다. 규칙과 확인 방법이 한 행이라 어긋나지 않는다. 학습 문서가 분리돼 Pages 공개 대상이 명확하다.
- **부정**: Pages 를 만들 때 `explainer.md` 를 모으는 수집 단계가 필요하다.
- **중립**: 긴 검증이 필요하면 선택 파일 설계 폴더의 references/scenarios.md 를 더한다 (ADR-002).

## 🔀 Alternatives

- **4파일 (기존)**: 면이 가장 명확 — 비채택: 규칙이 두 파일로 갈라지고 쓰는 비용이 큼.
- **층 분리 (design-vault · service-foundry 식)**: Pages 공개가 쉬움 — 비채택: 설계 하나가 4곳에 흩어짐.
- **단일 문서 (Google AIP 식)**: 가장 가벼움 — 비채택: 학습용 서술이 에이전트에게 통째로 넘어가고 결정 대체 이력을 남기기 어려움.

## 📌 Status

Accepted (2026-12-10, spec-01-01 머지 시점, 사용자 선택).

## 🔗 Related

- 비교 · 근거: [design-unit-options](../research/design-unit-options.md)
- 규약 반영: [CONVENTIONS](../../CONVENTIONS.md) `🧱 설계 단위` 절
- spec: `specs/spec-01-01-design-unit/`

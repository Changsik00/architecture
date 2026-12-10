---
id: ADR-002
type: convention
date: 2026-12-10
status: accepted
---

# ADR-002: md 검증 — 규칙 체크 + 변경 시나리오 + 자동화 표기

## 📚 Context

README 목표 1은 "md로 설계하고 md로 검증한다" — 코드를 돌리지 않고 문서와 구조만으로 설계가 맞는지 판정한다. 이 저장소의 설계는 여러 프로젝트에 적용할 일반 가이드라서, 구체 시스템 하나를 검증했던 design-vault 방식(Gherkin · 요구사항 추적)을 그대로 쓸 수 없다.

## 🎯 Decision

검증 대상을 ① 가이드 자체 ② 프로젝트 설계안으로 나눈다. ②의 정적 구조는 `SKILL.md` 규칙 표 `확인 방법` 칸(`문서:` · `구조:` · `자동화:`)으로, 동적 상황은 선택 파일 설계 폴더의 references/scenarios.md(ATAM 경량 4요소: 자극 · 기대 반응 · 판정 · 관련 규칙)로 판정한다. ①은 CONVENTIONS 의 고정 가이드 점검표로 확인한다. 모든 판정은 예/아니오로 끝난다.

## 📊 Consequences

- **긍정**: 에이전트가 낸 설계안을 코드 없이 규칙 ID 단위로 판정하고, 수정 지시도 규칙 ID 로 돌려줄 수 있다. 정적(구조)과 동적(변경 상황)이 서로 못 보는 것을 보완한다.
- **부정**: 변경 시나리오는 작성 비용이 있다 (선택 파일로 완화).
- **중립**: `MUST` 규칙은 `문서:` 또는 `구조:` 확인 방법이 최소 하나 필요하다 — `자동화:` 만으로는 코드 없이 판정할 수 없다.

## 🔀 Alternatives

- **Gherkin 행위 시나리오**: 테스트 코드로 옮기기 쉬움 — 비채택: 일반 가이드에는 Given 대상(테이블 · API · 페르소나)이 없음.
- **점검 질문 목록 (Well-Architected 식)**: 빠뜨린 관점 발견 — 비채택: 열린 질문이라 예/아니오 판정이 안 됨. 킥오프 시트에서 쓴다.
- **규칙 체크만**: 가장 가벼움 — 비채택: "요구가 바뀌면 버티나"를 검증하지 못함.

## 📌 Status

Accepted (2026-12-10, spec-01-02 머지 시점, 사용자 선택).

## 🔗 Related

- 비교 · 근거: [md-verification-options](../research/md-verification-options.md)
- 규약 반영: [CONVENTIONS](../../CONVENTIONS.md) `✅ 검증` 절
- 선행: [ADR-001](./ADR-001-design-unit.md)
- spec: `specs/spec-01-02-md-verification/`

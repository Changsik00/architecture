# docs(spec-03-03): 아키텍처 테스트 설계 — 구조 규칙을 CI 에서 막기

## 📋 Summary

### 배경 및 목적

앞의 세 설계가 "무엇을 지킬지"를 정했지만 문서로만 있었다. 이 PR 은 **코드가 정말 지키는지 도구로 막는 방법**을 정한다: 첫 커밋부터 CI 에서 막고, 에이전트는 작업을 끝낼 때 같은 명령을 돌린다. Phase 3 의 마지막 설계다.

### 주요 변경 사항
- [x] `designs/repository/architecture-tests/` — 규칙 11개(86줄), 결정, 시나리오 3개, 학습 문서
- [x] 세 설계의 규칙 10개에 `자동화:` 표시 — 도구로 막을 수 있는 규칙이 무엇인지 한눈에 보인다
- [x] **도구가 못 보는 것**을 분명히 적었다 — 통과했다고 다 지킨 것이 아니다
- [x] 킥오프 시트 2번이 다 채워졌다 (`❓` 9개 — phase 목표 달성)
- [x] 용어집에 2개 추가

### Phase 컨텍스트
- **Phase**: `phase-03` (구조 · 저장소)
- **본 SPEC 의 역할**: 세 번째이자 마지막 spec. 앞의 세 설계를 코드에서 지키게 한다

## 🎯 Key Review Points

1. **ARCHTEST-008** 과 `검사가 실패하면`: 에이전트가 통과시키려고 규칙을 느슨하게 하지 못하고, 경계를 바꾸는 것은 사람이 정한다.
2. **`머지를 막을 수 없는 저장소`**: GitHub 무료 요금제의 비공개 저장소는 검사가 실패해도 머지된다.
3. **`도구가 보지 못하는 것`**: 남의 테이블을 SQL 로 읽는 것은 막지 못한다.

## 🧪 Verification

맥락 없는 에이전트로 시험했다. 정답표는 실행 전에 커밋했다. 기록 → `docs/research/architecture-tests-verification.md`

| 시험 | 결과 |
|---|---|
| 고르기 — 지시에 맞는 설계를 꺼내나 | 5/5 |
| 지시하기 — 강제 계획을 짜줘 | 막을 규칙 10개를 모두 넣음. 규칙 11개 · 시나리오 3개 모두 통과 |
| 지키기 — 심은 위반 6개를 찾나 | 놓친 것 0, 잘못 짚은 것 0, 판정 불가 0 |
| 네 설계가 부딪치는 규칙 | 0쌍 |

도구를 실제로 설치해 돌려 보지는 않았다. 시험에서 나온 문구를 고친 뒤 다시 시험하지도 않았다 — phase 통합 테스트에서 함께 확인한다.

## 📦 Files Changed

### 🆕 New Files
- `designs/repository/architecture-tests/{SKILL,explainer}.md`, `references/{decision,scenarios}.md`
- `docs/research/dependency-enforcement-options.md`: 선택지 비교 · 결정
- `docs/research/architecture-tests-verification.md`: 블라인드 검증
- `specs/spec-03-03-architecture-fitness-functions/{spec,task,walkthrough,pr_description}.md`

### 🛠 Modified Files
- `designs/{structure,repository}/*/`: `자동화:` 칸과 연결 정리
- `CONVENTIONS.md`: `자동화:` 칸의 형식
- `kickoff/{sheet,example}.md`, `index.md`, `glossary.md`
- `backlog/phase-03.md`: 결정 기록, phase-FF 항목

## ✅ Definition of Done

- [x] 문서 대조 · 블라인드 검증 통과
- [x] 사용자가 기본값 선택
- [x] `walkthrough.md` · `pr_description.md` ship commit

## 🔗 관련 자료

- Phase: `backlog/phase-03.md`
- Walkthrough: `specs/spec-03-03-architecture-fitness-functions/walkthrough.md`

🤖 Generated with [Claude Code](https://claude.com/claude-code)

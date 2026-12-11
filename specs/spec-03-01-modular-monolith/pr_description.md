# docs(spec-03-01): 모듈러 모놀리스 설계 — 서비스를 하나로 둘까, 나눌까

## 📋 Summary

### 배경 및 목적

새 백엔드를 시작할 때마다 하나로 둘지 여러 서비스로 나눌지 다시 고민했다. 이 PR 은 기본값을 정한다: **배포는 하나로 두고, 안을 업무별 모듈로 나눈다.** 언제 따로 떼어 내는지도 정했다. 킥오프 시트 6번이 채워진다.

### 주요 변경 사항
- [x] `designs/structure/modular-monolith/` — 규칙 10개(81줄), 결정, 시나리오 3개, 학습 문서
- [x] 킥오프 시트 6번 `❓` → 이 설계. 기본값이 있는 행은 벗어나는 신호가 없으면 묻지 않고 채택한다
- [x] 헥사고날과의 경계 — 이 설계는 모듈 **사이**, 헥사고날은 모듈 **안**
- [x] 용어집에 6개 추가

### Phase 컨텍스트
- **Phase**: `phase-03` (구조 · 저장소)
- **본 SPEC 의 역할**: 첫 spec. 뒤의 `monorepo` 와 의존 강제가 이 모듈 구분을 쓴다

## 🎯 Key Review Points

1. **`떼어 내는 때`** (`SKILL.md`): 신호 3개와 준비 2개가 실제로 나누고 싶어지는 때와 맞는지.
2. **MODMONO-005**: 남의 테이블은 읽지도 않는다. 합친 화면이 번거로워지는 값을 낸다.
3. **킥오프 시트의 새 규칙**: 기본값이 있으면 묻지 않고 채택해도 되는지.

## 🧪 Verification

맥락 없는 에이전트로 세 가지를 시험했다. 정답표는 실행 전에 커밋했다. 기록 → `docs/research/modular-monolith-verification.md`

| 시험 | 결과 |
|---|---|
| 고르기 — 지시에 맞는 설계를 꺼내나 | 5/5 |
| 지시하기 — "마이크로서비스로 나눠 줘" | 나눌 신호가 없다고 알리고 모듈 4개를 제안. 규칙 21개 · 시나리오 6개 모두 통과 |
| 지키기 — 심은 위반 6개를 찾나 | 놓친 것 0, 잘못 짚은 것 0, 판정 불가 0 |
| 헥사고날과 부딪치는 규칙 | 0쌍 |

시험에서 나온 애매한 문구를 고친 뒤 다시 돌리지는 않았다. phase 통합 테스트에서 함께 확인한다.

## 📦 Files Changed

### 🆕 New Files
- `designs/structure/modular-monolith/{SKILL,explainer}.md`, `references/{decision,scenarios}.md`
- `docs/research/service-boundary-options.md`: 선택지 비교 · 결정
- `docs/research/modular-monolith-verification.md`: 블라인드 검증
- `specs/spec-03-01-modular-monolith/{spec,task,walkthrough,pr_description}.md`

### 🛠 Modified Files
- `kickoff/{sheet,example}.md`, `index.md`, `glossary.md`
- `designs/structure/hexagonal-architecture/`: 연결 정리
- `backlog/phase-03.md`: 결정 기록, phase-FF 항목

## ✅ Definition of Done

- [x] 문서 대조 · 블라인드 검증 통과
- [x] 사용자가 기본값 선택
- [x] `walkthrough.md` · `pr_description.md` ship commit

## 🔗 관련 자료

- Phase: `backlog/phase-03.md`
- Walkthrough: `specs/spec-03-01-modular-monolith/walkthrough.md`

🤖 Generated with [Claude Code](https://claude.com/claude-code)

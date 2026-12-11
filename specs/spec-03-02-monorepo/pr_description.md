# docs(spec-03-02): 모노레포 설계 — 저장소와 패키지를 어떻게 나눌까

## 📋 Summary

### 배경 및 목적

백엔드와 프론트를 함께 만들 때마다 저장소를 나눌지, 공통 코드를 어디 둘지 다시 정했다. 이 PR 은 기본값을 정한다: **한 제품은 저장소 하나, 패키지는 두 번째 앱이 실제로 쓸 때.** 킥오프 시트 2번의 앞부분이 채워진다.

### 주요 변경 사항
- [x] `designs/repository/monorepo/` — 규칙 11개(98줄), 결정, 시나리오 3개, 학습 문서
- [x] **백엔드만 · 프론트만 만들면** 저장소 루트가 곧 앱이다. 지킬 규칙은 2개뿐이다
- [x] API 타입은 언어가 같으면 계약 패키지, 다르면 OpenAPI 로 생성
- [x] 도구는 패키지 매니저의 workspace 로 시작하고, 느려지면 Turborepo 를 더한다 (리뷰 반영)
- [x] 킥오프 시트 2번 — 저장소를 묻지 않고 기본값으로 채택한다. 강제 수단은 spec-03-03 까지 `❓`
- [x] 용어집에 5개 추가

### Phase 컨텍스트
- **Phase**: `phase-03` (구조 · 저장소)
- **본 SPEC 의 역할**: 두 번째 spec. 처음으로 **공통 대상**(`target: common`) 설계다

## 🎯 Key Review Points

1. **`만드는 것에 따른 모양`** (`SKILL.md`): 프론트만 · 백엔드만 쓸 때 군더더기가 없는지.
2. **MONOREPO-007**: 두 번째 앱이 쓰기 전에는 패키지로 빼지 않는다. service-foundry 와 반대 방향이다.
3. **MONOREPO-011**: 패키지 이름에 `common` · `utils` · `shared` · `core` 를 쓰지 않는다.

## 🧪 Verification

맥락 없는 에이전트로 시험했다. 정답표는 실행 전에 커밋했다. 기록 → `docs/research/monorepo-verification.md`

| 시험 | 결과 |
|---|---|
| 고르기 — 지시에 맞는 설계를 꺼내나 | 5/5 |
| 지시하기 — "저장소를 나눠 줘" | 나눌 이유가 없다고 알리고 하나로 제안. 세 설계의 규칙 32개 · 시나리오 9개 모두 통과 |
| 지시하기 — 프론트만 | 루트가 곧 앱, 백엔드 설계 없음 |
| 지키기 — 심은 위반 6개를 찾나 | 놓친 것 0, 잘못 짚은 것 0, 판정 불가 0 |
| 세 설계가 부딪치는 규칙 | 0쌍 |

시험에서 나온 문구를 고친 뒤 다시 돌리지는 않았다. phase 통합 테스트에서 함께 확인한다.

## 📦 Files Changed

### 🆕 New Files
- `designs/repository/monorepo/{SKILL,explainer}.md`, `references/{decision,scenarios}.md`
- `docs/research/repository-structure-options.md`: 선택지 비교 · 결정
- `docs/research/monorepo-verification.md`: 블라인드 검증
- `specs/spec-03-02-monorepo/{spec,task,walkthrough,pr_description}.md`

### 🛠 Modified Files
- `kickoff/{sheet,example}.md`, `index.md`, `glossary.md`
- `backlog/phase-03.md`: 결정 기록, phase-FF 항목

## ✅ Definition of Done

- [x] 문서 대조 · 블라인드 검증 통과
- [x] 사용자가 기본값 선택
- [x] `walkthrough.md` · `pr_description.md` ship commit

## 🔗 관련 자료

- Phase: `backlog/phase-03.md`
- Walkthrough: `specs/spec-03-02-monorepo/walkthrough.md`

🤖 Generated with [Claude Code](https://claude.com/claude-code)

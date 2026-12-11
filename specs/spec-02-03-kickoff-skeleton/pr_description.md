# docs(spec-02-03): 킥오프 결정 시트 · 용어집

## 📋 Summary

### 배경 및 목적

설계는 하나 생겼지만 새 프로젝트가 이 저장소에 들어오는 입구가 없었다. 이 PR 은 **새 프로젝트에서 무엇을 어떤 순서로 정할지** 알려 주는 시트와 용어집을 만든다. 시트를 다 채우면 프로젝트의 `AGENTS.md` 한 절이 나온다.

### 주요 변경 사항
- [x] `kickoff/sheet.md` — 점검 질문 8개 → 결정 표 12행 → `AGENTS.md` 로 옮기기
- [x] `kickoff/example.md` — 가상 프로젝트(회의실 예약)로 끝까지 채운 예
- [x] `glossary.md` — 용어 27개
- [x] `AGENTS.md` 에 적는 것이 늘었다 — 쓰지 않기로 한 설계(`미채택`), 설계가 없어 프로젝트가 정하는 결정(ADR 경로 또는 `미정`)

### Phase 컨텍스트
- **Phase**: `phase-02` (형식 시범 + 킥오프 골격)
- **본 SPEC 의 역할**: phase-02 의 마지막 spec. 머지되면 phase 마무리(통합 테스트 → main PR)로 넘어간다.

## 🎯 Key Review Points

1. **결정 표 12행의 구성과 순서** (`kickoff/sheet.md` 2절): Phase 3 ~ 9 가 채울 목록이 된다.
2. **`미정` 표시**: 에이전트가 정하지 않은 것을 추측하지 않고 묻게 하는 장치다.
3. **한계**: 12행 중 설계가 있는 것은 1행뿐이다. 시작 결정이 실제로 줄어드는 효과는 Phase 3 부터 나온다.

## 🧪 Verification

맥락 없는 에이전트에게 시트와 설계 폴더만 주고 가상 프로젝트 2개를 채우게 했다. 기대 결과는 실행 전에 커밋했다.

**결과 요약**:
- ✅ 기대 결과와 13/13 일치
- ✅ 규칙 본문을 복사한 행 0개, 없는 설계를 채택한 행 0개
- ✅ 빈 절 0개, 깨진 링크 0개
- ✅ 설명 문서와 용어집의 정의 6/6 같음

에이전트가 애매하다고 보고한 3건은 시트에 반영했다. 고친 문구는 다시 시험하지 않았고, phase 마무리에서 확인한다.

## 📦 Files Changed

### 🆕 New Files
- `kickoff/sheet.md` · `kickoff/example.md` · `glossary.md`
- `docs/research/kickoff-dry-run.md`: 시험 기록
- `specs/spec-02-03-kickoff-skeleton/{spec,task,walkthrough,pr_description}.md`

### 🛠 Modified Files
- `CONVENTIONS.md`: `AGENTS.md` 선언 형식 · 킥오프와 용어집 작성법 · 점검표 10번째 항목
- `designs/structure/hexagonal-architecture/explainer.md`: 용어집 링크
- `index.md` · `README.md` · `backlog/phase-02.md` · `backlog/queue.md`

## ✅ Definition of Done

- [x] 기대 결과 대조 통과
- [x] `walkthrough.md` ship commit 완료
- [x] `pr_description.md` ship commit 완료

## 🔗 관련 자료

- Phase: `backlog/phase-02.md`
- 시험 기록: `docs/research/kickoff-dry-run.md`
- Walkthrough: `specs/spec-02-03-kickoff-skeleton/walkthrough.md`

🤖 Generated with [Claude Code](https://claude.com/claude-code)

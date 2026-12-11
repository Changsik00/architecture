# docs(spec-x-kickoff-usage): 새 프로젝트에서 쓰는 법

## 📋 Summary

### 배경 및 목적

설계와 킥오프 시트는 있지만 **기획이 나온 뒤 무엇을 어떻게 말하면 되는지** 적혀 있지 않았다. 시트가 `AGENTS.md` 에서 끝나, 설계를 프로젝트에 넣는 단계도 없었다.

### 주요 변경 사항
- [x] **README `이렇게 쓴다`** — 기획부터 첫 기능까지 사람이 할 말을 순서대로 적음
- [x] **킥오프 시트 `4. 설계 넣기`** — 에이전트가 채택한 설계를 프로젝트에 복사하고 가져온 커밋을 적음
- [x] **기획을 `docs/brief.md` 에 남긴다** — 시험에서 업무 규칙이 사라지는 것을 발견해 추가
- [x] phase-03 마감 표시

## 🎯 Key Review Points

1. **README `이렇게 쓴다`**: 이대로 따라 할 수 있는지.
2. **복사 방식**: 원본을 고쳐도 이미 시작한 프로젝트에는 반영되지 않는다. 다시 복사해야 한다.

## 🧪 Verification

빈 프로젝트에서 맥락 없는 에이전트 1개로 시험했다. 시트만 보고 끝까지 진행했고, 채택한 설계 3개를 원본과 똑같이 복사했다. 시험 뒤에 고친 문구는 다시 시험하지 않았다.

## 📦 Files Changed

### 🛠 Modified Files
- `README.md`, `kickoff/{sheet,example}.md`, `CONVENTIONS.md`, `CHANGELOG.md`, `backlog/queue.md`

### 🆕 New Files
- `specs/spec-x-kickoff-usage/{spec,task,walkthrough,pr_description}.md`

## ✅ Definition of Done

- [x] 시험 통과
- [x] `walkthrough.md` · `pr_description.md` ship commit

🤖 Generated with [Claude Code](https://claude.com/claude-code)

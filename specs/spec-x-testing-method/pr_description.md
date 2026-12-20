# docs(spec-x-testing-method): 설계마다 시험하는 법

## 📋 Summary

### 배경 및 목적

설계 10개 가운데 `input-validation` 만 시험하는 법을 말했다. 예시를 다 만들 수는 없지만 **방법은 제시해야 한다** — 혼자 시험하는 법과, 기대는 것이 바뀔 때 어느 시험만 깨져야 맞는지.

### 주요 변경 사항
- [x] **나머지 9개 설계에 `## 시험하는 법`** — 겹마다 그 겹만 할 수 있는 것과 무엇으로 대신하나(대체 구현 · 진짜 DB · 고정 데이터), 의존이 바뀔 때 깨질 곳과 그 밖이 깨지면 어긴 규칙
- [x] **규약** — SKILL 템플릿에 절, 가이드 점검표 11항목
- [x] **검증에서 나온 말 보정** — 설계 사이에 다르게 읽히던 곳 21개 (규칙 뜻은 그대로)
- [x] phase-04 마감 표시

## 🎯 Key Review Points

1. **`architecture-tests` 의 테스트 예외를 좁혔다**: "테스트는 무엇이든 불러와도 된다" → 자기 앱 안에서만. MONOREPO-004 에 테스트 단서가 없어 안내를 규칙에 맞춘 것이다.
2. **조회 응답의 모르는 값은 고장** (`input-validation` 안내): INPUT-010 본문대로. 대기는 남아 마무리 작업이 다시 묻는다.
3. **이월**: 아는 칸에 새 값을 더하는 것이 새 버전인지는 규칙 뜻에 닿아 정하지 않았다.

## 🧪 Verification

블라인드, 정답표를 먼저 커밋했다.
- 따르기: 맞음 16 · 놓침 1 · 틀림 1 — 둘 다 정답표가 넘친 것. 설계 문장이 없어서 놓친 것 0
- 부딪힘: 1차 충돌 2 · 애매함 11 → 2차 충돌 0 · 애매함 6 → 모두 말 보정. 3차는 돌리지 않았다

상세: `docs/research/testing-method-verification.md`

## 📦 Files Changed

### 🛠 Modified Files
- `designs/*/*/SKILL.md` (10개 — 9개 새 절, `input-validation` 은 보정만), `CONVENTIONS.md`, `CHANGELOG.md`, `backlog/{queue,phase-04}.md`

### 🆕 New Files
- `docs/research/testing-method-verification.md`
- `specs/spec-x-testing-method/{spec,task,walkthrough,pr_description}.md`

## ✅ Definition of Done

- [x] 검증 통과
- [x] `walkthrough.md` · `pr_description.md` ship commit

🤖 Generated with [Claude Code](https://claude.com/claude-code)

# Task List: spec-02-03

> 모든 task 는 한 commit 에 대응합니다 (One Task = One Commit).
> 매 commit 직후 본 파일의 체크박스를 갱신해야 합니다.
> 코드 없는 저장소 — "테스트" 는 기대 결과 대조로 대신합니다.

---

## Pre-flight

- [x] Plan Accept (사용자 승인)

---

## Task 1: 브랜치 생성 + spec 계획 커밋

- [x] `git checkout -b spec-02-03-kickoff-skeleton` (base: `phase-02-format-pilot` 최신)
- [x] 대상: `specs/spec-02-03-kickoff-skeleton/spec.md`, `task.md`, `backlog/phase-02.md` · `backlog/queue.md`
- [x] `backlog/phase-02.md` 의 `kickoff.md` 표기를 `kickoff/` 로 통일
- [x] Commit: `docs(spec-02-03): add spec plan`

---

## Task 2: 가상 프로젝트 + 기대 결과 (시트를 쓰기 전)

- [x] `docs/research/kickoff-dry-run.md` — 가상 프로젝트 설명, 결정 12행의 기대 답, 기대하는 `AGENTS.md`
- [x] Commit: `docs(spec-02-03): add dry run project and expected result`

---

## Task 3: 킥오프 결정 시트

- [x] `kickoff/sheet.md` — 점검 질문 · 결정 표 · `AGENTS.md` 로 옮기기
- [x] `CONVENTIONS.md` — `kickoff/` 파일 구성, `AGENTS.md` 선언 형식(미채택 · 프로젝트가 정한 것)
- [x] Commit: `docs(spec-02-03): add kickoff decision sheet`

---

## Task 4: 용어집

- [x] `glossary.md`
- [x] `explainer.md` `용어 정리` 정의 맞춤, `CONVENTIONS.md` 예시 문구 · 점검표 10번째 항목
- [x] Commit: `docs(spec-02-03): add glossary`

---

## Task 5: 맥락 없는 에이전트로 채워 보기

- [ ] 새 서브에이전트에 프로젝트 설명 · `kickoff/sheet.md` · 설계 폴더만 제공
- [ ] 출력 원문 + 기대 결과 대조를 기록, 어긋난 곳은 시트를 고침
- [ ] `kickoff/example.md` 작성
- [ ] Commit: `docs(spec-02-03): run kickoff dry run and add example`

---

## Task 6: 연결 정리

- [ ] `index.md` 킥오프 · 용어집 절, 조사 기록 등재
- [ ] `backlog/phase-02.md` 결정 기록
- [ ] Commit: `docs(spec-02-03): link kickoff and glossary from index`

---

## Task 7: Ship (필수)

### 🚦 Pre-Push Quality Gate
- [ ] spec.md 검증 계획 전체 실행 → 모두 PASS

### 📝 산출물 작성
- [ ] **walkthrough.md 작성**
- [ ] **pr_description.md 작성**
- [ ] Commit: `docs(spec-02-03): ship walkthrough and pr description`

### 🚀 Push & PR
- [ ] `git push -u origin spec-02-03-kickoff-skeleton`
- [ ] PR 생성 (`/hk-ship` → base: `phase-02-format-pilot`)

# Task List: spec-03-03

> 모든 task 는 한 commit 에 대응합니다 (One Task = One Commit).
> 매 commit 직후 본 파일의 체크박스를 갱신해야 합니다.
> 코드 없는 저장소 — "테스트" 는 정답표 대조로 대신합니다.

---

## Pre-flight

- [x] Plan Accept (사용자 승인)

---

## Task 1: 브랜치 생성 + spec 계획 커밋

- [x] `git checkout -b spec-03-03-architecture-fitness-functions` (base: `phase-03-structure-repository`)
- [x] 대상: `specs/spec-03-03-architecture-fitness-functions/spec.md`, `task.md`
- [x] Commit: `docs(spec-03-03): add spec plan`

---

## Task 2: 선택지 비교

- [x] 원전 조사
- [x] `docs/research/dependency-enforcement-options.md` — 선택지 비교 + 정해야 할 것 6개의 권장안
- [x] Commit: `docs(spec-03-03): compare dependency enforcement options`

### 🛑 결정 게이트
- [x] 실행을 멈추고 권장안 제시 → 사용자 선택

---

## Task 3: 설계 작성 — 정하기 · 지시하기

- [x] 비교 문서에 결정 반영, `references/decision.md`
- [x] `SKILL.md` · `references/scenarios.md`
- [x] `index.md` 표 · 접두사 등록
- [x] Commit: `docs(spec-03-03): add architecture tests decision and rules`

---

## Task 4: 설계 작성 — 알기 · 연결

- [x] `explainer.md`, `glossary.md`
- [x] `kickoff/sheet.md` 2번, `kickoff/example.md`, 세 설계의 `자동화:` 칸
- [x] 가이드 점검표 10항목
- [x] Commit: `docs(spec-03-03): add architecture tests explainer and kickoff default`

---

## Task 5: 위반 설계안 + 정답표 (에이전트 실행 전)

- [x] `docs/research/architecture-tests-verification.md` — 위반 설계안 · 정답표 · 지시문
- [x] Commit: `docs(spec-03-03): add violating proposal and answer key`

---

## Task 6: 블라인드 검증 + 보정

- [x] 고르기 · 지시하기 · 지키기 실행 → 기록 · 대조
- [x] 어긋난 곳 보정 (규칙의 뜻이 바뀌면 멈추고 사용자에게 확인)
- [x] Commit: `docs(spec-03-03): run blind verification and apply fixes`

---

## Task 7: Ship (필수)

### 🚦 Pre-Push Quality Gate
- [x] spec.md 검증 계획 전체 실행 → 모두 PASS

### 📝 산출물 작성
- [x] **walkthrough.md 작성**
- [x] **pr_description.md 작성**
- [x] Commit: `docs(spec-03-03): ship walkthrough and pr description`

### 🚀 Push & PR
- [x] `git push -u origin spec-03-03-architecture-fitness-functions`
- [x] PR 생성 (`/hk-ship` → base: `phase-03-structure-repository`)

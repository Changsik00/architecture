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

- [ ] 원전 조사
- [ ] `docs/research/dependency-enforcement-options.md` — 선택지 비교 + 정해야 할 것 6개의 권장안
- [ ] Commit: `docs(spec-03-03): compare dependency enforcement options`

### 🛑 결정 게이트
- [ ] 실행을 멈추고 권장안 제시 → 사용자 선택

---

## Task 3: 설계 작성 — 정하기 · 지시하기

- [ ] 비교 문서에 결정 반영, `references/decision.md`
- [ ] `SKILL.md` · `references/scenarios.md`
- [ ] `index.md` 표 · 접두사 등록
- [ ] Commit: `docs(spec-03-03): add fitness function decision and rules`

---

## Task 4: 설계 작성 — 알기 · 연결

- [ ] `explainer.md`, `glossary.md`
- [ ] `kickoff/sheet.md` 2번, `kickoff/example.md`, 세 설계의 `자동화:` 칸
- [ ] 가이드 점검표 10항목
- [ ] Commit: `docs(spec-03-03): add fitness function explainer and kickoff default`

---

## Task 5: 위반 설계안 + 정답표 (에이전트 실행 전)

- [ ] `docs/research/architecture-fitness-functions-verification.md` — 위반 설계안 · 정답표 · 지시문
- [ ] Commit: `docs(spec-03-03): add violating proposal and answer key`

---

## Task 6: 블라인드 검증 + 보정

- [ ] 고르기 · 지시하기 · 지키기 실행 → 기록 · 대조
- [ ] 어긋난 곳 보정 (규칙의 뜻이 바뀌면 멈추고 사용자에게 확인)
- [ ] Commit: `docs(spec-03-03): run blind verification and apply fixes`

---

## Task 7: Ship (필수)

### 🚦 Pre-Push Quality Gate
- [ ] spec.md 검증 계획 전체 실행 → 모두 PASS

### 📝 산출물 작성
- [ ] **walkthrough.md 작성**
- [ ] **pr_description.md 작성**
- [ ] Commit: `docs(spec-03-03): ship walkthrough and pr description`

### 🚀 Push & PR
- [ ] `git push -u origin spec-03-03-architecture-fitness-functions`
- [ ] PR 생성 (`/hk-ship` → base: `phase-03-structure-repository`)

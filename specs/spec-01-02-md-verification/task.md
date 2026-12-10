# Task List: spec-01-02

> 모든 task 는 한 commit 에 대응합니다 (One Task = One Commit).
> 매 commit 직후 본 파일의 체크박스를 갱신해야 합니다.
> 코드 없는 저장소 — "테스트" 는 spec.md 검증 계획의 문서 대조(grep · 수동 시나리오)로 대신합니다.

---

## Pre-flight

- [x] Plan Accept (사용자 승인)

---

## Task 1: 브랜치 생성 + spec 계획 문서 커밋

### 1-1. 브랜치 생성
- [x] `git checkout -b spec-01-02-md-verification` (base: `phase-01-conventions-reset` 최신)

### 1-2. 계획 문서 커밋
- [x] 대상: `specs/spec-01-02-md-verification/spec.md`, `specs/spec-01-02-md-verification/task.md`, `backlog/phase-01.md`(sdd 표 갱신), `backlog/queue.md`(sdd 갱신)
- [x] Commit: `docs(spec-01-02): add spec plan`

---

## Task 2: 검증 방식 선택지 비교 문서

### 2-1. 조사 · 작성
- [ ] 이전 프로젝트 검증 문서 확인: design-vault `core/bdd-scenarios.md` · `core/e2e-journeys.md` · `core/requirements.md`
- [ ] 업계 레퍼런스 확인: SEI ATAM quality attribute scenario · Well-Architected review · fitness function · Zalando 규칙 · Gherkin
- [ ] `docs/research/md-verification-options.md` 작성 — 검증 대상 구분 · 선택지 · 비교 축 5개 · 선택지별 레퍼런스 링크 · 권장안

### 2-2. 검증
- [ ] 선택지마다 업계 레퍼런스 링크 1개 이상 확인
- [ ] Commit: `docs(spec-01-02): compare md verification options`

### 2-3. 🛑 사용자 결정 게이트
- [ ] 실행을 멈추고 선택지 제시 (Choice Presentation Protocol)
- [ ] 사용자 선택을 비교 문서 결정 절과 `backlog/phase-01.md` 결정 기록에 반영 (Task 3 커밋에 포함)

---

## Task 3: CONVENTIONS.md 검증 절 작성 + 예시

### 3-1. 작성
- [ ] `✅ 검증` 절: `확인 방법` 칸 형식 · (선택 시) 긴 검증 선택 파일 템플릿 · 설계안 대조 절차 · 결과 기록 형식
- [ ] 예시 1개: 가상 설계안을 규칙 몇 개로 대조해 예/아니오 판정
- [ ] spec-01-01 결과와 모순되는 부분 보정 + 대조표 갱신
- [ ] `index.md` 조사 기록 표에 비교 문서 추가
- [ ] 결정 반영: 비교 문서 결정 절, `backlog/phase-01.md` 결정 기록

### 3-2. 검증
- [ ] `grep -n "spec-01-02 에서 정의" CONVENTIONS.md` → 0건
- [ ] 예시 판정 열 존재, 판정 불가 0건
- [ ] `grep -n "md-verification-options" index.md` → 1건
- [ ] Commit: `docs(spec-01-02): define md verification in conventions`

---

## Task 4: Ship (필수)

### 🚦 Pre-Push Quality Gate

- [ ] spec.md 검증 계획 전체 재실행 → 모두 PASS

### 📝 산출물 작성

- [ ] **walkthrough.md 작성**
- [ ] **pr_description.md 작성**
- [ ] Commit: `docs(spec-01-02): ship walkthrough and pr description`

### 🚀 Push & PR

- [ ] `git push -u origin spec-01-02-md-verification`
- [ ] PR 생성 (`/hk-ship` → base: `phase-01-conventions-reset`)

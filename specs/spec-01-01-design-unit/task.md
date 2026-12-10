# Task List: spec-01-01

> 모든 task 는 한 commit 에 대응합니다 (One Task = One Commit).
> 매 commit 직후 본 파일의 체크박스를 갱신해야 합니다.
> 코드 없는 저장소 — "테스트" 는 spec.md 검증 계획의 문서 대조(grep · 수동 시나리오)로 대신합니다.

---

## Pre-flight

- [x] Plan Accept (사용자 승인)

---

## Task 1: 브랜치 생성 + phase · spec 계획 문서 커밋

### 1-1. 브랜치 생성
- [x] `git checkout -b spec-01-01-design-unit`

### 1-2. 계획 문서 커밋
- [x] 대상: `backlog/phase-01.md`, `backlog/queue.md`, `specs/spec-01-01-design-unit/spec.md`, `specs/spec-01-01-design-unit/task.md`
- [x] 설치 부산물(`.harness-kit/` · `.claude/` · `.gitignore` · `CLAUDE.md`)은 포함하지 않음 (phase-FF 대상)
- [x] Commit: `docs(spec-01-01): add phase-01 backlog and spec plan`

---

## Task 2: 설계 단위 선택지 비교 문서

### 2-1. 조사 · 작성
- [x] 이전 프로젝트 문서 구조 확인: design-vault(`WIKI.md` · `CONVENTIONS.md`), service-foundry(`docs/CONVENTIONS.md` · `docs/index.md`)
- [x] 업계 레퍼런스 확인: Agent Skills 규격 · MADR · arc42 · Diátaxis (필요 시 추가)
- [x] `docs/research/design-unit-options.md` 작성 — 선택지 3개 이상 · 비교 축 5개 · 선택지별 레퍼런스 링크 · 권장안

### 2-2. 검증
- [x] 선택지마다 업계 레퍼런스 링크 1개 이상 확인
- [x] Commit: `docs(spec-01-01): compare design unit options`

### 2-3. 🛑 사용자 결정 게이트
- [x] 실행을 멈추고 선택지 제시 (Choice Presentation Protocol)
- [x] 사용자 선택을 `docs/research/design-unit-options.md` 결정 절과 `backlog/phase-01.md` 결정 기록에 반영 (Task 3 커밋에 포함)

---

## Task 3: CONVENTIONS.md 구조 절 재작성

### 3-1. 작성
- [x] 선택된 설계 단위 기준으로 디렉토리 · 설계 단위 · 템플릿 · 이름 · 규칙 ID · 상태 표기 · 다루는 높이 · 스택 표기 · 문서 작성 절 재작성
- [x] 검증 형식 절 → `spec-01-02 에서 정의` 자리 표시
- [x] 에이전트용 형식 절 → `spec-01-03 에서 정의` 자리 표시
- [x] 유지 · 변경 · 폐기 대조표 추가
- [x] 결정 반영: `docs/research/design-unit-options.md` 결정 절, `backlog/phase-01.md` 결정 기록

### 3-2. 검증
- [x] `grep -n "spec-01-02" CONVENTIONS.md` · `grep -n "spec-01-03" CONVENTIONS.md` → 각 1건 이상
- [x] 템플릿 절마다 설명 있음 (빈 절 0개, 자리 표시 제외)
- [x] Commit: `docs(spec-01-01): rewrite conventions structure for chosen design unit`

---

## Task 4: index.md 재구성 + README 표 정합

### 4-1. 작성
- [ ] `index.md` 를 새 디렉토리 · 단위 구조로 재구성, 폐기 전제 제거, `APIERR` 재사용 금지 기록 유지
- [ ] `README.md` `📁 구성` · `🧩 무엇을 담나` 표 중 모순되는 줄만 수정 (없으면 생략)

### 4-2. 검증
- [ ] `grep -nE "수확|harvest|재선정 대기" index.md` → 0건
- [ ] `index.md` · `README.md` 로컬 링크 대상 파일 모두 존재
- [ ] 디렉토리 · 파일 이름이 CONVENTIONS 와 일치 (불일치 0건)
- [ ] Commit: `docs(spec-01-01): restructure index to new conventions`

---

## Task 5: Ship (필수)

### 🚦 Pre-Push Quality Gate

- [ ] spec.md 검증 계획 전체 재실행 → 모두 PASS

### 📝 산출물 작성

- [ ] **walkthrough.md 작성**
- [ ] **pr_description.md 작성**
- [ ] Commit: `docs(spec-01-01): ship walkthrough and pr description`

### 🚀 Push & PR

- [ ] `git push -u origin spec-01-01-design-unit`
- [ ] PR 생성 (`/hk-ship` → base: `phase-01-conventions-reset`)

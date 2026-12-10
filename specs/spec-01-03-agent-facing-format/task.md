# Task List: spec-01-03

> 모든 task 는 한 commit 에 대응합니다 (One Task = One Commit).
> 매 commit 직후 본 파일의 체크박스를 갱신해야 합니다.
> 코드 없는 저장소 — "테스트" 는 spec.md 검증 계획의 문서 대조(grep · 수동 시나리오)로 대신합니다.

---

## Pre-flight

- [x] Plan Accept (사용자 승인)

---

## Task 1: 브랜치 생성 + spec 계획 · 범위 조정 커밋

### 1-1. 브랜치 생성
- [x] `git checkout -b spec-01-03-agent-facing-format` (base: `phase-01-conventions-reset` 최신)

### 1-2. 계획 문서 커밋
- [x] 대상: `specs/spec-01-03-agent-facing-format/spec.md`, `task.md`, `backlog/phase-01.md`(범위 조정 · 결정 기록 · sdd 표), `backlog/queue.md`(Phase 10 이관 표시 · sdd 갱신)
- [x] Commit: `docs(spec-01-03): add spec plan and narrow scope`

---

## Task 2: 에이전트용 형식 선택지 비교 문서

### 2-1. 조사 · 작성
- [x] 업계 레퍼런스 확인: Agent Skills 규격 · AGENTS.md · 스킬 작성 가이드 · Spec Kit constitution · ruler/rulesync · Thoughtworks Radar(공유 지침)
- [x] 이전 프로젝트 참고: Thingking ↔ rag-ingestion 규칙 복사 · 드리프트 (`docs/research/past-projects.md` §2)
- [x] `docs/research/agent-facing-format-options.md` 작성 — (가) 내용 규칙 · (나) 관계 선택지 · 비교 축 5개 · 선택지별 레퍼런스 링크 · 권장안

### 2-2. 검증
- [x] 선택지마다 업계 레퍼런스 링크 1개 이상 확인
- [x] Commit: `docs(spec-01-03): compare agent-facing format options`

### 2-3. 🛑 사용자 결정 게이트
- [x] 실행을 멈추고 선택지 제시 (Choice Presentation Protocol)
- [x] 사용자 선택을 비교 문서 결정 절과 `backlog/phase-01.md` 결정 기록에 반영 (Task 3 커밋에 포함)

---

## Task 3: CONVENTIONS.md 에이전트용 형식 절 작성 + 예시

### 3-1. 작성
- [x] `🤖 에이전트용 형식` 절: `SKILL.md` 내용 규칙 · `AGENTS.md` 관계 · 프로젝트 `AGENTS.md` 예시 1개
- [x] `SKILL.md` 템플릿 머리 메모 교체
- [x] 대조표 `에이전트용 형식` 행 갱신
- [x] `index.md` 조사 기록 등재
- [x] 결정 반영: 비교 문서 결정 절, `backlog/phase-01.md` 결정 기록

### 3-2. 검증
- [x] `grep -n "spec-01-03 에서 정의" CONVENTIONS.md` → 0건
- [x] `grep -n "| 보류 |" CONVENTIONS.md` → 0건
- [x] `grep -n "agent-facing-format-options" index.md` → 1건
- [x] 예시 ↔ 결정 방식 불일치 0건, spec-01-01/02 결과와 모순 0건
- [x] Commit: `docs(spec-01-03): define agent-facing format in conventions`

---

## Task 4: Ship (필수)

### 🚦 Pre-Push Quality Gate

- [ ] spec.md 검증 계획 전체 재실행 → 모두 PASS

### 📝 산출물 작성

- [ ] **walkthrough.md 작성**
- [ ] **pr_description.md 작성**
- [ ] Commit: `docs(spec-01-03): ship walkthrough and pr description`

### 🚀 Push & PR

- [ ] `git push -u origin spec-01-03-agent-facing-format`
- [ ] PR 생성 (`/hk-ship` → base: `phase-01-conventions-reset`)

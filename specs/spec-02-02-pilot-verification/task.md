# Task List: spec-02-02

> 모든 task 는 한 commit 에 대응합니다 (One Task = One Commit).
> 매 commit 직후 본 파일의 체크박스를 갱신해야 합니다.
> 코드 없는 저장소 — "테스트" 는 정답표 대조(미탐 · 오탐 · 판정 불가 개수)로 대신합니다.

---

## Pre-flight

- [x] Plan Accept (사용자 승인)

---

## Task 1: 브랜치 생성 + spec 계획 커밋

- [x] `git checkout -b spec-02-02-pilot-verification` (base: `phase-02-format-pilot` 최신)
- [x] 대상: `specs/spec-02-02-pilot-verification/spec.md`, `task.md`, `backlog/phase-02.md` · `backlog/queue.md`(sdd 갱신)
- [x] Commit: `docs(spec-02-02): add spec plan`

---

## Task 2: 위반 설계안 B + 정답표 (에이전트 실행 전)

- [x] `docs/research/pilot-verification.md` 골격 + 위반 설계안 B (MUST 위반 4+ · SHOULD 위반 1+ · 시나리오 실패 1+, 지킨 규칙 섞기)
- [x] 정답표: 규칙 11개 + 시나리오 3개의 기대 판정 · 근거
- [x] 시나리오 A 입력: 스킬 목록(이 설계 + 가상 5개) · 지시 4개 · 기대 선택
- [x] Commit: `docs(spec-02-02): add violating proposal and answer key`

---

## Task 3: 시나리오 A · B · C 실행 + 기록

- [x] 시나리오 A — 맥락 없는 서브에이전트, 스킬 선택
- [x] 시나리오 B — 맥락 없는 서브에이전트, 설계안 A 생성 (설계 폴더 4파일만)
- [x] 시나리오 C — 새 서브에이전트, 설계안 A · B 판정 (`SKILL.md` · `scenarios.md` 만)
- [x] 출력 원문을 검증 기록에 저장
- [x] Commit: `docs(spec-02-02): record blind verification runs`

---

## Task 4: 정답표 대조 + 보정안

- [x] 대조: 시나리오 A 일치 수 · B 미탐/오탐 · A 의 MUST 판정 · 판정 불가 개수
- [x] 실패 원인 분류 (확인 방법 문구 / 규칙 자체 / 규약 절차 / 에이전트 실수) + 보정안
- [x] Commit: `docs(spec-02-02): compare runs with answer key and propose fixes`

### 🛑 보정 게이트
- [x] 실행을 멈추고 대조 결과 · 보정안 제시
- [x] 사용자 선택을 검증 기록 · `backlog/phase-02.md` 결정 기록에 반영 (Task 5 커밋에 포함)

---

## Task 5: 보정 반영

- [x] `SKILL.md` 확인 방법 문구 보정 (뜻이 바뀌면 ID 폐기 + 새 번호)
- [x] `CONVENTIONS.md` 절차 보정 (해당 시)
- [x] `index.md` 조사 기록 등재
- [x] 가이드 점검표 9항목 재점검
- [x] Commit: `docs(spec-02-02): apply verification fixes to skill and conventions`

---

## Task 6: 재검증

- [ ] 보정 항목만 새 서브에이전트로 재판정 → 기록
- [ ] 미탐 0 · 오탐 0 · 판정 불가 0 확인
- [ ] Commit: `docs(spec-02-02): re-verify fixed rules`

---

## Task 7: Ship (필수)

### 🚦 Pre-Push Quality Gate
- [ ] spec.md 검증 계획 전체 재실행 → 모두 PASS

### 📝 산출물 작성
- [ ] **walkthrough.md 작성**
- [ ] **pr_description.md 작성**
- [ ] Commit: `docs(spec-02-02): ship walkthrough and pr description`

### 🚀 Push & PR
- [ ] `git push -u origin spec-02-02-pilot-verification`
- [ ] PR 생성 (`/hk-ship` → base: `phase-02-format-pilot`)

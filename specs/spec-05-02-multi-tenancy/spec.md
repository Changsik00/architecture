# spec-05-02: 여러 회사의 데이터를 섞이지 않게 (multi-tenancy)

## 📋 메타

| 항목 | 값 |
|---|---|
| **Spec ID** | `spec-05-02` |
| **Phase** | `phase-05` |
| **Branch** | `spec-05-02-multi-tenancy` |
| **Base 브랜치** | `phase-05-data-runtime` |
| **상태** | Planning |
| **타입** | Feature (문서) |
| **작성일** | 2026-12-13 |
| **소유자** | changsik |

## 배경 및 문제 정의

### 현재 상황

킥오프 시트 9번(멀티테넌시)은 "서로 다른 회사가 함께 쓰나?"를 묻지만 기본값이 없다. 저장 설계(`data-persistence`)는 관계형 DB 하나와 모듈마다 이름 공간을 정했고, 고객사를 나누는 일은 이 spec 으로 넘겼다. 이전 프로젝트(멀티테넌트 플랫폼 DB 설계)에서 한 번 정한 적이 있다.

### 문제점

1. **한 번의 실수가 가장 큰 사고가 된다.** 조회 하나에서 고객사 조건을 빠뜨리면 남의 회사 데이터가 보인다. 사람이 매번 기억하는 방식은 언젠가 빠진다.
2. **나누는 방식을 나중에 바꾸기 어렵다.** 고객사마다 DB 를 둘지, 한 테이블에 함께 둘지는 데이터가 쌓인 뒤에 바꾸려면 모두 옮겨야 한다.
3. **고객사가 하나인데 처음부터 나눌지 애매하다.** 나누면 지금 비용이 들고, 안 나누면 둘째 고객사가 올 때 비용이 든다.

### 해결 방안

원전을 조사해 선택지를 비교하고, **기본값은 사용자가 고른다**. 결과를 `designs/data/` 아래 설계 하나로 쓰고 맥락 없는 에이전트로 검증한 뒤 시트 9번을 채운다.

## 요구사항

1. **선택지 비교 문서** `docs/research/multi-tenancy-options.md` — 원전을 직접 읽고 쓴다.
   - 정해야 할 것: ① 나누는 방식(고객사마다 DB / 이름 공간 / 같은 테이블에 고객사 칸) ② 요청이 어느 고객사의 것인지 알아내는 곳 ③ 조건을 빠뜨려도 새지 않게 막는 법 ④ 고객사 모두가 함께 쓰는 데이터와 운영자의 조회 ⑤ 고객사 하나를 꺼내거나 지우기 ⑥ 한 고객사가 다른 고객사를 느리게 할 때 ⑦ 지금은 고객사가 하나일 때 미리 할 것
2. **🛑 사용자 결정** — 권장안을 보이고 사용자가 고른다. 설계 이름도 이때 정한다.
3. **설계 폴더** 3파일 + `references/scenarios.md`. `target: backend`, 규칙 15개 이하, `SKILL.md` 150줄 이하.
   - **고객사가 하나인 프로젝트는 "적용하지 않는다"에 분명히 적는다.**
   - 규칙은 DB 이름 없이 쓴다. DB 에 따라 달라지는 곳만 콜아웃으로 적는다.
   - 앞 설계(`data-persistence` · `modular-monolith` · `hexagonal-architecture`)가 정한 것은 다시 적지 않고 규칙 ID 로 가리킨다.
4. **시트 9번을 채운다.**
5. **블라인드 검증** — 정답표를 먼저 커밋한다.
   - **고르기**: "다른 회사 데이터가 보였어" 같은 지시에 이 설계를 꺼내고, 로그인 · 권한 지시에는 꺼내지 않는지.
   - **지시하기**: 앞 설계들과 함께 쓴 설계안이 `MUST` 를 모두 지킨다.
   - **지키기**: 어긴 설계안에서 놓친 위반 0, 판정 불가 0.
6. **연결** — `index.md`, `glossary.md`, `backlog/phase-05.md`, `data-persistence` 의 연결.

## Out of Scope

- 로그인 · 사용자 권한(같은 회사 안에서 누가 무엇을 하나) → Phase 6
- 고객사별 요금 · 사용량 과금, 고객사별 설정 기능
- 이벤트에 고객사를 싣는 방법 → spec-05-03
- 테이블 설계 · 쿼리

## 🛑 사용자 검토 필요

> [!IMPORTANT]
> - [x] **기본값 결정**: Task 2 뒤에 멈춘다. 비교 문서의 권장안을 보고 사용자가 고른다.

## Proposed Changes

#### [NEW] `docs/research/multi-tenancy-options.md` · `multi-tenancy-verification.md`
선택지 비교와 결정 / 블라인드 검증 기록.

#### [NEW] `designs/data/<설계-이름>/`
`SKILL.md` · `references/{decision,scenarios}.md` · `explainer.md`

#### [MODIFY] `kickoff/{sheet,example}.md` · `index.md` · `glossary.md` · `README.md` · 앞 설계의 연결

## 검증 계획

```text
SKILL.md ≤150줄 · 규칙 ≤15개 · MUST 계열마다 문서:/구조: 확인 방법
decision.md status = accepted · 시트의 ❓ = 7
정답표 커밋이 에이전트 실행보다 먼저
```

에이전트 4개: 고르기 · 지시하기 · 지키기 · 지시하기 결과의 판정.

## 롤백 계획

- `git revert`. 문서만 바뀐다.

## ADR 후보

- [x] 없음 — 설계의 결정은 `decision.md` 에 남긴다

## ✅ Definition of Done

- [ ] 문서 대조 · 블라인드 검증 통과
- [ ] 사용자가 기본값 선택
- [ ] `walkthrough.md` 와 `pr_description.md` 작성 및 ship commit
- [ ] `spec-05-02-multi-tenancy` 브랜치 push 완료

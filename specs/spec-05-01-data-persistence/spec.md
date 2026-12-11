# spec-05-01: 무엇을 어디에 어떻게 저장하나 (data-persistence)

## 📋 메타

| 항목 | 값 |
|---|---|
| **Spec ID** | `spec-05-01` |
| **Phase** | `phase-05` |
| **Branch** | `spec-05-01-data-persistence` |
| **Base 브랜치** | `phase-05-data-runtime` |
| **상태** | Planning |
| **타입** | Feature (문서) |
| **작성일** | 2026-12-11 |
| **소유자** | changsik |

## 배경 및 문제 정의

### 현재 상황

킥오프 시트 8번(데이터 저장소 · 식별자 · 트랜잭션 경계)은 시작할 때 묻지만 기본값이 없다. 앞 설계들은 조각만 정했다 — 트랜잭션은 애플리케이션이 정하고 수단은 포트 뒤에 둔다(`hexagonal-architecture`), 테이블마다 주인 모듈이 하나다(`modular-monolith`).

### 문제점

1. **바꾸기 비싼 것을 매번 처음부터 정한다.** 저장소의 종류와 식별자의 모양은 데이터가 쌓인 뒤에 바꾸려면 데이터를 옮겨야 한다.
2. **정하지 않은 것이 드러나지 않는다.** 시험에서 쓰인 설계안은 트랜잭션과 식별자를 가정으로만 적었다. 두 사람이 동시에 고칠 때 어떻게 되는지는 묻는 사람이 없으면 빠진다.
3. **"미정"과 "이미 정한 것"의 경계가 흐리다.** 트랜잭션 경계는 앞 설계가 일부 정했는데 시트에는 미정으로 남는다 (phase-03 통합 테스트).

### 해결 방안

원전을 조사해 선택지를 비교하고, **기본값은 사용자가 고른다**. 결과를 `designs/data/` 아래 설계 하나로 쓰고 맥락 없는 에이전트로 검증한 뒤 시트 8번을 채운다.

## 요구사항

1. **선택지 비교 문서** `docs/research/data-persistence-options.md` — 원전을 직접 읽고 쓴다.
   - 정해야 할 것: ① 저장소의 종류와 수 ② 식별자의 모양, 바깥에 보이는 식별자 ③ 트랜잭션을 어디서 열고 닫나 ④ 둘이 동시에 고칠 때 ⑤ 테이블 모양을 바꾸는 법 ⑥ 지우기와 되살리기(백업)
2. **🛑 사용자 결정** — 권장안을 보이고 사용자가 고른다. 설계 이름도 이때 정한다.
3. **설계 폴더** 3파일 + `references/scenarios.md`. `target: backend`, 규칙 15개 이하, `SKILL.md` 150줄 이하.
   - 규칙은 DB 이름 없이 쓴다. DB 에 따라 달라지는 곳만 콜아웃으로 적는다.
   - 스키마 · 쿼리는 쓰지 않는다. 경계와 정책까지만 쓴다.
   - 앞 설계가 이미 정한 것은 다시 적지 않고 규칙 ID 로 가리킨다.
4. **시트 8번을 채운다** — 이미 정해진 것과 프로젝트가 정할 것이 갈리게 적는다.
5. **블라인드 검증** — 정답표를 먼저 커밋한다.
   - **고르기**: "ID 는 뭘로 할까?" 같은 지시에 이 설계를 꺼내는지.
   - **지시하기**: 앞 설계들과 함께 쓴 설계안이 `MUST` 를 모두 지킨다.
   - **지키기**: 어긴 설계안에서 놓친 위반 0, 판정 불가 0.
6. **연결** — `index.md`, `glossary.md`, `backlog/phase-05.md`.

## Out of Scope

- 고객사별 데이터 격리 → spec-05-02
- 이벤트와 저장을 함께 보장하기, 중복 처리, 모듈 사이의 실패 되돌리기 → spec-05-03
- 암호화 · 개인정보 → Phase 6
- 검색 엔진 · 벡터 저장소 → Phase 9
- 테이블 설계 · 인덱스 · 쿼리

## 🛑 사용자 검토 필요

> [!IMPORTANT]
> - [ ] **기본값 결정**: Task 2 뒤에 멈춘다. 비교 문서의 권장안을 보고 사용자가 고른다.

## Proposed Changes

#### [NEW] `docs/research/data-persistence-options.md` · `data-persistence-verification.md`
선택지 비교와 결정 / 블라인드 검증 기록.

#### [NEW] `designs/data/<설계-이름>/`
`SKILL.md` · `references/{decision,scenarios}.md` · `explainer.md`

#### [MODIFY] `kickoff/{sheet,example}.md` · `index.md` · `glossary.md` · 앞 설계의 연결

## 검증 계획

```text
SKILL.md ≤150줄 · 규칙 ≤15개 · MUST 계열마다 문서:/구조: 확인 방법
decision.md status = accepted · 시트의 ❓ = 8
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
- [ ] `spec-05-01-data-persistence` 브랜치 push 완료

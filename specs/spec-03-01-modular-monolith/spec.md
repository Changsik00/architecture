# spec-03-01: 서비스를 하나로 둘까, 나눌까 (modular-monolith)

## 📋 메타

| 항목 | 값 |
|---|---|
| **Spec ID** | `spec-03-01` |
| **Phase** | `phase-03` |
| **Branch** | `spec-03-01-modular-monolith` |
| **Base 브랜치** | `phase-03-structure-repository` |
| **상태** | Planning |
| **타입** | Feature (문서) |
| **작성일** | 2026-12-11 |
| **소유자** | changsik |

## 배경 및 문제 정의

### 현재 상황

킥오프 시트 6번 "서비스를 하나로 둘까, 나눌까"에는 기본값이 없다. 백엔드를 만들 때마다 에이전트가 이것을 묻고, 사람은 근거 없이 답한다. 헥사고날 설계는 **서비스 하나의 안쪽**만 다루며, 코어가 커졌을 때를 "`modular-monolith` (예정)"로 미뤄 두었다.

### 문제점

1. **처음부터 나누면 비싸다** — 배포 · 통신 · 데이터 일관성 비용을 업무 경계를 알기도 전에 치른다.
2. **하나로 두면 뒤엉킨다** — 경계 없이 자라면 나중에 떼어 낼 수 없다. "하나로 시작하자"만으로는 부족하고 **안을 어떻게 나눌지**가 필요하다.
3. **언제 떼어 낼지 기준이 없다** — 기준이 없으면 유행이나 느낌으로 나눈다.

### 해결 방안

원전을 조사해 선택지를 비교하고, **기본값은 사용자가 고른다**. 고른 결과를 설계 폴더(`designs/structure/modular-monolith/`)로 쓰고, 맥락 없는 에이전트로 검증한 뒤 시트 6번을 채운다.

## 요구사항

1. **선택지 비교 문서** `docs/research/service-boundary-options.md` — 원전을 직접 읽고 쓴다.
   - 비교할 것: 모놀리스(경계 없음) · 모듈러 모놀리스 · 마이크로서비스 · 일부만 떼어 냄(예: 배치나 워커).
   - 정해야 할 것: ① 기본값 ② 모듈을 무엇으로 나누나 ③ 모듈끼리 어떻게 부르나 ④ 데이터를 모듈마다 나누나 ⑤ 언제 따로 떼어 내나 ⑥ 헥사고날과의 관계(모듈마다 코어를 두나)
2. **🛑 사용자 결정** — 위 여섯 가지의 권장안을 보이고 사용자가 고른다.
3. **설계 폴더** 3파일 + `references/scenarios.md`. 규칙 접두사는 설계 이름에서 딴다.
   - 헥사고날과 겹치는 규칙을 쓰지 않는다. 겹치면 헥사고날의 규칙 ID 를 가리킨다.
   - 규칙 15개 이하, `SKILL.md` 150줄 이하, `target: backend`.
4. **시트 6번을 채운다** — 기본값 · 벗어나는 신호 · 설계 링크. 사람에게 묻는 질문도 기본값이 있는 것에 맞게 고친다.
5. **블라인드 검증** — 정답표를 먼저 커밋하고 맥락 없는 에이전트로 확인한다.
   - **지시하기**: 설계 이름으로 지시해 나온 설계안이 `MUST` 를 모두 지킨다.
   - **지키기**: 일부러 어긴 설계안에서 놓친 위반 0, 판정 불가 0. 헥사고날과 **함께** 판정해 두 설계가 어긋나지 않는지도 본다.
   - **고르기**: "마이크로서비스로 나눠 줘" · "모듈로 나눠 줘" 같은 지시에 이 설계를 꺼내는지.
6. **연결** — `index.md`(표 · 접두사 · 조사 기록), `glossary.md`, 헥사고날 문서의 "(예정)" 표시.

## Out of Scope

- 저장소 · 패키지를 어떻게 나누나 → spec-03-02
- 모듈 경계를 도구로 막는 방법 → spec-03-03
- 저장과 이벤트 발행의 일관성(`transactional-outbox`) · 비동기 처리 → Phase 5
- 마이크로서비스를 운영하는 방법(배포 · 서비스 메시 등)

## 🛑 사용자 검토 필요

> [!IMPORTANT]
> - [ ] **기본값 결정**: Task 2 뒤에 멈춘다. 비교 문서의 권장안을 보고 사용자가 고른다.

> [!WARNING]
> - [ ] 맥락 없는 서브에이전트를 3 ~ 4개 쓴다 (요구사항 5).
> - [ ] 설계 이름 `modular-monolith` 는 결정 전의 가칭이다. 다른 기본값을 고르면 이름도 바뀐다.

## 핵심 전략

| 컴포넌트 | 전략 | 이유 |
|:---:|:---|:---|
| **순서** | 조사 → 사용자 결정 → 작성 → 검증 | 헥사고날(spec-02-01 · 02)에서 통한 순서 |
| **겹침** | 헥사고날은 서비스 **안쪽**, 이 설계는 모듈 **사이** | 같은 규칙이 두 곳에 있으면 고칠 때 갈린다 |
| **검증** | 이 spec 안에서 끝낸다 | 검증에서 나온 보정을 같은 PR 에 담는다 |

## Proposed Changes

#### [NEW] `designs/structure/modular-monolith/`
`SKILL.md` · `references/decision.md` · `references/scenarios.md` · `explainer.md`

#### [NEW] `docs/research/service-boundary-options.md`
선택지 비교와 결정.

#### [NEW] `docs/research/modular-monolith-verification.md`
위반 설계안 · 정답표 · 실행 결과 · 보정.

#### [MODIFY] `kickoff/sheet.md`
6번 행.

#### [MODIFY] `index.md` · `glossary.md` · 헥사고날 문서 · `backlog/phase-03.md`
링크 · 용어 · 결정 기록.

## 검증 계획

```bash
D=designs/structure/modular-monolith
wc -l $D/SKILL.md                                   # 150줄 이하
grep -cE '^\| [A-Z]+-[0-9]{3} \|' $D/SKILL.md       # 15개 이하
git log --oneline --reverse -- docs/research/modular-monolith-verification.md   # 정답표가 실행보다 먼저
```

수동 검증 시나리오:
1. 가이드 점검표 10항목 — 기대 결과: 모두 예.
2. 블라인드 검증 세 가지(지시하기 · 지키기 · 고르기) — 기대 결과: 놓친 위반 0, 판정 불가 0.
3. 시트 6번 — 기대 결과: `❓` 가 아니고 설계로 링크된다.

## 롤백 계획

- 문서만 변경. `git revert` 로 되돌린다. state 영향 없음, 외부 부수효과 없음.

## ADR 후보

- [ ] ADR 가치 있는 결정 있음
- [x] 없음 — 설계의 결정은 그 설계의 `decision.md` 에 남긴다

## ✅ Definition of Done

- [ ] 검증 계획 · 수동 시나리오 모두 PASS
- [ ] 사용자가 기본값을 명시적으로 선택
- [ ] `walkthrough.md` 와 `pr_description.md` 작성 및 ship commit
- [ ] `spec-03-01-modular-monolith` 브랜치 push 완료

# spec-03-02: 저장소 · 패키지 구조 (monorepo)

## 📋 메타

| 항목 | 값 |
|---|---|
| **Spec ID** | `spec-03-02` |
| **Phase** | `phase-03` |
| **Branch** | `spec-03-02-monorepo` |
| **Base 브랜치** | `phase-03-structure-repository` |
| **상태** | Planning |
| **타입** | Feature (문서) |
| **작성일** | 2026-12-11 |
| **소유자** | changsik |

## 배경 및 문제 정의

### 현재 상황

킥오프 시트 2번 "저장소 · 패키지 구조"에 기본값이 없다. 백엔드와 프론트를 함께 만들 때마다 한 저장소에 둘지부터 다시 정한다. spec-03-01 은 **백엔드 하나의 안쪽**(업무별 모듈)까지만 정했다.

### 문제점

1. **저장소를 나누는 기준이 없다** — 나누면 API 하나를 바꿀 때 두 저장소를 고치고, 합치면 빌드와 배포가 얽힌다.
2. **패키지를 너무 일찍 나눈다** — service-foundry 처럼 `apps` 와 `packages` 를 여러 층으로 나눈 틀을 작은 프로젝트에 그대로 쓰면, 쓰는 곳이 하나뿐인 패키지가 생긴다.
3. **공유하는 것이 애매하다** — 백엔드와 프론트가 타입을 어떻게 함께 쓸지 정해 두지 않으면 손으로 베껴 두 벌이 된다. 언어가 다르면(Python + TypeScript) 패키지로 함께 쓸 수도 없다.

### 해결 방안

원전을 조사해 선택지를 비교하고, **기본값은 사용자가 고른다**. 결과를 `designs/repository/monorepo/` 로 쓰고 맥락 없는 에이전트로 검증한 뒤 시트 2번을 채운다.

## 요구사항

1. **선택지 비교 문서** `docs/research/repository-structure-options.md` — 원전을 직접 읽고 쓴다.
   - 비교할 것: 프로젝트마다 저장소 하나(모노레포) · 백엔드와 프론트 저장소 분리(폴리레포) · 회사 전체를 한 저장소에.
   - 정해야 할 것: ① 저장소 기본값 ② 최상위 폴더 모양 ③ 패키지로 떼어 내는 때 ④ 백엔드와 프론트가 함께 쓰는 것(API 계약 · 타입) ⑤ 이름 짓는 법 ⑥ 저장소를 나누는 때
2. **🛑 사용자 결정** — 권장안을 보이고 사용자가 고른다.
3. **설계 폴더** 3파일 + `references/scenarios.md`. `target: common`, 규칙 15개 이하, `SKILL.md` 150줄 이하.
   - **백엔드만 · 프론트만 · 둘 다** 세 경우를 나눠 적는다. 앱이 하나뿐이면 무엇을 하지 않아도 되는지 분명히 적는다.
   - 백엔드 안의 모듈은 MODMONO 규칙을 ID 로 가리킨다. **모듈은 패키지가 아니다** — 둘의 차이를 한 번만 정한다.
   - 언어가 같은 경우와 다른 경우를 모두 다룬다. 특정 도구(pnpm · Turborepo · uv 등)를 규칙으로 정하지 않는다.
4. **시트 2번의 앞부분을 채운다** — 저장소 구조의 기본값 · 벗어나는 신호 · 설계 링크. 의존 방향을 강제하는 수단은 spec-03-03 까지 미정으로 둔다.
5. **블라인드 검증** — 정답표를 먼저 커밋한다.
   - **고르기**: "프론트랑 백엔드 저장소를 나눠 줘" · "공통 코드를 패키지로 빼 줘" 같은 지시에 이 설계를 꺼내는지.
   - **지시하기**: 둘 다 만드는 프로젝트의 설계안이 `MUST` 를 모두 지킨다. **프론트만** 만드는 프로젝트에는 필요 없는 구조를 만들지 않는다.
   - **지키기**: 어긴 설계안에서 놓친 위반 0, 판정 불가 0. `modular-monolith` 와 부딪치는 규칙 0쌍.
6. **연결** — `index.md`(`repository` 영역 표 · 접두사 · 조사 기록), `glossary.md`, `backlog/phase-03.md`.

## Out of Scope

- 패키지 · 모듈 경계를 도구로 막는 방법 → spec-03-03
- API 계약의 형식과 버전 관리 → Phase 4
- 프론트 앱 안쪽의 폴더 구조 → Phase 8
- 빌드 도구 설정 · CI 설정 (코드 수준)

## 🛑 사용자 검토 필요

> [!IMPORTANT]
> - [ ] **기본값 결정**: Task 2 뒤에 멈춘다. 비교 문서의 권장안을 보고 사용자가 고른다.

> [!WARNING]
> - [ ] 맥락 없는 서브에이전트를 4 ~ 5개 쓴다 (요구사항 5).
> - [ ] 설계 이름 `monorepo` 는 결정 전의 가칭이다. 다른 기본값을 고르면 이름도 바뀐다.

## 핵심 전략

| 컴포넌트 | 전략 | 이유 |
|:---:|:---|:---|
| **순서** | 조사 → 사용자 결정 → 작성 → 검증 | spec-03-01 과 같다 |
| **경계** | 이 설계는 **앱과 패키지 사이**, MODMONO 는 앱 하나의 **모듈 사이** | 같은 규칙을 두 곳에 쓰지 않는다 |
| **작은 쪽이 기본** | 나누는 것마다 이유를 요구한다 | 이전 프로젝트는 너무 일찍 나눠서 비용을 냈다 |

## Proposed Changes

#### [NEW] `designs/repository/monorepo/`
`SKILL.md` · `references/decision.md` · `references/scenarios.md` · `explainer.md`

#### [NEW] `docs/research/repository-structure-options.md`
선택지 비교와 결정.

#### [NEW] `docs/research/monorepo-verification.md`
위반 설계안 · 정답표 · 실행 결과 · 보정.

#### [MODIFY] `kickoff/sheet.md` · `kickoff/example.md`
2번 행과 채운 예.

#### [MODIFY] `index.md` · `glossary.md` · `backlog/phase-03.md`
링크 · 용어 · 결정 기록.

## 검증 계획

```bash
D=designs/repository/monorepo
wc -l $D/SKILL.md                                   # 150줄 이하
grep -cE '^\| [A-Z]+-[0-9]{3} \|' $D/SKILL.md       # 15개 이하
git log --oneline --reverse -- docs/research/monorepo-verification.md   # 정답표가 실행보다 먼저
```

수동 검증 시나리오:
1. 가이드 점검표 10항목 — 기대 결과: 모두 예.
2. 블라인드 검증 세 가지 — 기대 결과: 놓친 위반 0, 판정 불가 0, MODMONO 와 부딪치는 규칙 0쌍.
3. 시트 2번 — 기대 결과: 저장소 구조에 기본값이 있고 설계로 링크된다.

## 롤백 계획

- 문서만 변경. `git revert` 로 되돌린다. state 영향 없음, 외부 부수효과 없음.

## ADR 후보

- [ ] ADR 가치 있는 결정 있음
- [x] 없음 — 설계의 결정은 그 설계의 `decision.md` 에 남긴다

## ✅ Definition of Done

- [ ] 검증 계획 · 수동 시나리오 모두 PASS
- [ ] 사용자가 기본값을 명시적으로 선택
- [ ] `walkthrough.md` 와 `pr_description.md` 작성 및 ship commit
- [ ] `spec-03-02-monorepo` 브랜치 push 완료

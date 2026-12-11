# spec-03-03: 의존 방향을 도구로 막기 (architecture-fitness-functions)

## 📋 메타

| 항목 | 값 |
|---|---|
| **Spec ID** | `spec-03-03` |
| **Phase** | `phase-03` |
| **Branch** | `spec-03-03-architecture-fitness-functions` |
| **Base 브랜치** | `phase-03-structure-repository` |
| **상태** | Planning |
| **타입** | Feature (문서) |
| **작성일** | 2026-12-11 |
| **소유자** | changsik |

## 배경 및 문제 정의

### 현재 상황

설계 셋(`hexagonal-architecture` · `modular-monolith` · `monorepo`)이 의존 규칙을 정했다. 막는 방법은 `자동화:` 칸에 도구 이름만 있고 "설정은 `repository` 영역"이라고 미뤄 두었다. 킥오프 시트 2번의 "강제 수단"도 `❓` 다.

### 문제점

1. **문서로만 있는 규칙은 무너진다** — 이전 프로젝트(rag-ingestion)는 의존 규칙을 문서에 두었다가 여러 번 다시 정리했다.
2. **선언만으로 통과한다** — spec-03-02 검증에서 드러났다. 설계안에 "참조하지 않는다"고 적기만 하면 "예"가 된다. 코드가 정말 그런지는 아무도 확인하지 않는다.
3. **막는 때와 범위를 매번 다시 정한다** — 처음부터 막을지, 이미 어긴 코드가 많으면 어떻게 할지, 예외는 누가 허락하는지 정해 둔 것이 없다.

### 해결 방안

원전과 도구 문서를 조사해 선택지를 비교하고, **기본값은 사용자가 고른다**. 결과를 `designs/repository/architecture-fitness-functions/` 로 쓰고 맥락 없는 에이전트로 검증한 뒤 시트 2번의 나머지를 채운다.

## 요구사항

1. **선택지 비교 문서** `docs/research/dependency-enforcement-options.md` — 원전과 도구 문서를 직접 읽고 쓴다.
   - 정해야 할 것: ① 언제부터 막나(처음부터 / 경고로 시작 / 나중에) ② 어디서 막나(CI / 커밋할 때 / 에이전트가 고칠 때) ③ 이미 어긴 코드가 있으면 ④ 예외를 허락하는 법 ⑤ 언어별 도구 ⑥ 검사가 정말 막는지 확인하는 법
   - 세 설계의 규칙마다 **도구로 막을 수 있는 것과 없는 것**을 가른 표를 만든다.
2. **🛑 사용자 결정** — 권장안을 보이고 사용자가 고른다.
3. **설계 폴더** 3파일 + `references/scenarios.md`. `target: common`, 규칙 15개 이하, `SKILL.md` 150줄 이하.
   - **다른 설계의 규칙을 다시 적지 않는다.** 규칙 ID 로 가리키고, 여기서는 막는 방법만 정한다.
   - 도구 이름과 참고 링크까지만 쓴다. 설정 코드는 쓰지 않는다.
   - **막을 경계가 없는 프로젝트**(앱 하나에 구조 설계도 없는 경우)는 "적용하지 않는다"에 분명히 적는다.
4. **세 설계의 `자동화:` 칸**이 이 설계를 가리키게 한다.
5. **시트 2번을 마저 채운다** — `❓` 가 9개로 줄어 phase 목표를 채운다.
6. **블라인드 검증** — 정답표를 먼저 커밋한다.
   - **고르기**: "의존 방향을 CI 에서 막아 줘" 같은 지시에 이 설계를 꺼내는지.
   - **지시하기**: 네 설계를 모두 쓰는 프로젝트의 강제 계획이 `MUST` 를 모두 지킨다.
   - **지키기**: 어긴 설계안에서 놓친 위반 0, 판정 불가 0.
7. **연결** — `index.md`, `glossary.md`, `backlog/phase-03.md`.

## Out of Scope

- 도구 설정 코드 · CI 설정 파일
- 성능 · 보안 같은 다른 종류의 적합도 함수 → 해당 영역의 설계
- 프론트 앱 안쪽의 경계 → Phase 8 (규칙이 생기면 이 설계로 막는다)
- 테스트 전략 전반 → Phase 7

## 🛑 사용자 검토 필요

> [!IMPORTANT]
> - [ ] **기본값 결정**: Task 2 뒤에 멈춘다. 비교 문서의 권장안을 보고 사용자가 고른다.

> [!WARNING]
> - [ ] 맥락 없는 서브에이전트를 4개 쓴다 (요구사항 6).
> - [ ] 설계 이름 `architecture-fitness-functions` 는 가칭이다. 길고 낯설어 `architecture-tests` 같은 이름도 함께 비교한다.

## 핵심 전략

| 컴포넌트 | 전략 | 이유 |
|:---:|:---|:---|
| **순서** | 조사 → 사용자 결정 → 작성 → 검증 | 앞의 두 spec 과 같다 |
| **경계** | 앞의 세 설계는 **무엇을 지킬지**, 이 설계는 **어떻게 막을지** | 규칙을 두 곳에 적으면 어긋난다 |
| **한계를 적는다** | 도구로 못 막는 규칙을 숨기지 않는다 | 도구를 붙였으니 다 지켜진다고 믿게 하면 안 된다 |

## Proposed Changes

#### [NEW] `designs/repository/architecture-fitness-functions/`
`SKILL.md` · `references/decision.md` · `references/scenarios.md` · `explainer.md`

#### [NEW] `docs/research/dependency-enforcement-options.md`
선택지 비교와 결정.

#### [NEW] `docs/research/architecture-fitness-functions-verification.md`
위반 설계안 · 정답표 · 실행 결과 · 보정.

#### [MODIFY] `designs/{structure,repository}/*/SKILL.md`
`자동화:` 칸의 링크. 규칙의 뜻은 바꾸지 않는다.

#### [MODIFY] `kickoff/sheet.md` · `kickoff/example.md`
2번 행과 채운 예.

#### [MODIFY] `index.md` · `glossary.md` · `backlog/phase-03.md`
링크 · 용어 · 결정 기록.

## 검증 계획

```bash
D=designs/repository/architecture-fitness-functions
wc -l $D/SKILL.md                                   # 150줄 이하
grep -cE '^\| [A-Z]+-[0-9]{3} \|' $D/SKILL.md       # 15개 이하
grep -cE '^\| [0-9]+ \|.*❓' kickoff/sheet.md        # 9
git log --oneline --reverse -- docs/research/architecture-fitness-functions-verification.md   # 정답표가 실행보다 먼저
```

수동 검증 시나리오:
1. 가이드 점검표 10항목 — 기대 결과: 모두 예.
2. 블라인드 검증 세 가지 — 기대 결과: 놓친 위반 0, 판정 불가 0, 앞의 세 설계와 부딪치는 규칙 0쌍.
3. 시트 2번 — 기대 결과: `❓` 가 없고 두 설계로 링크된다.

## 롤백 계획

- 문서만 변경. `git revert` 로 되돌린다. state 영향 없음, 외부 부수효과 없음.

## ADR 후보

- [ ] ADR 가치 있는 결정 있음
- [x] 없음 — 설계의 결정은 그 설계의 `decision.md` 에 남긴다

## ✅ Definition of Done

- [ ] 검증 계획 · 수동 시나리오 모두 PASS
- [ ] 사용자가 기본값을 명시적으로 선택
- [ ] `walkthrough.md` 와 `pr_description.md` 작성 및 ship commit
- [ ] `spec-03-03-architecture-fitness-functions` 브랜치 push 완료

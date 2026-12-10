# Walkthrough: spec-01-03

> 결정 과정, 사용자 협의, 검증 결과를 미래의 자신과 리뷰어에게 남깁니다.

## 📌 결정 기록

| 이슈 | 선택지 | 결정 | 이유 |
|---|---|---|---|
| spec 범위 | 줄여서 spec / 원래 범위 / phase-FF | 줄여서 spec — 설치 방식은 Phase 10 | 골격 · 규칙 표는 spec-01-01/02 에서 확정. 설치 방식은 설계가 쌓여야 근거가 생김 (사용자 승인) |
| (가) `SKILL.md` 분량 | G1 규격 상한 / G2 150줄 / G3 150줄 + 규칙 15개 | **G3** | 여러 스킬이 함께 활성화됨 + 설계 하나가 결정 여러 개를 삼키지 않게 (사용자 선택) |
| (나) `AGENTS.md` 관계 | N1 선언 목록 / N2 규칙 인라인 / N3 스킬 단독 | **N1** | 정본 한 곳(드리프트 방지), 확실한 활성화, 규칙 ID 단위 벗어남 기록 (사용자 선택) |
| `SKILL.md` 템플릿 보강 | 그대로 / 보강 | "우리 선택" 한 줄 + "적용하지 않는 상황" 추가 | 담을 것 표의 1 · 2행을 템플릿에 반영해야 규칙과 템플릿이 일치 |
| Claude Code 대응 | 별도 파일 / 포인터 | `CLAUDE.md` 에 `@AGENTS.md` 한 줄 | 원문 확인 결과 AGENTS.md 지원 목록에 Claude Code 없음. 정본은 `AGENTS.md` 하나 |

<!-- ADR 승격 후보: agent-facing-format (type: convention) — phase-01 세 결정을 phase 마무리 시 일괄 판단 -->

## 💬 사용자 협의

- **주제**: spec-01-03 범위 (재검증 결과)
  - **합의**: 설치 · 복사 · 링크 방식은 Phase 10 으로 넘기고 `SKILL.md` 내용 규칙 · `AGENTS.md` 관계만
- **주제**: (가) · (나) 선택 (Task 2 결정 게이트)
  - **합의**: G3 · N1 (권장안)

## 🧪 검증 결과

### 자동화 테스트
- **명령**: 문서 대조 grep (코드 없는 저장소)
- **결과**: ✅ Passed
```text
grep -n "spec-01-03 에서 정의" CONVENTIONS.md      → 0건
grep -n "| 보류 |" CONVENTIONS.md                  → 0건
grep -n "agent-facing-format-options" index.md     → 1건
비교 문서 선택지별 레퍼런스 링크                       → N1~N3 3/3, G1~G3 표 근거 행 3/3
```

### 수동 검증
1. **Action**: CONVENTIONS `AGENTS.md` 예시를 N1 결정과 대조
   - **Result**: 채택 목록 + 벗어난 것(규칙 ID · ADR)만 있고 규칙 문장 복사 0건 — 일치
2. **Action**: `SKILL.md` 내용 규칙을 spec-01-01 골격 · spec-01-02 규칙 표와 대조
   - **Result**: 모순 0건. 템플릿에 "우리 선택" 줄 · "적용하지 않는 상황" 을 더해 담을 것 표와 일치시킴
3. **Action**: `CONVENTIONS.md` 전체에서 spec-01-01~03 자리 표시 검색
   - **Result**: 0건 — 규약의 빈 절이 모두 채워짐 (phase 성공 기준 1)

## 🔍 발견 사항

- Agent Skills 규격 원문 확인: 본문 500줄 · 5000 토큰 권고, `description` 1024자, `references/` 한 단계 깊이. 기존 규약의 150줄은 근거 없이 적혀 있었는데 이번에 "여러 스킬 동시 활성화"라는 근거가 붙었다.
- N1 의 선언 표가 그대로 **킥오프 시트의 산출물**이 된다 — Phase 2 킥오프 시트는 "이 표를 채우는 순서"로 설계하면 된다.
- 예시에 쓴 `api-problem-details` · `transactional-outbox` 는 가상의 이름이다. 실제 설계 이름은 각 설계를 쓸 때 원전 이름 규칙으로 정한다.

## 🚧 이월 항목

- 스킬 폴더를 프로젝트에 넣는 방식(설치 · 복사 · 링크) → Phase 10 (`backlog/queue.md` 반영됨)
- 킥오프 시트 = N1 선언 표를 채우는 순서 → Phase 2
- phase-01 마무리: CHANGELOG 일괄 기록(phase-FF) · 세 결정 ADR 이관 판단 · `/hk-phase-ship`

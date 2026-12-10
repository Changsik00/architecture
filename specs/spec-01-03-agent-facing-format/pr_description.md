# docs(spec-01-03): 에이전트용 형식 — SKILL.md 내용 규칙 · AGENTS.md 관계

## 📋 Summary

### 배경 및 목적

README 목표 2 "알고 지시한다 — 일괄 적용"을 위해, 에이전트가 읽는 두 파일의 규칙이 필요했다. 설계 스킬의 `SKILL.md` 에 무엇을 얼마나 담는지, 그리고 프로젝트가 "이 설계를 쓴다"를 어디에 어떻게 선언하는지. 후자가 없으면 Phase 2 에서 "`hexagonal-architecture` 대로 해줘" 장면을 재현할 수 없다. 이 PR 로 `CONVENTIONS.md` 의 마지막 자리 표시가 채워진다.

### 주요 변경 사항
- [x] (가) `SKILL.md` 내용 규칙 — 담을 것(우리 선택 · 언제/언제 아님 · 규칙 표 · 하지 말 것) · 뺄 것(→ decision · explainer · 참고 구현), **150줄 + 규칙 15개 이하**, `description` = 무엇 + 언제 + 키워드
- [x] (나) 프로젝트 `AGENTS.md` **선언 목록형** — 채택 설계 + 벗어난 것(규칙 ID · ADR)만, 규칙 복사 금지. Claude Code 는 `CLAUDE.md` 에 `@AGENTS.md`
- [x] `SKILL.md` 템플릿 보강 (우리 선택 한 줄 · 적용하지 않는 상황), 프로젝트 `AGENTS.md` 예시
- [x] spec 범위 조정 — 설치 · 복사 · 링크 방식은 Phase 10 으로 이관

### Phase 컨텍스트
- **Phase**: `phase-01` (규약 재정의)
- **본 SPEC 의 역할**: phase 의 마지막 spec. 이 PR 로 규약의 세 결정(설계 단위 · 검증 · 에이전트 형식)이 모두 나오고 빈 절이 0이 된다.

## 🎯 Key Review Points

1. **선언 목록형 예시** (`CONVENTIONS.md` `프로젝트 AGENTS.md — 선언 목록형`): 새 프로젝트에 실제로 이렇게 남기고 싶은지. 이 표가 Phase 2 킥오프 시트의 산출물이 된다.
2. **규칙 15개 상한** : 넘으면 설계를 나눈다는 기준이 너무 빡빡하지 않은지.
3. **`description` 기준** : 한글 키워드 포함 — 한국어 지시에도 스킬이 걸리게.

## 🧪 Verification

### 자동 테스트
```bash
grep -n "spec-01-03 에서 정의" CONVENTIONS.md    # 0건
grep -n "| 보류 |" CONVENTIONS.md                # 0건
grep -n "agent-facing-format-options" index.md   # 1건
```

**결과 요약**:
- ✅ 자리 표시 0건 — 규약 빈 절 없음 (phase 성공 기준 1)
- ✅ 대조표 보류 행 0건
- ✅ index 등재
- ✅ 선택지별 레퍼런스 근거 6/6

### 수동 검증 시나리오
1. **예시 ↔ 결정**: `AGENTS.md` 예시가 N1(목록 + 벗어남, 규칙 복사 없음)과 일치
2. **spec-01-01/02 정합**: 골격 · 규칙 표와 모순 0건

## 📦 Files Changed

### 🆕 New Files
- `docs/research/agent-facing-format-options.md`: 에이전트용 형식 비교 · 결정
- `specs/spec-01-03-agent-facing-format/{spec,task,walkthrough,pr_description}.md`: spec 산출물

### 🛠 Modified Files
- `CONVENTIONS.md`: `🤖 에이전트용 형식` 절 작성, `SKILL.md` 템플릿 보강, 대조표 갱신
- `index.md` (+1): 조사 기록 등재
- `backlog/phase-01.md`: 범위 조정 · 결정 기록 · spec 표(sdd)
- `backlog/queue.md`: Phase 10 에 설치 방식 이관 표시 · sdd 갱신

**Total**: 10 files changed

## ✅ Definition of Done

- [x] 문서 대조 검증 통과
- [x] `walkthrough.md` ship commit 완료
- [x] `pr_description.md` ship commit 완료
- [x] 사용자 (가) · (나) 선택 반영

## 🔗 관련 자료

- Phase: `backlog/phase-01.md`
- Walkthrough: `specs/spec-01-03-agent-facing-format/walkthrough.md`
- 결정 근거: `docs/research/agent-facing-format-options.md`

🤖 Generated with [Claude Code](https://claude.com/claude-code)

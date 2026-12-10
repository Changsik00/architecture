# docs(spec-01-02): md 검증 방식 정의

## 📋 Summary

### 배경 및 목적

README 목표 1 "md로 설계하고, md로 검증한다"의 **형식**이 비어 있었다. spec-01-01 에서 규칙과 확인 방법을 `SKILL.md` 규칙 표 한 행에 두기로 했지만, 그 칸을 어떻게 쓰는지 · 행 하나로 안 담기는 검증은 어떻게 하는지 · 에이전트가 낸 설계안을 어떤 절차로 대조하는지가 정해지지 않았다. 이 PR 은 검증 방식을 선택지 비교로 정하고 `CONVENTIONS.md` `✅ 검증` 절을 채운다.

### 주요 변경 사항
- [x] 검증 대상을 ① 가이드 자체 ② 프로젝트 설계안으로 구분
- [x] 방식 5개(규칙 체크 · 변경 시나리오 · Gherkin · 점검 질문 · 자동화) 비교 → **규칙 체크 + 변경 시나리오 + 자동화 표기** 결정
- [x] `확인 방법` 칸 접두사 형식(`문서:` · `구조:` · `자동화:`), 선택 파일 `references/scenarios.md` 템플릿(ATAM 경량 4요소)
- [x] 설계안 대조 절차 + **가상 설계안 예시** (MUST NOT 위반을 찾아 규칙 ID 로 수정 지시)
- [x] 가이드 자체 점검표 8항목

### Phase 컨텍스트
- **Phase**: `phase-01` (규약 재정의)
- **본 SPEC 의 역할**: 규약의 검증 절을 채워 phase 성공 기준 2(예/아니오로 판정되는 예시 1개 이상)를 충족한다.

## 🎯 Key Review Points

1. **검증 대상 구분** (`docs/research/md-verification-options.md` §1): 가이드 자체와 프로젝트 설계안을 나눈 것이 의도와 맞는지.
2. **예시** (`CONVENTIONS.md` `예시 — 가상 설계안 대조`): 실제로 이렇게 대조하고 되돌려 보내고 싶은지. 형식 시범(Phase 2) 전에 감을 맞춰 두는 지점.
3. **`MUST` 는 `문서:`/`구조:` 최소 하나** 규칙: 자동화만으로는 코드 없이 판정이 안 되기 때문 — 너무 엄격한지.

## 🧪 Verification

### 자동 테스트
```bash
grep -n "spec-01-02 에서 정의" CONVENTIONS.md      # 0건
grep -cE "\| *(예|아니오) *\|" CONVENTIONS.md     # 6건
grep -n "md-verification-options" index.md        # 1건
```

**결과 요약**:
- ✅ 검증 절 자리 표시 제거
- ✅ 예시 판정 행 존재
- ✅ index 등재
- ✅ 선택지별 레퍼런스 링크 5/5

### 수동 검증 시나리오
1. **예시 판정**: 가상 설계안 4개 항목 모두 예/아니오 판정, 판정 불가 0건 (phase 통합 시나리오 3)
2. **spec-01-01 정합**: 3파일 · 규칙 표 4열과 모순 0건 — `scenarios.md` 는 선택 파일

## 📦 Files Changed

### 🆕 New Files
- `docs/research/md-verification-options.md`: 검증 방식 비교 · 결정
- `specs/spec-01-02-md-verification/{spec,task,walkthrough,pr_description}.md`: spec 산출물

### 🛠 Modified Files
- `CONVENTIONS.md` (+약 120): `✅ 검증` 절 작성, 디렉토리 트리 · 설계 단위 절 · 대조표 보정
- `index.md` (+1): 조사 기록 등재
- `backlog/phase-01.md` (+2): spec 표(sdd) · 결정 기록
- `backlog/queue.md`: sdd 자동 갱신

**Total**: 9 files changed

## ✅ Definition of Done

- [x] 문서 대조 검증 통과
- [x] `walkthrough.md` ship commit 완료
- [x] `pr_description.md` ship commit 완료
- [x] 사용자 검증 방식 선택 반영

## 🔗 관련 자료

- Phase: `backlog/phase-01.md`
- Walkthrough: `specs/spec-01-02-md-verification/walkthrough.md`
- 결정 근거: `docs/research/md-verification-options.md`

🤖 Generated with [Claude Code](https://claude.com/claude-code)

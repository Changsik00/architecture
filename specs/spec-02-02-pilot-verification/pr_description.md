# docs(spec-02-02): 시범 검증 · 규약 보정 — 첫 블라인드 검증

## 📋 Summary

### 배경 및 목적

spec-02-01 에서 만든 `hexagonal-architecture` 는 작성자 스스로 점검한 것이었다. 이 PR 은 README 의 두 목표 — **알고 지시하기**와 **md 로 검증하기** — 를 맥락 없는 에이전트로 처음 돌려 보고, 드러난 빈틈을 설계와 규약에 반영한다.

### 주요 변경 사항
- [x] 블라인드 검증 기록 `docs/research/pilot-verification.md` — 스킬 선택 · 지시하기 · 위반 판정 3개 시나리오, 정답표를 실행 전에 커밋
- [x] 확인 방법 보정 5건 — HEX-001 · 006 · 007 · 009 · SCN-HEX-02 (규칙 뜻은 그대로, ID 유지)
- [x] `SKILL.md` 안내 2문장 — 포트는 애플리케이션 층, 트랜잭션 수단은 포트 뒤
- [x] `CONVENTIONS.md` 대조 절차 — **판정은 규칙 본문 기준**, **설계안에 없으면 없는 것**, 블라인드 검증 · 정답표 작성법

### Phase 컨텍스트
- **Phase**: `phase-02` (형식 시범 + 킥오프 골격)
- **본 SPEC 의 역할**: 첫 설계로 규약을 검증 · 보정한다. 다음은 spec-02-03(킥오프 결정 시트 · 용어집).

## 🎯 Key Review Points

1. **검증 결과**: 선택 4/4, 지시하기 합격(14/14), 심은 위반 미탐 0. 첫 판정에서 오탐 1(HEX-007) → 보정 후 해소.
2. **판정 원칙 2개** (`CONVENTIONS.md` ✅ 설계안 대조 절차): "규칙 본문 기준" · "설계안에 없으면 없는 것" — 앞으로 모든 설계 검증의 기준이 된다.
3. **한계**: 표본은 시나리오마다 1회이고, 마지막 재판정은 원칙을 지시문에 넣어 확인한 것이다.

## 🧪 Verification

### 자동 테스트
```bash
git log --oneline --reverse -- docs/research/pilot-verification.md   # 정답표 커밋이 판정 기록보다 앞
grep -cE '^\| HEX-[0-9]{3} \|' designs/structure/hexagonal-architecture/SKILL.md   # 11
```

**결과 요약**:
- ✅ 스킬 선택 4/4
- ✅ 설계안 A `MUST` 6/6
- ✅ 설계안 B 미탐 0, 보정 후 오탐 0
- ✅ 보정 항목 재판정 15/15, 판정 불가 0
- ✅ 가이드 점검표 9/9

### 수동 검증 시나리오
1. **블라인드 순서**: 정답표 커밋 → 실행 기록 커밋 순서
2. **보정 후 일관성**: 우리 선택 문장 = 결정 문장, 규칙 문장 복사 0

## 📦 Files Changed

### 🆕 New Files
- `docs/research/pilot-verification.md`: 블라인드 검증 기록 (입력 · 정답표 · 출력 · 대조 · 결정)
- `specs/spec-02-02-pilot-verification/{spec,task,walkthrough,pr_description}.md`

### 🛠 Modified Files
- `designs/structure/hexagonal-architecture/SKILL.md`: 확인 방법 4건 · 안내 2문장
- `designs/structure/hexagonal-architecture/references/scenarios.md`: SCN-HEX-02 판정 질문
- `designs/structure/hexagonal-architecture/explainer.md`: 연결된 설계(예정) 1줄
- `CONVENTIONS.md`: 대조 절차 · 블라인드 검증
- `index.md` · `backlog/phase-02.md` · `backlog/queue.md`

## ✅ Definition of Done

- [x] 정답표 대조 통과 (보정 후)
- [x] `walkthrough.md` ship commit 완료
- [x] `pr_description.md` ship commit 완료
- [x] 사용자 보정 선택 반영

## 🔗 관련 자료

- Phase: `backlog/phase-02.md`
- 검증 기록: `docs/research/pilot-verification.md`
- Walkthrough: `specs/spec-02-02-pilot-verification/walkthrough.md`

🤖 Generated with [Claude Code](https://claude.com/claude-code)

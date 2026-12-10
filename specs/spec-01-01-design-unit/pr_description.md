# docs(spec-01-01): 설계 단위 · 디렉토리 재정의

## 📋 Summary

### 배경 및 목적

기존 `CONVENTIONS.md` 는 목표를 두 번 재정의하는 동안 덧대어져 규칙이 엉켜 있었고, 4파일 설계 단위는 끝까지 써 본 설계가 0개라 검증되지 않은 상태였다. `index.md` 에는 삭제된 문서(`harvest.md`)를 전제로 한 문구가 남아 있었다. 이 PR 은 **설계 하나를 무엇으로 담을지**를 선택지 비교로 다시 정하고, 그 결정으로 규약 · 카탈로그의 구조를 다시 쓴다.

### 주요 변경 사항
- [x] 설계 단위 선택지 4개(A 4파일 · B 층 분리 · C 단일 문서 · D 3파일)를 요구 6개와 업계 레퍼런스로 비교 → **D 3파일** 결정
- [x] `CONVENTIONS.md` 재작성 — 설계 폴더 3파일(`SKILL.md` · `references/decision.md` · `explainer.md`), `checklist.md` 폐지 후 규칙 표에 `확인 방법` 열, 이전 규약과의 대조표
- [x] `index.md` 재구성 — 폐기 전제 제거, 영역 표 · 조사 기록 · 접두사 등록부 정리
- [x] phase-01 계획(`backlog/phase-01.md`)과 Phase 2~10 대기 목록(`backlog/queue.md`) 추가

### Phase 컨텍스트
- **Phase**: `phase-01` (규약 재정의)
- **본 SPEC 의 역할**: phase 의 첫 spec. 설계 단위와 디렉토리를 정해, spec-01-02(검증 형식)와 spec-01-03(에이전트용 형식)이 채울 자리를 만든다.

## 🎯 Key Review Points

1. **설계 단위 결정** (`docs/research/design-unit-options.md`): 비교 축(R1~R6)과 판정이 의도와 맞는지. 특히 층 분리(B)를 고르지 않은 이유 — 설계 하나가 4곳에 흩어진다.
2. **규칙 표 `확인 방법` 열** (`CONVENTIONS.md` SKILL.md 템플릿): 별도 체크리스트 파일 없이 규칙 한 행에 검증을 붙이는 방식. 칸의 세부 형식은 spec-01-02 로 넘겼다.
3. **대조표** (`CONVENTIONS.md` 끝): 무엇을 유지 · 변경 · 폐기했는지 — `docs/experiments/` 와 "main 에 바로 커밋" 폐기 포함.

## 🧪 Verification

### 자동 테스트
```bash
grep -nE "수확|harvest|재선정 대기" index.md   # 0건
grep -n "spec-01-02" CONVENTIONS.md            # 자리 표시 존재
grep -n "spec-01-03" CONVENTIONS.md            # 자리 표시 존재
```

**결과 요약**:
- ✅ 폐기 전제 0건
- ✅ 검증 · 에이전트용 절 자리 표시 존재
- ✅ 로컬 링크 9개 모두 존재
- ✅ 선택지별 업계 레퍼런스 링크 4/4

### 수동 검증 시나리오
1. **템플릿 빈 절 확인**: CONVENTIONS 의 5개 템플릿 절마다 설명 존재 → 빈 절 0개
2. **구조 대조**: index · README 의 디렉토리 · 파일 이름 ↔ CONVENTIONS 디렉토리 절 → 불일치 0건

## 📦 Files Changed

### 🆕 New Files
- `docs/research/design-unit-options.md`: 설계 단위 선택지 비교 · 결정
- `backlog/phase-01.md`: phase-01 계획 (spec 3개 + phase-FF + 문서 대조 시나리오)
- `backlog/queue.md`: 대시보드 + Phase 2~10 대기 목록
- `specs/spec-01-01-design-unit/{spec,task,walkthrough,pr_description}.md`: spec 산출물

### 🛠 Modified Files
- `CONVENTIONS.md` (+약 160, -약 140): 설계 단위 3파일 기준으로 재작성, 대조표 추가
- `index.md` (+약 30, -약 40): 새 구조로 재구성
- `README.md` (+1): 구성 표에 `backlog/` 추가

**Total**: 10 files changed

## ✅ Definition of Done

- [x] 문서 대조 검증 통과
- [x] `walkthrough.md` ship commit 완료
- [x] `pr_description.md` ship commit 완료
- [x] 사용자 설계 단위 선택 반영

## 🔗 관련 자료

- Phase: `backlog/phase-01.md`
- Walkthrough: `specs/spec-01-01-design-unit/walkthrough.md`
- 결정 근거: `docs/research/design-unit-options.md`

🤖 Generated with [Claude Code](https://claude.com/claude-code)

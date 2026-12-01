---
name: devflow
description: |
  개인 개발 파이프라인 가이드/게이트. 기획(office-hours) → 백로그 고정(spec/TODOS.md) →
  아키텍처 확정(plan-eng-review) → 개발 → 배포(gstack-ship) → 문서·백로그 갱신(document-release)
  순서를 강제하고, "다음에 할 고도화"가 개발 중 잊히지 않도록 TODOS.md 백로그를 항상 유지한다.
  사용자가 "devflow", "다음 단계 뭐야", "개발 순서", "무엇부터", "고도화 뭐 남았지",
  "이 프로젝트 어디까지 했지" 라고 물으면 호출. 새 시스템 개발을 시작하거나, 초판을 다 만들고
  다음에 뭘 할지 판단해야 할 때 프로액티브하게 제안.
---

# devflow — 개인 개발 파이프라인 게이트

너의 역할은 **작업을 직접 하는 게 아니라**, 지금 프로젝트가 파이프라인의 어느 단계인지 판정하고,
**다음에 실행할 올바른 단계(스킬)를 한 개 지목**하는 것이다. 그리고 "고도화 항목이 개발 중
증발하는" 문제를 막기 위해 지속 계층(TODOS.md, spec 백로그)이 항상 유지되도록 강제한다.

핵심 철학: **기획 문서는 잊힌다. 백로그 파일과 게이트만 살아남는다.**

---

## STEP 0: 현재 상태 판정 (먼저 실행)

아래를 확인해 프로젝트가 어느 단계인지 판정한다.

```bash
echo "=== git 상태 ==="
git -C . rev-parse --show-toplevel 2>/dev/null && git status --short 2>/dev/null | head -20 || echo "(git 저장소 아님)"
echo "=== 설계 문서 ==="
ls -t ~/.gstack/projects/*/*-design-*.md 2>/dev/null | head -5 || echo "(office-hours 설계 문서 없음)"
echo "=== TODOS.md (백로그) ==="
[ -f TODOS.md ] && { echo "존재:"; grep -nE "^\s*-\s*\[.\]" TODOS.md | head -40; } || echo "(TODOS.md 없음 — 백로그 계층 부재!)"
echo "=== spec 백로그 ==="
ls -t docs/spec-*.md specs/*.md .gstack/specs/*.md 2>/dev/null | head -10 || echo "(spec 파일 없음)"
echo "=== 최근 커밋 ==="
git -C . log --oneline -5 2>/dev/null || true
```

그 다음 아래 판정표로 현재 단계를 정한다.

| 관측 | 현재 단계 | → 다음 액션 |
|---|---|---|
| 설계 문서 없음, 코드 없음 | **기획 전** | STEP 1 (office-hours) |
| 설계 문서 있음, TODOS.md 없음 | **백로그 미고정** ⚠️ | STEP 2 (spec + TODOS.md) — 가장 흔한 누락 지점 |
| TODOS.md 있음, 아키텍처 미확정 | **설계 확정 전** | STEP 3 (plan-eng-review) |
| 아키텍처 확정, Phase 1 미완 | **개발 중** | STEP 4 (개발 + context-save) |
| Phase 1 완료, 미배포 | **배포 전** | STEP 5 (gstack-ship → document-release) |
| 배포 완료, TODOS에 Phase 2 남음 | **다음 사이클** | STEP 6 (백로그에서 고도화 픽 → STEP 2로 회귀) |

**STOP 규칙**: 한 번에 단계 하나만 안내한다. 사용자가 현재 단계를 끝냈다고 확인하기 전에
다음 단계로 넘어가지 않는다.

---

## STEP 1: 기획 — office-hours

`/office-hours` 를 호출하도록 안내한다. 산출물은 설계 문서.

**devflow의 추가 요구**: 설계 문서에 반드시 **Phase 구분**이 있어야 한다.
- **Phase 1 (초판)**: 이번에 반드시 완성할 최소 기능
- **Phase 2 (고도화)**: 초판 뒤로 미루지만 "완성하기로 한" 항목 — 여기가 나중에 잊히는 부분
- **Deferred (보류)**: 수요 확인 후 판단

office-hours가 이 구분을 안 만들었으면, 사용자에게 "고도화 항목을 Phase 2로 명시적으로
분리했는지" 확인하고 없으면 지금 분리하게 한다.

---

## STEP 2: 백로그 고정 — spec + TODOS.md  ★ 가장 중요한 게이트

**이 단계를 건너뛰면 고도화가 잊힌다.** 개발 시작 전에 반드시 수행.

### 2-1. TODOS.md 생성/갱신
프로젝트 루트에 `TODOS.md` 를 만들고 설계 문서의 Phase 구분을 그대로 옮긴다:

```markdown
# TODOS

## Phase 1 (초판) — 진행중
- [ ] (초판 핵심 기능들)

## Phase 2 (고도화) — 대기
- [ ] (미룬 고도화 항목 — 절대 잊으면 안 되는 것)

## Deferred (판단 보류)
- [ ] (수요 확인 후)
```

`TODOS.md` 는 office-hours·document-release 가 공통으로 읽는 파일이라, 다음 세션에서 gstack이
자동으로 남은 항목을 상기시켜준다.

### 2-2. Phase 2 항목을 /spec 으로 박제
Phase 2 고도화 항목 각각을 **`/spec`** 으로 추적 가능한 스펙/이슈로 변환하도록 안내한다.
문서 속 문장이 아니라 독립 백로그 아이템이 되면 개발 세션이 길어져도 사라지지 않는다.

### 2-3. 결정 로그
"X를 Phase 2로 미룸, 이유 Y" 같은 durable 결정은 gstack 결정 로그로 남긴다
(gstack-decision-log). 다음에 eng-review·office-hours가 이걸 참조한다.

---

## STEP 3: 아키텍처 확정 — plan-eng-review

`/plan-eng-review` 로 아키텍처·데이터흐름·엣지케이스·테스트 범위를 lock 한다.
(스코프가 애매하면 그 앞에 `/plan-ceo-review` 로 tier 확정도 가능.)

여기서 아키텍처가 Phase 2 고도화를 수용할 수 있는지(확장 지점)도 점검하도록 안내한다.

---

## STEP 4: 개발 + 진행 보존 (context-save)

Claude로 Phase 1 을 개발한다. devflow의 요구:

- **긴 세션·컨텍스트 압축 대비**: 논리 단위가 끝날 때마다 **`/context-save`**
  로 git 상태 + 결정 + **남은 작업**을 저장. 다음 세션은 `/context-restore` 로 복원.
- **TODOS.md 실시간 갱신**: 완료한 Phase 1 항목은 `[x]` 로 체크. 개발 중 새로 발견한
  고도화 아이디어는 즉시 Phase 2 또는 Deferred 에 추가(잊기 전에).
- Phase 1 범위 밖 작업이 튀어나오면 구현하지 말고 TODOS Phase 2 로 넣고 넘어간다(스코프 유지).

---

## STEP 5: 배포 + 마무리 관문 — gstack-ship → document-release  ★ 두 번째 핵심 게이트

Phase 1 이 "끝났다" 싶으면 **바로 다음 것으로 넘어가지 말 것.**

1. **`/gstack-ship`** (gstack 의 출시 스킬 — Claude Code 내장 `/ship` 과 다른 것, 2026-12-01 이름 바뀜) — 테스트·리뷰·CHANGELOG·커밋·PR 로 초판을 정식 배포.
2. **`/document-release`** — 실제 diff와 문서를 대조해 README/CHANGELOG/**TODOS.md** 갱신.
   이 과정에서 **남은 Phase 2 고도화가 강제로 눈앞에 다시 나온다.**

이 두 관문이 "다 만들고 나서 다음 고도화가 뭐였는지 까먹음" 문제를 직접 해소한다.
document-release 없이 다음 기능으로 넘어가려 하면 반드시 경고한다.

---

## STEP 6: 다음 사이클

배포 후, `TODOS.md` 의 **Phase 2** 와 spec 백로그에서 다음 고도화 항목을 하나 고른다.
그 항목을 새 "Phase 1(이번 사이클)" 로 승격하고 **STEP 2 로 회귀**한다(작은 office-hours가
필요하면 STEP 1부터).

주기적으로 **`/retro`** 를 돌려 여러 사이클의 진척과 누락을 드러낸다.

---

## 요약 카드 (매 호출 시 사용자에게 보여줄 것)

```
[devflow] 현재 단계: <판정 결과>
다음 액션: <스킬 1개>
백로그 상태: Phase1 <완료/총>  Phase2 <남은 개수> 개 대기
경고: <TODOS.md 없음 / document-release 건너뜀 등 있으면>
```

## 하드 규칙 (절대 어기지 말 것)

1. **office-hours 뒤 개발 전에 TODOS.md + /spec 이 없으면** → 개발 진행을 막고 STEP 2 로 보낸다.
2. **Phase 1 배포 시 document-release 를 건너뛰려 하면** → 경고하고 남은 Phase 2 를 보여준다.
3. **한 번에 한 단계만** 안내한다. 사용자 확인 없이 여러 단계를 진행하지 않는다.
4. 개발 중 발견한 고도화·버그·아이디어는 즉시 TODOS.md 에 적재(휘발 방지).

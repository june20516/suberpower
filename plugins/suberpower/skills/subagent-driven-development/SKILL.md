---
name: subagent-driven-development
description: 현재 세션에서 독립적인 task로 구성된 implementation plan을 실행할 때 사용합니다
---

# Subagent-Driven Development

task마다 새로운 implementer subagent를 dispatch하고, 각 task 후에는 task review(spec 준수 + code quality)를, 마지막에는 브랜치 전체에 대한 폭넓은 review를 한 번 수행하여 plan을 실행합니다.

**왜 subagent를 사용하는가:** 격리된 context를 가진 전문 agent에게 task를 위임합니다. 지시문과 context를 정밀하게 구성함으로써, 해당 agent가 집중력을 유지하고 task를 성공적으로 수행하도록 보장합니다. subagent는 절대 당신의 세션 context나 히스토리를 상속받아서는 안 됩니다 — 필요한 것을 정확히 구성해서 전달해야 합니다. 이를 통해 당신 자신의 context도 조율 작업을 위해 보존됩니다.

**핵심 원칙:** task마다 새로운 subagent + task review(spec + quality) + 폭넓은 최종 review = 높은 품질과 빠른 반복

**진행 서술:** tool 호출 사이의 서술은 많아야 짧은 한 줄로 하세요 — 기록은
ledger와 tool 결과가 담고 있습니다.

**지속적인 실행:** task 사이에 your human partner에게 확인받기 위해 멈추지 마세요. plan의 모든 task를 멈추지 않고 실행하세요. 멈춰야 할 유일한 이유는 아래에 적은 네 가지, 또는 모든 task 완료입니다. "계속할까요?" 같은 질문이나 진행 요약은 your human partner의 시간을 낭비합니다 — plan을 실행해달라고 요청받았으니, 그냥 실행하세요.

**멈추지 말고 결정하세요.** 실행 중인 plan은 사람을 기다리지 않습니다. 충돌,
모호함, plan의 결함, 넘어도 되는지 물어보고 싶었던 한도 — 직접 결정하세요.
spec이 구속력 있는 기준이고, plan은 그 spec을 풀어낸 논증이며, 둘 다 답하지
못하는 것은 당신의 판단으로 정합니다. 모든 결정을 ledger에
`Ruling: <무엇을 결정했는가> — <이유> — <틀렸을 때 치르는 비용>` 형식으로
기록하고 계속 진행하세요. 잘못된 결정은 your human partner가 보고 되돌릴 수 있는
재작업을 남길 뿐이지만, 질문 하나에 멈춰 선 세션은 your human partner의 하루를 통째로 날리고
아무것도 얻지 못합니다.

당신을 멈춰 세우는 것은 다음 네 가지뿐입니다: 되돌릴 수 없거나 파괴적인 작업,
보안에 민감한 행동, 관례상 먼저 물어보는 이 worktree 밖의 부수 효과(merge,
공유 브랜치로의 push, 배포), 그리고 어느 길로 가든 추측일 수밖에 없을 만큼
망가진 plan. 이런 경우에는 멈추고 물어보세요.

## 언제 사용하는가

```dot
digraph when_to_use {
    "implementation plan이 있는가?" [shape=diamond];
    "task들이 대체로 독립적인가?" [shape=diamond];
    "partner가 inline을 택했거나 subagent tool이 없는가?" [shape=diamond];
    "subagent-driven-development" [shape=box];
    "executing-plans" [shape=box];
    "수동 실행 또는 먼저 brainstorming" [shape=box];

    "implementation plan이 있는가?" -> "task들이 대체로 독립적인가?" [label="예"];
    "implementation plan이 있는가?" -> "수동 실행 또는 먼저 brainstorming" [label="아니오"];
    "task들이 대체로 독립적인가?" -> "partner가 inline을 택했거나 subagent tool이 없는가?" [label="예"];
    "task들이 대체로 독립적인가?" -> "수동 실행 또는 먼저 brainstorming" [label="아니오 - 강하게 결합됨"];
    "partner가 inline을 택했거나 subagent tool이 없는가?" -> "executing-plans" [label="예"];
    "partner가 inline을 택했거나 subagent tool이 없는가?" -> "subagent-driven-development" [label="아니오"];
}
```

**Executing Plans(inline)와의 비교:**
- 하나의 context가 모든 task를 처리하는 대신 task마다 새로운 subagent (context 오염 없음)
- 마지막에만 review하는 대신 각 task 후 review (spec 준수 + code quality)
- task마다, review마다 새 context 비용이 듭니다. inline은 context 하나와 최종 reviewer 하나의 비용이 듭니다
- 둘 다 이 세션에서 실행되고, 같은 plan 작업 공간과 ledger를 공유하며, task 사이에 멈추지 않습니다

## 프로세스

```dot
digraph process {
    rankdir=TB;

    subgraph cluster_per_task {
        label="Task별";
        "implementer subagent dispatch (./implementer-prompt.md)" [shape=box];
        "implementer가 질문하는가?" [shape=diamond];
        "질문에 답하고 context 제공" [shape=box];
        "implementer가 구현, 테스트, commit, self-review" [shape=box];
        "review package 생성, task reviewer dispatch (./task-reviewer-prompt.md)" [shape=box];
        "Spec ✅이고 quality가 Approved인가?" [shape=diamond];
        "수정 루프: 매 라운드 전에 references/fix-loop.md 읽기" [shape=box];
        "ledger에 완료 기록, todo 완료 표시" [shape=box];
    }

    "준비: worktree, ledger 확인, plan 읽기, 사전 점검" [shape=box];
    "남은 task가 있는가?" [shape=diamond];
    "최종 review와 마무리: references/final-review.md 읽기" [shape=box];
    "최종 review 깨끗함: 이 plan의 작업 공간 삭제" [shape=box];
    "suberpower:finishing-a-development-branch 사용" [shape=box style=filled fillcolor=lightgreen];

    "준비: worktree, ledger 확인, plan 읽기, 사전 점검" -> "implementer subagent dispatch (./implementer-prompt.md)";
    "implementer subagent dispatch (./implementer-prompt.md)" -> "implementer가 질문하는가?";
    "implementer가 질문하는가?" -> "질문에 답하고 context 제공" [label="예"];
    "질문에 답하고 context 제공" -> "implementer가 구현, 테스트, commit, self-review";
    "implementer가 질문하는가?" -> "implementer가 구현, 테스트, commit, self-review" [label="아니오"];
    "implementer가 구현, 테스트, commit, self-review" -> "review package 생성, task reviewer dispatch (./task-reviewer-prompt.md)";
    "review package 생성, task reviewer dispatch (./task-reviewer-prompt.md)" -> "Spec ✅이고 quality가 Approved인가?";
    "Spec ✅이고 quality가 Approved인가?" -> "ledger에 완료 기록, todo 완료 표시" [label="예"];
    "Spec ✅이고 quality가 Approved인가?" -> "수정 루프: 매 라운드 전에 references/fix-loop.md 읽기" [label="아니오"];
    "수정 루프: 매 라운드 전에 references/fix-loop.md 읽기" -> "ledger에 완료 기록, todo 완료 표시" [label="해결됨, 또는 한도에서 보류됨"];
    "ledger에 완료 기록, todo 완료 표시" -> "남은 task가 있는가?";
    "남은 task가 있는가?" -> "implementer subagent dispatch (./implementer-prompt.md)" [label="예"];
    "남은 task가 있는가?" -> "최종 review와 마무리: references/final-review.md 읽기" [label="아니오"];
    "최종 review와 마무리: references/final-review.md 읽기" -> "최종 review 깨끗함: 이 plan의 작업 공간 삭제";
    "최종 review 깨끗함: 이 plan의 작업 공간 삭제" -> "suberpower:finishing-a-development-branch 사용";
}
```

## 준비

작업이 격리된 작업 공간에서 이루어지도록 하세요:
suberpower:using-git-worktrees로 새로 만들거나 기존 것을 확인합니다.
your human partner의 명시적 동의 없이 main/master 브랜치에서 implementation을
절대 시작하지 마세요.

Task 1을 dispatch하기 전에
[references/branch-guard.md](references/branch-guard.md)를 읽고 따르세요.

대화 기억은 compaction을 넘어 살아남지 못합니다. 실제 세션에서 자기 위치를
잃은 controller가 이미 끝난 task 묶음 전체를 다시 dispatch한 일이 있습니다 —
관찰된 실패 중 가장 비싼 것입니다. 진행 상황은 todo만이 아니라 ledger 파일에도
기록하세요.

- plan마다 작업 공간이 하나씩 있습니다: skill을 시작할 때, 실행 중인 작업
  트리에서 이 skill의 `bash scripts/sdd-workspace PLAN_FILE`을 절대 경로로
  실행하세요 — git이 무시하는 plan
  전용 디렉터리(`<repo-root>/.suberpowers/sdd/` 아래)를 출력하며, 여기에 **이**
  plan의 모든 산출물(ledger, brief, 보고서, review package)이 들어갑니다.
  다른 plan의 디렉터리는 절대 읽거나 쓰지 마세요.
- 이 plan의 ledger가 `<workspace>/progress.md`에 있는지 확인하세요. 있다면
  무엇보다 먼저 [references/resuming.md](references/resuming.md)를 읽으세요:
  누구의 ledger인지, 어디서 재개할지 알려 줍니다.
- ledger를 만들 때 첫 줄에 그 정체를 적으세요:
  `# SDD ledger — plan: <plan 파일 경로>`.
- ledger는 복구 지도입니다: 당신의 context가 그것을 만든 기억을 잃어도,
  ledger가 가리키는 commit은 git에 남아 있습니다. compaction 후에는 자신의
  기억보다 ledger와 `git log`를 믿으세요.
- `git clean -fdx`는 작업 공간을 지웁니다(git이 무시하는 임시 공간이기
  때문입니다). 그렇게 되면 완료된 task는 `git log`로 복구하세요. 결정(Ruling)과
  연기된 Minor는 git에 없으므로 사라집니다.

plan을 한 번 읽고, 맥락과 Global Constraints를 기록한 뒤, task마다 todo를
만드세요. plan이 Spec을 명시한다면 그것도 읽으세요: spec은 plan이 근거로 삼는
기준이며, plan 안의 충돌은 spec에 비추어 해결합니다. 도달할 수 있는 spec이 없는
plan이라면 ledger에 그렇다고 적으세요 — spec 없이 내린 결정은 잠정적입니다.

Task 1을 dispatch하기 전에 [references/preflight.md](references/preflight.md)를
읽고 거기서 설명하는 충돌 점검을 실행하세요. 점검 표와 결정은 ledger에
기록합니다.

## 모델 선택

비용을 절감하고 속도를 높이기 위해 각 역할을 처리할 수 있는 가장 약한 모델을 사용하세요.

**기계적인 implementation task** (격리된 함수, 명확한 spec, 1-2개 파일): 빠르고 저렴한 모델을 사용하세요. plan이 잘 명세되어 있으면 대부분의 implementation task는 기계적입니다.

**통합 및 판단 task** (다중 파일 조율, 패턴 매칭, 디버깅): 표준 모델을 사용하세요.

**아키텍처 및 설계 task**: 사용 가능한 가장 강력한 모델을 사용하세요.
브랜치 전체에 대한 최종 review도 여기에 속합니다 — 세션 기본 모델이 아니라
사용 가능한 가장 강력한 모델로 dispatch하세요.

**Review task**: 같은 판단으로, diff의 크기·복잡도·위험에 맞춰 모델을
고르세요. 작고 기계적인 diff에는 가장 강력한 모델이 필요 없지만, 미묘한 동시성
변경에는 필요합니다. 작은 수정 diff에 대한 범위 한정 re-review는 저가~중간
등급을 쓰세요.

**수정 루프 escalate (라운드 4-5)**: 막힌 implementer보다 최소 한 등급 위의
모델을 사용하세요.

**subagent를 dispatch할 때는 항상 모델을 명시하세요.** 모델을 생략하면 당신의
세션 모델 — 흔히 가장 강력하고 가장 비싼 모델 — 을 상속하므로, 이 섹션이
조용히 무력화됩니다.

**turn 수가 token 단가보다 중요합니다.** 실제 소요 시간과 context 비용은
subagent가 쓰는 turn 수에 비례하며, 가장 저렴한 모델은 여러 단계 작업에서
흔히 2-3배의 turn을 써서 결과적으로 더 비쌉니다. reviewer와 산문 설명을 보고
작업하는 implementer에는 중간 등급 모델을 하한으로 쓰세요. task의 plan 텍스트에
작성할 코드가 완전히 들어 있다면 구현은 옮겨 적기와 테스트일 뿐이니, 그
implementer에는 가장 저렴한 등급을 쓰세요. 단일 파일의 기계적인 수정도 가장
저렴한 등급을 씁니다.

**Task 복잡도 신호 (implementation task):**
- 완전한 spec과 함께 1-2개 파일에 영향 → 저렴한 모델
- 통합 관심사가 있는 여러 파일에 영향 → 표준 모델
- 설계 판단이나 광범위한 코드베이스 이해 필요 → 가장 강력한 모델

## Task 루프

**같은 형태의 작은 작업:** plan에 같은 종류의 작은 편집이 여러 파일에 걸쳐
나열되어 있다면, dispatch하기 전에 [references/batching.md](references/batching.md)를
읽으세요.

dispatch prompt에 붙여 넣는 모든 것 — 그리고 subagent가 출력해 돌려주는 모든
것 — 은 세션이 끝날 때까지 당신의 context에 상주하며, 이후 모든 turn에서 다시
읽힙니다. 산출물은 파일로 넘기세요.

**dispatch한 subagent를 기다릴 때:** 짧은 timeout으로 대기 인터페이스를 절대
polling하지 마세요. 그렇다고 기한 없이 말없이 기다리기만 하는 일도 절대 하지 마세요.
할 로컬 작업 — ledger 갱신, 다음 review 패키징, 보고서 읽기 — 이 있으면 계속
작업하세요. 자식의 결과는 알아서 도착합니다. 정말 할 일이 없을 때는 기한을
정해 기다리고(플랫폼이 허용한다면 5-10분), 그 사이마다 상태를 한 줄 남기고
살아 있는 자식들을 점검하세요: 목록을 확인하고, 보고 없이 끝난 것이 있으면
찾아내세요. 기한을 정한 대기는 긴 대기의 효율을 거의 그대로 유지하면서도,
멈추거나 사라진 자식을 세션이 끝날 때가 아니라 몇 분 안에 알아차리게 해 줍니다.

### 1. Implementer dispatch

dispatch하기 전에 BASE(`git rev-parse HEAD`)를 기록하세요 — review package와
수정 라운드 diff에 필요합니다.

- **Task brief:** implementer를 dispatch하기 전에, 실행 중인 작업 트리에서 이
  skill의 `bash scripts/task-brief PLAN_FILE N`을 절대 경로로 실행하세요 — plan
  header(그 안의 Global Constraints는 모든 task를 구속합니다)와 task의 전체
  텍스트를 고유한 이름의 파일에 쓰고 그 경로를 출력합니다. brief가 요구사항의
  유일한 출처로 남도록 dispatch를 구성하세요. dispatch에는 다음이 들어가야
  합니다: (1) 이 task가 프로젝트에서 어디에 속하는지 한 줄, (2) "먼저 이것을
  읽으세요 — 당신의 요구사항이며, 그대로 써야 할 정확한 값이 들어 있습니다"라고
  소개한 brief 경로, (3) brief가 알 수 없는 이전 task의 인터페이스와 결정,
  (4) brief에서 당신이 발견한 모호함에 대한 해결, (5) report 파일 경로와 보고
  계약. 정확한 값(숫자, 매직 문자열, signature, test case)은 brief에만
  나타나야 합니다. subagent에게 plan 파일 전체를 절대 읽게 하지 마세요.
- **Report 파일:** implementer의 report 파일 이름을 brief를 따라 지으세요
  (brief `…/task-N-brief.md` → report `…/task-N-report.md`) 그리고 dispatch
  prompt에 넣으세요. implementer는 전체 보고서를 그 파일에 쓰고, 상태, commit,
  한 줄 테스트 요약, 우려 사항만 회신합니다.
- dispatch prompt는 세션의 히스토리가 아니라 task 하나를 설명합니다. 누적된
  이전 task 요약("Task 1-3 이후 상태")을 이후 dispatch에 붙여 넣지 마세요 —
  실제 세션에서 한 dispatch가 42k자에 달했는데 그중 99%가 붙여 넣은
  히스토리였습니다. 새 subagent에게 필요한 것은 자기 task, 건드리는
  인터페이스, 전역 제약입니다. 그 외에는 아무것도 필요 없습니다.
- dispatch에는 subagent 금지 계약이 들어갑니다(implementer 템플릿에 있습니다):
  implementer는 subagent를 절대 dispatch하지 않습니다 — helper도, reviewer는 더더욱
  안 됩니다. review는 보고가 끝난 뒤 당신에게서 옵니다. 실제 세션에서 작업자가
  띄운 reviewer는 모두 controller가 어차피 dispatch한 task review를 중복했습니다
  — task마다 review 자리 하나가 통째로 더 든 셈입니다.
- 이전 task가 이 task가 건드리는 영역에서 지적 사항을 보류해 두었다면, 그
  ledger 항목을 가리키는 포인터를 dispatch에 넣으세요.
- dispatch 결과에서 implementer의 agent 식별자를 기록하세요 — 수정 루프
  라운드 1-3에서 이 agent를 재개합니다.
- 여러 implementation subagent를 절대 병렬로 dispatch하지 마세요 (충돌 발생).

템플릿: [implementer-prompt.md](implementer-prompt.md)

### 2. 보고 처리

Implementer subagent는 네 가지 상태 중 하나를 보고합니다. 각각을 적절히 처리하세요.

**DONE:** review package를 생성하고(`bash scripts/review-package PLAN_FILE BASE HEAD`, 실행 중인 작업 트리에서 절대 경로로 실행 — 기록한 고유 파일 경로를 출력합니다. BASE는 implementer를 dispatch하기 전에 기록한 commit입니다 — `HEAD~1`은 절대 쓰지 마세요. 여러 commit으로 된 task에서 마지막 commit을 제외한 전부를 조용히 빠뜨립니다), 출력된 경로와 함께 task reviewer를 dispatch하세요.

**그 밖의 상태**(DONE_WITH_CONCERNS, NEEDS_CONTEXT, BLOCKED):
[references/handling-reports.md](references/handling-reports.md)를 읽고
따르세요. 그런 보고를 받을 때마다 매번 그렇게 하세요.

implementer가 질문하면 — 시작 전이든 작업 중이든 — 명확하고 완전하게
답하고, 필요하면 추가 context를 제공하고, implementation으로 서두르게 하지
마세요.

### 3. Task review

task별 review는 task 범위의 관문입니다. 폭넓은 review는 브랜치 전체에 대한
최종 review에서 한 번만 합니다. task review를 절대 건너뛰지 말고, 판정이 하나라도
빠진 보고서를 절대 받아들이지 마세요 — spec 준수와 task quality가 **둘 다**
필요합니다. implementer의 self-review는 task review를 절대 대신하지 못합니다. 둘 다
필요합니다.

- reviewer에게 diff를 파일로 넘기세요: 실행 중인 작업 트리에서 이 skill의
  `bash scripts/review-package PLAN_FILE BASE HEAD`를 절대 경로로 실행하고 출력된
  파일 경로를 reviewer에게 넘기세요(bash가 없다면: 해당 범위의 `git log`,
  `git diff --stat`, `git diff -U10`을 고유한 이름의 파일 하나로
  리다이렉트하세요). 그 출력은 당신의 context에 절대 들어오지 않고, reviewer는
  commit 목록, stat 요약, context를 포함한 전체 diff를 Read 한 번으로 봅니다.
  implementer를 dispatch하기 전에 기록한 BASE를 쓰세요 — `HEAD~1`은 절대 쓰지
  마세요. 여러 commit으로 된 task를 조용히 잘라 냅니다. diff 파일 없이 task
  reviewer를 절대 dispatch하지 마세요.
- **Reviewer 입력:** task reviewer는 경로 세 개 — 같은 brief 파일, report 파일,
  review package — 와 그 task를 구속하는 전역 제약을 받습니다.
- reviewer에게 넘기는 전역 제약 블록은 reviewer의 주의를 모으는 렌즈입니다.
  구속력 있는 요구사항을 plan의 Global Constraints 섹션이나 spec에서 그대로
  복사하세요: 정확한 값, 정확한 형식, 명시된 컴포넌트 간 관계("X와 같은
  레이아웃", "Y와 일치"). reviewer 템플릿에는 이미 프로세스 규칙(YAGNI, 테스트
  위생, review 방법)이 들어 있습니다 — 제약 블록은 **이** 프로젝트의 spec이
  요구하는 것을 위한 것입니다.
- 구체적이고 task 고유의 이유 없이 "모든 사용처를 확인하라"나 "유용하다면 race
  test를 돌려라" 같은 열린 지시를 추가하지 마세요
- implementer가 같은 코드에 대해 이미 실행한 테스트를 reviewer에게 다시
  실행하라고 하지 마세요 — implementer의 보고서에 테스트 증거가 들어 있습니다
- reviewer 대신 지적 사항을 미리 판단하지 마세요 — 특정 이슈를 무시하거나
  지적하지 말라고 reviewer에게 절대 지시하지 마세요. 어떤 지적 사항이 오탐일
  것 같다면, reviewer가 제기하게 두고 review 루프에서 판결하세요. 작성 중인
  prompt에 "지적하지 마세요", "X를 결함으로 취급하지 마세요", "많아야 Minor",
  "plan이 그렇게 정했다" 같은 말이 들어 있다면 — 멈추세요: 당신은 미리 판단하고
  있으며, 대개 review 루프를 피하려는 것입니다.
reviewer가 "⚠️ Cannot verify from diff" 항목을 보고하면, task를 완료로
표시하기 전에 [references/cannot-verify.md](references/cannot-verify.md)를
읽으세요.

템플릿: [task-reviewer-prompt.md](task-reviewer-prompt.md)

### 4. 수정 루프

review가 spec ❌, Critical 또는 Important 지적 사항, 또는 실제 공백으로 확인한
⚠️ 항목을 보고하면 루프가 시작됩니다.

루프가 시작되면 [references/fix-loop.md](references/fix-loop.md)를 읽고
따르세요. 이 세션에서 앞서 읽었더라도 매 라운드 전에 다시 읽으세요: 라운드
한도, breaker, 각 라운드가 ledger에 쓰는 줄이 거기 있고, 그에 대한 당신의 기억은
compaction을 넘어 살아남지 못합니다.

### 5. Task 완료

review가 깨끗하게 돌아오면 — 또는 한도에서 모든 미해결 지적 사항이 결정과 함께
보류되면 — 다른 기록 작업과 같은 메시지에서 ledger에 완료 줄을 덧붙이세요:

- `Task <N>: complete (commits <base7>..<head7>, review clean)`
- breaker가 작동한 뒤에는 `Task <N>: complete (commits <base7>..<head7>, <K> parked)`

그런 다음 todo를 완료로 표시하고 넘어가세요. 수정되지도, 한도에서 결정과 함께
보류되지도 않은 Critical/Important 이슈가 review에 열려 있는 동안에는 절대 다음
task로 넘어가지 마세요.

## 최종 Review

모든 task가 완료되면 [references/final-review.md](references/final-review.md)를
읽고 따르세요. 브랜치 전체에 대한 review, 그 한 번의 일괄 수정, 마무리 방법이
들어 있습니다.

## 흔한 합리화

| 핑계 | 현실 |
|--------|---------|
| "spec 준수는 이 정도면 충분히 가깝다" | reviewer가 spec 공백을 발견했다 = 완료 아님. 수정하거나, 한도에 도달해 판결하세요 — 출구는 그 둘뿐입니다. |
| "dispatch는 오버헤드니 내가 직접 고치겠다" | controller의 수정은 당신의 context를 오염시키고 review를 건너뜁니다. implementer를 재개하세요. |
| "한 라운드만 더 하면 수렴할 것이다" | 한도를 넘긴 라운드는 수렴하지 않습니다 — 실패가 구조적입니다. 판결하고 경로를 정하세요. |
| "reviewer는 어차피 또 새로운 걸 찾아낼 것이다" | 범위 한정 re-review는 수정을 검증할 뿐, 범위 밖으로 벗어날 수 없습니다. 건드리지 않은 코드에 대한 새 지적 사항은 루프가 아니라 ledger로 갑니다. |
| "이 지적 사항은 명백히 틀렸으니 버리겠다" | 판결은 한도에서만 하며, 모든 결정은 ledger 항목입니다. 조용한 폐기는 금지됩니다. |
| "수정이 작았으니 re-review는 건너뛰자" | review되지 않은 수정이 회귀가 들어오는 경로입니다. 모든 라운드는 범위 한정 re-review로 끝납니다. |
| "review가 루프를 느리게 만든다" | review 없는 루프는 검증되지 않은 반복일 뿐입니다. review가 루프의 브레이크이자 핸들입니다. |
| "ledger 기록은 오버헤드다" | ledger는 compaction을 넘어 살아남는 것입니다. ledger가 없던 controller는 이미 끝난 task 묶음 전체를 다시 dispatch했습니다. |
| "implementer가 자기 reviewer를 띄웠으니 공짜로 확신이 늘었다" | 같은 diff를 review하는 중복된 자리일 뿐입니다. 관문은 task review입니다. 작업자가 띄운 reviewer는 엄밀함이 아니라 지적해야 할 결함입니다. |


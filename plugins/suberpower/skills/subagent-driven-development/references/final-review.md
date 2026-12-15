# 최종 Review와 마무리

suberpower:subagent-driven-development의 일부입니다. plan의 모든 task가
완료되었습니다.

review package를 만들기 전에, plan 자체의 마무리 섹션을 끝내세요. 마지막 task의
brief는 그 task 뒤에 오는 첫 plan 수준 heading에서 끝납니다(`task-brief`가 멈출
때 stderr에 그 heading을 알려 줍니다). 그러니 그 heading부터 plan 끝까지는 어떤
task brief에도 들어가지 않았습니다. plan에서 그 섹션들을 읽고, 거기에 적힌 모든
점검을 실행해 각 `Expected:` 줄과 비교한 뒤(점검이 실패하면 수정 subagent를
dispatch하세요) 최종 review를 시작하세요. plan 작성자가 plan을 쓰거나 넘기는
일에 대해 남긴 메모(self-review, execution handoff)는 실행할 단계가 아닙니다.

브랜치 전체에 대한 최종 review도 package를 받습니다: 실행 중인 작업 트리에서
`bash scripts/review-package PLAN_FILE MERGE_BASE HEAD`를 절대 경로로
실행하고(MERGE_BASE = 브랜치가 시작된 commit, 예: `git merge-base main HEAD`)
출력된 경로를 최종 review dispatch에 넣으세요. 그러면 최종 reviewer는 git
명령으로 브랜치 diff를 다시 만들어 내는 대신 파일 하나를 읽습니다. 사용 가능한
가장 강력한 모델로(SKILL.md의 모델 선택 섹션 참조)
suberpower:requesting-code-review의
[code-reviewer.md](../../requesting-code-review/code-reviewer.md)를 사용해
dispatch하세요. ledger의 연기된 Minor 줄과 보류된 줄을 알려 주어, merge 전에
고쳐야 할 것을 가려내게 하세요.

브랜치 전체에 대한 최종 review가 지적 사항을 반환하면, 전체 지적 사항 목록과
함께 **단 하나의** 수정 subagent를 dispatch하세요 — 지적 사항마다 수정자를 하나씩
두지 마세요. 지적 사항별 수정자는 각자 context를 다시 쌓고 suite를 다시
실행합니다. 실제 세션에서 최종 review 일괄 수정의 비용이 모든 task를 합친 것보다
컸습니다. 그런 다음 그 일괄 수정에 대해 정확히 한 번의 범위 한정 re-review를
실행하세요(수정 범위에 대해 실행 중인 작업 트리에서 절대 경로로 실행한
`bash scripts/review-package PLAN_FILE FIX_BASE HEAD`,
[re-review-prompt.md](../re-review-prompt.md)). 남은 지적 사항은 수정 루프의
breaker(references/fix-loop.md)와 같은 방식으로 판결하세요: 결정과 함께
보류하거나, 후속 작업이 기대는 것은 결정하고 무엇을 결정했는지 ledger에
기록하세요. 여기서도 실행 중인 plan을 멈춰 세우는 네 가지 경우(SKILL.md 앞부분)만
당신을 멈춰 세웁니다. 두 번째 일괄 수정은 없습니다 — 후속 작업이 기대는 지적
사항이 남아 있다면, 그것은 finishing-a-development-branch가 선택지를 제시할 때
your human partner에게 드러납니다.

### 마무리

무엇이든 지우기 전에, `Ruling:`이 들어 있는 ledger의 모든 줄 — 사전 점검 결정,
보류된 지적 사항, breaker 판결, 전부 — 을 모아 최종 메시지의 "Rulings I made(내가
내린 결정)" 아래에 내린 순서대로, 각각 틀렸을 때 치르는 비용과 함께 적고, 모든
`minor (deferred)` 줄을 "Deferred minors(연기된 Minor)" 아래에 적으세요. 두 목록
모두 빠짐이 없어야 합니다: ledger에 결정이 있으면 목록에도 있습니다. 이
목록은 당신이 your human partner를 대신해 내린 결정이 your human partner에게 닿는
유일한 통로입니다 — your human partner는 이 목록을 읽고 당신이 잘못 판단한 것을 다시 작업합니다.
작업 공간과 함께 사라진 결정은 몰래 내린 결정입니다.

브랜치 전체에 대한 최종 review가 깨끗하고 그 수정이 merge되면, 이 plan의 작업
공간을 삭제하세요(`rm -rf <workspace>`) — 이제 git 히스토리가 기록입니다. 형제
디렉터리는 다른 plan의 것입니다. 건드리지 마세요.

suberpower:finishing-a-development-branch를 사용하세요.

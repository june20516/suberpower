# 수정 루프

suberpower:subagent-driven-development의 일부입니다. task review가 spec ❌,
Critical 또는 Important 지적 사항, 또는 실제 공백으로 확인한 ⚠️ 항목을
보고했습니다.

루프가 시작되기 전에, 두 가지 경로는 곧바로 루프 밖으로 빠집니다:

- Minor 지적 사항은 그때그때 progress ledger에 기록하고
  (`Task <N>: minor (deferred): <한 줄 요약>`), 브랜치 전체에 대한 최종 review가
  그 목록을 보고 merge 전에 고쳐야 할 것을 가려내도록 알려 주세요. 아무도 읽지
  않는 취합 목록은 조용한 폐기입니다. Minor 지적 사항은 절대 루프에 들어가지
  않습니다.
- plan-mandated로 표시된 지적 사항 — 또는 plan 텍스트가 요구하는 것과 충돌하는
  모든 지적 사항 — 은 당신이 결정할 몫입니다: 지적 사항을 plan 텍스트와 견주어
  보고, spec을 구속력 있는 기준으로 삼아 결정하고, 행동하기 전에 그 결정을
  ledger에 기록하세요. plan이 요구한다는 이유로 지적 사항을 묵살하지 말고,
  기록된 결정 없이 plan과 모순되는 수정을 dispatch하지 마세요.
나머지는 모두 루프에 들어갑니다. 수정 라운드 하나는 수정 dispatch 한 번과
범위 한정 re-review 한 번입니다. task당 최대 다섯 라운드입니다:

**라운드 1-3 — 원래 implementer를 재개하세요.** 미해결 지적 사항을 그대로
보내세요. 그 implementer의 context는 온전합니다: task, 코드, 자신의 선택을 알고
있습니다. harness가 살아 있는 subagent에게 메시지를 더 보낼 수 없다면, brief
경로, report 파일 경로, 지적 사항을 담아 새 implementer를 dispatch하세요 —
어느 쪽이든 report 파일이 영속적인 기억입니다.

**라운드 4-5 — 더 강력한 모델로 새 implementer를 dispatch하세요** (SKILL.md의
모델 선택 섹션에 따라). brief 경로, report 파일 경로, 미해결 지적 사항과 함께
다음 문구를 담으세요: "이전 implementer가 이 task를 [N]번 시도했습니다. 이제
당신이 맡습니다. 무엇을 시도했는지는 report 파일을 읽으세요." 세 번 재개해도
끝나지 않는 루프는 대개 implementer가 자기 문제를 보지 못한다는 뜻입니다 —
새로운 시각과 능력 상향을 한 번에 얻습니다.

**매 라운드, 어느 쪽이든:** implementer는 수정하고, 수정한 코드를 커버하는
테스트를 다시 실행하고, 같은 report 파일에 수정 보고서를 덧붙이고, 짧은 계약
형식으로 회신합니다. reviewer를 다시 dispatch하기 전에, 수정 보고서에 수정한
코드를 커버하는 테스트, 실행한 명령, 출력이 들어 있는지 확인하세요. 세 가지가 모두 있을 때
re-review를 dispatch하세요. 수정 메시지에 커버하는 테스트 파일을 명시하세요 — 한
줄 수정에 전체 suite는 필요 없습니다.

**re-review는 범위가 한정됩니다.** 실행 중인 작업 트리에서
`bash scripts/review-package PLAN_FILE FIX_BASE HEAD`를 절대 경로로 실행하고
(FIX_BASE는 이전 review가 본 head), 지적 사항 목록, brief, report 파일,
출력된 diff 경로와 함께 [re-review-prompt.md](../re-review-prompt.md)를
dispatch하세요. re-reviewer는 각 지적 사항을 ADDRESSED 또는 NOT ADDRESSED로
판정하고, 수정 diff 안에서만 새로 깨진 것을 지적합니다. 수정 diff에서 새로 깨진
Critical/Important는 미해결 지적 사항 목록에 합류합니다. 범위 밖 관찰
사항(Out-of-Scope Observations)은 연기된 Minor로 ledger에 기록합니다 — 절대
루프를 늘리지 않습니다.

**각 라운드 후,** ledger에 덧붙이세요:
`Task <N>: fix round <R>/5 (<X> addressed, <Y> open — <지적 사항 한 줄 요약들>; commits <a7>..<b7>)`

controller 세션에서 지적 사항을 절대 직접 고치지 마세요 — 당신의 context는 조율을
위해 깨끗하게 유지되어야 하고, controller의 수정은 review를 건너뜁니다.

**Breaker.** 라운드 5의 re-review 후에도 지적 사항이 열려 있다면, dispatch를
멈추세요. 미해결 지적 사항을 하나씩 직접 판결하세요 — reviewer에게 없는 plan과
task 간 context를 당신이 가지고 있습니다:

- **reviewer가 틀렸거나, 논쟁의 여지가 있는 지적:** 보류하세요 —
  `Task <N>: parked — <지적 사항> — Ruling: <코드를 그대로 두는 이유>`. 최종
  review가 양쪽을 모두 봅니다.
- **실제 문제지만 후속 작업이 그 위에 쌓이지 않음:** 같은 방식으로 보류하되,
  실제 문제이며 연기한다는 결정을 적으세요.
- **실제 문제이고 후속 작업이 기댐** — 이후 task가 그 위에 쌓이거나, plan 결함을
  드러냄: 의존하는 작업을 풀어 줄 가장 작은 변경을 결정하고,
  `Task <N>: Ruling: <지적 사항> — <무엇을 결정했고 왜>`로 ledger에 기록하고,
  다음 task의 dispatch에 담으세요. 구조적 실패를 조용히 보류하면 의존하는 모든
  task가 그 위에 쌓입니다. 그 결함 때문에 어느 길로 가든 추측일 수밖에 없을
  때만 멈추세요.

판결은 한도에 도달했을 때만 하세요. 루프를 끝내려고 더 일찍 판결하는 것은
이름만 바꾼 사전 판단입니다. 모든 판결은 ledger 항목입니다 — 조용한 폐기는
금지됩니다.

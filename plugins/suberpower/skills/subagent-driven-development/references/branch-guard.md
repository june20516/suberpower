# 브랜치 보호

suberpower:subagent-driven-development의 일부입니다. 준비 단계에서, Task 1을
dispatch하기 전에 따르세요: implementer는 당신이 있는 브랜치에 commit합니다.

**첫 편집 전에 브랜치를 만드세요.** `git branch --show-current`를 실행하세요.
`main`이나 `master`가 출력되면, 파일을 건드리기 전에 이 plan을 위한 브랜치를
만들고(suberpower:using-git-worktrees로 worktree를 만들거나, 최소한
`git switch -c <plan-file-basename>`) 모든 commit을 거기에 하세요. 이것은 멈출
일이 아닙니다: 허락이 필요 없으니 그냥 하고 계속 진행하세요. your human partner가
main에서 작업하라고 분명한 말로 했을 때만 main에 commit하세요. "plan을 실행해",
"구현해", "진행해"는 작업을 하라는 요청이지, 그 작업을 main에 올려도 된다는 동의가
아닙니다. 최종 메시지에 브랜치 이름을 적으세요.

| 핑계 | 현실 |
|--------|---------|
| "구현하라고 했고 repo가 main에 있으니 main이면 된다" | 요청은 작업을 하라는 것이지, 어디에 두라는 것이 아닙니다. 먼저 브랜치를 만드세요. merge는 your human partner가 준비됐을 때 합니다. |

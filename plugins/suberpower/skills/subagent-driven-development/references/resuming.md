# 기존 ledger에서 재개하기

suberpower:subagent-driven-development의 일부입니다. 이 plan의 작업 공간에
이미 `<workspace>/progress.md` ledger가 있습니다.

ledger의 첫 줄이 당신의 plan 파일을 가리킨다면, `Task <N>: complete` 줄이 있는
task는 DONE입니다 — 다시 dispatch하지 말고, 그 줄이 없는 첫 task부터
재개하세요. 마지막 줄이 수정 라운드인 task는 루프 도중에 있는 것입니다: 다음
라운드부터 루프를 재개하세요. 첫 줄이 다른 plan 파일을 가리키는 ledger — 또는
예전 평면 경로 `.suberpowers/sdd/progress.md`에 남은 ledger — 는 다른 plan의
진행 기록입니다: 그대로 두고 당신의 ledger를 새로 시작하세요.

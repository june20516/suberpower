# Flowcharts in Skills

suberpower:writing-skills의 일부입니다.

## Flowchart 사용

```dot
digraph when_flowchart {
    "정보를 보여줘야 하는가?" [shape=diamond];
    "내가 틀릴 수 있는 결정인가?" [shape=diamond];
    "markdown 사용" [shape=box];
    "작은 인라인 flowchart" [shape=box];

    "정보를 보여줘야 하는가?" -> "내가 틀릴 수 있는 결정인가?" [label="예"];
    "내가 틀릴 수 있는 결정인가?" -> "작은 인라인 flowchart" [label="예"];
    "내가 틀릴 수 있는 결정인가?" -> "markdown 사용" [label="아니오"];
}
```

**flowchart는 다음 경우에만 사용:**
- 자명하지 않은 결정 지점
- 너무 일찍 멈출 수 있는 프로세스 루프
- "A vs B 언제 사용" 결정

**flowchart를 절대 사용하지 말 것:**
- 참조 자료 → 표, 목록
- 코드 예제 → 마크다운 블록
- 선형 지시 → 번호 목록
- 의미 없는 라벨 (step1, helper2)

graphviz 스타일 규칙은 이 디렉터리의 `graphviz-conventions.dot`를 참고하세요.

**your human partner에게 시각화:** writing-skills 디렉터리의 `render-graphs.js`로 skill의 flowchart를 SVG로 렌더링할 수 있습니다. 그 디렉터리에서 실행하세요:
```bash
node ./render-graphs.js ../some-skill           # 각 다이어그램을 따로
node ./render-graphs.js ../some-skill --combine # 모든 다이어그램을 하나의 SVG로
```

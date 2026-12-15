# 같은 형태의 작은 작업 묶기

suberpower:subagent-driven-development의 일부입니다.

**같은 형태의 작은 작업은 묶으세요.** plan에 각각이 같은 종류의 작고 독립적인 편집인
task가 여러 개 있다면 — 여러 파일에 반복되는 같은 한 줄 수정, 상수 변경, 필드
추가 — task마다 subagent를 하나씩 dispatch하지 마세요. 모든 파일과 그 변경을
나열한 **하나의** dispatch brief를 작성해 묶음 전체를 subagent 하나에 보내고,
그 diff를 한 단위로 review하세요. task당 dispatch 하나는 자체 판단, 자체 테스트,
자체 review 대상이 필요한 작업에만 쓰세요.

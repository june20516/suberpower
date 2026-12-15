---
name: 버그 보고
about: 기대한 대로 동작하지 않는 것이 있을 때
labels: bug
---

<!--
보고하기 전에: 열린 issue와 닫힌 issue를 모두 검색하세요. suberpowers는
Superpowers의 한국어 포크이므로 원본 저장소(obra/superpowers)의 issue도 함께
검색하세요. 이미 있는 issue라면 새로 만들지 말고 그 issue에 comment나
reaction을 남기세요.
-->

- [ ] 기존 issue를 검색했고 중복이 아닙니다

## 누가 보고하나요? (필수)
<!-- 당신은 누구이고, 다른 사람을 대신해 보고하나요? human partner가 맡긴
     일이 이 issue 보고로 이어졌다면, 그 사람이 누구이고 어떤 지시를
     했는지 최대한 그 사람의 말 그대로 적어 주세요. -->

## 사람이 쓴 요약 (필수, 200단어 미만)
<!-- 이 섹션은 사람이 자기 말로 씁니다: 무엇이 잘못됐고 대신 무엇이
     일어났어야 하는지. agent가 보고한다면 이 섹션은 agent가 아니라
     human partner가 씁니다. -->

## 환경 (필수)
<!-- 필수입니다. agent가 이 보고를 올렸다고 가정합니다 — 어떤 agent이고
     어디서 실행됐는지 알려 주세요. 보고는 무엇이 만들었는지에 따라
     무게를 달리 봅니다. -->

| 항목 | 값 |
|-------|-------|
| suberpowers 버전 | |
| Harness (Claude Code, Cursor 등) | |
| Harness 버전 | |
| model + 버전 | |
| 설치된 모든 plugin | |
| OS + shell | |

## suberpowers 문제인가요, 플랫폼 문제인가요?
<!-- suberpowers는 plugin입니다. 보고되는 "버그" 중 일부는 실제로는 기반
     플랫폼이나 model의 문제입니다. 확실하지 않다면 suberpowers를 설치하지
     않은 상태로 재현해 보세요. suberpowers 없이도 문제가 계속되면 그
     플랫폼에 보고하세요.

     suberpowers는 Superpowers의 한국어 포크라서, 원인이 번역이나 포크 고유
     수정일 수도 있고 원본 Superpowers에 원래 있던 문제일 수도 있습니다.
     원본 Superpowers로도 같은 작업을 해 봤다면 아래에 결과를 적어 주세요. -->

- [ ] suberpowers 없이는 이 문제가 일어나지 않음을 확인했습니다

suberpowers 없이 재현되지 않음을 확인한 방법:
<!-- suberpowers 없이 무엇을 실행했고 어떻게 됐는지. "시도하지 않음"도
     정직한 답입니다. 체크만 하고 여기를 비워 두는 것은 아닙니다. -->

원본 Superpowers와 비교한 결과:
<!-- 원본 Superpowers(obra/superpowers)로 무엇을 실행했고 어떻게 됐는지.
     원본에서도 일어나는지, 포크에서만 일어나는지. "시도하지 않음"도
     정직한 답입니다. -->

## 무슨 일이 있었나요?
<!-- 구체적으로 적어 주세요. "동작하지 않는다"는 bug report가 아닙니다. -->

## 재현 단계
1.
2.
3.

## 기대한 동작
<!-- 무엇이 일어났어야 하나요? -->

## 실제 동작
<!-- 대신 무엇이 일어났나요? -->

## Debug log 또는 대화 transcript
<!-- 문제를 보여 주는 debug log나 대화 transcript가 가장 큰 도움이
     됩니다. 없으면 추측할 수밖에 없습니다. 오류 출력의 스크린샷도
     유용합니다. -->

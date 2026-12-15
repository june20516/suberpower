Title: <skill 또는 증상>: <관찰된 현상 한 줄> (<harness>)

- [x] 기존 issue를 검색했고 중복이 아닙니다 (검색어: <일반 증상 검색어 — 경로나 저장소 이름 없이>; 가장 가까운 것: <#n 제목, upstream에서만 일치했다면 그 upstream issue 링크, 또는 "없음">)

## 누가 보고하나요? (필수)

<이 세션의 model과 harness>가 <your human partner가 원하는 이름, 또는
"my human partner">를 대신해 보고합니다. 요청: "<진단이나 issue로 이어진
이 세션의 요청, scrub한 것>"

## 사람이 쓴 요약 (필수, 200단어 미만)

<your human partner가 자기 말로 쓴, 무엇이 잘못됐고 무엇이 일어났어야
하는지. 쓴 그대로 붙여 넣으세요. 직접 요청하세요. 여기가 placeholder로
남아 있으면 아직 올릴 수 없는 issue입니다. 너무 길면 당신이 고치지 말고
줄여 달라고 요청하세요.>

## 환경 (필수)

| 항목 | 값 | 출처 / 뒷받침 증거 |
|-------|-------|-------------------------------|
| suberpowers 버전 | <version> (<sha 또는 "not a checkout">) | <historical evidence / unverified snapshot / current observation / unknown>; <location> |
| Harness (Claude Code, Cursor 등) | <harness> | <label>; <location> |
| Harness 버전 | <version> | <label>; <location> |
| model + 버전 | <관찰된 model id> | <label>; <location> |
| 설치된 모든 plugin | <목록> | <label>; <location> |
| OS + shell | <os 버전>, <shell> | <label>; <location> |

## suberpowers 문제인가요, 플랫폼 문제인가요?

- [ ] suberpowers 없이는 이 문제가 일어나지 않음을 확인했습니다

suberpowers 없이 재현되지 않음을 확인한 방법:
<"시도하지 않음", 또는 your human partner가 suberpowers 없이 실행한 것과
그 결과, transcript가 남았다면 그 실행의 세션 id. transcript로 문제가
재발하지 않았음이 확인될 때만 위 checkbox를 체크하세요.>

원본 Superpowers와 비교한 결과:
<"시도하지 않음", 또는 your human partner가 원본 Superpowers(obra/superpowers)로
실행한 것과 그 결과(원본에서도 일어났는지, 포크에서만 일어났는지),
transcript가 남았다면 그 실행의 세션 id.>

관여의 증거는 아래에 있습니다. 증거가 원인을 확정하지는 않습니다.

## 무슨 일이 있었나요?

<문제 진술, 그다음 triage 판정. `path:line` 인용은
`transcript line <n>`으로 바꿔 씁니다.>

## 재현 단계

1. <첫 사람 prompt, scrub한 것>
2. <문제로 이어진 turn, 한 줄에 하나씩>
3. <관찰된 현상>

## 기대한 동작

<문제 진술에서>

## 실제 동작

<triage 판정에서>

## Debug log 또는 대화 transcript

세션 id: <ids>. 전달한 로컬 압축 파일: <있음 (redaction 수준: <level>)
| 만들지 않음>. 첨부한 bundle: <주장하지 않음. 승인 후에만 첨부>.
진단 report상 suberpowers 관여: <possible | likely>, 증거는
<transcript lines>. 이 보고는 수정안을 제시하지 않습니다.

---
`diagnosing-suberpowers` skill로 보고했습니다. 보고한 model과 harness는
"누가 보고하나요?"에, 진단한 세션의 model, harness, 버전, plugin은 환경
표에 있습니다.

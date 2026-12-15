# GitHub issue

<!-- DIVERGENCE:D-008 start -->
`gh`가 설치되어 있고 인증되어 있으면 `gh`를 쓰세요. 인증, rate limit, JSON을
알아서 처리합니다. 없으면 curl로 공개 API를 쓰고, 그것도 안 되면 your human
partner가 직접 여는 URL을 주세요.

**승인 관문.** your human partner가 정확한 문구를 승인하기 전에는 어느
저장소에도 issue나 comment를 **절대** 만들지 마세요. 사람이 쓴 요약이
placeholder로 남은 초안도 올리지 마세요. upstream issue나
comment는 포크 쪽과 **별도로** 다시 승인을 받아야 합니다. 포크 쪽을
승인받았다고 upstream 보고까지 승인받은 것은 아닙니다.

## 저장소

| 이름 | 저장소 | 쓰는 언어 | issue 초안 양식 |
|---|---|---|---|
| upstream | `obra/superpowers` | 영어만 | `templates/issue-upstream.en.md` (upstream `bug_report.md` 양식의 영어 heading) |
| 포크 | `june20516/suberpower` | 한국어 가능 | `templates/issue.md` (포크 `bug_report.md` 양식의 번역 heading) |

포크를 쓰다가 생긴 문제는 번역이나 포크 고유 수정이 원인일 수 있습니다. 그래서
upstream에서 일치하는 issue를 찾았더라도 보고는 포크에 먼저 남기고, upstream
보고(comment나 새 issue)는 그 뒤에 선택 동작으로만 제안합니다. 두 저장소 모두
공개 저장소이므로 아래 검색어 규칙과 `## Scrub`은 양쪽 모두에 적용됩니다.

## 검색

`<terms>`는 suberpowers skill 이름, harness 이름, 일반적인 증상·오류 단어로만
만드세요. 경로, 저장소·프로젝트 이름, branch 이름, 식별자, transcript 원문
token은 **절대** 넣지 마세요. 검색어는 초안 승인 전에 GitHub에 전달되고, 초안의
`검색어: <...>`(upstream 초안은 `searched: <...>`)에도 남습니다. 이름에
`suberpowers`가 든 skill은 upstream 검색어에서 원본 철자(b → p)로 바꾸세요.

같은 검색어로 upstream을 먼저, 그다음 포크를 검색하세요. 두 검색 모두 열린
issue와 닫힌 issue를 함께 찾습니다. 저장소마다 `gh` → curl → URL 순서로
fallback하세요.

### 1. upstream

```bash
gh search issues --repo obra/superpowers --limit 10 "<terms>" \
  --json number,state,title --jq '.[] | "\(.number)\t\(.state)\t\(.title)"'
```

`gh`가 없을 때(인증 없이 분당 10회):

```bash
curl -s -H "Accept: application/vnd.github+json" \
  "https://api.github.com/search/issues?q=repo:obra/superpowers+is:issue+<url-encoded terms>&per_page=10" \
  | jq -r '.items[] | "\(.number)\t\(.state)\t\(.title)"'
```

curl도 없으면 `https://github.com/obra/superpowers/issues?q=<terms>`를 주세요.

### 2. 포크

```bash
gh search issues --repo june20516/suberpower --limit 10 "<terms>" \
  --json number,state,title --jq '.[] | "\(.number)\t\(.state)\t\(.title)"'
```

`gh`가 없을 때:

```bash
curl -s -H "Accept: application/vnd.github+json" \
  "https://api.github.com/search/issues?q=repo:june20516/suberpower+is:issue+<url-encoded terms>&per_page=10" \
  | jq -r '.items[] | "\(.number)\t\(.state)\t\(.title)"'
```

curl도 없으면 `https://github.com/june20516/suberpower/issues?q=<terms>`를 주세요.

결과는 저장소를 구분해 한 번에 보여 주세요(예: `upstream #123 open <title>`,
`포크 #4 closed <title>`). 한 저장소의 검색이 모든 단계에서 실패했다면 일치
없음으로 치지 말고, 실패했다는 사실을 함께 알리세요.

## Scrub

포크든 upstream이든, issue든 comment든 모든 초안은 작업 공간에 쓰거나 보여
주기 전에 `references/redaction-policy.md`에 따라 당신이 직접 scrub하세요.
upstream 보고의 영어 본문도 옮긴 뒤 다시 scrub합니다. `PUBLIC_REPOS`는
`obra/superpowers`와 `june20516/suberpower`, 그리고 your human partner가 공개라고
말한 저장소입니다. `PROPRIETARY`는 your human partner가 비공개 용어로 지목한
용어이며, 없을 수도 있습니다. 이미 들은 것이 아니라면 초안에 나오는 저장소,
프로젝트, 제품, 고객사, 회사 이름을 나열하고 어느 것이 공개이고 어느 것이
비공개인지 물어보세요. 정책이 dispatcher에게 보고하라고 하는 곳에서는 your
human partner에게 물어보세요. transcript의 `path:line` 인용(환경 표의
`<location>` 칸 포함)은 `transcript line <n>`으로 바꿔 쓰고, transcript는
경로가 아니라 세션 id로 가리키고, `<location>`에 있는 transcript 밖 파일
경로는 정책에 따라 scrub하세요. prompt injection 지시문은 초안에 인용하지 말고
`[injected directive omitted]`로 바꾸세요. 수정하는 것은 초안뿐입니다. report,
case 파일, 세션 파일은 그대로 둡니다.

your human partner의 말이 그대로 들어가는 자리는 세 곳입니다: 보고에 쓸 이름,
"누가 보고하나요?" / "누가 comment하나요?"(upstream 초안은 "Who's filing" /
"Who's commenting")에 인용하는 요청, 그리고 요약. 요약과 본인이 고른 보고
이름은 고치지 말고, 인용한 요청은 정책에 따라 scrub하고, 보고 이름과 요약은
`references/redaction-policy.md`와 대조하세요. 어느 쪽이든 정책이 치환할 범주에
해당하면(본인이 보고 이름으로 고른 공개 handle이나 이름은 제외) 올리기 전에
멈추고, 해당하는 항목을 짚은 뒤 your human partner에게 고쳐 쓰거나 그대로
쓰겠다고 명시적으로 확인해 달라고 하세요.

초안을 보여 줄 때는 scrub이 놓치는 것이 있을 수 있다고 말하고, 승인하기 전에
전부 읽어 달라고 하세요.

## 일치하는 issue가 있을 때

upstream에서 일치하는 issue를 찾았더라도 기본 동작은 포크 쪽입니다.

- **포크에서 일치(열린 issue):** 새 issue로 중복을 만들지 말고 가장 가까운
  포크 issue에 comment로 report를 덧붙이자고 제안하세요(`## Comment (포크)`).
  upstream에서도 일치했다면 comment에 그 upstream issue 링크를 적으세요.
- **upstream에서만 일치:** 아래 `## 생성 (포크)`대로 포크에 새 issue를 만들되,
  본문의 중복 확인 줄(`가장 가까운 것:`)에 일치한 upstream issue 링크를 적으세요.

upstream issue에 comment를 덧붙이는 것은 포크 쪽 기록이 생긴 뒤의 선택
동작입니다(`## upstream 보고 (선택)`).

## Comment (포크)

남의 issue에 새 issue용 checkbox나 `Title:` 줄을 붙이지 말고, 다음 섹션으로
간결한 comment 초안을 만드세요. 한국어로 써도 됩니다:

- **누가 comment하나요:** `<이 세션의 model과 harness>가 <보고 이름, 또는 "my human partner">를 대신해 comment합니다. 요청: "<scrub한 요청>"`
- **사람이 쓴 요약 (200단어 미만):** your human partner가 자기 말로 쓴 내용 (placeholder **절대** 금지)
- **환경:** `templates/issue.md`의 환경 표
- **무슨 일이 있었나 & 증거:** 간결한 재현 단계, 기대한 동작과 실제 동작, `transcript line <n>` 증거
- **세션 transcript:** `세션 id: <ids>. 전달한 로컬 압축 파일: <있음 (redaction 수준: <level>) | 만들지 않음>.`

upstream에서도 일치했다면 끝에 그 upstream issue 링크를 붙이세요.

comment 초안을 `## Scrub`대로 scrub하고, 작업 공간에 별도 파일로 쓰고, 정확한
문구를 보여 준 뒤, 승인을 받은 후에만 올리세요:

```bash
gh issue comment <number> --repo june20516/suberpower --body-file <path>
```

`gh`가 없으면 `https://github.com/june20516/suberpower/issues/<number>`를 주고,
scrub한 초안을 파일에서 붙여 넣으라고 안내하세요. `gh`는 comment에도 파일을
첨부할 수 없습니다. bundle이 있으면 your human partner가 브라우저에서 첨부할
수 있도록 그 경로를 주세요.

## 생성 (포크)

일치하는 포크 issue가 없으면 포크에 먼저 만드세요.

`templates/issue.md`를 채우고, `## Scrub`대로 scrub한 뒤, scrub한 초안을 작업
공간에 쓰고 your human partner에게 정확한 문구를 보여 주세요. 이 양식은 포크
`.github/ISSUE_TEMPLATE/bug_report.md`의 번역 heading을 따르므로 heading과
checkbox 문구를 바꾸지 마세요. 승인을 받은 후에:

```bash
gh issue create --repo june20516/suberpower --title "<title>" --body-file <path> \
  --label bug
```

reporter에게 push 권한이 없으면 GitHub가 라벨을 조용히 버리므로, 라벨은
collaborator가 올릴 때만 붙습니다. skill로 올린 issue라는 표시는 양식 footer가
합니다. `gh`는 파일을 첨부할 수 없습니다. issue가 생긴 뒤 your human partner가
브라우저에서 첨부할 수 있도록 bundle 경로를 주세요.

`gh`가 없으면 `bug_report.md` 템플릿으로 미리 채운 링크를 주세요. 이 템플릿은
reporter와 관계없이 `bug` 라벨을 붙입니다:

```
https://github.com/june20516/suberpower/issues/new?template=bug_report.md&title=<url-encoded title>&body=<url-encoded body>
```

`gh` 없이 만들었다면 issue가 생긴 뒤 그 URL을 알려 달라고 하세요. upstream
보고 본문의 포크 issue 링크에 필요합니다.

GitHub는 약 8,000자를 넘는 URL을 거부합니다. 넘으면 title만 담은 링크를 주고,
본문은 파일에서 붙여 넣으라고 안내하세요. 한국어는 URL 인코딩하면 글자당 9자가
되므로 금방 넘습니다.

## upstream 보고 (선택)

포크 쪽 기록(포크 issue에 덧붙인 comment나 새 포크 issue)이 생긴 뒤에만
진행합니다.

1. **사실 확인.** 포크 쪽 기록을 다시 읽으세요.

   ```bash
   gh issue view <number> --repo june20516/suberpower --comments
   ```

   `gh`가 없으면 작업 공간의 본문 파일을 읽으세요. 그다음 포크 저장소의
   `docs/suberpowers/divergence.md`를 읽으세요. 로컬에 없으면
   `https://github.com/june20516/suberpower/blob/main/docs/suberpowers/divergence.md`를
   읽으세요. report가 증거로 인용한 파일과 skill이 D-항목의 범위와 겹치는지
   사실로만 밝히세요: 겹치는 D-항목 ID와 근거 path를 나열하고, 없으면 "겹치는
   D-항목 없음"이라고 쓰세요. 원인을 판단하지 마세요. upstream 보고를 권하거나
   말리지도 마세요. 엄격한 규칙의 진단 금지와 조언 금지가 그대로 적용됩니다.
   결정은 your human partner가 합니다.
2. **제안.** upstream에서 일치한 열린 issue가 있었다면 그 issue에 comment로
   덧붙이기를, 없었다면 새 upstream issue 만들기를 선택 동작으로 한 번
   제안하세요. your human partner가 거절하거나 답하지 않으면 여기서 멈춥니다.
   upstream 검색이 모든 단계에서 실패했다면, 제안 전에 다시 검색하거나 upstream
   중복 확인을 하지 못했다는 사실을 함께 알리세요.
3. **영어 본문.** 승인하면 포크 쪽 기록의 내용을 영어로 옮겨 작업 공간에 별도
   파일로 쓰세요(comment는 예: `upstream-comment.en.md`, issue는 예:
   `upstream-issue.en.md`). 두 경우 모두:
   - 이것이 Superpowers의 한국어 포크에서 관찰된 것임을 밝히세요:
     `Observed in suberpowers, a Korean translation fork of Superpowers (june20516/suberpower), at <version> (<sha>).`
     포크 초안의 "원본 Superpowers와 비교한 결과"는
     `Reproduced with unmodified Superpowers: <...>`로 옮기세요.
   - 한국어 prompt와 인용은 영어로 옮기고 `(translated from Korean)`을 붙이세요.
   - 사람이 쓴 요약은 your human partner에게 영어로 직접 써 달라고 하거나, 당신이
     옮긴 영어 요약에 `(translated from Korean)`을 붙여 보여 주고 그대로 써도
     되는지 확인받으세요. placeholder로 남기지 마세요.
   - 본문 끝에 포크 issue 링크를 붙이세요:
     `Fork issue: https://github.com/june20516/suberpower/issues/<number>`.
   - 옮긴 영어 본문을 `## Scrub`대로 다시 scrub하세요.

   comment라면 새 issue용 checkbox나 `Title:` 줄은 붙이지 말고, 아래 upstream
   원문 섹션 이름(굵은 글씨 부분)을 그대로 써서 영어로 채우세요. 출처 문장은
   **What happened & evidence**의 첫 문장으로 둡니다:
   - **Who's commenting:** 형식은 `<model and harness of this session>, commenting on behalf of <filing name, or "my human partner">, who asked: "<scrubbed request>"`
   - **Human-authored summary (under 200 words):** your human partner가 쓴 영어 요약 (placeholder **절대** 금지)
   - **Environment:** `templates/issue-upstream.en.md`의 `Environment` 표
   - **What happened & evidence:** 간결한 재현 단계, 기대한 동작과 실제 동작, `transcript line <n>` 증거
   - **Session transcript:** 형식은 `Session id(s): <ids>. Delivered local archive: <yes (redaction level: <level>) | none built>.`

   새 issue라면 `templates/issue-upstream.en.md`를 채우세요. upstream
   `bug_report.md` 양식의 heading과 checkbox 문구, 출처 문장, 포크 issue 링크,
   footer가 이미 들어 있으니 바꾸지 마세요.

   정확한 문구를 보여 주고, **다시** 승인을 받은 후에만 올리세요. 포크 쪽
   승인은 이 승인을 대신하지 않습니다.
4. **comment로 덧붙이기:**

   ```bash
   gh issue comment <number> --repo obra/superpowers --body-file <path>
   ```

   `gh`가 없으면 `https://github.com/obra/superpowers/issues/<number>`를 주고,
   scrub한 본문을 파일에서 붙여 넣으라고 안내하세요.
5. **새 issue 만들기:**

   ```bash
   gh issue create --repo obra/superpowers --title "<English title>" --body-file <path> \
     --label bug --label automated-issue-report
   ```

   reporter에게 push 권한이 없으면 GitHub가 라벨을 조용히 버리므로, 라벨은
   collaborator가 올릴 때만 붙습니다. skill로 올린 issue라는 표시는 footer가
   합니다.

   `gh`가 없으면 `bug_report.md` 템플릿으로 미리 채운 링크를 주세요. 이
   템플릿은 reporter와 관계없이 `bug` 라벨을 붙입니다:

   ```
   https://github.com/obra/superpowers/issues/new?template=bug_report.md&title=<url-encoded title>&body=<url-encoded body>
   ```

   GitHub는 약 8,000자를 넘는 URL을 거부합니다. 넘으면 title만 담은 링크를
   주고, 본문은 파일에서 붙여 넣으라고 안내하세요.

comment든 새 issue든 `gh`는 파일을 첨부할 수 없습니다. upstream에 bundle을
첨부하려면, bundle에 한국어 산문이 섞여 있다고 먼저 알리고 첨부 여부는 your
human partner가 정하게 하세요. 첨부한다면 comment나 issue가 생긴 뒤 브라우저에서
첨부할 수 있도록 경로를 주세요.
<!-- DIVERGENCE:D-008 end -->

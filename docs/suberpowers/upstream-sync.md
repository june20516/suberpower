# Upstream 동기화 상태

이 포크가 어느 upstream 시점을 기준으로 하는지 기록합니다. **upstream과 비교할 때는 항상 아래 baseline SHA를 기준으로 삼습니다.** 현재 `main`과 비교하면 upstream이 그 사이 스스로 고친 것을 포크의 결함으로 오판하게 됩니다.

Upstream: [obra/superpowers](https://github.com/obra/superpowers)

---

## 현재 baseline

| 항목 | 값 |
|---|---|
| Upstream SHA | `522986dabe61efd8bee711a6ffe30df679cf6195` |
| Upstream 날짜 | 2026-12-12 |
| 기준 릴리스 | `v7.1.0` |
| 포크 최초 커밋 | 2026-06-10 (`74f1f9e`) |
| 마지막 동기화 | 2026-12-16 (이전 baseline `8ca22db` v6.4.2, 2026-09-25) |

**upstream tag는 로컬 전용입니다.** `upstream-<tag>` tag는 origin에 push하지 않습니다(upstream 히스토리를 포크 레포에 들이지 않기 위해). 기준 정보는 위 표의 SHA와 릴리스가 정본이며, 새로 clone한 곳에서는 아래 "릴리스 tag를 로컬 tag로 가져오기" 명령으로 baseline tag를 되살립니다. `sync-structure-check.sh`는 없으면 스스로 받아 옵니다.

**주의:** upstream 저장소는 skill을 `skills/<name>/`에 두고, 이 포크는 `plugins/suberpower/skills/<name>/`에 둡니다. 경로 대응에 유의하세요.

---

## 미반영 변경: 없음 (v7.1.0 기준, 2026-12-16)

---

## 동기화 절차

0. **[divergence.md](./divergence.md) 확인** — 이 포크가 upstream과 의도적으로 다른 지점. 자동 반영 대상에서 제외할 것을 먼저 파악합니다
1. **비교** — baseline SHA와 최신 upstream 릴리스 사이의 `skills/` 변경을 산정. upstream `main`이 아니라 **정식 릴리스 tag** 기준으로 비교합니다 (`gh api repos/obra/superpowers/releases --jq '.[0].tag_name'`). 미릴리스 커밋은 다음 릴리스에서 반영합니다
2. **보고·선별** — 사용자에게 정리해 보고하고, 반영 대상과 커스터마이징 의사를 확인
3. **번역 적용** — [translation-glossary.md](./translation-glossary.md)의 규칙에 따라 번역
4. **검증** — `./scripts/check-divergence.sh --sync` 실행. auto 검사 실패는 divergence 파괴이므로 배포 전에 복구합니다. `assisted`·`manual` 항목은 확인 후 `--ack`로 명시해야 통과합니다
5. **배포** — `plugin.json`·`marketplace.json` version bump 후 commit
6. **이 파일의 baseline SHA를 갱신** — 기준 릴리스·날짜와 "이번 동기화의 포크 고유 사항"도 함께 갱신. 기준 upstream 버전 표기 3곳(`plugins/suberpower/.claude-plugin/plugin.json`·`.claude-plugin/marketplace.json`의 description, `README.md`의 "기준 upstream" 줄)도 새 릴리스로 바꿉니다

### 유용한 명령

```bash
# baseline 이후 skills/ 변경 커밋
gh api "repos/obra/superpowers/commits?path=skills&since=<BASELINE_DATE>&per_page=100" \
  --jq '.[] | "\(.commit.author.date[0:10])  \(.commit.message | split("\n")[0])"'

# 특정 파일을 baseline 시점 상태로 가져오기
gh api "repos/obra/superpowers/contents/skills/<path>?ref=<BASELINE_SHA>" --jq '.content' | base64 -d

# 특정 시점 이전의 마지막 커밋 SHA
gh api "repos/obra/superpowers/commits?path=<경로>&until=<ISO8601>&per_page=1" --jq '.[0].sha'

# 최신 정식 릴리스 tag
gh api repos/obra/superpowers/releases --jq '.[0].tag_name'

# 릴리스 tag를 로컬 tag로 가져오기 (upstream remote·tag 전체를 들이지 않음)
git fetch --no-tags https://github.com/obra/superpowers.git refs/tags/<tag>:refs/tags/upstream-<tag>
git rev-parse "upstream-<tag>^{commit}"          # baseline 표에 적을 전체 SHA
git diff <BASELINE_SHA> upstream-<tag> -- skills/  # 변경 산정

# 번역 파일과 upstream 원문의 마크다운 구조(heading·코드펜스·목록 수) 비교
# 스크립트 안의 UPSTREAM_TAG를 이번 릴리스(<tag>)로 먼저 바꿉니다. tag가 로컬에 없으면 스크립트가 받아 옵니다
./scripts/sync-structure-check.sh plugins/suberpower/skills/<name>/SKILL.md skills/<name>/SKILL.md
# exit 0 = heading·코드펜스 일치 (목록 차이는 경고), 1 = 불일치
```

---

## 이번 동기화의 포크 고유 사항 (v7.1.0)

다음 동기화 담당자를 위한 목록입니다. upstream과 비교해 차이가 보여도 아래 항목은 결함이 아닙니다.

**의도적 미반영**
- `using-git-worktrees` 대부분 — D-002. v7.1.0에서는 zsh `path` 변수 버그, poetry 판별, 여러 repo 안내 행만 옮겼습니다. native 도구용 base 커밋 확인과 `check-ignore` 대상 수정은 포크가 native 도구를 쓰지 않고 worktree를 레포 밖에 두므로 해당이 없습니다. `sync-structure-check.sh`에서 이 skill만 MISMATCH가 나는 것이 정상입니다
- `finishing-a-development-branch`의 "지시문에 적힌 worktree 디렉터리" 조건 — 포크 worktree는 항상 전역 경로에 만들어져 쓰일 일이 없으므로 넣지 않았습니다 (2026-12-16 사용자 결정). 미커밋 파일 보호 규칙과 `.suberpowers/sdd`·`brainstorm` 확인은 반영했습니다

**포크 고유 개조**
- `diagnosing-suberpowers` 이슈 흐름 — D-008. 검색어 개인정보 규칙과 Scrub은 포크·upstream 두 경로 모두에 적용합니다. 포크 경로는 번역 양식(`templates/issue.md`, `.github/ISSUE_TEMPLATE/bug_report.md`)을, upstream 경로는 영어 양식(`templates/issue-upstream.en.md`)을 씁니다 (2026-12-16 사용자 결정). `github-issues.md`의 구조 MISMATCH는 정상입니다

**포크 고유 코드 변경**
- brainstorming `scripts/server.cjs` — 버전 manifest 탐색 목록에 `.claude-plugin/plugin.json` 추가 (포크에는 `package.json`이 없음)
- brainstorming `scripts/server.cjs` — 텔레메트리(버전이 붙은 Prime Radiant 로고 요청) **기본 꺼짐**. `SUBERPOWERS_ENABLE_TELEMETRY`를 켰을 때만 로고를 불러오며, upstream 끄기 변수(`SUPERPOWERS_DISABLE_TELEMETRY` 등)가 우선합니다 (2026-10-07 사용자 결정). 로고가 없을 때 화면 표기도 `Prime Radiant Suberpowers` 대신 `Suberpowers`
- `skills/writing-skills/package.json` = `{"type":"module"}` — `render-graphs.js`가 ESM이기 때문입니다 (upstream은 저장소 루트 `package.json`에 기댐). 최신 Node는 ESM을 자동 감지하지만 22.12 미만 호환을 위해 유지합니다. plugin 루트에 두면 `server.cjs`의 버전 탐색이 먼저 읽으므로 이 디렉터리에만 둡니다
- SDD·executing-plans 스크립트 — upstream 그대로에 `.superpowers` → `.suberpowers` 경로 치환만 했습니다

**크기 기준**
- upstream `tests/skill-size`는 SKILL.md를 20,000 **byte**로 제한하지만, 실제 기준은 Claude Code가 compaction 뒤 skill을 자르는 20,000 **자**입니다. 한국어는 한 글자가 3 byte라 일부 SKILL.md가 20,000 byte를 넘지만, 글자 수로는 가장 긴 파일도 약 14,400자입니다

**upstream 테스트를 포크에 돌릴 때**
- `skills/using-superpowers` → `skills/using-suberpowers`, `.superpowers` → `.suberpowers`로 바꿔야 합니다
- SDD·executing-plans 스크립트 테스트는 git 오류 문구를 비교하므로 `LC_ALL=C`로 실행합니다. 전역 git 서명 설정이 있으면 `commit.gpgsign=false`도 필요합니다
- `tests/sdd-helper-paths`는 영어 문구 `by its absolute path`가 명령 **뒤**에 오는지 검사합니다. 포크 번역은 "절대 경로로"를 명령 **앞**에 두므로 어순 때문에 실패하는 것이 정상입니다

# Writing SKILL.md for Discovery

suberpower:writing-skills의 일부입니다: SKILL.md 템플릿, 그리고 agent가 skill을 찾아 읽도록 skill의 이름·description·크기를 정하는 방법을 다룹니다.

## SKILL.md 구조

**Frontmatter (YAML):**
- 필수 필드 두 개: `name`과 `description` (모든 지원 필드는 [agentskills.io/specification](https://agentskills.io/specification) 참고)
- `name`: 최대 64자. 소문자, 숫자, 하이픈만 사용하고 디렉터리 이름과 일치해야 하며, 하이픈으로 시작하거나 끝나지 않고 하이픈을 연달아 쓰지 않음 (대문자, 괄호, 특수문자 금지)
- `description`: 최대 1,024자. 3인칭으로, **언제** 사용하는지만 설명 (무엇을 하는지가 아님)
  - "...할 때 사용합니다"로 끝맺어 트리거 조건에 집중
  - 구체적 증상, 상황, 맥락 포함
  - **skill의 프로세스나 워크플로우를 절대 요약하지 말 것** (이유는 아래 Skill Discovery Optimization 참고)
  - 가능하면 500자 이내로 유지

```markdown
---
name: skill-name-with-hyphens
description: [구체적인 트리거 조건과 증상]일 때 사용합니다
---

# Skill Name

## Overview
이게 무엇인가? 핵심 원칙을 1~2문장으로.

## When to Use
[결정이 자명하지 않을 때 작은 인라인 flowchart]

증상과 사용 사례 불릿 목록
사용하지 말아야 할 때

## Core Pattern (technique/pattern 용)
Before/after 코드 비교

## Quick Reference
일반 작업을 빠르게 훑기 위한 표나 불릿

## Implementation
단순한 패턴은 인라인 코드
분량이 큰 참조나 재사용 가능한 도구는 파일 링크

## Common Mistakes
무엇이 잘못되는지 + 해결법

## Real-World Impact (선택)
구체적 결과
```


## Skill Discovery Optimization (SDO)

**발견을 위한 핵심:** 미래의 agent가 당신의 skill을 찾을 수 있어야 합니다

### 1. 풍부한 description 필드

**목적:** agent는 주어진 작업에 어떤 skill을 로드할지 결정하기 위해 description을 읽습니다. "지금 이 skill을 읽어야 하는가?"에 답이 되도록 만드세요.

**형식:** "...할 때 사용합니다"로 끝맺어 트리거 조건에 집중

**CRITICAL: Description은 언제 사용하는지이지, skill이 무엇을 하는지가 아닙니다**

description은 트리거 조건만 설명해야 합니다. skill의 프로세스나 워크플로우를 description에 요약하지 마세요.

**왜 중요한가:** 테스트 결과, description이 skill의 워크플로우를 요약하면 agent가 skill의 전체 내용을 읽는 대신 description을 따르는 경향이 나타났습니다. "task 사이에 code review"라고 적힌 description은 agent가 단 한 번의 review만 수행하게 만들었습니다. skill의 flowchart는 두 번의 review(spec compliance 후 code quality)를 명확히 보여주었음에도 말입니다.

description을 단순히 "독립적인 task로 구성된 implementation plan을 실행할 때 사용합니다"(워크플로우 요약 없음)로 바꾸자 agent는 flowchart를 올바르게 읽고 2단계 review 프로세스를 따랐습니다.

**함정:** 워크플로우를 요약하는 description은 agent가 따라가는 지름길을 만들어냅니다. skill 본문은 agent가 건너뛰는 문서가 되어버립니다.

```yaml
# ❌ BAD: 워크플로우 요약 - agent가 skill을 읽는 대신 이것을 따를 수 있음
description: plan 실행 시 사용 - task마다 subagent를 dispatch하고 task 사이에 code review 수행

# ❌ BAD: 너무 많은 프로세스 디테일
description: TDD용 - test를 먼저 작성하고, 실패를 확인하고, 최소한의 코드를 작성하고, 리팩터링

# ✅ GOOD: 트리거 조건만, 워크플로우 요약 없음
description: 현재 세션에서 독립적인 task로 구성된 implementation plan을 실행할 때 사용합니다

# ✅ GOOD: 트리거 조건만
description: 모든 기능 구현이나 버그 수정 시 implementation 코드를 작성하기 전에 사용합니다
```

**내용:**
- 이 skill이 적용된다는 신호가 되는 구체적 트리거, 증상, 상황 사용
- *문제*를 설명 (race condition, 일관성 없는 동작) — *언어별 증상*이 아님 (setTimeout, sleep)
- skill 자체가 특정 기술에 종속되지 않는 한 트리거를 기술 중립적으로 유지
- skill이 기술 종속적이라면 트리거에 명시
- 3인칭으로 작성 (시스템 prompt에 주입됨)
- **skill의 프로세스나 워크플로우를 절대 요약하지 말 것**

```yaml
# ❌ BAD: 너무 추상적, 모호함, 언제 사용하는지가 빠짐
description: 비동기 테스팅용

# ❌ BAD: 1인칭
description: 테스트가 불안정할 때 제가 async 테스트를 도와드릴 수 있습니다

# ❌ BAD: 기술을 언급했지만 skill이 그 기술 전용이 아님
description: test가 setTimeout/sleep을 사용하고 불안정할 때 사용합니다

# ✅ GOOD: 트리거 조건으로 끝맺음, 문제를 설명, 워크플로우 없음
description: test에 race condition이나 타이밍 의존성이 있거나, 통과/실패가 일관되지 않을 때 사용합니다

# ✅ GOOD: 기술 종속 skill에 명시적 트리거
description: React Router를 사용하며 인증 리다이렉트를 다룰 때 사용합니다
```

### 2. 키워드 커버리지

agent가 검색할 만한 단어들을 사용:
- 에러 메시지: "Hook timed out", "ENOTEMPTY", "race condition"
- 증상: "flaky", "hanging", "zombie", "pollution"
- 동의어: "timeout/hang/freeze", "cleanup/teardown/afterEach"
- 도구: 실제 명령어, 라이브러리 이름, 파일 타입

### 3. 서술적 네이밍

**능동태, 동사 우선 사용:**
- ✅ `creating-skills` (X: `skill-creation`)
- ✅ `condition-based-waiting` (X: `async-test-helpers`)

### 4. 토큰 효율성 (중요)

**문제:** 세션 시작 시 주입되는 skill은 모든 대화에 로드되고, 필요할 때 로드되는 `SKILL.md`도 일단 로드되면 모든 토큰이 대화 기록과 context를 두고 경쟁합니다. compaction 후 Claude Code는 호출된 각 skill을 20,000자에서 잘라 다시 붙입니다. 잘린 뒤쪽 내용은 agent가 파일을 다시 읽지 않는 한 context에서 사라집니다.

**크기 제한:**
- **매 세션 / bootstrap skill:** `<500 words`를 목표로 하세요 (`wc -w path/to/skill/SKILL.md`) — 모든 대화에 로드되므로 한 줄 한 줄이 세션마다 비용을 치릅니다.
- **필요할 때 로드되는 `SKILL.md` 파일:** 20,000바이트 미만으로 유지하세요 (`wc -c path/to/skill/SKILL.md`). upstream Superpowers 저장소(obra/superpowers)에서는 `tests/skill-size/test-skill-size.sh`가 모든 skill에 이 상한을 강제합니다.
- 분량이 큰 참조 자료나 조건부 워크플로우는 `references/`로 옮겨, agent가 그것이 필요한 단계에서만 디스크에서 새로 읽게 하세요.
- agent가 듣지 않으면 모르거나 하지 않을 내용만 쓰세요.

**기법:**

**디테일은 도구 help로 옮기기:**
```bash
# ❌ BAD: 모든 플래그를 SKILL.md에 기록
search-conversations는 --text, --both, --after DATE, --before DATE, --limit N을 지원합니다

# ✅ GOOD: --help 참조
search-conversations는 여러 모드와 필터를 지원합니다. 자세한 내용은 --help를 실행하세요.
```

**상호 참조 사용:**
```markdown
# ❌ BAD: 워크플로우 디테일 반복
검색할 때는 템플릿과 함께 subagent를 dispatch하고...
[반복된 지시 20줄]

# ✅ GOOD: 다른 skill 참조
항상 subagent를 사용하세요 (context 50-100배 절감). REQUIRED: workflow에는 [other-skill-name]을 사용하세요.
```

**예시 압축:**
```markdown
# ❌ BAD: 장황한 예시 (42단어)
your human partner: "예전에 React Router에서 인증 에러를 어떻게 처리했었죠?"
You: React Router 인증 패턴에 대해 과거 대화를 검색하겠습니다.
[검색어와 함께 subagent dispatch: "React Router authentication error handling 401"]

# ✅ GOOD: 최소화된 예시 (20단어)
Partner: "React Router에서 인증 에러를 어떻게 처리했죠?"
You: 검색 중입니다...
[subagent dispatch → 종합]
```

**중복 제거:**
- 상호 참조된 skill에 있는 내용 반복 금지
- 명령어로 자명한 것을 설명하지 말 것
- 같은 패턴의 여러 예시를 포함하지 말 것

**검증:**
```bash
# 매 세션 / bootstrap skill: 500단어 미만 목표
wc -w path/to/bootstrap-skill/SKILL.md

# 모든 SKILL.md는 20,000바이트 미만 유지
wc -c path/to/skill/SKILL.md

# upstream Superpowers 저장소(obra/superpowers) checkout 안에서 작업할 때:
bash tests/skill-size/test-skill-size.sh
```

**무엇을 하는지, 또는 핵심 통찰로 명명:**
- ✅ `condition-based-waiting` > `async-test-helpers`
- ✅ `using-skills` (X: `skill-usage`)
- ✅ `flatten-with-flags` > `data-structure-refactoring`
- ✅ `root-cause-tracing` > `debugging-techniques`

**Gerund(-ing)는 프로세스에 적합:**
- `creating-skills`, `testing-skills`, `debugging-with-logs`
- 능동적, 당신이 취하는 동작을 묘사

### 5. 다른 skill 상호 참조

**다른 skill을 참조하는 문서를 작성할 때:**

skill 이름만 사용하고, 명시적 요구 표시를 함께 적습니다:
- ✅ Good: `**REQUIRED SUB-SKILL:** Use suberpower:test-driven-development`
- ✅ Good: `**REQUIRED BACKGROUND:** You MUST understand suberpower:systematic-debugging`
- ❌ Bad: `See skills/testing/test-driven-development` (필수인지 불분명)
- ❌ Bad: `@skills/testing/test-driven-development/SKILL.md` (강제 로드, context 소모)

**왜 @ 링크를 쓰지 않는가:** `@` 문법은 파일을 즉시 강제 로드해, 필요하기도 전에 200k+ context를 소비합니다.

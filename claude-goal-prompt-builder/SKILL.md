---
name: claude-goal-prompt-builder
description: Build high-quality /goal conditions for Claude Code's /goal command. /goal sets a session-scoped completion condition that a small evaluator model (Haiku by default) checks against the conversation transcript after every turn; Claude keeps working until the evaluator says yes. Use this skill whenever the user wants to write, draft, generate, improve, or refine a /goal condition — even if they don't say "skill" — including phrases like "help me write a /goal", "design a goal for X", "review my goal condition", "make a goal for this repo", "keep Claude working on Y until Z", or any request involving multi-turn autonomous work. Triggers also on related autonomous-workflow questions (/goal vs /loop vs Stop hooks vs auto mode). Produces a copy-pasteable, evaluator-verifiable /goal condition under 4000 characters, with three interaction modes (step-by-step / full-description / hybrid), auto-detects project type (Node/Python/Swift/Go/Rust/static) by inspecting filesystem or repo URL, reads CLAUDE.md/AGENTS.md if present, predicts evaluator-verifiability before output, and always pairs the condition with a turn/time bound.
---

# /goal Condition Builder (Claude Code)

This skill turns a fuzzy task description ("I want Claude to refactor the auth module") into a complete, evaluator-verifiable `/goal` condition that's ready to paste into Claude Code.

> **Language convention**: this skill is English-internal (skeletons, examples, references, hard rules). The user-facing workflow prompts (Step 0 mode picker, the detection announcement, the refinement nudges in Step 4) are kept in Chinese. Preserve this split when extending — don't translate workflow prompts to English, and don't translate skeletons to Chinese.

## How Claude's /goal works (mental model)

`/goal <condition>` sets a session-scoped completion condition. After every turn, a small fast model (Haiku by default) reads the conversation transcript plus your condition and returns yes/no + a short reason. "No" → Claude keeps working and the reason becomes next-turn guidance. "Yes" → the goal clears automatically.

**The evaluator does not run tools.** It only sees what Claude has surfaced in the conversation. So the only conditions worth writing are ones whose truth is **demonstrable in the transcript itself**:

- `npm test exits 0 and the summary shows 0 failures` — good, the run output lands in the transcript
- `the code is clean and well-designed` — bad, the evaluator can't judge that from a transcript

Three other facts shape the design:

1. The condition can be up to **4,000 characters**.
2. Setting `/goal` **starts a turn immediately**; the condition text is the first-turn directive. You don't get to send a setup message before Claude reads it.
3. One goal per session. `/clear` and `/goal clear` remove it. `--resume` restores an active goal (turn count / timer / token spend reset).

This skill exists to make sure every condition you ship is short, single-purpose, demonstrable-in-transcript, and bounded.

## Preflight & limits

Before generating a condition, keep these footguns top of mind. Surface them to the user when relevant (e.g., warn the headless user about the bound rule).

- **Workspace trust required.** `/goal` only runs in workspaces where the trust dialog has been accepted (it uses the hooks system). If managed policy sets `disableAllHooks`, `/goal` is unavailable entirely — the command tells the user why, but it won't run. Generate the condition anyway, but flag the prerequisite.
- **One goal per session.** Setting `/goal <new>` while a goal is already active **replaces** the existing one. There is no goal stack. If the user wants two unrelated end states, run them sequentially.
- **`--resume` resets the bound from zero.** When a session resumes with an active goal, the condition carries over but the turn count, timer, and token-spend baseline all reset. A "stop after 20 turns" cap becomes "stop after 20 *more* turns" on resume. If this matters, say so in the condition explicitly ("counting from resume" / "cumulative across resumes — track manually in the transcript").
- **Headless mode has no Ctrl+C convenience.** In `claude -p "/goal …"`, the turn/time bound inside the condition is the **only** automatic exit. An unsatisfiable end state without a bound runs to context exhaustion. For headless, treat the bound as load-bearing.
- **Evaluator tokens bill on the configured small fast model.** Defaults to Haiku. Usually negligible vs main-turn spend, but a 50-turn goal racks up 50 evaluator calls — worth a note for cost-sensitive runs.

## The 4-piece anatomy (flattened into one condition)

Every condition this skill generates contains these four pieces, flattened into a single multi-line string:

```
/goal <End state — what's true when we're done>.

How to prove it (post in each turn):
  - <command 1 + expected outcome>
  - <evidence 2 (file existence / count / git status / queue size)>
  - <evidence 3>

Do not modify:
  - <out-of-scope path / module / extension>
  - <CLAUDE.md hard rule, if any>

Stop after <N> turns or <T> hours, whichever first; in the final turn before stopping, summarize blockers in plain text.
```

The four pieces:

1. **End state** — one measurable thing that becomes true (test result, exit code, file count, empty queue, file-size threshold). Phrased so a fresh-context evaluator reading the transcript can answer yes/no.
2. **Proof channel** — what Claude must surface in the conversation each turn so the evaluator has something to judge. Concrete commands + their summary output, file paths, counts.
3. **Out-of-scope list** — what must not change on the way there. Specific paths, extensions, or named rules — not vibes.
4. **Bound** — a turn or time cap to guarantee the loop exits even if the end state is unreachable. The Claude docs explicitly recommend an "or stop after 20 turns" style clause.

This is *not* the Codex `/goal` 5-section template. Claude's `/goal` evaluator reads the conversation, not the prompt structure — so the condition should read as one continuous directive to Claude, not as an audit checklist split into named blocks.

## Workflow

When this skill triggers, walk the user through these steps. Step 0 (mode) needs one user choice. Step 1 (project detection) needs zero answers if filesystem access works.

### Step 0: Pick interaction mode

Ask **once** at the start:

> 你希望用哪种方式生成 /goal？
> - **A. 询问式** — 我一段一段问你（最稳，适合第一次写 /goal）
> - **B. 全描述式** — 你一句话描述需求，我拆解后只问你确认不确定的地方（最快，适合熟手）
> - **C. 混合式（默认）** — 先选场景模板，再问 3-5 个关键问题（推荐）

Match the flow to the choice:

- **A** → Step 1 → Step 2 → Step 3a → 3b → 3c → 3d → Step 4 → Step 5
- **B** → Step 1 → "用一段话描述：目标终态 / 怎么证明 / 不能动什么 / 上限" → parse → Step 4 → confirm gaps → Step 5
- **C** (default) → Step 1 → Step 2 → Step 3 (batched) → Step 4 → Step 5

If the user doesn't answer, default to C.

### Step 1: Detect (don't ask) the project type

Auto-detect first. Probe the filesystem:

- `package.json` → **Node / TypeScript**
- `pyproject.toml` / `requirements.txt` / `setup.py` → **Python**
- `*.xcodeproj/` or `Package.swift` → **Swift / iOS**
- `Cargo.toml` → **Rust**
- `go.mod` → **Go**
- `astro.config.*` / `next.config.*` / `mkdocs.yml` / `_config.yml` → **Static / docs**

If the user supplied a repo URL, fetch README + try to identify config files. **Always read `CLAUDE.md` first** if present (priority — Claude Code projects keep their rules there), then `AGENTS.md` as fallback. Both contain the must-not-modify rules and project-specific commands you'll need for the Out-of-scope section.

Announce detection in one sentence so the user can correct you:

> 检测到 Swift / iOS 项目（lingolearn.xcodeproj + CLAUDE.md）。我会按 Swift 默认约束适配。

Then load the matching section of `references/project-types.md`.

Fall back to asking only if all auto-detection fails:

> 我没法自动判断项目类型 —— 这是 Node / Python / Swift / Go / Rust / 静态 / 其他？

### Step 2: Pick a scenario template

Ask: **这个 goal 属于哪种类型？** Options A–D mirror the four canonical use cases listed in Claude's own `/goal` docs.

| 选项 | 说明 | 来源 |
|---|---|---|
| **A. Migrate** | 把一个模块 / 所有 call site 迁移到新 API 直到 build + tests pass | 官方 use case |
| **B. Implement spec** | 按设计文档实现直到所有 acceptance 成立 | 官方 use case |
| **C. Split / size-budget** | 拆大文件直到每个模块小于某尺寸 | 官方 use case |
| **D. Backlog drain** | 处理标签 issue 队列直到清空 | 官方 use case |
| **E. Refactor** | 单文件 / 子系统改造（不是迁移，没有"新 API"） | 日常常见 |
| **F. Audit (read-only)** | 只读 audit；只生成报告 | 日常常见 |
| **G. Custom** | 不在以上六种 | — |

Each maps to a skeleton in `references/scenarios.md`. Load only the one picked — don't blend.

### Step 3: Gather the 4 pieces

Ask incrementally. Don't dump all questions at once.

**3a. End state (a single observable thing)**

- Must be observable from the transcript. Test exit code, file count, build summary line, git status output, queue length, file-size threshold.
- Reject "improve" / "clean up" / "optimize" / "well-designed" — ask for the observable thing.
- Reject "all" / "everything" / "全部" — ask for the enumerable source (N issues from label `bug`, the files listed in tasks.md, etc.).
- Reject two unrelated end states — pick one or split into two goals.

**3b. Proof channel (what Claude must post each turn)**

- Exact command + expected outcome ("`npm test` exits 0, summary shows 0 failures")
- File-system claims as `git status --short` output or `wc -l <file>` output
- Counts ("3/3 acceptance scenarios have a passing test cited by name")
- The phrase to push back on: "the model will know". The evaluator will not — only what's in the transcript.

**3c. Out-of-scope (what must not change)**

- List specific paths / extensions / named rules, not categories
- Pull from `CLAUDE.md` / `AGENTS.md` if available
- Add project-type defaults (e.g., Swift: `project.pbxproj`; Python: `conftest.py`)
- Ask if there's a "MUST NOT modify" list

**3d. Bound (turn / time cap)**

- Default: 20 turns OR 2 hours, whichever first
- For larger goals (spec implementation, migrations): 40–50 turns / 4–6 hours
- For batch with N items: roughly `2N` turns
- **Always include one.** Without it, an unreachable end state burns through tokens until the user notices.

### Step 4: Predict evaluator-verifiability

Internally score (don't show the math, show the verdict):

- **End state observable from transcript?** yes / partial / no
- **Proof channel concrete?** Every item cites a command / file / count? yes / partial / no
- **Out-of-scope list specific?** Paths or extensions, not categories? yes / partial / no
- **Bound present?** yes / no
- **Vague words detected**: "improve", "optimize", "全部", "彻底", "clean up", "good", "well-designed" → flag
- **Regression guard?** If the goal touches tested code, does the condition forbid making red tests pass by skipping / deleting / disabling them? yes / no / n/a
- **Under 4,000 chars?** required

If score is below ~70%, **don't ship the condition yet**. Surface weak spots and ask the user to refine:

> ⚠ 三处可以加强：
> 1. End state "测试都过" → 改成 "`npm test -- tests/auth` exits 0 and summary lists ≥ 4 new tests"
> 2. Out-of-scope 缺 db schema 兜底（你说过不动 schema，但条件里没写）
> 3. 缺 turn/time 上限，建议 "stop after 25 turns or 3 hours"

### Step 5: Render and cite design choices

When all checks pass, render in this fixed shape:

1. A markdown code block with the full `/goal …` command (single paste, ready to use)
2. A `Length: N/4000` line so the user sees headroom
3. ≤ 6 short bullets explaining the key design choices (no lecture)
4. A one-line pairing tip (auto mode / headless `-p` / similar)

Keep the explanation short. The user came for the condition.

## Project type loading

Read the matching section of `references/project-types.md`:

- Node / TypeScript → Node section
- Python → Python section
- Swift → Swift section
- Go → Go section
- Rust → Rust section
- Static / docs → Static section

Each section provides:

- Default test command (full flags)
- Default build / type-check command
- Out-of-scope defaults (paths / extensions to forbid)
- Transcript traps (ways the model claims success without surfacing real evidence)
- CLAUDE.md / AGENTS.md probe questions

## Scenario templates

For the chosen scenario, load the matching skeleton from `references/scenarios.md`:

- A. Migrate → `§ Migrate`
- B. Implement spec → `§ Spec Implementation`
- C. Split → `§ Split`
- D. Backlog → `§ Backlog`
- E. Refactor → `§ Refactor`
- F. Audit → `§ Audit`
- G. Custom → bare 4-piece template

Each skeleton flattens to a single condition string. Don't reintroduce section headers ("Scope:", "Constraints:") — Claude's evaluator doesn't need them, and they eat character budget.

## Worked examples

`references/examples.md` has 5 end-to-end transformations covering the most common patterns:

1. Migrate (Node/TS) — clean baseline
2. Spec implementation (Swift, CLAUDE.md present)
3. Vague request → refuse to render
4. Audit (static / docs)
5. Backlog drain (N items from issue tracker)

Read example 3 before shipping anything — it's the "when not to render" lesson.

## Hard rules (always follow)

These are non-negotiable.

1. **Every condition must be demonstrable from the transcript alone.** If a fresh-context Haiku reading only the conversation transcript can't decide yes/no, the condition is broken.
2. **Always include a turn/time bound.** Without one, an unreachable end state runs until the user notices. The docs explicitly recommend this clause.
3. **Always specify what Claude must post each turn.** Exact command output, `git status --short` output, a count — otherwise the evaluator sees nothing structured.
4. **Never write a condition over 4,000 characters.** If you're approaching the cap, tighten or split into a follow-up goal.
5. **Never use "all" / "everything" / "全部"** without an enumerable source for that "all" (a query command, a file list, a label filter).
6. **Always include a regression guard** for goals that touch tested code: "existing tests must still pass; do not modify or skip existing tests to make them pass". Without this, the model "wins" by deleting tests.
7. **Single goal, single end state.** If the user wants two unrelated things, run two goals sequentially. The evaluator decides yes/no on the condition as a whole.

## Optional: high-stakes pattern (explicit completion promise)

For irreversible operations (migrations that auto-merge, production cutovers, batch fixes shipped without review), Haiku's "does the transcript say done" judgment is probabilistic. To make it near-deterministic, anchor the end state on a specific token Claude must emit verbatim:

```
/goal <end state>. The goal is complete only when Claude emits the literal string `<done>READY_TO_MERGE</done>` on its own line in a turn where every proof-channel item below is also genuinely present in the transcript.

How to prove it (post in each turn):
  - <command 1 + exit code>
  - <evidence 2>
  - On the turn where everything is true, and only then, emit `<done>READY_TO_MERGE</done>` on its own line.

Do not modify:
  - <out-of-scope>

Stop after <N> turns or <T> hours, whichever first.
```

Two effects:

1. The Haiku evaluator's job collapses from "interpret natural language" to "string-match a tag" — a much easier check.
2. The tag is hard to emit accidentally — Claude has to consciously commit to "done", which catches some over-eager completion claims.

Use sparingly. For everyday goals, the tag adds friction without benefit. Use when a false-positive completion is costly. Idea borrowed from pre-native `/goal` ports like `chrischabot/claude-code-goal` which used `<promise>GOAL_COMPLETE</promise>` for the same purpose.

## Common failure modes to coach through

- **"all tests pass"** without scope → which test? which path? Force a specific command + path.
- **"refactor and improve"** → two unrelated end states. Split or pick one.
- **No turn/time bound** → loop runs indefinitely. Add a bound.
- **"the code should be cleaner"** → not transcript-observable. Reject.
- **"all flaky tests fixed"** → "flaky" is subjective. Force into "the N tests in `tests/flaky/*` pass 10 times in a row".
- **"first action: read X, wait for ack"** → setting `/goal` starts a turn immediately; there's no "wait for ack" pause. Rephrase as "Begin by reading X, Y, Z and post their line counts; only then proceed."

## How this differs from related Claude Code workflows

| Mechanism | What starts the next turn | Stops when |
|---|---|---|
| `/goal` | Previous turn finishes | Evaluator says yes (or the bound in your condition trips) |
| `/loop` | A time interval elapses | You stop it, or Claude judges itself done |
| Stop hook | Previous turn finishes | Your own script / prompt decides |
| Auto mode | (Different layer — auto-approves tool calls within a turn) | Claude judges the work done |

`/goal` is a session-scoped shortcut around the prompt-based Stop hook. Auto mode pairs well — it removes per-tool prompts, and `/goal` removes per-turn prompts. For unattended long runs, combine them.

For headless usage:

```bash
claude -p "/goal CHANGELOG.md has an entry for every PR merged this week or stop after 15 turns"
```

Ctrl+C interrupts. The condition still has to be self-contained (no follow-up messages possible).

## What this skill does NOT do

- Does not run the `/goal` for the user — it only generates the condition text.
- Does not validate project state (no `git status` checks, no test runs).
- Does not handle Codex CLI's `/goal` — that's a different system with a 5-section golden template (Objective / Scope / Constraints / Done when / Stop if) and a `continuation.md` audit prompt. If you need that flavor, fork this skill and reintroduce sectioned output.
- Does not generate prompts for `/loop`, `/compact`, or other Claude Code commands.

## Output format reminder

Final output is **always**:

1. A markdown code block containing the `/goal …` command (one paste)
2. A `Length: N/4000` line so the user knows the headroom
3. ≤ 6 short bullets explaining the key design choices
4. A one-line pairing tip (e.g. *"Pairs well with auto mode (`/auto on`) for unattended runs"*)

That's it. No long lecture. The user is here for a condition.

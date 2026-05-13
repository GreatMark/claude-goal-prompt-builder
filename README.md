# claude-goal-prompt-builder

> **A Claude Skill for writing high-quality `/goal` conditions for Claude Code that an evaluator can actually verify.**

[简体中文](./README_CN.md) · English

---

Claude Code's [`/goal` command](https://code.claude.com/docs/en/goal) sets a session-scoped completion condition. After every turn, a small fast model (Haiku by default) reads the conversation transcript plus your condition and decides yes/no. Claude keeps working until the evaluator says yes — useful for migrations, design-doc implementations, file-size budgets, and queue drains that span many turns.

But it has one ugly failure mode: write the condition vaguely, and the evaluator can never definitively say yes — so Claude burns through your turn budget and exits without finishing, or worse, the evaluator decides yes against a sloppy proof channel and you wake up to half-done work.

This skill makes that failure mode hard to hit. It walks Claude (or you) through a **4-piece anatomy** (end state / proof channel / out-of-scope / bound), flattened into a single `/goal` condition under 4,000 characters, auto-detects your project type, reads your `CLAUDE.md` / `AGENTS.md`, and predicts evaluator-verifiability *before* you set the goal.

> This is a Claude-`/goal` refactor of [`win4r/goal-prompt-builder`](https://github.com/win4r/goal-prompt-builder), which targets the differently-architected Codex `/goal` (5-section template, `continuation.md` audit prompt, token budget). See [Differences from the Codex version](#differences-from-the-codex-version).

---

## TL;DR

```bash
# Install (one-time)
curl -L -o /tmp/claude-goal-prompt-builder.skill \
  https://github.com/GreatMark/claude-goal-prompt-builder/raw/main/claude-goal-prompt-builder.skill
mkdir -p ~/.claude/skills && unzip -o /tmp/claude-goal-prompt-builder.skill -d ~/.claude/skills/

# Use (in any Claude Code conversation)
You: help me write a /goal for migrating the auth module from passport-jwt to jose
Claude: [skill triggers, walks you through 6 steps, outputs a paste-ready /goal condition]
```

---

## What you get

A `.skill` bundle containing:

| File | Purpose |
|---|---|
| `SKILL.md` | Mental model + 6-step workflow + hard rules + optional high-stakes pattern |
| `references/project-types.md` | Defaults for Node / Python / Swift / Go / Rust / static — test commands, transcript traps, CLAUDE.md probes |
| `references/scenarios.md` | Skeletons for 7 scenarios (Migrate / Spec implementation / Split / Backlog / Refactor / Audit / Custom) flattened to single-string conditions |
| `references/examples.md` | 5 worked input→output transformations |

---

## Why this exists

Claude's `/goal` evaluator (Haiku by default) reads the **conversation transcript**, not the prompt structure. It does not run tools. So the only conditions worth writing are ones whose truth is **demonstrable in the transcript itself**:

- `npm test exits 0 and the summary shows 0 failures` — good, the run output lands in the transcript
- `the code is clean and well-designed` — bad, the evaluator can't judge that from a transcript

Most users write conditions like:

```
/goal Fix all the flaky tests and clean up the codebase
```

The evaluator can't decide yes/no on "all" or "clean up" — so it either keeps Claude running forever (no bound), or it greenlights a wishy-washy proof of "tests passed" (which can mean "I deleted the failing test"). Either way, you lose.

This skill exists to make sure every `/goal` you generate has the structure the evaluator can actually verify.

---

## What the skill does

When triggered, Claude walks 6 steps:

1. **Pick interaction mode** — step-by-step, full-description, or hybrid (default)
2. **Auto-detect project type** — inspects filesystem (`package.json`, `Cargo.toml`, `*.xcodeproj`, etc.) or fetches repo URL. Reads `CLAUDE.md` / `AGENTS.md` if present.
3. **Pick scenario template** — 7 templates (A–D mirror the four canonical use cases in Claude's docs: Migrate / Spec implementation / Split / Backlog; E–G cover Refactor / Audit / Custom)
4. **Gather 4 pieces** — End state / Proof channel / Out-of-scope / Bound
5. **Predict evaluator-verifiability** — internal scoring; refuses to render if any piece is too vague
6. **Render** — copy-pasteable `/goal` condition (< 4,000 chars) + brief design rationale + auto/headless pairing tip

Output looks like:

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

---

## Installation

### Option 1: One-line install

```bash
curl -L -o /tmp/claude-goal-prompt-builder.skill \
  https://github.com/GreatMark/claude-goal-prompt-builder/raw/main/claude-goal-prompt-builder.skill
mkdir -p ~/.claude/skills
unzip -o /tmp/claude-goal-prompt-builder.skill -d ~/.claude/skills/
rm /tmp/claude-goal-prompt-builder.skill
```

### Option 2: Clone and link

```bash
git clone https://github.com/GreatMark/claude-goal-prompt-builder.git
ln -s "$(pwd)/claude-goal-prompt-builder/claude-goal-prompt-builder" \
  ~/.claude/skills/claude-goal-prompt-builder
```

### Option 3: Manual copy

```bash
git clone https://github.com/GreatMark/claude-goal-prompt-builder.git
cp -r claude-goal-prompt-builder/claude-goal-prompt-builder ~/.claude/skills/
```

---

## Usage examples

### Trigger phrases

Any of these triggers the skill:

- "help me write a /goal for refactoring the auth module"
- "design a /goal that keeps Claude working on the migration until tests pass"
- "review this /goal condition I wrote — is it evaluator-friendly?"
- "make a /goal for draining the bug queue"
- "/goal vs /loop vs Stop hook — which should I use here?"

### Sample interaction

```
You: I want a /goal to migrate src/auth/* from passport-jwt to jose.

Claude: [Step 0: mode picker]
你希望用哪种方式生成 /goal？
- A. 询问式
- B. 全描述式
- C. 混合式（默认）

You: C

Claude: [Step 1: project detection]
检测到 Node/TypeScript 项目（package.json + AGENTS.md，conventional-commits）。

[Step 2: scenario]
看起来是 Migrate（A）。确认？

You: yes

Claude: [Step 3a: end state]
端到端测试通过就算完成 — 给我精确的测试命令？

You: npm test -- tests/auth

Claude: [Step 3b–3d batched]
确认几件事：
- Out of scope: db schema, migrations/, anything outside src/auth/?
- Bound: 30 turns or 4 hours OK?

You: yes both

Claude: [Step 5: render]

/goal Every call site of `passport-jwt` under src/auth/ is migrated to `jose`, and `npm test -- tests/auth` exits 0 with zero failures and zero skips.

How to prove it (post in each turn):
  - `git grep -n 'passport-jwt' -- 'src/auth/*'` should output nothing.
  - `npm test -- tests/auth` exit code, plus the final summary line.
  - `npx tsc --noEmit` exit code, plus the final summary line.
  - `git status --short` so the changed-files list is visible.

Do not modify:
  - db schema, migrations/, anything outside src/auth/ or tests/auth/.
  - existing tests beyond updating imports / types for the new API; no `.skip` / `.todo`.
  - package.json `dependencies` beyond removing `passport-jwt` and adding `jose`.

Stop after 30 turns or 4 hours, whichever first. In the final turn before stopping, paste `git diff --stat` and a one-paragraph blocker summary.

Length: ~870 / 4000.

Pairs with: auto mode (`/auto on`) for unattended runs.

Key design choices:
- `git grep` for the old import name is the cleanest evaluator-visible "every call site migrated" proof
- Out-of-scope explicitly names db / migrations
- "package.json `dependencies` beyond removing X and adding Y" encodes the intent precisely
- 30-turn cap ≈ one turn per call site + retry headroom
```

---

## Differences from the Codex version

This skill is a refactor of [`win4r/goal-prompt-builder`](https://github.com/win4r/goal-prompt-builder), which targets OpenAI Codex CLI's `/goal`. Both commands share a name but are very different systems.

| | Codex `/goal` (original repo) | Claude `/goal` (this repo) |
|---|---|---|
| Output shape | 5-section structured document (Objective / Scope / Constraints / Done when / Stop if) | Single multi-line condition string, < 4,000 chars |
| Evaluation mechanism | `continuation.md` audit prompt → prompt-to-artifact checklist | Haiku reads conversation transcript → yes/no |
| Soft-stop | `Use a token budget of N tokens for this goal` | `Stop after N turns or T hours` clause inside the condition |
| Friendliness metric | audit-friendliness | evaluator-verifiability (can a fresh-context Haiku reading only the transcript decide yes/no?) |
| First-action pattern | `First action: read X. Wait for ack.` | `On turn 1, read X and post counts.` (no ack possible — setting `/goal` starts a turn immediately) |
| Project rules source | AGENTS.md priority | CLAUDE.md priority, AGENTS.md fallback |
| Bonus optional pattern | n/a | High-stakes mode: explicit completion-promise token (e.g., `<done>READY_TO_MERGE</done>`) for irreversible operations |

If you need the Codex version, use the original repo. If you're on Claude Code, use this one.

---

## Hard rules baked into the skill

These are non-negotiable — the skill refuses to render conditions that violate them:

1. **Every condition must be demonstrable from the transcript alone.** If a fresh-context Haiku reading only the conversation transcript can't decide yes/no, the condition is broken.
2. **Always include a turn/time bound.** Without one, an unreachable end state runs until the user notices.
3. **Always specify what Claude must post each turn.** Otherwise the evaluator sees nothing structured.
4. **Never write a condition over 4,000 characters.**
5. **Never use "all" / "everything" / "全部"** without an enumerable source.
6. **Always include a regression guard** for goals that touch tested code.
7. **Single goal, single end state.** Run two goals sequentially if needed.

---

## Credits

- Original [`win4r/goal-prompt-builder`](https://github.com/win4r/goal-prompt-builder) — the Codex-targeted predecessor whose architecture and prompt-engineering patterns this skill builds on.
- Pre-native `/goal` ports like [`chrischabot/claude-code-goal`](https://github.com/chrischabot/claude-code-goal) — the explicit-completion-promise pattern used in the optional high-stakes mode is borrowed from that line of work.
- [Claude Code `/goal` docs](https://code.claude.com/docs/en/goal) — the canonical mechanics.

---

## License

MIT. See [LICENSE](./LICENSE). Derivative of `win4r/goal-prompt-builder` (also MIT); the original copyright notice is preserved.

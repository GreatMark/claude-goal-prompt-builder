# Worked Examples (Claude /goal)

End-to-end transformations: vague user input → final `/goal` condition. Each example shows the interview pass, the final condition, length, and the design rationale. All conditions stay under 4,000 characters; the cap matters because anything longer gets rejected.

---

## Example 1: Migrate (Node/TS)

### User's initial request

> "Help me write a goal to migrate the auth middleware from passport-jwt to jose."

### Interview

- **Skill**: Node/TS, right? Got a CLAUDE.md or AGENTS.md?
- **User**: Yes Node/TS, has AGENTS.md, conventional-commits.
- **Skill**: Scope? Which paths?
- **User**: `src/auth/*` and `tests/auth/*`. Don't touch db schema.
- **Skill**: Test command + does it pass before we start?
- **User**: `npm test -- tests/auth`. Currently green.

### Final `/goal`

```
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
```

**Length: ~870 / 4000 — plenty of headroom.**

**Pairs with**: auto mode (`/auto on`) for unattended runs.

**Key design choices**:

- `git grep` for the old import name is the cleanest evaluator-visible "every call site migrated" proof
- Out-of-scope explicitly names db / migrations because the user flagged them
- "package.json `dependencies` beyond removing X and adding Y" encodes the user's intent precisely without forbidding the one required edit
- 30-turn cap ≈ one turn per call site + retry headroom

---

## Example 2: Spec implementation (Swift, CLAUDE.md present)

### User's initial request

> "I have an OpenSpec change for smart-sort of favorites; I want Claude to implement it via /goal."

### Interview

- **Skill**: Swift + Xcode? CLAUDE.md exists?
- **User**: Yes, Xcode 26 beta, Swift Testing. CLAUDE.md hard rules: no pbxproj edits, MainActor default, no SwiftPM additions, no network.
- **Skill**: Spec path?
- **User**: `openspec/changes/add-favorites-smart-sort/`. Acceptance is in `specs/favorites-sort/spec.md` under `## ADDED Requirements` (SHALL lines).

### Final `/goal`

```
/goal Every SHALL in openspec/changes/add-favorites-smart-sort/specs/favorites-sort/spec.md has a passing Swift Testing case cited by file + test function name, AND the build command below exits 0, AND the test command below exits 0.

On turn 1 (initialization — do this before any implementation):
  - Read openspec/changes/add-favorites-smart-sort/{proposal,design,tasks}.md, openspec/changes/add-favorites-smart-sort/specs/favorites-sort/spec.md, and CLAUDE.md.
  - Post line counts plus the SHALL count and hard-rule count.
  - Proceed to implementation only after the counts are in the transcript.

How to prove it (post in each subsequent turn):
  - Coverage map: each SHALL ↔ test file + test function name (showing which are now covered).
  - `xcodebuild -project lingolearn.xcodeproj -scheme lingolearn -destination 'platform=iOS Simulator,name=iPhone 17' build` exit code + summary line.
  - `xcodebuild -project lingolearn.xcodeproj -scheme lingolearn -destination 'platform=iOS Simulator,name=iPhone 17' test -only-testing:lingolearnTests` exit code + summary line.
  - `git status --short`.

Do not modify:
  - lingolearn.xcodeproj/project.pbxproj (CLAUDE.md hard rule).
  - any file under design.md's "MUST NOT modify" section.
  - existing tests beyond adding new ones; no `@Test(.disabled())`, no XCTSkip.

Do not introduce:
  - new Swift Packages (CLAUDE.md hard rule).
  - URLSession / Network.framework calls — the app must not reach the network (CLAUDE.md hard rule).
  - `nonisolated` modifiers (SWIFT_DEFAULT_ACTOR_ISOLATION = MainActor is project-wide).

Stop after 50 turns or 6 hours, whichever first. In the final turn before stopping, list every SHALL still uncovered with the blocker.
```

**Length: ~1660 / 4000.**

**Pairs with**: auto mode for unattended runs; the build is long so each turn costs minutes.

**Key design choices**:

- End state is a per-turn-checkable predicate ("every SHALL covered + build + test pass") — Haiku can evaluate it from any turn's transcript. The first-turn read-and-count is split into an `On turn 1` block so the evaluator doesn't keep demanding fresh counts on every subsequent turn.
- Coverage map (SHALL ↔ test) each turn is the channel the Haiku evaluator uses to decide done.
- Each CLAUDE.md hard rule appears in both "do not modify" and "do not introduce" — explicit twice beats implicit once.
- iPhone 17 sim is hard-coded because the project pins Xcode 26 beta; a different sim name would silently break the run.

---

## Example 3: Vague request → refuse to render

### User's initial request

> "Make Claude clean up and optimize the whole project so it runs faster."

### Skill response

> ⚠ This one needs sharpening before I render. Three problems for the Haiku evaluator:
>
> 1. **"Whole project"** — the evaluator can't tell from a transcript whether "the whole project" was covered. Which specific subsystem or named endpoint?
> 2. **"Optimize"** — not transcript-observable. What's the measurable end state? Test runtime under X ms? Endpoint p99 under Y ms? Bundle size under Z?
> 3. **"Faster"** — needs a number. From what baseline to what target?
>
> Give me:
> - One subsystem, or one named endpoint
> - The exact benchmark command and the metric it prints
> - Start value (current) and target (numeric)

### After the user clarifies

> "Search endpoint p95 latency from 800ms to under 400ms; benchmark is `scripts/bench.sh search` which prints a p95 number."

### Lesson

For vague requests, **don't render**. Hand back specific gaps and wait. A condition you can't defend → a goal that burns hours, then either succeeds because the bar was too low or thrashes because it's unreachable. The skill's value lives here: in pushing back before rendering.

The same lesson applies to "improve", "clean up", "make better", "all the tests work", "the codebase is healthier". None of those land in the transcript as something Haiku can check.

---

## Example 4: Audit (static / docs project)

### User's initial request

> "I just inherited this Astro docs site. Have Claude write me a quick architecture audit."

### Interview

- **Skill**: Just generate docs, no code edits, right?
- **User**: Right. Three docs would be ideal: architecture overview, top user flows, "things in code but not in README".

### Final `/goal`

```
/goal Generate three new docs — docs/ARCHITECTURE.md, docs/USER_FLOWS.md, docs/UNDOCUMENTED.md — auditing this Astro site, with every claim citing a file path + line number. No source files are modified.

How to prove it (post in each turn):
  - `git status --short` — only docs/*.md should appear.
  - For each doc that's complete: `wc -l docs/<name>.md` and a list of section headings.
  - Spot-check: paste the first 3 file:line citations in the doc, then read those exact lines from the source and confirm they match.

Do not modify:
  - any file outside docs/. Specifically: no .astro / .tsx / .ts / .mdx edits, no astro.config.* / other config edits, no public/* asset edits. The only files that should appear in `git status --short` are docs/ARCHITECTURE.md, docs/USER_FLOWS.md, docs/UNDOCUMENTED.md.

Do not run:
  - `npm install`, `npm run build`, or anything that touches node_modules or generates output. This is a read-only audit.

Stop after 30 turns or 4 hours, whichever first. In the final turn before stopping, paste `git status --short` and confirm no non-docs rows.
```

**Length: ~1140 / 4000.**

**Pairs with**: leaving auto mode off — read-only audits are short, and visibility into intermediate citation work pays off.

**Key design choices**:

- The "first 3 citations" spot-check is the cleanest defense against invented line numbers — Haiku can compare cited lines vs source lines pasted into the transcript
- `git status --short` as the headline proof channel: one line, decisive, evaluator-friendly
- Forbidden file extensions are listed explicitly (`.astro`, `.tsx`, etc.) instead of vague "no source files"
- The separate "Do not run:" block closes the side-effect loophole

---

## Example 5: Backlog drain (with bounded N)

### User's initial request

> "Have Claude fix all the high-priority bugs."

### Interview

- **Skill**: How many is "all"? What's the source?
- **User**: `gh issue list -l bug -l priority/high --json number,title` returns 6 right now. They're reproducible from steps in the issue body.
- **Skill**: How does each item count as fixed?
- **User**: A regression test in `tests/bugs/` plus the fix, committed together. Test must pass.

### Final `/goal`

```
/goal Drain the 6 items returned by `gh issue list -l bug -l priority/high --json number,title`, fixing each in its own commit with a regression test in tests/bugs/. Existing tests stay green throughout.

How to prove it (post in each turn):
  - Re-run `gh issue list -l bug -l priority/high --json number,title` and post the remaining count + ids.
  - For each item just closed: issue number, commit hash, the regression test file + test name, `npm test -- tests/bugs` exit code.
  - After every batch of 3 items: `npm test` exit code + summary line.

Do not modify:
  - existing tests outside tests/bugs/.
  - items outside the queue result (don't grab issues from other labels).
  - package.json dependencies.

Stop after 14 turns or 5 hours, whichever first. In the final turn before stopping, paste the latest queue query output and a one-paragraph blocker note for any unfinished items.
```

**Length: ~860 / 4000.**

**Pairs with**: auto mode (this is the unattended-drain pattern); the headless form `claude -p "/goal …"` also works for overnight runs.

**Key design choices**:

- Re-running the same `gh issue list` query each turn produces an evaluator-visible **countdown** — cleanest "are we done yet" signal
- The query labels (`-l bug -l priority/high`) double as the closure mechanism: a "fixed" item gets a commit that closes the issue, and GitHub removes closed issues from the open-only list by default — so the countdown actually shrinks. **If the user's workflow keeps issues open but changes their label, this pattern breaks**; the countdown would never reach zero. Verify upfront which action removes the item from the same query.
- One commit per item plus a regression test in `tests/bugs/` gives a clean audit trail and clear rollback edges
- 14-turn cap ≈ 2 turns per item plus headroom for one retry on the trickiest one
- "Don't grab issues from other labels" is the scope-creep guard specific to backlog goals

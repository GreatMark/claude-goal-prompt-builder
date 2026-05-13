# Scenario Skeletons (Claude /goal)

Loaded by `goal-prompt-builder` after the user picks a scenario in Step 2. Each skeleton flattens to a single multi-line condition string under 4,000 characters. The four-piece structure inside every skeleton: **end state** → **proof channel** → **out-of-scope** → **bound**.

Pick exactly one. Don't blend.

A–D map to the four canonical use cases listed in Claude's `/goal` documentation. E–G cover day-to-day cases the docs don't enumerate.

---

## § Migrate (官方 use case #1)

### When this fits

- Move a module / every call site from API A to API B
- Existing tests cover the migration (or you'll add them in scope)
- The "done" condition is mechanical: all call sites updated + tests pass

### Skeleton

```
/goal Every call site of <old API marker, e.g. an import name or function name> under <scope path> is migrated to <new API>, and <exact test command + path> exits 0 with zero failures and zero skips.

How to prove it (post in each turn):
  - `git grep -n '<old API marker>' -- '<scope>'` should output nothing.
  - `<exact test command + path>` exit code, plus the final test-summary line (counts).
  - `<exact build / type-check command>` exit code, plus the final summary line.
  - `git status --short` so the changed-files list is visible.

Do not modify:
  - <out-of-scope paths>
  - existing tests beyond updating imports / types for the new API; do not add `.skip` / `xfail` / `#[ignore]` / `@Test(.disabled())`.
  - dependency manifests beyond removing the old API and adding the new one (no other `npm install` / `pip install` / `cargo add`).

Stop after 30 turns or 4 hours, whichever first. In the final turn before stopping, paste `git diff --stat` and a one-paragraph blocker summary.
```

### Rationale

- `git grep` for the old API marker is the cleanest evaluator-visible proof of "every call site migrated" — short, decisive, transcript-friendly
- Test-summary lines (counts) beat raw test output, which is noisy and can lose information past the model's read window
- The regression guard ("don't pass tests by skipping them") catches the #1 false-completion failure on migration goals
- 30 turns ≈ 1 turn per call site for a medium module, with retry headroom

---

## § Spec Implementation (官方 use case #2)

### When this fits

- There's a design doc / spec in-repo with explicit acceptance items (SHALL / MUST / GIVEN-WHEN-THEN)
- Each acceptance line maps 1:1 to something testable
- You want acceptance coverage, not just "feature works"

### Skeleton

```
/goal Every acceptance item in <spec path> has a passing test cited by file + test function name, AND <build command> exits 0, AND <test command> exits 0.

On turn 1 (initialization — do this before any implementation):
  - Read <spec path>, <design path>, and CLAUDE.md.
  - Post line counts, acceptance / SHALL count, and hard-rule count.
  - Proceed to implementation only after the counts are in the transcript.

How to prove it (post in each subsequent turn):
  - Coverage map: each acceptance item ↔ test file + test function name, showing which are now covered.
  - `<exact test command>` exit code + summary line.
  - `<exact build command>` exit code + summary line.
  - `git status --short`.

Do not modify:
  - any file listed in <design path>'s "MUST NOT modify" section.
  - existing tests beyond adding new ones for new acceptance items (no skip / xfail / disabled).
  - <CLAUDE.md hard rules — list explicitly>.

Stop after 50 turns or 6 hours, whichever first. In the final turn before stopping, list every acceptance item still uncovered with the blocker.
```

### Rationale

- End state is a stable, every-turn-checkable predicate ("every acceptance has a passing test + build + test pass"). Putting the first-turn read-and-count under a separate `On turn 1` block prevents the evaluator from treating the one-shot directive as a per-turn requirement and demanding fresh counts on every subsequent turn.
- Coverage map (acceptance ↔ test) each turn is the signal the Haiku evaluator uses to decide done. Without it, the evaluator can only check "did tests pass" — too coarse.
- "Read X, Y, Z and post counts" on turn 1 catches the #1 spec-implementation failure: the spec wasn't fully loaded. Counts are transcript-observable. Once posted, they live in the transcript history — no need to repeat each turn.
- Build + test as **separate** commands so a build failure is visible before tests get run.
- Each CLAUDE.md hard rule should appear in **both** "do not modify" and (if applicable) a parallel "do not introduce" — explicit twice beats implicit once.

### Variant: no in-repo spec

If the user has only a natural-language description with no in-repo doc, drop the "Begin by reading" clause and use § Refactor instead. /goal cannot bootstrap a spec for you.

---

## § Split (官方 use case #3 — size budget)

### When this fits

- A single file is too large; split into focused modules
- Per-file size budget is known (line count, byte count)
- Behavior must be preserved

### Skeleton

```
/goal Split <large file path> into focused modules so that every produced module is under <N> lines, and behavior is unchanged: <exact test command> exits 0 with the same pass count as before the split (baseline: <paste current summary line>).

How to prove it (post in each turn):
  - `wc -l <each-produced-module>` showing every file's line count.
  - Pre-split test-summary line vs current test-summary line, side by side.
  - `git diff --stat` so the size of the change is visible.

Do not modify:
  - any non-direct-caller of the original file (the split should be local + import updates only).
  - test assertion text (you may move test files to mirror the new structure, but assertion text must be unchanged).
  - dependency manifests.

Stop after 25 turns or 3 hours, whichever first. In the final turn before stopping, list any module still over <N> lines and why.
```

### Rationale

- `wc -l` is dead-simple, transcript-friendly evidence. The evaluator can count.
- Side-by-side pre vs current test-summary lines give the evaluator a structural diff to judge "behavior unchanged"
- Capping unrelated changes via "non-direct-caller untouched" prevents the model from sweeping in adjacent refactors
- The baseline summary line should be captured **before** running `/goal`, then pasted into the condition — otherwise the comparison can drift

---

## § Backlog (官方 use case #4 — issue queue drain)

### When this fits

- A labeled / filtered queue of issues or items
- N is knowable from an external command (gh issue list, ticket tracker query, a file)
- Each item has a uniform "done" condition

### Skeleton

```
/goal Drain the <N> items returned by `<exact query command, e.g. gh issue list -l bug -l priority/high --json number,title>`, closing each via <action — PR, fix, etc.>. Each item gets its own commit. Existing tests stay green throughout.

How to prove it (post in each turn):
  - Re-run the queue query and post the remaining count + ids.
  - For each item just closed: item id, commit hash, the regression / verification test file + test name, `<per-item test command>` exit code.
  - After every batch of 3 items: `<repo-wide test command>` exit code 0 plus the summary line.

Do not modify:
  - items outside the query result (don't grab issues from other labels).
  - existing tests beyond adding new ones for items just fixed.
  - <out-of-scope paths>.

Stop after <2N> turns or 6 hours, whichever first. In the final turn before stopping, paste the latest queue query output and list any unfinished items with the blocker.
```

### Rationale

- Re-running the same query each turn produces an evaluator-visible **countdown** — the cleanest "are we done yet" signal
- One commit per item gives natural rollback edges and a clean audit trail
- `2N`-turn cap reserves budget for roughly one retry on the trickiest item
- "Don't grab issues from other labels" is the scope-creep guard specific to backlog goals — without it, the model often "helps" by closing extras
- **Verify the closure mechanism actually shrinks the query.** If the user's definition of "closed" doesn't change the label filter (e.g., the action removes the issue from the result set), the countdown works. If "closed" means something the query still matches (issue stays open but is annotated, or relabeled to something the filter still catches), the countdown never reaches zero. Coach the user to choose a closure action that mechanically removes the item from the same query — otherwise add a separate proof channel item that lists item-state-after-action.

---

## § Refactor (单文件 / 子系统改造)

### When this fits

- Behavior change within an existing module, not a migration (no new API)
- Crisp "after" state (a specific function now does X)
- Tests are the proof

### Skeleton

```
/goal <objective — verb phrase, what changes>. The evidence is: <exact test command + path> exits 0 with N new tests passing (specifically: <enumerated test names or scenarios>), and `<exact type-check / build command>` exits 0.

How to prove it (post in each turn):
  - The test command's final summary line (counts).
  - The build / type-check command's exit line.
  - `git diff --stat` so the change scope is visible.

Do not modify:
  - <adjacent subsystems / specific paths>.
  - public API exported from <specific file>.
  - dependency manifests.
  - <CLAUDE.md hard rules>.

Stop after 25 turns or 3 hours, whichever first. In the final turn before stopping, paste the failing-test names (if any) and a one-paragraph status.
```

### Rationale

- Enumerated test names (not "tests pass") is what makes the end state mechanically verifiable
- `git diff --stat` is a cheap evaluator-visible signal that scope hasn't blown up sideways
- Out-of-scope public API protects refactors from accidentally breaking downstream callers — list the actual export file, not "public API" vaguely

---

## § Audit (read-only audit / archaeology)

### When this fits

- Generate report(s) about an existing codebase, or audit implementation vs spec
- No source code modification allowed
- Output is a fixed set of new docs

### Skeleton

```
/goal Generate <N> new docs at <docs/<name>.md, ...> auditing <subject>, with every claim citing a file path + line number. No source files are modified.

How to prove it (post in each turn):
  - `git status --short` — only the new doc(s) should appear.
  - For each completed doc: doc path + `wc -l` + section headings.
  - Spot-check: paste the first 3 file:line citations and confirm they match the actual lines in the source.

Do not modify:
  - any source file (only files matching `docs/<name>.md` may appear in `git status`).
  - any config / asset file.

Do not run:
  - `npm install` / `pip install` / `cargo build` / anything that mutates the environment or generates output.

Stop after 30 turns or 4 hours, whichever first. In the final turn before stopping, paste `git status --short` and confirm no non-docs rows.
```

### Rationale

- `git status --short` is the cleanest evaluator-visible proof of "didn't touch source". One line, decisive.
- The "first 3 citations" spot-check catches the most common audit failure: invented line numbers. Haiku can see if the cited lines roughly match the pasted file lines.
- "do not run anything that mutates the environment" closes the side-effect loophole — read-only audits get cheaper and safer with this clause
- Listing forbidden actions in their own block ("Do not run:") separated from forbidden files ("Do not modify:") is more legible than mixing them

---

## § Custom

If none of A–F (Migrate / Spec Implementation / Split / Backlog / Refactor / Audit) fits, use the bare 4-piece template below. Spend extra time on **End state** and **Proof channel** — those are the two pieces custom goals get wrong most often.

Bare template (no scenario specialization):

```
/goal <End state — a single observable thing>.

How to prove it (post in each turn):
  - <command 1 + expected outcome>
  - <evidence 2>
  - <evidence 3>

Do not modify:
  - <out-of-scope 1>
  - <out-of-scope 2>

Stop after <N> turns or <T> hours, whichever first.
```

Rules of thumb:

- At least 2 items in the proof channel, ideally 3
- At least 2 items in out-of-scope, ideally 3
- Always include a turn/time bound — the docs are explicit about this
- Reject vague verbs ("improve" / "optimize" / "clean up") before rendering
- Render under 4,000 characters; tighten if you go over

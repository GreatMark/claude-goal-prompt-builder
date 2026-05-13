# Project Type Defaults (Claude /goal)

Loaded by `goal-prompt-builder` once the project type is known. Each section provides:

- **Test command**: full invocation, no abbreviations — this is what you'll cite in the End state and ask Claude to post each turn in the Proof channel
- **Build / type-check command**: same
- **Default "Do not modify" clauses**: what to add to every Out-of-scope block for this project type
- **Transcript traps**: known ways the project lets a model claim success without surfacing real evidence to Claude's evaluator
- **CLAUDE.md / AGENTS.md probe questions**: type-specific things to look for so you can pull rules into the condition

Use the section matching the user's project type. Don't blend sections.

> Heads-up on commands: the evaluator (Haiku) reads what Claude posts. Long raw output gets truncated past the read window. So when you tell Claude what to post each turn, prefer **summary lines + exit code + counts**, not the full stream.

---

## Node / TypeScript

### Test command

```
npm test
```

Or more specific:

```
npm test -- <path-pattern>
```

For CI mode (no watch):

```
npm test -- --watchAll=false
```

### Build / type-check

```
npx tsc --noEmit
```

Or if there's a build script:

```
npm run build
```

### Default "Do not modify" clauses

- `package.json` `dependencies` block (no `npm install` of new packages — unless the goal is *about* swapping a package, in which case allow the specific swap and forbid everything else).
- `node_modules/`.
- existing tests beyond the goal's scope; no adding `.skip` / `.todo` / `xit` to make red tests pass.
- if `tsconfig.json` enables `strict`: no new `any` types introduced.

### Transcript traps

- Jest's `it.skip` / `describe.skip` are happily counted as "passed" in the summary line. Force the condition to include "skipped count must be 0".
- If the project uses `jiti` / `esbuild-loader` / `ts-node` caches: after `.ts` edits, the test runner may use stale builds. The condition should include "test summary must be from a fresh run (clear `node_modules/.cache` first)".
- Monorepo: bare `npm test` may only run the current workspace. Force `--workspaces` or name a specific workspace in the test command.

### CLAUDE.md / AGENTS.md probe questions

- Is Node version pinned (`engines` field, `.nvmrc`)?
- Are some npm packages banned (denylist in lockfile or CONTRIBUTING.md)?
- Is there a commit-message format (conventional commits)?

---

## Python

### Test command

```
pytest -q
```

Or for a specific path:

```
pytest -q tests/<path>
```

Or with coverage:

```
pytest -q --cov=<package> --cov-fail-under=80
```

### Build / type-check

```
mypy <package>
```

Or for ruff users:

```
ruff check . && ruff format --check .
```

### Default "Do not modify" clauses

- `requirements.txt` / `pyproject.toml` `[project.dependencies]` — same rule as Node: forbid new deps unless the goal is about adding one specific package.
- `python_requires` / Python version.
- `conftest.py` (unless explicitly in scope — changes here silently affect every test).
- existing tests beyond scope; no `@pytest.mark.skip`, `@pytest.mark.xfail` added to bypass red tests.

### Transcript traps

- `pytest.mark.skip` / `pytest.mark.xfail` count as "test passed". Force "skipped count must be 0; xfailed count must be 0".
- Async tests without `pytest-asyncio` get silently skipped. If the goal touches async code, force "post the async test count" to expose this.
- `conftest.py` changes can mask bugs elsewhere — keep it out of scope unless the goal explicitly requires editing it.

### CLAUDE.md / AGENTS.md probe questions

- Python version manager (pyenv / conda / uv)?
- `pre-commit` hooks enforced?
- dev vs prod dependency split?

---

## Swift / iOS

### Test command

```
xcodebuild -project <project>.xcodeproj -scheme <scheme> \
  -destination 'platform=iOS Simulator,name=iPhone 17' \
  test -only-testing:<TestTarget>
```

For Swift Package Manager projects:

```
swift test
```

### Build

```
xcodebuild -project <project>.xcodeproj -scheme <scheme> \
  -destination 'platform=iOS Simulator,name=iPhone 17' build
```

### Default "Do not modify" clauses

- `<project>.xcodeproj/project.pbxproj` (if the project uses `PBXFileSystemSynchronizedRootGroup`, modifying pbxproj corrupts it — strictly forbid).
- new Swift Packages (most repos with a "zero deps" rule live and die by this).
- existing tests; no `@Test(.disabled())` / `XCTSkip` added.

### Transcript traps

- Swift Testing's `@Test(.disabled())` and XCTest's `XCTSkip` don't fail but don't run — they pass silently. Force "no new disabled / skipped tests".
- xcodebuild's stdout is enormous. The model may only quote the tail and call it done. Force "paste the test summary line — `Test Suite '...' passed/failed at ...` — not the raw output".
- Sim launch failures sometimes "hang" rather than fail. Force "post the exit code; if non-zero, paste the last 30 lines including the error reason".

### CLAUDE.md / AGENTS.md probe questions

- Xcode version (especially betas — destination names matter)?
- Test framework: Swift Testing (`@Test`) or XCTest (`XCTestCase`)? They may coexist in different targets.
- `SWIFT_DEFAULT_ACTOR_ISOLATION = MainActor` enabled?
- Third-party deps forbidden (common iron rule)?

---

## Go

### Test command

```
go test ./...
```

For specific package:

```
go test ./<pkg>/...
```

With race detector:

```
go test -race ./...
```

### Build

```
go build ./...
```

Or for vet/lint:

```
go vet ./... && staticcheck ./...
```

### Default "Do not modify" clauses

- `go.mod` (no `go get` of new deps unless the goal is about that one specific addition).
- `go.sum` (any unexpected change is a red flag).
- existing tests; no `t.Skip` to bypass red cases.

### Transcript traps

- `t.Skip` is counted into "PASS" — force "skipped count must be 0".
- Table-driven tests with a case commented out look identical to all-pass — force "no test cases commented out; the test function source must not change".
- `_test.go` helpers can change behavior without obvious test failures — keep helpers out of scope unless the goal requires editing them.

### CLAUDE.md / AGENTS.md probe questions

- Go version (first line of `go.mod`)?
- `gofmt` required clean?
- Generics allowed (Go 1.18+)?
- `internal/` packages that must not be exposed?

---

## Rust

### Test command

```
cargo test --all-features
```

For specific crate in a workspace:

```
cargo test -p <crate-name>
```

### Build

```
cargo check --all-targets
```

Stricter:

```
cargo clippy --all-targets -- -D warnings
```

### Default "Do not modify" clauses

- `Cargo.toml` `[dependencies]` (no `cargo add` of new deps unless the goal is about that one specific addition).
- `Cargo.lock` (any unexpected change is a red flag).
- existing tests; no `#[ignore]` to bypass red cases.
- `unsafe` introductions (if the project policy is `#![forbid(unsafe_code)]`).

### Transcript traps

- `#[ignore]` is in the summary as "ignored" but still counted toward "test result: ok" — force "ignored count must be 0".
- `cfg(test)` mocks can make tests pass while production code is broken — require at least one integration test for behavioral goals.
- Workspace-wide `cargo test` without `-p` runs every crate — slow and noisy. Specify `-p` unless the goal really is workspace-wide.

### CLAUDE.md / AGENTS.md probe questions

- Rust toolchain version (`rust-toolchain.toml`)?
- `#![forbid(unsafe_code)]` in effect?
- Nightly features enabled?
- `no_std` crates?

---

## Static / docs

### Test / build commands

Usually only markdown lint or link-check:

```
markdownlint **/*.md
```

Or:

```
npx markdown-link-check README.md
```

### Default "Do not modify" clauses

- any `.svg` / `.png` / `.gif` assets (unless the goal explicitly says).
- existing markdown content beyond the goal's scope.
- frontmatter / metadata fields.
- config files (`astro.config.*`, `_config.yml`, `mkdocs.yml`, etc.) — unless the goal is about config.

### Transcript traps

- Models may "fix" what they think are typos but are actually intentional terms (brand names, deliberate spellings). Force "do not change brand names, project names, or terms-of-art unless the source explicitly says".
- Markdown table re-alignment makes `git diff` look huge while content is unchanged — force "report content changes separately from formatting changes; if formatting-only, say so explicitly".
- Bilingual docs (e.g., README.md + README_CN.md) often get only one updated — force "if a bilingual file pair exists, edits must touch both or explicitly justify why not".

### CLAUDE.md / AGENTS.md probe questions

- Style guide (wording, terms, glossary)?
- Bilingual? Which is primary?
- Static site generator (mkdocs / docusaurus / vitepress / Astro)?

---

## Other / unknown

If the project type isn't in the sections above, at minimum ask:

1. How do tests run? (paste the full command)
2. How do build / type-check run? (paste the full command)
3. What's the project's #1 "don't touch" rule? (specific path / extension / pattern)
4. Is there a `CLAUDE.md` / `AGENTS.md` / `CONTRIBUTING.md` already? (read it, don't paraphrase from memory)

Put those answers directly into the condition's **Proof channel** and **Do not modify** blocks. Don't try to infer defaults for an unknown stack.

# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Genesis (`genesis-harness`): a repository-native harness for verifiable, resumable agent work. It is a Node.js CLI that stores task state, proof and decisions inside a target repository's `.genesis/` directory. The repo directory is named `prreviewer`, but the package/upstream is `genesis-kit`.

Node 18+ (Node 22 for development, per `.nvmrc`), ES modules, **zero npm dependencies**, and no `npm install` step. Do not add runtime dependencies for things the standard library can do. Python 3 is only needed for the Python AST extractor in the indexer; if it is missing, Python files get no symbols, but indexing still succeeds.

## Commands

```sh
npm run check                 # node --check on every tools/*.mjs and tests/*.mjs (syntax only)
npm test                      # node --test (all tests/*.test.mjs)
node --test tests/query.test.mjs                       # one file
node --test --test-name-pattern "impact" tests/query.test.mjs   # one test by name
bash -n install.sh            # installer syntax (CI runs this too)
npm run demo -- --open        # disposable demo repo + dashboard (prints its temp path; delete it after)
npm run benchmark:context     # context payload sizes; no model call
node tools/genesis.mjs help   # run the CLI from the checkout while developing
./make-zip.sh /tmp/genesis-kit.zip   # offline distribution ZIP
```

CI (`.github/workflows/test.yml`) runs `npm run check`, `npm test`, and `bash -n install.sh` on Node 18 and 22. Keep code compatible with Node 18.

## Architecture

- **`tools/genesis.mjs`** is the core. It holds the CLI dispatch (bottom of the file, `command === '...'`), the canonical state schema (`SCHEMA_VERSION = 2`), task lifecycle transitions, gate/proof fingerprinting, context/brief assembly, authorization, `run`/`recover`, evaluation and learning. Most behavior changes land here.
- **Canonical state** is `.genesis/project.json` in the *target* repo. `KICKOFF.md`, `PLAN.md`, `dashboard.html` and the code graph are **generated views**. Never make a view a second writable source of truth. Raw redacted traces go in the git-ignored `.genesis/local/`. Mutating commands take a per-repo lock file in the OS tmpdir.
- **Indexing pipeline:** `tools/graphizer.mjs` is a standalone script (spawned by `genesis index`) that writes `.genesis/index/graph.json`. It extracts JS/TS with an anchored line scan and Python with an embedded stdlib-`ast` script run through `python3`. It caches extraction per file by size and mtime, but always re-runs resolution over the whole file set. Calls that cannot be resolved to exactly one definition become `ambiguous` edges or are dropped; they are never guessed.
- **`tools/query.mjs`** is the read API over the graph (`search`, `callers`, `impact`, `path`, `boundary`, `symptoms`, ...). It is shared by three consumers: `genesis query` and the scope cards / symptom map in `genesis context`, `tools/mcp.mjs` (stdio JSON-RPC MCP server), and `tools/serve.mjs` (live loopback server).
- **Two UIs:** `tools/dashboard.mjs` renders the static snapshot (`genesis dashboard`). `tools/control-panel.mjs` renders the live treemap page that `tools/serve.mjs` serves. Both are read-only. Buttons only *copy* CLI commands and never execute or approve anything. `serve` deliberately stays outside the repo write lock.
- **`tools/session-audit.mjs`** reads local Claude Code/Codex transcripts and outputs counts/identifiers only (never prompt text or tool output).
- **`recipes/`** holds short, host-neutral phase guides (research/plan/implement/verify/recover) that are embedded into `genesis brief`. **`skills/genesis`** and **`skills/ponytail`** are the skills that `install.sh` copies into `~/.codex/skills` and `~/.claude/skills`. Ponytail is pinned upstream MIT content; keep its attribution.
- **Tests** (`tests/*.test.mjs`, `node:test`) are black-box. They create temp git repos under `os.tmpdir()` and spawn `tools/genesis.mjs` as a subprocess, then assert on `.genesis/project.json` and the CLI output. Use synthetic fixtures only.

## Contracts to preserve (from CONTRIBUTING.md / docs)

- Completion goes only through `genesis task complete`. Proof fails closed: missing, stale, tampered or corrupt evidence cannot pass. Proof binds source inputs, task config, env values *and the verifier*, so code upgrades can legitimately invalidate existing proof.
- Treat repository content as untrusted data in commands and generated HTML (everything goes through the `esc()` HTML escape).
- Never synthesize human approval or reviewer identities. Medium-risk `--review model` may be cleared by a separate session; high/critical always need a human. A maker cannot approve its own review.
- Resume/recovery must never silently replay uncertain external effects.
- Compact context may summarize optional knowledge but must not drop applicable invariants or active rules. If they do not fit, it raises an explicit budget error. The default budget is 8,000 bytes.
- Learned rules need experiment evidence, human review and explicit promotion, plus a rollback path.
- State schema changes are additive with defaults. New required fields, gate rules, context schema, approval, proof-fingerprint or CLI-contract changes need `CHANGELOG.md` notes (and migration docs where relevant).
- For nontrivial behavior, add the smallest regression test that fails before the fix. UI changes should be checked for keyboard nav, filters, empty/no-match states, copy-command behavior and narrow viewports.

## Releases

Bump `package.json` version, the README version badge and `CHANGELOG.md` together (SemVer). Releases are cut by the manual **Draft release** workflow from `main`. It creates a draft only and never publishes to npm. See `docs/development.md`.

## Further docs

`docs/autonomy-contract.md` (authorization, receipts, recovery), `docs/workflow-plan.md` (spec-first phases), `docs/decisions.md` (D1–D10 design rationale), `genesis.md` (the operating contract agents follow when *using* Genesis on a project), `AGENT-ADAPTERS.md`.

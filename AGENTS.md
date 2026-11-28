# AGENTS.md: Harmonics Calculator

Shared instructions for any coding agent working in this repository (Claude Code, Codex or others).
`CLAUDE.md` imports this file. The operator's user-level rules also apply. If they conflict with this
file, stop and ask the operator.

## Project
A single-file HTML calculator for RF harmonics and intermodulation (IMD) products, ported from the VBA
in `harmonics_v3.xlsm` and served on GitHub Pages. Status: active. The next feature is v5 Save/Load
Scenario (`docs/superpowers/specs/2026-05-30-save-load-scenario-design.md`).

## Scope
- Work only inside this repository.
- **Edit `harmonics_calculator.html`, never `index.html`.** `sync.sh` copies `harmonics_calculator.html`
  over `index.html`, so a direct edit to `index.html` is overwritten.
- `harmonics_v3.xlsm` is the reference for the math. Do not edit it. `_extract/` is a gitignored dump of
  it.

## Toolchain (baseline 2026-11-28; recheck before relying on it)
| Item | Declared | Notes |
|---|---|---|
| Runtime | browser; Node for tests only | No build step, no dependencies, no version pin |
| Dependencies | none | |
| Tests | `node _verify/run_engine_tests.mjs` | The README expects "29 passed, 0 failed" |
| Lint / SAST | none | |
| Hooks | A locally inspected untracked `.git/hooks/pre-commit` is configured to run `./sync.sh` and stage `index.html` | Fresh clones lack it. Treat this as activation/documentation drift; inspect the hook and both HTML diffs before committing. Run sync only when authorized canonical HTML changes need propagation, preserving others' work; do not install or bypass hooks without authorization |
| CI | none | GitHub Pages deploys on push to `main` |
Use the declared tools, not whatever is first on PATH. Anything not listed is unverified.

## Workflow
- Branch from `main`. Stage explicit paths; never `git add -A` or `-a`.
- Tests first: add an engine test that fails, then make it pass.
- Commit and push only within existing task authorization; report any unpublished changes. Open a PR. The agent that did not author it reviews the exact
  head SHA. Merge only under applicable explicit operator authorization, after exact-head peer review and required checks; otherwise hand the PR to the operator. Merging to `main` publishes the site.
- Never skip hooks without operator authorization.

## Safety
- Exported result CSVs (`harmonics_results_*.csv`) are user output. Don't commit or delete them unless
  asked.
- Never commit `.env` files or credentials. Tool installs, settings or hook changes need the operator.
  Delete only by exact path.
- This repository is public. Put no local paths, machine names or private project details in tracked
  files.
- Exact paths and process identities are safeguards, not permission to delete data or stop processes. Act only within existing task authorization and preserve other agents' work.

## References
`README.md`, `docs/superpowers/specs/`, `docs/superpowers/plans/`.

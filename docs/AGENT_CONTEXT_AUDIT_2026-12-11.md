# Agent context audit — 2026-12-11

## Findings

- The repository had no root `AGENTS.md`; its root README and changelog can be large, and `CI_CD.md` is broader than the exact currently executable workflow.
- The actual workspace forbids unsafe Rust. The actual GitHub Actions workflow defines a focused set of formatting, workspace check, Clippy, package tests, and smoke-test gates.
- `tests/mock-project/CLAUDE.md` is a scoped fixture instruction, not a root project rule; it remains untouched.

## Change

- Add a short root entrypoint routing agents to the real source of truth and current CI commands.
- Add an 8 KiB budget check to the cross-platform CI matrix.
- No Rust source, protocol, tests, or generated artifacts were changed.
- Preserve the CAS/fencing/atomic-write invariants as high-signal architecture constraints.

## Evaluation

The A/B/C blind ablation has not been run. This change adds a project router and an executable context-size gate; it does not claim measured task-quality improvement.

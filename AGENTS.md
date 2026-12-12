# IDE1.0 — Agent entrypoint

## Repository truth

- Read `README.md` for the current public capability and limitation summary. Use the actual source, tests, and workflow as evidence; `CI_CD.md` is descriptive documentation and may not match every current gate.
- `Cargo.toml` and `rust-toolchain.toml` define the workspace, MSRV, and toolchain. The workspace forbids `unsafe`; do not introduce unsafe code or weaken that lint.
- Preserve the multi-agent consistency model: file/document ownership, optimistic concurrency, atomic CAS commits, fencing, and version checks must remain explicit. Do not replace them with last-write-wins behavior or mock-only guarantees.
- Treat `tests/mock-project/` fixtures and mock providers as test inputs, not proof of production behavior. Benchmark numbers are valid only with their original environment and reproducible commands.

## Before changes

- Inspect the current branch, `git status`, and relevant crate ownership. Preserve dirty/untracked files and other workers' changes.
- Read the narrowest relevant crate README, design/ADR, protocol, and tests. Do not load the entire changelog or every nested instruction file by default.
- Keep generated files and release artifacts aligned with their generators and checksums; never hand-edit generated output without updating its source.

## Verification

The GitHub Actions workflow is the executable gate. Its current checks include:

```powershell
cargo fmt -p ide-fast -p editcore -p nema-codec -p ide-agent-router -- --check
cargo check --workspace
cargo clippy -p editcore -p nema-codec -p ide-agent-router -p ide-fast --all-targets -- -D warnings
cargo test -p editcore --no-fail-fast
cargo test -p nema-codec --no-fail-fast
cargo test -p ide-agent-router --no-fail-fast
cargo test -p ide-fast --bin ide-fast --no-fail-fast -- --test-threads=1
cargo run -p ide-fast --bin ide-fast -- --smoke-test
```

Report the exact checks actually run. A successful compile, fake provider, or mock-project test does not by itself prove real multi-agent concurrency or remote MCP integration.

# AGENTS.md — docs-compiler

<!-- gen-agents-md v1 managed: begin (regenerate with scripts/gen-agents-md.py) -->
Generated 2026-12-09 from engineering-standards/estate.yml.

**What this is**: Rust, Apache-2.0. The composition CLI (L3): include-symbol (docs-symbols), witness (docs-witness), lean-check (out-of-process lean + docs-proof, sorry-guarded), island fences to static HTML via docs-core. Dedicated elan CI job runs the REQ-P2 oracle against a pinned leanprover/lean4:v4.35.0 fixture. docs-core extension program. Published 0.1.0 2026-11-11.

| Registry | |
|---|---|
| area | docs |
| status | support |
| crates.io | `docs-compiler` |
| site | https://docs-compiler.wyattau.com/ |
| docs tier | k |

**Canon**: validation ladder and invariants live in engineering-standards/
AGENTS.md; fleet rules in ~/.config/opencode/instructions/; key pattern
in the estate-keys skill. Dogfood before writing: `gh search code --owner WyattAu`.
<!-- gen-agents-md v1 managed: end -->

<!-- hand-authored: preserved on regeneration -->
## Hard rules

- (repo-specific rules; what would break if an agent ignored them?)

## Known traps

- (lessons that cost real debugging time)
<!-- end hand-authored -->

## Where the truth lives

| Concern | File |
|---|---|
| Contract, hard rules, known traps | `AGENTS.md` |
| Compiler entry point | `src/main.rs` |
| Directive handling | `src/directives.rs` |
| Fence handling | `src/fences.rs` |
| Integration acceptance tests | `tests/integration.rs` |
| Test fixtures | `test-fixtures/` |
| Security posture | `SECURITY.md` |
| Release history | `CHANGELOG.md` |

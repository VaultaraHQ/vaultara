# Vaultara Repo Brief

## Purpose and Non-Goals
**Purpose**
- Own the core runtime/workspace: host app, SDK/runtime crates, migrations, packaging tooling.
- Define shared contracts consumed by `connectors` and `credential-managers`.

**Non-goals**
- Does not own connector implementation crates.
- Does not own credential-manager implementation crates.

## Entry Points and Safe Start Commands
**Primary files/directories**
- `README.md`
- `docs/architecture.md`
- `Cargo.toml`
- `vaultara/core/`
- `connector/`, `aegira/`, `fluxus/`, `wasix/`
- `.github/workflows/ci.yml`, `.github/workflows/xtask.yml`

**Safe start commands**
```bash
cd /Users/kgadireddy/Develop/VaultaraHQ/vaultara
git status --short --branch
cargo check --workspace
```

## Cross-Repo Dependencies and Coupling Points
- `connectors` uses local path dependencies from this repo.
- `credential-managers` uses git dependencies from `VaultaraHQ/vaultara` `main`.
- `xtask` behavior in this repo drives split-repo packaging conventions.
- WIT/SDK changes must be coordinated with both split repos.

## Active Change Surface
- Current working tree has broad in-flight changes across core modules (`vaultara/`, `connector/`, `fluxus/`, `vastrix/`, `aegira/`, `wasix/`).
- Treat contract edits as cross-repo risk by default.

## Common Tasks
- Evolve shared SDK/runtime contracts.
- Validate split-repo compatibility after contract edits.
- Run UI/host flows and connector execution paths locally.
- Package with sibling repo env vars when needed.

## Pitfalls
- Contract drift between SDK/WIT and downstream implementations.
- Migration/parity issues causing startup failures.
- CI-only checks (`lint-bindgen`, feature matrix checks) missed locally.

## Verification Commands
```bash
cd /Users/kgadireddy/Develop/VaultaraHQ/vaultara

cargo check --workspace
make lint-bindgen
cargo check -p wasix-wasi -p fluxus-wasi -p aegira-wasi -p connector-wasi
cargo check -p wasix-wasi --features bindgen-tracing
cargo check -p fluxus-wasi --features bindgen-tracing
cargo check -p aegira-wasi --features bindgen-tracing
cargo check -p connector-wasi --features bindgen-tracing
```

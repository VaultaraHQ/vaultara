# Playbook: Verification Before Handoff

## Preconditions
- Edits are complete.
- CI-equivalent checks are known.

## Commands
```bash
cd /Users/kgadireddy/Develop/VaultaraHQ/vaultara
cargo check --workspace
make lint-bindgen
cargo check -p wasix-wasi -p fluxus-wasi -p aegira-wasi -p connector-wasi
```

Optional feature-matrix checks:
```bash
cargo check -p wasix-wasi --features bindgen-tracing
cargo check -p fluxus-wasi --features bindgen-tracing
cargo check -p aegira-wasi --features bindgen-tracing
cargo check -p connector-wasi --features bindgen-tracing
```

## Expected Outputs
- Command results captured.
- Any skipped checks explicitly listed.

## Abort Criteria
- Completion claimed without command evidence.

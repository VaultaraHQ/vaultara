# Playbook: Release and Packaging Flow

## Preconditions
- Release target is clear.
- Sibling repo paths are available.

## Commands
```bash
cd /Users/kgadireddy/Develop/VaultaraHQ/vaultara

VAULTARA_CONNECTORS_DIR=../connectors \
VAULTARA_CREDENTIAL_MANAGERS_DIR=../credential-managers \
cargo run -p xtask -- package --out dist
```

## Expected Outputs
- `dist/` contains packaged artifacts/metadata.
- Artifacts align with current xtask conventions.

## Abort Criteria
- Required sibling dirs are missing.
- Packaging fails or outputs incomplete artifacts.

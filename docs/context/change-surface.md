# Vaultara Cross-Repo Change Surface

## 1) SDK/WIT Contract Linkage
High-risk surfaces:
- `connector/*`
- `aegira/*`
- `fluxus/*`
- `wasix/*`

Impact:
- `connectors` and `credential-managers` can break on build/runtime behavior if these contracts move.

## 2) xtask Packaging Flow and Env Vars
Key controls:
- `xtask` in this repo is packaging source of truth.
- Sibling path env vars:
  - `VAULTARA_CONNECTORS_DIR`
  - `VAULTARA_CREDENTIAL_MANAGERS_DIR`

Impact:
- Split-repo packaging and artifact structure depends on this behavior.

## 3) CI Gate Alignment
Relevant workflows:
- `.github/workflows/ci.yml`
- `.github/workflows/xtask.yml`

Impact:
- Local `cargo check` alone is not enough for full CI parity.

## 4) Registry and Artifact Assumptions
Default assumptions:
- Extension distribution via GHCR namespace and xtask-produced metadata/artifacts.

Impact:
- Registry/manifest drift can break install/discovery flows.

## Risk Levels
- Critical: SDK/WIT signature or metadata schema changes.
- High: xtask or packaging contract changes.
- Medium: CI gate changes.
- Low: docs-only changes with no contract effects.

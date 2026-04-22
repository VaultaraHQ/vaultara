# Cross-Repo Agent Context Pack Design

- Date: 2026-04-21
- Workspace: `/Users/kgadireddy/Develop/VaultaraHQ`
- Repos in scope: `vaultara`, `connectors`, `credential-managers`
- Audience priority: agents first
- Scope profile: practical context pack

## Problem
Structured architecture context already exists in `vaultara/docs/architecture.md`, while split repos are mostly README-driven. Future tasks need fast, repeatable operational context without re-discovery.

## Goals
- Provide mandatory kickoff docs in each repo.
- Standardize a fixed repo-brief schema.
- Standardize concise command-first playbooks.
- Document high-risk change surfaces (contracts, packaging, CI, registry assumptions).

## Non-Goals
- No runtime/API/schema behavior changes.
- No replacement of product README files.
- No exhaustive architecture encyclopedia.

## Chosen Approach
- Split repo-local context packs and commit separately in each repo.
- Keep `vaultara` as the source for cross-repo coupling framing.
- Keep guidance concise and execution-focused.

## Documentation Contract
### Repo brief sections
- Purpose and non-goals
- Entry points and safe start commands
- Cross-repo dependencies/coupling points
- Active change surface
- Common tasks
- Pitfalls
- Verification commands

### Playbook sections
- Preconditions
- Commands
- Expected outputs
- Abort criteria

## Validation Checklist
1. Structure
- Required files exist in each repo-local `docs/context/` pack.
- Intra-repo markdown links resolve.

2. Accuracy
- CI command references match each repo workflow.
- Coupling references match `Cargo.toml` dependency declarations.

3. Usability
- A new task can start from repo-local `docs/context/README.md` without extra discovery.

## Maintenance Triggers
Update context docs when any of these change:
- `Cargo.toml` workspace/dependency relationships
- WIT/SDK contract surfaces
- `xtask` packaging behavior or required env vars
- CI gate command sequences
- Extension metadata assumptions

## Spec Self-Review
### Placeholder scan
- No unresolved placeholders.

### Internal consistency
- Scope, contracts, and validation steps are aligned.

### Scope check
- Limited to documentation/context scaffolding.

### Ambiguity check
- Source-of-truth policy is explicit: current working-tree context.

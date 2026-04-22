# Playbook: Task Triage

## Preconditions
- Task outcome is defined.
- You are in this repo.

## Commands
```bash
cd /Users/kgadireddy/Develop/VaultaraHQ/vaultara
git status --short --branch
rg -n "<feature-or-symbol>" .
```

## Expected Outputs
- Target module/files identified.
- Cross-repo coupling risk identified.

## Abort Criteria
- Scope cannot be bounded.
- Contract coupling likely but `change-surface.md` not reviewed.

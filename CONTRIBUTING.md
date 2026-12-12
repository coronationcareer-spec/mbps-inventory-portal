# Contributing to MBPS Inventory Portal

## Branches

- `main` is the default branch and is always deployable.
- Name branches by type: `feature/...`, `fix/...`, `docs/...`, `wip/...`, (draft work only).
- Branches are deleted automatically when their pull request merges.

## Pull requests

- Every change goes through a pull request linked to an issues (`Fixes #N`).
- We use **squash merging only**, so each PR becomes one commit on `main`.
- If GitHub shows **Update branch**, update before merging.

## Default branch renamed
`master` was renamed to `main` on 12 December 2026. Update an existing local clone with:

```bash
git branch -m master main
git fetch origin
git branch -u origin/main main
git remote set-head origin -a
```

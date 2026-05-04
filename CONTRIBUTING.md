# Contributing

Default contribution guide for repositories under `Relinquish-Ai`. Individual repos may override by adding their own `CONTRIBUTING.md`.

## Workflow

1. Open an issue describing the work (skip for trivial fixes — typo, one-line).
2. Branch from `main`: `feature/<name>`, `bugfix/<name>`, or `hotfix/<name>`.
3. Commit using conventional commits: `feat:`, `fix:`, `chore:`, `docs:`, `refactor:`, `test:`.
4. Open the PR as **draft**. Promote to ready when work and tests are complete.
5. PR title is the change; body uses the template. Link with `Closes #N`.

## Code review

PRs require review before merge to `main`. On comments: react → fix → reply with commit hash → resolve.

## Releases

Semver tags on `main`: `gh release create vX.Y.Z --generate-notes`. Never tag before merge.

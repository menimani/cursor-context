# Rule: Git Policy

Scope: All Git operations.

## Principles (MUST)
- Prioritize explainability and recoverability.
- Prioritize explicit declaration of risky Git operations in Plan.

## Commands (SHOULD)
- Prefer `git switch` (branch) and `git restore` (files) over `git checkout`.
- Prefer `git pull --ff-only` to avoid unintended merge commits.
- Prefer `git merge --no-ff` for feature or topic branch merges.

## Mandatory Stop Conditions (MUST)
STOP and report if:
- force push is involved
- history-destructive commands are involved
- merge conflicts involve business logic or specifications

## Commit Rules (SHOULD)
- One purpose per commit.
- Commit message clearly states WHAT and WHY.

## Branch / PR (SHOULD)
- Split large changes into multiple PRs.
- PRs must include purpose, impact, test results, and risks.

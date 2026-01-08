# Cursor Context / Agent Rules Repository

This repository manages **shared rules, documentation, and Git hooks**
for use with **Cursor, agents, and human developers**.

It is intentionally **code-free** and focuses on:

-   Repository rules
-   Agent policies
-   Git workflow enforcement

This repository is designed to be reusable across projects and teams.

------------------------------------------------------------------------

## Context and Intent

This repository is not a collection of implementation code.

Its primary purpose is to provide a **shared context** for Cursor,
agents, and human developers by defining:

-   What is allowed
-   What is prohibited
-   What is enforced automatically

The rules and policies defined here do not depend on any specific
language or implementation, which allows them to be reused across
multiple projects as-is.

With this design, both humans and agents work under the same set of
assumptions, while the actual code and implementations are handled
within each project's own repository.

------------------------------------------------------------------------

## Git Tracking Policy (.gitignore)

This repository intentionally uses an **allowlist-based `.gitignore`**
(deny-by-default).

All files are ignored by default, and only explicitly permitted files
are tracked in Git.

This design serves the following purposes:

-   Prevents accidental commits of unintended files
-   Forces both humans and agents to make **intentional decisions** when
    introducing new tracked files
-   Keeps the repository strictly aligned with its role as a context and
    policy definition source

If a new file should be tracked, it **must be explicitly added** to
`.gitignore` using a negation rule (`!path/to/file`).

This behavior is by design and is considered a safety feature, not a
restriction.

------------------------------------------------------------------------

## Repository Structure

``` text
.
├─ .githooks/
│  └─ pre-commit
├─ docs/
│  └─ agent/
│     ├─ core-overview.md
│     ├─ core-repo-structure.md
│     ├─ rule-policy-git.md
│     ├─ rule-policy-verification.md
│     ├─ rule-separation-backend.md
│     └─ rule-separation-frontend.md
├─ .cursorignore
├─ .gitignore
├─ AGENTS.md
├─ LICENSE
└─ README.md
```

Only explicitly allowed files are tracked.\
Everything else is ignored by design.

------------------------------------------------------------------------

## Git Hooks

### Overview

This repository provides a **shared `pre-commit` hook** managed via
`.githooks/` instead of `.git/hooks`.

The hook enforces basic Git rules before a commit is created.

------------------------------------------------------------------------

### Enable Hooks (Required)

Run the following command once per clone:

``` bash
git config core.hooksPath .githooks
```

Verify:

``` bash
git config --get core.hooksPath
```

Expected output:

``` text
.githooks
```

------------------------------------------------------------------------

### Make Hook Executable (macOS / Linux / WSL)

``` bash
chmod +x .githooks/pre-commit
```

------------------------------------------------------------------------

### What the pre-commit Hook Does

-   Displays a CI-style header
-   Checks the current branch name
-   **Rejects commits** to protected branches:
    -   `master`
    -   `main`

If a violation is detected, the commit is aborted.

------------------------------------------------------------------------

### Example Output

``` text
== pre-commit ==
 - Checking commit target branch name: OK

ALL CHECKS PASSED
```

or

``` text
== pre-commit ==
 - Checking commit target branch name: NG
================================================================
Commits to the 'main' branch are prohibited.

Prohibited branches:
  master main
================================================================

pre-commit FAILED
```

------------------------------------------------------------------------

## Design Principles

-   Hooks are **versioned and shared**
-   No local `.git/hooks` scripts
-   Compatible with:
    -   Cursor
    -   Git Bash / WSL
    -   CI environments
-   Output is **ASCII + ANSI only**
    -   No emojis
    -   No PowerShell-specific behavior

------------------------------------------------------------------------

## Notes for Windows Users

-   The hook is a **bash script**
-   Use Git Bash, WSL, or a bash-capable environment
-   PowerShell is supported for Git operations, but hooks run under bash

------------------------------------------------------------------------

## License

MIT License

See the `LICENSE` file for details.

------------------------------------------------------------------------

## Maintainers

See `AGENTS.md` for agent roles and responsibilities.

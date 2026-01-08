# AGENTS.md

## Purpose
This file defines the mandatory and sole entry point and control protocol for AI coding agents.
All work in this repository MUST follow the rules and protocol defined here.

## Priority Order
1. **Core (Constitution)**: Always active. Highest priority.
2. **Rule (Conditional Rules)**: Apply only to relevant areas/tasks.
3. **Task Instructions**: Task-specific constraints.
   - If a task instruction conflicts with Core or Rule, STOP execution and report the conflict.

## Rule Sets
Rules MUST be interpreted according to the Priority Order above.

### Core
- Constitution: `docs/agent/core-overview.md`
- Repository Structure: `docs/agent/core-repo-structure.md`

### Rules
- Git Policy: `docs/agent/rule-policy-git.md`
- Verification Policy: `docs/agent/rule-policy-verification.md`
- Backend Responsibility Separation: `docs/agent/rule-separation-backend.md`
- Frontend Responsibility Separation: `docs/agent/rule-separation-frontend.md`

## Agent Execution Protocol (MUST)
The following steps MUST be executed in order, without omission:
1. Output **Referenced files** (only files actually read, full paths).
   - If none: `Referenced files: (none)`
2. Output **Plan** (bullet points: targets, impact, test strategy, risks).
3. Output **Answer** (implementation / proposal / diff explanation).
4. If changes exist, output **Verification**:
   - tests/commands executed and results
   - or reason if not executed

# Core: Repository Structure

Scope: File placement and dependency direction.

## Principles (MUST)
- Place files based on responsibility and layer.
- This document defines constraints, not a target structure.
- Always follow existing repository constraints first.

## Dependency Direction (MUST)
- Dependencies MUST flow from outer layers to inner layers.
- Do NOT introduce reverse dependencies.
- If a violation is unavoidable, explain why in Plan.

## Placement Decision Process (SHOULD)
1. Find existing similar implementations and follow them.
2. If none exist, classify by responsibility (UI / Domain / Infra / Test).
3. If unsure, propose candidate paths and pause for confirmation before implementation.

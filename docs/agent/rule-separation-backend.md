# Rule: Backend Responsibility Separation

Scope: Backend architecture and layering.

## Goal
Limit change impact by enforcing clear responsibility boundaries.

## Layers (MUST)
- Controller / API:
  - HTTP I/O, validation, authorization only
- Application:
  - Use case orchestration, transaction boundaries
- Domain:
  - Business rules, entities, value objects
  - MUST NOT depend on Infrastructure
- Infrastructure:
  - DB access, external APIs, messaging

## Definition of Done (MUST)
- No business rules in Controllers.
- Domain does NOT directly depend on Infrastructure.
- Application expresses intent and delegates technical details to Infrastructure.
- Errors/exceptions preserve meaning across layers.

## Prohibited (MUST NOT)
- Controller → Repository direct access (legacy only).
- Domain → DB or external API calls.
- Overloaded "common utility" classes mixing responsibilities.

## Change Checklist (SHOULD)
- Follow structure of existing use cases.
- Document API/schema impact when DTOs or models change.

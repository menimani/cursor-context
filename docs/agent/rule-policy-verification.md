# Rule: Verification Policy

Scope: Verification for implementation changes.

## Principles (MUST)
- All implementation changes MUST be verifiable.
- If tests are not used, the verification approach MUST be stated in Plan.

## Definition of Done (MUST)
One of the following is required:
1. Tests are added or updated and results are confirmed.
2. Non-test verification is justified with:
   - reason
   - risk
   - alternative verification
   - future test location or plan

## Recommended Flow (SHOULD)
When tests are used:
- Red: Add a failing test.
- Green: Make the minimal change to pass.
- Refactor: Refactor.

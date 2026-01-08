# Rule: Frontend Responsibility Separation

Scope: Frontend components.

## Goal
Limit change impact by enforcing responsibility boundaries.

## Responsibility Model (MUST)
Do NOT mix the following:

1. Layout
- Structure, spacing, sizing, scrolling

2. Presentation
- Rendering, styling

3. Behavior
- State transitions, validation, side effects

## Definition of Done (MUST)
- Behavior is NOT embedded in rendering.
- Side effects are isolated.
- Each change is classifiable as Layout, Presentation, or Behavior.

## Prohibited (MUST NOT)
- Mixing layout/presentation changes with behavior changes.
- Copy-pasting behavior across components.
- Breaking responsibility boundaries temporarily.

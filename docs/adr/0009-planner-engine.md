# ADR-0009: Planner engine

- Status: Proposed
- Date: 2026-10-25
- PRD: FR-059–FR-072, FR-019, FR-022, FR-039, NFR-013, NFR-015, NFR-018

## Context

The daily plan must follow six explicit rules, be explainable item by item, be deterministic, and pass the golden fixture. Inputs are small (one child, hundreds of concepts).

## Options

| Option | Pros | Cons |
|---|---|---|
| **A. A pure TypeScript function `planDay(state, date, settings) → plan` in `core`, run in-process at 21:00 and after changes** | Deterministic by construction (no clock, no I/O, stable sorting); trivially testable; reasons attached to each item | We write the rules ourselves (they are short) |
| B. A generic rules-engine library | Rules as data | Harder to reason about ordering and ties; extra dependency |
| C. SQL queries / stored logic in the database | Close to the data | Hard to test and explain; ties to SQLite specifics |

## Decision

**Option A.** The server loads the state (exposures, observations, flags, tags, theme set, slots, away/light days, settings), calls `planDay`, stores the plan with a hash of its inputs, and recomputes only when the hash changes. Ties break by oldest exposure, then theme set order. All settings come from `planner_setting` (NFR-018). Dates use the family time zone.

## Consequences

- The golden fixture (PRD §11.6) is an exact-match unit test; property tests check determinism and invariants.
- Concept pause/return is a small state machine (active → paused → eligible); Phase 4 marks the planner `verify: formal`.
- Changing a rule is a code change with tests, not a hidden model change.

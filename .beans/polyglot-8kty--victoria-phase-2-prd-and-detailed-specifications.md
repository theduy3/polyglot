---
# polyglot-8kty
title: 'Victoria Phase 2: PRD and detailed specifications'
status: in-progress
type: task
priority: normal
tags:
    - lane:afk
    - gate:operator
    - role:claude
created_at: 2026-10-26T04:29:14Z
updated_at: 2026-10-27T00:33:28Z
parent: polyglot-f5m1
blocked_by:
    - polyglot-7nl9
---

# Phase 2 — PRD and detailed specifications (Victoria)

Deliverable: `docs/prd/` with `prd.md` and the spec files it names. Do not start until polyglot-7nl9 is completed AND holds an operator approval line. Build on the approved Phase 1 decisions only. If a Phase 1 decision changed at approval, follow the approval text.

## Mandatory structure (brief §10 Phase 2)
`prd.md` contains the 20 numbered sections listed in §10 Phase 2, in that order (vision/scope … open questions). Requirement IDs use `FR-001…` and `NFR-001…`. Include sample journeys for a typical day, a weekend, and a monthly review. Mark each item as **confirmed requirement**, **proposed feature**, or **unresolved decision**.

## Scope (must appear inside the 20 sections)
- Personas: Victoria, Mom, Dad, Korean grandparents, Vietnamese grandparents, and daycare as context only.
- User stories and acceptance criteria for the child app (A) and the parent dashboard (B §6 A–G).
- Content model: concept → per-language surface forms → recordings (who, dialect, version) → activities → monthly theme. Mixed-language observations are first-class data.
- Adaptive-routine spec: inputs, observation states (the approved "miss" taxonomy), the scheduling rules, the new-concept cap policy, the simplify/reintroduce rules, and dinner-guide generation. Include the worked example from Phase 1 as a golden fixture.
- Reminder spec: triggers, quiet hours, snooze/reschedule, reassigning between parents, grandparent channels.
- Observation log and monthly review spec. Keep milestone references apart from the family tracker, and always show the "not a diagnosis" text.
- AI assistant spec: allowed inputs, outputs, explanation format, parent approve/decline. Say what it must never do.
- Privacy/safety requirements as testable statements: consent, retention windows, deletion/export, access roles.
- Non-goals and success measures. Success measures must not be engagement metrics.

## Acceptance
- [ ] Every Phase 1 recommendation is accepted (with a spec reference) or rejected (with a reason).
- [ ] Every requirement has an ID and a testable acceptance criterion.
- [ ] All 20 §10 Phase 2 sections are present, plus the 3 sample journeys.
- [ ] No technology choices (those belong to Phase 3). Data entities stay conceptual (§10 item 14).
- [ ] An operator approval line (date + quote) is added here before Phase 3 may start.

## Progress
- 2026-10-25: PRD written in-session (same route as Phase 1; the fleet cannot target this repo yet). File: `docs/prd/prd.md`, branch `phase-2-prd`. 102 FRs, 20 NFRs. Operator answers 2026-10-25 added (Hostinger Docker hosting, EN/KO/VI interface, optional grandparent accounts, Android tablet launcher APK, French reminders at 24 months and age 3, nicknames at setup). Second answers 2026-10-25: U-1 default, U-8 accepted (US region), U-9 R1, U-4 always-on Android tablet for reminders, no phones (new FR-103 family display). 103 FRs, 20 NFRs. Only U-6 (babysitter role, Later) stays open. Fleet reviewer/verifier pass NOT run; the operator is the reviewer.
- Operator approval: PENDING. Add here as `Approved YYYY-MM-DD: "<quote>"`. Phase 3 (polyglot-aqbb) stays blocked until then.

## evidence
PR `evidence:` line: list the `docs/prd/` files; a traceability table (Phase 1 decision → requirement IDs); requirement count; `npx markdownlint-cli2 "docs/prd/**/*.md"` exit 0 (or "not run" stated). Merge waits for the operator approval line.

## pstack pass
- [ ] /pstack:tdd
- [ ] implement
- [ ] /pstack:no-comments + /pstack:unslop + /pstack:correct
- [ ] /pstack:show-me-your-work evidence
- [ ] fleet-done DONE

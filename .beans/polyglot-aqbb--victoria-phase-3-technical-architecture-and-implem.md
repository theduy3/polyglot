---
# polyglot-aqbb
title: 'Victoria Phase 3: technical architecture and implementation plan'
status: in-progress
type: task
priority: normal
tags:
    - lane:afk
    - gate:operator
    - role:claude
created_at: 2026-10-26T04:29:18Z
updated_at: 2026-10-27T04:17:21Z
parent: polyglot-f5m1
blocked_by:
    - polyglot-8kty
---

# Phase 3 — Technical architecture and implementation plan (Victoria)

Deliverable: `docs/architecture/` with `architecture.md`, ADRs in `docs/adr/`, and an implementation plan that lists the Phase 4 epics and tickets as proposed beans (titles, order, blocked_by). Do not create the Phase 4 bean files. The planner writes them after approval. Do not start until polyglot-8kty is completed AND holds an operator approval line.

## Mandatory coverage (brief §10 Phase 3)
Evaluate all 14 §10 Phase 3 items, including technology stack, content-management strategy, deployment/hosting, **cost estimates and operational risks**, and MVP delivery phases. Justify every choice against a PRD requirement ID. Do not choose a technology because it is popular. The staged implementation plan has acceptance gates. No code until the operator authorizes development.

## Scope
- Compare 2–3 architecture alternatives for: PWA shell + offline audio cache; auth and family tenancy; recording capture, storage, and encryption; TTS vendor per language (KO/VI/EN/FR quality and dialect); notification delivery (Web Push per platform, plus a fallback); AI assistant hosting and data boundaries; and the scheduling engine for the adaptive routine.
- Data model and retention/deletion mechanics that meet the Phase 2 privacy requirements.
- Threat model for child voice data and family access.
- Test strategy: the adaptive-routine golden fixtures from Phase 2, and the platform checks (iOS Safari, Android Chrome, desktop).
- Phase 4 plan: thin vertical slices. Put the first usable slice early (for example: family login + Today view + record/play 1 concept).

## Acceptance
- [ ] Each Phase 2 requirement ID maps to a component or ADR.
- [ ] All 14 §10 Phase 3 items have a section, and cost estimates show monthly cost per vendor.
- [ ] Each ADR records the options, the decision, and the consequences.
- [ ] The Phase 4 proposed bean list marks the beans that need `verify: formal` (state machines, migrations, retry/notification watchers).
- [ ] An operator approval line (date + quote) is added here before any Phase 4 bean is written.

## Progress
- 2026-10-25: Architecture written in-session (same route as Phases 1–2). Files: `docs/architecture/architecture.md`, `docs/architecture/implementation-plan.md`, `docs/adr/0001`–`0012`. Branch `phase-3-architecture`. 28 proposed Phase 4 beans (8 marked verify: formal). Fleet reviewer/verifier pass NOT run; the operator is the reviewer.
- Operator approval: PENDING. Add here as `Approved YYYY-MM-DD: "<quote>"`. No Phase 4 bean is written and no code starts until then (brief §10: development needs explicit authorisation).

## evidence
PR `evidence:` line: list the architecture docs and ADR files; a requirement → component coverage table with no gaps; the count of proposed Phase 4 beans; `npx markdownlint-cli2 "docs/architecture/**/*.md" "docs/adr/**/*.md"` exit 0 (or "not run" stated). Merge waits for the operator approval line.

## pstack pass
- [ ] /pstack:tdd
- [ ] implement
- [ ] /pstack:no-comments + /pstack:unslop + /pstack:correct
- [ ] /pstack:show-me-your-work evidence
- [ ] fleet-done DONE

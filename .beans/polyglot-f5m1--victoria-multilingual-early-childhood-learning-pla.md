---
# polyglot-f5m1
title: 'Victoria: multilingual early-childhood learning platform (phased discovery)'
status: todo
type: epic
priority: high
tags:
    - lane:afk
    - gate:operator
created_at: 2026-10-26T04:28:30Z
updated_at: 2026-10-26T04:28:30Z
---

# Epic: Victoria — multilingual early-childhood learning platform (discovery → PRD → architecture)

## Goal
A private family web app for Victoria (DOB 2025-06-03; plan window Nov 2026 – Oct 2027, ages 17–28 months) with two connected surfaces:
- **A. Child app** — audio-first, picture-only, no text, no menus, no scores, no ads/autoplay, minimal purposeful screen time, family voices preferred.
- **B. Parent dashboard** — Today view, per-parent reminders (Mom = Korean, Dad = Vietnamese), shared calendar, grandparent participation, dinner language guide, observation log, monthly family review, optional explainable AI assistant.

Languages: Korean + Vietnamese (heritage), English (daycare), French (status undecided — must NOT be silently assigned to a caregiver).

## Phase gates (operator brief — mandatory, never skip, silence ≠ approval)
1. Phase 1 discovery → operator approval
2. Phase 2 PRD + detailed specs → operator approval
3. Phase 3 architecture + implementation plan → operator approval
4. Phase 4 development — child beans written ONLY after Phase 3 approval

Each phase is its own child bean with `gate:operator`, chained by `blocked_by`. No product code in this epic until Phase 4 beans exist.

## Source-of-truth inputs
- Operator brief "PROJECT: Victoria" — complete (§1–§11), stored at `docs/source/victoria-brief.md`.
- Victoria's 12-month family development plan — complete, stored verbatim at `docs/source/victoria-12-month-plan.md`. It is the primary curriculum reference; it must not be replaced with a generic curriculum.
- Jurisdiction: Vancouver, British Columbia, Canada.

## Children
- Phase 1 discovery (this epic's first child)
- Phase 2 PRD (blocked by Phase 1)
- Phase 3 architecture (blocked by Phase 2)

## evidence
Epic closes when all three children are completed and each carries a recorded operator approval line (date + quote) in its bean body. No code gates apply at epic level.

## pstack pass
- [ ] /pstack:tdd
- [ ] implement
- [ ] /pstack:no-comments + /pstack:unslop + /pstack:correct
- [ ] /pstack:show-me-your-work evidence
- [ ] fleet-done DONE

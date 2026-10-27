# Phase 4 implementation plan (proposed beans)

| Field | Value |
|---|---|
| Bean | `polyglot-aqbb` |
| Status | Proposal. **No Phase 4 bean file exists yet.** The planner writes these beans only after the operator approves Phase 3 and authorises development. |
| Rules for every bean | `lane:afk`; `gate:operator` where marked; a `## evidence` section; a `## pstack pass` checklist; `verify: formal` where marked (state machines, migrations, timers and watchers) |

## 1. Principles

- **Thin vertical slices.** The first usable slice (P4-06) comes early: a parent signs in on the tablet, sees a Today view, and records and plays one phrase.
- **Gates.** Each stage ends with a gate the operator checks.
- **Tests first.** The golden fixture and the property tests exist before the planner is wired to the UI.
- **Content runs ahead.** Each quarter's themes are ready and approved before the quarter starts.

## 2. Stages and gates

| Gate | Passes when | Beans |
|---|---|---|
| **G0 — Foundation** | A parent signs in with a passkey on the tablet browser over HTTPS on the VPS; CI is green; the restore of an empty database works | P4-01 to P4-05 |
| **G1 — First usable slice** | Jeanette and David use the Today view and one recorded phrase for 3 days and give feedback | P4-06 |
| **G2 — R1 release** | Every R1 acceptance criterion in the PRD passes; restore drill passes; no-tracker check passes; one-week usability trial (NFR-019) | P4-07 to P4-20, P4-25a |
| **G3 — R2 release (by 2027-06-03)** | Every R2 acceptance criterion passes on the family tablet | P4-21 to P4-24, P4-25b |

## 3. Proposed beans

| ID | Title | Blocked by | verify: formal | gate:operator | Release | Main PRD IDs | Evidence (summary) |
|---|---|---|---|---|---|---|---|
| P4-00 | Epic: Victoria R1 parent core | — | — | yes | R1 | all R1 | Children done; G2 passed |
| P4-01 | Monorepo scaffold, CI gates (typecheck, lint, test), Docker image | — | — | — | R1 | NFR-017 | CI green; image under target size |
| P4-02 | VPS discovery and deploy pipeline (existing proxy, subdomain, TLS, Compose, GHCR, health check); runbook | P4-01 | — | **yes** (VPS access) | R1 | NFR-002, NFR-003, NFR-017 | HTTPS health check from outside; runbook in repo |
| P4-03 | Database layer: SQLCipher, migration framework, initial schema, backup-before-migrate | P4-01 | **yes** (migrations) | — | R1 | NFR-003, NFR-012, NFR-014 | Migration up/down tests; encrypted file check |
| P4-04 | Auth: passkeys, invitations, recovery codes, roles (parent, grandparent), tablet enrolment + PIN, child-mode token | P4-03 | **yes** (session and enrolment states) | — | R1 | NFR-004, FR-043–FR-047, FR-101 | Role allow-list tests; revoked session test |
| P4-05 | i18n frame (EN/KO/VI catalogues, missing-key CI check, per-adult language) | P4-01 | — | — | R1 | FR-100, NFR-020 | Missing-key test; Hangul/diacritics render test |
| P4-06 | **First usable slice**: Today view from a seeded plan + record, level, and play one phrase | P4-02, P4-04, P4-05 | — | **yes** (G1 family trial) | R1 | FR-015, FR-017, FR-073, FR-081 | Screen recording on the tablet; 3-day trial notes |
| P4-07 | Content model, YAML seeding (starter set from Phase 1 D.5), Concept library, approval, overrides | P4-03, P4-05 | — | — | R1 | FR-049–FR-057, NFR-016 | Draft-never-appears test; idempotent seed test |
| P4-08 | Planner core: rules 1–6, dinner guide, reasons, settings; golden fixture + property tests | P4-01 | **yes** (concept pause/return states) | — | R1 | FR-059–FR-072, NFR-013, NFR-018 | Fixture exact match; 100-run determinism; invariant tests |
| P4-09 | Plan service: nightly job, recompute on change, activity status lifecycle, swap, away, light day, repeat month | P4-07, P4-08 | **yes** (activity status + scheduler) | — | R1 | FR-016–FR-022, FR-039, FR-059, FR-067 | Status transition tests; DST tests |
| P4-10 | Today, Tomorrow, Week, dinner guide screens | P4-09 | — | — | R1 | FR-015–FR-021, FR-071 | e2e in 3 languages; 390-px layout check |
| P4-11 | Observation log: quick log, log view, interest tags, flags, quiet note | P4-09 | — | — | R1 | FR-023–FR-029, FR-068 | 3-tap log e2e; totals test |
| P4-12 | Monthly review, "Talk with your doctor" page, not-a-diagnosis line, French revisit notes | P4-11 | — | — | R1 | FR-030–FR-032, U-5 | Review summary test; no family data on doctor page |
| P4-13 | Recording studio: consent, capture, upload and trim, versions, speaker order | P4-06, P4-07 | — | — | R1 | FR-045, FR-073–FR-076, FR-079–FR-081 | Consent-block test; version tests; loudness ±2 dB |
| P4-14 | TTS: Azure adapter, voice approval (V-1), generate-once cache | P4-13 | — | **yes** (V-1 voice sign-off) | R1 | FR-077, FR-078, NFR-002 | V-1 ratings by Jeanette and David; no playback call to vendor |
| P4-15 | Grandparents: prompts (share, print), call planner, contact log, grandparent screens | P4-04, P4-07 | — | — | R1 | FR-040, FR-041, FR-046, FR-058, FR-101 | Call-planner TZ cases; print render test |
| P4-16 | Family display: language banner, current phrases, chime scheduler with caps and quiet hours, dim/off schedule, ICS feed | P4-10 | **yes** (chime state machine) | — | R1 | FR-033–FR-038, FR-103 | Chime cap and quiet-hours tests; banner after swap |
| P4-17 | Android launcher app (R1 part): HOME, WebView, keep-awake, brightness, chime autoplay, permission rules, signed APK in CI; tablet set-up runbook | P4-16 | — | **yes** (install on the family tablet) | R1 | FR-102 (R1 part), NFR-001, NFR-011 | Manual checklist on the tablet; APK artefact |
| P4-18 | Privacy: export, delete with 7-day undo, retention jobs, consent view, service register page, CSP and no-tracker check | P4-03, P4-13 | **yes** (deletion lifecycle + timers) | — | R1 | FR-048, FR-092–FR-097, FR-099 | Export completeness test; undo and purge tests; network check |
| P4-19 | Backups: nightly encrypted off-site backup, 30-day retention, restore drill and runbook | P4-02, P4-03 | — | **yes** (choose backup provider) | R1 | NFR-012, NFR-003 | Restore drill log with counts |
| P4-20 | R1 hardening gate: accessibility, performance on the tablet, test matrix, one-week usability trial | P4-10 to P4-19, P4-25a | — | **yes** (G2) | R1 | NFR-005, NFR-008, NFR-011, NFR-019 | Audit results; trial notes |
| P4-25a | Content: themes December 2026 – February 2027 (concepts, KO/VI phrases, cards, prompts) | P4-07 | — | **yes** (parent approval) | R1 | FR-055, FR-057, FR-058 | Approved counts per theme |
| P4-R2 | Epic: Victoria R2 (by 2027-06-03) | P4-00 | — | yes | R2 | all R2 | Children done; G3 passed |
| P4-21 | Voice book: pages, home grid, session and daily limits, parent gate, screen-time guard, offline audio | P4-17, P4-13 | **yes** (session limit state machine) | — | R2 | FR-001–FR-010, FR-012–FR-014, FR-047, FR-098, NFR-006, NFR-009 | Limit tests; 100 random-touch gate test |
| P4-22 | Launcher child lock: device-owner lock task (fallback screen pinning), media permission denial in child mode | P4-21 | — | **yes** (tablet reset) | R2 | FR-102 (child part), NFR-001 | Tablet checklist: home/back/recents blocked |
| P4-23 | Touch-to-match activity + "picked" logging | P4-21, P4-11 | — | — | R2 | FR-011 | Wrong-touch test; picked entry test |
| P4-24 | Parent voice note to log: STT adapter (V-2), LLM adapter with redaction and blocked-terms filter (V-3) | P4-11 | **yes** (AI request retention timer) | **yes** (V-2, V-3 sign-off) | R2 | FR-082, FR-083, FR-085, FR-087–FR-091 | Redaction payload test; blocked-terms test set |
| P4-25b | Content: themes March – October 2027, one quarter ahead each time | P4-07 | — | **yes** (parent approval) | R2 | FR-055, FR-057, FR-058 | Approved counts per theme |

**Count:** 28 proposed beans (2 epics + 26 child beans). 8 child beans are marked `verify: formal` (P4-03, P4-04, P4-08, P4-09, P4-16, P4-18, P4-21, P4-24).

## 4. Dependency order (critical path)

```text
P4-01 ─┬─ P4-02 ─────────────┐
       ├─ P4-03 ─ P4-04 ─────┼─ P4-06 (G1)
       ├─ P4-05 ─────────────┘
       └─ P4-08 ─┐
P4-03 + P4-05 ─ P4-07 ─┴─ P4-09 ─ P4-10 ─ P4-16 ─ P4-17
                         └─ P4-11 ─ P4-12
P4-06 + P4-07 ─ P4-13 ─ P4-14
P4-13 + P4-03 ─ P4-18          P4-02 + P4-03 ─ P4-19
all R1 ─ P4-20 (G2)
P4-17 + P4-13 ─ P4-21 ─ P4-22, P4-23     P4-11 ─ P4-24     (G3)
```

## 5. Later (not planned as beans yet)

AI phrase drafts (FR-084), AI monthly summary (FR-086), another caregiver role (U-6), optional memory clips, a total-across-languages chart, email summaries, phone Web Push, French content.

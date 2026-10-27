# ADR-0011: Backups and data lifecycle

- Status: Proposed
- Date: 2026-10-25
- PRD: NFR-012, NFR-003, FR-048, FR-092–FR-095

## Context

No logged data may be lost, a restore must be tested, deletion must be undoable for 7 days and then permanent including backups within 30 days, and withdrawn recordings must leave backups within 30 days.

## Options

| Option | Pros | Cons |
|---|---|---|
| **A. Nightly SQLite backup + changed audio files, encrypted client-side, sent to an off-site object store with 30-day retention; plus Hostinger's own VPS backups** | Off-site copy; retention gives the 30-day purge automatically; cheap | One more small vendor account |
| B. Hostinger VPS backups only | No new vendor | Same provider and region as the VPS; retention not under our control |
| C. Copy backups to the operator's own computer | No vendor | Depends on a person; not automatic |

## Decision

**Option A.** Backups are encrypted before upload with a key separate from the app keys. Retention is 30 days, so purged data disappears from backups within 30 days. Deletion is a lifecycle: requested → hidden (undo possible for 7 days) → purged; each step is logged in `deletion`. A restore drill runs before R1 and every 3 months.

## Consequences

- The backup storage provider and region are chosen in P4-19 and added to the service register.
- The deletion lifecycle and retention jobs are state machines with timers; Phase 4 marks them `verify: formal`.

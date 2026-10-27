# ADR-0006: Reminders and notifications

- Status: Proposed
- Date: 2026-10-25
- PRD: FR-033–FR-039, FR-103, NFR-015; operator answer U-4 (tablet, no phones)

## Context

The operator wants reminders mostly on the always-on Android tablet and not on phones ("too much distraction"). The display must show who speaks which language now and chime at activity times, within limits and quiet hours.

## Options

| Option | Pros | Cons |
|---|---|---|
| **A. The family display schedules and plays chimes itself (server computes today's chime list; the display caches it offline)** | No push service; works offline; exactly where the parents look; simple | Only works while the display is open (it is the launcher's idle screen, so it is) |
| B. Web Push to the tablet and phones | Works when the app is closed | Push service, keys, and permission prompts; phones not wanted |
| C. Native Android alarms in the launcher app | Fires even if the WebView is reloaded | Logic split between web and native |

## Decision

**Option A** for R1, plus the optional **ICS calendar feed** (FR-038). The server owns the rules: per-parent daily cap (default 3), quiet hours, daycare slot, away dates, and midnight reset in America/Vancouver. The display re-fetches the list after any change and at least every 15 minutes. Snooze and Move write back through the outbox. Web Push is left out of R1; the design allows adding it later without changing the rules.

## Consequences

- No new vendor or permission prompt.
- If the WebView crashes, the launcher reloads it and the display recovers the day's list.
- A chime list is a small state machine (scheduled → shown → done/snoozed/moved/expired); Phase 4 marks it `verify: formal`.

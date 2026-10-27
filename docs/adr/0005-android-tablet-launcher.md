# ADR-0005: Android tablet launcher

- Status: Proposed
- Date: 2026-10-25
- PRD: FR-102, FR-103, FR-005, FR-073, NFR-001, NFR-009, NFR-011

## Context

The operator wants an APK that is the tablet's launcher and opens the product directly. In the voice book, home, back, and recent-apps must not leave the app; only the parent gate may. Chimes must play without a tap. The microphone must be allowed only on the recording screen and never in child mode.

Android facts (Android developer documentation): an app calling `startLockTask()` without being the device owner gets **screen pinning**; the user confirms, and home/recents stay visible and pinning can be left by holding back + recents. A **device-owner** app can allow-list itself for **lock task mode**, which hides home and recents and blocks other apps.

## Options

| Option | Pros | Cons |
|---|---|---|
| **A. Own Kotlin launcher (WebView) + device-owner lock task** | Full control of permissions, autoplay, keep-awake, brightness; real lock in the voice book; no licence cost | Device-owner set-up needs a tablet with no accounts (usually a factory reset) and one `adb` command |
| B. Own Kotlin launcher + screen pinning (no device owner) | No reset needed | A confirmation each time; home/recents still visible; a toddler could exit by chance |
| C. A commercial kiosk browser app | Ready-made | Licence cost; less control over microphone rules and chimes; another vendor on the tablet |

## Decision

**Option A, with B as the fallback** if the operator does not want to reset the tablet. The app:

- declares a HOME intent filter, so it can be the default launcher;
- hosts one WebView on `/display`, `/app`, and `/book`;
- enters lock task when the web app starts the voice book, and leaves it only after the parent gate;
- grants the microphone only to `/app/recordings`, and denies microphone and camera everywhere else;
- sets `mediaPlaybackRequiresUserGesture = false` for chimes;
- keeps the screen on and sets brightness from the display schedule (dim at bedtime, off in quiet hours);
- uses AndroidX WebKit for service workers (offline cache);
- exposes a parent-gated "Android settings" and "change launcher" action.

## Consequences

- Phase 4 includes a one-time tablet set-up runbook (reset, `adb` device-owner command, install the APK).
- The APK is side-loaded; no store account is needed.
- Updates to the web app need no new APK; the APK changes only for shell features.

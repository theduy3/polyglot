# Victoria's Family Language Companion — Phase 3: Architecture

| Field | Value |
|---|---|
| Bean | `polyglot-aqbb` (epic `polyglot-f5m1`) |
| Builds on | [Phase 1 discovery](../discovery/phase-1-discovery.md) (approved 2026-10-25) · [Phase 2 PRD](../prd/prd.md) (approved 2026-10-25, "phase 2 approved") |
| Companion files | [Implementation plan](implementation-plan.md) · ADRs in [`docs/adr/`](../adr/) |
| Status | Draft for operator review. **Not approved.** No code is written until the operator approves this phase and authorises development (brief §10). |

## 0. Summary

| Decision | Choice | Main PRD reasons | ADR |
|---|---|---|---|
| Hosting | One Docker Compose stack on the family's existing Hostinger VPS | Operator constraint (U-1, U-8); NFR-017 | [0001](../adr/0001-hosting-and-deployment.md) |
| Application shape | One TypeScript service: API + server for a React web app; a pure planner package | NFR-013, NFR-018, FR-059–072; small VPS | [0002](../adr/0002-application-stack.md) |
| Data | SQLite with whole-file encryption + encrypted audio files on a Docker volume | NFR-003, NFR-012, FR-092–095; one family | [0003](../adr/0003-data-and-file-storage.md) |
| Sign-in | Passkeys for adults; the tablet is enrolled once and uses a per-parent PIN for sensitive actions | NFR-004, FR-043–048, FR-101, FR-103 | [0004](../adr/0004-authentication-and-access.md) |
| Tablet | A small Android launcher app around a WebView; device-owner lock task for the voice book | FR-102, FR-005, NFR-001, FR-103 | [0005](../adr/0005-android-tablet-launcher.md) |
| Reminders | Shown and chimed by the family display on the always-on tablet; optional calendar feed; no phone push in R1 | FR-034–038, FR-103, U-4 | [0006](../adr/0006-reminders-and-notifications.md) |
| Text-to-speech | Azure Speech (Canada Central), audio generated once and cached; family recordings first | FR-076–078, NFR-002, NFR-017 | [0007](../adr/0007-text-to-speech.md) |
| Speech-to-text and AI | R2: Azure Speech STT (Canada) + one LLM behind an adapter with strict filters; AI off by default | FR-082–091 | [0008](../adr/0008-speech-to-text-and-ai.md) |
| Planner | A pure, deterministic TypeScript function, run in-process every evening and after changes | FR-059–072, NFR-013 | [0009](../adr/0009-planner-engine.md) |
| Content | Base content as versioned files in the repo; family approvals and overrides in the database | FR-049–058, NFR-016 | [0010](../adr/0010-content-management.md) |
| Backups and deletion | Nightly encrypted off-site backup with 30-day expiry; soft delete with 7-day undo | NFR-012, FR-093–095, FR-048 | [0011](../adr/0011-backups-and-data-lifecycle.md) |
| Interface languages | EN/KO/VI string catalogues in the repo, signed off by Jeanette and David in review | FR-100, NFR-020 | [0012](../adr/0012-interface-languages.md) |

**Expected new monthly cost:** about **US$0–2** (§13).

**Main risk:** one VPS is a single point of failure. Daily off-site backups and a tested restore limit the damage (§14).

---

## 1. Technology stack (brief §10 Phase 3, item 1)

| Layer | Choice | Why (PRD) | Rejected alternatives (short) |
|---|---|---|---|
| Language | TypeScript everywhere except the Android shell (Kotlin) | One language for the planner, the API, and the UI. The planner can run in tests and in the server without change (NFR-013, FR-072). | Python backend + JS frontend: two languages for a one-family app |
| Web UI | React + Vite, built as a PWA | The UI must work in the tablet WebView, offline (NFR-007), in 3 interface languages (FR-100). React is also what the operator's existing fleet works in, so Phase 4 workers need no new framework. | SvelteKit (lighter, but new to the fleet); native Android UI (would need a second UI for desktop) |
| API server | Node.js LTS with a small HTTP framework (Hono) | Small memory use on a shared VPS (NFR-017); serves the API and the built web app from one container | NestJS (heavier); a backend-as-a-service (see ADR-0001) |
| Database | SQLite (WAL mode) with SQLCipher encryption | One family, few writes, one server: no database server to run. Whole-file encryption meets NFR-003. Easy full export and backup (FR-092, NFR-012). | PostgreSQL container (more memory and operations for no gain at this size) |
| Data access | A typed query layer with versioned migrations (Drizzle) | Migrations are reviewed and tested (`verify: formal` in Phase 4) | Raw SQL only (no migration history) |
| Audio processing | ffmpeg in the server image | Loudness levelling (NFR-010, FR-081), trimming (FR-080), and one playback format | Browser-side processing (slower on the tablet; inconsistent) |
| Time zones | An IANA time-zone library (Luxon) | America/Vancouver and Asia/Ho_Chi_Minh with daylight saving (NFR-015, FR-041) | Manual offsets (wrong across clock changes) |
| Tests | Vitest (unit and integration), fast-check (property tests), Playwright (end-to-end), axe (accessibility) | Golden fixture (FR-072), determinism (NFR-013), WCAG (NFR-008) | — |
| Android shell | Kotlin, Android WebView, AndroidX WebKit | FR-102: launcher, lock task, permission control, keep-awake, brightness | A third-party kiosk browser (see ADR-0005) |
| CI/CD | GitHub Actions; images in GitHub Container Registry; APK as a build artefact | The repo is already on GitHub; private repo; free for this size | Building on the VPS (uses its CPU and memory) |

---

## 2. Web, PWA, and tablet architecture (item 2)

### 2.1 Component view

```mermaid
flowchart LR
  subgraph Tablet["Family Android tablet (always on)"]
    L["Launcher app (Kotlin)\nWebView + lock task + permissions"]
    W["Web app (React PWA)\nFamily display · Dashboard · Voice book"]
    SW["Service worker\noffline cache: plan, audio"]
    L --> W
    W --- SW
  end
  subgraph Other["Other browsers (optional)"]
    B["Parents / grandparents\non desktop or phone browser"]
  end
  subgraph VPS["Hostinger VPS (Docker Compose)"]
    P["Reverse proxy\nTLS"]
    A["App service (Node + TypeScript)\nAPI · auth · content · log · export"]
    PL["Planner core\n(pure package)"]
    J["Jobs\nnightly plan · retention · TTS cache"]
    D[("SQLite + SQLCipher")]
    M[("Encrypted audio files")]
    P --> A
    A --> PL
    A --> J
    A --> D
    A --> M
  end
  W -->|HTTPS| P
  B -->|HTTPS| P
  A -->|phrase text only| TTS["Azure Speech TTS\nCanada Central"]
  A -.->|R2: parent voice note| STT["Azure Speech STT\nCanada Central"]
  A -.->|R2/Later: redacted text| LLM["LLM adapter"]
  J -->|encrypted| BK["Off-site backup"]
```

### 2.2 Surfaces in the one web app

| Surface | Route group | Who | Notes |
|---|---|---|---|
| Family display | `/display` | Tablet idle screen | Static, large text, no animation; reminder chimes; dim and off by schedule (FR-103) |
| Dashboard | `/app/*` | Parents, grandparents (limited) | All screens in PRD §16.1 |
| Voice book | `/book/*` | Child mode, started by a parent | No text; only approved voice-book content; separate code bundle (FR-047) |
| Calendar feed | `/ics/<secret>` | Calendar apps | Optional, off by default (FR-034, FR-038) |

The voice book is a **separate bundle** with its own API scope. Its token can read only the voice-book page list and audio, so it cannot reach the log, plan, or settings (FR-047).

### 2.3 Offline and audio caching (NFR-007)

| Alternative | Pros | Cons | Decision |
|---|---|---|---|
| **A. Service worker cache** (plan for today and tomorrow, voice-book audio) + an outbox for status changes | Standard web technique; works in the Android WebView (AndroidX `ServiceWorkerControllerCompat`); same code in a desktop browser | Storage can be cleared by the system if space is low | **Chosen** |
| B. Native cache in the launcher app | Full control of storage | Duplicates logic; desktop browsers do not get it | Rejected |
| C. No offline support | Simplest | Fails NFR-007; home Wi-Fi drops would stop the display | Rejected |

Outbox rule: status changes and quick logs made offline get a client ID and a timestamp. They are sent in order when the network returns. The server ignores a duplicate client ID, so no change is lost or doubled (NFR-012).

### 2.4 Tablet behaviour (FR-102, FR-103)

- The launcher app is the tablet's **home app**. It opens `/display` full screen.
- It keeps the screen on during the day and sets the brightness from the display schedule (dim in the bath and bedtime slot, off in quiet hours).
- It allows **autoplay of chimes** in the WebView, so reminders can sound without a tap (needed for FR-034).
- It **refuses microphone and camera** to the WebView in child mode, and allows the microphone only on the recording screen (NFR-001, FR-073).
- The voice book runs in **lock task mode** (ADR-0005).

---

## 3. Speech recognition and synthesis providers (item 3)

| Need | Choice | Region | Data sent | Alternatives |
|---|---|---|---|---|
| TTS fallback for KO and Northern VI (FR-077, FR-078) | Azure Speech neural TTS. Candidate voices: `ko-KR` voices; `vi-VN-HoaiMyNeural`, `vi-VN-NamMinhNeural`. The Northern accent must pass validation V-1. | Canada Central | Phrase text only | Google Cloud TTS; self-hosted open models (ADR-0007) |
| Parent voice note to text (FR-082, R2) | Azure Speech STT with language identification among ko-KR, vi-VN, en-US | Canada Central | The parent's 30-second note | OpenAI speech API; self-hosted Whisper (ADR-0008) |
| Child speech recognition | **None** | — | — | Rejected in Phase 1 (F.2) |

TTS audio is **generated once per approved phrase and voice**, levelled, encrypted, and stored like a recording. Playback never calls the vendor (NFR-006, NFR-007, NFR-017).

---

## 4. Recording and audio storage (item 4)

| Step | Where | Detail | PRD |
|---|---|---|---|
| Capture | Recording screen in the WebView | Browser recording API (Opus in WebM on Android). Limit 30 s for a phrase, 3 min for a song or story. Microphone allowed only on this screen. | FR-073, NFR-001 |
| Consent check | App service | Refuses the upload if the speaker has no active consent record | FR-045 |
| Upload | HTTPS | Grandparent files (Zalo or KakaoTalk exports) go through the same path, with trim marks | FR-080 |
| Processing | App service, ffmpeg | Trim; loudness levelling to one target (EBU R128 style, ±2 dB); transcode to Opus | FR-081, NFR-010 |
| Storage | Docker volume | One file per recording version, encrypted with a per-file key (AES-256-GCM); keys wrapped by a master key from the server secret | NFR-003 |
| Versions | Database | The last 3 versions kept; one active | FR-075 |
| Playback | Service worker cache + HTTP range requests | Slow-and-clear at 0.9× with pitch kept (browser playback rate with pitch preservation) | FR-079 |
| Withdrawal and delete | Jobs | Removed from use at once; files and backup copies gone within 30 days | FR-048 |

---

## 5. Backend and database (item 5)

### 5.1 Logical data model

The PRD §14 entities map to tables as below. This is a logical design; column types and indexes come in Phase 4 migrations.

| Table | Key fields (logical) | PRD entity |
|---|---|---|
| `family` | id, time zone, settings | Family |
| `adult` | id, family, display name, role (parent, grandparent), interface language, away dates | Adult member |
| `credential` | adult, passkey public key, created, last used | (sign-in) |
| `device` | id, family, kind (tablet), enrolled by, PIN hashes per parent, revoked | (tablet session) |
| `speaker`, `consent` | speaker; consent: speaker, given by, method, date, withdrawn date | Speaker, Consent record |
| `child` | id, family, display name, date of birth | Child profile |
| `theme` | id, plan month, start, end, extension weeks | Monthly theme |
| `concept`, `concept_theme` | concept: kind, situation tags, photo; link to themes and set order | Concept |
| `phrase` | concept, language, situation, text, meaning per interface language, example, recast, regional form, review state, approved by | Phrase |
| `override` | phrase or person key, family text | Family override |
| `recording` | phrase or page, speaker, version, active, file reference, loudness | Recording |
| `tts_voice`, `tts_clip` | approved voice per language; generated clip per phrase and voice | (TTS) |
| `slot` | name, start, end, weekday or weekend, default adult, language | Routine slot |
| `plan_day`, `activity`, `activity_item` | date, generated at, input hash; activity: slot, adult, language, status, note, reason; item: concept, language | Planned activity |
| `exposure` | concept, language, date, adult, activity | Exposure |
| `observation`, `observation_concept`, `observation_language` | type, strength, note, adult, time | Observation |
| `interest_tag`, `concept_flag` | tag; flag on a concept with dates | Interest tag / flag |
| `chime` | activity, scheduled time, state | Reminder |
| `gp_contact`, `gp_prompt` | side, kind, date; prompt text and review state | Grandparent contact, prompt |
| `book_page`, `book_session` | page kind, photo, phrase or recording; session start, end, minutes | Voice-book page, child-mode session |
| `review` | theme, answers, notes, summary, adjustments | Monthly review |
| `planner_setting`, `setting_change` | key, value; history | Planner settings |
| `ai_suggestion` | feature, input summary, output, decision | AI suggestion |
| `deletion` | target, requested by, undo until, purged at | (deletion lifecycle) |
| `audit` | who, action, when | (change history, FR-070) |

### 5.2 Why SQLite is enough

- One family, at most about 6 adults, and one tablet. Writes are a few hundred a day.
- WAL mode allows reads during writes.
- The whole database is one encrypted file, so export (FR-092) and backup (NFR-012) are simple.

Details: [ADR-0003](../adr/0003-data-and-file-storage.md).

---

## 6. Content-management strategy (item 6)

| Layer | Where | Who edits | PRD |
|---|---|---|---|
| Base content: themes, concepts, draft phrases (KO, Northern VI), parent cards, grandparent prompts | YAML files in the repo (`content/`), one file per theme | Prepared in Phase 4 content beans; reviewed in pull requests | FR-049–055, FR-057, FR-058 |
| Import | A seed job loads new or changed base content into the database as **draft** | — | FR-056 |
| Approval | In the app: the Concept library screen | Jeanette (KO), David (VI) | FR-056, NFR-016 |
| Family overrides and additions | Database only | Parents | FR-053, FR-055 |
| Starter set | `content/2026-11-starter.yaml` from Phase 1 D.5 (Hanoi forms, "bố") | — | FR-054 |

A base-content update never overwrites a family approval or override. A changed base phrase arrives as a new draft beside the approved one. Details: [ADR-0010](../adr/0010-content-management.md).

---

## 7. Authentication and caregiver access (item 7)

| Actor | Sign-in | Rights | PRD |
|---|---|---|---|
| Parent (Jeanette, David) | Invitation link → create a passkey on their own device. 10 one-time recovery codes. | Everything | FR-043, FR-044, NFR-004 |
| Grandparent (optional) | Invitation link → passkey on their phone or computer | Limited set (FR-101), enforced on the server for every request | FR-101 |
| Family tablet | Enrolled once by a parent who signs in with a passkey (cross-device QR or on the tablet). The tablet then holds a long-lived device session. | Display, dashboard read, Done/Log, starting the voice book. Settings, approval, export, delete, and revoking need a **parent PIN** on this enrolled device (2 factors: the enrolled device + the PIN). | FR-103, NFR-004 |
| Voice book | A short-lived child-mode token, created by a parent action on the tablet | Read the approved page list and audio only | FR-001, FR-047 |

Sessions end after 30 days without use and can be revoked in Settings (NFR-004). Details: [ADR-0004](../adr/0004-authentication-and-access.md).

---

## 8. Notifications and reminders (item 8)

| Channel | R1 | How |
|---|---|---|
| **Family display on the tablet** | **Default** | The display holds today's chime schedule (calculated by the server, cached offline). At each time it shows a large card and plays a short chime. Snooze and Move are one tap (FR-034–037, FR-103). |
| Silent language banner | Always on during the day | Shows who speaks which language now. It is not a chime (FR-036). |
| Calendar feed (ICS) | Optional, off | Secret, replaceable URL per adult (FR-038). |
| Phone push (Web Push) | Not in R1 | The operator does not want phone reminders (U-4). The design leaves room to add it (ADR-0006). |

Server rules (testable): at most N chimes per parent per day (default 3); none in quiet hours, the daycare slot, or for an away parent; the counter resets at midnight family time (FR-036, NFR-015).

---

## 9. AI orchestration (item 9)

| Rule | Design | PRD |
|---|---|---|
| Off by default | Each AI feature has a setting; a new family has all off | FR-083 |
| One adapter | All AI calls go through one server module with: a redaction step, an allow-list of fields, a blocked-terms filter on output, a log of inputs and decisions (30-day retention) | FR-087, FR-088, FR-090, FR-095 |
| Drafts only | Every output is stored as an `ai_suggestion` or a draft phrase; nothing changes without a parent action | FR-084–086, FR-089 |
| Redaction | Victoria's name and nickname, adults' names, and dates of birth are replaced by placeholders before sending; photos and recordings are never sent, except a parent's own voice note to STT (FR-085) | FR-087 |
| Blocked output | Clinical, diagnostic, and quota words in EN/KO/VI are blocked; the parent sees a hidden notice and the doctor-page link | FR-088, FR-091 |
| Provider | Chosen in R2 after validation V-3; prefer a Canadian region and no-retention terms | ADR-0008 |

---

## 10. Deployment and hosting (item 10)

| Item | Design |
|---|---|
| Host | The family's existing Hostinger VPS (US region accepted, U-8) |
| Runtime | Docker Compose project `victoria`: `app` (Node service + web build + ffmpeg), `backup` (scheduled job). The reverse proxy is the one already on the VPS if it exists; otherwise a small Caddy container for automatic TLS. Phase 4 bean P4-02 checks what is already running. |
| Domain | A subdomain of a domain the operator already owns (for example `victoria.<domain>`), so no new domain cost. To confirm in P4-02. |
| Secrets | A `.env` file on the VPS, readable only by the deploy user: database key, file master key, Azure key, session secret. Never in the repo. |
| Build and release | GitHub Actions: test → build image → push to GHCR → deploy over SSH (`docker compose pull && up -d`) → health check. Database migrations run at start, after an automatic backup. |
| Rollback | Re-deploy the previous image tag. Migrations are forward-only, so each release keeps the previous release able to read the database (expand-then-contract). |
| Android app | GitHub Actions builds a signed APK (release key stored as a CI secret). The operator installs it on the tablet by side-loading. No app store is needed. |
| Resource budget | App container target under 300 MB of memory; audio under 5 GB in year 1 (estimate: about 1,000 clips at under 100 KB each, plus songs). |

Details: [ADR-0001](../adr/0001-hosting-and-deployment.md).

---

## 11. Privacy and security (item 11)

### 11.1 Controls mapped to the PRD

| Control | PRD |
|---|---|
| TLS on every connection; HSTS | NFR-003 |
| SQLCipher whole-database encryption; per-file AES-256-GCM for audio; encrypted off-site backups | NFR-003, NFR-012 |
| Passkeys; tablet enrolment + PIN; 30-day idle expiry; revocation | NFR-004 |
| Server-side role checks on every request; child-mode token scope | FR-047, FR-101 |
| Microphone and camera denied by the launcher in child mode | NFR-001, FR-014 |
| Consent check before every recording save | FR-045 |
| No third-party scripts, analytics, fonts, or CDNs in the web app; a strict Content-Security-Policy | FR-097 |
| AI adapter redaction and filters | FR-087, FR-088 |
| Service register page (content in §13) | FR-096, NFR-002 |
| Export, delete with undo, retention jobs | FR-092–095, FR-048 |

### 11.2 Threat model (child voice data and family access)

| # | Threat | Likelihood | Impact | Mitigation |
|---|---|---|---|---|
| T1 | Someone outside the family gets into the dashboard | Low | High | Invitation only; passkeys; no passwords to steal; rate limits; session revocation |
| T2 | The tablet is lost or stolen | Low | Medium | The device session can be revoked from any parent's browser; sensitive actions need a parent PIN; no data is cached beyond today's plan and voice-book audio |
| T3 | A toddler leaves the voice book or reaches settings | Medium | Low | Lock task (ADR-0005); parent gate; settings need a PIN |
| T4 | VPS compromise (another service on the same VPS is breached) | Low–medium | High | Separate Docker network; the app runs as a non-root user; database and files encrypted with keys outside the image; minimal open ports; automatic OS security updates; the family data is useless without the keys |
| T5 | Hosting provider or US legal access to stored data | Low | Medium | Data is encrypted at rest with keys that the app holds; the operator accepted the US region (U-8) |
| T6 | A vendor (TTS, STT, LLM) keeps or reuses data | Low | Low–medium | TTS gets phrase text only; STT only parent notes (R2); LLM only redacted text; regions in Canada where available; terms recorded in the service register |
| T7 | Backups leak | Low | High | Client-side encrypted before upload; separate key; 30-day expiry |
| T8 | Accidental deletion by a parent | Medium | Medium | 7-day undo; typed confirmation (FR-093) |
| T9 | Recordings of Victoria are created by accident | Low | High | No capture code in child mode; microphone denied by the launcher; no feature needs her voice (NFR-001) |
| T10 | A grandparent account does more than intended | Low | Medium | Server-side allow-list for the grandparent role; security tests per action (FR-101) |

---

## 12. Testing and validation (item 12)

| Level | What | Tools | PRD |
|---|---|---|---|
| Planner unit | The golden fixture (PRD §11.6) as an exact-match test; one test per rule (FR-060–071) | Vitest | FR-072 |
| Planner property | Same state → same plan (100 runs); no "No response seen" or "Not assessed" changes a schedule; caps never exceeded; at most N items per parent | fast-check | NFR-013, FR-025, FR-063, FR-066 |
| Time zones | DST change days for Vancouver; the FR-041 call cases | Vitest | NFR-015, FR-041 |
| API integration | Each FR acceptance criterion that is server-side (roles, consent, export, delete, undo, retention) on a temporary encrypted database | Vitest + test server | §6–§15 |
| End-to-end | Today, swap, quick log, review, recording, family display, voice book, in the 3 interface languages | Playwright (Chromium with the tablet viewport) | §16, FR-100 |
| Privacy | Every screen makes no request to any host other than the app; child mode never asks for media permissions | Playwright network and permission assertions | FR-097, NFR-001 |
| Accessibility | WCAG 2.2 AA checks on dashboard screens | axe + manual review | NFR-008 |
| i18n | Every key exists in EN, KO, VI; Hangul and Vietnamese test strings render in screens, ICS, print, export | Unit + e2e | NFR-020 |
| Android | Launcher as home; restart opens the display; lock task blocks home/back/recents; microphone denied in child mode; brightness schedule; chime autoplay | Manual checklist on the family tablet + a small instrumented test | FR-102, FR-103 |
| Restore drill | Restore the latest backup to a fresh container and compare counts | Script + checklist | NFR-012 |
| Performance | Today and display under 2 s on the tablet; tap-to-sound under 300 ms | Manual measurement on the tablet | NFR-005, NFR-006 |
| Usability | One-week parent trial; log time under 10 s | Checklist | NFR-019 |

Platform scope note: the Phase 3 bean asked for iOS Safari checks. The operator chose an Android tablet and no phone reminders (U-4), so iOS is not a supported platform. Desktop browsers are checked for the dashboard only.

Validation spikes (PRD §20.3) run early in Phase 4: V-1 TTS voices (P4-14), V-4 tablet behaviour (P4-06, P4-17), V-5 logging time (P4-20), V-6 service register (P4-18); V-2 and V-3 before R2 (P4-24).

---

## 13. Cost estimates (item 13)

All amounts are monthly, in US dollars, for one family. Prices were checked on 2026-10-25 and can change.

| Vendor / item | Use | Expected volume | Free allowance | Expected monthly cost |
|---|---|---|---|---|
| Hostinger (existing VPS) | Hosting the Docker stack | One more small stack | Already paid | **$0 extra** |
| Domain (existing) | Subdomain | — | Already paid | **$0** (P4-02 confirms) |
| Azure Speech — TTS (Canada Central, F0) | One-time generation of fallback clips | About 20,000 characters a month (about 300 phrases × 2 voices × a few versions) | 0.5 million characters a month | **$0** |
| Azure Speech — STT (R2) | Parent voice notes | About 3 notes a day × 30 s ≈ 45 minutes a month | 5 audio hours a month | **$0** |
| LLM (R2/Later, off by default) | Voice-note extraction; optional drafts | About 100 short requests a month | Varies | **$0–1** |
| Off-site backup storage | Encrypted nightly backups, 30-day retention | Under 10 GB | Some providers have a small free tier | **$0–1** |
| GitHub (private repo, Actions, GHCR) | CI/CD and images | Low | Free tier | **$0** |
| Android distribution | Side-loaded APK | — | — | **$0** (no store fee) |
| **Total** | | | | **About $0–2** |

The service register (FR-096) at R1 will contain: Hostinger (USA, hosting, all family data encrypted); Azure Speech (Canada, phrase text; R2: parent voice notes); backup storage (region chosen in P4-19, encrypted data only); and, in R2, the chosen LLM provider.

---

## 14. Operational risks (item 13, continued)

| # | Risk | Likelihood | Impact | Mitigation | Owner |
|---|---|---|---|---|---|
| R1 | The VPS goes down (single point of failure) | Medium | Medium | The tablet keeps today's plan and voice-book audio offline (NFR-007); nightly backup; a written restore runbook; uptime check that emails the operator | Operator |
| R2 | Another project on the same VPS uses up memory or disk | Medium | Medium | Docker memory and CPU limits; a disk-space alert; audio size estimate in §10 | Operator |
| R3 | Data loss from a bad migration | Low | High | Automatic backup before each migration; expand-then-contract; migration tests (`verify: formal`) | Phase 4 |
| R4 | Lost passkeys | Low | Medium | Two parents can re-invite each other; recovery codes; the tablet session stays | Parents |
| R5 | Azure free tier or voice changes | Low | Low | Clips are cached once generated; TTS is a fallback only | Operator |
| R6 | Android or WebView updates break the launcher | Low | Medium | AndroidX WebKit feature checks; a manual check after tablet updates; the dashboard still works in any browser | Phase 4 |
| R7 | One person maintains everything | High | Medium | Small stack; one language; runbooks in the repo; the fleet can work on it later | Operator |
| R8 | Content preparation takes longer than the months it serves | Medium | Medium | Content beans run one quarter ahead; a theme can be repeated (FR-022) | Phase 4 |
| R9 | The plan starts (Nov 2026) before R1 is ready | High | Low | Paper plan until R1 (PRD §19.1); themes can start late | Family |

---

## 15. MVP delivery phases and dependencies (item 14)

Full plan: [implementation-plan.md](implementation-plan.md).

| Stage | Contents | Gate to pass |
|---|---|---|
| G0 — Foundation | Repo, CI, Docker image, deploy to the VPS on HTTPS, database and migrations, passkey sign-in, i18n frame | A parent signs in on the tablet over HTTPS; CI is green |
| G1 — First usable slice | Today view from a seeded plan + record and play one phrase | Jeanette and David use it for 3 days and log feedback |
| G2 — R1 core | Content and approval, planner with the golden fixture, Today/Week/dinner guide, log, review, recordings and TTS, grandparents, family display and chimes, launcher app, privacy and backups | All R1 FR and NFR acceptance criteria pass; restore drill passes; one-week usability trial |
| G3 — R2 by 2027-06-03 | Voice book, child lock, touch-to-match, voice-note log with AI guards, offline child mode | All R2 criteria pass on the family tablet before Victoria's 2nd birthday |

---

## 16. Requirement coverage (PRD → component or ADR)

Components: **WEB** (React web app: display, dashboard, voice book) · **API** (Node service) · **PLN** (planner core) · **JOB** (jobs) · **DB** (SQLite + files) · **AUD** (audio pipeline) · **TTS/STT/LLM** (external adapters) · **AND** (Android launcher) · **CI** (build and deploy) · **CNT** (content files and seeding) · **I18N** (catalogues).

| PRD IDs | Requirement area | Components | ADR |
|---|---|---|---|
| FR-001 – FR-014 | Voice book | WEB (book bundle), API (child token), AND | 0004, 0005 |
| FR-015 – FR-022 | Today, tomorrow, week, status, swap, repeat month | WEB, API, PLN | 0009 |
| FR-023 – FR-029 | Observation log, tags, flags, quiet note | WEB, API, DB | 0003 |
| FR-030 – FR-032 | Monthly review, doctor page, not-a-diagnosis | WEB, API, CNT | 0010 |
| FR-033 – FR-042 | Slots, reminders, calendar feed, away, grandparent contacts, call planner | WEB (display), API, JOB | 0006 |
| FR-043 – FR-048 | Roles, invitations, consent, child scope | API, DB | 0004, 0011 |
| FR-049 – FR-058 | Content model, Hanoi forms, overrides, approval, cards, prompts | CNT, API, WEB, DB | 0010 |
| FR-059 – FR-072 | Planner rules, dinner guide, golden fixture | PLN, JOB, API | 0009 |
| FR-073 – FR-081 | Recording, versions, speaker order, TTS, upload, levelling | WEB, API, AUD, TTS, DB | 0003, 0007 |
| FR-082 | Parent voice note | WEB, API, STT, LLM | 0008 |
| FR-083 – FR-091 | AI features and guards | API (AI adapter), LLM | 0008 |
| FR-092 – FR-099 | Export, delete, retention, service register, no trackers, screen-time guard, consent view | API, JOB, DB, WEB, CI (CSP) | 0011 |
| FR-100 | Interface language | WEB, I18N | 0012 |
| FR-101 | Grandparent account | API, WEB | 0004 |
| FR-102 | Tablet launcher | AND | 0005 |
| FR-103 | Family display | WEB, AND, JOB | 0006 |
| NFR-001 | No child capture | AND, WEB | 0005 |
| NFR-002 | Data region and register | CI (deploy), API | 0001, 0007 |
| NFR-003 | Encryption | DB, AUD, JOB | 0003, 0011 |
| NFR-004 | Strong sign-in | API | 0004 |
| NFR-005, NFR-006 | Speed | WEB, AUD | 0002 |
| NFR-007 | Offline | WEB (service worker), AND | 0002 |
| NFR-008 | Accessibility | WEB | 0002 |
| NFR-009, NFR-010 | Touch targets, loudness | WEB, AUD | 0005, 0007 |
| NFR-011 | Platforms | AND, WEB | 0005 |
| NFR-012 | No data loss, backups | DB, JOB | 0011 |
| NFR-013 | Determinism | PLN | 0009 |
| NFR-014 | Add a language by configuration | DB, CNT, I18N | 0010, 0012 |
| NFR-015 | Time zones | PLN, JOB, WEB | 0009 |
| NFR-016 | No unapproved phrase reaches parents | API, CNT | 0010 |
| NFR-017 | Cost | CI, all adapters | 0001 |
| NFR-018 | Planner settings as configuration | PLN, DB | 0009 |
| NFR-019 | Usability | WEB | 0002 |
| NFR-020 | Interface languages and scripts | I18N, WEB, API (ICS, print, export) | 0012 |

Check: FR-001 to FR-103 and NFR-001 to NFR-020 all appear in the rows above, with no gap.

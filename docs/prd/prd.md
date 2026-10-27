# Victoria's Family Language Companion — Product Requirements Document (Phase 2)

| Field | Value |
|---|---|
| Bean | `polyglot-8kty` (epic `polyglot-f5m1`) |
| Builds on | [Phase 1 discovery](../discovery/phase-1-discovery.md), approved by the operator 2026-10-25 ("Phase 1 approved") |
| Sources | [Brief](../source/victoria-brief.md) · [12-month plan](../source/victoria-12-month-plan.md) |
| Status | Draft for operator review. **Not approved.** Phase 3 does not start until the operator approves this PRD in writing. |
| Scope limit | Requirements only. No technology, vendor, framework, or hosting choice appears here (brief §10). Data entities are conceptual (§14). |

## How to read this document

**Requirement IDs.** Functional requirements are `FR-001` to `FR-099`. Non-functional requirements are `NFR-001` to `NFR-020`. IDs are stable. A removed requirement keeps its ID and is marked "withdrawn".

**Status of each item** (brief §10: "distinguish confirmed requirements from proposed features and unresolved decisions"):

| Status | Meaning |
|---|---|
| **C — Confirmed** | It comes directly from the brief, the plan, or an approved Phase 1 decision. |
| **P — Proposed** | A new detail in Phase 2 (for example, a default number or a screen layout). The operator approves it when they approve this PRD. |
| **U — Unresolved** | It needs an operator decision. All U items are listed in §20. |

**Release tags.** **R1** = first usable release (the parent core). **R2** = ready by **2027-06-03**, the day Victoria turns 24 months. **Later** = after R2. **Deferred** = not planned (for example, French).

**Words.** "Must" = required for the release. "Should" = expected; it can move to a later release with operator agreement. "Parent" = Jeanette or David. "Heritage languages" = Korean (KO) and Vietnamese (VI).

---

## 1. Product vision and scope

### 1.1 Vision

Help Jeanette, David, and the grandparents keep Victoria's Korean and Vietnamese rich, warm, and steady from 17 to 28 months, while English grows through daycare and home life. The product is a **parent-first family language coach** with a small **co-used family voice book** (Phase 1, decision H1).

### 1.2 Problem statement (from Phase 1 A.2)

- English input is strong and growing: daycare every weekday, and the parents speak English to each other.
- Each parent already speaks their heritage language with Victoria **every day for at least 30 minutes each** (operator).
- The need is to **keep that routine rich and steady**: new words and phrases each month, natural things to say in real moments, a plan for busy days, and regular contact with grandparents, one side of whom lives in Vietnam.

### 1.3 In scope

| Area | Summary |
|---|---|
| Parent dashboard | Today view, tomorrow, week, activity status, swap between parents, observation log, monthly review, "talk with your doctor" page |
| Daily routine planner | Rule-based, explainable plan by concept and language, with a dinner guide |
| Reminders | Trigger-based prompts, quiet hours, snooze, calendar feed |
| Content | Monthly themes from the plan, concepts, phrases per language and situation, Hanoi Vietnamese, family word overrides |
| Family voices | Parent recordings, grandparent recordings uploaded by a parent, a text-to-speech (TTS) fallback that a parent approves |
| Grandparents | Prompts in their language, sent by the parents through KakaoTalk or Zalo, a printable card, a Vancouver–Hanoi call planner |
| Family voice book (child) | Co-used, no text, family photos and voices. Off by default before 24 months. Touch-to-match from 24 months. |
| Optional AI | Parent-approved drafts only |
| Privacy | Private family space, export, deletion, consent records, no child voice |

### 1.4 Non-goals

| Non-goal | Reason |
|---|---|
| Scoring, grading, or judging Victoria's speech or pronunciation | Not reliable under 3; the brief forbids failure labels (Phase 1 F.2) |
| Listening to Victoria through a microphone | Data minimisation (Phase 1 H9) |
| Diagnosing or screening for delay | The brief and the plan forbid it |
| Comparing Victoria with norms or with monolingual counts | Not valid for bilingual children (Phase 1 D.3) |
| Maximising app use, streaks, rewards | The brief forbids engagement mechanics |
| French content | Deferred (Phase 1 H2) |
| Accounts for grandparents | Not in R1 (Phase 1 H6) |
| A product for other families | Private family use only. If this changes, §15 and Phase 3 must be reviewed again (Phase 1 Appendix 3). |

### 1.5 Success measures (not engagement metrics)

| ID | Measure | Target (P) | How it is read |
|---|---|---|---|
| SM-1 | Days per week each parent marked at least one heritage activity "done" | Stays at 5 or more | Parent-reported, weekly |
| SM-2 | Real moments logged per month, all languages together | Rising or steady; no target number | Log counts by type |
| SM-3 | Grandparent contacts per week, each side | 2 or more "when feasible" (plan) | Contact log |
| SM-4 | Child-mode minutes per day | **Within the parent-set limit on 100% of days**; lower is fine | Session log |
| SM-5 | Parent satisfaction at the monthly review ("The plan helped this month": yes / partly / no) | "Yes" or "partly" in most months | Monthly review |

No measure rewards more screen time or more app opens.

---

## 2. User personas and caregiver roles

| Persona | Facts used | Goals | Frustrations to avoid | Product role |
|---|---|---|---|---|
| **Victoria** | Born 2025-06-03. 17–28 months during the plan. Daycare in English on weekdays. Hears KO from Mom and VI from Dad, 30+ minutes each a day. | Warm play, familiar voices, being understood in any language | Pressure to speak, being corrected, screens that replace people | Learner. Uses only the co-used voice book (from 24 months by default). Has no account. |
| **Jeanette (Mom)** | Korean. Morning routine and breakfast, meals, play, outings, reading, emotional talk. Speaks English with David. | Fresh Korean phrases and songs for each theme; a quick way to note what Victoria did | Long screens, nagging reminders, quizzes | Parent admin. Korean content approver. |
| **David (Dad)** | Vietnamese (Hanoi). Dinner, play, bath, bedtime, family conversations, weekends. Victoria calls him "bố". | Natural Northern Vietnamese phrases for dinner, bath, and bedtime; Zalo calls with his parents | Southern words, wrong tones in TTS, guilt on late-work days | Parent admin. Vietnamese content approver. |
| **Korean grandparents** | Live in Vancouver. Use KakaoTalk. | Songs (곰 세 마리), stories, photo album, pretend play, in-person visits | Complex technology | Receive prompts in Korean from a parent. **Optional** grandparent account with the dashboard in Korean (FR-100, FR-101). Their voices can be recorded or uploaded. |
| **Vietnamese grandparents** | Live in Vietnam (Hanoi time). Use Zalo. | Songs (Con cò bé bé), cooking words, family talk, video calls | Complex technology; calls at bad hours | Receive prompts in Vietnamese from a parent. **Optional** grandparent account with the dashboard in Vietnamese (FR-100, FR-101). Their Zalo voice messages can be uploaded. |
| **Daycare** | English. | — | — | Context only. The product never contacts daycare. |

### 2.1 Roles

| Role | Who | Rights | Status |
|---|---|---|---|
| Parent admin | Jeanette, David | Everything: plan, log, content, recordings, settings, export, delete | C |
| Content approver | Jeanette for KO; David for VI | Mark phrases "approved" in their language | P |
| Speaker | Parents, grandparents | Their recordings can be stored, after a consent record (FR-045) | C |
| Child mode | A device mode, not a person | Plays approved voice-book content only | C |
| Grandparent (optional account) | Korean and Vietnamese grandparents | Limited rights (FR-101) | C (operator), R1 |
| Other caregiver (for example a babysitter) | — | — | Later (U-6) |

---

## 3. User journeys

Times are Vancouver time unless stated. All data is fictional.

### 3.1 Typical weekday — Tuesday 2027-01-12 (Victoria is 19 months; theme: requesting and choosing)

| Time | Who | What happens | Requirements |
|---|---|---|---|
| 21:00 Mon | System | It builds Tuesday's plan from Monday's log (the golden fixture, §11.6). | FR-059 to FR-072 |
| 06:40 | Jeanette | She opens the Today view: 4 Korean activities. Top: "Breakfast — when she reaches for something, say **줘?** and wait. *New concept: want.*" | FR-015, FR-016 |
| 07:05 | Jeanette | Victoria reaches and says "juh". Jeanette taps **Log → Word attempt** on the activity. It takes 3 taps. | FR-023 |
| 07:10 | Jeanette | She marks breakfast **Done**. The system records exposures for "want (KO)". | FR-017, FR-018 |
| 09:00–15:30 | — | Daycare. No reminders are sent. | FR-036 |
| 16:10 | Jeanette | Reminder: "On the walk, if you see a dog, say **멍멍이!** and point." She snoozes it 30 minutes. | FR-035, FR-037 |
| 17:30 | David | He opens the **Dinner guide**: chuối, xong rồi, muốn, bánh. Each has a trigger, an example, and what to say back. | FR-071 |
| 18:10 | David | Victoria says "nana" for the banana. He recasts: "Ừ, banana — chuối! Đây này." He logs **Responded without words + English word "nana"**, with languages VI and EN. | FR-023, FR-068 |
| 18:40 | David | He marks dinner **Done** and adds an **Adapted** note: "used the yogurt instead of the cookie". | FR-017 |
| 19:30 | David | Bath. He does the bath activity and marks it **Done**. | FR-017 |
| 20:30–06:30 | — | Quiet hours. No reminders. | FR-036 |
| 21:00 | System | It builds Wednesday's plan. | FR-059 |

### 3.2 Weekend — Saturday 2027-01-16

| Time | Who | What happens | Requirements |
|---|---|---|---|
| 09:00 | Jeanette | The Week view shows "Korean grandparents visit, 11:00". The grandparent prompt for this week is in Korean: a pretend-shopping game with toy fruit, and 3 phrases. | FR-021, FR-040, FR-058 |
| 09:05 | Jeanette | She taps **Share** and sends the prompt to her mother on KakaoTalk. | FR-058 |
| 11:00–13:00 | Grandparents | Pretend shopping in Korean. Afterwards, Jeanette logs a **Grandparent contact (KO, in person)** and one observation: "Understood **사과** — gave the apple to Halmeoni". | FR-023, FR-040 |
| 17:30 | David | The call planner shows "Zalo call: 18:00 Vancouver = 09:00 Sunday Hanoi". Call plan: greet → show a toy → sing Con cò bé bé. | FR-041 |
| 18:00 | David | The call takes 10 minutes. He logs a **Grandparent contact (VI, video)**. Then he uploads Bà nội's Zalo voice message (a song) and links it to her voice-book page. | FR-040, FR-080, FR-045 |
| Sunday | Both | Sunday is marked a **light day** because of a family outing. The plan shows 1 activity per parent. | FR-067 |

### 3.3 Monthly review — Sunday 2027-01-31

| Step | Who | What happens | Requirements |
|---|---|---|---|
| 1 | System | On 2027-01-29 a "January review" card appears on the Today view. | FR-030 |
| 2 | Both parents | They open it together. It takes about 5 minutes. It shows the plan's 6 items, each with **more / about the same / not sure** and a note. There are no scores. | FR-030 |
| 3 | System | Summary: logged moments by type, **all languages together**; new words and attempts listed by language; favourite activities; grandparent contacts (KO 7, VI 4). | FR-030, FR-026 |
| 4 | David | He writes a grandparent note from the last Zalo call: "Bà nội says she waves bye-bye now." | FR-030 |
| 5 | Jeanette | She writes a concern note: "Still few words in English at daycare?" The review shows the **"Talk with your doctor"** link and the not-a-diagnosis text. Nothing else changes. | FR-031, FR-032 |
| 6 | Both | Adjustment: "Repeat January for 1 more week" (Victoria loves the shopping game). February then starts on 2027-02-08. | FR-022 |
| 7 | System | It saves the review. The next month's theme shows "Body parts and actions, from 2027-02-08". | FR-030 |

### 3.4 Other journeys (short)

| Journey | Summary | Requirements |
|---|---|---|
| A parent is away | David travels from 2027-03-02 to 03-05. He sets **Away**. His dinner activities are offered to Jeanette in Korean, or skipped. He gets no reminders. | FR-019, FR-039 |
| The voice book unlocks | On 2027-06-03 the dashboard says the voice book is now available by default. The parents set a 5-minute session limit and choose 4 photo pages. | FR-003, FR-004 |
| A new recording | David records "Con muốn uống nước à?". He listens, keeps it, and it replaces the TTS version for that phrase. | FR-073 to FR-076 |

---

## 4. Functional requirements (index)

The full text, acceptance criterion, status, and release of each FR are in the specification sections. This table is the index.

| FR range | Area | Section |
|---|---|---|
| FR-001 – FR-014 | Child experience (family voice book) | §6 |
| FR-015 – FR-032 | Parent dashboard, log, monthly review | §7 |
| FR-033 – FR-042 | Reminders and scheduling | §8 |
| FR-043 – FR-048 | Family roles and permissions | §9 |
| FR-049 – FR-058 | Curriculum and content | §10 |
| FR-059 – FR-072 | Adaptive routine rules and dinner guide | §11 |
| FR-073 – FR-082 | Speech and audio | §12 |
| FR-083 – FR-091 | AI functions | §13 |
| FR-092 – FR-099 | Privacy and safeguarding | §15 |
| FR-100 – FR-103 | Added after the operator's answers (2026-10-25): interface language, grandparent role, Android tablet launcher, always-on family display | §7.4, §9, §6.3, §8 |

---

## 5. Non-functional requirements

| ID | Requirement | Acceptance criterion | Status | Release |
|---|---|---|---|---|
| NFR-001 | Child mode never accesses the microphone or camera. No recording of Victoria's voice is stored. | In a full child-mode session on each supported platform, no permission prompt appears. A code review finds no capture call in child mode. | C | R2 |
| NFR-002 | Family data is stored and processed in Canada where a service offers it. Every exception is listed in the service register (FR-096). **Operator constraint (2026-10-25):** the product runs on the family's existing Hostinger hosting, in a Docker container. Hostinger lists no Canadian data centre (VPS regions: USA, Europe, Asia, Brazil), so the main data store will be outside Canada. The operator accepted this (U-8). | Phase 3 service register lists each service, its region, and the reason for any non-Canadian region. | C | R1 |
| NFR-003 | All family data and recordings are encrypted in transit and at rest. | A security review confirms both for every store and every network path. | C | R1 |
| NFR-004 | Parent sign-in is phishing-resistant or uses a second factor. Sessions end after 30 days without use and can be revoked from settings. | Test: sign-in without the second factor fails; a revoked session loses access at its next request. | P | R1 |
| NFR-005 | The Today view and the family display (FR-103) are usable within 2 seconds on the family tablet on home Wi-Fi (75th percentile). | Measured on the family tablet before R1. | P | R1 |
| NFR-006 | In child mode, sound starts within 300 ms of a tap on a cached page. | Measured on the family tablet or phone. | P | R2 |
| NFR-007 | Child mode plays cached pages without a network. The Today view shows the current plan without a network (read-only), and status changes made offline are saved when the network returns. | Test with network off: the voice book plays; marking "done" offline appears after reconnection, and no change is lost. | P | R1 (dashboard) / R2 (child) |
| NFR-008 | The dashboard meets WCAG 2.2 level AA. | An accessibility audit before R1. | P | R1 |
| NFR-009 | Child-mode touch targets are at least 25% of the shorter screen side (2–4 tiles) and at least 12% (5–6 tiles), with gaps between tiles. | Layout check on the family devices at each tile count. | P | R2 |
| NFR-010 | All audio is levelled to one loudness target, so no clip is much louder than another. The in-app level never goes above that target. A parent sets the level. | Measurement: every stored clip is within ±2 dB of the target. | P | R1 |
| NFR-011 | Supported platforms: **the family's always-on Android tablet through the launcher app (FR-102)** is the main device, for the family display, reminders, the dashboard, and the voice book. Desktop and phone browsers can open the dashboard, but phones get no reminders by default (operator: phones are "too much distraction"). Support covers the latest two major Android versions. | Test matrix in Phase 3, run on the family tablet before each release. | C | R1 |
| NFR-012 | No logged observation, status change, or recording is lost. There is a daily backup, and a restore is tested before R1 and every 3 months. | A restore drill brings back a test family completely. | P | R1 |
| NFR-013 | The planner is deterministic: the same family state on the same date gives the same plan. | Run the golden fixture (§11.6) 100 times; every output is the same. | C | R1 |
| NFR-014 | Adding a language (for example French) needs content and settings only, with no change to the structure of the family data. | A design review in Phase 3 shows that French can be turned on by configuration. | C | R1 |
| NFR-015 | All scheduling uses the family time zone (America/Vancouver), including the daylight-saving changes. The call planner also uses Asia/Ho_Chi_Minh (Hanoi). | Tests around the March and November clock changes, and the call planner cases in FR-041. | C | R1 |
| NFR-016 | No unapproved phrase reaches a parent in a prompt, reminder, dinner guide, or voice book. | Test: a draft phrase never appears in any output surface. | C | R1 |
| NFR-017 | Hosting uses the family's existing Hostinger plan (one more Docker container). Paid services use free or lowest-cost options, and AI features stay off unless a parent turns them on (U-1). | Phase 3 cost estimate shows no new hosting cost and lists the monthly cost of each paid service. | C | R1 |
| NFR-018 | Planner settings (review gaps, caps, pause limits, maximum activities) are configuration values, not fixed in code. | A parent changes a value in settings, and the next plan uses it. | P | R1 |
| NFR-019 | A typical observation is logged in 3 taps or fewer and within 10 seconds. A parent reads the Today view in about 20 seconds. | A usability check with Jeanette and David before R1. | P | R1 |
| NFR-020 | The dashboard interface is available in **English, Korean, and Vietnamese** (FR-100); English is the default. Hangul and Vietnamese diacritics show correctly everywhere: screens, notifications, calendar events, printed cards, and exports. | A test string set ("다 먹었어", "Con muốn uống nước à?", "bà nội") renders correctly on every output, in each interface language. | C | R1 |

---

## 6. Child experience specification (family voice book)

**Purpose.** A small, co-used picture book with family photos and family voices. It supports live play. It never replaces it. Approved in Phase 1 (H1, H3, D.1).

### 6.1 Rules for the child surface

- No written text, no menus, no scores, no ads, nothing that plays by itself.
- A parent starts it and sits with Victoria. It ends by itself.
- It is **off by default before 2027-06-03** (24 months), because the Canadian Paediatric Society advises no screen time under 2 except video chat.

### 6.2 Requirements

| ID | Requirement | Acceptance criterion | Status | Release |
|---|---|---|---|---|
| FR-001 | Child mode is a separate full-screen surface. Only a signed-in parent can start it, from the dashboard. | No link, URL, or gesture opens child mode without a parent session. | C | R2 |
| FR-002 | Child mode shows no written text (letters, numbers, or words). | A visual review of every child-mode screen finds no text. | C | R2 |
| FR-003 | Before Victoria is 24 months (2027-06-03), the "Start voice book" button is off. A parent can turn it on early only after reading a short summary of the CPS, CDC, and AAP guidance and confirming "I will use it with her". The system stores the parent's name and the date. | Before the date, the button is off until the confirmation exists. On or after the date, the button is on by default. The confirmation shows in settings. | C (default off) / P (wording) | R2 |
| FR-004 | A parent sets a session limit (default 5 minutes, range 1–15) and a daily limit (default 10 minutes, range 1–30). At the limit, a short "bye-bye" sound plays and child mode closes. The limit cannot be extended from child mode. | Test: a session ends at the limit; the daily total never goes above the daily limit; no child-mode control extends either. | C (limit exists) / P (numbers) | R2 |
| FR-005 | Leaving child mode needs a parent gate: two fingers held for 3 seconds (or another gesture of the same difficulty). Single taps, swipes, palm touches, and rapid tapping do not leave child mode. | Test with 100 random toddler-style touch sequences: none leaves child mode. | P | R2 |
| FR-006 | A page shows one real photo full screen. A tap plays the phrase for that page. A tap during playback does nothing. | Test: rapid taps play the clip once; a tap after the end plays it again. | C | R2 |
| FR-007 | The home view shows 2–6 large photo tiles. A parent chooses which pages and how many. | A parent sets 4 pages; child mode shows exactly those 4. | P | R2 |
| FR-008 | Audio for a page follows the speaker preference order for that language (FR-076). TTS is used only if TTS is on and approved for that language (FR-077, FR-078). If no audio is available, the page is hidden. | Tests for each case: family recording, approved TTS, none (page hidden). | C | R2 |
| FR-009 | Grandparent pages show a grandparent's photo and play their recording (greeting, song, or story). | A page linked to Bà nội's song plays it. | C | R2 |
| FR-010 | Song pages play audio with one still photo. The screen dims during the song. | Test: the screen brightness or overlay dims during a song and returns at the end. | P | R2 |
| FR-011 | Touch-to-match (from 24 months, or later if a parent chooses): the system plays a word and shows 2 photos (3 when a parent allows it). A touch on any photo plays that photo's name. A touch on the target also plays a short gentle sound. There is no negative sound and no score. Each touch on the target is logged to the parent log as "picked in voice book" (weak evidence). | Tests: a wrong touch plays the touched item's name and nothing negative; a target touch logs one "picked" entry; nothing shows a count to the child. | C | R2 |
| FR-012 | A page can carry a two-word phrase ("more rice") instead of a single word, from the April theme onward. | A parent assigns a phrase recording to a page; it plays. | C | R2 |
| FR-013 | No rewards, stars, streaks, counters, levels, or praise animations. After a page plays, nothing else plays until the next tap. | Visual and behaviour review: none of these elements exists; nothing plays without a tap. | C | R2 |
| FR-014 | Child mode never asks for microphone or camera permission and never records (same as NFR-001). | See NFR-001. | C | R2 |

### 6.3 Android tablet launcher

The family uses an **Android tablet** for the voice book. The operator asked for an Android app (APK) that works as the tablet's launcher and goes straight into the product (2026-10-25). Building it is Phase 4 work; this section only states the requirement.

| ID | Requirement | Acceptance criterion | Status | Release |
|---|---|---|---|---|
| FR-102 | **Tablet launcher app**: an Android app that can be set as the tablet's home (launcher) app. When the tablet starts or the home button is pressed, it opens the product directly. It shows the family display (FR-103) when idle, the dashboard when a parent taps it, and the voice book after a parent starts it (FR-001). In the voice book, Android's home, back, and recent-apps buttons do not leave the app; only the parent gate (FR-005) does. A parent can reach Android settings and switch back to the normal launcher behind the same parent gate. The launcher app never uses the microphone or camera in child mode (NFR-001). | Tests on the family tablet: after a restart the product opens directly; in the voice book, home/back/recent do not leave; the parent gate opens Android settings; changing the default launcher back works. | C | R1 (launcher, family display, dashboard) / R2 (child-mode lock) |

---

## 7. Parent dashboard specification

### 7.1 Today, tomorrow, week (brief §6A, §6C)

| ID | Requirement | Acceptance criterion | Status | Release |
|---|---|---|---|---|
| FR-015 | The Today view shows: Victoria's age in months; the month's theme; a "Jeanette" list and a "David" list of activities; a link to the dinner guide; any grandparent item for today; the next reminders; and how many activities are done. | On a 390-pixel-wide phone screen, all of these show without horizontal scrolling. The values match the plan for that day. | C | R1 |
| FR-016 | Each activity shows: person; language; slot and time; the real-life trigger; what to say (target language, plus an English meaning); what to say back (a recast example); "new" or "familiar"; and the reason it was chosen (FR-069). The product never makes an activity that asks a parent to speak English to Victoria. | Every generated activity has all fields. A test over 30 generated days finds no English-language activity for a parent. | C | R1 |
| FR-017 | Each activity can be marked **Done** or **Skipped** with one tap, or **Moved** (to another slot or day) or **Adapted** (with a short note). | Each action works with the stated number of taps; the status and note are saved. | C | R1 |
| FR-018 | Marking an activity Done records one exposure for each concept and language in it, with the date and the person. | After "Done", the exposure history shows one entry per concept-language pair. | C | R1 |
| FR-019 | **Swap**: a parent can move one activity, a slot, or a whole day to the other parent. The activity's language changes to the receiving parent's language, and its phrases change with it. | Test: a VI dinner activity swapped to Jeanette shows Korean phrases for the same concepts. | C | R1 |
| FR-020 | A read-only **Tomorrow** preview shows tomorrow's plan as it would be built now. | After a status change today, the preview changes to match. | C | R1 |
| FR-021 | A **Week** view shows the theme, each day's slots and people, and planned or done grandparent contacts. | The week view matches the daily plans for the same 7 days. | C | R1 |
| FR-022 | **Repeat this month**: a parent can extend the current theme by 1–4 weeks, or move on to the next theme early. Victoria's age never moves the theme forward by itself. | Test: extending January by 1 week moves February's start date by 7 days; at 20 months the January theme still shows if it was extended. | C | R1 |

### 7.2 Observation log (brief §6F)

| ID | Requirement | Acceptance criterion | Status | Release |
|---|---|---|---|---|
| FR-023 | **Quick log**: from an activity or from a "+" button, a parent records an observation with: concepts (none, one, or several — for example both "more" and "water" in "more 물"), language or languages (KO, VI, EN, or several), observation type (FR-025), person, date and time (default now), and an optional note. | From an activity, logging a "word attempt" takes 3 taps or fewer. The saved entry has all fields. | C | R1 |
| FR-024 | An observation without a concept is allowed (for example, a new gesture). A parent can link it to a concept later. | Save without a concept; link it later; the concept's history shows it. | C | R1 |
| FR-025 | Observation types are fixed: Exposed (system), No response seen, Not assessed / unclear, Responded without words, Picked in voice book (system, R2), Understood (parent-confirmed), Word attempt, Spontaneous word, Combination, Parent concern. Each type has a fixed evidence strength (§11.2). "No response seen" and "Not assessed" never count against anything. | The type list matches exactly. The planner tests show that these two types do not change any schedule. | C | R1 |
| FR-026 | The **Log** view filters by language, type, concept, and month. Totals show all languages together. No chart or number compares Victoria with norms or compares one language with a monolingual count. | Visual review. The total for a month equals the sum across languages. | C | R1 |
| FR-027 | Parents add and remove **interest tags** (for example "animals", "dogs", "shopping game"). The planner uses them (FR-063, FR-064). | Add a tag; the next plan prefers matching concepts (fixture case). | C | R1 |
| FR-028 | A parent can flag a concept "**seems hard / not interested**". The flag can be removed. | Set the flag; the planner's pause rule can use it (FR-064). | C | R1 |
| FR-029 | When strong evidence is logged (Understood, Spontaneous word, Combination), the Today view shows a quiet note to the parents for one day (for example "Victoria said sách yesterday"). There are no badges or points. | The note appears the next day only, and disappears after that. No badge element exists. | P | R1 |

### 7.3 Monthly review and milestones (brief §6G)

| ID | Requirement | Acceptance criterion | Status | Release |
|---|---|---|---|---|
| FR-030 | **Monthly review**: in the last 3 days of a theme, a review card appears. It shows the plan's 6 items, each answered **more / about the same / not sure**, with a note. It shows an automatic summary: logged moments by type, all languages together; new words and attempts listed by language; favourite activities; grandparent contacts by side. Parents can add grandparent notes and adjustments (repeat the month, change caps). The review is saved and can be read later. | Test: the card appears on the right days; the summary numbers match the log; the saved review can be opened later and shows the same content. | C | R1 |
| FR-031 | **"Talk with your doctor" page**: static content with when to talk to Victoria's doctor; a short summary of CDC milestones at 18 months, 2 years, and 30 months, with links; the CPS screen-time guidance link; and a BC health contact (HealthLink BC, 8-1-1). The page shows **no Victoria data**. It is linked from the log, the review, and the concern note. | Visual review: no family data on the page; the links work; the content shows a "last checked" date. | C | R1 |
| FR-032 | The log, the review, the summary, and the milestone page all show: "This is a family record, not a test or a diagnosis." | Visual review of each of the 4 screens. | C | R1 |

### 7.4 Interface language

| ID | Requirement | Acceptance criterion | Status | Release |
|---|---|---|---|---|
| FR-100 | Each adult chooses the dashboard interface language: **English, Korean, or Vietnamese** (default English). The choice changes menus, labels, help text, reminders, and printed cards for that adult. Learning content (phrases for Victoria) does not change: Korean phrases stay Korean and Vietnamese phrases stay Vietnamese. Every Korean interface text is approved by Jeanette and every Vietnamese interface text by David before release (the same rule as FR-056). Each phrase still shows its meaning in the adult's interface language. | Test: switch to Korean, then Vietnamese; every screen in §16.1 shows no untranslated text; Victoria's phrases stay the same; the meanings change language. | C | R1 |

---

## 8. Reminder and scheduling requirements

| ID | Requirement | Acceptance criterion | Status | Release |
|---|---|---|---|---|
| FR-033 | **Routine slots** are editable for weekdays and weekends. The defaults are the plan's: breakfast 06:30–08:30 (Jeanette, KO), daycare 09:00–15:30 (no activities), walk and toys 16:00–17:00 (either parent), dinner and play 17:00–19:00 (David, VI), bath and bedtime 19:00–20:30 (KO and VI in separate routines). | The defaults match the plan's table. A changed time is used in the next plan. | C | R1 |
| FR-034 | Reminders appear **on the family tablet** (FR-103) by default: a short chime and a large card naming the parent, the language, and the phrase. Phone notifications and the calendar feed (FR-038) are off by default; a parent can turn them on. | With default settings, reminders appear only on the tablet. Turning on a phone channel sends them there too. | C (operator 2026-10-25) | R1 |
| FR-035 | Each reminder names a real trigger and a phrase, in the form "At [slot], when [trigger], say [phrase] and wait." It never says only "practise". | All reminder templates follow the form. A test over 30 days finds no reminder without a trigger. | C | R1 |
| FR-036 | Each parent has a maximum number of **chime** reminders a day (default 3, range 0–6) and quiet hours (default 20:30–06:30). The silent language banner on the family display (FR-103) is not a chime and does not count. No chime sounds during the daycare slot or quiet hours, or for a parent who is away. | Tests: the 4th chime of a day does not sound with the default; none sounds in quiet hours or the daycare slot; the banner stays visible. | C (limits exist) / P (numbers) | R1 |
| FR-103 | **Always-on family display** (the idle screen of the tablet): a calm, large-text screen for the adults with (1) a constant language banner for the current slot, for example "Bố → Tiếng Việt · Mẹ → 한국어", with each parent's name; (2) the current slot's 1–3 phrases with their meanings; (3) the next activity and its time; (4) one-tap Done and Log. It has no animation, no video, no sound except reminder chimes (FR-036), and no child-facing pictures, so it does not draw Victoria's attention. It dims during the bath and bedtime slot and turns the screen off in quiet hours. Settings, content approval, export, and deletion on the tablet need a parent unlock (NFR-004). | Tests on the tablet: the banner always shows the correct people and languages for the current slot (and the swapped person after FR-019); no element moves on screen except the clock; the screen is dim in the bedtime slot and off in quiet hours; settings ask for a parent unlock. | C (operator) / P (layout, dim and off rules) | R1 |
| FR-037 | From a reminder or the dashboard, a parent can snooze (15, 30, or 60 minutes) or move the activity (to another slot or tomorrow) in one tap. | Each option works from both places. | C | R1 |
| FR-038 | Each parent has a private **calendar feed** with the routine slots and that day's focus for the next 7 days. The feed address is secret and can be replaced. | A calendar app shows the events. After the address is replaced, the old address returns nothing. | C | R1 |
| FR-039 | **Away**: a parent sets away dates. Their activities are offered to the other parent (as a swap) or skipped. The away parent gets no reminders. | Test: with David away, dinner activities show as offers to Jeanette; David receives nothing. | C | R1 |
| FR-040 | **Grandparent contacts**: the week plan has a Korean-side contact and a Vietnamese-side contact (target 2 or more a week for each side, "when feasible"). The responsible parent gets the reminder. A parent logs each contact with side, kind (in person, video, voice message, phone), and date. The count shows as information, never as a quota. | Logging a contact updates the week view and the monthly summary. No "behind" message exists. | C | R1 |
| FR-041 | **Call planner**: it shows each proposed Vietnamese call time in Vancouver time and Hanoi time, with daylight saving applied, and a 3-step call plan (greet, show a toy or photo, sing one song). | Test cases: 2027-01-16 18:00 Vancouver → 2027-01-17 09:00 Hanoi; 2027-07-10 18:00 Vancouver → 2027-07-11 08:00 Hanoi. | C | R1 |
| FR-042 | Skipped or moved activities never show as "missed". The week view shows neutral counts (done, skipped, moved). | Visual review: the word "missed" and red failure colours do not appear. | C | R1 |

---

## 9. Family roles and permissions

| ID | Requirement | Acceptance criterion | Status | Release |
|---|---|---|---|---|
| FR-043 | The family space has two parent admins, Jeanette and David, with equal rights. | Both can do every action in §7, §8, §10, §12, §15. | C | R1 |
| FR-044 | Joining is by invitation only. There is no public sign-up into the family space. | An uninvited sign-in cannot see any family data. An invitation expires after 7 days. | C (invite only) / P (7 days) | R1 |
| FR-045 | **Recording consent**: before any recording of a person is saved, a consent record exists for that speaker: who, the date, and how consent was given. For a grandparent, a parent records the consent that the grandparent gave. | Test: saving a recording for a speaker without consent is blocked with a clear message. | C | R1 |
| FR-046 | Content for grandparents reaches them through a parent (share text, a voice message, or a printed card). A grandparent account is **optional** (FR-101); no grandparent ever needs one. | Every grandparent prompt can be shared and printed without a grandparent account. | C (revised by the operator 2026-10-25) | R1 |
| FR-047 | Child mode can read only approved voice-book content. It cannot read the log, the plan, reviews, or settings. | A security test from child mode cannot reach any of these. | C | R2 |
| FR-101 | **Grandparent account (optional)**: a parent can invite a grandparent. The grandparent signs in with the same strong sign-in as parents (NFR-004) and uses the dashboard in their chosen language (FR-100). A grandparent can: see the week plan and their side's prompts; log a grandparent contact; log an observation; record or upload their own voice with consent already on file. A grandparent cannot: change the plan, content, or settings; see other adults' consent records; export or delete data; start child mode. | Security tests: each allowed action works; each blocked action is refused. A parent can remove the account, and the grandparent's recordings follow FR-048. | C (operator) | R1 |
| FR-048 | Either parent can delete any speaker's recordings. If a speaker withdraws consent, a parent records it, and all that speaker's recordings are removed from use at once and deleted from storage and backups within 30 days. | Test: after withdrawal, the recordings never play; storage shows them gone within 30 days. | C (withdrawal) / P (30 days) | R1 |

---

## 10. Curriculum and learning-content model

### 10.1 Content structure

`Monthly theme` → `Concept` → `Phrase` (per language and situation) → `Recording` (per speaker and version) → used by `Activities`, the `Dinner guide`, `Reminders`, and `Voice-book pages`. Observations attach to a concept and to one or more languages, including mixed-language ones.

### 10.2 Requirements

| ID | Requirement | Acceptance criterion | Status | Release |
|---|---|---|---|---|
| FR-049 | A **concept** is one meaning. It has: name; kind (person, food, object, action, routine phrase, feeling, description, position, question, play script); one or more theme months; situation tags (breakfast, dinner, bath, bedtime, walk, play, call); and an optional family photo. | Every starter concept has every field except the optional photo. | C | R1 |
| FR-050 | A **phrase** belongs to one concept, one language, and one situation. It has: target-language text; English meaning; an example sentence; a recast example ("what to say back"); a regional form; and a review state (FR-056). One concept can have different phrases for different situations (for example "all done": 다 먹었어 after a meal, 다 했어 after an activity). | The "all done" concept has at least the two Korean phrases above. | C | R1 |
| FR-051 | Languages at launch: KO and VI for parent content; EN for meanings, logging, and the interface. French exists in settings but is **off** (deferred). | French cannot be chosen for content in R1. Turning it on needs a setting only (NFR-014). | C | R1 |
| FR-052 | Vietnamese content uses **Northern (Hanoi)** forms by default (for example bố, mẹ, bóng, mũ, cốc, bé). | A content check finds no Southern-only form in the starter set and the first three themes. | C | R1 |
| FR-053 | **Family word overrides**: the parents can replace any word or phrase with the family's own word (for example a nickname for Victoria, or a family word for a grandparent). The override is used everywhere. | Test: an override changes the Today view, reminders, dinner guide, voice book, and print card. | C | R1 |
| FR-054 | The **starter set** is the 30-entry list from Phase 1 D.5, with Hanoi forms and "bố" for Dad. It is the November content. | All 30 concepts load with KO and VI phrases in the "draft" state for parent approval. | C | R1 |
| FR-055 | Each monthly theme has a concept set of 15–25 concepts, prepared and approved before the theme starts (§17). Parents can add or remove concepts. | Each theme has 15–25 approved concepts 7 days before its start date. | C (themes) / P (count, 7 days) | R1 |
| FR-056 | Every phrase starts as **draft**. Only the language's content approver (Jeanette for KO, David for VI) can mark it **approved**. Only approved phrases appear in activities, reminders, the dinner guide, cards, and the voice book. | Test: a draft phrase never appears in those outputs (NFR-016). | C | R1 |
| FR-057 | **Parent phrase cards** ("how to say it") for each theme: child-directed phrases, recast examples, songs, and short games. Prompts are models and choices, not quizzes: at most 1 question for every 3 prompts in a day's activities. | A content check of 30 generated days finds the ratio respected. | C (no quiz) / P (ratio) | R1 |
| FR-058 | **Grandparent prompts** are written in the grandparents' language (Korean for the Korean side, Vietnamese for the Vietnamese side) and approved by the matching parent. Each has a **Share** action (copy text for KakaoTalk or Zalo) and a **Print** action (a one-page card: a picture, 3 phrases, 1 song). | A Korean prompt shares and prints with correct Hangul; a Vietnamese prompt with correct diacritics (NFR-020). | C (U-3) | R1 |

---

## 11. Adaptive lesson rules

### 11.1 Inputs

- Yesterday's plan and the status of each activity.
- Exposure history for each **concept-language pair**.
- Observations and their evidence strength.
- Interest tags and "seems hard / not interested" flags.
- The current theme, its concept set, and the order of the set.
- Routine slots, away dates, light days.
- Planner settings (NFR-018).

### 11.2 Observation states and evidence strength (Phase 1 taxonomy, confirmed)

| Type | Evidence strength | Effect on the planner |
|---|---|---|
| Exposed (system) | Input | Resets the review clock for the pair |
| No response seen | None | No effect |
| Not assessed / unclear | None | No effect |
| Responded without words | Weak | No effect on gaps |
| Picked in voice book (R2) | Weak | No effect on gaps |
| Understood (parent-confirmed, 2 or more situations) | Strong | Review gap becomes the "strong" gap |
| Word attempt | Medium | No effect on gaps |
| Spontaneous word | Strong | Review gap becomes the "strong" gap; a quiet note (FR-029) |
| Combination | Strong | As above |
| Parent concern | — | Goes to the monthly review only |

### 11.3 Requirements

| ID | Requirement | Acceptance criterion | Status | Release |
|---|---|---|---|---|
| FR-059 | The planner builds tomorrow's plan every evening at 21:00 family time, and again after any change to today's or tomorrow's state. The result is deterministic (NFR-013). | The golden fixture (§11.6) gives exactly the expected plan. | C | R1 |
| FR-060 | The unit of scheduling is a **concept-language pair**. "Days since last exposure" is counted for each pair. | A test case: "dog (KO)" last heard 5 days ago and "dog (VI)" last heard yesterday → only "dog (KO)" is due. | C | R1 |
| FR-061 | **Rule 1 — carry-over:** activities that were Skipped or Moved yesterday come first. An item carries over at most 2 days in a row; after that it becomes a normal due review. | Fixture: banana and all done (VI) carry over. A test: an item skipped 3 days in a row is no longer a carry-over. | C (rule) / P (2 days) | R1 |
| FR-062 | **Rule 2 — review:** a pair is due when it has had no exposure for **4 days or more** (the brief's rule). After strong evidence for that pair, the gap is **7 days**. | Fixture: dog (KO) due at 5 days; nose (KO) not due because the gap is now 7 days. | C (4 days) / P (7 days) | R1 |
| FR-063 | **Rule 3 — new concepts:** a global cap of **2 new concepts a day** and **8 in any 7 days**, counted by concept, not by language. A new concept goes into both parents' heritage slots on the same day where slots exist. The planner chooses from the current theme's set, not yet introduced: interest-tag matches first, then the set order. | Fixture: "want" and "cookie" are new, each in KO and VI. A test with 3 eligible concepts adds only 2. | C | R1 |
| FR-064 | **Rule 4 — pause and simplify:** a concept is paused for **14 days** when all three are true: 8 or more exposures in the last 14 days (all languages); no observation stronger than "none" in that time; and a parent flag "seems hard / not interested". A replacement is chosen: first an introduced, unpaused concept that matches an interest tag or has the same kind; if none exists, a new concept, which counts against the cap. | Fixture: "hat" is paused from 2027-01-12 to 2027-01-25, and "cat" replaces it. | C (rule) / P (numbers) | R1 |
| FR-065 | **Rule 5 — quiet return:** a paused concept returns as a normal review on the day after the pause ends. The parents see only the normal "reason" text ("back after a short break"). | Test: "hat" is eligible again on 2027-01-26 and is planned as a review that day (or on the first day with a free slot), with that reason. | C | R1 |
| FR-066 | **Rule 6 — order and limits:** each parent gets at most **4 activities a day** by default (range 1–6). Order: carry-over, due reviews (oldest first), replacements, new concepts. Items above the limit move to the next day. | Test: with 7 eligible items for one parent, 4 are planned and 3 move. | C (order) / P (numbers) | R1 |
| FR-067 | **Light day / no-plan day:** a parent can mark a day "light" (1 activity per parent) or "no plan" (nothing). Neither affects any evidence. | Test: a light day plans 1 per parent; the next normal day continues as if the skipped items were skipped once. | C | R1 |
| FR-068 | **Mixed languages:** an observation in any language counts for the concept, and for each language recorded. "Mixed" counts for each language named. An English word counts for the concept and for EN. | Fixture: "nana" (EN) at dinner counts for "banana" and EN, not for VI. | C | R1 |
| FR-069 | **Explanations:** every planned item shows the rule that chose it (for example "skipped yesterday", "not heard for 5 days", "new — matches 'animals'", "replaces 'hat' for 2 weeks"). | Every item in the fixture output has the expected reason text. | C | R1 |
| FR-070 | **Settings:** parents can change the review gaps, the caps, the pause numbers, and the activity limit, and can restore the defaults. Each change is recorded with who and when. | Change, see the effect in the next plan, restore, see the default again. | C | R1 |
| FR-071 | **Dinner guide:** every day, 4 items for the dinner slot's person and language. Order: carry-over items in that language, then new concepts (at most 2), then due reviews. If fewer than 4 are eligible, it adds familiar high-frequency concepts. Each item shows: who says it, the language, the meaning, a real trigger, an example sentence, how to respond to gestures or speech, and new or familiar (brief §6E). | Fixture: chuối, xong rồi, muốn, bánh, with all 7 fields. | C | R1 |
| FR-072 | The golden fixture (§11.6) is an automated test that must pass for every release. | The test exists and passes. | C | R1 |

### 11.4 Defaults (all editable, FR-070)

| Setting | Default | Status |
|---|---|---|
| Review gap | 4 days | C |
| Review gap after strong evidence | 7 days | P |
| New concepts | 2 a day, 8 in 7 days, global by concept | C |
| Pause: exposures / window / length | 8 / 14 days / 14 days | P |
| Carry-over limit | 2 days | P |
| Activities per parent per day | 4 | P |
| Planner run time | 21:00 | P |

### 11.5 Notes

- **No "miss".** No input can make a concept "failed". The pause rule needs a parent flag; evidence alone never pauses a concept.
- **Theme changes.** When a theme ends, its concepts stay in review rotation. New concepts come from the new theme.
- **Ties.** When two items have the same priority, the older exposure comes first, then the theme's set order.
- **No hidden adaptivity.** The planner uses only the inputs in §11.1.

### 11.6 Golden fixture (from Phase 1 D.2, with Hanoi Vietnamese)

**Date:** plan for Tuesday 2027-01-12. Victoria is 19 months. Theme: January, requesting and choosing. Caps allow 2 new concepts. Interest tag: "animals".

**State before planning (Monday 2027-01-11 log and history):**

| Concept | Language | Monday activity | Status | Observation | Other history |
|---|---|---|---|---|---|
| water | KO | Breakfast | Done | Responded without words | — |
| more | KO | Breakfast | Done | Word attempt "deo" | — |
| banana | VI | Dinner | Skipped | — | — |
| shoes | VI | Getting ready | Done | No response seen | — |
| all done | VI | Dinner | Skipped | — | — |
| nose | KO | Bath | Done | Understood (also on Saturday with Grandma) | — |
| book | VI | Bedtime | Done | Spontaneous word "sách" | — |
| dog | KO | — | — | — | Last exposure 2027-01-07 (5 days) |
| hat | KO and VI | — | — | None stronger than "none" | 9 exposures in 14 days; flagged "not interested" |
| cat | KO | — | — | — | Introduced 2026-12-20; in rotation; last exposure 2027-01-09 |
| want, cookie | — | — | — | — | Not yet introduced; first two unintroduced concepts in the January set |

**Expected output for Tuesday 2027-01-12:**

| # | Concept | Language | Person | Slot | Reason (FR-069) |
|---|---|---|---|---|---|
| 1 | banana | VI | David | Dinner | Skipped yesterday |
| 2 | all done | VI | David | Dinner | Skipped yesterday |
| 3 | dog | KO | Jeanette | Walk | Not heard for 5 days |
| 4 | cat | KO | Jeanette | Walk | Replaces "hat" for 2 weeks (matches "animals") |
| 5 | want | KO | Jeanette | Breakfast | New |
| 6 | want | VI | David | Dinner | New |
| 7 | cookie | KO | Jeanette | Walk (snack) | New |
| 8 | cookie | VI | David | Dinner (dessert) | New |

**Also expected:**

- "hat" is paused from 2027-01-12 to 2027-01-25 and is eligible again on 2027-01-26.
- Not planned: nose (KO) and book (VI) because of the 7-day strong gap; water, more, and shoes because they were heard yesterday.
- Dinner guide (David, VI): **chuối** (banana), **xong rồi** (all done), **muốn** (want), **bánh** (cookie), in this order, with all 7 fields.
- Jeanette has 4 items (want, dog, cat, cookie). David has 4 items (banana, all done, want, cookie). This is within the limit of 4.
- Quiet note on the Today view: "Victoria said sách yesterday."

Note on activity grouping: the Today view groups items in the same slot into one activity card (for example, David's dinner card holds 4 items). The limit in FR-066 counts items.

---

## 12. Speech and audio requirements

| ID | Requirement | Acceptance criterion | Status | Release |
|---|---|---|---|---|
| FR-073 | A parent can **record** a phrase from the dashboard: record, listen, then keep or redo. Maximum length: 30 seconds for a phrase, 3 minutes for a song or story. | Each step works on the supported platforms (NFR-011). A recording over the limit stops at the limit. | C (record) / P (limits) | R1 |
| FR-074 | Each recording stores: speaker, language, phrase or page, version, date, and the consent record (FR-045). | Every saved recording has all fields. | C | R1 |
| FR-075 | **Replace**: a new version becomes active only after the parent keeps it. The last 3 versions are kept, and any version can be deleted or made active again. | Test: replace, go back to the previous version, delete the oldest. | C | R1 |
| FR-076 | **Speaker preference order** for each language (defaults: VI — David, then Vietnamese grandparents, then TTS; KO — Jeanette, then Korean grandparents, then TTS). Parents can change the order. | Test: with David's and Bà nội's recordings both present, David's plays by default; after reordering, Bà nội's plays. | C | R1 |
| FR-077 | **TTS fallback** is a setting for each language. It is **off** until a parent approves a voice for that language (FR-078). | With TTS off, a phrase without a recording has no audio and its voice-book page is hidden (FR-008). | C (preference) / P (off by default) | R1 |
| FR-078 | **TTS voice approval**: the language's approver listens to samples and approves one voice. A Vietnamese voice must be Northern. The approval can be withdrawn. | Test: without approval, no TTS audio plays in that language. | C | R1 |
| FR-079 | Playback has a "slow and clear" option at 0.9× speed with the pitch unchanged. The loudness follows NFR-010. | Test: slow playback is 0.9× and the pitch is the same. | C (option) / P (0.9×) | R1 |
| FR-080 | A parent can **upload** an audio or video file from a grandparent (for example, a Zalo or KakaoTalk voice message), choose the speaker, trim the start and end, and save the audio. Video is kept only as audio unless the parent chooses to keep the video. | Test: an uploaded voice message is trimmed and plays on a grandparent page. The consent check (FR-045) applies. | C | R1 |
| FR-081 | Audio is levelled when it is saved (NFR-010). | Test: two clips recorded at different levels play at the same loudness ±2 dB. | P | R1 |
| FR-082 | **Parent voice note to log** (R2): a parent records up to 30 seconds about Victoria (in English, Korean, Vietnamese, or mixed). The system suggests a log entry (concept, languages, type, note) for the parent to confirm or edit. The raw audio is deleted after confirmation unless the parent chooses to keep it. | Test: a voice note becomes a suggested entry; nothing is saved to the log until the parent confirms; the audio is gone after confirmation by default. | C | R2 |

Victoria's own voice is never recorded (FR-014, NFR-001).

---

## 13. AI functionality and limitations

**Principle.** AI is optional and off by default. It only makes drafts. A parent approves or declines every draft. Rules, not AI, make the daily plan (Phase 1 F.4, F.5).

| ID | Requirement | Acceptance criterion | Status | Release |
|---|---|---|---|---|
| FR-083 | Each AI feature has its own on/off setting, off by default. | A new family space has every AI feature off. | C | Later (except FR-085 with FR-082, R2) |
| FR-084 | **Phrase drafts**: input = concept, language, situation, theme, and the regional form. Output = 2–3 draft phrases with an English meaning, an example, and a recast example. All outputs enter the "draft" state (FR-056). | A generated phrase never appears in any output surface before approval. | C | Later |
| FR-085 | **Voice-note extraction** (for FR-082) suggests the concept, languages, observation type, and note. A parent confirms or edits every suggestion. | No log entry is saved without confirmation. | C | R2 |
| FR-086 | **Monthly summary draft**: a short narrative for the review. Every sentence links to the log entries it uses. The parent edits it before saving. | Each sentence has at least one link; an unlinked sentence is not shown. | C | Later |
| FR-087 | **Data sent to an AI service** never includes: Victoria's name or nickname, her date of birth, family members' names, photos, or any recording of a family member, except a parent's own voice note for FR-085. Names in text are replaced by placeholders before sending. | A test inspects every outgoing request and finds no blocked item. | C | R2 |
| FR-088 | **Blocked output**: any AI output that contains a clinical or diagnostic word (for example: delay, disorder, deficit, at risk, behind, abnormal, autism, therapy needed) or a quota phrase (for example "should be saying", "is behind") is not shown. The parent sees "This suggestion was hidden" and a link to the "Talk with your doctor" page. | A test set of outputs with these words is fully blocked. | C | R2 |
| FR-089 | The AI never changes the plan, content, settings, or log by itself. | A test: with all AI features on for 30 simulated days, no change exists without a parent action. | C | R2 |
| FR-090 | Every AI output shows what it was based on (for example "based on 12 log entries from January and the January theme"). | Each output has this line. | C | R2 |
| FR-091 | The AI never assesses, scores, or describes Victoria's development. | Covered by FR-088 tests and a content review. | C | R2 |

---

## 14. Data entities and relationships (conceptual)

This section names the information the product keeps and how the pieces relate. It is **not** a database design (brief §10).

| Entity | What it holds | Related to |
|---|---|---|
| Family | The private space, time zone (America/Vancouver), settings | Has adult members, one child profile, content, plans |
| Adult member | A parent; role; language; reminder settings; away dates | Belongs to Family; can be a speaker; marks activities; writes observations |
| Speaker | A person whose voice can be recorded (parents, grandparents) | Has consent records and recordings |
| Consent record | Who, when, how; withdrawn or not | Belongs to Speaker |
| Child profile | Victoria's display name, date of birth | Belongs to Family; has observations, interest tags, plans |
| Language | KO, VI, EN, FR (off); regional form for VI | Used by phrases, observations, adults |
| Monthly theme | Name, plan month, start and end dates (can be extended) | Has a concept set |
| Concept | One meaning; kind; situation tags; optional photo | Belongs to themes; has phrases; has exposure and observation history |
| Phrase | Text for one concept, one language, one situation; review state | Has recordings; used by activities and pages |
| Family override | A family's own word for a phrase or person | Replaces a phrase everywhere |
| Recording | Audio for a phrase or page; speaker; version | Belongs to Phrase or Page and to Speaker |
| Routine slot | Name, time, default person and language, weekday/weekend | Used by planned activities and reminders |
| Planned activity | Date, slot, person, language, items (concept-language pairs), reason, status, note | Belongs to a daily plan; creates exposures when done |
| Exposure | A concept-language pair heard on a date, from a done activity | Belongs to Concept and Child profile |
| Observation | Type, evidence strength, languages, optional concept, note, person, time | Belongs to Child profile |
| Interest tag / flag | A tag, or a "seems hard / not interested" flag on a concept | Belongs to Child profile |
| Reminder | Time, channel, text, state (sent, snoozed, moved) | Belongs to a planned activity and an adult |
| Grandparent contact | Side, kind, date, note | Belongs to Family |
| Grandparent prompt | Text in the grandparents' language; review state | Belongs to a theme |
| Voice-book page | Photo, phrase or song, kind (word, phrase, grandparent, song, match) | Uses recordings; enabled per child-mode settings |
| Child-mode session | Start, end, minutes, picks | Feeds the screen-time limit and "picked" observations |
| Monthly review | Answers to the 6 items, notes, summary, adjustments | Belongs to a theme |
| Planner settings | Gaps, caps, pause numbers, limits, change history | Belongs to Family |
| AI suggestion | Feature, input summary, output, decision (accepted, edited, declined) | Belongs to Family |

---

## 15. Privacy and safeguarding requirements

Legal basis (Phase 1 Appendix 3, not legal advice): a family-only app is very probably excluded from BC PIPA as "personal or domestic purposes". The product still follows strong practice by choice.

| ID | Requirement | Acceptance criterion | Status | Release |
|---|---|---|---|---|
| FR-092 | **Export**: one action exports all family data: log, plans, reviews, content and overrides, settings, consent records, and every recording as an audio file. The data formats are open and documented. | An export of a test family contains every entity in §14 and opens without the product. | C | R1 |
| FR-093 | **Delete the child profile**: a parent deletes Victoria's profile, log, plans, reviews, and child-mode history. The parent chooses to keep or delete family recordings. The deletion needs a typed confirmation, can be undone for 7 days, and is then permanent, including in backups within 30 days. | Test: data is gone from use at once; undo within 7 days restores it; after 30 days it is in no backup. | C (delete) / P (7 and 30 days) | R1 |
| FR-094 | **Delete the family space**: removes everything, with the same confirmation, undo, and backup rules as FR-093. | As FR-093. | C | R1 |
| FR-095 | **Retention**: parent voice notes are deleted after confirmation (FR-082) unless kept. AI request content is not stored by the product for more than 30 days. Everything else is kept until a parent deletes it. | Tests for each rule. | P | R1 |
| FR-096 | **Service register**: a settings page lists each outside service, what it does, what data it receives, where it processes data, and whether it keeps data or uses it for training. | The page exists and lists every service that Phase 3 chooses. | C | R1 |
| FR-097 | No advertising, third-party analytics, tracking pixels, or social-media trackers anywhere. | A network check of every screen finds no request to such a service. | C | R1 |
| FR-098 | **Screen-time guard**: child mode cannot start during a meal slot or within 60 minutes before the bedtime slot starts. | Test: at 18:00 (dinner) and 18:30 (bedtime at 19:00) the start button is off. | C | R2 |
| FR-099 | **Consent view**: parents can see every consent record and every recording per speaker. | The page lists all speakers with their consent and recordings. | C | R1 |

Related: FR-014, FR-032, FR-045, FR-047, FR-048, FR-087, FR-088, NFR-001 to NFR-004, NFR-012.

---

## 16. User interface descriptions and screen inventory

### 16.1 Parent screens

| Screen | Description | Main requirements |
|---|---|---|
| Family display (tablet idle screen) | Language banner for the current slot ("Bố → Tiếng Việt · Mẹ → 한국어"), current phrases and meanings, next activity, one-tap Done and Log; calm and static; dim at bedtime, off in quiet hours | FR-103, FR-034, FR-036 |
| Sign-in | Invitation link, then strong sign-in; a parent unlock on the tablet for settings, approval, export, and deletion | FR-044, NFR-004, FR-103 |
| Today | Age and theme at the top; "Jeanette" and "David" cards in slot order; each card has the phrase, trigger, what to say back, reason, and Done / Skip / Move / Adapt; a dinner-guide button; a grandparent item; a quiet note when there is one | FR-015 to FR-019, FR-029 |
| Tomorrow | The same layout, read-only | FR-020 |
| Week | 7 columns; slots, people, grandparent contacts; neutral counts | FR-021, FR-040, FR-042 |
| Dinner guide | 4 cards, each with the 7 fields; large text for use at the table | FR-071 |
| Quick log | A sheet: concept (pre-filled from the activity), language chips (KO / VI / EN / several), type chips, optional note, Save | FR-023 to FR-025 |
| Log | A list with filters; totals across languages; the not-a-diagnosis line | FR-026, FR-032 |
| Concept library | Theme sets; each concept's phrases by language and situation; review state; overrides; flags | FR-049 to FR-057, FR-028 |
| Recording studio | Record / listen / keep; versions; speaker order per language; TTS approval | FR-073 to FR-081 |
| Grandparents | This week's prompts (Share, Print); the call planner with both clocks; contact log; uploads | FR-040, FR-041, FR-058, FR-080 |
| Monthly review | The 6 items, the summary, notes, adjustments | FR-030 |
| Talk with your doctor | Static guidance and links | FR-031, FR-032 |
| Settings | Family, routine slots, reminders and quiet hours, away dates, languages and regional forms, child mode and limits, planner settings, AI features, privacy (service register, consent, export, delete) | FR-033 to FR-039, FR-070, FR-083, FR-092 to FR-099 |
| Voice-book setup | Choose pages and photos, the tile count, the session and daily limits; the early-use confirmation | FR-003, FR-004, FR-007 |

### 16.2 Child screens (no text on any of them)

| Screen | Description | Main requirements |
|---|---|---|
| Voice-book home | 2–6 large photo tiles on a calm background | FR-007, NFR-009 |
| Photo page | One photo full screen; a tap plays its phrase | FR-006, FR-008 |
| Grandparent page | A grandparent's photo; their song or greeting | FR-009 |
| Song page | A still photo; the screen dims while the song plays | FR-010 |
| Touch-to-match | A word plays; 2–3 photos; gentle sound on the target | FR-011 |
| Goodbye | A short "bye-bye" sound, then child mode closes | FR-004 |
| Parent gate | An invisible gesture zone; no visible instructions for the child | FR-005 |

---

## 17. Monthly learning-content mapping

The phrases and activities for each month are in Phase 1 E.5 and are the content source. This table maps each month to the product.

| Month (plan) | Age | Theme (plan) | Concept set (P: 15–25) — examples | Concept kinds added | Voice book (R2; off by default before June) | Grandparent focus (plan) |
|---|---|---|---|---|---|---|
| Nov 2026 | 17 | Familiar people, food, toys, actions, useful phrases | The 30-entry starter set (FR-054) | People, food, objects, routine phrases | Family photo album with names (if parents opt in) | Photo album; 2 favourite songs |
| Dec 2026 | 18 | One-step instructions, finding objects, choices | bring, sit down, give to Bố, where is…? | Actions, instructions | — (real objects are better) | Hiding games |
| Jan 2027 | 19 | Requesting and choosing | want, cookie, this or that, apple | Requests, choices | — | Pretend shopping |
| Feb 2027 | 20 | Body parts and actions | nose, eyes, hands, feet, run, wash | Body, actions | Body parts on Victoria's photo (opt-in) | Body-part songs, dolls |
| Mar 2027 | 21 | Animals, sounds, describing words | dog, cat, duck; big / small; hot / cold | Animals, descriptions | Real animals she met (opt-in) | Animal books and sounds |
| Apr 2027 | 22 | Two-word phrases | more rice, Bố come, big ball | Phrase pairs | Two-word phrase pages (opt-in) | Feeding, cooking, cleaning games |
| May 2027 | 23 | Feelings, greetings, social language | happy, sad, scared, tired, thank you, hello | Feelings, social phrases | Grandparent greetings (opt-in) | Puppets, photos, pretend play |
| Jun 2027 | 24 | Combining words, simple questions, milestone review | what is this?, where?, book pauses | Questions | **On by default.** Touch-to-match with 2 photos. | Picture-book pauses |
| Jul 2027 | 25 | Pretend conversations, role play, turn-taking | restaurant, store, doctor, doll-care scripts | Play scripts | Short turn-taking scenes | Each side leads one pretend scene |
| Aug 2027 | 26 | Positions, spatial words, two-step instructions | in, out, on, under; two-step tidy-up | Positions | "Put the duck in the box" matching | Animals, boxes, blocks |
| Sep 2027 | 27 | Memory and storytelling | today, park, daycare, yesterday | Past-event phrases | "Our day" photo stories narrated by a parent | Recent events; family stories |
| Oct 2027 | 28 | Back-and-forth conversation | why?, and then?, explaining wants | Conversation openers | As July–September | Talk during cooking, outings, calls |

Rules: a month can be repeated (FR-022). Concepts from past months stay in review. French is deferred in every month. The French decision is revisited in June 2027 and at about 3 years (U-5).

---

## 18. Acceptance criteria for major features

Each scenario must pass before its release.

| # | Feature | Given | When | Then | FRs |
|---|---|---|---|---|---|
| AC-1 | Daily plan | The fixture state in §11.6 | The planner runs for 2027-01-12 | The plan, the pause, the dinner guide, and the quiet note match §11.6 exactly | FR-059 to FR-072 |
| AC-2 | No failure state | Five days of "No response seen" on "shoes (VI)" and no flag | The planner runs each day | "shoes" is never paused or marked failed; it keeps its normal review gap | FR-025, FR-064 |
| AC-3 | Swap | David's dinner activity for "banana (VI)" | Jeanette takes it with Swap | The activity shows Korean phrases for banana (바나나) and Jeanette as the person | FR-019 |
| AC-4 | Reminder limits | Default settings; 5 eligible reminders for Jeanette on a weekday | The day runs | 3 reminders are sent, none between 09:00 and 15:30 or after 20:30 | FR-035, FR-036 |
| AC-5 | Call planner | A Vietnamese call proposed for 2027-01-16 18:00 | David opens the planner | It shows "Sun 2027-01-17 09:00 Hanoi" | FR-041 |
| AC-6 | Draft content | A new AI or imported phrase in the draft state | Any output is built | The phrase does not appear anywhere until approved | FR-056, NFR-016 |
| AC-7 | Voice book before 24 months | Date 2027-03-01; no early-use confirmation | A parent opens voice-book setup | The start button is off. After the confirmation, it is on and the confirmation is stored | FR-003 |
| AC-8 | Session limit | Session limit 5 minutes | Victoria uses the voice book with Jeanette | At 5 minutes the goodbye sound plays and child mode closes; nothing in child mode extends it | FR-004 |
| AC-9 | Wrong touch | Touch-to-match with "dog" as the target | Victoria touches "cat" | "cat" (고양이 or mèo) plays; no negative sound; no log entry of a wrong answer | FR-011 |
| AC-10 | Consent | A grandparent speaker without a consent record | A parent uploads their voice message | Saving is blocked with a message to add consent first | FR-045 |
| AC-11 | Export and delete | A test family with 3 months of data | A parent exports, then deletes the child profile | The export holds every entity; the profile is gone at once; undo works within 7 days | FR-092, FR-093 |
| AC-12 | AI guard | AI phrase drafts on; an output says "she is behind" | The draft is returned | It is hidden; the parent sees the hidden notice and the doctor-page link | FR-088 |
| AC-13 | Mixed language | Victoria says "more 물" | Jeanette logs a Combination with KO and EN | The entry counts for "more" (EN), "water" (KO), and as one Combination in the month's total | FR-023, FR-068 |
| AC-14 | Repeat month | End of January, review open | The parents choose "repeat 1 week" | February starts 7 days later; January concepts stay in the plan | FR-022, FR-030 |
| AC-15 | Not a diagnosis | Any log, review, summary, or milestone screen | A parent opens it | The not-a-diagnosis line is shown | FR-032 |

---

## 19. MVP boundaries and deferred features

### 19.1 R1 — Parent core

Today, Tomorrow, Week; activity status and swap; quick log (tap) and log view; monthly review; doctor page; routine slots; reminders (push where supported, calendar feed); away and light days; content model with the starter set and themes; content approval; family overrides; parent and grandparent recordings with consent; TTS fallback after approval; grandparent prompts (share, print), call planner, contact log; the interface in English, Korean, and Vietnamese (FR-100); optional grandparent accounts (FR-101); the tablet launcher app and the always-on family display (FR-102, FR-103); the planner and dinner guide with the golden fixture; export and deletion; service register; offline Today view.

FRs: all FRs not listed under R2 or Later.

**Timing note.** The plan starts in November 2026. R1 will very probably not be ready by then. Until R1 is ready, the family can follow the plan and the Phase 1 starter list on paper. The product joins the plan in whatever month R1 is ready. No content is lost, because a theme can start late or be repeated. **[A]**

### 19.2 R2 — By 2027-06-03 (24 months)

The family voice book (FR-001 to FR-014, FR-047, FR-098) with the tablet launcher's child-mode lock (FR-102), offline child mode (NFR-006, NFR-007 child part, NFR-009); the parent voice note to log (FR-082) with AI extraction (FR-085) and the AI guards (FR-087 to FR-091).

If the parents want the voice book for co-use before June (FR-003), R2 can come earlier. The scope stays the same.

### 19.3 Later

AI phrase drafts (FR-084); AI monthly summary draft (FR-086); another caregiver role; optional memory clips of Victoria (only by parent choice, never sent to speech AI); a total-across-languages chart; email summaries.

### 19.4 Deferred or rejected

| Item | Decision | Reason |
|---|---|---|
| French content | Deferred; revisit June 2027 and at about 3 years | Phase 1 H2 |
| Child speech recognition or pronunciation scoring | Rejected | Phase 1 F.2 |
| Streaks, rewards, leaderboards | Rejected | Brief §1A |
| Norm comparison charts | Rejected | Phase 1 D.3 |
| A product for other families | Out of scope | §1.4 |

---

## 20. Open questions, assumptions, and validation needs

### 20.1 Unresolved decisions (U)

| ID | Question | Recommended default | Needed by |
|---|---|---|---|
| U-1 | Monthly running cost | **Answered (2026-10-25):** hosting on the family's existing Hostinger plan (another Docker container); paid services use the default: free or lowest-cost options, AI features off. | Closed |
| U-2 | Interface language of the dashboard | **Answered:** English by default, with Korean and Vietnamese available for each adult, so grandparents can use it (FR-100, NFR-020). | Closed |
| U-3 | Grandparent prompts in the grandparents' language | **Accepted with U-2:** Korean prompts for the Korean side, Vietnamese for the Vietnamese side (FR-058). | Closed |
| U-4 | Devices | **Answered:** one always-on Android tablet with a launcher app is the main device for reminders, the dashboard, and the voice book (FR-102, FR-103). Phones are not used for reminders. | Closed |
| U-5 | French revisit reminder | **Answered: yes**, a dashboard note in June 2027 and at age 3 (June 2028). | Closed |
| U-6 | Another caregiver role (for example, a babysitter) | Later | Later |
| U-7 | Victoria's nickname and the family names for the grandparents | **Answered:** the parents enter them at setup (FR-053). | Closed |
| U-8 | Data region: Hostinger has no Canadian data centre | **Answered: accepted.** The family data and recordings can be in a US region; NFR-003 and §15 stay unchanged; the service register (FR-096) records it. | Closed |
| U-9 | When do grandparent accounts (FR-101) arrive? | **Answered: R1.** | Closed |

### 20.2 Assumptions (A)

| # | Assumption | What would change if it is wrong |
|---|---|---|
| A-1 | Each parent continues 30+ minutes a day in their language. | The planner caps and limits might need lower defaults. |
| A-2 | The parents will log about 1–3 moments a day if it takes 10 seconds or less. | If logging is rare, the planner relies more on exposures, and the review summaries are thinner. |
| A-3 | Grandparents are happy to receive prompts through KakaoTalk and Zalo and to send voice messages. | The print card becomes the main path. |
| A-4 | A Northern Vietnamese TTS voice of acceptable quality exists. | Without one, Vietnamese depends on family recordings only (FR-077 stays off). |
| A-5 | The tablet stays on, plugged in, and in a room where both parents see it during the routine slots (kitchen or living room). | If the parents cannot see it, they can turn on the phone channel or the calendar feed (FR-034). |
| A-6 | R1 starts after November 2026. | See the timing note in §19.1. |

### 20.3 Validation needs (for Phase 3, from Phase 1 F.3)

| # | What to validate | How | Pass condition |
|---|---|---|---|
| V-1 | TTS voices for KO and Northern VI | Jeanette and David rate samples | Each approves at least one voice, or TTS stays off |
| V-2 | Adult speech-to-text on short KO and VI voice notes with mixed English | Ten test notes from each parent | The suggested entries need only small edits in most notes |
| V-3 | Phrase quality of AI drafts in KO and VI | Each parent rates 20 drafts | Most are usable after small edits; otherwise FR-084 stays off |
| V-4 | Push, audio, recording, and offline on the family's devices | A test build on each device | NFR-005, NFR-006, NFR-007, NFR-011 pass |
| V-5 | Parent logging time | A one-week trial | NFR-019 passes |
| V-6 | Service register and data regions | Phase 3 review | NFR-002 and FR-096 are met |

---

## Appendix A — Traceability: Phase 1 decisions → requirements

Every Phase 1 recommendation is accepted unless the table says otherwise.

| Phase 1 item | Decision in Phase 2 | Requirements |
|---|---|---|
| H1 — Concept C3 (parent-first + co-used voice book) | Accepted | §1.1; FR-001 to FR-014; FR-015 to FR-032 |
| H2 — Defer French | Accepted | FR-051; NFR-014; §17; U-5 |
| H3 — Child screen off by default before 24 months; optional co-use | Accepted | FR-003; FR-004; FR-098 |
| H4 — Replace "miss" rules with exposure + observation rules; keep the 4-day review and quiet return | Accepted | FR-059 to FR-070; FR-025; §11.2 |
| H5 — Global cap, 2 a day, about 8 a week | Accepted (8 in any 7 days) | FR-063; §11.4 |
| H6 — No grandparent accounts; KakaoTalk (KO, Vancouver), Zalo (VI, Vietnam) | **Changed by the operator (2026-10-25):** grandparent accounts are optional, with the dashboard in Korean or Vietnamese. Sharing through a parent stays the default path. | FR-046; FR-101; FR-100; FR-040; FR-041; FR-058; FR-080 |
| Phase 1 Appendix 2 — "A web app cannot lock a toddler into one app" | **Resolved by the operator:** an Android launcher app (APK) for the family tablet | FR-102; NFR-011 |
| Phase 1 D.8 — "Data kept in Canada where possible" | Kept as a preference; the operator's existing Hostinger hosting has no Canadian region (U-8) | NFR-002; FR-096 |
| H7 — Hanoi Vietnamese; Dad = bố | Accepted | FR-052; FR-054; FR-078 |
| H8 — 30+ minutes a day each; keep English between the parents | Accepted | §1.2; FR-016 (no English prompts); A-1 |
| H9 — Do not record Victoria | Accepted | FR-014; NFR-001; §19.3 (memory clips only Later, by choice) |
| H10 — Starter list and duties as drafts | Accepted | FR-054; FR-056; FR-033 |
| B.2 — Screen-time guidance | Accepted | FR-003; FR-004; FR-098; SM-4 |
| B.3.1 — Schedule by exposure, not errors | Accepted | FR-060 to FR-062 |
| B.3.2 — Evidence only in the parent view | Accepted | FR-011; FR-013; FR-026 |
| B.3.4 — Starter set from the plan's 10 items | Accepted | FR-054 |
| B.3.7 — Concept ≠ word form | Accepted | FR-050 |
| B.3.8 — No English prompts | Accepted | FR-016 |
| B.5 — Fresh content; time zones; 10-second log; tired days; concern path | Accepted | FR-055; FR-057; FR-041; NFR-019; FR-067; FR-031 |
| D.2 — Observation taxonomy | Accepted | FR-025; §11.2 |
| D.2 — Worked example | Accepted as the golden fixture, with Hanoi forms and one change: "cat" is stated as already introduced, so that it is a replacement and does not exceed the cap | §11.6; FR-072 |
| D.3 — No norm comparison; totals across languages | Accepted | FR-026 |
| D.4 — Reminder channels: push + calendar feed; email later | Accepted | FR-034; FR-038; §19.3 |
| D.4 — Dinner guide fields | Accepted | FR-071 |
| D.5 — Concept holds a phrase per situation; parent cards | Accepted | FR-049; FR-050; FR-057 |
| D.6 — Family recordings first; TTS only after a native check | Accepted, and made stricter: TTS is off until a voice is approved | FR-076 to FR-078 |
| D.6 — Parent voice note | Accepted for R2 | FR-082; FR-085 |
| D.7 — Grandparent prompts, print card, uploads, call tips, contact counter | Accepted | FR-040; FR-041; FR-058; FR-080 |
| D.8 — Privacy features | Accepted | FR-092 to FR-099; NFR-001 to NFR-004 |
| E.1 — Repeat a month; swap changes the language with the person | Accepted | FR-022; FR-019 |
| E.4 — Guards: no quizzes, no streaks, no per-language charts, regional TTS, no English prompts, AI approval | Accepted | FR-057; FR-013; FR-042; FR-026; FR-078; FR-016; FR-056 |
| F.4, F.5 — AI only for approved drafts; guardrails | Accepted | FR-083 to FR-091 |
| G — Prioritisation | Accepted as R1, R2, Later | §19 |
| Appendix 2 — Platform notes | Passed to Phase 3 | NFR-011; V-4 |
| Appendix 3 — Privacy and law notes | Accepted as design practice | §15 |
| Phase 1 F.1 — Optional LLM monthly summary | Accepted as Later | FR-086 |

No Phase 1 recommendation is rejected. One (H6) was changed by the operator's own decision on 2026-10-25.

Source for the Hostinger regions in NFR-002: Hostinger, *Where are Hostinger servers located?* <https://www.hostinger.com/support/1583267-where-are-hostinger-servers-located/> (accessed 2026-10-25).

## Appendix B — Coverage of brief §10 Phase 2

| Brief §10 Phase 2 item | Section |
|---|---|
| 1 Product vision and scope | §1 |
| 2 User personas and caregiver roles | §2 |
| 3 User journeys | §3 (weekday, weekend, monthly review, others) |
| 4 Functional requirements | §4 (index), §6 to §13, §15 |
| 5 Nonfunctional requirements | §5 |
| 6 Child experience specification | §6 |
| 7 Parent dashboard specification | §7 |
| 8 Reminder and scheduling requirements | §8 |
| 9 Family roles and permissions | §9 |
| 10 Curriculum and learning-content model | §10 |
| 11 Adaptive lesson rules | §11 |
| 12 Speech/audio requirements | §12 |
| 13 AI functionality and limitations | §13 |
| 14 Data entities and relationships (conceptual) | §14 |
| 15 Privacy and safeguarding requirements | §15 |
| 16 User interface descriptions and screen inventory | §16 |
| 17 Monthly learning-content mapping | §17 |
| 18 Acceptance criteria for major features | §18 |
| 19 MVP boundaries and deferred features | §19 |
| 20 Open questions, assumptions, and validation needs | §20 |
| Confirmed / proposed / unresolved marking | Status column in every requirement table; §20.1 |

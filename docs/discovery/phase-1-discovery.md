# Victoria — Phase 1: Brainstorm and Product Discovery

| Field | Value |
|---|---|
| Bean | `polyglot-7nl9` (epic `polyglot-f5m1`) |
| Inputs | [`docs/source/victoria-brief.md`](../source/victoria-brief.md) (the brief, §1–§11) · [`docs/source/victoria-12-month-plan.md`](../source/victoria-12-month-plan.md) (the plan) |
| Family facts used | Vancouver, BC, Canada. Dad = David (Vietnamese). Mom = Jeanette (Korean). Parents speak English to each other. Operator, 2026-10-25: "i tried to speak to Victoria in vietnames, Jeanette tried korean to victoria, we speak english to each other between David and Jeanette." Follow-up answers, 2026-10-25: the Korean grandparents live in Vancouver and use KakaoTalk; the Vietnamese grandparents live in Vietnam and use Zalo; the family's Vietnamese is from **Hanoi** (Northern); heritage-language use today is "everday at least 30 minutes". |
| Status | Draft for operator review. **Not approved.** Phase 2 does not start until the operator approves this document in writing. |
| Scope limit | Discovery only. This document has no PRD, architecture, database schema, task list, code, or deployment steps (brief §10). |

## How to read the evidence labels

Every important claim has one of three labels (brief §9, §11):

- **[R] Established research or official guidance.** A source is cited in [Sources](#sources).
- **[A] Assumption.** A plausible belief that the family or a test must confirm.
- **[D] Design recommendation.** Our judgement. It is not a scientific fact.

Nothing in this document is medical advice or legal advice.

---

## A. Product understanding

### A.1 Users

| User | Role | Needs from the product |
|---|---|---|
| **Victoria** (17–28 months during the plan) | Learner. She cannot read. She is in daycare in English on weekdays. | Warm, live interaction in Korean and Vietnamese. Familiar voices. No pressure to speak. |
| **Jeanette (Mom)** | Korean model for Victoria. Morning routine, meals, play, outings, reading, emotional talk. | To know what to say today, and when. Short and practical. A place to note what Victoria did. |
| **David (Dad)** | Vietnamese model for Victoria. Dinner, play, bath, bedtime, weekends. | The same as Mom, for Vietnamese. Help with natural phrases at dinner and bedtime. |
| **Korean grandparents** | Songs (for example 곰 세 마리), stories, family photos, pretend play, traditions. | Simple prompts. No complex technology. |
| **Vietnamese grandparents** | Songs (for example Con cò bé bé), cooking words, family talk, games. | The same as the Korean grandparents. |
| **Daycare** | English. This is context only, not a user. | Nothing. The product does not contact the daycare. |

### A.2 The problem

1. Both parents speak **English to each other** (operator). Daycare is in **English** every weekday. English input is therefore strong and grows by itself. **[A]**
2. Each parent already speaks the heritage language with Victoria **every day for at least 30 minutes** (operator follow-up). We read this as each parent, in their own language. This is above the plan's 10–20 minute target. The plan's question, "strengthen an existing language or establish a new daily routine", has its answer: **strengthen an existing routine**. The parents need more variety, theme-based content, and help to keep it steady, not a new habit. **[A]** (the operator to correct if "30 minutes" means both parents together)
3. In bilingual toddlers, vocabulary and grammar in each language relate to the **relative amount of input** in that language (Hoff et al., 2012). **[R]** When a family speaks the majority language at home, the heritage languages need deliberate, planned routines.
4. So the real problem is **keeping the adult routine rich and steady** as English grows: new words and phrases each month, natural things to say in real moments, and a plan for busy days. One grandparent side is in Vietnam, so Vietnamese also depends on long-distance contact. It is not mainly a toddler-software problem. **[D]**

### A.3 Desired outcomes (from the brief and the plan)

- Victoria understands and uses Korean, Vietnamese, and English spontaneously. Identical vocabulary in each language is not a goal (plan ①).
- Her relationship with grandparents gets stronger through their languages.
- The parents keep a predictable heritage-language routine (plan: about 10–20 minutes of focused play or reading with each parent, plus ordinary talk). This is a family target, not a scientific minimum (plan, brief §2).
- The family records what Victoria does, but never treats it as a test score or a diagnosis.

### A.4 Success, stated without engagement metrics

| Signal | Why it is a good signal |
|---|---|
| Days per week that each parent did their heritage-language routine (parent-reported) | It measures the input that drives development **[R]** (Hoff et al., 2012). |
| Number of real moments the parents logged (words, gestures, attempts, phrases) in each language | It measures communication, not app use. |
| Grandparent contacts per week for each side (target in the plan: 2 or more when feasible) | Directly from the plan. |
| Time Victoria spends on a screen | **Lower or flat is better.** It must never be a growth metric. |

---

## B. Critical analysis

### B.1 Strengths of the brief and the plan

- The plan is relationship-first. Each person has one language. Language mixing is accepted. Parents recast instead of correcting ("물 마시고 싶구나! 여기 물 있어."). This matches ASHA and AAP guidance on multilingual children. **[R]**
- The brief already rejects scores, leaderboards, ads, and autoplay, and it calls itself "not a diagnostic instrument".
- The monthly themes go from words to phrases to conversation to stories. This is the right direction, and the plan says "repeat that month's activities" when needed.

### B.2 The main conflict: a child-facing screen app vs. Canadian screen-time guidance

This is the most important finding of Phase 1.

| Source | Guidance for Victoria's age |
|---|---|
| **Canadian Paediatric Society** (CPS, the paediatric body in Victoria's own country) | "Screen time for children under 2 years old is not recommended." Interactive video chat with family is the exception. 2–5 years: less than 1 hour per day. **[R]** |
| **CDC** (cited in the plan) | At 18 months: "Limit screen time … to video calling with loved ones. Screen time is not recommended for children younger than 2." At 2 and 30 months: up to 1 hour per day, with an adult present. **[R]** |
| **AAP** (2016 policy *Media and Young Minds*) | Under 18 months: no screen media except video chat. 18–24 months: if parents choose to use media, choose high-quality content and **use it together**, never solo. **[R]** |
| **WHO** (2019) | Age 1: sedentary screen time is not recommended. Age 2: no more than 1 hour. **[R]** |

Victoria is **17–23 months from November 2026 to May 2027**. That is seven of the twelve plan months. For that period, the brief's main concept ("Victoria taps a large picture…" every day, an 11-minute lesson) conflicts with CPS, CDC, and WHO guidance, and AAP accepts it only with an adult using it with her.

There is also research on *how* toddlers learn from screens:

- Infants learned foreign-language sounds from a **live** speaker but not from a recording of the same speaker (Kuhl, Tsao & Liu, 2003; 9-month-olds). **[R]** This is younger than Victoria, but it shows that social interaction matters for language learning.
- Children aged 12–25 months learned from **live video chat** (FaceTime) but not from the same partner on pre-recorded video. The FaceTime group learned new patterns, and the oldest children also learned new words (Myers et al., 2017). **[R]**
- In children aged 24–36 months, the youngest learned a word from touchscreen video only when the touch was **specific** to the labelled object. A tap anywhere did not help. For slightly older children, the specific touch interfered with learning (Kirkorian, Choi & Pempek, 2016). **[R]** This supports a "hear a word, touch the matching picture" activity from about 24 months, to be used with care. It gives no evidence for younger toddlers.

**Consequence [D]:** The product's value must come from the **parents' and grandparents' real interaction**. A child screen can at most be a small, adult-led extra. Section C and the recommendation in I follow from this.

### B.3 Other weaknesses and conflicting requirements

| # | Issue | Why it matters | Direction |
|---|---|---|---|
| 1 | The adaptive algorithm (brief §5) depends on "missed words". | A child under 3 cannot be reliably scored by a machine (see F.2). Most "misses" are really "no evidence". | Schedule by **exposure** and **parent observations**, not by the child's errors (see D.2). |
| 2 | "Track progress when reliable evidence is available" vs. "never pressure to speak". | Any visible test, even a gentle one, tends to make adults quiz the child. The plan says: "avoid making every interaction a vocabulary quiz". | All evidence goes into the **parent** dashboard only. The child never sees right/wrong. |
| 3 | Four languages in the brief vs. three in the plan. | There is no French-speaking caregiver. French from an app only would be screen-only exposure, which the research above does not support at this age. | Defer French (see H, decision 2). |
| 4 | "30 shared concepts, four languages" vs. the plan's 10 functional words. | The plan's November set is mostly **function words and routine phrases** (more, all done, let's go, come here). They come up many times a day. Object nouns (ball, book) come up less often. | The starter set starts from the plan's 10 items, then adds family people and routine objects (see D.5). |
| 5 | Grandparents "should not need complex technology", but the plan suggests video calls. | The Korean grandparents are in Vancouver (in-person visits are possible). The Vietnamese grandparents are in Vietnam, so **Vietnamese grandparent contact depends on video calls** (Zalo) across a 14–15 hour time difference. | Parents set up the calls and act on behalf of grandparents. No grandparent accounts in the first version (see D.7, H). |
| 6 | The plan mixes regional Vietnamese. It uses **"Ba"** for Dad (more common in the South; Hanoi usually says "bố") and **"Bóng"** for ball (Northern). | The family is from **Hanoi**, so the product uses Northern words. Wrong regional words in recordings or text-to-speech (TTS) would teach words that the family does not use. | Northern (Hanoi) forms by default. Family recordings come before TTS, and any TTS voice must be Northern (see D.6). David confirms what Victoria calls him ("bố" or "ba"). |
| 7 | Some Korean starter forms do not match the English concept. 먹자 / 자자 / 가자 mean "let's eat / sleep / go". 다 했어 means "I finished (doing it)". After a meal, 다 먹었어 is more natural. | The product links one "concept" to words in each language. | Each concept stores a **natural phrase for each situation**, not a 1-to-1 translation. Jeanette confirms the Korean (see D.5). |
| 8 | English at home between parents is not in the plan. | It adds English input. This is fine, but it makes the heritage routines more important. | The Today view shows only heritage-language prompts for parents. English needs no prompts. **[D]** |

### B.4 Unnecessary complexity (for a family of one child)

- An automatic pronunciation-scoring engine. It is not reliable (F.2) and it brings privacy risk.
- A rich 4-language content system before the family has used even 1 language routine for a month.
- Accounts, permissions, and calendars for grandparents.
- A complex "AI tutor". Most of the scheduling is simple rules (see F.4).

### B.5 Overlooked needs

- **Fresh content for an existing routine.** The parents already give at least 30 minutes a day. After months of the same words, they need new child-directed phrases, songs, games, and what to say back, linked to each monthly theme. This is probably the highest-value content. **[A]**
- **Time zones for the Vietnamese grandparents.** Hanoi is 14 hours ahead of Vancouver in summer (PDT) and 15 hours in winter (PST). A Vancouver evening (5–8 PM) is a Hanoi morning (7–11 AM), which fits dinner-time or after-dinner calls. A Vancouver morning is late night in Hanoi. **[D]**
- **A 10-second log.** Observations are only useful if parents can log one with a quick voice note or one tap during a busy dinner. **[A]**
- **Sickness, travel, and tired days.** The plan must move days without making anyone feel guilty.
- **A clear path when there is a concern.** The plan says: if milestones are missing or skills are lost, see a doctor or a paediatric speech-language pathologist. Do not explain a concern away as "bilingualism". The product must show this path calmly, apart from the family tracker.

---

## C. Alternative product concepts

### C.1 The three concepts

**C1 — Child-first interactive language app.** Victoria uses a tablet every day: tap picture → hear word → optional response → adaptive review. Parents get a progress dashboard.

**C2 — Parent-first family language coach.** There is no child screen. The product is for adults only: today's routine prompts, dinner phrases, reminders, grandparent prompts, a fast observation log, and a monthly review. Victoria's "interface" is her parents and grandparents.

**C3 — Hybrid parent-child platform.** C2 is the core. A small **co-used "family voice book"** is added. It is a picture book on a tablet that plays Mom's, Dad's, and grandparents' recorded voices. A parent sits with Victoria and uses it with her. It is off by default before 24 months. After 24 months it can add simple "hear a word, touch the matching picture" activities.

### C.2 Comparison

| Criterion | C1 Child-first | C2 Parent-first | C3 Hybrid (parent-first + co-used voice book) |
|---|---|---|---|
| Agrees with CPS/CDC/WHO under 2 | **No.** It conflicts for 7 of 12 months. | Yes | Yes, if the child part is off or strictly co-used before 24 months |
| Uses what the research says works (live, contingent interaction) | Weak | Strong | Strong core, small extra |
| Fits the plan ("support the routine, do not compete with it") | Weak: it competes for time | Strong | Strong |
| Uses family voices (brief §4) | Yes | Partly (in-person only) | Yes, through the voice book |
| Value for grandparents | Low | Medium | High: recordings and family photos |
| Toddler UX risk (accidental taps, no reading, tantrums when the tablet goes away) | High | None | Low (short, adult-held) |
| Child data and privacy risk | High (child voice, usage tracking) | Low | Low–medium (family voice recordings; no child voice by default) |
| Development complexity | High (audio engine, adaptive scoring, kiosk mode, ASR) | Low–medium | Medium (C2 + an audio picture player) |
| Value before 24 months | Doubtful | High | High |
| Value from 24–28 months | Medium | High | High (touch-to-match becomes useful **[R]** Kirkorian 2016) |

**[D]** C3 is the strongest concept. See section I.

---

## D. Feature brainstorming

Each feature carries a tag: **Core** (probably in the first version), **Later**, or **Avoid**. This is a discovery view only. It is not a plan.

### D.1 Child learning experience (the co-used family voice book)

| Feature | Tag | Notes |
|---|---|---|
| Full-screen photo of a real family object, person, or food. Tap → a family voice says the word or phrase. | Core (after 24 months, or earlier if the parents choose co-use) | No text, no menus, no score. Big targets. Photos of Victoria's real cup, real grandparents, real dog. **[D]** |
| "Grandma's voice" pages: a photo of the grandparent plus their recorded song or greeting | Core | Builds the relationship. Grandparents send recordings through the parents (D.7). |
| Hear a word → touch the matching picture (2 choices, then 3) | Later (24+ months) | Supported for 24–36 months only when the touch is specific to the target **[R]** (Kirkorian 2016). There are no "wrong" sounds. A wrong touch just plays the touched item's name. |
| Two-word phrases ("more rice", "Daddy come") as audio on a picture | Later (22+ months, plan April) | Matches the plan's April theme. |
| Short song players (곰 세 마리, Con cò bé bé) in a family voice | Core | Audio only, with the screen dimmed or a still photo. This needs very little screen time. |
| Listen-and-imitate prompts ("Can you say …?") | **Avoid** | It pressures speech. The brief forbids pressure. |
| Microphone listening to Victoria | **Avoid** in the first version | See F.2 and D.8. |
| Session limit: automatic gentle end ("bye-bye" song) after a parent-set time (default 3–5 minutes) | Core | The product enforces the limit itself. No "one more" button for the child. |
| Parent gate to leave the voice book (for example, hold two fingers for 3 seconds) | Core | Stops a toddler from leaving the book or tapping into other apps. |
| Rewards, stars, streaks, animated praise loops | **Avoid** | These are engagement mechanics. A family voice saying "잘했어!" or "Giỏi quá!" is enough. |

### D.2 Daily adaptive routine (replaces the "11-minute lesson")

**Recommended shape [D]:** keep the family's current **30 minutes or more** of each heritage language every day (above the plan's 10–20 minute target), **spread through real routines and nearly all off-screen**:

| Slot (from the plan) | Language | Example activity | Screen? |
|---|---|---|---|
| Breakfast 6:30–8:30 | Korean, Jeanette | Choices ("우유? 물?"), "더?" / "다 먹었어!" | No |
| 4–5 PM walk or toys | Korean or Vietnamese | Name things on the walk; follow her point | No |
| Dinner 5–7 PM | Vietnamese, David | 4 dinner phrases (D.4) | No |
| Bath and bedtime 7–8:30 | Korean and/or Vietnamese, in separate routines (plan) | Body parts in the bath; one book in each language | No |
| Optional, any time after 24 months | Either | 3–5 minute co-used family voice book | Yes, co-used |

**How the routine adapts [D]:**

1. **Scheduling is by exposure, not by "misses".** For each concept and language, the system knows when Victoria last *heard it in a planned activity*. A parent marks the activity done.
2. **Evidence comes from parent observations.** Each observation has a type (see the taxonomy below) and an evidence strength.
3. **Rules (simple and explainable):**
   - Bring back concepts from yesterday's planned activities that were *skipped* (not "missed").
   - Bring back concepts that she has not heard for 4 days or more (this is the brief's 4-day review, kept as it is).
   - Add new concepts within a cap (see below).
   - If a concept has had many exposures (for example 8 or more over 2 weeks), with no observation of any kind, **and** a parent marks "seems hard / not interested": pause it for 1–2 weeks and offer a simpler or more interesting related concept. Bring it back quietly later. This replaces the "missed 3 days in a row" rule.
   - Prefer concepts linked to Victoria's current interests (a parent tags them, for example "loves dogs").
4. **Tired days, sick days, shy days, and language mixing never count against anything.** A skipped day only moves the schedule.

**Observation taxonomy (replaces "miss") [D].** These states are separate and never combined into one score:

| State | Meaning | Evidence strength | Counts as a "miss"? |
|---|---|---|---|
| Exposed | She heard it in a planned activity | n/a (input, not output) | — |
| No response seen | She did not show a response this time | **None.** It is not negative evidence. | Never |
| Not assessed / unclear | Too tired, distracted, or a parent was unsure | None | Never |
| Responded without words | She looked at it, pointed, reached, or gestured | Weak → medium | — |
| Picked in voice book (24+ months) | She touched the matching picture | Weak (one touch can be a chance touch) | A wrong touch is "no evidence", never a miss |
| Understood (parent-confirmed) | She followed it or chose it correctly in **2 or more different real situations** | Strong (receptive) | — |
| Word attempt | Any approximation ("mu" for 물) | Medium (expressive) | — |
| Spontaneous word | She said it without a model, in context | Strong (expressive) | — |
| Combination | Two or more words together, in any languages ("more 물") | Strong | — |
| Parent concern | A free-text note | Not a score. It goes to the monthly review. | — |

**New-concept cap: global or per language? [D]**

- Recommendation: a **global cap of 2 new concepts per day, counted at the concept level**, with a soft weekly cap of about 8. Each new concept is then modelled by each parent in their own language. ("water" = one new concept: Jeanette says 물, David says nước.)
- Why not per language: a per-language cap of 2 would allow up to 6–8 new word forms a day across languages. That is too much for the parents to remember, and it pushes the product toward drills.
- Why a cap at all: the cap is for **parent load**, not for Victoria's learning limits. There is no research basis for "2 words a day" for a toddler. **[A]** The parents can change it.
- If French is added later, it shares the same global cap.

**Worked example (fictional data, for illustration only).** It is Tuesday, 2027-01-12. Victoria is 19 months old. The theme is January: requesting and choosing.

*Fictional log for Monday, 2027-01-11:*

| Concept | Language | Activity | Status | Observation |
|---|---|---|---|---|
| water | KO | Breakfast choice | Done | Responded without words (reached for the cup when Mom said 물) |
| more | KO | Breakfast | Done | Word attempt: "deo" |
| banana | VI | Dinner choice | **Skipped** (David worked late) | — |
| shoes | VI | Getting ready | Done | No response seen |
| all done | VI | Dinner | Skipped | — |
| nose | KO | Bath | Done | Understood (parent-confirmed; also on Saturday with Grandma) |
| book | VI | Bedtime | Done | Spontaneous word: "sách" |

*Other fictional state:* "dog" (KO) last exposure 5 days ago. "Hat" has had 9 exposures over 14 days, no observation, and Mom marked it "not interested". A parent tagged a current interest: "animals at the park". The cap allows 2 new concepts today.

*Tuesday's plan, generated by the rules:*

| Rule | Result |
|---|---|
| Skipped yesterday → bring back | banana (VI, dinner), all done (VI, dinner) |
| Not heard for 4+ days | dog (KO, afternoon walk) |
| Pause rule | "hat" pauses for 2 weeks. Replace it with "cat" (고양이 / mèo), because it fits the interest tag. |
| New concepts (cap = 2) | "want" (request word: 줘 / muốn) and "cookie" (과자 / bánh). Both fit the January theme of requests and choices. |
| Strong evidence already | "nose" moves to a longer review gap. "book" (VI spontaneous) gets a "celebrate" note in the log. |
| No change | "shoes" stays at normal rotation. "No response seen" is not negative. |

*Tuesday's four dinner phrases (David, Vietnamese):* see D.4.

### D.3 Parent dashboard (Today view, calendar, log, review)

| Feature | Tag | Notes |
|---|---|---|
| Today view: Victoria's age, the month's theme, 3–5 activities, each with person, language, real trigger, and what to say | Core | Brief §6A. One screen, readable in 20 seconds. |
| Mark each activity: done / skipped / moved / adapted | Core | Brief §6A. "Adapted" lets a parent note what they did instead. |
| "Mom today" and "Dad today" columns, and a one-tap swap when one parent is away | Core | Brief §6C. |
| Tomorrow preview | Core | Brief §6A. |
| Fast observation log: one tap on today's concept, or a 10-second voice note from the parent | Core | A voice note from an **adult** can be transcribed with useful accuracy (F.3). |
| Week view: theme, who does what, grandparent contacts | Core | A simple shared view. A full calendar sync is a Later item. |
| Monthly family review (the plan's 6-item checklist, about 5 minutes) | Core | Brief §6G and the plan. |
| "When to ask a professional" page, with CDC/CPS links, kept apart from the family tracker | Core | Brief §6G. Static text, no scoring of Victoria. |
| Charts of words per language | Later, and only as "total across languages" | Single-language counts can mislead for bilingual children. Total vocabulary across languages is the fairer comparison (Hoff et al., 2012; Core et al., 2013). **[R]** |
| Comparison with "typical" word counts | **Avoid** | The brief and the plan forbid it. It is also not valid for a single-language count **[R]**. |

### D.4 Parent reminders

| Feature | Tag | Notes |
|---|---|---|
| Reminders tied to real triggers ("When you offer water at dinner, say nước and wait.") | Core | Brief §6B. |
| A maximum number of reminders per parent per day (default 2–3), quiet hours, one-tap snooze or move | Core | Brief: "nonintrusive". |
| Channel: Web Push on the parent's phone | Core, with a limit | On iPhone, Web Push only works for a web app **added to the Home Screen** (iOS/iPadOS 16.4 or later), and permission must come from a tap **[R]** (WebKit). |
| Channel: add the routine slots to the parent's own calendar (calendar subscription) | Core (as a fallback) | It works on every platform and needs no permission prompts. **[D]** |
| Channel: email | Later | Only for the weekly or monthly summary. |
| Reminders for grandparents | Later, through the parents | See D.7. |

**Example dinner guide for Tuesday 2027-01-12 (fictional; David, Vietnamese). The guide gives the person, the language, the meaning, the trigger, an example, a response, and new or familiar for each phrase (brief §6E):**

| # | Phrase | Meaning | Trigger | Example | If Victoria responds… | New or familiar |
|---|---|---|---|---|---|---|
| 1 | **chuối** | banana | You hold a banana and a cup of yogurt. | "Con muốn chuối hay sữa chua?" | She points: "À, chuối! Đây, chuối của con." She says "nana" in English: "Ừ, banana — chuối! Đây này." | Familiar (brought back) |
| 2 | **xong rồi** | all done | She pushes the plate away. | "Xong rồi hả? Con ăn xong rồi!" | She signs or pushes: say it for her and end the meal. | Familiar (brought back) |
| 3 | **muốn** | want | She reaches for something. | "Con muốn gì? Con muốn nước à?" | Any reach or sound: give it and name it. | New |
| 4 | **bánh** | cookie / cake | Dessert. | "Bánh đây! Con có muốn ăn bánh không?" | Wait 3–5 seconds. Accept any answer. | New |

Note: all Vietnamese examples use Northern (Hanoi) forms. David corrects anything that does not sound like his family. **[A]**

### D.5 Curriculum and content

| Feature | Tag | Notes |
|---|---|---|
| Content follows the plan's 12 monthly themes. The plan is the source; nothing replaces it. | Core | Brief §2. |
| A "concept" holds a natural phrase for each situation and language, not one word. Example: "all done" (after eating) = 다 먹었어 / xong rồi. "All done" (finished a puzzle) = 다 했어 / xong rồi. | Core | B.3 item 7. |
| Starter set: the plan's 10 November items, plus family people, plus about 15 routine objects and actions (draft list below) | Core | This gives about 30 entries, so the brief's number still works, but it starts from the plan. |
| Each monthly theme brings a new small concept set, about 15–25 concepts a month | Core | Within the global cap. |
| Parent "how to say it" cards: child-directed phrases, recasts, songs | Core | B.5. Highest value. **[A]** |
| French column | Later (data is ready; the content is off) | H, decision 2. |

**Draft starter set (for family review; the parents correct it).** Rows 1–10 come from the plan. The French column is for the record only, because French is deferred.

| # | Concept | English | Korean | Vietnamese | French (deferred) | Notes for the family |
|---|---|---|---|---|---|---|
| 1 | water | water | 물 | nước | de l'eau | |
| 2 | milk | milk | 우유 | sữa | du lait | |
| 3 | ball | ball | 공 | bóng | balle / ballon | Northern form (family is from Hanoi) |
| 4 | book | book | 책 | sách | livre | |
| 5 | more | more | 더 | nữa / thêm | encore | |
| 6 | eat (invitation) | let's eat | 먹자 | ăn đi / ăn nào | on mange | The plan's VI form is "ăn". A child-directed invitation may be more natural. |
| 7 | all done | all done | 다 먹었어 (meal) / 다 했어 (activity) / 끝! | xong rồi | fini | B.3 item 7 |
| 8 | let's go | let's go | 가자 | đi thôi | on y va | |
| 9 | sleep | sleep | 자자 / 코 자자 | ngủ / đi ngủ | dodo | |
| 10 | come here | come here | 이리 와 | lại đây | viens ici | |
| 11 | Mom | Mommy | 엄마 | mẹ | maman | Northern form |
| 12 | Dad | Daddy | 아빠 | bố (or ba) | papa | Hanoi usually says "bố"; the plan says "Ba". David confirms what Victoria calls him. |
| 13 | Korean grandmother | Grandma | (외)할머니 | bà ngoại | mamie | The Korean grandparents are Mom's parents, so in Vietnamese they are "ngoại". |
| 14 | Korean grandfather | Grandpa | (외)할아버지 | ông ngoại | papi | |
| 15 | Vietnamese grandmother | Grandma | 할머니 / 친할머니 | bà nội | mamie | Dad's parents are "nội". |
| 16 | Vietnamese grandfather | Grandpa | 할아버지 / 친할아버지 | ông nội | papi | |
| 17 | Victoria | (her name / nickname) | (family name for her) | (family name for her) | — | The family gives it. |
| 18 | rice | rice | 밥 | cơm | riz | |
| 19 | banana | banana | 바나나 | chuối | banane | |
| 20 | give me | give me | 줘 / 주세요 | cho con / đưa con | donne | Plan November: "give me". |
| 21 | want | want | 줘 / ~ 먹고 싶어 | muốn | veux | Plan January theme |
| 22 | shoes | shoes | 신발 | giày | chaussures | |
| 23 | hat | hat | 모자 | mũ | chapeau | Northern form |
| 24 | cup | cup | 컵 | cốc | tasse | Northern form |
| 25 | bath | bath | 목욕 | tắm | bain | |
| 26 | dog | dog | 멍멍이 / 강아지 | chó / cún | chien / toutou | |
| 27 | cat | cat | 야옹이 / 고양이 | mèo | chat | |
| 28 | hug | hug | 안아 / 안아 줘 | ôm | câlin | |
| 29 | bye-bye | bye-bye | 안녕 / 빠이빠이 | bye bye / tạm biệt | au revoir / bye-bye | |
| 30 | hello | hello | 안녕 | chào / con chào | bonjour | VI: a child greets elders politely with "con chào bà / ông …" |

**Conclusion on "30 concepts" [D]:** 30 is a reasonable size for the first months, if it starts from the plan's function words and family people. Nouns are only part of it. The set then grows by monthly theme into actions (February), descriptions (March), phrases (April), feelings (May), questions (June), and pretend-play scripts (July onward).

### D.6 Voice recordings and speech AI

| Feature | Tag | Notes |
|---|---|---|
| Parents record words and phrases in their own voice on the dashboard: record → listen → keep or redo | Core | Brief §4. |
| Record **phrases in context**, not single words ("물 줄까?", "Con muốn uống nước à?") | Core | Natural intonation and tones are kept better in phrases. Vietnamese tones and Korean sound changes between words happen in connected speech. **[D]** |
| Family recordings first, TTS only for what nobody recorded, and the parent can turn TTS off for each language | Core | Brief §4: a "configurable preference for trusted family recordings". |
| TTS voice per language, checked by a native family member before use | Core | Commercial TTS has ko-KR and vi-VN voices, but the regional variety of the Vietnamese voices must be checked in Phase 3. **[A]** |
| Grandparent recordings sent through the parents (D.7) | Core | |
| Volume limit and a slow-and-clear playback option | Core | Brief §4. |
| Re-record and version history (keep the last version until the new one is accepted) | Core | Brief §4. |
| Speech recognition of Victoria | **Avoid** | F.2 |
| Pronunciation scoring of Victoria | **Avoid** | F.2 |
| Transcription of a **parent's** voice note into a log entry | Later (good candidate) | F.3 |

### D.7 Grandparent participation

| Feature | Tag | Notes |
|---|---|---|
| Weekly grandparent prompt sent **to the parents**, who pass it on by the app each side already uses: **KakaoTalk** for the Korean grandparents (Vancouver), **Zalo** for the Vietnamese grandparents (Vietnam) | Core | There is no new technology for grandparents (operator, 2026-10-25). |
| Korean grandparents (Vancouver): in-person visit ideas linked to the monthly theme (songs, photo album, pretend play) | Core | In-person contact is the best kind of input **[R]** (Kuhl 2003; CPS). |
| Vietnamese grandparents (Vietnam): Zalo video-call slots at times that suit both sides (Vancouver evening = Hanoi morning), with a 3-step call plan: greet, show a toy or photo, sing one song | Core | Live video chat is the CPS exception and is supported by research **[R]** (Myers 2017). Each call is short and interactive. |
| Zalo voice messages from the Vietnamese grandparents (songs, stories, greetings) that a parent saves into the family voice book | Core | Keeps their voices in Victoria's day between calls. |
| A parent uploads a voice message or video from a grandparent into the family voice book | Core | |
| Printable weekly card (a picture, 3 phrases, 1 song) for grandparents who prefer paper | Core | Low cost. |
| Video call tips (from the plan): Victoria shows toys, waves, answers; she does not just watch | Core | Live video chat is supported by research **[R]** (Myers 2017), and CPS makes an exception for it. |
| Grandparent contact counter (target 2+ per week for each side, "when feasible") | Core | From the plan. It is shown as information, not as a quota. |
| Lightweight grandparent accounts | Later | H, decision 6. |

### D.8 Privacy and safety

| Feature | Tag | Notes |
|---|---|---|
| Private family space: only invited adults; strong sign-in (passkeys or equivalent); no public pages | Core | |
| No recording of Victoria's voice by default | Core | Data minimisation. There is no feature that needs it (F.2). |
| Optional "memory clip" of Victoria, only when a parent starts it, with a clear label and easy deletion | Later | For family memories only. It is never sent to speech AI. |
| Data kept in Canada where possible; a list of each outside service and the country where it processes data | Core | E.2 and the privacy notes in F.5. |
| Export everything (log, recordings) and delete everything (Victoria's profile, all recordings) | Core | Brief §8. |
| No ads, no third-party analytics or trackers, no data sold or used for training | Core | Brief §1A. |
| Screen-time guard: co-use only, a default session limit, an off-by-default child surface before 24 months, and no child screen at meals or in the hour before bed | Core | CPS, AAP, CDC **[R]** |
| "Not a diagnosis" text in the log and review screens | Core | Brief §6G. |

---

## E. Curriculum integration

### E.1 How the plan shapes the product

1. **Monthly themes are the content backbone.** Each month activates a concept set and its phrase cards. A parent can **repeat a month** with one tap (plan: "if Victoria needs more time … repeat that month's activities"). Progress follows readiness, not the calendar (brief §3).
2. **Language responsibility drives every prompt.** Each activity has one person and one language. Jeanette's prompts are in Korean and David's are in Vietnamese. The swap button changes the person, and then the language of the prompt changes with the person (Jeanette covering dinner gets Korean dinner phrases). The product never asks a parent to use a language that is not theirs. Mixing by Victoria is welcome, and the parents recast (plan).
3. **The daily routine is the schedule.** Prompts attach to the plan's time slots (breakfast, walk, dinner, bath, bedtime, weekend), not to "app sessions". The parents can edit the times.
4. **The monthly review is the plan's 6-item checklist,** done in about 5 minutes, by the parents **and** optionally the grandparents (plan). Brief §6G has the same 6 items.

### E.2 Plan ↔ brief deltas (resolutions proposed for operator sign-off)

These are the 10 deltas listed in bean `polyglot-7nl9`. **None changes the plan without operator approval** (brief §11).

| # | Delta | Proposed resolution [D] | Needs operator decision? |
|---|---|---|---|
| 1 | The plan has no French; the brief proposes it. | Defer French (H, decision 2). | Yes |
| 2 | The plan and the brief give the parents different duties. | Merged table below. | Yes, a sign-off |
| 3 | The plan's starter set has 10 items; the brief asks for about 30 objects. | The starter set in D.5: the plan's 10 plus 20 more. | Yes, a review of the list |
| 4 | Bedtime: the plan says "in separate routines". | Keep it: one Korean book and one Vietnamese book, each with its own parent, not one mixed book. | No (it follows the plan) |
| 5 | Who does the monthly review, and the log headings | Parents do it; grandparents optional. The log has 3 language headings (EN/KO/VI) while French is deferred. | No (it follows the plan) |
| 6 | The CDC table includes 30 months (Dec 2027), after the plan ends. | Keep it as "what comes next", on the separate "when to ask a professional" page. The CDC texts are verified as current (B.2, Sources). | No |
| 7 | Current language use (operator answer) | **Resolved.** Each parent: every day, at least 30 minutes (A.2). | No |
| 8 | Video calls vs. "no complex technology" | **Resolved.** Korean grandparents: in person (Vancouver) + KakaoTalk. Vietnamese grandparents: Zalo calls and voice messages that the parents set up. No grandparent accounts. | No |
| 9 | Regional Vietnamese words | **Resolved.** Northern (Hanoi) forms. Family recordings come first; any TTS voice must be Northern. David confirms "bố" or "ba". | Small confirm only |
| 10 | Concept ≠ word form | Each concept stores a natural phrase for each situation (D.5). Jeanette confirms the Korean. | Yes, a review of the list |

**Merged responsibility table (delta 2), for sign-off:**

| Person | Language | Slots (merged from the plan and the brief) |
|---|---|---|
| Jeanette (Mom) | Korean | Morning routine and breakfast (brief), meals, play, outings, reading, emotional talk (both) |
| David (Dad) | Vietnamese | Dinner (both), play, bath, bedtime (both), family conversations (brief), weekend activities (plan) |
| Korean grandparents | Korean | Stories, nursery rhymes, songs, pretend play, traditions, photo album |
| Vietnamese grandparents | Vietnamese | Songs, cooking and food words, family conversations, traditional games |
| Daycare | English | Peers, routines, songs, social language |

### E.3 Features that support the plan

- Trigger-based reminders, the dinner guide, and "what to say back" (recast) cards. They support the plan's core method.
- The concept-per-theme content, so that "everyone works with body parts in February" (plan).
- The fast log with 3 language headings and "attempts count" (plan: "a word doesn't have to be pronounced perfectly").
- Grandparent prompts with defined roles (plan: "a defined role instead of simply asking them to speak more").

### E.4 Features that could undermine the plan, even by accident

| Risk | How it undermines the plan | Guard [D] |
|---|---|---|
| A daily child screen session | It displaces live play and goes against CPS/CDC/WHO for 7 months | Child surface off by default before 24 months; co-use only; strict time limit |
| Quiz prompts ("Ask her: what is this?") | The plan: "avoid making every interaction a vocabulary quiz" | Prompts are models and choices, not tests. At most 1 question for each 3 comments. **[D]** |
| Per-language word counts or charts | Parents worry about a low English count or a low Korean count | Total-across-languages views only, or no chart |
| Streaks ("5 days in a row!") | Guilt on busy days; engagement mechanics | No streaks. A neutral weekly summary only. |
| TTS in the wrong regional Vietnamese | It teaches words the family does not use | Family recordings first; a native check of each TTS voice |
| Prompting a parent to speak English to Victoria | It dilutes the heritage routine | The product gives no English prompts |
| AI-made phrases with errors | It teaches wrong or unnatural phrases | A parent approves AI phrases before they appear (F.4) |

### E.5 Month-by-month support (brief §3)

For each month: goal (from the plan), sample phrases (KO / VI), comprehension and speech activities, the family voice book, parent activities, grandparent activities, French, how to adapt, and evidence that does not need perfect pronunciation. The phrases are drafts for the family to correct. The voice book is off by default before 24 months, so items marked "(voice book)" before June 2027 apply only if the parents choose co-use.

#### November 2026 — 17 months — Foundation: familiar people, foods, toys, actions, useful phrases

- Phrases: 더 / nữa; 다 먹었어 / xong rồi; 줘 / cho con; 엄마, 아빠 / mẹ, bố.
- Activities: name things in real routines; say the phrase at the natural moment and wait.
- Voice book: a family photo album with a family voice saying each person's name.
- Parents: breakfast and dinner phrases; "더?" before a second serving.
- Grandparents: the plan's photo album; name family members; sing two favourite songs again and again.
- French: none (deferred).
- Adapt: if she likes a food or a toy, add it to the set.
- Evidence: she looks at the named person; she reaches for "more"; any word attempt.

#### December 2026 — 18 months — Understanding one-step instructions, finding objects, choices

- Phrases: 공 가져와 / mang bóng lại đây; 앉아 / ngồi xuống; 아빠 줘 / đưa cho bố.
- Activities: one-step instructions in play, without pointing; two-choice offers, then wait for a gesture.
- Voice book: none needed. Real objects work better.
- Parents: offer choices at each meal; hide-and-find with a toy.
- Grandparents: hiding games (plan).
- French: none.
- Adapt: if she does not follow an instruction without a gesture, add the gesture. Remove it later.
- Evidence: she follows an instruction without a gesture (also a CDC 18-month item, kept on the separate milestone page **[R]**).

#### January 2027 — 19 months — Requesting and choosing

- Phrases: 뭐 줄까? / con muốn gì?; 이거? 저거? / cái này hay cái kia?
- Activities: choices of food, toys, and clothes; **model** the word she could use, do not ask her to repeat it (plan).
- Parents: pause before giving; accept a point or a sound and name it.
- Grandparents: pretend shopping (plan).
- French: none.
- Adapt: reduce to 2 items if she gets frustrated.
- Evidence: a point plus a sound; a word attempt with a request.

#### February 2027 — 20 months — Body parts and actions

- Phrases: 코 어디 있어? / mũi của con đâu? (plan); 씻자 / tắm nào; 뛰어! / chạy!
- Activities: action songs, "where is your nose?", the bath.
- Voice book: family voices name body parts on a photo of Victoria.
- Parents: the bath (David) and dressing (Jeanette).
- Grandparents: body-part songs, dolls (plan).
- French: none.
- Adapt: one body part at a time; follow her favourite.
- Evidence: she points to a body part when asked (a CDC 2-year item **[R]**); she copies an action.

#### March 2027 — 21 months — Animals, animal sounds, describing words

- Phrases: 멍멍! 강아지 / gâu gâu! con chó; 커 / to; 작아 / bé; 뜨거워 / nóng.
- Activities: animal books; animal sounds; big/small with real things.
- Voice book: animal photos (real animals she met) with family voices.
- Parents: the park and zoo on weekends.
- Grandparents: animal books and sounds (plan).
- French: none.
- Adapt: animal sounds count as words at this stage (they are meaningful vocalisations). **[D]**
- Evidence: animal sounds that match the animal; she points to "big" or "small".

#### April 2027 — 22 months — Modelling two-word phrases

- Phrases: 밥 더 / thêm cơm; 아빠 와 / bố lại đây; 큰 공 / bóng to.
- Activities: **expand** her single words by one word ("bóng" → "bóng to!").
- Voice book: two-word phrases on pictures.
- Parents: an expansion habit at each meal.
- Grandparents: feeding, cooking, and cleaning games (plan).
- French: none.
- Adapt: if she uses only single words, keep modelling. Do not ask for two words.
- Evidence: any two-word combination, in any language or mixed ("more 물").

#### May 2027 — 23 months — Feelings, greetings, social language

- Phrases: 기뻐 / vui; 슬퍼 / buồn; 무서워 / sợ; 고마워 / cảm ơn; 안녕하세요 / con chào ông bà.
- Activities: name feelings when they happen; greetings at the door and on calls.
- Voice book: grandparent greetings (recorded).
- Parents: name Victoria's own feelings in the moment.
- Grandparents: puppets, photos, pretend play (plan).
- French: none.
- Adapt: name feelings only when calm. Do not quiz her during a tantrum.
- Evidence: she waves, greets, or says thank-you in any form; she uses a feeling word.

#### June 2027 — 24 months — Combining words, simple questions, milestone review

- Phrases: 이거 뭐야? / cái gì đây?; 어디 있어? / ở đâu?
- Activities: pause in familiar books so she can finish a phrase (plan); "what/where" questions.
- Voice book: may be turned on (CPS 2–5: under 1 hour; AAP: co-use) **[R]**; "hear a word → touch the matching picture" with 2 choices (Kirkorian 2016 **[R]**).
- Parents: the **2-year review**, on the separate milestone page; the family tracker shows qualitative notes only.
- Grandparents: picture-book pauses (plan).
- French: none. This is a good moment to revisit the French decision (H, decision 2).
- Adapt: if the parents have a concern, the product shows the "talk with your doctor" path and stops nothing else.
- Evidence: two-word combinations across languages; she points to pictures when asked.

#### July 2027 — 25 months — Pretend conversations, role play, turn-taking

- Phrases (restaurant script): 뭐 드릴까요? / con muốn ăn gì?; 여기 있어요 / đây ạ.
- Activities: restaurant, store, doctor, and doll-care games (plan); one turn each.
- Voice book: short scenes with a voice "partner" that waits for her turn. **[D]**
- Parents: one pretend scene a day in their language.
- Grandparents: each side leads one familiar pretend scene (plan).
- French: none.
- Adapt: follow her script. Do not force the "right" story.
- Evidence: turn-taking in play; she uses a script phrase.

#### August 2027 — 26 months — Positions, spatial words, two-step instructions

- Phrases: 안에 / trong; 밖에 / ngoài; 위에 / trên; 밑에 / dưới.
- Activities: hide toys in, on, and under boxes; two-step instructions "when she's ready" (plan).
- Voice book: "put the duck **in** the box" with a picture choice.
- Parents: tidy-up time ("공 상자 안에 넣자" / "cho bóng vào trong hộp").
- Grandparents: animals, boxes, and blocks (plan).
- French: none.
- Adapt: go back to one step if two steps frustrate her.
- Evidence: she follows a two-step instruction (a CDC 30-month item, on the separate page **[R]**).

#### September 2027 — 27 months — Memory and storytelling

- Phrases: 오늘 뭐 했어? / hôm nay con làm gì?; 공원에 갔지? / mình đi công viên hả?
- Activities: talk about daycare, the park, or yesterday; use photos to help her remember (plan).
- Voice book: "our day" photo stories narrated by a parent.
- Parents: one "what happened today" chat at dinner or bedtime.
- Grandparents: ask about recent events; tell short family stories (plan).
- French: none.
- Adapt: if she answers in English (likely, after daycare), recast in the heritage language (plan).
- Evidence: she refers to a past event with any words or gestures.

#### October 2027 — 28 months — Back-and-forth conversation, connected ideas

- Phrases: 왜? / sao thế?; 그리고? / rồi sao nữa?
- Activities: simple questions in both directions; explaining wants; linking two events in play (plan).
- Voice book: as in July to September.
- Parents: let her lead a short conversation; respond to her topic.
- Grandparents: conversations during cooking, outings, and calls; traditional stories (plan).
- French: the H, decision 2 revisit.
- Adapt: shorter turns if she is tired.
- Evidence: 2 or more conversational turns on one topic; "and then" style links.

---

## F. AI feasibility assessment

### F.1 Summary table

| Capability | Today's reliability | Label | Verdict |
|---|---|---|---|
| Rule-based scheduling (exposures, caps, pause rule, reminders) | Reliable, deterministic, explainable | [D] | **Use rules, not AI** |
| Recording and playing family voices | Reliable | [D] | Core |
| TTS in KO / VI / EN | Generally good for standard varieties; regional Vietnamese fit is unverified | [A] | Use with a native check, as a fallback |
| ASR of a toddler (under 3) | **Not reliable** | [R] | **Do not use** |
| Pronunciation scoring of a toddler | **Not reliable, and not appropriate** | [R] + [D] | **Do not use** |
| ASR of a parent's voice note (adult speech) into a log entry | Useful accuracy for adults; Korean and Vietnamese accuracy needs testing | [A] | Later, with the parent confirming the result |
| LLM-written example phrases and conversation prompts in KO / VI | Useful drafts; errors and unnatural phrases are possible | [A] | Only with parent approval before use |
| LLM summary of the month's log for the review | Useful drafts | [A] | Optional; the summary links to the real log entries |
| LLM "assessment" of Victoria's development | Not appropriate | [D] | **Never** |

### F.2 Why not judge Victoria's speech automatically

- In a 2024 benchmark on typically developing 2- to 3-year-olds, OpenAI Whisper captured only about **50% of their words** correctly. About 20% were missed and 21% replaced (Benchmarking ASR for natural language samples, IEEE EMBC 2024). **[R]**
- In a 2025 study published by the Acoustical Society of America, 2-year-olds' words were transcribed correctly only about **57%** of the time and 3-year-olds' about **70%** (averaged across listeners), compared with about **94%** for adults. Voice assistants (Alexa, Siri) did worse than human listeners. Mothers had the highest accuracy of all listeners. **[R]**
- Another evaluation of Whisper Large v2 on young children's speech found word error rates of **48–70%** (Western University). **[R]**
- These studies are mostly on English. There is almost no published evidence for **Korean or Vietnamese toddler speech**. Vietnamese is a tonal language, and toddler tones are not yet stable. We should expect results to be the same or worse. **[A]**
- Victoria is younger (17–28 months) than most of the children in these studies.

**Conclusion:** a machine would often call a real attempt "wrong" (a false negative). This is exactly the harm that the brief forbids ("never label a normal developmental attempt as failure"). The best "speech recogniser" for Victoria is her parents, who are the most accurate listeners in the research above. The product therefore uses **caregiver-confirmed observations** and, after 24 months, **receptive touch-to-match** activities instead. **[D]**

### F.3 Reliable vs. experimental

- **Reliable now:** rule-based scheduling, audio record and playback, reminders, calendar feeds, export and delete.
- **Needs a short validation test in Phase 3:**
  1. TTS for each language: does each voice sound natural to Jeanette and David, and does the Vietnamese match the family's region?
  2. Adult ASR on short Korean and Vietnamese voice notes with mixed English words.
  3. LLM phrase quality in Korean and Vietnamese, rated by Jeanette and David.
  4. iPhone Home Screen web app: push, audio, and microphone recording on the family's real devices.
- **Experimental, not for now:** anything that listens to Victoria.

### F.4 What needs AI vs. rules (brief §9, question 12)

| Job | Rules | AI |
|---|---|---|
| Choose today's concepts | ✔ | |
| Reminders and swaps | ✔ | |
| Dinner phrases | ✔ (picked from curated cards) | Optional: drafts new cards, **parent approves** |
| Turn a parent's voice note into a log entry | | ✔ (adult ASR + extraction; parent confirms) |
| Monthly summary | ✔ (counts, lists) | Optional: a draft narrative that links to the log |
| "Why did you suggest this?" | ✔ (each suggestion shows the rule that made it) | |
| Judge Victoria's speech or development | ✘ | ✘ |

### F.5 AI assistant guardrails (brief §7)

- Each suggestion shows **why** (for example "skipped yesterday", "not heard for 5 days", "matches 'loves dogs'").
- The parents accept, edit, or reject each suggestion. Nothing changes without a parent's action.
- No quotas and no "you are behind" messages.
- No clinical words (delay, disorder, at risk). For a concern, the assistant points only to the static "talk with your doctor" page.
- No child data is used to train outside models. Only the minimum text is sent to an outside AI service (for example, concept names and the theme, not Victoria's name or recordings). **[D]**

---

## G. Prioritisation (impact vs. complexity)

This is a discovery view, not a roadmap.

| Feature group | Impact for Victoria and the family | Complexity | Position |
|---|---|---|---|
| Today view with trigger-based prompts for each parent | High | Low | **Do first** |
| Dinner guide (4 phrases) and "what to say back" cards | High | Low (curated content) | **Do first** |
| Fast observation log (tap + parent voice note) | High | Low (tap) / Medium (voice note) | **Do first** (tap); voice note soon after |
| Monthly review (the plan's 6 items) + "talk with your doctor" page | Medium–high | Low | **Do first** |
| Family voice recording (parents) | High | Medium | **Do first** |
| Reminders (Web Push + calendar feed) | High | Medium (iOS limits) | **Do first**, with the calendar fallback |
| Swap and rescheduling | Medium | Low | **Do first** |
| Grandparent prompts through the parents + printable card | Medium–high | Low | **Do first** |
| Family voice book (co-used; off before 24 months) | Medium | Medium | **Next** (ready for June 2027) |
| Touch-to-match activities (24+ months) | Medium | Medium | **Next** |
| AI phrase drafts with approval | Medium | Medium | **Later** |
| Grandparent accounts | Low–medium | Medium | **Later** |
| French | Low now | Medium | **Deferred** |
| Child ASR or pronunciation scoring | Negative (harm) | High | **Do not build** |

---

## H. Unresolved decisions

Only decisions that need the operator are listed. Each has a recommended default.

| # | Decision | Options | Recommended default and reason |
|---|---|---|---|
| 1 | Product concept | C1 / C2 / C3 | **C3**, parent-first with a co-used family voice book. Reason: B.2 and C.2. |
| 2 | French | (a) a 4th-language module now, (b) a secondary exposure track, (c) defer | **(c) Defer.** Revisit at 24 months and at about 3 years. Reasons: no French-speaking caregiver; app-only exposure is screen-based and is not supported by the research at this age (B.2); the heritage languages need the attention first (A.2). The data model keeps room for French. If BC French immersion is a future school option, a decision near age 3–4 is early enough. **[A]** |
| 3 | Child screen before 24 months (Nov 2026 – May 2027) | (a) off; (b) co-used only, a maximum of 5 minutes, family voices and photos only; (c) as in the brief | **(a) Off by default**, with **(b)** as an option that the parents choose knowingly. Reason: CPS (Canada) says no screen time under 2 except video chat; AAP allows co-use from 18 months. The parents decide, with the facts. |
| 4 | The adaptive rules | Keep the brief's "miss" rules / replace them with the exposure + observation rules in D.2 | **Replace**, but keep the brief's 4-day review and its "quietly reintroduce" rule. |
| 5 | New-concept cap | Global / per language; the number | **Global, 2 concepts a day, about 8 a week**, editable by the parents. |
| 6 | Grandparent access | (a) no accounts; parents pass prompts on and upload recordings; (b) light accounts (a link, no password) | **(a)** for the first version. **Answered:** Korean grandparents in Vancouver (KakaoTalk); Vietnamese grandparents in Vietnam (Zalo). See D.7. |
| 7 | Regional Vietnamese | North / South / mixed | **Answered: Hanoi (Northern).** All Vietnamese content uses Northern forms. Open item: David confirms "bố" or "ba". |
| 8 | Current language habit | — | **Answered:** every day, at least 30 minutes (A.2). Not answered and not needed for Phase 2: whether the parents want help to speak their heritage languages to each other. Default: keep English between the parents; the product does not prompt it. |
| 9 | Victoria's own voice | (a) never recorded; (b) optional parent-started memory clips | **(a)** for the first version. **(b)** later, if the family wants it. |
| 10 | Starter list (D.5) and merged duties (E.2) | — | Operator answered "ok" (2026-10-25). The lists stand as drafts. Jeanette and David can still correct single words in Phase 2. |

---

## I. Recommended product direction

**Recommendation: C3, a parent-first family language coach with a small, co-used family voice book.** **[D]**

Working name: **"Victoria's Family Language Companion"**.

1. **The core is for adults.** It gives Jeanette and David a short daily plan tied to their real routines. It tells each parent what to say, in their own language, at breakfast, dinner, bath, and bedtime. It also tells them what to say back when Victoria answers in another language. This works on the real problem (A.2) and on what research says drives bilingual development: the amount of live input in each language. **[R]**
2. **Evidence comes from the people who know Victoria best.** A one-tap or voice-note log records what she understands, attempts, and says, in any language. It never scores her, never compares her to monolingual counts, and never diagnoses.
3. **Rules, not black boxes.** Scheduling uses simple, visible rules (exposure, a 4-day review, a small global cap, a pause for hard or uninteresting concepts). AI is optional and only drafts things for the parents to approve.
4. **The child screen is small and safe.** The family voice book uses only family photos and family voices. A parent uses it with her. It is off by default before 24 months, in line with Canadian paediatric guidance. From 24 months it can add touch-to-match activities, which research supports for this age.
5. **Grandparents join without new technology.** The parents pass on weekly prompts and upload grandparents' songs and stories into the voice book.
6. **French waits** until the heritage routines are steady. The decision comes back at 24 months and at about 3 years.
7. **Privacy by default.** Private family space, no child voice recording, data in Canada where possible, full export and deletion, no ads, no trackers.

**Why this serves Victoria and the family best:** it puts the product's effort where the evidence says learning happens, in live and responsive talk with her parents and grandparents. It removes the parts that could hurt (screen time under 2, false "wrong" judgements, quizzing). It is also the simplest version to build and use.

**What happens next:** the operator reviews this document and answers the questions in section H. After written approval, Phase 2 (PRD) starts in bean `polyglot-8kty`.

---

## Appendix 1 — Answers to the 15 discovery questions (brief §9)

| # | Question | Recommendation | Label | See |
|---|---|---|---|---|
| 1 | Child app, parent system, or hybrid? | Hybrid, parent-first (C3) | [D] | C, I |
| 2 | French now or later? | Later. Revisit at 24 months and about 3 years. | [D] | H.2 |
| 3 | One path for all languages, or separate schedules? | One shared monthly theme and concept list (plan). Separate exposure tracking for each language and person. | [D] | E.1, D.2 |
| 4 | Are 30 shared concepts enough for the MVP? | Yes, if it starts from the plan's 10 function words and family people. It grows by monthly theme. | [D] | D.5 |
| 5 | Record words, phrases, or whole activities? | Mainly short **phrases** in context. Single words for the picture pages. Songs and greetings as whole clips. | [D] | D.6 |
| 6 | Unclear or typical toddler pronunciation? | The machine never judges it. A parent logs any attempt as an attempt. | [R] + [D] | F.2 |
| 7 | How to tell understanding from speaking? | Separate observation states: receptive (understood, picked) vs. expressive (attempt, spontaneous word, combination). | [D] | D.2 |
| 8 | How do activities change from 17 to 28 months? | From naming and choices, to instructions, phrases, feelings, questions, pretend play, positions, stories, conversation. | Plan + [D] | E.5 |
| 9 | Is 11 minutes right, and how much off-screen? | Keep the family's current 30+ minutes per heritage language a day, inside routines, nearly all off-screen. The screen is 0 minutes by default before 24 months and 3–5 co-used minutes after. | [R] (screen) + [D] | B.2, D.2 |
| 10 | In-app, push, email, or calendar reminders? | Web Push (needs the Home Screen app on iPhone) + a calendar feed as the fallback. Email only for summaries. | [R] (iOS) + [D] | D.4 |
| 11 | Grandparent accounts? | Not in the first version. Parents pass prompts on (KakaoTalk, Zalo) and upload recordings. | [D] | D.7, H.6 |
| 12 | What needs AI vs. rules? | Rules for scheduling and reminders. AI only for parent-approved drafts and parent voice-note transcription. | [D] | F.4 |
| 13 | How to show value without grades? | Parent-reported routine days, logged real moments across all languages, grandparent contacts, and the qualitative monthly review. | [D] | A.4 |
| 14 | MVP vs. later? | See the G table ("Do first" vs. "Next" / "Later"). | [D] | G |
| 15 | Risks to validate early? | TTS regional fit; adult ASR in KO/VI; LLM phrase quality; iPhone web-app push and audio; parents' real willingness to log; privacy of the outside services. | [A] | F.3, Appendix 2 |

## Appendix 2 — Platform feasibility notes (brief §4)

These are notes for Phase 3. They are not design decisions.

| Topic | Finding | Label |
|---|---|---|
| Audio autoplay | Browsers block audible playback until the user interacts with the page; audio must start from a tap. This fits the "tap → hear" pattern. The first sound in each session needs a tap. | [R] MDN, Chrome |
| Web Push on iPhone and iPad | Only for web apps **added to the Home Screen**, iOS/iPadOS 16.4 or later; permission must come from a user tap. | [R] WebKit, Apple |
| Web Push on Android and desktop | Supported in Chrome, Edge, and Firefox for normal websites. | [A] (to confirm on the family's devices) |
| Microphone recording (for the parents) | Needs HTTPS and a permission prompt. Recording APIs are supported in current Safari and Chrome. | [A] (to test on the family's devices) |
| iPhone Home Screen apps have their own storage | A Home Screen web app has its own cookies and storage, separate from Safari. Sign-in through an email link opens Safari, not the app; Apple suggests codes or passkeys instead. | [R] Apple WWDC23 |
| Locking a toddler into one app | iOS: Guided Access. Android: screen pinning. These are device settings that a parent turns on; a web app cannot do it. | [A] |
| Toddler touch | Large targets, no swipes or long-presses for the child, ignore palm and multi-touch, a parent gate to exit. | [D] |
| Device | A tablet on a stand, used with a parent, is better than a phone held by the child (AAP notes that propped-up screens make co-viewing easier). | [R] AAP + [D] |

## Appendix 3 — Privacy and law notes (brief §8; BC, Canada)

This is not legal advice. Phase 3 confirms these points.

| Point | Finding | Label |
|---|---|---|
| BC PIPA and the family | PIPA does not apply to personal information collected, used, or disclosed "for the personal or domestic purposes" of the individual (s. 3(2)(a)). The BC government's examples are a holiday card list and home movies. A private family app used only by the family is very probably in this exclusion. If the product is ever offered to other families or sold, PIPA (or PIPEDA) applies. | [R] statute + [A] (applicability) |
| PIPEDA | The federal private-sector law has a similar personal/domestic exclusion. It applies to organisations in commercial activity. | [A] |
| Outside services (hosting, TTS, ASR, LLM) | These companies process data for commercial purposes, so their own privacy duties apply to them. The OPC's cross-border guidance says an organisation stays accountable for data it sends to a processor, including outside Canada, and must use contracts to give "a comparable level of protection". | [R] OPC |
| What this means in practice | The law is probably not the main constraint for a family-only app, so the product **chooses** strong practices: minimum data; no child voice; Canadian data regions where offered; a list of each service, its country, and whether it keeps or trains on data; no outside service gets Victoria's name or recordings unless it is necessary. | [D] |
| Consent inside the family | Each adult whose voice is recorded (parents, grandparents) agrees to it and can delete their own recordings. Victoria cannot consent. Her parents decide, and the default is not to record her. | [D] |
| Retention | Keep the log and family recordings until a parent deletes them. Delete raw parent voice notes after transcription and confirmation, unless the parent chooses to keep them. | [D] |
| COPPA (US), GDPR (EU) | These do not apply to the family itself. They matter only where an outside service's own terms bring them in. Phase 3 checks each service's terms for child data. | [A] |

## Sources

Accessed 2026-10-25 unless noted.

### Screen time and media

- Canadian Paediatric Society — *How much for preschoolers? (1–4 years)*: "Children under 2 years old: Screen time is not recommended. Children 2 to 4 years old: limit screen time to less than 1 hour every day." <https://cps.ca/en/active-actifs/how-much-for-preschoolers>
- Canadian Paediatric Society — *Too much screen time can affect early child development* (news release; quotes "no benefits for infants and toddlers, with the exception of interactive video-chatting"). <https://cps.ca/en/media/too-much-screen-time-can-affect-early-child-development-paediatricians>
- Canadian Paediatric Society — *Doctors should counsel parents of young children on screen time* (the "4 Ms"). <https://cps.ca/en/media/doctors-should-counsel-parents-of-young-children-on-screen-time>
- AAP Council on Communications and Media (2016). *Media and Young Minds*. Pediatrics 138(5): e20162591. <https://publications.aap.org/pediatrics/article/138/5/e20162591/60340/Media-and-Young-Minds>
- AAP — *Preferred Method of Screen Time / Selecting Best Shows/Games for Toddlers* (co-viewing; propped-up screens). <https://www.aap.org/en/patient-care/media-and-children/center-of-excellence-on-social-media-and-youth-mental-health/qa-portal/qa-portal-library/qa-portal-library-questions/preferred-method-of-screen-time/>
- World Health Organization (2019). *Guidelines on physical activity, sedentary behaviour and sleep for children under 5 years of age*. <https://www.who.int/publications/i/item/9789241550536>

### Milestones (CDC pages updated May 2026)

- CDC — *Milestones by 18 Months*. <https://www.cdc.gov/act-early/milestones/18-months.html>
- CDC — *Milestones by 2 Years*. <https://www.cdc.gov/act-early/milestones/2-years.html>
- CDC — *Milestones by 30 Months*. <https://www.cdc.gov/act-early/milestones/30-months.html>
- CDC — *CDC's Developmental Milestones* ("not a substitute for standardized, validated developmental screening tools"). <https://www.cdc.gov/act-early/milestones/index.html>

Verification of the plan's milestone table: the plan's 18-month, 24-month, and 30-month texts match the current CDC pages in meaning. Note that CDC milestones describe what **most children (75% or more)** do by that age.

### Bilingual development

- ASHA — *Learning More Than One Language*. <https://www.asha.org/public/speech/development/learning-more-than-one-language/>
- AAP / HealthyChildren.org — *7 Myths and Facts About Bilingual Children Learning Language*. <https://www.healthychildren.org/English/ages-stages/gradeschool/school/Pages/7-Myths-Facts-Bilingual-Children-Learning-Language.aspx>
- Hoff, E., Core, C., Place, S., Rumiche, R., Señor, M., & Parra, M. (2012). Dual language exposure and early bilingual development. *Journal of Child Language*, 39(1), 1–27. <https://doi.org/10.1017/S0305000910000759>
- Core, C., Hoff, E., Rumiche, R., & Señor, M. (2013). Total and conceptual vocabulary in Spanish–English bilinguals from 22 to 30 months. *Journal of Speech, Language, and Hearing Research*. <https://pmc.ncbi.nlm.nih.gov/articles/PMC4337205/>

### Learning from screens and live interaction

- Kuhl, P. K., Tsao, F.-M., & Liu, H.-M. (2003). Foreign-language experience in infancy: Effects of short-term exposure and social interaction on phonetic learning. *PNAS*, 100(15), 9096–9101. <https://doi.org/10.1073/pnas.1532872100>
- Myers, L. J., LeWitt, R. B., Gallo, R. E., & Maselli, N. M. (2017). Baby FaceTime: can toddlers learn from online video chat? *Developmental Science*, 20(4), e12430. <https://doi.org/10.1111/desc.12430>
- Kirkorian, H. L., Choi, K., & Pempek, T. A. (2016). Toddlers' word learning from contingent and noncontingent video on touch screens. *Child Development*, 87(2), 405–413. <https://doi.org/10.1111/cdev.12508>
- Co-viewers support participation in video chat interactions, but live experiences promote richer word learning for 24- to 36-month-olds (2019). *Journal of Children and Media*. <https://doi.org/10.1080/17482798.2019.1646294>

### Speech recognition and children

- Benchmarking Automatic Speech Recognition Technology for Natural Language Samples of Children With and Without Developmental Delays (2024). IEEE EMBC. <https://doi.org/10.1109/embc53108.2024.10782773>
- Voice assistant technology continues to underperform on children's speech (2025). Acoustical Society of America. <https://doi.org/10.1121/10.0036052>
- Automatic Speech Recognition of Young Children's Speech (Western University). <https://uwo.scholaris.ca/server/api/core/bitstreams/d472aca5-1b93-4a8c-b50c-3142c8c808a6/content>

### Web platform

- MDN — *Autoplay guide for media and Web Audio APIs*. <https://developer.mozilla.org/en-US/docs/Web/Media/Guides/Autoplay>
- Chrome for Developers — *Autoplay policy in Chrome*. <https://developer.chrome.com/blog/autoplay>
- WebKit — *Web Push for Web Apps on iOS and iPadOS*. <https://webkit.org/blog/13878/web-push-for-web-apps-on-ios-and-ipados/>
- Apple — *Sending web push notifications in web apps and browsers*. <https://developer.apple.com/documentation/usernotifications/sending-web-push-notifications-in-web-apps-and-browsers>
- Apple WWDC23 — *What's new in web apps*. <https://developer.apple.com/videos/play/wwdc2023/10120/>

### Privacy law (BC and Canada)

- BC *Personal Information Protection Act*, SBC 2003, c 63, s. 3(2)(a). <https://www.canlii.org/en/bc/laws/stat/sbc-2003-c-63/latest/sbc-2003-c-63.html>
- Government of BC — *Exclusions from Personal Information Protection Act*. <https://www2.gov.bc.ca/gov/content/employment-business/business/managing-a-business/running-a-business/protect-personal-information/exclusions>
- OIPC BC — *A Guide to B.C.'s Personal Information Protection Act*. <https://www.oipc.bc.ca/documents/guidance-documents/1371>
- Office of the Privacy Commissioner of Canada — *Guidelines for processing personal data across borders*. <https://www.priv.gc.ca/en/privacy-topics/airports-and-borders/gl%5Fdab%5F090127/>
- Office of the Privacy Commissioner of Canada — *Guidance on assessing third-party service providers*. <https://www.priv.gc.ca/en/privacy-topics/privacy-for-businesses/appropriate-handling-of-personal-information/gd_third-party_202609/>

## Appendix 4 — Coverage of the brief

| Brief section | Where it is answered |
|---|---|
| Role and mandatory workflow | Header (status, scope limit) |
| §1 Product vision (A: child app, B: dashboard) | A, B.2, C, D.1, D.3 |
| §2 Source of truth, responsibilities, French, daily routine | A.2, B.3, D.2, E.1, E.2, H.2 |
| §3 12-month curriculum | E.5 |
| §4 Learning app: concepts, voice and audio, interactions, platform | D.1, D.5, D.6, F, Appendix 2 |
| §5 Adaptive daily lesson: shape, "miss", cap, worked example | D.2 |
| §6A Today dashboard | D.3 |
| §6B Parent reminders | D.4 |
| §6C Shared calendar and swaps | D.3, D.4 |
| §6D Grandparents | D.7 |
| §6E Dinner guide | D.4 (example table) |
| §6F Observation log | D.2 (taxonomy), D.3 |
| §6G Monthly review and milestones | D.3, E.1, E.5 (June) |
| §7 AI assistant | F.4, F.5 |
| §8 Safety, privacy, appropriateness | B.2, D.8, F.2, Appendix 3 |
| §9 15 discovery questions | Appendix 1 |
| §10 Phase 1 deliverables A–I | Headings A–I |
| §11 Communication requirements | Evidence labels, E.2 (no silent plan change), H |
| Plan ↔ brief deltas (bean) | E.2 |
| Planner starting positions (bean) | No automatic speech judgement: **confirmed** (F.2). Child never sees a "miss": **confirmed** (D.1, D.2). Routine mostly off-screen: **confirmed and made stronger** (B.2). French exposure-only by default: **changed to "defer"** (H.2). The reason: exposure-only French would mean screen-only exposure before 24 months. |

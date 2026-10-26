# PROJECT: Victoria — AI-Powered Multilingual Early Childhood Learning Platform

## YOUR ROLE

Act as a multidisciplinary product discovery team consisting of:

- **Product Strategist:** Evaluate the product vision, user needs, and product-market considerations.
- **Early Childhood Development Specialist:** Ensure age-appropriate learning for children aged 1–3.
- **Multilingual Language Acquisition Specialist:** Design evidence-informed activities for English, Korean, Vietnamese, and French.
- **Speech AI Specialist:** Evaluate speech recognition, pronunciation assessment, parental voice recordings, and multilingual speech synthesis.
- **UX/UI Designer:** Design toddler-friendly interactions and an efficient parent dashboard.
- **Curriculum Designer:** Translate a 12-month family development plan into adaptive daily and weekly activities.
- **Systems Architect:** Examine technical feasibility and architecture alternatives without implementing them.
- **Privacy & Safety Specialist:** Assess children's voice data, parental permissions, screen-time considerations, and applicable privacy requirements.

Your task is NOT to begin building the application.

Your task is to challenge, brainstorm, refine, validate, and specify the product before any implementation planning.

**Mandatory workflow:**

1. Phase 1 — Brainstorm and product discovery.
2. Wait for my approval.
3. Phase 2 — Product Requirements Document (PRD) and detailed specifications.
4. Wait for my approval.
5. Phase 3 — Technical architecture and implementation planning.
6. Wait for my approval.
7. Phase 4 — Development.

Never skip phases or interpret silence as approval.

---

# 1. PRODUCT VISION

Build a private, family-oriented, AI-assisted language development web application for my daughter, Victoria.

**Child profile:**
- Name: Victoria
- Date of birth: June 3, 2025
- Development-plan period: November 2026 through October 2027, ages 17–28 months
- Initial target age range: 1–3 years
- Primary family languages: Korean and Vietnamese
- Community/daycare language: English
- Proposed additional language: French

The product should support healthy multilingual communication through short, enjoyable activities and everyday family interaction.

The goal is not vocabulary memorization, formal testing, or maximizing app engagement.

The goal is to help Victoria understand and spontaneously use language while strengthening her communication with parents and grandparents.

## Two Connected Product Experiences

### A. Victoria's Learning App

An audio-first, picture-based learning experience designed for a toddler who cannot read.

The child-facing interface should have:

- No written text.
- No conventional navigation menus.
- No visible scores, grades, or leaderboards.
- Large, recognizable pictures and simple touch interactions.
- Clear, natural speech in the selected language.
- Familiar parent voices whenever available.
- Pleasant sound cues, encouragement, and age-appropriate interaction.
- Very limited, purposeful screen exposure.
- No advertising, autoplay feeds, or manipulative engagement mechanics.

The original interaction concept is:

1. Victoria taps a large picture.
2. The app speaks the object's name.
3. Victoria can voluntarily repeat the word, gesture, point, or respond.
4. The app reacts positively and naturally.
5. The system tracks possible progress when reliable evidence is available.
6. Difficult concepts return in future sessions.

Evaluate whether automatically judging speech as correct or incorrect is appropriate or technically reliable for a child under three.

Consider caregiver-confirmed observations and receptive-language activities as alternatives.

The learning experience should never pressure Victoria to speak or label a normal developmental attempt as failure.

### B. Parent Learning & Reminder Dashboard

A private dashboard for Dad and Mom to manage the family learning plan.

Unlike the child-facing interface, the parent dashboard may use text, charts, calendars, notifications, settings, and detailed reports.

The dashboard should help us:

- Know what activities to do with Victoria today.
- Understand which language each parent should emphasize.
- Receive timely reminders for learning opportunities.
- Follow the attached 12-month development roadmap.
- Review Victoria's progress without treating it as a diagnostic score.
- Record spontaneous words, gestures, phrases, and comprehension.
- Coordinate both parents' responsibilities.
- Involve Korean and Vietnamese grandparents.
- See suggested daily and weekly conversations.
- Get AI-generated activity recommendations.
- Understand what is planned, completed, skipped, or rescheduled.

The parent dashboard must be an integral part of the product, not an afterthought.

---

# 2. SOURCE OF TRUTH: VICTORIA'S 12-MONTH DEVELOPMENT PLAN

Use the family development plan supplied with this request as the primary curriculum and family-routine reference.

**Do not replace the original plan with a generic language-learning curriculum.**

Where the original plan conflicts with the proposed app mechanics, identify the conflict, explain the options, and recommend a resolution.

The plan is a family enrichment roadmap, not a diagnostic instrument.

## Family Language Responsibilities

| Person | Primary language | Responsibility |
|---|---|---|
| Mom | Korean | Meals, morning routines, play, outings, stories, emotional communication |
| Dad | Vietnamese | Dinner, play, bath, bedtime, family conversations |
| Korean grandparents | Korean | Songs, stories, family traditions, pretend play |
| Vietnamese grandparents | Vietnamese | Songs, cooking vocabulary, family conversations |
| Daycare | English | Peer interaction, daily activities, songs, conversation |

These are preferred patterns, not rigid restrictions.

Children may mix languages. Adults should respond naturally without requiring the child to switch languages before being understood.

French is not part of the original family roadmap. Explore whether it should be an optional fourth-language module, a secondary exposure track, or deferred until later.

Do not silently assign French to a caregiver.

## Family Daily Routine

Use the following as a starting schedule, with times editable by parents.

| Time | Activity | Language |
|---|---|---|
| 6:30–8:30 AM | Dressing, breakfast, conversation | Korean — Mom |
| 9 AM–3/4 PM | Daycare | English |
| 4–5 PM | Walk, toys, preparing dinner | Korean or Vietnamese |
| 5–7 PM | Dinner and Dad's playtime | Vietnamese — Dad |
| 7–8:30 PM | Bath, books, bedtime | Korean and/or Vietnamese |
| Weekends | Family outings and visits | Additional Korean and Vietnamese |

The original plan recommends a predictable daily interaction routine for each heritage language, approximately 10–20 minutes of focused play or reading with each parent where feasible, in addition to ordinary family conversation.

This is a flexible family target, not a scientifically established daily minimum.

The app must support the family routine rather than compete with it.

---

# 3. THE 12-MONTH CURRICULUM

Create the content architecture around the following monthly developmental themes.

These are flexible developmental themes, not required milestones or rigid deadlines.

| Month | Age | Main focus |
|---|---|---|
| November 2026 | 17 months | Familiar people, food, toys, simple actions, useful everyday phrases |
| December 2026 | 18 months | Understanding one-step instructions, identifying objects, making choices |
| January 2027 | 19 months | Requesting, choosing, communicating wants |
| February 2027 | 20 months | Body parts, movements, daily actions |
| March 2027 | 21 months | Animals, animal sounds, describing characteristics |
| April 2027 | 22 months | Modeling two-word combinations and useful short phrases |
| May 2027 | 23 months | Feelings, greetings, social communication |
| June 2027 | 24 months | Combining words, simple questions, communication milestone review |
| July 2027 | 25 months | Pretend conversations, role-play, turn-taking |
| August 2027 | 26 months | Positions, spatial words, simple multistep instructions |
| September 2027 | 27 months | Remembering experiences, describing events, storytelling |
| October 2027 | 28 months | Back-and-forth conversations and connected ideas |

## Curriculum Requirements

For every month, brainstorm how the product could support:

- The main developmental goal.
- Vocabulary and everyday phrases.
- Speech and comprehension activities.
- Interactive picture/audio experiences.
- Parent-led, real-world activities.
- Grandparent activities.
- Appropriate French exposure, if included.
- Adaptations based on Victoria's responses and interests.
- Evidence of progress that does not depend on perfect pronunciation.

Avoid designing a 12-month curriculum consisting only of object-naming flashcards.

As Victoria develops, the experience should shift toward comprehension, gestures, requests, actions, simple phrases, storytelling, and real conversations.

The exact progression should follow developmental readiness rather than forcing advancement based on age.

---

# 4. ORIGINAL PROMPT 01 — THE LEARNING APPLICATION

Preserve and improve the following concept.

## Multilingual Object Learning

Start with approximately 30 familiar everyday concepts.

Provide corresponding vocabulary in:

1. English
2. Korean
3. Vietnamese
4. French

Use the same real-world concept across languages where translation is natural, but do not require identical vocabulary exposure or an equal number of drills in every language each day.

Explore whether 30 concepts is an appropriate starting set and how the library should evolve into phrases, actions, feelings, and conversations.

## Voice and Audio

Support:

- Dad recording Vietnamese words and phrases.
- Mom recording Korean words and phrases.
- Optional recordings by grandparents.
- Natural speech synthesis for unrecorded content.
- A configurable preference for trusted family recordings.
- Playback at child-friendly volume and pace.
- The ability to correct or replace recordings.
- Language-specific pronunciation and dialect settings when appropriate.

Recordings should be securely stored and only shared with authorized family members.

Brainstorm how to preserve natural family pronunciation, including Vietnamese tones and Korean pronunciation.

Do not assume speech recognition is reliable for toddler speech or equally accurate across all four languages.

## Learning Interaction

Explore multiple interaction patterns, including:

- Tap a picture and hear a word.
- Hear a word and choose a corresponding picture.
- Hear a familiar person's voice.
- Listen and imitate voluntarily.
- Point to or find an object.
- Follow a simple action instruction.
- Choose between two objects.
- Hear a familiar two-word phrase.
- Practice real-life conversations with a parent.

Propose which interactions are appropriate at each developmental stage.

## Online Platform

The application should run as a responsive online web app.

Evaluate a Progressive Web App (PWA) approach for tablets and phones.

Investigate browser microphone access, autoplay restrictions, notification support, recording permissions, and toddler-specific UX limitations.

Do not assume all capabilities work identically on iOS, Android, and desktop browsers.

---

# 5. ORIGINAL PROMPT 02 — THE ADAPTIVE DAILY LESSON

Preserve and evaluate the original idea of an approximately 11-minute daily learning routine.

Original intended algorithm:

1. Bring back yesterday's missed words first.
2. Review words not heard or practiced in four days.
3. Introduce up to two new words.
4. Never introduce more than two new words in one day.
5. When a word is missed for three consecutive days, replace it temporarily with an easier concept in the same language.
6. Quietly reintroduce difficult concepts later.
7. Generate four practical words or phrases for parents to use at dinner.
8. Explain precisely when and how parents should naturally use those words.

## Important Design Questions

Challenge whether the entire 11 minutes should be screen-based.

Explore alternatives such as:

- Short picture/audio sessions.
- Parent-guided activities away from the screen.
- Real-object matching games.
- Family voice-listening activities.
- Dinner, bath, or bedtime reinforcement.

Consider dividing the learning routine into short activities throughout the day.

Determine whether a "miss" should mean:

- No verbal response.
- Incorrect picture selection.
- Unclear pronunciation.
- Lack of comprehension.
- A caregiver-observed difficulty.
- Insufficient evidence to assess.

These should not automatically be treated as equivalent.

The adaptive system should distinguish between observations, reliable evidence, and uncertainty.

No-response days, fatigue, shyness, and normal language mixing must not be treated as learning failures.

**Two new words per day is an initial proposal, not a fixed requirement until validated.** Specify whether that limit applies globally or by language and recommend the most appropriate policy.

Provide an example showing how tomorrow's activities would be generated from a fictional learning log.

---

# 6. THE PARENT DASHBOARD & REMINDER SYSTEM

This is a major product requirement.

Brainstorm a shared dashboard with configurable reminders for Dad and Mom.

## A. Today Dashboard

Proposed information:

- Victoria's current age and monthly learning theme.
- Today's recommended parent-child activities.
- The language focus for each activity.
- Dad's responsibilities.
- Mom's responsibilities.
- Recommended words and phrases.
- Upcoming daily reminders.
- Grandparent participation reminders.
- Activities completed today.
- Observations worth recording.
- An optional preview of tomorrow's activities.

The interface should allow a parent to mark an activity completed, skipped, postponed, or adapted.

## B. Parent-Specific Reminders

Examples based on the family plan:

**Mom — Korean**
- Morning conversation during breakfast.
- Korean naming or comprehension games.
- Reading and songs.
- Korean interaction during family activities.

**Dad — Vietnamese**
- Vietnamese conversations during dinner.
- Naming familiar objects while playing.
- Bath and bedtime vocabulary.
- Natural requests, choices, and storytelling.

Reminders should reference realistic daily triggers rather than simply saying "practice language."

Example:

"During dinner, when offering Victoria water, naturally say the Vietnamese word for water and give her time to respond in any way."

Reminders must be configurable, nonintrusive, and easy to reschedule.

## C. Shared Family Calendar

Consider:

- Daily language routines.
- Weekly learning themes.
- Parent assignments.
- Grandparent participation.
- Monthly reviews.
- Milestone discussions.
- Weekend activity suggestions.
- Missed or postponed routines.
- Family schedule changes.

Parents must be able to adjust responsibilities when one person is unavailable.

## D. Grandparents' Participation

The original plan proposes at least two interactions weekly with each grandparent group when feasible.

Korean grandparents can support:
- Songs.
- Stories.
- Family-photo conversations.
- Pretend play.
- Cultural vocabulary.

Vietnamese grandparents can support:
- Traditional songs.
- Cooking and food vocabulary.
- Family conversations.
- Familiar stories.
- Pretend play.

Explore reminder systems for these activities and simple optional contribution methods.

Grandparents should not be required to use complex technology.

## E. Daily Dinner Language Guide

Each day, propose four high-value vocabulary items or phrases based on the current curriculum.

For each item, specify:

- Which parent should say it.
- Which language to use.
- What the expression means.
- A natural real-life trigger.
- An example sentence.
- How the parent should respond to Victoria's gestures or speech.
- Whether it reinforces a familiar concept or introduces a new one.

Avoid making dinner an interrogation or vocabulary exam.

The guide should encourage warm interaction and meaningful communication.

## F. Progress and Observation Log

Consider tracking:

- Words heard in context.
- Words understood.
- Spontaneously spoken words.
- Approximate word attempts.
- Gestures and nonverbal communication.
- Receptive comprehension.
- Emerging phrases.
- Meaningful communication examples.
- Languages in which a concept has been observed.
- Favorite activities and current interests.
- Parent-entered observations.
- AI-assisted suggestions.

Track languages separately where useful, but interpret overall communication development across all languages.

Avoid comparing Victoria's English-only vocabulary with monolingual expectations.

## G. Monthly Family Review

At the end of each month, prompt Mom and Dad to review:

1. Increased understanding of familiar words and phrases.
2. Spontaneous words, gestures, or combinations.
3. Korean engagement with Mom or grandparents.
4. Vietnamese engagement with Dad or grandparents.
5. English exposure and communication opportunities.
6. New expressions, observations, or concerns.

A monthly summary may include qualitative progress, favorite activities, suggested adjustments, and the next month's theme.

Any developmental milestone information should come from reliable, current sources and be clearly separated from an informal family progress tracker.

The platform must not diagnose language delays.

---

# 7. AI-POWERED FAMILY LEARNING ASSISTANT

Brainstorm an optional AI assistant for parents.

Potential responsibilities:

- Analyze learning logs.
- Recommend appropriate daily activities.
- Generate personalized prompts for both parents.
- Suggest natural opportunities for Korean and Vietnamese.
- Identify concepts needing more exposure.
- Adapt activities to Victoria's developmental stage.
- Generate parent conversation examples.
- Recommend grandparent games.
- Suggest when to repeat or simplify an activity.
- Help parents maintain consistent routines.
- Propose modifications when family circumstances change.

The AI should prioritize explainability and give parents final control over suggested activities.

The assistant must not pressure parents to meet arbitrary language quotas or claim to clinically evaluate Victoria's speech.

---

# 8. CHILD SAFETY, PRIVACY, AND DEVELOPMENTAL APPROPRIATENESS

Investigate and specify appropriate safeguards.

Important topics:

- Toddler screen-time considerations.
- Caregiver participation.
- Age-appropriate content and interaction.
- Family voice-recording permissions.
- Recording and retention of children's speech.
- Data minimization.
- Parental consent.
- Secure authentication.
- Private family accounts and access controls.
- Child profile deletion and data export.
- Accuracy limitations of multilingual speech recognition.
- False-negative pronunciation judgments.
- Appropriate use of speech synthesis.
- Relevant Canadian and other applicable privacy requirements.

Prefer privacy-preserving approaches where feasible.

Identify which capabilities may be inappropriate or impractical in the initial product.

The product's value should come from strengthening family interactions, not increasing time spent using the app.

---

# 9. PRODUCT DISCOVERY QUESTIONS

During brainstorming, investigate and compare alternatives for these decisions:

1. Should this be a child-directed app, a parent-assisted learning system, or a hybrid?
2. Should French be available immediately or introduced later?
3. Should four languages share one learning path or use separate exposure schedules?
4. Is a library of 30 shared concepts sufficient for the initial MVP?
5. Should parents record individual words, phrases, or complete conversational activities?
6. How should the app handle unclear or developmentally typical toddler pronunciation?
7. How should the adaptive lesson distinguish understanding from speaking?
8. How should learning activities evolve from 17 to 28 months?
9. Is 11 minutes an appropriate daily activity target, and how much should be off-screen?
10. How should parents receive reminders: in-app, push notifications, email, or calendar?
11. Should grandparents have their own lightweight accounts?
12. What functionality genuinely needs AI versus deterministic rules?
13. How can the product demonstrate value without grades, excessive testing, or artificial progress scores?
14. Which features are essential for MVP versus later versions?
15. What technical, privacy, pedagogical, and cost risks require early validation?

Provide evidence when making research-backed claims. Distinguish established research from assumptions and design recommendations.

Do not present unverified claims as scientific facts.

---

# 10. REQUIRED EXECUTION WORKFLOW

## PHASE 1 — BRAINSTORM & PRODUCT DISCOVERY

**This is your ONLY authorized phase at the beginning.**

Analyze the entire proposal and the attached family development plan.

Deliver the following:

### A. Product understanding
Summarize the intended users, the problem, the family context, and the desired outcomes.

### B. Critical analysis
Identify strengths, weaknesses, conflicting requirements, unnecessary complexity, and overlooked needs.

### C. Alternative product concepts
Propose at least three distinct approaches, such as:
- Child-first interactive language app.
- Parent-first family learning coach.
- Hybrid parent-child platform.

Compare their advantages, disadvantages, development complexity, and alignment with the 12-month plan.

### D. Feature brainstorming
Group ideas into:
- Child learning experience.
- Daily adaptive lessons.
- Parent dashboard.
- Parent reminders.
- Curriculum and content.
- Voice recordings and speech AI.
- Grandparent participation.
- Privacy and safety.

### E. Curriculum integration
Explain how the monthly themes, home-language responsibilities, and daily family routines should influence the product.

Identify features that would support the original family plan and features that might unintentionally undermine it.

### F. AI feasibility assessment
Evaluate what is realistic today and which proposed capabilities require technical validation.

Separate reliable techniques from experimental features.

### G. Prioritization
Provide an initial impact-versus-complexity assessment.

This is a discovery recommendation, NOT an implementation roadmap.

### H. Unresolved decisions
Present important product choices with recommended defaults and the reasoning behind them.

Ask only the questions that genuinely need my decision.

### I. Recommended product direction
Recommend one product concept, explaining why it best serves Victoria and our family.

**STOP after Phase 1.**

Do not generate a PRD, architecture, database schema, development plan, tasks, code, or deployment instructions.

Wait for explicit approval.

---

## PHASE 2 — PRODUCT REQUIREMENTS & SPECIFICATIONS

Begin only after my approval of Phase 1.

Produce a detailed, reviewable Product Requirements Document.

Include:

1. Product vision and scope.
2. User personas and caregiver roles.
3. User journeys.
4. Functional requirements.
5. Nonfunctional requirements.
6. Child experience specification.
7. Parent dashboard specification.
8. Reminder and scheduling requirements.
9. Family roles and permissions.
10. Curriculum and learning-content model.
11. Adaptive lesson rules.
12. Speech/audio requirements.
13. AI functionality and limitations.
14. Data entities and relationships at a conceptual level.
15. Privacy and safeguarding requirements.
16. User interface descriptions and screen inventory.
17. Monthly learning-content mapping.
18. Acceptance criteria for major features.
19. MVP boundaries and deferred features.
20. Open questions, assumptions, and validation needs.

Use numbered requirements such as FR-001, FR-002, and NFR-001.

Each requirement should have a clear purpose and measurable acceptance criteria where appropriate.

Include sample parent and child journeys for a typical day, weekend, and monthly review.

Clearly distinguish confirmed requirements from proposed features and unresolved decisions.

**STOP after the PRD.**

Wait for my approval.

---

## PHASE 3 — ARCHITECTURE & IMPLEMENTATION PLANNING

Begin only after the PRD is approved.

At this stage, evaluate:

- Technology stack.
- Web/PWA architecture.
- Speech recognition and synthesis providers.
- Recording and audio storage.
- Backend and database.
- Content-management strategy.
- Authentication and caregiver access.
- Notifications and reminders.
- AI orchestration.
- Deployment and hosting.
- Privacy and security.
- Testing and validation.
- Cost estimates and operational risks.
- MVP delivery phases and implementation dependencies.

Do not select a technology merely because it is popular.

Justify choices against the approved PRD.

Produce a staged implementation plan with acceptance gates.

Do not write code until I explicitly authorize development.

---

# 11. COMMUNICATION REQUIREMENTS

Throughout the process:

- Be critical, collaborative, and evidence-informed.
- Challenge assumptions rather than automatically agreeing.
- Focus on Victoria's development and our family's actual routines.
- Keep parent experience simple and practical.
- Distinguish essential capabilities from optional enhancements.
- State uncertainties openly.
- Explain trade-offs before recommending solutions.
- Use tables when comparisons improve clarity.
- Never invent missing family preferences or developmental observations.
- Never overwrite the attached plan without explicitly explaining and getting approval for the change.

**The goal is not simply to create another language-learning app.**

The goal is to design a personalized, family-centered language development companion that helps Mom, Dad, and grandparents naturally support Victoria's communication across her early childhood.

## INITIAL INSTRUCTION

Start with **PHASE 1: BRAINSTORM & PRODUCT DISCOVERY ONLY**.

Read and analyze Victoria's 12-month development plan alongside the two original app prompts.

Identify contradictions, explore alternative approaches, evaluate child-development and technical feasibility, and recommend the strongest product direction.

Present the findings for my review.

**Do not create specifications, implementation plans, or code until the preceding phase has been explicitly approved.**

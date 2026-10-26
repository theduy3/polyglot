---
# polyglot-7nl9
title: 'Victoria Phase 1: brainstorm and product discovery'
status: completed
type: task
priority: high
tags:
    - lane:afk
    - gate:operator
    - role:claude
created_at: 2026-10-26T04:28:56Z
updated_at: 2026-10-26T06:33:12Z
parent: polyglot-f5m1
---

# Phase 1 — Brainstorm and product discovery (Victoria)

Deliverable is a document, not code: `docs/discovery/phase-1-discovery.md`. Write it as the multidisciplinary team named in the brief (product strategy, early-childhood development, multilingual acquisition, speech AI, UX/UI, curriculum, systems architecture as feasibility only, privacy/safety). After it is written, stop and wait for operator approval. Do not start the PRD.

## Preconditions (blocking — check first)
- [ ] `docs/source/victoria-brief.md` holds the full operator brief, verbatim, with §8 complete and every later section.
- [ ] `docs/source/victoria-12-month-plan.*` holds the family development plan, verbatim.
- If either file is missing, write nothing. Report `BLOCKED: missing source input` and name the file.

## Document structure (brief §10 Phase 1 — mandatory headings, in this order)
A. Product understanding · B. Critical analysis · C. Alternative product concepts (≥3: child-first app, parent-first coach, hybrid; compare advantages, disadvantages, complexity, fit to the 12-month plan) · D. Feature brainstorming (grouped by the 8 groups in §10 D) · E. Curriculum integration (features that support the plan vs. features that may undermine it) · F. AI feasibility (reliable vs. experimental) · G. Prioritization (impact vs. complexity; no roadmap) · H. Unresolved decisions (recommended defaults + reasons; ask only real decisions) · I. Recommended product direction.

Also include a table that answers each of the 15 §9 discovery questions with a recommendation and a pointer to the heading that supports it. Label each claim as **established research**, **assumption**, or **design recommendation** (§9, §11).

Jurisdiction: Vancouver, British Columbia, Canada (operator, 2026-10-25). Analyse BC PIPA vs PIPEDA applicability, including the personal/domestic-purpose exclusion for a private family app and the duties of any third-party vendor (hosting, TTS, ASR, LLM) that processes the family's data. Cover cross-border transfer of child voice data (vendor regions outside Canada) and OPC/BC OIPC guidance on children's data. Note COPPA/GDPR only where a chosen vendor's own terms bring them in.

## Plan ↔ brief deltas the planner found (Phase 1 must resolve each; never change the plan silently — §11)
| # | Plan (`victoria-12-month-plan.md`) | Brief (`victoria-brief.md`) | Question to resolve |
|---|---|---|---|
| 1 | Trilingual (EN/KO/VI). No French anywhere. | Adds French as a proposed 4th language. | French scope (see coverage item 3). |
| 2 | Dad: bath, bedtime, play, meals, **weekend activities**. Mom: meals, play, outings, reading, emotional talk. | Dad: dinner, play, bath, bedtime, family conversations. Mom adds **morning routines**. | Merge into one responsibility table for operator sign-off. |
| 3 | November starter set = **10 items**, 3 languages, mostly phrases/verbs (더, 먹자, 다 했어, 가자, 이리 와). | ~**30 concepts** in 4 languages, object-led. | Starter-set size and kind (objects vs. functional words). Plan items are seed content. |
| 4 | Bedtime: KO and/or VI **in separate routines**. | KO and/or VI. | Keep the plan's "separate routines" rule? |
| 5 | Monthly review: parents **and grandparents**, 5 minutes, 6-item checklist; shared log with **3** language headings. | Mom and Dad review; log includes French. | Who reviews; log headings. |
| 6 | CDC milestone table includes **30 months (Dec 2027)**, after the plan window. | Window ends Oct 2027 (28 months). | Show the 30-month row or not. Verify each milestone text against the current CDC page. |
| 7 | Plan's open question: which languages Mom and **David** speak to Victoria today, and the parents' language with each other. | **Answered by operator 2026-10-25:** "i tried to speak to Victoria in vietnames, Jeanette tried korean to victoria, we speak english to each other between David and Jeanette." Dad = David (Vietnamese, "tried"). Mom = Jeanette (Korean, "tried"). Parent-to-parent language = English. | Use as current-state input. Treat "tried" as **not yet consistent** — ask how often, not assume. English at home (parent-to-parent) is extra English exposure beyond daycare. Phase 1 must assess what this means for heritage-language routines (plan: "strengthen an existing language or establish a new daily routine"). |
| 8 | Overseas grandparents → live video calls, with Victoria interacting, not just watching. | "Grandparents should not be required to use complex technology." | Low-tech path for calls and contributions. |
| 9 | Regional Vietnamese family terms: use what relatives say. | Dialect settings "when appropriate". | Dialect/term choice per family member. |
| 10 | Some starter KO forms are invitations (먹자, 자자, 가자) and 다 했어 means "finished doing". | Concept-to-word mapping across languages. | Flag where the concept ≠ the word form (e.g. "all done" after eating: 다 먹었어). Operator or Mom confirms. |

Do not produce a PRD, architecture, database schema, development plan, tasks, code, or deployment instructions (§10).

## Required coverage (put each item under heading A–I as it fits; cite the brief § it answers)
1. **Vision challenge (§1).** Restate the goals. Call out tensions, for example "track progress" vs "no pressure", and "app" vs "less screen time".
2. **Plan ↔ app conflicts (§2).** List each conflict between the 12-month plan and the app mechanics. Give the options and one recommendation for each.
3. **French (§2, §4).** Compare an optional 4th-language module, a secondary exposure-only track, and deferral. Give a recommendation. Never assign French to a caregiver unless the operator decides it.
4. **12-month curriculum (§3).** For each month: goal, vocabulary/phrases, comprehension activities, picture/audio interactions, parent activities, grandparent activities, French (if included), how to adapt, and non-pronunciation evidence of progress. Show the shift away from naming flashcards. Progression follows readiness, not age.
5. **Starter concept set (§4).** Is 30 concepts the right number? Draft the list across EN/KO/VI/FR. Flag where a translation is not natural. Show how the library grows into phrases, actions, feelings, and conversations.
6. **Voice and audio (§4).** Family recording flows (Dad VI, Mom KO, grandparents), TTS fallback, preference for trusted family voices, re-record/replace, dialect settings, and how to keep Vietnamese tones and Korean pronunciation faithful.
7. **Speech assessment verdict (§1A, §4, §5).** Give an evidence-based answer: can ASR or pronunciation scoring reliably judge speech from a child under 3, in each of the 4 languages? Expected direction: no automatic correct/incorrect. Use caregiver-confirmed observations and receptive tasks instead. Cite current sources.
8. **Interaction patterns by stage (§4).** Map each listed pattern (tap→hear, hear→choose, familiar voice, voluntary imitation, find/point, follow an action, choose between 2, 2-word phrase, real conversation) to the stages where it fits.
9. **Adaptive daily lesson (§5).** Challenge the 11-minute screen block and propose short split sessions plus off-screen parts. Define a "miss" taxonomy: no verbal response, wrong pick, unclear pronunciation, lack of comprehension, caregiver-observed difficulty, insufficient evidence. Keep these as separate states. Separate observation, reliable evidence, and uncertainty. No-response, fatigue, shyness, and language mixing are never a failure. Give a recommended new-concept cap policy (global vs per-language) and justify it. Give a worked example: fictional log → tomorrow's plan, including 4 dinner items.
10. **Parent dashboard and reminders (§6 A–G).** Today view, reminders tied to real triggers, shared calendar and reassigning duties, low-tech grandparent paths (for example a voice message or a printed card), dinner guide fields, observation log schema (concepts only), monthly review, and how milestone sources stay apart from the family tracker. No diagnosis.
11. **AI assistant (§7).** Responsibilities, explainability, parents keep final control, no quotas, no clinical claims.
12. **Safety and privacy (§8, full).** Screen-time guidance from current sources. Consent, retention, and deletion/export of child voice data. Data minimization, auth, family access control, false negatives, and appropriate use of speech synthesis, and Canadian privacy law (see Jurisdiction). Name the capabilities that are not suitable or not practical for the first product (§8).
13. **PWA feasibility (§4).** Microphone access, autoplay limits, Web Push on iOS/Android/desktop, recording permissions, kiosk/guided-access needs for toddlers. Give the differences per platform. Do not assume they are equal.
14. **Open questions for the operator.** One batch, decisions only.

## Planner starting positions (Phase 1 must confirm or reject each one, with reasons)
- No automatic correct/incorrect speech judgment for the child. Progress comes from caregiver confirmation and receptive picks.
- The child never sees a "miss" state.
- The daily routine is mostly off-screen. Screen sessions are a few minutes each.
- French defaults to optional exposure-only until the operator decides.

## Acceptance
- [ ] Headings A–I from §10 are all present, in order.
- [ ] Every brief section §1–§9 maps to a heading in the document, and all 15 §9 questions have an answer.
- [ ] Claims about development, screen time, or ASR accuracy cite a current primary source (AAP/WHO/CDC, peer-reviewed papers, vendor docs).
- [ ] The document contains no implementation code and no architecture decision, only feasibility notes.
- [ ] An operator approval line (date + quote) is added here before the Phase 2 bean may start.

## Progress
- 2026-10-25: Draft written in-session (operator chose option A: the fleet cannot target this repo yet). File: `docs/discovery/phase-1-discovery.md`, branch `phase-1-discovery`. Fleet reviewer/verifier pass NOT run; the operator is the reviewer.
- Approved 2026-10-25: "Phase 1 approved" (operator). Same message: Dad = "bố"; 30+ minutes a day is for each parent. Phase 2 (polyglot-8kty) is unblocked.

## evidence
PR `evidence:` line: the path of `docs/discovery/phase-1-discovery.md`; a coverage table (brief § → document heading, with no gaps); the source count with links; `npx markdownlint-cli2 docs/discovery/phase-1-discovery.md` exit 0 (or "not run" stated). No typecheck or test gates apply, because the repo has no code. Merge waits for the operator approval line.

## pstack pass
- [ ] /pstack:tdd
- [ ] implement
- [ ] /pstack:no-comments + /pstack:unslop + /pstack:correct
- [ ] /pstack:show-me-your-work evidence
- [ ] fleet-done DONE

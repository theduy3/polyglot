# ADR-0010: Content management

- Status: Proposed
- Date: 2026-10-25
- PRD: FR-049–FR-058, FR-031, NFR-014, NFR-016

## Context

About 300 concepts across 12 themes, each with KO and Northern VI phrases, cards, and grandparent prompts. Only phrases approved by Jeanette (KO) or David (VI) may reach any output. The family can override words. Base content must be reviewable and versioned.

## Options

| Option | Pros | Cons |
|---|---|---|
| **A. Base content in versioned YAML files in the repo, seeded into the database as drafts; approval and overrides in the app** | Reviewable in pull requests; history; works offline; no CMS to run | Editing base content needs a pull request |
| B. A headless CMS | Friendly editor | Another service or vendor; overkill for one family |
| C. Database only, edited in the app | One place | No review history for base content; hard to prepare months ahead |

## Decision

**Option A.** Seeding is idempotent and never overwrites a family approval or override; a changed base phrase arrives as a new draft beside the approved one. The "Talk with your doctor" page is static content in the repo with a "last checked" date (FR-031).

## Consequences

- Content beans in Phase 4 deliver one quarter of themes ahead of time.
- The app's Concept library is the approval surface; a phrase never shows in outputs until approved (NFR-016).

# ADR-0012: Interface languages

- Status: Proposed
- Date: 2026-10-25
- PRD: FR-100, NFR-020, FR-058

## Context

Each adult chooses English, Korean, or Vietnamese for the dashboard so grandparents can use it. Korean and Vietnamese interface text must be approved by Jeanette and David before release. Learning content (phrases for Victoria) does not change with the interface language.

## Options

| Option | Pros | Cons |
|---|---|---|
| **A. String catalogues (EN, KO, VI) in the repo; KO and VI changes need sign-off by Jeanette or David in the pull request; a test fails on any missing key** | Simple; reviewed; versioned with the code | Changes need a release |
| B. In-app translation editor | Edit without a release | More code; approval workflow in the app |
| C. Machine translation at run time | No catalogue work | Unapproved text reaches users; breaks the approval rule |

## Decision

**Option A.** Draft KO and VI strings can be prepared with AI help, but they ship only after the matching parent approves them. Phrase meanings shown to adults are stored per interface language in the content (ADR-0010).

## Consequences

- A CI check fails if any key is missing in any language.
- Reminders, ICS events, print cards, and exports use the adult's interface language.

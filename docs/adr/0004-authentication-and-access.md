# ADR-0004: Authentication and access

- Status: Proposed
- Date: 2026-10-25
- PRD: NFR-004, FR-043–FR-048, FR-001, FR-047, FR-101, FR-103

## Context

Adults: two parents (full rights) and up to four grandparents (optional, limited rights), some in Vietnam. The main device is a shared, always-on tablet in the family home. Sign-in must be phishing-resistant or use a second factor. The voice book must not reach any other data.

## Options

| Option | Pros | Cons |
|---|---|---|
| **A. Passkeys for each adult; the tablet enrolled once as a family device; a per-parent PIN on that device for sensitive actions; a scoped child-mode token** | Phishing-resistant; no passwords; works for grandparents on their phones; the shared tablet does not need anyone's passkey each time | Passkey recovery must be planned |
| B. Email magic links + a one-time code | Familiar | Email on a shared tablet is awkward; weaker against phishing |
| C. Password + authenticator app | Widely known | Passwords to manage; too complex for grandparents |

## Decision

**Option A.**

- Invitation links expire after 7 days (FR-044). The adult creates a passkey; parents also get 10 recovery codes.
- Tablet enrolment: a parent signs in with a passkey (on the tablet or by cross-device QR) and enrols the tablet; each parent then sets a 6-digit PIN that works only on that enrolled device. Wrong PINs are rate-limited.
- Role checks happen on the server for every request. The grandparent role is an allow-list (FR-101).
- The voice book uses a short-lived token that can read only the approved page list and audio (FR-047).
- Sessions end after 30 days idle and are revocable from Settings (NFR-004).

## Consequences

- Two factors on the tablet: the enrolled device + the PIN.
- If a tablet is lost, a parent revokes it from any browser.
- Grandparents need a phone or computer that supports passkeys; the share and print paths (FR-046) remain for those who do not.

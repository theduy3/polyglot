# ADR-0007: Text-to-speech

- Status: Proposed
- Date: 2026-10-25
- PRD: FR-076–FR-079, FR-081, NFR-002, NFR-006, NFR-010, NFR-017; validation V-1

## Context

TTS is only a fallback when no family recording exists, and it is off until a parent approves a voice for each language. Vietnamese must be Northern (Hanoi). Content volume is small (hundreds of phrases).

## Options

| Option | Pros | Cons |
|---|---|---|
| **A. Azure Speech neural TTS, Canada Central region; generate once, level, encrypt, cache** | Canadian region (NFR-002); KO and VI neural voices (`vi-VN-HoaiMyNeural`, `vi-VN-NamMinhNeural`); free tier of 0.5 million characters a month covers our use | Vendor account needed; Northern accent must be checked (V-1) |
| B. Google Cloud TTS | Good KO and VI voices; free tier | Global endpoint rather than a Canadian region |
| C. Self-hosted open TTS models on the VPS | No vendor | Uneven KO/VI quality; CPU load on a shared VPS; some model licences are non-commercial |

## Decision

**Option A**, chosen after V-1 confirms at least one acceptable Northern Vietnamese voice and one Korean voice. If V-1 fails for Vietnamese, try Option B; if both fail, Vietnamese TTS stays off and family recordings are the only Vietnamese audio (allowed by FR-077).

## Consequences

- Only phrase text is sent; no family data.
- Clips are generated when a phrase is approved and a voice is approved; playback never calls Azure.
- Changing the approved voice regenerates clips for that language.

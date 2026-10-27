# ADR-0008: Speech-to-text and AI

- Status: Proposed
- Date: 2026-10-25
- PRD: FR-082–FR-091, FR-095; validations V-2, V-3

## Context

R2 adds a parent voice note that becomes a suggested log entry. AI phrase drafts and monthly summaries are Later and off by default. Every AI output is a draft; strict data minimisation and output filters apply. Victoria's voice is never sent anywhere.

## Options

| Option | Pros | Cons |
|---|---|---|
| **A. Azure Speech STT (Canada Central) with language identification (ko-KR, vi-VN, en-US) + one LLM behind an adapter** | Canadian region for audio; free tier of 5 audio hours a month; the adapter can switch LLM providers | Two vendors |
| B. One hosted model API for both speech and text | One vendor; strong multilingual models | Usually US-only processing; audio leaves Canada |
| C. Self-hosted speech and language models on the VPS | No vendor | Weak Korean and Vietnamese quality at sizes that fit; heavy CPU and memory |

## Decision

**Option A.** The LLM provider is chosen in R2 after V-3 (phrase and extraction quality in KO and VI rated by Jeanette and David), preferring a Canadian region and no-retention terms. The adapter enforces: field allow-list, name redaction, blocked-terms output filter in EN/KO/VI, the "based on" line, and 30-day retention of AI request logs.

## Consequences

- AI can be removed or swapped without touching other code.
- If V-2 fails (poor KO/VI transcription), the voice note stays a recording the parent plays back and logs by hand.

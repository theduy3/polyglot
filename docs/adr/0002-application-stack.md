# ADR-0002: Application shape and stack

- Status: Proposed
- Date: 2026-10-25
- PRD: NFR-005, NFR-007, NFR-008, NFR-013, NFR-017, NFR-018, NFR-019, FR-059–FR-072, FR-100, FR-103

## Context

The product has three surfaces (family display, dashboard, voice book) that all run in the tablet's WebView, plus a server for data, content, planning, audio, and exports. It runs on a shared VPS with limited memory. The planner must be deterministic and testable on its own. The operator's existing agent fleet works in TypeScript and React.

## Options

| Option | Pros | Cons |
|---|---|---|
| **A. One TypeScript service (Node + Hono) serving the API and a React + Vite PWA; the planner as a pure package** | One language; the planner runs unchanged in tests and server; small memory; familiar to the fleet | We assemble auth, jobs, and storage ourselves |
| B. A full-stack framework with server rendering (Next.js or SvelteKit) | Routing and rendering built in | Heavier runtime (Next.js) or a framework new to the fleet (SvelteKit); offline-first PWA is not their main path |
| C. An all-in-one backend binary with built-in auth and storage (for example PocketBase) + a React app | Very small; auth and files built in | Planner logic in its hook system or a second language; less control over encryption and tests |

## Decision

**Option A.** A monorepo with packages:

- `core` — pure planner and domain rules, no I/O, no clock (date passed in).
- `server` — Hono HTTP API, auth, jobs, adapters (TTS, STT, LLM), ffmpeg calls, serves the web build.
- `web` — React + Vite PWA with three route groups (`/display`, `/app`, `/book`); the voice book is a separate bundle.
- `content` — YAML base content and a seeding script.
- `android` — Kotlin launcher (ADR-0005).

## Consequences

- The golden fixture and property tests run against `core` directly (FR-072, NFR-013).
- One container image keeps memory low (target under 300 MB).
- We must write a small amount of infrastructure (sessions, job runner) ourselves; it stays small because there is one family.

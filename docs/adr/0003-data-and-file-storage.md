# ADR-0003: Data and file storage

- Status: Proposed
- Date: 2026-10-25
- PRD: NFR-003, NFR-012, NFR-014, FR-045, FR-075, FR-092–FR-095, §14

## Context

One family produces a few hundred writes a day and about 1,000 short audio clips a year. All data must be encrypted at rest (NFR-003). Full export and reliable backups are required. The VPS is shared.

## Options

| Option | Pros | Cons |
|---|---|---|
| **A. SQLite (WAL) encrypted with SQLCipher + audio files on a Docker volume, each file encrypted (AES-256-GCM)** | No database server; one file to back up and export; low memory; encryption under our control | One writer at a time (fine at this scale); need an SQLCipher-capable driver |
| B. PostgreSQL container + files on disk | Rich features; many writers | More memory and operations; encryption at rest depends on the disk |
| C. An S3-compatible object store for audio | Scales; separate from the VPS disk | New vendor and cost; data leaves the VPS; not needed at this size |

## Decision

**Option A.** The database file key and a master key for audio files come from server secrets, never from the repo or the image. Each audio file has its own data key, wrapped by the master key. Migrations are versioned and run after an automatic backup.

## Consequences

- Export (FR-092) = a decrypted, documented JSON dump of all tables + the audio files in a ZIP.
- Backups are simple file copies taken through SQLite's backup API, then encrypted again for off-site storage (ADR-0011).
- Losing the keys means losing the data; keys are stored in the operator's password manager as well as on the VPS.
- Adding French is data, not schema (NFR-014): languages are rows, not columns.

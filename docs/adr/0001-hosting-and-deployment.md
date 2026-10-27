# ADR-0001: Hosting and deployment

- Status: Proposed (Phase 3, awaiting operator approval)
- Date: 2026-10-25
- PRD: NFR-002, NFR-003, NFR-012, NFR-017, FR-096; operator answers U-1, U-8

## Context

The operator already pays for a Hostinger VPS and asked to run the product there as another Docker container (U-1). Hostinger VPS regions are the USA, Europe, Asia, and Brazil; there is no Canadian region. The operator accepted a US region (U-8). The product serves one family, so traffic is tiny, but the data is sensitive (a child's learning log and family voices).

## Options

| Option | Pros | Cons |
|---|---|---|
| **A. Docker Compose on the existing Hostinger VPS** | No new hosting cost; operator's stated choice; full control; data encrypted with our own keys | Single server (single point of failure); shares the VPS with other projects; we run updates ourselves |
| B. Managed backend-as-a-service with a Canadian region (for example a hosted Postgres + auth + storage service in ca-central-1) | Data in Canada (better fit for NFR-002); managed backups | New vendor and account; free tiers can pause or change; goes against the operator's hosting choice |
| C. A container platform with a Canadian region | Managed restarts; Canada possible | New monthly cost; another vendor |

## Decision

**Option A.** One Compose project on the existing VPS: an `app` container (Node service, built web app, ffmpeg) and a `backup` job container. Use the VPS's existing reverse proxy if there is one; otherwise add a small Caddy container for automatic TLS. Deploy from GitHub Actions: build → push image to GHCR → SSH `docker compose pull && up -d` → health check. Migrations run at start after an automatic backup.

## Consequences

- No new hosting cost (NFR-017).
- The data store is in the USA. Encryption at rest with keys held only by the app (ADR-0003) and the service register (FR-096) record and reduce this risk.
- The VPS is a single point of failure; the tablet's offline cache (NFR-007) and nightly off-site backups (ADR-0011) limit the impact.
- Phase 4 bean P4-02 must first inspect the VPS: OS, Docker version, existing proxy, free memory and disk, and the domain to use.
- Option B stays a documented fallback if the operator later wants data in Canada.

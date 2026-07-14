# Progress: Architecture

**Type:** Phase

**Parent:** [Flash Progress](../../PROGRESS.md)

**Owner:** John Hightshue

**Total Complete:** 100%

**Current Focus:** Approved; hand off to Planning & Decomposition.

**Last Updated:** 2026-07-14

**Artifact Completeness:** 100%

**Gate Status:** Approved

**Phase Complete:** 100%

## Navigation

- **Parent:** [Root progress](../../PROGRESS.md)
- **Related phase doc:** [Architecture artifact](README.md)
- **Input:** [Approved Requirements](../02-requirements/README.md)

## Phase Completion

| Phase | Complete | Weight | Evidence / Source | Notes |
|-------|----------|--------|-------------------|-------|
| Architecture | 100% | 1 | [Architecture artifact](README.md) | Owner approved the completed architecture on 2026-07-14. |
| **Phase Total** | **100%** | | | Phase gate closed. |

## Next Score-Changing Actions

| Action | Expected Score Impact | Owner |
|--------|-----------------------|-------|
| Begin Planning & Decomposition from the approved architecture. | Starts Phase 4. | John / Codex |

## Decisions and Adjustments

| Date | Change | Reason | Owner |
|------|--------|--------|-------|
| 2026-07-13 | Started Architecture from approved Requirements. | Requirements gate is closed and the project is ready for implementation design. | Codex |
| 2026-07-13 | Drafted a managed modular-monolith architecture using Next.js, Supabase, and Google Maps. | This is the smallest stack that meets editable artist data, real map behavior, auth, persistence, and future-client boundaries. | Codex / Proposed |
| 2026-07-13 | Adopted product fit first and career gaps as a tie-breaker for viable stack choices. | Flash is a fun project, so portfolio value should improve sound choices rather than force unrelated technology. | John |
| 2026-07-13 | Added PostGIS, strict typed validation, blocking CI, explicit tests, a Docker artifact, and operational documentation to the proposal. | These choices fit Flash naturally while strengthening TypeScript, geospatial, authorization, CI, and deployment-readiness evidence. | Codex / Proposed |
| 2026-07-13 | Chose invite-only real artist beta accounts, protected test-admin provisioning, real authenticated uploads, and consent-based visibility to allowlisted seeker testers. | The owner wants real artist beta testers and the ability to create test accounts at will without opening public signup. | John |
| 2026-07-13 | Chose TypeScript, Next.js with an explicit framework-isolation rule, Google Maps, PostGIS, Tailwind, and Vercel only while eligible for its free Hobby terms. | These choices fit Flash; isolation keeps business logic out of server actions and conditional hosting prevents an assumed free tier from becoming a hidden constraint. | John |
| 2026-07-13 | Chose Supabase PostgreSQL/PostGIS while keeping auth and image storage open; required a standard Node/Docker exit path from Vercel. | Supabase fits the database need, while independent service ports and a verified container prevent web-host economics from controlling the architecture. | John |
| 2026-07-13 | Chose Cloudflare R2 for canonical images and Cloudflare Images for initial on-demand renditions, while retaining Bunny as the preferred alternative. | This keeps beta storage inexpensive, avoids persisting variants initially, and preserves a provider switch through media ports if economics or convenience change. | John |
| 2026-07-13 | Chose Supabase Auth on the Free plan for invitations and magic-link identity; kept authorization in Flash tables and RLS. | It meets beta needs at $0 initially, while an auth port and application-owned permissions limit provider coupling. No Supabase Pro commitment was made. | John |
| 2026-07-14 | Approved automated quality checks with staged adoption: type, lint, unit, and build checks first; database-policy and browser-journey tests when those surfaces exist. | This catches important defects and authorization regressions without requiring the entire test suite before there is behavior to test. | John |
| 2026-07-14 | Required a production Docker image and automated container verification so Flash can leave Vercel when needed. | Hosting portability protects the project from future plan, pricing, or platform constraints without adding a second host to v1. | John |
| 2026-07-14 | Approved safe server logs and health/readiness checks using free platform capabilities initially. | The beta needs enough visibility to diagnose failures without paying for a monitoring platform before usage warrants one. | John |
| 2026-07-14 | Deferred automated off-provider backups and tested restores. | Prototype data is largely replaceable; recovery must be revisited before Flash becomes the sole home of irreplaceable artist data. | John |
| 2026-07-14 | Required provider restrictions, usage alerts, upload/request limits, and explicit approval before paid plans or overages. | Flash should begin at $0 and resist accidental spend from leaked keys, abuse, or configuration changes. | John |
| 2026-07-14 | Accepted Supabase Free pausing during development, with a reliability check before real artist invitations and no automatic paid upgrade. | The $0 starting cost matters; spending is justified only if observed beta reliability or capacity requires it. | John |
| 2026-07-14 | Chose Resend Free through Supabase custom SMTP for external invitation and magic-link delivery. | Its free allowance is sufficient for the beta; configuration can wait until a sending domain and external invitations are needed. | John |
| 2026-07-14 | Set per-artist beta upload limits: one 5 MB avatar, 50 flash and 50 portfolio images at 15 MB each, limited to JPEG/PNG/WebP, with admin override. | These limits are generous for testing while bounding mistakes, abuse, processing, and storage usage. | John |
| 2026-07-14 | Required a marker for every artist: exact confirmed public shop location or an approximate point snapped to a stable neighborhood/city centroid. | The map remains complete and useful while approximate placement avoids exposing or implying a precise private address. | John |
| 2026-07-14 | Defined account removal as immediate hiding and session revocation, 30-day reversible retention by default, and explicit permanent deletion with R2 cleanup. | Artists can leave promptly while accidental administrative removal remains recoverable for a short period. | John |
| 2026-07-14 | Chose a Drizzle/Supabase hybrid: Drizzle schemas and generated migrations, custom PostGIS/RLS SQL, and Supabase client runtime repositories carrying user identity. | This adds genuine Drizzle and PostgreSQL experience without sacrificing RLS enforcement or leaking database tools into application logic. Drizzle fo shizzle. | John |
| 2026-07-14 | Chose shared Zod validation at browser/server and external-data boundaries. | Runtime input remains untrusted even in TypeScript; shared schemas reject malformed prices, URLs, IDs, enums, and form data before use cases run. | John |
| 2026-07-14 | Chose shadcn/ui with Radix primitives for standard controls, while keeping artwork, map, and discovery components custom. | This preserves Tailwind and a distinct art-product identity while gaining accessible behavior, polished defaults, local code ownership, and recognizable Radix experience. | John |
| 2026-07-14 | Required useful degraded states for map, media, database, auth-email, and upload failures. | A single provider problem should produce a clear retry or fallback experience rather than a blank page, lost form, or repeated costly request. | John |
| 2026-07-14 | Chose TanStack Query for interactive map/filter data while retaining Next.js server fetching for initial pages. | It handles caching, duplicate/stale requests, errors, retries, and refresh after edits without making all application data client-side. | John |
| 2026-07-14 | Declined a global frontend state library by default; assigned shareable state to URLs, transient state to React, remote state to TanStack Query, and favorites to their repository. | The current state categories have clear owners, so Redux or Zustand would add indirection without solving a demonstrated problem. | John |
| 2026-07-14 | Chose React Hook Form plus Zod for multi-field artist/admin forms, retaining ordinary forms for trivial actions. | This preserves input and presents validation cleanly without forcing every small action through a form abstraction. | John |
| 2026-07-14 | Approved the real-artist beta readiness threshold and completed the architecture risk/control review. | External artists should be invited only after identity, privacy, media, cost, portability, and support safeguards are demonstrated. | John / Codex |
| 2026-07-14 | Approved the Architecture phase gate. | The stack, boundaries, risks, controls, deferrals, and beta readiness requirements are sufficient to begin planning. | John |

## Blockers and Questions

| Item | Impact | Owner | Next Step |
|------|--------|-------|-----------|
| None. | Phase gate is closed. | John | Begin Phase 4. |

## Gate Status

| Agent Recommendation | Owner Decision | Decision Date | Remaining Concerns |
|----------------------|----------------|---------------|--------------------|
| Ready | Approved | 2026-07-14 | None blocking Phase 4; backups remain a documented later trigger. |

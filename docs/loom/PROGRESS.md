# Flash Progress Ledger

Project-specific completion ledger for Flash. This root file is the project cockpit: snapshot, phase rollups, next score-changing actions, decisions, and open questions. Detailed evidence lives in phase ledgers beneath it.

## Project Snapshot

**Project:** flash

**Date:** 2026-07-14

**Owner:** John Hightshue

**Current Focus:** Phase 4 - Planning & Decomposition

**Total Complete:** 43%

**Calculation Basis:** Equal phase weights; Discovery, Requirements, and Architecture approved at 100%, all later phases at 0%. Rounded from 300 / 700.

**Artifact Completeness:** Discovery, Requirements, and Architecture complete

**Gate Status:** Architecture approved; Planning & Decomposition not started

**Phase Complete:** Discovery 100%; Requirements 100%; Architecture 100%

## Top-Level Phase Completion

| Phase | Complete | Weight | Evidence / Source | Notes |
|-------|----------|--------|-------------------|-------|
| Discovery | 100% | 1 | [Discovery Progress](phases/01-discovery/PROGRESS.md) | Owner approved Discovery on 2026-07-06. |
| Requirements | 100% | 1 | [Requirements Progress](phases/02-requirements/PROGRESS.md) | Owner approved Requirements on 2026-07-07. |
| Architecture | 100% | 1 | [Architecture Progress](phases/03-architecture/PROGRESS.md) | Owner approved Architecture on 2026-07-14. |
| Planning & Decomposition | 0% | 1 | [Planning Progress](phases/04-planning/PROGRESS.md) | Not started. |
| Contracts & Tests | 0% | 1 | [Contracts & Tests Progress](phases/05-contracts-tests/PROGRESS.md) | Not started. |
| Implementation | 0% | 1 | [Implementation Progress](phases/06-implementation/PROGRESS.md) | Not started. |
| Review & Retrospective | 0% | 1 | [Review Progress](phases/07-review/PROGRESS.md) | Not started. |
| **Phase Total** | **43%** | | | Rounded from 300 / 700. |

## Scope Inventory

| Scope | Type | Parent | Source Evidence | Progress Doc | Intended Source Path | Intended Test Path | Inclusion Decision |
|-------|------|--------|-----------------|--------------|----------------------|--------------------|--------------------|
| Discovery | Phase | Project | [Discovery artifact](phases/01-discovery/README.md) | `phases/01-discovery/PROGRESS.md` | N/A | N/A | Included |
| Requirements | Phase | Project | [Requirements artifact](phases/02-requirements/README.md) | `phases/02-requirements/PROGRESS.md` | N/A | N/A | Included |
| Architecture | Phase | Project | [Architecture artifact](phases/03-architecture/README.md) | `phases/03-architecture/PROGRESS.md` | N/A | N/A | Included |
| Planning & Decomposition | Phase | Project | TBD | `phases/04-planning/PROGRESS.md` | N/A | N/A | Included |
| Contracts & Tests | Phase | Project | TBD | `phases/05-contracts-tests/PROGRESS.md` | N/A | N/A | Included |
| Implementation | Phase | Project | TBD | `phases/06-implementation/PROGRESS.md` | TBD | TBD | Included |
| Review & Retrospective | Phase | Project | TBD | `phases/07-review/PROGRESS.md` | N/A | N/A | Included |

## Progress Tree Index

| Scope | Type | Parent | Total | Current Focus | Progress Doc | Notes |
|-------|------|--------|-------|---------------|--------------|-------|
| Discovery | Phase | Project | 100% | Approved. | [Progress](phases/01-discovery/PROGRESS.md) | Complete |
| Requirements | Phase | Project | 100% | Approved. | [Progress](phases/02-requirements/PROGRESS.md) | Complete |
| Architecture | Phase | Project | 100% | Approved. | [Progress](phases/03-architecture/PROGRESS.md) | Complete |
| Planning & Decomposition | Phase | Project | 0% | Start from approved Architecture. | [Progress](phases/04-planning/PROGRESS.md) | Next |
| Contracts & Tests | Phase | Project | 0% | Await Planning. | [Progress](phases/05-contracts-tests/PROGRESS.md) | Pending |
| Implementation | Phase | Project | 0% | Await Contracts & Tests. | [Progress](phases/06-implementation/PROGRESS.md) | Pending |
| Review & Retrospective | Phase | Project | 0% | Await Implementation. | [Progress](phases/07-review/PROGRESS.md) | Pending |

## Next Score-Changing Actions

| Action | Phase / Area | Expected Score Impact | Owner |
|--------|--------------|-----------------------|-------|
| Start Planning & Decomposition from the approved architecture. | Planning | Produces an ordered implementation plan and work breakdown. | John / Codex |

## Decisions and Adjustments

| Date | Scope | Change | Reason | Owner |
|------|-------|--------|--------|-------|
| 2026-07-06 | Project | Adopted Loom workflow for Flash. | User requested using Loom to start Phase 1. | John |
| 2026-07-06 | Discovery | Created Discovery artifact and progress ledger. | Establish a project-specific Phase 1 workspace. | Codex |
| 2026-07-06 | Discovery | Captured tattoo flash discovery problem and two-sided user model. | User brain dump clarified the project direction. | John |
| 2026-07-06 | Discovery | Shifted v1 away from aggregation and toward dummy artist/listing validation. | User clarified artists likely need to use Flash directly as a showcase resource. | John |
| 2026-07-06 | Discovery | Limited v1 listing inventory to explicitly labeled flash. | User clarified broader portfolio links should live on artist profiles, not in flash listings. | John |
| 2026-07-06 | Discovery | Required seeded/test artists and art to be clearly fake. | User clarified prototype data should not imply real artists or real art. | John |
| 2026-07-06 | Discovery | Defined v1 flash listing fields. | User separated flash-piece fields from artist profile details. | John |
| 2026-07-06 | Discovery | Clarified artist profile is source of truth for artist details shown on listings. | User corrected that listings can show artist details if populated from the profile. | John |
| 2026-07-06 | Discovery | Added tattoo artist friend as post-prototype feedback path. | User has a friend who can provide artist-side feedback after a prototype exists. | John |
| 2026-07-06 | Discovery | Defined v1 artist profile fields. | User accepted the proposed profile field set. | John |
| 2026-07-06 | Discovery | Chose bare-bones mobile-first prototype as first useful version. | User wants a mobile app as well and expects a lean prototype can be built quickly. | John |
| 2026-07-06 | Discovery | Required seeker and artist interfaces in v1 prototype. | User clarified both tattoo seekers and artists need product surfaces. | John |
| 2026-07-06 | Discovery | Clarified prototype seed data versus real supply model. | User clarified we seed fake prototype profiles/listings, while real artists will create real profiles/listings. | John |
| 2026-07-06 | Discovery | Added portfolio browsing and artist account management to scope. | User clarified portfolio browsing and artist-owned account management should be included. | John |
| 2026-07-06 | Discovery | Added mobile-first, broad location model, and seeker saves/favorites as product direction. | User clarified mobile-first is important, location should handle multiple modes, and saves/favorites are appealing. | John |
| 2026-07-06 | Discovery | Moved artist-incentive questions into post-prototype validation. | User agreed these questions should be asked after a prototype exists. | John |
| 2026-07-06 | Discovery | Approved Discovery phase gate. | User said the phase is good and will open a new session for Requirements. | John |
| 2026-07-07 | Requirements | Started Requirements phase and drafted initial v1 scope. | User requested starting Loom Phase 2 for Flash. | Codex |
| 2026-07-07 | Requirements | Chose real continental US map behavior with fake seeded artists, listings, and art. | User clarified map functionality should be real while data remains clearly fake. | John |
| 2026-07-07 | Requirements | Chose mobile-first responsive web as v1 technical path. | User confirmed native mobile can later sit on top of the same backend/data model. | John |
| 2026-07-07 | Requirements | Chose local-only seeker saves for v1 with a clear backend migration path. | User accepted local-only v1 saves as long as future optional backend seeker saves remain possible. | John |
| 2026-07-07 | Requirements | Chose editable lightweight artist management for v1. | User selected editable prototype for fake artist profile, portfolio, and listing management. | John |
| 2026-07-07 | Requirements | Chose medium scalable seed dataset for v1. | User accepted 12 fake artists, 48 fake flash listings, and 36 fake portfolio items, with ability to scale later. | John |
| 2026-07-07 | Requirements | Chose provider-backed real map, with Google Maps preferred. | User said they like provider-backed maps and probably Google Maps. | John |
| 2026-07-07 | Requirements | Approved Requirements phase gate. | User said Requirements is in a good place and asked to wrap it up. | John |
| 2026-07-13 | Architecture | Started Architecture and drafted the initial implementation design. | Requirements is approved; owner asked to begin Phase 3. | Codex |
| 2026-07-13 | Architecture | Adopted product fit first and career gaps as a stack tie-breaker; revised the proposal with PostGIS, CI, testing, Docker, and operational evidence. | These additions fit Flash naturally and build credible skill-gap evidence without forcing unrelated technology. | John / Codex |
| 2026-07-13 | Requirements / Architecture | Added invite-only real artist beta accounts, protected test-admin provisioning, authenticated uploads, and consent-based visibility to allowlisted seeker testers. | Owner wants real artist beta testers and flexible test-account creation without public signup. | John |
| 2026-07-13 | Architecture | Chose TypeScript, Next.js with framework-isolated use cases, Google Maps, PostGIS, Tailwind, and Vercel only while its free Hobby terms apply. | These choices fit Flash while preventing framework coupling and hidden hosting-cost assumptions. | John |
| 2026-07-13 | Architecture | Chose Supabase PostgreSQL/PostGIS and required a standard Node/Docker exit path from Vercel; kept auth and image storage independent. | Database fit is settled while service ports and container verification protect hosting portability. | John |
| 2026-07-13 | Architecture | Chose Cloudflare R2 for canonical media with Cloudflare Images on-demand renditions, while preserving Bunny as the preferred alternative behind media ports. | The design minimizes early storage and egress costs without binding domain logic to one storage or transformation provider. | John |
| 2026-07-13 | Architecture | Chose Supabase Auth on Supabase Free for invitations and magic-link identity, with authorization retained in Flash tables and RLS. | The beta can begin at $0 monthly platform cost, and a paid Supabase plan remains a later evidence-based upgrade rather than an assumption. | John |
| 2026-07-14 | Architecture | Approved a staged automated quality pipeline, beginning with type, lint, unit, and build checks and adding policy/browser tests alongside their features. | Automated checks should protect important behavior without front-loading tests for workflows that do not exist yet. | John |
| 2026-07-14 | Architecture | Required a production Docker image and automated container verification as the Vercel exit path. | Flash should be movable to a general container host without rewriting domain/application code or relocating persistent services solely because the web host changes. | John |
| 2026-07-14 | Architecture | Approved basic safe logging and health/readiness checks, relying on free platform logs initially. | This provides practical failure diagnosis without committing to a paid monitoring service before the beta demonstrates a need. | John |
| 2026-07-14 | Architecture | Deferred automated off-provider database backups and tested restores. | Prototype data is largely replaceable; recovery must be revisited before real artist data becomes irreplaceable or operationally important. | John |
| 2026-07-14 | Architecture | Required provider restrictions, usage alerts, upload/request limits, and explicit approval before paid plans or overages. | The initial $0 cost target needs technical and operational protection from accidental usage charges. | John |
| 2026-07-14 | Architecture | Accepted Supabase Free pausing during development and required a reliability check before inviting real artists. | Any paid Supabase upgrade must respond to an observed beta need and receive explicit approval. | John |
| 2026-07-14 | Architecture | Chose Resend Free via Supabase custom SMTP for external invitations and magic-link sign-in. | The beta gains reliable domain-authenticated email without adding an initial monthly charge. | John |
| 2026-07-14 | Architecture | Set explicit beta media limits with a deliberate admin override. | Per-file and per-artist limits bound storage and abuse without preventing exceptional beta testing needs. | John |
| 2026-07-14 | Architecture | Required every artist to have either an exact public-shop marker or an approximate marker snapped to a stable neighborhood/city centroid. | This preserves complete map discovery while giving artists a meaningful precision choice. | John |
| 2026-07-14 | Architecture | Defined reversible artist deactivation and permanent account/media deletion. | Immediate hiding protects the artist, a 30-day window covers mistakes, and explicit deletion avoids indefinite retention. | John |
| 2026-07-14 | Architecture | Chose Drizzle for typed schemas/generated migrations, custom SQL for PostGIS/RLS, and the Supabase client for identity-aware runtime access. | The hybrid builds useful Drizzle/PostgreSQL experience while preserving RLS and keeping infrastructure behind repository adapters. | John |
| 2026-07-14 | Architecture | Chose shared Zod schemas for runtime validation at application boundaries. | TypeScript cannot validate browser or provider input at runtime, so malformed data must be rejected before application use cases execute. | John |
| 2026-07-14 | Architecture | Chose shadcn/ui with Radix primitives for standard UI controls and custom Flash-specific discovery components. | It balances accessible polished controls, Tailwind compatibility, local ownership, and a distinct visual identity. | John |
| 2026-07-14 | Architecture | Required clear degraded behavior and retry paths when maps, media, database, email, or uploads fail. | External-service failures should not create blank screens, destroy form state, or trigger uncontrolled repeated requests. | John |
| 2026-07-14 | Architecture | Chose TanStack Query for interactive viewport/filter data and retained server fetching for initial pages. | The map benefits from managed caching and stale-request behavior without turning the entire application into client-side data fetching. | John |
| 2026-07-14 | Architecture | Chose URL/local React/TanStack Query/repository state boundaries and no global frontend store by default. | Redux or Zustand should be introduced only for a demonstrated cross-feature state problem. | John |
| 2026-07-14 | Architecture | Chose React Hook Form with Zod for multi-field workflows and ordinary forms for trivial actions. | Artist/admin forms need durable field and validation state without applying extra machinery to every small interaction. | John |
| 2026-07-14 | Architecture | Approved the real-artist beta readiness threshold and completed the risk/control and acceptance review. | Phase 3 now defines the minimum identity, privacy, media, cost, portability, and support safeguards required before external artist invitations. | John / Codex |
| 2026-07-14 | Architecture | Approved the Architecture phase gate. | The implementation design is sufficient to begin Planning & Decomposition. | John |

## Gate Authority

Progress scores may reflect artifact completeness, but phase gates close only when the owner explicitly approves them.

| Phase | Agent Recommendation | Owner Decision | Decision Date | Remaining Concerns |
|-------|----------------------|----------------|---------------|--------------------|
| Discovery | Ready | Approved | 2026-07-06 | Requirements should choose test-market behavior and technical path. |
| Requirements | Ready | Approved | 2026-07-07 | Architecture should handle Google Maps/provider setup, auth/persistence, and data modeling details. |
| Architecture | Ready | Approved | 2026-07-14 | Automated off-provider backups are explicitly deferred until real data becomes irreplaceable. |
| Planning & Decomposition | TBD | TBD | TBD | Ready to start from approved Architecture. |
| Contracts & Tests | TBD | TBD | TBD | Await Planning. |
| Implementation | TBD | TBD | TBD | Await Contracts & Tests. |
| Review & Retrospective | TBD | TBD | TBD | Await Implementation. |

## Open Progress Questions

| Scope | Question Summary | Options | Trade-offs | Recommendation | Needed To Score Accurately | Owner |
|-------|------------------|---------|------------|----------------|----------------------------|-------|
| Architecture | Which managed PostgreSQL platform should v1 use? | Supabase / Neon | Both build PostgreSQL/PostGIS evidence; owner selected Supabase while keeping auth and storage independently replaceable. | Decided: Supabase. | Decided. | John |
| Architecture | How should beta artist identity and test provisioning work? | Public signup / invite-only accounts / seed-only | Invite-only accounts support real beta testing while a protected test-admin surface and seed tooling support flexible test creation. | Decided: invite-only beta plus protected test administration. | Decided. | John |
| Architecture | Who can see real beta content? | Public / artist-admin only / allowlisted seeker beta after consent | Consent-controlled allowlisted visibility supports testing without implying a public launch. | Decided: private by default; allowlisted after explicit artist consent. | Decided. | John |

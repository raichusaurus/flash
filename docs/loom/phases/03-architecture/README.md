# Phase 3: Architecture - Flash

**Project Name:** Flash

**Date Started:** 2026-07-13

**Facilitator:** Codex

**Owner:** John Hightshue

Architecture turns the approved v1 requirements into an implementation design. This draft favors a small managed stack that can produce a convincing web prototype quickly without collapsing the boundaries a future native client will need.

## Stack Decision Principle

Product fit, simplicity, and the likelihood of finishing a fun, useful prototype come first. When multiple options are genuinely viable, prefer the option that builds credible evidence against an identified career skill gap. Do not add a technology solely for portfolio coverage when it makes Flash harder to build, operate, or understand.

For v1, this means leaning into TypeScript, React, PostgreSQL/PostGIS, automated testing, CI, authentication/authorization, and deployability. It does not justify adding Go, Kubernetes, an AWS-native topology, MCP, or AI features without a product need.

## Architecture Goals

- Ship a mobile-first responsive web prototype with seeker and artist surfaces.
- Use one durable source of truth for artists, listings, portfolio items, and locations.
- Keep public browsing possible without a seeker account.
- Protect artist mutations behind artist authentication and row-level authorization.
- Keep seeker saves local in v1 behind a replaceable repository boundary.
- Make map behavior real while ensuring seeded content is unmistakably fake and real beta content is consent-controlled.
- Support invite-only artist beta accounts and an allowlisted seeker beta without opening public self-service signup.
- Keep local setup, seeding, testing, and demonstration straightforward.

## Recommended Stack

| Area | Recommendation | Why it fits v1 |
|------|----------------|----------------|
| Web application | Next.js App Router with TypeScript | Supports responsive React UI, server-rendered public pages, client-heavy map interactions, route handlers, and a future web-facing backend-for-frontend in one project. |
| Styling and UI | Tailwind CSS plus local shadcn/ui components using Radix primitives | Provides polished, accessible standard controls with editable local code while leaving artwork, map, and discovery experiences custom to Flash. |
| Backend platform | Supabase Free for managed PostgreSQL/PostGIS and Supabase Auth; storage remains independent | Gives Flash relational/spatial data, identity, and SQL/RLS integration at $0 initially without requiring media to use the same provider. No paid Supabase plan is assumed. |
| Database | Supabase PostgreSQL with PostGIS | Relational constraints fit artists, listings, portfolios, tags, and ownership; PostGIS makes viewport and proximity behavior real, indexed spatial work rather than decorative coordinate filtering. |
| Database tooling | Drizzle schema definitions and generated SQL migrations, custom SQL for PostGIS/RLS, and Supabase client for user-context runtime access | Adds useful typed schema and migration practice while preserving Supabase Auth identity in runtime queries so RLS remains the final authorization boundary. |
| Authentication | Supabase Auth with email invitations and magic-link sign-in | Directly supports trusted-server invitations and integrates identity with PostgreSQL/RLS. Flash owns roles and authorization in application tables rather than editable auth metadata. |
| Auth email delivery | Resend Free through Supabase custom SMTP when external beta invitations begin | Provides domain-authenticated invitation and magic-link delivery within a free allowance that comfortably fits the expected beta. |
| Image storage and delivery | Cloudflare R2 for canonical originals, with Cloudflare Images transformations for v1 delivery | R2 keeps storage and egress economics low. On-demand variants avoid storing every rendition initially, while an application-owned media port preserves a practical move to Bunny Storage/Optimizer or pre-generated R2 variants later. |
| Map | Google Maps JavaScript API through Google's documented React integration (`@vis.gl/react-google-maps`) | Meets the preferred provider requirement while keeping React lifecycle and marker composition manageable. |
| Forms and validation | React Hook Form for multi-field forms plus shared Zod schemas at input boundaries | Preserves field state and errors in artist/admin workflows while keeping runtime validation aligned across browser, transport, and use cases. Trivial actions remain ordinary forms. |
| Interactive data | TanStack Query for client-side map/filter results; Next.js server fetching for initial pages | Provides caching, stale-request handling, retries, and mutation refresh where interaction needs them without moving all data fetching into the browser. |
| Deployment target | Vercel Hobby while Flash remains eligible for non-commercial personal use; otherwise reassess | Lowest-friction Next.js deployment at $0 when eligible. A production Dockerfile preserves alternatives if beta use or plan terms require a paid/commercial host. |
| Testing | Vitest, React Testing Library, Playwright, and database policy tests | Covers domain rules, UI behavior, map/feed coordination, end-to-end journeys, migrations, and authorization boundaries. Detailed contracts belong to Phase 5. |
| Continuous integration | GitHub Actions with blocking lint, type-check, test, build, and migration checks | Makes developer workflow discipline visible and prevents the quality toolchain from remaining an optional local convention. |
| Packaging | Production Dockerfile for the web application | Adds a portable runtime artifact and deployment-readiness proof without requiring Kubernetes for the primary deployment. |
| Observability | Structured server logs, error reporting, and a lightweight health/readiness route | Provides useful prototype diagnostics and an operational handoff surface without installing a full telemetry platform prematurely. |

Versions should be pinned during project initialization rather than embedded in this architecture artifact.

## System Shape

```text
Browser
  |-- public seeker UI
  |     |-- server-rendered initial browse/profile/listing data
  |     |-- client-side map viewport and filters
  |     `-- local favorites repository (localStorage in v1)
  |
  `-- authenticated artist UI
        `-- validated mutations through server-side application actions

Next.js application
  |-- presentation and route composition
  |-- application services / use cases
  |-- repository interfaces and domain types
  |-- database/auth/storage provider adapters
  `-- Google Maps client adapter

Managed services
  |-- PostgreSQL/PostGIS: profiles, listings, portfolio, tags, locations
  |-- Supabase Auth: artist and tester identity
  `-- Cloudflare R2: canonical avatars and artwork
       `-- Cloudflare Images: transformed delivery variants
```

The browser must never receive a database administrative credential, auth-management secret, or storage-management credential. Public reads use narrowly scoped application/data access. Artist writes run in an authenticated server context and remain constrained by application authorization plus database/storage policy where the selected providers support it.

## Application Boundaries

Use one deployable Next.js application for v1, organized by feature rather than as separate frontend and backend repositories. Separate deployables would add coordination cost before the product shape is validated.

The code should still distinguish:

- **Domain types and rules:** entities, availability values, ownership, validation, and public visibility.
- **Application use cases:** browse listings, retrieve profiles, manage artist content, and toggle saves.
- **Ports/interfaces:** listing repository, artist repository, portfolio repository, favorites repository, image storage, and map adapter.
- **Adapters:** PostgreSQL/data-platform access, the selected auth and storage providers, browser local storage, and Google Maps components.
- **Presentation:** route-level server components and focused interactive client components.

Client components should be limited to interaction-heavy areas such as the map, filters, favorites controls, image upload controls, and editable forms. Public detail data should be fetched on the server where practical.

### Frontend State Boundary

- Put shareable browse filters and map state in URL search parameters.
- Keep transient UI state, such as an open dialog or selected tab, in the nearest React component.
- Keep remotely fetched interactive data in TanStack Query and local-only favorites behind `FavoritesRepository`.
- Do not add Redux, Zustand, or another global state library unless implementation reveals state shared across multiple unrelated feature trees that these boundaries cannot handle cleanly.

### Database Tooling Boundary

- Drizzle TypeScript schemas are the code-level source for ordinary tables, columns, relationships, constraints, and indexes; Drizzle generates reviewable SQL migrations.
- Custom migration SQL owns PostGIS extension setup and spatial operations that Drizzle cannot express cleanly, plus RLS policies and database functions.
- Runtime repositories use the Supabase client with the current anonymous or authenticated user context so PostgreSQL receives the identity needed to enforce RLS.
- Complex spatial reads use narrowly scoped PostgreSQL functions called through Supabase RPC.
- Direct privileged database connections are limited to migrations, deterministic seeding, and explicitly administrative operations; ordinary artist mutations must not bypass RLS.
- Domain and application modules import repository ports, never Drizzle or Supabase directly.

### Next.js Isolation Rule

Next.js server actions and route handlers are transport adapters, not the application architecture.

- Server actions may parse framework request/form state, establish the authenticated actor, call one application use case, and translate its result into a redirect, revalidation, or response.
- Server actions must not contain business rules, direct multi-step database orchestration, authorization policy definitions, or provider-specific storage logic.
- Application use cases accept plain TypeScript inputs and explicit actor/context values, then return plain typed results.
- Repository, auth, storage, and map ports must not import from `next/*`.
- Domain and application tests must run without starting Next.js.
- Route handlers expose the same use cases when a future native client or external integration needs an HTTP API.

This keeps the convenience of Next.js without making core behavior dependent on server-action invocation semantics.

## Core Data Model

All primary keys should be UUIDs. Mutable tables should include `created_at` and `updated_at`. Seed rows should include `is_test_data = true`; public prototype UI should also show a persistent global test-data notice so labeling does not depend on each record being rendered correctly.

### `artist_profiles`

- `id` - primary key; also the stable artist identifier.
- `auth_user_id` - nullable unique reference to the authenticated owner. Nullable allows seeded profiles without fake login identities; claimed beta profiles require an owner.
- `slug` - unique public URL identifier.
- `display_name`, `bio`, `shop_name`, `city`, `neighborhood`.
- `location` - PostGIS `geography(Point, 4326)` public discovery marker with a spatial index.
- `location_precision` constrained to `exact_shop` or `approximate_area`.
- Exact shop markers use an artist-confirmed public shop location. Approximate markers snap to a stable neighborhood centroid when available, otherwise a city centroid; do not retain or expose an exact private address merely to create an approximate marker.
- `avatar_path`, `contact_url`, `portfolio_url`, `instagram_url`.
- `account_stage` constrained to `seeded`, `beta`, or a later production value.
- `beta_visibility` constrained to `private` or `allowlisted`; default `private`.
- `visibility_consented_at` - nullable timestamp recording explicit artist consent.
- `is_test_data`, timestamps. Seeded profiles are test data; real beta profiles are not.

The profile is the source of truth for artist context. Listings do not duplicate artist name, shop, contact, or location.

### `artist_invitations`

- `id`, normalized invited `email`, `invited_by`, and optional pre-created `artist_profile_id`.
- Supabase Auth invitation reference plus application invitation status; provider tokens are not stored in plaintext.
- `status` constrained to `pending`, `accepted`, `revoked`, or `expired`.
- `expires_at`, `accepted_at`, timestamps.

Only an authorized admin/tester can create, resend, revoke, or expire invitations. Acceptance links one authenticated user to exactly one artist profile.

### Administrative Roles

- Keep application roles in server-controlled Flash tables, not browser state or user-editable Supabase `user_metadata`.
- V1 needs `artist` and `test_admin` roles.
- A `test_admin` may manage invitations, create additional test artists, reset test data, and manage the seeker-beta allowlist.
- Administrative actions run through server-only application services and produce audit events.
- Provider administration credentials are never exposed to the browser.

### Authentication and Authorization

- Supabase Auth establishes identity and session state; Flash tables, application use cases, and PostgreSQL RLS determine authorization.
- Public signup remains disabled. A trusted server-side admin action calls the Supabase Auth Admin API to invite an artist or create an explicitly marked test account.
- Invited users accept an expiring email link. Subsequent v1 sign-in uses an email magic link; password and social login are deferred.
- Maintain an application user record keyed to the Supabase auth user ID with a controlled role and lifecycle status such as `invited`, `active`, or `suspended`.
- Do not use editable auth metadata for roles, ownership, beta access, or RLS decisions.
- Wrap session lookup, invitation, account creation, and revocation behind an application-owned auth port so provider calls do not leak into domain use cases.
- Start on Supabase Free. Upgrade to a paid plan only when measured database size, activity, reliability, backup, log-retention, or user-volume needs justify it.
- Use Resend Free as Supabase custom SMTP when inviting external beta users. Development may use provider-safe test addresses until a sending domain is configured.

### `flash_listings`

- `id`, `artist_id`, `slug`.
- `title`, `image_path`.
- `price_cents`, `currency` (default `USD`).
- `availability` constrained to `one_of_one`, `limited`, or `always`.
- `is_published`, `is_test_data`, timestamps.

Coordinates are inherited from the artist profile in v1. A later listing-level location can be added if traveling artists or conventions require it.

### `portfolio_items`

- `id`, `artist_id`, optional `title`, `image_path`.
- `sort_order`, `is_published`, `is_test_data`, timestamps.

Portfolio items remain distinct from flash listings; no shared inventory flag or implicit conversion should blur that product boundary.

### Tags

- `style_tags`: `id`, unique normalized `slug`, display `name`.
- `artist_style_tags`: `artist_id`, `tag_id` composite key.
- `listing_style_tags`: `listing_id`, `tag_id` composite key.
- `portfolio_style_tags`: `portfolio_item_id`, `tag_id` composite key; optional in v1 UI.

Normalized tags avoid spelling drift and support filters. The seed script owns the initial controlled vocabulary.

### Future `seeker_saves`

Do not create this table for v1 unless implementation proves it useful. Reserve the model:

- `seeker_user_id`, `listing_id`, `created_at`.
- Composite primary key on `(seeker_user_id, listing_id)`.

The browser-facing favorites contract should use listing IDs, making later synchronization a repository/adaptor change rather than a UI rewrite.

## Read and Write Paths

### Public reads

- Published test profiles, listings, portfolio items, and tags are anonymously readable.
- Initial browse data is fetched server-side.
- Map movement updates a viewport bounding box; an indexed PostGIS query returns artists within that box, then returns their published listings.
- Price, style, and availability filters are applied in the data query, not only hidden in the browser after loading the national dataset.
- Listing responses include the artist context required by cards and markers to avoid per-marker requests.
- Anonymous demo reads include published seeded test records only.
- Real beta records require both explicit artist visibility consent and an authenticated user on the seeker-beta allowlist.

Use PostGIS from the initial migration. Both database candidates support it; it expresses the domain accurately and supports indexed bounding-box queries plus later distance sorting without a schema rewrite. Keep PostGIS SQL behind a typed repository function so provider-specific result shapes do not leak into presentation code.

### Artist writes

- Artist routes require an authenticated session.
- Server-side application actions validate input, confirm ownership, and perform mutations.
- Row-level security is the final authorization boundary: an authenticated user may mutate only rows belonging to the profile linked by `auth_user_id`.
- Invited beta artists own exactly one profile and may manage only that profile, its listings, its portfolio items, and its storage paths.
- Image uploads are enabled for authenticated beta artists and use restricted paths scoped by artist ID, with type, size, and count validation.
- Each artist may upload one avatar up to 5 MB, up to 50 flash-listing images, and up to 50 portfolio images. Artwork uploads are limited to 15 MB each and JPEG, PNG, or WebP.
- A test admin may raise an individual artist's count limit deliberately; artists cannot raise their own limits.
- New beta content remains private until the artist explicitly consents to allowlisted seeker visibility.

### Test-admin provisioning

- Deterministic seed tooling creates the initial fake dataset without requiring fake authentication identities.
- A protected test-admin surface can create additional fake artist accounts/profiles, issue real beta invitations, resend or revoke invitations, deactivate accounts, and manage the seeker-beta allowlist.
- Test-admin-created fake entities are forcibly marked `is_test_data = true`; this flag cannot be disabled through the test-data creation flow.
- Public self-service signup remains disabled in v1.

### Account Removal

- Deactivation immediately hides the artist profile and related work and revokes active auth sessions.
- Retain deactivated account data for 30 days by default so an accidental removal can be reversed.
- A test admin may permanently delete sooner when the artist explicitly requests it; otherwise permanent deletion is available after the retention period.
- Permanent deletion removes the profile, listings, portfolio items, application user record, and R2 media, then removes or disables the Supabase Auth identity.
- Keep only a minimal non-content audit record needed to explain that an administrative deletion occurred; do not retain artwork or unnecessary personal data.

## Map Architecture

- Load the Maps JavaScript API only on routes that render a map.
- Restrict the browser API key by allowed web origins and enable only required APIs.
- Maintain camera bounds/zoom as map UI state; maintain filters in URL search parameters so a browse state can be refreshed or shared.
- Every artist profile has a public map marker. The marker is either an artist-confirmed exact shop point or a stable approximate neighborhood/city centroid selected with the artist.
- Render initial browse results on the server. Use TanStack Query for subsequent viewport/filter requests, keyed by normalized bounds and filters, with stale-request cancellation and a short freshness window.
- Debounce viewport-driven queries and do not query during every camera animation frame.
- Treat the listing collection as the shared state feeding both markers and the feed/grid.
- Use marker clustering at national and regional zoom levels.
- Selecting a marker highlights or opens its corresponding listing card; selecting a card highlights its marker.
- Provide list/feed access independent of map interaction for small screens and accessibility.
- Add Google Cloud budget alerts and quota limits before a hosted demo is shared.

If Google Maps setup or cost controls become disproportionate during implementation, Mapbox is the fallback provider. The map adapter boundary should keep provider-specific types out of domain and repository code.

## Favorites Architecture

Define a small asynchronous `FavoritesRepository` contract even though the v1 implementation uses browser storage:

- `list(): Promise<string[]>`
- `has(listingId): Promise<boolean>`
- `add(listingId): Promise<void>`
- `remove(listingId): Promise<void>`

The local adapter stores a versioned payload such as `{ "version": 1, "listingIds": [] }`, validates it on read, deduplicates IDs, and tolerates unavailable or corrupt storage. A future authenticated adapter can implement the same contract against `seeker_saves`; optional migration can upload local IDs after account creation.

## Seed and Media Strategy

- Keep deterministic seed definitions in version control and load them through an idempotent seed process.
- Use stable fake slugs and UUIDs so tests and favorites survive reseeding when possible.
- Seed 12 artists, 48 flash listings, and 36 portfolio items across multiple geographic clusters and at least one sparse region.
- Store generated/test media in a clearly named test bucket or checked-in fixture set, then reference storage paths rather than embedding remote third-party URLs.
- Use reserved example domains or inert links for contact/social fields.
- Include `is_test_data` in every public entity and a visible prototype banner across seeker and artist surfaces.
- Keep real beta uploads out of the deterministic seed set and private by default.

## Production Media Strategy

- Store one canonical, normalized original per upload in a private Cloudflare R2 bucket.
- Deliver a small named set of image renditions through Cloudflare Images transformations, initially `thumbnail`, `card`, and `detail`; do not persist those variants in R2 by default.
- Keep logical object keys and media metadata in PostgreSQL. Domain and application code use `MediaStorage` and `MediaDelivery` ports rather than constructing Cloudflare URLs or calling provider SDKs directly.
- Validate type and size, correct orientation, strip unnecessary metadata, and record upload status before an image becomes visible.
- If transformation charges become material, pre-generate the stable rendition set and store it in R2. Smaller renditions add bytes but should not multiply storage in direct proportion to the number of variants.
- Keep Bunny Storage plus Bunny Optimizer as the preferred alternative when simpler managed image delivery is worth its fixed and bandwidth costs. Switching providers should require adapter, configuration, and object-migration work—not domain or use-case changes.

## Environment and Deployment

Expected environment configuration:

- Managed PostgreSQL connection and application credentials.
- Auth-provider public configuration and server-only administration credential.
- Resend SMTP configuration and sending-domain setup when external invitations begin.
- Storage endpoint/bucket configuration and server-only management credential where required.
- Google Maps browser API key.
- Application base URL.

Commit an `.env.example` with names and setup notes but no credentials. Maintain portable SQL migrations and seed logic in the repository. The local-development path should run against ordinary PostgreSQL/PostGIS where practical so the core schema and tests do not depend on a provider dashboard.

The primary web-hosting path is Vercel Hobby only while Flash qualifies for its non-commercial personal-use terms. Before opening a broader or commercial beta, re-check eligibility and compare Vercel Pro against running the verified Docker image on an alternative host. Database, auth, and image storage remain external services rather than Vercel-specific dependencies.

Supabase Free project pausing is an accepted development limitation. Before inviting real artists, verify that availability is reliable enough for the beta. A paid Supabase upgrade requires an observed reliability or capacity need and explicit owner approval; it is not an assumed launch expense.

Maintain a production Dockerfile that builds and runs the Next.js application, document its configuration and health check, and verify the image in CI. Kubernetes manifests, Terraform, and a second cloud deployment are optional later readiness exercises, not v1 dependencies.

### Hosting Portability Requirements

- Build Next.js for the standard Node.js runtime and a self-hostable standalone/container output; do not make Edge Runtime behavior a core requirement.
- Keep persistent data, authentication, and uploaded media outside Vercel-specific products.
- Do not use Vercel Blob, KV, Postgres, or provider-only workflow primitives in core application paths.
- Wrap any Vercel-only convenience behind a replaceable adapter and document its fallback.
- Run database migrations and seed operations as provider-independent commands, not deployment-platform hooks that exist only on Vercel.
- Use environment variables with a committed `.env.example`; do not rely on configuration that can only be expressed in the Vercel dashboard.
- Provide `/health` and `/ready` behavior suitable for a conventional container host.
- Verify the production Docker image and a container-based smoke test in CI.
- Document an exit procedure covering DNS, environment variables, secrets, scheduled work, logs, and rollback.

The portability acceptance test is that Flash can move from Vercel to a general Docker-capable host without changing domain or application code and without migrating its database or image objects solely because the web host changed.

## Quality and Delivery Pipeline

GitHub Actions should run on pull requests and the default branch:

1. Dependency installation from the committed lockfile.
2. Formatting and lint checks.
3. Strict TypeScript type-checking.
4. Unit and component tests.
5. SQL migration, seed, and row-level-security policy checks against an isolated test database.
6. Production Next.js build.
7. Production Docker image build.
8. Playwright smoke tests for critical seeker and artist journeys when the test environment supports them.

Checks should begin as blocking rather than advisory once the project scaffold is stable. The README should expose the local equivalents of every CI command and document how a failing check is diagnosed.

## Operational Evidence

The implementation should leave behind a small, honest operational package:

- Health/readiness behavior and dependency assumptions.
- Structured error and request logs without secrets or personal data.
- Map quota and budget controls.
- Database migration and seed notes. Automated backup and restore work is deferred during the replaceable-data prototype.
- Deployment and rollback steps for Vercel and the selected data/auth/storage services.
- Docker build/run instructions.
- Known limits and a short troubleshooting runbook.

This is useful engineering hygiene for Flash and creates stronger production-readiness evidence. A Kubernetes or cloud-native spike can consume the Docker artifact later if that remains a career priority, without shaping the product around Kubernetes now.

### Provider Failure Behavior

- If Google Maps fails, keep the artist/listing feed usable with location text and a clear map-unavailable message.
- If transformed media fails, show a stable placeholder without making the listing or profile unusable.
- If Supabase is unavailable, show a clear temporary-error state and preserve unsent form input where practical.
- Invitation and magic-link requests support resend after a short cooldown rather than encouraging repeated submissions.
- Failed uploads retain the surrounding form state and provide an explicit retry path.

## Security and Prototype Constraints

- Enforce row-level security on every exposed table from the first migration.
- Keep anonymous access read-only and limited to published test records.
- Validate URLs, prices, enumerations, IDs, and upload metadata at application boundaries.
- Escape rendered text and rely on framework defaults; do not render artist-provided HTML.
- Restrict image MIME types and file sizes.
- Do not expose service credentials, unrestricted map keys, or storage write access to anonymous users.
- Restrict provider keys by origin and capability, set available usage alerts, and document every free-tier limit.
- Apply conservative per-file, per-account, and request-rate limits to uploads, invitations, and other cost-bearing operations.
- Do not enable a paid plan, automatic overage, or billable add-on without explicit owner approval.
- Public onboarding, production moderation, abuse prevention, and production-grade security remain out of scope. Invite-only beta onboarding still requires safe authentication, ownership, consent, and private-by-default behavior.

## Deliberate Deferrals

- Native mobile client and a dedicated public API.
- Seeker authentication and cloud-synced saves.
- Radius-search UI and full-text search indexing; the underlying PostGIS point and viewport query are included now.
- Booking, payment, messaging, notifications, and moderation systems.
- Multi-location artists, guest spots, conventions, and listing-specific coordinates.
- Background image processing beyond provider/framework basics.
- Separate services, queues, caches, or event infrastructure.
- Kubernetes, infrastructure as code, and a second cloud deployment.
- Go or Python services without a product workload that requires them.
- AI/LLM, agent, or MCP features without a validated seeker or artist use case.
- Automated off-provider database backups and tested restores. Revisit before Flash becomes the sole home of irreplaceable artist data.

## Architecture Decisions Requiring Owner Confirmation

| Decision | Recommendation | Status |
|----------|----------------|--------|
| Web stack | Next.js App Router + TypeScript, with framework-isolated application use cases | Decided |
| Styling and UI | Tailwind CSS plus shadcn/ui using Radix primitives; custom Flash-specific discovery components | Decided |
| Backend | Supabase Free PostgreSQL/PostGIS and Supabase Auth; R2 media remains independent | Decided |
| Database tooling | Drizzle-generated migrations plus custom PostGIS/RLS SQL; Supabase client for identity-aware runtime access | Decided |
| Image storage and delivery | Cloudflare R2 originals plus Cloudflare Images on-demand variants; retain Bunny as the preferred alternative | Decided |
| Map provider | Google Maps via `@vis.gl/react-google-maps` | Decided |
| V1 identity and sign-in | Supabase Auth; admin invitation followed by email magic-link sign-in | Decided |
| Artist beta access | Admin-issued invitations; one owning account per artist profile; no public signup | Decided |
| Test administration | Protected test-admin provisioning plus deterministic seed tooling | Decided |
| Beta visibility | Private by default; real content visible only after artist consent and only to allowlisted seeker testers | Decided |
| Artist media | Authenticated uploads with conservative type, size, and count limits | Decided |
| Beta upload limits | One 5 MB avatar; 50 flash and 50 portfolio images at 15 MB each; JPEG/PNG/WebP; admin override | Decided |
| Deployment | Vercel Hobby while eligible and free; Docker-backed alternative if terms or usage require it | Decided with condition |
| Geographic query | PostGIS indexed points and viewport bounding-box query | Decided |
| Marker precision | Every artist has a marker; exact public shop or approximate point snapped to a neighborhood/city centroid | Decided |
| Account removal | Hide and revoke immediately; retain 30 days by default; support explicit permanent deletion and media cleanup | Decided |
| Quality pipeline | Strict TypeScript, Vitest, React Testing Library, Playwright, policy tests, and blocking GitHub Actions, introduced as relevant | Decided |
| Input validation | Shared Zod schemas at browser/server and external-data boundaries | Decided |
| Interactive browser data | TanStack Query for map/filter requests; server fetching remains the initial-page default | Decided |
| General frontend state | URL parameters, local React state, TanStack Query, and favorites repository; no global store by default | Decided |
| Form handling | React Hook Form plus Zod for multi-field workflows; ordinary forms for trivial actions | Decided |
| Portable runtime | Production Dockerfile verified in CI; no v1 Kubernetes requirement | Decided |
| Basic monitoring | Structured safe logs plus health/readiness checks; use free platform logs before adding a paid service | Decided |
| Off-provider backups | Defer during the replaceable-data prototype; revisit before relying on irreplaceable artist data | Deferred |
| Cost guardrails | Provider restrictions, usage alerts, upload/request limits, and explicit approval before paid usage | Decided |
| Supabase Free pausing | Accept during development; verify beta reliability and upgrade only for demonstrated need with owner approval | Decided with condition |
| Auth email delivery | Resend Free through Supabase custom SMTP when external invitations begin | Decided |
| Provider failure behavior | Useful feed/placeholder/error states with preserved form data and controlled retry paths | Decided |

## Architecture Risks and Controls

| Risk | Control | Revisit trigger |
|------|---------|-----------------|
| Next.js transport code absorbs business logic | Framework-isolated use cases, repository ports, and tests that run without Next.js | A use case cannot be called from a route handler or test without framework objects. |
| Supabase-specific runtime access becomes hard to replace | Keep Supabase inside auth/data adapters; keep Drizzle schemas and SQL migrations versioned | A provider feature is required directly by domain/application modules. |
| Direct database access bypasses artist RLS | Use identity-aware Supabase runtime clients; reserve privileged connections for migrations, seeds, and explicit administration | An ordinary artist mutation requires a service/owner credential. |
| Free tiers pause, throttle, or become billable | Reliability check before beta, usage alerts, hard limits, and explicit approval for paid usage | Real beta availability or measured capacity is inadequate. |
| Map, media, email, or data provider failure breaks a journey | Defined fallback, preserved-input, cooldown, and retry behavior | A provider failure creates a blank page, lost form, or uncontrolled retries. |
| Image transformations or delivery become expensive | Media ports, canonical R2 originals, named variants, and Bunny/pre-generated alternatives | Transformation or delivery spend becomes material. |
| Real artist data is lost without automated backups | Private-by-default beta, replaceable prototype data, and explicit backup deferral | Flash becomes the sole home of irreplaceable artist data. |
| Artist location exposes a private address | Artist-confirmed exact public shop or stable approximate centroid; no unnecessary private exact point | Location entry or display can reveal more precision than selected. |

## Real-Artist Beta Readiness Gate

Do not invite external artists until all of the following are demonstrated:

- Artist ownership, RLS, private-by-default visibility, and allowlisted seeker access pass automated policy tests.
- Supabase invitations and magic-link sign-in deliver through the configured Resend sending domain.
- Supabase Free availability has been observed and judged adequate for the planned beta.
- Google Maps, R2, Cloudflare, Supabase, and email credentials are restricted appropriately; usage alerts and documented free-tier limits exist where supported.
- File validation, artist-scoped storage paths, upload limits, failed-upload retry, and media deletion work.
- Artist consent is required before real content becomes visible to allowlisted seeker testers.
- Deactivation hides content and revokes access; permanent deletion removes database content and R2 media.
- The production Docker image builds and passes its container smoke test.
- The product clearly identifies itself as a prototype and provides a support/contact path.

## Phase Gate

- **Agent recommendation:** [x] Ready [ ] Not ready
- **Owner decision:** [x] Approved [ ] Needs revision [ ] Deferred
- **Decision date:** 2026-07-14
- **Remaining concerns:** None blocking Phase 4. Automated off-provider backups remain explicitly deferred until Flash may hold irreplaceable artist data.

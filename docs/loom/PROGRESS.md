# Flash Progress Ledger

Project-specific completion ledger for Flash. This root file is the project cockpit: snapshot, phase rollups, next score-changing actions, decisions, and open questions. Detailed evidence lives in phase ledgers beneath it.

## Project Snapshot

**Project:** flash  
**Date:** 2026-07-07  
**Owner:** John Hightshue  
**Current Focus:** Phase 3 - Architecture  
**Total Complete:** 29%  
**Calculation Basis:** Equal phase weights; Discovery and Requirements approved at 100%, all later phases at 0%. Rounded from 200 / 700.  
**Artifact Completeness:** Discovery complete; Requirements complete  
**Gate Status:** Requirements approved; Architecture not started  
**Phase Complete:** Discovery 100%; Requirements 100%

## Top-Level Phase Completion

| Phase | Complete | Weight | Evidence / Source | Notes |
|-------|----------|--------|-------------------|-------|
| Discovery | 100% | 1 | [Discovery Progress](phases/01-discovery/PROGRESS.md) | Owner approved Discovery on 2026-07-06. |
| Requirements | 100% | 1 | [Requirements Progress](phases/02-requirements/PROGRESS.md) | Owner approved Requirements on 2026-07-07. |
| Architecture | 0% | 1 | [Architecture Progress](phases/03-architecture/PROGRESS.md) | Not started. |
| Planning & Decomposition | 0% | 1 | [Planning Progress](phases/04-planning/PROGRESS.md) | Not started. |
| Contracts & Tests | 0% | 1 | [Contracts & Tests Progress](phases/05-contracts-tests/PROGRESS.md) | Not started. |
| Implementation | 0% | 1 | [Implementation Progress](phases/06-implementation/PROGRESS.md) | Not started. |
| Review & Retrospective | 0% | 1 | [Review Progress](phases/07-review/PROGRESS.md) | Not started. |
| **Phase Total** | **29%** | | | Rounded from 200 / 700. |

## Scope Inventory

| Scope | Type | Parent | Source Evidence | Progress Doc | Intended Source Path | Intended Test Path | Inclusion Decision |
|-------|------|--------|-----------------|--------------|----------------------|--------------------|--------------------|
| Discovery | Phase | Project | [Discovery artifact](phases/01-discovery/README.md) | `phases/01-discovery/PROGRESS.md` | N/A | N/A | Included |
| Requirements | Phase | Project | [Requirements artifact](phases/02-requirements/README.md) | `phases/02-requirements/PROGRESS.md` | N/A | N/A | Included |
| Architecture | Phase | Project | TBD | `phases/03-architecture/PROGRESS.md` | N/A | N/A | Included |
| Planning & Decomposition | Phase | Project | TBD | `phases/04-planning/PROGRESS.md` | N/A | N/A | Included |
| Contracts & Tests | Phase | Project | TBD | `phases/05-contracts-tests/PROGRESS.md` | N/A | N/A | Included |
| Implementation | Phase | Project | TBD | `phases/06-implementation/PROGRESS.md` | TBD | TBD | Included |
| Review & Retrospective | Phase | Project | TBD | `phases/07-review/PROGRESS.md` | N/A | N/A | Included |

## Progress Tree Index

| Scope | Type | Parent | Total | Current Focus | Progress Doc | Notes |
|-------|------|--------|-------|---------------|--------------|-------|
| Discovery | Phase | Project | 100% | Approved. | [Progress](phases/01-discovery/PROGRESS.md) | Complete |
| Requirements | Phase | Project | 100% | Approved. | [Progress](phases/02-requirements/PROGRESS.md) | Complete |
| Architecture | Phase | Project | 0% | Start Architecture from approved Requirements. | [Progress](phases/03-architecture/PROGRESS.md) | Next |
| Planning & Decomposition | Phase | Project | 0% | Await Architecture. | [Progress](phases/04-planning/PROGRESS.md) | Pending |
| Contracts & Tests | Phase | Project | 0% | Await Planning. | [Progress](phases/05-contracts-tests/PROGRESS.md) | Pending |
| Implementation | Phase | Project | 0% | Await Contracts & Tests. | [Progress](phases/06-implementation/PROGRESS.md) | Pending |
| Review & Retrospective | Phase | Project | 0% | Await Implementation. | [Progress](phases/07-review/PROGRESS.md) | Pending |

## Next Score-Changing Actions

| Action | Phase / Area | Expected Score Impact | Owner |
|--------|--------------|-----------------------|-------|
| Start Architecture. | Architecture | Turns approved Requirements into implementation design. | John |
| Choose backend, frontend, auth, persistence, and map provider approach. | Architecture | Establishes the technical design for v1. | John |
| Model core entities and data boundaries. | Architecture | Supports web v1 and future native mobile client. | John |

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

## Gate Authority

Progress scores may reflect artifact completeness, but phase gates close only when the owner explicitly approves them.

| Phase | Agent Recommendation | Owner Decision | Decision Date | Remaining Concerns |
|-------|----------------------|----------------|---------------|--------------------|
| Discovery | Ready | Approved | 2026-07-06 | Requirements should choose test-market behavior and technical path. |
| Requirements | Ready | Approved | 2026-07-07 | Architecture should handle Google Maps/provider setup, auth/persistence, and data modeling details. |
| Architecture | TBD | TBD | TBD | Not started. |
| Planning & Decomposition | TBD | TBD | TBD | Await Architecture. |
| Contracts & Tests | TBD | TBD | TBD | Await Planning. |
| Implementation | TBD | TBD | TBD | Await Contracts & Tests. |
| Review & Retrospective | TBD | TBD | TBD | Await Implementation. |

## Open Progress Questions

| Scope | Question Summary | Options | Trade-offs | Recommendation | Needed To Score Accurately | Owner |
|-------|------------------|---------|------------|----------------|----------------------------|-------|
| Architecture | What backend and persistence approach should v1 use? | Full backend / lightweight local API / managed backend service | Full backend supports artist auth and future seeker saves; managed service may move faster. | Decide in Architecture. | V1 architecture. | John |
| Architecture | How should Google Maps be integrated? | Maps JavaScript API directly / React wrapper / alternate compatible provider | Direct API is standard; wrapper may improve React ergonomics. | Decide in Architecture. | Map implementation plan. | John |

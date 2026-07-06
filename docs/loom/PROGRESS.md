# Flash Progress Ledger

Project-specific completion ledger for Flash. This root file is the project cockpit: snapshot, phase rollups, next score-changing actions, decisions, and open questions. Detailed evidence lives in phase ledgers beneath it.

## Project Snapshot

**Project:** flash  
**Date:** 2026-07-06  
**Owner:** John Hightshue  
**Current Focus:** Phase 2 - Requirements  
**Total Complete:** 14%  
**Calculation Basis:** Equal phase weights; Discovery approved at 100%, all later phases at 0%. Rounded from 100 / 700.  
**Artifact Completeness:** Discovery complete  
**Gate Status:** Discovery approved; Requirements not started  
**Phase Complete:** Discovery 100%

## Top-Level Phase Completion

| Phase | Complete | Weight | Evidence / Source | Notes |
|-------|----------|--------|-------------------|-------|
| Discovery | 100% | 1 | [Discovery Progress](phases/01-discovery/PROGRESS.md) | Owner approved Discovery on 2026-07-06. |
| Requirements | 0% | 1 | [Requirements Progress](phases/02-requirements/PROGRESS.md) | Not started. |
| Architecture | 0% | 1 | [Architecture Progress](phases/03-architecture/PROGRESS.md) | Not started. |
| Planning & Decomposition | 0% | 1 | [Planning Progress](phases/04-planning/PROGRESS.md) | Not started. |
| Contracts & Tests | 0% | 1 | [Contracts & Tests Progress](phases/05-contracts-tests/PROGRESS.md) | Not started. |
| Implementation | 0% | 1 | [Implementation Progress](phases/06-implementation/PROGRESS.md) | Not started. |
| Review & Retrospective | 0% | 1 | [Review Progress](phases/07-review/PROGRESS.md) | Not started. |
| **Phase Total** | **14%** | | | Rounded from 100 / 700. |

## Scope Inventory

| Scope | Type | Parent | Source Evidence | Progress Doc | Intended Source Path | Intended Test Path | Inclusion Decision |
|-------|------|--------|-----------------|--------------|----------------------|--------------------|--------------------|
| Discovery | Phase | Project | [Discovery artifact](phases/01-discovery/README.md) | `phases/01-discovery/PROGRESS.md` | N/A | N/A | Included |
| Requirements | Phase | Project | TBD | `phases/02-requirements/PROGRESS.md` | N/A | N/A | Included |
| Architecture | Phase | Project | TBD | `phases/03-architecture/PROGRESS.md` | N/A | N/A | Included |
| Planning & Decomposition | Phase | Project | TBD | `phases/04-planning/PROGRESS.md` | N/A | N/A | Included |
| Contracts & Tests | Phase | Project | TBD | `phases/05-contracts-tests/PROGRESS.md` | N/A | N/A | Included |
| Implementation | Phase | Project | TBD | `phases/06-implementation/PROGRESS.md` | TBD | TBD | Included |
| Review & Retrospective | Phase | Project | TBD | `phases/07-review/PROGRESS.md` | N/A | N/A | Included |

## Progress Tree Index

| Scope | Type | Parent | Total | Current Focus | Progress Doc | Notes |
|-------|------|--------|-------|---------------|--------------|-------|
| Discovery | Phase | Project | 100% | Approved. | [Progress](phases/01-discovery/PROGRESS.md) | Complete |
| Requirements | Phase | Project | 0% | Define mobile-first prototype requirements. | [Progress](phases/02-requirements/PROGRESS.md) | Next |
| Architecture | Phase | Project | 0% | Await Requirements. | [Progress](phases/03-architecture/PROGRESS.md) | Pending |
| Planning & Decomposition | Phase | Project | 0% | Await Architecture. | [Progress](phases/04-planning/PROGRESS.md) | Pending |
| Contracts & Tests | Phase | Project | 0% | Await Planning. | [Progress](phases/05-contracts-tests/PROGRESS.md) | Pending |
| Implementation | Phase | Project | 0% | Await Contracts & Tests. | [Progress](phases/06-implementation/PROGRESS.md) | Pending |
| Review & Retrospective | Phase | Project | 0% | Await Implementation. | [Progress](phases/07-review/PROGRESS.md) | Pending |

## Next Score-Changing Actions

| Action | Phase / Area | Expected Score Impact | Owner |
|--------|--------------|-----------------------|-------|
| Start Requirements. | Requirements | Turns Discovery decisions into v1 prototype scope. | John |
| Define seeker and artist interface requirements. | Requirements | Establishes the build target for the mobile-first prototype. | John |
| Choose test-market behavior and technical approach. | Requirements | Resolves location and platform choices for v1. | John |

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

## Gate Authority

Progress scores may reflect artifact completeness, but phase gates close only when the owner explicitly approves them.

| Phase | Agent Recommendation | Owner Decision | Decision Date | Remaining Concerns |
|-------|----------------------|----------------|---------------|--------------------|
| Discovery | Ready | Approved | 2026-07-06 | Requirements should choose test-market behavior and technical path. |
| Requirements | TBD | TBD | TBD | Not started. |
| Architecture | TBD | TBD | TBD | Await Requirements. |
| Planning & Decomposition | TBD | TBD | TBD | Await Architecture. |
| Contracts & Tests | TBD | TBD | TBD | Await Planning. |
| Implementation | TBD | TBD | TBD | Await Contracts & Tests. |
| Review & Retrospective | TBD | TBD | TBD | Await Implementation. |

## Open Progress Questions

| Scope | Question Summary | Options | Trade-offs | Recommendation | Needed To Score Accurately | Owner |
|-------|------------------|---------|------------|----------------|----------------------------|-------|
| Requirements | What test-market behavior should v1 use? | Real local context / generic seeded city / multiple fake neighborhoods | Real context clarifies location behavior; fake data avoids implying coverage. | Decide in Requirements. | V1 requirements. | John |
| Requirements | What technical path should support mobile-first? | Responsive web / native app / hybrid path | Responsive web is likely fastest; native may better match long-term mobile goals. | Decide in Requirements. | Architecture handoff. | John |

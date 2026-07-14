# Phase 2: Requirements - Flash

**Project Name:** Flash  
**Date Started:** 2026-07-07  
**Facilitator:** Codex  
**Owner:** John Hightshue

Requirements turns approved Discovery into a clear v1 prototype target. This phase should define what Flash must do for tattoo seekers and artists, what the seeded test data must contain, what remains explicitly out of scope, and what Architecture needs in order to choose the technical design.

## Discovery Inputs

Requirements starts from the owner-approved Discovery artifact:

- Flash is a mobile-first, location-based tattoo flash discovery product.
- V1 validates the product shape with clearly fake seeded artists, portfolio items, and flash listings.
- Flash listings include only explicitly labeled flash, not general portfolio work.
- Artist profiles are the source of truth for artist, shop/studio, location, portfolio, contact, Instagram, and style details.
- V1 should include both seeker and artist interfaces.
- Booking, payments, custom tattoo requests, scraping, real-city coverage, app store release polish, and production-grade artist dashboard polish are out of scope.

## V1 Product Goal

Build a bare-bones mobile-first prototype that lets a tattoo seeker browse nearby fake flash listings, save interesting pieces, inspect artist context and portfolio work, and understand how to contact an artist.

The same prototype should show how an artist would maintain their profile, portfolio, and flash listings, even if the first dataset is seeded by us rather than entered by real artists.

### Post-Approval Beta Adjustment

On 2026-07-13, the owner expanded the prototype path to support controlled artist beta testing. The initial public/demo dataset remains clearly fake, but invited real artists may claim beta accounts, manage their own profiles and content, and consent to visibility within an allowlisted seeker beta. Public self-service artist signup, broad public launch, and production-scale onboarding remain out of scope.

## User Requirements

### Tattoo Seeker

The seeker experience must support:

- Browse flash through a real map surface.
- Browse a visual feed/grid of flash listings.
- Filter or narrow listings by map area/location context, price, style tags, and availability status.
- Move or zoom the map and understand which fake listings/artists are in the visible area.
- Open a flash listing detail view.
- See listing-specific details: image, title/name, price, style tags, and availability status.
- See artist context on a listing, populated from the artist profile.
- Open the linked artist profile.
- Browse the artist's broader portfolio separately from flash inventory.
- Save or favorite flash listings for later comparison.
- Remove saved/favorited listings.
- Open a saved/favorites view.
- Use local-only saves in v1, with a clear future path to backend-backed seeker saves.
- Reach a clear next step for contacting the artist through the artist profile.

### Artist

The artist experience must support:

- View an artist account/profile management surface.
- Create or edit profile basics: artist name, avatar/profile image, bio, shop/studio, city/neighborhood, contact link, portfolio link, Instagram link, and specialties/style tags.
- View a list of the artist's flash listings.
- Create or edit a flash listing with image, title/name, price, style tags, and availability status.
- Set availability status to one of: `one of one`, `limited`, or `always`.
- View a list of portfolio items distinct from flash listings.
- Add or edit portfolio items enough to demonstrate broader work samples.
- Understand which profile details will appear on seeker-facing listing and profile surfaces.

The artist management surface should be an editable lightweight prototype. It should persist enough changes to test the artist-owned supply model, but it does not need production-grade dashboard polish.

## Data Requirements

### Seed Data

The prototype must include clearly fake data:

- 12 fake artist accounts.
- Fake artist profile images or generated placeholders.
- 48 fake flash listings and artworks.
- 36 fake portfolio items.
- Fake shop/studio names.
- Fake city/neighborhood data.
- Fake contact and social links that do not impersonate real artists.

Seeded data must be spread across several US regions/cities so the real continental US map can be tested at national, regional, city, and neighborhood-level zooms. The dataset can scale later if v1 needs more density.

Seeded data must not imply that Flash has real artist coverage or that real artwork has been submitted.

### Flash Listing Fields

| Field | Required | Notes |
|-------|----------|-------|
| Image | Yes | Seeded images must be fake/generated/test artwork; invited beta artists may upload their own work. |
| Title/name | Yes | Human-readable flash piece label. |
| Price | Yes | Can be exact price or simple price display for v1. |
| Style tags | Yes | Supports browsing and filtering. |
| Availability status | Yes | One of `one of one`, `limited`, or `always`. |
| Artist reference | Yes | Listing inherits artist context from profile. |

### Artist Profile Fields

| Field | Required | Notes |
|-------|----------|-------|
| Artist name | Yes | Fake in seed data. |
| Avatar/profile image | Yes | Fake/generated/test image. |
| Bio | Yes | Short profile context. |
| Shop/studio | Yes | Fake in seed data. |
| City/neighborhood | Yes | Supports location browsing. |
| Contact link | Yes | Prototype next step. |
| Portfolio link | Optional | External link can be fake or omitted if internal portfolio exists. |
| Instagram link | Optional | Fake/test only. |
| Specialties/style tags | Yes | Supports discovery and trust. |

### Portfolio Item Fields

| Field | Required | Notes |
|-------|----------|-------|
| Image | Yes | Fake/generated/test artwork. |
| Title/name | Optional | Useful for browsing. |
| Style tags | Optional | Useful for trust and comparison. |
| Artist reference | Yes | Portfolio belongs to one artist. |

## Location Requirements

Decision: v1 should include real map functionality covering the continental United States. The initial seeded map inventory contains only clearly fake artists, listings, and artwork; consented real beta content is visible only within the allowlisted beta experience.

The map should support:

- A real geographic map of the continental US.
- Fake artist/listing points placed at real US coordinates.
- Clear fake/test labeling on map markers, listings, profiles, and supporting UI.
- Browsing by moving and zooming the map.
- Coordination between map state and the visible listing feed/grid.
- Enough seeded geographic spread to test national, regional, city, and neighborhood-level browsing.
- Provider-backed map behavior, with Google Maps preferred for v1 unless Architecture finds a strong setup, cost, or developer-experience reason to choose another provider.

The public demo should not imply real artist coverage in any market. Even though the map is real, its anonymous seeded artist, studio, listing, artwork, contact, and social data remains fake/test data. Real artist content is confined to the consent-controlled beta experience.

## Platform Requirements

Decision: v1 should be a mobile-first responsive web prototype.

The prototype should be designed primarily for phone-sized browsing, but it does not need to be a native mobile app yet. Architecture should preserve clean backend/data boundaries so a future native mobile app can sit on top of the same source of truth.

The future native app should be able to reuse the same backend concepts:

- Artists.
- Artist profiles.
- Flash listings.
- Portfolio items.
- Saves/favorites.
- Map coordinates.
- Contact links.
- Availability statuses.

## Functional Scope

### In Scope

- Mobile-first seeker browse experience.
- Real continental US map browsing.
- Flash listing detail.
- Artist profile detail.
- Portfolio browsing.
- Saves/favorites.
- Artist profile management surface.
- Artist flash listing management surface.
- Artist portfolio management surface.
- Clearly fake seeded data.
- Basic prototype contact path through artist profile.

### Out of Scope

- Booking and scheduling.
- Payments, deposits, or checkout.
- Custom tattoo requests.
- Treating general portfolio work as flash listing inventory.
- Public self-service artist onboarding; invite-only artist beta onboarding is in scope.
- Real shop or artist coverage claims.
- Automated scraping or Instagram ingestion.
- Production moderation, reporting, or trust enforcement.
- Production-grade account security.
- Public launch or app store release polish.

## Nonfunctional Requirements

- Mobile-first layout is required.
- V1 is a responsive web prototype, not a native app.
- Backend/data boundaries should support a future native mobile client.
- V1 seeker saves may be local-only, but the domain model should not block future backend-backed seeker saves.
- Artist authentication/account work may provide the future foundation for optional seeker accounts.
- Prototype labels must make fake/test data obvious.
- Browsing should feel image-forward and fast enough for usability testing.
- Listing and profile data should be structured so Architecture can model the core entities cleanly.
- The prototype should be easy to run locally and demo.
- The implementation should avoid choices that block future real artist-created profiles and listings.
- Real beta artist content must be distinguished from seeded test data and must not be published to seeker beta testers without the artist's explicit consent.

## Validation Requirements

The prototype should be testable against these signals:

| Signal | Requirement |
|--------|-------------|
| Local discovery speed | A seeker can find promising flash faster than manual shop/Instagram search. |
| Result relevance | Listings can be narrowed by location, price, style, and availability. |
| Contact confidence | Listing, artist profile, and portfolio context are enough to decide whether to contact an artist. |
| Save usefulness | Favorites help a seeker compare pieces/artists over time. |
| Artist showcase feasibility | Artist-side profile/listing/portfolio surfaces make the supply model understandable. |

## Architecture Handoff Needs

Architecture should be able to proceed once Requirements answers:

- How to implement Google Maps or a compatible provider-backed map with API keys, local development setup, cost controls, marker rendering, and mobile performance in mind.
- How local-only v1 saves should be structured so they can migrate to backend-backed seeker saves later.
- How the editable artist management prototype persists fake profile, portfolio, and listing changes.
- How the seed dataset is structured so it can scale beyond 12 artists, 48 flash listings, and 36 portfolio items.

## Open Decisions

| Decision | Options | Recommendation | Owner / Status |
|----------|---------|----------------|----------------|
| Test-market behavior | Continental US real map with fake seeded artists/listings/art | Decided: use a real continental US map with clearly fake data. | John / Decided |
| First technical path | Mobile-first responsive web prototype with reusable backend/data boundaries | Decided: responsive web first; future native app can use the same backend concepts. | John / Decided |
| Saves persistence | Local-only now / backend-backed later / account-backed now | Decided: local-only for v1, with a clear path to future backend-backed optional seeker saves. | John / Decided |
| Artist management depth | Editable prototype / mocked admin flow / seeded read-only flow | Decided: editable lightweight prototype for fake profile, portfolio, and listing management. | John / Decided |
| Minimum seed size | 12 fake artists / 48 fake flash listings / 36 fake portfolio items | Decided: medium seed set spread across several US regions/cities, scalable later if needed. | John / Decided |
| Map implementation constraints | Google Maps / alternate provider-backed map / local or static map | Decided: provider-backed real map, probably Google Maps, with final implementation details in Architecture. | John / Decided |

## Phase Gate

- **Agent recommendation:** [x] Ready [ ] Not ready
- **Owner decision:** [x] Approved [ ] Needs revision [ ] Deferred
- **Decision date:** 2026-07-07
- **Remaining concerns:** Architecture should choose the implementation details for Google Maps/provider setup, auth/persistence, and data modeling.

# Phase 1: Discovery - Flash

**Project Name:** Flash  
**Date:** 2026-07-06  
**Facilitator:** Codex  
**Owner:** John Hightshue

Discovery is for learning before committing. This artifact captures the problem, project context, users, constraints, validation needs, assumptions, risks, and handoff material needed before Requirements.

## Problem Statement

### Core Problem

People seeking budget-friendly tattoos often want tattoo flash: ready-made artwork an artist can tattoo quickly, often at a lower price than custom work. Finding available flash near a specific location is tedious because tattoo shops and artists publish flash inconsistently across shop websites, artist portfolio pages, and Instagram.

### Why It Matters

Flash helps tattoo seekers discover affordable, ready-to-go designs, but the discovery process is fragmented and slow. A person has to identify nearby shops, inspect each site, find individual artists, check whether they publish flash, then often repeat the search on Instagram with weak location filtering.

For artists, flash is already-created work that can fill books, attract new clients, and move designs they want to tattoo. Better local discovery could help their work reach people who are ready to buy but do not know where to look.

### Current State

Today, tattoo seekers search for nearby tattoo shops, navigate shop websites, look for artist portfolios or flash pages, then separately search Instagram. This works when artists actively post flash and attach useful location/shop context, but the overall experience is manual, inconsistent, and hard to compare across locations.

What's working:

- Tattoo artists and shops already publish visual work online.
- Instagram is a common showcase channel for artists.
- Flash is a known tattoo category with a practical budget advantage.

What's broken or missing:

- No easy location-first way to browse flash.
- Shop websites vary widely and may not expose flash portfolios.
- Instagram is visual but awkward for local discovery and comparison.
- Tattoo seekers must do repetitive search and navigation work.

## Project Context

### Project Type

New build / experiment. The project is starting in an empty `flash` directory and is using Loom from the sibling `loom` project for phase structure.

### Prior Art / Existing System

| Source / Artifact | What It Shows | Keep / Discard / Rethink | Notes |
|-------------------|---------------|---------------------------|-------|
| `../loom` | Phase framework, artifact structure, progress ledger pattern | Keep | Used to scaffold `docs/loom/`. |
| Current `flash` directory | Empty project workspace | Keep | No implementation constraints yet. |

### Working Shape

Flash is likely a location-based discovery app for tattoo flash. The tentative shape is a searchable/browsable experience where tattoo seekers enter a location and see nearby available flash art, with enough artist/shop context to decide who to contact.

The working shape is shifting away from pulling flash portfolios from disparate shop websites and social platforms as the primary v1 path. Instead, Flash should validate a supply-side resource where artists can showcase their own flash. The first pass should use clearly fake dummy art and artist users to prove the product experience before recruiting real artists or solving ingestion.

### First Useful Version

A bare-bones mobile-first prototype populated with clearly fake dummy art and artist users. The prototype should include interfaces for both tattoo seekers and artists.

The seeker interface should let tattoo seekers browse explicitly labeled flash by price, style tags, availability status, and artist context. Artist details may appear on listings, but the artist profile should be the source of truth for artist, shop, location, portfolio, and contact details.

The artist interface should show how real artists would create and maintain their own profiles, portfolio, and flash listings. For the prototype, the fake artist profiles, portfolio items, and listings can be seeded by us, but artist account management is in scope for the product and should be shaped in Requirements.

The implementation shape can start lean, but the product direction includes a mobile app experience. Requirements should decide whether the first build is a responsive web prototype, a native/mobile app prototype, or a path that supports both.

### Explicitly Out of Scope

Until the core problem is chosen, the default exclusions are:

- Booking and scheduling
- Payments or deposits
- Custom tattoo requests
- Treating general portfolio work as flash listing inventory
- Production-grade artist dashboard polish
- Production-scale scraping
- Automated website or Instagram ingestion unless validation proves it is necessary and feasible
- Comprehensive real-world shop/artist coverage for an entire city
- Polished branding beyond what is needed for usability testing
- Fully polished mobile app store release
- Licensing/trust verification beyond prototype trust signals
- Full moderation and quality enforcement system

## Users & Stakeholders

### Primary User / Operator

Primary first user: a tattoo seeker looking for budget-friendly flash near their location.

Initial operator for validation: John Hightshue, acting as the first tattoo seeker and curator/tester. The prototype should use clearly fake artist accounts and dummy flash art rather than live artist data.

### Future / External Users

Future external users:

- Tattoo seekers browsing affordable, ready-made tattoo designs by location.
- Tattoo artists who want to promote available flash to nearby buyers.
- Tattoo shops that want a better local discovery surface for their artists.

### Stakeholders

| Stakeholder | Role | Needs | Constraints |
|-------------|------|-------|-------------|
| John Hightshue | Owner / first operator / first seeker | A faster way to find nearby budget-friendly flash | Time, attention, project scope |
| Tattoo seekers | Primary user | Browse local flash, compare artists/shops, contact the right person | Need trust, location relevance, price clarity, style fit |
| Tattoo artists | Future supply-side user | Show flash to nearby clients and convert interest into bookings | Need attribution, consent, low maintenance, control over availability |
| Tattoo shops | Future stakeholder | Promote artists and bring in clients | Existing site/social workflows may be inconsistent |
| Codex | Facilitator / implementation collaborator | Clear decisions and evidence for phase gates | Cannot approve gates on owner's behalf |

### Decision Owner

John Hightshue.

## Context & Constraints

### Timeline

- **Deadline:** TBD
- **Time to market:** TBD
- **Phase-based release:** Yes, using Loom gates.

### Resources

- **Budget:** TBD
- **Team:** John + Codex for now
- **Infrastructure:** Local workspace in `/Users/johnhightshue/personal-os/learnings/flash`

### Technical Constraints

- **Existing systems:** No implementation exists inside `flash`. Long-term source material may come directly from artists rather than being collected from shop websites, artist sites, and Instagram.
- **Technology requirements:** TBD. Location search, image-heavy browsing, saves/favorites, and source attribution are likely important.
- **Location model:** Should eventually support artist/shop location, seeker location, travel radius, city, neighborhood, and "near me" behavior. Requirements should choose the first prototype behavior.
- **Mobile needs:** Mobile-first. The product should support a mobile app experience; v1 can be bare bones if it proves the browsing and profile-drill-in flow.
- **Scalability needs:** First version can be small and local; larger scale depends on data acquisition and artist participation.

### Organizational Constraints

- **Compliance/Regulatory:** Copyright, artist consent, image attribution, platform terms, and scraping restrictions need careful review before automated ingestion or public launch.
- **Organizational policies:** Personal project conventions from `personal-os` may apply.
- **Dependencies:** Loom process framework in sibling `../loom`.

## Success & Validation

### Success Metrics

| Metric / Signal | Target | How We'll Measure |
|-----------------|--------|-------------------|
| Local discovery speed | A seeker can find promising local flash faster than manual shop/Instagram search | Timed comparison against current workflow |
| Result relevance | Listings match the seeker's location, style, and budget intent | User review of a curated prototype dataset |
| Contact confidence | Each listing, linked artist profile, and portfolio browsing give enough context to take the next step | Usability test: can the seeker decide who to contact? |
| Artist showcase feasibility | Dummy artist/listing flows can express how real artists would showcase profile details and flash | Prototype review |

### Validation Strategy

Validate the marketplace/catalog shape before investing in ingestion:

1. Pick a test-market context for location behavior, without requiring comprehensive real local coverage.
2. Seed the prototype with clearly fake dummy artist users and dummy flash listings.
3. Build or mock a browsable local catalog and artist showcase experience.
4. Compare the seeker experience against the current manual workflow: Google Maps, shop websites, artist portfolios, and Instagram.
5. Note whether the prototype improves discovery, comparison, and contact confidence enough to justify recruiting real artists.
6. After the prototype exists, review it with John's tattoo artist friend and ask the artist-incentive questions below.

### Post-Prototype Artist Feedback Questions

Use these after there is something concrete to react to:

- Would Flash bring the kind of clients you want?
- What would make posting flash here worth doing in addition to Instagram?
- What would make it annoying or not worth maintaining?
- What listing fields would you refuse to keep updated?
- Would saves/favorites or inquiries give you useful demand signals?
- What trust, safety, licensing, or quality concerns would you want addressed before using this?
- What would you need from artist account management to feel in control of your profile, portfolio, and listings?

### Evidence Needed Before Requirements

- Prototype test-market behavior can be decided in Requirements; Discovery does not require comprehensive real local coverage.
- Definition of what counts as "flash" for v1
- V1 validates with clearly fake seeded artists, portfolios, and listings
- Minimum listing fields needed to make a seeker confident
- Artist profile fields needed to support listing context and contact confidence
- Rules for attribution, source links, and consent can be shaped in Requirements because v1 seed data is fake
- First useful version boundary
- Explicit out-of-scope boundaries

## Assumptions

### Key Assumptions

| Assumption | Why We Believe It | How We'll Validate |
|-----------|------------------|-------------------|
| Tattoo seekers will value local flash discovery enough to use a dedicated app. | Current workflow is tedious and fragmented. | Compare prototype against manual search. |
| A first corpus can be simulated with clearly fake dummy art and artist users. | The immediate need is validating the product/resource shape, not proving ingestion. | Seed a prototype and review whether the experience feels useful. |
| Artists may benefit from using Flash as a resource to showcase work directly. | Flash is ready-made work that can convert into appointments. | Review a prototype with John's tattoo artist friend and ask what else artists would need. |
| Location is a primary discovery axis. | The tattoo must be performed in person, and budget seekers likely care about travel distance. | Test with location-first browsing. |
| Explicitly labeled flash will create more seeker trust than broad portfolio aggregation. | Users looking for budget-friendly flash need to know a design is intended as flash, not just admire past work. | Keep v1 listings limited to explicit flash and link broader portfolios from artist profiles. |
| Artists will maintain Flash if it brings higher-intent local clients with less friction than Instagram alone. | Supply quality depends on artists seeing enough value to keep profiles and listings current. | Ask artist-incentive questions after the prototype exists. |

## Risks & Opportunities

### Risks

| Risk | Impact | Likelihood | Mitigation |
|------|--------|------------|-----------|
| Copyright, consent, or platform terms make automated image aggregation risky. | Could block public launch or require artist-submitted listings only. | High | Treat artist-submitted listings as the likely long-term path; use dummy data for v1 validation. |
| Flash availability changes quickly. | Listings may become stale, frustrating seekers and artists. | Medium | Track availability freshness as a future requirement. |
| Artists may not want to maintain another showcase surface. | Supply-side adoption could be weak. | Medium | Validate artist incentives and maintenance burden before building full account tools. |
| Price is often not published. | Budget seekers may still lack decision confidence. | Medium | Treat price/budget clarity as an open validation question. |
| Instagram data access may be limited. | A key source may be hard to ingest cleanly. | High | Avoid committing to automated Instagram ingestion in v1. |
| Artist maintenance burden may outweigh perceived value. | Supply could become stale if artists see Flash as another place to post without enough benefit. | Keep artist feedback questions explicit and test after prototype. |

### Opportunities

- Create a local-first tattoo discovery experience that is meaningfully easier than shop-by-shop searching.
- Give artists a dedicated place to showcase available flash, instead of relying only on Instagram or uneven shop websites.
- Start with dummy artists/listings and learn what seeker and artist data fields matter before recruiting supply.

## Framework Feedback

### What Worked

- Loom gave the empty project an immediate phase structure and progress cockpit.

### Friction

- The framework needs project-specific substance before it can score Discovery beyond a scaffold.

### Template / Process Improvements

TBD after the first owner review.

## Phase Decisions

| Decision | Choice | Rationale | Owner |
|----------|--------|-----------|-------|
| Start process | Use Loom Phase 1 Discovery for Flash | User requested the Loom framework to begin the new project. | John |
| Problem direction | Location-based tattoo flash discovery | User brain dump identified budget tattoo discovery and fragmented flash portfolios as the core pain. | John |
| User model | Tattoo seekers first; tattoo artists second | Seeker pain is the clearest immediate validation path, while artist participation matters later. | John |
| V1 data strategy | Use dummy art and artist users rather than aggregating real portfolios | The product needs artists to use Flash as a showcase resource; scraping disparate sources is not the first validation path. | John |
| V1 flash definition | Only explicitly labeled flash appears as listing inventory | Keeps seeker expectations clear; broader portfolios can be linked from artist profiles. | John |
| Seed data policy | Seeded/test artists and art should be clearly fake | Avoids confusing prototype users, implying real artist coverage, or borrowing real work. | John |
| V1 listing fields | Flash listing includes image, title/name, price, style tags, and availability status | Keeps listing focused on the flash piece; artist details may display there but are populated from the artist profile. | John |
| Availability model | Availability status is one of one, limited, or always | Captures scarcity/repeatability without overcomplicating v1. | John |
| V1 artist profile fields | Artist name, avatar/profile image, bio, shop/studio, city/neighborhood, contact link, portfolio link, Instagram link, and specialties/style tags | Gives listings a source of truth for artist context and gives seekers enough next-step confidence. | John |
| Portfolio browsing scope | Portfolio browsing is in scope, but portfolio items are distinct from flash listings | Seekers need broader work samples for trust; only explicitly labeled flash appears in flash inventory. | John |
| Artist account management scope | Artist account/profile/listing management is in scope | Artists are expected to create and maintain real profiles, portfolios, and flash listings. | John |
| Seeker save behavior | Saves/favorites are desirable for seekers | Tattoo seekers may browse over time and compare pieces/artists before contacting anyone. | John |
| Location model direction | Location model should eventually handle shop/artist location, seeker location, travel radius, city, neighborhood, and "near me" | Location is central to tattoo discovery, but Requirements should choose the first prototype behavior. | John |
| Mobile direction | Product should be mobile-first | Tattoo discovery is likely phone-native browsing behavior. | John |
| Artist feedback path | Review prototype with John's tattoo artist friend | Gives supply-side feedback after the prototype makes the concept concrete. | John |
| First useful version | Bare-bones mobile-first prototype with seeker and artist interfaces | The core experience includes seeker browsing/profile drill-in and an artist-side showcase model. Fake profiles/listings are seeded for prototype purposes; real artists will create real profiles/listings later. | John |
| Real supply model | Artists create their own real profiles and flash listings | Keeps Flash positioned as an artist showcase resource rather than a scraping or third-party curation product. | John |
| Gate status | Discovery approved | Owner approved Discovery and will open Requirements in a new session. | John |

## Discovery Outputs

### Key Insights

- Flash targets the pain of finding budget-friendly tattoo flash near a given location.
- The primary first user is a tattoo seeker; artists are a second user group and future supply-side stakeholder.
- Current discovery happens across shop sites, artist portfolios, and Instagram, with inconsistent navigation and weak location filtering.
- The riskiest early unknown is not scraping; it is whether a dedicated flash showcase is valuable enough for tattoo seekers and compelling enough for artists to maintain.

### Open Questions

| Question Summary | Options | Trade-offs | Recommendation | Owner / Status |
|------------------|---------|------------|----------------|----------------|
| What test-market context should v1 use? | Portland / generic seeded city / current area / multiple fake neighborhoods | A real context makes location behavior concrete; fake data avoids implying real coverage. | Carry to Requirements; Discovery does not need to decide final test market. | John / Carried forward |
| What counts as flash for v1? | Explicit artist-labeled flash only | Narrow definitions improve trust; broader portfolio work can still be linked from artist profiles. | Decided: v1 listings are explicitly labeled flash only. | John / Decided |
| How should v1 get listings? | Clearly fake dummy artists/listings | Dummy listings validate product shape fastest without implying real coverage or using real artist work. | Decided: use clearly fake seeded/test data for v1. | John / Decided |
| What fields are required per listing? | Image, title/name, price, style tags, availability status | Keeps listing focused on the flash piece; artist context can display on the listing but is populated from the artist profile. | Decided. Availability is one of one, limited, or always. | John / Decided |
| What fields are required per artist profile? | Artist name, avatar/profile image, bio, shop/studio, city/neighborhood, contact link, portfolio link, Instagram link, specialties/style tags | Supports listing context, browsing by artist, and next-step confidence. | Decided. | John / Decided |
| How will artist needs be validated? | Prototype review with John's tattoo artist friend | Waiting until prototype exists makes feedback more grounded. | Decided: follow up after prototype. | John / Decided |
| What artist incentive questions should be asked? | Client quality, Instagram alternative value, maintenance burden, field upkeep, demand signals, trust/safety, account control | These are important, but better asked after a prototype exists. | Decided: carry as post-prototype questions. | John / Decided |
| What is the first useful version? | Bare-bones mobile-first prototype with fake seeded artists, portfolios, and flash plus seeker and artist interfaces | Validates both sides of the product: finding flash, browsing broader artist work, and understanding the artist-owned account model. | Decided. Fake profiles/listings are seeded by us; real artists create real profiles/listings later. | John / Decided |
| What validation threshold should Requirements preserve? | Seeker browsing, saves/favorites, artist profiles, portfolio browsing, artist account/listing management, fake seeded data, and post-prototype artist feedback questions | Clear threshold keeps Requirements focused on a prototype that can validate the two-sided model. | Decided: define requirements for that prototype scope. | John / Decided |

### Requirements Handoff

If approved, Requirements should pull forward:

- **Core problem:** Tattoo seekers lack an easy location-first way to find budget-friendly flash across shops, artists, and Instagram.
- **Primary user / operator:** Tattoo seeker; John as first validator/operator.
- **Future / external users:** Tattoo artists and shops.
- **Working shape:** Mobile-first, location-based flash discovery app with visual flash listings linked to artist profiles and portfolios. Listings can show artist context, but profile data is the source of truth. Long term, artists create and maintain their own profiles, portfolios, and listings.
- **First useful version:** Bare-bones mobile-first prototype seeded by us with clearly fake dummy art and artist users, limited to explicitly labeled flash listings for flash inventory, with portfolio browsing and interfaces for tattoo seekers and artists.
- **Explicitly out of scope:** Booking, payments, custom tattoo requests, treating general portfolio work as flash inventory, production-grade artist dashboard polish, production-scale scraping, automated website/Instagram ingestion, comprehensive real-city coverage, heavy branding, polished app store release.
- **Success / validation signals:** Faster local discovery, relevant results, contact confidence across listing, portfolio, and artist profile, useful save/favorite behavior, and prototype feedback from at least one tattoo artist.
- **Open questions carried forward:** Specific test-market behavior and implementation approach for mobile-first prototype.

### Next Steps

1. Start Requirements.
2. Define the mobile-first prototype requirements for seeker and artist interfaces.
3. Choose the first test-market behavior and implementation approach.

## Phase Gate

- **Agent recommendation:** [x] Ready [ ] Not ready
- **Owner decision:** [x] Approved [ ] Needs revision [ ] Deferred
- **Decision date:** 2026-07-06
- **Loom feedback captured:** [ ] Not applicable [x] In this phase artifact [ ] In `docs/loom/pilot-feedback.md`
- **Remaining concerns:** Requirements should choose the test-market behavior and technical path for the mobile-first prototype.

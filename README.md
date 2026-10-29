# CycleCalcs

<!-- API-EVANGELIST-PROVENANCE:BEGIN -->
> ### About this repository
>
> **This is not our API.** This repository is an independent, third-party profile of a company's
> **publicly available** API surface, maintained by [API Evangelist](https://apievangelist.com).
> API Evangelist does not operate, host, resell, or support this company's APIs, and is not
> affiliated with or endorsed by the company unless stated on the profile.
>
> **Where the information came from.** Everything here is assembled from material a member of the
> public can reach with a browser and no credentials — the company's own website, developer portal
> and documentation, the specifications it publishes for public use (OpenAPI, AsyncAPI, JSON Schema,
> `apis.json`, `llms.txt` and similar), its public repositories, and its public status, pricing and
> changelog pages. **Nothing here is obtained by breaching a system, defeating an access control, or
> using credentials of any kind.**
>
> **The rating is an independent assessment.** The Kin Score and Agent Readiness rating are
> independently calculated scores of a company's *public* API artifacts, produced by API Evangelist
> against a published rubric. They are not certifications, endorsements, security assessments, or
> audits, and they score published artifacts — not the quality, safety, or security of the software.
>
> **Corrections, re-scores, and removal are free.** No partnership, contract, or purchase is
> required, and you do not need to justify the request.
>
> - **Something wrong?** Open an issue on this repository, or email
>   [info@apievangelist.com](mailto:info@apievangelist.com).
> - **Published something new?** Ask for a re-score and we will re-run the rating.
> - **Want the listing taken down?** Say so and we will honor it. The profile is reduced to your
>   company name, a factual description, and a link to your own site, and the company is recorded as
>   **unrated** — never scored zero for having asked.
>
> **Response times.** Acknowledgement within **one business day**; removal or restriction within
> **two business days**; corrections and re-scores within **five business days**.
>
> **Not from the company, and here with a question?** You are welcome here — we would rather be the
> front line and point you the right way than have a good report go nowhere. What this repository
> can answer is narrow, though, so it is worth knowing who you are actually looking for:
>
> - **A question about how the API works, an account, billing, or a bug in the service** — that is
>   the company's own support, not us. We profile this API; we do not operate it and cannot see
>   your account.
> - **A bug in an open-source project we only catalog** — file it on that project's own repository.
>   This has happened with a real and correct bug report that reached us instead of the people who
>   could fix it, which helped nobody.
> - **Anything about this listing itself** — the description, the tags, the rating, a missing or
>   wrong artifact — is ours. Open an issue here.
> - **Not sure, or something general about API Evangelist or APIs.io** — open an issue on the
>   [APIs.io Inbox](https://github.com/api-search/inbox) and we will route it.
>
> **This repository contains no software, and we will never ask you to download anything.** There is
> no build, release, installer, or binary here — only text and machine-readable API descriptions, so
> there is nothing here that can be "corrupt" or need "repairing". Any issue, comment, or email
> claiming otherwise and offering a download link is not from us and is hostile. Do not follow the
> link; it is a lure. Report it to GitHub and, if you like, tell us at
> [info@apievangelist.com](mailto:info@apievangelist.com) so we can take it down.
>
> **On a security or compliance team?** Email
> [info@apievangelist.com](mailto:info@apievangelist.com) with *security* in the subject line and
> you will get a person, not a form. We will tell you exactly which public URLs this profile was
> built from so your team can see the same surface we did, and we will take the listing down on
> request while you work through it.
>
> Full detail: **[Where this data comes from](https://apievangelist.com/about/where-our-data-comes-from)**
<!-- API-EVANGELIST-PROVENANCE:END -->

CycleCalcs publishes a read-only positional-astronomy engine as both a REST API and a hosted MCP server over the same core: sun and moon rise/set and twilight, moon phases and libration, planet positions and a visibility board, eclipses with per-observer local circumstances, seasons, apsides, lunar nodes, retrograde stations, conjunctions and angular separation, sidereal time, the equation of time, Jupiter's Galilean moons, sky quality and dark-sky windows, place lookup, and a one-call whole-sky snapshot. It returns the named answer and the numbers behind it rather than raw ephemeris, and every response states its frame, epoch, time scale and refraction model. Computed live with the MIT-licensed Astronomy Engine, arcminute class for the Sun, Moon and planets from 1700 to 2200. Twenty-nine GET endpoints, JSON/CSV/TXT, RFC 9457 problem documents, open CORS, and a free tier that needs no key, no signup and no card; paid volume tiers sell through RapidAPI. Pure astronomy — no astrology and no claims that sky events affect people or Earth.

**Areas:** Astronomy · Space · Science · Ephemeris · Sun · Moon · Planets · Eclipses · Time · Calendar · Geolocation · MCP

## CycleCalcs on APIs.io

Everything profiled for CycleCalcs is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/cyclecalcs/](https://apis.io/providers/cyclecalcs/)** — or go straight to one of the APIs or properties below.

### APIs (30)

- [CycleCalcs MCP Server](https://apis.io/apis/cyclecalcs/cyclecalcs-mcp-server/) — Hosted stateless Streamable HTTP MCP server exposing 11 astronomy tools backed by the v2 REST endpoints. Tool calls work without a key up to 50 a day per…
- [CycleCalcs Apsides API](https://apis.io/apis/cyclecalcs/cyclecalcs-apsides-api/) — The Apsides API from CycleCalcs — 1 operation(s) for apsides.
- [CycleCalcs Attribution API](https://apis.io/apis/cyclecalcs/cyclecalcs-attribution-api/) — The Attribution API from CycleCalcs — 1 operation(s) for attribution.
- [CycleCalcs Conjunctions API](https://apis.io/apis/cyclecalcs/cyclecalcs-conjunctions-api/) — The Conjunctions API from CycleCalcs — 1 operation(s) for conjunctions.
- [CycleCalcs Conventions API](https://apis.io/apis/cyclecalcs/cyclecalcs-conventions-api/) — The Conventions API from CycleCalcs — 1 operation(s) for conventions.
- [CycleCalcs Astronomy API](https://apis.io/apis/cyclecalcs/cyclecalcs-cyclecalcs-astronomy-api-api/) — The CycleCalcs Astronomy API API from CycleCalcs — 1 operation(s) for cyclecalcs astronomy api.
- [CycleCalcs Cycles API](https://apis.io/apis/cyclecalcs/cyclecalcs-cycles-api/) — The Cycles API from CycleCalcs — 1 operation(s) for cycles.
- [CycleCalcs Dark Window API](https://apis.io/apis/cyclecalcs/cyclecalcs-dark-window-api/) — The Dark Window API from CycleCalcs — 1 operation(s) for dark window.
- [CycleCalcs Eclipses API](https://apis.io/apis/cyclecalcs/cyclecalcs-eclipses-api/) — The Eclipses API from CycleCalcs — 1 operation(s) for eclipses.
- [CycleCalcs Enums API](https://apis.io/apis/cyclecalcs/cyclecalcs-enums-api/) — The Enums API from CycleCalcs — 1 operation(s) for enums.
- [CycleCalcs Equation Of Time API](https://apis.io/apis/cyclecalcs/cyclecalcs-equation-of-time-api/) — The Equation Of Time API from CycleCalcs — 1 operation(s) for equation of time.
- [CycleCalcs Jupiter Moons API](https://apis.io/apis/cyclecalcs/cyclecalcs-jupiter-moons-api/) — The Jupiter Moons API from CycleCalcs — 1 operation(s) for jupiter moons.
- [CycleCalcs Libration API](https://apis.io/apis/cyclecalcs/cyclecalcs-libration-api/) — The Libration API from CycleCalcs — 1 operation(s) for libration.
- [CycleCalcs Moon API](https://apis.io/apis/cyclecalcs/cyclecalcs-moon-api/) — The Moon API from CycleCalcs — 1 operation(s) for moon.
- [CycleCalcs Moon Nodes API](https://apis.io/apis/cyclecalcs/cyclecalcs-moon-nodes-api/) — The Moon Nodes API from CycleCalcs — 1 operation(s) for moon nodes.
- [CycleCalcs Phases API](https://apis.io/apis/cyclecalcs/cyclecalcs-phases-api/) — The Phases API from CycleCalcs — 1 operation(s) for phases.
- [CycleCalcs Places API](https://apis.io/apis/cyclecalcs/cyclecalcs-places-api/) — The Places API from CycleCalcs — 1 operation(s) for places.
- [CycleCalcs Planet Board API](https://apis.io/apis/cyclecalcs/cyclecalcs-planet-board-api/) — The Planet Board API from CycleCalcs — 1 operation(s) for planet board.
- [CycleCalcs Planet Events API](https://apis.io/apis/cyclecalcs/cyclecalcs-planet-events-api/) — The Planet Events API from CycleCalcs — 1 operation(s) for planet events.
- [CycleCalcs Positions API](https://apis.io/apis/cyclecalcs/cyclecalcs-positions-api/) — The Positions API from CycleCalcs — 1 operation(s) for positions.
- [CycleCalcs Retrogrades API](https://apis.io/apis/cyclecalcs/cyclecalcs-retrogrades-api/) — The Retrogrades API from CycleCalcs — 1 operation(s) for retrogrades.
- [CycleCalcs Rise Set API](https://apis.io/apis/cyclecalcs/cyclecalcs-rise-set-api/) — The Rise Set API from CycleCalcs — 1 operation(s) for rise set.
- [CycleCalcs Seasons API](https://apis.io/apis/cyclecalcs/cyclecalcs-seasons-api/) — The Seasons API from CycleCalcs — 1 operation(s) for seasons.
- [CycleCalcs Separation API](https://apis.io/apis/cyclecalcs/cyclecalcs-separation-api/) — The Separation API from CycleCalcs — 1 operation(s) for separation.
- [CycleCalcs Sidereal Time API](https://apis.io/apis/cyclecalcs/cyclecalcs-sidereal-time-api/) — The Sidereal Time API from CycleCalcs — 1 operation(s) for sidereal time.
- [CycleCalcs Sky Quality API](https://apis.io/apis/cyclecalcs/cyclecalcs-sky-quality-api/) — The Sky Quality API from CycleCalcs — 1 operation(s) for sky quality.
- [CycleCalcs Sun API](https://apis.io/apis/cyclecalcs/cyclecalcs-sun-api/) — The Sun API from CycleCalcs — 1 operation(s) for sun.
- [CycleCalcs Time API](https://apis.io/apis/cyclecalcs/cyclecalcs-time-api/) — The Time API from CycleCalcs — 1 operation(s) for time.
- [CycleCalcs Today API](https://apis.io/apis/cyclecalcs/cyclecalcs-today-api/) — The Today API from CycleCalcs — 1 operation(s) for today.
- [CycleCalcs Twilight API](https://apis.io/apis/cyclecalcs/cyclecalcs-twilight-api/) — The Twilight API from CycleCalcs — 1 operation(s) for twilight.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### Arazzo workflows (3)

Multi-step workflows that chain operations into a business task.

- [Is the next eclipse visible from here](https://apis.io/arazzos/cyclecalcs/cyclecalcs-eclipse-visibility/)
- [Build a sun and moon calendar for a location](https://apis.io/arazzos/cyclecalcs/cyclecalcs-sun-moon-calendar/)
- [Tonight's sky for a place](https://apis.io/arazzos/cyclecalcs/cyclecalcs-tonights-sky/)

#### MCP servers (1)

Model Context Protocol servers that expose the API to agents.

- [CycleCalcs Astronomy](https://apis.io/servers/cyclecalcs/mcp/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Cyclecalcs Agentic Access](https://apis.io/agentic-access/cyclecalcs/cyclecalcs-agentic-access/)

#### JSON Schema (1)

The data models the API reads and writes.

- [Envelope](https://apis.io/schemas/cyclecalcs/cyclecalcs-envelope/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Cyclecalcs Context](https://apis.io/jsonld/cyclecalcs/cyclecalcs-context/)

#### Vocabulary (1)

The provider's domain terms, defined.

- [Cyclecalcs Vocabulary](https://apis.io/vocabularies/cyclecalcs/cyclecalcs-vocabulary/)

#### Examples (12)

Example requests and responses.

- [Cyclecalcs V2 Cycles Example](https://apis.io/examples/cyclecalcs/cyclecalcs-v2-cycles-example/)
- [Cyclecalcs V2 Dark Window Example](https://apis.io/examples/cyclecalcs/cyclecalcs-v2-dark-window-example/)
- [Cyclecalcs V2 Eclipses Example](https://apis.io/examples/cyclecalcs/cyclecalcs-v2-eclipses-example/)
- [Cyclecalcs V2 Moon Example](https://apis.io/examples/cyclecalcs/cyclecalcs-v2-moon-example/)
- [Cyclecalcs V2 Phases Example](https://apis.io/examples/cyclecalcs/cyclecalcs-v2-phases-example/)
- [Cyclecalcs V2 Places Example](https://apis.io/examples/cyclecalcs/cyclecalcs-v2-places-example/)
- [Cyclecalcs V2 Planet Board Example](https://apis.io/examples/cyclecalcs/cyclecalcs-v2-planet-board-example/)
- [Cyclecalcs V2 Planet Events Example](https://apis.io/examples/cyclecalcs/cyclecalcs-v2-planet-events-example/)
- [Cyclecalcs V2 Positions Example](https://apis.io/examples/cyclecalcs/cyclecalcs-v2-positions-example/)
- [Cyclecalcs V2 Rise Set Example](https://apis.io/examples/cyclecalcs/cyclecalcs-v2-rise-set-example/)
- [Cyclecalcs V2 Sun Example](https://apis.io/examples/cyclecalcs/cyclecalcs-v2-sun-example/)
- [Cyclecalcs V2 Today Example](https://apis.io/examples/cyclecalcs/cyclecalcs-v2-today-example/)

#### Collections (30)

Postman and Open Collection request collections.

- [CycleCalcs Astronomy Apsides API](https://apis.io/collections/cyclecalcs/open-cyclecalcs-apsides-api/)
- [CycleCalcs Astronomy Attribution API](https://apis.io/collections/cyclecalcs/open-cyclecalcs-attribution-api/)
- [CycleCalcs Astronomy Conjunctions API](https://apis.io/collections/cyclecalcs/open-cyclecalcs-conjunctions-api/)
- [CycleCalcs Astronomy Conventions API](https://apis.io/collections/cyclecalcs/open-cyclecalcs-conventions-api/)
- [CycleCalcs Astronomy CycleCalcs Astronomy API API](https://apis.io/collections/cyclecalcs/open-cyclecalcs-cyclecalcs-astronomy-api-api/)
- [CycleCalcs Astronomy Cycles API](https://apis.io/collections/cyclecalcs/open-cyclecalcs-cycles-api/)
- [CycleCalcs Astronomy Dark Window API](https://apis.io/collections/cyclecalcs/open-cyclecalcs-dark-window-api/)
- [CycleCalcs Astronomy Eclipses API](https://apis.io/collections/cyclecalcs/open-cyclecalcs-eclipses-api/)
- [CycleCalcs Astronomy Enums API](https://apis.io/collections/cyclecalcs/open-cyclecalcs-enums-api/)
- [CycleCalcs Astronomy Equation Of Time API](https://apis.io/collections/cyclecalcs/open-cyclecalcs-equation-of-time-api/)
- [CycleCalcs Astronomy Jupiter Moons API](https://apis.io/collections/cyclecalcs/open-cyclecalcs-jupiter-moons-api/)
- [CycleCalcs Astronomy Libration API](https://apis.io/collections/cyclecalcs/open-cyclecalcs-libration-api/)
- [CycleCalcs Astronomy Moon API](https://apis.io/collections/cyclecalcs/open-cyclecalcs-moon-api/)
- [CycleCalcs Astronomy Moon Nodes API](https://apis.io/collections/cyclecalcs/open-cyclecalcs-moon-nodes-api/)
- [CycleCalcs Astronomy Phases API](https://apis.io/collections/cyclecalcs/open-cyclecalcs-phases-api/)
- [CycleCalcs Astronomy Places API](https://apis.io/collections/cyclecalcs/open-cyclecalcs-places-api/)
- [CycleCalcs Astronomy Planet Board API](https://apis.io/collections/cyclecalcs/open-cyclecalcs-planet-board-api/)
- [CycleCalcs Astronomy Planet Events API](https://apis.io/collections/cyclecalcs/open-cyclecalcs-planet-events-api/)
- [CycleCalcs Astronomy Positions API](https://apis.io/collections/cyclecalcs/open-cyclecalcs-positions-api/)
- [CycleCalcs Astronomy Retrogrades API](https://apis.io/collections/cyclecalcs/open-cyclecalcs-retrogrades-api/)
- [CycleCalcs Astronomy Rise Set API](https://apis.io/collections/cyclecalcs/open-cyclecalcs-rise-set-api/)
- [CycleCalcs Astronomy Seasons API](https://apis.io/collections/cyclecalcs/open-cyclecalcs-seasons-api/)
- [CycleCalcs Astronomy Separation API](https://apis.io/collections/cyclecalcs/open-cyclecalcs-separation-api/)
- [CycleCalcs Astronomy Sidereal Time API](https://apis.io/collections/cyclecalcs/open-cyclecalcs-sidereal-time-api/)
- [CycleCalcs Astronomy Sky Quality API](https://apis.io/collections/cyclecalcs/open-cyclecalcs-sky-quality-api/)
- …and 5 more published on APIs.io

#### Overlays (1)

OpenAPI overlays, including conversational phrasing for each operation.

- [Cyclecalcs Astronomy Overlay](https://apis.io/overlays/cyclecalcs/cyclecalcs-astronomy-overlay/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [CycleCalcs API Rules](https://apis.io/rules/cyclecalcs/cyclecalcs-rules/)

#### Security (2)

Authentication, trust centre, and vulnerability disclosure.

- [Cyclecalcs Authentication](https://apis.io/security/cyclecalcs/cyclecalcs-authentication/)
- [Cyclecalcs Domain Security](https://apis.io/security/cyclecalcs/cyclecalcs-domain-security/)

#### Plans and pricing (2)

Published plans, tiers and prices.

- [Cyclecalcs Plans](https://apis.io/plans/cyclecalcs/cyclecalcs-plans/)
- [Cyclecalcs Plans Pricing](https://apis.io/plans/cyclecalcs/cyclecalcs-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [Cyclecalcs Rate Limits](https://apis.io/rate-limits/cyclecalcs/cyclecalcs-rate-limits/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://www.cyclecalcs.com/)
- [Documentation](https://www.cyclecalcs.com/api/reference.html)
- [Getting started](https://www.cyclecalcs.com/api.html)
- [API reference](https://www.cyclecalcs.com/api/reference.html)
- [Pricing](https://rapidapi.com/info-8KZIhinZ9/api/cyclecalcs-astronomy-api3)
- [Sign up](https://rapidapi.com/info-8KZIhinZ9/api/cyclecalcs-astronomy-api3)
- [Support](https://www.cyclecalcs.com/about.html)
- [Terms of service](https://www.cyclecalcs.com/api/terms.html)
- [Privacy policy](https://www.cyclecalcs.com/privacy.html)
- [Status](https://stats.uptimerobot.com/b2ue50rVZI)

## API Evangelist rating

**Kin Score 67.1** — exemplar · rubric 0.25.0 · scored 2026-10-23

| Facet | Score |
|---|---|
| Discoverability | 85.0 |
| Contract quality | 65.6 |
| Contract governance | 47.0 |
| Operational transparency | 71.1 |
| Developer ergonomics | 63.7 |
| Access clarity | 65.8 |

**Agent readiness 49.4** — agent-native

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | na |
| MCP Server | verified |
| Auth Clarity | bearer (partial credit) |
| Idempotency | na |
| Error Semantics | verified |
| OpenAPI Examples | verified |
| Rate Limit Signal | verified |
| Event Surface Described | — |
| Agent Skills | derived (partial credit) |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | na |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | na |
| Operation Distinctiveness | na |

**Regulatory alignment 24.5** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/cyclecalcs/](https://apis.io/providers/cyclecalcs/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for CycleCalcs: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/cyclecalcs/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).

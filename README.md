# Delft University of Technology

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

Delft University of Technology (TU Delft) is the oldest and largest public technical university in the Netherlands and a member of the 4TU.Federation. Its programmable footprint is narrow, and this profile states that plainly rather than padding it. TU Delft operates exactly one public, unauthenticated API: the 4TU.ResearchData repository at data.4tu.nl, which runs on djehuty, open-source repository software written by 4TU.ResearchData and Nikhef. The /v2 surface is deliberately shape-compatible with the Figshare v2 API because that was a requirement of the 2023 migration OFF Figshare — the contract is not Figshare's, and the service runs inside TU Delft's own RIPE netblock (DUNET, 131.180.0.0/16). The other genuinely institution-operated machine-readable surface is a SAML 2.0 identity provider at login.tudelft.nl, published into the SURFconext national federation and onward to eduGAIN. Beyond those two, the picture is retirement and tenancy. The general-purpose institutional API platform at api.tudelft.nl — campus, buildings, courses, schedules, study results, organisation — no longer answers on port 80 or 443, and its documentation host apidoc.tudelft.nl has no DNS record at all. The research information portal at pure.tudelft.nl / research.tudelft.nl is an Elsevier Pure tenancy whose own API documentation canonicalises to api.elsevierpure.com: TU Delft's data, Elsevier's contract. The library discovery layer is an OCLC WorldCat tenancy. No working OAI-PMH endpoint exists on any TU Delft-operated host despite third-party registry entries claiming otherwise. TU Delft publishes no OpenAPI, no llms.txt, no scope vocabulary and no API changelog.

**Areas:** University · Higher Education · Education · Technical University · Research Data · Open Access · Identity Federation · Research Repository · Research Computing · 4TU.Federation · Netherlands · Europe

## Delft University of Technology on APIs.io

Everything profiled for Delft University of Technology is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/tu-delft/](https://apis.io/providers/tu-delft/)** — or go straight to one of the APIs or properties below.

### APIs (6)

- [TU Delft SAML 2.0 Identity Provider (NetID)](https://apis.io/apis/tu-delft/identity-federation/) — TU Delft's SimpleSAMLphp identity provider — the machine-readable half of NetID. It publishes a signed SAML 2.0 EntityDescriptor with an IDPSSODescriptor…
- [Elsevier Pure research portal (TU Delft tenancy)](https://apis.io/apis/tu-delft/pure/) — TU Delft runs an Elsevier Pure current research information system, exposed to the public as the research portal at research.tudelft.nl / pure.tudelft.nl…
- [Delft University of Technology Account API](https://apis.io/apis/tu-delft/tu-delft-account-api/) — Token-authenticated endpoints scoped to a depositor account.
- [Delft University of Technology Collections API](https://apis.io/apis/tu-delft/tu-delft-collections-api/) — Curated groupings of published datasets.
- [Delft University of Technology Datasets API](https://apis.io/apis/tu-delft/tu-delft-datasets-api/) — Published datasets (called "articles" on the Figshare-compatible v2 surface).
- [Delft University of Technology Reference API](https://apis.io/apis/tu-delft/tu-delft-reference-api/) — Controlled vocabularies — licenses, categories and depositing groups.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Delft University of Technology Agentic Access](https://apis.io/agentic-access/tu-delft/tu-delft-agentic-access/)

#### JSON Schema (1)

The data models the API reads and writes.

- [4TU.ResearchData Dataset](https://apis.io/schemas/tu-delft/tu-delft-4tu-dataset/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Tu Delft Context](https://apis.io/jsonld/tu-delft/tu-delft-context/)

#### Examples (1)

Example requests and responses.

- [Delft University of Technology 4Tu Researchdata Examples](https://apis.io/examples/tu-delft/tu-delft-4tu-researchdata-examples/)

#### Governance rules (2)

Spectral rulesets for the provider's contracts.

- [Delft University of Technology — 4tu rules](https://apis.io/rules/tu-delft/tu-delft-4tu-rules/)
- [Delft University of Technology API Rules](https://apis.io/rules/tu-delft/tu-delft-rules/)

#### Security (3)

Authentication, trust centre, and vulnerability disclosure.

- [Delft University of Technology Authentication](https://apis.io/security/tu-delft/tu-delft-authentication/)
- [Delft University of Technology Domain Security](https://apis.io/security/tu-delft/tu-delft-domain-security/)
- [Delft University of Technology Vulnerability Disclosure](https://apis.io/security/tu-delft/tu-delft-vulnerability-disclosure/)

#### OAuth scopes (1)

The permissions the API asks for.

- [Delft University of Technology Scopes](https://apis.io/scopes/tu-delft/tu-delft-scopes/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [Delft University of Technology Plans Pricing](https://apis.io/plans/tu-delft/tu-delft-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [Delft University of Technology Rate Limits](https://apis.io/rate-limits/tu-delft/tu-delft-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [Delft University of Technology Finops](https://apis.io/finops/tu-delft/tu-delft-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://www.tudelft.nl/)
- [Documentation](https://djehuty.4tu.nl/)
- [API reference](https://djehuty.4tu.nl/)
- [Support](https://www.tudelft.nl/en/contact)
- [Blog](https://community.data.4tu.nl/)
- [Terms of service](https://data.4tu.nl/info/about-4turesearchdata/policies-guidelines)
- [Privacy policy](https://www.tudelft.nl/en/privacy-statement)
- [GitHub](https://github.com/4TUResearchData)

## API Evangelist rating

**Kin Score 49.7** — developing · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 76.8 |
| Contract quality | 66.5 |
| Contract governance | 33.3 |
| Operational transparency | 33.3 |
| Developer ergonomics | 35.7 |
| Access clarity | 27.7 |

**Agent readiness 30.8** — agent-ready

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | — |
| Reversibility Documented | na |
| MCP Server | — |
| Auth Clarity | bearer (partial credit) |
| Idempotency | na |
| Error Semantics | verified |
| OpenAPI Examples | verified |
| Rate Limit Signal | derived (partial credit) |
| Event Surface Described | — |
| Agent Skills | — |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | na |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | — |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |

**Regulatory alignment 48.0** — Education & Research

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/tu-delft/](https://apis.io/providers/tu-delft/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Delft University of Technology: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/tu-delft/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).

# Payments Canada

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

Payments Canada (formerly the Canadian Payments Association) is the public-purpose organization created by federal statute (the Canadian Payments Act) that owns and operates Canada's core national payment clearing and settlement infrastructure, under the oversight of the Bank of Canada and the Minister of Finance. Its members are Canada's financial institutions. It operates Lynx (the high-value, ISO 20022 real-time gross settlement system that replaced LVTS), the Automated Clearing Settlement System (ACSS, Canada's retail batch/ACH rail), and is building the Real-Time Rail (RTR) — a 24/7/365 irrevocable faster-payments system fully based on the ISO 20022 messaging standard. Payments Canada is payments infrastructure, distinct from Canada's Consumer-Driven Banking (open banking) framework, which is legislated but not yet operational and overseen by the FCAC. It runs a real, publicly registerable API developer portal (developer.payments.ca, launched February 19, 2020) exposing member/registered-user sandbox and data-extract APIs — including downloadable RTR sandbox OpenAPI specifications — secured with OAuth2 client-credentials (Consumer Key/Secret via Apigee); production access is license/agreement gated.

**Areas:** Financial Services · Payments · Canada · Payment Infrastructure · Clearing and Settlement · Real-Time Rail · ISO 20022 · Lynx · Crown Corporation · Faster Payments

## Payments Canada on APIs.io

Everything profiled for Payments Canada is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/payments-canada/](https://apis.io/providers/payments-canada/)** — or go straight to one of the APIs or properties below.

### APIs (12)

- [Lynx Sandbox API](https://apis.io/apis/payments-canada/lynx-sandbox-api/) — Sandbox APIs giving members access to test-data interactions with Lynx, Canada's high-value ISO 20022 real-time gross settlement system. Access is…
- [ACSS API](https://apis.io/apis/payments-canada/acss-api/) — APIs for the Automated Clearing Settlement System (ACSS), Canada's retail batch/ACH clearing rail. Access is member-gated via the developer portal.
- [Payments Canada application level heartbeat API](https://apis.io/apis/payments-canada/payments-canada-application-level-heartbeat-api/) — The application level heartbeat API from Payments Canada — 1 operation(s) for application level heartbeat.
- [Payments Canada Ccin Extract Resource API](https://apis.io/apis/payments-canada/payments-canada-ccin-extract-resource-api/) — Ccin Extract Resource
- [Payments Canada Fif Branches Resource API](https://apis.io/apis/payments-canada/payments-canada-fif-branches-resource-api/) — Fif Branches Resource
- [Payments Canada Fif Extracts Resource API](https://apis.io/apis/payments-canada/payments-canada-fif-extracts-resource-api/) — Fif Extracts Resource
- [Payments Canada Interest Report API](https://apis.io/apis/payments-canada/payments-canada-interest-report-api/) — The Interest Report API from Payments Canada — 1 operation(s) for interest report.
- [Payments Canada Master Extract Resource API](https://apis.io/apis/payments-canada/payments-canada-master-extract-resource-api/) — Master Extract Resource
- [Payments Canada Report API](https://apis.io/apis/payments-canada/payments-canada-report-api/) — The report API from Payments Canada — 1 operation(s) for report.
- [Payments Canada single credit transfer API](https://apis.io/apis/payments-canada/payments-canada-single-credit-transfer-api/) — The single credit transfer API from Payments Canada — 1 operation(s) for single credit transfer.
- [Payments Canada single credit transfer status enquiry API](https://apis.io/apis/payments-canada/payments-canada-single-credit-transfer-status-enquiry-api/) — The single credit transfer status enquiry API from Payments Canada — 1 operation(s) for single credit transfer status enquiry.
- [Payments Canada Update Extract Resource API](https://apis.io/apis/payments-canada/payments-canada-update-extract-resource-api/) — Update Extract Resource

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### MCP servers (1)

Model Context Protocol servers that expose the API to agents.

- [payments-canada](https://apis.io/servers/payments-canada/payments-canada/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Payments Canada Agentic Access](https://apis.io/agentic-access/payments-canada/payments-canada-agentic-access/)

#### JSON Schema (13)

The data models the API reads and writes.

- [AdmiResponse](https://apis.io/schemas/payments-canada/payments-canada-admi-response/)
- [BalanceRequest](https://apis.io/schemas/payments-canada/payments-canada-balance-request/)
- [BalanceResponse](https://apis.io/schemas/payments-canada/payments-canada-balance-response/)
- [InterestRequest](https://apis.io/schemas/payments-canada/payments-canada-interest-request/)
- [InterestResponse](https://apis.io/schemas/payments-canada/payments-canada-interest-response/)
- [Master Extract Record](https://apis.io/schemas/payments-canada/payments-canada-master-extract-record/)
- [MasterRecord](https://apis.io/schemas/payments-canada/payments-canada-master-record/)
- [PacsResponse](https://apis.io/schemas/payments-canada/payments-canada-pacs-response/)
- [ReceiveHeartbeat](https://apis.io/schemas/payments-canada/payments-canada-receive-heartbeat/)
- [SendPayment](https://apis.io/schemas/payments-canada/payments-canada-send-payment/)
- [SendStatusEnquiry](https://apis.io/schemas/payments-canada/payments-canada-send-status-enquiry/)
- [Update Extract Record](https://apis.io/schemas/payments-canada/payments-canada-update-extract-record/)
- [UpdatesRecord](https://apis.io/schemas/payments-canada/payments-canada-updates-record/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Payments Canada Context](https://apis.io/jsonld/payments-canada/payments-canada-context/)

#### Collections (8)

Postman and Open Collection request collections.

- [CCIN Output API](https://apis.io/collections/payments-canada/open-ccin-extracts-api/)
- [CCIN Output API](https://apis.io/collections/payments-canada/open-ccin-lookup-api/)
- [FIF Output API](https://apis.io/collections/payments-canada/open-fif-branch-api/)
- [FIF Output API](https://apis.io/collections/payments-canada/open-fif-extracts-api/)
- [Payment Capacity Balance Report](https://apis.io/collections/payments-canada/open-rtr-balance-report-api/)
- [Inbound Exchange Heartbeat API](https://apis.io/collections/payments-canada/open-rtr-inbound-csp-heartbeat-api/)
- [Inbound Participant Payment API](https://apis.io/collections/payments-canada/open-rtr-inbound-participant-payment-api/)
- [Interest Report](https://apis.io/collections/payments-canada/open-rtr-interest-report-api/)

#### Overlays (8)

OpenAPI overlays, including conversational phrasing for each operation.

- [Ccin Extracts Api Overlay](https://apis.io/overlays/payments-canada/ccin-extracts-api-overlay/)
- [Ccin Lookup Api Overlay](https://apis.io/overlays/payments-canada/ccin-lookup-api-overlay/)
- [Fif Branch Api Overlay](https://apis.io/overlays/payments-canada/fif-branch-api-overlay/)
- [Fif Extracts Api Overlay](https://apis.io/overlays/payments-canada/fif-extracts-api-overlay/)
- [Rtr Balance Report Api Overlay](https://apis.io/overlays/payments-canada/rtr-balance-report-api-overlay/)
- [Rtr Inbound Csp Heartbeat Api Overlay](https://apis.io/overlays/payments-canada/rtr-inbound-csp-heartbeat-api-overlay/)
- [Rtr Inbound Participant Payment Api Overlay](https://apis.io/overlays/payments-canada/rtr-inbound-participant-payment-api-overlay/)
- [Rtr Interest Report Api Overlay](https://apis.io/overlays/payments-canada/rtr-interest-report-api-overlay/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [Payments Canada API Rules](https://apis.io/rules/payments-canada/payments-canada-rules/)

#### Security (2)

Authentication, trust centre, and vulnerability disclosure.

- [Payments Canada Authentication](https://apis.io/security/payments-canada/payments-canada-authentication/)
- [Payments Canada Domain Security](https://apis.io/security/payments-canada/payments-canada-domain-security/)

#### OAuth scopes (1)

The permissions the API asks for.

- [Payments Canada Scopes](https://apis.io/scopes/payments-canada/payments-canada-scopes/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://www.payments.ca/)
- [Documentation](https://developer.payments.ca/apis)
- [Getting started](https://developer.payments.ca/getting-started)
- [Support](https://developer.payments.ca/content/contact-us)
- [Terms of service](https://developer.payments.ca/legal)
- [Privacy policy](https://developer.payments.ca/legal)
- [GitHub](https://github.com/paymentscanada)

## API Evangelist rating

**Kin Score 45.1** — developing · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 69.6 |
| Contract quality | 49.3 |
| Contract governance | 31.8 |
| Operational transparency | 4.8 |
| Developer ergonomics | 68.5 |
| Access clarity | 31.9 |

**Agent readiness 30.8** — agent-ready

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | — |
| MCP Server | — |
| Auth Clarity | negotiable (partial credit) |
| Idempotency | — |
| Error Semantics | verified |
| OpenAPI Examples | partial |
| Rate Limit Signal | — |
| Event Surface Described | — |
| Agent Skills | derived (partial credit) |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | partial |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |

**Regulatory alignment 33.0** — Payments

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/payments-canada/](https://apis.io/providers/payments-canada/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Payments Canada: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/payments-canada/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).

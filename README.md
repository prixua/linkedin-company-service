# LinkedIn Company Service — API Access Request

## Overview

This document describes the purpose, architecture, and data-handling practices of the **LinkedIn Company Service** — an internal microservice built to support a talent market intelligence platform focused on the **Latin American technology sector**.

The service integrates with the LinkedIn REST API to fetch and process publicly available company data and organization posts, enabling our internal team to track technology hiring trends across LATAM. It is **not** a public-facing product — all data served remains within our internal infrastructure.

---

## Why We Need LinkedIn API Access

### The Problem We Are Solving

The Latin American tech ecosystem is one of the fastest-growing in the world, yet talent intelligence tools specifically covering this region remain scarce and fragmented. Our platform centralizes company activity signals — particularly around Java, remote work, and LATAM-specific opportunities — to help our internal team make data-informed decisions about the market.

### Concrete Use Case

Our service monitors posts from technology companies that explicitly mention topics such as:

- **Java** (technology stack signal — identifies backend/enterprise-oriented companies)
- **Remote** (signals distributed-work adoption, which is key for LATAM talent retention)
- **LATAM** (geographic signal — confirms regional relevance)

This allows our team to identify which companies are actively investing in the LATAM tech ecosystem and align our outreach accordingly. The audience served is strictly internal — no end-user ever sees raw LinkedIn data.

---

## Scopes Requested

| Scope | Purpose |
|---|---|
| `r_organization_social` | Read publicly available company profiles and posts |

We are explicitly **not** requesting:
- Access to member data
- Messaging or write permissions
- Ad account data
- Any scope beyond what is listed above

Our principle is **minimum necessary access**. If a piece of data is not used, we do not request the permission to access it.

---

## Data Minimization

We apply strict field-level filtering. From LinkedIn's `Organization` entity, we map only:

| LinkedIn Field | Internal Field | Justification |
|---|---|---|
| `id` | `id` | Entity identifier |
| `localizedName` | `name` | Display purposes |
| `vanityName` | `vanityName` | URL resolution |
| `localizedDescription` | `description` | Company context |
| `logoV2` | `logoUrl` | Visual identification |
| `staffCountRange` | `staffCountRange` | Company size signal |
| `websiteUrl` | `website` | Reference link |

From `Post` entities, we map only: `id`, `commentary`, `publishedAt`, `author`. We derive `postUrl` locally from the post URN — no additional API calls needed.

**We do not store, process, or forward any other fields.** Unmapped fields are discarded at deserialization.

---

## Caching Strategy — Proof of Responsible API Consumption

We have built aggressive caching into the architecture from day one — not as an afterthought, but as a design principle. Our goal is to call the LinkedIn API as infrequently as possible.

This architecture means that **in a typical workday, a single company generates at most ~96 API calls** (one per 5-minute window across 8 hours) — far below any reasonable quota.

---

## Rate Limit Compliance

We have implemented a hard daily call counter per registered LinkedIn app client ID:

- **Limit enforced:** 100 calls/day (free tier budget).
- When the daily budget is exhausted, our service returns HTTP `429` with a `Retry-After` header to all internal consumers — it **never** retries against the LinkedIn API in an attempt to bypass limits.

We do not attempt to work around quotas by rotating app credentials, using multiple apps, or any other circumvention strategy. Our usage stays within a single registered application.

---

## Security & Data Privacy

### Credential Handling

- `CLIENT_ID` and `CLIENT_SECRET` are stored exclusively in environment variables — never in source code, configuration files committed to version control, or logs.
- Access tokens are stored **encrypted at rest** (AES-256).
- Token values are **never logged** at any level.

### Transport Security

- All LinkedIn API calls are made over HTTPS. There is no HTTP fallback.
- The `redirect_uri` used in the OAuth 2.0 Authorization Code flow is validated against a hardcoded allowlist before initiating the flow.

### Internal Authentication

- All internal endpoints (e.g., `/api/v1/companies/{id}`) require a valid JWT or internal API key.
- LinkedIn data is **never publicly exposed**. There is no unauthenticated route that touches or proxies LinkedIn data.

## What We Are Not Doing

We want to be explicit about what this service is **not** built for:

| Anti-pattern | Our Stance |
|---|---|
| Scraping member profiles | Not in scope, not implemented, no permissions requested |
| Bulk data harvesting | Posts fetched on-demand with explicit keyword filters, not batch-crawled |
| Data resale | Data stays within our internal systems. Never sold or shared with third parties |
| Competitive intelligence product | This is an internal operational tool, not a market product |
| Circumventing rate limits | Hard counter enforced server-side; no multi-app rotation |
| Storing data beyond operational need | TTL-based cache; no long-term data lake of LinkedIn content |

---

## Our Commitment to LinkedIn's Platform Policies

We have reviewed the [LinkedIn API Terms of Use](https://legal.linkedin.com/api-terms-of-use) and the [LinkedIn Developer Program Agreement](https://developer.linkedin.com/legal/api-terms-of-use). This service is designed from the ground up to comply with both:

1. **We only access data the member or organization has made public.**
2. **We do not store personally identifiable information from member profiles.**
3. **We do not use LinkedIn data to build a competing product.**
4. **We respect all rate limits and do not attempt to circumvent them.**
5. **We handle tokens securely and do not share credentials.**
6. **We support token revocation and re-authentication flows.**

We welcome any audit of our implementation or additional restrictions LinkedIn's team may require.

---

## Contact

For questions about this access request or our data practices, please reach out to:

**Developer:** Elieser Prichua
**GitHub:** [github.com/prixua](https://github.com/prixua)
**Application Registered At:** [LinkedIn Developer Portal](https://www.linkedin.com/developers/apps)

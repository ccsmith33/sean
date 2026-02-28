# Webapp Stack Selection Guide

This guide provides the decision framework the architect uses when selecting the technology stack for a webapp project. Each category includes selection criteria, tradeoffs, and guidance -- without recommending a specific option. The architect records each selection as an ADR with rationale tied to project requirements. (D-011)

---

## Rendering Strategy

Choose the approach to HTML generation and delivery.

### Options

| Strategy | How It Works | Best When |
|----------|-------------|-----------|
| **SPA (Client-Side Rendering)** | Server sends minimal HTML + JS bundle; the browser renders all content | App is behind authentication; SEO is not critical; rich interactivity is primary; offline capability is desired |
| **SSR (Server-Side Rendering)** | Server renders full HTML per request; browser hydrates for interactivity | SEO is critical; fast time-to-first-paint is needed; content is dynamic and personalized |
| **SSG (Static Site Generation)** | HTML is pre-built at build time; served as static files from CDN | Content changes infrequently; maximum performance is needed; content is not personalized; build times are acceptable |
| **Hybrid / ISR** | Mix of SSR, SSG, and CSR per route; meta-framework manages the split | App has both static and dynamic pages; different routes have different rendering needs |

### Selection Criteria

- Does the app need search engine indexing? (Yes -> SSR or SSG; No -> SPA is viable)
- How fresh must the data be? (Real-time -> SSR or SPA; Hourly/Daily -> SSG or ISR)
- What is the target time-to-first-paint? (< 1s -> SSG; < 2.5s -> SSR or ISR; flexible -> SPA)
- Is the app primarily behind authentication? (Yes -> SPA is often simplest)
- What is the team's deployment infrastructure? (Static hosting only -> SSG or SPA; server available -> any)

---

## Frontend Framework

Choose the component framework for building the UI.

### Selection Criteria

| Criterion | What to Evaluate |
|-----------|-----------------|
| **Ecosystem maturity** | Component library availability, meta-framework support, tooling quality, documentation completeness |
| **Performance** | Bundle size baseline, runtime overhead, tree-shaking effectiveness |
| **Learning curve** | Team familiarity, documentation quality, community resources, hiring market |
| **TypeScript support** | First-class vs bolt-on, type inference quality, IDE integration |
| **Meta-framework** | Availability and maturity of SSR/SSG meta-frameworks for the rendering strategy chosen above |
| **Component libraries** | Availability of accessible, customizable component libraries that accelerate development |

### Tradeoffs to Document

- Larger ecosystem (more libraries, more examples) vs smaller but more focused ecosystem (less bloat, simpler mental model)
- Convention-heavy frameworks (faster for teams that follow conventions) vs flexible frameworks (more control, more decisions)
- Stable/mature frameworks (proven in production, extensive tooling) vs newer frameworks (better performance, modern patterns, smaller community)

---

## CSS Approach

Choose the styling methodology.

### Options

| Approach | Characteristics |
|----------|----------------|
| **Utility-first CSS** | Predefined utility classes composed in HTML; rapid prototyping; consistent design tokens; larger HTML but smaller CSS |
| **CSS Modules** | Scoped CSS files per component; familiar CSS syntax; no runtime overhead; naming conventions handled by tooling |
| **CSS-in-JS** | Styles defined in JavaScript; dynamic styling based on props/state; runtime overhead; strong component co-location |
| **Traditional preprocessor** | Sass/Less with BEM or similar convention; familiar to most developers; no tooling dependency; requires naming discipline |

### Selection Criteria

- Is SSR required? (Some CSS-in-JS solutions have SSR complexity; utility-first and CSS Modules are SSR-friendly)
- Is design system consistency critical? (Utility-first frameworks enforce design tokens; other approaches need discipline)
- Is runtime performance critical? (CSS Modules and utility-first have zero runtime overhead; CSS-in-JS has runtime cost)
- What is the team's CSS proficiency? (Utility-first has a learning curve; traditional CSS is universally familiar)

---

## Backend Framework

Choose the server framework for API implementation.

### Selection Criteria

| Criterion | What to Evaluate |
|-----------|-----------------|
| **Language ecosystem** | Package availability for auth, database, validation, email, file storage |
| **Middleware architecture** | How request/response pipelines are composed; middleware reusability |
| **ORM / Database tooling** | Migration support, query builder quality, type safety, raw SQL escape hatch |
| **Auth libraries** | JWT, session, OAuth library maturity and maintenance status |
| **Deployment flexibility** | Serverless compatibility, container size, cold start performance |
| **Type safety** | Static typing support, request/response type validation, API contract enforcement |

### Tradeoffs to Document

- Full-featured frameworks (batteries included: ORM, auth, admin panel) vs minimal frameworks (pick your own libraries, more flexibility, lighter weight)
- Language choice implications: runtime performance, ecosystem size, hiring market, team familiarity
- Serverless-first frameworks (faster cold starts, simpler deployment) vs traditional server frameworks (persistent connections, background jobs, WebSockets)

---

## Database

Choose the primary data store.

### Options

| Type | Characteristics | Best When |
|------|----------------|-----------|
| **Relational (SQL)** | Structured schemas, ACID transactions, complex queries with JOINs, mature migration tooling | Data has clear relationships; transaction integrity is critical; query patterns are complex |
| **Document (NoSQL)** | Flexible schemas, nested data, horizontal scaling, eventual consistency options | Data is semi-structured; access patterns are document-centric; schema evolves frequently |
| **Key-Value** | Simple get/set operations, extreme performance, limited query capability | Caching, session storage, real-time counters; used alongside a primary database |

### Selection Criteria

- How complex are the data relationships? (Many-to-many, deep joins -> relational; nested documents -> document store)
- Is transaction integrity critical? (Financial data, inventory -> relational with ACID)
- How much will the schema change? (Frequently -> document store is more flexible; rarely -> relational is more structured)
- What are the query patterns? (Complex aggregations -> relational; simple lookups by ID -> either)
- Is a managed service available on the target hosting platform? (Evaluate managed options to reduce operational overhead)

### Hackathon Recommendations: Day-of Decision Guide

The database choice is made day-of based on the hackathon prompt. Use this decision tree:

**Does the prompt involve maps, geolocation, or spatial data?**
→ **CARTO** (geospatial platform built on PostGIS/Postgres, free tier via GitHub Education) or Supabase with PostGIS extension

**Is the schema unknown or highly flexible? Will it evolve rapidly without migrations?**
→ **MongoDB Atlas M0** (free 512MB shared cluster; $50 Atlas credit available if needed)

**Is the schema known and relational? Do you need auth built-in to save time?**
→ **Supabase** (free Postgres + auth + auto REST API — saves 4-8 hours on auth implementation)

**Need BaaS (auth + DB + storage + functions) but Supabase is unavailable or unsuitable?**
→ **Appwrite** (free Pro plan via GitHub Education — auth, database, storage, serverless functions, real-time; self-hostable or cloud)

**Already deploying to Azure App Service or using Azure credits?**
→ **Azure Database for PostgreSQL Flexible Server** (uses student credit; keep compute and DB in same cloud)

**Solo demo, no concurrency, absolute simplest setup?**
→ **SQLite on the VM** (zero config, no external service, acceptable for single-user demos)

**Tooling note**: SQLGate is a SQL client/IDE (like TablePlus or DBeaver) for connecting to and inspecting any relational database — it is not a database itself. Available free via GitHub Education.

All options except SQLite-on-VM are hosted externally — no VM database configuration required. Set the connection string as an environment variable (`DATABASE_URL` or `MONGODB_URI`) and the backend connects regardless of which option is chosen.

---

### AI / LLM Integration

If the hackathon app requires AI features (chat, generation, classification, summarization):

**Default: Google Gemini API (free tier)**
- Gemini 2.0 Flash: free, no credit card, 15 RPM, 1M token context window
- Best for: any app needing AI features with zero budget
- SDK: `google-generativeai` (Python) or `@google/generative-ai` (JS/TS)
- Key: obtain from Google AI Studio (aistudio.google.com) in < 5 minutes

**Fallback providers (if Gemini rate limits hit during demo):**
- Anthropic Claude: $5 credit (GitHub Education or free trial)
- OpenAI: $5 credit (free trial)
- xAI Grok: $25 credit (free signup)
- Together AI: up to $100 credit (free signup)

Always abstract LLM calls behind a service layer so providers can be swapped without touching feature code.

---

### Supporting Services (Day-of Decisions)

**Transactional email needed?**
→ **Resend** (3,000 emails/month free, best DX, `resend` SDK for Python/JS) — note: Mailgun is no longer in GitHub Education pack

**File/media storage (uploads, images, documents)?**
→ **Cloudflare R2** (10 GB free, zero egress fees, S3-compatible API) — set up via Cloudflare dashboard, connect with AWS SDK pointed at R2 endpoint

**Caching, sessions, rate limiting, or queues needed?**
→ **Upstash Redis** (256 MB free, 500K commands/month, serverless, setup in < 5 minutes at upstash.com)

**OAuth / social login beyond Supabase/Appwrite built-in?**
→ Use Auth.js (formerly NextAuth) or Lucia for framework-agnostic OAuth handling

---

## Authentication Approach

Choose the authentication and session management strategy.

### Options

| Approach | Characteristics |
|----------|----------------|
| **JWT (stateless)** | Tokens contain claims; no server-side session store needed; works across services; revocation requires extra infrastructure |
| **Server sessions** | Session ID stored in cookie; session data on server; easy revocation; requires session store (memory, Redis, database) |
| **Third-party provider** | Delegate auth to an identity provider; handles OAuth flows, MFA, account recovery; reduces implementation effort; adds external dependency |

### Selection Criteria

- Does the app need to scale across multiple servers without shared state? (JWT avoids session store; sessions need shared store)
- Is immediate session revocation critical? (Sessions are instantly revocable; JWT requires deny-lists or short expiry)
- Does the app need social login (Google, GitHub, etc.)? (Third-party providers simplify OAuth flows)
- How much auth complexity can the team manage? (Third-party providers reduce implementation; self-managed provides more control)
- What token storage approach is appropriate for the client? (HttpOnly cookies for web; Authorization header for APIs)

---

## Hosting

Choose the deployment platform for frontend, backend, and database.

### Selection Criteria

| Criterion | What to Evaluate |
|-----------|-----------------|
| **Frontend hosting** | CDN availability, custom domain support, preview deployments, cache invalidation, build pipeline integration |
| **Backend hosting** | Container support, serverless option, auto-scaling, environment variables, managed services (database, auth, storage) |
| **Database hosting** | Managed service availability, backup and recovery, connection pooling, geographic distribution, pricing model |
| **Cost** | Free tier availability (critical for hackathons), scaling costs, bandwidth costs, storage costs |
| **Developer experience** | Deployment automation, preview environments, log access, monitoring dashboard, CLI tooling |
| **Vendor lock-in** | Proprietary APIs vs standard protocols, data export capability, migration path to alternatives |

---

## Decision Recording

For each category, the architect must:

1. Evaluate the options against the project's specific requirements (from the PRD)
2. Record the selection as an ADR in `artifacts/design/decisions/`
3. Include in the ADR: the decision context, options evaluated, selection made, and rationale tied to specific PRD requirements
4. Assign a D-ID to each selection and log it in `artifacts/context/decision-log.md`

# Technology Stack

**Project:** Sentinel Suite
**Domain:** Enterprise security operations / guard management / emergency management platform
**Researched:** 2026-02-22
**Overall Confidence:** MEDIUM -- all recommendations based on training data (cutoff May 2025). Versions should be verified against npm/official docs before scaffolding. Architectural patterns are HIGH confidence; exact version pins are MEDIUM.

---

## Recommended Stack

### Core Framework

| Technology | Version | Purpose | Why | Confidence |
|------------|---------|---------|-----|------------|
| Next.js | ^15.x | Full-stack framework | Already constrained by PROJECT.md. App Router with Server Components for the dashboard-heavy ops center. API Routes for REST endpoints. Middleware for auth/tenancy. | HIGH |
| TypeScript | ^5.5+ | Type safety | Already constrained. Strict mode non-negotiable for a platform handling CUI-PHYS data. | HIGH |
| React | ^19.x | UI library | Ships with Next.js 15. Server Components reduce client bundle. Concurrent features for real-time ops center updates. | HIGH |
| Node.js | ^20 LTS | Runtime | LTS track for stability. v20 has mature ESM support, Web Crypto API, and native fetch. Docker base image: `node:20-alpine`. | HIGH |
| pnpm | ^9.x | Package manager | Already constrained. Workspace support for monorepo. Strict dependency resolution prevents phantom deps. | HIGH |

**Why Next.js over alternatives:** The project requires SSR for initial load performance, API routes for the REST layer, middleware for per-request tenant resolution, and static generation for documentation/policy pages. Next.js App Router provides all of these in a single framework. Remix was considered but its loader/action pattern is less suited to the real-time ops center surface. SvelteKit and Nuxt are non-starters given the TypeScript/React constraint.

### Database

| Technology | Version | Purpose | Why | Confidence |
|------------|---------|---------|-----|------------|
| PostgreSQL | 16 | Primary data store | Row-level security (RLS) for multi-tenant isolation at the database layer. JSONB for flexible metadata. Full-text search for SDS/document search. Proven at enterprise scale. | HIGH |
| Drizzle ORM | ^0.38+ | Query builder / ORM | TypeScript-native, SQL-close query builder. Supports raw SQL for RLS policies. Schema-as-code with push/migrate. Lighter weight than Prisma with better control over generated SQL. | MEDIUM |
| drizzle-kit | ^0.30+ | Migration tooling | Schema diffing, migration generation, push for dev. Pairs with Drizzle ORM. | MEDIUM |

**Why Drizzle over Prisma:** For this project, Drizzle wins on three counts:

1. **RLS compatibility:** Drizzle generates standard SQL and allows raw SQL escape hatches. PostgreSQL RLS policies must be defined at the database level -- Drizzle's `sql` template literal makes this straightforward. Prisma's query engine abstracts away the connection-level `SET` commands needed to configure RLS context (`app.current_tenant`, `app.current_user_role`).

2. **SQL control:** The command bus architecture requires complex transactional queries (multi-table inserts within a single transaction for polymorphic dispatch events). Drizzle's SQL-close API gives fine-grained control over transaction isolation levels and multi-statement transactions.

3. **Bundle size:** Drizzle has no Rust query engine binary. For Docker Compose self-hosted deployment, this means smaller images and simpler builds. Prisma's binary engine adds ~15MB per target platform.

4. **Air-gap compatibility:** No external binary downloads during `npm install` (Prisma downloads its engine binary on postinstall). Drizzle is pure TypeScript.

**Why not raw pg/node-postgres:** Drizzle provides type-safe query building, schema-as-code migrations, and relational query helpers without sacrificing SQL control. Raw `pg` would require building all of this from scratch.

### Real-Time Layer

| Technology | Version | Purpose | Why | Confidence |
|------------|---------|---------|-----|------------|
| Socket.IO | ^4.x | WebSocket transport | Bidirectional real-time for the ops center: unit position updates, dispatch board mutations, activity timeline events, multi-dispatcher presence. Automatic fallback to long-polling. Room-based pub/sub maps directly to tenant/site scoping. | HIGH |
| Redis | ^7.x | Pub/sub + session store | Socket.IO adapter for multi-process pub/sub. Session store for auth. Cache layer for unit context (server-authoritative, client-mirrored). Sorted sets for activity timeline. | HIGH |
| @socket.io/redis-adapter | ^8.x | Socket.IO scaling | Enables multiple Node.js processes to share WebSocket state. Required for Docker Compose with multiple replicas. | HIGH |

**Why Socket.IO over raw WebSocket / SSE:**

- **SSE is read-only.** The ops center requires bidirectional communication: dispatchers send commands AND receive updates. SSE would require a separate POST channel for commands, adding complexity without benefit.
- **Raw WebSocket** lacks automatic reconnection, room-based routing, acknowledgements, and fallback transport. Socket.IO provides all of these out of the box.
- **Socket.IO rooms** map directly to the tenant/site scoping model: `room:operator:{id}`, `room:site:{id}`, `room:ops-center:{scope}`. A dispatcher's scope filter determines room subscriptions.
- **Presence:** Socket.IO's built-in connection tracking enables the multi-dispatcher collaborative presence requirement without a separate system.
- **Air-gap compatible:** Socket.IO is a pure npm dependency. No external service required -- Redis is self-hosted.

**Why not Ably/Pusher/Liveblocks:** External service dependency violates air-gap readiness. Self-hosted Socket.IO + Redis provides equivalent functionality with full control.

### Authentication & Authorization

| Technology | Version | Purpose | Why | Confidence |
|------------|---------|---------|-----|------------|
| better-auth | ^1.x | Auth framework | Self-hosted auth with built-in support for: email/password, SAML 2.0 SSO, session management, RBAC plugins. No external auth service dependency. Database-backed sessions stored in PostgreSQL. | MEDIUM |
| @simplewebauthn/server | ^10.x | WebAuthn/Passkeys | Future CAC/PIV pathway. WebAuthn is the modern standard for hardware token auth. Not needed for v1 but the auth layer should support it. | LOW |

**Why better-auth over NextAuth/Auth.js:**

- **Self-hosted SSO:** better-auth supports SAML 2.0 federation natively without requiring an external identity provider service. NextAuth's SAML support requires enterprise plugins or external IdP proxies.
- **Database sessions:** Sessions stored in PostgreSQL alongside tenant data, enabling RLS-aware session queries.
- **No vendor dependency:** better-auth is framework-agnostic and runs entirely within the application. No external auth service to manage.
- **Air-gap compatible:** No callback to external OAuth providers required for local credential store operation.

**Why not Keycloak:** Keycloak is a full identity platform (Java, ~500MB Docker image). For v1, the auth requirements (local credentials + SAML federation) don't justify the operational overhead. If AD/LDAP integration (v2) proves complex, Keycloak can be introduced as an identity broker without changing the application's auth integration layer.

**Alternative considered -- Auth.js (NextAuth v5):** Auth.js v5 has improved but still treats self-hosted SAML as a second-class citizen. Its adapter pattern works well for OAuth providers but SAML federation requires significant custom work. If better-auth proves immature at implementation time, Auth.js with a custom SAML adapter is the fallback.

**RBAC implementation:** Application-level RBAC with permissions stored in PostgreSQL. The four-tier hierarchy (Platform > Operator > Subcontractor > Site) is enforced via RLS policies that use session context. Module-level access and field-level visibility are separate permission dimensions.

### Event Bus / Command Bus Architecture

| Technology | Version | Purpose | Why | Confidence |
|------------|---------|---------|-----|------------|
| Custom in-process | N/A | Command bus | TypeScript command registry with typed command/handler pairs. Commands are synchronous within a request -- no message broker needed for the dispatch-execute-fanout cycle. | HIGH |
| Custom in-process | N/A | Event bus | Post-command event emission to subscribers. Synchronous within the same transaction for data consistency (audit log, cross-module record creation). Async for side effects (notifications, WebSocket broadcasts). | HIGH |
| BullMQ | ^5.x | Async job queue | Background jobs: notification delivery (SMTP, Twilio SMS, AWS SNS), report generation, AI narrative processing, data exports. Redis-backed. Retry logic, dead letter queues, rate limiting. | HIGH |
| Redis | ^7.x | Job queue backing store | Shared with Socket.IO. BullMQ uses Redis for job persistence and worker coordination. | HIGH |

**Why in-process event bus over a message broker (RabbitMQ, NATS, Kafka):**

This is the most important architectural decision in the stack. The answer is: **in-process for v1, message broker for v2 if needed.**

1. **Transactional consistency:** A dispatch command must atomically create records across multiple tables (patrol record + dispatch log entry + officer status update + ops center event). This requires a single database transaction. An external message broker introduces eventual consistency, which violates the requirement that a command's fan-out is atomic.

2. **Deployment simplicity:** Docker Compose with PostgreSQL + Redis + Node.js is the target. Adding RabbitMQ or NATS increases operational complexity for a solo developer deployment.

3. **Scale ceiling is high:** Node.js in-process event handling can process thousands of events per second. The ops center serves tens to low hundreds of concurrent dispatchers, not millions of users. The bottleneck will be PostgreSQL write throughput, not event dispatch.

4. **BullMQ for async:** Anything that doesn't need transactional consistency (notifications, AI processing, report generation) goes through BullMQ. This gives retry logic, rate limiting, and worker separation without a full message broker.

5. **Migration path:** If v2 requires cross-service communication (e.g., separate notification service), the in-process event bus interface can be swapped to emit to NATS/RabbitMQ without changing command handlers.

**Pattern:**
```typescript
// Command → Handler → Transaction → Events
const result = await commandBus.execute(new DispatchOfficerCommand({
  officerId: 72,
  callId: 'CAL-2024-0142',
  siteId: 'site-lab-west',
}));
// Inside handler: single PostgreSQL transaction creates dispatch record,
// updates officer status, creates DAR stub, emits events
// After commit: async events fire (WebSocket broadcast, notification dispatch)
```

### Offline / PWA

| Technology | Version | Purpose | Why | Confidence |
|------------|---------|---------|-----|------------|
| Serwist | ^9.x | Service worker toolbox | Fork/successor of Workbox's next-pwa integration. Provides service worker generation, precaching, runtime caching strategies for Next.js App Router. | MEDIUM |
| IndexedDB (via idb) | ^8.x | Client-side storage | Offline data persistence: queued checkpoint scans, draft incident reports, cached post orders. `idb` provides a Promise-based wrapper over raw IndexedDB. | HIGH |
| Background Sync API | Native | Offline queue sync | Queued actions (checkpoint scans, DAR entries) automatically sync when connectivity returns. Fallback: manual sync button for browsers without Background Sync. | HIGH |

**PWA architecture:**

1. **Precache:** Static app shell, post orders for assigned posts, current shift schedule. Precached on login and shift start.
2. **Runtime cache:** Stale-while-revalidate for reference data (facility maps, key inventories). Network-first for ops center data.
3. **Offline queue:** Checkpoint scans, DAR entries, and incident report drafts write to IndexedDB with a `syncStatus: 'pending'` flag. Background Sync API triggers upload when connectivity returns. Conflict resolution: server timestamp wins, client notified of conflicts.
4. **Offline indicators:** Clear UI indication of offline state. Queued item count visible. Manual sync trigger available.

**Why Serwist over next-pwa:** next-pwa is unmaintained (last release 2022). Serwist is its maintained successor with Next.js App Router support. If Serwist proves insufficient, falling back to raw Workbox with a custom Next.js integration is straightforward.

**Why not a native app (Capacitor/React Native):** PROJECT.md explicitly defers native iOS/Android to v3. PWA provides offline capability, push notifications (where supported), and home screen installation without app store distribution -- critical for security guard devices that may be company-managed Android phones with sideloading restrictions.

### Mapping

| Technology | Version | Purpose | Why | Confidence |
|------------|---------|---------|-----|------------|
| Leaflet | ^1.9 | Map rendering | Lightweight (42KB gzipped), no API key required, fully self-hostable. Supports custom tile sources including self-hosted tile servers. Plugin ecosystem for clustering, drawing, routing. | HIGH |
| react-leaflet | ^5.x | React integration | Declarative Leaflet components for React. Wraps Leaflet lifecycle in React component model. | HIGH |
| OpenFreeMap / self-hosted tiles | N/A | Tile source | OpenStreetMap-based tiles served from self-hosted tile server (tileserver-gl) for air-gap compatibility. OpenFreeMap for internet-connected deployments. No API key, no usage limits. | MEDIUM |
| tileserver-gl | ^4.x | Self-hosted tile server | Serves vector and raster tiles from MBTiles files. Docker image available. Air-gap: pre-download MBTiles for deployment region. | MEDIUM |
| GeoJSON | Standard | Geospatial data format | Patrol routes, facility boundaries, zone overlays stored as GeoJSON in PostgreSQL (PostGIS extension). | HIGH |
| PostGIS | ^3.4 | Spatial database extension | Spatial queries: "officers within 500m of incident", geofencing, route containment. PostgreSQL extension -- no additional service. | HIGH |

**Why Leaflet over Mapbox GL JS:**

1. **No API key:** Mapbox GL JS requires a Mapbox access token even for self-hosted tiles (since v2.0's license change). Leaflet is BSD-licensed with no token requirement.
2. **Air-gap:** Leaflet + self-hosted tiles = zero external dependencies. Mapbox GL JS phones home for telemetry and token validation.
3. **Simplicity:** The ops center map needs markers, polylines, and click handlers -- not 3D terrain rendering. Leaflet covers these use cases without the 200KB+ Mapbox GL JS bundle.

**Why not OpenLayers:** OpenLayers is more powerful but significantly more complex. Its API surface is large and documentation is less accessible. Leaflet's plugin ecosystem covers every need (clustering, drawing, heatmaps) with less code.

**Why not Google Maps:** Requires API key, usage-based pricing, and external network access. Incompatible with air-gap readiness.

### AI Integration

| Technology | Version | Purpose | Why | Confidence |
|------------|---------|---------|-----|------------|
| Anthropic SDK | ^0.39+ | AI provider (primary) | Claude for incident report narrative generation. Structured output for consistent formatting. Longer context window handles dispatch logs + officer notes + post orders as context. | MEDIUM |
| OpenAI SDK | ^4.x | AI provider (fallback) | GPT-4o as fallback provider. Customer may prefer OpenAI for compliance reasons. | MEDIUM |
| Vercel AI SDK | ^4.x | AI abstraction layer | Provider-agnostic streaming interface. Supports Anthropic, OpenAI, and local models. Structured output helpers. Streaming for real-time narrative generation preview. | MEDIUM |

**AI architecture for incident reports:**

```
Officer field notes + dispatch context + post order reference
    → Prompt template (org-configurable)
    → AI provider (Anthropic/OpenAI/local)
    → Structured narrative draft
    → Officer review/edit UI
    → Supervisor approval workflow
```

**Why Vercel AI SDK as abstraction:** The platform must support multiple AI providers because:
1. **Air-gap deployments:** Internet-connected deployments use cloud AI (Anthropic/OpenAI). Air-gap deployments need a local model (Ollama). The AI SDK abstracts this.
2. **Customer preference:** DOE labs may mandate a specific provider or require on-premises AI.
3. **Provider switching:** If one provider has an outage or changes pricing, switching is a configuration change, not a code change.

**Why not LangChain:** Overkill for the use case. The AI integration is a single prompt template with structured output, not a multi-step agent chain. LangChain adds significant dependency weight and abstraction complexity for a simple prompt-response pattern. The Vercel AI SDK provides the streaming and structured output features needed without the overhead.

**Local model support (air-gap):**
| Technology | Version | Purpose |
|------------|---------|---------|
| Ollama | N/A | Local model server |
| Llama 3.x or Mistral | N/A | Local model |

Ollama runs as a Docker container alongside the platform. For air-gap deployments, the model weights are pre-downloaded and included in the deployment bundle. The Vercel AI SDK supports Ollama as a provider.

### Field-Level Encryption

| Technology | Version | Purpose | Why | Confidence |
|------------|---------|---------|-----|------------|
| Node.js crypto (native) | Built-in | Encryption primitives | AES-256-GCM for field-level encryption. Native module -- no additional dependency, no external binary. | HIGH |
| Custom encryption layer | N/A | Drizzle column transforms | Transparent encrypt/decrypt on sensitive columns (medical restrictions, disciplinary records, clearance indicators). Implemented as Drizzle column mappers. | HIGH |

**Encryption architecture:**

- **Algorithm:** AES-256-GCM (authenticated encryption with associated data)
- **Key management:** Encryption keys stored outside the database. v1: environment variable / Docker secret. v2: HashiCorp Vault or AWS KMS.
- **Key rotation:** Supports key versioning. Each encrypted value stores a key version identifier. Re-encryption job (BullMQ) processes key rotation in background.
- **Searchable encryption:** Encrypted fields are NOT searchable. If a field needs to be both encrypted and searchable, a blind index (HMAC hash) column enables equality searches without decrypting.
- **Performance:** GCM mode provides both confidentiality and integrity in a single pass. Negligible overhead for the small number of encrypted fields.

**Why not pgcrypto:** pgcrypto puts encryption keys in SQL queries, which means they appear in query logs, `pg_stat_statements`, and error messages. Application-level encryption keeps keys in application memory only.

### UI Component Library

| Technology | Version | Purpose | Why | Confidence |
|------------|---------|---------|-----|------------|
| shadcn/ui | N/A (copy-paste) | Component primitives | Not a dependency -- components are copied into the project. Radix UI primitives with Tailwind CSS styling. Full control over every component. No version lock-in. | HIGH |
| Tailwind CSS | ^4.x | Utility-first CSS | Rapid UI development. Purged in production for minimal CSS bundle. Design tokens via CSS variables for client portal white-labeling. | HIGH |
| Radix UI | ^1.x | Accessible primitives | Underlying primitives for shadcn/ui. WAI-ARIA compliant by default. Focus management, keyboard navigation built in. | HIGH |
| cmdk | ^1.x | Command palette | VS Code-style command palette for the multi-surface command input requirement. Keyboard-first, searchable, categorized commands. | HIGH |
| TanStack Table | ^8.x | Data tables | Headless table library for incident logs, personnel lists, patrol records. Server-side pagination, sorting, filtering. Column visibility controls for field-level permission enforcement. | HIGH |
| Recharts | ^2.x | Charts/dashboards | KPI dashboards, patrol completion rates, incident trends. Composable, responsive. | MEDIUM |
| date-fns | ^4.x | Date manipulation | Timezone-aware date handling (multi-site operations span timezones). Tree-shakeable -- only import what's used. | HIGH |
| Zod | ^3.x | Schema validation | Runtime type validation for API inputs, form data, command arguments. Shares types with Drizzle schema definitions. | HIGH |
| React Hook Form | ^7.x | Form management | Complex multi-step forms (incident reports, investigation case files, emergency plans). Integration with Zod for validation. | HIGH |

**Why shadcn/ui over Ant Design / MUI / Chakra:**

1. **Ownership:** Components live in the codebase. No dependency updates breaking the UI. No version migration projects.
2. **Customization:** Client portal white-labeling requires deep theme customization. shadcn/ui components are plain Tailwind -- swapping colors, typography, and spacing is CSS variable changes.
3. **Bundle size:** Only the components actually used are in the bundle. No tree-shaking concerns.
4. **Air-gap:** No CDN-hosted fonts or icons. Everything is local.

**Why Tailwind v4 over v3:** Tailwind v4 (released early 2025) introduces CSS-first configuration, faster builds via the Oxide engine, and native CSS variable theming -- all beneficial for the white-label client portal requirement. If v4 proves unstable at scaffolding time, v3.4 is the fallback.

### Notifications

| Technology | Version | Purpose | Why | Confidence |
|------------|---------|---------|-----|------------|
| Nodemailer | ^6.x | SMTP email | Self-hosted SMTP relay. No external email service dependency for air-gap. | HIGH |
| Twilio SDK | ^5.x | SMS | SMS notifications for escalations, missed check-ins. External dependency -- gracefully disabled in air-gap mode. | HIGH |
| Web Push (web-push npm) | ^3.x | Push notifications | PWA push notifications for field officers. VAPID-based -- no external push service account required for web push. | HIGH |

**Notification architecture:** BullMQ job queue processes notification dispatch asynchronously. Each notification type (email, SMS, push) has a dedicated queue with independent retry logic and rate limiting. Channel selection is configurable per org/site per notification type.

### Testing

| Technology | Version | Purpose | Why | Confidence |
|------------|---------|---------|-----|------------|
| Vitest | ^2.x | Unit/integration tests | Fast, native ESM, TypeScript-first. Compatible with Jest API but 2-5x faster. | HIGH |
| Playwright | ^1.49+ | E2E tests | Cross-browser E2E testing. Tests the ops center's real-time interactions, command palette, and multi-step workflows. | HIGH |
| Testing Library | ^16.x | Component tests | React component testing focused on user behavior, not implementation details. | HIGH |
| MSW | ^2.x | API mocking | Mock Socket.IO and REST API responses in tests. Service worker-based -- works in browser and Node.js. | HIGH |

### DevOps / Deployment

| Technology | Version | Purpose | Why | Confidence |
|------------|---------|---------|-----|------------|
| Docker | ^27.x | Containerization | Multi-stage builds: build stage (Node.js + pnpm) → production stage (Node.js Alpine). | HIGH |
| Docker Compose | ^2.x | Orchestration | v1 deployment target. Services: app, postgres, redis, tileserver-gl. Optional: ollama (AI). | HIGH |
| Caddy | ^2.x | Reverse proxy / TLS | Automatic HTTPS with Let's Encrypt. HTTP/2. WebSocket proxying. Simpler than Nginx for the common case. Caddyfile configuration is human-readable. | HIGH |
| GitHub Actions | N/A | CI/CD | Build, test, lint, type-check on push. Docker image build on release tag. | HIGH |

**Why Caddy over Nginx:** Caddy provides automatic HTTPS certificate management (Let's Encrypt) with zero configuration. For self-hosted deployments where the customer manages their own infrastructure, "install and it works" is critical. Nginx requires manual cert management or certbot setup. Caddy also handles the client portal's custom domain CNAME with automated TLS provisioning natively.

**Docker Compose service topology:**
```yaml
services:
  app:          # Next.js application (standalone output)
  worker:       # BullMQ job worker (same codebase, different entrypoint)
  postgres:     # PostgreSQL 16 with PostGIS
  redis:        # Redis 7 (Socket.IO adapter + BullMQ + cache)
  caddy:        # Reverse proxy with auto-TLS
  tileserver:   # tileserver-gl (optional, for self-hosted maps)
  # ollama:     # Local AI (optional, for air-gap)
```

### API Documentation

| Technology | Version | Purpose | Why | Confidence |
|------------|---------|---------|-----|------------|
| next-swagger-doc + swagger-ui-react | N/A | OpenAPI spec | Generate OpenAPI 3.1 spec from route annotations. Serve interactive docs at `/api/docs`. | MEDIUM |
| Zod-to-OpenAPI | ^7.x | Schema generation | Generate OpenAPI schemas from the Zod validation schemas already used for API input validation. Single source of truth for types, validation, and documentation. | MEDIUM |

### Monorepo Structure

| Technology | Version | Purpose | Why | Confidence |
|------------|---------|---------|-----|------------|
| pnpm workspaces | ^9.x | Monorepo management | Workspace packages for shared code: `packages/db` (Drizzle schema), `packages/events` (event/command types), `packages/ui` (shared components). | HIGH |
| Turborepo | ^2.x | Build orchestration | Parallel builds, caching, task dependency graph. Faster CI. | MEDIUM |

**Monorepo layout:**
```
sentinel-suite/
  apps/
    web/              # Next.js application
    worker/           # BullMQ job worker
  packages/
    db/               # Drizzle schema, migrations, RLS policies
    events/           # Command/event type definitions
    ui/               # Shared UI components (shadcn/ui copies)
    auth/             # Auth configuration, RBAC logic
    config/           # Shared TypeScript, ESLint, Tailwind configs
```

---

## Alternatives Considered

| Category | Recommended | Alternative | Why Not |
|----------|-------------|-------------|---------|
| ORM | Drizzle ORM | Prisma | Binary engine incompatible with air-gap; RLS requires workarounds; larger Docker images |
| ORM | Drizzle ORM | Knex.js | Less type safety; no schema-as-code; Drizzle provides same SQL control with better DX |
| ORM | Drizzle ORM | Kysely | Good query builder but no built-in migration tooling; Drizzle covers both |
| Real-time | Socket.IO | SSE (Server-Sent Events) | Unidirectional -- ops center requires bidirectional communication |
| Real-time | Socket.IO | Ably / Pusher | External service dependency; air-gap incompatible |
| Real-time | Socket.IO | tRPC subscriptions | tRPC adds significant complexity; Socket.IO rooms map better to tenant scoping |
| Real-time | Socket.IO | Partykit / Durable Objects | Cloudflare-specific; not self-hostable |
| Auth | better-auth | NextAuth / Auth.js v5 | SAML 2.0 federation is second-class; adapter complexity for custom session handling |
| Auth | better-auth | Keycloak | Operational overhead (Java, 500MB image) unjustified for v1 auth requirements |
| Auth | better-auth | Lucia | Lucia deprecated itself in early 2025; better-auth is its spiritual successor |
| Maps | Leaflet | Mapbox GL JS | Requires API token even for self-hosted tiles (v2+ license); air-gap incompatible |
| Maps | Leaflet | OpenLayers | Unnecessarily complex API for the use case; steeper learning curve |
| Maps | Leaflet | Google Maps | API key required; usage-based pricing; air-gap incompatible |
| CSS | Tailwind CSS | CSS Modules | Slower development velocity; harder to maintain design consistency |
| CSS | Tailwind CSS | Styled Components | Runtime CSS-in-JS has performance cost; not compatible with Server Components |
| Components | shadcn/ui | MUI (Material UI) | Opinionated design system hard to white-label; large bundle |
| Components | shadcn/ui | Ant Design | Opinionated Chinese-market design; heavy bundle; hard to customize deeply |
| Job Queue | BullMQ | Agenda | Less active maintenance; BullMQ is the standard Redis-backed queue for Node.js |
| Job Queue | BullMQ | RabbitMQ | External broker adds operational complexity; BullMQ + Redis covers v1 needs |
| Event Bus | In-process | NATS / RabbitMQ | Breaks transactional consistency for command fan-out; premature for single-service architecture |
| AI SDK | Vercel AI SDK | LangChain | Over-engineered for single prompt-response pattern; large dependency tree |
| Reverse Proxy | Caddy | Nginx | Manual TLS cert management; more configuration for equivalent functionality |
| Reverse Proxy | Caddy | Traefik | More complex configuration; Docker label-based routing overkill for fixed service topology |
| Testing | Vitest | Jest | Slower; requires more configuration for ESM/TypeScript; Vitest is Jest-compatible API |
| PWA | Serwist | next-pwa | Unmaintained since 2022; Serwist is its maintained successor |
| Date | date-fns | dayjs | date-fns is tree-shakeable and functional; dayjs uses mutable plugin pattern |
| Date | date-fns | Luxon | Larger bundle; date-fns covers timezone handling with date-fns-tz |

---

## What NOT to Use

| Technology | Why Not | Impact if Used Anyway |
|------------|---------|----------------------|
| Prisma | Binary engine breaks air-gap; postinstall downloads; RLS workarounds are fragile | Blocks air-gap deployment; larger Docker images; tenant isolation gaps |
| Firebase / Supabase | External service dependency; not self-hostable (Supabase self-host is complex) | Cannot deploy to air-gapped networks; vendor lock-in |
| Mapbox GL JS v2+ | BSL license requires API token; telemetry phones home | Air-gap incompatible; license compliance risk |
| Google Maps API | Requires API key and internet; usage-based pricing | Air-gap incompatible; ongoing cost |
| MongoDB | No RLS; no relational integrity for multi-tenant audit trails | Tenant data leakage risk; audit compliance gaps |
| GraphQL (Apollo/Relay) | Over-complex for internal API; REST meets all requirements; adds resolver complexity | Slower development; no benefit over REST for this use case |
| Electron | Not requested; PWA covers mobile field ops; desktop is browser-based | Maintenance burden of a separate desktop app |
| LangChain | Massive dependency tree for a simple prompt-response integration | Bundle bloat; debugging complexity; abstraction leaks |
| Webpack (custom) | Next.js uses Turbopack/Webpack internally; don't configure separately | Configuration conflicts; maintenance burden |
| Express.js (standalone) | Next.js API routes cover the REST layer; separate Express adds deployment complexity | Two servers to deploy and manage |

---

## Air-Gap Compatibility Assessment

Every dependency must be evaluated for air-gap readiness. v1 targets internet-connected deployment, but design decisions must not create air-gap blockers for v2.

| Dependency | Air-Gap Ready | Notes |
|------------|---------------|-------|
| Next.js | YES | Standalone output mode bundles everything. No CDN calls. |
| Drizzle ORM | YES | Pure TypeScript. No postinstall binary downloads. |
| PostgreSQL | YES | Self-hosted. Docker image. |
| Redis | YES | Self-hosted. Docker image. |
| Socket.IO | YES | Pure npm. No external service. |
| Leaflet | YES | Local JS bundle. Self-hosted tiles via tileserver-gl. |
| PostGIS | YES | PostgreSQL extension. Included in postgis/postgis Docker image. |
| shadcn/ui | YES | Components are local source files. No CDN. |
| Tailwind CSS | YES | Build-time utility generation. No runtime CDN. |
| Radix UI | YES | Pure npm. No external resources. |
| BullMQ | YES | Redis-backed. No external service. |
| Node.js crypto | YES | Built-in module. |
| Nodemailer | YES | Connects to configured SMTP relay (which can be internal). |
| Serwist | YES | Service worker tooling. Build-time. |
| Vitest / Playwright | YES | Dev dependencies only. Not in production image. |
| Caddy | YES | Self-hosted binary. Docker image. TLS can use self-signed/internal CA. |
| tileserver-gl | YES | Docker image + pre-downloaded MBTiles files. |
| Ollama | YES | Docker image + pre-downloaded model weights. |
| Twilio SDK | CONDITIONAL | Requires internet. Gracefully disabled in air-gap mode. |
| Anthropic/OpenAI SDK | CONDITIONAL | Requires internet. Air-gap mode uses Ollama instead. |
| Web Push | CONDITIONAL | Requires internet for push service. Air-gap: polling fallback. |
| Google Fonts | NO -- DO NOT USE | Use locally-hosted fonts (Inter via npm: `@fontsource/inter`). |
| External CDN (cdnjs, unpkg) | NO -- DO NOT USE | All assets bundled locally. |
| External analytics (GA, Mixpanel) | NO -- DO NOT USE | Self-hosted analytics only if needed. |

---

## Installation

```bash
# Initialize monorepo
pnpm init
pnpm add -Dw turborepo

# Core framework (apps/web)
pnpm --filter web add next@latest react@latest react-dom@latest
pnpm --filter web add -D typescript@latest @types/react @types/node

# Database
pnpm --filter db add drizzle-orm pg
pnpm --filter db add -D drizzle-kit @types/pg

# Real-time
pnpm --filter web add socket.io socket.io-client @socket.io/redis-adapter
pnpm --filter web add ioredis

# Auth (verify latest version at install time)
pnpm --filter web add better-auth

# UI
pnpm --filter web add tailwindcss@latest
pnpm --filter web add @radix-ui/react-dialog @radix-ui/react-dropdown-menu  # etc -- added per shadcn/ui component
pnpm --filter web add cmdk
pnpm --filter web add @tanstack/react-table
pnpm --filter web add recharts
pnpm --filter web add react-hook-form @hookform/resolvers
pnpm --filter web add zod
pnpm --filter web add date-fns

# Maps
pnpm --filter web add leaflet react-leaflet
pnpm --filter web add -D @types/leaflet

# Offline / PWA
pnpm --filter web add @serwist/next
pnpm --filter web add idb

# AI
pnpm --filter web add ai @ai-sdk/anthropic @ai-sdk/openai

# Notifications
pnpm --filter worker add nodemailer
pnpm --filter worker add -D @types/nodemailer
pnpm --filter worker add twilio
pnpm --filter worker add web-push

# Job queue
pnpm --filter worker add bullmq

# Testing (dev dependencies)
pnpm add -Dw vitest @testing-library/react @testing-library/jest-dom
pnpm add -Dw playwright @playwright/test
pnpm add -Dw msw

# Code quality (dev dependencies)
pnpm add -Dw eslint prettier
pnpm add -Dw @typescript-eslint/parser @typescript-eslint/eslint-plugin

# Fonts (local, no CDN)
pnpm --filter web add @fontsource/inter
```

---

## Version Verification Notes

**IMPORTANT:** All version numbers in this document are based on training data with a May 2025 cutoff. Before scaffolding, verify current stable versions:

| Package | Verify At | Risk if Outdated |
|---------|-----------|------------------|
| Next.js | npmjs.com/package/next | Major version may have API changes |
| Drizzle ORM | npmjs.com/package/drizzle-orm | Rapidly evolving; API may have changed |
| better-auth | npmjs.com/package/better-auth | Newer library; API stability uncertain |
| Serwist | npmjs.com/package/@serwist/next | Newer library; may have breaking changes |
| Tailwind CSS | npmjs.com/package/tailwindcss | v4 was recently released; verify stability |
| Vercel AI SDK | npmjs.com/package/ai | Rapidly evolving; provider interfaces may change |
| Socket.IO | npmjs.com/package/socket.io | Stable; unlikely to have breaking changes |
| BullMQ | npmjs.com/package/bullmq | Stable; unlikely to have breaking changes |

---

## Sources

- Training data (May 2025 cutoff) -- all recommendations
- PROJECT.md constraints (Next.js, TypeScript, pnpm, PostgreSQL, Docker Compose, air-gap readiness)
- Unable to verify against live sources (Context7, npm, official docs) during this research session due to tool access restrictions

**Confidence downgrade notice:** All version-specific claims are MEDIUM confidence. Architectural patterns and library selection rationale are HIGH confidence based on established ecosystem knowledge. The better-auth and Serwist recommendations carry the most uncertainty as they are newer libraries -- verify maturity and community adoption before committing.

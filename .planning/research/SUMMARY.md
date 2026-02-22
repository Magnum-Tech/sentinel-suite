# Project Research Summary

**Project:** Sentinel Suite
**Domain:** Enterprise security operations / guard management / emergency management (multi-tenant, regulated, real-time)
**Researched:** 2026-02-22
**Confidence:** MEDIUM

## Executive Summary

Sentinel Suite targets two underserved market segments simultaneously: GOCO/national lab security operations and contract security vendors. No single competitor credibly serves both. The market is fragmented: TrackTik dominates contract security (scheduling, client portal, guard tours) but has no emergency management; WebEOC dominates emergency management (EOC activation, ICS forms) but is legacy software with weak daily security operations; Resolver and Verint cover incident and investigation management but not guard operations; Everbridge and Rave cover mass notification but nothing else. Sentinel Suite's strategic bet is that unification of guard tour, dispatch, emergency management, incident reporting, and investigations — delivered on a modern self-hosted stack — fills a genuine gap for sophisticated buyers that SaaS-only incumbents cannot address. The risk is serving two markets simultaneously; the mitigation is modular licensing where each customer activates only relevant modules.

The recommended approach is a modular monolith with a command bus and event bus backbone, built on Next.js 15, PostgreSQL 16 with RLS, Socket.IO, and Redis. The platform's core architectural differentiator is polymorphic command dispatch: a single operator action atomically creates records across multiple modules (patrol log, DAR entry, investigation stub, ops center timeline) through a typed command bus, transactional outbox, and event-driven fan-out. This is the "enter it once, appears everywhere" value proposition that no competitor offers. The monorepo structure (Turborepo, pnpm workspaces) with explicit module boundaries is designed for eventual service extraction as the platform scales. The entire stack is self-hostable via Docker Compose and air-gap compatible from day one, which is a hard requirement for the GOCO market.

The primary risks are well-identified and all have known mitigations — but every one of them must be designed in from Phase 1, not retrofitted. Multi-tenant data isolation in a four-tier hierarchy (Platform > Operator > Subcontractor > Site) is genuinely complex and a common RLS failure point. The real-time ops center faces thundering herd and stale-state problems if the WebSocket architecture is naive. Offline PWA sync is harder than it looks when server state has diverged during the offline window. The command/event bus architecture must land in the "Goldilocks zone" between under-engineered EventEmitter and over-engineered full CQRS/Event Sourcing. Getting any of these wrong is a rewrite — none can be added later.

---

## Key Findings

### Recommended Stack

The stack is anchored by existing project constraints (Next.js, TypeScript, pnpm, PostgreSQL, Docker Compose, air-gap readiness) which research confirms are well-suited to the domain. All critical technology choices within those constraints are driven by two requirements: air-gap compatibility and self-hosted deployment. Libraries that require external API tokens (Mapbox GL JS), binary downloads on install (Prisma), or cloud services at runtime (Ably, Pusher, Firebase) are disqualified.

**Core technologies:**
- **Next.js 15 + React 19:** Full-stack framework (App Router, Server Components, API Routes, middleware for per-request tenant context injection) — constrained by project; confirmed correct choice
- **PostgreSQL 16 + PostGIS + Drizzle ORM:** Primary data store; RLS for multi-tenant isolation; PostGIS for spatial queries (officer proximity, patrol route containment, geofencing); Drizzle chosen over Prisma for pure-TypeScript air-gap compatibility and direct RLS session variable support
- **Redis 7 + Socket.IO 4 + @socket.io/redis-adapter:** Bidirectional real-time for ops center (dispatch board, live map, presence, activity timeline); Redis adapter enables horizontal scaling with zero code changes; chosen over SSE (unidirectional) and external services (air-gap incompatible)
- **better-auth:** Self-hosted auth with SAML 2.0 SSO, database-backed sessions in PostgreSQL, RBAC plugins; no external auth service; MEDIUM confidence — newer library, verify maturity; Auth.js with custom SAML adapter is the fallback
- **BullMQ 5 + Redis:** Async job queue for notification delivery (email, SMS, push), AI report generation, data exports; retry logic, dead-letter queues, rate limiting; Redis is shared with Socket.IO adapter
- **Serwist 9 + IndexedDB (idb):** Offline-first PWA for field officers; checkpoint scanning, incident drafts, post orders without connectivity; Serwist is the maintained successor to unmaintained next-pwa; MEDIUM confidence — verify Next.js App Router compatibility
- **Leaflet 1.9 + react-leaflet + tileserver-gl + PostGIS:** Self-hostable maps with no API keys or external services; tileserver-gl serves pre-downloaded MBTiles for air-gap; GeoJSON in PostgreSQL with PostGIS for spatial queries
- **Vercel AI SDK + Anthropic/OpenAI/Ollama:** Provider-agnostic AI abstraction; internet-connected deployments use Anthropic or OpenAI; air-gap deployments use locally-hosted Ollama; MEDIUM confidence — rapidly evolving API
- **shadcn/ui + Tailwind CSS v4 + Radix UI:** Components copied into codebase (not a dependency) for full customization needed by client portal white-labeling; Tailwind v4 for CSS-first configuration and native CSS variable theming; verify v4 stability (recently released)
- **cmdk + TanStack Table + React Hook Form + Zod:** Command palette for VS Code-style dispatch input; headless data tables with server-side pagination for incident logs; form management with Zod validation shared across API and form layers
- **Node.js native crypto:** AES-256-GCM field-level encryption for sensitive personnel columns (medical restrictions, disciplinary records, clearance indicators); no external binary, no pgcrypto (keys in SQL queries is the failure mode)
- **Vitest + Playwright + MSW:** Testing stack; Vitest for unit/integration (faster than Jest, TypeScript-native), Playwright for E2E real-time interaction testing, MSW for API and Socket.IO mocking
- **Docker + Docker Compose + Caddy:** Six-service topology (app, worker, postgres, redis, caddy, optional tileserver); Caddy for automatic HTTPS with zero configuration; standalone Next.js output for minimal Docker images

### Expected Features

**Must have (table stakes — both markets):**
- Incident reporting with configurable forms (mobile-friendly; every competitor has this; absence makes the product non-credible)
- Guard tour and patrol management with NFC/QR checkpoint scanning and offline capability
- Mobile-first field officer interface (reliability and offline matter more than native vs. PWA to users)
- Daily Activity Reporting (DAR) with supervisor approval workflow (most-used feature after patrol)
- Role-based access control with granularity at module and field level
- Immutable audit trail capturing 100% of data-modifying actions
- Basic reporting and dashboards (KPI visibility without data export)
- Post and shift scheduling with gap detection
- Personnel records management
- Multi-channel notifications (email, SMS, push) with configurable rules per event type

**Must have (contract security vendors specifically):**
- White-labeled client portal with read access to DARs, patrol compliance reports, and incidents
- Multi-site management with company > client > site hierarchy
- Officer licensing and compliance tracking (state guard card requirements by jurisdiction)
- Clock-in/clock-out with geofencing (billing accuracy)
- Billing-ready scheduling data model (hours, bill rates, actual vs. scheduled — NOT payroll computation)

**Must have (GOCO/national lab specifically):**
- Emergency plan management (NFPA 1600 templates, COOPs, hazard-specific annexes)
- EOC activation with ICS forms (202-214), resource tracking, situation reports
- Personnel accountability and mustering (life-safety requirement; DOE mandate)
- Investigation case management with DCSA reporting hooks
- Self-hosted on-premises deployment (Docker Compose) — most competitors are SaaS-only
- Safety incident and near-miss reporting
- Chemical/hazmat/SDS inventory management

**Should have (competitive differentiators — no competitor offers these):**
- Unified operations center with configurable scope (single site to all sites; no competitor unifies guard tour, dispatch, and emergency management in a single real-time view)
- CLI-style command dispatch with command palette (VS Code-style; power-user UX no competitor offers; dispatchers in every competitor click through forms)
- Polymorphic dispatch creating cross-module records atomically (dispatch command auto-creates DAR stub, investigation stub, patrol log entry — no re-entry across systems)
- AI-assisted incident report writing with full chain of custody on AI output (including prompt hash, context snapshot, edit diff)
- Bidirectional client portal (service requests flow in from clients, not just reports out)
- SCIF management sub-feature (accreditation tracking, authorized personnel — currently spreadsheets at most facilities)
- Key and lock management with re-core workflows (no mainstream security platform includes this)
- HSEEP-aligned exercise planning (structured exercise management vs. Word documents)
- Cryptographically verifiable immutable audit trail (beyond "we don't DELETE" — hash chain for NISPOM compliance)
- Four-tier organizational hierarchy with subcontractor support (prime/sub relationships common in government contracting)
- Version-controlled post orders with offline access and acknowledgment tracking
- Licensing compliance gate blocking scheduling of unlicensed officers (enforcement at scheduling layer, not just reporting)

**Defer to v2+:**
- Emergency Management Module (WebEOC incumbent is entrenched — ship strong Phase 1 first and add EM as a powerful expansion)
- AI-assisted IR writing (requires mature dispatch context and approval workflows as prerequisites)
- Safety Module with OSHA 300/300A/301 (valuable but not MVP-blocking)
- Chemical/Hazmat/SDS management (Phase 2 for GOCO customers; irrelevant for contract security)
- Key and lock management (useful but not a purchase driver)
- Contract and client management records
- Training and certification tracking (spreadsheets work for v1)
- Equipment and asset management (low-frequency workflow)
- Policy and document management
- KPI and performance reporting (needs operational data to exist first)
- Subcontractor management
- SCIF management (niche; Phase 2-3)
- HSEEP exercise planning (part of Emergency Management; defer together)
- Mass notification channel integration (Rave/Everbridge)
- Native iOS/Android apps (PWA covers v1 needs)
- Billing/invoicing generation and AD/LDAP integration

**Never build (anti-features — conscious exclusions):**
- Video surveillance / VMS integration (deep specialized domain; different buyer persona)
- Payroll computation or tax handling (ADP/Paychex/Gusto own this; provide clean data export)
- Payment processing or PCI DSS scope
- Real-time radio replacement or in-app dispatch chat (radios are life-safety infrastructure; app cannot replace them)
- Security clearance adjudication or SF-86 content storage (puts platform in NIST 800-53 HIGH territory; track indicators, not substance)
- Bidirectional CAD-to-CAD integration with municipal 911
- AI pattern detection or anomaly detection before operational data exists (insufficient data = false positives = user trust erosion)
- Outbound PACS hardware commands (read-only PACS integration only — bidirectional is a physical security risk if compromised)
- Built-in LMS or e-learning content delivery (track completions; don't deliver content)
- Full-featured GIS / ArcGIS-class mapping engine

### Architecture Approach

Sentinel Suite is a modular monolith organized around six architectural pillars that work together. All mutations across any input surface (button click, keyboard shortcut, command palette, CLI text, API call) flow through a single typed command bus with a middleware pipeline enforcing AuthZ, validation, audit pre-snapshot, and rate limiting before any handler executes. Command handlers execute business logic within a single database transaction, writing domain events to an `event_outbox` table as part of the same transaction. A background worker polls the outbox and dispatches to non-critical subscribers (WebSocket broadcast, notifications, AI queue) with at-least-once delivery and dead-letter handling. Critical subscribers (audit log, cross-module record stubs, unit state update) execute within the transaction and roll back on failure. The module system uses Turborepo with explicit package boundaries: 18+ modules in `packages/modules/`, each owning its database tables and communicating only through events — never direct module-to-module imports.

**Major components:**
1. **Command Bus + Registry** — unified typed dispatch across all input surfaces; middleware pipeline (AuthZ, Zod validation, audit pre-snapshot, rate limit) runs before any handler; commands are first-class objects with type, payload, source surface, and security context; alias registry supports user-defined and org-defined CLI aliases
2. **Transactional Outbox + Event Bus** — in-process pub/sub with database durability; CRITICAL subscribers (audit log, cross-module stubs, Redis unit state) execute within the transaction; NON-CRITICAL subscribers (WebSocket broadcast, notification dispatch, AI queue) run asynchronously via the outbox processor with retry and dead-letter handling
3. **PostgreSQL RLS with Four-Tier Tenancy** — `operator_id` denormalized onto every row (no join-based RLS — kills performance); session variables (`app.current_operator_id`, `app.current_site_ids`, `app.is_platform_admin`) set per request; `FORCE ROW LEVEL SECURITY` on all tenant tables; `ltree` extension for hierarchical visibility traversal; precomputed visible tenant set stored in session at login
4. **Socket.IO Real-Time Layer** — namespace `/ops-center` with rooms per site and per operator; server-side subscription filtering enforced (never broadcast-and-client-filter — security requirement); Redis pub/sub adapter for horizontal scaling; presence system in Redis with 30s TTL heartbeat; full state snapshot pushed on WebSocket reconnect; exponential backoff with jitter on client reconnect
5. **Offline-First PWA** — Serwist service worker with four caching strategies (cache-first for app shell, stale-while-revalidate for reference data, network-first for operational data, Background Sync for mutations); offline mutations stored as Command objects in IndexedDB; replayed through the same command bus pipeline on reconnect (identical AuthZ, validation, audit, and cross-module side effects); category-specific conflict resolution by data type
6. **Module Boundary System** — 18+ modules declaring commands, event subscribers, API routes, and services via a `register()` function; cross-module communication only via events or branded ID types from `@sentinel/core/types`; each module owns its database tables; module-level migrations in isolation; designed so service extraction in v2 requires moving the package and swapping the event bus for a message queue — no business logic changes

### Critical Pitfalls

1. **RLS bypass on new tables** — PostgreSQL RLS is opt-in per table; any new table or view created without `ENABLE ROW LEVEL SECURITY` + `FORCE ROW LEVEL SECURITY` + policy is an immediate tenant isolation breach in a CUI-PHYS context. Avoidance: CI check that rejects migrations creating tables without corresponding RLS policy; application database role must not be a superuser; integration test suite asserts zero cross-tenant leakage for every API endpoint.

2. **Join-based RLS policies collapse at hierarchy depth** — the four-tier hierarchy cannot use recursive CTEs or JOINs in RLS policies without destroying query performance (evaluated per-row, per-query). Avoidance: precompute the visible tenant ID set at login and store in session variable (`app.visible_tenants`); use `ltree` with GiST index for hierarchy traversal; denormalize `operator_id` onto every row so RLS uses direct column equality only.

3. **Command bus in wrong zone (over- or under-engineered)** — full CQRS/Event Sourcing means 3x development time for every feature and the solo developer never ships v1; bare EventEmitter means no replay for failed events, no audit trail integrity, and polymorphic dispatch becomes unmaintainable spaghetti. Avoidance: transactional outbox pattern — commands write events to `event_outbox` within the same transaction; background worker polls and dispatches; typed TypeScript event interfaces from day one; dead-letter table with admin inspection UI built before first customer goes live.

4. **Last-write-wins causes silent dispatch data loss at tempo** — under high-tempo operations (active incident, multiple units moving), presence indicators are not checked; two dispatchers update the same unit status 200ms apart; the earlier write is silently lost in a life-safety context. Avoidance: field-level LWW (not record-level); version vectors on critical entities (unit status, dispatch queue entries); on version mismatch, command bus handler returns a conflict event instead of silently applying LWW; "losing" dispatcher receives real-time notification.

5. **Offline sync corrupts operational records on reconnect** — when an officer reconnects after an extended offline window, server state has diverged (patrol reassigned, incident closed, checkpoint config updated); naive command replay produces orphaned records, constraint violations, and silently discarded submissions. Avoidance: every offline command includes full context with client timestamp; server applies category-specific resolution (checkpoint scans always accepted by timestamp, incident drafts flagged for review if linked incident changed, status changes rejected if stale with officer notification); monotonic offline sequence numbers prevent duplicate submissions; dead-letter queue with supervisor visibility for failed sync items.

---

## Implications for Roadmap

Based on the combined research, the project requires 7-8 development phases. The dependency chain is strict: the command bus must exist before any module, RLS tenancy must exist before any data, audit infrastructure must exist before any mutation executes, and daily operational features must exist before episodic features (emergency management, AI reports, KPI reporting). The FEATURES.md dependency tree and the ARCHITECTURE.md build order are in close agreement and have been used to derive the phase structure below.

### Phase 1: Foundation and Platform Core
**Rationale:** Every subsequent module depends on this. The RLS architecture, four-tier hierarchy design, audit log partitioning, field-level encryption schema, and command bus infrastructure cannot be retrofitted — they must exist before any module table is created or any command handler is written. This phase is pure infrastructure but it is the highest-risk work in the project.
**Delivers:** Monorepo scaffold (Turborepo, pnpm workspaces, Docker Compose service topology); PostgreSQL schema with four-tier RLS and `ltree` hierarchy; auth with better-auth (RBAC engine, session management, SAML 2.0 SSO foundation); immutable audit log with cryptographic hash chain and monthly partition-by-date strategy; command bus with typed registry, middleware pipeline (AuthZ, Zod validation, audit pre-snapshot, rate limiting); event bus with transactional outbox and background worker; dead-letter table with admin inspection UI; field-level AES-256-GCM encryption layer with queryable metadata columns; notification infrastructure skeleton (BullMQ queues, channel stubs for email/SMS/push)
**Addresses features:** Platform Core, four-tier hierarchy, RBAC, immutable audit trail, notification infrastructure
**Avoids pitfalls:** #1 (RLS bypass — CI check from day one), #2 (hierarchy performance — ltree + precomputed session variable), #3 (audit log storage — monthly partitioning + BRIN indexes from day one), #8 (NISPOM audit integrity — hash chain in audit schema), #10 (command bus complexity — transactional outbox Goldilocks zone), #15 (encrypted field queryability — metadata columns alongside encrypted columns)

### Phase 2: Personnel, Facility, and Security Operations
**Rationale:** Personnel records and facility/zone management are prerequisites for scheduling, licensing, patrol, key management, and nearly every other module. Security Operations (patrol, checkpoint scanning, post orders) is what makes the platform a "security tool" rather than a generic operations platform — it proves the command bus pattern with real domain logic and introduces the first offline-capable feature. Building all three together respects their mutual dependencies.
**Delivers:** Personnel records (officer profiles, contact info, assignment history, badge numbers); Facility and Zone Management (location hierarchy, building/zone definitions, site maps, floor plan overlays as static images); Security Operations Module (patrol management, NFC/QR checkpoint scanning with offline queue, digital post orders with version control and officer acknowledgment tracking, visitor management); offline PWA shell with service worker infrastructure (Serwist), IndexedDB schema, and sync protocol; offline checkpoint scanning as the first offline-capable feature; PWA update cycle with `skipWaiting` + client version handshake on API calls
**Addresses features:** Personnel records, Facility & Zone Management, Security Operations (patrol/checkpoint), digital post orders, visitor management, offline PWA
**Avoids pitfalls:** #6 (offline sync design — command-object queue, category-specific conflict resolution, dead-letter), #7 (service worker zombie — `skipWaiting` + version header + forced reload on minimum version violation)

### Phase 3: Scheduling and Daily Operational Workflows
**Rationale:** Daily operational workflows (scheduling, DAR) drive platform adoption and stickiness. Officers and dispatchers who use the platform every shift make it irreplaceable. Building scheduling before the Ops Center means the scheduling data model is proven before the Ops Center reads from it. The licensing compliance gate sits at the intersection of Scheduling and Licensing — both must be built in the same phase or the gate cannot be implemented.
**Delivers:** Post and Shift Scheduling (post assignment, shift management, gap detection, actual vs. scheduled tracking, billing-ready data model with bill rates per post); Daily Activity Reporting (structured shift logs, approval workflow officer → supervisor, linked to posts and shifts); Officer Licensing and Compliance (license records per officer with expiration tracking, scheduling compliance gate that hard-blocks assigning an unlicensed officer to a licensed post); officer self-service (shift pickup, trade requests); CSV import wizard for bulk officer and post data (running through same validation pipeline as manual entry)
**Addresses features:** Scheduling with gap detection, DAR with approval, officer licensing, compliance gate, billing-ready model
**Avoids pitfalls:** #11 (scheduling complexity — manual-first constraint validation; auto-generation deferred to v2; hard vs. soft constraint classification decided in requirements), #17 (CSV import validation — import through same validation pipeline as form submission; dry-run preview mode)

### Phase 4: Dispatch Module and Unified Operations Center
**Rationale:** The command bus, event bus (Phase 1), Security Operations, and Scheduling (Phases 2-3) provide the domain logic the Ops Center displays and operates on. Building dispatch before the Ops Center proves the CLI parser, polymorphic event fan-out, and cross-module record stubs before the flagship screen depends on them. The Ops Center is the platform's flagship differentiator and requires the WebSocket infrastructure, presence system, and Redis unit state store to all be complete simultaneously.
**Delivers:** Dispatch Module (CAD-lite capabilities, call lifecycle management, unit assignment); CLI-style command input via command palette (cmdk) and text parser ("/assign 72 INC-4521 -p high"); alias resolution hierarchy (user-defined > org-defined > platform defaults); polymorphic event creation (dispatch command fans out to patrol log entry, DAR entry stub, investigation case stub via event bus); Unified Operations Center (configurable scope filter — single site to all sites; live dispatch board; live map with officer position markers, incident pins, and patrol route overlays; activity timeline subscribing to all module events; multi-dispatcher presence indicators); Socket.IO real-time layer with server-side subscription filtering, room-based tenant scoping, reconnect state recovery; Redis unit state store (server-authoritative, client-mirrored); notification escalation rules with deduplication windows, rate limiting, and circuit breakers
**Addresses features:** Dispatch/CAD-lite, CLI command input, Unified Ops Center, live map, real-time collaboration, multi-dispatcher presence
**Avoids pitfalls:** #4 (WebSocket multi-site scale — server-side filtering mandatory, Redis pub/sub backbone, exponential backoff with jitter on reconnect), #5 (LWW conflict — version vectors on dispatch entities, conflict notification to losing dispatcher, command bus detects version mismatch), #18 (notification storms — deduplication window, per-target rate limit, escalation circuit breaker)

### Phase 5: Investigation Management and Client Portal
**Rationale:** Investigation Management and the Client Portal are the two highest-value market-specific expansions that depend on Phase 4 data: investigations require dispatch incident data; the portal requires DAR and patrol data from Phases 2-3. Building them together is efficient since both require the approval workflow infrastructure and read-model projections already established in earlier phases. The portal's bidirectional service request pipeline is the key differentiator over TrackTik's read-only portal.
**Delivers:** Investigation Management (case files with evidence chain of custody, multi-step approval workflow, investigation status lifecycle, linked to dispatch incidents and security ops records, DCSA reporting hooks and structured form generation); Client Portal (white-labeled with tenant-configurable branding via CSS variables; read access to DARs, patrol compliance metrics, incidents; bidirectional service request pipeline: client submits request → becomes dispatch item with full command bus integration; monthly report sign-off workflow; client data export in PDF and CSV)
**Addresses features:** Investigation case management, DCSA reporting hooks, Client Portal with bidirectional service requests, white-label branding
**Avoids pitfalls:** #16 (custom domain TLS — defer to v2; v1 uses subdomains with wildcard cert: `acme.sentinel.app`)

### Phase 6: Emergency Management Module
**Rationale:** High-value for GOCO but dependent on personnel accountability data (Phase 2), facility context (Phase 2), and a mature dispatch and command infrastructure (Phase 4). WebEOC is the entrenched incumbent — a mature Phase 1-5 platform builds credibility and demonstrated operational capability before entering the most regulated module. Building emergency management on top of proven infrastructure significantly reduces risk.
**Delivers:** Emergency Plan Management (NFPA 1600 templates, COOP/COOP annexes, hazard-specific annexes, version control and periodic review workflows with acknowledgment tracking); EOC Activation (ICS forms 202-214 versioned per operational period as a first-class entity; resource tracking and status boards; situation reports; demobilization tracking via ICS 221); Personnel Accountability and Mustering (real-time accountability board integrating with personnel records and checkpoint scan data, roll call workflows, accountability report generation); HSEEP-aligned Exercise Planning (exercise design, controller/evaluator assignments, evaluation criteria, after-action report structure)
**Addresses features:** Emergency plan management, EOC activation, ICS forms, mustering/accountability, HSEEP exercises
**Avoids pitfalls:** #14 (ICS form generation must version per operational period — operational period is a first-class entity in the data model; form generation pulls data as-of the period end, not current state)

### Phase 7: AI-Assisted Reporting, Safety, and Specialized Modules
**Rationale:** AI-assisted report writing requires mature dispatch context, officer notes infrastructure, and approval workflows from Phases 4-5. The Safety Module and Chemical/Hazmat/SDS management are Phase 2 priorities for GOCO customers specifically — deferring allows real operational data to exist which the AI pipeline requires as context. These features are "above the line" differentiators once the platform core is proven.
**Delivers:** AI-Assisted Incident Report Writing (Vercel AI SDK abstraction over Anthropic/OpenAI/Ollama; full chain-of-custody: immutable AI draft with prompt hash + context snapshot frozen, edit diff tracking from AI draft to final version, visible AI attribution in report metadata, approval chain with timestamps; officer review checklist; tenant-level opt-out configuration; per-operator rate limiting and cost tracking); Safety Module (incident and near-miss reporting, inspection management, OSHA 300/300A/301 with human-determined recordability workflow — system flags "above threshold," never auto-classifies; annual summary lockdown with authorized signature workflow); Chemical/Hazmat/SDS Management (SDS repository, inventory tracking, admin-configurable SARA thresholds with source attribution, above-threshold flagging with human-determination workflow, annual threshold review workflow)
**Addresses features:** AI-assisted IR writing, Safety/OSHA, Chemical/Hazmat/SDS
**Avoids pitfalls:** #9 (OSHA auto-classification — assist only, human determines recordability; UI presents criteria, not a classification), #12 (AI legal discovery — store full generation context including prompt, model version, and context snapshot; maintain edit diff; mark all AI-assisted reports in metadata), #13 (SARA thresholds — admin-configurable with source attribution and annual review workflow; no hard-coded values)

### Phase 8: Supporting Modules and Intelligence Layer
**Rationale:** These modules aggregate data from Phases 1-7 and compound in value as operational data accumulates. KPI reporting is meaningless before multiple modules generate data. Subcontractor management, contract records, key management, and training tracking are important for full platform coverage but are not purchase drivers for v1 and do not block any other feature.
**Delivers:** KPI and Performance Reporting (patrol compliance rates, incident trends, scheduling utilization, DAR completion metrics — aggregated across all operational modules; powers both internal management views and client portal reporting); Key and Lock Management (key inventory, issuance and return chain of custody, lost-key re-core workflows integrated with facility module); Contract and Client Management (contract records, bill rates per post, scope definitions, COI tracking, subcontractor relationships); Subcontractor Management (subcontractor org records, site assignments, prime visibility into sub operations); Training and Certification Tracking (completion records, certificate file uploads, expiration alerts — no LMS content delivery); Equipment and Asset Management (asset records, maintenance schedules, assignment tracking); Policy and Document Management (version-controlled policies, periodic review workflows, acknowledgment tracking, connected to post orders and training records)
**Addresses features:** KPI reports, key management, contract management, subcontractor management, training/cert tracking, equipment management, policy/document management

### Phase Ordering Rationale

The strict dependency chain driving this order was validated across all four research files:

- **Command bus before any module:** Modules register commands — you cannot build module features without the command infrastructure. This is Phase 1 non-negotiable.
- **RLS tenancy before any data:** Every table must have RLS policies from the moment it is created. Retrofitting RLS onto existing tables with data is an audit-integrity crisis.
- **Audit infrastructure before any mutation:** The audit log is a CRITICAL subscriber that rolls back the transaction on failure — it must exist before any command handler executes.
- **Personnel and Facility before Scheduling, Licensing, and Patrol:** Officers must exist before they can be scheduled or patrol; posts must exist before shifts can be assigned to them; locations must exist before checkpoints can reference them.
- **Dispatch and Security Ops before Ops Center:** The Ops Center displays and operates on data generated by these modules. Building the flagship screen before its data model is proven creates rework.
- **Operational data before KPI Reporting and AI:** Reporting aggregates data that must exist; the AI pipeline requires dispatch context as structured input.
- **Daily workflows before episodic workflows:** Platform adoption is driven by features used every shift (patrol, scheduling, DAR). Emergency management features used quarterly or annually can wait for a mature platform. GOCO buyers need to see credible security operations before trusting the platform for emergency management — where WebEOC is the trusted incumbent.

### Research Flags

**Phases needing deeper `/gsd:research-phase` during planning:**

- **Phase 1 (RLS + four-tier tenancy):** The `ltree` vs. precomputed array approach for hierarchical visibility has performance implications dependent on actual query patterns. Recommend a focused spike before migration authoring to validate the chosen approach. NIST SP 800-171 hash chain audit requirements should also be validated against current DCSA assessment methodology (DIBCAC vs. CMMC levels) before designing the hash chain schema.

- **Phase 4 (WebSocket ops center):** The combination of server-side subscription filtering, per-connection scope tracking, and reconnect state recovery has non-obvious implementation complexity at multi-site scale. Recommend a focused spike on Socket.IO room management with tenant scoping before full feature development begins.

- **Phase 6 (Emergency Management):** ICS form versioning per operational period, HSEEP after-action report structure, and NFPA 1600 plan management templates all require domain-specific knowledge best validated with an actual Emergency Manager or DOE Facility Security Officer. The WebEOC form set is the reference implementation to study.

- **Phase 7 (AI chain of custody):** Legal discovery implications of AI-generated content in security incident reports involve nascent case law. Flag for validation with legal counsel before development begins. The chain-of-custody schema is sound by analogy to document audit trails but the specific evidentiary standard for DCSA/DOE contexts may have additional requirements not captured in training data.

**Phases with well-documented standard patterns (research phase can be abbreviated or skipped):**

- **Phase 2 (Security Operations):** Guard tour, NFC/QR checkpoint scanning, and post order workflows are mature, well-documented patterns. Offline PWA with Background Sync for checkpoint scanning follows well-documented Google Workbox patterns. Standard implementation.
- **Phase 3 (Scheduling / DAR):** Manual-first constraint validation scheduling is well-validated (WhenIWork/Deputy model). The decision to defer auto-generation removes the exponential constraint satisfaction complexity. DAR approval follows standard document workflow patterns.
- **Phase 5 (Investigation / Client Portal):** Investigation case management with chain-of-custody evidence handling follows established forensic document management patterns. Client portal white-labeling with Tailwind CSS variables is a standard Next.js pattern.
- **Phase 8 (Supporting modules):** All supporting modules follow patterns established in Phases 1-7. No novel architecture required.

---

## Confidence Assessment

| Area | Confidence | Notes |
|------|------------|-------|
| Stack | MEDIUM | Core framework/database/real-time choices are HIGH — established ecosystem, proven at scale. Library-specific choices (better-auth, Serwist, Drizzle ORM, Tailwind v4, Vercel AI SDK) are MEDIUM — newer or rapidly-evolving libraries with less production history. All version numbers are based on May 2025 training data cutoff and must be verified against npm before scaffolding. |
| Features | MEDIUM | Table stakes and anti-features are HIGH — based on stable industry workflows and regulatory frameworks (DOE orders, NFPA 1600, OSHA 29 CFR 1904, ICS/NIMS). Competitor capability claims are MEDIUM — based on training data; several competitors (TrackTik, Resolver, WebEOC) have been acquired and products may have evolved since training cutoff. |
| Architecture | HIGH | Command bus / transactional outbox / PostgreSQL RLS / Socket.IO + Redis are all well-documented, production-proven patterns with extensive reference implementations. The adaptation to this domain's specific requirements (four-tier tenancy, offline command replay, AI chain of custody) is well-reasoned by analogy to established patterns. Architectural patterns are stable; library versions are MEDIUM. |
| Pitfalls | HIGH (technical) / MEDIUM (regulatory) | Technical pitfalls (RLS bypass, hierarchy performance, LWW data loss, offline sync conflicts, command bus complexity, audit log storage, scheduling complexity, notification storms) are HIGH confidence — well-documented failure modes with public post-mortems. Regulatory-specific pitfalls (NISPOM audit trail, SARA thresholds, ICS form versioning, AI legal discovery) are MEDIUM — based on stable regulatory framework training data but should be validated with domain SMEs before the relevant phases. |

**Overall confidence:** MEDIUM — sufficient to proceed with roadmap creation and Phase 1 planning. The technical architecture is HIGH confidence. Regulatory-specific details (NIST SP 800-171 audit requirements, DOE Order specifics, DCSA assessment methodology) should be validated with SMEs during the phases that implement those features, not as a blocker to Phase 1.

### Gaps to Address

- **better-auth maturity:** Newer library (spiritual successor to deprecated Lucia). Verify SAML 2.0 plugin production-readiness, issue tracker health, and API stability before committing. Auth.js v5 with a custom SAML adapter is the documented fallback — design the auth abstraction layer so the implementation can be swapped without changing calling code.

- **Drizzle ORM version stability:** Drizzle is pre-1.0 and has been evolving rapidly. Pin to a specific minor version at scaffold time and document the upgrade policy. Verify the RLS session variable pattern (`SET LOCAL app.current_operator_id = ...`) against the current Drizzle `sql` template literal API before writing the first migration.

- **Serwist + Next.js App Router compatibility:** Serwist is the maintained successor to unmaintained next-pwa but is itself a newer library. Verify App Router compatibility, service worker route handling, and offline mutation queue integration before committing to this as the PWA approach. Raw Workbox with a custom Next.js integration is the fallback.

- **Tailwind CSS v4 production readiness:** Tailwind v4 was released early 2025. Verify actual stability and Next.js plugin compatibility at scaffold time. Fallback is Tailwind v3.4 — migration effort from v3 to v4 is well-documented and the difference in feature set for this project is primarily CSS variable theming.

- **Socket.IO with Next.js App Router custom server:** Next.js App Router does not support WebSocket upgrades on API routes. Socket.IO requires a custom server. Research the `instrumentation.ts` approach vs. a standalone Socket.IO server process before Phase 4 planning. This is a known limitation with documented patterns but needs a validated approach for the monorepo structure.

- **Web NFC API browser support:** Web NFC API is Chrome-on-Android only as of 2025. Design QR code scanning via the camera API as the primary checkpoint scanning method; NFC via Web NFC API as a progressive enhancement. This should be validated with the actual target device fleet before Phase 2 checkpoint scanning is designed.

- **NIST SP 800-171 hash chain audit requirements:** The cryptographic hash chain design addresses the "tamper-evident" requirement conceptually but the specific DCSA assessment criteria (DIBCAC assessment methodology, CMMC level mapping) should be validated against current documentation before Phase 1 audit schema is finalized.

- **Air-gap map tile scope:** The tileserver-gl approach requires pre-downloaded MBTiles files for the deployment region. Geographic scope and file sizes for DOE facility regions are unknown — validate with target customers before Phase 2 mapping feature is designed. MBTiles for a state-level region can be multi-GB.

---

## Sources

### Primary (HIGH confidence — stable patterns, multiple corroborating sources)
- PostgreSQL official documentation — RLS, `FORCE ROW LEVEL SECURITY`, `ltree` extension, declarative partitioning, BRIN indexes, `pg_policy`
- Socket.IO documentation — rooms, namespaces, Redis adapter, reconnection protocol, heartbeat configuration
- Transactional Outbox pattern — Chris Richardson "Microservices Patterns," Microsoft eShop reference architecture
- Vaughn Vernon "Implementing Domain-Driven Design" — command bus, CQRS adaptation for modular monolith
- Sam Newman "Monolith to Microservices" — module boundary design for service extraction path
- Google Workbox documentation — service worker caching strategies, Background Sync API
- OSHA 29 CFR 1904 — recordkeeping requirements (stable regulatory text; OSHA classification-liability analysis is HIGH confidence)
- FEMA ICS/NIMS official training and form documentation — ICS form types 202-214, operational period structure
- NFPA 1600 — emergency plan management standards
- Drizzle ORM documentation — schema-as-code, `sql` template literals, migrations

### Secondary (MEDIUM confidence — training data, may have evolved)
- TrackTik/Trackforce Valiant — guard management feature set (acquired; features may have changed since training cutoff)
- WebEOC/Juvare — EOC platform capabilities (acquired; product state may differ)
- Resolver/Kyndryl — incident management features (multiple acquisitions; platform may have changed significantly)
- Verint — situational intelligence capabilities
- Everbridge — critical event management
- NIST SP 800-171 Rev 2 — CUI protection controls, audit requirements (verify current revision and DCSA assessment mapping)
- HSEEP (Homeland Security Exercise and Evaluation Program) — exercise design and after-action requirements
- DOE Order 151.1D — chemical inventory and emergency reporting (verify current order version and DOE-specific overlays)
- better-auth documentation — SAML 2.0 SSO plugin, session management patterns
- Serwist documentation — Next.js App Router integration, service worker lifecycle

### Tertiary (LOW confidence — novel applications, needs domain validation)
- AI-generated content in legal discovery — nascent case law; validate with legal counsel before Phase 7
- DCSA/DIBCAC assessment methodology specifics — validate against current assessment procedures for NISPOM audit requirements
- SARA Title III + DOE Order overlay requirements — validate with DOE environmental compliance SME before Phase 7 Chemical/Hazmat design
- Service worker lifecycle on persistent kiosk-mode patrol devices — validate with GOCO deployment experience; training data inference from similar field service deployments

---
*Research completed: 2026-02-22*
*Ready for roadmap: yes*

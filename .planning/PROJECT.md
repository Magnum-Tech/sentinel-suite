# Sentinel Suite

## What This Is

Sentinel Suite is a modular, enterprise-grade platform for security operations, emergency management, safety, and risk management. It serves two co-equal v1 markets — GOCO national laboratories and contract security vendors — from a single configurable platform with a shared data model and unified operational picture. Organizations license only the modules relevant to their operational context; a guard company running multi-site operations and a DOE national laboratory security department both run on the same platform with fundamentally different module configurations.

## Core Value

A unified operational picture that eliminates silos between security, safety, emergency management, and risk management — deployable anywhere, operable by anyone from a field officer's mobile phone to a security director's desktop, with every action traceable and every record audit-ready.

## Requirements

### Validated

(None yet — ship to validate)

### Active

#### Platform Core

- [ ] Four-tier organizational hierarchy (Platform → Operator → Subcontractor → Site) implemented in core data model before any module development — row-level security enforced at database layer
- [ ] RBAC with module-level and field-level permission controls; sensitive field visibility (medical restrictions, disciplinary records, clearance indicators) governed independently of module access
- [ ] Immutable audit log capturing 100% of data-modifying actions — no user or administrator can modify or delete entries
- [ ] Identity and SSO: SAML 2.0 federation (Okta, Entra ID, Ping), local credential store (air-gap baseline), session management
- [ ] Notification infrastructure: SMTP, Twilio SMS, AWS SNS — configurable per org/site; channel selection per notification type
- [ ] Configurable escalation rules per org/site: administrator defines triggers (overdue patrol, missed check-in, unacknowledged event), wait time, notification targets, and delivery channel
- [ ] Data export: customer data exportable as JSON, CSV, and PDF at any time without vendor involvement
- [ ] CSV import / migration tooling: structured import wizards for personnel, posts, schedules, and reference data from spreadsheets or CSV exports of legacy systems
- [ ] OpenAPI 3.1 documented REST API

#### Command + Event Bus Architecture

- [ ] Command bus: all user-initiated actions (regardless of surface — button, dropdown, hotkey, command palette, CLI input) route through a unified command registry and dispatch to handlers
- [ ] Event bus: command execution fans out to multiple subscribers — operations center view update, cross-module log entry creation, notification dispatch, and linked record stubbing — all from a single command trigger
- [ ] Polymorphic dispatch events: a single dispatch command creates or stubs records across multiple modules atomically (e.g., a patrol command creates a patrol record, a dispatch log entry, updates officer status, and refreshes the ops center view simultaneously)
- [ ] Multi-surface command input: buttons, dropdown menus, keyboard hotkeys, command palette (VS Code-style), and CLI-style text input — all surfaces trigger the same underlying commands
- [ ] CLI-style dispatch command layer: supports positional arguments and named/aliased flags; alias hierarchy resolves User > Org > Platform defaults; contextual inference from server-side unit state (e.g., `/unsecure-door Lab-231 -x 72` logs a finding on officer 72's active patrol without explicit patrol reference)
- [ ] Unit context: server-authoritative, client-mirrored — dispatchers can see any unit's current assignment, active patrol, and active call from their console; context persists across sessions

#### Unified Operations Center

- [ ] Configurable scope filter: dispatcher sets view to one site, a subset of sites, or all sites — Marcus (multi-site ops manager) and a single-site dispatcher use the same interface with different scope
- [ ] Live map with unit positions: real-time officer locations, active patrol routes, incident pins plotted geospatially
- [ ] Dispatch board / queue: active assignments, pending calls, unit status at a glance
- [ ] Activity timeline: scrolling real-time feed of events — checkpoint scans, dispatches, status changes, officer check-ins
- [ ] Alarm panel: deferred pending alarm system API access — placeholder surface exists in ops center for future integration
- [ ] Multi-dispatcher collaborative presence: last-write-wins with real-time visual indicators showing other dispatchers' active focus — no locking, conflicts resolved via presence awareness

#### Security Operations Module

- [ ] Patrol and checkpoint management via NFC, QR code, and BLE scanning with offline capability (checkpoint scans queue locally and sync on signal restoration)
- [ ] Digital post orders: version-controlled, officer acknowledgment tracked, accessible offline on officer device
- [ ] Visitor management: pre-registration and walk-in processing

#### Dispatch Module

- [ ] CAD-lite dispatch: incident assignment, unit status tracking, call lifecycle management
- [ ] CLI-style command input as primary power-user interface for dispatchers
- [ ] Polymorphic event creation: dispatch commands create/stub records in Security Operations, Daily Activity Reporting, Investigation Management, and other modules as appropriate to the event type

#### Daily Activity Reporting Module

- [ ] Structured shift log: officers submit DAR entries documenting observations, activities, notable events
- [ ] Approval workflow: officer submits → supervisor reviews/approves → published to client portal
- [ ] DAR entries linked to post and shift records; searchable for trend analysis and client reporting

#### Emergency Management Module

- [ ] Version-controlled plan management with NFPA 1600-aligned templates (EOPs, COOPs, Hazard-Specific Annexes)
- [ ] HSEEP-aligned exercise planning and after-action documentation
- [ ] EOC activation: ICS organizational structure, resource tracking, situation reports, incident action plans (ICS 202–214)
- [ ] Personnel accountability / mustering: real-time board drawn from personnel roster and manual check-in; operational within 60 seconds of EOC activation; degrades gracefully when access control data is unavailable
- [ ] Motorola Rave integration: deferred to v2 pending API spec access — notification dispatch infrastructure supports Rave as a channel when available
- [ ] Multi-step approval workflow for EOC plans: draft → review cycle → approval → published version with acknowledgment tracking

#### Post & Shift Scheduling Module

- [ ] Post and shift definition, officer-to-post assignment, schedule publication to officers' mobile interfaces
- [ ] Automated gap detection: system identifies uncovered posts and alerts supervisors before the shift starts
- [ ] Licensing compliance gate: system blocks scheduling an officer to a post they are not licensed for (state guard card, firearm endorsement, training currency)
- [ ] Officer self-service: officers can view schedules, pick up open shifts, and request shift trades — supervisor approval configurable (required or auto-approve by rule)
- [ ] Actual vs. scheduled tracking: clock-in/out recorded against posted schedule; overtime flags, missed punch alerts, variance reporting
- [ ] Scheduling data model designed from day one to support Phase 2 billing: bill rates per post, scheduled vs. actual hours, overtime flags

#### Key & Lock Management Module

- [ ] Key ring and individual key inventory, lock core assignments by facility hierarchy location, master key system hierarchy
- [ ] Key issuance to personnel with complete chain of custody audit trail
- [ ] Lost key workflow: triggers re-core recommendations and notifications
- [ ] Connected to Facility & Zone Management for location context

#### Contract & Client Management Module

- [ ] Contract records: scope of work, service locations, bill rates, effective/renewal dates, contract documents
- [ ] Certificate of insurance tracking, client organization contact management
- [ ] Subcontractor relationship records

#### Officer Licensing & Compliance Module

- [ ] Administrator-configured state-specific requirements: guard card type, training hours, renewal interval, firearm endorsements
- [ ] Officer license records: license numbers, issue/expiration dates, compliance status
- [ ] Expiration alerts and compliance gap reports by officer, post, and state

#### Training & Certification Tracking Module

- [ ] Role-based training requirement configuration, completion recording with certificate upload
- [ ] Expiration tracking, compliance gap reporting
- [ ] Feeds training currency to Personnel module and licensing compliance to Officer Licensing module

#### Policy & Document Management Module

- [ ] Controlled document management: version control, review workflows, acknowledgment tracking
- [ ] Connected to post orders, emergency plans, and training requirements across modules

#### Equipment, Resource, & Asset Management Module

- [ ] Asset records: location, assignment, maintenance schedule, condition status
- [ ] Mutual aid agreement documentation, vehicle tracking sub-feature
- [ ] Feeds EOC resource tracking in Emergency Management

#### Client Portal Module

- [ ] White-labeled client-facing interface: configurable branding per vendor tenant (logo, color scheme, typography, custom domain via CNAME with automated TLS provisioning)
- [ ] Read access: DARs, incident summaries, patrol compliance, post coverage — site owner sees only their own site's data
- [ ] Comment / flag: client can annotate incidents or DARs with notes visible to vendor but not editable by vendor
- [ ] Service requests / work orders: client submits requests (extra patrol, visitor access, maintenance concern) that become dispatch items in the vendor's ops center
- [ ] Data export: client can pull their own data exports (JSON, CSV, PDF) at any time without vendor involvement
- [ ] Monthly sign-off: client formally acknowledges monthly reports — creates audit trail of client review
- [ ] Distinct authentication flow from operator-facing platform

#### Investigation Management Module

- [ ] Case files: timeline, involved persons, evidence log with chain of custody, interview records, investigative findings
- [ ] DCSA reporting workflow hooks: structured output consistent with DCSA incident report requirements
- [ ] Multi-step approval workflow: case opened → investigator assigned → findings drafted → supervisor review (send-back capable) → manager approval
- [ ] Full chain-of-custody edit history on all case content
- [ ] Cases link to source incident records from Security Operations and Safety modules

#### AI-Assisted Incident Report Writing

- [ ] Workflow: Officer submits field notes → AI analyzes dispatch context + notes → AI generates standardized narrative draft → Officer reviews/edits AI draft → Supervisor approval (can send back for edits) → Manager final approval
- [ ] Full chain of custody: original AI output, every human edit, and all approval state transitions preserved with timestamp and author
- [ ] AI layer reduces narrative quality variance between officers — output is a standardized IR narrative, not a replacement for officer judgment

#### Performance & KPI Reporting Module

- [ ] Patrol completion rates, incident response times, post coverage percentages, DAR submission compliance, officer overtime trends
- [ ] Powers client-facing reporting in the Client Portal
- [ ] Configurable report scheduling and distribution

#### Subcontractor Management Module

- [ ] Subcontractor organization records, site assignments, officer roster visibility, compliance status tracking
- [ ] Prime has full read visibility into subcontracted site operations; subcontractors see only their assigned sites

#### Facility & Zone Management Module

- [ ] Master location registry: Campus → Building → Floor → Zone → Room/Area hierarchy
- [ ] Floor plan and site map uploads with zone overlay; mapping layer for geospatial context
- [ ] SCIF management sub-feature: elevated access controls; accreditation status, authorized personnel lists, visitor escort requirements, meeting scheduling with documentation

#### Safety Module

- [ ] Incident and near-miss reporting with configurable forms
- [ ] OSHA 300/300A/301 management with automated form population (Phase 2 confirmation)
- [ ] Inspection management with mobile-friendly checklists and finding workflows
- [ ] Corrective action tracking, safety trend analytics

#### Chemical / Hazmat / SDS Management Module

- [ ] SDS library management, chemical inventory tracking
- [ ] SARA Title III reporting threshold tracking by facility
- [ ] DOE-specific chemical inventory requirements
- [ ] SDS documents searchable by chemical name, CAS number, and hazard class

#### Deployment & Infrastructure

- [ ] Docker Compose self-hosted packaging: v1 targets connected (internet-accessible) self-hosted deployment
- [ ] Air-gap-ready design: zero runtime dependency on external CDNs, cloud fonts, external analytics, or third-party runtime APIs in core platform — all assets bundleable for future air-gap distribution
- [ ] Mobile-responsive PWA: offline field capability — checkpoint scanning queues locally, incident reports draftable offline, post orders accessible without connectivity; dispatches queue and sync on signal restoration

### Out of Scope

- C•CURE 9000 integration — v2; no API specs available until customer engagement
- Motorola Rave integration — v2; no API specs available until customer engagement
- Alarm Management module — v2; requires alarm system API access
- CAC/PIV hardware token authentication — v2
- AD/LDAP directory integration — v2
- Air-gapped deployment bundle — v2 (platform designed for it from day one; packaging deferred)
- Kubernetes Helm chart — v2
- FedRAMP Ready designation pursuit — v2
- Personnel & Credential Management module (full badge office operations) — v2
- Risk Management module (ISO 31000 risk register) — v2
- Native iOS/Android applications — v3
- Video surveillance / VMS integration — not planned
- Security clearance adjudication / classified program access records — never; CUI-PHYS boundary is the limit
- Payroll computation / tax handling / payroll system integration — never
- Outbound PACS hardware commands — out of scope for all phases
- Real-time chat / radio dispatch replacement — not planned
- Bidirectional CAD-to-CAD — out of scope for all phases
- Payment processing / PCI DSS scope — never; invoice PDF generation only in v2
- AI pattern detection / anomaly detection — post-v1 consideration once operational data exists

## Context

Sentinel Suite is built for a market where operational tools are fragmented — guard tour data, incident reports, emergency plans, alarm events, and personnel records live in separate systems with no unified picture. The platform's primary differentiator is eliminating that fragmentation with a deployment model that meets regulated organizations where their infrastructure actually is.

**Target markets (co-equal v1):**
- GOCO national laboratories: self-hosted deployment, DOE/NISPOM compliance, DCSA investigation hooks, personnel accountability as a life-safety function, eventual air-gap/CAC-PIV requirement
- Contract security vendors: multi-site guard operations, officer licensing compliance, white-label client portal, subcontractor management

**Development model:** Solo developer, AI-assisted (Claude Code / GSD). Phase 1 scope is ambitious; sequencing within Phase 1 is the primary risk management lever.

**Data classification:** All platform data is CUI-PHYS at minimum. Field-level encryption applied to medical restrictions, disciplinary records, and clearance indicator fields.

**Ops center architecture:** The unified operations center is the platform's flagship screen. Scope is a configurable filter — a multi-site ops manager and a single-site dispatcher use the same surface with different scope settings. Multi-dispatcher use is collaborative: presence indicators show active focus, last-write-wins handles conflicts.

**Command architecture:** The command bus + event bus is the connective tissue of the platform. A single dispatch command fans out to the ops center view, audit log, cross-module record creation, and notification dispatch simultaneously. The CLI-style command input (dispatch-first) is the power-user interface; the same commands are reachable via button, hotkey, and command palette. Alias resolution: User > Org > Platform defaults.

**AI-assisted reporting:** AI-assisted incident report writing is a quality-leveling feature — it reduces variance in report narrative quality across officer writing skill levels by generating a standardized draft from dispatch context and officer field notes. Full chain of custody preserved on AI output and all human edits.

## Constraints

- **Tech stack**: Next.js / Node.js monorepo, TypeScript strict mode, pnpm
- **Database**: PostgreSQL — row-level security for multi-tenancy, no commercial database dependencies permitted
- **Deployment target (v1)**: Docker Compose self-hosted, internet-connected
- **Air-gap readiness**: No runtime external CDN, font, analytics, or API dependencies in core platform — all assets must be bundleable
- **Four-tier tenancy**: Platform → Operator → Subcontractor → Site hierarchy implemented in core data model before any module development begins
- **Data model forward-compatibility**: Phase 1 data models for scheduling, personnel, and facilities designed to support Phase 2 billing, training, and inspection without structural migration
- **Security**: FedRAMP Moderate alignment in design from day one; field-level encryption for sensitive data categories; audit log immutability
- **Mobile**: PWA with offline field capability — checkpoint scanning, incident draft, post order access work without connectivity
- **No vendor lock-in**: Customer data exportable as JSON, CSV, PDF without vendor involvement at any time

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Serve GOCO and contract security markets co-equally from v1 | Platform must be credible to both segments to avoid being a niche guard management tool | — Pending |
| C•CURE and Rave integrations deferred to v2 | No API specs available without a live customer engagement; integration stubs in data model, activation deferred | — Pending |
| CLI-style command input is dispatch-first | Dispatch is the highest-frequency power-user surface; full CLI layer lives there; other modules get hotkeys and command palette | — Pending |
| Command bus + event bus as core architectural pattern | Multi-surface command input and cross-module fan-out (ops center, logs, notifications, stubs) require a unified dispatch layer from day one | — Pending |
| Alias resolution: User > Org > Platform | Org can enforce operational consistency through org-level aliases; user customization layered on top | — Pending |
| Unit context server-authoritative, client-mirrored | Dispatchers need to see any unit's current state from their console; server is single source of truth | — Pending |
| Multi-dispatcher: collaborative presence, last-write-wins | Low-friction dispatch workflow; presence indicators prevent most conflicts without requiring locks | — Pending |
| AI IR writing with full chain-of-custody edit history | AI output is a starting point, not a record — every human modification must be traceable for evidentiary integrity | — Pending |
| Client portal includes service requests → dispatch pipeline | Creates a direct feedback loop between site owners and the vendor's ops center; differentiates the portal from a read-only report dump | — Pending |
| Air-gap deployment design from v1, packaging deferred to v2 | Design decisions made now (no external runtime deps, bundleable assets) prevent costly refactoring when air-gap bundle is required | — Pending |

---
*Last updated: 2026-02-22 after initialization*

# Requirements: Sentinel Suite

**Defined:** 2026-02-22
**Core Value:** A unified operational picture that eliminates silos between security, safety, emergency management, and risk management — deployable anywhere, operable by anyone from a field officer's phone to a security director's desktop, with every action traceable and every record audit-ready.

## v1 Requirements

Requirements for initial release. Each maps to roadmap phases.

### Platform Core — Identity & Access

- [ ] **AUTH-01**: User can create an account with email and password
- [ ] **AUTH-02**: User can authenticate via SAML 2.0 SSO (Okta, Entra ID, Ping)
- [ ] **AUTH-03**: User session persists across browser refresh and tab close/reopen
- [ ] **AUTH-04**: User can log out from any page
- [ ] **AUTH-05**: RBAC enforces module-level access controls per role and tenant scope
- [ ] **AUTH-06**: Sensitive field visibility (medical restrictions, disciplinary records, clearance indicator) is governed by role-based rules independent of module-level RBAC
- [ ] **AUTH-07**: Four-tier organizational hierarchy (Platform → Operator → Subcontractor → Site) is enforced at the database layer via PostgreSQL row-level security using ltree path columns

### Platform Core — Audit & Compliance Infrastructure

- [ ] **AUDT-01**: Every data-modifying action is captured in an immutable audit log with timestamp, actor, action, and before/after state
- [ ] **AUDT-02**: No user or administrator can modify or delete audit log entries through any application interface
- [ ] **AUDT-03**: Audit log uses a hash chain for tamper evidence (each entry references a hash of the prior entry)
- [ ] **AUDT-04**: Field-level encryption applied to personnel medical restrictions, disciplinary records, and clearance indicator fields using application-level AES-256-GCM

### Platform Core — Notifications & Escalation

- [ ] **NOTF-01**: System sends email notifications via SMTP (customer-configured)
- [ ] **NOTF-02**: System sends SMS notifications via Twilio or AWS SNS (customer-configured credentials)
- [ ] **NOTF-03**: In-app notification feed for critical events
- [ ] **NOTF-04**: Escalation rules configurable per org/site: administrator defines trigger event, wait time before escalation, notification target roles, and delivery channel

### Platform Core — Data Portability & Migration

- [ ] **DATA-01**: Customer data exportable as JSON, CSV, and PDF at any time without vendor involvement
- [ ] **DATA-02**: CSV import tooling with field mapping for personnel, posts, schedules, and reference data from spreadsheets or legacy system exports
- [ ] **DATA-03**: OpenAPI 3.1 documented REST API

### Command + Event Bus

- [ ] **CMDB-01**: All user-initiated actions (button, dropdown, hotkey, command palette, API call) route through a unified command registry and dispatch to typed command handlers
- [ ] **CMDB-02**: Command execution fans out to multiple subscribers atomically via transactional outbox: ops center view update, cross-module log entry creation, notification dispatch, and linked record stub creation
- [ ] **CMDB-03**: Multi-surface command input — buttons, dropdown menus, keyboard hotkeys, command palette (VS Code-style ⌘K) — all surfaces trigger the same underlying commands
- [ ] **CMDB-04**: Command palette is dispatch-first (most commands are dispatch-context commands); all modules expose their commands to the palette and hotkey system

### Unified Operations Center

- [ ] **OC-01**: Operations Center has a configurable scope filter — user sets view to one site, a subset of sites, or all sites without changing application
- [ ] **OC-02**: Live map displays real-time unit positions, active patrol routes, and incident pins geospatially
- [ ] **OC-03**: Dispatch board shows active assignments, pending calls, and unit status at a glance
- [ ] **OC-04**: Activity timeline shows a scrolling real-time feed of events (checkpoint scans, dispatches, status changes, officer check-ins)
- [ ] **OC-05**: Alarm panel placeholder surface exists in ops center for future alarm system integration (Phase 2)
- [ ] **OC-06**: Multi-dispatcher collaborative presence: real-time visual indicators show other dispatchers' active focus; last-write-wins on concurrent edits
- [ ] **OC-07**: Unit context is server-authoritative: any dispatcher can see any unit's current assignment, active patrol, and active call from their console

### Security Operations

- [ ] **SEOP-01**: Officer can scan NFC-tagged checkpoints to log patrol stops (offline-capable — queues locally and syncs on signal restoration)
- [ ] **SEOP-02**: Officer can scan QR-coded checkpoints to log patrol stops (primary modality — offline-capable)
- [ ] **SEOP-03**: Officer can scan BLE beacon checkpoints to log patrol stops
- [ ] **SEOP-04**: Officer can have patrol verified via GPS geofencing (location-verified patrol without physical checkpoint hardware)
- [ ] **SEOP-05**: Administrator can define patrol route templates per post with named routes, ordered checkpoint sequence, and expected timing per stop
- [ ] **SEOP-06**: Officer can view current post orders on their device, including procedures and location hazard notes
- [ ] **SEOP-07**: Post orders are accessible offline on officer device (cached at shift start)
- [ ] **SEOP-08**: Post orders are version-controlled; officer acknowledgment is tracked per version per officer
- [ ] **SEOP-09**: Supervisor can pre-register visitors with expected arrival time and host notification
- [ ] **SEOP-10**: Officer can process walk-in visitors with photo capture, host notification, and printed badge
- [ ] **SEOP-11**: Visitor badge lifecycle tracked (issuance, active, expired, revoked)

### Dispatch

- [ ] **DISP-01**: Dispatcher can create, assign, and close calls with unit status lifecycle (pending → assigned → on-scene → cleared)
- [ ] **DISP-02**: Command palette is the primary power-user dispatch interface — keyboard-driven with guided structured inputs
- [ ] **DISP-03**: Dispatch commands are polymorphic: a single dispatch command atomically creates records in Security Operations, Daily Activity Reporting, Investigation Management, and other relevant modules based on event type
- [ ] **DISP-04**: Unit context is visible to dispatcher: current assignment, active patrol, active call for any unit in scope

### Daily Activity Reporting

- [ ] **DAR-01**: Officer can create DAR entries documenting observations, activities, and notable events during shift
- [ ] **DAR-02**: DAR entries are linked to the officer's post, shift, and incident records
- [ ] **DAR-03**: DAR entries are searchable by date, officer, post, and content for trend analysis
- [ ] **DAR-04**: Supervisor can review and approve DAR submissions
- [ ] **DAR-05**: Approved DARs are published to the client portal for site owner visibility

### Emergency Management

- [ ] **EM-01**: Administrator can create and version-control emergency plans using NFPA 1600-aligned templates (EOPs, COOPs, Hazard-Specific Annexes)
- [ ] **EM-02**: Emergency plans follow a review/approval workflow with published version tracking and personnel acknowledgment
- [ ] **EM-03**: Emergency manager can create and schedule HSEEP-aligned exercises
- [ ] **EM-04**: Emergency manager can document exercise after-action reports
- [ ] **EM-05**: Supervisor can activate EOC with an ICS organizational structure (Incident Commander, Sections, Branches, Units)
- [ ] **EM-06**: EOC activation supports resource tracking (personnel, equipment, mutual aid) during the operational period
- [ ] **EM-07**: Situation reports (SitReps) can be created and distributed during activation with ICS-aligned format
- [ ] **EM-08**: Incident Action Plans support ICS 202–214 form field structures and outputs
- [ ] **EM-09**: Personnel accountability/mustering board is operational within 60 seconds of EOC activation
- [ ] **EM-10**: Mustering board populates from personnel roster and supports manual check-in; functions fully when access control data is unavailable

### Post & Shift Scheduling

- [ ] **SCHED-01**: Administrator can define posts, shifts, and manually assign officers to posts
- [ ] **SCHED-02**: System automatically detects uncovered posts and alerts supervisors before the shift starts
- [ ] **SCHED-03**: System blocks scheduling an officer to a post they are not licensed for (state guard card, firearm endorsement, training currency)
- [ ] **SCHED-04**: Actual clock-in/out is recorded against posted schedule
- [ ] **SCHED-05**: System generates overtime flags, missed punch alerts, and variance reports comparing actual to scheduled
- [ ] **SCHED-06**: Officer can view their schedule on mobile and pick up open shifts
- [ ] **SCHED-07**: Officer can request a shift trade; supervisor approval is required (auto-approve configurable per rule)
- [ ] **SCHED-08**: Posted schedule is published to officers' mobile interface
- [ ] **SCHED-09**: Scheduling data model carries bill rates per post and records scheduled vs. actual hours to support Phase 2 billing without data migration

### Key & Lock Management

- [ ] **KEY-01**: Administrator can maintain key ring and individual key inventory with location assignments
- [ ] **KEY-02**: Administrator can define lock core assignments by facility hierarchy location
- [ ] **KEY-03**: Administrator can define master key system hierarchy
- [ ] **KEY-04**: Key issuance to personnel is recorded with complete chain of custody audit trail (issued by, issued to, date, purpose)
- [ ] **KEY-05**: Lost key workflow triggers re-core recommendations and notifications to relevant personnel

### Contract & Client Management

- [ ] **CCM-01**: Administrator can create contract records with scope of work, service locations, bill rates, effective/renewal dates, and attached documents
- [ ] **CCM-02**: Certificate of insurance expiration is tracked with renewal alerts
- [ ] **CCM-03**: Client organization contact records are maintained within the contract
- [ ] **CCM-04**: Subcontractor relationship records are maintained within the contract context

### Officer Licensing & Compliance

- [ ] **LIC-01**: Administrator can configure state-specific licensing requirements (guard card type, training hours, renewal interval, firearm endorsements) for each state of operation
- [ ] **LIC-02**: Officer license records capture license numbers, issue/expiration dates, and compliance status
- [ ] **LIC-03**: System generates alerts for upcoming license expirations
- [ ] **LIC-04**: System generates compliance gap reports by officer, post, and state

### Training & Certification Tracking

- [ ] **TRAIN-01**: Administrator can configure role-based training requirements per post/role
- [ ] **TRAIN-02**: Training completions can be recorded with certificate upload
- [ ] **TRAIN-03**: Training expiration tracking and compliance gap reporting
- [ ] **TRAIN-04**: Training currency feeds into Officer Licensing compliance and scheduling gate

### Policy & Document Management

- [ ] **DOC-01**: Controlled documents support version control with revision history
- [ ] **DOC-02**: Documents follow configurable review workflows with defined reviewer roles
- [ ] **DOC-03**: Acknowledgment tracking records which users have acknowledged each document version
- [ ] **DOC-04**: Policy & Document Management is connected to post orders, emergency plans, and training requirements across modules

### Equipment, Resource & Asset Management

- [ ] **ASSET-01**: Asset records track location, assignment, maintenance schedule, and condition status
- [ ] **ASSET-02**: Mutual aid agreement documentation with resource inventory from agreement partners
- [ ] **ASSET-03**: Vehicle tracking sub-feature within asset management
- [ ] **ASSET-04**: Asset inventory is accessible from EOC resource tracking during Emergency Management activation

### Client Portal

- [ ] **PORTAL-01**: Client portal supports configurable branding per vendor tenant (logo, color scheme, typography)
- [ ] **PORTAL-02**: Client portal supports custom domain via CNAME with automated TLS provisioning (Let's Encrypt)
- [ ] **PORTAL-03**: Client portal has a distinct authentication flow from the operator-facing platform
- [ ] **PORTAL-04**: Site owner sees only their own site's data (DARs, incident summaries, patrol compliance, post coverage)
- [ ] **PORTAL-05**: Client can comment/flag incidents and DARs with annotations visible to vendor but not editable by the vendor
- [ ] **PORTAL-06**: Client can submit service requests and work orders that become dispatch items in the vendor's ops center
- [ ] **PORTAL-07**: Client can export their own data (JSON, CSV, PDF) without vendor involvement
- [ ] **PORTAL-08**: Client can formally acknowledge monthly reports, creating an audit trail of client review
- [ ] **PORTAL-09**: Vendor controls which data categories are visible per client from the operator portal

### Investigation Management

- [ ] **INV-01**: Investigator can create a case file with timeline, involved persons, and narrative
- [ ] **INV-02**: Case file includes an evidence log with chain of custody (item description, custody transfer records, condition notes)
- [ ] **INV-03**: Interview records can be added to a case file with structured fields
- [ ] **INV-04**: Investigative findings are documented with formal conclusions section
- [ ] **INV-05**: DCSA reporting workflow hooks produce structured output consistent with DCSA incident report requirements
- [ ] **INV-06**: Cases follow a multi-step approval workflow: opened → investigator assigned → findings drafted → supervisor review with send-back capability → manager final approval
- [ ] **INV-07**: Every content edit on a case (narrative, evidence, findings) is recorded with timestamp and author — full chain of custody on all case content
- [ ] **INV-08**: Cases link to source incident records from Security Operations and Safety modules

### AI-Assisted Incident Report Writing

- [ ] **AI-01**: When creating an incident report linked to a dispatch event, the system assembles dispatch context (unit, time, event type, location, call notes) as AI input
- [ ] **AI-02**: Officer can submit field notes; system generates a standardized narrative draft using AI from dispatch context + field notes
- [ ] **AI-03**: Officer can review and edit the AI-generated draft before submission
- [ ] **AI-04**: Incident report follows supervisor approval workflow with send-back capability
- [ ] **AI-05**: Incident report requires manager final approval before finalization
- [ ] **AI-06**: Chain of custody preserved: original AI output (model version, prompt, raw text), all human edits (structured diff, timestamp, author), and all approval state transitions are stored as permanent artifacts

### Performance & KPI Reporting

- [ ] **KPI-01**: Reporting engine produces patrol completion rates, incident response times, and post coverage percentages
- [ ] **KPI-02**: Reporting covers DAR submission compliance, officer overtime trends, and alarm response times
- [ ] **KPI-03**: Reports support configurable scheduling (daily, weekly, monthly) and distribution to defined recipients
- [ ] **KPI-04**: Client-facing report views are available in the Client Portal for site owner consumption

### Subcontractor Management

- [ ] **SUB-01**: Prime contractor can create subcontractor organization records and assign them to specific sites
- [ ] **SUB-02**: Prime contractor has full read visibility into all subcontracted site operational data
- [ ] **SUB-03**: Subcontractors have visibility into only their own assigned sites
- [ ] **SUB-04**: Subcontractor officer licensing and compliance status is tracked and reportable
- [ ] **SUB-05**: Subcontractor performance reporting is available for contracted sites

### Facility & Zone Management

- [ ] **FAC-01**: Administrator can define and maintain master location hierarchy (Campus → Building → Floor → Zone → Room/Area)
- [ ] **FAC-02**: Floor plan and site map images can be uploaded with zone overlays drawn on them
- [ ] **FAC-03**: All modules reference the Facility & Zone hierarchy for location context (incidents, patrols, alarms, key assignments, asset locations)
- [ ] **FAC-04**: SCIF records within the facility hierarchy carry elevated access controls with accreditation status, authorized personnel lists, and visitor escort requirements
- [ ] **FAC-05**: SCIF room access and records are restricted by role

### Safety Module

- [ ] **SAFE-01**: Employee can report workplace incidents and near-misses using configurable form fields
- [ ] **SAFE-02**: System maintains an OSHA 300 log with automated population from incident records
- [ ] **SAFE-03**: System generates OSHA 300A annual summary with automated population; supports year-end posting workflow
- [ ] **SAFE-04**: System generates OSHA 301 individual incident records with automated form population
- [ ] **SAFE-05**: Inspector can conduct facility inspections using mobile-friendly checklists
- [ ] **SAFE-06**: Inspection findings generate corrective actions with assignment, due date, and resolution workflow
- [ ] **SAFE-07**: Safety trend analytics display incident rates, inspection compliance, and corrective action status

### Chemical / Hazmat / SDS Management

- [ ] **CHEM-01**: Administrator can upload and maintain SDS documents in a searchable library
- [ ] **CHEM-02**: Chemical inventory is tracked by facility hierarchy location with quantity and storage location
- [ ] **CHEM-03**: SARA Title III reporting threshold monitoring per facility with alerts when inventory approaches thresholds
- [ ] **CHEM-04**: DOE-specific chemical inventory requirement overlays are configurable for national laboratory facilities
- [ ] **CHEM-05**: SDS library is searchable by chemical name, CAS number, and hazard class

### Deployment & Infrastructure

- [ ] **INFRA-01**: Platform packages as a Docker Compose self-hosted deployment for connected internet environments
- [ ] **INFRA-02**: No runtime dependencies on external CDNs, cloud font delivery, third-party analytics, or external runtime API calls in the core platform (all assets bundleable)
- [ ] **INFRA-03**: Mobile-responsive PWA: checkpoint scanning, incident drafting, and post order access work without connectivity; changes queue locally and sync on restoration
- [ ] **INFRA-04**: Dispatches received by officers queue when offline and sync automatically when connectivity returns

---

## v2 Requirements

Deferred to a future release. Tracked but not in current roadmap.

### Dispatch CLI (v1.1)

- **CMDB-05**: Full CLI-style dispatch commands with positional arguments, named/aliased flags, and User > Org > Platform alias resolution (e.g., `/p bldg-15 -x 72 -route night`)
- **CMDB-06**: Contextual CLI inference from server-side unit state (e.g., `/unsecure-door Lab-231 -x 72` logs finding to unit 72's active patrol)

### Access Control & Alarm Integration

- **CCURE-01**: C•CURE 9000 access control event ingestion (read-only) — deferred pending API spec access
- **RAVE-01**: Motorola Rave API mass notification dispatch and delivery tracking — deferred pending API spec access
- **ALARM-01**: Alarm Management module (intrusion, duress, fire panel events) — deferred pending alarm system API access

### Authentication Expansion

- **AUTH-08**: CAC/PIV hardware token authentication for self-hosted deployments
- **AUTH-09**: AD/LDAP directory sync and bind authentication

### Deployment Expansion

- **INFRA-05**: Air-gapped deployment bundle (tarball with all container images, offline map tiles, fonts, documentation)
- **INFRA-06**: Kubernetes Helm chart for high-availability multi-node deployments

### Module Expansion

- **PERS-01**: Personnel & Credential Management module (full personnel files, badge office operations, ID media lifecycle)
- **RISK-01**: Risk Management module (ISO 31000-aligned risk register, heat map, treatment plan management)

### Compliance Pursuit

- **COMP-01**: FedRAMP Ready designation pursuit and 3PAO engagement

---

## Out of Scope

Explicitly excluded. Documented to prevent scope creep.

| Feature | Reason |
|---------|--------|
| Video surveillance / VMS integration | Camera feed display outside scope; VMS alarm event webhook is Phase 2 consideration |
| Security clearance adjudication | Sentinel Suite is not a Personnel Security Information System; CUI-PHYS boundary is the limit |
| Classified information processing | Platform handles CUI-PHYS at most; classified information processing is never in scope |
| Payroll computation | Scheduling data supports billing export but does not include payroll, tax, or payroll system integration |
| Outbound PACS hardware commands | Read-only access control event ingestion only; write operations to PACS hardware are out of scope for all phases |
| Real-time chat / radio dispatch | Platform supports structured notifications and dispatch; does not replace radio dispatch systems |
| Bidirectional CAD-to-CAD | One-way outbound push is a Phase 3 consideration; bidirectional sync is out of scope for all phases |
| Payment processing / PCI DSS | Invoice PDF generation is Phase 2; no card data handling, no payment portal |
| AI anomaly/pattern detection | Post-v1 consideration once sufficient operational data accumulates |
| Native iOS/Android apps | PWA mobile web is v1; native apps are a Phase 3 consideration |
| NERC CIP / Joint Commission compliance | Phase 3 market development; not in scope for v1 or v2 |

---

## Traceability

Which phases cover which requirements. Updated during roadmap creation.

| Requirement | Phase | Status |
|-------------|-------|--------|
| AUTH-01 through AUTH-07 | Phase 1 | Pending |
| AUDT-01 through AUDT-04 | Phase 1 | Pending |
| NOTF-01 through NOTF-04 | Phase 1 | Pending |
| DATA-01 through DATA-03 | Phase 1 | Pending |
| CMDB-01 through CMDB-04 | Phase 1 | Pending |
| OC-01 through OC-07 | TBD | Pending |
| SEOP-01 through SEOP-11 | TBD | Pending |
| DISP-01 through DISP-04 | TBD | Pending |
| DAR-01 through DAR-05 | TBD | Pending |
| EM-01 through EM-10 | TBD | Pending |
| SCHED-01 through SCHED-09 | TBD | Pending |
| KEY-01 through KEY-05 | TBD | Pending |
| CCM-01 through CCM-04 | TBD | Pending |
| LIC-01 through LIC-04 | TBD | Pending |
| TRAIN-01 through TRAIN-04 | TBD | Pending |
| DOC-01 through DOC-04 | TBD | Pending |
| ASSET-01 through ASSET-04 | TBD | Pending |
| PORTAL-01 through PORTAL-09 | TBD | Pending |
| INV-01 through INV-08 | TBD | Pending |
| AI-01 through AI-06 | TBD | Pending |
| KPI-01 through KPI-04 | TBD | Pending |
| SUB-01 through SUB-05 | TBD | Pending |
| FAC-01 through FAC-05 | TBD | Pending |
| SAFE-01 through SAFE-07 | TBD | Pending |
| CHEM-01 through CHEM-05 | TBD | Pending |
| INFRA-01 through INFRA-04 | Phase 1 | Pending |

**Coverage:**
- v1 requirements: 116 total
- Mapped to phases: 22 (Phase 1 platform/infrastructure)
- Unmapped: 94 — roadmapper will assign ⚠️

---
*Requirements defined: 2026-02-22*
*Last updated: 2026-02-22 after initial definition*

# Feature Landscape

**Domain:** Enterprise Security Operations / Guard Management / Emergency Management
**Researched:** 2026-02-22
**Confidence:** MEDIUM (training data only; web verification tools unavailable during this research session)

## Methodology Note

This research draws on training data knowledge of the following competitor platforms and their publicly documented capabilities as of early 2025. Live web verification was not available during this session; confidence levels reflect this limitation.

**Competitors analyzed:**
- **TrackTik** (now Trackforce Valiant) -- Contract security workforce management (guard tour, scheduling, billing, client portal)
- **GuardTek** (Trackforce family) -- Guard tour and checkpoint management
- **Resolver** (now Kyndryl / acquired by Kyndryl) -- Incident management, investigations, risk management for corporate security
- **Verint** -- Situational intelligence platform, operations center, case management
- **Rave Mobile Safety** (now Motorola Solutions) -- Mass notification, emergency communication, personnel accountability
- **WebEOC** (now Juvare) -- Emergency management / EOC activation platform
- **Everbridge** -- Critical event management, mass notification, IT alerting
- **Silvertrac** -- Guard tour, daily activity reporting (contract security)
- **TEAM Software** (now WorkWave) -- Workforce management, scheduling, billing for contract security
- **Omnigo** (formerly ReportExec) -- Incident reporting, dispatch, investigations for institutional security
- **D3 Security** -- SOAR-adjacent incident management and case management
- **Genetec** -- Physical security platform (primarily VMS/PACS but relevant for unified security ops vision)

---

## Table Stakes

Features users expect. Missing = product feels incomplete. These are organized by market segment because table stakes differ between GOCO/institutional and contract security buyers.

### Universal Table Stakes (Both Markets)

| Feature | Why Expected | Complexity | Market Segment | Notes |
|---------|-------------|------------|----------------|-------|
| **Incident reporting with configurable forms** | Every competitor has this. Security departments file incident reports daily. No tool without this is taken seriously. | Medium | Both | TrackTik, Resolver, Omnigo, Silvertrac all center on this. Mobile-friendly form submission is mandatory. |
| **Guard tour / patrol management (NFC/QR)** | Checkpoint scanning is the foundational workflow of guard operations. TrackTik, GuardTek, Silvertrac all treat this as their core. | Medium | Both | Offline capability is expected by 2025; GuardTek pioneered NFC checkpoint scanning. BLE beacons are the newer standard. |
| **Mobile-first field officer interface** | Officers work on phones. Any platform without a quality mobile experience is dead on arrival. | High | Both | TrackTik's mobile app is considered strong. PWA vs native is an implementation choice, not a market differentiator -- users care about reliability and offline. |
| **Daily Activity Reporting (DAR)** | Contract security vendors bill against DARs. GOCO departments use them for accountability and compliance. Silvertrac built an entire business on this. | Medium | Both | Structured shift logs with supervisor review workflow. Silvertrac's DAR-centric approach proved the market exists. |
| **Role-based access control** | Multi-role organizations (officers, supervisors, dispatchers, managers, clients) require visibility boundaries. | Medium | Both | Every competitor has this. The question is granularity -- module-level vs field-level. |
| **Audit trail / activity logging** | Regulated environments (GOCO especially) require complete traceability. Contract vendors need it for liability protection. | Medium | Both | Resolver and Verint emphasize this heavily. Immutability is the differentiator -- most platforms log but allow admin modification. |
| **Basic reporting and dashboards** | Executives and clients need to see KPIs without exporting raw data. | Medium | Both | TrackTik, Resolver all have dashboards. The quality varies dramatically but having something is table stakes. |
| **Scheduling (post/shift assignment)** | Officers need to know where to be and when. Supervisors need to fill posts. | High | Both | TrackTik has robust scheduling. TEAM Software built their business on it. Gap detection and compliance gating are differentiators within this table stake. |
| **User/personnel records management** | Every platform manages its people. Officer profiles, contact info, assignment history. | Low | Both | Baseline personnel management. The depth (licensing, training, clearance indicators) is where differentiation happens. |
| **Notifications (email/SMS/push)** | Alerts for overdue patrols, schedule changes, incident escalation. | Medium | Both | Every modern platform has multi-channel notifications. Configurability per event type is expected. |

### Contract Security Vendor Table Stakes

| Feature | Why Expected | Complexity | Notes |
|---------|-------------|------------|-------|
| **Client-facing portal / reporting** | Contract vendors must demonstrate value to clients. TrackTik's client portal is a major selling point. Without it, vendors manually compile and email reports. | High | TrackTik, Silvertrac both offer client portals. Read-only access to DARs, patrol compliance, incidents is minimum. |
| **Multi-site management** | Contract vendors operate across dozens to hundreds of client sites. Single-site tools are non-starters. | High | TrackTik handles this well. The organizational hierarchy (company > client > site) is fundamental. |
| **Officer licensing / compliance tracking** | State guard card requirements vary by jurisdiction. Vendors face fines and contract loss for deploying unlicensed officers. | Medium | TrackTik has compliance features. The scheduling-compliance gate (cannot schedule unlicensed officer) is a differentiator within this table stake. |
| **Clock-in / clock-out with geofencing** | Vendors bill by the hour. Proving officers were on-site at the right times is essential for billing accuracy and client trust. | Medium | Time tracking tied to location. GPS or geofence validation. |
| **Billing / invoicing integration readiness** | Contract security is a labor business. Revenue depends on accurate billing. While Sentinel Suite explicitly excludes payroll and payment processing, the data model must support billing workflows. | High (if built) | TrackTik and TEAM Software have full billing. Sentinel Suite's v1 defers this but the scheduling data model must be billing-ready (bill rates per post, actual vs scheduled hours). |

### GOCO / National Lab Table Stakes

| Feature | Why Expected | Complexity | Notes |
|---------|-------------|------------|-------|
| **Emergency plan management** | National labs are required to maintain EOPs, COOPs, and hazard-specific annexes per DOE orders and NFPA 1600. | High | WebEOC provides EOC activation but weak on plan management. Sentinel Suite combining both is valuable. |
| **EOC activation and ICS support** | When emergencies happen, labs activate emergency operations centers following ICS. WebEOC dominates this space. | High | ICS forms (202-214), situation reports, resource tracking. WebEOC is the incumbent; displacing it requires parity or superior UX. |
| **Personnel accountability / mustering** | Life-safety requirement at DOE sites. Must know who is on-site during an emergency within minutes. | High | Rave Mobile Safety and Everbridge offer mustering. WebEOC has accountability boards. Integration with access control data is ideal but Sentinel Suite correctly plans to degrade gracefully without it. |
| **Mass notification integration** | Labs must be able to alert personnel rapidly during emergencies. Rave Mobile Safety (Motorola) and Everbridge dominate. | Medium | Sentinel Suite correctly defers Rave integration to v2. The notification infrastructure should be designed to support it as a channel. |
| **Investigation case management** | Security incidents at national labs may involve DCSA reporting requirements. Investigations need structured case files with evidence chain of custody. | High | Resolver and Verint offer this. Omnigo has investigation modules. DCSA reporting hooks are a differentiator for the GOCO market. |
| **Self-hosted / on-premises deployment** | National labs have strict data sovereignty requirements. Cloud-only is disqualifying. Air-gap capability is a v2 requirement. | High | Most competitors are SaaS-only (TrackTik, Everbridge). WebEOC offers on-prem. Sentinel Suite's Docker Compose self-hosted model is strategically correct. |
| **Safety incident and near-miss reporting** | DOE sites have robust safety programs. OSHA reporting requirements. Safety and security are operationally adjacent. | Medium | This is typically a separate system (Intelex, VelocityEHS) but including it in Sentinel Suite eliminates a silo. |
| **Chemical/hazmat/SDS management** | DOE facilities handle hazardous materials. SARA Title III reporting. This is often in a separate system. | Medium | Including this is bold -- typically this lives in EHS platforms. For DOE labs where security and EHS overlap, having it in one platform is valuable. |

---

## Differentiators

Features that set Sentinel Suite apart. Not expected, but valued when present.

| Feature | Value Proposition | Complexity | Market Segment | Notes |
|---------|-------------------|------------|----------------|-------|
| **Unified operations center (ops center) with configurable scope** | No competitor unifies guard tour, dispatch, emergency management, and daily reporting into a single real-time operational picture. TrackTik has a dashboard; WebEOC has an EOC board. Neither is a true ops center. | Very High | Both | This is Sentinel Suite's flagship differentiator. The scope filter (single site to all sites) serving both a single-site dispatcher and a multi-site ops manager from the same interface is genuinely novel. |
| **Command bus + event bus architecture with CLI dispatch** | No security platform offers a VS Code-style command palette or CLI-style dispatch input. Dispatchers in every competitor click through forms. This is a 10x power-user interface. | Very High | Both | This is architecturally ambitious but if executed well, creates a moat. The polymorphic dispatch (one command creates records in multiple modules) eliminates the "enter it in three systems" pain point. |
| **Cross-module record linking (polymorphic dispatch)** | A single dispatch creates/stubs records across patrol, DAR, investigation, and ops center simultaneously. Competitors require manual cross-referencing. | High | Both | Resolver has some cross-linking between incidents and investigations. Nobody does it at the dispatch level automatically. |
| **AI-assisted incident report writing with chain of custody** | Reduces variance in report quality across officers with different writing abilities. No major competitor has this with full chain-of-custody on AI output. | High | Both | Emerging capability. Some vendors (Omnigo) are exploring AI summarization. Sentinel Suite's approach of preserving the full chain of custody on AI-generated content is a defensible differentiator for regulated environments. |
| **White-labeled client portal with service request pipeline** | TrackTik has a client portal but it is primarily read-only reporting. Adding a service request flow (client submits request -> becomes dispatch item in vendor ops center) creates a direct operational feedback loop. | High | Contract Security | The bidirectional flow (not just reports out, but requests in) differentiates from TrackTik's portal. |
| **Self-hosted with air-gap readiness from v1** | Most competitors are cloud-only SaaS. WebEOC offers on-prem but is legacy. Sentinel Suite's modern self-hosted model (Docker Compose) with air-gap design principles from day one targets a market segment that has no good modern options. | High | GOCO | This is a hard requirement for national labs. Being modern (Next.js, PWA) AND self-hostable is genuinely rare. |
| **Serving both GOCO and contract security from one platform** | No competitor credibly serves both markets. TrackTik is contract security only. WebEOC is emergency management only. Resolver is corporate security/risk only. Sentinel Suite's modular design lets the same platform serve fundamentally different operational contexts. | Very High | Both | This is the core business strategy differentiator. Risk: trying to serve two masters. Mitigation: modular licensing means each customer activates only relevant modules. |
| **SCIF management sub-feature** | No mainstream security platform handles SCIF management (accreditation tracking, authorized personnel, visitor escort requirements). This is managed in spreadsheets at most facilities. | Medium | GOCO | Niche but extremely valuable for the GOCO market. Facilities with SCIFs have no good tooling for this. |
| **Key and lock management with re-core workflows** | Dedicated key management systems exist (KeyTrak, CyberLock) but they are hardware-focused. Software-based key inventory with chain-of-custody and lost-key re-core workflows integrated into the security platform is unusual. | Medium | Both | Most security platforms ignore key management entirely. Including it eliminates a spreadsheet dependency. |
| **HSEEP-aligned exercise planning** | WebEOC and some EM platforms support exercises but HSEEP alignment (exercise design, evaluation, after-action) is typically handled in documents. Structured exercise management in the platform is a differentiator for EM-focused buyers. | Medium | GOCO | National labs conduct multiple exercises per year. Having this in the platform instead of Word documents and SharePoint is valuable. |
| **Immutable audit log (truly immutable, not just logged)** | Most platforms log activity but administrators can modify or purge logs. A cryptographically verifiable immutable audit trail is a significant differentiator for regulated environments. | Medium | Both (especially GOCO) | FedRAMP and DOE environments require this. Most competitors have audit logging; few have truly immutable audit trails. |
| **Four-tier organizational hierarchy** | Platform > Operator > Subcontractor > Site is more granular than most competitors. TrackTik handles company > client > site. Adding the subcontractor tier enables prime/sub relationships common in government contracting. | Medium | Both | Government contract security frequently involves prime/sub relationships. Most platforms model this poorly. |
| **Version-controlled post orders with offline access** | Post orders are typically PDF uploads. Version-controlled, acknowledgment-tracked, offline-accessible digital post orders integrated into the patrol workflow is a genuine improvement. | Medium | Both | Officers need post orders at their post, often in areas with poor connectivity. |
| **Licensing compliance gate on scheduling** | The system blocks scheduling an officer to a post they are not licensed for. Most competitors track licenses but do not enforce compliance at the scheduling level. | Medium | Contract Security | This prevents the costly mistake of deploying an unlicensed officer. Enforcement at the scheduling layer (not just reporting) is the differentiator. |

---

## Anti-Features

Features to deliberately NOT build. These are conscious exclusions based on scope discipline, market positioning, or architectural principles.

| Anti-Feature | Why Avoid | What to Do Instead | Source of Temptation |
|--------------|-----------|-------------------|---------------------|
| **Video surveillance / VMS integration** | VMS is a deep, specialized domain (Genetec, Milestone). Attempting integration creates massive scope and testing burden. It is also a different buyer persona in many organizations. | Acknowledge the boundary. If cameras matter, the customer already has Genetec/Milestone. Do not try to display video feeds in the ops center. | Customers will ask for "camera pop-up on incident" -- resist this. |
| **Payroll computation / tax handling** | Payroll is a regulated, jurisdiction-specific nightmare. Getting it wrong has legal consequences. ADP, Paychex, Gusto own this. | Provide scheduling data (hours, overtime flags, bill rates) in formats exportable to payroll systems. Never compute taxes or net pay. | Contract security vendors will wish their guard management tool did payroll too. The answer is clean data export. |
| **Payment processing / PCI DSS** | PCI compliance is expensive and distracting. Invoice generation is useful; payment processing is a different business. | Generate invoice PDFs (v2). Link to Stripe/QuickBooks for payment collection. Never touch card numbers. | "Can clients pay through the portal?" -- No. They can view invoices. |
| **Real-time chat / radio replacement** | Security teams use radios (Motorola, Kenwood). Attempting to replace radio communication with in-app chat creates a life-safety risk -- teams will not abandon proven radio systems. | The platform logs dispatch commands and officer status. It does not replace voice communication. Radio channels remain primary for real-time coordination. | Modern collaboration tools (Slack, Teams) make chat seem easy. For security operations, radio is life-safety infrastructure. |
| **Security clearance adjudication / classified records** | Handling actual clearance data (SF-86, adjudication results) puts the platform in NIST 800-53 HIGH territory. CUI-PHYS is the appropriate boundary. | Track clearance indicators (has/does not have, level, expiration) not clearance content. The platform confirms eligibility; it does not store investigation results. | GOCO customers will want a single system. The answer is "we track the indicator, DISS/Scattered Castles tracks the substance." |
| **Bidirectional CAD-to-CAD integration** | Full CAD integration with municipal 911 centers is a massive regulatory and certification burden. | The platform has CAD-lite dispatch for security operations. If integration with a real CAD is needed, it is a one-way data feed at most. | Larger security departments may want unified dispatch with local law enforcement. This is a rabbit hole. |
| **AI pattern detection / anomaly detection** | Requires operational data that does not exist yet. ML models trained on insufficient data produce false positives that erode user trust. | Ship the platform, collect operational data, evaluate ML applications post-v1 when real usage patterns exist. | AI hype will create pressure to add "predictive" features. Resist until the data foundation exists. |
| **Native iOS/Android applications (v1)** | Native apps double the development surface for a solo developer. PWA with offline capability covers 90%+ of mobile use cases. | PWA with service workers for offline checkpoint scanning, incident drafting, post order access. Evaluate native apps in v3 based on actual PWA limitations encountered. | "But our officers use iPhones" -- PWA works on iPhones. The remaining 10% (push notification reliability on iOS, NFC access) is addressable in v3. |
| **Outbound PACS hardware commands** | Sending commands to access control hardware (unlock doors, change access levels) creates physical security risk if the software is compromised. Read-only integration is the boundary. | Read alarm events and access logs from PACS. Never send commands back. If a door needs to be unlocked, an operator does it in the PACS native interface. | "Can we unlock a door from the ops center?" -- No. Intentionally not. |
| **Built-in LMS / e-learning** | Learning management is a mature market (Cornerstone, Litmos, KnowledgeOwl). Building courseware delivery is scope creep. | Track training completions and certificate uploads. Record that training occurred and when it expires. Do not deliver the training content itself. | "Can officers take their annual training in the platform?" -- No. We track that they completed it. |
| **Full-featured GIS / mapping engine** | Building a comprehensive GIS system is a multi-year undertaking. | Use Leaflet/MapLibre for the ops center map with basic overlays (officer positions, incident pins, patrol routes, zone boundaries). Upload floor plans as static overlays. Do not build a GIS. | Facility managers will want detailed spatial analysis. That is ArcGIS territory. |

---

## Feature Dependencies

```
Platform Core (Hierarchy, RBAC, Audit, Auth, Notifications)
  |
  +---> Command Bus + Event Bus
  |       |
  |       +---> Unified Operations Center
  |       |       |
  |       |       +---> Live Map (requires Facility & Zone Management for geo context)
  |       |       +---> Dispatch Board (requires Dispatch Module)
  |       |       +---> Activity Timeline (subscribes to Event Bus)
  |       |       +---> Multi-dispatcher Presence
  |       |
  |       +---> Dispatch Module (CAD-lite)
  |       |       |
  |       |       +---> CLI-style Command Input
  |       |       +---> Polymorphic Event Creation (fans out to Security Ops, DAR, Investigation)
  |       |
  |       +---> Notification Dispatch (subscribes to Event Bus)
  |
  +---> Personnel Records (baseline)
  |       |
  |       +---> Officer Licensing & Compliance
  |       |       |
  |       |       +---> Scheduling Compliance Gate (requires Scheduling + Licensing)
  |       |
  |       +---> Training & Certification Tracking
  |       |
  |       +---> Personnel Accountability / Mustering (requires Personnel + Emergency Management)
  |
  +---> Facility & Zone Management
  |       |
  |       +---> Key & Lock Management (requires Facility for location context)
  |       +---> SCIF Management sub-feature
  |       +---> Chemical / Hazmat / SDS Management (requires Facility for location context)
  |       +---> Floor Plan / Site Map Overlays
  |
  +---> Security Operations Module
  |       |
  |       +---> Patrol & Checkpoint Management (NFC/QR/BLE)
  |       +---> Digital Post Orders (version-controlled)
  |       +---> Visitor Management
  |
  +---> Daily Activity Reporting
  |       |
  |       +---> Approval Workflow (officer -> supervisor -> client portal)
  |       +---> Linked to Post/Shift records
  |
  +---> Post & Shift Scheduling
  |       |
  |       +---> Gap Detection
  |       +---> Compliance Gate (depends on Officer Licensing)
  |       +---> Officer Self-Service (shift pickup, trade requests)
  |       +---> Actual vs Scheduled Tracking
  |       +---> Billing-Ready Data Model (v2 enablement)
  |
  +---> Emergency Management Module
  |       |
  |       +---> Plan Management (NFPA 1600 templates)
  |       +---> HSEEP Exercise Planning
  |       +---> EOC Activation (ICS forms, resource tracking, sit reps)
  |       +---> Personnel Accountability / Mustering
  |       +---> Mass Notification Integration (v2: Rave channel)
  |
  +---> Investigation Management
  |       |
  |       +---> Case Files with Evidence Chain of Custody
  |       +---> DCSA Reporting Hooks
  |       +---> Multi-step Approval Workflow
  |       +---> Linked to Security Ops + Safety incidents
  |
  +---> AI-Assisted Incident Report Writing
  |       |
  |       +---> Requires: Dispatch context + Officer field notes
  |       +---> Requires: Approval workflow infrastructure
  |       +---> Requires: Chain-of-custody edit tracking
  |
  +---> Safety Module
  |       |
  |       +---> Incident / Near-Miss Reporting
  |       +---> Inspection Management
  |       +---> OSHA 300/300A/301 (Phase 2)
  |       +---> Corrective Action Tracking
  |
  +---> Contract & Client Management
  |       |
  |       +---> Contract Records, Bill Rates, Scope
  |       +---> COI Tracking
  |       +---> Subcontractor Relationships
  |
  +---> Client Portal
  |       |
  |       +---> White-Label Branding
  |       +---> Read Access (DARs, Incidents, Patrol Compliance)
  |       +---> Service Requests -> Dispatch Pipeline
  |       +---> Client Data Export
  |       +---> Monthly Sign-off
  |
  +---> Performance & KPI Reporting
  |       |
  |       +---> Requires: Data from Security Ops, Scheduling, DAR
  |       +---> Powers: Client Portal reporting
  |
  +---> Policy & Document Management
  |       |
  |       +---> Version Control, Review Workflows, Acknowledgment
  |       +---> Connected to Post Orders, Emergency Plans, Training
  |
  +---> Equipment & Asset Management
  |       |
  |       +---> Asset Records, Maintenance Schedules
  |       +---> Feeds EOC Resource Tracking
  |
  +---> Subcontractor Management
          |
          +---> Subcontractor Org Records, Site Assignments
          +---> Prime Visibility into Sub Operations
```

### Critical Path Dependencies

1. **Platform Core MUST come first** -- hierarchy, RBAC, audit, auth, and notification infrastructure are prerequisites for every module.
2. **Command Bus + Event Bus MUST precede Operations Center and Dispatch** -- these are architecturally dependent on the bus infrastructure.
3. **Personnel records MUST precede Licensing, Training, and Scheduling** -- you cannot track officer compliance without officer records.
4. **Facility & Zone Management MUST precede Key Management, SCIF, Chemical/Hazmat** -- these are location-bound features.
5. **Security Operations and DAR MUST precede Client Portal** -- the portal displays data generated by these modules.
6. **Scheduling + Licensing MUST both exist before the Compliance Gate** -- the gate sits at their intersection.
7. **Dispatch + Security Ops + DAR MUST precede AI-Assisted IR Writing** -- AI needs dispatch context and officer notes as input.
8. **Multiple modules must generate data before KPI Reporting is meaningful** -- reporting is a late-phase feature.

---

## MVP Recommendation

### Phase 1 Core (Build First -- Platform Credibility)

Prioritize in this order:

1. **Platform Core** (hierarchy, RBAC, audit trail, auth, notifications) -- Everything depends on this. Non-negotiable first.
2. **Personnel records** (baseline officer/employee profiles) -- Needed by every subsequent module.
3. **Facility & Zone Management** (location hierarchy, site maps) -- Spatial context for patrols, incidents, keys, everything.
4. **Security Operations** (patrol/checkpoint, post orders, visitor management) -- The bread-and-butter workflow. This is what makes the platform a "security tool" rather than a generic operations platform.
5. **Post & Shift Scheduling** (with gap detection, billing-ready data model) -- Officers need schedules; vendors need scheduling for billing. High-frequency daily workflow.
6. **Daily Activity Reporting** (with approval workflow) -- Officers file DARs every shift. This is the most-touched feature after patrol.
7. **Officer Licensing & Compliance** (with scheduling compliance gate) -- Liability protection for vendors. Compliance requirement for GOCO.

### Phase 1 Extended (Build Next -- Market Differentiation)

8. **Command Bus + Event Bus** -- Architectural investment that pays off when Dispatch and Ops Center are built. Could be built earlier if the team decides CLI dispatch is the primary UX differentiator from day one.
9. **Dispatch Module** (CAD-lite with CLI command input) -- The dispatch workflow is what makes Sentinel Suite an operational platform rather than a record-keeping system.
10. **Unified Operations Center** -- Flagship screen. Depends on Dispatch, Security Ops, and Event Bus being functional.
11. **Investigation Management** -- High-value for GOCO market. Cases linked to incidents.
12. **Client Portal** (white-labeled with service requests) -- High-value for contract security market. Depends on DAR and Security Ops generating data.

### Phase 2 (Defer -- Important but Not MVP)

- **Emergency Management Module** (plan management, EOC activation, mustering) -- High-value for GOCO but complex. WebEOC incumbent is entrenched. Better to ship a strong Phase 1 and add EM as a powerful expansion.
- **AI-Assisted IR Writing** -- Differentiating but depends on dispatch context and approval workflows being mature.
- **Safety Module** -- Valuable for GOCO but can launch without it.
- **Chemical/Hazmat/SDS Management** -- Niche. Important for DOE but not MVP-blocking.
- **Key & Lock Management** -- Useful but not a purchase driver.
- **Contract & Client Management** -- Important for contract security business operations but not daily operations.
- **Training & Certification Tracking** -- Can be tracked in spreadsheets initially.
- **Equipment & Asset Management** -- Low-frequency; can be deferred.
- **Policy & Document Management** -- Useful but not a deal-breaker for v1.
- **Performance & KPI Reporting** -- Needs data to exist first. Build once modules generate meaningful operational data.
- **Subcontractor Management** -- Important for government contracting but not MVP.
- **SCIF Management** -- Niche. Phase 2 or 3.
- **HSEEP Exercise Planning** -- Part of Emergency Management; defer together.

### Sequencing Rationale

The MVP recommendation prioritizes **daily operational workflows** (patrol, scheduling, DARs, compliance) over **episodic workflows** (emergency management, investigations, exercises). This is because:

1. Daily workflows determine adoption. If officers and dispatchers use the platform every shift, it becomes sticky. Emergency management features are used infrequently by comparison.
2. Contract security vendors evaluate tools on guard tour + scheduling + client reporting. These must work well before anything else matters.
3. GOCO buyers need to see credible security operations (patrol, incident reporting, investigations) before they will trust the platform for emergency management -- a domain where WebEOC is the trusted incumbent.
4. The Command Bus + Event Bus is the most architecturally ambitious feature. Building it after basic modules work (but before the Ops Center) means the team has working domain logic to wire up, reducing architectural risk.

### GOCO vs Contract Security: Feature Priority Differences

| Feature | Contract Security Priority | GOCO Priority | Notes |
|---------|---------------------------|---------------|-------|
| Client Portal | CRITICAL (revenue justification) | Low (internal ops) | Contract vendors need this to retain clients. GOCO departments are their own "client." |
| Scheduling + Billing Readiness | CRITICAL (revenue) | Medium (operational) | Vendors bill by the hour. GOCO schedules but does not bill clients. |
| Emergency Management | Low (not their domain) | CRITICAL (regulatory) | Contract security guards respond to emergencies; they do not manage EOCs. |
| Investigation Management | Medium (workplace incidents) | CRITICAL (DCSA reporting) | GOCO investigations may have federal reporting requirements. |
| Self-Hosted Deployment | Nice-to-have | CRITICAL (data sovereignty) | Some contract vendors prefer SaaS. All GOCO buyers require self-hosted. |
| Personnel Accountability | Low | CRITICAL (life-safety) | Mustering is a life-safety function at national labs. |
| Chemical/Hazmat/SDS | Not relevant | HIGH (DOE requirement) | Contract security does not manage chemical inventories. |
| Subcontractor Management | HIGH (common operating model) | MEDIUM (some contracts) | Large vendors subcontract routinely. |
| Officer Licensing Compliance | CRITICAL (legal liability) | Medium (less state regulation) | Federal facilities have different credentialing models. |
| AI-Assisted IR Writing | HIGH (quality variance) | HIGH (quality + accountability) | Both markets benefit but for different reasons. |
| SCIF Management | Not relevant | HIGH (classified facilities) | Only relevant to facilities with SCIFs. |

---

## Competitor Feature Matrix (Summary)

| Feature Area | TrackTik | GuardTek | Resolver | Verint | WebEOC | Everbridge | Sentinel Suite Target |
|-------------|----------|----------|----------|--------|--------|------------|----------------------|
| Guard Tour / Patrol | Strong | Core product | No | No | No | No | Strong (NFC/QR/BLE + offline) |
| Scheduling | Strong | Basic | No | No | No | No | Strong (compliance gate) |
| Incident Reporting | Good | Basic | Core product | Good | Basic | No | Strong (AI-assisted) |
| Dispatch / CAD | Basic | No | No | Good | No | No | Differentiating (CLI + polymorphic) |
| Operations Center | Dashboard | No | Dashboard | Strong | EOC board | No | Differentiating (unified, multi-scope) |
| Emergency Management | No | No | No | No | Core product | Alerting | Strong (plans + EOC + accountability) |
| Mass Notification | No | No | No | No | No | Core product | Integration channel (v2) |
| Investigation | No | No | Strong | Strong | No | No | Good (DCSA hooks) |
| Client Portal | Strong | No | No | No | No | No | Differentiating (bidirectional) |
| Self-Hosted | No | No | Yes | Yes | Yes | No | Yes (Docker Compose) |
| Safety / EHS | No | No | Partial | No | No | No | Good (integrated) |
| Key Management | No | No | No | No | No | No | Yes (novel inclusion) |
| Risk Management | No | No | Core product | Good | No | No | v2 |
| Personnel Accountability | No | No | No | No | Partial | Strong | Strong (real-time mustering) |
| Billing | Strong | No | No | No | No | No | v2 (data model ready) |
| Mobile App Quality | Strong (native) | Good | Good | Good | Weak | Good | PWA (offline capable) |

### Key Takeaway from Competitor Analysis

No single competitor covers more than 3-4 of Sentinel Suite's target feature areas. The market is fragmented:
- **Guard management**: TrackTik dominates
- **Emergency management**: WebEOC dominates
- **Incident/investigation**: Resolver and Verint compete
- **Mass notification**: Everbridge and Rave (Motorola) dominate
- **Safety/EHS**: Intelex, VelocityEHS (not security-focused)

Sentinel Suite's strategic bet is that the unification of these silos -- with a modern tech stack and self-hosted deployment model -- serves an underserved market segment (GOCO labs, sophisticated contract vendors) that no single incumbent addresses.

---

## Sources and Confidence

| Source | Confidence | Notes |
|--------|------------|-------|
| TrackTik feature set | MEDIUM | Based on training data; TrackTik was acquired by Trackforce Valiant. Feature set may have evolved. |
| GuardTek capabilities | MEDIUM | Training data. Now part of Trackforce family. |
| Resolver features | MEDIUM | Training data. Resolver was acquired; current product state may differ. |
| Verint capabilities | MEDIUM | Training data. Verint has divested/restructured multiple times. |
| WebEOC features | MEDIUM | Training data. WebEOC acquired by Juvare. Core EOC functionality is stable. |
| Everbridge features | MEDIUM | Training data. Everbridge is publicly traded; features are well-documented but may have evolved. |
| GOCO/national lab requirements | HIGH | Based on DOE order structure, NFPA 1600, ICS, HSEEP, and DCSA frameworks which are stable standards. |
| Contract security workflows | HIGH | Guard tour, scheduling, DAR, client reporting are mature, stable workflow patterns. |
| Feature dependency analysis | HIGH | Based on logical architectural dependencies documented in PROJECT.md. |
| Anti-feature rationale | HIGH | Based on established domain boundaries (VMS, payroll, CAD, clearance adjudication). |

**Note:** Web verification was unavailable during this research session. Competitor-specific claims should be validated against current product pages before making strategic decisions based on competitive positioning. The feature landscape analysis and categorization (table stakes vs differentiators vs anti-features) is high-confidence because it is based on stable industry patterns, not rapidly-changing product features.

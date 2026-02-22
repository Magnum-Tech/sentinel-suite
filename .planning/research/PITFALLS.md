# Domain Pitfalls

**Domain:** Security operations / guard management / emergency management platform (multi-tenant, regulated, real-time)
**Project:** Sentinel Suite
**Researched:** 2026-02-22
**Overall Confidence:** MEDIUM (training-data-driven; no live source verification available during this research pass)

---

## Critical Pitfalls

Mistakes that cause rewrites, data breaches, compliance failures, or customer loss.

---

### Pitfall 1: Tenant Isolation Bypass via Missing RLS on New Tables/Views

**What goes wrong:** PostgreSQL Row-Level Security (RLS) is enabled on initial tables but forgotten when new tables, views, materialized views, or functions are added later. A developer adds a `dispatch_notes` table, forgets `ALTER TABLE dispatch_notes ENABLE ROW LEVEL SECURITY` and `CREATE POLICY`, and every tenant can read every other tenant's dispatch notes. In a CUI-PHYS environment, this is a reportable security incident.

**Why it happens:** RLS is opt-in per table. PostgreSQL does not enforce RLS by default --- new tables are born wide-open. As the codebase grows from 10 tables to 100+, the surface area for missed policies grows linearly. Views and functions that use `SECURITY DEFINER` can bypass RLS entirely if not carefully scoped. Materialized views bake data from all tenants into a single artifact unless explicitly filtered.

**Consequences:**
- Cross-tenant data leakage (CUI-PHYS breach)
- DOE/DCSA compliance failure --- audit trail shows unauthorized data access
- Customer trust destruction --- a single incident can end a GOCO contract
- Potential DFARS 252.204-7012 reporting obligation (cyber incident on covered contractor information systems)

**Prevention:**
1. **Database migration gate:** Every migration script that creates a table or view MUST include RLS policy creation. Build a CI check (a SQL linter or custom script) that scans for `CREATE TABLE` without a corresponding `ENABLE ROW LEVEL SECURITY` and `CREATE POLICY` in the same migration.
2. **Superuser bypass awareness:** Application database roles MUST NOT be superusers. RLS is bypassed for superuser roles. Use a dedicated `app_role` with `NOINHERIT` and explicit grants.
3. **`force_row_level_security` on tables:** Set `ALTER TABLE ... FORCE ROW LEVEL SECURITY` so that even the table owner is subject to policies. Without this, the table owner bypasses RLS.
4. **Integration test suite:** Every API endpoint test runs as two different tenant contexts and asserts zero cross-tenant data leakage. This is not optional --- it is the primary safety net.
5. **`current_setting('app.current_tenant_id')` standardization:** All RLS policies reference a single session variable. Document this pattern in the first migration and enforce it via code review checklist.

**Detection (warning signs):**
- A migration creates a table without touching `pg_policy`
- An API test passes but never asserts tenant isolation
- A developer uses a superuser connection string in development
- A query plan shows a sequential scan on a large table without a tenant filter predicate

**Phase relevance:** Phase 1 (Platform Core). This MUST be in the first sprint of database work. Every subsequent module inherits this pattern or inherits the vulnerability.

**Confidence:** HIGH --- well-documented PostgreSQL behavior, multiple public post-mortems of RLS bypass in multi-tenant SaaS.

---

### Pitfall 2: Hierarchical Tenancy Creates Implicit Data Sharing Bugs

**What goes wrong:** Sentinel Suite's four-tier hierarchy (Platform > Operator > Subcontractor > Site) means RLS policies cannot be simple `WHERE tenant_id = current_tenant()`. An Operator must see data from all their Subcontractors and Sites. A Subcontractor must see only their assigned Sites. A Platform admin sees everything. Simple equality-based RLS policies either over-share (subcontractor sees sibling subcontractor data) or under-share (operator cannot see subcontractor site data).

**Why it happens:** Developers model tenancy as a flat `tenant_id` column and then bolt on hierarchy later. The hierarchy creates a tree of visibility permissions that changes based on the viewer's position in the tree. Recursive CTEs in RLS policies are technically possible but destroy query performance.

**Consequences:**
- Subcontractor A sees Subcontractor B's officer roster (competitive intelligence leak)
- Operator loses visibility into subcontracted sites (operational blind spot)
- Performance collapse as hierarchy depth increases and RLS policies execute per-row

**Prevention:**
1. **Denormalized tenant path column:** Store a materialized path (e.g., `tenant_path ltree` or `tenant_ancestors uuid[]`) on every row alongside `tenant_id`. RLS policies use `@>` (contains) or array overlap operators instead of recursive joins.
2. **`ltree` extension:** PostgreSQL's `ltree` extension is purpose-built for hierarchical path queries. Store `platform.operator.subcontractor.site` as an ltree value. RLS policy becomes `WHERE row_tenant_path <@ current_user_path()` for downward visibility. GiST index on ltree columns keeps it fast.
3. **Precomputed visibility sets:** For each authenticated session, compute the set of tenant IDs the user can access and store in a session variable (`app.visible_tenants`). RLS policy becomes `WHERE tenant_id = ANY(current_setting('app.visible_tenants')::uuid[])`. Compute once at login, not per query.
4. **Test matrix:** Build a test matrix covering every combination of viewer tier and data tier (Platform sees all, Operator sees own + subcontractors + sites, Subcontractor sees own + assigned sites only, Site sees own only). Automate this.

**Detection:**
- A subcontractor user reports seeing data they should not
- Query plans show nested loop joins on tenant hierarchy tables within RLS evaluation
- Performance degrades as tenant tree deepens

**Phase relevance:** Phase 1 (Platform Core, data model). The `ltree` or array-path decision must be made before the first module table is created.

**Confidence:** HIGH --- hierarchical multi-tenancy is a well-studied problem; ltree is a mature PostgreSQL extension.

---

### Pitfall 3: Immutable Audit Log Becomes a Performance and Storage Crisis

**What goes wrong:** The requirement for "100% of data-modifying actions" captured in an immutable audit log sounds simple. In practice, a busy operations center generating 50-100 events per minute per site, across 50 sites, produces 360K+ audit records per day. Within months, the audit table becomes the largest table in the database, queries slow to unusable, and storage costs spiral. Worse: because the log is immutable (append-only, no DELETE), you cannot clean it up without violating the immutability guarantee.

**Why it happens:** Developers treat the audit log as "just another table" without planning for write volume, read patterns, or retention. The audit table gets the same indexes, same tablespace, and same backup strategy as transactional data.

**Consequences:**
- Database backup times increase 10x (audit log dominates backup size)
- Audit log queries (needed for compliance reporting) timeout
- Storage costs escalate unpredictably
- Temptation to "just add a DELETE" for old records --- violating the immutability contract and failing audits

**Prevention:**
1. **Table partitioning from day one:** Partition the audit log by month using PostgreSQL native declarative partitioning (`PARTITION BY RANGE (created_at)`). Old partitions can be detached and moved to cold storage (compressed, read-only tablespace) without DELETE.
2. **Separate tablespace:** Put audit log partitions on a separate tablespace with different storage characteristics (cheaper, higher-latency storage for cold partitions).
3. **Write-optimized schema:** The audit log table should be append-only with minimal indexes. Use `BRIN` (Block Range Index) on `created_at` and `tenant_id` instead of B-tree --- BRIN indexes are tiny and perfect for append-only, time-ordered data.
4. **Async write path:** Audit log writes should not be in the transaction critical path. Use `pg_notify` or an application-level event to write audit records asynchronously. If the audit write fails, the transaction should still succeed but the failure must be captured and alerted on.
5. **Retention policy design:** Define retention tiers: hot (last 90 days, fully indexed), warm (90 days - 2 years, partitioned, minimal indexes), cold (2+ years, detached partitions in compressed storage). Document this in the compliance architecture so auditors understand the lifecycle.

**Detection:**
- Audit table exceeds 50% of total database size within 6 months
- `pg_stat_user_tables` shows the audit table dominating sequential scans
- Backup duration increases week over week

**Phase relevance:** Phase 1 (Platform Core). Partitioning strategy must be decided before the first audit record is written. Retrofitting partitioning on a large, immutable table is painful.

**Confidence:** HIGH --- standard PostgreSQL operational knowledge.

---

### Pitfall 4: Real-Time Ops Center WebSocket Architecture Fails at Multi-Site Scale

**What goes wrong:** The ops center works perfectly with 5 users watching 1 site. When Marcus (multi-site ops manager) opens a view spanning 20 sites, the server must fan out updates from all 20 sites to his connection. When 10 dispatchers each watch different site subsets, the server must maintain per-connection subscription sets. Naive implementations (broadcast everything, let the client filter) waste bandwidth and leak data across tenants. Sophisticated implementations (server-side filtering per connection) create CPU-bound bottleneck on the WebSocket server.

**Why it happens:** Real-time features are prototyped with simple pub/sub (one channel per site, client subscribes to N channels). This works in dev. In production, the combinatorial explosion of (users x sites x event types) overwhelms the subscription management layer. Additionally, the WebSocket server becomes a single point of failure --- if it restarts, all clients disconnect and must reconnect simultaneously (thundering herd).

**Consequences:**
- Multi-site dispatchers see stale data or miss critical events
- WebSocket server OOM or CPU saturation under load
- Thundering herd on server restart overwhelms reconnection capacity
- Cross-tenant data leakage if subscription filtering is client-side

**Prevention:**
1. **Server-side subscription filtering is non-negotiable:** Never send data to a client and let the client decide if it should see it. The server must know each connection's tenant scope and filter before sending. This is a security requirement, not just an optimization.
2. **Redis Pub/Sub or PostgreSQL LISTEN/NOTIFY as message backbone:** Use Redis pub/sub with channel-per-tenant (not channel-per-site) as the fan-out layer. The WebSocket server subscribes to the tenant channels relevant to connected users and filters per-connection. This avoids N*M subscription explosion.
3. **Exponential backoff with jitter on reconnect:** Clients must implement reconnection with exponential backoff and random jitter. Without jitter, all clients reconnect at the same intervals (synchronized thundering herd). Libraries like `reconnecting-websocket` exist but verify they implement jitter.
4. **Heartbeat and stale connection cleanup:** Server-side heartbeat (ping/pong every 30s) with automatic disconnection of unresponsive clients. Without this, phantom connections accumulate and consume server memory.
5. **State recovery on reconnect:** When a client reconnects, it must receive the current state snapshot, not just future events. Design the system so that reconnection triggers a full state push for the client's scope, then switches to incremental updates. Without this, a disconnection gap causes permanent state divergence until the user refreshes.
6. **Horizontal scaling plan:** A single WebSocket server cannot scale indefinitely. Plan for sticky sessions (client always reconnects to the same server) with Redis as the shared pub/sub backbone for cross-server message distribution. For Docker Compose v1, a single server is fine, but the architecture must not preclude adding a second.

**Detection:**
- Ops center shows stale unit positions after network hiccup
- Memory usage of WebSocket process grows monotonically over hours
- Multi-site view loads slowly or drops updates
- Client console shows rapid reconnect/disconnect cycles

**Phase relevance:** Phase 1 (Unified Operations Center). The subscription filtering and reconnect architecture must be designed before the ops center is built. Retrofitting server-side filtering onto a client-side filtering architecture is a rewrite.

**Confidence:** HIGH --- well-documented patterns in real-time systems engineering.

---

### Pitfall 5: Last-Write-Wins Collaborative Editing Causes Silent Data Loss

**What goes wrong:** The PROJECT.md specifies "multi-dispatcher collaborative presence: last-write-wins with real-time visual indicators." In practice, last-write-wins (LWW) means Dispatcher A updates a unit's status to "en route" and Dispatcher B updates the same unit's status to "on scene" 200ms later --- A's update is silently lost. The presence indicators help humans avoid this, but under high-tempo operations (active incident, multiple units moving), dispatchers will step on each other's writes regularly. Unlike a collaborative document editor where lost edits are annoying, lost dispatch status updates can mean an officer does not receive backup.

**Why it happens:** LWW is chosen because it is simple and avoids the complexity of CRDTs or operational transforms. The assumption is that presence indicators will prevent conflicts. Under stress, dispatchers do not check presence indicators --- they act.

**Consequences:**
- Silent loss of dispatch commands during high-tempo incidents
- Unit status diverges between what dispatchers see (stale local state) and actual state
- Audit log correctly records both writes, but the operational consequence of the lost write already happened
- In a life-safety context (EOC activation, active shooter), a lost dispatch can mean a delayed response

**Prevention:**
1. **Field-level LWW, not record-level LWW:** Two dispatchers updating different fields on the same record should both succeed. Only same-field conflicts trigger LWW. This eliminates the majority of real-world conflicts.
2. **Conflict notification:** When LWW resolves a conflict, push a real-time notification to the "losing" dispatcher: "Your update to Unit 7 status was overwritten by Dispatcher B." This lets them re-evaluate and re-issue if needed.
3. **Version vectors on critical entities:** For unit status, patrol assignments, and dispatch queue entries, include a version number. On update, the client sends the version it read. If the server's current version is higher, reject the update and return the current state. The client can then present the conflict to the user. This is optimistic concurrency control, not full CRDT, and is much simpler to implement.
4. **Command bus as natural serialization point:** Since all mutations flow through the command bus, the bus handler for status-change commands can detect conflicts (version mismatch) and return a conflict event instead of silently applying LWW. This is architecturally clean given the existing command bus design.
5. **Audit log captures "overwritten by" metadata:** Every LWW resolution should record both the original value, the overwriting value, and the overwriting user. This is essential for post-incident review.

**Detection:**
- Dispatchers report "I set that unit to X but it changed back"
- Audit log shows rapid successive writes to the same field by different users
- Post-incident review reveals a gap between command issued and unit status reflected

**Phase relevance:** Phase 1 (Unified Operations Center, Command Bus). The conflict strategy must be decided when the command bus handlers are written. It is the command handler's responsibility to detect and handle conflicts, not the ops center UI's.

**Confidence:** HIGH --- well-understood distributed systems concept; specific to this project's stated architecture.

---

### Pitfall 6: Offline PWA Sync Creates Data Conflicts That Corrupt Operational Records

**What goes wrong:** An officer's phone loses signal during a patrol. They scan 15 checkpoints, draft an incident report, and mark a finding --- all queued locally. When they regain signal, the sync engine pushes everything. But while they were offline, a dispatcher reassigned them to a different patrol, a supervisor closed the incident they were reporting on, and the checkpoint configuration was updated. The sync engine must now reconcile 15 stale checkpoint scans against a patrol that no longer exists in the expected state.

**Why it happens:** Offline-first is treated as "just a queue." The mental model is: writes go to a local queue, then replay on the server when online. But the server state has diverged during the offline period. Simple replay produces orphaned records, constraint violations, or data that contradicts the current operational picture.

**Consequences:**
- Checkpoint scans attached to wrong patrol (data integrity violation)
- Incident report submission fails silently (officer believes it was submitted)
- Officer sees stale post orders and follows outdated procedures
- Sync errors accumulate in a dead-letter queue that nobody monitors

**Prevention:**
1. **Idempotent operations with server-side conflict resolution:** Every offline-queued operation must include enough context for the server to resolve it correctly. A checkpoint scan includes `{checkpoint_id, officer_id, scanned_at, patrol_id, offline_sequence_number}`. The server validates: does this patrol exist? Was this officer assigned to it at `scanned_at` time? If yes, accept. If the patrol was reassigned, attach the scan to the correct patrol based on the timestamp. Never silently discard.
2. **Monotonic offline sequence numbers:** Each offline device maintains a monotonically increasing sequence number. The server uses this to detect duplicates (same device, same sequence = duplicate) and ordering (sequence 5 before sequence 6). This prevents duplicate submissions on retry.
3. **Conflict categories with different resolution strategies:**
   - **Checkpoint scans:** Always accept, attach to the correct patrol based on timestamp. These are timestamped facts.
   - **Incident reports:** Accept as draft, flag for review if the linked incident's state changed while offline. Do NOT auto-publish.
   - **Status changes:** Reject if stale (server state has moved past the offline state). Notify the officer: "Your status update was not applied because [reason]."
   - **Post order acknowledgments:** Accept but re-prompt if the post order version changed while offline.
4. **Sync status UI on officer device:** Officers must see: (a) how many items are queued, (b) whether sync succeeded or failed, (c) specific items that need attention. A green checkmark after sync is not enough --- the officer needs to know if any of their queued items were rejected or flagged.
5. **Dead-letter queue with alerting:** Items that fail sync after N retries go to a dead-letter queue visible to supervisors. Alert on dead-letter queue depth. Do NOT silently drop failed syncs.
6. **Bandwidth-aware sync:** On reconnect, sync critical items first (incident reports, emergency actions), then routine items (checkpoint scans, DAR entries). Do not let a backlog of checkpoint scans delay an incident report submission.

**Detection:**
- Officers report "I submitted that report but it's not showing up"
- Dead-letter queue grows without alerts
- Checkpoint scans appear on wrong patrols in reports
- Sync takes minutes after extended offline periods

**Phase relevance:** Phase 1 (Security Operations Module, PWA infrastructure). The sync engine design must precede the first offline-capable feature. Retrofitting conflict resolution onto a naive queue is a rewrite.

**Confidence:** HIGH --- offline sync is an extensively documented problem space; specific conflict categories are derived from the PROJECT.md feature set.

---

### Pitfall 7: Service Worker Update Cycle Creates "Zombie" Offline Apps

**What goes wrong:** A security officer's device loads the PWA and the service worker caches the app shell. A critical update ships (new checkpoint format, updated post orders, security patch). The service worker's update cycle requires: (1) the browser to detect a new service worker, (2) the new service worker to install, (3) the old service worker to be evicted (only happens when ALL tabs close), (4) the new service worker to activate. If the officer never closes the browser tab (common on dedicated patrol devices), they run stale code indefinitely. Field officers with stale code submit data in old formats, see outdated post orders, and miss security patches.

**Why it happens:** Service worker lifecycle is designed for consumer web apps where users close tabs regularly. Security/patrol devices often run a persistent browser tab as a "kiosk" mode app. The default service worker update behavior (`skipWaiting` not called) means stale code runs until the tab closes.

**Consequences:**
- Officers operate on outdated post orders (compliance violation)
- Data submitted in old formats causes server-side validation failures
- Security patches not applied to field devices
- Mixed-version fleet: some officers on v1.2, others on v1.5, API must support both

**Prevention:**
1. **`skipWaiting()` + `clients.claim()` with user notification:** Call `skipWaiting()` in the service worker install event and `clients.claim()` in the activate event. This forces immediate takeover. BUT: the page is now running old JavaScript with a new service worker. Combine with a "New version available --- tap to refresh" banner that the officer must acknowledge.
2. **Version handshake on API calls:** Every API request includes a client version header (`X-Client-Version: 1.5.2`). The server responds with `X-Minimum-Version: 1.5.0`. If the client version is below minimum, the API returns 426 (Upgrade Required) and the client forces a reload. This is the backstop for devices that somehow dodge the service worker update.
3. **Forced refresh on critical updates:** For security patches or breaking data format changes, the server can set a "force refresh" flag that the service worker checks on every fetch. When set, the service worker serves a "Updating..." page and reloads.
4. **Device management documentation:** For GOCO deployments, recommend MDM (Mobile Device Management) policies that periodically restart the browser process. This is outside the app's control but should be documented as a deployment recommendation.

**Detection:**
- API logs show requests from old client versions days after a release
- Officers report seeing outdated post orders despite server updates
- Field-submitted data fails validation on new schema

**Phase relevance:** Phase 1 (Deployment & Infrastructure, PWA). Service worker strategy must be decided when the PWA shell is built.

**Confidence:** MEDIUM --- service worker lifecycle is well-documented; the "kiosk mode persistent tab" scenario is specific to this deployment model and drawn from training data on similar deployments.

---

## Critical Pitfalls (continued)

---

### Pitfall 8: NISPOM/DOE Audit Trail Requirements Exceed Typical Application Logging

**What goes wrong:** The platform is designed with a standard application audit log (who did what, when). A NISPOM or DOE audit requires: (a) proof that the audit log itself cannot be tampered with (not just "we don't DELETE from it"), (b) evidence of access control enforcement (not just "we have RBAC"), (c) demonstrable separation of duties (the person who configures the system cannot also approve their own configuration), (d) media sanitization procedures for any storage that held CUI. The development team builds a great audit log but cannot prove its immutability to an auditor because the database administrator could theoretically modify it.

**Why it happens:** Developers conflate "append-only application log" with "tamper-evident audit trail." NISPOM (32 CFR Part 117) and NIST SP 800-171 (which governs CUI protection) require demonstrable integrity of audit records --- meaning you must be able to prove records were not modified after creation, not just assert that your application does not modify them.

**Consequences:**
- DOE facility security officer rejects the platform during security assessment
- DCSA audit finding for inadequate audit trail integrity
- Expensive remediation under time pressure during an active audit
- Loss of credibility with GOCO customers who prioritize compliance

**Prevention:**
1. **Cryptographic hash chain on audit records:** Each audit record includes a SHA-256 hash of the previous record's hash + current record's content. This creates a tamper-evident chain --- any modification to a historical record breaks the chain from that point forward. This is the minimum bar for demonstrating immutability to a technical auditor.
2. **Separate audit database role:** The application role that writes audit records has INSERT only (no UPDATE, no DELETE) on the audit table. A separate, tightly controlled role (used only by automated integrity checks) can SELECT. No role has UPDATE or DELETE. Document this in the security architecture.
3. **Periodic integrity verification:** A scheduled job verifies the hash chain integrity and alerts on any break. The verification results are themselves logged (creating a meta-audit trail).
4. **NIST SP 800-171 control mapping:** Map each audit log feature to specific NIST SP 800-171 controls (3.3.1 through 3.3.2 for audit, 3.1.1 through 3.1.22 for access control). Maintain this mapping document as a living artifact. Auditors expect to see control-to-implementation traceability.
5. **Separation of duties enforcement:** System administrators cannot approve their own role changes, cannot modify audit configuration, and cannot access audit records through the application (only through controlled database access with additional authentication). Build this into the RBAC model from day one.

**Detection:**
- Security assessment questionnaire asks "How do you ensure audit log integrity?" and the answer is "We don't DELETE from the table"
- No hash chain or external verification mechanism exists
- A single admin role can configure RBAC AND approve configurations AND modify audit settings

**Phase relevance:** Phase 1 (Platform Core, Audit subsystem). The hash chain must be designed with the audit table schema. Adding it retroactively requires reprocessing every existing record.

**Confidence:** MEDIUM --- NIST SP 800-171 requirements are well-documented; specific NISPOM audit expectations are drawn from training data. Flag for validation with actual DOE FSO requirements.

---

### Pitfall 9: OSHA Recordkeeping Automation Introduces Liability When Classification Is Wrong

**What goes wrong:** The Safety Module automates OSHA 300/300A/301 form population. The system classifies incidents based on form inputs and auto-populates the OSHA log. But OSHA recordkeeping classification requires human judgment --- "Is this a recordable injury?" depends on medical treatment type (first aid vs. medical treatment), work-relatedness determination, and specific regulatory exceptions. An automated system that classifies incorrectly exposes the customer to OSHA citation for inaccurate recordkeeping (29 CFR 1904), which is a separate violation from the underlying incident.

**Why it happens:** Developers see OSHA forms as data entry automation. In reality, OSHA 300 log classification is a compliance determination that requires trained human judgment. The forms are straightforward; the classification decision is not.

**Consequences:**
- Customer receives OSHA citation for willful recordkeeping violation (penalties up to $156K+ per violation as of 2024 adjustments)
- Platform is seen as the source of the error, damaging trust
- Liability question: did the platform's classification logic cause the misclassification?

**Prevention:**
1. **Assist, never classify:** The system should auto-populate known fields (date, employee info, location, description) but NEVER auto-determine recordability or classification. Present the classification decision as an explicit human step with guidance text explaining the criteria. The UI should say "Based on the information provided, this MAY be recordable. Review the following criteria and make your determination."
2. **Classification decision audit trail:** Record who made the classification determination, when, and what information they reviewed. This protects the customer if challenged --- they can show a deliberate, documented decision process.
3. **Annual summary lockdown:** The 300A annual summary requires authorized signature and posting. Build a workflow that prevents modification after signature and tracks the posting period (Feb 1 - Apr 30). Missed posting is a common citation trigger.
4. **Disclaimer in the application:** Explicitly state that the system assists with recordkeeping but does not provide compliance advice. The customer's safety officer is responsible for classification accuracy.

**Detection:**
- The system has a "classify" button that auto-determines recordability
- No human confirmation step between incident entry and OSHA log entry
- Annual summary generation has no signature/approval workflow

**Phase relevance:** Phase 1 (Safety Module) if Safety is in Phase 1; otherwise the phase that introduces OSHA 300 management. This is a design decision, not a code change --- must be addressed in requirements.

**Confidence:** HIGH --- OSHA recordkeeping requirements (29 CFR 1904) are well-established and stable.

---

### Pitfall 10: Command Bus + Event Bus Architecture Oscillates Between Over-Engineering and Under-Engineering

**What goes wrong (over-engineering):** The team builds a full CQRS/ES (Command Query Responsibility Segregation / Event Sourcing) implementation with separate read/write databases, event stores, projections, and saga orchestrators. For a v1 product with a solo developer, this creates enormous accidental complexity: debugging requires reconstructing state from event streams, every new feature requires writing event handlers and projections, and the development velocity drops to a crawl.

**What goes wrong (under-engineering):** The team builds the command bus as a thin function dispatcher and the event bus as EventEmitter-style in-process pub/sub. When the first cross-module requirement appears (dispatch command creates patrol record + DAR entry + ops center update + notification), the handlers become tangled, error handling is ad-hoc (if the notification fails, does the patrol record roll back?), and there is no replay capability for failed events.

**Why it happens:** "Command bus" and "event bus" are loaded terms that invoke enterprise architecture patterns (Axon, MassTransit, NServiceBus) designed for large teams and distributed systems. Solo developer projects need the fan-out behavior without the distributed systems ceremony.

**Consequences (over-engineering):**
- 3x development time for every feature
- Debugging becomes archaelogy through event streams
- Solo developer spends more time on infrastructure than product
- v1 never ships

**Consequences (under-engineering):**
- Cross-module operations fail partially (patrol created, notification lost, no retry)
- No way to replay failed events
- Audit log misses events that failed during fan-out
- "Polymorphic dispatch" (a stated requirement) becomes spaghetti of direct function calls

**Prevention (the Goldilocks zone):**
1. **In-process, persistent event outbox:** Commands execute in a database transaction. As part of the same transaction, events are written to an `event_outbox` table. A background processor reads the outbox and dispatches to handlers. This gives you: atomic command + event recording, at-least-once delivery, replay capability for failed events. This is NOT full event sourcing --- you are not rebuilding state from events. The outbox is a reliable fan-out mechanism.
2. **Synchronous command handler, asynchronous event handlers:** The command handler executes the primary action (create patrol record) synchronously within the transaction. Event handlers (update ops center, send notification, create DAR stub) run asynchronously via the outbox processor. If a notification handler fails, the patrol record is already committed. The failed event stays in the outbox for retry.
3. **Dead-letter handling from day one:** Events that fail after N retries go to a dead-letter table with the error context. Build an admin UI for dead-letter inspection and retry. Do NOT build this later --- you will need it within the first month of operations.
4. **Event schema registry:** Define event types as TypeScript interfaces from day one. `PatrolStartedEvent`, `DispatchCreatedEvent`, `UnitStatusChangedEvent`. Do not use generic `{type: string, payload: any}`. Typed events are the primary guardrail against event bus chaos.
5. **No separate read database (v1):** Read and write from the same PostgreSQL instance. CQRS read models add complexity that is not justified until query patterns diverge significantly from write patterns. This can be added in v2 if needed.

**Detection (over-engineering):**
- More than 3 infrastructure files (event store, projections, saga coordinator) before the first feature works
- Debugging requires manually reading event streams
- Feature development velocity decreasing despite growing codebase

**Detection (under-engineering):**
- Cross-module operations use direct function calls instead of events
- No outbox table; events fire-and-forget in process
- Failed event handlers cause silent data inconsistency
- Adding a new subscriber to an existing event requires modifying the publisher

**Phase relevance:** Phase 1 (Command + Event Bus Architecture). This is the architectural spine of the platform. The outbox pattern must be the first infrastructure code written.

**Confidence:** HIGH --- transactional outbox is a well-proven pattern (Debezium documentation, Microsoft eShop reference architecture, Chris Richardson's microservices patterns). Specific to this project's stated architecture.

---

### Pitfall 11: Scheduling Engine Complexity Explodes When Business Rules Accumulate

**What goes wrong:** The scheduling engine starts simple: assign officers to posts for shifts. Then business rules accumulate: licensing compliance gates (officer must have armed guard card for armed post), overtime avoidance (prefer officers under 40 hours), seniority-based assignment, site-specific training requirements, consecutive-day limits, mandatory rest periods between shifts, officer availability preferences, subcontractor allocation quotas, and contract minimum staffing requirements. Each rule interacts with every other rule. The 10th rule does not add 10% complexity --- it adds 100% complexity because it must be evaluated against all combinations of the previous 9 rules.

**Why it happens:** Scheduling is a constraint satisfaction problem (CSP). CSPs have exponential worst-case complexity. Each new constraint prunes the solution space, but the interactions between constraints create non-obvious failure modes: "There is no valid schedule that satisfies all constraints" is a common outcome that the system must handle gracefully.

**Consequences:**
- Schedule generation takes minutes or hours (timeout in production)
- System reports "no valid schedule" when a valid schedule exists but the solver cannot find it
- Users work around the system by manually overriding constraints, undermining the compliance value
- Gap detection fires false positives because the constraint solver is too restrictive

**Prevention:**
1. **Hard constraints vs. soft constraints:** Classify every rule as hard (must satisfy --- licensing, rest periods, maximum hours) or soft (prefer to satisfy --- seniority, overtime avoidance, preferences). Hard constraints are enforced; soft constraints are scored. This is the fundamental design decision.
2. **Manual-first, automation-assisted:** v1 scheduling should be manual assignment with automated validation. The system checks the proposed schedule against constraints and reports violations. It does NOT generate schedules automatically. Auto-generation is a v2 feature after the constraint model is validated with real customers.
3. **Gap detection as a read operation:** "Show me uncovered posts" is a query, not a scheduling operation. It scans the schedule and identifies posts with no assigned officer for any shift. This is simple, fast, and high-value. Build this first.
4. **Constraint evaluation as a separate service:** When a scheduling action is attempted (assign officer X to post Y for shift Z), evaluate constraints independently and return a pass/fail/warning for each. `{licensing: PASS, overtime: WARNING (38 of 40 hrs), rest_period: PASS, training: FAIL (missing Site Access Training)}`. The UI shows all results and lets the supervisor override soft constraints with documented justification.
5. **Never build a general-purpose constraint solver for v1:** Libraries like OptaPlanner (JVM) or OR-Tools (Python/C++) exist for constraint solving, but they are wrong-stack for a Node.js/TypeScript project and add enormous complexity. For v1, evaluate constraints one-by-one against a proposed assignment. This is O(constraints * assignments), not O(2^constraints).

**Detection:**
- Schedule generation takes more than 2 seconds
- Users routinely override constraint warnings (constraints too restrictive or too many false positives)
- "No valid schedule" errors increase as more constraints are added
- Scheduling code has nested loops deeper than 3 levels

**Phase relevance:** Phase 1 (Post & Shift Scheduling Module). The hard/soft constraint classification and manual-first approach must be decided in requirements. Building auto-generation first and then trying to add manual override is backwards.

**Confidence:** HIGH --- constraint satisfaction problems are well-studied in operations research; the manual-first approach is validated by the success of tools like WhenIWork and Deputy that started with manual scheduling.

---

## Moderate Pitfalls

---

### Pitfall 12: AI-Assisted Report Writing in Evidentiary Context Creates Legal Discovery Risk

**What goes wrong:** AI generates an incident report narrative. The officer edits it and the supervisor approves it. In subsequent litigation or investigation, opposing counsel demands: (a) the original AI output, (b) every edit the officer made, (c) the prompts/context sent to the AI, (d) the AI model version and configuration. The "full chain of custody" requirement in PROJECT.md addresses (a) and (b), but most implementations miss (c) and (d). Furthermore, if the AI hallucinates details that the officer does not catch and the supervisor does not catch, the signed report contains fabricated information attributed to the officer.

**Why it happens:** Developers focus on the UX (officer submits notes, AI generates draft, officer edits) and treat the AI as a productivity tool. In a regulated/evidentiary context, the AI output is a document in the chain of custody, and the generation process itself is discoverable.

**Consequences:**
- Discovery request reveals AI-generated content that was not flagged as AI-generated in the final report
- Hallucinated details in a report used as evidence in criminal proceedings or civil litigation
- Officer's credibility destroyed: "Did you write this report or did a computer?"
- Customer liability for submitting AI-generated content to DCSA or DOE without disclosure

**Prevention:**
1. **Store the complete generation context:** For every AI-generated draft, store: input (dispatch context + officer notes), model identifier and version, system prompt, output (raw AI response), timestamp. This is the chain of custody for the AI artifact itself.
2. **Visible AI attribution in the report metadata:** The final report should carry metadata indicating it was AI-assisted. This is not optional --- it is a defensibility requirement. The metadata should say "Initial draft generated by [model] on [date]; edited by [officer] on [date]; approved by [supervisor] on [date]."
3. **Diff between AI output and final report:** Store and display a diff showing exactly what the officer changed from the AI draft. This demonstrates human review and editorial judgment. If the officer changed nothing, that itself is a finding worth flagging.
4. **Hallucination guardrails:** The AI prompt must instruct the model to ONLY use information present in the dispatch context and officer notes. The prompt should explicitly forbid fabricating details (names, times, descriptions) not present in the input. The officer review step should include a checklist: "Verify all names, times, locations, and descriptions in this report against your field notes."
5. **"AI confidence" is not the right framing:** Do NOT show a "confidence score" on AI-generated content. The officer either verifies the content is accurate or they do not. Confidence scores create a false sense that high-confidence content does not need review.
6. **Opt-out capability:** Customers must be able to disable AI-assisted report writing entirely. Some GOCO customers may prohibit AI-generated content in their security documentation. This must be a tenant-level configuration.

**Detection:**
- AI generation context (prompts, model version) is not stored alongside the output
- Final reports do not indicate AI assistance in their metadata
- No diff between AI draft and final version is preserved
- Officers routinely approve AI drafts without edits (suggests insufficient review)

**Phase relevance:** Phase 1 (AI-Assisted Incident Report Writing). The storage schema for AI artifacts must be designed with the AI feature, not bolted on.

**Confidence:** MEDIUM --- the legal discovery implications are drawn from training data on AI in legal/regulatory contexts. Specific case law on AI-assisted security reports is nascent. Flag for validation with legal counsel.

---

### Pitfall 13: SARA Title III Reporting Thresholds Are Jurisdiction-Specific and Change Annually

**What goes wrong:** The Chemical/Hazmat/SDS Management module tracks SARA Title III (EPCRA) reporting thresholds. Developers hard-code EPA Extremely Hazardous Substance (EHS) thresholds from the current year's list. But: (a) thresholds vary by chemical and are updated periodically, (b) Threshold Planning Quantities (TPQs) and Reportable Quantities (RQs) are different values used for different SARA sections, (c) state-level SERC requirements may be more stringent than federal, (d) DOE sites have additional DOE Order 151.1D requirements that layer on top of SARA.

**Why it happens:** Developers treat chemical thresholds as static reference data. In reality, they are regulatory data that changes and varies by jurisdiction and facility type.

**Consequences:**
- Customer fails to report because the system says they are below threshold (when they are not)
- Customer over-reports, creating unnecessary regulatory burden and facility attention
- DOE-specific requirements missed entirely
- Annual Tier II report generated with wrong thresholds

**Prevention:**
1. **Administrator-configurable thresholds, not hard-coded:** Store thresholds as editable reference data per chemical per facility. Pre-populate with federal defaults but allow site-specific overrides. The customer's environmental compliance officer sets the thresholds, not the developer.
2. **Threshold source attribution:** For each threshold value, record the source (EPA 40 CFR 355 Appendix A, state SERC regulation, DOE Order, customer-specified). This is audit trail for threshold decisions.
3. **No auto-determination of reporting obligation:** The system calculates current inventory against thresholds and flags "above threshold" or "below threshold." It does NOT determine whether reporting is required --- that involves work-relatedness, mixture calculations, and exemptions that require human judgment. Same pattern as OSHA: assist, never determine.
4. **Annual review workflow:** Build a workflow that prompts the environmental compliance officer to review and confirm thresholds annually. Stale thresholds are a compliance risk.

**Detection:**
- Threshold values are hard-coded in application code or seed data with no admin UI
- No source attribution on threshold values
- No annual review/confirmation workflow

**Phase relevance:** Applies to the Chemical/Hazmat/SDS Management Module phase. Design the threshold data model as configurable reference data from the start.

**Confidence:** MEDIUM --- SARA Title III structure is well-known; DOE-specific overlay requirements are drawn from training data. Flag for validation with DOE environmental compliance SME.

---

### Pitfall 14: ICS Form Generation Assumes Static Data When ICS Is Inherently Dynamic

**What goes wrong:** The Emergency Management module generates ICS forms (ICS 202-214). Developers build form generation as a snapshot: pull current data, populate PDF template, export. But ICS is an operational system --- the ICS 207 (Organization Chart) changes as resources are assigned and reassigned. The ICS 215 (Operational Planning Worksheet) evolves through operational periods. Generating static PDFs from current state misses the temporal dimension: auditors and after-action reviewers need to see the ICS 207 as it existed at hour 3 of the incident, not just the final version.

**Why it happens:** ICS forms look like simple templates. In practice, they are versioned operational documents that evolve through an incident's lifecycle across operational periods.

**Consequences:**
- After-action review cannot reconstruct the organizational structure at a specific point in the incident
- HSEEP after-action report lacks temporal evidence of ICS implementation
- Generated forms do not match what was actually in effect during a given operational period

**Prevention:**
1. **Version ICS forms per operational period:** Each operational period produces a new version of applicable ICS forms. Store each version as an immutable snapshot with the operational period timestamp. The current version is the latest; all previous versions are accessible.
2. **Operational period as a first-class entity:** Model the operational period (typically 12 hours but configurable) as a core entity in the EOC data model. ICS forms, resource assignments, and situation reports are all scoped to an operational period.
3. **Form generation from versioned data, not live data:** When generating an ICS 202 for operational period 3, pull data as of the end of operational period 3, not current data. This requires temporal queries or snapshotted data per operational period.
4. **Demobilization tracking:** ICS 221 (Demobilization Checkout) is frequently forgotten. Build demobilization as a first-class workflow, not an afterthought. Resources that are never formally demobilized create phantom entries in accountability tracking.

**Detection:**
- ICS forms can only be generated for current state, not historical operational periods
- No operational period entity in the data model
- After-action reports reference ICS forms that do not match the incident timeline

**Phase relevance:** Phase 1 (Emergency Management Module). The operational period data model must be designed before ICS form generation is built.

**Confidence:** MEDIUM --- ICS/NIMS structure is well-documented (FEMA IS courses); specific implementation patterns are drawn from training data. HSEEP after-action requirements are stable.

---

### Pitfall 15: Field-Level Encryption Destroys Query Capability on Encrypted Fields

**What goes wrong:** The PROJECT.md requires field-level encryption for medical restrictions, disciplinary records, and clearance indicators. Developers encrypt these fields with AES-256-GCM at the application layer. Now: (a) you cannot search for "all officers with medical restrictions affecting armed post assignment" because the medical restriction field is opaque ciphertext in the database, (b) you cannot index encrypted fields, (c) RLS policies cannot filter on encrypted field values, (d) reporting on disciplinary trends requires decrypting every record in the application layer.

**Why it happens:** Encryption and queryability are fundamentally in tension. Strong encryption makes data opaque to the database engine. Developers encrypt sensitive fields without considering which operations need to be performed on those fields.

**Consequences:**
- Compliance queries on sensitive fields require full table scans with application-layer decryption
- Reporting features for sensitive data are orders of magnitude slower
- Licensing compliance gate cannot check clearance indicators without decryption
- RLS cannot enforce field-level visibility because it operates at the database layer on ciphertext

**Prevention:**
1. **Separate encrypted storage from queryable metadata:** Store an encrypted blob AND queryable metadata columns. For medical restrictions: `medical_restriction_encrypted` (full detail, encrypted) + `has_medical_restriction` (boolean, plaintext) + `restriction_affects_armed` (boolean, plaintext). The metadata enables queries without exposing the sensitive detail.
2. **RBAC for field visibility, encryption for data-at-rest protection:** Field-level encryption protects against database compromise (DBA reads raw data, backup theft). It does NOT replace access control. Use RLS + application-layer RBAC to control who can see decrypted values in the application. Use encryption to protect the values in the database itself.
3. **Encryption key management design:** Where do encryption keys live? Not in the database. Not in the application config file. Use a secrets manager (HashiCorp Vault for self-hosted, or environment-injected secrets for Docker Compose). Key rotation must be possible without re-encrypting every record simultaneously (use envelope encryption: data encrypted with DEK, DEK encrypted with KEK, rotate KEK).
4. **pgcrypto vs. application-layer encryption:** Use application-layer encryption (encrypt before INSERT, decrypt after SELECT). `pgcrypto` encrypts at the database layer, which means the database process handles plaintext briefly and keys must be sent to the database. Application-layer encryption ensures plaintext never reaches the database process.

**Detection:**
- Queries on sensitive fields require `WHERE decrypt(field, key) = 'value'` (catastrophic for performance)
- No queryable metadata columns alongside encrypted fields
- Encryption keys stored in application config or environment variables without a secrets manager
- Reporting on encrypted fields takes 10x longer than equivalent unencrypted reports

**Phase relevance:** Phase 1 (Platform Core, data model). The encrypted field schema design must be decided before the personnel module writes its first migration.

**Confidence:** HIGH --- encryption/queryability tradeoff is a well-understood database design problem.

---

## Minor Pitfalls

---

### Pitfall 16: White-Label Client Portal CNAME/TLS Provisioning Becomes an Operations Burden

**What goes wrong:** Each vendor tenant gets custom domain support via CNAME with automated TLS provisioning. This requires: DNS verification, certificate issuance (Let's Encrypt), certificate renewal, and handling of misconfigured DNS. At 10 tenants, this is manageable. At 100 tenants, certificate renewal failures, DNS propagation delays, and customer misconfiguration create a steady stream of support tickets.

**Prevention:**
1. **Defer custom domains to v2.** v1 uses subdomains (`acme.sentinel.app`) with a wildcard TLS certificate. Custom domains are a nice-to-have, not a v1 requirement.
2. **If custom domains are v1:** Use a reverse proxy (Caddy or Traefik) with automatic ACME certificate management. Build a health check that verifies DNS + TLS for each custom domain daily and alerts on failures.

**Phase relevance:** Client Portal Module. Complexity is operational, not architectural.

**Confidence:** HIGH --- standard SaaS operational pattern.

---

### Pitfall 17: CSV Import Wizards Without Validation Create Garbage-In-Garbage-Out

**What goes wrong:** The CSV import wizard for personnel, posts, and schedules accepts data without thorough validation. Imported officers have duplicate badge numbers, imported posts reference nonexistent buildings, imported schedules assign officers to posts they are not licensed for. The data enters the system clean-looking but violates business rules that the normal UI enforces.

**Prevention:**
1. **Import runs through the same validation as manual entry.** Every imported row must pass the same business rule checks that a form submission would. Failed rows are reported individually with specific error messages.
2. **Dry-run mode:** Import wizard has a "preview" step that validates all rows and reports errors BEFORE committing any data. The user sees: "247 of 250 rows valid. 3 rows have errors: [details]."
3. **Idempotent imports:** Running the same import twice does not create duplicates. Use a natural key (badge number, post code) to detect existing records and offer update-or-skip options.

**Phase relevance:** Phase 1 (Platform Core, migration tooling). Build the validation pipeline before the first customer migration.

**Confidence:** HIGH --- universal data import problem.

---

### Pitfall 18: Escalation Rules Without Rate Limiting Create Notification Storms

**What goes wrong:** A misconfigured escalation rule triggers on "overdue patrol" with a 5-minute check interval and a notification to the site supervisor. A GPS outage causes all 20 patrols at a site to appear overdue simultaneously. The supervisor receives 20 SMS messages every 5 minutes until the outage resolves. Multiply by sites and notification targets.

**Prevention:**
1. **Notification deduplication window:** Same alert type + same target + same entity within a configurable window (e.g., 30 minutes) = suppressed duplicate. First notification includes a count: "3 patrols overdue at Site Alpha."
2. **Rate limiting per target:** Maximum N notifications per target per hour. After the limit, queue remaining and send a summary: "12 additional alerts suppressed. View in dashboard."
3. **Escalation circuit breaker:** If more than N escalations fire within M minutes for the same site, pause escalations and notify the site administrator: "Escalation storm detected --- review escalation rules for Site Alpha."

**Phase relevance:** Phase 1 (Notification infrastructure, escalation rules). Build rate limiting before enabling customer-configurable escalations.

**Confidence:** HIGH --- standard alerting system design pattern.

---

## Phase-Specific Warnings

| Phase Topic | Likely Pitfall | Mitigation | Ref |
|---|---|---|---|
| Platform Core (data model) | Flat tenant_id without hierarchy support | Use ltree or array-path from first migration | #2 |
| Platform Core (audit) | Audit log without partitioning or hash chain | Partition by month, BRIN indexes, hash chain from day one | #3, #8 |
| Platform Core (encryption) | Encrypted fields without queryable metadata | Design metadata columns alongside encrypted columns | #15 |
| Command + Event Bus | Over-engineering (full CQRS/ES) or under-engineering (EventEmitter) | Transactional outbox pattern; typed event schemas | #10 |
| Unified Operations Center | Client-side subscription filtering (security hole) | Server-side filtering, Redis pub/sub backbone | #4 |
| Unified Operations Center | Silent LWW data loss during high-tempo ops | Field-level LWW, version vectors, conflict notification | #5 |
| Security Operations (PWA) | Naive offline queue without conflict resolution | Idempotent operations, category-specific resolution, dead-letter queue | #6 |
| Security Operations (PWA) | Stale service worker on persistent patrol devices | skipWaiting + version handshake on API calls | #7 |
| Post & Shift Scheduling | Auto-generation before manual validation is proven | Manual-first with constraint validation; auto-gen is v2 | #11 |
| Emergency Management | Static ICS form generation without operational period versioning | Model operational period as first-class entity | #14 |
| Safety Module | Auto-classification of OSHA recordability | Assist-only; human determines recordability | #9 |
| AI-Assisted Reports | Missing AI artifact chain of custody | Store full generation context, maintain diff, visible attribution | #12 |
| Chemical/Hazmat/SDS | Hard-coded SARA thresholds | Admin-configurable thresholds with source attribution | #13 |
| Client Portal | Custom domain TLS management burden | Defer to v2; use subdomains with wildcard cert for v1 | #16 |
| Migration Tooling | CSV import bypasses business rule validation | Import through same validation pipeline as manual entry | #17 |
| Notification/Escalation | Notification storms from misconfigured rules | Deduplication windows, rate limits, circuit breakers | #18 |

---

## Sources and Confidence Notes

This research was conducted using training data only (WebSearch and Context7 were unavailable during this research pass). Confidence levels are assigned accordingly:

- **HIGH confidence items** (Pitfalls #1, #2, #3, #4, #5, #6, #9, #10, #11, #15, #16, #17, #18): Based on well-documented PostgreSQL behavior, established distributed systems patterns, OSHA regulatory text (29 CFR 1904), and standard SaaS operational patterns. These are stable domains with extensive public documentation.

- **MEDIUM confidence items** (Pitfalls #7, #8, #12, #13, #14): Based on training data for domain-specific patterns (service worker lifecycle on kiosk devices, NISPOM audit expectations, AI in legal discovery, SARA Title III details, ICS operational period modeling). These should be validated against:
  - NIST SP 800-171 Rev 2/3 official text for audit requirements (#8)
  - Legal counsel for AI discovery implications (#12)
  - DOE environmental compliance SME for SARA/DOE Order overlay (#13)
  - FEMA ICS documentation and HSEEP guidance for ICS form versioning (#14)
  - Actual GOCO deployment device management practices for service worker behavior (#7)

**Verification recommended before roadmap finalization:**
- Pitfall #8 (NISPOM audit): Verify specific NIST SP 800-171 control numbers and current DCSA assessment methodology (DIBCAC vs. CMMC)
- Pitfall #12 (AI legal discovery): Consult with legal counsel on current case law regarding AI-generated content in security/incident reports
- Pitfall #13 (SARA thresholds): Verify current DOE Order 151.1D chemical inventory requirements against training data

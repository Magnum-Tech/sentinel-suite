# Architecture Patterns

**Domain:** Enterprise Security Operations / Dispatch / Emergency Management Platform
**Researched:** 2026-02-22
**Overall Confidence:** HIGH (architectural patterns are stable; specific library version claims are MEDIUM)

---

## Recommended Architecture

Sentinel Suite is a **modular monolith** with a **command bus + event bus** backbone, designed for eventual service extraction. The system is organized around six architectural pillars:

1. **Command Bus** -- unified command dispatch across all input surfaces
2. **Event Bus** -- fan-out from command execution to subscribers (ops center, audit, notifications, cross-module records)
3. **Real-Time Collaboration Layer** -- WebSocket-based presence and live state for the operations center
4. **Four-Tier Multi-Tenant Data Model** -- PostgreSQL RLS enforcing Platform > Operator > Subcontractor > Site hierarchy
5. **Offline-First PWA** -- service worker + IndexedDB for field operations with conflict-aware sync
6. **Module Boundary System** -- Turborepo monorepo with explicit module contracts enabling future service extraction

```
+-----------------------------------------------------------------------------------+
|                              CLIENT TIER                                          |
|  +------------------+  +------------------+  +------------------+                |
|  | Ops Center (Web) |  | Field PWA (Mobile)|  | Client Portal    |                |
|  | - Dispatch Board |  | - Patrol/Checkpt  |  | - Read-only DARs |                |
|  | - Live Map       |  | - Incident Draft  |  | - Service Reqs   |                |
|  | - Activity Feed  |  | - Post Orders     |  | - Data Export     |                |
|  | - Command Palette|  | - Offline Queue   |  |                  |                |
|  +--------+---------+  +--------+---------+  +--------+---------+                |
|           |                      |                      |                          |
|           +----------+-----------+----------+-----------+                          |
|                      |                      |                                      |
|              WebSocket (ws://)        REST API (https://)                          |
+-----------------------------------------------------------------------------------+
                       |                      |
+-----------------------------------------------------------------------------------+
|                              API TIER (Next.js App Router)                        |
|                                                                                   |
|  +------------------+     +------------------+     +-------------------+          |
|  | Command Registry |---->| Command Bus      |---->| Command Handlers  |          |
|  | (registration +  |     | (dispatch +      |     | (per-module       |          |
|  |  validation)     |     |  middleware)      |     |  business logic)  |          |
|  +------------------+     +--------+---------+     +-------------------+          |
|                                    |                                              |
|                                    v                                              |
|                           +--------+---------+                                    |
|                           | Event Bus        |                                    |
|                           | (fan-out to      |                                    |
|                           |  subscribers)    |                                    |
|                           +--------+---------+                                    |
|                                    |                                              |
|            +----------+----------+-+--+----------+----------+                     |
|            |          |          |     |          |          |                     |
|            v          v          v     v          v          v                     |
|       +--------+ +--------+ +-----+ +-----+ +--------+ +--------+               |
|       | Audit  | | Ops    | | Ntfy| | X-  | | Unit   | | AI     |               |
|       | Log    | | Center | | Svc | | Mod | | State  | | Report |               |
|       | Writer | | Bcast  | |     | | Stub| | Update | | Queue  |               |
|       +--------+ +--------+ +-----+ +-----+ +--------+ +--------+               |
|                                                                                   |
|  +---------------------------MODULE BOUNDARY LAYER--------------------------+     |
|  |                                                                          |     |
|  | +----------+ +----------+ +----------+ +----------+ +----------+        |     |
|  | | Security | | Dispatch | | DAR      | | Emerg.   | | Investig.|        |     |
|  | | Ops      | | Module   | | Module   | | Mgmt     | | Mgmt    |        |     |
|  | +----------+ +----------+ +----------+ +----------+ +----------+        |     |
|  |                                                                          |     |
|  | +----------+ +----------+ +----------+ +----------+ +----------+        |     |
|  | | Sched.   | | Key/Lock | | Contract | | Licensing| | Training |        |     |
|  | | Module   | | Module   | | Module   | | Module   | | Module   |        |     |
|  | +----------+ +----------+ +----------+ +----------+ +----------+        |     |
|  |                                                                          |     |
|  | +----------+ +----------+ +----------+ +----------+ +----------+        |     |
|  | | Policy   | | Equipment| | Client   | | Facility | | Safety   |        |     |
|  | | Docs     | | Assets   | | Portal   | | Zones    | | Module   |        |     |
|  | +----------+ +----------+ +----------+ +----------+ +----------+        |     |
|  |                                                                          |     |
|  | +----------+ +----------+ +----------+                                   |     |
|  | | Chem/SDS | | KPI      | | Subcontr.|                                  |     |
|  | | Module   | | Reports  | | Module   |                                  |     |
|  | +----------+ +----------+ +----------+                                   |     |
|  +--------------------------------------------------------------------------+     |
+-----------------------------------------------------------------------------------+
                       |
+-----------------------------------------------------------------------------------+
|                              DATA TIER                                            |
|                                                                                   |
|  +------------------+  +------------------+  +------------------+                |
|  | PostgreSQL       |  | Redis            |  | S3-Compatible    |                |
|  | - RLS policies   |  | - Session store  |  | Object Storage   |                |
|  | - Audit log      |  | - Pub/Sub for WS |  | - Documents      |                |
|  | - All module data|  | - Command queue  |  | - Evidence files |                |
|  | - Event outbox   |  | - Unit state     |  | - Floor plans    |                |
|  +------------------+  +------------------+  +------------------+                |
+-----------------------------------------------------------------------------------+
```

---

## 1. Command Bus + Event Bus Architecture

### Why Not Standard REST CRUD

The PROJECT.md describes a system where a single user action (e.g., "dispatch officer to incident") must atomically trigger updates across 4-6 different concerns: dispatch log entry, officer status change, ops center broadcast, audit record, notification dispatch, and cross-module record stubs. Standard REST controllers with scattered side effects become unmaintainable at this density of cross-cutting concerns.

### Command Bus Design

**Pattern:** Mediator-style command bus (inspired by MediatR/CQRS but without full event sourcing).

```
User Action (any surface)
    |
    v
CommandRegistry.resolve(commandId)
    |
    v
Command Object { type, payload, context }
    |
    v
Middleware Pipeline:
    1. AuthZ Middleware (RBAC + tenant scope check)
    2. Validation Middleware (Zod schema per command)
    3. Audit Middleware (pre-execution snapshot)
    4. Rate Limit Middleware (per-command configurable)
    |
    v
CommandHandler.execute(command, context)
    |
    v
Result { success, data, events[] }
    |
    v
EventBus.publish(events[])
```

**Command Object Structure:**
```typescript
interface Command<TPayload = unknown> {
  id: string;                    // UUID v7 (time-sortable)
  type: string;                  // e.g., "dispatch.assign-unit"
  payload: TPayload;             // Validated via Zod schema
  source: CommandSource;         // 'button' | 'hotkey' | 'palette' | 'cli' | 'api'
  context: {
    userId: string;
    operatorId: string;
    siteIds: string[];           // Active scope
    sessionId: string;
    timestamp: Date;
  };
}

interface CommandDefinition<TPayload, TResult> {
  type: string;
  schema: ZodSchema<TPayload>;
  handler: CommandHandler<TPayload, TResult>;
  permissions: PermissionRequirement[];
  surfaces: CommandSource[];     // Which input surfaces expose this
  aliases?: AliasDefinition[];   // CLI aliases
  hotkey?: string;               // Keyboard shortcut
}
```

**Command Registry:**
Each module registers its commands on startup. The registry is the single source of truth for what actions exist, their validation schemas, required permissions, and available input surfaces.

```typescript
// Module registration pattern
export function registerSecurityOpsCommands(registry: CommandRegistry) {
  registry.register({
    type: 'security-ops.start-patrol',
    schema: startPatrolSchema,
    handler: new StartPatrolHandler(deps),
    permissions: [{ module: 'security-ops', action: 'patrol.start' }],
    surfaces: ['button', 'hotkey', 'palette', 'cli'],
    aliases: [
      { pattern: '/patrol start', scope: 'platform' },
      { pattern: '/sp', scope: 'platform' },
    ],
    hotkey: 'Ctrl+Shift+P',
  });
}
```

### Event Bus Design

**Pattern:** In-process pub/sub with transactional outbox for durability.

The event bus is NOT a distributed message queue. It is an in-process fan-out mechanism that runs within the same transaction as the command handler. This is critical for atomicity -- if the audit log write fails, the entire command rolls back.

```typescript
interface DomainEvent<TData = unknown> {
  id: string;                    // UUID v7
  type: string;                  // e.g., "patrol.started"
  source: string;                // Command type that produced this
  commandId: string;             // Correlation to originating command
  data: TData;
  metadata: {
    operatorId: string;
    siteId: string;
    timestamp: Date;
    version: number;             // Schema version for evolution
  };
}
```

**Event Subscribers (always registered, not per-request):**

| Subscriber | Purpose | Criticality |
|-----------|---------|-------------|
| AuditLogWriter | Immutable audit record of every event | CRITICAL -- failure rolls back command |
| OpsCenterBroadcaster | Push event to WebSocket for live ops center | NON-CRITICAL -- failure logged, does not roll back |
| NotificationDispatcher | Evaluate escalation rules, send notifications | NON-CRITICAL -- queued for retry |
| CrossModuleStubber | Create/update records in other modules | CRITICAL -- failure rolls back command |
| UnitStateUpdater | Update server-authoritative unit state in Redis | CRITICAL -- failure rolls back command |
| AIReportQueueWriter | Queue events for AI report context assembly | NON-CRITICAL -- queued for retry |

**Critical vs Non-Critical Subscriber Handling:**
- CRITICAL subscribers execute within the database transaction. Failure = rollback.
- NON-CRITICAL subscribers execute after commit via the transactional outbox pattern. Events are written to an `event_outbox` table within the transaction, then a background worker polls and dispatches to non-critical subscribers. This guarantees at-least-once delivery without blocking the command.

**Transactional Outbox Pattern:**
```
Command Handler
    |
    +-- BEGIN TRANSACTION
    |     |
    |     +-- Execute business logic (write to module tables)
    |     +-- Execute CRITICAL subscribers (audit log, cross-module stubs, unit state)
    |     +-- Write events to event_outbox table
    |     |
    +-- COMMIT TRANSACTION
    |
    +-- Background Worker (polls event_outbox)
          |
          +-- OpsCenterBroadcaster (WebSocket push)
          +-- NotificationDispatcher (email/SMS/SNS)
          +-- AIReportQueueWriter (queue for AI pipeline)
          +-- Mark events as processed
```

### CLI-Style Command Parser

The CLI dispatch layer is a parser that converts text input into Command objects.

```
User Input: "/assign 72 incident-4521 -p high"
    |
    v
CLI Parser:
    1. Tokenize: ["/assign", "72", "incident-4521", "-p", "high"]
    2. Resolve alias: "/assign" -> "dispatch.assign-unit" (check User > Org > Platform)
    3. Map positional args: arg[0]="72" -> officerId, arg[1]="incident-4521" -> incidentId
    4. Map flags: -p -> priority: "high"
    5. Infer context: officer 72's current site from unit state
    6. Construct Command object
    |
    v
Standard Command Bus pipeline (same as button click)
```

**Alias Resolution Hierarchy:**
```typescript
interface AliasStore {
  resolve(input: string, context: {
    userId: string;
    operatorId: string;
  }): CommandDefinition | null;
  // Resolution order: user-defined > org-defined > platform defaults
  // First match wins
}
```

### Confidence: HIGH
Command bus / event bus / transactional outbox are well-established patterns (Vaughn Vernon's "Implementing Domain-Driven Design," Microsoft's CQRS documentation, countless production systems). The specific adaptation for multi-surface command input is a UI pattern layer on top of proven infrastructure.

---

## 2. Real-Time Collaborative Operations Center

### Architecture

The ops center requires three real-time capabilities:
1. **Live state updates** -- dispatch board, unit positions, activity timeline
2. **Multi-dispatcher presence** -- who is looking at what, who is acting on what
3. **Last-write-wins conflict resolution** -- no locking, presence awareness prevents most conflicts

**Technology:** WebSocket via Socket.IO (or ws library with custom protocol) over Redis Pub/Sub for horizontal scaling.

Why Socket.IO over raw WebSocket: automatic reconnection, room-based namespacing (one room per site scope), binary message support for future map data, built-in heartbeat. Why not SSE: bidirectional communication needed for presence (client sends focus state to server). Why not Liveblocks/Partykit/third-party: air-gap readiness requirement eliminates all external runtime dependencies.

### WebSocket Channel Architecture

```
WebSocket Connection
    |
    +-- Namespace: /ops-center
    |     |
    |     +-- Room: site:{siteId}         (per-site state updates)
    |     +-- Room: operator:{operatorId}  (operator-wide announcements)
    |     +-- Room: dispatch:{dispatchId}  (individual dispatch focus)
    |     |
    |     +-- Events (server -> client):
    |     |     state:unit-update          (officer position, status change)
    |     |     state:dispatch-update      (call lifecycle change)
    |     |     state:activity-entry       (new timeline entry)
    |     |     presence:dispatcher-focus   (another dispatcher's focus changed)
    |     |     presence:dispatcher-action  (another dispatcher acting on item)
    |     |
    |     +-- Events (client -> server):
    |           presence:set-focus          (I'm looking at this dispatch/unit)
    |           presence:clear-focus        (I'm no longer focused)
    |           command:execute             (CLI input from ops center)
    |
    +-- Namespace: /notifications
          |
          +-- Room: user:{userId}          (personal notifications)
```

### Presence System Design

```typescript
interface DispatcherPresence {
  userId: string;
  displayName: string;
  avatar?: string;
  focus: {
    type: 'dispatch' | 'unit' | 'incident' | 'map-area' | null;
    targetId: string | null;
    since: Date;
  };
  activeAction: {
    type: 'editing' | 'assigning' | 'closing' | null;
    targetId: string | null;
    since: Date;
  } | null;
  scope: string[];               // Active site filter
  lastSeen: Date;
}
```

**Presence stored in Redis** with TTL (30 seconds). Client heartbeat refreshes TTL. If heartbeat stops, presence auto-expires. Presence changes broadcast to all dispatchers in overlapping site rooms.

**Last-Write-Wins with Awareness:**
- No optimistic locking, no CRDTs, no OT. The dispatch domain is high-velocity, low-conflict -- dispatchers rarely edit the same record simultaneously.
- Presence indicators show "Sarah is viewing Dispatch #4521" and "Marcus is assigning Unit 72" -- this social protocol prevents most conflicts.
- If two dispatchers do write to the same record, last write wins. The activity timeline shows both actions, making the conflict visible after the fact.
- This is a deliberate architectural choice: locking would slow down dispatch workflows unacceptably.

### Unit State Management

Unit state (officer current assignment, active patrol, active call, position) is **server-authoritative, client-mirrored**.

```
+------------------+          +------------------+          +------------------+
| Redis            |          | API Server       |          | Client (Browser) |
| (source of truth)|  <----   | (reads/writes)   |  ---->   | (mirror)         |
| unit:{unitId}    |          | on command exec  |          | Redux/Zustand    |
+------------------+          +------------------+          +------------------+
```

**Why Redis for unit state:** Unit state is ephemeral (current assignment, not historical). It changes frequently (every patrol checkpoint, every dispatch). PostgreSQL is the wrong tool for high-frequency ephemeral state. Redis provides sub-millisecond reads for the ops center to render 50+ unit states simultaneously.

**State transitions are commands:** Changing unit state always goes through the command bus. The UnitStateUpdater event subscriber writes to Redis after successful command execution. Clients never write unit state directly.

**Reconnection / State Recovery:**
On WebSocket reconnect, the client requests a full state snapshot for its current scope. The server assembles this from Redis (unit states) and PostgreSQL (active dispatches, recent activity). This is a "catch-up" query, not a replay of missed events.

### Scalability: Multi-Server WebSocket

For v1 (single Docker Compose deployment), a single WebSocket server process is sufficient. The Redis Pub/Sub adapter is included from day one so that scaling to multiple server processes requires zero code changes -- only adding more containers behind a load balancer.

```
                    +-- WS Server 1 --+
Client A ----->     |  Socket.IO      |----> Redis Pub/Sub <---- WS Server 2
Client B ----->     |  Redis Adapter  |                          (future scale)
                    +-----------------+
```

### Confidence: HIGH
WebSocket + Redis Pub/Sub for real-time collaboration is battle-tested (Slack, Figma, Google Docs all use variants). Last-write-wins for dispatch is standard in CAD systems (dispatchers operate under time pressure; locking is unacceptable). Presence-based conflict avoidance is proven in collaborative editing tools.

---

## 3. Four-Tier Multi-Tenant Data Model with PostgreSQL RLS

### Hierarchy Model

```
Platform (Sentinel Suite operator -- you, the vendor)
    |
    +-- Operator (customer organization -- e.g., "Securitas Region West" or "LANL")
          |
          +-- Subcontractor (optional -- sub-guard company under prime contractor)
          |     |
          |     +-- Site (physical location managed by subcontractor)
          |
          +-- Site (physical location managed directly by operator)
```

### Core Tenancy Tables

```sql
-- Operators are top-level tenants
CREATE TABLE operators (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name TEXT NOT NULL,
    slug TEXT UNIQUE NOT NULL,
    settings JSONB NOT NULL DEFAULT '{}',
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Subcontractors belong to an operator
CREATE TABLE subcontractors (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    operator_id UUID NOT NULL REFERENCES operators(id),
    name TEXT NOT NULL,
    settings JSONB NOT NULL DEFAULT '{}',
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Sites belong to either an operator directly or a subcontractor
CREATE TABLE sites (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    operator_id UUID NOT NULL REFERENCES operators(id),
    subcontractor_id UUID REFERENCES subcontractors(id),  -- NULL = directly operated
    name TEXT NOT NULL,
    timezone TEXT NOT NULL DEFAULT 'UTC',
    address JSONB,
    settings JSONB NOT NULL DEFAULT '{}',
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Every tenant-scoped table includes these columns
-- operator_id: always present (top-level partition)
-- site_id: present on site-scoped records
-- subcontractor_id: present when record belongs to subcontracted operations
```

### RLS Implementation Strategy

**Session Variable Approach:** On every database connection (or transaction), set session variables that RLS policies evaluate.

```sql
-- Set on every request by the data access layer
SET LOCAL app.current_user_id = 'user-uuid';
SET LOCAL app.current_operator_id = 'operator-uuid';
SET LOCAL app.current_role = 'dispatcher';
SET LOCAL app.current_site_ids = '{"site-1","site-2","site-3"}';  -- array as text
SET LOCAL app.current_subcontractor_id = '';  -- empty = not a subcontractor user
SET LOCAL app.is_platform_admin = 'false';
```

**RLS Policy Layers:**

```sql
-- Enable RLS on all tenant-scoped tables
ALTER TABLE incidents ENABLE ROW LEVEL SECURITY;
ALTER TABLE incidents FORCE ROW LEVEL SECURITY;  -- Even table owners obey RLS

-- Policy 1: Platform admin sees everything (for support/migration)
CREATE POLICY platform_admin ON incidents
    FOR ALL
    USING (current_setting('app.is_platform_admin')::boolean = true);

-- Policy 2: Operator-level isolation (most restrictive base layer)
CREATE POLICY operator_isolation ON incidents
    FOR ALL
    USING (operator_id = current_setting('app.current_operator_id')::uuid);

-- Policy 3: Site-level scoping within operator
CREATE POLICY site_scope ON incidents
    FOR ALL
    USING (
        site_id = ANY(
            string_to_array(current_setting('app.current_site_ids'), ',')::uuid[]
        )
    );

-- Policy 4: Subcontractor isolation
-- Subcontractor users see only their assigned sites
CREATE POLICY subcontractor_isolation ON incidents
    FOR ALL
    USING (
        CASE
            WHEN current_setting('app.current_subcontractor_id') = '' THEN true
            ELSE subcontractor_id = current_setting('app.current_subcontractor_id')::uuid
        END
    );
```

**Critical Design Decision: operator_id on Every Row**

Every tenant-scoped table carries `operator_id` directly -- no joins required for RLS evaluation. This is a deliberate denormalization for performance. RLS policies that require joins across tables to determine tenant membership are a well-documented performance antipattern (each row evaluation triggers the join).

```sql
-- GOOD: Direct column check, index-scannable
USING (operator_id = current_setting('app.current_operator_id')::uuid)

-- BAD: Join-based tenant resolution (kills performance at scale)
USING (site_id IN (SELECT id FROM sites WHERE operator_id = ...))
```

### Indexing Strategy for RLS

```sql
-- Composite index on every tenant-scoped table
-- operator_id first (partition key), then site_id
CREATE INDEX idx_incidents_tenant ON incidents (operator_id, site_id);

-- For tables with heavy time-range queries (activity logs, audit)
CREATE INDEX idx_audit_log_tenant_time ON audit_log (operator_id, created_at DESC);
```

### Field-Level Encryption for Sensitive Data

The PROJECT.md specifies field-level encryption for medical restrictions, disciplinary records, and clearance indicators. This is **application-level encryption**, not PostgreSQL's pgcrypto -- because the decryption key must be scoped to authorized roles, not to database access.

```typescript
interface EncryptedField {
  ciphertext: string;      // AES-256-GCM encrypted value
  iv: string;              // Initialization vector
  tag: string;             // Authentication tag
  keyVersion: number;      // For key rotation
}

// Key hierarchy:
// Platform Master Key (KMS or env var for self-hosted)
//   -> Operator Data Key (derived per operator, stored encrypted)
//     -> Field Encryption Key (derived per field category)
```

**Why not pgcrypto:** pgcrypto decrypts at the database layer, meaning any query can decrypt if it has access. Application-level encryption means the API layer controls who can decrypt based on RBAC -- a supervisor with `personnel.medical.read` permission gets the decrypted value; others get a redacted placeholder.

### Audit Log Immutability

```sql
CREATE TABLE audit_log (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    event_id UUID NOT NULL,              -- Correlation to domain event
    command_id UUID NOT NULL,            -- Correlation to originating command
    operator_id UUID NOT NULL,
    site_id UUID,
    user_id UUID NOT NULL,
    action TEXT NOT NULL,                -- e.g., "incident.created"
    entity_type TEXT NOT NULL,           -- e.g., "incident"
    entity_id UUID NOT NULL,
    before_state JSONB,                  -- Snapshot before change (NULL for creates)
    after_state JSONB,                   -- Snapshot after change
    metadata JSONB NOT NULL DEFAULT '{}',
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Immutability enforced at multiple layers:
-- 1. No UPDATE or DELETE policies in RLS
CREATE POLICY audit_insert_only ON audit_log
    FOR INSERT
    USING (true);
-- No SELECT policy for non-admin (audit reads go through dedicated query layer with own authz)
-- No UPDATE or DELETE policies exist = no one can modify via SQL

-- 2. Application layer: no update/delete methods exposed
-- 3. Database trigger as belt-and-suspenders:
CREATE OR REPLACE FUNCTION prevent_audit_modification()
RETURNS TRIGGER AS $$
BEGIN
    RAISE EXCEPTION 'Audit log records cannot be modified or deleted';
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER audit_immutable
    BEFORE UPDATE OR DELETE ON audit_log
    FOR EACH ROW
    EXECUTE FUNCTION prevent_audit_modification();
```

### Confidence: HIGH
PostgreSQL RLS with session variables is the standard pattern for multi-tenant SaaS (used by Supabase, Citus, and many enterprise systems). The four-tier hierarchy is more complex than typical two-tier (tenant + user) but the RLS mechanics are identical -- just more policy conditions. Field-level application encryption is standard for HIPAA/FedRAMP-adjacent systems.

---

## 4. Offline-First PWA Architecture

### Why Offline Matters

Field officers operate in:
- Parking structures (no signal)
- Building interiors (degraded signal)
- Rural facility perimeters (spotty coverage)
- National lab restricted areas (possible RF shielding)

The PWA must support: checkpoint scanning, incident report drafting, post order reading, and dispatch queue viewing -- all without connectivity.

### Service Worker Architecture

```
+-------------------+     +-------------------+     +-------------------+
| Application       |     | Service Worker    |     | Network / API     |
| (React SPA)       |     | (sw.js)           |     |                   |
|                   |     |                   |     |                   |
| IndexedDB         |<--->| Cache API         |<--->| REST API          |
| (structured data) |     | (static assets +  |     | WebSocket         |
|                   |     |  API responses)   |     |                   |
| LocalForage/Dexie |     | Background Sync   |     |                   |
|                   |     | API               |     |                   |
+-------------------+     +-------------------+     +-------------------+
```

### Offline Data Strategy

**Three categories of offline data:**

| Category | Storage | Sync Strategy | Examples |
|----------|---------|---------------|----------|
| **Reference Data** (read-only, changes infrequently) | Cache API + IndexedDB | Pre-cache on login, refresh on reconnect | Post orders, site maps, floor plans, checkpoint definitions, personnel roster |
| **Operational State** (read-mostly, changes frequently) | IndexedDB | Sync on reconnect, server-authoritative | Active dispatch queue, unit statuses, schedule |
| **Offline Mutations** (write queue) | IndexedDB outbox | Queue locally, replay on reconnect | Checkpoint scans, incident drafts, DAR entries |

### Offline Mutation Queue (Outbox Pattern)

```typescript
interface OfflineMutation {
  id: string;                    // UUID v7 (time-sortable)
  command: Command;              // Full command object
  status: 'pending' | 'syncing' | 'synced' | 'failed' | 'conflict';
  createdAt: Date;               // Client-side timestamp
  attempts: number;
  lastError?: string;
  conflictResolution?: {
    serverState: unknown;
    clientState: unknown;
    resolution: 'client-wins' | 'server-wins' | 'merge' | 'manual';
  };
}
```

**Sync Protocol:**

```
1. Device comes online (or Background Sync fires)
2. Read all 'pending' mutations from IndexedDB, ordered by createdAt
3. For each mutation:
   a. POST to /api/sync/replay with the original Command object
   b. Server validates:
      - Is user still authorized? (session may have expired)
      - Is the command still valid? (entity may have been deleted)
      - Are there conflicts? (entity version check)
   c. Server responds:
      - 200 OK: Mark mutation as 'synced', apply server response to local state
      - 409 Conflict: Mark as 'conflict', present to user for resolution
      - 401 Unauthorized: Pause sync, prompt re-authentication
      - 422 Validation Error: Mark as 'failed', present error to user
4. After all mutations processed, request full state refresh for active scope
```

### Conflict Resolution Strategy

**By data type:**

| Data Type | Conflict Strategy | Rationale |
|-----------|------------------|-----------|
| Checkpoint scans | Always accept (client wins) | A scan happened physically; the server has no basis to reject it. Timestamp from client is authoritative. |
| Incident report drafts | Client wins with merge | Officer's narrative is their observation; server version may have supervisor edits. Present both. |
| DAR entries | Client wins | Officer authored the entry offline; no one else could have created the same entry. |
| Dispatch status changes | Server wins with notification | Another dispatcher may have reassigned the unit while officer was offline. Notify officer of the change. |
| Post order acknowledgments | Always accept | Acknowledgment is a fact (officer read the document). Duplicate acks are idempotent. |

**Critical Design Decision:** Offline mutations are **commands, not raw data**. The sync endpoint replays commands through the same command bus pipeline (minus the real-time broadcast). This means validation, authorization, audit logging, and cross-module side effects all execute identically whether the action was online or offline-then-synced.

### PWA Caching Strategy

```typescript
// Service worker registration with Workbox
// Strategy per route:

const strategies = {
  // App shell: Cache-first (pre-cached on install)
  '/app/*': new CacheFirst({ cacheName: 'app-shell' }),

  // API - Reference data: Stale-while-revalidate
  '/api/reference/*': new StaleWhileRevalidate({
    cacheName: 'reference-data',
    plugins: [new ExpirationPlugin({ maxAgeSeconds: 86400 })],
  }),

  // API - Operational data: Network-first (fall back to cache)
  '/api/ops/*': new NetworkFirst({
    cacheName: 'ops-data',
    networkTimeoutSeconds: 3,
  }),

  // API - Mutations: Network-only + Background Sync
  '/api/commands/*': new NetworkOnly({
    plugins: [new BackgroundSyncPlugin('mutation-queue')],
  }),

  // Static assets: Cache-first
  '/static/*': new CacheFirst({
    cacheName: 'static-assets',
    plugins: [new ExpirationPlugin({ maxEntries: 200 })],
  }),
};
```

### Offline UI Indicators

The PWA must clearly communicate connectivity state and sync status:

```typescript
interface ConnectivityState {
  online: boolean;
  lastSync: Date | null;
  pendingMutations: number;
  syncInProgress: boolean;
  conflicts: number;
}
```

Visual indicators:
- **Online:** Green dot, no banner
- **Offline:** Amber banner "Working offline - changes will sync when connected"
- **Syncing:** Blue pulse "Syncing X changes..."
- **Conflict:** Red badge "X items need attention"
- **Offline with pending:** Amber banner with count "Offline - 12 changes queued"

### Confidence: HIGH
Offline-first PWA with IndexedDB + Background Sync is well-established (Google Workbox documentation, numerous field service apps). The command-replay approach for offline sync is a proven pattern in military and first-responder systems where disconnected operations are a primary use case.

---

## 5. Module Boundary Design for 11+ Module Monorepo

### Monorepo Structure

Use **Turborepo** for build orchestration. Each module is a package with explicit exports.

```
sentinel-suite/
  packages/
    core/                       # Shared kernel -- NEVER depends on modules
      src/
        command-bus/            # Command registry, bus, middleware
        event-bus/              # Event bus, subscriber registry
        auth/                   # AuthN/AuthZ, RBAC engine
        tenancy/                # Multi-tenant context, RLS helpers
        audit/                  # Audit log writer
        db/                     # Database client, migration runner
        sync/                   # Offline sync protocol
        notifications/          # Notification dispatch (email, SMS, SNS)
        types/                  # Shared type definitions
      package.json              # @sentinel/core

    ui/                         # Shared UI component library
      src/
        components/             # Design system components
        hooks/                  # Shared React hooks
        layouts/                # App layouts (ops center, field, portal)
      package.json              # @sentinel/ui

    modules/
      security-ops/             # Security Operations module
        src/
          commands/             # Command definitions + handlers
          events/               # Event definitions + subscribers
          models/               # Domain models (Patrol, Checkpoint, PostOrder)
          services/             # Business logic services
          api/                  # API route handlers
          ui/                   # Module-specific React components
            pages/
            components/
        migrations/             # Module-specific database migrations
        package.json            # @sentinel/module-security-ops

      dispatch/                 # Dispatch module
        src/
          commands/
          events/
          models/
          services/
          api/
          ui/
            pages/
            components/
        migrations/
        package.json            # @sentinel/module-dispatch

      dar/                      # Daily Activity Reporting module
      emergency-mgmt/           # Emergency Management module
      investigation/            # Investigation Management module
      scheduling/               # Post & Shift Scheduling module
      key-lock/                 # Key & Lock Management module
      contract/                 # Contract & Client Management module
      licensing/                # Officer Licensing & Compliance module
      training/                 # Training & Certification Tracking module
      policy-docs/              # Policy & Document Management module
      equipment/                # Equipment, Resource, & Asset Management module
      client-portal/            # Client Portal module
      facility/                 # Facility & Zone Management module
      safety/                   # Safety module
      chem-sds/                 # Chemical / Hazmat / SDS Management module
      kpi-reports/              # Performance & KPI Reporting module
      subcontractor/            # Subcontractor Management module
      ai-reports/               # AI-Assisted Report Writing module

  apps/
    web/                        # Next.js application (App Router)
      src/
        app/                    # Next.js App Router pages
        middleware.ts           # Auth, tenancy context injection
      next.config.ts
      package.json              # @sentinel/web

    worker/                     # Background worker (event outbox processor)
      src/
        processors/
      package.json              # @sentinel/worker

  turbo.json
  pnpm-workspace.yaml
  package.json
```

### Module Contract / Boundary Rules

**The Iron Laws of Module Boundaries:**

1. **Modules NEVER import from other modules directly.** No `import { Patrol } from '@sentinel/module-security-ops'` in the dispatch module.

2. **Cross-module communication happens ONLY through:**
   - **Events:** Module A publishes an event, Module B subscribes. Neither knows about the other.
   - **Core services:** Both modules use `@sentinel/core` (e.g., tenancy context, audit log).
   - **Shared types:** Entity ID types and DTOs in `@sentinel/core/types`.

3. **Each module owns its database tables.** No module reads another module's tables directly. Cross-module data access goes through the event-driven stub pattern or a query service in core.

4. **Module registration is declarative.** Each module exports a `register()` function that receives the command registry, event bus, and DI container, then registers its commands, event subscribers, API routes, and UI routes.

```typescript
// Module contract interface
interface ModuleDefinition {
  id: string;                                    // e.g., 'security-ops'
  name: string;                                  // e.g., 'Security Operations'
  version: string;
  dependencies: string[];                        // Other module IDs this module needs events from
  register(context: ModuleContext): void;
  migrate(runner: MigrationRunner): Promise<void>;
}

interface ModuleContext {
  commandRegistry: CommandRegistry;
  eventBus: EventBus;
  container: DependencyContainer;
  routeRegistry: RouteRegistry;
}

// Example: Security Ops module registration
export const securityOpsModule: ModuleDefinition = {
  id: 'security-ops',
  name: 'Security Operations',
  version: '1.0.0',
  dependencies: ['facility'],                   // Needs facility events for zone context
  register(ctx) {
    registerSecurityOpsCommands(ctx.commandRegistry);
    registerSecurityOpsEventSubscribers(ctx.eventBus);
    registerSecurityOpsRoutes(ctx.routeRegistry);
    registerSecurityOpsServices(ctx.container);
  },
  async migrate(runner) {
    await runner.run('security-ops');
  },
};
```

### Cross-Module Communication Patterns

**Pattern 1: Event-Driven Record Stubbing (Polymorphic Dispatch)**

When a dispatch command creates an incident, it also needs to create a DAR entry stub, an investigation stub (if type warrants), and update the security ops patrol log.

```
Dispatch Module                    Event Bus                     Other Modules
    |                                |                                |
    | dispatch.incident-created      |                                |
    | { incidentId, type, ... }      |                                |
    +------------------------------->|                                |
                                     |                                |
                                     | --> DAR Module subscriber:     |
                                     |     "Create DAR entry stub     |
                                     |      linked to incident"       |
                                     |                                |
                                     | --> Investigation Module:      |
                                     |     "If type=theft, create     |
                                     |      case file stub"           |
                                     |                                |
                                     | --> Security Ops Module:       |
                                     |     "If officer on patrol,     |
                                     |      log incident on patrol"   |
```

**Pattern 2: Query Service for Cross-Module Reads**

When the ops center dashboard needs to show patrol status alongside dispatch queue alongside DAR compliance, it doesn't query three module databases. Instead, each module registers a **view projection** that writes to a shared read model.

```typescript
// Read model for ops center (maintained by event subscribers)
interface OpsCenterView {
  units: UnitState[];            // From unit state (Redis)
  activeDispatches: DispatchSummary[];  // Projection from dispatch events
  recentActivity: ActivityEntry[];      // Projection from all module events
  patrolStatus: PatrolSummary[];        // Projection from security-ops events
  darCompliance: DARComplianceSummary;  // Projection from DAR events
}
```

**Pattern 3: Shared Entity References**

Modules reference entities in other modules by ID only. The `@sentinel/core/types` package defines shared ID types:

```typescript
// In @sentinel/core/types
export type OperatorId = string & { readonly __brand: 'OperatorId' };
export type SiteId = string & { readonly __brand: 'SiteId' };
export type OfficerId = string & { readonly __brand: 'OfficerId' };
export type IncidentId = string & { readonly __brand: 'IncidentId' };
// ... etc

// Modules reference cross-module entities by branded ID
// Never by importing the full entity type from another module
```

### Future Service Extraction Path

The module boundary design is specifically chosen so that extracting a module into its own service requires:

1. **Move the package** to its own repository
2. **Replace event bus subscription** with message queue subscription (Redis Streams, NATS, or RabbitMQ)
3. **Replace database access** with its own PostgreSQL database (tables already isolated by module)
4. **Replace DI registration** with standalone service bootstrap

What does NOT need to change:
- Command/event definitions (they're already serializable data structures)
- Business logic (it's already isolated in the module package)
- API route handlers (they already operate through the command bus)
- UI components (they already communicate via API, not direct module imports)

### Confidence: HIGH
Modular monolith with explicit boundaries designed for service extraction is a well-documented pattern (Sam Newman's "Monolith to Microservices," Shopify's architecture evolution, Basecamp's Kamal-deployed monoliths). Turborepo for Next.js monorepo orchestration is the standard choice.

---

## 6. AI-Assisted Report Writing Pipeline

### Pipeline Architecture

```
Officer Field Notes                Dispatch Context
(free-text, voice-to-text,        (from event bus: incident type,
 structured form fields)           responding units, timeline,
         |                         location, involved parties)
         |                                    |
         +----------------+-------------------+
                           |
                           v
                  +------------------+
                  | Context Assembler |
                  | (builds prompt    |
                  |  from structured  |
                  |  + unstructured   |
                  |  data)            |
                  +--------+---------+
                           |
                           v
                  +------------------+
                  | LLM Service      |
                  | (abstracted      |
                  |  provider layer) |
                  | - OpenAI         |
                  | - Anthropic      |
                  | - Local (future) |
                  +--------+---------+
                           |
                           v
                  +------------------+
                  | Draft Store      |
                  | (original AI     |
                  |  output frozen)  |
                  +--------+---------+
                           |
                           v
                  +------------------+
                  | Officer Review   |
                  | (edit interface  |
                  |  with diff       |
                  |  tracking)       |
                  +--------+---------+
                           |
                           v
                  +------------------+
                  | Approval Chain   |
                  | Officer submit   |
                  |  -> Supervisor   |
                  |  -> Manager      |
                  +------------------+
```

### Chain of Custody for AI-Generated Content

This is the architecturally critical piece. In a security/law enforcement context, incident reports may become evidence. The system must prove what the AI wrote, what the officer changed, and what supervisors approved.

```typescript
interface AIReportRecord {
  id: string;
  incidentId: string;

  // Immutable AI output
  aiDraft: {
    content: string;             // Original AI-generated narrative
    model: string;               // e.g., "gpt-4o-2024-08-06"
    promptHash: string;          // SHA-256 of the assembled prompt
    contextSnapshot: {           // Frozen copy of all inputs
      dispatchEvents: DomainEvent[];
      officerNotes: string;
      structuredFields: Record<string, unknown>;
    };
    generatedAt: Date;
    tokensUsed: number;
  };

  // Edit history (append-only)
  edits: Array<{
    id: string;
    userId: string;
    role: 'officer' | 'supervisor' | 'manager';
    timestamp: Date;
    diff: TextDiff;              // Structured diff from previous version
    fullContent: string;         // Full text after this edit
    editType: 'manual' | 'regenerate' | 'send-back';
  }>;

  // Approval chain
  approvals: Array<{
    id: string;
    userId: string;
    role: string;
    action: 'approve' | 'send-back' | 'reject';
    timestamp: Date;
    comments?: string;
  }>;

  // Current state
  status: 'ai-draft' | 'officer-review' | 'submitted' | 'supervisor-review'
        | 'sent-back' | 'manager-review' | 'approved' | 'published';
  currentVersion: number;
}
```

### LLM Service Abstraction

The AI layer must be **provider-agnostic** because:
1. Air-gap deployments (v2) will need local models (Ollama, vLLM)
2. Cost optimization may require provider switching
3. Government customers may mandate specific providers (Azure OpenAI, AWS Bedrock)

```typescript
interface LLMProvider {
  id: string;
  generateNarrative(request: NarrativeRequest): Promise<NarrativeResponse>;
  estimateCost(request: NarrativeRequest): CostEstimate;
  isAvailable(): Promise<boolean>;
}

interface NarrativeRequest {
  systemPrompt: string;          // Incident report writing instructions
  context: AssembledContext;     // Structured dispatch data + officer notes
  constraints: {
    maxTokens: number;
    temperature: number;         // Low -- 0.2-0.3 for factual reports
    format: 'narrative' | 'structured';
  };
}

// Provider implementations
class OpenAIProvider implements LLMProvider { ... }
class AnthropicProvider implements LLMProvider { ... }
class OllamaProvider implements LLMProvider { ... }  // For air-gap
class AzureOpenAIProvider implements LLMProvider { ... }  // For gov customers
```

### Context Assembly

The context assembler pulls from the event bus history for the incident:

```typescript
interface AssembledContext {
  incident: {
    type: string;
    severity: string;
    location: string;
    reportedAt: Date;
    respondedAt: Date;
    resolvedAt?: Date;
  };
  timeline: Array<{
    timestamp: Date;
    action: string;              // From domain events
    actor: string;
    details: string;
  }>;
  officerNotes: string;          // Raw field notes
  involvedParties: Array<{
    role: 'reporting-party' | 'subject' | 'witness' | 'victim';
    description: string;
  }>;
  respondingUnits: Array<{
    officerId: string;
    name: string;
    arrivalTime: Date;
    actions: string[];
  }>;
  environmentalFactors?: {
    weather?: string;
    lighting?: string;
    otherConditions?: string;
  };
}
```

### Cost and Rate Control

AI report generation is a metered, potentially expensive operation. Architecture must include:

```typescript
interface AIUsageControls {
  // Per-operator rate limiting
  rateLimits: {
    maxGenerationsPerHour: number;
    maxGenerationsPerDay: number;
    maxRegenerationsPerReport: number;  // Prevent abuse
  };

  // Cost tracking per operator (for potential billing)
  usageTracking: {
    operatorId: string;
    period: string;              // YYYY-MM
    totalTokens: number;
    totalCost: number;
    reportCount: number;
  };

  // Fallback when AI is unavailable
  fallbackBehavior: 'manual-only' | 'template-fill';
}
```

### Confidence: MEDIUM
The LLM integration patterns are well-established (prompt engineering, provider abstraction, cost tracking). The chain-of-custody requirement for AI-generated content in a security/legal context is less commonly documented -- the architecture here is derived from general document audit trail patterns applied to AI output. The specific diff-tracking and approval chain are standard workflow patterns, but their application to AI-generated incident reports is relatively novel. Validate with legal/compliance stakeholders that the immutable AI draft + edit diff approach satisfies evidentiary requirements.

---

## Component Boundaries Summary

### What Talks to What

```
+-- CLIENT SURFACES --+     +-- COMMAND BUS --+     +-- MODULES --+
| Ops Center Web      |---->|                 |---->| Security Ops |
| Field PWA           |---->| CommandRegistry |---->| Dispatch     |
| Client Portal       |---->| Middleware      |---->| DAR          |
| (buttons, hotkeys,  |     | Handler Dispatch|---->| Emergency    |
|  CLI, palette, API) |     +--------+--------+     | Investigation|
+---------------------+              |              | Scheduling   |
                                     v              | Key/Lock     |
                              +------+------+       | Contract     |
                              | Event Bus   |       | Licensing    |
                              | (fan-out)   |       | Training     |
                              +------+------+       | Policy Docs  |
                                     |              | Equipment    |
               +----------+----+----+----+----+     | Client Portal|
               |          |    |    |    |    |     | Facility     |
               v          v    v    v    v    v     | Safety       |
          +--------+ +----+ +---+ +--+ +--+ +--+  | Chem/SDS     |
          |Audit   | |Ops | |Ntfy| |X-| |Unit| |AI| | KPI Reports  |
          |Log     | |Ctr | |Svc | |Mod| |Stat| |Rpt| | Subcontractor|
          |Writer  | |WS  | |    | |Stub |   | |Que| +-------------+
          +--------+ +----+ +---+ +--+ +--+ +--+
               |        |     |     |    |     |
               v        v     v     v    v     v
          +--------+ +-----+ +---+ +--+ +--+ +--+
          |Postgres| |Redis| |SMTP| |PG | |Redis |LLM|
          |audit_log |Pub/Sub|Twilio|mod | |unit  |API|
          +--------+ +-----+ |SNS | |tbl| |state |   |
                              +---+ +--+ +--+ +--+
```

### Data Flow: Dispatch Command Example

```
1. Dispatcher types "/assign 72 INC-4521 -p high" in ops center CLI
2. CLI Parser tokenizes, resolves alias, constructs Command object
3. Command enters CommandRegistry -> resolves to "dispatch.assign-unit"
4. Middleware pipeline:
   a. AuthZ: Is dispatcher authorized for dispatch.assign-unit? Yes.
   b. Validation: Zod schema validates payload (officerId=72, incidentId=INC-4521, priority=high)
   c. Audit: Pre-snapshot captured
   d. Rate limit: Check (under limit)
5. AssignUnitHandler.execute():
   a. BEGIN TRANSACTION
   b. Update dispatch record (set assignee, priority)
   c. Emit events:
      - dispatch.unit-assigned
      - dispatch.priority-changed
   d. CRITICAL subscribers execute in-transaction:
      - AuditLogWriter: writes audit record
      - UnitStateUpdater: updates Redis (officer 72 status -> assigned)
      - CrossModuleStubber: creates DAR entry stub for officer 72's shift log
   e. Write events to event_outbox table
   f. COMMIT TRANSACTION
6. Background worker picks up outbox events:
   a. OpsCenterBroadcaster: pushes to WebSocket
      - All dispatchers in matching site rooms see dispatch board update
      - Officer 72's status changes on live map
      - Activity timeline gets new entry
   b. NotificationDispatcher: evaluates escalation rules
      - If high priority -> notify supervisor via SMS
   c. Presence system updates: dispatcher's "active action" shows "assigning Unit 72"
7. Officer 72's PWA receives push notification (if online)
   - If offline, will see assignment on next sync
```

---

## Suggested Build Order

The build order is driven by dependency chains. You cannot build modules without the bus. You cannot build the bus without tenancy. You cannot test tenancy without a database.

### Tier 0: Foundation (must exist before anything else)

| Component | Why First |
|-----------|-----------|
| PostgreSQL schema + migrations framework | Everything persists data |
| Four-tier tenancy model + RLS policies | Every query is tenant-scoped |
| Auth (session management, RBAC engine) | Every request is authenticated |
| Audit log infrastructure | Every mutation is audited |

### Tier 1: Command Infrastructure (must exist before any module)

| Component | Why Before Modules |
|-----------|-------------------|
| Command bus (registry, middleware pipeline, dispatch) | Modules register commands, not REST endpoints |
| Event bus (pub/sub, subscriber registry) | Modules communicate via events |
| Transactional outbox + background worker | Non-critical side effects depend on this |
| Database migration runner (per-module) | Each module needs its own migration namespace |

### Tier 2: Real-Time Infrastructure

| Component | Why Here |
|-----------|----------|
| WebSocket server (Socket.IO + Redis adapter) | Ops center needs live updates |
| Presence system (Redis-backed) | Multi-dispatcher awareness |
| Unit state store (Redis) | Ops center reads unit state constantly |

### Tier 3: First Modules (prove the architecture)

| Component | Why These First |
|-----------|----------------|
| Facility & Zone Management | Many modules reference locations |
| Security Operations (patrols, checkpoints) | Core use case, proves command bus pattern |
| Dispatch | Core use case, proves event fan-out and cross-module stubs |

### Tier 4: Supporting Modules

| Component | Why This Order |
|-----------|---------------|
| DAR (Daily Activity Reporting) | Consumes dispatch events, proves cross-module subscription |
| Post & Shift Scheduling | Officers need schedules to be dispatched |
| Personnel/Officer data model | (Part of core) Referenced by scheduling, licensing, training |

### Tier 5: Operational Modules

| Component | Dependencies Satisfied By |
|-----------|--------------------------|
| Emergency Management | Facility (locations), Personnel (accountability) |
| Investigation Management | Dispatch (incident source), Security Ops (linked records) |
| Key & Lock Management | Facility (locations), Personnel (issuance) |
| Safety | Facility (inspection locations), Personnel (reporters) |

### Tier 6: Compliance & Reporting Modules

| Component | Dependencies |
|-----------|-------------|
| Officer Licensing & Compliance | Personnel, Scheduling (compliance gate) |
| Training & Certification | Personnel, Licensing (feeds compliance) |
| Contract & Client Management | Operator/Site (tenancy model) |
| Subcontractor Management | Operator/Subcontractor (tenancy model) |

### Tier 7: Portal & Intelligence

| Component | Dependencies |
|-----------|-------------|
| Client Portal | All operational modules (reads their data) |
| KPI Reports | All operational modules (aggregates their data) |
| AI-Assisted Reports | Dispatch events, Officer notes, LLM provider |

### Tier 8: Offline-First PWA (parallel with Tier 3+)

| Component | Notes |
|-----------|-------|
| Service worker infrastructure | Can start as soon as API exists |
| IndexedDB schema + sync protocol | Depends on command bus (replays commands) |
| Offline mutation queue | Depends on sync endpoint |
| Reference data pre-caching | Depends on reference data APIs existing |

**Note:** PWA offline capability is built incrementally alongside module development. The service worker shell and basic caching can start at Tier 2. Offline mutations for specific features (checkpoint scanning) are added as those module features are built in Tier 3+.

---

## Anti-Patterns to Avoid

### Anti-Pattern 1: Direct Cross-Module Database Queries
**What:** Module A queries Module B's tables directly with JOINs.
**Why bad:** Creates invisible coupling. When Module B changes its schema, Module A breaks silently. Prevents future service extraction.
**Instead:** Module B publishes events; Module A maintains its own read projection of data it needs from Module B.

### Anti-Pattern 2: God Controller REST Endpoints
**What:** Fat API route handlers that contain business logic, validation, authorization, side effects, and database queries in a single function.
**Why bad:** Untestable, unreusable across surfaces (the CLI needs the same logic as the button), impossible to add event fan-out retroactively.
**Instead:** Thin API routes that construct a Command object and dispatch to the command bus.

### Anti-Pattern 3: Client-Authoritative State
**What:** Letting the client (browser/PWA) be the source of truth for unit state, dispatch status, or any operational data.
**Why bad:** Multiple dispatchers see different state. Offline clients diverge. State recovery on reconnect is impossible.
**Instead:** Server-authoritative state (Redis for ephemeral, PostgreSQL for persistent). Client mirrors state and submits commands to change it.

### Anti-Pattern 4: RLS Policies with JOINs
**What:** RLS policies that JOIN to other tables to determine row visibility.
**Why bad:** Evaluated per-row, per-query. A JOIN in an RLS policy on a table with 1M rows means 1M JOIN evaluations. Performance collapses.
**Instead:** Denormalize tenant identifiers (operator_id, site_id) onto every row. RLS checks direct column values only.

### Anti-Pattern 5: Monolithic Offline Cache
**What:** Caching the entire application state in IndexedDB for offline use.
**Why bad:** Initial sync takes forever. Storage limits hit. Stale data proliferates. Privacy/security risk (sensitive data cached on device).
**Instead:** Cache only what the current user's role needs for their current assignment. Reference data (post orders, site maps) pre-cached; operational data (dispatch queue) cached as network-first with fallback.

### Anti-Pattern 6: Shared Mutable State Between Modules
**What:** Two modules reading/writing the same database table or Redis key.
**Why bad:** Race conditions, unclear ownership, impossible to reason about data lifecycle.
**Instead:** One module owns each data entity. Other modules subscribe to events and maintain their own projections.

---

## Scalability Considerations

| Concern | 1 Site, 10 Users | 50 Sites, 500 Users | 500 Sites, 5000 Users |
|---------|-------------------|----------------------|------------------------|
| **Database** | Single PostgreSQL, no partitioning needed | Consider table partitioning by operator_id for audit_log | Partition audit_log and events by operator_id + time range; read replicas for reporting |
| **WebSocket** | Single process handles all connections | Single process still sufficient (~500 concurrent WS) | Redis Pub/Sub adapter enables multiple WS server processes behind LB |
| **Redis** | Single instance for unit state + pub/sub + sessions | Single instance still sufficient | Redis Cluster for unit state; separate instance for pub/sub |
| **Background Workers** | Single worker process | 2-3 workers, partitioned by operator | Worker pool with operator-affinity routing |
| **File Storage** | Local filesystem (Docker volume) | S3-compatible (MinIO self-hosted) | S3-compatible with CDN for static assets |
| **AI Reports** | Direct LLM API calls | Queue-based with rate limiting per operator | Queue-based with priority lanes (urgent incidents skip queue) |
| **Offline Sync** | Trivial -- few mutations to replay | Batch sync endpoint, paginated state refresh | Differential sync (only changed records since last sync timestamp) |

---

## Sources and Confidence Notes

| Topic | Source | Confidence |
|-------|--------|------------|
| Command Bus / CQRS pattern | Training data: Vaughn Vernon "Implementing DDD," Microsoft CQRS docs, MediatR patterns | HIGH -- stable, well-documented patterns |
| Transactional Outbox | Training data: Microservices Patterns (Chris Richardson), Debezium documentation | HIGH -- proven pattern for exactly-once event delivery |
| PostgreSQL RLS | Training data: PostgreSQL official docs, Supabase RLS implementation patterns | HIGH -- core PostgreSQL feature, extensively documented |
| WebSocket + Redis Pub/Sub | Training data: Socket.IO docs, Redis Pub/Sub docs, real-time collaboration patterns | HIGH -- battle-tested at massive scale |
| Offline-first PWA | Training data: Google Workbox docs, service worker API specs, Background Sync API | HIGH -- standardized web platform APIs |
| Turborepo monorepo | Training data: Turborepo docs, Vercel engineering blog | HIGH -- standard for Next.js monorepos |
| AI report chain of custody | Training data: general audit trail patterns applied to AI output | MEDIUM -- novel application of standard patterns; validate with legal/compliance |
| Module boundary design for service extraction | Training data: Sam Newman "Monolith to Microservices," Shopify modular monolith | HIGH -- well-documented migration path |
| Field-level encryption approach | Training data: HIPAA/FedRAMP compliance patterns | MEDIUM -- verify specific encryption requirements with security assessment |

**Note:** All sources are from training data (web search was unavailable during this research session). Architectural patterns referenced are stable and well-established, so training data staleness is minimal risk for this domain. Library version numbers should be verified against current releases before implementation.

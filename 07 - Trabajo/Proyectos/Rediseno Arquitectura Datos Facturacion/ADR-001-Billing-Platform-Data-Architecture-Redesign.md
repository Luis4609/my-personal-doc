---
tags: [trabajo, adr, arquitectura-datos, mongodb, kafka, hub]
aliases: ["ADR - Rediseno Arquitectura Datos Facturacion"]
---

# ADR-001: Billing Platform Data Architecture Redesign — Separation of Concerns for EDI Data Stores

> Relacionado: [[README|Documentación Técnica HUB]] · [[ADR-0002-persistencia-poliglota|ADR-0002 Persistencia políglota]] · [[ADR-0003-mensajeria-rabbit-kafka|ADR-0003 Mensajería]] · [[ADR-0004-azure-blob-storage|ADR-0004 Azure Blob Storage]]

**Status:** Proposed
**Date:** 2026-05-13
**Deciders:** Platform Architecture Team, Billing Engineering Lead, DevOps/SRE Lead, Compliance Officer
**Scope:** EdiAudit, EdiBackup, TrafficAudit collections — and platform-wide data architecture strategy for all microservices sharing the same MongoDB instance

---

## 1. Context

The billing platform processes high-volume EDI integration traffic between systems using a microservices architecture. A **single shared MongoDB instance** serves as the persistence layer for **all microservices** in the platform. Within this shared instance, one specific microservice — the EDI processing service — writes to three collections (`EdiAudit`, `EdiBackup`, `TrafficAudit`) using TTL indexes for lifecycle management.

The system has reached a scale inflection point where the current design is failing across multiple dimensions: storage costs are growing superlinearly, TTL cleanup cannot keep pace with ingestion, query performance is degrading, and a pending cloud migration demands architectural efficiency that the current design cannot deliver.

Two architectural problems compound each other:

**Problem 1 — Mixed concerns within collections.** The three EDI collections conflate five distinct data concerns — audit, operational, backup/replay, observability, and workflow state — into shared physical storage. This conflation is the root cause of the EDI service's operational problems.

**Problem 2 — Shared database across microservices.** All microservices share a single MongoDB instance, and other services exhibit the same mixed-concern anti-pattern in their own collections. This means the EDI collections' unbounded growth, index bloat, and heavy write load degrades query performance for every other service in the platform — and vice versa. The problem is systemic, not isolated to one service.

This ADR addresses the EDI collections as the **pilot case** and establishes the architectural patterns and shared infrastructure that all other microservices should adopt incrementally.

---

## 2. Diagnosis of Current Architecture

### 2.1 What Exists Today

**The Shared MongoDB Instance.** A single MongoDB deployment (replica set or cluster) is shared by all microservices in the billing platform. Each service has its own collections within this shared instance, but they all compete for the same WiredTiger cache, the same IOPS budget, the same oplog, and the same replication bandwidth. There is no resource isolation between services.

**The EDI Processing Service** is the sole writer to the three collections in scope. While only one microservice writes to them, the damage they cause is shared: their index bloat, storage consumption, and write load affects every other service's read and write performance on the same MongoDB instance.

**EdiAudit** stores business traceability events (who sent what, when, what was the outcome), but also contains in-flight processing state, error snapshots for debugging, and routing decision logs. A single TTL of ~90 days governs all of it.

**EdiBackup** stores full EDI message payloads for replay and recovery. These payloads can be very large (multi-MB XML/X12 documents). A TTL of ~30 days means the replay window is artificially constrained by storage economics rather than business need.

**TrafficAudit** captures throughput metrics, latency observations, error rates, and traffic patterns — but also debugging detail and operational event logs. A 60-day TTL applies uniformly.

**Other Microservices.** Critically, the EDI service is not unique — other microservices on the same shared MongoDB exhibit the same anti-pattern: mixing audit, operational, observability, and transient data in their own collections with uniform TTL policies. The EDI collections are simply the most visible symptom because of their volume and payload size, but the problem is platform-wide.

### 2.2 Identified Anti-Patterns

**Anti-Pattern 1: God Collection.** Each collection serves too many masters. `EdiAudit` is simultaneously an audit trail, an operational dashboard source, a debugging tool, and a compliance artifact. These consumers have fundamentally different access patterns, retention needs, and consistency requirements.

**Anti-Pattern 2: Uniform TTL Across Heterogeneous Data.** A single TTL index cannot express the reality that workflow state should live for hours, operational data for days, replay data for months, and compliance audit data for years. TTL is being asked to do the job of a tiered data lifecycle management strategy.

**Anti-Pattern 3: Large Payloads in a Document Database.** MongoDB stores documents on disk and in the WiredTiger cache. Multi-MB EDI payloads in `EdiBackup` consume working set memory disproportionately, evict hot operational data from cache, inflate replication overhead, and cost 10x more per GB than object storage.

**Anti-Pattern 4: Observability Data in a Transactional Store.** Time-series metrics (throughput, latency, error rates) stored in MongoDB require expensive aggregation pipelines for dashboarding. Purpose-built time-series databases handle this workload with orders-of-magnitude better compression and query performance.

**Anti-Pattern 5: Shared Database / Noisy Neighbor.** All microservices share a single MongoDB instance with no resource isolation. The EDI collections' large payloads, heavy write volume, and bloated indexes evict other services' hot data from the WiredTiger cache, consume replication bandwidth, and cause oplog lag that affects every consumer. Conversely, spikes in other services' workloads degrade EDI query performance. This is the "shared database" anti-pattern — a well-known violation of microservice autonomy. Each service appears to be independent, but they are all tightly coupled through their shared persistence layer. A slow query in one service can hold locks that affect another; a bulk import by one service can evict another's working set from cache. The shared instance is an invisible dependency between every service in the platform.

**Anti-Pattern 6: Missing Event-Driven Decoupling.** Services write directly to MongoDB collections, creating tight coupling between the producer and the storage topology. Adding a new consumer (a dashboard, an analytics pipeline, a compliance export) means modifying the write path or adding another query against an already-overloaded collection.

**Anti-Pattern 7: No Data Ownership Boundaries.** While only one microservice writes to the three EDI collections, the broader pattern across the platform is less disciplined. Multiple services sometimes read from each other's collections for operational convenience, creating hidden coupling. Schema evolution becomes a platform-wide coordination problem rather than a service-local decision.

**Anti-Pattern 8: Compliance Data in a Mutable Store with TTL.** Legal and business audit records are subject to retention requirements (often 3–7 years) and immutability requirements. Storing them in a TTL-indexed MongoDB collection means they are automatically deleted, and nothing prevents accidental or malicious mutation.

**Anti-Pattern 9: Systemic Replication of the Same Mistake.** The mixed-concern pattern is not unique to the EDI service — it has been replicated across multiple microservices in the platform. Each service independently made the same architectural choice (store everything in Mongo with TTL), creating a compounding problem: fixing one service in isolation provides limited relief because the shared MongoDB remains under pressure from every other service doing the same thing. This demands a platform-level strategy, not a point fix.

---

## 3. Conceptual Separation of Responsibilities

The data currently mixed into three collections falls into five distinct concern domains, each with fundamentally different characteristics:

### 3.1 Audit Data (Compliance & Business Traceability)

**Purpose:** Legal/regulatory record of what happened, who was involved, what decisions were made. This is the "system of record" for disputes, audits, and compliance inquiries.

**Characteristics:** Append-only, immutable once written, must survive infrastructure failures, rarely queried but must be queryable when needed, subject to regulatory retention policies (often 3–7 years). Write-heavy, read-rare. Queries are typically by date range, partner ID, or transaction ID.

**Why it cannot share a store with operational data:** Operational data has short TTLs and is mutable. Audit data must be immutable and long-lived. A single TTL index serving both is a compliance violation waiting to happen.

### 3.2 Operational Data (Current Processing State)

**Purpose:** Real-time state of in-flight and recently-completed EDI transactions. Used by services to make routing decisions, display status in dashboards, and handle customer inquiries about recent transactions.

**Characteristics:** Frequent read and write, small documents, high index utilization, short-lived (1–7 days is sufficient). Needs fast indexed lookups by transaction ID, partner, status, and timestamp.

**Why it cannot share a store with audit data:** Audit data's volume and retention requirements bloat the working set, evict operational documents from cache, and degrade the queries that matter most for real-time operations.

### 3.3 Backup / Replay Data (Recovery Payloads)

**Purpose:** Full EDI message payloads stored for replay in case of processing failures, partner disputes, or system recovery scenarios.

**Characteristics:** Large documents (potentially multi-MB), write-once read-rarely, need to be retrievable by transaction ID or date range. Retention is 30–90 days for operational replay, potentially longer for dispute resolution.

**Why it cannot share a store with anything else in MongoDB:** Large binary payloads in MongoDB consume working set memory, inflate replication lag, increase backup size and duration, and cost roughly 10x per GB compared to object storage. The access pattern (write-once, read-on-demand) is the canonical use case for object storage, not a document database.

### 3.4 Observability / Tracing Data (Metrics, Logs, Traces)

**Purpose:** System health metrics, latency distributions, throughput counters, error rates, distributed trace spans. Powers dashboards, alerting, and capacity planning.

**Characteristics:** Very high write volume (every transaction emits metrics), aggregation-heavy queries (percentiles, rates, histograms), time-bucketed access patterns, tolerance for eventual consistency and approximate results. Retention of 30–90 days for detailed data, aggregated summaries kept longer.

**Why it cannot share a store with transactional data:** MongoDB's storage engine is not optimized for time-series compression or time-bucketed aggregation. Purpose-built time-series databases achieve 10–50x better compression and orders-of-magnitude faster aggregation queries.

### 3.5 Temporary Workflow State (In-Flight Processing)

**Purpose:** Flags, retry counters, step markers, and coordination state for transactions currently being processed. Consumed only by the processing pipeline itself.

**Characteristics:** Extremely short-lived (minutes to hours), very high read/write frequency, no need for durability beyond the processing window, no need for queryability by external systems.

**Why it cannot share a store with persistent data:** It inflates collection size with documents that are immediately stale, adds write load that competes with more important operations, and confuses data lifecycle management. This data belongs in an in-memory store (Redis) or an in-process state machine.

---

## 4. Why Mixing Concerns in Mongo Collections Is Fundamentally Problematic

The conflation creates a cascade of compounding problems:

**Index conflict.** Operational queries need compound indexes on (partnerId, status, timestamp). Audit queries need (transactionId, eventType, timestamp). Observability needs (metricName, timestamp). Each additional index increases write amplification and memory consumption. In a shared collection, you carry the full index burden of all access patterns on every write.

**Working set pollution.** MongoDB's WiredTiger cache holds recently-accessed documents and index pages. Large replay payloads and long-retained audit documents evict the hot operational data that needs sub-millisecond access, causing a cascade of disk reads.

**TTL impossibility.** A single collection can only have one TTL index. Even with application-level TTL management (a background job that deletes documents by type), the deletion load at scale can itself become a performance problem — and it still cannot enforce immutability for audit data.

**Capacity planning opacity.** When five data types share a collection, it is nearly impossible to forecast growth, allocate resources, or optimize cost. You cannot answer "how much does replay storage cost us?" without complex document-level analysis.

**Schema evolution friction.** Changing the shape of operational documents requires verifying compatibility with audit queries, observability aggregations, and replay retrieval. This couples the release cycles of unrelated concerns.

**Compliance risk.** Audit data mixed with short-TTL operational data may be inadvertently deleted. Audit data in a mutable store may be inadvertently modified. Neither situation is acceptable for regulated billing systems.

**Cross-service blast radius.** Because all microservices share one MongoDB instance, the compounding problems above are not contained to the EDI service. The EDI collections' bloated working set evicts other services' cached data. Other services' own mixed-concern collections add to the aggregate pressure. The result is a platform-wide performance degradation where no single service can be optimized in isolation — fixing the EDI collections improves things for everyone, but other services' collections continue to degrade the shared instance until they are also addressed.

**Multiplied impact of the single-writer insight.** The fact that only one microservice writes to the three EDI collections is both a simplification and a warning. It simplifies migration (only one producer to modify), but it also means this single service is generating enough load to affect the entire shared instance. If one microservice's audit/backup/traffic data can cause platform-wide degradation, the aggregate effect of all services doing the same thing is far worse than the sum of its parts.

---

## 5. Proposed Target Architecture

### 5.1 Core Principle: Event-Driven Data Routing as a Platform Capability

Introduce an event bus (Apache Kafka or a managed equivalent like AWS MSK, Confluent Cloud, or Google Pub/Sub) as **shared platform infrastructure** — not just for the EDI service, but as the standard data routing layer for all microservices. Every processing event is published to the bus with a well-defined schema. Downstream consumers subscribe to the relevant topics and write to purpose-built stores.

This decouples producers from storage topology. Adding a new consumer (a new dashboard, an analytics pipeline, a compliance export) requires only a new subscription — no changes to the write path.

**The EDI service is the pilot.** Because only one microservice writes to the three target collections, the migration scope is well-contained: modify one producer, validate one write path, and the change is complete for these collections. This makes the EDI service an ideal candidate to prove the pattern before rolling it out to other services.

**Platform-wide rollout.** Once the event bus, object storage, TSDB, and search infrastructure are operational for the EDI service, other microservices adopt the same pattern incrementally. Each service classifies its data, emits events to the bus, and migrates its mixed-concern collections to purpose-built stores. The shared infrastructure is already proven and available — each subsequent migration is faster and lower-risk.

### 5.2 Database Isolation Strategy

The long-term goal is to eliminate the shared database anti-pattern entirely. Two strategies, not mutually exclusive:

**Strategy A: Logical isolation within shared infrastructure.** Each microservice gets its own dedicated collections (already the case) but with strict conventions: no cross-service collection reads, documented schemas per collection, and per-service resource quotas if the MongoDB version/tier supports them. This is a governance improvement on the current state but does not solve the noisy-neighbor problem.

**Strategy B: Physical isolation per service domain.** Group microservices into bounded contexts (e.g., EDI processing, invoicing, payments, partner management) and provision a separate MongoDB instance (or cluster) per domain. Each domain's operational data lives in its own instance with its own cache, IOPS budget, and scaling knobs. Cross-domain queries go through APIs or the event bus, never through direct database access.

**Recommendation:** Start with Strategy A immediately (governance) and progress to Strategy B for the highest-volume domains as part of the cloud migration. The EDI service, being the heaviest writer, is the first candidate for its own operational data store.

### 5.3 Storage by Concern

**Audit Data → Immutable Event Log → Cold Archive**
Write audit events as immutable records to object storage (S3/GCS) in Parquet or Avro format, partitioned by date and partner. Use a serverless query engine (AWS Athena, BigQuery, Trino) for ad-hoc compliance queries. Apply WORM (Write Once Read Many) policies for regulatory compliance. Lifecycle rules automatically transition data from Standard to Infrequent Access to Glacier/Archive tier.

**Operational Data → Lean MongoDB (or PostgreSQL)**
Keep MongoDB for operational state, but only for small, short-lived documents with a 1–7 day TTL. With audit, replay, observability, and workflow state removed, the collection shrinks dramatically. Indexes are optimized for operational access patterns only. The working set fits comfortably in cache.

**Replay Payloads → Object Storage + Metadata Index**
Store full EDI payloads in S3/GCS with a metadata record in a lightweight index (DynamoDB, PostgreSQL, or a lean Mongo collection) pointing to the object key. Replay service retrieves by fetching the pointer, then streaming the payload. Storage cost drops from ~$0.25/GB (Mongo Atlas) to ~$0.023/GB (S3 Standard) or $0.004/GB (S3 IA).

**Observability → Time-Series DB + Search Engine**
Route metrics and trace spans to a time-series database (Prometheus, InfluxDB, or managed equivalents like Amazon Timestream or Google Cloud Monitoring). Route structured logs and traffic detail to Elasticsearch/OpenSearch for full-text search, debugging, and traffic analysis. Both systems offer native dashboarding integrations (Grafana, Kibana).

**Workflow State → Redis / In-Process State Machine**
Move ephemeral processing state to Redis or an equivalent in-memory store with automatic expiration. For simple state machines, keep state in the service process itself. Either approach eliminates the MongoDB write load from transient data.

### 5.4 CQRS and Event Sourcing Assessment

**CQRS (Command Query Responsibility Segregation):** Recommended. The architecture naturally separates write paths (event emission to the bus) from read paths (purpose-built query stores). Each consumer maintains its own read-optimized projection. This eliminates the "one collection serves all query patterns" problem.

**Event Sourcing:** Partially recommended. The event bus already captures the full event stream, which can be replayed to rebuild any downstream state. However, full event sourcing (where the event log IS the primary store and all state is derived) adds significant complexity. For the billing platform, a pragmatic middle ground is best: use the event stream for decoupling and replay capability, but maintain materialized state stores for operational queries rather than computing state from events on every read.

### 5.5 Hot / Warm / Cold Data Tiering

**Hot Tier (0–7 days):** Operational MongoDB, Redis for workflow state, real-time metrics in TSDB. Optimized for low-latency, high-frequency access. Highest cost per GB, smallest data volume.

**Warm Tier (7–90 days):** Elasticsearch for searchable logs and traffic analysis, TSDB for historical metrics, S3 Standard for replay payloads. Moderate cost, moderate access frequency.

**Cold Tier (90 days – 7 years):** S3 Infrequent Access / Glacier for audit archives, aggregated metric summaries. Lowest cost, rare access, compliance-driven retention.

Lifecycle transitions between tiers should be automated via S3 lifecycle policies, Elasticsearch ILM (Index Lifecycle Management), and TSDB retention policies.

---

## 6. Technology Recommendations

| Concern | Recommended Tech | Cloud Managed Option | Why |
|---------|-----------------|---------------------|-----|
| Event Bus | Apache Kafka | AWS MSK, Confluent Cloud, GCP Pub/Sub | High throughput, replay capability, topic partitioning |
| Operational State | MongoDB (lean) or PostgreSQL | Atlas, RDS/Aurora | Familiarity + suitable for small doc workload |
| Workflow State | Redis | ElastiCache, MemoryStore | Sub-ms latency, auto-expiry, ephemeral by design |
| Audit Log (write) | S3 + Parquet/Avro | S3, GCS | Immutable, WORM-capable, pennies per GB |
| Audit Log (query) | Athena / BigQuery / Trino | Athena, BigQuery | Serverless, pay-per-query, no infra to manage |
| Replay Payloads | S3/GCS + metadata index | S3 + DynamoDB | 10x cheaper than Mongo for large blobs |
| Metrics & Traces | Prometheus + Grafana | Amazon Managed Prometheus, Datadog | Native time-series compression, PromQL |
| Searchable Logs | Elasticsearch / OpenSearch | Amazon OpenSearch, Elastic Cloud | Full-text search, aggregations, Kibana |
| Cold Archive | S3 Glacier / Archive | S3 Glacier, GCS Archive | $0.004/GB, automated lifecycle |

---

## 7. Trade-Off Analysis

### 7.1 Operational Complexity

**Current state:** Operationally simple (one database to manage) but that simplicity is illusory — the operational pain from mixed concerns, degraded performance, and unclear ownership is very real.

**Target state:** More moving parts (event bus, multiple stores). However, each component has a clear, narrow responsibility. Managed cloud services absorb most operational burden. The total operational load decreases because each system is working within its design envelope.

### 7.2 Consistency Model

**Current state:** MongoDB provides strong consistency within a single collection. All data is immediately visible after write.

**Target state:** Eventual consistency between stores. An event written to the bus may take seconds to appear in Elasticsearch or the audit log. This is acceptable for all identified access patterns — operational state (which needs strong consistency) remains in MongoDB with synchronous writes. Audit, observability, and replay consumers tolerate seconds of lag.

### 7.3 Cost

**Current state:** High and growing. MongoDB stores everything at the same (expensive) tier. Large payloads inflate storage, replication, and backup costs.

**Target state:** Significant reduction. Moving replay payloads to S3 alone (at ~10x cost advantage) could reduce storage costs by 60–80%. Audit data in S3 Glacier is ~60x cheaper than MongoDB Atlas. The event bus and additional infrastructure add some cost, but the net savings are substantial.

### 7.4 Migration Risk

Migrating a high-throughput production system carries inherent risk. The phased approach (instrument → extract → separate → optimize) is designed to minimize blast radius: each phase is independently reversible, and dual-write patterns allow validation before cutover.

### 7.5 Team Learning Curve

The team needs familiarity with Kafka (or equivalent), S3 lifecycle policies, Elasticsearch operations, and time-series database patterns. This is an investment, but these are industry-standard tools that the team will encounter regardless as part of the cloud migration.

---

## 8. Operational Risks and Mitigations

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| Dual-write inconsistency during migration | Medium | Medium | Reconciliation jobs comparing Mongo and new store counts; alert on divergence |
| Event bus backpressure under peak load | Medium | High | Size Kafka partitions for 3x peak throughput; implement consumer lag alerting |
| Audit data loss during transition | Low | Critical | Write to both old and new audit stores for 2x the longest retention period before decommissioning |
| Elasticsearch cluster instability | Medium | Medium | Start with managed service; define ILM policies from day one; monitor shard count |
| Redis data loss (workflow state) | Low | Low | Workflow state is reconstructible from the event stream; add Redis persistence only if needed |
| Team unfamiliarity with new stack | High | Medium | Dedicated learning sprints; pair with platform team; start with lowest-risk migration (metrics) |
| Shared Mongo still degraded after EDI fix | High | Medium | EDI is the pilot, not the whole solution; prioritize next-heaviest services for migration using the same pattern |
| Other services read from EDI collections | Medium | High | Audit all cross-service collection reads before decommission; provide API or event alternatives; feature-flag cutover per consumer |
| Platform-wide rollout stalls after pilot | Medium | High | Define clear adoption timeline per service; make shared infrastructure (bus, S3, TSDB) a platform team responsibility, not per-service |
| Shared Mongo instance sizing during transition | Medium | Medium | Migration removes load incrementally; monitor freed capacity and right-size after each phase rather than before |

---

## 9. Migration Roadmap

### Phase 0: Platform Assessment (Weeks 1–2)

Before touching the EDI collections, assess the platform-wide picture. Inventory all collections across all microservices in the shared MongoDB instance. For each collection: identify the owning service, document the data concerns mixed within it, measure size and growth rate, catalog all indexes, and identify any cross-service reads. Rank services by their contribution to the shared instance's resource consumption. This assessment determines the rollout priority after the EDI pilot.

**Deliverables:** Collection inventory with ownership mapping, cross-service dependency graph, per-service resource consumption baseline, prioritized rollout order.

**Risk:** None — pure observation.

### Phase 1: Instrument the EDI Service (Weeks 3–6)

Since only one microservice writes to the three EDI collections, the instrumentation scope is well-contained. Add an event emission layer to the EDI processing service. Every processing event is published to the event bus in addition to the existing MongoDB writes (dual-write). Classify existing documents in the three collections by concern type using a tagging migration. Deploy collection-level observability across the shared instance (not just EDI collections): document counts by type, TTL deletion rates, query latency percentiles, working set ratios, and per-collection IOPS contribution.

**Deliverables:** Event bus running with EDI production traffic (shadow mode), data classification complete, platform-wide MongoDB baseline metrics established, cross-service read dependencies on EDI collections documented.

**Risk:** Low — purely additive, no changes to existing read/write paths. The single-writer nature of the EDI collections makes this particularly clean.

### Phase 2: Extract EDI Data (Weeks 7–12)

Migrate the three highest-impact data types to purpose-built stores. Only the EDI processing service needs to be modified (single writer), keeping the blast radius minimal. First, move replay payloads to S3 (biggest cost win, largest relief for the shared Mongo). Replace the full payload in `EdiBackup` with a small pointer document. Second, route observability metrics to a time-series database and stand up Grafana dashboards. Third, move workflow state to Redis with automatic expiry. If other services read from the EDI collections, provide API endpoints or event subscriptions as alternatives before removing the data.

**Deliverables:** Replay payloads in S3, metrics dashboard live on TSDB, workflow state in Redis, MongoDB write volume from EDI service reduced by ~40%, measurable improvement in shared Mongo performance for all services.

**Risk:** Medium — requires changes to the read path for replay retrieval and migration of any cross-service readers. Mitigate with shadow reads (read from both old and new, compare results, serve from new only after validation).

### Phase 3: Separate EDI Concerns (Weeks 13–20)

Establish the immutable audit log in S3 with WORM policies. Migrate audit events from `EdiAudit` and `TrafficAudit` to the new store. Deploy Athena/BigQuery for compliance queries. Stand up Elasticsearch for searchable traffic logs and debugging. Restructure the remaining MongoDB collections to contain only lean operational state. Consider whether the EDI service's operational data should move to its own MongoDB instance (physical isolation) given its volume.

**Deliverables:** Immutable audit trail operational, Elasticsearch search layer live, MongoDB collections restructured, feature-flagged cutover for each consumer.

**Risk:** Medium-High — audit data migration is compliance-critical. Mitigate with dual-write to old and new audit stores for the full retention period, with automated reconciliation.

### Phase 4: Optimize & Decommission EDI Collections (Weeks 21–26)

Decommission the original `EdiAudit`, `EdiBackup`, and `TrafficAudit` collections. Implement CQRS read models optimized for each consumer. Configure S3 lifecycle rules for automatic hot → warm → cold tiering. Tune Kafka partitioning, Elasticsearch ILM, and TSDB retention. Conduct load testing at 2x current peak. Measure the impact on the shared MongoDB instance — quantify the freed resources (cache, IOPS, storage) that now benefit all other services.

**Deliverables:** Old collections decommissioned, automated data lifecycle management, performance validated at scale, runbooks and documentation complete, shared Mongo health improvement report.

**Risk:** Low — all data has already been migrated and validated in Phase 3. This is cleanup and optimization.

### Phase 5: Platform Rollout (Weeks 27+)

With the EDI pilot complete, the shared infrastructure is proven (event bus, S3, TSDB, Elasticsearch, audit log). Now roll out the same pattern to other microservices, prioritized by their resource consumption ranking from Phase 0. Each service follows a condensed version of Phases 1–4: classify data, emit events, extract non-operational data to purpose-built stores, restructure Mongo collections.

For each subsequent service, the timeline is shorter because the shared infrastructure already exists and the pattern is documented. Expect 4–8 weeks per service depending on complexity, with multiple services potentially migrating in parallel if they have no data dependencies.

**Target end state:** The shared MongoDB instance contains only lean operational data with appropriate short TTLs. Audit data is in the immutable log. Large payloads are in object storage. Observability is in purpose-built systems. Each service's operational data is either in the shared instance (with governance) or in a domain-specific instance (for high-volume domains). The event bus connects all services for cross-cutting concerns.

**Deliverables:** Per-service migration playbook (templated from EDI experience), adoption tracking dashboard, shared Mongo right-sizing after each service migration.

**Risk:** Medium — organizational coordination. Mitigate by making the platform team responsible for shared infrastructure and providing service teams with a clear playbook and migration support.

---

## 10. Best Practices for Enterprise-Scale Billing Systems

**Data classification is architecture.** Every data element should have a documented owner, classification (audit / operational / replay / observability / workflow), retention policy, and compliance requirement. This classification should drive storage decisions, not the other way around.

**Separate the event stream from the query store.** The event bus captures what happened. Query stores are read-optimized projections of that event stream. This separation enables adding new query patterns without modifying producers and rebuilding state from the event log when needed.

**Payloads and metadata live apart.** Never store large binary payloads in a database designed for structured document queries. Store the payload in object storage; store the metadata (pointer, size, content type, checksum) in the database.

**Immutability for audit, mutability for operations.** Audit records must be append-only and tamper-evident. Operational records must be fast to update and cheap to delete. These requirements are in direct conflict — they cannot share a storage mechanism.

**Design for the cloud cost model.** Cloud pricing rewards right-sized, tiered storage with automated lifecycle management. It punishes storing everything at the hottest (most expensive) tier. Every GB-month in a document database that could be in object storage is wasted spend.

**Observe the observers.** Monitor the health of your monitoring infrastructure. Kafka consumer lag, Elasticsearch cluster health, TSDB cardinality, and S3 request rates should all have alerting.

**Replay is not backup.** Replay capability (re-processing a specific transaction) requires fast, indexed access to the relevant payload. Backup (disaster recovery for the entire system) requires point-in-time snapshots of all state. Conflating these leads to either expensive replay infrastructure or inadequate disaster recovery.

**A shared database is a shared fate.** When microservices share a database instance, they share performance characteristics, failure modes, and scaling constraints. One service's pathological query can bring down another service's read latency. True microservice autonomy requires either physical database isolation or strict resource governance with enforced quotas. The fact that only one microservice writes to the problematic EDI collections but every service suffers the consequences is a textbook illustration of this principle.

**Pilot, prove, platform.** Architectural migrations should start with the highest-impact, most contained case (the EDI service, with its single-writer model), establish reusable shared infrastructure, and then roll out the pattern systematically. Attempting to fix every service simultaneously is a recipe for failure; fixing only one service and stopping is a recipe for technical debt accumulation.

---

## 11. Consequences

### What Becomes Easier

- Independent scaling of each data concern
- Compliance audits (immutable, queryable audit trail)
- Cost optimization (pay for the right storage tier per data type)
- Adding new consumers without modifying producers
- Capacity planning (clear per-concern growth forecasting)
- Cloud migration (architecture maps cleanly to managed services)
- Query performance (each store optimized for its access pattern)
- Shared MongoDB relief — every service benefits as heavy collections migrate off the shared instance
- Future service migrations — shared infrastructure (event bus, S3, TSDB) is already proven and available
- Service autonomy — each service can evolve its data model without impacting others

### What Becomes Harder

- Debugging cross-concern issues (data is no longer in one place; need correlated tracing)
- Initial team ramp-up (more technologies to learn)
- Transaction correlation across stores (requires consistent correlation IDs)
- Platform-wide coordination for the rollout beyond the EDI pilot
- Governance of the shared event bus (topic naming, schema evolution, access control)

### What We'll Need to Revisit

- Schema governance for event bus topics (Avro schema registry recommended)
- Disaster recovery procedures for the new multi-store topology
- SLA definitions per data tier (audit query latency vs. operational query latency)
- Cost allocation model across the new infrastructure components
- Whether to maintain the shared MongoDB instance or migrate toward per-domain instances
- Cross-service data access patterns — services currently reading from other services' collections need API or event alternatives
- Platform team responsibilities for shared infrastructure (event bus, object storage, TSDB, search)

---

## Appendix: Architecture Diagrams (Mermaid)

### Diagram 1 — Current State: Shared MongoDB with Systemic Anti-Pattern

```mermaid
graph TB
    subgraph MICROSERVICES["MICROSERVICES"]
        EDI["🔴 EDI Service\n(single writer to 3 cols)"]
        INV["Invoicing Service\n(same anti-pattern)"]
        PAY["Payments Service\n(same anti-pattern)"]
        PART["Partner Service\n(same anti-pattern)"]
        SVC_N["Service N...\n(same anti-pattern)"]
    end

    subgraph SHARED_MONGO["SHARED MONGODB INSTANCE\nSingle WiredTiger cache · Single oplog · Single IOPS budget"]
        subgraph EDI_COLS["⚠️ EDI COLLECTIONS (heaviest load)"]
            EA["EdiAudit\nTTL 90d\n5 concerns mixed"]
            EB["EdiBackup\nTTL 30d\nLarge payloads"]
            TA["TrafficAudit\nTTL 60d\nMetrics + Debug"]
        end

        subgraph OTHER_COLS["⚠️ OTHER SERVICE COLLECTIONS"]
            IA["InvoiceAudit\nmixed concerns"]
            PL["PaymentLog\nmixed concerns"]
            PS["PartnerSync\nmixed concerns"]
            MORE["...more collections\nsame pattern"]
        end

        SHARED_RES[/"Shared Resources:\nWiredTiger Cache | Oplog | IOPS | Replication | Backup\n← ALL services compete for these finite resources →"/]
    end

    subgraph PROBLEMS["🔴 PLATFORM-WIDE IMPACT"]
        P1["Noisy Neighbor:\nEDI payloads evict\nother services' cache"]
        P2["Compounding Growth:\nEvery service's mixed\ncollections grow independently"]
        P3["Coupled Scaling:\nScaling for EDI means\npaying for all data"]
        P4["Cascade Failures:\nOne slow query degrades\nall services"]
    end

    EDI ==>|"heavy writes"| EDI_COLS
    INV -->|writes| OTHER_COLS
    PAY -->|writes| OTHER_COLS
    PART -->|writes| OTHER_COLS
    SVC_N -->|writes| OTHER_COLS
    INV -.->|"cross-read?"| EA

    EDI_COLS --- SHARED_RES
    OTHER_COLS --- SHARED_RES
    SHARED_RES --> PROBLEMS

    style EDI fill:#fff3e0,stroke:#e65100,stroke-width:2px
    style EDI_COLS fill:#ffebee,stroke:#c62828,stroke-width:2px
    style OTHER_COLS fill:#ffebee,stroke:#e57373,stroke-width:1px
    style SHARED_RES fill:#e3f2fd,stroke:#1565c0
    style PROBLEMS fill:#fce4ec,stroke:#c62828
    style EA fill:#fff3e0,stroke:#ff9800
    style EB fill:#fff3e0,stroke:#ff9800
    style TA fill:#fff3e0,stroke:#ff9800
    style IA fill:#ffebee,stroke:#e57373
    style PL fill:#ffebee,stroke:#e57373
    style PS fill:#ffebee,stroke:#e57373
    style MORE fill:#ffebee,stroke:#e57373
    style P1 fill:#fce4ec,stroke:#c62828
    style P2 fill:#fce4ec,stroke:#c62828
    style P3 fill:#fce4ec,stroke:#c62828
    style P4 fill:#fce4ec,stroke:#c62828
```

### Diagram 2 — Target State: Event-Driven Concern Separation

```mermaid
graph LR
    subgraph SOURCES["PRODUCERS"]
        EDI["EDI Service\n(single writer)"]
        INV["Invoicing Svc"]
        PAY["Payments Svc"]
        PART["Partner Svc"]
    end

    subgraph BUS["EVENT BUS (Kafka / MSK)\nShared Platform Infrastructure"]
        T1["edi.processed"]
        T2["edi.audit"]
        T3["edi.traffic"]
        T4["edi.replay"]
        T5["invoice.events"]
        T6["payment.events"]
    end

    subgraph HOT["🔴 HOT TIER (0–7 days)"]
        MONGO["MongoDB\nOperational state only\n(lean, per-domain)"]
        REDIS["Redis\nWorkflow state\nauto-expire"]
    end

    subgraph WARM["🟠 WARM TIER (7–90 days)"]
        ES["Elasticsearch\nSearch & Debug\nTraffic analysis"]
        TSDB["Time-Series DB\nMetrics &\nObservability"]
        S3W["S3 Standard\nReplay payloads\nmetadata indexed"]
    end

    subgraph COLD["🔵 COLD TIER (90 days – 7 years)"]
        AUDIT["S3 + Athena\nImmutable Audit Log\nWORM policies"]
        GLACIER["S3 Glacier\nArchive\nCompliance retention"]
    end

    subgraph CONSUMERS["CONSUMERS"]
        DASH["Ops Dashboard"]
        REPLAY["Replay Service"]
        COMPLY["Compliance API"]
        GRAFANA["Grafana / Kibana"]
    end

    EDI --> T1 & T2 & T3 & T4
    INV --> T5
    PAY --> T6
    PART --> T5

    T1 --> MONGO & REDIS
    T2 --> AUDIT
    T3 --> ES & TSDB
    T4 --> S3W

    T5 --> MONGO
    T6 --> MONGO

    MONGO --> DASH
    S3W --> REPLAY
    AUDIT --> COMPLY
    ES --> GRAFANA
    TSDB --> GRAFANA
    AUDIT --> GLACIER

    style BUS fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
    style HOT fill:#ffebee,stroke:#c62828
    style WARM fill:#fff3e0,stroke:#e65100
    style COLD fill:#eceff1,stroke:#455a64
    style EDI fill:#fff3e0,stroke:#e65100,stroke-width:2px
    style MONGO fill:#e8f5e9,stroke:#4caf50
    style REDIS fill:#e8f5e9,stroke:#4caf50
    style ES fill:#fff3e0,stroke:#ff9800
    style TSDB fill:#fff3e0,stroke:#ff9800
    style S3W fill:#fff3e0,stroke:#ff9800
    style AUDIT fill:#eceff1,stroke:#607d8b
    style GLACIER fill:#eceff1,stroke:#607d8b
```

### Diagram 3 — Data Classification & Storage Strategy

```mermaid
graph TB
    subgraph CURRENT["CURRENT: Mixed in 3 MongoDB Collections"]
        EA2["EdiAudit"]
        EB2["EdiBackup"]
        TA2["TrafficAudit"]
    end

    subgraph CLASSIFY["DATA CLASSIFICATION"]
        AUD["🟢 AUDIT DATA\nCompliance & traceability\nRetention: 3–7 years\nAccess: rare, append-only"]
        OPS["🔵 OPERATIONAL DATA\nProcessing state & status\nRetention: 1–7 days\nAccess: frequent R/W"]
        RPL["🟠 REPLAY / BACKUP\nFull EDI payloads\nRetention: 30–90 days\nAccess: write-once, read-rare"]
        OBS["🟣 OBSERVABILITY\nMetrics, traces, logs\nRetention: 30–90 days\nAccess: high-write, aggregation"]
        WFL["🔴 WORKFLOW STATE\nIn-flight flags, retries\nRetention: hours\nAccess: ultra-fast ephemeral"]
    end

    subgraph TARGET["TARGET STORAGE"]
        S3A["S3 + Athena\nImmutable, WORM\n$0.004/GB archive"]
        MDB["MongoDB (lean)\nor PostgreSQL\nFast indexed queries"]
        S3R["S3/GCS\n+ metadata index\n$0.023/GB standard"]
        TSDB2["Prometheus / InfluxDB\n+ Elasticsearch\nNative compression"]
        RED["Redis\nauto-expire\nin-memory"]
    end

    EA2 --> AUD & OPS & OBS & WFL
    EB2 --> RPL & WFL
    TA2 --> OBS & OPS & AUD

    AUD --> S3A
    OPS --> MDB
    RPL --> S3R
    OBS --> TSDB2
    WFL --> RED

    style CURRENT fill:#ffebee,stroke:#c62828
    style CLASSIFY fill:#f3e5f5,stroke:#7b1fa2
    style TARGET fill:#e8f5e9,stroke:#2e7d32
    style EA2 fill:#fff3e0,stroke:#ff9800
    style EB2 fill:#fff3e0,stroke:#ff9800
    style TA2 fill:#fff3e0,stroke:#ff9800
    style AUD fill:#e8f5e9,stroke:#4caf50
    style OPS fill:#e3f2fd,stroke:#1565c0
    style RPL fill:#fff3e0,stroke:#e65100
    style OBS fill:#f3e5f5,stroke:#6a1b9a
    style WFL fill:#fce4ec,stroke:#c62828
    style S3A fill:#e8f5e9,stroke:#4caf50
    style MDB fill:#e3f2fd,stroke:#1565c0
    style S3R fill:#fff3e0,stroke:#e65100
    style TSDB2 fill:#f3e5f5,stroke:#6a1b9a
    style RED fill:#fce4ec,stroke:#c62828
```

### Diagram 4 — Migration Roadmap: EDI Pilot to Platform Rollout

```mermaid
gantt
    title Migration Roadmap — EDI Pilot then Platform Rollout
    dateFormat YYYY-MM-DD
    axisFormat %b %d

    section EDI Pilot
    Ph 0 - Platform Assessment           :a0, 2026-06-01, 2w
    Ph 1 - Instrument EDI Service         :a1, after a0, 4w
    Ph 2 - Extract EDI Data               :a2, after a1, 6w
    Ph 3 - Separate EDI Concerns          :a3, after a2, 8w
    Ph 4 - Optimize and Decommission      :a4, after a3, 6w

    section Platform Rollout
    Wave 1 - High-Impact Services (2-3)   :b1, after a4, 9w
    Wave 2 - Medium Services (parallel)   :b2, after b1, 12w
    Wave 3 - Remaining and Cleanup        :b3, after b2, 10w

    section Milestones
    Event bus live (shadow)               :milestone, after a1, 0d
    Payloads in S3 (biggest cost win)     :milestone, after a2, 0d
    Audit log immutable (compliance)      :milestone, after a3, 0d
    EDI collections decommissioned        :milestone, after a4, 0d
    Shared Mongo ops-only                 :milestone, after b3, 0d
```

### Diagram 5 — Database Isolation Strategy: From Shared to Per-Domain

```mermaid
graph TB
    subgraph TODAY["TODAY: Single Shared Instance"]
        direction TB
        SM["Shared MongoDB"]
        SM --- E1["EDI cols"]
        SM --- E2["Invoice cols"]
        SM --- E3["Payment cols"]
        SM --- E4["Partner cols"]
        SM --- E5["...N cols"]
    end

    subgraph PHASE_A["STEP 1: Governance (Logical Isolation)"]
        direction TB
        SM2["Shared MongoDB\n+ strict conventions"]
        SM2 --- G1["EDI cols\n(owned by EDI svc)"]
        SM2 --- G2["Invoice cols\n(owned by Inv svc)"]
        SM2 --- G3["Payment cols\n(owned by Pay svc)"]
        SM2 --- G4["No cross-svc reads\nAPIs + events only"]
    end

    subgraph PHASE_B["STEP 2: Physical Isolation (Per-Domain)"]
        direction TB
        DB1["MongoDB\nEDI Domain\n(high volume)"]
        DB2["MongoDB\nInvoicing Domain"]
        DB3["PostgreSQL\nPayments Domain"]
        DB4["MongoDB\nPartner Domain"]
        BUS2["Event Bus\nfor cross-domain\ncommunication"]
        DB1 --- BUS2
        DB2 --- BUS2
        DB3 --- BUS2
        DB4 --- BUS2
    end

    TODAY -->|"Governance\nfirst"| PHASE_A
    PHASE_A -->|"High-volume\ndomains split"| PHASE_B

    style TODAY fill:#ffebee,stroke:#c62828
    style PHASE_A fill:#fff3e0,stroke:#e65100
    style PHASE_B fill:#e8f5e9,stroke:#2e7d32
    style SM fill:#ffcdd2,stroke:#c62828
    style SM2 fill:#ffe0b2,stroke:#e65100
    style BUS2 fill:#e3f2fd,stroke:#1565c0
    style DB1 fill:#c8e6c9,stroke:#2e7d32
    style DB2 fill:#c8e6c9,stroke:#2e7d32
    style DB3 fill:#c8e6c9,stroke:#2e7d32
    style DB4 fill:#c8e6c9,stroke:#2e7d32
```

---

## Action Items

### Phase 0: Platform Assessment
1. [ ] Inventory all collections across all microservices in the shared MongoDB instance
2. [ ] Map ownership, data concerns, size, growth rate, and indexes per collection
3. [ ] Identify and document all cross-service collection reads (dependency graph)
4. [ ] Rank microservices by resource consumption; establish rollout priority
5. [ ] Validate data classification with business stakeholders and compliance

### Phase 1: Instrument EDI Service
6. [ ] Select event bus technology and provision infrastructure (shared platform capability)
7. [ ] Implement event emission layer (dual-write) in the EDI processing service
8. [ ] Tag existing MongoDB documents in EDI collections by concern type
9. [ ] Deploy baseline observability across the entire shared MongoDB instance

### Phase 2: Extract EDI Data
10. [ ] Migrate replay payloads to S3 with pointer documents in EdiBackup
11. [ ] Stand up time-series DB and migrate observability metrics from TrafficAudit
12. [ ] Move workflow state to Redis
13. [ ] Provide API/event alternatives for any cross-service readers of EDI collections

### Phase 3: Separate EDI Concerns
14. [ ] Build immutable audit log with WORM policies
15. [ ] Deploy Elasticsearch for traffic search and debugging
16. [ ] Restructure EDI MongoDB collections to operational-only
17. [ ] Evaluate physical isolation (dedicated Mongo instance) for EDI operational data

### Phase 4: Optimize & Decommission
18. [ ] Decommission original EdiAudit, EdiBackup, TrafficAudit collections
19. [ ] Implement CQRS read models for each consumer
20. [ ] Configure automated data lifecycle (S3 lifecycle, ES ILM, TSDB retention)
21. [ ] Conduct load testing at 2x peak
22. [ ] Measure and report shared MongoDB improvement after EDI offload

### Phase 5: Platform Rollout
23. [ ] Create per-service migration playbook (templated from EDI experience)
24. [ ] Begin migration of next-priority microservice (per Phase 0 ranking)
25. [ ] Establish platform team ownership of shared infrastructure (bus, S3, TSDB, ES)
26. [ ] Define governance: event schema registry, topic naming, cross-service data access policies
27. [ ] Complete runbooks and operational documentation for full platform

# 02_COMPETITOR_AND_GAP_ANALYSIS.md

**Document Type:** Competitor & Gap Analysis
**Project:** CacheBrain
**Document ID:** 02
**Version:** 1.0.0
**Status:** Approved (Research Complete)
**Audience:** Project Maintainers, Contributors, Software Architects, AI Coding Agents (Codex CLI), Reviewers

**Dependencies:**

* 00_PROJECT_OVERVIEW.md
* 01_PROJECT_VISION.md

---

# 1. Purpose

This document evaluates the existing caching ecosystem to determine exactly where CacheBrain fits.

Its purpose is **not** to criticize existing technologies. Modern caching systems already solve storage, networking, replication, and scalability extremely well.

Instead, this document identifies the engineering problem that remains largely unsolved and defines CacheBrain's position within the ecosystem.

The conclusions of this document establish the product boundary for Version 1 and prevent future feature creep.

---

# 2. Research Objective

Before building a framework, we must answer four questions:

1. What solutions already exist?
2. What problems do they solve well?
3. What important problem remains unsolved?
4. Why should CacheBrain exist instead of extending an existing library?

If these questions cannot be answered clearly, the framework should not be built.

---

# 3. Current Caching Ecosystem

Modern backend caching solutions generally belong to one of the following categories.

---

## Category A — Cache Storage Engines

Examples:

* Redis
* Valkey
* Memcached

Primary Responsibilities:

* Store data
* Retrieve data
* Delete data
* Expire data
* Replication
* Persistence
* Clustering
* High availability

These systems intentionally operate without knowledge of business relationships.

They are infrastructure components, not orchestration frameworks.

---

## Category B — Cache Client Libraries

Examples:

* node-redis
* ioredis

Responsibilities:

* Connection pooling
* Authentication
* Pipelines
* Transactions
* Pub/Sub
* Lua scripting
* Command execution

These libraries expose storage capabilities but intentionally remain unaware of application semantics.

---

## Category C — Cache Abstraction Libraries

Examples:

* cache-manager
* NestJS Cache Module

Responsibilities:

* Unified cache API
* Multiple storage adapters
* TTL management
* Decorators
* Simple integration

These improve developer experience but still treat cache entries as isolated objects.

They do not understand relationships between cached resources.

---

## Category D — ORM Query Caching

Examples:

* Prisma Accelerate
* TypeORM Query Cache

Responsibilities:

* Cache SQL queries
* Reduce database load
* Improve query performance

These systems optimize database access rather than application-wide cache orchestration.

---

# 4. What Existing Solutions Do Exceptionally Well

The current ecosystem already solves:

* High-performance storage
* Low-latency retrieval
* Replication
* Horizontal scalability
* Persistence
* TTL expiration
* Distributed caching
* Connection management
* Memory optimization

CacheBrain intentionally does **not** attempt to replace or improve these capabilities.

Instead, it builds on top of them.

---

# 5. The Missing Layer

Despite the maturity of the ecosystem, one architectural layer is consistently implemented manually:

```text
Application

↓

Business Rules

↓

Cache Relationships   ← Missing Standardized Layer

↓

Redis Client

↓

Redis
```

Every application eventually invents its own cache relationship model.

No widely adopted standard currently exists for this responsibility.

---

# 6. Real-World Development Pattern

Most projects begin simply.

Example:

```ts
await redis.set(`user:${id}`, user);
```

Later:

```ts
await redis.del(`user:${id}`);
```

Then:

```ts
await redis.del(`user:${id}`);
await redis.del(`dashboard:${id}`);
```

Months later:

```ts
await redis.del(`user:${id}`);
await redis.del(`dashboard:${id}`);
await redis.del(`analytics:${id}`);
await redis.del(`reports:${id}`);
await redis.del(`recommendations:${id}`);
await redis.del(`notifications:${id}`);
```

Eventually:

* different services invalidate different keys
* duplicated logic appears
* cache inconsistencies emerge
* stale data bugs increase
* engineers become afraid to modify cache logic

The issue is not the cache itself.

The issue is that dependency knowledge remains undocumented.

---

# 7. Root Cause Analysis

The real problem is **implicit dependency management**.

Consider this example.

Business knowledge:

```text
Orders
    │
    ▼
User
    │
    ▼
Dashboard
    │
    ▼
Reports
```

Redis has no understanding of these relationships.

Instead, applications encode them manually:

```ts
redis.del(...)

redis.del(...)

redis.del(...)

redis.del(...)
```

This creates several problems:

* relationships are duplicated
* relationships become inconsistent
* dependencies are invisible
* invalidation becomes error-prone

The framework should model the graph rather than repeatedly expressing deletion logic.

---

# 8. Market Gap

Current technologies answer questions such as:

* How do I store cached data?
* How do I retrieve cached data?
* How do I configure TTL?
* How do I connect to Redis?

Very few answer questions such as:

* Which cache depends on this cache?
* What becomes stale after this update?
* Where are dependencies declared?
* Can dependency chains be validated?
* Can cache invalidation be deterministic?
* Can developers visualize dependency relationships?

This is the gap CacheBrain addresses.

---

# 9. CacheBrain Positioning

CacheBrain introduces a dedicated orchestration layer.

Traditional architecture:

```text
Application

↓

Redis Client

↓

Redis
```

CacheBrain architecture:

```text
Application

↓

CacheBrain Core

↓

Driver

↓

Redis
```

CacheBrain does not replace Redis.

It coordinates interactions with Redis.

---

# 10. Product Differentiation

CacheBrain differs from existing solutions through five core capabilities.

---

## 10.1 Dependency Modeling

Developers declare relationships instead of deletion logic.

---

## 10.2 Graph-Based Invalidation

Invalidation is computed through graph traversal.

Developers no longer manually identify every affected cache.

---

## 10.3 Central Registry

Every cache definition exists in one location.

Developers can understand application cache behavior without searching the entire codebase.

---

## 10.4 Deterministic Execution

The same dependency graph always produces identical invalidation behavior.

There is no hidden runtime decision making.

---

## 10.5 Framework Independence

The orchestration engine remains independent from:

* Express
* NestJS
* Fastify
* Prisma
* TypeORM

Adapters integrate frameworks without changing the core engine.

---

# 11. Competitive Comparison

| Capability                          | Redis | node-redis / ioredis | cache-manager | NestJS Cache |  CacheBrain |
| ----------------------------------- | :---: | :------------------: | :-----------: | :----------: | :---------: |
| Store cache                         |   ✅   |           ✅          |       ✅       |       ✅      | Uses Driver |
| Retrieve cache                      |   ✅   |           ✅          |       ✅       |       ✅      | Uses Driver |
| Delete cache                        |   ✅   |           ✅          |       ✅       |       ✅      | Coordinates |
| TTL management                      |   ✅   |           ✅          |       ✅       |       ✅      |  Delegates  |
| Dependency graph                    |   ❌   |           ❌          |       ❌       |       ❌      |      ✅      |
| Automatic dependency traversal      |   ❌   |           ❌          |       ❌       |       ❌      |      ✅      |
| Dependency-aware invalidation       |   ❌   |           ❌          |       ❌       |       ❌      |      ✅      |
| Central cache registry              |   ❌   |           ❌          |       ❌       |       ❌      |      ✅      |
| Framework-independent orchestration |   ❌   |           ❌          |       ❌       |       ❌      |      ✅      |

---

# 12. Why CacheBrain Is Not Another Redis Wrapper

A Redis wrapper typically exposes methods such as:

* set()
* get()
* delete()
* exists()

CacheBrain intentionally avoids becoming another abstraction over Redis commands.

Its responsibility is higher-level.

It answers questions like:

* What depends on this cache?
* What becomes invalid?
* What should be traversed?
* Which cache definitions exist?
* Which invalidations are safe?

Storage remains the responsibility of the driver.

---

# 13. Strategic Constraints

To preserve the project's identity, Version 1 must never expand into unrelated domains.

The following responsibilities are intentionally excluded:

* Database query optimization
* ORM abstractions
* Redis administration
* Cache server management
* Distributed synchronization
* Application monitoring
* Generic framework utilities

Remaining focused is more valuable than becoming feature-rich.

---

# 14. Research Conclusions

The research demonstrates that modern caching infrastructure is already highly mature.

The missing capability is not faster storage or better networking.

The missing capability is a standardized orchestration layer capable of:

* modeling cache relationships
* validating dependency structures
* traversing dependency graphs
* performing deterministic invalidation
* centralizing cache knowledge

CacheBrain exists to fill this architectural gap.

---

# 15. Exit Criteria

This document is complete when:

* The current caching ecosystem has been analyzed.
* Existing solution categories are identified.
* CacheBrain's architectural position is clearly established.
* The engineering gap is formally documented.
* The project's differentiation is defined.
* Version 1 boundaries are protected from feature creep.

This document provides the research foundation for the engineering principles and architecture documents that follow.

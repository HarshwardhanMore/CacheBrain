# 08_REDIS_DRIVER_AND_EXPRESS_ADAPTER.md

**Document Type:** Redis Driver & Express Adapter Specification
**Project:** CacheBrain
**Document ID:** 08
**Version:** 1.0.0
**Status:** Approved (Infrastructure Integration Specification)
**Audience:** Project Maintainers, Contributors, Software Architects, AI Coding Agents (Codex CLI), Reviewers

**Dependencies:**

* 00_PROJECT_OVERVIEW.md
* 01_PROJECT_VISION.md
* 02_COMPETITOR_AND_GAP_ANALYSIS.md
* 03_ENGINEERING_PRINCIPLES.md
* 04_SYSTEM_ARCHITECTURE.md
* 05_PUBLIC_API_SPEC.md
* 06_DEPENDENCY_GRAPH_ENGINE.md
* 07_CACHE_REGISTRY_AND_CONFIGURATION.md

---

# 1. Purpose

This document defines the infrastructure integration layer for CacheBrain Version 1.

Unlike the Core Engine, which remains completely infrastructure-independent, this layer provides practical integration with external technologies.

Version 1 officially supports:

* Redis as the storage provider
* Express as the web framework

These integrations are intentionally implemented as separate packages to preserve the independence of the Core Engine.

---

# 2. Design Objectives

The infrastructure layer must satisfy the following goals:

* Keep the Core Engine infrastructure-agnostic.
* Provide first-class Redis support.
* Provide seamless Express integration.
* Hide provider-specific implementation details.
* Support future drivers without architectural changes.
* Maintain deterministic framework behavior.

---

# 3. Package Structure

Version 1 consists of the following packages.

```text id="6pb4h8"
packages/

├── core/
├── redis/
└── express/
```

Responsibilities:

| Package | Responsibility         |
| ------- | ---------------------- |
| core    | Orchestration engine   |
| redis   | Storage implementation |
| express | Framework integration  |

Only `core` is mandatory.

---

# 4. Driver Architecture

The Driver Layer acts as the translation boundary between CacheBrain and external cache providers.

```text id="8j0kft"
Application

↓

CacheBrain Core

↓

Driver Interface

↓

Redis Driver

↓

Redis
```

The Core Engine communicates only through the Driver Interface.

It never imports Redis libraries directly.

---

# 5. Driver Responsibilities

Every cache driver is responsible for:

* Establishing provider connections.
* Storing cache values.
* Retrieving cache values.
* Deleting cache values.
* Checking cache existence.
* Clearing cache entries.
* Executing provider-specific optimizations.

Drivers are **not** responsible for:

* dependency traversal
* graph validation
* cache registration
* dependency modeling
* invalidation planning

---

# 6. Driver Interface

Every driver must implement the same conceptual contract.

Core operations include:

* Connect
* Disconnect
* Set
* Get
* Delete
* Exists
* Clear

The Core Engine depends only on these capabilities.

Provider-specific extensions must remain private to the driver implementation.

---

# 7. Why a Driver Interface Exists

Without abstraction:

```text id="i5vmzs"
Core Engine

↓

Redis Commands
```

The framework becomes tightly coupled to Redis.

With abstraction:

```text id="k33k0w"
Core Engine

↓

Driver Interface

↓

Redis Driver
```

Future storage providers become possible without modifying the Core Engine.

---

# 8. Redis Driver

The official Redis Driver is the reference implementation for Version 1.

Responsibilities include:

* Redis connection management
* Command execution
* Error translation
* Batch deletion
* Connection lifecycle
* Resource cleanup

The driver should leverage Redis efficiently while preserving the behavior defined by the Core Engine.

---

# 9. Redis Key Strategy

CacheBrain models **logical resources**, not Redis keys.

The Redis Driver is responsible for converting logical cache resources into physical Redis keys.

Conceptually:

```text id="vzbd9k"
Logical Resource

↓

Key Resolution

↓

Redis Key

↓

Redis
```

The key generation strategy belongs entirely to the driver.

The Core Engine should never depend on Redis key formats.

---

# 10. Batch Operations

Invalidation often affects multiple resources.

Instead of executing independent deletion operations, the driver should support efficient batch execution whenever possible.

Conceptually:

```text id="6gj6px"
Orders

↓

User

↓

Dashboard

↓

Reports
```

↓

```text id="6amvnt"
Single Batch Delete
```

Batch behavior is an implementation optimization.

It must not change observable framework behavior.

---

# 11. Driver Error Handling

Infrastructure failures should be translated into meaningful framework errors.

Poor example:

```text id="a1zj7w"
ECONNRESET
```

Preferred:

```text id="hvd7kk"
Redis connection failed.

Unable to execute cache invalidation because the cache provider is unavailable.
```

Driver-specific exceptions should not leak into application code unless explicitly intended.

---

# 12. Connection Lifecycle

Typical driver lifecycle:

```text id="xtp0l5"
Create Driver

↓

Configure

↓

Connect

↓

Ready

↓

Runtime

↓

Disconnect
```

Applications should establish connectivity before handling requests.

Connection failures should prevent successful initialization.

---

# 13. Express Adapter

The Express Adapter provides a convenient integration layer between Express applications and CacheBrain.

Responsibilities include:

* framework initialization
* request integration
* lifecycle management
* configuration helpers
* middleware support

It must not implement orchestration logic.

---

# 14. Express Integration Philosophy

Express should remain a consumer of CacheBrain.

Conceptually:

```text id="gb4l5v"
Express

↓

CacheBrain Public API

↓

Core Engine
```

Express should never communicate directly with internal framework components.

---

# 15. Middleware Responsibilities

Middleware should remain lightweight.

Possible responsibilities include:

* exposing CacheBrain instances
* request-scoped access
* dependency injection
* initialization verification

Middleware must never:

* build dependency graphs
* modify configuration
* perform traversal
* execute validation

Those responsibilities belong exclusively to the Core Engine.

---

# 16. Initialization Flow

Typical application startup:

```text id="vmw1x4"
Create CacheBrain

↓

Register Redis Driver

↓

Register Cache Definitions

↓

Register Dependencies

↓

Initialize

↓

Create Express App

↓

Attach Middleware

↓

Start Server
```

The application should not begin serving requests until CacheBrain has successfully initialized.

---

# 17. Dependency Rules

Allowed dependencies:

```text id="2kmdsq"
express

↓

core
```

```text id="8ifzjp"
redis

↓

core
```

Prohibited dependencies:

```text id="iqhhkz"
core

↓

redis
```

```text id="pcsh9d"
core

↓

express
```

```text id="rwfuf8"
express

↓

redis
```

Adapters and drivers remain independent.

---

# 18. Extensibility

The architecture should naturally support additional implementations.

Future drivers:

* Valkey
* Memcached
* In-Memory
* Cloud-managed cache providers

Future adapters:

* NestJS
* Fastify
* Hono
* Koa

Adding these packages should not require changes to the Core Engine.

---

# 19. Design Constraints

Drivers must never:

* own dependency relationships
* validate graphs
* register caches
* perform graph traversal

Adapters must never:

* execute invalidation logic
* modify graph state
* expose internal engine structures

The Core Engine remains the single owner of orchestration behavior.

---

# 20. Testing Strategy

Testing responsibilities are divided across layers.

Core Engine:

* unit testing
* deterministic behavior
* graph validation

Redis Driver:

* integration testing
* connection handling
* storage behavior
* batch execution

Express Adapter:

* middleware behavior
* initialization
* request integration

Infrastructure packages should not duplicate Core Engine tests.

---

# 21. Acceptance Criteria

The infrastructure layer is considered complete when:

* The Core Engine has zero Redis dependencies.
* Redis functionality is fully implemented through the Driver Interface.
* Express integration requires no modifications to the Core Engine.
* Driver failures produce meaningful framework errors.
* Initialization lifecycle is deterministic.
* Future drivers and adapters can be added independently.

---

# 22. Exit Criteria

This document is complete when:

* Driver architecture is defined.
* Redis responsibilities are documented.
* Express integration boundaries are established.
* Package dependencies are finalized.
* Initialization flow is specified.
* Extensibility strategy is documented.
* Testing responsibilities are assigned.

This document defines the official infrastructure integration architecture for CacheBrain Version 1. Every driver and framework adapter must conform to these boundaries to preserve the modularity, portability, and long-term maintainability of the framework.

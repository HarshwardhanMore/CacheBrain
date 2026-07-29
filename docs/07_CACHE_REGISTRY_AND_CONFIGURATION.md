# 07_CACHE_REGISTRY_AND_CONFIGURATION.md

**Document Type:** Cache Registry & Configuration Specification
**Project:** CacheBrain
**Document ID:** 07
**Version:** 1.0.0
**Status:** Approved (Core Engine Specification)
**Audience:** Project Maintainers, Contributors, Software Architects, AI Coding Agents (Codex CLI), Reviewers

**Dependencies:**

* 00_PROJECT_OVERVIEW.md
* 01_PROJECT_VISION.md
* 02_COMPETITOR_AND_GAP_ANALYSIS.md
* 03_ENGINEERING_PRINCIPLES.md
* 04_SYSTEM_ARCHITECTURE.md
* 05_PUBLIC_API_SPEC.md
* 06_DEPENDENCY_GRAPH_ENGINE.md

---

# 1. Purpose

The Cache Registry is the authoritative catalog of every cache resource known to CacheBrain.

Before dependency relationships can be modeled, the framework must understand **what resources exist**.

The Registry provides that foundation.

It serves as the single source of truth for:

* Cache definitions
* Cache metadata
* Configuration validation
* Resource lookup
* Dependency registration support

The Registry intentionally does **not** manage cache values or storage.

Its sole responsibility is managing cache definitions.

---

# 2. Responsibilities

The Cache Registry is responsible for:

* Registering cache definitions.
* Validating cache definitions.
* Maintaining cache metadata.
* Providing fast resource lookup.
* Preventing duplicate registrations.
* Supporting dependency graph construction.
* Freezing configuration after initialization.

The Registry is **not** responsible for:

* Redis communication
* Graph traversal
* Cache invalidation
* TTL execution
* Cache serialization
* Framework integration

---

# 3. Why a Registry Exists

Without a centralized registry, applications typically scatter cache knowledge throughout the codebase.

Example:

```text id="m1vk8p"
UserService

↓

DashboardService

↓

AnalyticsService

↓

ReportsService
```

Each service independently manages cache keys.

As the application grows:

* duplicate definitions appear
* naming becomes inconsistent
* dependencies become hidden
* invalidation becomes fragmented

A centralized registry eliminates this problem by defining every cache resource in one place.

---

# 4. Registry Architecture

Conceptually, the Registry exists between the Public API and the Dependency Graph.

```text id="bnm5hy"
Application

↓

Public API

↓

Cache Registry

↓

Dependency Graph
```

Every dependency must reference a Registry entry.

The graph never creates resources on its own.

---

# 5. Cache Definition

A cache definition represents a **logical business resource**.

Examples:

```text id="e7r3ut"
User

Orders

Dashboard

Reports

Analytics
```

A cache definition does **not** represent:

* Redis keys
* Database tables
* SQL queries
* HTTP routes
* Controllers
* Services

The Registry models business concepts rather than implementation details.

---

# 6. Cache Metadata

Every registered resource should contain sufficient metadata to support the framework.

Typical metadata includes:

* Resource name
* Unique identifier
* Description (optional)
* Storage strategy
* Default TTL (optional)
* Driver assignment
* Configuration state

The exact internal representation is an implementation detail and should remain hidden from applications.

---

# 7. Registration Process

Registration follows a strict sequence.

```text id="6ww8bz"
Create CacheBrain Instance

↓

Register Driver

↓

Register Cache Definitions

↓

Register Dependencies

↓

Validate

↓

Freeze

↓

Runtime
```

Definitions must exist before dependencies.

---

# 8. Registration Rules

Every cache definition must satisfy the following rules.

---

## Rule 1 — Unique Names

Valid:

```text id="nrh9ef"
User

Orders

Dashboard
```

Invalid:

```text id="0ylrti"
User

Orders

User
```

Duplicate names are prohibited.

---

## Rule 2 — Non-Empty Names

Invalid:

```text id="fwq91j"
""
```

Every cache definition requires a meaningful name.

---

## Rule 3 — Stable Identity

A registered cache resource cannot change identity after registration.

Renaming resources during runtime is prohibited.

---

## Rule 4 — Immutable Registration

Once initialization completes:

* New definitions cannot be added.
* Existing definitions cannot be removed.
* Existing definitions cannot be modified.

Configuration becomes immutable.

---

# 9. Naming Guidelines

Cache definitions should use business terminology.

Preferred:

```text id="z9bxot"
User

Orders

Invoices

Dashboard

Reports
```

Avoid:

```text id="w9q6e4"
user_cache

dashboard_v2

cache123

redis_dashboard

tempKey
```

Names should describe **what** is cached, not **how** it is cached.

---

# 10. Registry Validation

Validation occurs before runtime.

Checks include:

* duplicate names
* empty names
* invalid characters
* reserved names
* duplicate identifiers
* malformed definitions

Validation failures prevent initialization.

---

# 11. Lookup Behavior

The Registry provides lookup capabilities for internal framework components.

Consumers include:

* Dependency Graph
* Traversal Engine
* Invalidation Engine

Applications should not manipulate Registry internals directly.

All interaction occurs through the Public API.

---

# 12. Registry State Machine

The Registry transitions through fixed states.

```text id="4z5h1m"
Empty

↓

Registering

↓

Validating

↓

Frozen

↓

Runtime
```

Invalid transitions include:

Frozen

↓

Register Cache

❌ Invalid

Runtime

↓

Remove Cache

❌ Invalid

The Registry never returns to a mutable state.

---

# 13. Configuration Philosophy

Configuration should be:

* Explicit
* Deterministic
* Readable
* Version controlled
* Reviewable

Configuration should never rely on:

* reflection
* decorators
* runtime scanning
* automatic discovery
* filesystem inspection

Developers should always know exactly where cache resources are declared.

---

# 14. Relationship with the Dependency Graph

The Registry owns cache resources.

The Dependency Graph owns relationships.

Conceptually:

```text id="qxj1wb"
Registry

↓

User

Orders

Dashboard

↓

Dependency Graph

Orders → User

User → Dashboard
```

This separation keeps responsibilities clear.

---

# 15. Error Handling

Configuration errors should be descriptive.

Poor example:

```text id="2r5h0g"
Registration failed.
```

Preferred example:

```text id="l3jd7v"
Duplicate cache definition detected.

Resource: User

Previously registered at:
src/cache/registry.ts
```

Developers should immediately understand both the error and its location.

---

# 16. Thread Safety

The Registry is initialized once during application startup.

After initialization:

* Structure is immutable.
* Read operations are safe.
* No synchronization should be required for configuration changes because configuration changes are prohibited.

This design simplifies runtime behavior.

---

# 17. Extensibility

Future versions may allow additional metadata such as:

* cache tags
* ownership information
* module grouping
* documentation links
* observability metadata
* metrics labels

Version 1 should avoid introducing metadata that is not required for dependency-aware cache orchestration.

---

# 18. Design Constraints

The Registry must never:

* store cache values
* execute invalidation
* traverse dependencies
* communicate with Redis
* import framework adapters
* contain business logic

Its only responsibility is maintaining cache definitions.

---

# 19. Acceptance Criteria

The Registry is considered complete when it can:

* Register cache definitions.
* Prevent duplicate registrations.
* Validate configuration.
* Provide deterministic lookup.
* Freeze after initialization.
* Remain independent from storage implementations.
* Support dependency graph construction.

---

# 20. Exit Criteria

This document is complete when:

* Registry responsibilities are defined.
* Registration lifecycle is documented.
* Configuration rules are established.
* Validation requirements are finalized.
* Registry state transitions are specified.
* Architectural boundaries are documented.
* Future extensibility is considered.

This document defines the authoritative specification for the Cache Registry subsystem. Every implementation of the Registry must preserve these responsibilities, constraints, and lifecycle guarantees.

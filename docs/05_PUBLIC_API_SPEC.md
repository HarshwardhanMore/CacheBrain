# 05_PUBLIC_API_SPEC.md

**Document Type:** Public API Specification
**Project:** CacheBrain
**Document ID:** 05
**Version:** 1.0.0
**Status:** Approved (API Freeze - Version 1)
**Audience:** Project Maintainers, Contributors, Software Architects, AI Coding Agents (Codex CLI), Reviewers

**Dependencies:**

* 00_PROJECT_OVERVIEW.md
* 01_PROJECT_VISION.md
* 02_COMPETITOR_AND_GAP_ANALYSIS.md
* 03_ENGINEERING_PRINCIPLES.md
* 04_SYSTEM_ARCHITECTURE.md

---

# 1. Purpose

This document defines the **public API surface** of CacheBrain Version 1.

The purpose of this document is to freeze every API that application developers interact with before implementation begins.

The API is considered the contract between CacheBrain and application developers.

Implementation details may evolve.

Internal architecture may evolve.

Performance optimizations may evolve.

**The public API should remain stable.**

Breaking changes to this document require a major version release.

---

# 2. Objectives

The API should satisfy the following goals:

* Small
* Predictable
* Easy to learn
* Explicit
* Framework-independent
* Strongly typed
* Easy to extend
* Easy to document
* Easy to test

---

# 3. Design Philosophy

The public API must feel like a developer is **describing cache relationships**, not issuing cache commands.

Bad mental model:

```text
Redis Commands
```

Desired mental model:

```text
Cache Registry

↓

Dependency Graph

↓

Invalidation
```

Developers should think in terms of resources rather than keys.

---

# 4. Public API Surface

Version 1 intentionally exposes a very small API.

```text
createCacheBrain()

registerDriver()

define()

dependsOn()

initialize()

set()

get()

invalidate()

delete()

clear()
```

Everything else remains internal.

---

# 5. API Lifecycle

Every application follows the same lifecycle.

```text
Create Instance

↓

Register Driver

↓

Register Cache Definitions

↓

Register Dependencies

↓

Initialize

↓

Application Ready

↓

Runtime Operations
```

No runtime registration should occur after initialization.

---

# 6. Instance Creation

The framework begins with instance creation.

Responsibilities:

* create isolated framework instance
* initialize internal modules
* prepare registry
* prepare graph
* prepare validation

Characteristics:

* Multiple instances supported
* No global singleton
* No hidden shared state

---

# 7. Driver Registration

Exactly one cache driver must be registered.

Responsibilities:

* validate driver implementation
* expose storage operations
* initialize communication

Constraints:

* Driver must satisfy Driver Interface.
* Driver registration occurs before initialization.
* Driver cannot change after initialization.

---

# 8. Cache Definition API

Purpose:

Register a cache resource.

Conceptual example:

```text
User

Orders

Dashboard

Analytics
```

Each resource becomes a node inside the dependency graph.

Rules:

* Names must be unique.
* Duplicate definitions are rejected.
* Empty names are rejected.
* Reserved names are prohibited.

A cache definition represents a **logical resource**, not a Redis key.

---

# 9. Dependency Definition API

Purpose:

Declare relationships.

Conceptual example:

```text
Dashboard

dependsOn

User
```

Meaning:

Dashboard becomes stale whenever User changes.

Rules:

* Dependencies are directional.
* Duplicate dependencies are rejected.
* Self-dependencies are rejected.
* Circular dependencies are rejected.

Dependencies must always reference registered cache definitions.

---

# 10. Initialization API

Purpose:

Freeze configuration.

Responsibilities:

* validate registry
* validate graph
* detect cycles
* finalize runtime state

After initialization:

* cache definitions become immutable
* dependency definitions become immutable
* graph structure becomes immutable

Any modification requires creating a new instance.

---

# 11. Cache Operations

Version 1 supports a minimal set of cache operations.

---

## Set

Purpose

Store cache data.

Responsibilities:

* validate cache definition
* delegate to driver

Core engine does not know storage implementation.

---

## Get

Purpose

Retrieve cache data.

Responsibilities:

* validate cache definition
* delegate retrieval

---

## Delete

Purpose

Delete one cache resource.

This operation bypasses dependency traversal.

Used primarily for administrative purposes.

---

## Clear

Purpose

Remove every registered cache entry.

Use cases:

* testing
* development
* maintenance

This operation intentionally ignores dependency relationships.

---

## Invalidate

Purpose

Primary operation of CacheBrain.

Responsibilities:

* locate cache definition
* compute dependency graph
* determine affected resources
* eliminate duplicates
* build invalidation plan
* execute driver operations

Everything else exists to support this operation.

---

# 12. Expected Runtime Flow

Application

↓

invalidate("Orders")

↓

Registry

↓

Dependency Graph

↓

Traversal Engine

↓

Invalidation Plan

↓

Driver

↓

Redis

The application never performs graph traversal itself.

---

# 13. Public API Rules

Every public method must satisfy the following.

---

## Rule 1

Never mutate the dependency graph after initialization.

---

## Rule 2

Never expose internal graph structures.

---

## Rule 3

Never expose internal registry state.

---

## Rule 4

Never expose traversal implementation.

---

## Rule 5

Never expose driver implementation details.

---

## Rule 6

Every public method must fail with descriptive errors.

---

## Rule 7

Public APIs should remain synchronous in configuration.

Runtime storage operations may be asynchronous.

---

# 14. Error Behaviour

Every public API should validate input before performing work.

Examples of invalid usage:

* unknown cache definition
* duplicate cache registration
* duplicate dependency
* missing driver
* initialization before registration
* operations before initialization
* circular dependencies

The framework should fail immediately.

Silent recovery is prohibited.

---

# 15. Initialization State Machine

The framework follows a strict lifecycle.

```text
Created

↓

Driver Registered

↓

Definitions Registered

↓

Dependencies Registered

↓

Validated

↓

Initialized

↓

Runtime
```

Invalid transitions should be rejected.

Examples:

Runtime

↓

Register Cache

❌ Invalid

Initialized

↓

Register Driver

❌ Invalid

---

# 16. Version 1 API Boundaries

The following capabilities are intentionally excluded.

No:

* decorators
* annotations
* automatic discovery
* filesystem scanning
* runtime plugin loading
* reflection
* implicit registration

Every configuration step must be explicit.

---

# 17. Naming Principles

Public APIs should use business language.

Preferred terminology:

* define
* dependsOn
* invalidate
* initialize

Avoid infrastructure terminology where possible.

Examples to avoid:

* registerKey
* deleteKey
* redisDelete
* cacheNode

Developers should think about resources, not Redis commands.

---

# 18. Backward Compatibility

Public APIs are considered stable after Version 1.

Future additions should be additive.

Existing method behavior must remain consistent.

Breaking changes require:

* architecture review
* specification update
* major version increment

---

# 19. Acceptance Criteria

The public API is considered complete when:

* Every developer interaction occurs through documented APIs.
* Internal modules remain inaccessible.
* Configuration lifecycle is well defined.
* Runtime operations are deterministic.
* API naming aligns with project philosophy.
* Framework behavior is independent of implementation details.

---

# 20. Exit Criteria

This document is complete when:

* The public API surface is frozen.
* API responsibilities are defined.
* Lifecycle constraints are documented.
* Error behavior is specified.
* Runtime flow is established.
* Version 1 boundaries are finalized.

This document becomes the authoritative contract between CacheBrain and every application integrating the framework. Any implementation must conform to this specification before being considered complete.

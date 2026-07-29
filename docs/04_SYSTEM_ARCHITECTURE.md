# 04_SYSTEM_ARCHITECTURE.md

**Document Type:** System Architecture
**Project:** CacheBrain
**Document ID:** 04
**Version:** 1.0.0
**Status:** Approved (Architecture Baseline)
**Audience:** Project Maintainers, Contributors, Software Architects, AI Coding Agents (Codex CLI), Reviewers

**Dependencies:**

* 00_PROJECT_OVERVIEW.md
* 01_PROJECT_VISION.md
* 02_COMPETITOR_AND_GAP_ANALYSIS.md
* 03_ENGINEERING_PRINCIPLES.md

---

# 1. Purpose

This document defines the complete high-level architecture of CacheBrain.

It establishes:

* System boundaries
* Core architectural layers
* Responsibilities of each module
* Package boundaries
* Data flow
* Dependency rules
* Communication model

This document intentionally avoids implementation details.

Implementation planning, algorithms, APIs, and data structures are specified in later documents.

This document answers one question:

> **How is CacheBrain architected?**

---

# 2. Architectural Objectives

The architecture must satisfy the following goals.

* Modular
* Lightweight
* Deterministic
* Framework-independent
* Storage-independent
* Extensible
* Highly testable
* Easy to reason about
* Minimal runtime overhead

---

# 3. Architectural Overview

CacheBrain sits between the application and the cache provider.

```text
                    Application
                          │
                          ▼
                CacheBrain Public API
                          │
                          ▼
                CacheBrain Core Engine
        ┌──────────┬──────────┬──────────┐
        │          │          │          │
        ▼          ▼          ▼          ▼
   Registry    Graph      Traversal   Invalidation
                Engine      Engine      Engine
        │          │          │          │
        └──────────┴──────────┴──────────┘
                          │
                          ▼
                    Driver Interface
                          │
                          ▼
                    Redis Driver
                          │
                          ▼
                        Redis
```

The orchestration engine owns business semantics.

The driver owns storage semantics.

---

# 4. Layered Architecture

The project is divided into five architectural layers.

---

## Layer 1 — Application Layer

Responsibilities:

* Business logic
* Cache registration
* Cache usage
* Dependency declaration
* Invalidation requests

The application never performs dependency traversal.

Example:

```text
User Updated

↓

Invalidate User Cache
```

Not:

```text
Delete Dashboard

Delete Reports

Delete Analytics

Delete Notifications
```

---

## Layer 2 — Public API

The Public API is the only entry point into CacheBrain.

Responsibilities:

* Framework initialization
* Cache registration
* Dependency registration
* Cache operations
* Invalidation requests

No application should directly communicate with internal modules.

---

## Layer 3 — Core Engine

The Core Engine contains all orchestration logic.

Responsibilities:

* Registry
* Dependency Graph
* Traversal
* Validation
* Invalidation Planning

The Core Engine must never know:

* Redis implementation details
* Express internals
* HTTP requests
* Database technology

---

## Layer 4 — Driver Layer

Drivers translate generic cache operations into provider-specific commands.

Responsibilities:

* Store
* Retrieve
* Delete
* Exists
* Batch operations

Drivers do **not**:

* understand dependencies
* traverse graphs
* perform invalidation planning

---

## Layer 5 — Storage Layer

Examples:

* Redis
* Valkey (future)
* Memory Driver (future)

The storage layer has no knowledge of CacheBrain.

---

# 5. Core Modules

The Core Engine is divided into independent modules.

---

## 5.1 Registry

Purpose

Maintain every cache definition within the application.

Responsibilities

* Register caches
* Validate duplicate registrations
* Lookup cache definitions
* Provide metadata

Does NOT

* traverse dependencies
* delete cache
* communicate with Redis

---

## 5.2 Dependency Graph

Purpose

Represent cache relationships as a directed graph.

Responsibilities

* Create nodes
* Create edges
* Validate graph
* Detect cycles
* Expose graph traversal information

Graph Example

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

---

## 5.3 Traversal Engine

Purpose

Determine which nodes become affected.

Responsibilities

* DFS/BFS traversal
* Descendant discovery
* Duplicate elimination
* Traversal ordering

Input

```text
Orders
```

Output

```text
Orders

↓

User

↓

Dashboard

↓

Reports
```

---

## 5.4 Validation Engine

Purpose

Ensure the graph is valid.

Checks include:

* duplicate cache names
* duplicate dependencies
* self-dependencies
* circular dependencies
* missing cache definitions

Validation occurs before runtime.

---

## 5.5 Invalidation Engine

Purpose

Coordinate invalidation.

Responsibilities

* Request traversal
* Build invalidation plan
* Call driver
* Prevent duplicate deletions

This engine never communicates directly with Redis.

It communicates through the Driver Interface.

---

# 6. Package Architecture

Version 1 consists of three packages.

```text
packages/

├── core/
├── redis/
└── express/
```

---

## core

Contains:

* Registry
* Graph
* Traversal
* Validation
* Public API
* Interfaces

No framework dependencies.

No Redis dependencies.

---

## redis

Contains:

* Redis Driver
* Driver implementation
* Redis configuration

Depends on:

* core

Core must never depend on redis.

---

## express

Contains:

* Express integration
* Middleware
* Request helpers

Depends on:

* core

Core must never depend on Express.

---

# 7. Dependency Rules

Allowed

```text
express

↓

core
```

```text
redis

↓

core
```

Not Allowed

```text
core

↓

express
```

```text
core

↓

redis
```

```text
redis

↓

express
```

This prevents circular package dependencies.

---

# 8. Dependency Direction

High-level modules should never depend on low-level implementations.

Correct

```text
Application

↓

Interface

↓

Implementation
```

Incorrect

```text
Application

↓

Redis Implementation

↓

Interface
```

Interfaces always point downward.

Implementations always point upward.

---

# 9. Communication Flow

When cache invalidation occurs:

```text
Application

↓

Public API

↓

Registry Lookup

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
```

Every responsibility has exactly one owner.

---

# 10. Initialization Flow

Startup sequence:

```text
Initialize CacheBrain

↓

Register Driver

↓

Register Cache Definitions

↓

Register Dependencies

↓

Validate Graph

↓

Ready
```

If validation fails:

Initialization must fail.

The application should never start with an invalid dependency graph.

---

# 11. Runtime Flow

Example

User updates an order.

```text
Application

↓

invalidate("Orders")

↓

Graph Traversal

↓

Determine Affected Nodes

↓

Driver Deletes Cache

↓

Complete
```

The application never computes affected caches.

The framework owns that responsibility.

---

# 12. Architectural Constraints

The architecture intentionally prohibits several practices.

---

## No Global State

Avoid mutable singleton state.

Instances should be explicit.

---

## No Runtime Discovery

The framework must never scan:

* directories
* source code
* decorators
* metadata

Everything should be explicitly registered.

---

## No Reflection

Reflection introduces hidden behavior.

Avoid it entirely.

---

## No Framework Coupling

Core must compile without:

* Express
* NestJS
* Fastify

---

## No Driver Coupling

Core should never import Redis packages.

---

# 13. Scalability Considerations

Although Version 1 targets a single process, the architecture should naturally support future expansion.

Possible future drivers:

* Valkey
* Memcached
* In-Memory
* Distributed implementations

No redesign should be required.

---

# 14. Why This Architecture

This architecture was selected because it provides:

* Strong separation of concerns
* Excellent testability
* Independent packages
* Clear ownership
* Predictable dependencies
* Minimal coupling
* Easy extensibility

Every module has one clearly defined responsibility.

This minimizes complexity as the framework evolves.

---

# 15. Exit Criteria

This document is complete when:

* Architectural layers are defined.
* Package boundaries are established.
* Core modules are identified.
* Responsibilities are assigned.
* Dependency rules are documented.
* Communication flow is defined.
* Initialization flow is established.
* Runtime execution flow is documented.
* Architectural constraints are finalized.

This document becomes the definitive architectural blueprint for CacheBrain. Every implementation must conform to the structure defined here.

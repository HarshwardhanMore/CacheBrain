# 06_DEPENDENCY_GRAPH_ENGINE.md

**Document Type:** Dependency Graph Engine Specification
**Project:** CacheBrain
**Document ID:** 06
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

---

# 1. Purpose

The Dependency Graph Engine is the heart of CacheBrain.

Everything else in the framework ultimately exists to support this component.

The Registry defines cache resources.

The Driver stores cache data.

The Invalidation Engine executes cache deletion.

The **Dependency Graph Engine** determines **what must be invalidated**.

Without this engine, CacheBrain becomes another cache wrapper.

This document defines the conceptual architecture, responsibilities, rules, constraints, and behavior of the dependency graph.

Implementation details (classes, interfaces, algorithms, and code) are intentionally excluded and will be covered in implementation planning.

---

# 2. Responsibilities

The Dependency Graph Engine is responsible for:

* Representing cache relationships.
* Maintaining the dependency graph.
* Validating graph integrity.
* Preventing invalid graph structures.
* Providing traversal capabilities.
* Supporting deterministic invalidation planning.

The graph engine is **not** responsible for:

* Redis communication
* Cache storage
* TTL
* Serialization
* Express integration
* Driver implementation

---

# 3. Why a Dependency Graph?

Cache invalidation is fundamentally a graph problem.

Consider the following relationships.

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

If `Orders` changes:

* Orders becomes stale.
* User becomes stale.
* Dashboard becomes stale.
* Reports becomes stale.

Without a graph, every dependency must be remembered manually.

With a graph, traversal becomes deterministic.

---

# 4. Graph Model

CacheBrain models cache resources as a **Directed Graph (Directed Acyclic Graph - DAG)**.

Definitions:

* **Node** → Cache Resource
* **Edge** → Dependency Relationship

Example:

```text
Orders
   │
   ▼
User
   │
   ▼
Dashboard
```

Nodes:

* Orders
* User
* Dashboard

Edges:

* Orders → User
* User → Dashboard

---

# 5. Why a Directed Graph?

Dependencies are directional.

Example:

```text
Dashboard
dependsOn
User
```

This does **not** imply:

```text
User
dependsOn
Dashboard
```

Direction is essential because invalidation propagates in one direction only.

---

# 6. Why a Directed Acyclic Graph (DAG)?

Version 1 intentionally requires the dependency graph to be acyclic.

Example of a valid graph:

```text
Orders
   │
   ▼
User
   │
   ▼
Dashboard
```

Invalid graph:

```text
Orders
   │
   ▼
Dashboard
   │
   ▼
Orders
```

Cycles introduce:

* infinite traversal
* unpredictable invalidation
* ambiguous ownership
* unnecessary complexity

Cycles are prohibited.

---

# 7. Graph Components

The graph consists of only two concepts.

---

## Nodes

A node represents one logical cache resource.

Examples:

* User
* Orders
* Dashboard
* Reports
* Analytics

A node does **not** represent:

* Redis keys
* Database tables
* URLs
* Controllers

It represents a business resource.

---

## Edges

Edges represent dependency relationships.

Example:

```text
Dashboard

↓

User
```

Meaning:

Dashboard depends on User.

Whenever User changes:

Dashboard must also become invalid.

---

# 8. Graph Rules

Every graph must satisfy the following rules.

---

## Rule 1 — Unique Nodes

Every cache definition must be unique.

Valid:

```text
User
Orders
Dashboard
```

Invalid:

```text
User
User
Dashboard
```

---

## Rule 2 — Valid References

Dependencies may only reference existing nodes.

Valid:

```text
Dashboard

↓

User
```

Invalid:

```text
Dashboard

↓

UnknownCache
```

Initialization must fail.

---

## Rule 3 — No Self Dependency

Invalid:

```text
User

↓

User
```

Self-dependencies provide no value.

---

## Rule 4 — No Duplicate Edges

Valid:

```text
Orders

↓

User
```

Invalid:

```text
Orders

↓

User

Orders

↓

User
```

Duplicate relationships must be rejected.

---

## Rule 5 — No Cycles

Cycles invalidate the graph.

Example:

```text
Orders

↓

User

↓

Dashboard

↓

Orders
```

Initialization must fail immediately.

---

# 9. Graph Lifecycle

The dependency graph follows a strict lifecycle.

```text
Empty

↓

Register Nodes

↓

Register Edges

↓

Validate

↓

Freeze

↓

Runtime Traversal
```

After freezing:

* Nodes cannot change.
* Edges cannot change.
* Structure cannot change.

This guarantees deterministic runtime behavior.

---

# 10. Graph Validation

Validation occurs once during initialization.

Validation checks include:

* duplicate nodes
* missing nodes
* duplicate edges
* self-dependencies
* circular dependencies
* disconnected references

Applications must never start with an invalid graph.

---

# 11. Graph Traversal

The graph must support traversal beginning from any node.

Example:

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

Traversal starting from:

```text
Orders
```

Produces:

```text
Orders

↓

User

↓

Dashboard

↓

Reports
```

Traversal order must remain deterministic.

---

# 12. Traversal Requirements

Traversal must satisfy the following:

* Every reachable node is visited exactly once.
* Duplicate visits are prohibited.
* Traversal order is deterministic.
* Infinite traversal is impossible.
* Traversal is independent of storage implementation.

The traversal algorithm itself will be selected during implementation, but observable behavior must remain identical regardless of internal implementation.

---

# 13. Graph Ownership

The Dependency Graph owns:

* relationships
* adjacency information
* validation state

It does **not** own:

* cache values
* Redis keys
* storage operations
* invalidation execution

Its responsibility ends after identifying affected resources.

---

# 14. Error Handling

Graph validation errors must be descriptive.

Poor example:

```text
Invalid Graph
```

Preferred example:

```text
Circular dependency detected.

Orders
↓

Dashboard
↓

Reports
↓

Orders
```

Developers should understand the problem immediately without inspecting source code.

---

# 15. Performance Expectations

The graph is constructed exactly once during application startup.

During runtime:

* No graph rebuilding.
* No repeated validation.
* No dynamic restructuring.

Runtime operations should reuse the existing graph.

The graph should remain lightweight and memory efficient.

---

# 16. Future Extensibility

Although Version 1 remains intentionally simple, the graph architecture should support future enhancements without redesign.

Potential future capabilities include:

* Graph visualization
* Dependency inspection
* Graph export
* Diagnostics
* Runtime analytics
* CLI inspection
* Graph metrics

Version 1 should not implement these features, but it must not prevent them.

---

# 17. Design Constraints

The Dependency Graph must never:

* know Redis exists
* import framework code
* perform cache deletion
* communicate with drivers
* contain business logic
* execute invalidation

It is purely a dependency model.

---

# 18. Acceptance Criteria

The Dependency Graph Engine is considered complete when it can:

* Represent every cache definition as a node.
* Represent every dependency as a directed edge.
* Reject invalid graph structures.
* Detect circular dependencies.
* Support deterministic traversal.
* Freeze after initialization.
* Remain independent of storage and framework implementations.

---

# 19. Exit Criteria

This document is complete when:

* The graph model is formally defined.
* Graph responsibilities are documented.
* Validation rules are finalized.
* Traversal behavior is specified.
* Architectural boundaries are established.
* Runtime expectations are documented.
* Future extensibility is considered.

This document defines the conceptual foundation of the CacheBrain orchestration engine. Every implementation of the graph subsystem must conform to the principles and constraints described here.

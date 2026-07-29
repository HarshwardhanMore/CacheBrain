# 03_ENGINEERING_PRINCIPLES.md

**Document Type:** Engineering Principles
**Project:** CacheBrain
**Document ID:** 03
**Version:** 1.0.0
**Status:** Approved (Engineering Baseline)
**Audience:** Project Maintainers, Contributors, Software Architects, AI Coding Agents (Codex CLI), Reviewers

**Dependencies:**

* 00_PROJECT_OVERVIEW.md
* 01_PROJECT_VISION.md
* 02_COMPETITOR_AND_GAP_ANALYSIS.md

---

# 1. Purpose

This document defines the engineering principles that govern the design, implementation, evolution, and maintenance of CacheBrain.

Unlike architectural documents that describe **what** the system is composed of, this document defines **how engineering decisions must be made**.

Every contributor—human or AI—must follow these principles when proposing architecture, writing code, reviewing pull requests, or introducing new features.

These principles are intentionally stable and should rarely change.

---

# 2. Engineering Philosophy

CacheBrain is built with a single engineering philosophy:

> **Solve one problem exceptionally well instead of solving many problems adequately.**

The project intentionally focuses on **dependency-aware cache orchestration**.

Everything else is secondary.

Whenever a proposed feature expands the project beyond this responsibility, it should be questioned before implementation begins.

---

# 3. Fundamental Engineering Principles

The following principles have the highest priority.

If two principles conflict, they should be evaluated in the order presented below.

---

## 3.1 Correctness Before Features

Correct behavior is more important than feature count.

A smaller framework that behaves predictably is significantly more valuable than a larger framework with inconsistent behavior.

Questions to ask:

* Is the dependency traversal always correct?
* Is invalidation deterministic?
* Can stale cache still occur?
* Can developers trust the framework?

Version 1 must prioritize correctness over capability.

---

## 3.2 Simplicity Before Cleverness

Prefer solutions that are easy to understand.

Avoid:

* unnecessary abstractions
* complex generic systems
* metaprogramming
* reflection
* hidden runtime behavior

Future contributors should understand the implementation without reverse engineering it.

---

## 3.3 Explicit Over Implicit

Everything important should be declared explicitly.

Examples:

Good:

```text
Dashboard depends on User.
```

Bad:

```text
Framework automatically inferred Dashboard dependency.
```

Good:

```text
Register cache.
Register dependency.
```

Bad:

```text
Framework discovers relationships dynamically.
```

Developers should always understand why the framework behaves the way it does.

---

## 3.4 Deterministic Behavior

The same input must always produce the same output.

Given:

* identical dependency graph
* identical cache registry
* identical invalidation request

The framework must always invalidate the exact same cache entries.

Deterministic systems are easier to:

* debug
* test
* reason about
* trust

---

## 3.5 Single Responsibility

Every major component should have one responsibility.

Examples:

Registry

* manages cache definitions

Dependency Graph

* manages relationships

Traversal Engine

* computes affected nodes

Driver

* communicates with storage

Express Adapter

* integrates with Express

No component should perform multiple unrelated responsibilities.

---

## 3.6 Separation of Concerns

Business logic must remain independent from infrastructure.

Application

↓

CacheBrain Core

↓

Driver

↓

Redis

Each layer should know only what it needs to know.

The orchestration engine should never depend on Redis implementation details.

Likewise, Redis should never know about dependency relationships.

---

## 3.7 Composition Over Inheritance

Prefer composition whenever possible.

Example:

Good

```
Registry
    ↓
Graph
    ↓
Traversal
```

Instead of:

```
BaseRegistry

↓

AdvancedRegistry

↓

ExtendedRegistry
```

Composition produces smaller, more testable modules.

---

## 3.8 Predictable Public APIs

Public APIs should:

* be minimal
* be consistent
* avoid overloads
* avoid surprising behavior

Every public API should be understandable without reading the source code.

---

## 3.9 Stable Core

The core orchestration engine should change infrequently.

Adapters and integrations may evolve more rapidly.

The stability hierarchy should be:

Core Engine

↓

Public API

↓

Drivers

↓

Adapters

↓

Examples

---

## 3.10 Extensibility Through Interfaces

Future expansion should occur by introducing implementations rather than modifying existing behavior.

Examples:

Good:

```
Redis Driver

Valkey Driver

Memory Driver
```

Bad:

```
Redis Driver

↓

200 if statements
```

The architecture should naturally support additional drivers.

---

# 4. Architectural Boundaries

The following boundaries are mandatory.

---

## Core Engine

Responsible for:

* registry
* dependency graph
* traversal
* invalidation planning
* validation

Must never depend on:

* Express
* Redis
* Node HTTP APIs

---

## Driver Layer

Responsible for:

* storage operations
* communication with cache providers

Must never:

* compute graph traversal
* know application relationships

---

## Adapter Layer

Responsible for:

* framework integration

Must never:

* implement orchestration logic

---

## Application Layer

Responsible for:

* registering caches
* declaring dependencies
* invalidating business resources

Must not implement graph traversal itself.

---

# 5. Design Constraints

The following constraints intentionally simplify the framework.

---

## No Runtime Magic

Avoid:

* decorators that hide behavior
* automatic scanning
* reflection-based discovery
* filesystem scanning
* convention-over-configuration

Behavior should always be explicit.

---

## No Hidden State

The framework should never maintain undocumented internal behavior.

Everything important should be inspectable.

---

## No Global Mutable Behavior

Global mutable state makes testing and debugging difficult.

Configuration should be explicit.

---

## No Circular Dependencies

Circular dependencies between cache definitions should be rejected.

Cycle detection is mandatory.

The framework should fail fast with meaningful diagnostics.

---

## No Silent Failures

Invalid configurations should never be ignored.

Developers should receive descriptive errors immediately.

---

# 6. Performance Principles

Performance matters, but only after correctness.

Optimization should never sacrifice readability.

---

## Expected Characteristics

The framework should:

* minimize allocations
* avoid unnecessary traversals
* avoid duplicate invalidation
* avoid repeated graph construction

Dependency graphs should be built once and reused.

---

## Premature Optimization

Version 1 should avoid unnecessary complexity introduced solely for theoretical performance gains.

Optimize only after profiling demonstrates a need.

---

# 7. Error Handling Philosophy

Errors should be:

* descriptive
* actionable
* deterministic

Bad:

```
Unknown Error
```

Good:

```
Circular dependency detected:

Orders

↓

Dashboard

↓

Orders
```

Every error should help developers resolve the issue quickly.

---

# 8. Testing Philosophy

Engineering quality depends on testing.

Every critical component should be independently testable.

Testing priorities:

1. Dependency graph correctness
2. Traversal correctness
3. Invalidation correctness
4. Driver integration
5. Adapter integration

The core engine should achieve the highest test coverage within the project.

---

# 9. Documentation Philosophy

Documentation is part of the product.

Code should implement documentation—not replace it.

Before implementing a feature:

* architecture should exist
* specification should exist
* acceptance criteria should exist

Implementation should never invent behavior absent from the specifications.

---

# 10. AI Engineering Guidelines

AI coding agents must follow these principles exactly.

They must never:

* introduce undocumented features
* modify architecture without approval
* violate document dependencies
* optimize by changing observable behavior
* bypass specifications

Before implementation, AI agents should verify:

* required documents have been read
* dependencies are satisfied
* implementation matches specifications
* public APIs remain consistent

If ambiguity exists, implementation should stop until clarification is available.

---

# 11. Decision Framework

Every architectural proposal should answer the following questions.

1. Does it simplify dependency-aware cache orchestration?
2. Does it preserve deterministic behavior?
3. Does it maintain architectural boundaries?
4. Does it increase maintainability?
5. Can it be understood by a new contributor?
6. Is it consistent with previous documentation?
7. Can it be tested independently?

If any answer is "No", the proposal should be reconsidered.

---

# 12. Long-Term Engineering Goals

Over the lifetime of CacheBrain, the engineering approach should produce:

* a stable core engine
* minimal breaking changes
* predictable public APIs
* independent packages
* high-quality documentation
* excellent developer experience
* maintainable codebase
* reliable automated testing

Engineering quality should improve with each release without compromising simplicity.

---

# 13. Exit Criteria

This document is complete when:

* Engineering philosophy is established.
* Core engineering principles are documented.
* Architectural boundaries are defined.
* Design constraints are explicit.
* Error handling philosophy is established.
* Performance philosophy is documented.
* AI implementation expectations are defined.
* Future contributors have a consistent framework for making engineering decisions.

This document becomes the engineering standard that governs every subsequent architecture, specification, implementation, review, and release activity within the CacheBrain project.

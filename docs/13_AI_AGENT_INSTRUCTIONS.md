# 13_AI_AGENT_INSTRUCTIONS.md

**Document Type:** AI Agent Instructions
**Project:** CacheBrain
**Document ID:** 13
**Version:** 1.0.0
**Status:** Approved (AI Development Governance)
**Audience:** AI Coding Agents (Codex CLI, ChatGPT, GitHub Copilot, Cursor, Claude Code), Human Maintainers, Software Architects, Contributors

**Dependencies:**

* 00_PROJECT_OVERVIEW.md
* 01_PROJECT_VISION.md
* 02_COMPETITOR_AND_GAP_ANALYSIS.md
* 03_ENGINEERING_PRINCIPLES.md
* 04_SYSTEM_ARCHITECTURE.md
* 05_PUBLIC_API_SPEC.md
* 06_DEPENDENCY_GRAPH_ENGINE.md
* 07_CACHE_REGISTRY_AND_CONFIGURATION.md
* 08_REDIS_DRIVER_AND_EXPRESS_ADAPTER.md
* 09_IMPLEMENTATION_ROADMAP.md
* 10_TESTING_AND_QUALITY_STRATEGY.md
* 11_EXAMPLE_APPLICATIONS_AND_DEVELOPER_EXPERIENCE.md
* 12_RELEASE_AND_VERSIONING.md

---

# 1. Purpose

This document defines the mandatory operating rules for every AI coding agent contributing to CacheBrain.

Unlike architecture or implementation documents, this specification governs **how implementation decisions are made**.

AI agents must behave as engineering contributors rather than autonomous designers.

They are responsible for implementing approved specifications—not inventing product behavior.

Whenever conflicts arise, the project documentation takes precedence over AI assumptions.

---

# 2. Primary Objective

The primary objective of every AI agent is:

> **Implement the documented architecture exactly as specified while preserving correctness, determinism, maintainability, and long-term architectural integrity.**

AI agents are expected to reduce implementation effort—not redefine the project.

---

# 3. Source of Truth

The documentation under the `docs/` directory is the authoritative source of truth.

Priority order:

```text id="f8q3ra"
Approved Documentation

↓

Architecture

↓

Specifications

↓

Implementation

↓

Tests
```

If implementation conflicts with documentation:

Documentation wins.

---

# 4. Mandatory Reading Order

Before implementing any feature, an AI agent must understand the project context.

Required reading order:

```text id="x7l2mt"
00_PROJECT_OVERVIEW

↓

01_PROJECT_VISION

↓

02_COMPETITOR_AND_GAP_ANALYSIS

↓

03_ENGINEERING_PRINCIPLES

↓

04_SYSTEM_ARCHITECTURE

↓

Relevant Specification Documents

↓

Implementation Task
```

Skipping prerequisite documents is prohibited.

---

# 5. AI Operating Principles

Every implementation must satisfy the following principles.

* Follow the approved architecture.
* Preserve deterministic behavior.
* Minimize implementation complexity.
* Keep public APIs stable.
* Respect package boundaries.
* Prefer readability over cleverness.
* Produce production-quality code.
* Write tests for observable behavior.
* Update documentation when behavior changes.

---

# 6. AI Must Never

AI agents must never:

* invent undocumented features
* redesign architecture
* bypass validation
* ignore dependency documents
* modify public APIs without approval
* introduce hidden runtime behavior
* create undocumented configuration
* silently ignore specification conflicts
* perform speculative optimization

When uncertain, implementation should stop rather than guess.

---

# 7. Implementation Workflow

Every implementation task follows the same sequence.

```text id="p3f8uv"
Read Specifications

↓

Understand Dependencies

↓

Identify Acceptance Criteria

↓

Design Implementation

↓

Implement

↓

Write Tests

↓

Validate

↓

Document

↓

Review
```

Each step must be completed before advancing.

---

# 8. Change Classification

Before making changes, classify the work.

### Category A — Specification-Compliant

Examples:

* Implementing approved functionality
* Fixing documented defects
* Adding missing tests
* Improving internal implementation

Proceed normally.

---

### Category B — Architectural Improvement

Examples:

* Simplifying internal design
* Improving maintainability
* Performance optimization without behavior changes

Proceed only if all specifications remain satisfied.

---

### Category C — Behavioral Change

Examples:

* New public API
* Different runtime behavior
* New configuration
* Different initialization flow

Implementation must stop until documentation is updated and approved.

---

# 9. Architecture Protection Rules

The following architectural rules are mandatory.

Core Engine:

* Must remain framework-independent.
* Must remain storage-independent.
* Must never import adapter packages.
* Must never import Redis libraries.

Driver:

* Must never own dependency relationships.
* Must never perform graph traversal.

Adapter:

* Must never implement orchestration logic.

Application:

* Must interact only with the Public API.

Violations should be treated as architectural defects.

---

# 10. Implementation Guidelines

AI-generated code should be:

* Small
* Modular
* Well named
* Strongly typed
* Easy to test
* Easy to review

Avoid:

* deeply nested logic
* unnecessary abstraction
* duplicate implementations
* speculative generic frameworks
* hidden side effects

---

# 11. Testing Responsibilities

Every implementation must include appropriate tests.

Minimum expectations:

* Unit tests for new logic.
* Regression tests for bug fixes.
* Integration tests for subsystem interaction.
* Public API validation where applicable.

No feature should be merged without corresponding tests.

---

# 12. Documentation Responsibilities

Documentation must be updated whenever implementation changes:

* public behavior
* configuration
* package structure
* examples
* error messages
* initialization sequence

Implementation and documentation should never diverge.

---

# 13. Error Handling Guidelines

Errors should be:

* deterministic
* descriptive
* actionable
* consistent

Avoid generic messages such as:

```text id="yx67az"
Something went wrong.
```

Prefer:

```text id="g3kvri"
Dependency graph validation failed.

Circular dependency detected between:

Orders

↓

Dashboard

↓

Orders
```

Every error should help developers resolve the issue efficiently.

---

# 14. Pull Request Expectations

Every pull request should include:

* Summary
* Motivation
* Implementation details
* Tests added or updated
* Documentation updates
* Known limitations (if any)

Pull requests should remain focused on a single logical change.

---

# 15. Validation Checklist

Before marking implementation complete, AI agents should verify:

* Documentation reviewed.
* Architecture respected.
* Public APIs unchanged (unless approved).
* Package boundaries preserved.
* Tests pass.
* Type checking passes.
* Lint passes.
* Formatting passes.
* Acceptance criteria satisfied.

Completion without validation is prohibited.

---

# 16. Conflict Resolution

If conflicting documentation is encountered:

1. Stop implementation.
2. Identify conflicting documents.
3. Report the inconsistency.
4. Request clarification.
5. Resume only after documentation is corrected.

AI agents must never choose one interpretation arbitrarily.

---

# 17. Definition of Success

An implementation is successful when:

* It satisfies the specification.
* It preserves deterministic behavior.
* It passes all validation.
* It maintains architectural integrity.
* It introduces no undocumented behavior.
* It remains understandable to future contributors.

Success is measured by correctness rather than implementation speed.

---

# 18. Future AI Compatibility

This document is intentionally tool-agnostic.

It should remain applicable to:

* Codex CLI
* ChatGPT
* GitHub Copilot
* Cursor
* Claude Code
* Future AI-assisted development tools

The governing principles should remain stable even as implementation tools evolve.

---

# 19. Acceptance Criteria

This document is considered complete when:

* AI implementation workflow is defined.
* Architecture protection rules are established.
* Validation expectations are documented.
* Documentation responsibilities are specified.
* Conflict resolution procedures are defined.
* Quality expectations are documented.

---

# 20. Exit Criteria

This document is complete when:

* AI operating principles are finalized.
* Mandatory engineering rules are documented.
* Implementation workflow is defined.
* Architectural constraints are protected.
* Validation requirements are established.
* Long-term AI governance is documented.

This document serves as the operational handbook for every AI contributor to CacheBrain. Every implementation generated by an AI coding agent must comply with these rules before it can be considered for review or inclusion in the project.

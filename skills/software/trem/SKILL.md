---
name: trem
description: >-
  Guides Human-in-the-Loop (Hi-t-Lo) enterprise software engineering, TDD code generation,
  code reviews, PR audits, and refactoring against the TREM principles: Testable, Readable,
  Extensible, and Maintainable. Use this skill when writing production code with TDD,
  reviewing pull requests, hardening prototypes, or auditing code for ownership,
  knowledge transfer, and compliance.
category: software
---

# TREM — Hi-t-Lo Enterprise Engineering & Code Review

A software engineering quality framework built for **Human-in-the-Loop (Hi-t-Lo)** AI-assisted development in enterprise environments.

## When to Use (and When Not to Use)

- **Use this skill when**:
  - Writing production or enterprise features with AI assistance (using TDD as the Definition of Done).
  - Reviewing pull requests, auditing AI-generated code, or verifying architectural quality.
  - Refactoring legacy code or hardening a quick PoC/prototype for production deployment.
- **Skip or lighten this skill when**:
  - Building a throwaway PoC, exploratory spike, or short-lived "vibe-coding" prototype where rapid validation outweighs long-term ownership. (If the prototype graduates to production, run **Workflow 3** to harden it.)

> **Language-Specific Extension — Python**: When working on Python codebases (`.py`, `pyproject.toml`, `uv`, FastAPI, Typer, Pydantic, SQLAlchemy/Alembic, FastMCP), load and follow [`trem-python`](../trem-python/SKILL.md) alongside this skill for Python-specific stack standards, `pytest` TDD patterns, and idioms.

---

## Core Philosophy: Hi-t-Lo Enterprise Engineering

Vibe coding works for PoCs, but enterprise software depends on three human responsibilities:

1. **Code Ownership**: The developer and team—not the AI—own the code and are accountable for troubleshooting and resolving production incidents.
2. **Knowledge Transfer**: Enterprise applications run for years across evolving teams; code and tests must communicate domain intent clearly.
3. **Compliance & Auditability**: Teams must explain *why* the system behaves as it does and provide evidence that it adheres to enterprise software standards.

**TREM** operationalizes these responsibilities through four pillars:

- **T — Testable**: TDD serves as the *Definition of Done* for AI, provides explicit context on what must be built, and acts as executable knowledge transfer. Code is decoupled, deterministic, and dependency-injected.
- **R — Readable**: Human-readable code following team coding standards—self-documenting, low cognitive complexity, with comments explaining non-obvious *why* rather than *what* to accelerate onboarding and audits.
- **E — Extensible**: Open for extension, closed for modification, leveraging interfaces and composition so long-running enterprise applications adapt cleanly to future requirements.
- **M — Maintainable**: Single responsibility, small blast radius, explicit error handling, and high refactorability as business rules evolve.

---

## ⚡ Quick Assessment Checklist

When evaluating or generating code, verify these four core questions:

| Pillar | Focus Area | Enterprise Value | Verification Question |
| :--- | :--- | :--- | :--- |
| **T** (Testable) | **TDD, Decoupling & DI** | Definition of Done & Knowledge Transfer | Do tests define the expected behavior upfront, and can every unit run in isolation without real I/O, network, or global state? |
| **R** (Readable) | **Clarity & Coding Standards** | Knowledge Transfer & Compliance | Does the code follow team standards, and can a new engineer (or auditor) understand the business intent in 60 seconds? |
| **E** (Extensible) | **Open/Closed & Contracts** | Long-Running Adaptability | Can new features or integrations be added without modifying existing tested core logic? |
| **M** (Maintainable) | **Cohesion & Blast Radius** | Ownership & Safe Refactoring | Does every module have a single reason to change, with explicit error handling and safe refactorability? |

---

## 🛠️ Workflows

### Workflow 1: Code Review & PR Audit

Use this workflow to audit existing code, pull requests, or AI-generated diffs.

1. **Analyze Code Structure**: Read target source files and associated tests; identify module boundaries, dependencies, and control flows.
2. **Evaluate Against TREM Pillars** (consult [Anti-Patterns](references/anti-patterns.md) and [Review Rubric](references/review-rubric.md)):
   - **Testability Audit**: Check for missing unit tests, hardcoded dependencies (`new Service()`), hidden globals, static clocks, and coupled I/O.
   - **Readability Audit**: Check for deviations from project coding standards, deep nesting (>3 levels), ambiguous names, missing rationale comments on compliance/business rules, and complex boolean logic.
   - **Extensibility Audit**: Check for large `switch`/`if-else` chains on types, lack of interfaces/adapters, and tight vendor coupling.
   - **Maintainability Audit**: Check for god functions (>40 lines), shotgun surgery risks, swallowed errors, and missing boundary validation.
3. **Verify Ratings Against Rubric**: Assign 🟢 Pass, 🟡 Needs Work, or 🔴 Blocker per pillar using [Review Rubric](references/review-rubric.md). Confirm every 🔴 Blocker has a concrete remediation.
4. **Generate Structured TREM Report**: Output findings using the Standard TREM Review Output Template below, including ownership and audit notes.

---

### Workflow 2: Hi-t-Lo TDD Code Generation

Use this workflow whenever writing new enterprise features or non-trivial code with AI assistance.

1. **Define Context & Tests First (Red)**:
   - Clarify requirements, domain invariants, edge cases, and team coding standards.
   - Draft the unit/acceptance tests first as the **Definition of Done** and explicit context for implementation.
   - **Hi-t-Lo Checkpoint**: Present the proposed contracts and test cases to the human owner for confirmation before writing production code (unless the user explicitly requested autonomous execution with pre-defined tests).
2. **Implement Minimal Passing Code (Green)**:
   - Inject external dependencies (DB, HTTP client, filesystem, clock) via constructors/parameters.
   - Write clean, standards-compliant code to satisfy the agreed tests.
   - **Verification**: Run the test suite and confirm all new and existing tests pass before proceeding.
3. **TREM Self-Audit & Refactor**:
   - **Testability**: Confirm tests are deterministic and isolated from live I/O.
   - **Readability**: Flatten control flow with guard clauses, use expressive domain naming, and document non-obvious *why*.
   - **Extensibility**: Extract interfaces/contracts for behaviors expected to vary over the application's lifecycle.
   - **Maintainability**: Enforce single responsibility, explicit error handling, and small blast radius.
   - **Verification**: Re-run the test suite and linters/type-checkers to confirm refactoring kept everything green.
4. **Ownership & Audit Handoff**:
   - Summarize key architectural decisions (*why*), compliance/standard alignments, and test verification results so the human developer can confidently own, explain, and merge the change.

---

### Workflow 3: TREM Refactoring (Legacy & PoC Hardening)

Use this workflow when modernizing legacy code or hardening a PoC/vibe-coded prototype into production-grade software.

1. **Establish Safety Net (Characterization Tests)**:
   - Before modifying behavior, write characterization tests locking in current observable behavior and edge cases.
   - **Verification**: Run the characterization tests and confirm they pass on the unmodified code.
2. **Extract Interfaces & Invert Dependencies (*Testability*)**: Introduce abstractions for external I/O, clocks, and services, and inject them.
3. **Flatten Control Flow & Align Standards (*Readability*)**: Replace nested conditions with guard clauses, adopt intention-revealing names, and align with project coding standards.
4. **Apply Behavioral Patterns (*Extensibility*)**: Replace condition-heavy branching with Strategy, Factory, or Adapter patterns.
5. **Enforce Single Responsibility (*Maintainability*)**: Split monolithic routines into cohesive, focused units with structured error handling.
6. **Verify & Document Handoff**:
   - **Verification**: Re-run all tests (plus newly added unit tests for extracted modules) and confirm zero regressions.
   - Document *why* the structural changes were made for reviewer sign-off and knowledge transfer.

---

### Edge Cases & Fallbacks

- **No test runner configured in the repo**: Do not silently skip Testability. Propose a minimal test harness setup first (or document exact runnable test cases alongside the code) and flag missing automated test execution in the Ownership & Audit Handoff.
- **Urgent hotfix / strict minimal-diff constraint**: Apply targeted TREM fixes strictly within the touched boundary (guard clauses, explicit error handling, unit test covering the regression) and log broader architectural debt as follow-up items rather than performing an unrequested rewrite.

---

## 📋 Standard TREM Review Output Template

When providing a TREM code review, use the following structured output:

````markdown
# 🛡️ TREM Code Review Report

## Executive Summary
[1-2 paragraph summary of overall code quality, architectural strengths, key risks, and production readiness.]

## 📊 TREM Scorecard

| Pillar | Status | Key Observations |
| :--- | :---: | :--- |
| **Testable** | 🟢/🟡/🔴 | [Summary of TDD coverage & testability findings] |
| **Readable** | 🟢/🟡/🔴 | [Summary of readability, coding standards & knowledge transfer findings] |
| **Extensible** | 🟢/🟡/🔴 | [Summary of extensibility findings] |
| **Maintainable** | 🟢/🟡/🔴 | [Summary of maintainability & refactorability findings] |

---

## 🔍 Detailed Findings & Recommendations

### 1. Testability (T)
- ⚠️ **[Issue Title]** (Line XX-YY): [Description of problem, e.g. tightly coupled database client or missing unit tests]
  - **Remediation**: [How to fix, e.g. introduce Repository interface, constructor injection, and unit tests]

### 2. Readability (R)
- 💡 **[Issue Title]** (Line XX-YY): [Description of problem, e.g. nested ternary expressions or missing business-rule rationale]
  - **Remediation**: [How to fix, e.g. extract descriptive helper with early return and add rationale comment]

### 3. Extensibility (E)
- ⚠️ **[Issue Title]** (Line XX-YY): [Description of problem, e.g. hardcoded payment gateway switch]
  - **Remediation**: [How to fix, e.g. apply Strategy pattern]

### 4. Maintainability (M)
- 🚨 **[Issue Title]** (Line XX-YY): [Description of problem, e.g. swallowed exception without logging]
  - **Remediation**: [How to fix, e.g. structured custom error with context propagation]

---

## 🛡️ Ownership, Knowledge Transfer & Audit Notes
- **Architectural Rationale (*Why*)**: [Explain why key design/remediation decisions align with enterprise standards.]
- **Verification Evidence**: [List tests/checks run or required as Definition of Done before merge.]
- **Human Sign-Off Focus**: [Highlight any business rules, compliance constraints, or trade-offs requiring human owner approval.]

---

## 🚀 Refactored Implementation & Verification Tests

```[language]
// Present the clean, TREM-compliant refactored version and unit tests
```
````

---

## 📚 Deep Dive References & Examples

- [TREM Python Extension (`trem-python`)](../trem-python/SKILL.md) — Use for Python codebases (`uv`, `pytest`, FastAPI, Typer, Pydantic, Alembic/SQLAlchemy, FastMCP).
- [TREM Principles In-Depth](references/trem-principles.md) — Comprehensive technical reference on modern software design patterns, TDD, and standards for T, R, E, and M.
- [Anti-Patterns & Code Smells](references/anti-patterns.md) — Catalog of typical violations and how to diagnose them.
- [Review Rubric & Scoring Guide](references/review-rubric.md) — Severity tiers (Blocker, Needs Work, Pass) and rubric definitions.
- [Code Review Walkthrough Example](examples/code-review-walkthrough.md) — End-to-end refactoring and TDD verification demonstration.

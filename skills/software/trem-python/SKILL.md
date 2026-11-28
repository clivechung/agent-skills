---
name: trem-python
description: >-
  Guides Human-in-the-Loop (Hi-t-Lo) enterprise Python engineering, TDD code generation,
  code reviews, PR audits, and refactoring against TREM principles (Testable, Readable,
  Extensible, Maintainable) using uv, Typer, logging, FastAPI, Pydantic, Alembic/SQLAlchemy,
  and FastMCP. Use this skill when writing production Python code with TDD, reviewing
  Python PRs, hardening Python prototypes, or designing Python APIs, CLIs, and MCP servers.
category: software
---

# TREM Python — Hi-t-Lo Enterprise Engineering Framework

A Python-specialized extension of the core [TREM](../trem/SKILL.md) framework (**Testable, Readable, Extensible, Maintainable**) tailored for **Human-in-the-Loop (Hi-t-Lo)** enterprise engineering on the modern Python stack.

## When to Use (and When Not to Use)

- **Use this skill when**:
  - Writing production Python services, FastAPI APIs, Typer CLIs, or FastMCP servers with AI assistance (using `pytest` TDD as the Definition of Done).
  - Reviewing Python pull requests, auditing AI-generated Python diffs, or verifying code ownership, knowledge transfer, and compliance.
  - Refactoring legacy Python code or hardening a Python PoC/vibe-coded script into a maintainable enterprise application.
- **Skip or lighten this skill when**:
  - Writing throwaway scripts, quick notebooks, or exploratory PoC spikes where rapid iteration outweighs long-term ownership. (When graduating a PoC to production, run **Workflow 3** to harden it.)

> **Core Framework Link**: For language-agnostic Hi-t-Lo principles (code ownership, knowledge transfer, compliance & auditability) and the 🟢/🟡/🔴 severity rubric, refer to [TREM](../trem/SKILL.md) and its [Review Rubric](../trem/references/review-rubric.md).

---

## 🏗️ Standard Python Technology Stack

| Capability | Standard Tool / Library | Key TREM Best Practice |
| :--- | :--- | :--- |
| **Package Manager** | `uv` | Declarative `pyproject.toml`, reproducible `uv.lock`, fast virtual environments with `uv run` and `uv add`. |
| **Configuration** | `pydantic` / `pydantic-settings` | Strongly-typed `BaseSettings`, environment variable loading, immutable configurations, validated input boundaries. |
| **Logging** | Standard library `logging` | Module-level `logger = logging.getLogger(__name__)`, structured log formatters, lazy formatting (`%s`), never `print()`. |
| **CLI Applications** | `typer` | Type-annotated CLI interfaces, dependency-injected helpers, tested with `typer.testing.CliRunner`. |
| **REST APIs** | `fastapi` | Dependency Injection via `Depends()`, Pydantic request/response models, isolated `APIRouter` modules, async I/O. |
| **Database & Migrations** | `alembic` + `sqlalchemy` (Async) | Declarative models, repository/unit-of-work patterns, automated schema migrations with Alembic, injected async sessions. |
| **MCP Servers** | `fastmcp` (or official MCP SDK) | Modular tool/resource definitions, decoupled business logic, strict type annotations, structured error returns. |
| **Testing (TDD)** | `pytest` + `pytest-asyncio` | TDD as Definition of Done; scoped fixtures, `AsyncMock`, `httpx.AsyncClient(transport=httpx.ASGITransport(app=app))` for warning-free ASGI testing. |

---

## ⚡ Python TREM Assessment Checklist

| Pillar | Python-Specific Focus | Enterprise Value | Verification Question |
| :--- | :--- | :--- | :--- |
| **T** (Testable) | **`pytest` TDD, FastAPI `Depends`, Constructor DI** | Definition of Done & Knowledge Transfer | Do `pytest` tests specify expected behavior upfront, and are DB sessions, HTTP clients, and clocks injected rather than instantiated inline? |
| **R** (Readable) | **PEP 484/585 Type Hints, `logging`, Guard Clauses** | Knowledge Transfer & Compliance | Does the code follow team Python standards (type hints, `logging` over `print`), with flat control flow and comments explaining non-obvious *why*? |
| **E** (Extensible) | **`typing.Protocol`, Pydantic Models, Strategies** | Long-Running Adaptability | Are external integrations and policies defined via `Protocol`/ABCs so new adapters plug in without modifying tested core services? |
| **M** (Maintainable) | **Layer Separation, Domain Exceptions, `alembic`** | Ownership & Safe Refactoring | Are routers/CLIs/MCP tools isolated from domain services and repositories, with explicit exception handling and versioned Alembic migrations? |

---

## 🛠️ Workflows

### Workflow 1: Python Code Review & TREM Audit

Use this workflow to audit existing Python code, PRs, or AI-generated diffs.

1. **Package & Environment Check**:
   - Verify dependencies are managed via `pyproject.toml` (`uv` / lockfile) and config uses `pydantic-settings` rather than scattered `os.getenv()` calls.
2. **Layering & Separation Audit**:
   - **Router / CLI / MCP Layer**: Ensure `fastapi.APIRouter`, `typer.Typer`, and `FastMCP` tools only handle input parsing, response/exit formatting, and delegation.
   - **Domain / Service Layer**: Ensure business logic contains no FastAPI request objects, `print()` statements, or raw SQL queries.
   - **Data Access Layer**: Ensure queries use injected SQLAlchemy `AsyncSession` instances and schema changes are versioned in `alembic`.
3. **Pillar Evaluation & Rubric Grading** (consult [Python Anti-Patterns](references/anti-patterns-python.md) and [Review Rubric](../trem/references/review-rubric.md)):
   - **Testability**: Verify `pytest` unit tests exist as Definition of Done and run without real DBs or live network calls.
   - **Readability**: Verify universal type annotations, standard `logging`, coding standard compliance, and rationale comments on compliance/business rules.
   - **Extensibility**: Verify `typing.Protocol` contracts for polymorphic dependencies.
   - **Maintainability**: Verify specific domain exceptions (no bare `except:`), structured logging context, and small blast radius.
   - **Verification**: Confirm every 🔴 Blocker includes a concrete remediation.
4. **Generate Structured TREM Report**: Produce output matching the [Standard TREM Review Output Template](#-standard-trem-review-output-template), including ownership and audit notes.

---

### Workflow 2: Hi-t-Lo TDD Python Code Generation

Use this workflow when building new enterprise Python modules, CLI tools, REST APIs, or MCP servers.

1. **Define Contracts & Tests First (Red)**:
   - Define `pydantic.BaseModel` DTOs, `pydantic_settings.BaseSettings`, and `typing.Protocol` dependency interfaces.
   - Draft `pytest` / `pytest-asyncio` tests first (using fixtures, `AsyncMock`, `ASGITransport`, or `CliRunner`) as the **Definition of Done** and explicit context.
   - **Hi-t-Lo Checkpoint**: Confirm proposed contracts, edge cases, and test cases with the human owner before writing production code (unless the user explicitly requested autonomous execution with pre-defined tests).
2. **Implement Domain Logic & Data Access (Green)**:
   - Build constructor-injected domain services using `logging.getLogger(__name__)` and explicit domain exceptions.
   - Implement SQLAlchemy async repository adapters satisfying domain `Protocol`s and generate Alembic migrations for schema changes.
3. **Implement Entry Points & Verify (`fastapi`, `typer`, `fastmcp`)**:
   - **FastAPI**: Wire dependencies via `Depends()`, return Pydantic response models, and translate domain errors in exception handlers.
   - **Typer**: Type-annotate CLI commands, output via `typer.echo` / `rich`, and delegate to domain services.
   - **FastMCP**: Expose tools via `@mcp.tool()` delegating directly to domain services with structured errors.
   - **Verification**: Run `uv run pytest` (and project linters/type-checkers such as `ruff` / `mypy` if configured) and confirm all tests pass.
4. **TREM Self-Audit, Refactor & Ownership Handoff**:
   - Audit against all four Python TREM pillars and refactor while keeping `uv run pytest` green.
   - Summarize architectural decisions (*why*), standards compliance, and test verification output so the human owner can review, explain, and merge with confidence.

---

### Workflow 3: Python TREM Refactoring (Legacy & PoC Hardening)

Use this workflow to refactor legacy Python code or harden a vibe-coded Python PoC for production.

1. **Establish Safety Net (Characterization Tests)**:
   - Write `pytest` characterization tests capturing existing observable behavior and edge cases before refactoring.
   - **Verification**: Run `uv run pytest` and confirm characterization tests pass on the unmodified code.
2. **Decouple Database & Globals (*Testability*)**:
   - Eliminate global engines/sessions; inject `AsyncSession` into repository adapters and version schema changes with Alembic.
3. **Replace Direct `os.environ` & Align Standards (*Readability*)**:
   - Consolidate scattered `os.getenv()` calls into `pydantic_settings.BaseSettings`, add strict PEP 484/585 type hints, flatten nesting with guard clauses, and replace `print()` with `logging.getLogger(__name__)`.
4. **Invert Dependencies & Extract Protocols (*Extensibility*)**:
   - Introduce `typing.Protocol` interfaces, wire FastAPI endpoints with `Depends()`, and separate Typer/FastMCP entry points from domain services.
5. **Harden Error Handling & Layer Boundaries (*Maintainability*)**:
   - Replace bare `except:` / `except Exception:` blocks with typed domain exceptions and explicit HTTP/CLI error translation.
6. **Verify & Document Handoff**:
   - **Verification**: Re-run `uv run pytest` (characterization + new unit tests) and confirm zero regressions.
   - Document *why* structural changes were made for reviewer sign-off and knowledge transfer.

---

### Edge Cases & Fallbacks

- **Repository does not use `uv` or lacks `pytest`**: Respect existing enterprise tooling (e.g., Poetry, pip, unittest) rather than forcing an unrequested toolchain migration, while still enforcing TDD, DI, `logging`, type hints, and layer separation. If no test runner exists, propose a minimal `pytest` setup and note missing test execution in the Ownership & Audit Handoff.
- **Urgent hotfix / minimal-diff constraint**: Apply targeted TREM guardrails within the touched boundary (regression `pytest` case, guard clause, explicit exception + `logger.exception`) and record wider architectural debt as follow-up work.

---

## 📋 Standard TREM Review Output Template

````markdown
# 🛡️ TREM Python Code Review Report

## Executive Summary
[Summary of the Python codebase/module, architectural strengths, key risks, and production readiness.]

## 📊 TREM Scorecard

| Pillar | Status | Key Observations (Python Stack) |
| :--- | :---: | :--- |
| **Testable** | 🟢/🟡/🔴 | [e.g., pytest TDD coverage, FastAPI DI readiness, mockability] |
| **Readable** | 🟢/🟡/🔴 | [e.g., Type hints, standard logging, guard clauses, coding standards] |
| **Extensible** | 🟢/🟡/🔴 | [e.g., Protocol definitions, Pydantic polymorphism, Strategy pattern] |
| **Maintainable** | 🟢/🟡/🔴 | [e.g., Alembic migrations, domain exceptions, layer separation] |

---

## 🔍 Detailed Findings & Recommendations

### 1. Testability (T)
- ⚠️ **[Issue]** (Line XX-YY): [e.g., Database engine initialized inside endpoint instead of injected with `Depends`, or missing `pytest` unit tests]
  - **Remediation**: [e.g., Extract to `get_db_session` dependency provider and add `pytest` unit test]

### 2. Readability (R)
- 💡 **[Issue]** (Line XX-YY): [e.g., `print()` statements used instead of `logging.getLogger(__name__)`]
  - **Remediation**: [e.g., Replace with structured `logger.info()` with contextual parameters]

### 3. Extensibility (E)
- ⚠️ **[Issue]** (Line XX-YY): [e.g., Hardcoded third-party API integration with no Protocol abstraction]
  - **Remediation**: [e.g., Define `class ClientProtocol(typing.Protocol)` and inject adapter]

### 4. Maintainability (M)
- 🚨 **[Issue]** (Line XX-YY): [e.g., Schema mutation without Alembic migration; missing Pydantic validation]
  - **Remediation**: [e.g., Add Alembic migration script and Pydantic schema model]

---

## 🛡️ Ownership, Knowledge Transfer & Audit Notes
- **Architectural Rationale (*Why*)**: [Explain why key design/remediation decisions align with enterprise Python standards.]
- **Verification Evidence**: [List `pytest` / linter / type-check results run or required as Definition of Done before merge.]
- **Human Sign-Off Focus**: [Highlight domain rules, migration risks, or compliance trade-offs requiring human owner approval.]

---

## 🚀 Refactored Implementation & Verification Tests (`pytest`)

```python
# Fully compliant, modern Python TREM implementation and pytest verification suite
```
````

---

## 📚 Deep Dive References & Examples

- [Core TREM Framework](../trem/SKILL.md) — Language-agnostic Hi-t-Lo enterprise principles and [Review Rubric](../trem/references/review-rubric.md).
- [Python TREM Principles](references/python-trem-principles.md) — Comprehensive guide on applying T, R, E, and M in Python.
- [Stack Architecture & Recipes](references/stack-patterns.md) — Patterns and best practices for `uv`, `typer`, `fastapi`, `pydantic`, `logging`, `alembic`, and `fastmcp`.
- [Python Anti-Patterns](references/anti-patterns-python.md) — Common Python code smells and their TREM solutions.
- [FastAPI + SQLAlchemy Refactor Walkthrough](examples/fastapi-trem-refactor.md) — Step-by-step refactoring example.
- [Typer CLI + FastMCP Server Example](examples/typer-fastmcp-example.md) — Building testable CLIs and MCP servers with shared domain logic.

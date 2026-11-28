# AI Agent Skills

A personal, curated collection of portable **AI agent skills** for coding assistants and autonomous workflows—spanning software engineering, AI/MCP tooling, and everyday lifestyle guides.

Structured around the Agent Skills specification and inspired by Matt Pocock's `write-a-skill` methodology, each skill is self-contained and ready to use across Gemini, Claude, ChatGPT, and MCP-compatible agents.

---

## 🧭 Skills Catalog

| Skill Name | Category | Primary Focus & Purpose | Skill File |
| :--- | :--- | :--- | :--- |
| **`trem`** | `software` | Language-agnostic **Human-in-the-Loop (Hi-t-Lo)** enterprise engineering, TDD code generation, code review, and refactoring framework based on four pillars: **T**estable, **R**eadable, **E**xtensible, and **M**aintainable. | [`SKILL.md`](skills/software/trem/SKILL.md) |
| **`trem-python`** | `software` | Python-specific **Hi-t-Lo** TREM engineering framework (extends `trem`) covering `pytest` TDD, `uv`, `typer`, `fastapi`, `pydantic`, `logging`, `alembic` / `sqlalchemy`, and `fastmcp`. | [`SKILL.md`](skills/software/trem-python/SKILL.md) |
| **`skillmcp`** | `ai` / `software` | Stateless Model Context Protocol (MCP) server integration over Streamable HTTP to discover, search, inspect, and retrieve agent skills dynamically. | [`SKILL.md`](skills/ai/skillmcp/SKILL.md) |
| **`pour-over-barista`** | `for-fun` | Master barista guide for pour-over coffee brewing, Timemore S3 Chestnut grinder calibration, 3-Pour and 4:6 brewing methods, and extraction troubleshooting. | [`SKILL.md`](skills/for-fun/pour-over-barista/SKILL.md) |

---

## 💡 Skill Usage Examples

### 1. `trem` — Hi-t-Lo Enterprise Engineering & Code Review

Guides Human-in-the-Loop (Hi-t-Lo) enterprise development using TDD as the Definition of Done, audits pull requests against the four TREM pillars (Testability, Readability, Extensibility, Maintainability), and produces a structured scorecard with ownership and audit notes.

**Sample Prompts:**
- *"Build a new billing discount service using Hi-t-Lo TDD and TREM principles."*
- *"Audit this pull request for testability bottlenecks, coding standards, and extensibility anti-patterns."*
- *"Harden this PoC order-processing function into a clean, TREM-compliant enterprise module."*

**Example Agent Workflow:**
1. Defines acceptance/unit tests upfront as the Definition of Done (with a human-in-the-loop checkpoint) or evaluates existing code for DI, cognitive complexity, open/closed compliance, and blast radius.
2. Generates a **TREM Scorecard** (🟢 / 🟡 / 🔴) alongside **Ownership, Knowledge Transfer & Audit Notes**.
3. Delivers concrete remediations, a refactored decoupled implementation, and deterministic unit tests.

---

### 2. `trem-python` — Hi-t-Lo Python Enterprise Engineering Framework

Extends [`trem`](skills/software/trem/SKILL.md) for Python codebases using Hi-t-Lo TDD (`pytest`) and modern idiomatic tooling: `uv`, `pydantic-settings`, `logging`, `fastapi`, `typer`, `alembic`, `sqlalchemy` (async), and `fastmcp`.

**Sample Prompts:**
- *"Build a new FastAPI microservice with Pydantic settings and async SQLAlchemy using Hi-t-Lo TDD and TREM Python standards."*
- *"Review this legacy Python script, eliminate bare `print()` statements, and convert configuration to Pydantic BaseSettings."*
- *"Harden this PoC Typer CLI tool into a testable enterprise module with shared domain services and pytest fixtures."*

**Example Agent Workflow:**
1. Defines Pydantic models, `typing.Protocol` contracts, and `pytest` tests upfront as the Definition of Done (with a Hi-t-Lo checkpoint).
2. Ensures all endpoints use `fastapi.Depends()` for test isolation with `pytest` and `httpx.AsyncClient(transport=ASGITransport(app=app))`.
3. Verifies schema migrations are tracked via `alembic`, logging uses `logging.getLogger(__name__)`, and audit/ownership notes accompany the handoff.

---

### 3. `skillmcp` — Stateless Skill Management MCP Server

Integrates with a containerized or remote SkillMCP server over stateless Streamable HTTP to query, search, and load skills on demand.

**Sample Prompts:**
- *"Search our remote SkillMCP server for any available testing and verification skills."*
- *"Fetch the complete instructions and reference guides for `trem-python` via SkillMCP."*
- *"Connect to `http://localhost:8080/mcp` and list all registered agent capabilities."*

**Example Agent Workflow:**
1. Connects to `POST /mcp` with stateless JSON-RPC over Streamable HTTP.
2. Executes tools like `list_skills`, `search_skills(query="...")`, and `get_skill(name="...")`.
3. Loads supplemental reference documents via `read_skill_reference` without polluting the model's base context.

---

### 4. `pour-over-barista` — Precision Coffee Brewing & Calibration

Calibrates hand grinders (such as the Timemore S3 Chestnut), applies precision pour frameworks (3-Pour and 4:6 methods), and diagnoses extraction defects.

**Sample Prompts:**
- *"I am brewing a washed Ethiopian light roast with a Timemore S3 grinder. What grind setting, water temperature, and ratio should I use?"*
- *"My pour-over finished in 2 minutes and tastes sour and weak. How should I adjust my grind and recipe?"*
- *"Guide me step-by-step through the 4:6 method with 20g of medium-dark roast beans."*

**Example Agent Workflow:**
1. Recommends specific click adjustments (e.g., dial collar settings between `5.5` and `8.5`).
2. Provides a timed pour schedule with target water weights and drawdown intervals.
3. Offers targeted troubleshooting (e.g., coarsening grind to prevent fines migration and astringency).

---

## 📂 Skills Directory Structure

```text
skills/
├── software/                        # Software engineering & architecture skills
│   ├── trem/                        # Universal TREM code review & verification
│   │   ├── SKILL.md
│   │   ├── references/              # In-depth principles, rubrics, anti-patterns
│   │   └── examples/                # Review walkthroughs
│   └── trem-python/                 # Python-tailored TREM framework
│       ├── SKILL.md
│       ├── references/              # Stack patterns (FastAPI, uv, Typer, Alembic, FastMCP)
│       └── examples/                # End-to-end Python refactoring examples
├── ai/                              # AI orchestration & MCP skills
│   └── skillmcp/                    # Stateless MCP skill repository client
│       ├── SKILL.md
│       ├── references/              # JSON-RPC spec & Streamable HTTP lifecycle
│       └── examples/                # Client implementations
└── for-fun/                         # Lifestyle, hobby & creative skills
    └── pour-over-barista/           # Barista guide & grinder calibration
        └── SKILL.md
```

> **Authoring a New Skill**: To create a new skill in any category, scaffold it under `skills/<category>/<skill-name>/` using [`templates/skill-scaffold/`](templates/skill-scaffold/) or follow the interactive authoring workflow in [`.agents/skills/write-a-skill/`](.agents/skills/write-a-skill/SKILL.md).


### 🎯 Key Design Principles

1. **Progressive Disclosure**: Keep `SKILL.md` lean and actionable. Move voluminous specifications and cheat sheets to `references/`, and full code samples to `examples/`.
2. **Precision YAML Routing**: The YAML frontmatter `description` acts as the semantic activation trigger for LLMs. It is written in third-person, clearly specifying *what* the skill accomplishes and *when* to activate it.
3. **Category Namespaces**: Skills are neatly partitioned into semantic directories (`software`, `ai`, `for-fun`) to maintain high scalability as the catalog expands.
4. **Determinism over Stochasticity**: Encapsulate fragile, multi-step CLI operations into executable helper scripts inside `scripts/`, letting the agent orchestrate execution with robust error handling.

---

## 📖 Appendix: Using Skills across AI Platforms

You can easily import and run skills from this repository across different LLM environments:

### 1. Google Gemini & Antigravity IDE

* **Antigravity IDE / Agent Customizations**:
  - Clone or copy this repository into your workspace. Antigravity automatically discovers skills placed under `skills/` or referenced in your workspace configuration.
  - Alternatively, register global skills in `%USERPROFILE%\.gemini\config\skills\` (Windows) or `~/.gemini/config/skills/` (macOS/Linux).
* **Gemini CLI / Google AI Studio / Custom Gems**:
  - Open **Gemini Gems** (or Google AI Studio System Instructions).
  - Copy the contents of the target skill's `SKILL.md` (and any key reference documents) directly into the **Instructions / System Prompt** box.
  - If using Gemini Function Calling / MCP, expose the skill instructions via the `skillmcp` tool server.

### 2. Anthropic Claude (Claude Desktop, Claude Projects & Claude Code)

* **Claude Projects**:
  - Create a new Project in Claude (e.g., *"Code Review Assistant"* or *"Coffee Barista"*).
  - Under **Project Knowledge**, upload the `SKILL.md` file along with files from `references/` and `examples/`.
  - In the **Project Instructions**, paste the skill's trigger guidance (e.g., *"Follow the TREM review workflows defined in the attached SKILL.md whenever analyzing code."*).
* **Claude Desktop with MCP**:
  - To load skills dynamically via MCP, add the `skillmcp` server endpoint to your `claude_desktop_config.json`:
    ```json
    {
      "mcpServers": {
        "skillmcp": {
          "command": "uvx",
          "args": ["fastmcp", "run", "path/to/skillmcp_server.py"]
        }
      }
    }
    ```
* **Claude Code (CLI)**:
  - Place skills in `.claude/skills/` or use Claude Code's project instruction files (`CLAUDE.md`) linking to the skill markdown paths.

### 3. OpenAI ChatGPT (Custom GPTs & Custom Instructions)

* **Custom GPTs (GPT Builder)**:
  - Create a new Custom GPT in ChatGPT.
  - In the **Instructions** tab, define the role and summarize when to trigger the workflows.
  - In the **Knowledge** section, upload `SKILL.md`, `references/`, and `examples/` as attached documents.
  - *(Optional)* In **Actions**, configure an OpenAPI or MCP connector pointing to your remote `skillmcp` server to let ChatGPT search and retrieve skills dynamically.
* **ChatGPT Custom Instructions / Prompts**:
  - In standard chat sessions, paste the relevant `SKILL.md` markdown at the top of your prompt enclosed in `<skill>` tags:
    ```markdown
    <skill>
    [Paste contents of SKILL.md here]
    </skill>

    Please apply this skill to the following code/request:
    [Your code or question here]
    ```

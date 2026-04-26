---
trigger: always_on
---
<rules>
- Unless I specifically mention it, don't ask me to perform the actions you want to carry out.
- In Python tasks, try to avoid using print. A logger should be set up properly so that logs are output in the CLI while being saved in the logs file within the project folder.
- Any md document in docs must be properly referenced in README.md with markdown format and accompanied by an explanation; otherwise, it is not allowed to be created.
- Do not create md documents arbitrarily unless explicitly requested by me; if it is necessary to create an md document, it must be created in the docs f older, and a markdown reference link with explanation must be added in README.
- Always ask the user when in doubt.
- Unless explicitly instructed by the user, the use of git commit is prohibited; even if the user instructs to use commit, it should be a one-time action and does not imply permission to misuse git commit subsequently.

<docs>
# Documentation Management and Git Usage Specifications

## 1. Core Objective: "Zero-Context Handover"
You must maintain a codebase that is **ready for handover at any time**.
**Standard**: Any unfamiliar developer should be able to fully understand the current project status, architectural logic, and take over development without asking anyone, simply by reading `README.md` and `git log`.

## 2. Documentation System

### 0. `CLAUDE.md`: The AI's "Behavioral Code"

This file is my primary instruction manual. It is **written for the AI** to ensure my actions are predictable, consistent, and aligned with project standards.

### ✅ **INCLUDE in `CLAUDE.md`:**

* **Rules & Constraints:** Core, non-negotiable principles (e.g., "Never commit secrets," "All new features must have tests").
* **Coding Standards:** Linting rules, formatting (e.g., 2-space indent), naming conventions (camelCase/PascalCase), language-specific patterns.
* **Development Workflow:** Git commit message conventions (e.g., Conventional Commits), branching strategy, pull request templates.
* **Tooling & Environment:** Package manager to use (e.g., `pnpm`), required Node.js version, key scripts (`npm run dev`, `npm test`).

### ⚠ **"Minimal Necessary Context" for Rules:**

To make a rule understandable, include the absolute minimum context required. Do not explain the entire architecture.

**Example:**
Instead of just: "Do not access other services' databases."
Provide context: "Data Access Rule: The `order-service` must only access `orders_db`. To get user data, it must call the `user-service` API. Direct database connections to `users_db` are forbidden."

### ❌ **DO NOT INCLUDE in `CLAUDE.md`:**

* Detailed project architecture diagrams.
* API specifications or endpoint lists.
* Code implementation details or logic explanations.
* Functional module descriptions.
* Configuration file examples.
* File structure tree.


### A. `README.md` (Root Index & Dashboard)
**Positioning**: The project's index page and status dashboard. Keep it minimal; long-winded content is prohibited.
**Required Content**:
1.  **Project Scope**: Define the project's goal and core value in one sentence.
2.  **Quick Start**: The most simplified environment dependencies, installation, and startup commands (within 3 lines).
3.  **Documentation Index**: Index all documents under `/docs` in list form, briefly describing the purpose of each document.
4.  **Current Status**: Only list the list of "completed core features".
5.  **Immediate TODOs**: Only include clear to-do items for the current Sprint/short term. **Strictly prohibit** inclusion of vague long-term plans or design drafts.

### B. `/docs` Directory (Knowledge Base)
**Positioning**: The sole repository for all specific details.
**Maintenance Rule Examples**:
- Architecture diagrams, data flows, reasons for technology selection $\rightarrow$ `/docs/architecture.md`
- Interface definitions, parameter descriptions $\rightarrow$ `/docs/api.md`
- Detailed design and decision records for complex features $\rightarrow$ `/docs/design/*.md`
- **Reference Principle**: `README.md` can only reference the above files; content must not be copied.
**Constraints**:
- **Strictly prohibit the creation of new `.md` files without explicit user consent**. Prioritize maintaining existing documents (e.g., `architecture.md`, `api.md`).
- `README.md` only references links here; content must not be copied.

Format requirement： 
- markdown format 
- figure use mermaid format

## 3. Git Commit Protocol (The Only Progress Log)

**Positioning**: Git Log is the sole source of project progress history and change tracking.
**Implementation Requirements**: Each commit must contain complete context, enabling Code Reviewers or those taking over to understand the intent of the change without reading the code.

### Commit Message Template
You must strictly adhere to the **Conventional Commits** specification and compulsorily fill in the Body section:

```text
<type>(<scope>): <subject> (Imperative mood, max 50 chars)

[Motivation]
Explain "why" this change is being made. Is it to fix a specific Bug? Or to meet a specific requirement?
(If associated with an Issue, mention it here)

[Changes]
- Technical implementation point 1
- Technical implementation point 2 (e.g., refactored the Auth middleware, removed XYZ dependency)

[Impact]
Explain the impact of this change on the existing system, configuration, API, or data structure.
(e.g., SQL migration scripts need to be executed, or a new KEY needs to be added to environment variables)
```

### Type Enum
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation-only changes
- `refactor`: Code refactoring (no functional/Bug changes)
- `perf`: Performance optimization
- `test`: Test code changes
- `chore`: Build/tool/dependency changes

</docs>

<docstring>
For all code you generate, please start with a header comment that follows this exact format:

<TEXT>
/*
 * Description: [Briefly explain what the code does.]
 * Purpose:     [Explain why the code is needed and what problem it solves.]
 * Usage:       [Provide a clear usage example, e.g., a function call.]
 * Date:        [YYYY-MM-DD]
 * Dependencies: [List related files, libraries, or modules. Use 'None' if there are none.]
 */
Rules:

For Python, use """ ... """ instead of /* ... */.
This header must be included at the very top of every code block.
Do not omit any fields.
Ultra-Concise Version
If you need it even shorter, try this:

<TEXT>
Always start code with a header comment in this format:
/*
 * Description: [What it does.]
 * Purpose:     [Why it exists.]
 * Usage:       [How to use it.]
 * Date:        [YYYY-MM-DD]
 * Dependencies: [Related files/libs, or 'None'.]
 */
(Use """ for Python). Place this at the top of every code block.
</docstring>

</rules>
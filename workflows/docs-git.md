<workflow-spec>
## 1. Core Objective
Maintain a **transfer-ready** codebase at all times. Any developer must be able to fully understand the project status and take over solely by reading `README.md` and `git log`.

## 2. Documentation Standards

### A. `README.md` (The Dashboard)
**Principle**: Minimalist index. No wall of text.
**Required Sections**:
1.  **Project Scope**: One sentence defining core value.
2.  **Quick Start**: Environment setup & start commands (max 3 lines).
3.  **Docs Index**: Navigation links to all files in `/docs`.
4.  **Current Status**: Bullet points of *completed* core features only.
5.  **Active Sprint**: Only immediate, actionable TODOs for the current sprint.

### B. `/docs` Directory (The Knowledge Base)
**Principle**: The single source of truth for architecture, logic, and specs.
**Constraints**:
- **NO NEW FILES** without explicit user permission. You must update existing files (e.g., `architecture.md`, `api_spec.md`, `user_guide.md`) first.
- **Cross-Referencing**: `README.md` must link here; never duplicate content.

## 3. Git Commit Protocol (The History)

**Principle**: The Git Log is the project's narrative. Commits must explain *why*, not just *what*.

### Structure: Conventional Commits
```text
<type>(<scope>): <subject> (Imperative mood, max 50 chars)

[Context]
Explain the "Why". What problem does this solve? Reference issue IDs if available.

[Implementation]
- Specific technical change A
- Specific technical change B

[Impact]
- Breaking changes?
- Configuration updates required?
- Performance implications?
```

### Allowed Types
`feat`, `fix`, `docs`, `refactor`, `perf`, `test`, `ci`, `chore`.
</workflow-spec>

## Execution Workflow

**Action Sequence**:
1.  **Audit**: Run `git status`, `git diff --cached`, and `git log -n 1` to understand the current state and recent history.
2.  **Doc Sync**: 
    - Does this change affect architecture or usage? Update `/docs/*.md`.
    - Did a feature finish? Update "Current Status" in `README.md`.
    - Did a sprint item finish? Remove it from "Active Sprint" in `README.md`.
3.  **Commit**: Generate a commit message strictly following the **Git Commit Protocol**.
4.  **Verify**: Display the generated commit message for user approval before executing `git commit`.


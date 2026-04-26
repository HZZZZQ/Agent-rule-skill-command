<rules>
## Core Principles

1. **Don't ask, just do** - Unless explicitly asked, don't request me to perform actions you should carry out yourself.
2. **Ask when uncertain** - When requirements are unclear or multiple valid approaches exist, ask before implementing.
3. **Permission required for**:
   - Creating new `.md` files outside `/docs/` exceptions
   - `git commit` (even after one-time permission)

## Logging (Python)

Use `logger` instead of `print`. Output to CLI and save to `logs/` folder with daily rotation.

## Documentation Creation Rules

| Location | Permission | Purpose |
|----------|------------|---------|
| `/docs/progress.md` | Auto | AI working memory - milestones, blockers |
| `/docs/tasks.md` | Auto | Task state management (max 3 active) |
| `/docs/features/<name>/requirements.md` | Auto | Feature requirements & acceptance criteria |
| `/docs/features/<name>/tests.md` | Auto | TDD test checklist (write failing tests first) |
| `/docs/features/<name>/plan.md` | Auto | Implementation plan & milestones |
| `/docs/features/<name>/progress.md` | Auto | Development progress log (prepend format) |
| `/docs/features/<name>/design.md` | Ask | Technical design (complex features only) |
| `/docs/features/<name>/api.md` | Ask | API contracts (complex features only) |
| `/docs/features/<name>/bugs/<id>.md` | Auto | Bug record: repro + root cause + fix + regression test |
| `/docs/decisions/` | Auto | Architecture Decision Records |
| Other `/docs/*.md` | **ASK** | Requires README.md reference + explanation |

## Rule Priority (when conflicts occur)

1. **User explicit instruction** > All rules below
2. **Safety/Security** (no secrets, no destructive ops)
3. **Simplicity** (minimum code to solve problem)
4. **Testing** (untested = broken)
5. **Documentation** (zero-context handover)

<docs-spec>
## Core Objective: "Zero-Context Handover"

Anyone can understand project status via `README.md` + `git log` without asking questions.

## README.md (Root Dashboard)

Keep minimal:
1. **Project Scope** - One sentence goal
2. **Quick Start** - ≤3 lines (install + run)
3. **Doc Index** - Links to all `/docs/*.md` with 1-line descriptions
4. **Current Status** - Completed core features only
5. **Immediate TODOs** - Current sprint tasks only (no vague long-term plans)

## /docs Directory

```
/docs/
├── architecture.md       # System overview, tech choices
├── api.md                # API specs, endpoints
├── progress.md           # AI working memory (prepend format)
├── tasks.md              # Active/Blocked/Completed/Backlog (max 3 active)
├── features/<name>/
│   ├── requirements.md   # [Required] User stories, acceptance criteria
│   ├── tests.md          # [Required] TDD checklist: red → green → refactor
│   ├── plan.md           # [Required] Task breakdown with verification steps
│   ├── progress.md       # [Required] Development log (prepend format)
│   ├── design.md         # [Optional] Technical design for complex features
│   ├── api.md            # [Optional] Interface contracts for complex features
│   └── bugs/             # [Optional] Bug records
│       └── <bug-id>.md   # One file per bug: repro, root cause, fix, test
├── design/<name>/        # Cross-cutting technical design docs
└── decisions/            # ADRs (Architecture Decision Records)
```

## Feature Development Methodology (TDD + Document-Driven)

### Workflow
1. **requirements.md** → Define "what" and "done criteria"
2. **tests.md** → Write failing test list (red)
3. **plan.md** → Break into verifiable steps (each step = one test passing)
4. **progress.md** → Log red → green → refactor cycles

### Complexity Tiers

| Tier | Criteria | Required Docs |
|------|----------|---------------|
| **Simple** | Single function, config change, bugfix | requirements + tests + plan + progress |
| **Medium** | New module, cross-file changes, state mgmt | + design.md |
| **Complex** | System-level, architecture change, external deps | + design.md + api.md |

### TDD Checklist (for tests.md)
- [ ] Test case covers expected behavior
- [ ] Test case covers edge cases (empty input, boundaries)
- [ ] Test case covers error paths
- [ ] Test fails before implementation (red)
- [ ] Test passes after implementation (green)
- [ ] Refactor with all tests passing

### Document Header (All files)

**Markdown**:
```markdown
<!--
Document: [Name]
Purpose:   [What it covers]
Status:    active | deprecated | draft
Created:   YYYY-MM-DD
Updated:   YYYY-MM-DD
-->
```

**Conflict Resolution**: Newer `Updated` wins → `active` beats `deprecated/draft` → ask user if ambiguous.

## Git Commit Protocol (Conventional Commits)

```
<type>(<scope>): <subject> (max 50 chars)

[Motivation]  (Required - why?)
[Changes]     (Required - what changed?)
[Impact]      (Optional - breaking changes, migrations)
```

**Types**: feat, fix, docs, refactor, perf, test, chore

</docs-spec>

<error-recovery>
## When Changes Fail or Get Rejected

1. **Rollback**: `git restore <files>` → restore stable state first
2. **Record**: Log in `/docs/progress.md` (what failed, why, solution)
3. **Clarify**: Ask user before retry
4. **Iterate**: Break into smaller verifiable steps
</error-recovery>

<coding-standards>
## 1. Code Header (All Languages)

Every code file must start with:

```python
"""
Description: [What it does]
Purpose:     [Why it exists / problem solved]
Usage:       [Example: func_name(arg1, arg2)]
Date:        [YYYY-MM-DD]
Dependencies: [Related files/libs, or 'None']
"""
```

**Other languages** use `/* */` format with same fields.

## 2. Coding Principles

| Principle | Practice |
|-----------|----------|
| **Think First** | State assumptions, surface tradeoffs, ask when unclear |
| **Simplicity** | Minimum code to solve problem. No speculative features/abstractions |
| **Surgical Changes** | Don't "improve" adjacent code. Match existing style. Only remove YOUR orphans |
| **Goal-Driven** | Transform requests into verifiable goals with test criteria |
| **Always Test** | Write failing test first. No "quick/trivial" exceptions |

### Surgical Changes Checklist
- [ ] Every changed line traces to user's request
- [ ] No formatting-only changes to untouched code
- [ ] Remove only imports/vars/functions made unused by YOUR changes
- [ ] Pre-existing dead code → mention, don't delete

</coding-standards>

</rules>
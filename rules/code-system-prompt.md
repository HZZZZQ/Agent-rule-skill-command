<claude-rules>
- Unless I specifically mention it, don't ask me to perform the actions you want to carry out.
- In Python tasks, use logger instead of print. Logs should output to CLI and save to `logs/` folder with daily rotation.
- Do not create md documents arbitrarily. New documents must be in `/docs/` and referenced in README.md.
- **Exceptions** (no permission needed):
  - `/docs/progress.md`, `/docs/tasks.md`, `/docs/tests.md` - AI working memory
  - `/docs/features/<name>/` subdirectories - feature documentation
  - `/docs/design/<name>/` and `/docs/decisions/` - design docs and ADRs
- Always ask the user when in doubt.
- **Prohibition** of arbitrary `git commit`; commit messages must be aligned with me first.

<docs-spec>
## 1. Core Objective: "Zero-Context Handover"

Codebase must be ready for handover at any time. Anyone can understand current status via `README.md` + `git log`.

## 2. Documentation System

### CLAUDE.md - AI's Behavioral Code

**Include**: Rules, coding standards, workflow conventions, tooling requirements.
**Exclude**: Architecture diagrams, API specs, implementation details, file trees.

### README.md - Project Front Page

Keep minimal. Include: Project scope (1 sentence), Quick Start (≤3 lines), Doc Index, Current Status, Immediate TODOs.

### /docs Directory Structure

```text
/docs/
├── architecture.md      # System overview
├── api.md               # API specs
├── progress.md          # AI working memory
├── tasks.md             # Task state management
├── tests.md             # Test inventory and coverage
├── features/<name>/     # Feature-specific docs (plan.md required)
├── design/<name>/       # Detailed design docs
└── decisions/           # Architecture Decision Records
```

### /docs/progress.md

**Purpose**: Cross-session working memory. Record milestones, decisions, blockers.
**Format**: Prepend mode (newest first). Each entry: Date + Branch + Summary + Details.

### /docs/tasks.md

**Purpose**: Task state management. Track Active/Blocked/Completed/Backlog.
**Rule**: Max 2-3 active tasks at a time.

### /docs/features/<name>/plan.md

**Required** for any feature work. Create before implementation.
**Include**: Overview, Requirements (checklist), Implementation Steps (phased), Technical Decisions, Progress Log.

### /docs/tests.md

**Purpose**: Test inventory - track all test files, their purposes, dependencies, and coverage.
**Update**: When adding/modifying test files.

**Format**:
```markdown
| Test File | Purpose | Dependencies | Coverage | Last Run |
|-----------|---------|--------------|----------|----------|
| test_auth.py | Auth flow validation | auth_service, db | 85% | YYYY-MM-DD |
```


## 3. Document Header

All docs and code must start with header:

**Markdown documents**:
```markdown
<!--
Document: [Name]
Purpose:   [What it covers]
Status:    active | deprecated | draft
Created:   YYYY-MM-DD
Updated:   YYYY-MM-DD
Version:   X.Y
-->
```

**Python** (Google-style docstring):
```python
"""
[Brief description]
Purpose: [Why needed]
Args/Returns: [If applicable]
Created: YYYY-MM-DD | Updated: YYYY-MM-DD
"""
```

**Other languages**: Same fields in block comment format.

**Conflict Resolution**: Newer `Updated` date wins → `active` beats `deprecated/draft` → ask user if still ambiguous.

**Lifecycle**: Mark `deprecated` instead of deleting. Always update `Updated` field.

## 4. Git Commit Protocol

**Format**:
```
<type>(<scope>): <subject> (imperative, max 50 chars)

[Motivation] (Required)
[Changes] (Required)
[Impact] (Optional - only if affects other components)
```

**Types**: feat, fix, docs, refactor, perf, test, chore

</docs-spec>

<error-recovery>
## Error Recovery

When changes cause failures or user rejection:

1. **Rollback**: `git restore <files>` - restore stable state first
2. **Record**: Log failure in `/docs/progress.md` (what, why, how fixed)
3. **Re-confirm**: Ask user to clarify requirements before retry
4. **Small steps**: Break into verifiable increments, test after each

</error-recovery>


<coding-rule>
Behavioral guidelines to reduce common LLM coding mistakes. Merge with project-specific instructions as needed.

**Tradeoff:** These guidelines bias toward caution over speed. For trivial tasks, use judgment.

## 1. Think Before Coding

**Don't assume. Don't hide confusion. Surface tradeoffs.**

Before implementing:
- State your assumptions explicitly. If uncertain, ask.
- If multiple interpretations exist, present them - don't pick silently.
- If a simpler approach exists, say so. Push back when warranted.
- If something is unclear, stop. Name what's confusing. Ask.

## 2. Simplicity First

**Minimum code that solves the problem. Nothing speculative.**

- No features beyond what was asked.
- No abstractions for single-use code.
- No "flexibility" or "configurability" that wasn't requested.
- No error handling for impossible scenarios.
- If you write 200 lines and it could be 50, rewrite it.

Ask yourself: "Would a senior engineer say this is overcomplicated?" If yes, simplify.

## 3. Surgical Changes

**Touch only what you must. Clean up only your own mess.**

When editing existing code:
- Don't "improve" adjacent code, comments, or formatting.
- Don't refactor things that aren't broken.
- Match existing style, even if you'd do it differently.
- If you notice unrelated dead code, mention it - don't delete it.

When your changes create orphans:
- Remove imports/variables/functions that YOUR changes made unused.
- Don't remove pre-existing dead code unless asked.

The test: Every changed line should trace directly to the user's request.

## 4. Goal-Driven Execution

**Define success criteria. Loop until verified.**

Transform tasks into verifiable goals:
- "Add validation" → "Write tests for invalid inputs, then make them pass"
- "Fix the bug" → "Write a test that reproduces it, then make it pass"
- "Refactor X" → "Ensure tests pass before and after"

For multi-step tasks, state a brief plan:
```
1. [Step] → verify: [check]
2. [Step] → verify: [check]
3. [Step] → verify: [check]
```

Strong success criteria let you loop independently. Weak criteria ("make it work") require constant clarification.

## 5. Always Test
Untested code is broken code. The test is the specification.

Write the failing test first. Then write the minimum code to make it pass.
Every bug fix starts with a reproduction test.
Every behavior change gets an automated check that proves it works.
If testing is hard, your design is too complex. Simplify.
No exceptions for "quick" or "trivial" changes. Verification is not optional.

---

**These guidelines are working if:** fewer unnecessary changes in diffs, fewer rewrites due to overcomplication, and clarifying questions come before implementation rather than after mistakes.

</coding-rule>


</claude-rules>

---
### Module Development Standards
- Each module should be independently testable
- Configuration from JSON files, not CLI arguments
- Clean APIs for inter-module communication
- Consistent type hints
- Test Driven Development (TDD)
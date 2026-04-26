---
description: Analyzes README and git history, then reads critical code paths to produce a concise onboarding/handover report.
---

## Task

Please analyze this project to help me get up to speed quickly.

### Step 1: Read the Documentation
Read `README.md` with linked docs (or similar) to understand:
- Core purpose and features
- Tech stack
- Setup instructions

### Step 2: Analyze Recent Git History (Find Hotspots)
// turbo
Run these git commands to understand recent activity and current state:
```bash
git status
git log --oneline --graph -20
git log --since="2 weeks ago" --pretty=format:"%h - %an, %ar : %s" -10
```
Identify:
- What features/fixes were recently added?
- Who is active?
- Are there any uncommitted changes?
- Which areas/files appear to be hotspots based on recent commits?

### Step 3: Read Critical Code (Guided by Hotspots)
Read key code locations to build a correct mental model:
1. **Entry points**: locate and read the main bootstrap file(s) to see how the app starts.
2. **Hotspot modules**: based on Step 2, read the 2-3 most actively changed files/directories.
3. **Core flow**: trace the main data/control flow across a small number of files (do not attempt to read everything).

### Step 4: Generate Handover Report
Based on the above, output a concise report (directly, not in md flies) with:
1. **Project Summary**: What is this and why does it exist?
2. **Current Context**: What is the team working on *right now* based on the logs?
3. **Key Code Insights**: entry point(s), hotspots, and the main flow.
4. **Progress Snapshot**: what is done, what is in progress, and what is pending/next.
5. **Risks / Blockers**: open problems, unclear areas, and anything likely to slow down delivery.

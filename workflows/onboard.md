<workflow>
Analyzes README.md and git history to provide a quick project overview and status update.

## Task

Please analyze this project to help me get up to speed quickly.

Step 1: **Read the Documentation**
Read `README.md` with link docs (or similar) to understand:
- Core purpose and features
- Tech stack
- Setup instructions

Step 2: **Analyze Recent History**
Run these git commands to verify current status:
```bash
git log --oneline --graph -20
git status
...(more git commands if need)
```
Identify:
- What features/fixes were recently added?
- Who is active?
- Are there any uncommitted changes?

Step 3: **Generate Handover Report**
Based on the above, output a concise report with:
1.  **Project Summary**: What is this and why does it exist?
2.  **Current Context**: What is the team working on *right now* based on the logs?
3.  **Quick Start**: The fastest way to build/run locally.
4.  **Action Items**: Suggested first steps for a new developer.
</workflow>

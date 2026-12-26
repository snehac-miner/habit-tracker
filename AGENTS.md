# AGENTS.md

## Repository Coding Agent Guidance

This repository implements a JavaScript habit tracker app with Node.js tests and automated workflows. Follow these conventions and boundaries when contributing as a coding agent:

### Source Structure
- Main application: `app.js`, `index.html`, `styles.css`
- Tests: `tests/app.test.cjs`, `tests/issue-to-pr.test.cjs`
- GitHub Actions workflows: `.github/workflows/`
- Agentic workflows skill: `.github/skills/agentic-workflows/SKILL.md`
- Scripts for automation: `.github/scripts/assign-copilot.cjs`

### Required Checks
- All pushes and PRs trigger `.github/workflows/checks.yml`:
  - JavaScript syntax check (`node --check app.js`)
  - Node.js tests (`node --test`)

### Issue Triage and Assignment
- Issues opened by users with write/admin access are eligible for Copilot assignment via `.github/workflows/issue-to-pr.yml`.
- Assignment logic is in `.github/scripts/assign-copilot.cjs`.

### Agentic Workflows
- Use `.github/skills/agentic-workflows/SKILL.md` for agentic workflow routing and debugging.
- Follow repository overlay instructions if present.

### General
- Do not edit lock files or documentation-only files as source changes.
- Keep this file under 7,500 bytes.

_Last updated: 2026-12-26. Based on commit f5e90c2cf852526af1b597a142490b4fc9d5181e._

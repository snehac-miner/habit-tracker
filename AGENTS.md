# AGENTS.md

## Repository Architecture and Conventions

This repository is a simple habit tracker web application. All source code, styles, and tests are in the root directory:

- `app.js`: Main JavaScript logic for the app (browser-based, no build step).
- `index.html`: HTML entry point, loads `app.js` and `styles.css` directly.
- `styles.css`: CSS for the app.
- `tests/app.test.cjs`: Node.js-based tests for app logic.

## Development and Contribution

- No framework or build system is used; all files are plain JS/HTML/CSS.
- Use Node.js 24+ for running tests (`node --test`).
- All changes must pass syntax and test checks via the `.github/workflows/checks.yml` workflow.
- Do not add secrets or credentials to the repository.
- Keep all logic in the root files unless expanding the app.

## Adding Features or Fixes

- Update or add tests in `tests/app.test.cjs` for new logic.
- Ensure browser compatibility (no Node.js-only APIs in `app.js`).
- Keep AGENTS.md under 7,500 bytes; verify with `wc -c AGENTS.md`.

## Workflow Summary

- All pushes and PRs trigger syntax and test checks.
- No deployment or build steps are present.

---

This file is maintained by weekly automation. Edit only to correct durable, high-value repository conventions.
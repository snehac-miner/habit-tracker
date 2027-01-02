# AGENTS.md

## Repository Architecture and Conventions

- **Project**: Simple habit tracker using HTML, CSS, and JavaScript. No build step required; open `index.html` in a browser to use.
- **Main files**: `app.js` (logic), `index.html` (markup), `styles.css` (styles).
- **Tests**: Node.js 24+ required. Run checks with:
  - `node --check app.js`
  - `node --test`
  Tests are in the `tests/` directory and cover logic, date handling, and theme persistence.
- **Theme**: Users light/dark preference is stored in `localStorage`.
- **Automation**: Issue-to-PR workflow assigns eligible issues to Copilot agent for implementation. Only human authors with write access are eligible.
- **No build or dependency management**: All logic is in plain JS; no package.json or lock files.
- **Do not add secrets or credentials** to the repository.

## Contribution Guidelines

- Keep all logic in `app.js` and UI in `index.html`/`styles.css` unless expanding architecture.
- Tests must pass (`node --test`) before merging.
- Do not auto-merge PRs; all changes require human review.
- Follow existing code style and conventions.
- Do not add new dependencies or build steps without discussion.

## File Size

This file is under 7,500 bytes.

---
description: Review recent code changes daily and open a draft PR for evidence-backed documentation updates.
intent: Keep repository documentation aligned with recent code changes by proposing focused, reviewable documentation updates.
on:
  schedule: daily
  skip-if-match: 'is:pr is:open "gh-aw-workflow-id: daily-documentation-sync" in:body'
permissions:
  actions: read
  contents: read
  pull-requests: read
checkout:
  fetch-depth: 1
engine:
  id: copilot
  env:
    COPILOT_GITHUB_TOKEN: ${{ secrets.COPILOT_GITHUB_TOKEN }}
model: router/economy
strict: true
network:
  allowed: []
tools:
  bash: ["gh"]
  cli-proxy: false
  github:
    mode: gh-proxy
    toolsets: [actions, repos, pull_requests]
safe-outputs:
  create-pull-request:
    title-prefix: "[docs-sync] "
    branch-prefix: automation/docs-sync/
    labels: [documentation]
    draft: true
    close-older-pull-requests: true
    allowed-files:
      - README.md
      - "docs/**/*.md"
    max-patch-files: 10
    max-patch-size: 512
    max: 1
    fallback-as-issue: false
  report-incomplete:
    create-issue: false
  noop:
---

# Daily Documentation Sync

Review the repository's recent committed code changes and open a draft pull request only when an in-scope documentation file needs a factual update. The maintainer is responsible for reviewing and merging the PR.

## Scope and evidence

- The only editable documentation paths are `README.md` and `docs/**/*.md`. Do not edit code, tests, workflow files, generated files, or other paths.
- Confirm with repository and Actions run metadata that this run is on the default branch. If it is not, use `noop`; never open a PR against a non-default branch.
- Do not inspect or execute pull-request branch code. Use the latest successful run of `.github/workflows/daily-documentation-sync.lock.yml` on the default branch as the previous review baseline; obtain its `headSha` from GitHub Actions run history. Failed or in-progress runs are not baselines.
- If no earlier successful run exists, use code commits from the last 30 full days ending at workflow start (UTC). If an existing baseline is malformed, missing from repository history, or not an ancestor of the current default-branch SHA, use `report_incomplete` rather than guessing.
- Use GitHub's commit comparison/history to inspect commits and changed paths after the baseline (or in the initial 30-day window). If the API result is truncated and pagination cannot provide complete evidence, use `report_incomplete`. Exclude documentation-only commits, including earlier documentation-sync PR commits, from the code-change set. Compare relevant code and tests with the in-scope documentation. Change a page only when the recent code diff proves a concrete mismatch; do not make stylistic rewrites or add speculative guidance.
- If there are no relevant code changes, or the documentation already describes the changed behavior accurately, use `noop` with a brief explanation.

## Pull request

Make the smallest necessary documentation-only patch. In the PR description, summarize the concrete mismatch, the correction, and the relevant code files or commits. Do not add a baseline marker to the PR body; later runs use the SHA from the previous successful workflow run.

Use only the configured `create-pull-request` safe output. Keep the PR as a draft for maintainer review. Never merge it, modify non-documentation files, or claim that a PR was created unless the safe output succeeds. If the necessary repository history or source files cannot be read, use `report_incomplete` with the missing evidence.

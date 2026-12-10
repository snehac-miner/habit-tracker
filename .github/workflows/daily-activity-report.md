---
description: Publish a daily issue summarizing repository issues, merged pull requests, and verified open blockers.
intent: Keep maintainers informed about recent repository activity and unresolved blockers through one concise, evidence-based daily report.
on:
  schedule: daily
permissions:
  issues: read
  pull-requests: read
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
    toolsets: [issues, pull_requests]
safe-outputs:
  mentions: false
  create-issue:
    title-prefix: "[daily-activity] "
    labels: [report]
    close-older-issues: true
    deduplicate-by-title: true
    max: 1
  noop:
---

# Daily Repository Activity

Create one concise GitHub issue with an evidence-based report for this repository.

## Reporting scope

- Activity window: the last 24 full hours ending at workflow start, in UTC. Use the same exact start and end timestamps for every query.
- Include issues created within that window and pull requests merged within that window. Verify each item's timestamp against the exact window; do not treat an update to an older issue or an unmerged PR as new activity.
- Report open blockers as a snapshot at workflow start, regardless of when they were opened. Search open issues for `blocker`/`blocked` labels and those terms in titles, bodies, or comments. For candidates, inspect the body and up to 10 latest comments. A blocker must be explicitly labeled `blocker` or `blocked`, or have clear current evidence that a specific unresolved issue or pull request is preventing work; verify that dependency is still open and no later comment resolves it. Do not infer a blocker from ordinary open work, failing checks alone, or speculative language.
- Search up to 1000 matching issues and merged pull requests. If the result cap prevents a complete report, use `report_incomplete` and state which evidence was truncated rather than presenting a partial report as complete.
- Group the report into three sections: New Issues, Merged Pull Requests, and Open Blockers. Within each section, sort by newest activity first. For blockers, state the unresolved dependency and cite the relevant issue or PR. Use existing labels and issue text only; do not invent priority, ownership, or impact.

## Report contents

Include the UTC report date, exact activity-window start and end, and counts for each section. For each item, provide its GitHub link, title, author when available, and a one-sentence summary grounded in its title/body or merge context. Keep the overview brief and put supporting details under the appropriate section. If a section has no items, say so explicitly.

Use `###` headings for the issue body. Do not include an attribution footer; the system adds one. Do not notify users with mentions. Issue and PR references may be linked for context, but do not use closing language such as "fixes" or "closes".

## Deduplication and no-op rules

Use the stable daily key `daily-activity:YYYY-MM-DD` in UTC; include that date in the issue title after the configured prefix. Before creating the report, look for an existing issue from this workflow with the same daily key/title. If it already exists, use `noop` with its link instead of creating another issue that day. The configured output closes older reports from this workflow when a new day's report is created.

If there are no new issues, no merged pull requests, and no verified open blockers, use `noop` and include the exact evaluated UTC window. If required GitHub evidence cannot be read or verified, use `report_incomplete`; do not fabricate counts, events, or blocker status.

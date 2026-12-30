---
name: update-github-info
description: Keep the GitHub Info page current with practical, sourced updates for developers.
intent: Keep Mona's GitHub Info page current with concise, sourced guidance that helps developers learn GitHub faster.
on:
  schedule: daily
  workflow_dispatch:
permissions:
  contents: read
  pull-requests: read
tools:
  edit: true
  web-fetch:
network:
  allowed:
    - github.blog
    - github.com
    - awesome-copilot.github.com
engine:
  id: copilot
  copilot-sdk: true
safe-outputs:
  create-pull-request:
    allowed-files:
      - site/content/github-info.md
    reviewers: [mona]
    draft: false
model-routing: false
---

# Update GitHub Info

Read `notes/mona-notes.md` and the current `site/content/github-info.md`.
Use web-fetch to read both:

- https://github.blog/latest/
- https://github.blog/changelog/
- https://awesome-copilot.github.com/workflows/

Select recent, verifiable updates that are useful to developers learning GitHub.
Preserve the page's existing structure and useful content; keep summaries short
and practical, and cite each update's official source with a direct link. Do not
invent details or duplicate information already on the page.

If either source cannot be fetched, do not publish an update; use
`report_incomplete` and identify the unavailable source. If both pages are
available but neither contains a relevant new update, use `noop` with a brief
reason. Otherwise, update only `site/content/github-info.md` and use the configured
`create-pull-request` safe output to open a non-draft pull request for Mona to
review. Summarize the updates and their sources in the pull request. Never write
directly to the default branch.

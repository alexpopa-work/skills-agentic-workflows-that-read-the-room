---
name: update-github-info
description: Update GitHub Info with useful, sourced updates from the GitHub Blog, Changelog, and Awesome Copilot workflows.
intent: Keep Mona's GitHub Info website practical and current with useful, sourced GitHub guidance.
on:
  schedule: daily
  workflow_dispatch:
permissions:
  contents: read
strict: true
engine:
  id: copilot
  copilot-sdk: true
model-routing: false
network:
  allowed:
    - github.blog
    - github.com
    - awesome-copilot.github.com
tools:
  edit: true
  web-fetch:
safe-outputs:
  create-pull-request:
    draft: false
    allowed-files:
      - site/content/github-info.md
---

# Update GitHub Info

Read `notes/mona-notes.md` and the current `site/content/github-info.md`. Fetch
`https://github.blog/latest/` and `https://github.blog/changelog/` with the
web-fetch tool. Also fetch `https://awesome-copilot.github.com/workflows/`
with the web-fetch tool.

Select only recent items that offer practical value to GitHub developers and
fit the site's existing themes. Update `site/content/github-info.md` concisely,
preserving useful existing content. Paraphrase rather than copying article
text, and include a direct source link for every addition from the Blog,
Changelog, or Awesome Copilot workflows. Do not invent details or add
unsupported claims.

If any source cannot be fetched or there is not enough reliable information
to make a useful update, leave the file unchanged and call `report_incomplete`
with the reason. If there are no useful updates, or the page needs no material
change, leave it unchanged and call `noop` with a brief reason.

When the page has changed, use the configured `create-pull-request` and rely on `safe-outputs`
to open a non-draft pull request for Mona to review. Keep the PR description
concise and summarize the sourced changes. Do not write directly to the
repository or merge the PR. 

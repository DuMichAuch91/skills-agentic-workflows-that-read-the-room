---
name: update-github-info
description: Refresh the GitHub Info site with practical updates from official GitHub sources.
intent: Keep Mona's GitHub Info site current with concise, practical developer guidance grounded in recent official GitHub sources.
on:
  schedule:
    - cron: "0 9 * * *"
  workflow_dispatch:
permissions:
  contents: read
strict: true
engine:
  id: copilot
  copilot-sdk: true
model-routing: false
tools:
  edit:
  web-fetch:
network:
  allowed:
    - github.blog
    - github.com
    - awesome-copilot.github.com
safe-outputs:
  create-pull-request:
    base-branch: main
    draft: false
    reviewers: [mona]
    allowed-files:
      - site/content/github-info.md
---

# Update GitHub Info

Read `notes/mona-notes.md` and the current `site/content/github-info.md`. Fetch
`https://github.blog/latest/`, `https://github.blog/changelog/`, and
`https://awesome-copilot.github.com/workflows/` with the web-fetch tool. Use
only facts verified in those sources.

Identify recent developments that offer practical value to GitHub developers.
Avoid duplicating existing content or adding items that are not useful to the
site's audience. Keep summaries short and practical, preserve the current
editorial direction, and cite each addition with its direct GitHub Blog or
Changelog source link. Do not invent dates, features, or source URLs.

When there is a relevant, verified update, make the smallest necessary changes
to `site/content/github-info.md`. Then use the configured `create-pull-request`
safe output to open a pull request against `main` for Mona (`mona`) to review.
Include a concise summary and the source links in the pull request description.
Do not push directly to `main` or use direct GitHub/API writes.

Use `noop` with a brief reason when there is no new, useful, verified update.
If the notes, destination file, or any source page cannot be read, do not guess
or make a partial update; report the task as incomplete.

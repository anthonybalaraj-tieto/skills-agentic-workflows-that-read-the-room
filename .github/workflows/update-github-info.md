---
name: update-github-info
description: Draft sourced, practical updates for Mona's GitHub Info website.
intent: Keep Mona's GitHub Info website current with practical updates from official GitHub announcements.
on:
  workflow_dispatch:
  schedule:
    - cron: "17 9 * * *"
permissions:
  contents: read
engine:
  id: copilot
  copilot-sdk: true
tools:
  edit: true
  web-fetch: {}
network:
  allowed:
    - github.blog
    - github.com
safe-outputs:
  create-pull-request:
    title-prefix: "[mona] "
    draft: false
    reviewers: [mona]
    base-branch: main
    fallback-as-issue: false
    max: 1
    allowed-files:
      - site/content/github-info.md
---

# Update Mona's GitHub Info website

Read `notes/mona-notes.md` and the current `site/content/github-info.md` first.
Use `web-fetch` to review both required sources:

- GitHub Blog: https://github.blog/latest/
- GitHub Changelog: https://github.blog/changelog/

Choose only recent, relevant items that help developers learn GitHub faster and
fit the site's existing themes. Update `site/content/github-info.md` with short,
practical summaries. Link each item to its original source and identify whether
it came from the GitHub Blog or GitHub Changelog. Do not invent details or add
items that are already covered without a meaningful update. If either source or
either repository file is unavailable, report the work incomplete and do not
open a pull request.

Open one pull request for Mona to review. Use a title that mentions Mona or
GitHub Info, explain the proposed changes, and include the source links. Make
changes only through the configured `create-pull-request` safe output; do not
write directly to `main`, push changes outside the safe output, or merge the
pull request. If no material update is supported by the sources, leave the file
unchanged and call `noop` with a brief reason.

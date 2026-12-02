---
name: update-github-info
description: Draft website updates for Mona's GitHub Info site from official GitHub sources.
on:
  workflow_dispatch:
  schedule:
    - cron: '17 9 * * *'
safe-outputs:
  create-pull-request:
    title-prefix: "[mona] "
    draft: true
    fallback-as-issue: false
tools:
  edit:
  web-fetch:
network:
  allowed:
    - github.com
    - github.blog
engine:
  id: copilot
  copilot-sdk: true
---

# Update Mona's GitHub Info website

Read `notes/mona-notes.md` before making changes.

Review these sources for recent announcements and release information:

- Mona's notes: `notes/mona-notes.md`
- GitHub Blog: https://github.blog/latest/
- GitHub Changelog: https://github.blog/changelog/

Identify updates relevant to Mona's GitHub Info page and update
`site/content/github-info.md` with concise, practical information. Include
source context for material from the GitHub Blog or Changelog.

Only modify `site/content/github-info.md`. Do not modify any other repository
files.

Open a pull request for Mona to review. Include the sources reviewed, the blog
articles and changelog entries used, a summary of the website changes, and why
the changes are relevant. Keep the changes focused, leave the pull request open
for human review, and do not merge it automatically. Do not write directly to
`main`; use `safe-outputs` with `create-pull-request`.
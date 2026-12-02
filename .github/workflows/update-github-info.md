
on: workflow_dispatch: permissions: contents: write pull-requests: write tools: safe-outputs: true create-pull-request: true network: allow: - github.blog - github.blog/changelog
Update Mona's GitHub Info
Purpose
Keep Mona's GitHub Info website up-to-date using recent GitHub announcements and release information.

Sources
Mona's notes in this repository
GitHub Blog
GitHub Changelog
Allowed Files
Only modify:

site/content/github-info.md
Do not modify any other repository files.

Tasks
Read Mona's notes.
Review recent posts from the GitHub Blog.
Review recent GitHub Changelog entries.
Identify updates relevant to Mona's GitHub Info page.
Update site/content/github-info.md.
Create a pull request containing proposed changes.
Pull Request Requirements
Include:

Sources reviewed
Blog articles used
Changelog entries used
Summary of website changes
Reason the changes are relevant
Review Requirements
Keep changes focused.
Modify only approved files.
Leave the pull request open for human review.
Do not merge automatically.
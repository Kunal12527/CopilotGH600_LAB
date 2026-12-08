---
name: update-github-info
description: Propose source-backed updates to Mona's GitHub Info content.
intent: Keep Mona's GitHub Info content concise, practical, and current with official GitHub Blog and Changelog updates.
strict: true
on:
  schedule: daily
  workflow_dispatch:
  skip-if-match: 'is:pr is:open "gh-aw-workflow-id: update-github-info" in:body'
permissions:
  contents: read
engine:
  id: copilot
  copilot-sdk: true
  env:
    COPILOT_GITHUB_TOKEN: ${{ secrets.COPILOT_GITHUB_TOKEN }}
tools:
  edit: true
  web-fetch:
network:
  allowed: [defaults, copilot, github.blog, github.com, awesome-copilot.github.com]
safe-outputs:
  create-pull-request:
    base-branch: main
    draft: false
    allowed-files:
      - site/content/github-info.md
---

# Update GitHub Info

Keep the GitHub Info page useful to developers and aligned with Mona's editorial notes.

1. Read `notes/mona-notes.md` and the existing `site/content/github-info.md`.
2. Use the web-fetch tool to fetch `https://github.blog/latest/`, `https://github.blog/changelog/`, and `https://awesome-copilot.github.com/workflows/`. Review the newest items and follow their official links when needed to verify details.
3. Select only timely, practical updates that help developers learn GitHub faster and fit the page's existing themes. Include relevant Awesome Copilot workflows as a source alongside the GitHub Blog and Changelog. Use no more than three new items in one update. Summarize in your own words and include the official source title, link, and date for any new factual claim. Do not invent details or copy long passages.
4. Edit only `site/content/github-info.md`. Preserve its editorial angle and concise structure; make the smallest useful changes and retain existing material that is still accurate.
5. Review your changes and confirm they are supported by the fetched sources and limited to the allowed file.
6. When there is a meaningful update, use the configured `create-pull-request` safe output to open one pull request against `main` for Mona to review. Never write directly to `main` or use another mechanism to create or push a branch or pull request.

Call `noop` with a brief reason when the sources contain no useful new information, the existing page already covers the relevant updates, or no material edit is warranted. If a required repository file or any source page cannot be read, use `report_incomplete` and do not propose an unsupported change.

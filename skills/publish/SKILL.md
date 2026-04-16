---
name: publish
description: >
  Use when the user says "publish [topic]", "create a new page", "draft
  [topic] for the wiki", or "write new docs". Drafts in markdown, runs a
  pre-publish voice/tone check, then publishes to the wiki with linking.
---

# Create & Publish — New Content Workflow

Draft new content, iterate with the user, and publish to the team wiki.

## Tool Restrictions

Only use the following tools during this workflow: Read, Write, Edit, Grep, Glob, and Notion MCP tools. Do not use Bash or any other MCP tools.

## Prerequisites

Verify state files exist (`voice-and-tone-guide.md`, `editorial-changelog.md`, `notion-page-registry.md`). If missing, run the setup skill first.

Read `voice-and-tone-guide.md` before drafting anything.

## Step 1: Scope the Content

Ask the user:
- What topic or purpose does this page serve?
- Where should it live in the wiki hierarchy? (Get a parent page name or URL)
- Who is the audience?
- Are there existing pages this should link to?

## Step 2: Draft in Markdown

Create the content as a markdown file in the workspace. Apply the voice/tone guide from the start:
- No marketing copy
- No dramatic constructions
- No named attributions
- Suggestions over mandates
- All structural preferences from the guide

Iterate with the user — make changes based on their feedback and learn from corrections.

## Step 3: Pre-Publish Voice/Tone Check

Before publishing, do a self-review of the draft against `voice-and-tone-guide.md`:
- Check every heading, paragraph, and bullet against the anti-patterns table
- Verify terminology matches the preferences table
- Confirm structural preferences are followed
- Flag anything that doesn't comply

Present any issues to the user. Fix approved items before proceeding.

This step prevents publishing content that the review skill would immediately flag — catching issues before they reach the team.

## Step 4: Prepare for Publishing

1. If the ~~wiki connector provides a markdown spec or formatting guide, fetch it to ensure correct syntax.
2. Fetch the target parent page to confirm it exists and understand the page hierarchy.
3. Scan the draft for internal references to other managed pages.
4. For each reference, look up the target in `notion-page-registry.md` to get the URL.
5. Convert links to the ~~wiki's native page reference format.

See `references/linking-strategy.md` for the full linking protocol.

## Step 5: Publish

Create the page as a child of the target parent page using the ~~wiki API.

## Step 6: Verify Publication

Fetch the newly created page to confirm:
- Content published correctly
- Internal links resolve
- Page hierarchy is correct

## Step 7: Handle Cross-Links

If existing pages should link to the new page:
1. Look up those pages in the registry
2. Fetch each page
3. Use surgical search-and-replace to add links to the new page
4. QA-verify each edit (see review skill's QA protocol)

## Step 8: Register and Clean Up

1. Add the new page to `notion-page-registry.md` with its URL and today's date
2. Add a changelog entry noting the new page creation
3. Delete the draft markdown file — the wiki is now the source of truth

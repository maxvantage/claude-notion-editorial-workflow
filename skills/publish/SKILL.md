---
name: publish
description: "Use when the user asks to draft or publish a new page in Notion (\"publish a guide on [topic] to Notion\", \"draft a new Notion page for [topic]\") or shares a Notion parent-page link and asks for a new page under it. Drafts against the team's voice and tone guide, runs a pre-publish check, then publishes to Notion with safe page mentions. Not for pages outside Notion."
---

# Publish a New Notion Page

## Boundaries

Write only to Notion. Read-only tools from other connectors may be used to gather source material. Draft in the conversation or a scratch file; never leave drafts in the user's folders.

## Prerequisites

Load editorial state per `references/editorial-state.md`, including the guide's Scope for this document type.

## Step 1: Scope

Ask what the page is for and who reads it, which parent page it goes under, and which existing pages it should link to.

## Step 2: Draft

Apply the in-scope guide rules from the start. Iterate with the user; their corrections are candidates for the guide.

## Step 3: Pre-publish check

Check every heading, paragraph and bullet against the guide's rules, terminology and anti-patterns. Present issues and fix the approved ones.

## Step 4: Prepare links

1. Fetch `notion://docs/notion-flavored-markdown-spec` once per session, and fetch the parent page to confirm it exists. If the spec and this skill disagree on syntax, follow the spec.
2. Look up each linked page in the registry, or fetch it, to confirm its current URL.
3. Link with `<mention url="...">Title</mention>` or `<mention url="..." />`. **Never use `<page url="...">` as a link:** it is a child-page block, and writing one with an existing page's URL moves that page under this one. Don't invent other tags; Notion saves unknown tags as literal text. External links use normal markdown.
4. When publishing several interlinked pages, create them all first, then add the cross-links in a second pass.

## Step 5: Publish and verify

Create the page under the parent with `notion-create-pages`. Fetch it and confirm the content, mentions and hierarchy.

## Step 6: Cross-links

If existing pages should link to the new one, add a `<mention url="..." />`: `insert_content` with an `after_content` anchor for a new line, or a surgical `update_content` edit to add it inside existing text. If the call returns an `async_task`, wait for `notion-get-async-task` to report `succeeded`, then re-fetch each page to confirm the edit landed and no comment anchors were lost.

## Step 7: Register

Add the page to the registry with today's date, and append a changelog entry.

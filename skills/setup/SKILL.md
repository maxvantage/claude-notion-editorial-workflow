---
name: setup
description: "Use when the user asks to set up, initialize or bootstrap the Notion editorial workflow (\"set up the Notion editorial workflow\", \"initialize editorial review for our Notion wiki\"). Connects a Notion voice and tone guide, creates the Editorial Page Registry and Editorial Changelog pages in Notion, and optionally backfills decisions from existing comments."
---

# Setup: Notion Editorial Workflow

All state lives in Notion. Never create local markdown state files. Ask before creating any page, and fetch `notion://docs/notion-flavored-markdown-spec` before writing. If the spec and this skill disagree on syntax, follow the spec.

## Step 1: Check what exists

`notion-search` for pages titled exactly **Editorial Page Registry** and **Editorial Changelog**. Teams can each keep their own registry and changelog, so finding one doesn't mean this user's setup is done.

- If none exist, go to Step 2.
- If any exist, list each registry with its parent page and ask whether to use one of them or create a new registry for another team.
  - **Use an existing one** with Settings linking a guide and a changelog: setup is done; offer the backfill (Step 5).
  - **Use an existing one** without Settings (created by 0.4.x): do Step 2, then add the Settings section to the top of that registry with a surgical edit. Reuse a changelog only if it sits under the same parent page; otherwise create one there.
  - **Create a new one**: do Steps 2 and 3. Give it its own changelog; never link another registry's changelog. Offer the existing guide, since teams often share one.

## Step 2: Choose the guide and parent page

1. Ask for the team's voice and tone guide (a Notion URL). If they have none, offer to create one from `references/starter-guide.md`.
2. Ask whether other guides apply to specific document types (for example, a slide-deck guide), and which types each covers.
3. Ask which page should hold the registry and changelog.

## Step 3: Create the state pages

**Editorial Changelog**:

```
A running log of editorial decisions from review cycles. One line per decision.

Format: YYYY-MM-DD | Page | Decision | Source
Source: Comment: [name] · Resolved thread: [name] · Claude recommendation · [user name] direction

## Log
```

**Editorial Page Registry**:

```
## Settings
- Voice and tone guide: <mention url="GUIDE_URL" />
- Additional guides: <mention url="..." /> (for: slide decks)  ← one line each, or "none"
- Changelog: <mention url="CHANGELOG_URL" />

## Pages
| Page | Last reviewed | Notes |
```

Each Page cell holds a `<mention url="..." />` to the managed page.

Link pages only with `<mention url="..." />`. Never use `<page>` (it moves the target page), and never invent other tags: Notion saves unknown tags as literal text.

## Step 4: Register pages

Ask which pages to manage. Fetch each to confirm it exists and add a row. If the user gives a parent page, offer to register its children.

## Step 5: Backfill (optional)

For each registered page, get comments with `include_resolved: true`, following omitted discussions and `next-cursor` until every thread is complete. Keep substantive threads (2+ replies, or touching voice, tone, terminology or structure) and propose guide additions and changelog entries. Apply nothing until the user approves.

## Step 6: Confirm

Summarize what was found or created, pages registered and preferences backfilled. Tell the user they can now ask for an editorial review of a Notion page, or to publish a new one.

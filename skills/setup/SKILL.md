---
name: setup
description: >
  Use when the user says "set up editorial workflow", "initialize editorial",
  or "bootstrap editorial". Creates state files (voice/tone guide, changelog,
  page registry) and optionally backfills from existing comments.
---

# Setup — Editorial Workflow Bootstrap

Run this skill on first use or when setting up a new workspace.

## Step 1: Check for Existing State Files

Look for these files in the user's workspace folder:

- `voice-and-tone-guide.md`
- `editorial-changelog.md`
- `notion-page-registry.md`

If all three exist, inform the user the workflow is already initialized. Offer to re-run the backfill step (Step 4) if they want to re-scan comments.

## Step 2: Create State Files

For each missing file, create it from the templates below.

### voice-and-tone-guide.md

```markdown
# Voice & Tone Guide

These documents are internal guides for experienced professionals. Write accordingly.

This guide is updated through editorial review cycles as Claude learns from team feedback and comment threads.

---

## Core Guidelines

- **No marketing copy.** Write like an internal wiki, not a landing page.
- **No dramatic constructions.** Avoid "This isn't X. It's Y." or "Not X — it's Y."
- **Stay direct, not dramatic.** Be specific and actionable without theatrical emphasis.
- **Suggestions over mandates.** Frame best practices as suggestions ("consider...", "you may find...") rather than absolute requirements.

## Attribution Rules

- **No named quotes or individual attributions.** These documents will outlive the current team. Paraphrase the insight or use "the team found that..."
- **Customer names in writing:** Only use customer names if the customer has agreed to be referenced. When in doubt, anonymize.

## What to Keep

- **Keep the useful specifics.** Exact questions to ask, signals to listen for, and concrete examples are valuable.

---

## Terminology Preferences

| Instead of | Use | Reason |
|---|---|---|
| _(populated through team feedback)_ | | |

---

## Structural Preferences

- _(populated through review cycles)_

---

## Anti-patterns (Examples)

| Anti-pattern | Better version | Guideline |
|---|---|---|
| "This isn't a checklist. It's a framework." | "This is a framework for..." | No dramatic constructions |
| "They do. Every time." | "In practice, they almost always do." | Stay direct, not dramatic |
| "John noted that discovery calls..." | "The team found that discovery calls..." | No named quotes |
```

### editorial-changelog.md

```markdown
# Editorial Changelog

A running log of editorial decisions made during review cycles. Use this to pattern-match on team preferences and improve future reviews.

## Format

Each entry: `YYYY-MM-DD | Page name | Decision made | Source (who/comment)`

Source is one of:
- `Comment: [person's name]` — driven by a team member's comment
- `Resolved thread: [person's name]` — absorbed from a resolved discussion
- `Claude recommendation` — spotted by Claude during review
- `[User name] direction` — direct instruction from the user

## Log

_(entries added during review cycles)_
```

### notion-page-registry.md

```markdown
# Page Registry

Pages managed through this editorial workflow. Tracks Notion URLs and last-reviewed dates.

## Managed Pages

| Page Name | Notion URL | Last Reviewed | Notes |
|---|---|---|---|
| _(add pages as you review them)_ | | | |
```

## Step 3: Register Starting Pages

Ask the user which ~~wiki pages they want to manage. For each page:

1. Fetch the page using ~~wiki to confirm it exists and get the URL
2. Add it to the page registry

If the user provides a parent page URL, fetch it and offer to register all child pages.

## Step 4: Backfill from Existing Comments (Optional)

Ask if the user wants to scan existing pages for resolved comments that contain team decisions worth capturing.

If yes, for each registered page:

1. Fetch the page with discussions included
2. Pull all comments, including resolved threads
3. Filter for substantive threads (2+ replies, or touching voice/tone/terminology/structure)
4. Propose additions to `voice-and-tone-guide.md` for any editorial preferences found
5. Seed `editorial-changelog.md` with historical decisions

Present all proposed changes for user approval before writing anything.

## Step 5: Confirm Setup

Summarize what was created:
- Number of state files created
- Number of pages registered
- Number of editorial preferences backfilled (if any)

Tell the user they can now use "review [page name]" to start reviewing, or "publish [topic]" to create new content.

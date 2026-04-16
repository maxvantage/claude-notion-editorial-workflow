---
name: review
description: >
  Use when the user says "review [page name]", "review [URL]", "check [page]
  for feedback", or "editorial review". Fetches a wiki page, classifies
  comments, reviews against voice/tone standards, and applies approved edits.
---

# Review & Refine — Editorial Review Workflow

Review an existing page against the team's editorial standards, harvest feedback from comments, and apply approved changes.

## Tool Restrictions

Only use the following tools during this workflow: Read, Write, Edit, Grep, Glob, and Notion MCP tools. Do not use Bash or any other MCP tools. This limits the blast radius if something goes wrong.

## Prerequisites

Before starting, verify:
- State files exist (`voice-and-tone-guide.md`, `editorial-changelog.md`, `notion-page-registry.md`). If missing, run the setup skill first.
- Read all three state files to load current editorial standards.

If the ~~wiki connector provides a markdown spec or formatting guide, fetch it once per session before any edits.

## Quality Standards

Every proposed edit presented to the user must include all three of:

1. **Exact old text** — the precise string to be replaced, copied from the fetched page content
2. **Exact new text** — the replacement string
3. **Guide rule citation** — which voice/tone guide entry, changelog pattern, or team comment justifies the change

If a proposed change can't be tied to a specific guide entry or comment, label it as "Claude recommendation" and state the editorial principle (e.g., "plain language preference," "no marketing copy"). Vague rationales like "reads better" are not sufficient — cite the rule or don't propose the change.

For the structured brief in Step 4, group proposals by source (team comment, resolved thread, editorial recommendation) and ensure each one follows this format.

## Step 1: Fetch Current State

Fetch the page fresh from ~~wiki. Include:
- Full page content with inline discussion markers
- All comment threads (including resolved)

**Never rely on previously-seen content.** Always fetch fresh — the page may have changed since the last review.

## Step 2: Classify Comments

Categorize every comment thread into one of four buckets:

1. **Content feedback** — factual corrections, missing info, structural changes
2. **Voice/tone feedback** — word choice, phrasing, formality level, terminology
3. **Resolved (substantive)** — resolved threads with 2+ replies OR that touch naming/terminology/structure/tone. These represent team decisions to absorb.
4. **Resolved (routine)** — single-comment resolved threads like typo fixes. Skip these silently.

## Step 3: Review Against Standards

Read `voice-and-tone-guide.md` and `editorial-changelog.md`. Review the full page against these standards. Note issues the team hasn't already flagged.

Cross-check the anti-patterns table in the voice/tone guide — flag any matches.

## Step 4: Present the Review

Give the user a structured brief with three sections:

1. **Team comments to address** — unresolved content and voice/tone feedback, organized by location on the page
2. **Team decisions to absorb** — substantive resolved threads that should inform the voice/tone guide or changelog
3. **Editorial recommendations** — issues spotted independently based on the guide and changelog

For each item, propose a specific action: exact text change, guide update, changelog entry, or "skip."

## Step 5: Triage

Wait for the user to approve, modify, or skip each proposed action. Do not proceed without explicit approval.

## Step 6: Apply Changes

For each approved content change:

1. **Re-fetch the page immediately before editing.** This ensures search-and-replace strings match the current content exactly.
2. Use surgical search-and-replace (not full page replacement) for all edits.
3. **Watch for discussion wrappers.** ~~wiki may wrap commented text in special markup (e.g., `<span>` tags with discussion URLs). These must be included in the search string for the match to succeed.
4. Never use full-page replacement unless the user explicitly asks for a rewrite.

See `references/qa-verification.md` for critical details on why this matters.

## Step 7: QA — Verify Every Edit (MANDATORY)

**This step is not optional. Never skip it.**

Re-fetch the page after applying edits. For every intended change:
- Verify the new text appears in the fresh content
- If any edit silently failed, diagnose and retry

The ~~wiki API may return success even when a search string doesn't match. The only way to confirm an edit landed is to re-fetch and check.

See `references/qa-verification.md` for the full QA protocol.

## Step 8: Update Project Files

For approved voice/tone learnings:
- Propose specific additions to `voice-and-tone-guide.md`
- Frame as: "Based on [source], I'd recommend adding this to the voice/tone guide: [proposed entry]. Approve?"

For all applied changes:
- Add entries to `editorial-changelog.md` using the format documented in that file

## Step 9: Close the Loop

For unresolved comment threads that were addressed:
- Reply to the thread confirming the change (brief, professional: "Updated — [description].")
- Only resolve threads if the user explicitly says to

## Step 10: Update Registry

Update the "Last Reviewed" date and "Notes" column for this page in `notion-page-registry.md`. Use today's date. This is the primary mechanism for tracking review coverage — never skip it.

## Step 11: Pattern Detection

Scan `editorial-changelog.md` for recurring patterns not yet codified in `voice-and-tone-guide.md`. If any patterns have appeared 2+ times, propose adding them to the guide.

This runs every review cycle to catch editorial drift early.

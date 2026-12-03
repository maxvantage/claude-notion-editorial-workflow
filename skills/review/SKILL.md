---
name: review
description: "Use only when the user asks for an editorial review of a Notion page: they mention Notion (\"editorial review of our onboarding page in Notion\", \"work through the comments on my Notion doc\") or share a notion.so or notion.site link and ask for an editorial review or to address its comments. Pulls every comment thread, verifies factual feedback, reviews the page against the team's voice and tone guide, and applies approved edits. Not for code, pull request, deal or non-Notion document reviews."
---

# Editorial Review of a Notion Page

## Boundaries

Write only to Notion: the reviewed page, its threads and the editorial state pages. Read-only tools from other connectors (chat, CRM, drive, web search) may be used to verify factual claims.

## Prerequisites

1. Load editorial state per `references/editorial-state.md`, including the guide's Scope for this page's document type.
2. Fetch `notion://docs/notion-flavored-markdown-spec` once per session before editing. If the spec and this skill disagree on syntax, follow the spec.

## Step 1: Fetch everything

Follow `references/notion-comments.md` to read the page and every thread (inline, page-level, resolved) and any suggested edits. Always fetch fresh.

## Step 2: Classify every thread

| Bucket | What it is | Default action |
| --- | --- | --- |
| Content | Corrections, missing info, structure | Propose an edit |
| Voice/tone | Wording, formality, terminology | Propose an edit; consider a guide entry |
| Question | Asks what something means | Answer; edit if the text is unclear |
| Factual challenge | Disputes or adds a fact or figure | Verify first (Step 3) |
| Disagreement | Challenges framing, or teammates disagree | Lay out options, recommend one; the page owner decides |
| Suggested edit | A Notion suggested edit | Recommend accept or reject; apply on approval (Step 7) |
| Resolved, substantive | 2+ replies, or naming, terminology, structure or tone | Absorb into guide or changelog |
| Resolved, routine | Typo-level | Skip silently |

Split a comment that fits several buckets into separate items.

## Step 3: Verify factual feedback

Check each factual claim with the available read-only sources. Report the finding with a source link and confidence. If it can't be verified, propose wording that marks it unverified, or leave the figure out and say why.

## Step 4: Review against standards

Check the page against the in-scope guide rules and anti-patterns, and the changelog for recurring patterns. Also flag structural breakage (for example, list items nested under the wrong parent) and page mentions that no longer resolve. Literal `<mention-page ...>` text on a page is a broken link left by plugin versions before 0.5.1; propose replacing it with `<mention url="..." />`.

## Step 5: Present the review

Brief the user in four groups: **team comments to address** (page order), **decisions to absorb** (from resolved threads), **editorial recommendations**, and **proposed thread replies** (one line each).

Every proposed edit includes the exact old text (from the fresh fetch), the exact new text, and a justification: a guide rule, changelog pattern, team comment or verified source. Otherwise label it "Claude recommendation" and name the principle; "reads better" is not a justification.

## Step 6: Triage

Wait for explicit approval and apply only what was approved; optional items need to be named. In the same question, ask whether to post the replies and whether to resolve threads.

## Step 7: Apply changes

1. **Table threads first.** Editing a table cell can rebuild the row and detach threads anchored in it, after which they can't be resolved. For each thread whose `<span discussion-urls>` sits in a `<td>` you will edit, post its approved reply and resolve it (if approved) before editing. If neither was approved, warn the user and ask whether to continue.
2. **Suggested edits next.** For each one the user explicitly chose to accept or reject, call `notion-resolve-suggested-edit` with its `suggested_edit_url` and `action`. Do this before your own edits, which could change the text the suggestion targets.
3. Re-fetch, then edit with `notion-update-page` `update_content` (surgical search-and-replace), batching edits where possible. Use `insert_content` to add whole new blocks. Never replace the full page unless asked for a rewrite.
4. Include `<span discussion-urls="...">` wrappers in search strings and keep them around the closest equivalent phrase in the replacement.
5. If the call returns an `async_task`, it is still running; QA waits for it.

## Step 8: QA every edit (mandatory)

Follow `references/qa-verification.md`. Never report success without it.

## Step 9: Update editorial state

Propose guide additions from approved learnings ("Based on [source], I'd add: [entry]. Approve?"). Append changelog entries for every applied change. Update this page's registry row with today's date and a short note.

## Step 10: Close the loop

If replies were approved, reply to each remaining addressed thread with `notion-create-comment` and `discussion_id` ("Updated: [what changed]."). Resolve threads with `notion-set-discussion-resolved` only on explicit request. If resolving fails because the anchor block was deleted, re-fetch comments once and retry; if it still fails, name the thread for the user to resolve by hand.

## Step 11: Pattern detection

Propose guide entries for changelog patterns that appear 2+ times and aren't in the guide yet.

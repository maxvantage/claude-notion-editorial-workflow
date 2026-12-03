# QA verification

Notion's `update_content` can return success when the edit you intended didn't land. Re-fetching is the only reliable check.

## After every batch of edits

1. Re-fetch the page with `include_discussions: true`.
2. For each edit, confirm the new text appears exactly once and the old text is gone.
3. Confirm every `<span discussion-urls>` anchor the edit touched is still present.
4. If a check fails, fix the cause below, re-fetch, retry and verify again.

| Symptom | Likely cause | Fix |
|---|---|---|
| Success, text unchanged | Search string missed discussion wrappers, escapes (`\$`, `\*`) or whitespace | Copy the exact string from the fresh fetch |
| Multiple-match error | Search string not unique | Lengthen it |
| Comment detached | Replacement dropped the `<span discussion-urls>` wrapper | Restore the wrapper around the closest equivalent phrase |
| Partial or stale result | Someone edited the page since your fetch | Re-fetch and re-apply |
| Table thread can't be resolved ("block … is deleted") | Editing the cell rebuilt the row | Ask the user to resolve it in Notion |

A success response is not evidence that the edit landed.

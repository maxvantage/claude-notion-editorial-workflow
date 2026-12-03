# QA verification

Notion's `update_content` can return success when the edit you intended didn't land. Re-fetching is the only reliable check.

## After every batch of edits

1. **Wait for background edits.** If `notion-update-page` returned an `async_task`, poll `notion-get-async-task` with its `task_id` until the status is `succeeded`. On `failed`, report the error and stop. Don't re-fetch before this, or you'll be checking the old page.
2. **Read warnings.** Each `content_updates` operation that matched nothing is listed in `warnings`. Treat every warning as a failed edit.
3. Re-fetch the page with `include_discussions: true`.
4. For each edit, confirm the new text appears exactly once and the old text is gone.
5. Confirm every `<span discussion-urls>` anchor the edit touched is still present.
6. If a check fails, fix the cause below, re-fetch, retry and verify again.

| Symptom | Likely cause | Fix |
|---|---|---|
| Warning, or success with text unchanged | Search string missed discussion wrappers, escapes (`\$`, `\*`) or whitespace | Copy the exact string from the fresh fetch |
| Multiple-match error | Search string not unique | Lengthen it |
| Comment detached | Replacement dropped the `<span discussion-urls>` wrapper | Restore the wrapper around the closest equivalent phrase |
| Partial or stale result | Someone edited the page since your fetch, or the async task hadn't finished | Wait for the task, re-fetch and re-apply |
| Table thread can't be resolved ("block … is deleted") | Editing the cell rebuilt the row | Ask the user to resolve it in Notion |

A success response with no warnings is still not evidence that the edit landed. Notion's tool guidance says a re-fetch isn't needed then; this plugin re-fetches anyway, because silent misses have happened.

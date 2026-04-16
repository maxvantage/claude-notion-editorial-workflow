# QA Verification Protocol

## Why This Exists

The wiki API's search-and-replace operation can silently succeed even when the search string matches nothing in the page. It returns a success response regardless. This means:

- An edit you think was applied may not have been
- There is no error to catch — you must verify independently
- This is especially common when the page content includes discussion markup (span tags, annotation wrappers) that aren't visible in a casual read of the content

## The Protocol

After every batch of edits:

1. **Re-fetch the page** — get completely fresh content from the API
2. **For each intended edit**, search the fresh content for the expected new text
3. **If the new text is found** — edit confirmed, move on
4. **If the new text is NOT found**, check:
   - Did the old text have discussion wrapper markup you missed?
   - Has the page been edited by someone else since you fetched it?
   - Is there a whitespace or formatting mismatch?
5. **Fix and retry** — fetch fresh again, adjust the search string, re-apply
6. **Re-verify** — confirm the retry worked before moving on

## Common Failure Modes

| Symptom | Likely Cause | Fix |
|---|---|---|
| Edit returned success but text unchanged | `old_str` didn't match (discussion wrappers, whitespace) | Re-fetch, copy the exact string including all markup |
| Edit applied to wrong location | `old_str` matched multiple places | Use a longer, more unique search string |
| Edit partially applied | Content changed between fetch and edit | Re-fetch and re-apply |

## Rule

Never report edits as complete without running this verification. "The API said success" is not evidence that the edit landed.

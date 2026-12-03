# Reading every comment in Notion

The comment tool returns inline and page-level threads, but skips resolved threads unless asked, and shortens long results. Handle both or the review will be partial.

## Required calls

1. `notion-fetch` with `include_discussions: true`. This shows each thread's anchor (`<span discussion-urls="discussion://...">`) and a discussion count.
2. `notion-get-comments` with `page_id` and `include_resolved: true`.
3. **Omitted threads.** If `shown-count` is less than `total-count`, fetch each `<omitted-discussion id="...">` by passing its URL as `discussion_id`. If `omitted-truncated="true"`, take the remaining `discussion://` URLs from the step 1 fetch.
4. **Long threads.** If a discussion has `next-cursor`, call again with that `discussion_id` and `cursor` until no `next-cursor` comes back. Older comments often carry the original request.
5. Compare the threads you now have with the fetch's count. Tell the user how many couldn't be read, if any.
6. **Suggested edits.** Check `suggested_edits_status` to tell "none" from "couldn't check". Read each `kind="suggested_edit"` with `notion-get-suggested-edit` (`suggested_edit_url`) and treat it as that teammate's proposed change. These tools need a Business or Enterprise plan; if access is denied, tell the user suggested edits weren't reviewed.

## Attribution

Resolve names from each comment's `user-url`. Comments with `by-you="true"` are the connected user's own, so treat them as owner direction, not team feedback.

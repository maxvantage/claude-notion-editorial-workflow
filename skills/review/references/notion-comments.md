# Reading every comment in Notion

By default the comment tool returns only page-level, unresolved threads. Inline comments, where most feedback lives, are skipped unless you ask for them.

## Required calls

1. `notion-fetch` with `include_discussions: true`. This shows each thread's anchor (`<span discussion-urls="discussion://...">`) and a discussion count.
2. `notion-get-comments` with `page_id`, `include_all_blocks: true` and `include_resolved: true`.
3. Compare the number of threads returned with the fetch's count. Fetch any missing ones by `discussion_id`, or tell the user how many couldn't be read.
4. If `suggested_edits_status` shows suggested edits (`kind="suggested_edit"`), read each with `notion-get-suggested-edit` and treat it as that teammate's proposed change.

## Attribution

Resolve names from each comment's `user-url`. Comments with `by-you="true"` are the connected user's own, so treat them as owner direction, not team feedback.

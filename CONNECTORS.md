# Connectors

This plugin needs the Notion connector and uses these tools:

| Purpose | Tool |
| --- | --- |
| Read pages with comment anchors | `notion-fetch` (`include_discussions: true`) |
| Read every comment thread | `notion-get-comments` (`include_resolved: true`; `discussion_id` and `cursor` for omitted or long threads) |
| Read suggested edits | `notion-get-suggested-edit` (Business or Enterprise plan) |
| Accept or reject suggested edits (only on approval) | `notion-resolve-suggested-edit` (Business or Enterprise plan) |
| Edit pages | `notion-update-page` (`update_content`, `insert_content`) |
| Wait for background edits | `notion-get-async-task` |
| Create pages | `notion-create-pages` |
| Reply to threads | `notion-create-comment` (`discussion_id`) |
| Resolve threads (only on request) | `notion-set-discussion-resolved` |
| Find pages | `notion-search` |

Optional: any read-only connector you already use (chat, CRM, drive, meeting notes, web search) lets review verify factual comments before accepting them.

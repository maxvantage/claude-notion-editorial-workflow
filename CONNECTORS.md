# Connectors

This plugin needs the Notion connector and uses these tools:

| Purpose | Tool |
| --- | --- |
| Read pages with comment anchors | `notion-fetch` (`include_discussions: true`) |
| Read every comment thread | `notion-get-comments` (`include_all_blocks: true`, `include_resolved: true`) |
| Read suggested edits | `notion-get-suggested-edit` |
| Edit pages | `notion-update-page` (`update_content`) |
| Create pages | `notion-create-pages` |
| Reply to threads | `notion-create-comment` (`discussion_id`) |
| Resolve threads (only on request) | `notion-set-discussion-resolved` |
| Find pages | `notion-search` |

Optional: any read-only connector you already use (chat, CRM, drive, meeting notes, web search) lets review verify factual comments before accepting them.

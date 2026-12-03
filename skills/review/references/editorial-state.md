# Editorial state in Notion

<!-- Keep identical to skills/publish/references/editorial-state.md -->

All state lives in Notion so it persists across sessions and devices. Never keep local copies; they go stale.

## Finding it

1. `notion-search` for a page titled exactly **Editorial Page Registry**. If there is none, offer to run the setup skill.
   - **Several registries** (for example, one per team): fetch each and use the one whose **Pages** table lists the page being reviewed. When publishing, fetch the parent page and use the registry that lists the parent or any of its child pages. Ask the user only when none or more than one matches.
   - Match on the page ID (the 32 hex characters at the end of the URL, ignoring dashes), not the full URL: the same page can appear with a different title slug, workspace prefix or query string.
2. Read its **Settings** section. It links to:
   - the **voice and tone guide** (the source of truth for standards)
   - any **additional guides**, each with the document type it covers (for example, slide decks)
   - the **Editorial Changelog**
3. Fetch the guide fresh on every run. It changes through review cycles.

## Rules

- Read the guide's **Scope** section first and decide which rules apply to this document type. Ask the user when it is ambiguous; the guide may record exceptions (for example, research briefings that keep attributed quotes).
- Append changelog entries at the end of the changelog page, one line each: `YYYY-MM-DD | Page | Decision | Source`. Source is `Comment: [name]`, `Resolved thread: [name]`, `Claude recommendation`, or `[user name] direction`.
- Propose guide updates first. Apply them only after approval, with a surgical `update_content` edit.

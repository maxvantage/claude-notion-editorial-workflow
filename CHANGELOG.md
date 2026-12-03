# Changelog

## 0.5.4

Finishes multi-team registries from 0.5.3.

- Setup no longer stops when another team's registry exists. It lists existing registries and asks whether to use one or create a new one, and a new registry always gets its own changelog.
- Registry matching uses the page ID, so links with a different title slug, workspace prefix or query string still match.
- Publish matches a new page's parent or any of the parent's child pages.

## 0.5.3

- Multiple registries: review and publish pick the registry whose Pages table lists the page (or, when publishing, its parent or siblings), so teams can keep separate registries and changelogs. They ask only when none or several match.

## 0.5.2

Updated for changes to Notion's connector tools.

- Comments: dropped `include_all_blocks`, which Notion removed (inline comments now come back by default). Review and setup backfill now fetch threads Notion leaves out of long results and page back through long threads, so busy pages no longer get a partial review.
- Suggested edits: review can accept or reject them with `notion-resolve-suggested-edit` after the user chooses, and says so when the plan doesn't allow reading them.
- QA waits for background (async) edits to finish before re-fetching, and treats `update_content` warnings as failed edits.
- Publish and review use `insert_content` to add new blocks, such as cross-link lines.

## 0.5.1

- Page links use `<mention url="..." />`, Notion's current mention syntax. Earlier versions wrote `<mention-page>`, which Notion saves as literal text, so those links never worked. Review now flags any leftover `<mention-page>` text so you can fix it.
- Skills point to the spec's current URI (`notion://docs/notion-flavored-markdown-spec`) and follow the spec when it disagrees with the skill.

## 0.5.0

- Guide, extra guides and changelog are configured at setup and stored in the registry's Settings section. No workspace-specific URLs ship in the plugin.
- Setup can create a starter voice and tone guide for teams without one.
- Review and publish trigger only on Notion requests (a Notion mention or link plus an editorial ask), so they no longer fire on code, PR or deal reviews.
- QA also checks that old text is gone and new text appears once.
- Setup upgrades a 0.4.x registry in place by adding the Settings section.
- Trimmed and deduplicated skill files: a review run loads about 38% fewer words (2,081 → 1,294). The linking guide is folded into publish, and setup no longer carries the state reference.

## 0.4.1

- Threads anchored in table cells are replied to and resolved before their cells are edited, because Notion can detach them during the edit.

## 0.4.0

- Review reads inline and resolved comments, which Notion's comment tool skips by default, and handles suggested edits.
- State moved from local markdown files to Notion.
- Page links use `<mention-page>` instead of `<page>`, which could move linked pages inside the current page. (`<mention-page>` itself turned out to be invalid; fixed in 0.5.1.)
- New comment types: questions, factual challenges (verified against read-only sources before editing) and disagreements (the page owner decides).
- Review reads the guide's Scope section to decide which rules apply.
- Thread replies are posted only on approval; threads are resolved only on explicit request.

## 0.3.0

- Initial release.

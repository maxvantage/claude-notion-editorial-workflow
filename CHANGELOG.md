# Changelog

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
- Page links use `<mention-page>`. The old `<page>` guidance could move linked pages inside the current page.
- New comment types: questions, factual challenges (verified against read-only sources before editing) and disagreements (the page owner decides).
- Review reads the guide's Scope section to decide which rules apply.
- Thread replies are posted only on approval; threads are resolved only on explicit request.

## 0.3.0

- Initial release.

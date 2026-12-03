# Notion Editorial Workflow

A Claude plugin that acts as an editorial partner for your team's Notion docs. It reviews pages against your voice and tone guide, works through every comment thread, publishes new pages, and learns your team's preferences over time.

## Skills

| Skill | Say something like | What it does |
|---|---|---|
| **Setup** | "Set up the Notion editorial workflow" | Connects your voice and tone guide (or creates a starter one), creates the registry and changelog pages in Notion, optionally backfills decisions from existing comments |
| **Review** | "Editorial review of [Notion link]" or "Work through the comments on our onboarding page in Notion" | Reads every comment (inline, page-level, resolved), verifies factual feedback, reviews against the guide, proposes exact edits, applies approved ones and verifies each |
| **Publish** | "Publish a guide on [topic] to Notion" | Drafts against the guide, runs a pre-publish check, publishes with safe page mentions |

Review and publish trigger only on Notion requests, so they stay out of the way of code, pull request or deal reviews.

## Install

1. Download the `.plugin` file from [Releases](../../releases), or build it from source:
   ```bash
   git clone https://github.com/maxvantage/claude-notion-editorial-workflow.git
   cd claude-notion-editorial-workflow
   zip -r notion-editorial-workflow.plugin . -x ".git/*" "*.DS_Store"
   ```
2. Open the `.plugin` file in the Claude desktop app and click **Accept**.
3. Connect the Notion connector and share the pages you want managed with it.
4. Say "set up the Notion editorial workflow".

## Where state lives

Everything is in Notion, so it works from any session or device:

- **Voice and tone guide**: your team's standards. Its **Scope** section says which rules apply to which document types.
- **Editorial Page Registry**: settings (links to the guide, any extra guides and the changelog) plus the managed pages and when each was last reviewed.
- **Editorial Changelog**: one line per editorial decision, with attribution.

Teams can each keep their own registry and changelog while sharing a guide. Review and publish use the registry that lists the page (or, for a new page, its parent or a sibling), and ask only when that's unclear.

## How it learns

Comments get classified and addressed. Resolved threads with editorial value become proposed guide entries. Every applied change is logged, and patterns that recur twice are proposed as new rules. Nothing changes in the guide without your approval.

See [CHANGELOG.md](CHANGELOG.md) for version history and [CONNECTORS.md](CONNECTORS.md) for the Notion tools used.

## License

[MIT](LICENSE)

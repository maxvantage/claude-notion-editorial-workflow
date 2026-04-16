# Notion Editorial Workflow

A [Claude Cowork](https://claude.ai) plugin that turns Claude into an editorial partner for your team's Notion docs. It reviews pages against voice and tone standards, harvests team feedback from comments, publishes new content, and continuously learns your editorial preferences.

## How it works

You publish documentation to Notion. Your team leaves comments. This plugin reads those comments, classifies what matters, proposes specific edits (each citing a guide rule), and feeds learnings back into a living voice and tone guide. Over time, the guide fills itself from real team feedback — not upfront rules.

## Skills

| Skill | Trigger | What it does |
|-------|---------|--------------|
| **Setup** | "set up editorial workflow" | Creates starter state files and optionally backfills editorial preferences from existing page comments |
| **Review** | "review [page name or URL]" | Fetches a page, classifies comments, reviews against your voice/tone guide, proposes edits, applies approved changes with QA verification |
| **Publish** | "publish [topic]" or "create new page" | Drafts in markdown, runs a pre-publish voice/tone check, publishes to the wiki with proper linking |

## Install

### From the `.plugin` file

1. Download the latest `.plugin` file from [Releases](../../releases)
2. Open Claude desktop, start a Cowork session
3. Open the `.plugin` file (or drag it into the chat)
4. Click **Accept**

### From source

Clone this repo, then zip and install:

```bash
git clone https://github.com/YOUR_USERNAME/claude-notion-editorial-workflow.git
cd claude-notion-editorial-workflow
zip -r notion-editorial-workflow.plugin . -x ".git/*" "*.DS_Store"
```

Open the resulting `.plugin` file in Claude desktop.

### Connect Notion

The plugin requires a Notion MCP connector. In your Cowork session, type "connect Notion" and follow the OAuth flow. Make sure the pages you want to manage are shared with the integration.

## Getting started

1. Install the plugin and connect Notion (see above)
2. Say **"set up editorial workflow"** — this creates three state files in your workspace:
   - `voice-and-tone-guide.md` — your team's editorial standards (starts with sensible defaults, evolves through use)
   - `editorial-changelog.md` — running log of every editorial decision and its source
   - `notion-page-registry.md` — tracks which pages are managed and when they were last reviewed
3. Register your pages (the setup skill walks you through this)
4. Say **"review [page name]"** to run your first review cycle

## Usage

**Review existing content:**
> "Review the PoC Playbook"
> "Review https://notion.so/your-page-url"

**Create new content:**
> "Publish a new guide on demo best practices"
> "Draft an onboarding checklist for new team members"

## How it learns

Every review cycle feeds the system:

- Team comments get classified and addressed
- Resolved discussions with editorial value get absorbed into the voice/tone guide
- All decisions are logged in the changelog with attribution
- Recurring patterns (2+ occurrences) get surfaced as proposed guide entries

The voice/tone guide starts nearly empty and fills itself from real feedback. After a few review cycles, it becomes a comprehensive record of how your team actually wants to write.

## Tool-agnostic design

The plugin uses `~~wiki` placeholders (see `CONNECTORS.md`) so it's not hardcoded to Notion. It could work with Confluence or other wiki tools that expose an MCP connector.

## License

[MIT](LICENSE)

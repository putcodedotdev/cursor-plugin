# Putcode for Cursor

Your code snippet library, inside Cursor. Save the HTML, CSS and JS you build, each with a live preview, then find, fork and reuse it in your next project.

Ask the agent:

> Save this button to Putcode

> Find a pricing table on Putcode I can start from

> Show me the snippets in my Putcode library

> Save the navbar component from this project to Putcode

Snippets are private drafts until you publish them, as unlisted (link only) or public. You can group them into collections, add usage notes, and share a library with your team.

## Setup

Install the plugin, then open Cursor Settings → MCP and turn on `putcode`. The first time a tool runs, a browser window opens so you can sign in to Putcode with email or Google. That's it: no API key to paste.

Free accounts work. Pricing: https://putcode.dev/pricing

## What's in here

- `mcp.json`: the Putcode MCP server at `https://putcode.dev/mcp` (OAuth sign-in).
- `skills/putcode/SKILL.md`: tells the agent when to reach for Putcode and how to find, reuse, save, edit and organize snippets.
- `.cursor-plugin/plugin.json`: the plugin manifest.

Not on Cursor? The same server works with any MCP client. Setup for each one: https://putcode.dev/docs/mcp

## Try it locally

```sh
git clone https://github.com/putcodedotdev/cursor-plugin ~/.cursor/plugins/local/putcode
```

Restart Cursor.

## Data

The plugin only sends Putcode the snippets you ask it to save, and they stay private unless you publish them. Privacy policy: https://putcode.dev/privacy

Support: support@putcode.dev

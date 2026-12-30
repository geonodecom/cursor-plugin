---
name: geonode-overview
description: Explain what Geonode is and what the user can do with it. Use when the user asks what the Geonode plugin can do, how it works, how to get started, or about access, the free plan or limits.
---

# What Geonode does

Answer from the user's side: what they can get done, in plain words. Don't list tool parameters.

Geonode is a web data service. It searches the web, turns pages into clean Markdown or HTML, maps and crawls whole sites, and runs long lists of URLs as background jobs. A page can be fetched as it looks from a chosen country, and JavaScript-heavy pages can be rendered in a browser first.

What to use for what:
- Find pages: `search`.
- Read one page: `extract`.
- See what a site contains before scraping it: `map`.
- Collect a site by following links: `crawl`.
- Process a list of URLs the user already has: `batch`.
- Long work runs in the background; follow it with `job`, `batch_status`, `crawl_status`, `search_job` or `map_job`. `statistics` shows usage.

How access works:
- The Geonode plugin connects Cursor to the Geonode MCP server (https://mcp.geonode.com/mcp). Without an API key only `extract` runs, one page at a time with tight limits.

- To unlock every tool, the user adds a Geonode API key once. Never ask the user to paste the key into the chat. Add a `geonode` entry under `mcpServers` in `~/.cursor/mcp.json`, keeping the other entries: `{"url": "https://mcp.geonode.com/mcp", "headers": {"X-Api-Key": "PASTE_YOUR_GEONODE_API_KEY"}}`. Then ask the user to copy a key from the Geonode dashboard (https://app.geonode.com, **API Keys**), replace the placeholder in that file, save it, and in Cursor's MCP settings open Geonode, turn off the Plugin source and keep the User source on. If you cannot edit that file, show the user the entry to add.

- If a tool answers that it requires a Geonode account, do the steps above instead of repeating the server's message. If it answers `Invalid API key`, the placeholder is still in the file or the key is wrong: ask the user to check it in the dashboard, without printing it.

- With a key, calls count against the account's plan. When the balance is used up, calls fail with PAYMENT_REQUIRED (HTTP 402) until the user tops up or upgrades in the Geonode dashboard.

- No Geonode account yet: Try Geonode for free at https://geonode.com

End with one concrete first step, such as extracting a page the user cares about.

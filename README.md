# Geonode plugin for Cursor

<img src="assets/logo.svg" alt="Geonode" width="96" height="96">

Give Cursor web search and content collection tools. Extract pages, discover URLs, crawl sites and run batches for research and downstream analysis. The plugin connects Cursor to the hosted Geonode MCP server at `https://mcp.geonode.com/mcp` and adds four skills that tell the agent when and how to use it. It is a manifest, an MCP connection and skill text, with no local code, scripts or dependencies.

[Documentation](https://docs.geonode.com/docs/scraper-api/guides/mcp/04_cursor) · [Try Geonode for free](https://geonode.com)

## Install

In Cursor, run `/add-plugin geonode`, or open **Customize** and add Geonode from the marketplace.

## Access

- **Without an API key**, limited keyless page extraction works: the `extract` tool fetches one page at a time.
- **With an API key**, every tool is available within your plan: `search`, `extract`, `map`, `crawl`, `batch` and their job tools, plus `statistics` for usage.

To use a key, set `GEONODE_API_KEY` in the environment Cursor starts from, then restart Cursor. For example, add this line to your shell profile and start Cursor from that shell:

```bash
export GEONODE_API_KEY=your-key
```

Get a key in the Geonode dashboard after you [create a free account](https://geonode.com).

## Use

Ask in plain language, for example:

- "Use Geonode to fetch https://example.com and summarize what is on the page."
- "Use Geonode to search the web for the latest Python release notes and give me the links."
- "Use Geonode to map https://docs.example.com and list the pages about authentication."

## What is sent and where

- **Network.** The plugin talks only to `https://mcp.geonode.com/mcp`. It sends the page URLs and search queries your session asks for, with the requested options, and your API key if `GEONODE_API_KEY` is set.
- **Your account.** Calls with a key run under your Geonode account and count against its plan.
- **Local effects.** None from the plugin itself: no scripts, hooks, shell commands or background processes.
- **Telemetry.** None.

See the [Geonode privacy policy](https://geonode.com/privacy-policy). Questions: [contact Geonode](https://geonode.com/contact). MIT license.

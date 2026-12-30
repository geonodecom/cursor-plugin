# Geonode plugin for Cursor

<img src="assets/logo.svg" alt="Geonode" width="96" height="96">

Give Cursor web search and content collection tools. Extract pages, discover URLs, crawl sites and run batches for research and downstream analysis. The plugin connects Cursor to the hosted Geonode MCP server at `https://mcp.geonode.com/mcp` and adds four skills that tell the agent when and how to use it. It is a manifest, an MCP connection and skill text, with no local code, scripts or dependencies.

[Documentation](https://docs.geonode.com/docs/scraper-api/guides/mcp/04_cursor) · [Try Geonode for free](https://geonode.com)

## Install

In Cursor, run `/add-plugin geonode`, or open **Customize** and add Geonode from the marketplace.

## Access

- **Without an API key**, limited keyless page extraction works: the `extract` tool fetches one page at a time.
- **With your Geonode API key**, every tool is available within your plan: `search`, `extract`, `map`, `crawl`, `batch` and their job tools, plus `statistics` for usage. [Create a free Geonode account](https://geonode.com) if you do not have one.

To add your key:

1. In the Geonode dashboard, open **API Keys** and copy a key.
2. Add this entry under `mcpServers` in `~/.cursor/mcp.json`, keeping your other servers, and paste the key in place of the placeholder:

   ```json
   "geonode": {
     "url": "https://mcp.geonode.com/mcp",
     "headers": { "X-Api-Key": "PASTE_YOUR_GEONODE_API_KEY" }
   }
   ```

3. In Cursor's MCP settings, open **Geonode**, turn off the **Plugin** source and keep the **User** source on.

You can also ask the agent to set this up: it adds the entry with the placeholder, and you paste the key into the file yourself. Keep the key out of the chat.

## Use

Ask in plain language, for example:

- "Use Geonode to fetch https://example.com and summarize what is on the page."
- "Use Geonode to search the web for the latest Python release notes and give me the links."
- "Use Geonode to map https://docs.example.com and list the pages about authentication."

## What is sent and where

- **Network.** The plugin talks only to `https://mcp.geonode.com/mcp`. It sends the page URLs and search queries your session asks for, with the requested options, and, once you add it, your Geonode API key in the `X-Api-Key` header.
- **Your account.** Calls with your key run under your Geonode account and count against its plan.
- **Local effects.** None from the plugin itself: no scripts, hooks, shell commands or background processes.
- **Telemetry.** None.

See the [Geonode privacy policy](https://geonode.com/privacy-policy). Questions: [contact Geonode](https://geonode.com/contact). MIT license.

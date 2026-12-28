# Geonode plugin for Cursor

<img src="assets/logo.svg" alt="Geonode" width="96" height="96">

Give Cursor web search and content collection tools. Extract pages, discover URLs, crawl sites and run batches for research and downstream analysis. The plugin connects Cursor to the hosted Geonode MCP server at `https://mcp.geonode.com/mcp` and adds four skills that tell the agent when and how to use it. It is a manifest, an MCP connection and skill text, with no local code, scripts or dependencies.

[Documentation](https://docs.geonode.com/docs/scraper-api/guides/mcp/04_cursor) · [Try Geonode for free](https://geonode.com)

## Install

In Cursor, run `/add-plugin geonode`, or open **Customize** and add Geonode from the marketplace.

## Access

- **Without signing in**, limited keyless page extraction works: the `extract` tool fetches one page at a time.
- **After you sign in** with your Geonode account, every tool is available within your plan: `search`, `extract`, `map`, `crawl`, `batch` and their job tools, plus `statistics` for usage. [Create a free Geonode account](https://geonode.com) if you do not have one.

To sign in, open Cursor's MCP settings, find the Geonode server and log in. Cursor opens the Geonode sign-in page in your browser. On the consent screen, set a monthly request cap and click **Allow**. To disconnect, remove the app in the Geonode dashboard under **Settings > Connected apps**.

## Use

Ask in plain language, for example:

- "Use Geonode to fetch https://example.com and summarize what is on the page."
- "Use Geonode to search the web for the latest Python release notes and give me the links."
- "Use Geonode to map https://docs.example.com and list the pages about authentication."

## What is sent and where

- **Network.** The plugin talks only to `https://mcp.geonode.com/mcp`. It sends the page URLs and search queries your session asks for, with the requested options, and, after you sign in, your Geonode access token.
- **Your account.** Calls after sign-in run under your Geonode account and count against its plan.
- **Local effects.** None from the plugin itself: no scripts, hooks, shell commands or background processes.
- **Telemetry.** None.

See the [Geonode privacy policy](https://geonode.com/privacy-policy). Questions: [contact Geonode](https://geonode.com/contact). MIT license.

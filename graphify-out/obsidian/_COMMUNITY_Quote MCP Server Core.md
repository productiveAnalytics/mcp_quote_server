---
type: community
cohesion: 0.40
members: 6
---

# Quote MCP Server Core

**Cohesion:** 0.40 - moderately connected
**Members:** 6 nodes

## Members
- [[Load the curated quotes from disk on every call.      Reading per call keeps the]] - rationale - quote_server/quote_mcp_server.py
- [[Quote MCP server.  A minimal Model Context Protocol server for the talk Custom]] - rationale - quote_server/quote_mcp_server.py
- [[Return a random quote for the given category.      Returns an empty string when]] - rationale - quote_server/quote_mcp_server.py
- [[_load_quotes()]] - code - quote_server/quote_mcp_server.py
- [[get_quote()]] - code - quote_server/quote_mcp_server.py
- [[quote_mcp_server.py]] - code - quote_server/quote_mcp_server.py

## Live Query (requires Dataview plugin)

```dataview
TABLE source_file, type FROM #community/Quote_MCP_Server_Core
SORT file.name ASC
```

## Connections to other communities
- 2 edges to [[_COMMUNITY_List Categories Tool]]

## Top bridge nodes
- [[quote_mcp_server.py]] - degree 4, connects to 1 community
- [[_load_quotes()]] - degree 4, connects to 1 community
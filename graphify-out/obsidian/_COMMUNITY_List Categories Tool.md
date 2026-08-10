---
type: community
cohesion: 1.00
members: 2
---

# List Categories Tool

**Cohesion:** 1.00 - tightly connected
**Members:** 2 nodes

## Members
- [[List the categories that have at least one quote, comma-separated.]] - rationale - quote_server/quote_mcp_server.py
- [[list_categories()]] - code - quote_server/quote_mcp_server.py

## Live Query (requires Dataview plugin)

```dataview
TABLE source_file, type FROM #community/List_Categories_Tool
SORT file.name ASC
```

## Connections to other communities
- 2 edges to [[_COMMUNITY_Quote MCP Server Core]]

## Top bridge nodes
- [[list_categories()]] - degree 3, connects to 1 community
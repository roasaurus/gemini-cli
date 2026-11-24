# ROASaurus

The `roasaurus` MCP server gives read access to a webshop's profit, attribution and ad performance, and lets you add
change proposals to the store's Actions inbox, where an owner or admin approves them. Answer from tool results only; when
a tool returns no data or a platform is not connected, say so. Never say a change was made when only a proposal was added.

If the tools are missing or a call returns 401, the user still has to sign in: tell them to run `/mcp auth roasaurus`.

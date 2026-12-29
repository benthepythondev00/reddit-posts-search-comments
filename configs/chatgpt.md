# ChatGPT setup for Reddit MCP: Posts, Search, Reddit Comments & History

Open Settings -> Connectors -> Advanced -> Developer mode -> Create connector.

- Name: `reddit-posts-search-comments`
- MCP server URL: `https://reddit-posts-search-comments.mcpize.run/mcp`
- Authentication: `Authorization: Bearer YOUR_MCPIZE_API_KEY` when custom headers are available
- Key: https://mcpize.com/mcp/reddit-posts-search-comments

For the OpenAI Responses API, copy `configs/chatgpt-responses-api.json` into the request `tools` array and replace `YOUR_MCPIZE_API_KEY`. Keyless x402 pay-per-call is $0.01 USDC on Base per call.

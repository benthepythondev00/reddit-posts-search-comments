# Reddit MCP: Posts, Search, Reddit Comments & History install guide for AI agents

- Server: Reddit MCP: Posts, Search, Reddit Comments & History (`reddit-posts-search-comments`)
- MCP endpoint: https://reddit-posts-search-comments.mcpize.run/mcp (Streamable HTTP)
- Auth header: Authorization: Bearer YOUR_MCPIZE_API_KEY
- Get a key or pay per call with x402 ($0.01 USDC on Base): https://mcpize.com/mcp/reddit-posts-search-comments
- Plans: Free $0 (50 calls/month); Pro $9/month (1,621 calls/month); Business $29/month (5,225 calls/month)
- Tools (9): get_domain_mentions, get_post_comments, get_reddit_archive, get_subreddit_posts, get_thread_archive, get_user_posts, score_buying_intent_posts, search_archive_comments, search_reddit

## Client setup

Claude Code:

```bash
claude mcp add --transport http reddit-posts-search-comments https://reddit-posts-search-comments.mcpize.run/mcp --header "Authorization: Bearer YOUR_MCPIZE_API_KEY"
```

Cursor: copy configs/cursor.mcp.json to ~/.cursor/mcp.json or .cursor/mcp.json.

VS Code: copy configs/vscode.mcp.json to .vscode/mcp.json.

ChatGPT: add the MCP server URL in Settings -> Connectors -> Developer mode, or use configs/chatgpt-responses-api.json with the OpenAI Responses API.

## First call

Ask: "What is being said about vercel.com on Reddit this week?"

Full tool schemas: tools.json. Sample real output: examples/sample-output.json. Glama connector: https://glama.ai/mcp/connectors/io.github.benthepythondev00/reddit-posts-search-comments.

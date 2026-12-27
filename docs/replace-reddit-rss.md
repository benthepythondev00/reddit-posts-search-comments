# Replace a Reddit RSS feed with a community digest

[Reddit ended RSS support on November 13, 2026](https://www.reddit.com/r/modnews/comments/1xuj8jp/mod_monthly_your_november_2026_newsletter_is_here/). For alerts in a community you moderate, Reddit recommends the [Discord Relay app on Devvit](https://developers.reddit.com/apps/discord-relay).

For a reading list, your MCP client can request a batch of posts and keep track of which ones you've seen. You decide when to check again. These examples use the [hosted MCPize tools](https://mcpize.com/mcp/reddit-posts-search-comments). The separate [Apify Reddit Scraper Actor](https://apify.com/benthepythondev/reddit-scraper) has its own input format.

Suppose you have permission to follow public seed swap announcements in a fictional community called `ExampleGardenClub`. Replace the name and dates below. Follow Reddit's terms and the community rules. Skip removed or deleted posts and clear them from saved digests.

## 1. Read the newest posts

Pass these arguments to `get_subreddit_posts`. Dates use UTC, and `posted_before` includes the named day.

```json
{
  "subreddits": ["ExampleGardenClub"],
  "sort": "new",
  "posted_after": "2026-12-01",
  "posted_before": "2026-12-02",
  "max_posts_per_subreddit": 5
}
```

For each announcement, show the `title` linked to its `permalink`. Save the post `id` after adding it to the digest. Two posts can have the same title.

## 2. Follow just one topic

If your old feed used a keyword filter, try `search_reddit` instead.

```json
{
  "queries": ["seed swap"],
  "subreddits": ["ExampleGardenClub"],
  "sort": "new",
  "posted_after": "2026-12-01",
  "posted_before": "2026-12-02",
  "max_results_per_query": 5
}
```

Search can miss other wording such as “seed exchange.” Check `data_source` before treating a match as new. Skip archive and snapshot results for a current digest.

## 3. Check again without repeating posts

For the next `get_subreddit_posts` check, include December 2 again to catch late results. Skip IDs already in your digest. If you're using the topic search, apply the same date change there.

```json
{
  "subreddits": ["ExampleGardenClub"],
  "sort": "new",
  "posted_after": "2026-12-02",
  "posted_before": "2026-12-03",
  "max_posts_per_subreddit": 5
}
```

If all five slots fill, older posts may be missing. Split the window into smaller date ranges or raise the limit before moving on. Both tools cap each call at 50 rows. If a single day still hits the cap, flag a possible gap. After an error, retry the same window. Even with overlap, posts can arrive late or be missed.

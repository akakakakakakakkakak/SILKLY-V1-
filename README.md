# SILKLY-V1-
WEBSITE SILKY PILLOWCASES V1

## Reddit MCP server

This repo ships a project-scoped MCP config (`.mcp.json`) for
[reddit-mcp-buddy](https://github.com/karanb192/reddit-mcp-buddy), a read-only
Reddit browser for Claude Code — useful for researching what people actually say
about silk pillowcases (r/HaircareScience, r/SkincareAddiction, r/curlyhair, …).

Nothing to install: open the repo in Claude Code and approve the server when
prompted. It runs via `npx`, so it needs Node.js 18+.

To add it globally instead (available in every project):

```bash
claude mcp add --transport stdio reddit-mcp-buddy -s user -- npx -y reddit-mcp-buddy
```

### Tools

`browse_subreddit`, `search_reddit`, `get_post_details`, `user_analysis`,
`reddit_explain`. All read-only — the server never posts or comments.

### Credentials (optional)

Anonymous mode needs no setup, but Reddit blocks the logged-out JSON API, so
only `browse_subreddit` works and it falls back to the public RSS feed: `score`,
`num_comments`, `upvote_ratio`, and `nsfw` come back `null`. Search, comments,
and user analysis need credentials.

Create a **script**-type app at <https://www.reddit.com/prefs/apps>, then export
these in your shell — `.mcp.json` reads them from the environment, so **no
secrets are committed**:

```bash
export REDDIT_CLIENT_ID=...      # ID + secret  -> 60 req/min, all tools
export REDDIT_CLIENT_SECRET=...
export REDDIT_USERNAME=...       # all four     -> 100 req/min
export REDDIT_PASSWORD=...
```

Unset variables resolve to empty and are ignored, leaving the server in
anonymous mode.

### Network access

Reddit must be reachable from wherever Claude Code runs. Sandboxed remote
environments may block it — if every subreddit fails with "may be private,
quarantined, or NSFW", that is usually a blocked connection, not the subreddit.

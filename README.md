# ZieAds MCP Server

Run your social media and ads from Claude, ChatGPT, Cursor or any MCP client. ZieAds is an all-in-one social media and ads platform: scheduling for 11 networks, a comment inbox, analytics, ads reporting and competitor ads. This MCP server opens all of it to your AI assistant.

- **Server URL:** `https://www.zieads.com/mcp`
- **Transport:** Streamable HTTP
- **Auth:** OAuth 2.1 with dynamic client registration, or an API key as a Bearer token
- **Website:** https://www.zieads.com
- **Docs:** https://www.zieads.com/docs/mcp

This repository holds the listing metadata for MCP directories and the Official MCP Registry. The server itself is hosted by ZieAds, so there is nothing to install or run.

## What you can do

- Get the morning briefing: what changed, what needs you and the 3 actions worth doing today
- Draft posts for Instagram, Facebook, Threads, TikTok, LinkedIn, YouTube, Pinterest, Bluesky, Mastodon, Telegram and Discord
- List Instagram and Facebook comments that need a reply, with buying questions and complaints first, and draft answers
- Read followers, reach, interactions and engagement per network
- Read ads results: Google Ads today, Meta, TikTok and LinkedIn Ads coming soon, any platform by CSV import
- See the competitors you track and ask ZieAds to add a new one
- Check which posts failed, which went live and which accounts need to reconnect

Every write action lands in ZieAds as a draft or a request. Nothing is posted, sent or changed until you approve it.

## Tools

| Tool | What it does |
|---|---|
| `list_accounts` | Social accounts connected to ZieAds, with platform, handle and status |
| `get_briefing` | The latest daily briefing: summary, what needs you, wins, concerns and 3 actions |
| `get_analytics` | Followers, reach, interactions and engagement per network, top posts and paid totals |
| `get_ads_summary` | Spend, clicks, conversions, revenue and ROAS by platform and top campaigns |
| `list_posts` | Posts on the ZieAds calendar between two dates, with their status |
| `list_comments` | Instagram and Facebook comments, buying signals and complaints first |
| `list_competitors` | Competitors tracked in Competitor Hunt with public ad and post counts |
| `get_guardian_status` | Connection health, failed posts and on-time publishing for the last 7 days |
| `list_pending_actions` | Actions waiting for your approval in ZieAds |
| `create_draft_post` | Create a draft post for one account; it waits on the calendar for approval |
| `draft_comment_reply` | Save a reply to a comment and ask you to approve sending it |
| `add_competitor` | Ask to add a brand to Competitor Hunt |

## Connect

### Claude (web and desktop)

1. Open Settings, then Connectors, then Add custom connector.
2. Name: `ZieAds`. Remote MCP server URL: `https://www.zieads.com/mcp`.
3. Click Connect and sign in to ZieAds to approve access.

### ChatGPT

Add a custom connector with the server URL `https://www.zieads.com/mcp` and sign in with OAuth.

### Cursor, VS Code and other clients

```json
{
  "mcpServers": {
    "zieads": {
      "url": "https://www.zieads.com/mcp"
    }
  }
}
```

Clients without OAuth can send an API key from ZieAds Settings as `Authorization: Bearer <key>`. Step-by-step guides for each client are in the [docs](https://www.zieads.com/docs/mcp).

## Example prompts

- "What should I post this week? Draft the posts for Instagram and LinkedIn."
- "Which comments are buying questions? Draft replies for them."
- "How did my social media do this month compared to last month?"
- "Which ad campaign had the best ROAS in the last 30 days?"
- "What are my competitors running right now?"

## Pricing

The MCP server is included on every ZieAds plan, including the free plan for one brand. See https://www.zieads.com/pricing.

## Support

Email ceo@zieads.com or visit https://www.zieads.com.

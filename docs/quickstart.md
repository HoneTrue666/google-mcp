# Quick start

## 1. Create an account and authorization code

1. Register at https://honetrue.top/register
2. In the member center, click **Connect Google account** and approve the OAuth scopes
3. Generate an authorization code (`gmp_...`). The plaintext code is shown only once — store it safely.

## 2. MCP endpoint

- URL: `https://honetrue.top/mcp`
- Transport: Streamable HTTP
- Auth header: `Authorization: Bearer gmp_your_code`

## 3. Client configuration

### OpenClaw

```bash
openclaw mcp add google-mcp   --url https://honetrue.top/mcp   --transport streamable-http   --header "Authorization=Bearer gmp_your_code"
```

### Claude Desktop / Cursor / generic MCP config

```json
{
  "mcpServers": {
    "google-mcp": {
      "url": "https://honetrue.top/mcp",
      "transport": "streamable-http",
      "headers": {
        "Authorization": "Bearer gmp_your_code"
      }
    }
  }
}
```

## 4. Example prompts

- "List my GA4 properties and show the last 7 days of sessions by channel."
- "Query Search Console for queries with high impressions but low CTR on example.com."
- "Create a Google Ads keyword plan for 'custom table bases' in the US."
- "Upload video.mp4 to YouTube and set its title and description."
- "Read range Sheet1!A1:D20 from spreadsheet <id> and append a summary row."

## Limits & notes

- Rate limit: 180 requests/minute and 3000 requests/day per authorization code
- Each member and Google account gets one 7-day free trial
- Changing to a different Google account revokes all previous authorization codes (subscription is unaffected)
- Re-authorizing the same Google account keeps existing codes valid

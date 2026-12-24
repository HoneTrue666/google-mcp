# Quick start

## 1. Authorization

1. Sign in to the service console.
2. Connect a Google account and approve the OAuth scopes.
3. Generate an authorization code (`gmp_...`). The plaintext code is shown only once; store it securely.

## 2. MCP endpoint

- URL: `https://honetrue.top/mcp`
- Transport: Streamable HTTP
- Auth header: `Authorization: Bearer gmp_your_code`

## 3. Client configuration

### OpenClaw

```bash
openclaw mcp add google-mcp \
  --url https://honetrue.top/mcp \
  --transport streamable-http \
  --header "Authorization=Bearer gmp_your_code"
```

### Generic MCP client (native Streamable HTTP)

```json
{
  "mcpServers": {
    "google-mcp": {
      "type": "http",
      "url": "https://honetrue.top/mcp",
      "headers": {
        "Authorization": "Bearer gmp_your_code"
      }
    }
  }
}
```

Remove `"type"` if your client rejects unknown fields. The non-standard `"transport": "streamable-http"` field is not required.

### Claude Desktop

```json
{
  "mcpServers": {
    "google-mcp": {
      "command": "npx",
      "args": [
        "-y", "mcp-remote",
        "https://honetrue.top/mcp",
        "--header", "Authorization: Bearer gmp_your_code"
      ]
    }
  }
}
```

## Mutation safety

Write/delete tools require two-step confirmation: call the tool without `confirm_token` (or with `dry_run: true`) to get a preview and a single-use `confirm_token`, then repeat the same call with `confirm_token` to execute. Tokens are bound to the tool, account and arguments, expire in 10 minutes, and are single-use.

## 4. Example requests

- "List my GA4 properties and show the last 7 days of sessions by channel."
- "Query Search Console for queries with high impressions but low CTR on example.com."
- "Create a Google Ads keyword plan for 'custom table bases' in the US."
- "Upload video.mp4 to YouTube and set its title and description."
- "Read range Sheet1!A1:D20 from spreadsheet <id> and append a summary row."

## Limits and notes

- Rate limit: 180 requests/minute and 3000 requests/day per authorization code.
- Re-authorizing the same Google account keeps existing codes valid.
- Switching to a different Google account revokes all previous authorization codes.
- Tool reference: [tools.md](tools.md).

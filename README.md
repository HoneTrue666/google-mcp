# Google MCP

A remote MCP server (Streamable HTTP) that exposes Google APIs to AI agents through a single endpoint and authorization code.

[Website](https://honetrue.top/?utm_source=github&utm_medium=readme&utm_campaign=hero) · [Console](https://honetrue.top/register?utm_source=github&utm_medium=readme&utm_campaign=cta) · [Tool reference](docs/tools.md)

![Google MCP homepage](assets/homepage.png)

## Overview

Google MCP implements the Model Context Protocol over Streamable HTTP. A client connects to one endpoint with a bearer authorization code and receives a toolset covering Google Ads, Google Analytics 4, Search Console, YouTube, Google Tag Manager, Google Drive, Google Calendar, Google Sheets, Site Verification and the connected Google account identity.

The server handles the Google OAuth 2.0 flow on behalf of the user. Clients do not need their own Google Cloud project, OAuth client or API credentials.

## Endpoint

| Property | Value |
|---|---|
| URL | `https://honetrue.top/mcp` |
| Transport | Streamable HTTP |
| Authentication | `Authorization: Bearer gmp_...` |

## Supported platforms

| Platform | Tools | Scope |
|---|---|---|
| Google Ads | 24 | GAQL queries, campaigns, budgets, ad groups, responsive search ads, keywords, negatives, geo targeting, keyword planning, conversion uploads |
| Google Analytics 4 | 40 | Data API reports (run, realtime, batch, pivot), metadata, Admin API properties, custom dimensions/metrics, key events, data streams, Ads and Firebase links |
| Search Console | 12 | Search analytics, URL inspection, sites, sitemaps, mobile-friendly test, Generative AI performance data |
| YouTube | 42 | Channel and video management, uploads, captions, comments, playlists, subscriptions, thumbnails, search, Analytics reports and groups |
| Google Tag Manager | 42 | Accounts, containers, workspaces, tags, triggers, variables, versions, folders, templates, preview and publish |
| Google Drive | 18 | Search, upload, download, export, copy, delete, metadata updates, content overwrite, permissions, comments, revisions |
| Google Calendar | 9 | Event create/update/delete/move, quick add, calendar list, free/busy queries |
| Google Sheets | 9 | Range read/write/append/clear, batch updates, structural edits, spreadsheet creation |
| Site Verification | 5 | META/DNS/file verification tokens, list and delete |
| Google Account | 1 | Connected account identity |

The complete tool list is in [docs/tools.md](docs/tools.md).

## Configuration

### OpenClaw

```bash
openclaw mcp add google-mcp \
  --url https://honetrue.top/mcp \
  --transport streamable-http \
  --header "Authorization=Bearer gmp_your_code"
```

### Generic MCP client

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

Additional client notes are in [docs/quickstart.md](docs/quickstart.md). A standalone configuration example is available at [examples/mcp-config.json](examples/mcp-config.json).

## Authentication and authorization

1. Sign in to the service console and connect a Google account through the standard Google OAuth 2.0 consent screen.
2. Generate an authorization code (`gmp_...`). The plaintext value is displayed once.
3. Send the code in the `Authorization: Bearer` header on every MCP request.

Authorization codes can be labeled, revoked and rotated from the console. Re-authorizing the same Google account keeps existing codes valid; switching to a different Google account revokes previous codes.

## Security model

- Google passwords are never collected or stored.
- OAuth access and refresh tokens are encrypted at rest with AES-256-GCM.
- Authorization codes are stored as SHA-256 hashes with a short prefix for display; plaintext is not retained.
- Requests are subject to per-code rate limits and recorded in an audit log.
- HTTP security headers include CSP, HSTS, X-Frame-Options, X-Content-Type-Options and Referrer-Policy.

See [SECURITY.md](SECURITY.md) for vulnerability reporting.

## Example interactions

```text
List my GA4 properties and show the last 7 days of sessions by channel.
```

```text
Query Search Console for pages with more than 1,000 impressions and CTR below 2% on example.com.
```

```text
Generate Google Ads keyword ideas for "custom table bases" in the US with historical search volume and suggested bids.
```

```text
Read range Sheet1!A1:F50 from spreadsheet <id> and append a summary row.
```

## Limits

- 180 requests per minute and 3,000 requests per day per authorization code.
- Traffic and clone statistics are available to repository administrators through the GitHub API.

## Documentation

- [docs/quickstart.md](docs/quickstart.md) — connection and client setup
- [docs/tools.md](docs/tools.md) — full tool reference
- [CHANGELOG.md](CHANGELOG.md) — changes
- [SECURITY.md](SECURITY.md) — security policy

## License and trademarks

Documentation in this repository is provided under the terms in [LICENSE](LICENSE). The hosted service source code is not included.

Google, Google Ads, Google Analytics, Search Console, YouTube, Google Tag Manager, Google Drive, Google Calendar and Google Sheets are trademarks of Google LLC. This project is not affiliated with or endorsed by Google LLC. Use of Google APIs follows the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements.

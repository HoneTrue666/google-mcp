# Google MCP — Remote MCP Server for Google Ads, GA4, Search Console, YouTube, Tag Manager, Drive & PageSpeed

A hosted remote MCP server (Streamable HTTP) that exposes Google APIs to AI agents — either through a single full-access endpoint or through 6 dedicated platform endpoints (GA4 + Search Console, YouTube, Google Ads, Google Drive + Calendar + Sheets, Google Tag Manager, PageSpeed Insights) that keep agent context small.

[Website](https://honetrue.top/?utm_source=github&utm_medium=readme&utm_campaign=hero) · [Console](https://honetrue.top/register?utm_source=github&utm_medium=readme&utm_campaign=cta) · [Tool reference](docs/tools.md)

![Google MCP homepage](assets/homepage-en.png)

## Overview

Google MCP implements the Model Context Protocol over Streamable HTTP. A client connects to one endpoint with a bearer authorization code and receives a toolset covering Google Ads, Google Analytics 4, Search Console, YouTube, Google Tag Manager, Google Drive, Google Calendar, Google Sheets, Site Verification and the connected Google account identity.

The server handles the Google OAuth 2.0 flow on behalf of the user. Clients do not need their own Google Cloud project, OAuth client or API credentials.

## Endpoints

| Package | Endpoint | Tools | Landing page |
|---|---|---|---|
| Full access (all platforms) | `https://honetrue.top/mcp` | 207 | [honetrue.top](https://honetrue.top/) |
| GA4 + Search Console + Site Verification | `https://honetrue.top/mcp/analytics` | 58 | [google-analytics-mcp](https://honetrue.top/google-analytics-mcp) |
| YouTube | `https://honetrue.top/mcp/youtube` | 43 | [youtube-mcp](https://honetrue.top/youtube-mcp) |
| Google Ads | `https://honetrue.top/mcp/google-ads` | 25 | [google-ads-mcp](https://honetrue.top/google-ads-mcp) |
| Google Drive + Calendar + Sheets | `https://honetrue.top/mcp/google-drive` | 37 | [google-drive-mcp](https://honetrue.top/google-drive-mcp) |
| Google Tag Manager | `https://honetrue.top/mcp/tag-manager` | 43 | [google-tag-manager-mcp](https://honetrue.top/google-tag-manager-mcp) |
| PageSpeed Insights | `https://honetrue.top/mcp/pagespeed` | 6 | [pagespeed-insights-mcp](https://honetrue.top/pagespeed-insights-mcp) |

All endpoints use Streamable HTTP and authenticate with `Authorization: Bearer gmp_...`. A platform authorization code is bound to its package and cannot call other platform endpoints. The full-access endpoint `/mcp` remains available for legacy and all-platform subscriptions.

Dedicated repositories with per-platform documentation:
[google-analytics-mcp](https://github.com/HoneTrue666/google-analytics-mcp) · [youtube-mcp](https://github.com/HoneTrue666/youtube-mcp) · [google-ads-mcp](https://github.com/HoneTrue666/google-ads-mcp) · [google-drive-mcp](https://github.com/HoneTrue666/google-drive-mcp) · [google-tag-manager-mcp](https://github.com/HoneTrue666/google-tag-manager-mcp) · [pagespeed-insights-mcp](https://github.com/HoneTrue666/pagespeed-insights-mcp)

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
| PageSpeed Insights | 5 | URL audit (mobile/desktop), Core Web Vitals (LCP, INP, CLS, FCP, TTFB, TBT), optimization opportunities, failed audits, strategy comparison |
| Google Account | 1 | Connected account identity |

Totals: 206 Google-platform tools across 10 platforms + 1 Google Account identity tool = 207 tools on the full-access `/mcp` endpoint. Platform endpoints expose their package subset plus the Google Account tool: 57+1, 42+1, 24+1, 36+1, 42+1 and 5+1.

The complete tool list is in [docs/tools.md](docs/tools.md).

## Configuration

### OpenClaw

```bash
openclaw mcp add google-mcp \
  --url https://honetrue.top/mcp \
  --transport streamable-http \
  --header "Authorization=Bearer gmp_your_code"
```

### Platform endpoint (example: GA4 + Search Console)

```bash
openclaw mcp add google-mcp-analytics \
  --url https://honetrue.top/mcp/analytics \
  --transport streamable-http \
  --header "Authorization=Bearer gmp_your_platform_code"
```

```json
{
  "mcpServers": {
    "google-mcp-analytics": {
      "type": "http",
      "url": "https://honetrue.top/mcp/analytics",
      "headers": {
        "Authorization": "Bearer gmp_your_platform_code"
      }
    }
  }
}
```

### Generic MCP client (native Streamable HTTP)

Clients with native remote HTTP MCP support usually accept `url` and `headers`; some require an explicit `"type": "http"`. The field `"transport": "streamable-http"` is not a standard client configuration field and is intentionally omitted.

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

Remove `"type"` if your client rejects unknown fields (for example Cursor/Windsurf style configs that only read `url` and `headers`).

### Claude Desktop

Claude Desktop uses a local stdio bridge for remote HTTP MCP:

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

Additional client notes are in [docs/quickstart.md](docs/quickstart.md). A standalone configuration example is available at [examples/mcp-config.json](examples/mcp-config.json).

## Authentication and authorization

1. Sign in to the service console and connect a Google account through the standard Google OAuth 2.0 consent screen.
2. Generate an authorization code (`gmp_...`). The plaintext value is displayed once.
3. Send the code in the `Authorization: Bearer` header on every MCP request.

Authorization codes can be labeled, revoked and rotated from the console. Re-authorizing the same Google account keeps existing codes valid; switching to a different Google account revokes previous codes.

For a platform endpoint: subscribe to that platform package in the member center, authorize Google on that platform page (only the scopes that platform needs are requested), then generate a platform code. Each platform keeps its own OAuth token record and code, so disconnecting or re-authorizing one platform does not affect the others. PageSpeed Insights needs no user Google authorization (server-side API key).

## Mutation safety

All write and delete tools enforce a two-step confirmation:

1. Call the tool without `confirm_token` (or with `dry_run: true`) to receive a preview and a single-use `confirm_token`.
2. Re-call the same tool with the same arguments plus `confirm_token` to execute.

`confirm_token` is bound to the tool, account and exact arguments, expires after 10 minutes and can be used once. Read-only tools run directly. The admin console also provides a global MCP pause switch and a global authorization-code revoke action.

## Security model

- Google passwords are never collected or stored.
- OAuth access and refresh tokens are encrypted at rest with AES-256-GCM (one encrypted token record per platform).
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

```text
Analyze https://example.com mobile performance and list the top 10 opportunities.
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

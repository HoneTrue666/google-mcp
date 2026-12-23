# Google MCP — One Authorization Code, 202 Google Tools for Your AI Agent

[![Website](https://img.shields.io/badge/Website-honetrue.top-2f7df6?style=flat-square)](https://honetrue.top/?utm_source=github&utm_medium=readme&utm_campaign=hero)
[![MCP](https://img.shields.io/badge/MCP-Streamable%20HTTP-0a5cf0?style=flat-square)](https://honetrue.top/?utm_source=github&utm_medium=readme)
[![Tools](https://img.shields.io/badge/Tools-202-00a050?style=flat-square)](https://honetrue.top/?utm_source=github&utm_medium=readme#tools)
[![Free Trial](https://img.shields.io/badge/Free%20Trial-7%20days-f5b800?style=flat-square)](https://honetrue.top/register?utm_source=github&utm_medium=readme&utm_campaign=cta)

**Google MCP is a remote MCP server (Streamable HTTP) that puts 202 Google tools — Google Ads, GA4, Search Console, YouTube, Tag Manager, Drive, Calendar and Sheets — at your AI Agent's fingertips with a single authorization code.**

No Google Cloud project to apply for. No OAuth client to build. No code to write. Register, connect your Google account, copy one `gmp_...` code — done.

> **[▶ Start your 7-day free trial →](https://honetrue.top/register?utm_source=github&utm_medium=readme&utm_campaign=cta)** · **[View pricing →](https://honetrue.top/?utm_source=github&utm_medium=readme#pricing)**

![Google MCP homepage](assets/homepage.png)

![Pricing](assets/pricing.png)

---

## Why Google MCP

- **202 tools, one endpoint** — 9 Google platforms behind a single Streamable HTTP MCP URL
- **Official OAuth 2.0** — we never see your Google password; tokens are encrypted with AES-256-GCM, authorization codes are stored only as SHA-256 hashes
- **Zero setup** — no Google Cloud project, no OAuth client, no developer credentials needed
- **Built for AI Agents** — works with any MCP-compatible client (OpenClaw, Claude Desktop, Cursor, etc.)
- **Self-service codes** — create, label, revoke and manage authorization codes in the member center
- **Continuously updated** — Generative AI data (GSC), keyword planning (Google Ads), YouTube captions, GA4 conversions, Sheets read/write and more

## What can it do?

| Platform | Tools | Highlights |
|---|---|---|
| **Google Ads** | 24 | GAQL queries, budgets, campaigns, ad groups, responsive ads, keywords, negatives, geo targeting, keyword ideas & historical metrics, conversion uploads |
| **Google Analytics 4** | 40 | runReport, realtime, batch reports, metadata; properties, custom dimensions/metrics, key events, data streams, Ads/Firebase links |
| **Search Console** | 12 | search analytics with filters & aggregation, URL inspection, sitemaps, sites, mobile-friendly test, Generative AI (AI Overviews / AI Mode) data |
| **YouTube** | 42 | video upload/edit/delete, captions, comments & moderation, playlists, subscriptions, thumbnails, global search, YouTube Analytics reports & groups |
| **Google Tag Manager** | 42 | accounts, containers, workspaces, tags, triggers, variables, versions; publish, rollback, preview, folders, templates, server-side clients |
| **Google Drive** | 18 | search, upload, download, export, copy, delete, update metadata, overwrite file content, sharing permissions, comments, revisions |
| **Google Calendar** | 9 | event create/update/delete/move/quick add, calendar list, free/busy queries |
| **Google Sheets** | 9 | read/write/append/clear ranges, batch updates, structural edits (tabs, cells), create spreadsheets |
| **Site Verification** | 5 | META / DNS / file verification tokens, list & delete |
| **Google Account** | 1 | show the connected Google identity |

Full list of all 202 tools: **[docs/tools.md](docs/tools.md)**

## Quick start (30 seconds)

### 1. Get your authorization code

1. Sign up at **[honetrue.top/register](https://honetrue.top/register?utm_source=github&utm_medium=readme)**
2. Connect your Google account (one OAuth consent grants all tool scopes)
3. Copy the `gmp_...` authorization code from the member center

### 2. Configure your MCP client

**OpenClaw**

```bash
openclaw mcp add google-mcp   --url https://honetrue.top/mcp   --transport streamable-http   --header "Authorization=Bearer gmp_your_code"
```

**Claude Desktop / Cursor / generic MCP config**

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

See [docs/quickstart.md](docs/quickstart.md) for more clients and examples.

## Pricing

| Plan | Price | Includes |
|---|---|---|
| Free trial | ¥0 for 7 days | Full access to all tools, one per member & Google account |
| Monthly | **¥18 / month** | All tools, unlimited authorization codes, cancel anytime |
| Yearly | **¥188 / year** | All tools, about ¥15.7/month, best for long-term use |

Payments are processed by Alipay (WeChat Pay coming soon). No auto-renewal — renew manually when you need to.

**[→ Start free trial](https://honetrue.top/register?utm_source=github&utm_medium=readme&utm_campaign=cta)**

## Security & privacy

- Google OAuth 2.0; we never store your Google password
- OAuth tokens encrypted at rest with AES-256-GCM
- Authorization codes stored only as SHA-256 hashes; plaintext shown once at creation
- Revoke or rebind your Google account anytime in the member center — old codes are revoked automatically on rebind
- Per-key rate limits (180 req/min, 3000 req/day) and audit logging
- See the full policy: [Privacy Policy](https://honetrue.top/privacy) · [Terms of Service](https://honetrue.top/terms) · [Refund Policy](https://honetrue.top/refund)

## FAQ

**What is Google MCP?**
A remote MCP server (Streamable HTTP). You authorize your Google account once; it issues a `gmp_...` code. Your AI Agent uses that URL and code to call 202 Google tools across Ads, GA4, Search Console, YouTube, Tag Manager, Drive, Calendar, Sheets and Site Verification.

**Do I need a Google Cloud project or OAuth client?**
No. We handle the OAuth app and verification. You just connect your Google account.

**Does it support Google Sheets read/write?**
Yes. 9 dedicated Sheets tools can read, write, append, clear and restructure any spreadsheet your Google account can access.

**Can it modify existing Google Drive files?**
Yes, with the full Drive scope: search, download, export, metadata updates, sharing permissions, comments, revisions and overwriting file content. Native Google Docs/Slides editing is on the roadmap.

**How much does it cost? Is there a free trial?**
Each member and Google account gets one 7-day full-featured free trial. After that ¥18/month or ¥188/year via Alipay.

**Is connecting my Google account safe?**
Official Google OAuth 2.0; no password stored; tokens encrypted with AES-256-GCM; codes stored only as SHA-256 hashes; revoke or rebind anytime.

## Links

- Website: **[honetrue.top](https://honetrue.top/?utm_source=github&utm_medium=readme)**
- Sign up: **[honetrue.top/register](https://honetrue.top/register?utm_source=github&utm_medium=readme)**
- Support: **8265118@qq.com**

## Legal & disclaimer

Google MCP is **not affiliated with Google LLC**. Google, Google Ads, Google Analytics, Search Console, YouTube, Google Tag Manager, Google Drive, Google Calendar and Google Sheets are trademarks of Google LLC. This service accesses Google APIs using OAuth 2.0 and adheres to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements.

© 2026 Hongtrue MCP. All rights reserved. Documentation and images may be linked/shared but may not be copied to build competing products or services without permission.

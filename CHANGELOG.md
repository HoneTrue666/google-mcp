# Changelog

## v0.3.0 — 2026-12-25

- Introduced 6 platform packages with dedicated MCP endpoints: `/mcp/analytics` (GA4 + Search Console + Site Verification, 58 tools), `/mcp/youtube` (43), `/mcp/google-ads` (25), `/mcp/google-drive` (Drive + Calendar + Sheets, 37), `/mcp/tag-manager` (43) and `/mcp/pagespeed` (PageSpeed Insights, 6) — each returns its own tools plus the Google Account identity tool
- Platform authorization codes are bound to a package; using a code on another platform endpoint returns `code_package_mismatch`, and missing the platform code returns `platform_code_required`
- Per-platform Google OAuth: each platform requests only its own scopes and stores its own encrypted token record; PageSpeed Insights requires no user Google authorization
- Added 5 PageSpeed Insights tools (`pagespeed_analyze_url`, `pagespeed_core_web_vitals`, `pagespeed_opportunities`, `pagespeed_audit_failures`, `pagespeed_compare_strategies`); full-access `/mcp` endpoint now exposes 207 tools (206 across 10 Google platforms + 1 Google Account tool)
- Added 6 platform landing pages and per-platform docs repositories

## v0.2.1 — 2026-12-24

- All write/delete tools now require a preview + single-use `confirm_token` (two-step confirmation); `dry_run: true` returns a preview without side effects
- Added one-click "revoke all authorizations" in the member center (revokes all codes, revokes the Google token and unbinds the account)
- Added a global MCP pause/kill switch and a global authorization-code revoke action in the admin console
- Fixed client configuration examples: removed the non-standard `transport` field and added native HTTP and Claude Desktop examples
- Fixed tool count wording: 201 tools across 9 Google platforms + 1 Google Account tool = 202 tools

## v0.2.0 — 2026-12-23

- Added 9 Google Sheets tools (read/write/append/clear/batch/structural/create) with `spreadsheets` scope
- Added full Google Drive scope and `drive_update_file_content` tool for modifying existing Drive files
- Added bilingual (中文 / English) switcher across the service console
- Added Alipay checkout with RSA2 signing and async notification verification
- Renamed MCP server and configuration examples to `google-mcp`
- Tool total after this release: 202 tools (201 across 9 Google platforms + 1 Google Account identity tool)

## v0.1.0 — 2026-12-22

- Initial toolset: 192 Google tools across 8 Google platforms (Ads, GA4, Search Console, YouTube, GTM, Drive, Calendar, Site Verification) plus the Google Account identity tool
- Authorization code management and Google account binding
- Documentation and tool reference

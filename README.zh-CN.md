# Google MCP

一个远程 MCP 服务器（Streamable HTTP），通过单一端点和授权码把 Google API 提供给 AI Agent 使用。

[官网](https://honetrue.top/?utm_source=github&utm_medium=readme_zh&utm_campaign=hero) · [控制台](https://honetrue.top/register?utm_source=github&utm_medium=readme_zh&utm_campaign=cta) · [工具参考](docs/tools.md)

![Google MCP 官网首页](assets/homepage.png)

## 概述

Google MCP 基于 Streamable HTTP 实现 Model Context Protocol。客户端使用 Bearer 授权码连接一个端点，即可获得覆盖 Google Ads、Google Analytics 4、Search Console、YouTube、Google Tag Manager、Google Drive、Google Calendar、Google Sheets、站点验证以及当前 Google 账号身份的工具体系。

服务端代为完成 Google OAuth 2.0 授权流程，客户端无需自行申请 Google Cloud 项目、OAuth 客户端或 API 凭据。

## 端点

| 项目 | 值 |
|---|---|
| URL | `https://honetrue.top/mcp` |
| 传输方式 | Streamable HTTP |
| 鉴权 | `Authorization: Bearer gmp_...` |

## 支持的平台

| 平台 | 工具数 | 能力范围 |
|---|---|---|
| Google Ads | 24 | GAQL 查询、广告系列、预算、广告组、响应式搜索广告、关键词、否定词、地域定向、关键词规划、转化回传 |
| Google Analytics 4 | 40 | Data API 报表（运行、实时、批量、透视）、元数据、Admin API 媒体资源、自定义维度与指标、关键事件、数据流、Ads 与 Firebase 关联 |
| Search Console | 12 | 搜索分析、URL 检查、站点、sitemap、移动友好性测试、生成式 AI 表现数据 |
| YouTube | 42 | 频道与视频管理、上传、字幕、评论、播放列表、订阅、缩略图、搜索、Analytics 报表与分组 |
| Google Tag Manager | 42 | 账号、容器、工作区、标签、触发器、变量、版本、文件夹、模板、预览与发布 |
| Google Drive | 18 | 搜索、上传、下载、导出、复制、删除、元数据更新、内容覆盖、权限、评论、版本 |
| Google Calendar | 9 | 日程创建/修改/删除/移动、快速添加、日历列表、忙闲查询 |
| Google Sheets | 9 | 区域读写/追加/清空、批量更新、结构编辑、新建表格 |
| Site Verification | 5 | META/DNS/文件验证 token、查询与删除 |
| Google 账号 | 1 | 当前连接账号身份 |

完整工具清单见 [docs/tools.md](docs/tools.md)。

## 配置

### OpenClaw

```bash
openclaw mcp add google-mcp \
  --url https://honetrue.top/mcp \
  --transport streamable-http \
  --header "Authorization=Bearer gmp_你的授权码"
```

### 通用 MCP 客户端

```json
{
  "mcpServers": {
    "google-mcp": {
      "url": "https://honetrue.top/mcp",
      "transport": "streamable-http",
      "headers": {
        "Authorization": "Bearer gmp_你的授权码"
      }
    }
  }
}
```

更多客户端说明见 [docs/quickstart.md](docs/quickstart.md)，独立配置示例见 [examples/mcp-config.json](examples/mcp-config.json)。

## 认证与授权

1. 登录服务控制台，通过标准 Google OAuth 2.0 同意页连接 Google 账号。
2. 生成授权码（`gmp_...`），明文只显示一次。
3. 每次 MCP 请求在 `Authorization: Bearer` 请求头中携带该授权码。

授权码可在控制台中备注、撤销和轮换。重新授权同一个 Google 账号不会影响已有授权码；更换为其他 Google 账号后，旧授权码会自动失效。

## 安全模型

- 不收集、不保存 Google 密码。
- OAuth 访问令牌与刷新令牌使用 AES-256-GCM 加密存储。
- 授权码仅保存 SHA-256 哈希及用于显示的前缀，不保留明文。
- 请求受按授权码维度的速率限制，并记录审计日志。
- HTTP 安全响应头包括 CSP、HSTS、X-Frame-Options、X-Content-Type-Options 和 Referrer-Policy。

漏洞报告方式见 [SECURITY.md](SECURITY.md)。

## 使用示例

```text
列出我的 GA4 媒体资源，并按渠道展示最近 7 天的 sessions。
```

```text
查询 example.com 在 Search Console 中展示量超过 1000 且 CTR 低于 2% 的页面。
```

```text
为“custom table bases”生成美国地区的 Google Ads 关键词建议，并返回历史搜索量与建议出价。
```

```text
读取表格 <id> 的 Sheet1!A1:F50 区域，并追加一行汇总结果。
```

## 限制

- 每个授权码 180 次请求/分钟、3000 次请求/天。
- 仓库的访问与克隆统计仅仓库管理员可通过 GitHub API 查看。

## 文档

- [docs/quickstart.md](docs/quickstart.md) — 连接与客户端配置
- [docs/tools.md](docs/tools.md) — 完整工具参考
- [CHANGELOG.md](CHANGELOG.md) — 变更记录
- [SECURITY.md](SECURITY.md) — 安全策略

## 许可与商标

本仓库文档按 [LICENSE](LICENSE) 中的条款提供。托管服务的源代码不包含在本仓库中。

Google、Google Ads、Google Analytics、Search Console、YouTube、Google Tag Manager、Google Drive、Google Calendar 和 Google Sheets 是 Google LLC 的商标。本项目与 Google LLC 无关联，亦未获其背书。Google API 的使用遵循 [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy)，包括 Limited Use 要求。

# Google MCP — 一个授权码，让 AI Agent 管理 202 个 Google 工具

[![官网](https://img.shields.io/badge/官网-honetrue.top-2f7df6?style=flat-square)](https://honetrue.top/?utm_source=github&utm_medium=readme_zh)
[![MCP](https://img.shields.io/badge/MCP-Streamable%20HTTP-0a5cf0?style=flat-square)](https://honetrue.top/?utm_source=github&utm_medium=readme_zh)
[![工具](https://img.shields.io/badge/工具-202-00a050?style=flat-square)](https://honetrue.top/?utm_source=github&utm_medium=readme_zh#tools)
[![免费试用](https://img.shields.io/badge/免费试用-7%20天-f5b800?style=flat-square)](https://honetrue.top/register?utm_source=github&utm_medium=readme_zh)

**Google MCP 是一个远程 MCP 服务器（Streamable HTTP）：一个授权码接入 202 个 Google 工具，覆盖 Google Ads、GA4、Search Console、YouTube、Tag Manager、Drive、Calendar、Sheets 和站点验证。**

不用申请 Google Cloud 项目、不用自己建 OAuth 客户端、不用写代码。注册 → 连接 Google 账号 → 复制 `gmp_...` 授权码，三步搞定。

> **[▶ 免费开始 7 天试用 →](https://honetrue.top/register?utm_source=github&utm_medium=readme_zh&utm_campaign=cta)** · **[查看价格 →](https://honetrue.top/?utm_source=github&utm_medium=readme_zh#pricing)**

![Google MCP 官网首页](assets/homepage.png)

![价格](assets/pricing.png)

---

## 为什么选 Google MCP

- **202 个工具，一个端点** —— 9 大 Google 平台统一接入同一个 Streamable HTTP MCP 地址
- **官方 OAuth 2.0 授权** —— 不接触你的 Google 密码；令牌 AES-256-GCM 加密存储，授权码只存 SHA-256 哈希
- **零门槛** —— 无需申请 Google Cloud 项目、OAuth 客户端或开发者资质
- **为 AI Agent 而生** —— 兼容 OpenClaw、Claude Desktop、Cursor 等任何支持 MCP 的客户端
- **授权码自助管理** —— 在会员中心生成、备注、撤销、查看用量
- **能力持续更新** —— 生成式 AI 数据、Google Ads 关键词规划、YouTube 字幕、GA4 转化事件、Sheets 读写等

## 支持哪些平台？

| 平台 | 工具数 | 代表能力 |
|---|---|---|
| **Google Ads** | 24 | GAQL 查询、预算/广告系列/广告组/响应式广告/关键词/否定词/地域定向、关键词规划、转化回传 |
| **Google Analytics 4** | 40 | 运行/实时/批量报表、元数据；媒体资源、自定义维度指标、关键事件、数据流、Ads/Firebase 关联 |
| **Search Console** | 12 | 搜索分析（维度过滤聚合）、URL 检查、站点与 sitemap、移动友好性测试、生成式 AI 表现数据 |
| **YouTube** | 42 | 视频上传/修改/删除、字幕、评论审核、播放列表、订阅、缩略图、全网搜索、Analytics 报表分组 |
| **Google Tag Manager** | 42 | 账号/容器/工作区/标签/触发器/变量/版本全流程，发布、回滚、预览、模板、服务端 clients |
| **Google Drive** | 18 | 搜索、上传、下载、导出、复制、删除、元数据更新、覆盖文件内容、共享权限、评论、版本 |
| **Google Calendar** | 9 | 日程增删改移动/快速添加、日历列表、忙闲查询 |
| **Google Sheets** | 9 | 区域读写/追加/清空、批量更新、页签等结构操作、新建表格 |
| **Site Verification** | 5 | META / DNS / 文件验证 token、查询与删除 |
| **Google 账号** | 1 | 查看当前授权绑定的 Google 身份 |

完整 202 个工具清单：[docs/tools.md](docs/tools.md)

## 30 秒接入

### 1. 获取授权码

1. 打开 **[honetrue.top/register](https://honetrue.top/register?utm_source=github&utm_medium=readme_zh)** 注册
2. 在会员中心点「连接 Google 账号」，一次同意全部工具权限
3. 复制生成的 `gmp_...` 授权码

### 2. 配置 MCP 客户端

**OpenClaw**

```bash
openclaw mcp add google-mcp   --url https://honetrue.top/mcp   --transport streamable-http   --header "Authorization=Bearer gmp_你的授权码"
```

**Claude Desktop / Cursor / 通用 MCP 配置**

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

更多客户端接入说明：[docs/quickstart.md](docs/quickstart.md)

## 价格

| 方案 | 价格 | 说明 |
|---|---|---|
| 免费试用 | ¥0 / 7 天 | 全功能体验，每个会员与每个 Google 账号限一次 |
| 月付 | **¥18 / 月** | 全部工具、不限授权码数量、随时可取消 |
| 年付 | **¥188 / 年** | 全部工具，折合约 ¥15.7 / 月，适合长期使用 |

支持支付宝（微信支付即将支持）；当前不自动扣费，到期后手动续费即可。

**[→ 免费开始试用](https://honetrue.top/register?utm_source=github&utm_medium=readme_zh&utm_campaign=cta)**

## 安全与隐私

- Google 官方 OAuth 2.0，不保存 Google 密码
- OAuth 令牌 AES-256-GCM 加密存储
- 授权码只保存 SHA-256 哈希，明文只在生成时显示一次
- 可在会员中心随时撤销或换绑 Google 账号，换绑后旧授权码自动失效
- 授权码级限流（180 次/分钟、3000 次/天）与操作审计日志
- 详见：[隐私政策](https://honetrue.top/privacy) · [用户协议](https://honetrue.top/terms) · [退款政策](https://honetrue.top/refund)

## 常见问题

**Google MCP 是什么？**
一个远程 MCP 服务器（Streamable HTTP）。授权一次 Google 账号，它生成一个 `gmp_...` 授权码；AI Agent 用该地址和授权码即可调用 202 个 Google 工具。

**需要自己申请 Google Cloud 项目或 OAuth 客户端吗？**
不需要，我们已处理好 OAuth 应用与权限，你只需要连接自己的 Google 账号。

**支持读写 Google Sheets 吗？**
支持，9 个 Sheets 专属工具可以读取、写入、追加、清空区域以及做页签结构调整。

**可以修改 Google Drive 里已有的文件吗？**
可以（完整 Drive 权限）：搜索、下载、导出、改元数据、共享权限、评论、版本以及覆盖文件内容。Google Docs/Slides 原生文档编辑在规划中。

**怎么收费？可以免费体验吗？**
每个会员、每个 Google 账号可享一次 7 天全功能免费试用，之后月付 ¥18 或年付 ¥188，支付宝支付。

**连接 Google 账号安全吗？**
官方 OAuth 2.0；不存密码；令牌 AES-256-GCM 加密；授权码只存哈希；随时可撤销或换绑。

## 相关链接

- 官网：**[honetrue.top](https://honetrue.top/?utm_source=github&utm_medium=readme_zh)**
- 注册：**[honetrue.top/register](https://honetrue.top/register?utm_source=github&utm_medium=readme_zh)**
- 客服邮箱：**8265118@qq.com**

## 声明

Google MCP **不是 Google LLC 官方产品**。Google、Google Ads、Google Analytics、Search Console、YouTube、Google Tag Manager、Google Drive、Google Calendar、Google Sheets 均为 Google LLC 的商标。本服务通过 OAuth 2.0 访问 Google API，并遵循 [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy)（含 Limited Use 要求）。

© 2026 Hongtrue MCP. All rights reserved. 文档与图片允许链接分享，未经许可不得复制用于搭建竞品或镜像站点。

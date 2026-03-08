# OpenClaw 进度记录

## 已完成
- 步骤一：Node.js v24.14.0 安装完成
- 步骤二：openclaw 2026.3.2 安装完成（全局安装）

## 下一步：步骤三 - 创建 Slack App（浏览器操作）

1. 打开 https://api.slack.com/apps → Create New App → From Scratch
2. App Name: `MyOpenClaw`，选择你的 Workspace
3. OAuth & Permissions → Bot Token Scopes 添加：`chat:write`、`im:history`、`im:read`、`app_mentions:read`
4. Install to Workspace → 复制 Bot User OAuth Token（`xoxb-` 开头）
5. Socket Mode → 启用 → 生成 App-Level Token（scope: `connections:write`），复制（`xapp-` 开头）
6. Event Subscriptions → 启用 → Subscribe to bot events：`message.im`、`app_mention`
7. Slack 个人资料 → 三点菜单 → Copy Member ID

## 收集到信息后告诉 Claude
- Bot Token (`xoxb-...`)
- App-Level Token (`xapp-...`)
- Member ID
- Kimi API Key（申请：https://platform.moonshot.cn/console/api-keys）

## 后续步骤（按 plan.md）
- 步骤四：`openclaw onboard --install-daemon`
- 步骤五：写入 `~/.openclaw/config.yaml`（Slack tokens + Kimi API Key）
- 步骤六：`openclaw start` / `openclaw status` / `openclaw doctor`
- 步骤七：在 Slack 里 DM Bot 测试

# OpenClaw 部署计划

## 当前状态
- Node.js: **未安装**（node/npm 命令不存在）
- openclaw: **未安装**
- Slack Token: **没有**，需要引导创建
- openclaw 配置目录: **不存在**

## AI 后端
使用 **Kimi (Moonshot)**，兼容 OpenAI 格式，通过 custom provider 接入。

---

## 步骤一：安装 Node.js（via winget）

```bash
winget install OpenJS.NodeJS.LTS
```

安装完后重开终端，验证：
```bash
node --version   # 应 >= 22.x
npm --version
```

---

## 步骤二：安装 openclaw

```bash
npm install -g openclaw@latest
openclaw --version
```

---

## 步骤三：创建 Slack App（用户在浏览器操作）

1. 打开 https://api.slack.com/apps → Create New App → From Scratch
2. App Name: `MyOpenClaw`，选择你的 Workspace
3. **OAuth & Permissions** → Bot Token Scopes 添加：
   - `chat:write`
   - `im:history`
   - `im:read`
   - `app_mentions:read`
4. Install to Workspace → 复制 **Bot User OAuth Token**（`xoxb-` 开头）
5. **Socket Mode** → 启用 → 生成 App-Level Token（scope: `connections:write`），复制（`xapp-` 开头）
6. **Event Subscriptions** → 启用 → Subscribe to bot events：`message.im`、`app_mention`
7. 在 Slack 个人资料里查 **Member ID**（Settings → Profile → 三点菜单 → Copy Member ID）

---

## 步骤四：运行 onboarding

```bash
openclaw onboard --install-daemon
```

wizard 中可先随意选择，后续直接覆盖配置文件。

---

## 步骤五：写入配置文件 `~/.openclaw/config.yaml`

```yaml
channels:
  slack:
    enabled: true
    botToken: "xoxb-你的-bot-token"
    appToken: "xapp-你的-app-level-token"
    allowFrom:
      - "你的Slack Member ID"

providers:
  custom:
    apiKey: "你的Kimi API Key"
    apiBase: "https://api.moonshot.cn/v1"

agents:
  defaults:
    model: "moonshot-v1-8k"
    provider: "custom"
```

Kimi API Key 申请：https://platform.moonshot.cn/console/api-keys

可选模型：`moonshot-v1-8k` / `moonshot-v1-32k` / `moonshot-v1-128k`

---

## 步骤六：启动并验证

```bash
openclaw start
openclaw status
openclaw doctor
```

Web Dashboard: http://localhost:18789

---

## 步骤七：测试

在 Slack 里直接 DM 你的 Bot，发一条消息，应该收到 Kimi 的回复。

---

## 待用户提供的信息
- [ ] Slack Bot Token (`xoxb-...`)
- [ ] Slack App-Level Token (`xapp-...`)
- [ ] Slack Member ID
- [ ] Kimi API Key

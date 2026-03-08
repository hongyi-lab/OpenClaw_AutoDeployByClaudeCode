# OpenClaw 部署指南

## 目标
在本机部署 OpenClaw，连接 Slack，使用 Claude（Anthropic）作为 AI 后端。

---


## 前置条件检查
重要的一点！！！
配置任何事情， 在项目跟文件夹下新建虚拟环境， 在虚拟环境当中做你的配置！！！比方说各种东西的版本， 永远不要干扰电脑本来的环境
OpenClaw在做任何事情的时候， 只要涉嫌操作电脑上的其它软件或者edit其它内容， 都需要获得授权！！！


```bash
node --version   # 必须 >= 22.x
npm --version
```

如果 Node 版本不足，先升级：

```bash
# macOS (via nvm)
nvm install 22 && nvm use 22

# Windows: 到 https://nodejs.org 下载 LTS v22+
```

---

## 第一步：安装 OpenClaw

```bash
npm install -g openclaw@latest
# 或
pnpm add -g openclaw@latest
```

验证安装：

```bash
openclaw --version
```

---

## 第二步：初始化 + Onboarding

```bash
openclaw onboard --install-daemon
```

wizard 会依次询问：
1. AI 模型选择 → 选 **Anthropic Claude**，输入 API Key
2. Channel 选择 → 选 **Slack**

---

## 第三步：配置 Slack Channel

### 3.1 创建 Slack App
1. 打开 https://api.slack.com/apps → Create New App → From Scratch
2. App Name 随意（如 `MyOpenClaw`），选择你的 Workspace
3. 进入 **OAuth & Permissions** → Bot Token Scopes，添加：
   - `chat:write`
   - `im:history`
   - `im:read`
   - `app_mentions:read`
4. 点击 **Install to Workspace** → 复制 `Bot User OAuth Token`（以 `xoxb-` 开头）
5. 进入 **Socket Mode** → 启用 → 生成 App-Level Token（以 `xapp-` 开头）
6. 进入 **Event Subscriptions** → 启用 → Subscribe to bot events：
   - `message.im`
   - `app_mention`

### 3.2 写入配置

配置文件位置：`~/.openclaw/config.yaml`（或 onboarding 生成的路径）

```yaml
channels:
  slack:
    enabled: true
    botToken: "xoxb-你的-bot-token"
    appToken: "xapp-你的-app-level-token"
    allowFrom:
      - "你的Slack User ID"   # 在 Slack 个人资料里查 Member ID
```

---

## 第四步：配置 Kimi API

Kimi（Moonshot AI）兼容 OpenAI 格式，用 custom provider 接入。

```yaml
providers:
  custom:
    apiKey: "你的Kimi API Key"
    apiBase: "https://api.moonshot.cn/v1"

agents:
  defaults:
    model: "moonshot-v1-8k"
    provider: "custom"
```

可选模型：
- `moonshot-v1-8k`（上下文 8k，便宜）
- `moonshot-v1-32k`（上下文 32k）
- `moonshot-v1-128k`（上下文 128k）

Kimi API Key 在 https://platform.moonshot.cn/console/api-keys 申请。

---

## 第五步：启动 + 验证

```bash
# 启动 Gateway（后台 daemon）
openclaw start

# 查看状态
openclaw status

# 查看日志
openclaw logs

# 健康检查
openclaw doctor
```

Gateway 默认运行在 `http://localhost:18789`，也可以用浏览器打开 Web Dashboard。

---

## 第六步：测试

在 Slack 里直接 DM 你的 Bot，发一条消息，应该会收到 Claude 的回复。

---

## 常见问题

| 问题 | 解决方法 |
|------|----------|
| `openclaw: command not found` | 检查 npm global bin 是否在 PATH 里：`npm bin -g` |
| Slack 消息无响应 | 检查 Socket Mode 是否启用，Event Subscriptions 是否保存 |
| API Key 报错 | 确认 `~/.openclaw/config.yaml` 里 key 格式正确 |
| 端口占用 | `openclaw stop` 后重启 |

---

## 停止/重启

```bash
openclaw stop
openclaw restart
```

---

## 注意事项

- `~/.openclaw/` 目录包含所有配置和会话记录，注意不要上传到公开仓库
- Slack Bot Token 和 Anthropic API Key 属于敏感信息，不要明文提交
- 如需多设备访问，考虑用 Tailscale 而不是开放公网端口

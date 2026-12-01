# DSH + QQ 伴侣部署配置包

把 QQ 接到 [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness)（DSH）上，让模型带着固定人格、长期记忆与自主作息驻留在私聊和群聊里。

```text
QQ 客户端 ◄──► NapCatQQ (OneBot v11: HTTP 3000 / WS 3001) ◄──► qq-bridge (控制台 3100) ◄──► DeepSeek Harness (DSH)
```

> [!NOTE]
> **2026-12 协议端迁移说明**：原方案使用的 SnowLuma 上游已停止公开服务，本配置包已切换并实测跑通 **NapCatQQ（Shell 版 v4.18.42，标准 OneBot v11）**。为保持与上游 `qq-bridge` 兼容，`config.example.json` 中沿用 `snowluma` 字段名，底层实际对接 NapCatQQ 暴露的 OneBot v11 HTTP（3000）与正向 WebSocket（3001）。

---

## 仓库里有什么

本仓库**不包含桥接本体源码或协议端二进制**，只提供可直接落地的配置骨架与实战说明：

| 文件 | 用途 |
| --- | --- |
| [`README.md`](README.md) | 架构说明、NapCatQQ 迁移与四步部署指南、避坑与省钱建议 |
| [`config.example.json`](config.example.json) | 脱敏后的 `qq-bridge` 推荐配置（已按省 token 与 `reserved2` 调优） |
| [`onebot11.example.json`](onebot11.example.json) | 脱敏后的 NapCatQQ OneBot v11 配置模板（HTTP 3000 + 正向 WS 3001） |
| [`角色卡模板.md`](角色卡模板.md) | 角色人格空骨架（含硬规则、语气形状、工具约束与自查清单） |
| [`LICENSE`](LICENSE) | MIT 开源许可 |

桥接本体源码请前往上游仓库：[Derpyu520/qq-bridge](https://github.com/Derpyu520/qq-bridge)（MIT）。

---

## 快速上手（NapCatQQ + qq-bridge + DSH）

### 前置环境

- Windows 10/11 + 桌面版 **QQNT**（实测通过：`9.9.20-37051`）
- **Node.js ≥ 22.13**
- 运行中的 **DeepSeek Harness（DSH）**
- 上游 [Derpyu520/qq-bridge](https://github.com/Derpyu520/qq-bridge) 源码

### 第一步：部署并登录 NapCatQQ

1. 获取 `NapCat.Shell.zip`（实测版本 `v4.18.42`），解压到**纯英文且无权限限制**的目录（如 `C:\NapCat`，不要放进 `C:\Program Files`）。
2. 将本仓库的 [`onebot11.example.json`](onebot11.example.json) 复制到 `C:\NapCat\config\onebot11.json`，把两处 `REPLACE_WITH_YOUR_ONEBOT_TOKEN` 替换为同一个随机强令牌。
3. 运行 `launcher-user.bat`（或 `launcher.bat`）启动 NapCatQQ。
4. 打开控制台输出的 WebUI（默认 `http://127.0.0.1:6099/webui?token=...`），用手机 QQ 扫码登录。
5. 登录成功后，NapCatQQ 会自动生成 `config/onebot11_<QQ号>.json` 并开始监听 HTTP `3000` 与正向 WebSocket `3001`（每 30 秒推送一次心跳）。

### 第二步：准备 DSH 与 Agent Preset

1. 启动 DSH，确认当前 Web API 监听端口（**每次重启 DSH 端口都可能变化**）。
2. 按上游 `qq-bridge` 文档安装 `qq-chat-v2` 等 agent preset——preset 决定了模型能调用哪些工具，若安装失败桥接会拒绝建会话，宁可不建也不退回高权限默认 preset。

### 第三步：配置并启动 `qq-bridge`

1. 克隆上游 `qq-bridge` 并安装依赖：`npm install`。
2. 将本仓库的 [`config.example.json`](config.example.json) 复制为 `qq-bridge` 目录下的 `config.json`（**务必保存为 UTF-8 无 BOM**），填入你的真实值：
   - `ownerQQ`：你的 QQ 号
   - `allow.private` / `allow.groups`：允许互动的私聊 QQ 与群号（**留空且 `allowAllWhenEmpty: false` 时不会响应任何消息**，这是有意的安全设计）
   - `snowluma.wsUrl`：`ws://127.0.0.1:3001`
   - `snowluma.httpUrl`：`http://127.0.0.1:3000`
   - `snowluma.accessToken`：填第一步 `onebot11.json` 里的同一串令牌
   - `snowluma.followDiscoveredEndpoint`：保持 `false`
   - `dsh.baseUrl`：填当前 DSH 的实际 Web API 地址（如 `http://127.0.0.1:13279`）
3. 将 [`角色卡模板.md`](角色卡模板.md) 复制到 `qq-bridge/roles/你的角色名.md`，按模板写好人设并在控制台启用。
4. 运行 `npm start` 启动桥接，控制台默认地址为 `http://127.0.0.1:3100`。

### 第四步：跑通验收清单

启动后按以下三项逐一确认，全绿即表示整条链路已通：

- [ ] **OneBot HTTP 正常**：请求 `POST http://127.0.0.1:3000/get_login_info` 与 `/get_status`（带 `Authorization: Bearer <token>`），返回 `retcode: 0` 且 `online: true, good: true`。
- [ ] **桥接双向连通**：打开 `http://127.0.0.1:3100`（或带 `x-console-token` 请求 `/api/status`），确认 `dshReady: true`、`snowluma.connected: true`、`snowluma.accountOnline: true`、`snowluma.good: true`。
- [ ] **消息收发正常**：用白名单内的私聊账号给机器人发一条消息，确认能正常唤醒并收到回复。

---

## 推荐先开的核心三模块

`qq-bridge` 功能很多（表情包、语音、拍一拍、空间、黑话学习、合并转发……），全开会让每轮提示词迅速膨胀、token 账单失控。建议先只跑稳下面三块，顺手后再按需加功能：

### 1. 每日日记

让模型每天自己写一小段，落在本地 Markdown 文件里（按月分文件）。目的不是记流水账，而是给角色提供**低成本的跨天自我延续**——第二天醒来能自然接上昨天的思绪。

- **工具**：`qq_write_diary`
- **要点**：配置日记目录与每日定时提醒（「今天还没写」再唤醒）；单篇控制在几十字即可，写太长同样会吃上下文。

### 2. 小本本（跨会话长期记忆）

跨会话持久化，写入后会在下次唤醒时自动注入提示词，无需每轮手动翻查。四种类别各司其职，不要混用：

| 类别 | 用途 | 存活时间 |
| --- | --- | --- |
| `note` | 说过的要紧话、答应过的事、重要日期 | 永久 |
| `activeTopic` | 当前正在聊的话题 | 24 小时 |
| `pendingThought` | 想说但暂时没说出口的话 | 2 小时 |
| `memberImpression` | 对某人的印象与称呼习惯 | 长期 |

- **工具**：`qq_memory_append` / `qq_memory_query` / `qq_memory_remove` / `qq_memory_clear`

### 3. 随机唤醒（`reserved2` 二代仿真）

整套体验的灵魂：**不是每条消息都机械回复，而是由模型自己决定何时潜水、何时插话**。

核心参数位于 `config.example.json` 的 `socialV2`：

- `proactive`：主动查岗规则（`idleThresholdMs` 控制最少安静多久才考虑，`probability` 控制抽中概率）
- `wake`：沉睡与观察规则（`preSleepWaitMs` 为入睡前的静默观察窗口）
- `context`：每次唤醒注入的消息条数与字数上限——**这是最直接影响花费的开关**，示例值已比较克制
- **工具**：`qq_set_wake_config`（设定下次唤醒条件）、`qq_wait_for_messages`（等待消息 / 睡前观察）

桥接内置唤醒优先级（数值越高越优先；合并窗口内命中多项时只唤醒一次，取最高优先级）：

| 触发原因 | 优先级 | 触发原因 | 优先级 |
| --- | --- | --- | --- |
| 私聊 | 100 | 关键词 | 60 |
| 主人在群里说话 | 95 | 任何消息 | 50 |
| 被 `@` | 90 | 回复检查 | 40 |
| 被提问 | 80 | 超时 | 30 |
| 指定的人说话 | 75 | 主动查岗 | 20 |
| 被叫名字 | 70 | | |

---

## 迁移与排坑笔记

- **不要写进 UTF-8 BOM**：Windows PowerShell 5.1 的 `Set-Content -Encoding UTF8` 会自动带 BOM，可能导致 `config.json` 或协议端 JSON 解析报错。用脚本写配置时请显式使用无 BOM UTF-8（如 `[System.Text.UTF8Encoding]::new($false)` 或 Node.js `fs.writeFileSync`）。
- **HTTP 与 WS 共用同一个令牌**：NapCatQQ 允许 `httpServers` 和 `websocketServers` 配置相同 `token`，填入 `config.json` 的 `snowluma.accessToken` 即可，不会像旧版 SnowLuma 那样出现 HTTP/WS 双令牌不一致导致反复 1006 重连。
- **DSH 端口动态变化**：DSH 进程往往会同时监听多个本地端口，不要盲目取最小端口号；可通过探测 `GET http://127.0.0.1:<port>/api/auth/session` 是否返回 `401`（或 `200`）来准确识别真实 Web API 端口。
- **上游 `qq-bridge` 可选兼容修补**：
  - **收藏表情同步**：上游默认调用 SnowLuma 专属的 `fetch_custom_face_detail`；在 NapCatQQ 下可在 `src/bridge.js` 中捕获失败并自动回退到标准 `fetch_custom_face`。
  - **配置自发现**：如需 `src/snowluma-conn.js` 支持读取 NapCatQQ 配置目录，可在 `readOneBotTokens()` 中同时解析 `onebot11*.json`（读取 `network.httpServers` / `network.websocketServers` 与 `token`）。

---

## 脱敏清单与安全红线

### 部署前必须替换的字段

| 字段 | 说明 |
| --- | --- |
| `ownerQQ` | 你的 QQ 号 |
| `allow.private` / `allow.groups` | 允许交互的 QQ 号与群号 |
| `snowluma.accessToken` / `onebot11.json` 的 `token` | OneBot 鉴权令牌（两端保持一致） |
| `snowluma.homeDir` / `launcherPath` | 本地 NapCatQQ 目录（可选） |
| `dsh.baseUrl` | 当前运行的 DSH Web API 地址 |
| `dsh.authToken` | 本地走 DSH 离线签名 Cookie 鉴权，通常留空即可 |
| `webSearch.apiKey` | 需要联网搜索时填写，不用留空 |

> [!WARNING]
> **切勿将真实配置提交到公开仓库**：`config.json`、`onebot11.json`、`onebot11_*.json`、`webui.json`、`napcat_*.json`、`state/` 以及填好个人信息的 `roles/*.md` 均包含敏感凭据或隐私，提交前请务必做一次全文关键词自查。

### 使用红线

- 不打包、不再分发 NapCatQQ / SnowLuma 的源码或二进制，仅通过标准 OneBot v11 协议通信。
- 仅限单租户自托管，不做 SaaS、不代装机。
- 非官方协议接入 QQ **可能违反平台服务条款并导致账号受限**，请务必使用小号并自行承担风险。
- 模型会读取白名单群内的全部消息（包括未与机器人对话的群友），入群前请先告知群成员。
- 若启用黑话自动研究（`slang.autoResearch`），提取的新词会发往搜索后端；介意的话请在群配置中关闭。

---

## 花费提醒

> [!TIP]
> 这套系统的主要开销不在「回复写了多少字」，而在**每次开口前重发整段历史上下文**。
>
> 实测经验：一个长期不重置的会话跑到几百步后，单次输入可能达到 20 万 tokens 量级；而短会话同等内容往往只需几万 tokens。控制账单最有效的三招：**定期重置会话**、**收紧 `role.maxInjectChars` 与 `socialV2.context` 上限**、**在角色卡里约束每轮少调工具**。

---

## 归属与许可

- **桥接本体**：`qq-bridge`，作者 **Derpyu520 与 QSH 贡献者**（MIT），本仓库不重复分发其代码。
- **协议端**：NapCatQQ 为独立第三方 OneBot v11 项目，本仓库不打包、不分发。
- **本仓库**：所有文档、模板与脱敏配置示例以 [MIT License](LICENSE) 发布，欢迎自用与二次修改。

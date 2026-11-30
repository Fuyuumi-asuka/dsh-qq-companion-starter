# qq-bridge 部署配置包（DSH + QQ）

把 QQ 接到 [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) 上，让模型以固定人格驻留在私聊和群里。

**本仓库不是桥接本体的源码仓库**，只放三样东西：

1. 角色卡模板（空骨架，人格自己填）
2. 脱敏的配置示例
3. 三个模块的落地说明：**每日日记 / 小本本 / 随机唤醒**

源码请去上游：[Derpyu520/qq-bridge](https://github.com/Derpyu520/qq-bridge)（MIT）。

---

## 归属

- 桥接本体：`qq-bridge`，作者 **Derpyu520 与 QSH 贡献者**，MIT 许可，本仓库不重复分发其代码
- SnowLuma：独立第三方项目，源码可见但**非商业许可**，本仓库不包含、不分发其源码或二进制
- 本仓库的文档、模板、配置示例：同样以 MIT 发布

---

## 三个模块

桥接功能很多：表情包、语音、拍一拍、空间、黑话学习、合并转发…… 全开的话每轮上下文很肥，token 账单会失控。

建议先只开这三块，跑顺了再按需加。

### 一、每日日记

让模型每天自己写一段，落在你自己的 Markdown 文件里。用途不是记录流水账，是给它一个**低成本的自我延续**——第二天读得到昨天在算什么。

工具：`qq_write_diary`

要配的：

- 日记目录（桥接侧配置，按月份分文件）
- 每天的时间点（定时任务里催一下，「今天还没写」就唤醒）
- 篇幅（几十字就够，写多了也进上下文）

### 二、小本本

长期记忆，跨会话不丢。四种用途别混：

| 类别 | 用途 | 存活时间 |
|---|---|---|
| `note` | 说过的要紧话、答应的事、重要日期 | 永久 |
| `activeTopic` | 正在聊的话题 | 24 小时 |
| `pendingThought` | 想说但没说出口的话 | 2 小时 |
| `memberImpression` | 对某人的印象 | 长期 |

工具：`qq_memory_append` / `qq_memory_query` / `qq_memory_remove` / `qq_memory_clear`

写入的记忆会在下一次唤醒时自动出现在提示里，不用每轮手动翻。

### 三、随机唤醒

这是整套的灵魂：**不是每条消息都回，而是自己判断该不该醒**。

配置在 `config.example.json` 的 `socialV2`：

- `proactive` —— 主动查岗。`probability` 是每次检查醒不醒的概率，`idleThresholdMs` 是最少安静多久才考虑
- `wake` —— 沉睡规则。`preSleepWaitMs` 是沉睡前必须完成的静默观察时长
- `context` —— 每次唤醒注入多少上下文。**这里最影响花费**，默认给的数已经很克制

模型侧的工具是 `qq_set_wake_config`（设下次唤醒条件）和 `qq_wait_for_messages`（等消息 / 沉睡前观察）。

桥接内置唤醒优先级，数值越大越优先：

| 原因 | 优先级 |
|---|---|
| 私聊 | 100 |
| 主人在群里说话 | 95 |
| 被 @ | 90 |
| 被提问 | 80 |
| 指定的人说话 | 75 |
| 被叫名字 | 70 |
| 关键词 | 60 |
| 任何消息 | 50 |
| 回复检查 | 40 |
| 超时 | 30 |
| 主动查岗 | 20 |

同一会话在合并窗口里收到多个原因只会唤醒一次，取最高那个。

---

## 部署

1. **SnowLuma** 登录 QQ，开 OneBot HTTP 3000 / WebSocket 3001。注意注入脚本必须在 QQ 登录**之前**生效，否则网关一直停在「等待登录」
2. **DSH** 起一个 profile，把 `qq-chat-v2` 这类 agent preset 装进去（preset 决定模型拿得到哪些工具，装不上就拒绝建会话，宁可不建也不退回默认 preset）
3. **qq-bridge**：`git clone` 上游仓库，`npm install`，把 `config.example.json` 复制成 `config.json` 填好
4. **白名单**：`allow.private` 填允许的 QQ，`allow.groups` 填群号。**留空且 `allowAllWhenEmpty: false` 时什么都不处理**，这是故意的
5. **角色卡**：把 `角色卡模板.md` 复制成 `roles/你的名字.md`，填完在 config 里选它

跑起来之后，控制台在 `consolePort`（默认 3100）。

---

## 脱敏说明

`config.example.json` 里这些必须换成自己的：

| 字段 | 填什么 |
|---|---|
| `ownerQQ` | 你的 QQ |
| `allow.private` / `allow.groups` | 白名单 |
| `snowluma.accessToken` | OneBot **WebSocket** 的 token（HTTP 那个不一样） |
| `snowluma.homeDir` / `launcherPath` | SnowLuma 装在哪 |
| `dsh.baseUrl` | DSH 实际端口（**每次启动都会变**） |
| `dsh.authToken` | 本地跑可以留空 |
| `webSearch.apiKey` | 要用联网搜索再填，不用留空 |

**不要**把填好的 `config.json`、`state/`、`roles/` 里的真实角色卡提交到公开仓库。上游仓库的 `.gitignore` 已经挡了 `config.json`、`state/`、`*.bak`、`*.log`，但角色卡目录默认是跟踪的——自己开仓库的话记得再检查一遍。

---

## 红线

- 不把 SnowLuma 的源码或二进制打包分发，只通过 OneBot v11 协议通信
- 不做 SaaS、不代装机。单租户自托管
- 非官方协议接入 QQ **可能违反平台条款并导致账号受限**，风险自负
- 模型会看到群里的每一句话，包括旁观者。开群之前先告知成员
- 黑话学习默认会把群聊里提取的新词当搜索关键词发出去。在意就在群里关掉

---

## 花费提醒

这套东西的钱不在「写多少字」，在「每次开口前把整段历史读一遍」。

经验值：一个不重置的会话跑到几百步以后，单次输入能到二十万 tokens 量级；同样内容在短会话里只要几万。

想省就从三处下手：定期重开会话、砍 `role.maxInjectChars` 和 `context` 那几个上限、一次唤醒少调工具。

---

## 许可

MIT。文档和模板随便用，改完不用告诉我。

# OpenClaw：自托管 Personal Agent Runtime

## 一句话定位

**OpenClaw 不是某个模型的聊天 Bot，而是运行在用户自己设备上的长期 Agent Runtime。**

用户可以从 WhatsApp、Telegram、Slack、iMessage、CLI 或 Control UI 发出请求；OpenClaw 的 Gateway 统一管理会话、记忆、工具、设备和调度。模型只是其中可替换的“决策模块”。

> 模型决定当前怎么做；Gateway 负责让它能长期、稳定、安全地做下去。

---

## 整体架构

```text
WhatsApp / Telegram / Slack / CLI / Control UI
                        ↓
              OpenClaw Gateway（长期运行）
 ┌──────────────────────┼────────────────────────┐
 │ 会话与队列            │ Agent Loop              │
 │ 记忆与状态            │ Model + Skill + Tool    │
 │ 调度与权限            │ Node 设备能力           │
 └──────────────────────┴────────────────────────┘
                        ↓
           本机文件、浏览器、日历、消息、手机等能力
```

它最有价值的地方不是“接了很多聊天软件”，而是把 Agent 的**状态和能力所有权**收回到 Gateway：入口换了、模型换了、设备换了，任务仍在同一个 Runtime 里。

---

## 四个关键技术点

### 1. Gateway 是控制平面

Gateway 统一持有聊天渠道连接、会话状态和权限入口，而不是让每个客户端直连模型。

- 同一个消息账号不会被多个程序争抢登录态；
- 客户端、Agent、设备先经过鉴权和配对；
- WebSocket 请求、响应和事件受 Schema 约束；
- 有副作用的调用使用幂等键，网络重试不应重复发消息或启动任务；
- 实时事件用于展示进度，持久状态才是最终真相。

这就是一个典型 Runtime 思路：**前端只是入口，Gateway 才是 Agent 的大脑和状态中心。**

### 2. 把用户插话当作并发控制

Agent 正在查资料时，用户可能补充限制、要求改方向，甚至直接叫停。OpenClaw 把这些情况明确成会话语义：

| 模式 | 含义 |
| --- | --- |
| `steer` | 在安全的模型决策边界注入补充信息 |
| `followup` | 当前任务结束后，再执行新请求 |
| `collect` | 合并短时间内连续补充的消息 |
| `interrupt` | 中断当前任务，优先处理最新请求 |

另一个关键点是**一个物理会话一次只允许一个 writer**。旧任务即使晚回来，也不能覆盖新任务已经写入的会话状态。

> 聊天体验背后，本质上是长任务的状态一致性和并发控制。

### 3. Memory、Skill 和权限是三层不同的东西

```text
Memory：用户偏好、长期事实、当天过程记录
Skill： 模型知道何时、怎样调用一类能力
Policy：模型实际上有没有权限调用这项能力
```

OpenClaw 的记忆默认是可读可改的 Markdown 分层文件：`USER.md` 放稳定偏好，`MEMORY.md` 放长期结论，每日记录按需检索。它可以使用语义检索和关键词检索，但不会把所有历史都塞进 Prompt。

Skill 则更像给模型看的操作说明。一个邮件 Skill 能教模型“如何查邮件”，但不等于模型因此拿到了读取所有邮件或执行 Shell 的权限。真正的边界仍要靠 Tool allowlist、sandbox、操作系统隔离和资源级凭据。

### 4. Node 与 Scheduler 让 Agent 跨设备、跨时间存在

手机、电脑或 headless 设备以 Node 身份连接 Gateway，并声明自己有哪些能力，例如屏幕、相机、位置或通知。Gateway 负责编排，设备能力仍属于具体设备，需要单独配对和撤销。

持续运行也不是让 LLM 在后台不停思考。Scheduler 用定时或事件唤醒任务，并把到期时间持久化：重启后可以恢复，机器休眠后不会无限补跑，周期任务也要避免彼此重叠。

> 主动 Agent 的底座是事件、状态和调度，不是一个永远 `while(true)` 的模型循环。

---

## 用一次请求串起来

用户从 Telegram 发来：

> “帮我汇总今天待办；如果下午有面试，提前一小时提醒我。”

```text
Telegram 消息 → Gateway 校验身份与渠道权限
              → 会话队列决定立即执行还是合并后续消息
              → Agent 读取 USER.md / MEMORY.md 和可用 Skill
              → 读取日历、待办等已授权工具
              → Runtime 检查创建提醒是否需要确认、是否会重复
              → Scheduler 持久化提醒，时间到再唤醒
              → Gateway 回传结果到 Telegram
```

模型只负责中间的理解和工具选择；身份、并发、状态、权限、调度和消息投递都不该由模型“凭感觉”处理。

---

## 它的定位和边界

OpenClaw 的优势是本地优先和可控：用户能决定模型、文件、工具和部署位置。代价是用户也要承担配置、凭据、插件供应链和主机安全责任。

一个 Gateway 只适合一个信任边界：可以是一个人，或互相信任的小团队；不适合互不信任的陌生人共用同一个 Gateway、凭据和主机权限。

---

## 40 秒复述

> OpenClaw 可以看成自托管的 Personal Agent Runtime，不是单纯的聊天 Bot。它把多个聊天入口、CLI 和设备都接到一个长期运行的 Gateway，由 Gateway 管会话、记忆、工具权限和调度，模型只是可替换的决策模块。它最亮眼的地方是把用户插话做成 steer、followup、collect、interrupt 等明确并发语义，并保证一个会话只有单 writer；同时把 Memory、Skill 和权限拆开——Skill 解决模型会不会做，Tool policy 才决定模型能不能做。它说明 Personal Agent 真正难的是长期状态、并发和安全边界，而不是接一个大模型。

---

## 参考资料

- [OpenClaw GitHub 仓库](https://github.com/openclaw/openclaw)
- [Gateway architecture](https://docs.openclaw.ai/concepts/architecture)
- [Command queue](https://docs.openclaw.ai/concepts/queue)
- [Memory overview](https://docs.openclaw.ai/concepts/memory)
- [Skills](https://docs.openclaw.ai/tools/skills)
- [Security](https://docs.openclaw.ai/gateway/security)

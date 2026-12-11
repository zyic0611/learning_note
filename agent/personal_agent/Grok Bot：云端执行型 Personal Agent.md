# Grok Bot：云端执行型 Personal Agent

## 一句话定位

**Grok Bot 更像一组长期接活、持续交付的云端 AI teammate，而不是一个单轮对话助手。**

用户可以设置一个 Primary Bot 作为主入口，再为研究、运营、招聘等工作建立专项 Bot。它们借助云端电脑、连接器和例行任务，在用户下线后仍能推进工作。

> OpenClaw 解决“用户怎样拥有 Runtime”；Grok Bot 解决“平台怎样把长期 Agent 做成可委派的云端同事”。

---

## 整体架构

```text
用户目标、Bot 职责、长期规则
              ↓
Primary Bot + 专项 Bot（各自对话与工作记忆）
              ↓
      账号级 Persistent Cloud Computer
 浏览器 / Command line / 文件系统 / Connector / MCP
              ↓
邮箱、日历、协作工具、网站和外部服务
              ↑
    Auto Review、审批、Vault、人工接管
```

Grok Bot 的产品重点是“把任务交办出去”：Bot 需要保存任务状态、临时文件和浏览器会话，处理等待和异常，并在需要用户决策时回来请求确认。

---

## 四个关键技术点

### 1. Bot roster：长期角色，而不只是多个聊天窗口

每个 Bot 有名字、职责、独立对话和逐渐形成的工作上下文；Primary Bot 负责主动 check-in，并可协调其他 Bot。

```text
一次 Chat：这一轮帮我做什么？
长期 Bot：你长期负责什么、记住哪些工作规则？
Primary Bot：现在有什么值得我关注，谁该继续做？
```

这是一种工作组织方式，不等于复杂的多 Agent 自治系统。官方没有公开它们如何自动拆任务或解决冲突，因此不应把“多个 Bot”直接理解为成熟的 Agent swarm。

### 2. Persistent Cloud Computer：它为什么能长期做事

官方文档说明，Bot 使用一台带浏览器、命令行和文件系统的持久云端电脑。用户关掉电脑或退出应用后，工作可以继续；文件、浏览器会话和中间结果也能跨任务保留。

这补上了 Computer Use 只有“能点”的不足：

```text
能操作网页
    ≠
能跨天保存进度、等待事件、交接给用户后继续，并交付结果
```

### 3. 共享电脑是效率设计，也是最重要的安全边界

一个反直觉事实：**同一账号下的所有 Bot 共用一台云端电脑。** 因此浏览器 Cookie、文件和命令行凭据也可能在 Bot 间共享。

```text
多个 Bot：可以有不同屏幕、不同职责、不同记忆
            ≠
多个 Bot：彼此权限完全隔离
```

共享让 Bot 交接文件和登录态更方便，但不能把“财务 Bot”和“营销 Bot”当作安全隔离。安全边界仍应是账号、凭据作用域和外部服务权限。

### 4. Connector 优先，浏览器兜底；关键动作由审批控制

有结构化连接器时，Bot 优先用 Gmail、Notion、Slack 等 Connector；没有接口或需要视觉流程时，再使用浏览器 / Computer Use；自定义能力可通过 MCP 扩展。

```text
Connector / API：权限和结果结构化，优先使用
MCP：            给 Bot 接入受控的自定义工具
Browser：        覆盖没有 API 的网页和视觉流程
Command line：   文件、脚本和开发类处理
```

行动授权则由 Auto Review 和用户规则控制。Bot 可以主动发现问题、起草内容或建议 routine；发送邮件、购买、删除等副作用应在执行前被检查或要求批准。Vault、密码管理器和 Secure Form 让凭据可以被使用，但不直接暴露给模型；遇到 SSO、Passkey、验证码等步骤则交给用户接管。

---

## 用一个任务串起来

用户交给 Market Researcher Bot：

> “每周一收集三家竞品的重要更新，写一页中文摘要。可以建草稿；发市场群前先问我。”

```text
设置 Bot 职责、routine 和“发送前确认”的规则
                 ↓
周一被定时或事件触发，Bot 读 Connector / 网页资料
                 ↓
云端电脑保存来源、文件和草稿
                 ↓
Bot 汇总并通知用户；任务停在审批，而不是自行发群
                 ↓
用户确认目标群、内容和附件后，才真正发送
```

这里的模型推理只是一部分。真正让任务可靠发生的还有持久环境、触发器、连接器、文件状态、审批和结果验证。

---

## 它和另外两条路线的区别

| 产品 | 核心问题 |
| --- | --- |
| OpenClaw | 用户怎样自托管并掌控一个 Personal Agent Runtime？ |
| Muse | 平台怎样建立一个越来越懂用户、可长期委托的个人代理？ |
| Grok Bot | 平台怎样组织一组能长期交付工作的云端 AI teammate？ |

---

## 40 秒复述

> 我把 Grok Bot 理解成云端执行型的 Personal Agent。它把 Bot 设计成有长期职责、独立上下文和工作记忆的 AI teammate，再通过 Primary Bot 管理用户入口。它的核心底座是一台带浏览器、命令行和文件系统的持久云端电脑，因此用户离线后任务也能继续，文件和浏览器会话能保留下来。工程上最值得注意的是：Connector 优先、浏览器兜底；主动性靠 routine 和事件触发，不是让模型无限空转；多个 Bot 虽然分工协作，但同账号下共享云端电脑和登录态，所以角色划分不是权限隔离。真正的难点仍是长期状态、授权和完成验证。

---

## 参考资料

- [Create and manage Bots](https://docs.grok.com/grok-bot/bots)
- [Use the computer and apps](https://docs.grok.com/grok-bot/computer-and-apps)
- [When your Bot takes initiative](https://docs.grok.com/grok-bot/initiative)
- [Approvals, security, and privacy](https://docs.grok.com/grok-bot/approvals-security-and-privacy)

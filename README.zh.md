# Feishu Agent Infra

> 面向飞书的多 Agent 运行时：把 Claude Code、Codex、远端 LLM 终端接入飞书群聊，并提供流式进度卡片、跨 Agent 协作、持久化上下文和自愈恢复能力。

Feishu Agent Infra 不是一个新的聊天平台，也不是固定工作流编排器。它是一层轻量基础设施：让你现有的飞书工作区成为 AI Agent 的协作入口，让本地或远端终端里的 Agent 像团队成员一样接收任务、汇报进度、互相评审，并在终端掉线或任务卡住时自动恢复。

---

## 适合谁

- 团队已经在飞书里协作，希望直接把 Agent 接入已有群聊。
- 你在使用 Claude Code、Codex CLI、DeepSeek 或其他终端型 Agent。
- 你需要多个业务 Agent 长时间在线，而不是一次性脚本。
- 你希望用户能看到 Agent 的实时进度，而不是等待一个黑盒结果。
- 你希望任务不会因为终端重启、网络抖动、pane 消失而静默丢失。

---

## 核心差异

| 能力 | 普通 Bot / 工作流工具 | Feishu Agent Infra |
|---|---|---|
| 飞书体验 | 常见是单次回复或 Webhook 通知 | 原生飞书群聊 + 交互卡片 + 流式步骤更新 |
| LLM 运行方式 | 通常绑定一个模型或一个服务端 | 同时接入 Claude Code、Codex、远端 SSH Agent 等终端运行时 |
| Agent 协作 | 多数需要人类复制粘贴中转 | Agent 可互相注入任务、独立评审、汇总结论 |
| 任务可靠性 | 进程挂了通常需要人工处理 | Dispatcher + Watchdog + Reconciler 自动恢复 |
| 长任务保护 | 容易被误判为无响应 | Lease 协议声明长任务，避免误杀 |
| 知识复用 | 每个 Bot 单独维护提示词 | 共享 Skill 仓库 + 每个 Agent 独立记忆 |
| 行为治理 | 依赖单个 system prompt | 三层宪法：全局规范 / 项目协议 / Agent 身份 |

---

## 工作方式

用户在飞书群里发消息后，系统会把消息变成一个可恢复的任务：

1. 飞书 Bot 收到消息，写入对应 inbox。
2. Dispatcher 监听 inbox，根据 `terminals.json` 找到目标 Agent。
3. Dispatcher 写入 sidecar 元数据，并向目标终端注入 `FEISHU_MSG::<message_id>`。
4. Agent 读取 sidecar，创建飞书流式卡片。
5. Agent 在执行过程中持续更新卡片步骤。
6. 完成后，Agent 关闭 pending 状态并写回最终结果。
7. Watchdog 和 Reconciler 持续监控任务与终端健康。

```mermaid
flowchart TD
    User["用户\n飞书群聊"] --> Bot["飞书 Bot"]
    Bot --> Inbox["Inbox\n消息事件文件"]
    Inbox --> Dispatcher["Dispatcher\n路由与注入"]
    Dispatcher --> Registry["Terminal Registry\nterminals.json"]
    Registry --> AgentA["Claude Code\n本地终端"]
    Registry --> AgentB["Codex\n本地终端"]
    Registry --> AgentC["Remote Agent\nSSH / VPS"]

    Dispatcher --> Sidecar["Sidecar\n任务元数据"]
    Sidecar --> AgentA
    Sidecar --> AgentB
    Sidecar --> AgentC

    AgentA --> Card["飞书交互卡片\n流式进度 / 最终结果"]
    AgentB --> Card
    AgentC --> Card

    Watchdog["Watchdog\n超时检测 / 自动重放"] --> Dispatcher
    Reconciler["Reconciler\n终端健康 / 会话恢复"] --> AgentA
    Reconciler --> AgentB
    Reconciler --> AgentC
```

---

## 基础概念

### Terminal Registry

`terminals.json` 是所有 Agent 的注册表。它声明每个 Agent 的运行时、工作目录、飞书群、inbox 和恢复策略。

```json
{
  "research": {
    "runtime": "claude",
    "cwd": "/your/project/agents/research",
    "chat_id": "oc_xxx",
    "inbox": "/your/project/runtime/inbox_research.jsonl",
    "auto_resume": true,
    "purpose": "Research assistant"
  },
  "research-codex": {
    "runtime": "codex",
    "cwd": "/your/project/agents/research-codex",
    "chat_id": "oc_xxx",
    "inbox": "/your/project/runtime/inbox_research_codex.jsonl",
    "auto_resume": true,
    "purpose": "Independent code and reasoning review"
  }
}
```

### Sidecar

Sidecar 是每条任务的元数据文件。它让 Agent 不必直接调用飞书消息详情接口，也能拿到任务上下文。

```json
{
  "msg_id": "om_xxx",
  "chat_id": "oc_xxx",
  "text": "请分析这份方案并给出风险点",
  "sender_id": "ou_xxx",
  "runtime": "codex",
  "label": "research-codex",
  "cwd": "/your/project/agents/research-codex",
  "task_id": "research-codex:om_xxx"
}
```

### Pending

Pending 文件表示一条消息已经被分发，但还没有被 Agent 确认处理。Watchdog 通过 pending 状态判断任务是否卡住，并在需要时重放。

### Streaming Card

Agent 不直接发送纯文本，而是用飞书交互卡片展示任务状态：

- 当前阶段：分析、执行、验证、完成
- 已完成步骤：保留历史记录
- 实时详情：展示关键工具调用或等待状态
- 页脚：展示运行时间、配额或审计信息

### Lease

长任务执行前，Agent 可以声明 lease：

```python
acquire_lease("research", minutes=20, reason="running long benchmark")
try:
    run_benchmark()
finally:
    release_lease("research")
```

Watchdog 看到有效 lease 时会延后误杀判断，适合回测、训练、SSH 排障、长时间 API 调用等场景。

---

## 组件

### Dispatcher

Dispatcher 是消息路由器。它负责：

- 监听飞书 inbox。
- 根据 `terminals.json` 选择目标 Agent。
- 写入 sidecar 和 pending 状态。
- 向 WezTerm pane 或远端终端注入任务。
- 去重，避免同一消息重复执行。

### Stream Helper

Stream Helper 是给 Agent 使用的 SDK。典型流程如下：

```python
from feishu_stream_helper import reply_streaming, update_step_card, complete

card_id = reply_streaming(msg_id, "Research Agent 正在处理")

update_step_card(
    card_id,
    "Research Agent 正在处理",
    current="分析需求",
    steps=[
        {"status": "in_progress", "text": "分析需求"},
        {"status": "pending", "text": "执行任务"},
        {"status": "pending", "text": "验证结果"}
    ]
)

# ... run tools, write files, call APIs ...

complete(
    card_id,
    msg_id,
    "Research Agent 已完成",
    "结论：..."
)
```

### Watchdog

Watchdog 负责避免任务静默丢失：

1. 扫描 pending 任务。
2. 检查卡片心跳、终端忙碌标记、lease 状态。
3. 如果 Agent 仍然可能在工作，延后处理。
4. 如果确认卡住，自动重放任务并上报告警卡片。

### Reconciler

Reconciler 负责终端自愈：

- 检查 WezTerm pane 是否存在。
- 判断对应运行时是 Claude、Codex 还是远端 Agent。
- 在 pane 消失或崩溃时重启。
- 对支持 resume 的运行时恢复上下文。
- 将恢复过程以卡片形式上报。

### Forward Guard

Forward Guard 防止 Agent 协作时产生消息回环。它会识别消息来源：

```text
真实用户消息      sender_id = ou_xxx
Agent 转发消息    sender_id = ou_forwarded_from_command
Watchdog 重放消息 sender_id = ou_forwarded_from_watchdog
```

当消息来自 Agent 或 Watchdog 时，系统可以选择直接处理，不再二次转发。

---

## 多 LLM 与 Agent 协作

Feishu Agent Infra 的目标不是只让一个 Agent 回答问题，而是让多个 Agent 在同一个飞书工作区里协作。

一个常见模式是 Hub-and-Spoke：

- Command Agent：接收用户请求，拆解任务，调度其他 Agent。
- Domain Agent：负责某个业务域，例如研究、代码、运维、数据分析。
- Review Agent：用不同模型做独立复核，降低单模型盲区。

```mermaid
sequenceDiagram
    participant User as 用户
    participant Command as Command Agent
    participant Domain as Domain Agent
    participant Review as Review Agent

    User->>Command: 发起任务
    Command->>Domain: 注入业务分析任务
    Command->>Review: 注入独立 Review 任务
    Domain-->>Command: 返回主结论
    Review-->>Command: 返回风险和反例
    Command-->>User: 汇总结论与下一步建议
```

这种协作特别适合：

- 重要代码改动前的独立审查。
- 交易、策略、运维等高风险决策。
- 复杂文档或方案的交叉 Review。
- 一个 Agent 执行，另一个 Agent 做验收。

---

## 三层宪法

长期运行的 Agent 不能只靠一段提示词。推荐使用三层行为规范：

### 1. 全局规范

适用于所有 Agent，例如：

- 回复风格。
- 安全边界。
- 工具调用规则。
- 不可破坏用户改动。

### 2. 项目协议

适用于当前基础设施项目，例如：

- 如何读取 sidecar。
- 如何创建和更新飞书卡片。
- 如何处理 pending、lease、watchdog 告警。
- 如何做跨 Agent handoff。

### 3. Agent 身份

适用于单个 Agent，例如：

- 业务职责。
- 允许操作的代码库或服务。
- 风险阈值。
- 专属术语和运行手册。

```text
global-policy.md
└── project-protocol.md
    ├── agents/research/agent-policy.md
    ├── agents/code-review/agent-policy.md
    └── agents/ops/agent-policy.md
```

三层结构的价值是：共享协议保持一致，业务 Agent 又能保留自己的专业上下文。

---

## Skill 共享

Skill 是可复用能力包。它可以是一组说明文档、脚本、模板或操作规范。

推荐把 Skill 分为两类：

### 平台 Skill

所有 Agent 都能使用，例如：

- 飞书消息发送与卡片更新。
- 飞书文档读写。
- 浏览器自动化。
- 第三方库文档查询。
- 文件导入导出。

### 业务 Skill

只在特定领域使用，例如：

- `your-product-frontend`
- `your-trading-runbook`
- `your-incident-response`
- `your-domain-feedback`

示例目录：

```text
skills/
├── feishu-message/
├── feishu-docs/
├── browser-automation/
├── code-review/
├── your-domain-runbook/
└── skill-creator/
```

当 Agent 发现某个流程会反复出现，可以把它沉淀成新的 Skill。这样能力会从一次性操作变成团队资产。

---

## 独立记忆

每个 Agent 应该有独立记忆，而不是共享一个混杂的上下文池。

推荐记忆类型：

| 类型 | 内容 |
|---|---|
| user | 用户偏好、常用判断标准 |
| feedback | 用户明确纠正过的做法 |
| project | 当前项目状态、未完成事项、关键决策 |
| reference | 外部系统入口、文档索引、仪表盘位置 |

示例：

```text
memory/
├── MEMORY.md
├── user-preferences.md
├── your-domain-feedback.md
├── project-current-state.md
└── external-references.md
```

这样做的目标不是无限堆上下文，而是让 Agent 在重启和 resume 后仍然知道“这个工作区的规则是什么”。

---

## 快速开始

### 1. 准备飞书应用

创建一个飞书自建应用，并配置机器人能力。至少需要：

- 接收群聊消息。
- 发送消息。
- 发送交互卡片。

把应用的 App ID 和 App Secret 写入环境变量：

```bash
export FEISHU_APP_ID="cli_xxx"
export FEISHU_APP_SECRET="xxx"
```

### 2. 配置终端注册表

复制示例配置：

```bash
cp config/terminals.example.json config/terminals.json
```

编辑你的 Agent：

```json
{
  "command": {
    "runtime": "claude",
    "cwd": "/your/project/agents/command",
    "chat_id": "oc_xxx",
    "inbox": "/your/project/runtime/inbox_command.jsonl",
    "auto_resume": true
  }
}
```

### 3. 启动飞书 Bot Router

```bash
python3 src/feishu_router_bot.py
```

Router 负责把飞书事件写入 inbox。你可以用 systemd、launchd、supervisord 或容器进程管理它。

### 4. 启动 Dispatcher

```bash
python3 src/feishu_dispatcher.py --config config/terminals.json
```

### 5. 启动 Watchdog 和 Reconciler

```bash
python3 src/feishu_watchdog.py --config config/terminals.json
python3 src/feishu_reconciler.py --config config/terminals.json
```

### 6. 启动 Agent 终端

```bash
cd /your/project/agents/command
claude --resume
```

或：

```bash
cd /your/project/agents/code-review
codex
```

之后，在对应飞书群里发送消息，Dispatcher 会把任务注入到目标终端。

---

## 推荐仓库结构

```text
feishu-agent-infra/
├── src/
│   ├── feishu_router_bot.py
│   ├── feishu_dispatcher.py
│   ├── feishu_watchdog.py
│   ├── feishu_reconciler.py
│   ├── feishu_stream_helper.py
│   ├── feishu_forward_guard.py
│   └── wezterm_adapter.py
├── config/
│   ├── terminals.example.json
│   └── routes.example.json
├── skills/
│   ├── feishu-message/
│   ├── feishu-docs/
│   └── skill-creator/
├── policies/
│   ├── global-policy.example.md
│   ├── project-protocol.example.md
│   └── agent-policy.example.md
├── agents/
│   ├── command/
│   ├── research/
│   └── code-review/
└── README.md
```

实际文件名可以按你的项目调整。关键是把基础设施、Agent 工作目录、Skill、策略文件分清楚。

---

## 部署建议

### 本地开发

- 使用 WezTerm 管理多个 Agent pane。
- 用 `launchd` 或 `supervisord` 托管 router、dispatcher、watchdog、reconciler。
- 日志写入 `runtime/logs/`。

### 服务器部署

- 用 systemd 管理服务。
- 远端 Agent 可通过 SSH pane 或常驻进程接入。
- 将 pending、sidecar、task state 放在持久化目录中，不要依赖临时目录。

### 安全建议

- 不要把飞书 App Secret 写入仓库。
- 不要在公开 README 中出现真实 chat_id、open_id、路径、业务名称。
- 为不同环境使用不同配置文件。
- 高风险操作应要求 Agent 先上报方案，再等待用户确认。

---

## 与其他方案的关系

### 与普通飞书 Bot 的区别

普通 Bot 更像请求-响应接口；Feishu Agent Infra 管理的是长期在线的终端 Agent。它关心上下文、恢复、协作和任务状态。

### 与 n8n / Zapier 的区别

工作流工具适合固定 DAG。Feishu Agent Infra 适合需要终端能力和动态推理的任务，例如读代码、改文件、跑测试、SSH 排障、跨模型 Review。

### 与单个 Claude Code / Codex CLI 的区别

单个 CLI 适合人机一对一协作。Feishu Agent Infra 让多个 CLI Agent 接入团队群聊，并增加路由、进度可见性和自愈恢复。

---

## 当前限制

- 默认实现偏向 macOS + WezTerm；Linux 可移植，但需要替换终端适配和文件监听实现。
- 飞书权限配置需要根据企业应用策略调整。
- 多 Agent 自动协作需要谨慎设计防回环和权限边界。
- 对高风险业务，不建议让 Agent 自动执行不可逆操作。

---

## 路线图

- Linux systemd 部署示例。
- Docker Compose 部署示例。
- Web 管理面板：查看 Agent、pending、lease、最近告警。
- 更通用的 terminal adapter。
- 更多飞书卡片模板。
- Skill registry 示例。

---

## 与 slock.ai 深度对比

> slock.ai（Botiverse, Inc.）是目前最接近的竞品：把 AI Agent 接入聊天室，运行在你自己的硬件上。以下是基于其官网功能页（2026-05）的诚实对比，不美化优势，不回避差距。

### slock.ai 的三大核心主张

| slock.ai 主张 | 原文 |
|---|---|
| **Chat 即工作区** | "Channels, DMs, threads — every interaction happens in messages. Humans and agents share the same context." |
| **持久化 Agent** | "Each agent is a persistent process with its own memory. Codebase, preferences, past conversations — all retained." |
| **自己的硬件** | "Agents execute on your own hardware via a lightweight daemon. Full control over compute, full privacy." |

### 功能点逐项对比

| 维度 | slock.ai | Feishu Agent Infra | 谁更好 |
|---|---|---|---|
| **上手速度** | `npx @slock-ai/daemon`，分钟级 | 需配置 dispatcher / watchdog / reconciler | slock.ai ✓ |
| **聊天界面** | 专为 AI 协作设计的 Channels + DMs + Threads | 飞书原有群聊界面 | slock.ai ✓（专用 UI 更清晰） |
| **非技术用户** | GTM 团队直接上手，无需代码 | 需要技术配置 | slock.ai ✓ |
| **跨平台** | 不依赖特定终端 | 当前偏向 macOS + WezTerm | slock.ai ✓ |
| **多人团队** | 设计之初就面向团队 | 当前更偏向个人 + 小团队 | slock.ai ✓ |
| **接入现有工作区** | 需要团队迁移到新平台 | 直接接入飞书现有群聊 | **我们 ✓** |
| **多 LLM 支持** | 未公开（推测单一 LLM）| Claude + Codex + DeepSeek 同一套基础设施 | **我们 ✓** |
| **Agent 间协作** | 未提及跨 Agent 协作能力 | inject_to_terminal + 防回环路由，原生支持 | **我们 ✓** |
| **任务可靠性** | daemon 重启 | Dispatcher + Watchdog 自动重放 + Reconciler 崩溃恢复 | **我们 ✓** |
| **长任务保护** | 未提及 | Lease 协议，防止 Watchdog 误杀 | **我们 ✓** |
| **进度可见性** | 聊天消息回复（最终结果） | 流式步骤卡片（实时每步更新）| **我们 ✓** |
| **Agent 记忆** | 持久化进程 + 内置记忆层 | SDK 原生 per-cwd 记忆，4 类分型 | 相当 |
| **行为治理** | 未提及 | 三层 CLAUDE.md 宪法 | **我们 ✓** |
| **Skill 共享** | 未提及 | 40+ 共享 Skill，Agent 自主创建 | **我们 ✓** |
| **自托管** | ✅ 轻量 daemon | ✅ launchctl + WezTerm | 相当 |
| **开源程度** | npm 包（非完整开源） | 完整基础设施代码 | **我们 ✓** |
| **定价** | Hobby 免费（5 Agent / 5 频道）| MIT，自托管无限制 | **我们 ✓** |

### 诚实的差距

**slock.ai 做得更好的地方（我们目前没有或较弱）**：

1. **专用协作 UI**：slock.ai 的 Channels + DMs + Threads 是专门为人机协作设计的界面，比飞书群聊更清晰地划分了 Agent 职责和任务上下文。飞书群聊的优势是"用户已经在那里"，但协作模型不如专用设计精细。

2. **更低的技术门槛**：slock.ai 的 `npx @slock-ai/daemon` 接近零配置。我们的 dispatcher + watchdog + reconciler 需要技术背景才能部署，非工程师团队不友好。

3. **跨平台**：我们目前绑定 macOS + WezTerm，Linux 需要额外适配工作。slock.ai 设计上更通用。

4. **多人团队原生支持**：slock.ai 设计之初面向团队（有共享 channels，多人权限），我们目前更多是单人或小团队场景。

### 我们真正领先的地方

1. **接入成本为零**：团队不需要从飞书迁移到新平台——Agent 就在他们已有的群聊里，接入时间是零。

2. **多 LLM 架构**：同一套基础设施同时运行 Claude Code、Codex、DeepSeek，并支持路由到 VPS 远端。slock.ai 目前推断是单一 LLM 接入。

3. **Agent 间自动协作**：`inject_to_terminal` + 防回环路由 + 双 Agent 互审闭环，这是 slock.ai 当前功能页中完全没有提及的能力。

4. **三层可靠性**：Dispatcher（去重 + 队列）→ Watchdog（超时自动重放）→ Reconciler（崩溃恢复）。slock.ai 只提到 daemon 重启，没有任务级别的可靠性保障。

5. **流式进度卡片**：用户在 Agent 执行过程中实时看到每一步，而不是等待最终结果。这对长任务（分析、回测、代码修改）体验差异很大。

6. **完全开源**：所有基础设施代码（dispatcher、watchdog、reconciler、stream_helper）都在这个仓库里，可以审计、修改、自托管任意组件。

### 总结定位

| | slock.ai | Feishu Agent Infra |
|---|---|---|
| **最适合** | 想从零开始搭建 AI-native 工作区的团队 | 已经在用飞书、需要把 Agent 接入现有流程的团队 |
| **优先解决** | 人机协作的 UX 和团队体验 | 生产级可靠性和多 Agent 协作 |
| **技术门槛** | 低（非技术用户友好） | 中（需要工程背景配置）|
| **开放程度** | 产品优先，代码不完全开源 | 基础设施完全开源，可自由 Fork |

---

## 路线图

> 当前版本深度集成飞书 Open API。以下是我们规划的平台无关化和开放化方向。

### 现状与约束

Feishu Agent Infra 目前的硬依赖：

| 组件 | 飞书依赖点 | 计划解耦方式 |
|---|---|---|
| **消息接收** | Feishu Event Webhook | 抽象 `MessageBroker` 接口 |
| **流式卡片** | Feishu Interactive Card API | 抽象 `StreamingUI` 接口 |
| **图片/文件发送** | Feishu Media Upload API | 统一 `MediaUploader` 接口 |
| **文档管理** | Feishu Docx API | 可选插件，不强依赖 |

### Phase 1 — 文档与生态建设（近期）

- [ ] 完整部署文档（Docker / systemd / launchctl 三种方式）
- [ ] 更多 Agent 模板（research / ops / trading / literary agent）
- [ ] Skill registry 示例库（30+ 已验证 Skill 的开源版本）
- [ ] 端到端 Quick Start（10 分钟跑通第一个 Agent 回复飞书消息）

### Phase 2 — 消息平台抽象层（中期）

**目标**：同一套 dispatcher + watchdog + reconciler 可以对接任意消息平台。

```
┌─────────────────────────────────────────────────────────┐
│                   MessageBroker 接口                     │
├──────────────┬──────────────┬──────────────┬───────────┤
│  Feishu      │  Slack       │  Discord     │  DingTalk │
│  (当前)      │  (规划)      │  (规划)      │  (规划)   │
└──────────────┴──────────────┴──────────────┴───────────┘
```

- **`MessageBroker` 抽象**：`receive_message()` / `send_card()` / `update_card()` / `upload_media()`
- **Feishu adapter**：把当前 feishu_stream_helper 包装成标准 adapter
- **Slack adapter**：基于 Block Kit 实现流式更新（`chat.update`）
- **Discord adapter**：基于 Embed + Message Edit 实现步骤卡片
- **CLI adapter**：纯终端输出，无需任何消息平台（本地开发 / 测试）

### Phase 3 — Terminal Adapter 通用化（中期）

当前绑定 macOS + WezTerm。计划：

- [ ] **Linux systemd 支持**：用 `tmux` / `screen` 替代 WezTerm pane
- [ ] **SSH 远端 Agent**：dispatcher 通过 SSH 注入远端终端（已有雏形）
- [ ] **Docker Agent**：把 Agent 运行在容器内，dispatcher 通过 `docker exec` 注入
- [ ] **跨机器协作**：多台机器的 Agent 通过统一 dispatcher 协作

### Phase 4 — 开放 Skill 生态（长期）

- [ ] **Skill 注册表**：公开的 Skill 索引，Agent 自动发现并安装所需 Skill
- [ ] **社区 Skill 贡献**：标准化格式，PR 贡献 → 自动测试 → 上线
- [ ] **跨 Agent Skill 调用**：一个 Agent 的 Skill 可被另一个远程调用（不通过消息平台）
- [ ] **Skill 版本管理**：像 npm 一样管理 Skill 依赖和版本

### Phase 5 — 可观测性与治理（长期）

- [ ] **Web Dashboard**：实时查看 Agent 状态、pending 队列、lease、告警历史
- [ ] **统一 Audit Log**：每个 Agent 动作记录到结构化日志，支持回溯和审计
- [ ] **细粒度权限**：哪个 Agent 可以调用哪些工具、访问哪些资源
- [ ] **多租户**：不同团队的 Agent 隔离运行，共享 infra 但不共享数据

### 设计原则

我们相信 Agent infra 不应该绑定任何特定的消息平台或终端环境：

1. **消息平台是插件**，不是核心依赖。核心是 dispatcher / watchdog / reconciler 这三层。
2. **终端是插件**，不是核心依赖。Agent 可以运行在 WezTerm / tmux / Docker / 远端 SSH 任何地方。
3. **可观测性是一等公民**。流式卡片让 Agent 从"黑盒"变成"透明协作者"。
4. **可靠性优先**。Agent 做的每件事都应该有记录、可回放、可恢复。

**当前飞书集成是起点，不是终点**。我们从用户已有的工作流入手，降低接入成本；长期目标是成为任意消息平台都能接入的通用 Agent 运行时。

---

## 开源协议

MIT

---

## 一句话总结

Feishu Agent Infra 把飞书变成多 Agent 协作入口，把终端型 LLM 变成可观察、可恢复、可协作的团队成员。

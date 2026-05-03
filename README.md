# Feishu Agent Infra

> **Production-grade multi-agent infrastructure built natively on Feishu** — persistent terminals, multi-LLM routing, streaming progress cards, and self-healing watchdog. Ship AI teammates into your existing Feishu workspace without a new platform.

---

## Why Not slock.ai?

[slock.ai](https://slock.ai) has the right idea: persistent agents living alongside humans in chat, running on your own hardware. We built something similar — but rooted in **Feishu**, with production reliability we actually needed.

| | slock.ai | Feishu Agent Infra |
|---|---|---|
| **Platform** | New platform (channels + DMs) | Native Feishu — your team is already there |
| **LLM support** | Single agent per daemon | Claude + Codex + DeepSeek simultaneously |
| **Routing** | Spawn agent into channel | Rule-based dispatcher → terminal registry |
| **Persistence** | Memory layer | `claude --resume` session continuity |
| **Reliability** | Daemon restart | Watchdog + reconciler + auto-replay queue |
| **Progress visibility** | Unknown | Streaming step cards, heartbeat every 30s |
| **Long-task safety** | Unknown | Lease protocol prevents false-positive kills |
| **Self-hosted** | Yes (npx daemon) | Yes (launchctl + WezTerm on macOS) |
| **Skill system** | Unknown | 40+ shared skills + agents self-publish new skills |
| **Memory** | Built-in memory layer | Per-agent isolated memory, 4 typed categories |
| **Behavioral norms** | Unknown | 3-layer CLAUDE.md constitution (global/project/agent) |
| **Open source** | npm package only | Full infra stack (this repo) |

---

## What This Is

A **Feishu-native agent runtime** that routes Feishu messages to Claude Code / Codex / DeepSeek terminals running on your local machine (or VPS), reflects real-time progress as interactive cards, and self-heals when terminals go unresponsive.

Think of it as the infra layer between Feishu and your AI agents — the part nobody talks about but everyone needs.

```mermaid
flowchart TD
    User("👤 User\nFeishu Chat") -->|sends message| Dispatcher

    subgraph Infra["🔧 Infrastructure Layer"]
        direction TB
        Dispatcher["📨 Dispatcher\nkqueue listener · launchctl-managed"]
        Watchdog["🐕 Watchdog\nhealth monitor · auto-replay on timeout"]
        Reconciler["🔄 Reconciler\npane crash detection · resume relaunch"]
    end

    Dispatcher -->|inject FEISHU_MSG| Claude
    Dispatcher -->|inject FEISHU_MSG| Codex
    Dispatcher -->|inject FEISHU_MSG| DeepSeek

    subgraph Terminals["🖥️ Terminal Registry · terminals.json"]
        Claude["🔵 Claude Code\nAnthropic · local"]
        Codex["🟠 Codex\nOpenAI · local"]
        DeepSeek["🟣 SSH Agent\nDeepSeek · OpenClaw VPS"]
    end

    Claude -->|streaming card API| Card
    Codex -->|streaming card API| Card
    DeepSeek -->|streaming card API| Card

    Card["📱 Feishu Interactive Card\nreply_streaming · update_step_card · complete"]

    Watchdog -->|monitors pending files| Dispatcher
    Reconciler -->|detects crash · restarts| Claude
    Reconciler -->|detects crash · restarts| Codex
```

---

## Core Components

### `feishu_dispatcher.py`
The message router. Listens to Feishu webhook events via **kqueue** (macOS-native, zero-poll), looks up the target terminal in `terminals.json`, writes a sidecar metadata file, and injects `FEISHU_MSG::{msg_id}` into the correct WezTerm pane.

- Managed by **launchctl** (`com.liguoyao.feishu-dispatcher`)
- Deduplication via pending file + msg_id tracking
- Supports Claude, Codex, SSH-remote terminals

### `feishu_watchdog.py`
Monitors pending message files. If a message hasn't been acknowledged within threshold (configurable, default ~25 min), it:
1. Checks signals: heartbeat freshness, pane busy marker, lease file
2. If alive-probable → defer
3. If stuck → **auto-replay** to same terminal, **escalate** to command-claude

Prevents silent task loss. Fires on a cron-like 5-minute check cycle.

### `feishu_reconciler.py`
Tracks terminal pane health. Detects crashed/missing panes via WezTerm adapter, relaunches via `claude --resume` to restore session context, and reports status. Distinguishes Claude Code terminals from Codex terminals to avoid mixing restart logic.

### `feishu_stream_helper.py`
The agent-facing SDK. Every terminal imports this to interact with Feishu:

```python
from feishu_stream_helper import (
    reply_streaming,    # create interactive progress card
    update_step_card,   # push step update (streaming)
    complete,           # finalize card with result
    send_card_to_chat,  # send to chat (for fwd_ synthetic msgs)
    clear_pending,      # acknowledge message processed
    acquire_lease,      # declare long task to prevent watchdog kill
    release_lease,
)
```

### `wezterm_adapter.py`
Abstracts WezTerm pane operations: `list_panes()`, `send_text()`, `spawn_pane()`, `kill_panes_by_cwd()`. Lives in a permanent path (`/shared/stream/`) so `/tmp` cleanup doesn't break infra.

### `terminals.json`
The terminal registry. Each entry declares: model type (claude/codex/claude-ssh), cwd, Feishu chat_id, inbox path, auto_resume flag.

```json
{
  "pmarb": {
    "model": "claude",
    "cwd": "/Users/you/ai/claude/pmarb",
    "chat_id": "oc_xxx",
    "chat_name": "PMARB",
    "purpose": "Polymarket arbitrage",
    "auto_resume": true
  },
  "pmarb-codex": {
    "model": "codex",
    "cwd": "/Users/you/ai/codex/pmarb",
    "chat_id": "oc_xxx",
    "auto_resume": true
  }
}
```

---

## Key Design Decisions

### 1. Feishu-Native, Not a New Platform
Your team already uses Feishu. Agents live in existing group chats — no new app, no new login, no migration. Each agent gets a dedicated chat group but can share one group with Claude + Codex variants.

### 2. Multi-LLM, Same Infrastructure
The same dispatcher routes to Claude Code, Codex (OpenAI), or remote DeepSeek terminals. Each business domain gets both a Claude and a Codex terminal sharing the same chat — switch models by routing, not by rewriting agents.

### 3. Streaming Cards as First-Class UX
Every response is an **interactive step card** that updates in real-time as the agent works. Not a final reply that appears after minutes of silence. Users see:
- Current step (analyzing / executing / verifying)
- Completed steps with checkmarks
- Live detail log
- Token quota footer

### 4. Self-Healing Architecture
Three-layer reliability:
- **Dispatcher**: dedup + pending queue
- **Watchdog**: auto-replay on timeout, escalation to command terminal  
- **Reconciler**: pane crash detection + `claude --resume` relaunch

No manual intervention needed when a terminal crashes or a network blip drops a message.

### 5. Lease Protocol for Long Tasks
Agents declare a lease before long operations (SSH sessions, model training, backtests):

```python
acquire_lease("pmarb", minutes=15, reason="SSH log audit")
try:
    # long task...
finally:
    release_lease("pmarb")
```

Watchdog reads leases before judging a terminal as "stuck." Prevents false-positive kill cycles that waste expensive session context.

### 6. Session Continuity via `claude --resume`
When a terminal restarts, reconciler relaunches with `claude --resume` to restore the full session context. Combined with session JSONL logging, agents maintain continuity across crashes — critical for long-running analysis tasks.

---

## Agent-to-Agent Collaboration

This is the sharpest differentiator from slock.ai and every alternative: **agents collaborate automatically, without human relay**.

### Command Center as Orchestrator

`command-claude` is the Hub; all business terminals are Spokes. A single user message can trigger a fully automated multi-agent chain:

```python
# command-claude routes to business terminals after analyzing user intent
import sys; sys.path.insert(0, "/Users/liguoyao/bn")
from feishu_forward_guard import inject_to_terminal

# Dispatch task to pmarb terminal
inject_to_terminal("pmarb", "Analyze latest BTC arbitrage opportunity", source="command")

# Simultaneously request independent analysis from Codex
inject_to_terminal("pmarb-codex", "Independently analyze the same opportunity, blind to Claude's conclusion", source="command")
```

### Claude × Codex Dual Review

Important decisions reach consensus between two agents before surfacing to the user:

```mermaid
sequenceDiagram
    participant User as 👤 User
    participant CC as 🔵 command-claude
    participant Codex as 🟠 command-codex
    participant Biz as 📊 Business Terminal

    User->>CC: sends request
    CC->>Biz: inject_to_terminal routes task
    Biz-->>CC: returns analysis
    CC->>Codex: requests independent review
    Codex-->>CC: returns independent opinion
    CC->>User: reports consolidated conclusion
```

Used for:
- **Strategy review**: Claude proposes → Codex reviews independently → consolidated pros/cons to user
- **Infra fixes**: bug found → Claude analyzes → Codex cross-validates → fix applied directly
- **Risk decisions**: both agents must agree before executing; otherwise escalate to user

### Loop Prevention

When agents inject messages to each other, `feishu_forward_guard.py` uses the `sender_id` prefix to detect origin and prevent infinite routing loops:

```python
# sender_id formats in sidecar
# Real user:       ou_d55bccb020967295633f2ac8bf84621f
# Agent forward:   ou_forwarded_from_command_claude
#                  ou_forwarded_from_watchdog

# Receiving ou_forwarded_from_* → handle directly, never re-route
if sender_id.startswith("ou_forwarded_from_"):
    # Show result directly, no further forwarding
    pass
```

### Shared Protocol Layer

All terminals share one `CLAUDE.md` base protocol defining:
- Message format (sidecar reading, card reply conventions)
- Collaborative decision flow (business proposals → both command centers consult → report to user)
- Autonomous infra repair authority (no user sign-off needed for watchdog/reconciler bugs)
- Lease / Heartbeat / error reporting conventions

Any terminal can seamlessly understand any other terminal's output — no extra translation layer needed for collaboration.

---

## Skill Sharing + Per-Agent Skills

### 40+ Shared Skills, Available to Every Agent Out of the Box

All terminals share one skill repository (`~/.claude/skills/`). Any agent invokes any skill via `/skill-name`:

```
~/.claude/skills/
├── feishu-cli-import/      # Markdown → Feishu doc
├── feishu-cli-msg/         # Full Feishu messaging
├── feishu-terminal-bridge/ # Terminal binding + message routing
├── agent-browser/          # Web browsing + interaction
├── context7/               # Live third-party library docs
├── polymarket-arb/         # PM-Arb ops manual (domain skill)
├── stone-frontend/         # StakeStone PWA frontend (domain skill)
├── skill-creator/          # Agent self-creates new skills
├── install-skill/          # Install from HappyClaw registry
└── ... 40 total
```

**Two skill categories**:
- **Platform shared skills** (`feishu-cli-*`, `agent-browser`, `context7`, etc.): foundational capabilities every agent can call
- **Domain-specific skills** (`polymarket-arb`, `stone-frontend`, `pmarb-claude-codex-workflow`, etc.): business knowledge bases consumed by the relevant agent

### Agents Self-Publish New Skills

When an agent discovers a reusable workflow during execution, it calls `skill-creator` to crystallize it as a skill:

```
/skill-creator  # Package current workflow as a new skill, instantly available to all agents
```

New skills enter the shared repository immediately — no restart needed, other terminals can use them right away.

---

## Per-Agent Memory + Global Constitution (Three-Layer System)

### Each Agent Has Its Own Persistent Memory

Claude Code SDK ships a per-cwd memory system. Every terminal (isolated by working directory) maintains its own memory store that persists across sessions:

```
~/.claude/projects/
├── -Users-liguoyao-ai-claude-pmarb/memory/    # pmarb-only memory
│   ├── canonical_update_signature_bug.md       # known bug avoidance
│   ├── feedback_24h_data_is_noise.md           # strategy tuning feedback
│   └── MEMORY.md                               # index (auto-loaded at startup)
├── -Users-liguoyao-ai-claude-stone/memory/    # stone-only memory
│   ├── feedback_architecture_not_patches.md
│   └── feedback_codex_review_every_code_change.md
├── -Users-liguoyao-ai-claude-trading/memory/  # bn-only memory
│   ├── bsw_paper_tracking.md
│   └── data_authenticity_hard_rule.md
└── ... each agent has its own isolated store
```

Four memory types (native Claude Code SDK):

| Type | Purpose |
|------|---------|
| `user` | User role, preferences, knowledge background |
| `feedback` | Behavioral rules from user corrections/confirmations |
| `project` | Ongoing tasks, decisions, deadlines |
| `reference` | External system locations (Linear, Grafana, Feishu docs) |

### Three-Layer CLAUDE.md Constitution

Behavioral norms cascade through three CLAUDE.md layers — outer constrains inner, inner can override:

```
Layer 1 (top): ~/.claude/skills/CLAUDE.md
  └─ HappyClaw global persona + user preferences (shared by all agents)

Layer 2 (project): /ai/claude/CLAUDE.md
  └─ Feishu message protocol + streaming card spec + routing rules
     + command-center-specific duties (defined at this layer)
     ↓ shared protocol sections propagated to all sub-terminals

Layer 3 (agent): /ai/claude/pmarb/CLAUDE.md
  └─ pmarb identity (arb logic, strategy params, risk rules)
     /ai/claude/stone/CLAUDE.md → stone identity (PWA arch, component spec)
     /ai/claude/trading/CLAUDE.md → bn identity (quant strategy, backtest rules)
```

**Our glue layer on top of the SDK**:
- The project-layer CLAUDE.md carries the shared Feishu protocol. The SDK natively has user-layer and project-layer; **we split the project layer into "global Feishu protocol" and "agent-specific identity" via cwd structure**
- Memory auto-loads after terminal restart / `--resume` — agents don't need to re-learn context
- The global skill repository means any agent can call the same `feishu-cli-import` without maintaining a copy per agent

---

## Terminal Layout (Example)

```
WezTerm workspace "claude"
├── Window: claude hub
│   ├── Tab: 📊 pmarb          (claude, pane 162)
│   ├── Tab: 💰 bn             (claude, pane 163)
│   ├── Tab: 📖 literary       (claude, pane 164)
│   └── Tab: 🏗️ stone          (claude, pane 165)
└── Window: codex hub
    ├── Tab: 🅰️ pmarb-codex    (codex,  pane 143)
    ├── Tab: 🅰️ bn-codex       (codex,  pane 144)
    └── Tab: 🤖 pmarb-deepseek (ssh,    pane 156)
```

Two windows visible simultaneously as independent macOS windows — claude hub and codex hub side by side.

---

## Advantages Over Alternatives

### vs. slock.ai
- **No new platform**: works in Feishu where your team already is
- **Multi-LLM**: Claude + Codex + DeepSeek in same infra, same chat
- **Battle-tested reliability**: watchdog + reconciler from real production failures
- **Transparent progress**: streaming cards, not black-box agent responses
- **Lease protocol**: prevents reconciler from killing long-running agents
- **Full open source**: every component, not just the daemon

### vs. raw Claude Code / Codex CLI
- **Persistent routing**: messages wait in queue even if terminal is busy
- **Auto-recovery**: crashed terminals auto-relaunch and resume
- **Multi-agent**: 15 terminals across 5 domains, all managed from one dispatcher
- **Observability**: watchdog logs, card heartbeat, pending file audit trail

### vs. n8n / Zapier + AI
- **Real terminal access**: agents run actual shell commands, edit files, call APIs
- **Session memory**: `claude --resume` preserves full context across restarts
- **No workflow nodes**: agents reason and route dynamically, not via fixed DAG

---

## Requirements

- macOS (kqueue listener; Linux port straightforward)
- [WezTerm](https://wezfurlong.org/wezterm/) terminal multiplexer
- [Claude Code](https://claude.ai/claude-code) CLI (`claude`)
- [Codex CLI](https://github.com/openai/codex) (optional, for Codex terminals)
- Feishu app with bot permissions (im:message, im:message:send_as_bot)
- Python 3.9+

---

## Quick Start

```bash
# 1. Clone and configure
git clone https://github.com/you/feishu-agent-infra
cp config/terminals.example.json config/terminals.json
# Edit terminals.json with your chat IDs and cwd paths

# 2. Configure Feishu app credentials
export FEISHU_APP_ID="cli_xxx"
export FEISHU_APP_SECRET="xxx"

# 3. Start dispatcher (launchctl or direct)
python3 trading/feishu_dispatcher.py

# 4. Start watchdog
python3 trading/feishu_watchdog.py

# 5. Start reconciler
python3 trading/feishu_reconciler.py

# 6. Launch your first terminal
cd /your/agent/cwd
claude --resume
```

---

## File Structure

```
feishu-agent-infra/
├── trading/
│   ├── feishu_dispatcher.py      # Message router (kqueue)
│   ├── feishu_watchdog.py        # Health monitor + auto-replay
│   └── feishu_reconciler.py      # Pane crash recovery
├── shared/stream/
│   ├── feishu_stream_helper.py   # Agent SDK (cards, lease, quota)
│   ├── wezterm_adapter.py        # WezTerm pane abstraction
│   ├── feishu_card_heartbeat.py  # 30s keep-alive beacon
│   └── feishu_quota.py           # Token usage footer
├── bn/
│   └── feishu_forward_guard.py   # Loop prevention + routing
├── config/
│   └── terminals.json            # Terminal registry
└── CLAUDE.md                     # Shared agent protocol (all terminals)
```

---

## Roadmap

> The current version is deeply integrated with Feishu Open APIs. Below is our planned path toward platform independence and open architecture.

### Phase 1 — Documentation & Ecosystem (Near-term)

- [ ] Complete deployment docs (Docker / systemd / launchctl)
- [ ] More agent templates (research / ops / trading / literary agent)
- [ ] Skill registry example library (30+ validated Skills in open-source form)
- [ ] End-to-end Quick Start (10 min to first agent reply in Feishu)

### Phase 2 — Message Platform Abstraction (Mid-term)

**Goal**: The same dispatcher + watchdog + reconciler stack works with any messaging platform.

```
┌─────────────────────────────────────────────────────────┐
│                   MessageBroker Interface                │
├──────────────┬──────────────┬──────────────┬───────────┤
│  Feishu      │  Slack       │  Discord     │  DingTalk │
│  (current)   │  (planned)   │  (planned)   │  (planned)│
└──────────────┴──────────────┴──────────────┴───────────┘
```

- **`MessageBroker` abstract interface**: `receive_message()` / `send_card()` / `update_card()` / `upload_media()`
- **Feishu adapter**: wrap the current `feishu_stream_helper` into the standard adapter
- **Slack adapter**: streaming updates via Block Kit (`chat.update`)
- **Discord adapter**: step cards via Embed + Message Edit
- **CLI adapter**: plain terminal output, no messaging platform required (local dev / tests)

### Phase 3 — Terminal Adapter Generalization (Mid-term)

Currently tied to macOS + WezTerm. Planned:

- [ ] **Linux systemd support**: `tmux` / `screen` as WezTerm pane alternatives
- [ ] **SSH remote agents**: dispatcher injects into remote terminals over SSH (prototype exists)
- [ ] **Docker agents**: agents run in containers, dispatcher injects via `docker exec`
- [ ] **Cross-machine collaboration**: agents on multiple machines collaborate via a shared dispatcher

### Phase 4 — Open Skill Ecosystem (Long-term)

- [ ] **Skill registry**: public index, agents auto-discover and install needed skills
- [ ] **Community contributions**: standardized format → PR → CI → published
- [ ] **Cross-agent skill calls**: one agent's skill invokable by another, without a messaging platform
- [ ] **Skill versioning**: npm-style dependency + version management

### Phase 5 — Observability & Governance (Long-term)

- [ ] **Web Dashboard**: live view of agent states, pending queue, leases, alert history
- [ ] **Unified Audit Log**: every agent action in structured logs, replayable and auditable
- [ ] **Granular permissions**: which agent can call which tools / access which resources
- [ ] **Multi-tenancy**: isolated agent sets per team, shared infra, separated data

### Design Principles

We believe agent infra should not be locked to any specific messaging platform or terminal environment:

1. **Messaging platform is a plugin**, not a core dependency. The core is dispatcher / watchdog / reconciler.
2. **Terminal is a plugin**, not a core dependency. Agents can run in WezTerm / tmux / Docker / remote SSH.
3. **Observability is a first-class citizen.** Streaming cards turn agents from black boxes into transparent collaborators.
4. **Reliability first.** Everything an agent does should be logged, replayable, and recoverable.

**The current Feishu integration is the starting point, not the end goal.** We start from workflows users already have; the long-term aim is a universal agent runtime that any messaging platform can plug into.

---

## License

MIT — build your own fleet.

---

*Built by running real agents in production and fixing every failure mode that showed up.*

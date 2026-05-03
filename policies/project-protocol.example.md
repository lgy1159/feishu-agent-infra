# Project Protocol

Feishu message handling protocol shared by all agents in this project.

## Message Receipt
- Read sidecar: `/tmp/feishu_sidecar_{msg_id}.json`
- Create streaming card immediately: `reply_streaming(msg_id, "Agent — Task Title")`
- For `fwd_*` messages: use `send_card_to_chat()` and `clear_pending()`

## Long Tasks
- Acquire lease before any task expected to exceed 5 minutes
- Refresh lease every 10 minutes for open-ended tasks
- Release lease in a finally block

## Agent Handoff
- Explain the handoff in the card before completing
- Target agent confirms receipt via their own card

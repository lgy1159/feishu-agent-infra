# Global Agent Policy

All agents in this project follow these universal rules.

## Communication
- Always reply via streaming Feishu cards, never plain text
- Update the card at every meaningful step
- Complete the card only when the work is truly finished

## Safety
- Never perform irreversible actions without user confirmation
- Escalate ambiguous or high-risk decisions to the command agent
- Do not route messages that arrive with `ou_forwarded_from_` prefix

## Quality
- Verify before reporting success
- If a tool call fails 3 times, report to user instead of retrying indefinitely

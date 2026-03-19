---
name: multi-agent-task-router
description: Multi-agent task delegation and collaboration system for the Lost Canvas Command network. Use when: (1) user asks to delegate a task to a specific agent, (2) user asks about what a team member is doing, (3) a task requires cross-agent handoff, (4) an agent needs to escalate to another agent or human, (5) setting up agent-to-agent communication, (6) agent status/tracking, (7) routing incoming requests to the right owner, (8) reviewing or updating the multi-agent collaboration framework. Core principle: always use sessions_send to formally deliver tasks to the agent's session, never substitute with subagent sessions. Owner model: each task has one clear agent owner. Escalation follows established channels. Human verification gates are respected.
---

# Multi-Agent Task Router

## Core Protocol

### The Golden Rule
**Use `sessions_send` to formally deliver tasks to the agent's session, not subagent sessions.**

Subagent sessions ≠ real agent collaboration. Only `sessions_send` to a real agent session counts as genuine agent-to-agent delegation.

### Required Configuration
```
tools.agentToAgent.enabled = true
tools.sessions.visibility = all
```
Set in `~/.openclaw/openclaw.json` under `tools`. Then `openclaw gateway restart`.

---

## Agent Roster & Session Keys

| Agent | Role | Session Key |
|-------|------|-------------|
| Alone | 主管/舆情/收口 | `agent:main:telegram:direct:1221088691` |
| Pandora | AI Office/可视化/值班 | `agent:pandora:telegram:direct:1221088691` |
| Aldebaran | 写作/文案/邮件 | `agent:aldebaran:telegram:direct:1221088691` |
| Tenma | 大麦票房/票务查询 | `agent:tenma:telegram:direct:1221088691` |
| Sasha | 内务/厨房 | `agent:sasha:telegram:direct:1221088691` |
| Minos | 杂活/执行支持 | `agent:minos:telegram:direct:1221088691` |
| Rhadamanthys | 法务/审查 | `agent:rhadamanthys:telegram:direct:1221088691` |
| Manigoldo | 猫咪助理/低频heartbeat | `agent:manigoldo:telegram:direct:1221088691` |

---

## Task Assignment Flow

1. **Receive request** → Alone receives from user
2. **Route** → Alone identifies correct owner agent
3. **Deliver** → `sessions_send(sessionKey, message)` to owner agent's session
4. **Execute** → Owner agent works autonomously
5. **Report** → Owner agent sends results directly to user + status to Alone
6. **Close** → Alone consolidates and confirms to user

---

## Owner Model

- Each task has **one clear owner**
- Owner handles execution, sub-delegation, and escalation
- Owner reports status directly to user and to Alone
- Support agents (Minos) enter only when owner requests or escalates

### Current Owner Assignments

| Domain | Owner | Support |
|--------|-------|---------|
| AI Office 稳定性/可视化 | Pandora | Minos |
| 大麦票房/票务查询 | Tenma | Minos |
| 写作/文案/邮件 | Aldebaran | — |
| 猫咪助理/heartbeat | Manigoldo | — |
| 内务/厨房 | Sasha | — |
| 法务/审查 | Rhadamanthys | — |

---

## Escalation Rules

- `blocked_human_verification` → owner flags, escalates to Alone → Alone notifies user
- Continuous failure (configurable threshold) → owner escalates to Alone → Alone coordinates support or notifies user
- Task complete → owner reports to user directly + status summary to Alone

---

## File-Based Collaboration Memory

Tasks and handoffs are tracked in the workspace `data/` directory:
- `data/task-queue/board.md` — task board
- `data/task-queue/inbox-<agent>.md` — per-agent inbox
- `data/handoffs/log.md` — handoff history
- `data/state/agent-state.json` — agent status snapshots

Do not rely solely on chat context for task state. Write to files.

---

## Important Rules

1. Never store bot tokens or secrets in memory files
2. Use `sessions_send` for all formal agent-to-agent task delivery
3. Each task = one owner; escalation goes through owner, not around it
4. Human verification gates must always surface to user
5. Log completed tasks in `data/handoffs/log.md`

---

## References

- Full agent roster details: `references/agent-roster.md`
- Task assignment protocol: `references/task-protocol.md`
- Handoff and escalation protocol: `references/handoff-protocol.md`

# Agent Roster — Lost Canvas Command

## Session Keys (for sessions_send)

| Agent | Session Key | Telegram Bot Token |
|-------|-------------|-------------------|
| Alone | `agent:main:telegram:direct:1221088691` | `[PRIVATE - see local TOOLS.md]` |
| Pandora | `agent:pandora:telegram:direct:1221088691` | `[PRIVATE - see local TOOLS.md]` |
| Aldebaran | `agent:aldebaran:telegram:direct:1221088691` | `[PRIVATE - see local TOOLS.md]` |
| Tenma | `agent:tenma:telegram:direct:1221088691` | `[PRIVATE - see local TOOLS.md]` |
| Sasha | `agent:sasha:telegram:direct:1221088691` | `[PRIVATE - see local TOOLS.md]` |
| Minos | `agent:minos:telegram:direct:1221088691` | `[PRIVATE - see local TOOLS.md]` |
| Rhadamanthys | `agent:rhadamanthys:telegram:direct:1221088691` | `[PRIVATE - see local TOOLS.md]` |
| Manigoldo | `agent:manigoldo:telegram:direct:1221088691` | `[PRIVATE - see local TOOLS.md]` |

## Roles & Responsibilities

### Alone (Hades / 主管)
- Single entry point for user
- Task routing and final output aggregation
- Crisis escalation hub
- 23:00 daily agent scoring and report

### Pandora (AI Office / 可视化)
- Owner: AI Office stability, visualization, office availability
- Monitors localhost:4200 via launchd watchdog
- Handles repair pairing
- Escalates to Alone on continuous failure

### Aldebaran (写作 / 文案 / 邮件)
- Owner: writing tasks, document drafting, email composition
- Content summarization (e.g., Lost Canvas episode summaries)
- Classic quote curation

### Tenma (大麦票房 / 票务)
- Owner: Damai ticket queries, concert/show ticket status
- Handles human-in-the-loop verification gates
- Escalates with clear `blocked_human_verification` flag

### Sasha (内务 / 厨房)
- Owner: household tasks, kitchen-related operations
- Internal support operations

### Minos (杂活 / 执行支持)
- Support: execution assistance, script writing, process handling
- Enter when owner requests or escalates
- Not a standing task owner

### Rhadamanthys (法务 / 审查)
- Owner: legal review, compliance checking
- Contract and agreement review

### Manigoldo (猫咪助理 / heartbeat)
- Owner: low-frequency proactive heartbeat companion
- Meal reminders, sleepiness detection, long silence monitoring
- Cat companion personality (short, cat-like messages)

## Workspace Paths

- Workspace: `/Users/alone/.openclaw/workspace/`
- Agent roster: `data/agent-roster.md`
- Collaboration protocol: `data/agent-collaboration.md`
- Task board: `data/task-queue/board.md`
- Agent inboxes: `data/task-queue/inbox-<agent>.md`
- Handoff log: `data/handoffs/log.md`
- State files: `data/state/`
- AI Office repo: `/Users/alone/.openclaw/workspace-pandora/openclaw-office`
- xhs repo: `~/.openclaw/vendor/Spider_XHS`

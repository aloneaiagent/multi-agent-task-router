# Task Assignment Protocol

## Formal Task Delivery (sessions_send)

Every task assignment to a non-Alone agent must use `sessions_send`:

```python
sessions_send(
    sessionKey="agent:<agent>:telegram:direct:1221088691",
    message="""[Formal work arrangement]
Task: ...
Requirements:
1. ...
2. ...
3. Report status to user directly and send a brief summary to Alone.
""",
    timeoutSeconds=120
)
```

Never use a subagent session as a substitute for real agent-to-agent delivery.

## Task Message Format

A well-formed task message includes:
- **Header**: "正式工作安排" or "Formal work arrangement"
- **Task**: Clear description of what needs to be done
- **Requirements**: Numbered steps or constraints
- **Escalation rules**: What to do if blocked
- **Reporting instruction**: Report to user directly + brief status to Alone

## Task Lifecycle

```
pending → in_progress → done
                    ↘ blocked → blocked_human_verification → resumed → done
                    ↘ failed
```

### Status Definitions
- `pending`: Task received, not started
- `in_progress`: Owner actively working
- `blocked`: Owner hit a non-human obstacle
- `blocked_human_verification`: Human verification required (always escalate to user)
- `resumed`: Block resolved, work continuing
- `done`: Task complete, results delivered
- `failed`: Task cannot be completed

## Escalation Triggers

Always escalate to Alone (and thus to user) when:
- `blocked_human_verification` is reached
- Continuous failure exceeds threshold (e.g., 3 consecutive failures)
- Sensitive actions (emails, public posts, financial operations)
- Owner determines they cannot complete the task alone

## Human Verification Gates

When an agent encounters a verification challenge (CAPTCHA, login, 2FA, contract approval):
1. Agent marks task `blocked_human_verification`
2. Agent sends escalation message to Alone via sessions_send
3. Alone notifies user with clear context
4. User provides verification
5. Task resumes with verification resolved

## Task Tracking Files

Write task state to files (never rely solely on chat context):
- Board: `data/task-queue/board.md`
- Owner inbox: `data/task-queue/inbox-<owner>.md`
- Handoff log: `data/handoffs/log.md`
- State: `data/state/agent-state.json`

## Daily Management (23:00)

Alone performs daily agent scoring:
1. Review each agent's handoff log for the day
2. Score each agent on: task completion, escalation quality, communication
3. Aggregate into daily report
4. Send summary to user

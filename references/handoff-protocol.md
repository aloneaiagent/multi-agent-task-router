# Handoff & Escalation Protocol

## When to Handoff

A handoff occurs when:
- Task ownership transfers from one agent to another
- A support agent enters to assist an owner
- A blocked task needs a different agent to resolve
- A task completes and results need to be routed elsewhere

## Handoff Message Format

When agent A hands off to agent B:

1. Agent A updates `data/handoffs/log.md`:
   - Handoff ID (e.g., H-0004)
   - From: Agent A
   - To: Agent B
   - Task summary
   - Current status
   - Any context needed

2. Agent A sends sessions_send to Agent B with:
   - Task context and history
   - What has been done
   - What remains
   - Escalation rules if blocked

3. Agent B confirms receipt and接手

## Escalation Protocol

### Level 1: Owner Self-Resolution
Agent tries to resolve the issue independently using standard approaches.

### Level 2: Request Support
Owner asks Minos or another support agent for assistance via sessions_send.

### Level 3: Escalate to Alone
Owner sends sessions_send to Alone with:
- Task ID
- What was attempted
- Why it failed
- Recommended next step
- `blocked` or `blocked_human_verification` status

### Level 4: Alone to User
Alone notifies user with:
- What the issue is
- What has been tried
- What user action is needed
- Context to make a decision

## Verification Gate Escalation

When human verification is required:
1. Owner marks `blocked_human_verification`
2. Owner does NOT wait indefinitely
3. Owner sends clear escalation to Alone within reasonable time
4. Alone surfaces to user with context
5. User resolves verification
6. Task resumes

## Handoff Log Format (data/handoffs/log.md)

```markdown
## H-XXXX | YYYY-MM-DD HH:MM

- **From**: Agent A
- **To**: Agent B  
- **Task**: Brief task description
- **Status**: done / in_progress / blocked
- **Summary**: What happened / what was handed off
- **Note**: Any important context for next owner
```

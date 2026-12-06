# 13. Human-in-the-Loop

**Software engineering parallel:** Manual Approval Gates (CI/CD) / Maker-Checker Pattern / Two-Factor Authentication

Read it on the site, with the interactive parts: https://learnagenticpatterns.com/patterns/human-in-the-loop

## What it is

Integrating human oversight at critical decision points to validate agent actions, provide feedback, or disambiguate requests. The agent pauses execution and requests input from a human "Tool."

Integrating human oversight at critical decision points to validate agent actions, provide feedback, or disambiguate requests. The agent pauses execution and requests input from a human "Tool."

## How it maps to software you know

**Where it is the same.** Pausing a workflow for authorization or verification.

**Where it differs.** In Agentic systems, the human is treated as a "Tool" or an Oracle. The agent generates a prompt for the human ("I plan to send this email. Is it okay?"), and the human's response is injected back into the agent's context as a tool output. The interaction is conversational.

## Code

**CI/CD Approval Gate**

```python
# Static Approval Step (YAML pipeline)
# steps:
#   - name: Wait for approval
#     uses: manual-approval-action
#     # Blocks until button click
```

**Agentic Human-in-the-Loop**

```python
# The Agent proactively asks
if action.risk_level > threshold:
    # 'human_tool' pauses execution and sends a msg to Slack/UI
    user_decision = human_tool.ask(
        "I am about to delete a production database. Proceed?"
    )
    if user_decision == "Y":
        execute()
    else:
        agent.think("User rejected. Aborting task.")
```

## In production

- The ultimate guardrail for high-stakes actions (writes, payments, public posts).
- Introduces massive latency (human speed vs. machine speed). Use asynchronous notifications (webhooks/Slack) rather than blocking the thread.

## Key takeaway

Adapt: Design interfaces for the AI to "talk" to the human, not just the human to talk to the AI. The human is a component in the system loop.

# 11. Goal Setting & Monitoring

**Software engineering parallel:** Health Checks / Watchdogs / APM (Application Performance Monitoring)

Read it on the site, with the interactive parts: https://learnagenticpatterns.com/patterns/goal-setting-monitoring

## What it is

Mechanisms for agents to define high-level objectives, break them into trackable sub-goals, and continuously monitor progress towards completion. The agent checks: "Am I closer to the goal than I was 5 minutes ago?"

Mechanisms for agents to define high-level objectives, break them into trackable sub-goals, and continuously monitor progress towards completion. The agent checks: "Am I closer to the goal than I was 5 minutes ago?"

## How it maps to software you know

**Where it is the same.** Monitoring system health and progress toward a defined state.

**Where it differs.** Traditional monitoring checks system metrics (CPU usage, latency, error rate). Agentic monitoring checks semantic progress (e.g., "Have we gathered enough research data yet?", "Is the draft complete?"). It requires "Metacognition", thinking about thinking.

## Code

**Process Monitoring**

```python
# Check if process is running
# if ps aux | grep my_script; then echo "OK"; else restart; fi

import subprocess
result = subprocess.run(["ps", "aux"], capture_output=True)
if "my_script" in result.stdout.decode():
    print("OK")
else:
    restart()
```

**Goal Monitoring Agent**

```python
# Semantic Health Check
current_state = agent.get_state()
goal = "Draft a complete report on Q3 earnings"

# The Monitor is an Agent
status = critic_agent.evaluate(
    criteria="Is the report complete and accurate?",
    context=current_state
)

if status == "INCOMPLETE":
    agent.plan.update("Gather more financial data")
    agent.resume()
```

## In production

- Essential to prevent agents from getting stuck in infinite loops ("doom loops") or declaring premature success.
- Monitoring consumes tokens. Balance oversight frequency against cost.

## Key takeaway

Adapt: You need to build "Manager Agents" whose only job is to supervise "Worker Agents." You are automating middle management.

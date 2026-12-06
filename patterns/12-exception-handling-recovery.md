# 12. Exception Handling & Recovery

**Software engineering parallel:** Try-Catch Blocks / Circuit Breaker Pattern / Retry-Exponential Backoff

Read it on the site, with the interactive parts: https://learnagenticpatterns.com/patterns/exception-handling-recovery

## What it is

Strategies for agents to detect failures (e.g., API errors, hallucinations, logic loops) and self-correct or retry using alternative strategies. Allows the system to be resilient in the face of uncertainty.

Strategies for agents to detect failures (e.g., API errors, hallucinations, logic loops) and self-correct or retry using alternative strategies. This allows the system to be resilient in the face of uncertainty.

## How it maps to software you know

**Where it is the same.** Preventing system crash upon encountering an error.

**Where it differs.** Agentic recovery is semantic. If a tool fails (e.g., "API Error 500"), the agent can reason about why and try a different tool (e.g., "Google Search failed, I will try Wikipedia") or rephrase the query. It is dynamic problem solving, not just retrying the same operation.

## Code

**Deterministic Error Handling**

```python
try:
    api.call()
except TimeoutError:
    time.sleep(2)
    api.call()  # Retry exact same logic
```

**Agentic Recovery**

```python
response = tool.call()

if "error" in response:
    # Agent reflects on error and pivots strategy
    plan_b = agent.think(
        "Tool A failed with error. This path is blocked. "
        "I should try searching Wikipedia instead to get the data."
    )
    plan_b.execute()
```

## In production

- Without this, agents are brittle toys. Real-world APIs fail; agents must navigate these failures autonomously.
- Ensure error recovery doesn't spiral into an infinite retry loop of different failed strategies.

## Key takeaway

Adapt: Error handling is now a creative problem-solving process. You don't just catch the error; you empower the agent to find a workaround.

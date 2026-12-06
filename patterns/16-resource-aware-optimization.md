# 16. Resource-Aware Optimization

**Software engineering parallel:** Garbage Collection / Connection Pooling / Auto-scaling / Load Shedding

Read it on the site, with the interactive parts: https://learnagenticpatterns.com/patterns/resource-aware-optimization

## What it is

Agents aware of their token consumption, API costs, and computational limits, optimizing their strategies accordingly (e.g., using a cheaper model for simple summarization vs. a frontier model for reasoning).

Agents aware of their token consumption, API costs, and computational limits, optimizing their strategies accordingly (e.g., using a cheaper model for simple summarization vs. a frontier model for reasoning).

## How it maps to software you know

**Where it is the same.** Managing finite system resources (memory, CPU, budget) to prevent outages or overruns.

**Where it differs.** Optimization is decision-based (dynamic choice of model/path) rather than infrastructure-based (adding servers). The agent chooses to be frugal.

## Code

**Fixed Resource Allocation**

```python
# Always uses same server configuration
server.process(request)
```

**Resource Aware Routing**

```python
# Dynamic Model Selection based on complexity
if task.complexity == "LOW" or task.type == "SUMMARIZATION":
    model = "gpt-3.5-turbo"  # Cheap, Fast
else:
    model = "gpt-4"  # Expensive, Smart, Slow

response = model.generate(prompt)
```

## In production

- "Token economics" is a new architectural constraint. Critical for business viability.
- Switching models can reduce latency for user-facing interactions while preserving quality for complex tasks.

## Key takeaway

Adapt: Treat "Intelligence" as a metered utility with variable cost tiers. Architect systems that use the "Least Capable Model Necessary" for the task.

# 20. Prioritization

**Software engineering parallel:** Priority Queue / Job Scheduling / OS Process Scheduling

Read it on the site, with the interactive parts: https://learnagenticpatterns.com/patterns/prioritization

## What it is

The ability of an agent to rank disparate tasks or goals based on urgency, importance, and constraints, effectively managing its own backlog.

The ability of an agent to rank disparate tasks or goals based on urgency, importance, and constraints, effectively managing its own backlog.

## How it maps to software you know

**Where it is the same.** Deciding what to process next to optimize throughput and SLA adherence.

**Where it differs.** Priorities are determined by semantic understanding of the task content (e.g., "This email looks angry, prioritize it"), not just a numerical priority flag set by a user.

## Code

**Priority Queue**

```python
# Priority Queue
queue.push(task, priority=1)
```

**Semantic Prioritization**

```python
# Agent determines priority
priority_score = agent.evaluate_urgency(task_description)
# Logic: "This is a CEO request, priority = Critical"
queue.push(task, priority_score)
```

## In production

- Critical for agents managing their own time/resources in autonomous loops.

## Key takeaway

Adapt: The Scheduler is now intelligent. It understands the content of the work, not just the metadata.

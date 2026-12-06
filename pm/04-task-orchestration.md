# 4. Task Orchestration

*How agents break work into steps*

Read it on the site, with the interactive parts: https://learnagenticpatterns.com/pm/task-orchestration

Agents do not solve complex problems in one shot. They decompose them into a sequence of smaller steps, like a project plan. This module teaches PMs how to think about step decomposition, how each step adds latency and cost, and how to design workflows that balance thoroughness with speed. Understanding orchestration is essential for writing realistic PRDs for any agentic feature.

## Why it matters

Every extra step in an agent's chain adds latency and cost. A 3-step chain might take 5 seconds and cost $0.01. A 10-step chain might take 30 seconds and cost $0.05. Your UX must account for this. You also decide where to add validation checkpoints where the agent verifies its work before moving on. This directly shapes the user experience.

## Key decisions

- How many steps can your UX tolerate before users drop off?
- Which steps need deterministic validation (hard checks) vs. AI judgment?
- Should the agent plan its own steps dynamically, or follow a fixed workflow?
- What happens when a step fails mid-chain: retry, skip, or escalate?

## Questions to ask engineering

- What is the expected latency per step in our chain?
- Can we show progressive results as each step completes?
- Where should we add validation gates between steps?
- Do we need dynamic planning or is a fixed pipeline sufficient?

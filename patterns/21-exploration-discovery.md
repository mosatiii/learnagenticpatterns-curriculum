# 21. Exploration & Discovery

**Software engineering parallel:** Chaos Engineering / Fuzz Testing / Web Crawling

Read it on the site, with the interactive parts: https://learnagenticpatterns.com/patterns/exploration-discovery

## What it is

Agents proactively seeking new information, testing hypotheses, or exploring an environment to expand their knowledge or capabilities, rather than just reacting to prompts.

Agents proactively seeking new information, testing hypotheses, or exploring an environment to expand their knowledge or capabilities, rather than just reacting to prompts.

## How it maps to software you know

**Where it is the same.** Automated exploration of a system or dataspace to find edge cases or new data.

**Where it differs.** Exploration is goal-directed and semantic. The agent explores "concepts" or "solutions," not just code paths. It formulates a hypothesis, tests it, and learns.

## Code

**Fuzzing**

```python
# Fuzzing
fuzzer.send_random_inputs(target_function)
```

**Agentic Discovery**

```python
# Hypothesis Testing Loop
while not hypothesis.proven():
    experiment = scientist_agent.design_experiment()
    result = lab_tool.run(experiment)
    scientist_agent.learn(result)
    scientist_agent.refine_hypothesis()
```

## In production

- Unbounded exploration can be expensive and dangerous. Strict boundaries (sandboxing) are required.

## Key takeaway

Adapt: Systems can now self-evolve their understanding. You are the architect of the "Discovery Loop."

# 3. Parallelization

**Software engineering parallel:** Scatter-Gather Pattern / MapReduce / Async-Await Concurrency

Read it on the site, with the interactive parts: https://learnagenticpatterns.com/patterns/parallelization

## What it is

Executing multiple independent agentic tasks simultaneously, such as voting on a decision, generating multiple creative drafts, or verifying facts against different sources, and then aggregating the results. Also known as the "Sectioning" or "Voting" pattern.

Parallelization involves executing multiple independent agentic tasks simultaneously, such as voting on a decision, generating multiple creative drafts, or verifying facts against different sources, and then aggregating the results. This is also known as the "Sectioning" or "Voting" pattern.

## How it maps to software you know

**Where it is the same.** Both patterns aim to reduce wall-clock time by utilizing concurrent processing threads. They both follow a "Fork-Join" topology where a main thread spawns workers and waits for their completion.

**Where it differs.** In SWE, aggregation is usually deterministic (summing numbers, merging arrays, concatenating strings). In Agentic systems, aggregation requires a "Reducer" agent, a specialized LLM call, to synthesize disparate natural language outputs. This "Reduce" step often requires complex reasoning to resolve conflicts, de-duplicate information, or build consensus among the parallel outputs.

## Code

**Sequential Execution**

```python
# Blocking, sequential calls
def generate_report(topic):
    research = do_research(topic)    # Takes 10s
    outlines = draft_outlines(topic)  # Takes 10s
    # Total time: 20s
    return combine(research, outlines)
```

**Agentic Parallelization**

```python
# Async Scatter-Gather
async def agentic_parallel_flow(query):
    # Scatter: Launch 3 agents simultaneously
    # Each agent represents a 'thread' of reasoning
    task1 = asyncio.create_task(research_agent.run(query))
    task2 = asyncio.create_task(legal_agent.run(query))
    task3 = asyncio.create_task(market_agent.run(query))

    # Wait for all to complete (Map phase)
    results = await asyncio.gather(task1, task2, task3)

    # Gather: Use a Synthesis Agent to merge perspectives (Reduce phase)
    # The 'Reducer' is intelligent, not just a concatenator
    final_report = synthesis_agent.invoke(
        prompt="Synthesize these three perspectives into one report...",
        input=results
    )
    return final_report
```

## In production

- Parallelization offers a dramatic reduction in end-to-end latency for complex tasks. It is the primary lever for making complex agentic workflows feel responsive.
- Costs scale linearly with the number of parallel branches. Running 5 agents in parallel costs 5x more tokens, even if latency is low. Developers must balance speed against budget.
- You must handle "stragglers" (agents that time out) or failures. Does the aggregator fail if one thread fails (fail-all), or does it proceed with partial information (best-effort)?

## Key takeaway

Adapt: Concurrency is now applied to "thoughts" and "perspectives." You are architecting a digital boardroom where multiple entities "think" at once, and you need a strategy (the Reducer) to merge their conclusions into a single coherent output.

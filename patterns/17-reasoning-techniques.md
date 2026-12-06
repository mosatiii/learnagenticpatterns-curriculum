# 17. Reasoning Techniques

**Software engineering parallel:** Algorithms / Design Patterns (e.g., Breadth-First Search, Recursion)

Read it on the site, with the interactive parts: https://learnagenticpatterns.com/patterns/reasoning-techniques

## What it is

Advanced cognitive architectures like Chain-of-Thought (CoT), Tree-of-Thought (ToT), and ReAct (Reason+Act) that structure the model's internal processing to solve complex problems.

Advanced cognitive architectures like Chain-of-Thought (CoT), Tree-of-Thought (ToT), and ReAct (Reason+Act) that structure the model's internal processing to solve complex problems.

## How it maps to software you know

**Where it is the same.** The "method" by which the problem is solved. ToT is essentially a search algorithm (BFS/DFS) applied to the space of "thoughts."

**Where it differs.** Reasoning is prompted, not coded. You don't write the for loop; you tell the model how to think about the loop. You are programming the cognitive process, not the instruction set.

## Code

**Coded Algorithm**

```python
def solve(problem):
    # Explicit implementation of A* search
    open_set = {start}
    while open_set:
        current = lowest_f_score(open_set)
        if current == goal:
            return path
        ...
```

**Cognitive Prompting**

```python
prompt = """
Solve this problem using a Tree of Thought approach.
1. Generate 3 possible next steps.
2. Evaluate each step for feasibility.
3. Discard impossible paths.
4. Expand the best path.
Let's think step by step.
"""

llm.generate(prompt)
```

## In production

- More reasoning steps = higher latency. CoT increases token count significantly. Use only when the task complexity demands it.

## Key takeaway

Adapt: Programming is now "Prompt Engineering" at the architectural level. You are defining the algorithms of thought.

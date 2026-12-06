# 6. Planning

**Software engineering parallel:** Workflow Orchestration / Saga Pattern / Finite State Machine (FSM)

Read it on the site, with the interactive parts: https://learnagenticpatterns.com/patterns/planning

## What it is

The capability of an agent to break down a high-level, ambiguous user goal into a sequence of executable steps (a plan), and then execute them while maintaining the state of progress.

Planning is the capability of an agent to break down a high-level, ambiguous user goal into a sequence of executable steps (a plan), and then execute them, maintaining the state of progress. It allows agents to tackle tasks that are too complex to be solved in a single turn.

## How it maps to software you know

**Where it is the same.** Both involve managing a sequence of dependent tasks to achieve a complex goal. Both must manage state (which step are we on?) and dependencies (Step B requires Step A).

**Where it differs.** Standard workflows (e.g., Airflow DAGs, AWS Step Functions) are static and defined at compile-time by the engineer. Agentic plans are dynamic and generated at run-time by the model. The agent builds its own DAG (Directed Acyclic Graph) based on the specific request, allowing it to handle novel situations that the programmer did not foresee.

## Code

**Static Workflow**

```python
def handle_return_order():
    # Hardcoded sequence
    validate_payment()
    check_inventory()
    ship_replacement()
    email_user()
```

**Dynamic Planning**

```python
# The Planner Agent generates the DAG at runtime
# Framework: LangGraph / AutoGen
plan = planner_agent.generate_plan(
    goal="Handle a return for a damaged item"
)

# Generated Plan (Dynamic):
# 1. Ask user for photo of damage (Reasoning: Policy requires proof)
# 2. Verify purchase history
# 3. Generate shipping label
# 4. Refund wallet

for step in plan:
    executor_agent.execute(step)
    # Agent updates plan if a step fails (e.g., photo invalid)
```

## In production

- Agents often get stuck in loops or generate invalid plans (e.g., skipping a prerequisite). Reliability requires careful guardrails.
- Evaluating planners is difficult. You must verify not just the final output, but the validity of the generated plan logic. Is the plan optimal? Is it safe?
- Planning takes time upfront ("Time to First Token" is high). Latency-sensitive applications need to balance planning depth with responsiveness.

## Key takeaway

Adapt: You are moving from "Imperative Programming" (telling the machine how to do it) to "Declarative Goal Setting" (telling the machine what to achieve). You build the planner, not the plan.

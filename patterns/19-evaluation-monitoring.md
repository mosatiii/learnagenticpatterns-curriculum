# 19. Evaluation & Monitoring

**Software engineering parallel:** Integration Testing / Observability / APM (Datadog/New Relic)

Read it on the site, with the interactive parts: https://learnagenticpatterns.com/patterns/evaluation-monitoring

## What it is

Frameworks for measuring agent performance (accuracy, faithfulness, tool usage) and monitoring behavior in production (traces, logs).

Frameworks for measuring agent performance (accuracy, faithfulness, tool usage) and monitoring behavior in production (traces, logs).

## How it maps to software you know

**Where it is the same.** Tracking system health and correctness.

**Where it differs.** "Correctness" is subjective. Traditional metrics (Latency, Error Rate) are insufficient. You need "LLM-as-a-Judge" metrics to score "Correctness," "Hallucination Rate," and "Tone."

## Code

**Unit Test Assertion**

```python
# Unit Test Assertion
assert function(2, 2) == 4
```

**LLM-based Evaluation**

```python
# LLM-as-a-Judge
score = evaluator_llm.grade(
    input=question,
    output=agent_answer,
    ground_truth=expected_answer
)
# Returns a score (e.g., 0.85) and reasoning
assert score > 0.9
```

## In production

- Continuous evaluation in production is required to detect "drift" (model behavior changing over time due to updates or data changes).

## Key takeaway

Adapt: Testing is no longer binary. It is statistical. You are managing "Quality Assurance" via AI judges.

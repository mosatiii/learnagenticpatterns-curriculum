# 9. Learning & Adaptation

**Software engineering parallel:** CI/CD Pipelines / A/B Testing / Online Learning Systems

Read it on the site, with the interactive parts: https://learnagenticpatterns.com/patterns/learning-adaptation

## What it is

The ability of an agent to improve its performance over time based on feedback, user interactions, or new data, without full model retraining. Includes techniques like "In-Context Learning" (updating few-shot examples) or updating a knowledge base.

The ability of an agent to improve its performance over time based on feedback, user interactions, or new data, without full model retraining. This includes techniques like "In-Context Learning" (updating few-shot examples) or updating a knowledge base.

## How it maps to software you know

**Where it is the same.** Both represent the continuous improvement lifecycle of the system.

**Where it differs.** In SWE, improvement requires a code commit, build, and deploy cycle. In Agentic systems, improvement can happen dynamically at runtime. The agent can "learn" a new rule by adding it to its system prompt or memory store, instantly changing behavior without a deployment.

## Code

**Static Code Deployment**

```python
# Code logic is fixed until next deployment
def calculate_score(x):
    return x * 1.5
    # To change to 1.6, must redeploy.
```

**Adaptive Agent**

```python
# Agent updates its own 'few-shot' examples based on feedback
if user_feedback == "Bad response":
    # The system 'learns' by updating the prompt context for next time
    memory.add_negative_example(last_interaction)
    optimizer.update_prompt_instructions("Avoid using passive voice.")
```

## In production

- "Drift" is a major risk. An agent adapting to bad feedback (poisoning) can degrade quickly. Guardrails are needed to prevent the agent from learning incorrect behaviors.
- How do you version control "learned behaviors"? Evaluation of behavioral changes over time is a new engineering challenge.

## Key takeaway

Adapt: Software is no longer a static artifact; it is a living system. Observability must track "Behavioral Drift" in real-time.

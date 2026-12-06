# 4. Reflection

**Software engineering parallel:** Unit Testing / Code Review / Test-Driven Development (TDD) Loop

Read it on the site, with the interactive parts: https://learnagenticpatterns.com/patterns/reflection

## What it is

Enables an agent to critique its own output (or the output of another agent) to identify errors, hallucinations, or areas for improvement, and then iteratively refine the result. It acts as an internal feedback loop.

Reflection (or Self-Correction) enables an agent to critique its own output (or the output of another agent) to identify errors, hallucinations, or areas for improvement, and then iteratively refine the result. It acts as an internal feedback loop, significantly increasing the quality and robustness of the final output.

## How it maps to software you know

**Where it is the same.** Both exist to catch errors before final delivery. The "Red-Green-Refactor" loop in TDD is structurally analogous to the "Draft-Critique-Revise" loop in Reflection. It is a quality assurance gate embedded in the development/execution process.

**Where it differs.** Unit tests check against known, deterministic assertions (e.g., assert x == 5). Reflection checks against qualitative, ambiguous criteria (e.g., "Is this tone professional?", "Is this code secure?", "Does this argument make sense?") using an LLM as the judge. The "test" itself is probabilistic.

## Code

**Single Pass Generation**

```python
def generate_code(spec):
    return codegen_module.generate(spec)
    # If it's buggy, the user finds out later in production.
```

**Reflective Loop Architecture**

```python
def generate_robust_code(spec):
    # Draft Phase
    code = coder_agent.run(spec)

    # Reflection Loop (The "Code Review")
    for _ in range(MAX_RETRIES):
        # The Critic Agent acts as the Unit Test Suite
        critique = reviewer_agent.run(code)

        if critique.is_approved():
            return code
        else:
            # Feedback injection: The loop enables self-correction
            code = coder_agent.run(spec, feedback=critique.comments)

    raise MaxRetriesExceededError("Unable to generate valid code")
```

## In production

- Reflection is expensive in terms of time. It can double or triple latency depending on the number of reflection cycles permitted. It is a trade-off: higher latency for higher accuracy.
- Highly effective at reducing hallucinations. However, there is a risk of "degeneracy," where the agent critiques itself into a worse state or gets stuck in a loop of minor, inconsequential edits.
- Increases token usage significantly. Use cheaper models for the drafting phase and stronger, more reasoning-capable models for the critique phase to optimize costs.

## Key takeaway

Adapt: You are embedding the "Code Review" process directly into the runtime application. The system self-corrects before the human ever sees the output. You must design the "Critique Prompts" as carefully as you write unit tests.

# 18. Guardrails & Safety

**Software engineering parallel:** Input Validation / Firewalls / Security Policies (IAM) / Middleware

Read it on the site, with the interactive parts: https://learnagenticpatterns.com/patterns/guardrails-safety

## What it is

Architectural safeguards (input/output filters) to prevent agents from executing harmful actions, leaking PII, or deviating from policy. Ensures the agent stays "on rails."

Architectural safeguards (input/output filters) to prevent agents from executing harmful actions, leaking PII, or deviating from policy. It ensures the agent stays "on rails."

## How it maps to software you know

**Where it is the same.** Preventing bad data or malicious actions from compromising the system.

**Where it differs.** Guardrails must filter semantic risks (e.g., "Don't give financial advice," "Don't be rude") rather than just syntactic ones (e.g., "Drop SQL injection," "Validate Email format"). This often requires a separate, smaller LLM to act as the "Censor."

## Code

**Input Sanitization**

```python
# Input Sanitization
if not valid_email(input):
    raise Error("Invalid email")
```

**Semantic Guardrail**

```python
# Output Guardrail
response = agent.generate()

safety_check = guardrail_model.check(response)
if safety_check.contains_pii or safety_check.is_toxic:
    return "<response filtered>"
else:
    return response
```

## In production

- This is the "Firewall" of the AI age. Mandatory for enterprise compliance.
- Adds latency to every request. Must be optimized for speed while maintaining safety.

## Key takeaway

Adapt: Security is now probabilistic. You need "AI Firewalls" (Guardrail models) that can read and understand intent.

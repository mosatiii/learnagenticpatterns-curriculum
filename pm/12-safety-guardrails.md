# 12. Safety, Guardrails & Human Oversight

*Keeping agents safe in production*

Read it on the site, with the interactive parts: https://learnagenticpatterns.com/pm/safety-guardrails

Agents can go off-rails: generating harmful content, leaking PII, or taking unintended actions. Guardrails are architectural filters that check every input and output. Human-in-the-Loop inserts manual approval at critical decision points. This module covers the full safety stack that enterprise buyers will ask about first.

## Why it matters

This is your liability layer. One wrong agent action can create legal, financial, or reputational damage. The PM defines which actions need human approval, what content must be filtered, and how the agent behaves when encountering unexpected situations. Enterprise buyers will evaluate your safety architecture before they evaluate your features.

## Key decisions

- Which agent actions require human approval before execution?
- What content must be filtered (PII, harmful content, off-brand tone)?
- What is your escalation path when the agent encounters an edge case?
- How do you balance safety checks with response speed?

## Questions to ask engineering

- What guardrail models are we using for input/output filtering?
- How do we implement human-in-the-loop without blocking the UX?
- What is our error recovery strategy when tools or models fail?
- How do we audit agent actions for compliance?

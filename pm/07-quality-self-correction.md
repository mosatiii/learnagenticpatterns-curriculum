# 7. Quality & Self-Correction

*How agents check and improve their own work*

Read it on the site, with the interactive parts: https://learnagenticpatterns.com/pm/quality-self-correction

Agents can review their own output, spot errors, and try again. This is called Reflection. You can also have separate evaluator agents that score quality. This module teaches PMs how to define quality bars, design eval-driven development workflows, and balance reflection cycles with latency budgets.

## Why it matters

Without self-correction, agents produce first-draft quality every time. With reflection, they catch hallucinations, fix formatting, and improve accuracy. But each reflection cycle roughly doubles latency. The PM defines good enough for each feature and decides how many correction cycles are worth the wait. This module also introduces eval-driven development: write your evaluation criteria BEFORE you build the feature, just like writing acceptance criteria before development.

## Key decisions

- What quality bar must the agent meet before showing output to users?
- How many self-correction cycles are acceptable given your latency budget?
- Have you written evaluation criteria BEFORE building the feature?
- What does good enough mean for this specific feature and user segment?

## Questions to ask engineering

- What is our hallucination rate with and without reflection?
- How much latency does each reflection cycle add?
- Can we use a cheaper model for the critique/judge step?
- Do we have an automated eval pipeline running in CI/CD?

# 13. Measuring Agent Success

*Metrics, evaluation, and monitoring*

Read it on the site, with the interactive parts: https://learnagenticpatterns.com/pm/measuring-success

Traditional metrics (page views, click rates) do not capture agent quality. You need new metrics: task completion rate, hallucination rate, user satisfaction with agent output, cost per task, and latency percentiles. This module teaches PMs how to build an agent metrics dashboard, implement automated evaluation, and detect quality degradation.

## Why it matters

If you cannot measure it, you cannot improve it and you cannot justify investment to stakeholders. Agent quality is subjective and probabilistic: the same prompt might produce different results. You need automated evaluation pipelines that continuously score your agent's output, detect quality degradation, and alert when performance drops. This is how you build stakeholder confidence.

## Key decisions

- What are your primary success metrics (completion rate, accuracy, CSAT)?
- How do you define and detect hallucinations for your domain?
- What is your cost budget per agent task?
- How often should you evaluate agent quality (real-time vs. batch)?

## Questions to ask engineering

- What evaluation framework are we using?
- Can we set up automated quality scoring with LLM-as-a-Judge?
- What is our current hallucination rate and how do we track it?
- Do we have alerting for quality degradation in production?

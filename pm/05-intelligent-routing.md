# 5. Intelligent Routing

*Choosing the right path automatically*

Read it on the site, with the interactive parts: https://learnagenticpatterns.com/pm/intelligent-routing

Not every user request needs the same treatment. Routing classifies what the user wants and sends it to the best-fit handler: a cheaper model for simple questions, a specialized one for complex tasks. This is the single biggest lever for cost optimization in AI products and directly impacts your unit economics.

## Why it matters

A simple FAQ lookup does not need a $0.03/request frontier model. A $0.001 model works fine. But a complex multi-step analysis does need the expensive model. Smart routing can cut AI costs by 60–80% while maintaining quality where it matters. This module teaches PMs how to define routing categories, set cost tiers, and monitor misrouting rates.

## Key decisions

- What categories of requests does your product handle?
- Which categories justify expensive models vs. cheap ones?
- What is the acceptable misrouting rate before user experience degrades?
- Should you expose the routing decision to users (e.g., Using advanced analysis)?

## Questions to ask engineering

- What is our classification accuracy for routing decisions?
- What is the cost difference between our model tiers?
- Can we A/B test routing strategies to optimize cost vs. quality?
- How do we handle fallback when the cheap model underperforms?

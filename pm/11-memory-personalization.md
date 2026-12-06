# 11. Memory & Personalization

*Agents that remember and improve*

Read it on the site, with the interactive parts: https://learnagenticpatterns.com/pm/memory-personalization

Agents can maintain memory across conversations: remembering user preferences, past interactions, and learned behaviors. Short-term memory keeps track of the current conversation. Long-term memory persists across sessions, enabling true personalization. This module covers the architecture, compliance implications, and product design patterns for agent memory.

## Why it matters

Memory is what turns a generic AI into a personalized assistant. But it comes with real trade-offs: storing user data requires compliance (GDPR, SOC 2), memory retrieval adds latency, and agents can learn wrong things from bad interactions (drift). The PM defines data retention policies and decides what is worth remembering.

## Key decisions

- What should the agent remember across sessions vs. forget?
- How long should memories be retained (compliance implications)?
- Can users view, edit, or delete what the agent remembers about them?
- How do you prevent the agent from learning incorrect behaviors?

## Questions to ask engineering

- What is our memory storage architecture (vector DB, cache, etc.)?
- How do we handle PII in long-term memory?
- What is the latency cost of memory retrieval?
- How do we detect and correct behavioral drift over time?

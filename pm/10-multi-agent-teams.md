# 10. Multi-Agent Teams

*When one agent is not enough*

Read it on the site, with the interactive parts: https://learnagenticpatterns.com/pm/multi-agent-teams

Complex products may need multiple specialized agents working together: a researcher, a writer, a reviewer, like a team of digital employees. Each agent has a specific role and they pass work between each other through defined protocols. This module also introduces Google's Agent-to-Agent (A2A) protocol, which standardizes how agents from different systems communicate.

## Why it matters

Multi-agent systems are powerful but expensive and complex. Each conversation between agents burns tokens and adds latency. The PM decides whether the task complexity justifies multiple agents or if a single well-designed agent can handle it. Most products start with one agent and scale to multi-agent only when needed.

## Key decisions

- Does your use case genuinely need multiple agents or can one suffice?
- What are the distinct roles/specializations needed?
- Which topology (hub-spoke, pipeline, peer review, competitive) fits your workflow?
- What is the cost ceiling for multi-agent interactions?

## Questions to ask engineering

- What is the token cost per multi-agent conversation?
- How do we trace and debug issues across multiple agents?
- Can we start with a single agent and upgrade to multi-agent later?
- What orchestration framework are we using (CrewAI, LangGraph, AutoGen)?

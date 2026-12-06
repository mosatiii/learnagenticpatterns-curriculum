# 9. Tools, APIs & MCP Integrations

*How agents connect to real-world systems*

Read it on the site, with the interactive parts: https://learnagenticpatterns.com/pm/tools-apis-mcp

This module focuses on the tool use layer: how agents call external APIs, execute functions, and interact with real systems through MCP. With RAG covered separately in Module 8, this module concentrates on the action side: agents that do things in the real world, not just retrieve information.

## Why it matters

This is where agents go from neat demo to real product. An agent that can look up customer data, create tickets, send emails, and update your CRM is transformative. But every tool is a potential security risk and failure point. The PM must decide which tools to expose, what permissions to grant, and how to handle failures gracefully.

## Key decisions

- Which internal systems should the agent be able to access?
- What data should agents read vs. write? What actions are irreversible?
- What happens when an external tool fails mid-task?
- Are you using MCP for standardized integrations or custom API wrappers?

## Questions to ask engineering

- What tools are we exposing and what permissions do they have?
- How do we handle API failures or timeouts gracefully?
- Are we using MCP or custom integrations for tool connections?
- What is the latency cost of each tool call?

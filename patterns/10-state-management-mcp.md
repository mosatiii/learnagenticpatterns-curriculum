# 10. State Management (MCP)

**Software engineering parallel:** Interface Definition Language (IDL) / REST API Standards / USB-C Standard

Read it on the site, with the interactive parts: https://learnagenticpatterns.com/patterns/state-management-mcp

## What it is

A standardized protocol (Model Context Protocol) for connecting AI models to data sources and tools, ensuring consistent context and state exchange between systems. MCP acts as a universal translator between the LLM and external systems.

A standardized protocol for connecting AI models to data sources and tools, ensuring consistent context and state exchange between systems. MCP acts as a universal translator between the LLM and external systems.

## How it maps to software you know

**Where it is the same.** Both provide a standardized contract for interoperability. Just as USB-C allows any device to connect to any charger, MCP allows any AI agent to connect to any data repository (GitHub, Slack, Drive) without custom glue code.

**Where it differs.** MCP focuses specifically on exposing context (prompts, resources, tools) to LLMs, optimizing for the way models "read" interfaces (token-efficient schemas) rather than how compilers read code.

## Code

**Custom Glue Code**

```python
# Custom integration for every tool
def connect_to_github():
    # specific github logic...

def connect_to_slack():
    # specific slack logic...
```

**MCP Standard**

```python
# MCP Client connects to generic MCP Servers
# The client is agnostic to what the server actually is
client.connect(server="github-mcp-server")
client.connect(server="slack-mcp-server")

# Tools are auto-discovered and injected into the agent context
tools = client.list_tools()
agent.bind(tools)
```

## In production

- Drastically reduces the engineering effort to integrate new tools. Write the MCP server once, use it with any agent.
- Standardized protocols allow for centralized security policies (Pattern 18).

## Key takeaway

Adapt: Stop building custom connectors. Adopt standards (like MCP) that treat AI tools as "plug-and-play" peripherals.

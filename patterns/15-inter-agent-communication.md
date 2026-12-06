# 15. Inter-Agent Communication (A2A)

**Software engineering parallel:** Message Queues (RabbitMQ/Kafka) / API Contracts (REST/gRPC)

Read it on the site, with the interactive parts: https://learnagenticpatterns.com/patterns/inter-agent-communication

## What it is

Protocols and formats for autonomous agents to exchange messages, tasks, and state information to collaborate on a shared goal.

Protocols and formats for autonomous agents to exchange messages, tasks, and state information to collaborate on a shared goal.

## How it maps to software you know

**Where it is the same.** Decoupled components exchanging information to coordinate work.

**Where it differs.** Agents talk in natural language or structured JSON schemas representing "Intent" and "Content." The communication is often a negotiation ("Can you help with X?" "No, I am busy, ask Agent Y") rather than a command.

## Code

**Structured API Payload**

```python
// Structured API Payload
// POST /order
// { "id": 123, "action": "ship" }
```

**Agent Protocol**

```python
# Agent Protocol Message
{
    "sender": "SalesAgent",
    "recipient": "FulfillmentAgent",
    "content": "Client X wants the premium package. Can you verify stock?",
    "intent": "QUERY",
    "context_id": "session_789"
}
```

## In production

- Protocols like A2A (Agent-to-Agent) or Google's Agent protocols are emerging to standardize this handshake to prevent "Tower of Babel" scenarios.

## Key takeaway

Adapt: Define communication protocols and personas, not just data schemas. You are defining how digital employees talk to each other.

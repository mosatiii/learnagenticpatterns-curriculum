# 8. Memory Management

**Software engineering parallel:** Database / Caching / Session State Management

Read it on the site, with the interactive parts: https://learnagenticpatterns.com/patterns/memory-management

## What it is

Mechanisms for agents to store, index, and retrieve information over time, spanning short-term (conversation context) and long-term (knowledge base/episodic) history. This gives the agent a sense of continuity and identity.

Mechanisms for agents to store, index, and retrieve information over time, spanning short-term (conversation context) and long-term (knowledge base/episodic) history. This gives the agent a sense of continuity and identity.

## How it maps to software you know

**Where it is the same.** Persistence of state is crucial for both. Short-term memory ≈ RAM/Redis (Session Store); Long-term memory ≈ Disk/SQL/NoSQL (Persistent Store).

**Where it differs.** Agentic memory is often Vector-based (semantic similarity) rather than Key-Value or Relational. Retrieval is probabilistic (getting "relevant" memories based on embedding distance) rather than exact (getting "row ID 123").

## Code

**Explicit State Persistence**

```python
# Traditional Session
user_session = db.get_user_session(user_id)
last_action = user_session['last_action']
```

**Semantic Memory**

```python
# Vector Database Retrieval (Long-Term Memory)
relevant_memories = vector_db.similarity_search(
    query=current_user_input
)

# Inject memories into prompt context (Short-Term Memory Loading)
agent.run(
    input=current_user_input,
    context=relevant_memories
)
```

## In production

- Storing everything in context windows is expensive. Efficient RAG and summarization strategies are needed to manage the "Context Window Economy."
- Long-term memory risks storing PII indefinitely. Implementation of "Forgetting" mechanisms and strict data governance is required.

## Key takeaway

Adapt: Database schema design is replaced by "Information Retrieval Strategy." You don't just query data; you curate context. You must decide what the agent needs to know to be effective.

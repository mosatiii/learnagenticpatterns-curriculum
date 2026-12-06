# 14. Knowledge Retrieval (RAG)

**Software engineering parallel:** Database Querying / Search Index Integration (Elasticsearch)

Read it on the site, with the interactive parts: https://learnagenticpatterns.com/patterns/knowledge-retrieval-rag

## What it is

Retrieval-Augmented Generation (RAG) equips agents with the ability to query external knowledge bases (Vector DBs, Search Indices) to ground their answers in fact and access proprietary data.

Retrieval-Augmented Generation (RAG) equips agents with the ability to query external knowledge bases (Vector DBs, Search Indices) to ground their answers in fact and access proprietary data.

## How it maps to software you know

**Where it is the same.** Fetching data from storage to populate a view or answer a request.

**Where it differs.** RAG involves semantic search (vector embeddings) rather than keyword match. It creates a prompt context, not just a data object. The "Schema" is the semantic meaning of the data chunks.

## Code

**SQL Query**

```python
-- SQL Query
SELECT answer FROM faq WHERE topic = 'pricing';
```

**Agentic RAG**

```python
# Semantic Retrieval
docs = retriever.get_relevant_documents(
    "What is the pricing model?"
)

# Augment Context
prompt = f"Context: {docs}\nQuestion: What is the pricing model?"

# Generate Answer
response = llm.generate(prompt)
```

## In production

- You must evaluate the Retrieval (Did we get the right doc?) and the Generation (Did the LLM use the doc correctly?). This is known as "RAG Triad" evaluation.
- Vector search + LLM generation is slower than a DB lookup. Latency optimization requires careful indexing and caching strategies.

## Key takeaway

Adapt: "Data Access Layer" now implies Vector DBs and Embedding Models. You are optimizing for "Context Relevance," not just query performance.

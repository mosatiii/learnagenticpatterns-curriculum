# 8. RAG & Knowledge Systems

*How your agent knows what your company knows*

Read it on the site, with the interactive parts: https://learnagenticpatterns.com/pm/rag-knowledge-systems

Retrieval-Augmented Generation (RAG) is the most common architecture pattern in production AI products. It lets your agent search your company's documents, databases, and knowledge bases to ground its responses in real, accurate information rather than relying solely on its training data. This module gives PMs the complete picture: what RAG is, when to use it vs. alternatives, how to evaluate retrieval quality, and the common failures to test for.

## Why it matters

Almost every enterprise AI feature needs RAG. If your agent answers questions about your product, searches internal documentation, or references company data, RAG is involved. PMs who do not understand RAG cannot evaluate whether their agent's answers are good or debug why they are wrong. This is the single most important architecture concept for most PM use cases.

## Key decisions

- Does your feature need RAG, fine-tuning, or can a large context window suffice?
- What documents and data sources should the agent have access to?
- How often does your knowledge base change, and what is your update pipeline?
- What retrieval quality metrics (recall, precision) are acceptable for your use case?
- Have you tested for the 5 common RAG failure modes?

## Questions to ask engineering

- What is our current retrieval accuracy (recall and precision)?
- What chunk size and overlap are we using, and have we tested alternatives?
- How do we handle document updates in the knowledge base?
- What vector database are we using and what are the scaling implications?

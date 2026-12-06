# 2. Routing

**Software engineering parallel:** Load Balancer / API Gateway / Strategy Pattern

Read it on the site, with the interactive parts: https://learnagenticpatterns.com/patterns/routing

## What it is

Dynamically directing a user request to the most appropriate specialized agent, model, or processing path based on the semantic intent and complexity of the query. A "Router" classifies the input and delegates execution to a downstream handler optimized for that specific task.

Routing involves dynamically directing a user request to the most appropriate specialized agent, model, or processing path based on the semantic intent and complexity of the query. Instead of a single general-purpose model handling everything, a "Router" (often a smaller, faster model) classifies the input and delegates execution to a downstream handler optimized for that specific task.

## How it maps to software you know

**Where it is the same.** Both mechanisms exist to optimize resource usage, enforce separation of concerns, and ensure that a request is handled by the component best suited for it. Just as an API Gateway inspects a request header or URL path to route traffic to the correct backend microservice, an Agentic Router inspects the meaning of a prompt to route it to the correct downstream agent.

**Where it differs.** Traditional routing is rule-based and syntactic (RegEx, URL paths, headers). Agentic routing is semantic; it requires an LLM call or a vector similarity search to classify intent. This introduces a probabilistic element at the very entry point of the system, the router itself can "misunderstand" the destination.

## Code

**Traditional Rule-Based Routing**

```python
# Rule-based routing
def route(request):
    if request.path.startswith("/billing"):
        return billingService.handle(request)
    elif request.path.startswith("/support"):
        return supportService.handle(request)
    else:
        return defaultService.handle(request)
```

**Semantic Routing Architecture**

```python
# Agentic Routing
def route_request(user_query):
    # The Router is an Agent (or a classifier) itself
    # It decides the 'Strategy' at runtime
    intent = classification_agent.invoke(
        prompt="Classify intent: BILLING, SUPPORT, or GENERAL?",
        input=user_query
    )

    if intent == "BILLING":
        # Route to a model fine-tuned for financial data
        return billing_agent.run(user_query)
    elif intent == "SUPPORT":
        # Route to a RAG-equipped agent with technical docs
        return support_agent.run(user_query)
    else:
        # Route to a general-purpose frontier model
        return general_agent.run(user_query)
```

## In production

- Using a frontier model (e.g., GPT-4) for the routing step is often overkill and expensive. A best practice is to use a smaller, faster model (e.g., fine-tuned Llama 3, Gemini Flash) or even a simple BERT classifier for the routing step to minimize overhead.
- The router is a single point of failure. If it misclassifies, the user gets a wrong answer even if the downstream agents are perfect. You must evaluate the router using a Confusion Matrix to track misclassifications (e.g., Support queries routed to Billing).

## Key takeaway

Adapt: The "Controller" in your MVC architecture is now an AI. You are architecting a system where control flow is determined by natural language classification, not hard-coded logic paths. You must verify the accuracy of this "Semantic Switch."

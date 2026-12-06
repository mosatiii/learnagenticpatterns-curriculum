# 1. Prompt Chaining

**Software engineering parallel:** Pipe and Filter Architecture / Chain of Responsibility Pattern

Read it on the site, with the interactive parts: https://learnagenticpatterns.com/patterns/prompt-chaining

## What it is

The foundational design pattern where a complex task is decomposed into a linear sequence of smaller, discrete LLM calls. The output of one step becomes the input (context) for the next step.

Prompt Chaining is the foundational design pattern where a complex task is decomposed into a linear sequence of smaller, discrete LLM calls. The output of one step becomes the input (context) for the next step. By breaking a monolithic prompt into a chain, the system reduces the cognitive load on the model for any single inference, significantly improving accuracy, adherence to instructions, and reliability. It allows for intermediate "gates" where deterministic code can validate outputs before passing them to the next link in the chain.

## How it maps to software you know

**Where it is the same.** Both patterns rely on passing data sequentially through processing nodes. Each node acts independently, having a single responsibility (SRP). The system is composed of modular components that can be tested and optimized in isolation.

**Where it differs.** In SWE, the transformation is deterministic (bytes in, bytes out) and the interface is rigid (data types). In Prompt Chaining, the transformation is probabilistic (text in, text out). The "interface" between nodes is natural language, which is "fuzzy" and unstructured. This necessitates a new type of "Type Safety", often implemented via intermediate parsing or "Guardrail" agents, to ensure the next node receives intelligible input.

Further reading on the parallel:

- [Pipes and Filters pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/pipes-and-filters), Microsoft Azure Architecture Center
- [Chain of Responsibility](https://refactoring.guru/design-patterns/chain-of-responsibility), Refactoring Guru

## Code

**Traditional Monolithic Logic**

```python
def process_user_request(request):
    # One giant function trying to do everything
    # High complexity, hard to debug, prone to spaghetti code
    data = extract_entities(request)
    sentiment = analyze_sentiment(data)
    summary = summarize_text(data)
    response = formulate_response(summary, sentiment)
    return response
```

**Agentic Prompt Chain Architecture**

```python
# Agentic Architecture using LangChain-style pseudocode
class PromptChain:
    def execute(self, user_query):
        # Step 1: Extraction Agent (The "Filter")
        # Objective: Clean and structure the raw input
        context = llm.invoke(
            prompt="Extract entities and intent...",
            input=user_query
        )

        # Validation Gate (Traditional Code)
        if not self.validate_structure(context):
            raise ValueError("Step 1 failed extraction")

        # Step 2: Analysis Agent (The "Processor")
        # Objective: Perform the core reasoning task
        analysis = llm.invoke(
            prompt="Analyze sentiment and key themes...",
            input=context
        )

        # Step 3: Synthesis Agent (The "Formatter")
        # Objective: Draft the final human-readable response
        final_response = llm.invoke(
            prompt="Draft reply based on analysis...",
            input=analysis
        )
        return final_response
```

## In production

- Latency is additive. Total Latency = Sum(Step_1...Step_N). Chains can become slow if they grow too long. Engineers must optimize prompt length (input tokens) and generation length (output tokens) at each step to maintain responsiveness.
- Error propagation is a significant risk. If Step 1 hallucinates or fails to extract the correct context, Step 2 processes garbage ("Garbage In, Garbage Out"). Validation gates between steps are not optional; they are critical reliability engineering.
- While multiple calls increase request count, breaking a task down can actually reduce total token usage compared to a massive, multi-turn conversation that requires re-reading a huge context window for every minor correction.

## Key takeaway

Unlearn: The instinct to write a "Mega-Function" or a "Mega-Prompt" that handles all edge cases.

Adapt: Think in terms of "Semantic Micro-Transactions." Break reasoning down into atomic units of work. Architect your prompt chains like you architect a data pipeline: Step A → Validate → Step B → Transform → Step C.

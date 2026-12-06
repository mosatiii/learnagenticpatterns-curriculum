# 5. Tool Use

**Software engineering parallel:** Adapter Pattern / Proxy Pattern / Dependency Injection

Read it on the site, with the interactive parts: https://learnagenticpatterns.com/patterns/tool-use

## What it is

Extends the capabilities of an LLM by allowing it to interact with the external world (APIs, databases, calculators, software environments) to perform actions or retrieve data not present in its parametric memory. Transforms the LLM from a text generator into a system controller.

Tool Use (or Function Calling) extends the capabilities of an LLM by allowing it to interact with the external world (APIs, databases, calculators, software environments) to perform actions or retrieve data that is not present in its parametric memory. This transforms the LLM from a text generator into a system controller.

## How it maps to software you know

**Where it is the same.** Just as the Adapter pattern wraps an incompatible interface (like a 3rd party API) to make it usable by a client class, Agentic Tool Use wraps an external API (like a weather service or SQL database) into a schema (JSON) that the LLM can "understand" and "call."

**Where it differs.** In SWE, the developer writes the code to call the API explicitly (service.call()). In Agentic Design, the developer defines the interface (the tool definition), and the Agent decides when and how to call it based on the conversation context. This is Inversion of Control at the logic level, the runtime decides the execution path, not the programmer.

## Code

**Hardcoded Integration**

```python
def get_weather(city):
    # Developer decides this is always called here
    data = requests.get(f"api.weather.com/{city}")
    return parse(data)

def main():
    print(get_weather("Tokyo"))
```

**Agentic Tool Use**

```python
# Tool Definition (The "Adapter")
weather_tool = Tool(
    name="get_weather",
    description="Get current weather for a city. Input should be a city name.",
    func=call_weather_api
)

# The Agent decides IF/WHEN to call it
agent = initialize_agent(tools=[weather_tool], llm=llm)

# The user prompt triggers the tool usage implicitly
result = agent.run("What should I wear in Tokyo today?")
# Internal Logic:
# 1. Thought: "I need to know the weather in Tokyo."
# 2. Action: Call tool 'get_weather' with arg 'Tokyo'
# 3. Observation: "It is 15C and raining."
# 4. Final Answer: "Wear a raincoat."
```

## In production

- Read-only tools (GET requests) are generally safe. Write-enabled tools (POST/DELETE, "Delete User", "Transfer Funds") require strict Guardrails (Pattern 18) and Human-in-the-Loop (Pattern 13) validation.
- If the tool API changes, the agent breaks. Robust error handling (Pattern 12) is needed to inform the agent that the tool failed so it can try an alternative strategy rather than hallucinating a result.

## Key takeaway

Unlearn: "I write the logic that calls the function."

Adapt: "I write the function description so the Agent knows how to use it." You are writing API documentation for a machine reader. The quality of your tool description determines the reliability of the system.

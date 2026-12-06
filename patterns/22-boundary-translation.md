# 22. Boundary Translation

**Software engineering parallel:** Anti-Corruption Layer / Adapter / Facade

Read it on the site, with the interactive parts: https://learnagenticpatterns.com/patterns/boundary-translation

## TL;DR

A third-party tool's contract is not your agent's contract. Put a translation layer at every boundary you do not own, any MCP server, any API behind a function call, so their broken types, overloaded return values and silent failures never reach your agent's reasoning.

## What it is

Boundary Translation puts a layer of your own between the agent and any tool you do not control. The layer owns the contract the agent sees: it normalizes what goes out, classifies what comes back, and guarantees that every outcome, including failure, maps to a state the agent knows how to act on. It applies to every modality: an MCP server behind a coding agent, a vendor API behind a background workflow, a retriever behind a chat agent. The boundary is the subject, not the agent on this side of it.

## Where it comes from

This is an old idea pointed at a new boundary. Domain-driven design has used the Anti-Corruption Layer since 2003 to stop a legacy system's model leaking into a new one, and Thoughtworks and AWS have both applied it to MCP servers for the translation of shape and vocabulary. This pattern takes the other half: what the layer says when the tool cannot answer. The foreign model is an external tool's return contract, the domain being protected is the agent's reasoning, and a leak does not throw. It speaks.

## The flow

```
Agent  ──▶  Boundary Layer  ──▶  Third-party tool
                  │
                  ├─ normalize input
                  ├─ call upstream
                  ├─ classify result
                  └─ emit one enumerated verdict
Agent  ◀──────────┘

The agent never touches the upstream tool. The layer emits one of a fixed set of states, never a raw response.
```

## How it maps to software you know

**Traditional.** A system integrating with a legacy or third-party model puts an Anti-Corruption Layer between them, so the foreign model's assumptions never leak into the domain you control.

**Agentic.** The agent's reasoning is the domain being protected. A leaked bad value does not throw an exception. It becomes a confident sentence spoken to a user.

**Where it is the same.** Both translate at the edge. Both refuse to let an upstream model's shape dictate an internal one. Both let you ship without waiting on the other team.

**Where it differs.** A classical ACL protects a data model, and corruption shows up as a bug you can catch in a test. Here, corruption shows up as a plausible answer. There is no stack trace for an agent that was told false and said "that isn't covered."

How far the damage travels depends on where the agent sits. A coding agent writes bad code and review catches it. A background agent writes bad data and someone finds it next week. A real-time agent says it out loud to a person who acts on it. Same defect, different blast radius, and the layer is the same in all three.

Further reading on the parallel:

- [Anti-Corruption Layer pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/anti-corruption-layer), Microsoft Azure Architecture Center
- [Anticorruption Layer, in the Domain-Driven Design reference](https://www.domainlanguage.com/ddd/reference/), Eric Evans, Domain Language
- [Your agent skill is not an anti-corruption layer (the ACL applied to MCP, for schema and vocabulary)](https://www.thoughtworks.com/insights/blog/generative-ai/your-agent-skill-not-anti-corruption-layer), Thoughtworks
- [Rediscovering Domain-Driven Design, one MCP server at a time](https://dev.to/aws/rediscovering-domain-driven-design-one-mcp-server-at-a-time-1i79), AWS, on dev.to

## Code

**The agent trusts the tool's contract**

```python
# The upstream tool returns a bare boolean.
result = await tools.coverage_check(treatment=user_term)

# One False is doing four jobs here: the real no, the unmatched word,
# the failed lookup, and the thrown error. The agent cannot tell them
# apart, so an outage becomes a confident no to a customer.
if result:
    await agent.say("Yes, that's covered. Let's get you booked.")
else:
    await agent.say("Sorry, that isn't covered under your plan.")
```

**The boundary owns the contract**

```python
VERDICTS = ("covered", "not_covered", "unresolved", "lookup_failed")

async def check(term: str) -> Verdict:
    key = normalize(term)                      # lowercase, trim, strip punctuation

    try:
        catalogue = await cache.get_or_fetch(tools.list_covered_treatments)
    except (UpstreamError, TimeoutError):
        return Verdict("lookup_failed")        # never invent a verdict from a failure

    match = resolve(key, catalogue)            # see the matching ladder below
    if match is None:
        return Verdict("unresolved")           # ask, do not refuse
    if match.split:                            # a category covering both covered and not
        return Verdict("unresolved", candidates=match.covered)

    return Verdict("covered" if match.covered else "not_covered",
                   canonical=match.name)
```

**The resolve ladder**

1. Normalize: lowercase, trim, strip punctuation, collapse whitespace.
2. Category match: callers speak in categories, and categories are usually a field you already have.
3. Exact and singular or plural name match.
4. Alias and synonym map: small, versioned, hand-maintained.
5. Hypernym expansion: a parent term resolved through its members.
6. Fuzzy fallback with a confidence threshold. Below the threshold, return unresolved, never a false no.

## The agent's reasoning trace

```
Caller: "is physio covered?"
  → normalize            "physio"
  → category match       miss
  → name match           miss
  → alias map            physio → physiotherapy
  → hypernym expansion   physiotherapy → {assessment, treatment}
  → both covered         → covered, canonical "physiotherapy"
Agent: proceeds with the booking
```

## In production

- Classify every failure kind, and look at the distribution. Instrument the boundary by failure kind, not just success and error. The shape of the failures is the diagnosis. The most dangerous class is the upstream that returns an error dressed as a valid response: a gateway 5xx delivered with a 200 body, an empty result that looks like a real negative, a tool that errors by returning nothing at all. Those are invisible without a layer that is looking for them, whatever protocol they arrive over.
- Uncertainty needs its own state. Most broken integrations are broken because the contract has nowhere to put "I don't know." Collapsing unknown into no is what turns a matching gap into a lost customer. Give uncertainty a state, and make the agent's behaviour for that state a question rather than a refusal.

## Key takeaway

Old mindset: Call the tool, branch on what it gives you.

New mindset: Decide what your agent is allowed to believe, then build the layer that guarantees it.

## Questions

**Isn't this just an adapter?**

An adapter changes shape. This changes meaning. An adapter would still hand your agent one boolean; the point here is that the boolean cannot express what the agent needs to know, so the layer replaces the contract rather than reformatting it.

**Why not just fix the upstream tool?**

Often you should, and often you cannot: it belongs to another team, another company, or another release cycle. Building the layer means your deployment stops depending on their timeline. When they do fix their tool, you point the layer at it and the agent never notices.

**Is this only for MCP tools?**

No. Reach for it at any boundary where something you do not control feeds something that reasons. A retriever that returns the same empty list for "nothing matched" and "the index is down." A vendor API where a declined payment and a timeout both surface as a failed call. A second agent whose output format drifts between releases. A legacy enterprise system wrapped as a tool, where the wrapper inherits forty years of someone else's conventions. A multi-vendor tool catalogue where each vendor signals errors differently and your agent has to treat them all alike. The question is always the same: can the thing on the other side express every outcome my agent needs to distinguish? When the answer is no, the layer is where you fix it.

**How many states should the verdict have?**

As few as map to genuinely different agent behaviour. Four is common: proceed, decline, ask, and transfer. If two states produce the same action, collapse them. If one state is being used for two actions, you have the problem this pattern solves.

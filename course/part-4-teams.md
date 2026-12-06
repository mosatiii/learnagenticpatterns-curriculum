# Part 4: Teams

Many agents, and when not to

5 lessons, 1 h 10 min.

| # | Lesson | Minutes |
|---|---|---|
| 4.1 | Multi agent collaboration: the two agents that agreed on the wrong answer | 14 |
| 4.2 | Inter agent communication: the message that lost the unit | 14 |
| 4.3 | Parallelization: the race that corrupted the state | 14 |
| 4.4 | Prioritization and cost: the budget the agent ignored | 14 |
| 4.5 | When an agent is the wrong answer: the script that should have been a script | 14 |

## 4.1 Multi agent collaboration: the two agents that agreed on the wrong answer

*A writer agent picked a stale page, the reviewer agent saw only the draft, and two votes for the wrong answer looked like certainty.*

About 14 minutes. Read it on the site: https://learnagenticpatterns.com/course/multi-agent-collaboration-the-two-agents-that-agreed

**Trace: Support team: writer, reviewer and orchestrator on one refund question**

```
 1 USER   How long is the refund window on the Pro plan?
 2 LLM    orchestrator: plan: writer drafts from the help pages, reviewer checks the draft, send when both agree
 3 TOOL   search(q="Pro plan refund window") -> policy page (2024-05): "30 days"; changelog (2026-03): "Pro refund window is now 14 days"
 4 LLM    writer: draft: "The refund window on the Pro plan is 30 days."
 5 LLM    orchestrator -> reviewer: "Check this draft: 'The refund window on the Pro plan is 30 days.'"
 6 LLM    reviewer: "Checked. 30 days is correct."
 7 TOOL   send_reply(to=customer, body=draft) -> sent
 8 DONE   status: success, agreement: 2 of 2
```

Broken at line 5. The orchestrator handed the reviewer the draft with no question and no sources. A reviewer that only sees a conclusion can only agree with it or guess. It agreed, the wrong answer got a second vote, and the run called that certainty.

### What broke

A support team is two agents and an orchestrator. The writer drafts an answer from the help pages. The reviewer checks the draft. The orchestrator runs both and sends the reply when they agree. On Thursday a customer asked how long the refund window is on the Pro plan. The writer searched, found the 2024 policy page that says 30 days, and missed the March 2026 changelog that cut it to 14 days for Pro. The orchestrator passed the draft to the reviewer. The reviewer wrote: "Checked. 30 days is correct." The reply went out. The run ended with status success and the log said agreement 2 of 2.

The customer asked for a refund on day 20 and was refused. Two agents had agreed, and both were wrong. The trace below is eight lines.

### Why it broke

Look at line 5. The orchestrator gave the reviewer the draft and nothing else. No question, no sources, no changelog. A reviewer that sees only a conclusion can do one of two things: agree with it, or guess. It agreed, in confident words, because that is what a model does with a plausible sentence and no evidence.

The deeper problem is that the two agents were not independent. Same model, same help pages, and the second one read the first one's answer. Their errors were correlated, so a second vote added almost no information. The Berkeley study "Why do multi agent LLM systems fail?" (Cemri and others, March 2025) looked at seven frameworks over more than 200 tasks and sorted the failures into 14 modes in three groups: specification problems, inter agent misalignment, and weak task verification. This run is the third group. The verifier existed, and it verified nothing.

### What a senior engineer does

Give the reviewer the question and the sources, not the draft. Make it derive its own answer, then compare the two answers in code. If they match, send. If they differ, the run stops and a person reads both. Disagreement is the signal you built the second agent to produce, so do not hide the evidence from it.

Then ask whether the second agent is needed at all. The check that would have caught this is not a model: the two pages have dates, and the newer one wins. A one line rule beats a second opinion that costs a full model call. Anthropic's post on its research system (June 2025) is the best public account of a team that does earn its cost: a lead agent on Claude Opus 4 with subagents on Claude Sonnet 4 beat a single Opus 4 agent by 90.2 percent on their internal research eval. The same post says the win came from breadth, many subagents searching different things at once, and that domains where every agent needs the same context, or where the steps depend on each other, are not a good fit. A refund question is one lookup. It did not need a team.

When a team is the right call, write each subagent a job description: the objective, the output format, the tools it may use, and where its job ends. Vague tasks make subagents duplicate work or wander. The same post describes early versions spawning 50 subagents for simple queries.

### What to say in the interview

When the round is "single agent or a team, defend it", start with the shape of the work. A team earns its cost when the work splits into parts that can run at the same time and do not need each other's context. It costs more tokens, adds more things that can break, and the agents can agree on a wrong answer. If an interviewer shows you a run like this one: "Line 5. The reviewer got the conclusion and no evidence, so its agreement meant nothing. I would give it the sources, compare the two answers in code, and route disagreement to a person. And I would ask whether a date check makes the reviewer unnecessary."

### Stop and think

**Q.** The reviewer agreed with a wrong draft. What should the orchestrator have given it instead, and what happens when the two answers differ?

**A.** The question and the sources, not the draft. The reviewer derives its own answer, code compares the two, and a difference stops the run and sends both answers to a person. Agreement is only worth something when the two answers were reached independently.

### In the interview

**Q.** Single agent or a team for this? Defend it.

**Strong answer.** I start with the shape of the work. A team pays off when the task splits into parts that can run at the same time and do not need each other's context, like research across many sources. Anthropic's research system got a 90 percent gain on its eval that way, at about 15 times the tokens of a chat. For a single lookup with one answer I would use one agent and a code check, because a second agent that reads the first one's draft adds cost and no independence. If the work has tight dependencies between steps, or every part needs the same context, one agent again. So: a team for breadth, one agent for depth, and in either case the verification step is code or a person, not another vote from the same model.

**Weak answer.** I would use a team because specialised agents are more accurate, and a reviewer agent catches the writer's mistakes. This misses that two agents on the same model with the same inputs make the same mistakes, and a reviewer that sees the draft will mostly agree with it.

### Sources

- [How we built our multi-agent research system, Anthropic](https://www.anthropic.com/engineering/multi-agent-research-system) (2025-06-13)
- [Why Do Multi-Agent LLM Systems Fail? Cemri et al., arXiv 2503.13657](https://arxiv.org/abs/2503.13657) (2025-03)
- [Building effective agents, Anthropic: orchestrator-workers and voting](https://www.anthropic.com/research/building-effective-agents) (2024-12-19)

## 4.2 Inter agent communication: the message that lost the unit

*A supply agent answered with a bare number, the support agent read weeks as days, and the customer was promised a delivery that could not happen.*

About 14 minutes. Read it on the site: https://learnagenticpatterns.com/course/inter-agent-communication-the-message-that-lost-the-unit

**Trace: Support agent asks the supply agent for a restock time**

```
 1 USER   When will order 5531 ship? It says out of stock.
 2 LLM    support agent -> supply agent: "Restock time for SKU 4411?"
 3 TOOL   get_purchase_order(sku="4411") -> {"eta": 6, "unit": "weeks", "po": "PO-2291"}
 4 LLM    supply agent -> support agent: "ETA for SKU 4411: 6"
 5 LLM    support agent: reply: "Good news, your order ships in about 6 days."
 6 TOOL   send_email(to=customer, body=reply) -> sent
 7 DONE   status: success
```

Broken at line 4. The tool gave the agent the unit and the agent wrote a sentence that dropped it. A free text message has no required fields, so nothing on the other side could notice. The support agent filled the gap with a guess.

### What broke

Two agents share a support queue. The support agent talks to customers. The supply agent reads purchase orders and knows when stock arrives. They talk to each other in plain text, because that was the easiest thing to build. On Monday a customer asked when order 5531 would ship. The item was out of stock. The support agent asked the supply agent for the restock time. The supply agent called the purchase order tool, got back an ETA of 6 with the unit weeks, and replied: "ETA for SKU 4411: 6". The support agent wrote to the customer: "Good news, your order ships in about 6 days."

Six weeks later the order shipped. The customer had cancelled on day 10 and left a one star review. The trace is seven lines and the mistake is on line 4.

### Why it broke

The supply agent had the unit. The tool gave it. Then the agent wrote a sentence, and the sentence dropped it. Nothing on the receiving side could notice, because a sentence has no required fields. The support agent filled the gap with the most useful guess, days, and moved on. This is what free text between agents does: it is a lossy channel with no schema, and every hop is a chance to lose a field.

The oldest version of this bug is not in software agents. In September 1999 NASA lost the Mars Climate Orbiter. The mishap board's report of November 10, 1999 traced it to a ground file that gave thruster data in pound force seconds where the navigation software expected newton seconds, a factor of 4.45. A number crossed a team boundary without its unit and a spacecraft went into the atmosphere. The teams were people. The failure was the message.

Agent protocols exist to stop this. Google announced A2A on April 9, 2025 with more than 50 partners. Its core objects are an Agent Card (what an agent can do), a Task, Messages, and Parts, where a Part has a declared content type: text, a file, or structured data. The point of a data Part is that a number arrives as a named field, not as a word in a sentence. MCP does the same on the tool side: a tool result has a schema. Neither protocol will save you if your agents still talk in prose on top of it.

### What a senior engineer does

Write the contract first. The reply to a restock question is an object: sku, eta_value, eta_unit, source_po, as_of. Required fields are required. The receiving agent does not read the object. Code validates it, and a missing unit is a rejected message, logged, with the run stopped or retried. Then the support agent gets a sentence built from the validated object, by code, with the unit written out.

Keep the question structured too. "Restock time for SKU 4411?" becomes an intent of restock_eta with a sku field. Both sides log the exact message they sent and received, so when something is wrong you can see which hop lost the field. The Berkeley failure study puts inter agent misalignment, which includes information lost or withheld between agents, as one of its three groups of failure modes. It is common because it is easy. Prose is the default output of a model, and you have to decide not to use it.

The cost is a schema per message type and one validation function. In return every message between agents is as checkable as an API call, which is what it is.

### What to say in the interview

"Line 4. The supply agent had the unit from the tool and dropped it in a free text reply, and the support agent guessed days. I would make the message a typed object with eta_value and eta_unit required, validate it in code on receipt, and reject anything incomplete." If they ask about A2A or MCP, say that both give you typed parts and schemas, and that the win is only real when your agents stop passing prose.

### Stop and think

**Q.** The supply agent's reply was a sentence. What shape should it have had, and where is the check that catches a missing unit?

**A.** A typed object: sku, eta_value, eta_unit, source_po, as_of, with the unit required. The check is code on the receiving side that validates the object before any agent reads it. A message with no unit is rejected and logged, not interpreted.

### In the interview

**Q.** Two of your agents hand work to each other. How do they talk, and what happens when a message is wrong?

**Strong answer.** They do not talk in prose. Every message type has a schema, the same way two services would, and the fields that matter are required: the identifier, the value, the unit, the source, the time. The sending agent fills the object, often from a tool call that already returns one. Code on the receiving side validates it before the model sees it, and a bad message is rejected and logged with both sides of the exchange. I had a run where a restock time lost its unit between two agents and a customer was told days instead of weeks. The fix was one schema and one validator. If the system spans vendors I would use A2A, because its Parts carry a content type, but the discipline is the same inside one codebase.

**Weak answer.** I would make the agents' prompts clearer about including units and ask them to double check each other's messages. This leaves the check inside the model, which is the thing that dropped the unit. A schema and a validator in code do not forget.

### Sources

- [Announcing the Agent2Agent Protocol (A2A), Google for Developers](https://developers.googleblog.com/en/a2a-a-new-era-of-agent-interoperability/) (2025-04-09)
- [A2A protocol repository and specification](https://github.com/a2aproject/A2A) (2025)
- [Mars Climate Orbiter Mishap Investigation Board, Phase I report, NASA](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf) (1999-11-10)
- [Why Do Multi-Agent LLM Systems Fail? Cemri et al., arXiv 2503.13657](https://arxiv.org/abs/2503.13657) (2025-03)

## 4.3 Parallelization: the race that corrupted the state

*Two workers edited the same report at the same time, each from the version it had read, and the second save erased the first.*

About 14 minutes. Read it on the site: https://learnagenticpatterns.com/course/parallelization-the-race-that-corrupted-the-state

**Trace: Quarterly report, two workers updating one document in parallel**

```
 1 USER   Update the Q3 report with the new revenue and cost figures.
 2 SYSTEM orchestrator: fan out: worker A (revenue), worker B (costs); shared doc q3-report
 3 TOOL   A: read_doc(id="q3-report") -> version 7
 4 TOOL   B: read_doc(id="q3-report") -> version 7
 5 TOOL   A: write_doc(id="q3-report", body=<v7 with new revenue>) -> saved version 8
 6 TOOL   B: write_doc(id="q3-report", body=<v7 with new costs>) -> saved version 9
 7 LLM    orchestrator: "Both sections updated."
 8 DONE   status: success
```

Broken at line 6. Worker B wrote a whole document built from version 7, after A had already saved version 8 with the new revenue. The write tool accepted it, and the new revenue was gone. Nothing in the run failed, so nothing said so.

### What broke

A reporting agent builds the quarterly summary. To make it fast, the orchestrator fans out two workers: one updates the revenue section, one updates the costs section. Both run at once. Each worker reads the whole document, edits its section, and writes the whole document back. On the last day of the quarter worker A read version 7, worker B read version 7, A saved version 8 with the new revenue, and B saved version 9 with the new costs, built from version 7. Version 9 has the new costs and the old revenue. The orchestrator reported both sections updated. The run ended with status success.

The finance lead found the stale revenue number in the board deck. Nobody could tell when it had reverted, because the log said both updates succeeded. They had. One of them was then overwritten.

### Why it broke

Line 6 is the write that erased the other write. B's document was built from a snapshot that was already stale, and the write tool accepted it. This is a lost update, the oldest race there is, and it has nothing to do with language models. Two writers, one shared value, no coordination.

It happened because parallel work was added to a design made for one worker. Anthropic's "Building effective agents" (December 2024) describes parallelization in two forms: sectioning, where a task is split into independent subtasks that run at the same time, and voting, where the same task runs several times. The word that matters is independent. Two workers that write the same document are not independent, however different their sections are.

Frameworks know this. LangGraph refuses the ambiguous case: if two parallel nodes write the same state key in one step and the key has no reducer, it raises InvalidUpdateError rather than guess which write wins. That is the good default. Silent last write wins is the bad one, and a plain write_doc tool gives you exactly that.

### What a senior engineer does

Three fixes, in order of preference. First, change what the workers write. Each worker returns only its section as a structured result: the section name and the new body. The orchestrator merges the two sections into the document with one write, in code. The workers never touch the shared document. This is sectioning done properly, and it is how a reducer works: the parallel branches produce values, one function combines them.

Second, if workers must write to a shared store, make the write conditional. The read returns a version. The write carries the version it was based on, and the store rejects it if the current version has moved. HTTP has done this for years with ETags and If-Match; RFC 9110 section 13.1.1 defines the header. The rejected worker re-reads and retries, or gives up and reports. A lost update becomes a visible conflict.

Third, if neither is possible, do not parallelize that step. Run revenue, then costs. The time saved by running two model calls at once is seconds. The time lost finding a reverted number in a board deck is a day.

Whatever you pick, tag every write with the worker and the run, so when the trace shows two saves you can see which one came from which snapshot.

### What to say in the interview

"Line 6. Worker B saved a whole document built from version 7 after A had already saved version 8, and the write tool took it. It is a lost update. I would have workers return their section as data and let the orchestrator do the one merge, or make the write conditional on the version read." Then say when you would not parallelize at all: when the steps share state and the gain is seconds.

### Stop and think

**Q.** Both workers must keep running in parallel. Name the one change to the write that turns the silent lost update into a visible error.

**A.** Make the write conditional on the version the worker read. write_doc carries expected_version 7, the store sees the document is at version 8, and rejects the write. The worker re-reads and retries or reports a conflict. It is the same idea as an HTTP If-Match header.

### In the interview

**Q.** You fan out work to several agents at once. How do you keep them from stepping on each other?

**Strong answer.** I split the work so the branches are independent, and I make the merge a single step in code. Each worker returns a structured result for its own slice, never a whole shared document, and the orchestrator combines them once. That is sectioning in the Anthropic sense, and it is what a reducer does in LangGraph, which raises an error rather than let two parallel nodes write one key. Where workers must write to a shared store, the write carries the version they read and the store rejects stale writes, like If-Match. I had a run where two workers each saved a whole report from the same snapshot and the second save erased the first. The log said success twice. After the change, that run fails loudly on the second write.

**Weak answer.** I would give each agent a clear instruction to only edit its own section, and run them in parallel for speed. This leaves the conflict in the model's hands. Both agents followed their instructions and the race still happened, because the write tool took a whole document from a stale read.

### Sources

- [Building effective agents, Anthropic: parallelization, sectioning and voting](https://www.anthropic.com/research/building-effective-agents) (2024-12-19)
- [INVALID_CONCURRENT_GRAPH_UPDATE, LangGraph docs](https://docs.langchain.com/oss/python/langgraph/errors/INVALID_CONCURRENT_GRAPH_UPDATE)
- [RFC 9110, HTTP Semantics, section 13.1.1 If-Match](https://www.rfc-editor.org/rfc/rfc9110#section-13.1.1) (2022-06)

## 4.4 Prioritization and cost: the budget the agent ignored

*The budget was a sentence in the prompt, so a subagent ran 41 searches for a review that did not exist and the run delivered nothing.*

About 14 minutes. Read it on the site: https://learnagenticpatterns.com/course/prioritization-and-cost-the-budget-the-agent-ignored

**Trace: Research lead with four subagents, a ten search budget in the prompt**

```
 1 USER   Summarize three recent reviews of the Volt 2 scooter. Keep it under ten searches.
 2 LLM    lead: plan: four subagents, one per review site, each: "search until you find a review"
 3 TOOL   A: search(q="Volt 2 scooter review", site=A) -> 2 results
 4 TOOL   B: search(q="Volt 2 scooter review", site=B) -> 0 results
 5 TOOL   B: search(q="Volt 2 review", site=B) -> 0 results   (search 11 of the run)
 6 LLM    B: "Nothing yet. Trying another phrasing."
 7 TOOL   B: searches 12 to 41 -> 0 results
 8 DONE   status: max_time, 41 searches, brief: none
```

Broken at line 5. The user set a budget of ten searches at line 1. The subagent never saw that line, and nothing in code counted. The eleventh search ran like the first, and thirty more followed, while two usable reviews sat unused.

### What broke

A research agent writes short product briefs. The lead agent reads the request, spawns a subagent per source, and merges what comes back. Tuesday's request: summarize three recent reviews of the Volt 2 scooter, and keep it under ten searches. The lead spawned four subagents, one per review site, each told to search until it found a review. Site A had two reviews. Site B had none. The B subagent searched, got nothing, rephrased, got nothing, and kept going. Search 11 ran at the same pace as search 1. Search 41 was the last, when the run hit its wall clock limit. No brief was written. The two reviews from site A sat in the lead's context the whole time.

The bill for that run was far above a normal one, and the user got a timeout. This lesson covers two patterns, resource aware optimization and prioritization, because this run broke both.

### Why it broke

Line 5 is the eleventh search. The budget was in the user's message, line 1. The subagent never saw line 1; it saw its own instruction, which said search until you find a review. Even the lead, which did see the budget, had no counter. A budget that lives in a prompt is a wish. The only budget that holds is one that code enforces: a counter that refuses the next call.

The second failure is priority. Two reviews were in hand by search 3. A brief from two reviews, with a note that a third was not found, is most of the value. The run spent 38 more searches on the lowest value item on the list and delivered none of the value it already had. The agent had no idea that some work matters more than other work, or that returning early with a partial result is a legitimate outcome.

Anthropic's research system post (June 2025) gives the costs plainly: agents use about 4 times the tokens of a chat, and multi agent systems about 15 times. On the BrowseComp eval, token spend alone explained 80 percent of the variance in performance, which is why teams work and also why they are expensive. The same post describes early versions that searched the web endlessly for sources that did not exist. The fix was the same as here.

### What a senior engineer does

Put the budget in code, at every level. The run has a token ceiling and a wall clock. Each subagent has a call allowance, and the tool wrapper counts. When the allowance is spent, the next call returns a budget error and the subagent must report what it has. Frameworks give you a start: the OpenAI Agents SDK stops a run with MaxTurnsExceeded when it passes max_turns. Use what the framework gives you, then add your own counters on the tools that cost money.

Then order the work by value per cost. Cheap and likely sources first. A result that is good enough ends the run early: three reviews were asked for, two were found, write the brief and say so. Returning partial work with an honest note is a success state, and the prompt and the code must both say so. Size the team to the question. One lookup is not a four subagent job, and a deep comparison is not a one search job.

Match models to work. In the research system the lead ran on Claude Opus 4 and the subagents on Claude Sonnet 4, because the subagents do narrow, repeated jobs. Most of the cost is in the subagents, and most of the judgment is in the lead.

Finally, watch it. Log tokens, calls and cost per run, and alert when a run is above its usual range. A run at 15 times a chat that is normal for the task is fine. A run at 15 times its own usual cost is a bug.

### What to say in the interview

"Line 5. The eleventh search ran because the budget was a sentence the subagent never saw and nothing counted. I would enforce the budget in code at the run and subagent level, order sources by value per cost, and make a partial brief with two reviews a valid stop." Then name the number: multi agent runs cost about 15 times a chat, so the budget is a design input, not a prompt line.

### Stop and think

**Q.** Where should the ten search budget have lived, and what does the run return when it runs out?

**A.** In code: a counter on the search tool at the run level and a smaller allowance per subagent. When it runs out the next call is refused and the subagent reports what it has. The lead writes the brief from the two reviews it found and says a third was not found.

### In the interview

**Q.** How do you keep an agent system from blowing its budget, and how do you decide what it works on first?

**Strong answer.** Budgets are code. The run gets a token ceiling and a wall clock, each subagent gets a call allowance, and the tool wrapper counts and refuses. The prompt states the budget too, so the model can pace itself, but the prompt is not the enforcement. Then priority: I order sources by expected value per call, cheap and likely first, and I define a good enough result that ends the run early. Partial output with an honest note is a success state, not a failure. I size the team to the question, one agent for a lookup, several for broad research, and run subagents on a cheaper model because they do the narrow repeated work. And I log cost per run with an alert, because multi agent runs cost about 15 times a chat, so one at 15 times its own normal is a bug.

**Weak answer.** I would tell the agent in the system prompt to be efficient and not exceed ten searches, and use a cheaper model. This keeps the budget inside the model. The run in question had the limit in the prompt and ran 41 searches, because nothing counted.

### Sources

- [How we built our multi-agent research system, Anthropic: token costs and effort scaling](https://www.anthropic.com/engineering/multi-agent-research-system) (2025-06-13)
- [Running agents: max_turns and MaxTurnsExceeded, OpenAI Agents SDK docs](https://openai.github.io/openai-agents-python/running_agents/) (2025)
- [Building effective agents, Anthropic: cost and latency trade-offs](https://www.anthropic.com/research/building-effective-agents) (2024-12-19)

## 4.5 When an agent is the wrong answer: the script that should have been a script

*A nightly file conversion was built as an agent; it cost money every night, did the job a little differently each time, and one night it improved a date format and broke the import.*

About 14 minutes. Read it on the site: https://learnagenticpatterns.com/course/when-an-agent-is-the-wrong-answer

**Trace: Nightly order export, built as an agent**

```
 1 SYSTEM cron 02:00: run order_export agent on orders-2026-10-14.csv
 2 LLM    prompt: "Rename the columns per the mapping and convert dates to ISO. Write the result to the import folder."
 3 TOOL   read_file(path="orders-2026-10-14.csv") -> 1204 rows, date column mixed: "2026-10-14" and "10/14/2026"
 4 LLM    "The date column is inconsistent. Normalising all dates to MM/DD/YYYY for consistency."
 5 TOOL   write_file(path="import/orders.csv", rows=1204) -> ok
 6 DONE   status: success
```

Broken at line 4. The model met an input the prompt had not covered and made a judgment call nobody asked for. A script would have thrown on the unknown format and stopped. The agent chose a format, chose the wrong one, and reported success.

### What broke

Every night a job takes the day's orders as a CSV export, renames six columns, converts the date column to ISO format, and drops the file where the invoicing system picks it up. The team built it as an agent: a prompt, a file tool, a model call per run. It worked for months. Then one night the export had dates in two formats, the model decided the whole column should match the one it recognised, and it rewrote every date in US order. The invoicing import accepted the file and billed every order on the wrong day. Nobody noticed for three runs, because each run ended with status success.

The same job as a script is a short file that does exactly the same thing every night. When it meets a date it cannot parse, it throws, and someone looks.

### Why it broke

Three properties were traded away and nothing was gained. Cost: the model call runs every night whether the input needs judgment or not, and on Anthropic's numbers agents use about 4 times the tokens of a chat, teams about 15 times. Determinism: the same input can produce a different output on different nights, so you cannot replay a run and get the same answer, and you cannot write a test that pins the output. Debuggability: when the script fails you get a line number and a stack trace; when the agent fails you get a plausible paragraph and a success status.

Anthropic's "Building effective agents" (December 2024) says it in one sentence: find the simplest solution possible, and only increase complexity when needed. The post reserves agents for open ended problems where the number of steps cannot be predicted and a fixed path cannot be hardcoded. A column rename has a fixed path. The job needed an agent for nothing, and paid for it in every property that matters in production.

The field is not unanimous about where the line sits, and better models keep moving it. But a deterministic job should not pay a model to be nondeterministic.

### The decision list

Before you build an agent, answer five questions. Any no is a reason to write code instead. One: is the number of steps unknown before the run starts? If you can write the steps down, write them down as code. Two: does the input vary in ways a rule cannot cover? Fixed shape, fixed rule. Three: does the task need a judgment a rule cannot make? Renaming columns is not judgment. Deciding whether a support ticket is angry is. Four: can a wrong output be caught cheaply? If not, the cost of the model being wrong is yours. Five: is the cost per run justified by what the output is worth, when it runs every night?

If the answer is yes to all five, build an agent, and start with the simplest shape: one model call with a tool, then a workflow with fixed steps and gates, and only then a loop that decides its own steps.

### ReAct or plan and execute

The second question in this round is about the loop's shape when you do need one. ReAct (Yao and others, 2022) interleaves a thought, an action and an observation, one step at a time; each tool result changes the next decision. Plan and execute, in the style of Plan-and-Solve (Wang and others, 2023) and the orchestrator worker pattern, writes the whole plan first and then runs it, with the plan visible before anything costs money. Choose ReAct when each result changes what to do next: debugging, open ended search. Choose plan and execute when the steps are knowable up front, when a person or a check should approve the plan before tools run, and when parallel workers can take the steps. Often the honest answer is both: plan at the top, then a short ReAct loop inside each step with a tight budget.

### What to say in the interview

Say the properties by name: cost, determinism, debuggability. "This is a fixed transformation. I would write it as a script with a schema check on input and output, and put a model only at the point where the input is unpredictable, for example to classify an unknown date format and ask a person." For the loop question: "Plan and execute, because the steps are known and I want to check the plan before spending. ReAct inside a step only if the result of one tool call changes the next." An interviewer asking this wants to hear you decline an agent when one is not needed. No is the senior answer.

### Stop and think

**Q.** Name the three properties the nightly job gave up by being an agent, and the one place in the job where a model call could be justified.

**A.** Cost, determinism and debuggability. The one justified place is the unknown input: when the script meets a date format it cannot parse, a model call could classify it and a person could confirm, instead of the whole job running through a model every night.

### In the interview

**Q.** ReAct or plan and execute for this task? And do you need an agent at all?

**Strong answer.** First I ask whether it needs an agent. If the steps are known and the input has a fixed shape, I write code: cheaper, deterministic, and it fails with a stack trace instead of a confident paragraph. Anthropic's own advice is to start with the simplest thing and add complexity only when needed. If it does need a loop, I pick by whether each result changes the next step. For a task with knowable steps I plan first: the plan is visible, I can check it or have a person approve it before any tool runs, and workers can take steps in parallel. For open ended work like debugging or search I use ReAct with a call budget, because the next action depends on what the last tool returned. In practice I often plan at the top and let each step run a short ReAct loop.

**Weak answer.** ReAct, because it is more flexible and the agent can adapt as it goes. This skips the first question, whether the task needs an agent at all, and gives up the chance to check a plan before spending on tools. Flexibility is a cost when the steps were already known.

### Sources

- [Building effective agents, Anthropic: start simple, when to use agents](https://www.anthropic.com/research/building-effective-agents) (2024-12-19)
- [How we built our multi-agent research system, Anthropic: token costs](https://www.anthropic.com/engineering/multi-agent-research-system) (2025-06-13)
- [ReAct: Synergizing Reasoning and Acting in Language Models, Yao et al., arXiv 2210.03629](https://arxiv.org/abs/2210.03629) (2022-10)
- [Plan-and-Solve Prompting, Wang et al., arXiv 2305.04091](https://arxiv.org/abs/2305.04091) (2023-05)
- [12-Factor Agents, HumanLayer](https://github.com/humanlayer/12-factor-agents) (2025)

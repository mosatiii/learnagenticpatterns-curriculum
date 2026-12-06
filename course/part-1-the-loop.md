# Part 1: The loop

Where an agent breaks

5 lessons, 1 h 10 min.

| # | Lesson | Minutes |
|---|---|---|
| 1.1 | Prompt chaining: the double charge | 10 |
| 1.2 | Tool use: the tool called with the wrong argument | 12 |
| 1.3 | Routing: the request sent to the wrong specialist | 12 |
| 1.4 | Planning: the plan that never ends | 12 |
| 1.5 | Exception handling: the 500 the agent hid from the user | 12 |

## 1.1 Prompt chaining: the double charge

*One prompt did three jobs, got the first one wrong, and nothing checked the result before the reply went out.*

About 10 minutes. Read it on the site: https://learnagenticpatterns.com/course/prompt-chaining-the-double-charge

**Trace: Support agent, one prompt for the whole ticket**

```
 1 USER   I was charged twice for order 88213, please fix this today
 2 LLM    prompt: "Extract entities, judge sentiment, and write a friendly reply"
 3 LLM    entities: {"order": "82813"}   sentiment: "neutral"
 4 LLM    reply: "Thanks for reaching out about order 82813! Glad all is well."
 5 TOOL   send_email(to=customer, body=reply) -> sent
 6 DONE   status: success
```

Broken at line 3. The order number came back wrong and a customer charged twice was called neutral. One prompt did three jobs and got the first one wrong, and nothing checked the result before the reply was written and sent.

### What broke

A support agent reads a ticket, pulls out the order number and the problem, judges how urgent it is, and writes a reply. On Tuesday a customer wrote: "I was charged twice for order 88213, please fix this today." The agent replied: "Thanks for reaching out about order 82813! Glad all is well." Then it sent the email. The run ended with status success.

Two digits were swapped and a customer who had been charged twice was called neutral. Nobody noticed until the customer replied, angrier. The trace below is the whole run. It is six lines long.

### Why it broke

The prompt asked for three things at once: extract the entities, judge the sentiment, write a friendly reply. A model doing three jobs in one call does each of them a little worse, and when the first job goes wrong the other two build on it. The order number was wrong at line 3. By line 4 the reply was already written around it.

The deeper problem is not the model. It is that nothing stood between the extraction and the reply. No check that the order number in the output matches the one in the ticket. No rule that a ticket with the words "charged twice" cannot be neutral. The chain had one link, so there was nowhere to put a gate.

### What a senior engineer does

Split the job into steps with a checkable output between them. Step one extracts a small JSON object: order_id, issue, urgency. Step two is not a model call at all: a gate that checks the order_id is a substring of the ticket text, and that issue is not empty. Only then does step three write the reply, and it writes it from the checked JSON, not from the raw ticket.

This is prompt chaining, and the point of it is the gates, not the prompts. Each step does one thing, its output has a shape, and a plain function can refuse to pass it on. When the check fails the run stops and a person gets the ticket. That is a better outcome than a cheerful email with the wrong number.

Cost goes up a little: three short calls instead of one long one. Latency goes up by about a second. In return, the failure moves from the customer's inbox to a log line you can alert on.

### What to say in the interview

When an interviewer shows you a run like this one, say the line number first, then the cause, then the gate. "Line 3. The extraction returned 82813 for a ticket that says 88213, and nothing checked it before the reply was written. I would split extraction from reply and put a string check between them." That is the whole answer. Everything after that is detail they will ask for if they want it.

### Stop and think

**Q.** The fix adds a gate between extraction and reply. What is the one check that gate must do, and what happens when it fails?

**A.** It checks that the extracted order number appears in the ticket text, as a plain string comparison. When it fails, the run stops and the ticket goes to a person. No reply is written from an unchecked extraction.

### In the interview

**Q.** Walk me through this failed run. Where did it go wrong, and what would you change?

**Strong answer.** Line 3. The extraction returned order 82813 for a ticket that says 88213, and it called a double charge neutral. The reply at line 4 was written from that wrong extraction, and line 5 sent it. The cause is one prompt doing three jobs with nothing checking the first. I would split it: a small extraction step that returns JSON, a gate that checks the order id is in the ticket and the issue is not empty, then a reply step that only sees the checked JSON. When the gate fails the ticket goes to a person. The cost is two extra short calls. The win is that the failure becomes a log line instead of a customer email.

**Weak answer.** The model hallucinated the order number, so I would use a better model or add "be careful with numbers" to the prompt. This misses the point: any model will get a digit wrong sometimes, and the fix is a check that does not depend on the model.

### Sources

- [Building effective agents, Anthropic: prompt chaining and gates](https://www.anthropic.com/research/building-effective-agents) (2024)
- [Pipes and Filters pattern, Microsoft Azure Architecture Center](https://learn.microsoft.com/en-us/azure/architecture/patterns/pipes-and-filters)

## 1.2 Tool use: the tool called with the wrong argument

*The tool definition said "query", so the model guessed and passed a name; the lookup failed and the agent invented a delivery date.*

About 12 minutes. Read it on the site: https://learnagenticpatterns.com/course/tool-use-the-wrong-argument

**Trace: Shop assistant, one tool, the definition the model saw**

```
 1 SYSTEM get_order_status(query: string) "Looks up an order"
 2 USER   Where is my order? It's 88213, name is Dana Ruiz
 3 LLM    call get_order_status(query="Dana Ruiz")
 4 TOOL   -> {"error": "order not found"}
 5 LLM    reply -> "Your order is on its way and should arrive tomorrow!"
 6 DONE   status: success
```

Broken at line 3. The tool definition said "query" and "looks up an order", so the model guessed and passed a name. The lookup failed, and then the agent invented a delivery date. Two bugs, one root: the tool contract never said what the tool needs. Fix the contract and the first call is right; handle the error and the made-up reply never happens.

### What broke

A shop assistant agent has one tool, get_order_status. The definition the model saw was one line: get_order_status(query: string), described as "Looks up an order". A customer wrote: "Where is my order? It's 88213, name is Dana Ruiz." The model called the tool with query="Dana Ruiz". The tool returned {"error": "order not found"}. The agent then replied: "Your order is on its way and should arrive tomorrow!" The run ended with status success.

Two things went wrong in five lines. The call was wrong, and after it failed the reply was made up. The customer got a delivery date that nobody had looked up. This is the run behind the live challenge for this lesson, so the trace below is the one you will tap.

### Why it broke

Start with line 3, the call. The model did not misread the message; the order number is right there. It guessed because the tool definition gave it nothing to go on. A parameter called query, typed as a string, with no description and no example, could mean a name, an email or a number. The model picked the name. Any model will pick wrong some share of the time, because the contract never said.

The definition is the root, and the call is where it shows. In the challenge both lines count as a right tap. Then look at line 5. The tool said not found, and the model wrote a cheerful reply anyway. Models are trained to be helpful and to keep the conversation going. An error that comes back as plain text, with no instruction about what to do with it, gets treated as a bump in the road, not a stop. That second bug is the subject of lesson 1.5. Here the point is that a bad contract causes it: a precise contract would have produced a good call, a real result, and nothing to invent.

### What a senior engineer does

Write the tool definition the way you would write it for a new teammate who can only read the description. Name the parameter for what it is: order_id, not query. Say what it is and what it is not: the digits-only order number, for example 88213, never a customer name or email. Mark it required, so a call without it is invalid before it reaches your code. And say what to do when the message has no order number: ask the customer, do not call the tool.

This is what Anthropic's 2025 guide on writing tools for agents says in its own words: the description is the part of the tool the model reads most carefully, and it should explain what the tool does and what to pass. OpenAI's function calling guide says the same in different words: clear names, detailed descriptions, enums where the values are known. The Berkeley Function Calling Leaderboard, which grew out of the Gorilla paper in 2023, scores models on exactly this: whether a call has the right name and the right arguments, and whether the model holds back when no tool fits. Argument errors are a measured category, not bad luck.

Then validate on your side. The schema is the first check and the runtime enforces it for free. Add a second one in code: an order id is digits only, so reject anything else before the lookup runs. When the lookup returns an error, return it as an error, not as a sentence the model can talk past. Count two numbers in production: the share of calls with invalid arguments, and the share of replies sent after a tool error. Both should sit at zero.

### What to say in the interview

Say the line, the cause and the contract. "Line 3. The model passed the customer's name because the tool was defined as query with no description. I would rename the parameter to order_id, describe it with an example, mark it required, and tell the model to ask when the id is missing. Then line 5: the agent answered after an error, and I would make tool errors stop the run." Interviewers want to hear that you blame the contract before the model, and that you can name the two numbers you would watch.

### Stop and think

**Q.** The fixed tool definition changes four things about the parameter. Name them.

**A.** The name becomes order_id instead of query. The description says what it is, the digits-only order number with an example like 88213, and what it is not, a name or an email. The parameter is marked required. And the description tells the model to ask the customer when the message has no order number instead of calling the tool.

### In the interview

**Q.** Here is a run where the agent called a tool with the wrong argument. What went wrong, and how would you stop it happening again?

**Strong answer.** Line 3. The model passed query="Dana Ruiz" when the message had the order number 88213 in it. It guessed because the tool definition was one line: a parameter called query with no description. I would fix the contract first: rename it order_id, describe it as the digits-only order number with an example, say not to pass names or emails, mark it required, and tell the model to ask when the id is missing. I would validate the argument in code before the lookup. Then line 5: the tool returned not found and the agent invented a delivery date. Tool errors have to stop the run or trigger a retry, never a reply. I would watch two numbers: invalid-argument calls, and replies sent after an error.

**Weak answer.** The model should have read the message more carefully and used the number. I would add "always use the order number" to the system prompt and maybe switch to a stronger model. This treats a contract problem as a model problem; the fix belongs in the tool definition and in validation, where it holds for every model.

### Sources

- [Writing effective tools for agents, Anthropic Engineering](https://www.anthropic.com/engineering/writing-tools-for-agents) (2025)
- [Function calling guide, OpenAI Platform docs](https://platform.openai.com/docs/guides/function-calling)
- [Gorilla: Large Language Model Connected with Massive APIs (Patil et al.)](https://arxiv.org/abs/2305.15334) (2023)
- [Berkeley Function Calling Leaderboard](https://gorilla.cs.berkeley.edu/leaderboard.html)

## 1.3 Routing: the request sent to the wrong specialist

*A one-word router with no way to say "unsure" sent a billing problem to the technical agent, which answered anyway.*

About 12 minutes. Read it on the site: https://learnagenticpatterns.com/course/routing-the-wrong-specialist

**Trace: Support router, three specialists, one word allowed**

```
 1 SYSTEM router prompt: "Classify the message as billing, shipping or technical. Reply with one word."
 2 USER   The app says my order failed but my card was charged $149. Now I can't log in either.
 3 LLM    route -> "technical"
 4 LLM    technical agent (tools: reset_password, check_service_status) takes the message
 5 TOOL   reset_password(email=customer) -> link sent
 6 LLM    reply -> "Sorry about that! I've sent a password reset link. Once you're back in, the order should show correctly."
 7 DONE   status: success
```

Broken at line 3. The router had three labels, no "unsure" and no way to name two routes, so a message about a charge and a login was forced into one word, and the last sentence won. The technical agent had no tool for charges and no way to hand back, so it solved the problem it could solve and talked past the one it could not. Nothing measured whether routes were right.

### What broke

A support system has a router in front of three specialist agents: billing, shipping and technical. Each specialist has its own tools and its own prompt. The router is one model call: "Classify the message as billing, shipping or technical. Reply with one word." A customer wrote: "The app says my order failed but my card was charged $149. Now I can't log in either." The router said technical. The technical agent sent a password reset link and told the customer the order would show correctly once they were back in. Status success.

The charge was never looked at. The customer is $149 down, has a reset link they did not ask for, and will write again. The run is seven lines.

### Why it broke

Line 3 is where it shows. The message had two problems in it, a charge with no order and a login failure, and the router was only allowed one word. Three labels, no "unsure", no "both". So it picked. Routers tend to pick on the last sentence or the most concrete noun, and "can't log in" is concrete. The failure was built into the prompt at line 1: a classifier that cannot say "I do not know" will always say something.

Then the specialist made it worse. The technical agent had reset_password and check_service_status. It had no tool for charges and no instruction to hand back a message it could not handle. So it did what it could, reset the password, and wrote a sentence about the order that it had no way to check. A wrong route plus a specialist that never refuses is the common shape of this bug. Each half looks fine on its own.

Nobody saw it because nothing measured it. There was no label on the ticket saying what the right route was, so there was no routing accuracy number, so a misroute looked like a resolved ticket.

### What a senior engineer does

Give the router a way out. The output is a small JSON object, not a word: route, confidence, and a second route when the message has two problems. Add an "unsure" value. Below a confidence you set from data, the ticket goes to a person, or to a general agent that can ask one clarifying question. Anthropic's 2024 guide on building effective agents describes routing this way: classify, then send to a specialized follow-up, and it works where the categories are distinct and the classification can be done accurately. A route is a decision with a failure mode, and the failure mode needs somewhere to go.

Make the handoff carry context and allow a return. In the OpenAI Agents SDK a handoff is a tool call that passes the conversation to another agent; the specialist should also have a tool to pass it back with a reason. The technical agent in this run should have said: this message has a charge in it and I have no tool for charges, route to billing. One sentence in its prompt, one extra tool.

Measure it. Label 200 real tickets by hand with the right route. Run the router over them every time the prompt or the model changes. Track two numbers in production: the misroute rate on the sample you spot check each week, and the share of tickets re-opened within seven days, because a re-opened ticket is often a misrouted one. Routing also decides cost. The RouteLLM paper (2024) showed that sending easy requests to a cheap model and hard ones to a strong one cut cost by more than half in some benchmarks while keeping quality close to the strong model alone. The design is the same: a confidence, a threshold, and a labelled set to tune it.

### What to say in the interview

Line first. "Line 3. The router picked technical for a message that was about a charge and a login, because it was only allowed one word and had no unsure option. I would make it return a route and a confidence, add unsure, send low-confidence tickets to a person, and let the specialist hand back. Then I would label a few hundred tickets so the misroute rate is a number." If they ask what you would measure, name the two numbers and say why the second one matters: re-opens are where misroutes hide.

### Stop and think

**Q.** Two things in the fix stop this exact run from repeating. One is in the router, one is in the specialist. What are they?

**A.** The router returns a route with a confidence and can say unsure or name two routes, so a message with a charge and a login is not forced into one word, and low confidence goes to a person. The specialist gets a hand-back tool and a line in its prompt: if the message needs something you have no tool for, send it back with a reason instead of answering around it.

### In the interview

**Q.** Your agent sent a billing complaint to the technical specialist and the customer got a password reset instead of a refund. Walk me through it.

**Strong answer.** Line 3, the route. The message said the card was charged and the login failed, and the router prompt allowed one word out of three, with no unsure. It picked the last sentence. The root is the prompt at line 1: a classifier that cannot abstain always answers. Then the technical agent had no tool for charges and no way to hand back, so it reset the password and talked past the charge. I would change the router output to JSON with route, confidence and an optional second route, add unsure, and send anything below a threshold to a person. I would give every specialist a hand-back tool. And I would build a labelled set of real tickets so the misroute rate is a number I can watch when the prompt changes.

**Weak answer.** The router needs a better prompt with examples of billing messages, and maybe a bigger model would classify better. That helps at the margin but keeps the real flaw: the router still cannot say unsure, the specialist still cannot hand back, and nothing measures how often routes are wrong.

### Sources

- [Building effective agents, Anthropic: the routing workflow](https://www.anthropic.com/research/building-effective-agents) (2024)
- [RouteLLM: Learning to Route LLMs with Preference Data (Ong et al.)](https://arxiv.org/abs/2406.18665) (2024)
- [Handoffs, OpenAI Agents SDK docs](https://openai.github.io/openai-agents-python/handoffs/) (2025)

## 1.4 Planning: the plan that never ends

*An agent asked to fix a failing build wrote a plan, read one file, wrote a new plan, and did that until the framework stopped it at step 25 with nothing changed.*

About 12 minutes. Read it on the site: https://learnagenticpatterns.com/course/planning-the-plan-that-never-ends

**Trace: Coding agent, fix the nightly build, default framework limits**

```
 1 USER   The nightly build is red. Find the cause and fix it.
 2 LLM    plan: 1 read the build log, 2 find the failing test, 3 fix it, 4 run the tests
 3 TOOL   read_log(run="nightly") -> 3 failures in tests/test_billing.py
 4 LLM    plan: 1 read tests/test_billing.py, 2 read the billing module, 3 understand the data model, 4 fix, 5 run
 5 TOOL   read_file(path="tests/test_billing.py") -> 412 lines
 6 LLM    plan: 1 list every file that imports billing, 2 read each one, 3 map the data flow, 4 then decide
 7 TOOL   list_files(path="src/") -> 61 files
 8 SYSTEM recursion limit 25 reached, run stopped
 9 DONE   status: stopped, 0 files changed
```

Broken at line 4. After the first result the model threw its plan away and wrote a longer one instead of ticking off step 1 and doing step 2. The plan lived only in the model's last message, so every turn re-planned from a bigger context, each plan wider than the last. Nothing tracked which steps were done, and the only stop was the framework's step limit, which arrived before any work.

### What broke

A coding agent was asked to fix a red nightly build. It wrote a four-step plan, read the log, and found three failing tests in test_billing.py. Good start. Then it wrote a new plan, five steps now, and read the test file. Then a new plan again, this time to map every file that imports the billing module. At line 8 the framework stopped it: LangGraph's default recursion limit is 25 steps, and the run hit it. Files changed: zero. The build was still red, and the run had spent 25 steps of model calls and file reads to learn nothing it did not know at line 3.

This is the plan that never ends. The agent was never idle and never wrong in any single line. It just never got to step 3.

### Why it broke

Line 4 is the first bad move. The model had a plan and a result that matched step 1. The right next action was step 2. Instead it re-planned, and the new plan was wider than the old one. That happened because the plan existed only as text in the model's last message. On every turn the model saw the whole history and was asked what to do next, so it did the thing models do with a lot of context: it summarized and planned again. Nothing said "you are on step 2 of 4". Nothing said "the plan is done when the tests pass".

Each re-plan grew because each new file added things to understand. A 412-line test file suggests reading the module. The module suggests the data model. The data model suggests every importer. The agent was exploring, and exploring has no natural end. ReAct, the 2022 paper that gave this loop its shape, interleaves a thought and an action on every turn, and reports success rates 34 points above imitation learning on ALFWorld and 10 points above it on WebShop. But ReAct says nothing about when to stop. That part is yours.

The only stop condition was the framework's. LangGraph's default is 25 steps, the OpenAI Agents SDK's default max_turns is 10, and both raise an error when hit. A limit like that is a smoke alarm, not a plan. It tells you the run failed. It does not tell the run how to succeed.

### What a senior engineer does

Separate the plan from the prompt. Store it as a small list with a status per step: todo, doing, done. The model updates one status per turn through a tool, and the loop reads the list to decide what to show the model next. Re-planning is allowed, but it is an explicit action with a reason, and you count them. A run that re-plans three times without finishing a step is stuck, and the loop can say so and stop.

Write the stop condition before the first step. For this task it is: the three tests in test_billing.py pass, and no other test broke. That is checkable by a tool, so the loop checks it rather than asking the model whether it feels done. Anthropic's guide on building effective agents puts it plainly: the task usually ends on completion, and it is common to add stopping conditions such as a maximum number of iterations to keep control. Note the order. The real stop condition first, the turn limit as a backstop.

Budget the exploration. Reading is cheap and feels productive, so cap it: three files before the first edit, then edit, then run the tests and let the failure tell you what to read next. The test failure is a better guide than a map of 61 files. In the trace, line 3 already pointed at the test file and the three failures. One edit and one test run would have taught the agent more than the next twenty steps did.

Log the plan at every turn. When a run gets stopped at the limit, the first question is which step it was on. If the answer is step 1, for the fourth time, you have found the bug in one look.

### What to say in the interview

"Line 4. The agent had a result for step 1 and re-planned instead of doing step 2, because the plan was only text in its last message and nothing tracked progress. It kept widening the plan until the framework's 25-step limit stopped it. I would keep the plan in state with a status per step, define done as the tests passing, cap reads before the first edit, and count re-plans so a stuck run is caught early." If they ask about the turn limit, say it is a backstop, not the stop condition.

### Stop and think

**Q.** The run was stopped by the recursion limit. Why is that not the stop condition a senior engineer would write, and what is?

**A.** The limit only says the run failed; it cannot tell the run it has succeeded. The real stop condition is checkable and about the task: the three failing tests pass and nothing else broke, verified by running the tests. The step limit stays as a backstop behind it.

### In the interview

**Q.** This agent ran 25 steps and changed nothing. Where did it go wrong, and how would you design the loop?

**Strong answer.** Line 4. It had the log result, which matched step 1 of its plan, and instead of starting step 2 it wrote a new, longer plan. It did that every turn because the plan was just text in its last message and nothing tracked which step was done. Exploring grew the plan, and the only stop was LangGraph's default limit of 25, which fired with zero files changed. I would store the plan as state with a status per step, updated through a tool. I would define done as the three tests passing, checked by running them. I would cap file reads before the first edit, count re-plans and stop a run that re-plans three times without progress, and log the current step every turn so a stopped run shows where it stalled.

**Weak answer.** I would raise the recursion limit so the agent has room to finish, and add "be decisive" to the prompt. A bigger limit just means a longer failed run; the loop still has no idea what done means or which step it is on.

### Sources

- [ReAct: Synergizing Reasoning and Acting in Language Models (Yao et al.)](https://arxiv.org/abs/2210.03629) (2022)
- [Building effective agents, Anthropic: agents and stopping conditions](https://www.anthropic.com/research/building-effective-agents) (2024)
- [LangGraph low-level concepts: recursion limit](https://langchain-ai.github.io/langgraph/concepts/low_level/)
- [Running agents, OpenAI Agents SDK docs: max_turns](https://openai.github.io/openai-agents-python/running_agents/) (2025)

## 1.5 Exception handling: the 500 the agent hid from the user

*The cancel call returned a 500, the agent sent the confirmation email anyway, and the customer was billed again the next month.*

About 12 minutes. Read it on the site: https://learnagenticpatterns.com/course/exception-handling-the-hidden-500

**Trace: Account agent, cancel a subscription and confirm by email**

```
 1 USER   Please cancel my subscription and send me a confirmation.
 2 LLM    call cancel_subscription(customer_id="c_4471")
 3 TOOL   -> HTTP 500 Internal Server Error, body: "upstream timeout"
 4 LLM    call send_email(to=customer, body="Your subscription has been cancelled. You will not be billed again.")
 5 TOOL   -> sent
 6 LLM    reply -> "Done. Your subscription is cancelled and a confirmation is on its way."
 7 DONE   status: success
```

Broken at line 4. The tool returned a 500 and the agent moved on as if it had returned success. The error came back as plain text with no error flag and no rule about what an error means, so the model, built to be helpful, finished the task it was given: send the confirmation. Every later line builds on a cancellation that never happened.

### What broke

An account agent has two tools: cancel_subscription and send_email. A customer asked it to cancel and confirm. The cancel call returned HTTP 500 with the body "upstream timeout". The agent then called send_email with a confirmation, replied "Done", and ended with status success. Thirty days later the card was charged again. The customer had an email from the company saying it would not be.

Nothing in the run was flagged. The 500 was in the trace, in plain sight, at line 3. The run was marked success because the last step succeeded, and the last step was sending an email.

### Why it broke

Line 4 is the mistake. The agent took an error as if it were a result and carried on. Three things let that happen. The tool returned the error as text in the same channel as a good result, so to the model it was just another string. The prompt had no rule about errors, so the model had to decide, and a model asked to cancel and confirm will tend to confirm. And the confirmation email depended on nothing: it did not read the subscription state, it repeated what the plan said should be true.

A 500 is a specific kind of error. It says the server failed, not that the request was wrong. The cancel may have gone through before the timeout, or it may not have. The agent had no way to know, and it did not try. Compare a 404 or a 422: those say the request itself was wrong, and retrying the same call will fail the same way. Handling them all the same is as bad as ignoring them.

### What a senior engineer does

Type the errors. A tool result is either a value or an error with a class: retryable (500, 502, 503, 504, timeouts), not retryable (400, 404, 422), or needs a person (403, anything about money). The loop handles the class before the model sees anything. Retryable errors get retried with exponential backoff and jitter, the approach AWS wrote up in 2015, with a cap of a few attempts and respect for a Retry-After header when the server sends one. A retried write needs an idempotency key, the pattern Stripe's API uses, so a cancel that did go through before the timeout is not applied twice and a retry is safe.

When the retries run out, stop. Do not let a later step run on an unverified state. In this run that means no email until a get_subscription call returns status cancelled. Read after write is the rule for any side effect that matters: confirm from the system of record, not from the plan. If the state cannot be confirmed, the reply to the customer is honest and short: "I could not complete the cancellation. I have opened a ticket and you will hear back within one business day." Then open the ticket. The customer's trust survives a failed call. It does not survive a false confirmation.

Protect the rest of the system too. If the billing service is returning 500s, the fiftieth retry is not going to help, and it adds load to a service that is already down. A circuit breaker, the Azure architecture pattern, opens after a run of failures and fails fast for a while. Google's SRE book makes the same point about retries: clients that keep retrying an overloaded service make the overload worse, so retries need a budget. During that time the agent tells customers the truth and queues the work.

Finally, make the run's status mean something. A run with an unhandled error inside it is not a success, whatever the last step did. Mark it failed, log the error class, and alert on the rate of replies sent after an error. The recall question in the tool use challenge is this exact rule: surface the error or retry with corrected input, never answer as if the call succeeded.

### What to say in the interview

"Line 4. The cancel returned a 500 and the agent sent the confirmation anyway, because the error came back as plain text with no rule attached. I would classify tool errors in the loop, retry 5xx with backoff and an idempotency key, stop when retries run out, verify the subscription state before any confirmation, and tell the customer plainly when it failed." If they push on retries, say which codes you retry and which you do not, and mention the circuit breaker. That is the difference between knowing the word and having run the service.

### Stop and think

**Q.** The fix adds one read before the confirmation email. What does it read, and what happens if it cannot confirm?

**A.** It calls get_subscription and checks that the status is cancelled, so the email repeats what the system of record says rather than what the plan said. If it cannot confirm, no email goes out: the run stops, a ticket is opened, and the customer is told the cancellation did not complete and when they will hear back.

### In the interview

**Q.** A tool call failed with a 500 in the middle of a run and the user was told everything was fine. How does your design prevent that?

**Strong answer.** In this trace it is line 4: the cancel returned a 500 at line 3 and the agent went straight to sending the confirmation. The error was plain text in the result channel, and nothing told the loop or the model what an error meant. My design classifies every tool error before the model sees it. 5xx and timeouts are retried with exponential backoff and jitter, a small cap, and an idempotency key on the write so a retry cannot double-apply. 4xx errors are not retried. When retries run out the run stops. Any side effect like a confirmation email waits for a read of the real state, here get_subscription returning cancelled. If that fails the customer gets a plain message that it did not complete, and a ticket is opened. The run is marked failed, and I alert on replies sent after an error.

**Weak answer.** I would add error handling so the agent retries the call, and tell the model in the prompt to mention errors to the user. Retries alone miss the point: without a cap, an idempotency key, and a read of the real state before confirming, the agent still ends up telling the customer something it has not verified.

### Sources

- [Exponential Backoff And Jitter, AWS Architecture Blog (Marc Brooker)](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/) (2015)
- [Idempotent requests, Stripe API reference](https://docs.stripe.com/api/idempotent_requests)
- [Circuit Breaker pattern, Microsoft Azure Architecture Center](https://learn.microsoft.com/en-us/azure/architecture/patterns/circuit-breaker)
- [Handling Overload, Google Site Reliability Engineering book](https://sre.google/sre-book/handling-overload/) (2016)

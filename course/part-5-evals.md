# Part 5: Evals

Prove it works. The part that gets the offer.

6 lessons, 1 h 30 min.

| # | Lesson | Minutes |
|---|---|---|
| 5.0 | The shape of a trace: OpenTelemetry, span by span | 12 |
| 5.1 | Write the check that would have caught today's bug | 10 |
| 5.2 | Pick the rubric: an LLM judge, and how to calibrate it against your own labels | 12 |
| 5.3 | The check and the judge disagree | 10 |
| 5.4 | The flaky eval: the test that passes on Tuesdays | 11 |
| 5.5 | The held out set: 40 cases from real transcripts, labeled by hand | 12 |

## 5.0 The shape of a trace: OpenTelemetry, span by span

*The double charge run again, this time as the tree of spans every tracing platform shows, with the attribute names that make it readable.*

About 12 minutes. Read it on the site: https://learnagenticpatterns.com/course/the-shape-of-a-trace

**Trace: Support agent, double charge run, written as OpenTelemetry spans**

```
 1 SYSTEM trace 4bf92f3577b34da6a3ce929d0e0e4736  root span 00f067aa0ba902b7: "invoke_agent support-agent"  gen_ai.operation.name=invoke_agent  gen_ai.agent.name=support-agent
 2 USER     gen_ai.input.messages[0]: "I was charged twice for order 88213, please fix this today"
 3 LLM      child span 53ce929d0e0e4736, parent 00f067aa0ba902b7: "chat gemini-2.5-flash"  gen_ai.provider.name=gcp.gemini  gen_ai.request.model=gemini-2.5-flash  gen_ai.usage.input_tokens=214  gen_ai.usage.output_tokens=61  gen_ai.response.finish_reasons=["stop"]  1.9 s
 4 LLM        gen_ai.output.messages: entities {"order": "82813"}  sentiment "neutral"  reply "Thanks for reaching out about order 82813! Glad all is well."
 5 TOOL     child span b7ad6b7169203331, parent 00f067aa0ba902b7: "execute_tool send_email"  gen_ai.operation.name=execute_tool  gen_ai.tool.name=send_email  gen_ai.tool.call.id=call_7f3a  0.4 s
 6 TOOL       gen_ai.tool.call.arguments: {to: customer, body: reply}  gen_ai.tool.call.result: sent  status OK
 7 DONE   root span ends  status OK  3 spans  2.4 s
```

Broken at line 4. The wrong order number sits in the chat span's output messages attribute. The span itself reports status OK, finish reason stop and normal token counts, because span status only says the call completed. Without content capture turned on, this trace is indistinguishable from a correct run.

### The run, as a tree

In lesson 1.1 the double charge run was six lines: a ticket, one prompt, a wrong extraction, a reply, an email, status success. That is how a person reads it. A tracing platform stores the same run as a tree. The root is the whole agent call. Under it, one child for the model call and one child for the email tool. Each node is a span.

A span is a timed piece of work with a name, a start, an end, a status and a bag of key value pairs called attributes. Every span carries a trace id (the same 32 hex characters for the whole run), its own span id (16 hex characters) and the span id of its parent. That parent link is what turns a flat list of spans into a tree. The root has no parent. The model call's parent is the root. If the tool had called a model of its own, that span's parent would be the tool span, one level deeper.

The trace below is the double charge run written as that tree. Read the indentation as parent and child. Read the words with dots in them as attributes.

### The GenAI conventions

OpenTelemetry has a set of agreed attribute names for model calls, the GenAI semantic conventions. They live in their own repository now, open-telemetry/semantic-conventions-genai, and are marked Development, which means names can still change. The names that matter for reading a trace are few. gen_ai.operation.name says what kind of span it is: chat, execute_tool, invoke_agent, embeddings, retrieval. gen_ai.provider.name and gen_ai.request.model say which model. gen_ai.usage.input_tokens and gen_ai.usage.output_tokens say what it cost. gen_ai.response.finish_reasons says why the model stopped. On tool spans, gen_ai.tool.name and gen_ai.tool.call.id tie the call to the model turn that asked for it.

Span names follow the same rule: the operation, a space, the model or tool. So a chat span is named "chat gemini-2.5-flash", a tool span "execute_tool send_email", the root "invoke_agent support-agent". When you see those names in a platform, that is the convention at work.

One rule to remember: the prompt and the completion are not recorded by default. They are sensitive and large, so the conventions make gen_ai.input.messages, gen_ai.output.messages and gen_ai.tool.call.arguments opt in, gated by an environment variable such as OTEL_INSTRUMENTATION_GENAI_CAPTURE_MESSAGE_CONTENT. A trace without the content tells you the shape of the run and its cost. A trace with the content is the one you can debug. Decide which one you are storing before the incident, not during it.

### Every platform shows this tree

Braintrust, Langfuse, Arize Phoenix and LangSmith all accept spans over the OpenTelemetry wire protocol, and all four draw the same picture: a root, children indented under it, a duration bar per span, attributes in a side panel. Langfuse calls the nodes observations and maps the chat span to a generation. Phoenix reads a sister convention called OpenInference, where the kind is an attribute named openinference.span.kind with values like LLM, TOOL, CHAIN and AGENT, and the token counts are llm.token_count.prompt and llm.token_count.completion. Different words, same tree. If you can read one, you can read all of them.

This is why the question "what did you use to see inside the agent" has an answer that does not depend on the product. The answer is: spans, with the GenAI attributes, sent to whichever platform the team already pays for.

### Where the bug lives in the tree

Look at the chat span in the trace. Its status is OK. Its finish reason is stop. Its token counts are normal. Nothing about the span's shape says anything went wrong, because the span status only says whether the call completed. The bug is inside the content attribute: gen_ai.output.messages holds the order number 82813 for a ticket that said 88213. If content capture had been off, this trace would look identical to a correct run.

That is the whole lesson in one sentence. The tree tells you where to look. The attributes tell you what happened. A check, which is lesson 5.1, is what turns "I can see it" into "it cannot ship".

### What to say in the interview

"A trace is a tree of spans. Each span has a name, a duration, a status, attributes and a parent id. For model calls I use the OpenTelemetry GenAI attributes: operation name, model, token usage, finish reason, tool name. Content is opt in and we turn it on for the agents we are still debugging. Any of the platforms will draw that tree; we send it to the one the team already has." Then name one real span from a run you fixed.

### Stop and think

**Q.** The chat span has status OK. Where in the tree is the evidence that the run went wrong, and what setting had to be on for that evidence to exist?

**A.** The evidence is in the gen_ai.output.messages attribute of the chat span: order 82813 for a ticket that said 88213. Span status only says the call completed. Message content is opt in under the GenAI conventions, so capture had to be enabled or the attribute would be absent.

### In the interview

**Q.** What did you use to see inside the agent?

**Strong answer.** OpenTelemetry spans, with the GenAI semantic conventions on the model calls. Each run is a trace: a root invoke_agent span, a chat span per model call and an execute_tool span per tool call, each with the model, token usage, finish reason and tool name as attributes. We turn on content capture for the agents we are still debugging, because span status alone looks fine when the model returns a wrong number. We send the spans to Langfuse because the team already ran it, but Braintrust or Phoenix would draw the same tree. The last bug I found this way was an extraction that returned 82813 for a ticket that said 88213. The chat span was green; the output attribute was not.

**Weak answer.** We log the prompts and responses to a file and grep them when something breaks. That works for one agent and one person. It loses the parent and child links, the durations and the cost, and the next person cannot read it.

### Sources

- [OpenTelemetry GenAI semantic conventions (spans, attributes, content capture)](https://opentelemetry.io/docs/specs/semconv/gen-ai/) (2025 to 2026)
- [open-telemetry/semantic-conventions-genai repository (the conventions' current home, status Development)](https://github.com/open-telemetry/semantic-conventions-genai) (2026)
- [OpenTelemetry docs: Traces (span, span context, parent id, attributes, status)](https://opentelemetry.io/docs/concepts/signals/traces/)
- [OpenInference semantic conventions (openinference.span.kind, llm.token_count.*)](https://github.com/Arize-ai/openinference/blob/main/spec/semantic_conventions.md)
- [Langfuse: OpenTelemetry get started](https://langfuse.com/docs/opentelemetry/get-started)

## 5.1 Write the check that would have caught today's bug

*A deterministic check is a plain function that fails on the exact bug you saw, runs on every prompt change, and never asks a model for its opinion.*

About 10 minutes. Read it on the site: https://learnagenticpatterns.com/course/the-check-that-would-have-caught-the-bug

**Trace: Eval run for step 1 extraction, six cases, four checks per case**

```
 1 SYSTEM eval: support-extraction-v3  cases: 6  checks: json_parses, order_id_ok, issue_not_empty, no_reply_text
 2 USER   case 1  ticket "Order 51902 arrived in black, I ordered navy"  -> {order_id: "51902", issue: "wrong colour"}  PASS
 3 USER   case 2  ticket "Where is my refund for 30441?"  -> {order_id: "30441", issue: "refund status"}  PASS
 4 LLM    case 3  ticket "I was charged twice for order 88213, please fix this today"  -> {order_id: "82813", issue: "double charge"}  order_id_ok: matches /^\d{5}$/  PASS
 5 USER   case 4  ticket "No order number, just want to cancel my subscription"  -> {order_id: null, issue: "cancel subscription"}  PASS
 6 TOOL   case 5, case 6  PASS
 7 DONE   6 passed, 0 failed  suite green  prompt v3 approved
```

Broken at line 4. The order_id check tests the shape of the answer, five digits, not its content. 82813 is five digits, so Tuesday's exact bug passes a green suite. The check must be "ticket text contains order_id", which fails here and on every future digit swap.

### What a check is

A check is a function. It takes the input and the output of one step and returns pass or fail. No model inside it. For the double charge run the checks write themselves once you say what broke: the output must parse as JSON; the order_id must appear, as a string, in the ticket text; the issue field must not be empty; a ticket that contains "charged twice" cannot come back with urgency low; step one must not contain a customer reply.

Hamel Husain calls these level one evals, the unit tests of an AI product, and his advice is to write them from real failures, not from imagination. Anthropic's eval guide says the same from the other side: prefer many cases with cheap automated grading over a few cases graded by hand. Checks are the cheap grading. Braintrust's autoevals library ships the common ones as scorers that return 0 to 1: exact match, JSON validity, Levenshtein distance, numeric difference. Most of your checks will be ten lines you wrote yourself.

### Where checks come from

Every check in a good suite has a date next to it. Tuesday's bug was a swapped digit, so Tuesday's check is "order_id is a substring of the ticket". The rule is simple: when a run fails in production, before you touch the prompt, write the check that fails on that trace. Then fix the prompt and watch the check go green. Then keep the check forever.

The reason to write the check first is not ceremony. It is that the check is the only proof that the fix fixed anything. A prompt edit that feels right and a check that goes from red to green are two different levels of evidence, and only the second one survives the next prompt edit.

### The check that looks right and catches nothing

The eval run below is the trap. The suite has six cases. All six pass. The bug is at line 4: the check for the order number is "matches five digits". The model returned 82813. That is five digits. The check tested the shape of the answer, not its content, and the exact bug from Tuesday sails through a green suite.

This happens constantly, because shape checks are easy to write and feel thorough. Is it JSON, does it have the fields, are they the right type. All useful, none of them about the thing that broke. The test of a check is one question: if I replay today's broken trace, does it fail? If the answer is no, you have a schema validator, not an eval.

The fix is one line. Replace "matches five digits" with "ticket text contains order_id". Now 82813 fails against a ticket that says 88213, and so does any other digit swap the model will ever make.

### What a senior engineer does

Keep the checks in the repository next to the prompt, as code, with the case files beside them. Run them on every change to the prompt, the model name or the tools, the way you run unit tests on every commit. Keep each check binary. A score of 0.7 on "order id correctness" means nothing; the number is either in the ticket or it is not. Save averaging for the summary line, never for the decision.

Add the production trace that caused the bug as a case, with the real ticket text and the expected fields. That is where the held out set in lesson 5.5 begins. And when a check cannot be written because the question is a judgment, such as "is this reply apologetic enough", stop. That is lesson 5.2, and it needs a different tool.

### What to say in the interview

"The first thing I write after a production failure is the check that fails on that trace. For the double charge it was a substring check: order_id in ticket text. It runs on every prompt change. I know it works because it was red before the fix and green after." If they ask about the green suite that missed the bug, say the words "shape, not content" and they will nod.

### Stop and think

**Q.** A suite of six cases is all green and the swapped digit bug is in case 3. What is wrong with the check, and what is the one question that tells you whether a check is worth keeping?

**A.** The check tests the shape (five digits) instead of the content (the digits are in the ticket). The question is: if I replay today's broken trace through this check, does it fail? If not, it is a schema validator, not an eval.

### In the interview

**Q.** A bug reached production last week. Walk me through what you added to your evals.

**Strong answer.** The bug was an extraction step returning order 82813 for a ticket that said 88213. Before touching the prompt I added that trace as a case and wrote a check: the extracted order_id must be a substring of the ticket text, plain string comparison, no model. It was red. I also found an existing check that said "five digits" and had passed the bad output, so I replaced it; shape checks do not catch content bugs. Then I split the prompt and the new check went green. It runs on every change to the prompt or model name now, with the other forty cases. The check is the proof the fix worked, and it stays after the prompt changes again.

**Weak answer.** I added a few more test tickets and checked that the JSON came back with the right fields. The suite passed, so the fix was good. This checks the shape of the output and would pass the exact digit swap that caused the bug.

### Sources

- [Hamel Husain, Your AI Product Needs Evals (level 1: unit tests and assertions)](https://hamel.dev/blog/posts/evals/) (2024)
- [Anthropic, Define success criteria and build evaluations ("prioritize volume over quality")](https://platform.claude.com/docs/en/test-and-evaluate/develop-tests)
- [Braintrust autoevals: scorers return 0 to 1 (exact match, JSON validity, Levenshtein)](https://github.com/braintrustdata/autoevals)
- [Braintrust docs: evals (data, task, scores)](https://www.braintrust.dev/docs/guides/evals)

## 5.2 Pick the rubric: an LLM judge, and how to calibrate it against your own labels

*When the question is a judgment, a model can grade it, but only after you have labeled the cases yourself and measured how often the judge agrees with you.*

About 12 minutes. Read it on the site: https://learnagenticpatterns.com/course/pick-the-rubric-the-llm-judge

**Trace: Calibration table: judge verdict against the support lead's hand labels, 40 replies**

```
 1 SYSTEM judge: gemini-2.5-flash, temperature 0  rubric v1: names the problem, states next action and owner, no unsupported claim  output: critique then PASS or FAIL
 2 USER   case 04  human FAIL "says refund issued, ticket only asked"  judge FAIL "claims refund already issued"  agree
 3 USER   case 11  human PASS  judge PASS  agree
 4 LLM    case 23  human FAIL "warm, long, never says who refunds or when"  judge PASS "empathetic, thorough, professional tone"  disagree
 5 USER   case 31  human PASS  judge FAIL "too short"  disagree
 6 TOOL   agreement 34/40 = 85%  both PASS rate 0.80  chance agreement 0.68  kappa (0.85 - 0.68) / (1 - 0.68) = 0.53
 7 DONE   verdict: not calibrated  edit rubric: "length and politeness do not count"  re-run
```

Broken at line 4. The judge passed a reply because it was long and warm, which is verbosity bias, the failure the MT-Bench paper documents. The rubric said nothing about length, so the judge filled the gap with its own preference. The fix is a rubric line, then a re-run and a new kappa, not trusting the 85%.

### When a check is not enough

"Does the reply address the customer's actual problem?" No substring check answers that. A reply can mention the order number and the words "double charge" and still be useless. For this kind of question you grade with a model: give it the ticket, the reply and a rubric, and ask for a verdict. That is an LLM judge.

Judges work better than people expected. The MT-Bench paper from 2023 found that GPT-4 as a judge agreed with human raters over 80% of the time, the same rate at which the humans agreed with each other. It also named the ways judges fail: position bias (in pairwise grading the first answer wins more often), verbosity bias (longer looks better), and self enhancement bias (a model prefers its own writing). None of those go away by asking nicely. You design around them.

### The rubric

Four rules, from Hamel Husain's judge guide and Anthropic's eval docs. One, the verdict is pass or fail, not a score from 1 to 5. A 3 means nothing you can act on and two raters will not agree on what a 3 is. Two, the judge writes a short critique before the verdict, so you can see why it decided and so its reasoning is on the record. Three, the judge is a different model from the one being graded, to blunt self preference. Four, the rubric is written by the one person who knows what good looks like, the domain expert, in their words, with one or two examples of a pass and a fail.

A rubric for the support reply looks like this: "Pass if the reply names the customer's problem in its own words, states the next action and who takes it, and contains no claim the ticket does not support. Fail otherwise. Write one sentence of reasoning, then PASS or FAIL." Short. Nothing about tone, because tone was not the bug.

### Calibration

A judge you have not measured is a second opinion from a stranger. So before you trust it, label cases yourself. Take forty real replies, read each one with the rubric in hand, write pass or fail and a one line reason. Then run the judge on the same forty and compare.

Agreement rate is the easy number: matches divided by cases. In the calibration table below the judge matches the human on 34 of 40, so 85%. The catch is that agreement can be high by chance when most cases are passes. Cohen's kappa corrects for that: kappa equals (observed agreement minus chance agreement) divided by (1 minus chance agreement), where chance agreement comes from how often each rater says pass. If both say pass 80% of the time, chance agreement is 0.8 times 0.8 plus 0.2 times 0.2, which is 0.68, and 85% observed gives kappa of 0.53. Landis and Koch's bands call 0.41 to 0.60 moderate, 0.61 to 0.80 substantial, above 0.80 almost perfect. A judge at 0.53 is not ready.

Then look at the six disagreements one by one. In the table, case 23 is the pattern: the human failed a reply that was long, warm and wrong about the next step, and the judge passed it. That is verbosity bias, and the fix is a line in the rubric: "length and politeness do not count". Re-run, re-measure. Hamel's guide describes this loop, expert labels, judge, disagreements, rubric edit, until agreement is high and stays high. Keep ten of the forty labels out of the loop so you can check you did not tune the rubric to the labels.

### What to say in the interview

"Pass or fail with a critique, a different model as judge, a rubric written by the expert. I labeled forty cases by hand first, measured agreement and kappa, read the disagreements, fixed the rubric, and re-measured. We trusted the judge at kappa above 0.7 and we re-check it every time the rubric or the judge model changes." The number they want to hear is the kappa, not the agreement rate.

### Stop and think

**Q.** The judge agrees with your labels 85% of the time. Why is that number not enough, and what do you compute instead?

**A.** When most cases are passes, two raters agree often by chance alone. Cohen's kappa subtracts the chance agreement: with both passing 80% of the time, 85% observed gives kappa 0.53, which Landis and Koch call moderate. You also read the disagreements, because they show the bias in the rubric.

### In the interview

**Q.** You used an LLM as a judge. How do you know the judge is right?

**Strong answer.** I do not assume it is. I had the support lead label forty real replies pass or fail with a one line reason, using a rubric she wrote. Then I ran the judge, a different model from the one under test, at temperature zero, critique first then verdict. Agreement was 85% but kappa was only 0.53, because most replies pass and chance agreement was high. The disagreements showed the judge passing long polite replies that never said who would act. I added one rubric line, re-ran, and kappa went to 0.74 on ten labels I had held back. We re-calibrate whenever the rubric or the judge model changes, and the judge grades the dev set, never the final decision on a factual check.

**Weak answer.** We use GPT-4 as the judge with a 1 to 10 score, and the scores look reasonable when we spot check them. This has no labels to compare against, a scale nobody can agree on, and no number that says how often the judge is wrong.

### Sources

- [Hamel Husain, Creating a LLM-as-a-Judge That Drives Business Results (expert labels, pass/fail, critiques, iterate to agreement)](https://hamel.dev/blog/posts/llm-judge/) (2024-10)
- [Zheng et al., Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena (over 80% agreement; position, verbosity and self enhancement bias)](https://arxiv.org/abs/2306.05685) (2023)
- [Anthropic, Define success criteria and build evaluations (LLM grading tips, use a different model as grader)](https://platform.claude.com/docs/en/test-and-evaluate/develop-tests)
- [Cohen, A coefficient of agreement for nominal scales (kappa)](https://doi.org/10.1177/001316446002000104) (1960)
- [Landis and Koch, The measurement of observer agreement for categorical data (kappa bands)](https://doi.org/10.2307/2529310) (1977)

## 5.3 The check and the judge disagree

*A factual check is a veto, a judge is an opinion, and a pipeline that averages the two will ship a wrong number wrapped in a nice reply.*

About 10 minutes. Read it on the site: https://learnagenticpatterns.com/course/the-check-and-the-judge-disagree

**Trace: Scored eval run, mean of three scorers, ship threshold 0.6**

```
 1 USER   case 17  ticket "I was charged twice for order 88213, please fix this today"
 2 LLM    reply: "So sorry about the double charge on order 82813. We will refund the extra payment within 3 days."
 3 TOOL   check order_id_in_ticket: "82813" in ticket -> false  score 0
 4 TOOL   judge addresses_problem: "names the double charge, promises refund and timing" -> PASS  score 1
 5 TOOL   judge tone: PASS  score 1
 6 SYSTEM mean(0, 1, 1) = 0.67  >= 0.6  verdict: ship
 7 DONE   run summary: 40/40 above threshold  deploy prompt v4
```

Broken at line 6. The mean treats a failed factual check as one vote among three. The judges passed the reply without being asked whether the order number was right, so their passes cannot outweigh the check. A factual check is a gate: any fail is a fail, and judges only run on cases that passed the gates.

### What broke

A team had both tools from the last two lessons. A substring check on the order number, and a calibrated judge on "does the reply address the problem". Then they wired them into one score. Each case got the mean of its scorers: the check at 0 or 1, the judge at 0 or 1, and a third scorer for tone. A case shipped if its mean was 0.6 or higher.

The run below is what happened next. The reply quoted order 82813 for a ticket about 88213. The check failed: 0. The judge passed: the reply named the double charge, promised a refund, sounded sincere. Tone passed. Mean 0.67. Shipped. A customer got a sincere apology about an order that is not theirs.

### Why it broke

The check and the judge measure different kinds of truth. The check measures a fact: these digits are or are not in that text. The judge measures a judgment: this reply does or does not do the job. A fact that fails cannot be outvoted by two judgments that pass, because the judgments were made without knowing the fact. The judge was never asked "is the order number right". It was asked "does this reply address the problem", and from inside the reply the answer looked like yes.

Averaging hid this. A mean treats every scorer as the same kind of evidence. It is the eval equivalent of the double charge prompt itself: three jobs in one number, and when the first one is wrong the others cannot save it.

### The three kinds of disagreement

Check fails, judge passes. The one above. The check wins. Facts are vetoes. Nothing with a failed factual check ships, whatever the judge says. Treat the judge's pass as a note that the reply would have been fine if the fact were right.

Check passes, judge fails. The reply has the right number and the judge still says it does not do the job. This is the useful one. Read the case. Either the judge found something no check covers, such as a reply that answers a different question, or the judge is wrong, which lesson 5.2 taught you to measure. If the judge is right, ask whether the failure can be turned into a check. "The reply must mention a next action" can become a regex for a verb list. Many judge failures become checks over time, and the judge is left with the cases that need reading.

Both pass, the customer complains. Neither tool was asking the right question. Shankar and colleagues called this criteria drift in 2024: as people grade outputs, their idea of what good means changes, and the rubric written last month no longer matches. Hamel's field guide gives the cure: read the production traces, every week, and let the new failure categories write the next rubric line and the next check.

### What a senior engineer does

Two tiers, not one number. Tier one is the factual checks, each one a gate: any fail is a fail. Tier two is the judges, run only on cases that passed tier one, reported per rubric, never averaged with tier one. The summary line of an eval run then reads "38 of 40 passed the checks; of those, 35 passed the judge" and the two numbers mean different things.

Keep a list of disagreements as a first class output of every run. They are the most valuable rows in the table. A case where the check and the judge disagree is either a bug in the judge, a missing check, or a drift in the rubric, and each of those is a task someone should do this week.

### What to say in the interview

"Checks are vetoes, judges are opinions, and I never average them. The summary has two numbers. When they disagree I read the case: if the judge was right, I try to turn it into a check; if the check was right, the judge rubric was asked the wrong question." Then tell the story of the sincere apology to the wrong customer, if you have one. Everyone does.

### Stop and think

**Q.** The substring check fails and the judge passes. Which one wins, and what is the one thing you must never do with the two scores?

**A.** The check wins. A factual check is a veto; the judge was asked a different question and never saw the fact. Never average them into one number. Report checks and judges as two tiers, and run the judge only on cases that passed every check.

### In the interview

**Q.** Your deterministic check and your LLM judge give different verdicts on the same output. What do you do?

**Strong answer.** It depends which way they disagree. If the check fails and the judge passes, the check wins; the check is a fact and the judge was never asked about it. We had exactly this: a reply with the wrong order number, a judge pass for sincerity, and a pipeline that averaged them to 0.67 and shipped. I replaced the mean with two tiers: checks are gates, judges run only on what passes the gates. If the check passes and the judge fails, I read the case. Either the judge found a real gap, and I try to write a check for it, or the judge is wrong and that goes into the calibration set. Every disagreement becomes one of those three tasks.

**Weak answer.** I would weight the scores, maybe give the deterministic check more weight so it counts more in the average. This still lets enough judge passes outvote a failed fact. A wrong order number is a fail no matter how the reply reads.

### Sources

- [Shankar et al., Who Validates the Validators? (criteria drift)](https://arxiv.org/abs/2404.12272) (2024)
- [Hamel Husain, A Field Guide to Rapidly Improving AI Products (error analysis, read the traces)](https://hamel.dev/blog/posts/field-guide/) (2025)
- [Zheng et al., Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena (judge biases)](https://arxiv.org/abs/2306.05685) (2023)
- [Panickssery et al., LLM Evaluators Recognize and Favor Their Own Generations](https://arxiv.org/abs/2404.13076) (2024)

## 5.4 The flaky eval: the test that passes on Tuesdays

*An eval that flips without a code change is measuring the clock, the sampler or the vendor, and the fix is to pin what you can and count what you cannot.*

About 11 minutes. Read it on the site: https://learnagenticpatterns.com/course/the-flaky-eval-passes-on-tuesdays

**Trace: Case 17 across two eval runs, nothing changed in the repository**

```
 1 SYSTEM run 2026-10-13 (Tuesday)  suite support-extraction  40 cases
 2 USER   case 17  ticket "Charged twice, I need this fixed before Friday"  expected urgency: high
 3 SYSTEM system prompt: "Today is {date}. Urgent means due within 3 days."  date = clock -> 2026-10-13
 4 LLM    -> {order_id: null, issue: "double charge", urgency: "high"}  Friday is 3 days away  PASS
 5 SYSTEM run 2026-10-19 (Monday)  same commit, same model  date = clock -> 2026-10-19
 6 LLM    -> {order_id: null, issue: "double charge", urgency: "normal"}  Friday is 4 days away  FAIL
 7 DONE   suite: 39/40  case 17 marked flaky  engineer diffs prompts for a morning
```

Broken at line 3. The prompt reads the real clock inside an eval, so the correct label for a ticket that says "before Friday" changes with the day the suite runs. The date belongs in the case input, frozen at 2026-10-13, so the expected label is right every day of the week.

### What broke

Case 17 in the support suite passed on Tuesday 13 October and failed on Monday 19 October. Nothing in the repository changed between the two runs. The team spent a morning diffing prompts. The trace below shows the cause in one line: the system prompt says "Today is {date}. Urgent means due within 3 days." The ticket says "before Friday". On Tuesday, Friday is three days away, so the model said high and the case passed. On Monday, Friday is four days away, so the model said normal and the expected label, written on a Tuesday, was wrong.

The eval was measuring the calendar. It would pass every Tuesday, Wednesday and Thursday and fail every Monday, forever.

### Why evals flake

Flaky tests are old news. Google reported in 2016 that 1.5% of its test runs gave a flaky result and almost 16% of its tests showed some flakiness. Evals of model calls add four new causes on top of the usual ones.

The sampler. Any temperature above zero is a coin flip by design. Temperature zero is better but not deterministic: Thinking Machines showed in September 2025 that 1,000 completions at temperature zero from one open model gave 80 distinct outputs, because the kernels on the server change their arithmetic with batch size. The judge. It is a model too, with the same sampler, so a flaky judge can fail a stable output. The clock and the world. Dates in the prompt, live tool calls, search results, exchange rates. The vendor. A model name that is an alias moves underneath you when the provider updates it.

The tau-bench paper from 2024 put a number on how bad this gets for agents: the best agent they tested passed fewer than half the tasks once, and when they required the same task to pass eight runs in a row (pass^8), it was under 25% in the retail domain. One green run is a weak claim.

### What a senior engineer does

Pin what you can. The date is part of the case input, not read from the clock: case 17 carries now = 2026-10-13 and the expected label is right forever. Tool results are recorded once and replayed, so the eval never calls the live API. The model is a dated version, not an alias, and the eval log records which one ran. The judge runs at temperature zero on a pinned model and its rubric is versioned.

Count what you cannot pin. Run every case more than once. Report the pass rate per case, not a single boolean, and for the cases that gate a deploy require all runs to pass, which is pass^k. A case at 3 of 5 is a flaky case, and a flaky case is a bug report: either the prompt is sitting on a decision boundary, or the case is ambiguous, or the check is too tight. Quarantine it from the gate, but do not delete it, and give someone the ticket.

Alert on the trend, not the run. One failure on a 40 case suite is a 2.5 point move. Three runs in a row below last week's rate is a signal. One run is noise until proven otherwise.

### The eval that was right to flake

Some flakiness is the product telling the truth. If a case passes 3 of 5 times with everything pinned, the agent really does get that case wrong two times in five, and customers see the same odds. Do not fix the eval. Fix the agent, and keep the case at pass^5 so the fix has to hold.

### What to say in the interview

"Flaky evals come from the sampler, the judge, the clock and the vendor. I pin the model version, freeze dates and tool results inside the case, run the judge at temperature zero, and run every case five times. The deploy gate is pass^k on the cases that matter. A case that flakes with everything pinned is a real defect rate, and that goes to the backlog, not to the delete key."

### Stop and think

**Q.** Case 17 passes on Tuesday and fails on Monday with no code change. What was the eval measuring, and where should the date live?

**A.** It was measuring the calendar: the prompt read the real clock and the ticket said "before Friday", so the right urgency changed by weekday. The date belongs in the case input, pinned, so the expected label is stable. The same rule applies to tool results and model versions.

### In the interview

**Q.** How do you deal with non determinism in your evals?

**Strong answer.** I separate what I can pin from what I cannot. Pinned: a dated model version, dates and tool results frozen inside each case, the judge at temperature zero on a pinned model, a versioned rubric. Not pinned: the sampler, which is not deterministic even at temperature zero. So every case runs five times and the gate for a deploy is all five passing on the cases that matter. A case that lands at three of five with everything pinned is a real defect rate, and it goes to the backlog, not out of the suite. Our last flake was a prompt that read the real clock; a ticket saying "before Friday" changed its correct urgency by weekday. The date moved into the case and it has been stable since.

**Weak answer.** We set temperature to zero so the outputs are deterministic, and if a test flakes we re-run it until it passes. Temperature zero is not deterministic in practice, and re-running until green turns a 60% case into a false pass.

### Sources

- [Micco, Flaky Tests at Google and How We Mitigate Them (1.5% of runs, almost 16% of tests)](https://testing.googleblog.com/2016/05/flaky-tests-at-google-and-how-we.html) (2016-05)
- [He, Defeating Nondeterminism in LLM Inference, Thinking Machines (1,000 completions at temperature 0, 80 distinct)](https://thinkingmachines.ai/blog/defeating-nondeterminism-in-llm-inference/) (2025-09)
- [Yao et al., tau-bench (pass^k; best agent under 50% once, pass^8 under 25% in retail)](https://arxiv.org/abs/2406.12045) (2024)

## 5.5 The held out set: 40 cases from real transcripts, labeled by hand

*Where the cases come from, who labels them, and why the forty you tune against and the forty you report on must never be the same forty.*

About 12 minutes. Read it on the site: https://learnagenticpatterns.com/course/the-held-out-set-forty-cases

**Trace: Dataset run, dev and held out, prompt v7 to v8**

```
 1 SYSTEM dataset support-extraction  dev: 40 cases  held out: 40 cases  sampled by category from September production traces  labeled by the support lead, pass/fail plus reason
 2 SYSTEM prompt v7  dev: 38/40 pass
 3 SYSTEM prompt v7  held out: 29/40 pass  fails: 8 no order number, 3 two orders in one ticket
 4 LLM    engineer: copies the 11 failing held out tickets into the prompt as worked examples
 5 SYSTEM prompt v8  held out: 39/40 pass
 6 DONE   report: 97.5% on held out, up from 72.5%  ship v8
```

Broken at line 4. The held out cases went into the prompt, so the set no longer measures anything; the 39 of 40 is memorization of eleven tickets. The failures named two under sampled categories. Fresh cases from those categories belong in the dev set, the fix is made against them, and held out is run once more.

### Where the cases come from

Not from your head. From the trace store in lesson 5.0. Pull a sample of real runs from the last month, and read them. Hamel Husain's field guide calls this error analysis: read the trace, write one line on what went wrong, keep going until the lines start repeating, then group them. For the support agent the groups were: wrong order number, no order number in the ticket, two orders in one ticket, refund already issued, wrong language. Those groups are your case categories, and the counts tell you which ones matter.

Then sample cases by category, not at random. Random sampling gives you forty easy tickets and one hard one. Take eight from each of the five categories, so every category can move the number. Where production has no example yet of a category you know exists, write two or three by hand and mark them synthetic, so you remember which rows are real.

### Who labels, and how

One person who knows the job. For a support agent that is the support lead, not the engineer. Each case gets the input, the expected output for the checks, and a pass or fail with a one line reason for the judge, in that person's words. Pass or fail, not a scale, for the reason lesson 5.2 gave. Anthropic's eval guide prefers many cheaply graded cases to a few expensive ones, and that is true for the dev set. For the held out set, forty hand labeled cases is the price of a number you can say out loud.

Labels drift. Shankar and colleagues showed in 2024 that graders change their own criteria as they grade. So the labeler writes the reason, not just the verdict, and the reasons get re-read when the rubric changes.

### Two sets, and the wall between them

The dev set is the forty you look at every day. You tune the prompt against it, you add today's bug to it, you read its failures. The held out set is another forty, same categories, that you run only when you want to report a number, and never read while tuning. The wall between them is the only thing that makes the reported number mean anything.

The run below is the wall coming down. Prompt v7 scored 38 of 40 on dev and 29 of 40 on held out. The 11 held out failures were real: eight tickets with no order number, three with two orders, categories the dev set had under sampled. The engineer did the fast thing at line 4: pasted the eleven failing tickets into the prompt as examples. v8 scored 39 of 40 on held out. Report: 97.5%. Ship.

That 97.5% measures memory, not skill. The held out set has been seen by the prompt, so the next real ticket with two orders is no more likely to pass than it was with v7. The right move was slower: the eleven failures name two under sampled categories; go back to the trace store, pull fresh cases from those two categories into the dev set, fix the prompt against them, and run held out once more.

### Reading the number honestly

With forty cases, one case is 2.5 points. A move from 34 to 36 is two cases, and lesson 5.4 showed that two cases can flip on the sampler alone. So report counts, not just percentages: "36 of 40, up from 34, both at five runs each" says more than "90%". Report by category too, because 36 of 40 with all four failures in one category is a different product from 36 of 40 spread evenly.

Refresh on a schedule. Every month, retire the held out cases that have been stable longest into the dev set and replace them with fresh production traces, labeled the same way. The held out set stays small, stays real, and stays unseen.

### What to say in the interview

The question is "how big was your eval set and where did the cases come from". The answer has four parts and takes twenty seconds. "Eighty cases, forty dev and forty held out. Sampled by failure category from last month's production traces, eight per category, a few synthetic ones marked as such. Labeled pass or fail with a reason by the support lead. Held out is run only for the report and refreshed monthly." Then stop. The follow up will be about one category, and you will have a story for it.

### Stop and think

**Q.** Prompt v8 went from 29 to 39 of 40 on the held out set. Why is that number worthless, and what should have happened to the eleven failures instead?

**A.** The eleven failing held out tickets were pasted into the prompt, so v8 memorized them and the held out set is no longer unseen. The failures named two under sampled categories. The fix is to pull fresh traces from those categories into the dev set, tune against those, and run held out once more.

### In the interview

**Q.** How big was your eval set and where did the cases come from?

**Strong answer.** Eighty cases: forty dev, forty held out. They came from production traces, not from us. I read about a hundred runs from the trace store, wrote one line per failure, and grouped them into five categories, things like no order number in the ticket and two orders in one ticket. Then I sampled eight per category into each set, and wrote three synthetic cases for a category we had no real example of yet, marked as synthetic. The support lead labeled every case pass or fail with a one line reason. We tune against dev only. Held out runs for the monthly report, five runs per case, and we report counts by category, not one percentage. Last month it was 36 of 40, with three of the four failures in the two orders category, so that is what we worked on.

**Weak answer.** We have a set of about twenty test prompts we wrote when we started, and we run them before each release to make sure nothing regressed. These are not real inputs, there is no held out set, and twenty cases written by the builder miss the categories only production shows.

### Sources

- [Hamel Husain, A Field Guide to Rapidly Improving AI Products (error analysis, categories from real traces)](https://hamel.dev/blog/posts/field-guide/) (2025)
- [Anthropic, Define success criteria and build evaluations (volume over quality, task specific test sets)](https://platform.claude.com/docs/en/test-and-evaluate/develop-tests)
- [Shankar et al., Who Validates the Validators? (criteria drift while labeling)](https://arxiv.org/abs/2404.12272) (2024)
- [Braintrust docs: datasets](https://www.braintrust.dev/docs/guides/datasets)
- [Langfuse docs: datasets](https://langfuse.com/docs/datasets/overview)

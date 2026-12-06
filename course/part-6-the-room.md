# Part 6: The room

System design, the take home, and the simulation

5 lessons, 1 h 40 min.

| # | Lesson | Minutes |
|---|---|---|
| 6.1 | Design an agent that reviews pull requests | 12 |
| 6.2 | Send it somewhere: OpenTelemetry spans into Braintrust and Arize Phoenix | 11 |
| 6.3 | The take home, done right: a small agentic RAG system with a scored eval, in an evening | 12 |
| 6.4 | The behavioral round: three stories, each with a trace behind it | 11 |
| 6.5 | The interview simulation: what it is, how it is scored, how to prepare | 10 |

## 6.1 Design an agent that reviews pull requests

*The one page answer: what one review is, what the agent may call, when it stops, how you know it works, and what a review costs.*

About 12 minutes. Read it on the site: https://learnagenticpatterns.com/course/design-the-pull-request-review-agent

**Trace: Pull request review agent, one planned run**

```
 1 USER   PR #4821 opened: "Retry failed webhook deliveries", 212 lines changed, CI green
 2 SYSTEM budget: 12 tool calls, 60k input tokens, 3 minutes, max 5 comments, diff under 800 lines: ok
 3 TOOL   read_diff(pr=4821) -> 212 lines across 3 files
 4 LLM    plan: retry loop in webhooks/deliver.py; check backoff, attempt cap, idempotency
 5 TOOL   read_file(path=webhooks/deliver.py, lines=40-95) -> retry loop, no attempt cap
 6 TOOL   search_repo(q="MAX_ATTEMPTS") -> 0 results
 7 LLM    finding: the retry loop has no cap; a dead endpoint retries forever
 8 TOOL   post_comment(path=webhooks/deliver.py, line=61, body="No cap on attempts; a dead endpoint retries forever. Add MAX_ATTEMPTS and a dead letter.") -> posted
 9 DONE   status: review posted, 1 comment, 4 tool calls, 31k input tokens, 48 seconds
```

### The question and the shape of the answer

The interviewer says: "Design an agent that reviews pull requests." You have twenty minutes and a whiteboard. The weak answer starts with the model. The strong answer starts with five headings, written on the board before you say anything else: scope, tools, stop conditions, evals, cost. Everything you say after that goes under one of them.

This lesson is that page. The trace at the end is one planned run through the design, the way you would draw it in the last five minutes.

### Scope: what one review is

Input: one pull request, its diff, the files it touches, the description, and the CI result. Output: at most five comments, each tied to a file and a line, plus one line at the top saying what was checked. The agent never approves and never merges. A person does that.

Out of scope: style and formatting, because a linter already does it for free. Rewriting the change. Reviewing a diff over 800 changed lines: the agent posts one comment asking for a split and stops, because large diffs are where a reviewer, human or model, misses the most. Google reported in 2023 that about 7.5 percent of its code review comments were being resolved by model suggested edits. That is the scale to aim at: useful comments on a slice of the work, not a replacement for the reviewer.

### Tools, and what the agent may touch

Four tools. read_diff(pr) returns the change. read_file(path, lines) returns a window of a file at the base commit. search_repo(q) finds callers and definitions. post_comment(path, line, body) writes a comment. There is no tool that pushes, approves, merges or edits the branch. The tool list is the permission list: if the agent cannot call it, prompt injection in a commit message cannot make it happen either.

Read tools are cheap and get a count cap. post_comment is the only write, and it is capped at five per run and checked in code: the path must be in the diff and the body must be under 600 characters.

### Stop conditions

The loop ends when the first of these is true: the review is posted, twelve tool calls have been made, 60,000 input tokens have been spent, three minutes have passed, or the same tool call repeats with the same arguments. Each one is a line of code around the loop, not a sentence in the prompt. A prompt that says "be efficient" is not a stop condition.

When a cap fires before a review is posted, the agent posts nothing and logs why. A half review is worse than no review, because the reviewer assumes the rest was checked.

### Evals, cost, and what to say

Evals: forty past pull requests where a person found a real bug, labeled by hand with the file and line. Two numbers. Of the forty bugs, how many did the agent comment on (recall). Of all the comments the agent posted, how many did the reviewer resolve rather than dismiss (a precision proxy from the live data). A judge for "is this comment useful" is calibrated against the same forty labels before it is trusted, as in Part 5.

Cost: three model calls per review, about 40,000 input tokens and 4,000 output. At the mid tier price on the Anthropic pricing page in October 2026, 2 dollars per million input tokens and 10 per million output, that is about 12 cents a review. Two hundred pull requests a week is about 24 dollars. Say the number out loud. Interviewers remember candidates who priced the thing.

In the room, go heading by heading and give one concrete item under each. Then draw the planned run. The whole answer fits on one page, and that is the point.

### Stop and think

**Q.** The agent finds a real bug in a pull request that is 1,200 lines long. What does it do with it?

**A.** Nothing. The size rule fires before the review starts: one comment asking for a split, then stop. The agent never saw the bug, because it never read the diff. That is by design: a review of a huge diff is the one most likely to miss things, and a partial review is read as a full one.

### In the interview

**Q.** Design an agent that reviews pull requests. Walk me through it.

**Strong answer.** I would start with scope. One pull request in, at most five line comments out, never an approve or a merge. Diffs over 800 lines get a comment asking for a split. Four tools: read the diff, read a file window, search the repo, post a comment. Nothing that writes to the branch, so injected text in a commit message has nothing to use. Stop conditions in code: twelve tool calls, 60,000 input tokens, three minutes, or a repeated call. Evals: forty past PRs with a human found bug labeled by file and line; I measure how many the agent flags and how many of its comments reviewers resolve. Cost is about three calls and 12 cents a review, so a few dollars a day for a team. I would ship it as comment only and look at the resolve rate for two weeks before giving it anything else.

**Weak answer.** I would give a strong model the diff and ask it to find bugs, then add a reflection step so it double checks itself, and maybe let it run the tests. This has no scope, no stop condition and no measurement, so there is no way to know if it works or what it costs.

### Sources

- [Building effective agents, Anthropic: workflows, agents and when to stop](https://www.anthropic.com/research/building-effective-agents) (2024)
- [Resolving code review comments with ML, Google Research blog (7.5 percent of comments)](https://research.google/blog/resolving-code-review-comments-with-ml/) (2023)
- [Claude Code GitHub Actions: an agent that comments on pull requests](https://docs.anthropic.com/en/docs/claude-code/github-actions) (2025)
- [Anthropic pricing page (per million token prices)](https://www.anthropic.com/pricing) (2026)

## 6.2 Send it somewhere: OpenTelemetry spans into Braintrust and Arize Phoenix

*Your agent already emits OpenTelemetry spans. This lesson wires them into Braintrust and into Arize Phoenix, then does the four verbs every platform does: log, collect, score, compare.*

About 11 minutes. Read it on the site: https://learnagenticpatterns.com/course/send-the-spans-somewhere

**Trace: The double charge run, exported and scored**

```
 1 USER   I was charged twice for order 88213, please fix this today
 2 LLM    span gen_ai.request.model=claude-sonnet-5-5  in=412 out=71  extraction: {"order": "82813"}
 3 TOOL   span send_email(to=customer, body=reply) -> sent
 4 SYSTEM exporter: OTLP/HTTP -> api.braintrust.dev/otel  x-bt-parent=project_name:support  3 spans, 1 trace
 5 SYSTEM scorer order_id_in_ticket(trace) -> 0.0   judge tone_matches_issue -> 0.1
 6 DONE   row added to dataset "billing-failures"  experiment baseline: 38/40
```

Broken at line 2. The extraction span carries the wrong order number. Nothing in the run caught it, but the scorer did, because the span had the input and the output as attributes. That is the whole reason to export: a failure becomes a row you can score and compare against the next version.

### The four verbs

Every eval platform does the same four things. Log: receive a trace, one span per model call and tool call, and show it as a tree. Collect: turn interesting traces into a dataset, a list of inputs with expected outputs. Score: run a function or a judge over each row and store a number. Compare: run two versions of the agent over the same dataset and show the rows where the score moved.

Part 5 built the spans. The run in lesson 5.0 is a tree with a root span for the ticket, a child for each model call with gen_ai.request.model and token counts as attributes, and a child for send_email. Nothing about that tree is vendor specific. What follows is only the exporter and the headers.

### Braintrust: an OTLP endpoint behind a bearer token

Braintrust accepts OpenTelemetry over OTLP HTTP. Point the standard exporter at https://api.braintrust.dev/otel, set Authorization: Bearer with your API key, and set x-bt-parent to project_id:<id> or project_name:<name> so the spans land in the right project. Its span processor keeps the spans that carry gen_ai.*, llm.*, ai.* (the Vercel AI SDK) or traceloop.* attributes and maps them onto its own input, output and metrics fields, so a span that follows the GenAI semantic conventions shows up with the model, the prompt and the token counts filled in.

Collect: pick traces in the UI and add them to a dataset, or insert rows from code. Score: an Eval takes data, a task function and a list of scorers, where a scorer is plain code or an LLM judge returning 0 to 1. Compare: every Eval run is an experiment, and the UI diffs it against the previous one row by row.

### Phoenix: OpenTelemetry all the way down

Arize Phoenix is open source and is built on OpenTelemetry. You run it yourself (pip install arize-phoenix, or the Docker image) or use their cloud. The helper package arize-phoenix-otel gives you register(), which sets up a tracer provider with the collector endpoint, by default http://localhost:6006/v1/traces over HTTP, with gRPC as an option. The spans use OpenInference, a set of semantic conventions that sit beside the OpenTelemetry GenAI ones and add openinference.span.kind: LLM, TOOL, AGENT, RETRIEVER, CHAIN. The OpenInference project ships auto instrumentation for most SDKs and a span processor that converts OpenLLMetry spans, so a GenAI span from another library still lands.

Collect: select spans in the UI and save them as a dataset. Score: phoenix.evals runs an evaluator over the rows, or run_experiment takes a dataset, a task and evaluators. Compare: experiments on the same dataset sit side by side.

### Langfuse, in one paragraph

Langfuse also takes OTLP over HTTP, at <host>/api/public/otel/v1/traces, with Basic auth made from your public key and secret key. By default it keeps its own SDK spans, spans with gen_ai.* attributes, and spans from known LLM instrumentation scopes. It has datasets, scores and experiments too. The four verbs again.

### What to say in the interview

The interviewer asks what you used to see inside the agent. The weak answer names a product. The strong answer names the shape: "OpenTelemetry spans with the GenAI attributes, one OTLP exporter, and whichever backend the team already has. I have sent the same spans to Braintrust with a bearer token and to a local Phoenix with register(). Then I built a dataset from the failed traces, wrote one code scorer and one judge, and compared the fix against the baseline on the same forty rows." The trace below is the double charge run going through exactly that: exported, scored, and caught.

### Stop and think

**Q.** What are the four verbs, and which one needs a dataset before it can run?

**A.** Log, collect, score, compare. Compare needs a dataset, because it runs two versions over the same rows and shows where the score moved. Without a fixed set of inputs you are comparing two different samples of traffic, not two versions of the agent.

### In the interview

**Q.** What did you use to see inside the agent, and how did you turn what you saw into a test?

**Strong answer.** The agent emits OpenTelemetry spans, one per model call and tool call, with the GenAI attributes for model and tokens and the prompt and output on the span. I export over OTLP HTTP. On one project that went to Braintrust: the exporter pointed at api.braintrust.dev/otel with a bearer token and an x-bt-parent header for the project. On another it went to a Phoenix I ran locally with register() from arize-phoenix-otel, which uses OpenInference span kinds. Either way the next step is the same: I pulled the failed traces into a dataset of forty rows, wrote a code scorer for the thing that broke and a judge for tone, calibrated the judge against my own labels, and ran the fix as an experiment against the baseline on the same rows. The comparison is what told me the fix held.

**Weak answer.** We used LangSmith, it shows the traces and you can see what the model said. This names a product and stops at log. It says nothing about the span shape, the dataset, the scorer or the comparison, which is what the interviewer wanted to hear.

### Sources

- [OpenTelemetry semantic conventions for generative AI](https://opentelemetry.io/docs/specs/semconv/gen-ai/) (2025)
- [@braintrust/otel README: span processor, parent header, attribute prefixes](https://github.com/braintrustdata/braintrust-sdk/blob/main/integrations/otel-js/README.md) (2025)
- [Arize Phoenix repository: built on OpenTelemetry, arize-phoenix-otel register()](https://github.com/Arize-ai/phoenix) (2025)
- [OpenInference: semantic conventions and instrumentation for LLM apps](https://github.com/Arize-ai/openinference) (2025)
- [Langfuse Python SDK: OTLP exporter to /api/public/otel/v1/traces with Basic auth](https://github.com/langfuse/langfuse-python) (2025)

## 6.3 The take home, done right: a small agentic RAG system with a scored eval, in an evening

*A corpus you can read, twenty hand labeled questions, a plain pipeline, a number, then one agentic loop that the number justifies. Four hours, planned by the hour.*

About 12 minutes. Read it on the site: https://learnagenticpatterns.com/course/the-take-home-agentic-rag-in-an-evening

**Trace: Take home, plain pipeline, one eval question**

```
 1 USER   Q14: What is the default retry limit for the webhook sender?
 2 TOOL   retrieve(q="default retry limit webhook sender", k=5) -> top score 0.41, chunk 112 "Webhooks: configuring the payload format"
 3 LLM    answer: "The default retry limit is 5 [chunk 112]."
 4 DONE   status: answered, cited chunk 112
 5 SYSTEM eval: retrieval hit 0 (label is chunk 140), citation check 0, judge 0: chunk 112 says nothing about retries
```

Broken at line 3. The top chunk was about payload format and scored 0.41, and the model answered anyway with a number that is not in the corpus. The plain pipeline has no step that asks whether the chunks contain the answer. The agentic version asks, rewrites the query once, and refuses if the second pass also fails. The eval is what shows you this row.

### What they are really grading

The take home says: build a question answering system over this corpus. Most candidates build the system. The ones who get the offer build the measurement. A submission with twenty labeled questions and a score of 14 out of 20 beats a submission with a clever agent and no number, because the reviewer can see what the second one does only by running it, and they will not.

Retrieval augmented generation is the 2020 idea from Lewis and others: fetch passages, then generate with them in the context. Agentic RAG adds a loop: look at what came back, decide whether it answers the question, and search again if not. The loop is worth building only if the eval shows the plain version failing on retrieval. So the eval comes first.

### The plan, by the hour

Hour one: corpus and questions. Pick a corpus you can read in twenty minutes, 30 to 60 pages of one project's docs. Write twenty questions by hand, each with the answer and the passage it comes from. Make five of them unanswerable from the corpus. Those five are the ones that separate a system from a demo.

Hour two: the plain pipeline. Chunk by heading, 300 to 500 tokens a chunk. Embed. Top five by cosine. One model call that answers with a citation to the chunk id, or says "not in the corpus". Save every run as a JSON file with the question, the chunks, the scores and the answer.

Hour three: the eval. Two code checks and one judge. Check one: is the labeled passage in the top five (retrieval hit). Check two: does the answer cite a chunk that contains the labeled passage, and does it say "not in the corpus" on the five unanswerable ones. The judge: a second model call scoring answer correctness against your label, 0 to 2, read against your own twenty labels before you trust it. Run it. Write the numbers down.

Hour four: make it agentic where the numbers say to. If retrieval hit is 13 of 20, the loop is: retrieve, ask the model whether the chunks contain the answer, if not rewrite the query once and retrieve again, then answer or refuse. Cap at two retrievals. Rerun the eval. The README gets a two row table: before and after.

### What makes it agentic, and what to cap

The agentic part is one decision: do these chunks answer the question. That decision is a model call with a yes or no output, and the loop branches on it. Everything else is the plain pipeline. The cap is two retrievals, and the refusal path is a real path: when the second retrieval also fails the check, the system says it did not find the answer and shows the best chunk it had. A system that answers anyway is the broken trace below.

### The numbers to put in the README

List the things you did not build and what they would buy. Anthropic's contextual retrieval post from 2024 measured a 49 percent drop in failed retrievals from adding chunk context before embedding and combining with BM25, and 67 percent with a reranker on top, on their top 20 benchmark. The lost in the middle paper from 2023 showed models reading the start and end of a long context better than the middle, which is why you keep top five, not top twenty. Naming these with numbers, and saying you skipped them to spend the hours on the eval, reads as judgment. Building them without an eval reads as a demo.

### What to say in the interview

When they ask about the take home, lead with the table. "Twenty questions I labeled by hand, five unanswerable. Plain pipeline: retrieval hit 13 of 20, correct 11 of 20, two of the five unanswerable answered anyway. With one query rewrite and a refusal check: hit 17, correct 15, zero false answers. I skipped reranking; the post I read puts it at about a 67 percent cut in misses and I would try it next." That is ninety seconds and it contains every number they wanted.

### Stop and think

**Q.** Why do five of the twenty questions have no answer in the corpus?

**A.** Because a system that answers everything will answer those five too, and that is the failure that matters most in production: a confident wrong answer. The five unanswerable questions measure the refusal path. Without them a perfect score is possible for a system that never says no.

### In the interview

**Q.** Tell me about the take home. What did you build and how do you know it works?

**Strong answer.** I spent the first hour on the corpus and twenty hand labeled questions, five of them unanswerable, because without that I would have had nothing to measure. The plain pipeline was heading chunks, embeddings, top five and one answer call with citations. The eval was two code checks, retrieval hit and citation, plus a judge I checked against my own labels. First run: 13 of 20 retrieval hits, 11 correct, and two of the unanswerable ones answered anyway. So I added one loop: the model says whether the chunks contain the answer, if not I rewrite the query once, and if that fails it refuses. Capped at two retrievals. Second run: 17 hits, 15 correct, zero false answers. The README has that table and a list of what I skipped, with the numbers from the contextual retrieval post, so the reviewer knows what I would do next.

**Weak answer.** I built an agent with a retriever tool and let it search as many times as it needed, and it answered all my test questions well. There is no labeled set, no number and no cap, so the reviewer cannot tell a good run from a lucky one, and an uncapped search loop is the thing Part 1 warned about.

### Sources

- [Retrieval-augmented generation for knowledge-intensive NLP tasks, Lewis et al.](https://arxiv.org/abs/2005.11401) (2020)
- [Introducing contextual retrieval, Anthropic (49 and 67 percent fewer failed retrievals)](https://www.anthropic.com/news/contextual-retrieval) (2024)
- [Lost in the middle: how language models use long contexts, Liu et al.](https://arxiv.org/abs/2307.03172) (2023)
- [Self-RAG: learning to retrieve, generate and critique, Asai et al.](https://arxiv.org/abs/2310.11511) (2023)

## 6.4 The behavioral round: three stories, each with a trace behind it

*The failure you found, the safe option you chose, the thing you cut. Each told in ninety seconds, past tense, with a line number and a number that moved.*

About 11 minutes. Read it on the site: https://learnagenticpatterns.com/course/three-stories-with-a-trace-behind-them

**Trace: Nightly reconciliation agent, the failure behind story one**

```
 1 USER   Nightly job: reconcile 1,240 invoices against payments
 2 LLM    plan: for each invoice, call charge_status; if paid mark it, if not create the charge
 3 TOOL   charge_status(invoice=INV-7731) -> 504 gateway timeout
 4 LLM    status unknown, treating as unpaid; create_charge(invoice=INV-7731, amount=184.00)
 5 TOOL   create_charge(invoice=INV-7731, amount=184.00) -> ok, charge ch_91ab
 6 TOOL   charge_status(invoice=INV-7731) -> paid (2 charges)
 7 DONE   status: success, 1,240 reconciled
```

Broken at line 4. A timeout on a read was treated as a fact about the invoice, and the next step was a write. Unknown is not unpaid. The fix is an idempotency key on create_charge and a rule in code that an unknown status never leads to a charge; the invoice goes to a retry list for a person instead.

### Why they ask for stories

The behavioral round is the one candidates prepare least and the one that most often decides between two people who both passed the technical rounds. Structured interviews, the same questions to every candidate scored against the same rubric, predict job performance better than unstructured ones: Schmidt and Hunter's 1998 meta analysis put the validity at 0.51 against 0.38. That is why the questions sound formulaic. "Tell me about a time" is a rubric item.

For agent roles the best evidence you can give is a trace. Not a diagram of the system, a run: what the user asked, what the model did, which line went wrong, what you changed, what number moved. Prepare three stories in that shape and you can answer most of the round.

### Story one: the failure you found

Shape: the run, the line, the cause, the change, the number. The trace below is one. A nightly job reconciled 1,240 invoices. A status check timed out on one invoice, the model read the timeout as "not paid" and created a second charge, and the run ended with status success. I found it in the trace the next morning from a customer email. The change was two things: an idempotency key on create_charge so a repeat is a no op, and a rule in code that an unknown status never triggers a write. Double charges went from four that month to zero in the next three.

Tell it in ninety seconds. Say "I", not "we", for the parts you did. End with the number.

### Story two: the safe option you chose

AI labs ask a version of this question directly: "Tell me about a time you chose the safer option when a faster one was available." Anthropic's public writing on safety says the organisation wants people who take the cautious path when the cost of error is high, and the interview checks for it. They want three things: the risk named in plain words, what you gave up, and how you made the decision reversible.

An example shape: the agent was ready to ship with write access to the CRM. I shipped it read only with a draft queue a person approved, which cost a week and an extra click per record. In the first month the queue caught eleven drafts that would have overwritten a field with a wrong value. After six weeks of a clean queue, two field types were moved to auto apply. The story has a risk, a cost, a number and a path back.

### Story three: the thing you cut

Scope stories show judgment. The shape: what was planned, what you measured, what you cut, what happened. An example: a three agent design, a planner, a researcher and a writer, for a weekly report. The eval on ten past reports showed the planner added nothing the writer could not do from a fixed outline, and the researcher was three fixed queries. I cut it to one model call and a script, which was four times cheaper and easier to debug, and the judge score on the ten reports did not move. Lesson 4.5 is this story in full.

### The shape, and what to avoid

Ninety seconds. Past tense. One run, one line, one change, one number. Say what you would do differently now, in one sentence, because the follow up is always "what would you change".

Avoid stories where nothing went wrong, because they give the interviewer nothing to score. Avoid blaming the model: "the model hallucinated" is a symptom, and the question is what you built around it. Avoid the team story where your part is unclear. If you have no production story yet, the challenges on this site are real runs with real fixes you wrote, and a story about one of those, told honestly as practice, beats a vague one about work.

### Stop and think

**Q.** In the safe option story, what are the three things the interviewer is listening for?

**A.** The risk named in plain words, what the safe choice cost (time, scope or clicks), and how the decision was reversible: a queue that could be loosened, a flag that could be flipped, a field type moved to auto apply after the data came in. A safe choice with no cost and no path back is not a decision.

### In the interview

**Q.** Tell me about a time you chose the safer option when a faster one was available.

**Strong answer.** The CRM agent was ready to write directly to customer records. I shipped it read only with a draft queue instead: it proposed the change, a person approved it with one click. That cost about a week to build the queue and an extra click per record, and the sales lead pushed back on both. In the first month the queue caught eleven drafts that would have overwritten a field with a wrong value, mostly a currency mix up on imported deals. After six weeks of a clean queue on two field types, I moved those two to auto apply behind a flag and kept the rest in the queue. The thing I would change: I should have logged the rejection reasons from day one, it took me three weeks to see the currency pattern.

**Weak answer.** I always make sure to test thoroughly before shipping, and I added a lot of guardrails to the prompt so the agent would be careful with customer data. There is no decision here, no cost, and no number. The interviewer cannot score it.

### Sources

- [The validity and utility of selection methods in personnel psychology, Schmidt and Hunter (structured 0.51 vs unstructured 0.38)](https://doi.org/10.1037/0033-2909.124.2.262) (1998)
- [Use structured interviewing, Google re:Work](https://rework.withgoogle.com/en/guides/hiring-use-structured-interviewing) (2015)
- [Core views on AI safety, Anthropic](https://www.anthropic.com/news/core-views-on-ai-safety) (2023)

## 6.5 The interview simulation: what it is, how it is scored, how to prepare

*What happens at /interview minute by minute, how each of the ten points per question is earned, and how to walk in ready.*

About 10 minutes. Read it on the site: https://learnagenticpatterns.com/course/the-interview-simulation

### What it is

The Agentic AI Interview at learnagenticpatterns.com/interview is a timed session built on the live challenges. The core set has three questions: the double charge (prompt chaining), the release note with the wrong number (reflection), and the tool called with the wrong argument (tool use). About four minutes a question, twelve for the set. No login to play. You can sign up after the result to keep the score.

Each question runs the same way. The interviewer's opening appears, then the trace builds on a clock, one line per caption: "Here is what came back. Look at the order number." After 25 to 28 seconds the scene pauses: tap the line where it went wrong. Then you say why in your own words, spoken on a phone or typed. One follow up comes back. Then you write the fix, and a real model runs it on every input, including one you have not seen.

### The ten points

Ten points a question, thirty for the set. The tap is worth three: three on the first try, two on the second, one on the third. Three misses is zero, and the page then shows you the line and asks for the cause anyway.

The cause is worth three: zero for nothing, one for the symptom only, two for the real cause, three for the cause plus a change that would fix it. A model grades it against the challenge's own explanation and rubric and never sees the reference fix, so its feedback cannot leak the answer. A keyword scorer runs underneath as a floor: the model can raise your score, never lower it below what your words earned. Silence scores zero.

The follow up is worth one: concrete enough for a senior engineer, so it names what the user sees, what the system does, or what gets measured. The run is worth two: two for a pass, one for needs review, zero for a fail. A pass means the deterministic checks held on every input and the rubric scored at least half. Needs review means the checks held but the rubric was under half, or the checks failed but the rubric was at least two thirds. If the model was unavailable for the run, no points are lost and none earned.

The senior point is the tenth: the thing an experienced engineer says first, matched against your own words across the cause, the follow up and the fix when the session closes. The pattern never reaches the browser. On the double charge it is saying the gate first: plain code that checks the extraction, and a dead letter path for what fails it.

### What the clock does

During the scene the clock drives the captions. From the pause it counts up through the tap, the cause, the follow up and the fix. There is no cutoff. The seconds are recorded with your result, and the page says the true thing: your first tap is the one the interviewer remembers.

One budget: twelve model graded answers per challenge per day for one viewer. Past that the keyword scorer alone grades you, so the first attempts of the day are the ones to take seriously.

### How to prepare

Read Parts 1 and 2 first. The three questions are lessons 1.1, 1.2 and 2.4, and each ends with the exact sentence to say. The shape from lesson 1.1 is the shape the grader rewards: line number, cause, change. "Line 3. The extraction returned the wrong order id and nothing checked it. I would split extraction from reply and put a string check between them." That is a three on the cause and it contains the senior pattern.

Treat the follow up as a push back. It asks what happens next: what the customer sees, which step may send the email, why ninety out of a hundred is not good enough. Answer with the consequence and the measurement, not with the fix again.

For the fix, write something that runs: on a prompt challenge, a prompt that returns the JSON the checks look for; on the tool challenge, a tool definition whose parameters say what they need. The run uses an input you did not see, so a fix that hard codes the example fails.

### After the result

The result page shows the score, the breakdown per question, and the senior point text for each. Come back a week later and do it again without the lessons. The number the site tracks is whether you found the bug unaided the second time.

### Stop and think

**Q.** You tap the wrong line twice, then the right one, name the cause with a fix, pass the follow up, and your fix passes the run. Before the senior point, what is your score on that question?

**A.** Seven. One for the tap on the third try, three for the cause with a change, one for the follow up, two for the run. The senior point is checked at the end against your own words and can make it eight.

### In the interview

**Q.** Walk me through this run. Where did it go wrong, and what would you change?

**Strong answer.** Line 3. The extraction returned order 82813 for a ticket that says 88213 and called a double charge neutral, and nothing checked it before the reply at line 4 was written and sent at line 5. The cause is one prompt doing three jobs with no gate after the first. I would split it into an extraction step that returns JSON, a plain code gate that checks the order id is five digits and appears in the ticket and that the issue is not empty, and only then a reply step that sees the checked JSON. When the gate fails the ticket goes to a dead letter queue and a person. The customer sees nothing until a person or a checked run replies, which is better than a cheerful email with the wrong number.

**Weak answer.** The model got the order number wrong, so I would tell it to be more careful with numbers and maybe use a bigger model. That is the symptom, not the cause, and the change depends on the model behaving. It scores a one on the cause and misses the senior point.

### Sources

- [The Agentic AI Interview, learnagenticpatterns.com (scoring explained on the page)](https://learnagenticpatterns.com/interview) (2026)
- [The 21 patterns the questions are drawn from](https://learnagenticpatterns.com/patterns) (2026)
- [Building effective agents, Anthropic: the patterns behind the three core questions](https://www.anthropic.com/research/building-effective-agents) (2024)

# Part 5: Practice

*Part 5 of 5 of "System Design in the Age of AI". Parts 1 to 4 taught the ideas. This part turns them into skill: a scoring rubric, timed mock scripts, a problem bank, checklists, design documents and decision records, portfolio designs, and an interview question bank.*

---

## How to use this part

Knowing the material and being able to **produce a good design under time pressure** are different skills. The second one is trained only by doing, getting feedback, and repeating.

**The practice loop (use it for every design):**

1. **Attempt** on a blank page with a timer. No notes.
2. **Compare** with the reference design (Parts 3 and 4) or with a peer's.
3. **Score** yourself with the rubric in Chapter 1, honestly, per dimension.
4. **Write down the misses** in a log (what you forgot, what you got wrong, what you would say differently).
5. **Redo** the same problem after 3 days, then after 10 days.
6. **Explain it aloud** to a person or a recording. Speaking exposes gaps that writing hides.

**Where AI helps in practice.** A language model is a useful **sparring partner**: ask it to play the interviewer, challenge your assumptions, or find holes in your design. Ask it to **critique, not to solve**, and verify its numbers yourself. If you let it draw the design first, you train yourself to review, not to design.

---

## Contents

1. The scoring rubric
2. Timed mock scripts
3. The problem bank
4. Estimation drills
5. Checklists
6. Design documents and decision records
7. Portfolio designs
8. The interview question bank
9. Common mistakes and how to avoid them
10. A 6-week practice plan and the final checkpoint

---

## Chapter 1: The scoring rubric

Score each dimension from 0 to 4. A strong answer averages 3 or more, with **no zero** in any dimension.

| Dimension | 0 | 2 | 4 |
|---|---|---|---|
| **1. Requirements** | jumped into boxes | listed features | clarified scope, users, and **non-functional needs including quality, latency, cost, safety** with numbers |
| **2. Estimation** | none | rough traffic | traffic, storage, **tokens, dollars, concurrency**, and used the result to make a decision |
| **3. Interfaces and data** | none | endpoints or tables | clear API with idempotency, pagination, errors, **streaming or async where needed**, and a data model that fits the access patterns |
| **4. Architecture** | a vague box diagram | sensible components | components with **clear responsibilities and data flow**, as simple as the requirements allow |
| **5. Depth** | all shallow | one deep area | deep on the **riskiest** parts, with alternatives and trade-offs stated |
| **6. Reliability and failure** | ignored | mentioned retries | named failure modes, **degraded modes**, idempotency, and recovery |
| **7. Security and safety** | ignored | auth mentioned | tenancy, least privilege, **prompt injection and agent permissions**, approvals, blast radius |
| **8. Evaluation and observability** | ignored | logs and metrics | **quality evaluation, tracing, monitoring, and a way to ship changes safely** |
| **9. Cost and scale** | ignored | "add servers" | cost per request, levers, what breaks at **10x and 100x** |
| **10. Communication** | rambling | followed the template | structured, checked in, stated assumptions, **justified decisions, accepted and used feedback** |

**For AI-era designs, dimensions 7, 8, and 9 are what distinguish strong candidates**, because most people stop at the classic boxes.

**Scoring your own attempt honestly.** Don't give credit for something you thought but didn't write or say. If the page doesn't show it, it didn't happen.

**Red flags that cap a score no matter what else is good:**
- Putting the model on a path where a deterministic check is required (money, permissions, deletion).
- No numbers anywhere.
- Treating retrieved text or tool output as trusted.
- No failure modes at all.
- Choosing a complex agent architecture with no justification over a simpler workflow.

---

## Chapter 2: Timed mock scripts

### The 45-minute script (the standard interview)

| Minutes | Do this | Output on the page |
|---|---|---|
| 0 to 5 | **Clarify.** Ask about users, scale, the core use cases, what is out of scope, and quality, latency, cost, and safety needs. State assumptions. | Requirement list with numbers |
| 5 to 10 | **Estimate.** Requests per second, storage, and for AI parts tokens, dollars per day, and concurrency. Say what the numbers imply. | Estimates and "so what" |
| 10 to 15 | **Interfaces and data.** Main endpoints (idempotency, streaming or async), core entities, access patterns. | API sketch, tables |
| 15 to 25 | **Architecture.** Draw the main flow end to end. Name each component's job. Keep it simple first. | Diagram |
| 25 to 37 | **Deep dive** on the one or two riskiest or most interesting parts (the interviewer may steer). Compare options and decide. | Details, trade-offs |
| 37 to 42 | **Failure, safety, evaluation.** What breaks, how you degrade, what the blast radius is, how you test and monitor. | A short list |
| 42 to 45 | **Cost and scale.** What changes at 10x and 100x. Summarize decisions and open risks. | Summary |

**If you are running late, cut breadth, not safety.** A short but correct treatment of failure modes and safety beats a longer diagram.

### The 60-minute script (take-home or deep round)

Add 5 minutes to clarifying, 5 to estimating, 5 to data and APIs, and 5 to the deep dive. Spend the extra time on **evaluation and rollout** (how you would test it, what the first release includes, and what you would measure).

### The 20-minute short script (screening)

2 minutes clarify, 3 estimate, 5 architecture, 5 deep dive on one risk, 3 failures and trade-offs, 2 summary.

### Phrases that keep you on track

- "Before I design, let me confirm the scope and the numbers."
- "I will assume X. Tell me if that is wrong, because it changes the design."
- "Here is the simplest version that meets the requirements. Then I'll add what the numbers force."
- "There are two options here. A is simpler, B scales better. Given our estimate, I choose A, and I would switch to B if..."
- "What is the worst case if the model is wrong or manipulated here? I want that bounded by the architecture."
- "How will we know this works? I would measure..."

### A worked 45-minute pass, in miniature

**Problem:** "Design an AI assistant that answers questions about a company's internal documents."

- **Clarify (5):** how many employees (20,000), documents (2 million), who can see what (varies by team, so **permissions matter**), freshness (within an hour), sources (wiki, drive, tickets), answer style (cited), cost target ($0.01 per question), latency (first token under 2 s).
- **Estimate (5):** 20,000 employees × 5 questions per day = 100,000 per day, about 1 per second average, 5 at peak. Per question 4,000 input and 300 output tokens at $1 and $4 per million: $0.0052. **$520 per day.** Documents: 2 million at 10 chunks each = 20 million chunks × 4 KB vectors = **80 GB**.
- **Interface and data (5):** `POST /ask` (stream) with citations. Chunk store with ACL, version, source. Permission sync service.
- **Architecture (10):** ingestion workflow, hybrid retrieval with permission filter, reranker, grounded generation through a gateway, post-checks, logging.
- **Deep dive (12):** **permissions** (filter in retrieval, sync lag, re-check) and **quality** (chunking, hybrid search, rerank, evaluation sets). Compare per-user ACL filtering versus group-based, and say why.
- **Failure and safety (5):** injection in documents, stale ACL, index outage fallback, cross-tenant leakage tests, refusal on weak evidence.
- **Cost and scale (3):** levers (fewer passages, caching, small model), 10x means shard index, 100x means regional replicas and tiering.

---

## Chapter 3: The problem bank

Use each problem for a timed mock. Hints are in parentheses, to be used **after** a first attempt.

### Classic problems with an AI twist

1. **Design a chat assistant for a bank.** (Strict safety, PII, audit, no advice outside policy, human handoff, per-customer isolation, cost, streaming.)
2. **Design a code review assistant for a company's pull requests.** (Repository access, large diffs and context, comments idempotency, quality evals, secrets, cost per PR.)
3. **Design a meeting transcription and summary service.** (Streaming audio, speaker identification, privacy and consent, async pipeline, action-item extraction, retention.)
4. **Design a semantic search for an e-commerce site.** (Hybrid retrieval, embeddings, freshness of inventory, ranking funnel, A/B testing, latency.)
5. **Design an email triage and draft-reply agent.** (Untrusted input, the lethal trifecta, approvals before sending, per-user permissions, drafts only at first.)
6. **Design an AI tutor for students.** (Personalization and memory, safety for minors, content policy, evaluation of pedagogy, cost per student.)
7. **Design a news or content recommendation system.** (Fan-out, funnel ranking, cold start, feedback loops, evaluation with experiments.)
8. **Design a ticket-routing and resolution system.** (Classification, retrieval, automation levels, escalation, measuring resolution without harming satisfaction.)

### AI platform problems

9. **Design an LLM gateway for 100 teams.** (Routing, budgets, fallback with evaluated models, caching, logging, data classes.)
10. **Design a RAG platform for 1,000 tenants.** (Isolation, ingestion at scale, deletion guarantees, per-tenant evaluation, cost.)
11. **Design an agent platform that runs long tasks.** (Durable execution, approvals, sandboxes, budgets, tool registry.)
12. **Design an evaluation platform.** (Datasets, judges, calibration, gates, production sampling, privacy.)
13. **Design the serving layer for a self-hosted 70-billion-parameter model.** (Memory math, multi-GPU split, continuous batching, prefix caching, autoscaling, fallback.)
14. **Design a safe browsing or computer-use agent.** (Sandbox, egress allowlist, untrusted content, human confirmation, kill switch, replay.)
15. **Design a multi-agent research assistant.** (Whether to use multiple agents at all, orchestrator and workers, budgets, citations, verification, cost.)

### Classic infrastructure problems (still asked)

16. **Design a distributed rate limiter.** (Chapter 2 of Part 3.)
17. **Design a notification system.** (Chapter 3 of Part 3.)
18. **Design a job scheduler.** (Chapter 8 of Part 3.)
19. **Design a payments system.** (Chapter 9 of Part 3.)
20. **Design a URL shortener.** (Chapter 1 of Part 3.)

### Design-critique problems

21. **Here is a design, find the problems.** Take any reference design and **break it**: remove the idempotency key, move permission checks to the prompt, make the model approve refunds. Write down the incident each change causes.
22. **Reduce cost by 50%.** Take SupportPilot and find the cheapest path to half the cost without hurting quality. Defend each lever with how you would measure it.
23. **Make it 10x more reliable.** Take any design and list what you would add to go from 99.9% to 99.99%, and what you would **refuse** to promise.

---

## Chapter 4: Estimation drills

Do these **without a calculator**, then check. The point is rounding well and finding the number that decides the design.

**Drill 1.** An assistant has 2 million daily users, 3 conversations each, 8 turns per conversation. Turn rate average and peak (peak is 4x)?

*Answer:* 2M × 3 × 8 = 48M turns per day. 48M / 86,400 ≈ 555 per second average. Peak about **2,200 per second.**

**Drill 2.** Each turn uses 2,000 input and 250 output tokens, at $0.50 per million input and $2 per million output. Cost per day for Drill 1?

*Answer:* per turn: 2,000 × 0.5 / 1M = $0.001, plus 250 × 2 / 1M = $0.0005, total **$0.0015**. × 48M = **$72,000 per day**, about $2.2M per month.

**Drill 3.** Each answer streams for 6 seconds. Concurrent streams at the Drill 1 peak?

*Answer:* 2,200 × 6 ≈ **13,200 concurrent streams.**

**Drill 4.** 5 million documents of 20 chunks each, 1,024-dimension vectors at 4 bytes. Vector storage?

*Answer:* 100M chunks × 4,096 bytes ≈ **410 GB.** With 8-bit quantization, about 100 GB.

**Drill 5.** An embedding job re-embeds 1% of the 100M chunks daily at 500 tokens per chunk, $0.10 per million tokens. Daily cost?

*Answer:* 1M chunks × 500 = 500M tokens × $0.10 / 1M = **$50 per day.**

**Drill 6.** A GPU holds 80 GB. An 8B-parameter model in 16-bit uses 16 GB. The KV cache costs 128 KB per token. How many tokens of KV cache fit in the remaining memory (use 60 GB)?

*Answer:* 60 GB / 128 KB = 60 × 1,048,576 KB / 128 ≈ **491,520 tokens**, so about 120 sequences of 4,000 tokens.

**Drill 7.** A refund agent runs 8 model calls per run at 4,000 input tokens each (the context is resent), 200 output tokens each, $1 and $4 per million. Cost per run? With 50% of the input served from a prefix cache at a 90% discount?

*Answer:* input 8 × 4,000 = 32,000 tokens = $0.032. Output 8 × 200 = 1,600 tokens = $0.0064. Total **$0.0384**. With caching: input $0.032 × (1 − 0.45) = $0.0176, total **$0.024.**

**Drill 8.** A provider quota is 5 million tokens per minute. Your peak is 40 requests per second at 3,500 tokens each. Within quota?

*Answer:* 40 × 60 × 3,500 = 8.4M tokens per minute. **No. 68% over.** You need a higher quota, a second provider, fewer tokens per request, or shedding.

**Drill 9.** A 95% reliable step repeated 6 times in a row. End-to-end reliability?

*Answer:* 0.95^6 ≈ **0.735.** Add verification and retries, or reduce steps.

**Drill 10.** A queue gets 2,000 messages per second, and each worker handles 50 per second. How many workers, with 40% headroom?

*Answer:* 2,000 / 50 = 40, × 1.4 = **56 workers.**

**Rules for estimation:** state assumptions, round (86,400 seconds is about 100,000 for quick math, then correct), label units, and finish with **"so what?"** (the decision the number drives).

---

## Chapter 5: Checklists

Use these as **prompts for the failure and safety minutes** of any design. They are meant to be skimmed, not memorized.

### Failure-mode checklist (classic)

- What happens when each dependency is **slow**? (Timeouts, bulkheads.)
- What happens when each dependency is **down**? (Fallbacks, degraded mode.)
- What if a request is **retried** or delivered twice? (Idempotency.)
- What if a worker **dies mid-task**? (Leases, resumable steps.)
- What if the **queue grows** without bound? (Backpressure, shedding.)
- What if one **tenant or key is hot**? (Limits, partitioning.)
- What if **data is stale** or replicas lag? (Consistency choice, TTL.)
- What if a **deployment is bad**? (Canary, rollback.)
- What if a **region or zone** fails? (Redundancy, failover tested.)
- What if **clocks disagree**? (Use server time, logical ordering.)

### AI-specific failure-mode checklist

- Model **slow, down, rate-limited, or changed behavior**? (Fallbacks that passed evaluation, version pins, canaries.)
- Output **malformed**? (Schema validation, repair or retry with limits.)
- Output **wrong but plausible**? (Grounding checks, citations, verification, sampling reviews.)
- Retrieval **misses or returns stale** content? (Recall evaluation, freshness metrics.)
- Agent **loops or over-calls tools**? (Step limits, repeated-call detection, budgets.)
- **Context overflow or truncation** silently dropping instructions? (Budgeted builder, tests with long inputs.)
- **Cost explosion**? (Per-call, per-run, per-day budgets, alerts.)
- **Prompt, model, or embedding change** degrading quality? (Offline eval gate, shadow, canary.)
- **Provider data policy** changes? (Contracts, data-class routing, an exit plan.)

### Safety and security checklist

- Where does **untrusted text** enter (users, documents, web, tool outputs, other agents)?
- Does any agent have **private data + untrusted input + a way to send data out**? Remove one.
- Is **every permission** enforced in code, **not** in the prompt?
- Are **tenant and user scopes** set from the authenticated session, never from model output?
- Can the model **supply an identifier** that selects whose data is read? (It should not.)
- Which actions are **irreversible**? Do they need **approval**, an **idempotency key**, and **limits**?
- Can the agent **approve its own** request? (It must not.)
- Are **secrets** kept out of prompts, logs, and datasets?
- Can output **exfiltrate data** (links, images, emails, webhooks)? Is egress allowlisted?
- Is there a **kill switch** and a drilled response? A **replayable audit trail**?
- Have we **red-teamed** injection, cross-tenant access, and resource exhaustion, and turned findings into regression tests?
- What is the **worst case if the model is fully manipulated?** Is that acceptable?

### Launch-readiness checklist

- Evaluation suite passes, including safety and adversarial sets.
- Load test with **realistic token sizes** and conversation lengths.
- Budgets, quotas, and provider limits confirmed with headroom.
- Dashboards and alerts for latency, errors, cost, quality, and safety signals.
- On-call and runbooks, including the **kill switch** and rollback path.
- Data retention, deletion, and privacy review done.
- Staged rollout plan (internal, small percentage, then wider) with **success and abort criteria** written down.
- A plan for **user feedback** and **incident communication**.

### Observability checklist

- Can I find the **trace** for any single user complaint within a minute?
- Do traces include the **prompt version, model, retrieval ids, tool calls, tokens, cost**?
- Are there **quality signals** in production, not only errors and latency?
- Can I answer "**what changed**?" when quality drops (prompt, model, index, data, traffic mix)?
- Are sensitive fields **redacted** and retention set?

---

## Chapter 6: Design documents and decision records

Designs that live only in your head or in a diagram disappear. A short written design, reviewed by others, is the **most valuable habit** in this book, and it is a core skill of senior engineers.

### The design document: a template

1. **Title, authors, status, date, reviewers.**
2. **Summary** (3 to 5 sentences: what, why, the main decision).
3. **Context and goals.** The problem, who has it, and what success means (numbers).
4. **Non-goals.** What this explicitly does not do.
5. **Requirements.** Functional and non-functional (**quality, latency, cost, safety, privacy, freshness**).
6. **Estimates.** Traffic, storage, tokens, dollars, concurrency. Show the arithmetic.
7. **Proposed design.** Architecture diagram, components, data model, interfaces, main flows.
8. **Alternatives considered.** At least two, with the reason each was rejected.
9. **Deep dives.** The risky parts.
10. **Failure modes, security, and privacy.** Threat model, blast radius, degraded modes.
11. **Evaluation and observability.** Datasets, metrics, gates, dashboards, alerts.
12. **Rollout plan.** Stages, success and abort criteria, rollback.
13. **Cost.** Estimate, levers, and a tracking plan.
14. **Open questions and risks.**
15. **Appendix.** Detailed numbers, references.

**Length:** short enough that people read it (two to six pages for most designs). The **alternatives** and **numbers** sections are the ones reviewers value most.

### The decision record (ADR): a template

```text
# ADR-N: <short title>
Status: proposed | accepted | superseded by ADR-M
Context:      what forces are at play (requirements, constraints, numbers)
Decision:     what we chose, in one or two sentences
Alternatives: what else we considered and why we did not choose it
Consequences: what gets easier, what gets harder, what we must now do
Revisit when: the evidence that would make us change this decision
```

**Rules for good records:** one decision per record, written **at the time of the decision**, honest about the downsides, and with a **"revisit when"** line, so a decision is not mistaken for a permanent truth.

### Reviewing a design (a skill to practice)

Ask: **What are the requirements and do the numbers support the design? What is the simplest alternative, and why is it not enough? What is the worst failure, and how is it bounded? How will we know it works? What happens at 10x? What are we assuming that nobody has checked?** Give feedback on the design, not the person, and separate **blocking** concerns from suggestions.

### A short example of an ADR

```text
# ADR-7: Use a fixed workflow for refunds, not a free-form agent
Status: accepted
Context:      Refunds move money. The process is known and has 5 steps. Auditors need replayable decisions.
              Free-form agents were 6% worse on our trajectory tests and 3x costlier.
Decision:     A durable workflow. The model extracts fields, proposes the request, and phrases the reply.
              Code checks eligibility. A human approves.
Alternatives: Free-form tool-using agent (flexible, harder to test, wider blast radius).
              Fully rule-based (no model; cannot read free-text reasons well).
Consequences: Easier testing and audits, bounded risk. New refund types need explicit workflow changes.
Revisit when: more than 15% of refund cases fall outside the workflow's steps.
```

---

## Chapter 7: Portfolio designs

You become **hard to replace** by showing that you can design and reason about real systems. Build a small **portfolio of written designs and working prototypes**. Employers and clients trust evidence.

### What makes a portfolio piece strong

- A **real problem** with numbers (not a toy).
- A **design document** that follows the template, with alternatives and trade-offs.
- A **working prototype** of the riskiest part (a durable approval workflow, a permission-filtered retriever, a gateway with fallback and budgets).
- **Evaluation**: a dataset, a gate, and results (including what failed).
- **Safety**: a threat model and tests for the attacks you considered.
- **Honesty**: limitations and what you would do next.

### Five portfolio projects (in rising difficulty)

1. **The cost-aware LLM gateway.** A small service with routing, a fallback chain across at least two providers (or one provider plus a stub), token budgets with reserve and settle, a cache, and usage logs. *Show:* a dashboard or report of cost per team, a test where the primary fails and traffic moves.
2. **A permission-correct RAG service.** Ingestion with chunk diffing, hybrid retrieval, a mandatory tenant and ACL filter, citations, refusal on weak evidence, and a deletion path with proof. *Show:* the golden and adversarial evaluation results, and the cross-tenant tests that must all pass.
3. **A durable agent with approvals.** A workflow that survives restart, with step log, tool risk tiers, idempotency keys, a human approval step, and budgets. *Show:* a test that kills the process mid-run and resumes without repeating a side effect.
4. **An evaluation harness with a release gate.** Datasets, code and model judges, judge calibration against a hand-labeled set, comparison with confidence, and a CI gate. *Show:* a change that the gate blocked and why.
5. **SupportPilot, small but complete.** The end-to-end design of Part 4, Chapter 9, with a design document, ADRs, a prototype of the refund workflow and the knowledge path, the evaluation suite, and a red-team report. *Show:* the worst-case analysis ("a fully manipulated model can only...").

### How to present them

A short **README** per project with: the problem and numbers, the architecture diagram, the **three key decisions** (as ADRs), how to run and test it, evaluation results, and limitations. A 5-minute **walkthrough video or write-up** helps. Keep the repositories **clean and honest**, because reviewers read the commit history and the tests more than the slide.

---

## Chapter 8: The interview question bank

For each question, a **sketch of a strong answer**. In an interview, expand with numbers and trade-offs.

### Foundations

1. **How do you approach a system design problem?** Clarify scope and requirements (including quality, latency, cost, safety), estimate, define interfaces and data, draw the architecture, deep-dive on risks, cover failures and evaluation, discuss cost and scale. Say assumptions out loud.
2. **How do you decide between consistency and availability?** By the cost of being wrong. Money and permissions favor consistency (refuse rather than guess). Feeds and analytics favor availability.
3. **What is idempotency and where do you need it?** Repeating an operation has the same effect as once. Needed wherever retries or duplicates are possible: payments, notifications, job runs, agent tool calls.
4. **How do you scale reads versus writes?** Reads: caches, replicas, precomputation. Writes: partitioning, queues and batching, append-only logs.
5. **When do you use a queue?** To decouple, absorb bursts, retry, and run slow work asynchronously. Mind ordering, duplicates, poison messages, and backpressure.

### AI-era system design

6. **How would you design a RAG system with per-user permissions?** Filter in retrieval (tenant plus ACL) by the index, re-check before the prompt, sync permissions, test cross-user access, evaluate retrieval and generation separately.
7. **How do you reduce the cost of an LLM feature by half?** Do less (skip generation), send less (trim context, fewer passages), cache (prefix and exact), route by difficulty with evaluated small models, batch non-urgent work, cap output, and measure each change.
8. **How do you make an agent reliable?** Constrain it: workflow where possible, strict tool schemas, step and cost limits, validation, idempotent effects, durable state, approvals for risky actions, and trajectory evaluation.
9. **How do you test non-deterministic systems?** Datasets with rules, reference checks, and calibrated judges, repeated runs for variance, statistical comparison, held-out sets, adversarial cases, and production sampling.
10. **How do you handle a model provider outage?** Circuit breakers, fallback to evaluated alternatives (respecting data boundaries), degraded modes, queue and retry for async work, and clear signals about the quality tier.
11. **How do you deal with prompt injection?** Assume it will sometimes work. Limit consequences by least privilege, breaking the lethal trifecta, quarantine, structured outputs, deterministic validation, approvals, and egress control. Treat filters as one layer.
12. **When would you self-host a model?** High steady volume, data restrictions, small-model suitability, latency control, or cost at scale, justified by measured utilization and throughput.
13. **What do you log for an AI request?** Trace id, user and tenant (as ids), prompt and model versions, retrieval ids and scores, tool calls and results (redacted), tokens, cost, latency, and evaluation signals. Not secrets, and retention-limited.
14. **How do you roll out a new model or prompt?** Offline eval gate, shadow traffic, canary by percentage, quality and cost guardrails, rollback ready.
15. **How do you design long-running agent tasks?** Durable execution with a step log, idempotent steps, suspension for approvals and timers, heartbeats, budgets and deadlines, and observable progress.
16. **What is the difference between MCP and A2A?** MCP connects an agent to tools and data. A2A connects agents to agents. Neither provides trust: authenticate, authorize, pin definitions, and log.
17. **How do you keep a multi-tenant AI system from leaking data?** Session-bound identity, mandatory filters at retrieval and tools, tenant-scoped caches and memory, partitioning, synthetic cross-tenant probes, and tests per release.
18. **How do you control the cost of agent loops?** Step limits, per-run budgets, prefix caching, trimmed tool results, smaller models for simple steps, early stop, and alerts on anomalies.
19. **When is a multi-agent design justified?** Parallelism, context isolation, privilege separation, or different models, and only if it beats the single-agent baseline on a clear measure.
20. **What would you measure to know an AI feature is healthy?** Task success or resolution rate, groundedness and refusal correctness, latency (TTFT), cost per successful outcome, escalation and re-ask rates, safety triggers, and user satisfaction.

### Behavioral and judgment questions (system design adjacent)

21. **Tell me about a design decision you got wrong.** Show the reasoning, the evidence that changed your mind, the fix, and what you changed in your process.
22. **A stakeholder wants an agent to act autonomously from day one. What do you say?** Start with draft or approval mode, measure accuracy and impact, expand autonomy where the data supports it, and keep limits and a kill switch.
23. **How do you explain a trade-off to a non-technical leader?** Use their terms (cost, risk, time, customer impact), offer two or three options with a recommendation, and state what would change your mind.
24. **How do you stay current when the field changes monthly?** Keep a stable core (the principles in this book), track a small number of primary sources, build small experiments, and re-verify claims (prices, limits, specifications) before relying on them.

### Rapid-fire (one-line answers)

- *Why 302 not 301 for a shortener?* Keeps analytics and control.
- *Why cursor pagination?* Stable under inserts.
- *Why is output pricier than input?* Generated one token at a time, memory-bound.
- *What limits concurrency on a GPU?* KV cache memory.
- *Why hybrid search?* Meaning plus exact terms.
- *Why rerank?* Cheap wide retrieval, accurate narrow ordering.
- *Why an outbox?* Atomic event and data change.
- *Why derive idempotency keys from intent?* Retries become the same request.
- *Who approves an agent's refund?* An authenticated human, through a separate channel.
- *What is the first thing to measure in a new AI feature?* Quality on a real dataset, then cost per successful outcome.

---

## Chapter 9: Common mistakes and how to avoid them

| Mistake | Why it hurts | Fix |
|---|---|---|
| **Boxes before requirements** | solves the wrong problem | spend the first 5 minutes on scope and numbers |
| **No numbers** | cannot justify any decision | estimate, round, and say "so what" |
| **Everything is a microservice and an agent** | complexity with no benefit | start with the simplest design that meets the requirements, and add parts the numbers force |
| **Naming technologies, not reasons** ("we'll use Kafka") | sounds like memorization | say what property you need, then what provides it |
| **Ignoring cost** | AI features can cost more than they earn | compute cost per request and per outcome |
| **Prompt as security** | a prompt is not an access control | enforce in code at retrieval, tools, and actions |
| **Trusting retrieved text or tool output** | injection path | treat as data, limit what it can trigger |
| **No evaluation plan** | cannot tell better from worse | datasets, gates, production signals |
| **Skipping failure modes** | designs fail where unexamined | run the checklists |
| **Model on every path** | slow, costly, unreliable | use rules and code where they suffice, and model where judgment is needed |
| **One giant design, no depth** | shallow everywhere | choose the riskiest part and go deep |
| **Defending instead of listening** | misses the interviewer's hints | treat pushback as a signal, restate and adapt |
| **Memorized answers** | collapses on variations | practice the **method**, not the solutions |
| **Using stale numbers** | prices, quotas, and specs change | label as illustrative, re-check before relying |

---

## Chapter 10: A 6-week practice plan and the final checkpoint

### The plan (6 to 8 hours per week, after Parts 1 to 4)

| Week | Do | Output |
|---|---|---|
| 1 | Estimation drills (all ten, then invent five more). Redo Part 1's SupportPilot sizing from memory. | an estimation sheet |
| 2 | Three classic problems timed (URL shortener, rate limiter, notification), scored with the rubric. | three scored attempts, a miss log |
| 3 | Three AI problems timed (chat assistant, RAG platform, gateway). | three scored attempts, a miss log |
| 4 | Redo the three weakest from weeks 2 and 3 (after 3 and 10 days). Two new problems from the bank. | improved scores |
| 5 | Write a full **design document** and **three ADRs** for one portfolio project. Review a peer's document or have a model critique yours. | the document |
| 6 | Two **mock interviews** (with a person or a model as interviewer) at 45 minutes each, plus the interview question bank aloud. | recordings and scores |

**Then continue:** one new problem per week, one redo per week, and **one design review per month** of something real (your work, an open-source project, or a public architecture write-up).

### Final checkpoint

You are ready when you can do **all** of these:

1. Run the 45-minute script on a new problem and score **3 or more** on every rubric dimension.
2. Compute, **without a calculator**, the traffic, tokens, dollars, and concurrency of a new AI feature, and say what decision each number drives.
3. Draw and explain the **permission-correct RAG** design and **durable agent with approvals** design from memory, with failure modes.
4. State the **worst case under a fully manipulated model** for any design you propose, and show the layers that bound it.
5. Explain, in two sentences each: idempotency, the outbox pattern, continuous batching, hybrid retrieval, the lethal trifecta, and the reserve-and-settle budget.
6. Write a **two-page design document** with alternatives and an ADR for a real problem.
7. Name **three decisions** where you would not use a model, and why.

### What makes you hard to replace

Tools can now draw architecture diagrams and list components. What they cannot do for you is **own the consequences**: choose under uncertainty, find the failure that matters, bound the damage, set the numbers, defend the trade-off to people, and be accountable when the design meets reality. The skills in this book (**requirements with numbers, evaluation before change, bounded autonomy, deterministic guarantees around probabilistic parts, and clear writing**) are exactly those.

**You have now finished the System Design in the Age of AI book.** Return to the **8-week study path in the README** whenever you need to refresh, and keep adding to your **miss log**, because that log is your personal book.

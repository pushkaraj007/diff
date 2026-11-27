# Part 1: Thinking

*Part 1 of 5 of "System Design in the Age of AI". Read the `README.md` in this folder first for the plan, the running example, and the template every design follows.*

---

## How to use this part

Part 1 contains no databases and no queues. It teaches the **way of thinking** that makes every later chapter easy: what a design is, what has changed now that AI applications and agents are ordinary components, the framework you follow on every problem, how to estimate with real numbers (including tokens and dollars), and how to make and explain trade-offs.

**Each chapter has:** why it matters, a "try it first" question, the idea in plain words, worked material, how to think about it, traps, practice with answers, interview questions, and a recap.

**About the code.** The estimation code in Chapter 3 uses only the standard library and ends with `assert` lines stating what must be true. Python 3.12 or newer is assumed. The numbers (latencies, prices, throughput) are **rough, illustrative orders of magnitude**. Real values change with hardware, providers, and time, so always re-check them before relying on them.

---

## Contents

1. What system design is, and what changed in the age of AI
2. The design framework
3. Estimation with tokens and dollars
4. Trade-offs, decisions, and communicating

---

## Chapter 1: What system design is, and what changed in the age of AI

### 1.1 Why this matters

System design is the skill of deciding **how the parts of a software system fit together** so it meets its goals under real constraints: many users, failing machines, limited money, changing requirements, and now **probabilistic AI components that can be wrong, slow, expensive, and manipulated by their input**. It is the skill that separates people who can write a feature from people who can be trusted to **own a system**. An AI tool can draw you a diagram in seconds. It cannot take responsibility for the trade-offs, the numbers, and the failure modes. That judgment is yours, and it is what hiring managers pay for.

### 1.2 Try it first

You are asked to design **SupportPilot**: an assistant that answers customer questions from company documents, looks up a customer's orders, and can issue refunds. Compare it with a classic exercise such as "design a URL shortener". Write down **five things that are different or new**. Spend five minutes, then compare with Section 1.4.

### 1.3 The idea in plain words

> **Picture: planning a city, not drawing a house.** A house plan shows rooms. A city plan decides roads (how requests travel), warehouses (where data lives), power (compute), inspections (monitoring), and police (security), and it must keep working when a bridge is closed or the population triples. A design is **a set of decisions, each with a reason**, and the diagram is only a picture of them.

Whatever the technology, every design answers five questions:

1. **How much?** Users, requests, data, money. (Estimation)
2. **Where does data live and how does it move?** (Storage, flows, consistency)
3. **What happens when parts fail?** (Reliability, recovery, blast radius)
4. **What are we trading away?** (Every choice costs something)
5. **How do we know it works?** (Measurement, monitoring, evaluation)

In the age of AI, a sixth question joins them: **6. What do we trust the model to decide, and what must our own code guarantee no matter what the model says?**

### 1.4 Step by step

#### What a design produces

A good design is a short document (or a 45-minute conversation) containing: the **requirements** (what it must do and how well), the **numbers** (traffic, storage, cost), the **interfaces** (APIs and events), the **data model**, the **architecture** (components and flows), the **decisions with reasons** (including alternatives rejected), the **risks and failure modes**, and the **plan to measure and evolve** it. The picture is the least important part.

#### What did not change

Everything that made distributed systems hard is still true, and AI makes some of it harder:

- Machines fail, networks are slow and drop messages, and clocks disagree.
- You cannot have everything: latency, cost, consistency, availability, and simplicity trade against one another.
- Data must be stored, indexed, replicated, and protected.
- Users arrive in bursts, and the slowest component sets the experience.
- You can't improve what you don't measure.

**Learn the fundamentals properly.** AI applications are built from them, and the people who can debug the production incident at 3 a.m. are the ones who understand them.

#### What changed: the AI-era differences

| Dimension | Classic web service | AI-era service | Design consequence |
|---|---|---|---|
| **Latency** | milliseconds | seconds to minutes (model calls, agent loops) | stream partial output, use async jobs with status, set separate budgets for first token and total time, show progress |
| **Cost** | mostly fixed server costs | **per request**: tokens, GPUs | estimate cost per request, set budgets and caps, use caching and model routing, treat cost as a requirement |
| **Output** | deterministic | probabilistic | evaluation datasets, release gates, validate every output |
| **Failure** | crashes and timeouts | plus **wrong but plausible** answers, loops, partial progress | output validation, step and loop limits, idempotent steps, checkpoints |
| **Input trust** | validated fields | free text that may carry **instructions** (prompt injection) | treat all text as untrusted, least privilege, approvals, never let text grant authority |
| **State** | short request and response | **long-running** work with memory, waiting on tools and humans | durable workflows, persisted state, resumability |
| **Capacity** | CPU and memory | tokens per minute, provider rate limits, GPU supply | token-based rate limits, queues, multi-provider failover, quotas |
| **Testing** | unit and integration tests | plus **evaluations** on datasets | golden sets as a CI gate |
| **Observability** | logs, metrics, traces | plus prompts, tokens, tool calls, quality scores | trace every model and tool call, sampling and redaction |
| **Security** | users and permissions | plus **agent identity**, tool permissions, data-exfiltration paths | per-agent credentials, scoped tokens, allow-lists, audit logs |

**Answer to "Try it first":** SupportPilot differs from a URL shortener in at least these ways: answers cost money per request; latency is seconds, not milliseconds; answers can be wrong and need evaluation; documents may contain injected instructions; customers must only see their own data; refunds are real-world actions that need approval and must never happen twice; and a long conversation needs state and memory.

#### The new building blocks

You will meet these throughout the book:

| Block | What it does |
|---|---|
| **LLM gateway** | a single front door for model calls: authentication, rate limits, routing, caching, retries, logging, cost tracking, provider failover |
| **Model router** | sends each request to the cheapest model that can do it well |
| **Semantic cache and prompt cache** | reuses answers (or repeated prompt prefixes) to save money and time |
| **Vector store and search index** | finds relevant content by meaning and by keywords |
| **Retrieval layer** | fetches context, filtered by what the user may see |
| **Orchestrator / workflow engine** | runs multi-step work with persisted state, retries, timeouts, and approvals (**durable execution**) |
| **Tool servers** (for example, via MCP) | expose capabilities to agents behind a standard, controllable interface |
| **Validators and guardrails** | check structure, citations, safety, and permissions on both inputs and outputs |
| **Human approval queue** | where risky actions wait for a person |
| **Evaluation pipeline** | measures quality on datasets, before release and continuously |
| **Trace and cost store** | records every step, token, tool call, and dollar |

#### Three roles of AI in a design

1. **AI as a feature** inside a system (a RAG answer, a classifier, a summarizer). Design for quality, latency, and cost.
2. **AI as the orchestrator** (an agent choosing actions). Design for bounded autonomy, state, approvals, and recovery.
3. **AI as a tool for the designer** (a coding or design assistant). Use it to explore options, find failure modes, and critique. **Verify its numbers and own every decision.**

#### The autonomy ladder: use the lowest level that works

| Level | What it is | Example (SupportPilot) | Cost and latency | Reliability |
|---|---|---|---|---|
| **L0** deterministic code | rules and queries | is this order within the 30-day refund window? | lowest | highest |
| **L1** one model call | classify, extract, summarize | detect the customer's intent and language | low | good, needs validation |
| **L2** workflow with model steps | **your code** controls the flow | retrieve documents, answer with citations, validate | medium | good |
| **L3** agent with tools | the **model** chooses the steps within limits | investigate "I was charged twice" across orders and payments | high, variable | needs strong guardrails |
| **L4** multiple agents | several agents coordinate | researcher, drafter, and reviewer for a complex case | highest | hardest to control and debug |

**Rule: pick the lowest level that meets the requirement.** Each step up buys flexibility and costs reliability, money, and debuggability. Many "agents" should have been L2 workflows. SupportPilot uses all of L0 to L3, each where it fits.

#### The principle: a deterministic shell around a probabilistic core

The model supplies **judgment** (understanding a question, drafting an answer, choosing a tool). Your code supplies **guarantees** (who may see what, whether money moves, how many steps, how much we spend). Never rely on the model to enforce a guarantee.

```text
client ─► API gateway (authentication, rate limits) ─► orchestrator  (DETERMINISTIC)
                                                         │  state, permissions, budgets, step limits
                                                         ├─► retrieval ........ permission-filtered
                                                         ├─► model ............ judgment; output is UNTRUSTED
                                                         ├─► validators ....... schema, citations, safety
                                                         └─► tools ............ scoped; approval for side effects
                                                      traces, evaluations, audit log  (everything is recorded)
```

#### SupportPilot, in brief

The running example. In Chapter 2 we turn it into requirements, and in Chapter 3 into numbers.

- Customers chat with it. It **answers from company documents** with citations (RAG).
- It can **look up the customer's orders** (read-only).
- It can **propose a refund**. A human approves it before any money moves, and it can never happen twice.
- It is **multi-tenant**: no customer or company ever sees another's data.
- It has a **cost budget**, and **every action is auditable**.

### 1.5 How to recognize an AI-era design problem

- The system **generates** text or decisions instead of only storing and retrieving them.
- There is a **cost per request** that matters to the business.
- Some component is **non-deterministic** and quality is measured, not asserted.
- The system reads **untrusted text** (documents, emails, web pages) and has **powerful capabilities** (tools, data access).
- Work is **long-running** or waits on humans.
- The prompt says "assistant", "agent", "copilot", "RAG", "chatbot", or "workflow automation".

### 1.6 How to think

1. **Start from the five questions**, then add the sixth: *what does the model decide, and what does code guarantee?*
2. **Write the invariants first**: statements that must always be true whatever the model does ("a refund is issued at most once and only after approval", "a user only retrieves their own tenant's chunks").
3. **Choose the autonomy level deliberately** and justify any step up the ladder.
4. **Treat the model as an unreliable, untrusted, expensive, slow dependency**, like a third-party API you don't control, and design the same defenses (timeouts, retries, fallbacks, validation, budgets), plus quality evaluation.
5. **Ask "how does this fail?"** for every box, including "the model answers confidently and wrongly".

### 1.7 Tips and memory hooks

- **"Fundamentals first, AI second, because AI is built from fundamentals."**
- **"The model judges. The code guarantees."**
- **"Lowest autonomy that works."**
- **"Cost is a requirement."** **"Evaluation is a requirement."** **"Safety is a requirement."**
- **"Draw the request path, then draw the failure path."**
- A good design sentence has a **because**: "We stream responses *because* the full answer takes about 8 seconds."

### 1.8 Traps

Treating the model as a reliable function; designing the happy path only; no numbers; ignoring cost until the bill arrives; giving agents broad powers; trusting retrieved text; no way to measure quality; jumping to a fashionable architecture (multi-agent, microservices) before the problem needs it; and describing technologies instead of decisions.

### 1.9 Practice (with answers)

1. **Place each task on the autonomy ladder:** (a) check whether an order is inside the 30-day refund window; (b) detect a message's language; (c) answer from documents with citations; (d) investigate why a customer was charged twice and propose a fix. *Answers:* L0, L1, L2, L3.
2. **Name three invariants SupportPilot's code must guarantee regardless of the model.** *Answer:* tenant isolation in retrieval and tools; a refund only after human approval and at most once (idempotency); bounded steps, tokens, and cost per request; every action recorded in an audit log.
3. **What changes in the design if typical latency goes from 200 ms to 8 s?** *Answer:* connections stay open longer (streaming, timeouts, and more concurrent requests: see Little's law in Chapter 3), user experience needs progressive output, retries become expensive, and long jobs need an async pattern with status.
4. **Why is "add an agent" a poor first answer to a design problem?** *Answer:* agents add cost, latency, and unpredictability. If the steps are known, a workflow is cheaper, faster, and easier to test.

### 1.10 Interview questions

- **How is designing an AI application different from a traditional service?** Per-request cost, seconds-long latency, non-deterministic output needing evaluation, untrusted free-text input, long-running stateful workflows, token-based capacity limits, and new security risks (prompt injection, agent permissions). The fundamentals are unchanged.
- **What would you never delegate to the model?** Authorization, money movement, limits, and state transitions. Those belong in deterministic code.
- **When do you use an agent rather than a workflow?** When the steps cannot be known in advance and the value justifies the extra cost and risk, with strong limits and approvals.
- **How do you keep an AI system from running up cost?** Estimate cost per request, set budgets and step limits, cache, route to smaller models, and monitor cost per request and per tenant.

### 1.11 Recap

Design is **decisions with reasons**, answering: how much, where data lives, what happens on failure, what we trade, how we know it works, and **what the model decides versus what code guarantees**. AI changes the constants (latency, cost, determinism, trust, state, capacity, observability, security), not the fundamentals. Use the **lowest autonomy level that works**, and build a **deterministic shell around a probabilistic core**.

---

## Chapter 2: The design framework

### 2.1 Why this matters

Without a method, designs wander: you draw boxes, argue about databases, and run out of time before discussing failure or cost. A **framework** makes sure you spend time on what matters, in the right order. It is what interviewers look for, and it is what good engineers do in real design reviews. Interviewers check, roughly in order, whether you [scoped the problem, grounded the design in data and APIs, committed to a defensible structure, and could go deep without breaking down](https://designgurus.io/system-design-interview/framework). They also change requirements mid-session to see how you adapt.

### 2.2 Try it first

You have 45 minutes to design SupportPilot. Write the **order of steps** you would follow and how many minutes each gets. Then compare with 2.4.

### 2.3 The idea in plain words

> **Picture: a doctor's visit.** First ask what hurts (scope), run measurements (requirements and numbers), then diagnose (architecture), examine the risky organ closely (deep dive), consider what could go wrong (failure modes), and plan follow-up (monitoring and evaluation). A doctor who prescribes before examining is dangerous. So is an engineer who picks a database before knowing the load.

### 2.4 Step by step: the ten steps

| # | Step | The question it answers |
|---|---|---|
| 1 | **Scope** | Who uses it, for what jobs, and what is out of scope? |
| 2 | **Requirements** | What must it do (functional), and how well (non-functional)? Include quality, latency, cost, safety, freshness, and privacy |
| 3 | **Estimates** | How much traffic, data, tokens, money, and concurrency? |
| 4 | **Interfaces** | What are the APIs, events, streams, and tools? Sync, streaming, or async? |
| 5 | **Data model and flows** | What is stored where? What is retrieved, remembered, and logged? |
| 6 | **High-level architecture** | Which components, and how does a request travel? |
| 7 | **Deep dives** | The two or three hardest or riskiest parts, in detail |
| 8 | **Failure, security, and safety** | How does it break? Who can abuse it? What is the blast radius? |
| 9 | **Evaluation and observability** | How do we know it works, now and over time? |
| 10 | **Cost and evolution** | What does it cost, and what changes at 10x and 100x? |

**A 45-minute time budget:**

| Phase | Minutes |
|---|---|
| Scope and requirements | 5 |
| Estimates | 4 |
| Interfaces and data model | 6 |
| High-level architecture | 8 |
| Deep dives | 12 |
| Failure, safety, evaluation | 6 |
| Wrap-up and trade-offs | 4 |
| **Total** | **45** |

**Say the plan out loud at the start** ("I'll clarify requirements, estimate, sketch the API and data, draw the architecture, then deep dive on two areas and cover failures"), and **check in** with the interviewer or reviewer at the end of each phase.

### 2.5 Step 2 in depth: requirements, including the AI-era ones

**Functional requirements** are what it does ("answers questions with citations", "looks up an order", "proposes a refund").

**Non-functional requirements** are how well. Use this checklist, and make each one a **number** or a **testable statement**:

| Area | Classic question | AI-era question |
|---|---|---|
| **Scale** | users, requests per second, data volume | tokens per minute, concurrent model calls |
| **Latency** | p50 and p99 response time | **time to first token** and total time. Is streaming allowed? |
| **Availability** | uptime target | what happens when the **model or provider is down**? |
| **Consistency and freshness** | how stale may data be? | how fresh must **knowledge** be? (documents updated within 15 minutes?) |
| **Quality** | correctness | accuracy and **faithfulness** target, measured on what dataset? Can it say **"I don't know"**? |
| **Cost** | infrastructure budget | **cost per request** and monthly cap |
| **Security and privacy** | authentication, authorization, encryption | tenant isolation, **injection resistance**, **what actions may the agent take alone?** |
| **Compliance** | retention, residency | retention of prompts and outputs, PII in logs, audit |
| **Operability** | monitoring, on-call | traces for every model and tool call, kill switch |

**Questions to ask in an AI-era design:**

1. What is the **cost of a wrong answer**? (A wrong tracking date versus a wrong refund.)
2. May the system **refuse or escalate** to a human, and when?
3. **Whose data** may it see, and how is that decided?
4. Which **actions** may it take without a human, and which need approval?
5. How **fresh** must its knowledge be?
6. What **quality bar** is acceptable, and how will we measure it?
7. Is **streaming** acceptable? What is the time-to-first-token target?
8. What is the **budget** per request and per month?
9. What happens when the model is **slow or down**?
10. Which parts must be **deterministic**?

### 2.6 Worked example: SupportPilot requirements

**Scope.** End customers of many companies (tenants) chat with each company's assistant on its website. Out of scope: voice, languages other than English, training our own models.

**Functional requirements**

1. Answer questions from the tenant's documents, **with citations**.
2. Look up the customer's orders (read-only).
3. Propose a refund and, **after human approval**, issue it.
4. Hand off to a human agent with the conversation summary.
5. Multi-turn conversation with memory of the session.

**Non-functional requirements**

| Area | Requirement |
|---|---|
| Scale | 2 million messages per day, peak 5x average |
| Latency | first token within 2 s (p95), complete answer within 8 s (p95). Refund processing is asynchronous |
| Availability | 99.9% for chat. If the model is unavailable, **degrade** to document search results with a clear message |
| Quality | at least 90% correct and grounded on a golden set, **refuses when evidence is missing**, **zero** cross-tenant leaks in adversarial tests |
| Freshness | document changes searchable within 15 minutes |
| Cost | average model cost of at most 0.5 cent per message, hard monthly cap per tenant |
| Safety | refunds require human approval, are **idempotent** (never issued twice), and are capped per day. The agent has read-only access by default |
| Privacy | tenant isolation in every data store, PII redacted in logs, retention limits |
| Operability | every request traced end to end (retrieval, model, tools), per-tenant cost visible, a kill switch for the agent |

**Invariants the code must always guarantee:** tenant isolation; a refund happens only after approval and at most once; every request has a step, token, and cost budget; every action is audited.

### 2.7 A one-page design-doc template

```markdown
# <System name>: design

## 1. Scope and users
## 2. Requirements
- Functional
- Non-functional (scale, latency, availability, quality, freshness, cost, safety, privacy, operability)
## 3. Estimates (traffic, storage, tokens, cost, concurrency)
## 4. Interfaces (APIs, events, tools; sync / streaming / async)
## 5. Data model and flows
## 6. Architecture (diagram and the path of one request)
## 7. Deep dives (2 or 3)
## 8. Failure modes, security, and safety (what breaks, how we detect it, blast radius)
## 9. Evaluation and observability (datasets, metrics, gates, traces, alerts)
## 10. Cost, rollout, and evolution (10x and 100x)
## Decisions and alternatives rejected
## Open questions and risks
```

### 2.8 How to think

1. **Never draw before you have numbers and requirements.** Boxes without constraints are decoration.
2. **Commit.** Pick a design and defend it, with alternatives and why you rejected them. "It depends" without a choice is not an answer.
3. **Go deep where the risk is.** For SupportPilot: permission-filtered retrieval, refund idempotency and approvals, and the cost and latency of the model path. Say why you chose these.
4. **Always include the failure path and the evaluation plan.** They separate strong designs from diagrams.
5. **Handle changed requirements calmly.** When the interviewer says "now it must support 10x traffic" or "now it handles payments", identify which parts are affected, adjust, and state the new trade-offs.
6. **Keep a running list of assumptions** and say them out loud.

### 2.9 Tips and traps

**Tips:** write requirements as numbers; narrate your reasoning; check in often; use the request path as the spine of your explanation; finish with a summary of trade-offs and risks.

**Traps:** jumping to technology names; no numbers; a monologue with no check-ins; solving only the happy path; no evaluation or safety plan; over-engineering (microservices and multi-agent systems for a small problem); treating the model as a reliable component; ignoring cost; and being rigid when requirements change.

### 2.10 Practice (with answers)

1. **Write three AI-era non-functional requirements for a "meeting notes" service** that transcribes audio and summarizes it. *Answers (examples):* summaries must be faithful (no invented decisions) on at least 95% of a labeled set; cost per meeting-hour under a stated budget; transcripts and summaries are visible only to meeting participants, and deleted on request.
2. **The interviewer says: "now the assistant can send emails on the customer's behalf."** What changes? *Answer:* a side effect with real-world consequences: add human approval or strict allow-lists (recipients, templates), idempotency, rate limits, audit logs, and an injection review (a document must not be able to trigger an email). The agent's autonomy level and blast radius change.
3. **Why do interviewers care about failure modes?** *Answer:* they show whether you can operate a system, not just draw it. Real systems spend most of their time partly broken.

### 2.11 Interview questions

- **Walk me through how you approach a system design problem.** Scope, requirements (functional and non-functional, including quality, cost, and safety), estimates, interfaces, data model, architecture, deep dives on the riskiest parts, failure and safety, evaluation and observability, cost and evolution.
- **What non-functional requirements are specific to AI features?** Quality and faithfulness targets and how they are measured, time to first token, cost per request, refusal behavior, tenant isolation and injection resistance, knowledge freshness, and fallback when the model is down.
- **How do you decide where to go deep?** Pick the components with the highest risk, scale, or uncertainty, and explain why.
- **What do you do when requirements change mid-design?** Re-identify the affected components, adjust the design, and restate the trade-offs.

### 2.12 Recap

Follow the **ten steps**: scope, requirements (with quality, latency, cost, safety, freshness, privacy), estimates, interfaces, data, architecture, deep dives, failure and safety, evaluation and observability, cost and evolution. Make requirements **numbers**, **commit to choices**, **go deep where the risk is**, and always cover **failure and evaluation**. Write down the invariants your code guarantees.

---

## Chapter 3: Estimation with tokens and dollars

### 3.1 Why this matters

"How many servers do we need?" and "What will this cost?" can't be answered by intuition. **Back-of-the-envelope estimation** gives you the order of magnitude in a few minutes, which is all a design needs: is this 10 requests per second or 10,000? Gigabytes or petabytes? A hundred dollars a month or a hundred thousand? In the age of AI there are new quantities you must be able to estimate too: **tokens, dollars per request, concurrent model calls, and tokens per minute against provider limits**. A design that ignores them can be technically elegant and financially impossible.

### 3.2 Try it first

SupportPilot receives 2 million messages a day. Without a calculator, roughly: (1) how many requests per second on average? (2) If each model answer takes about 6 seconds, how many model calls are open at once at peak (5x average)? Write guesses, then check against 3.5.

### 3.3 The idea in plain words

> **Picture: measuring a room with your feet.** You don't need millimeter precision to know whether a sofa fits. You need to be right within a factor of two or three, using **round numbers and simple arithmetic**, and you need to show your work so someone can correct an assumption.

**The rules of estimation:**

1. **Round aggressively.** A day is about 100,000 seconds (86,400). A million is 10⁶. Use powers of ten.
2. **State your assumptions** out loud (average message size, tokens per answer), so they can be challenged.
3. **Compute the average, then the peak.** Peaks are commonly 2 to 10 times the average, so design for the peak.
4. **Check the result for sanity** (does 10 million requests per second for a small company make sense?).
5. **Look for the dominant term.** One number usually decides everything (tokens, storage, or concurrency). Find it.

### 3.4 Step by step

#### Rough numbers to remember

These are **rough orders of magnitude**. Real values vary with hardware, networks, and providers, so check current figures before relying on them.

| Operation | Rough time |
|---|---|
| main-memory reference | ~100 nanoseconds |
| SSD random read | ~0.1 ms |
| round trip inside one data center | ~0.5 ms |
| spinning-disk seek | ~5 to 10 ms |
| indexed database query | ~1 to 10 ms |
| round trip across a continent | ~50 to 100 ms |
| round trip across an ocean | ~100 to 200 ms |
| embedding API call | ~50 to 300 ms |
| approximate vector search (millions of vectors) | ~5 to 50 ms |
| **LLM time to first token** | **~0.3 to 2 s** |
| **LLM generation speed** | **~20 to 100+ tokens per second** |
| a full agent run (several model calls and tools) | ~5 to 60+ s |

**The lesson:** a model call is **three to four orders of magnitude slower** than a database read. Everything about concurrency, timeouts, and user experience follows from that.

| Quantity | Handy value |
|---|---|
| seconds per day | ~86,400 (call it 10⁵) |
| seconds per month | ~2.6 million (30 days) |
| 1 KB, 1 MB, 1 GB, 1 TB | 10³, 10⁶, 10⁹, 10¹² bytes |
| a character (English text) | ~1 byte |
| a **token** (English) | ~4 characters, about 0.75 words |
| a page of text | ~500 words, about 700 tokens |
| a 1,536-dimension `float32` embedding | ~6 KB |

#### The core formulas

- **Requests per second (QPS)** = requests per day ÷ 86,400. **Peak** = average × a peak factor.
- **Storage** = records × bytes per record × replicas (plus indexes, often +30% to +100%).
- **Bandwidth** = QPS × bytes per request.
- **Concurrency (Little's law)** = arrival rate × time each request spends in the system. If 50 requests arrive per second and each takes 8 seconds, about **400 are in flight at once**. This is the single most useful formula for AI systems, because model calls are slow.
- **Tokens per minute** = requests per second × 60 × tokens per request. Compare with provider rate limits.
- **Cost** = input tokens × input price + output tokens × output price (output is priced higher and generated more slowly).
- **Availability:** components in a chain **multiply** (each dependency lowers it). Redundant alternatives **improve** it.

#### The estimation toolkit in code

```python
SECONDS_PER_DAY = 86_400


def qps(requests_per_day, peak_factor=1.0):
    return requests_per_day / SECONDS_PER_DAY * peak_factor


def storage_bytes(records, bytes_per_record, replicas=3):
    return records * bytes_per_record * replicas


def littles_law(arrival_rate_per_s, seconds_in_system):
    """Average number of requests in flight."""
    return arrival_rate_per_s * seconds_in_system


def tokens_per_minute(requests_per_second, tokens_per_request):
    return requests_per_second * 60 * tokens_per_request


def llm_cost(input_tokens, output_tokens, price_in_per_m, price_out_per_m):
    return input_tokens / 1_000_000 * price_in_per_m + output_tokens / 1_000_000 * price_out_per_m


def chat_input_tokens(turns, tokens_per_turn):
    """Total input tokens when every turn re-sends the whole conversation so far."""
    return sum(tokens_per_turn * t for t in range(1, turns + 1))


def downtime_minutes_per_month(availability, days=30):
    return (1 - availability) * days * 24 * 60


def serial_availability(parts):
    """Every part must work: availabilities multiply."""
    result = 1.0
    for a in parts:
        result *= a
    return result


def parallel_availability(parts):
    """Any one part is enough: only the chance that ALL fail matters."""
    all_fail = 1.0
    for a in parts:
        all_fail *= 1 - a
    return 1 - all_fail


def selfhost_cost_per_million_tokens(gpu_cost_per_hour, tokens_per_second, utilization):
    return gpu_cost_per_hour / (tokens_per_second * 3600 * utilization) * 1_000_000


# Traffic
assert round(qps(1_000_000), 1) == 11.6
assert round(qps(1_000_000, peak_factor=5), 1) == 57.9

# Storage: 100 million records of 500 bytes, three replicas = 150 GB
assert storage_bytes(100_000_000, 500) == 150_000_000_000

# Concurrency: 50 requests per second, each taking 8 seconds
assert littles_law(50, 8) == 400

# A conversation re-sent every turn grows QUADRATICALLY: doubling the turns roughly quadruples the cost
assert chat_input_tokens(10, 200) == 11_000
assert chat_input_tokens(20, 200) == 42_000

# Availability
assert round(downtime_minutes_per_month(0.999), 1) == 43.2                   # "three nines" is about 43 minutes a month
assert round(downtime_minutes_per_month(0.9999), 2) == 4.32
assert round(serial_availability([0.999, 0.999, 0.995]), 4) == 0.9930        # a chain is weaker than its weakest link
assert round(parallel_availability([0.995, 0.995]), 6) == 0.999975           # two providers beat one

# Self-hosting a model: the break-even depends on how BUSY the GPU is (illustrative numbers)
assert round(selfhost_cost_per_million_tokens(4.0, 2000, 0.5), 2) == 1.11
assert round(selfhost_cost_per_million_tokens(4.0, 2000, 0.1), 2) == 5.56     # at 10% utilization it costs five times more
```

Three lessons are hiding in those assertions:

1. **Chat history is quadratic.** If every turn re-sends the whole conversation, the cost of a 20-turn chat is about 4x that of a 10-turn chat, not 2x. Mitigations: trim or summarize old turns, and use provider prompt caching for the repeated prefix.
2. **Dependencies multiply downtime.** A model provider at 99.5% in your chain caps your availability below 99.5% unless you add a **fallback** (a second provider, a cached answer, or a search-only mode).
3. **Self-hosting is a utilization game.** A GPU costs the same whether busy or idle, so low utilization can make "cheaper than the API" false.

### 3.5 Worked example: sizing SupportPilot

**Assumptions** (state them, and let others challenge them): 2 million messages per day; peak is 5x the average; each answer uses about 1,200 input tokens (instructions, the question, and three retrieved chunks of about 300 tokens) and about 250 output tokens; a model call stays open about 6 seconds; a small model priced (illustratively) at $0.15 per million input tokens and $0.60 per million output tokens.

```python
messages_per_day = 2_000_000
avg_qps = qps(messages_per_day)
peak_qps = qps(messages_per_day, peak_factor=5)
assert round(avg_qps, 1) == 23.1 and round(peak_qps, 1) == 115.7

# Concurrency: how many model calls are open at once at peak?
concurrent_calls = littles_law(peak_qps, 6)
assert round(concurrent_calls) == 694

# Provider limits: tokens per minute at peak (input + output)
peak_tpm = tokens_per_minute(peak_qps, 1200 + 250)
assert round(peak_tpm / 1_000_000, 1) == 10.1                                 # about 10 million tokens per minute

# Cost per day, and the effect of a 40% cache hit rate
daily_cost = llm_cost(messages_per_day * 1200, messages_per_day * 250, 0.15, 0.60)
assert round(daily_cost, 2) == 660.0
cached_cost = daily_cost * (1 - 0.40)
assert round(cached_cost, 2) == 396.0
assert round(cached_cost * 30) == 11_880                                       # about $12,000 a month
assert round(daily_cost / messages_per_day, 5) == 0.00033                      # about a third of a thousandth of a dollar per message

# Latency budget for the first token (milliseconds)
first_token_budget_ms = {
    "gateway_and_auth": 30,
    "query_embedding": 120,
    "vector_search": 40,
    "rerank": 150,
    "model_first_token": 900,
}
assert sum(first_token_budget_ms.values()) == 1240
assert sum(first_token_budget_ms.values()) <= 2000                             # inside the 2-second p95 target, with slack
```

**What the numbers tell us (this is the point of estimating):**

1. **About 700 concurrent model calls at peak** means we can't treat the model like a fast function. We need streaming, connection and queue management, and a rate-limit strategy.
2. **About 10 million tokens per minute at peak** may exceed a default provider quota. We must request higher limits, **spread across providers or models**, cache, and trim prompts. This could be the real bottleneck, and we found it without drawing a single box.
3. **About $660 a day with the cheap model** (about $20,000 a month before caching) is fine for the budget (0.5 cent per message target: we are at 0.033 cent). With a large model priced (illustratively) at $3 and $15 per million tokens, the same traffic would cost about **$14,700 a day** (2,400 million input tokens × $3 plus 500 million output tokens × $15), which is not. **Model choice is a budget decision**, so we need routing: a small model for easy questions, a large model only when needed.
4. **Caching matters**: a 40% hit rate saves about a third of the bill and shortens latency.
5. **Retrieval and generation dominate latency**: the model's first token is most of the 1.24 seconds, so retrieval must stay lean.
6. **Not included yet:** embedding costs, reranking, vector database and infrastructure costs, agent flows (several model calls per refund investigation), retries, and evaluation runs. Add them as a second pass.

### 3.6 How to think

1. **Find the dominant term** (here: tokens, concurrency, and provider limits) and focus the design on it.
2. **Estimate cost per request and cost per successful outcome** (a resolved conversation, not just a message). Failed or retried calls cost money too.
3. **Watch the multipliers:** retries (up to 3x), agent steps (each step re-sends context), history growth (quadratic), fan-out (several chunks or sub-calls), and evaluation runs.
4. **Distinguish average from peak** and **tokens from requests**. Providers limit both.
5. **Re-estimate after each design decision** (a cache, a smaller model, shorter prompts). Estimation is a loop, not a one-time step.
6. **Sanity check** against something known ("23 requests per second for a company with 2 million daily messages is plausible").

### 3.7 Tips and traps

**Tips:** write the assumptions next to the numbers; keep units in your head (per second, per day, per request); estimate tokens as characters ÷ 4; use Little's law for concurrency; and compute the cost of **one conversation**, not just one message.

**Traps:** designing for the average instead of the peak; forgetting that output tokens cost more and take longer; ignoring that history is re-sent each turn; forgetting provider **tokens-per-minute** limits; assuming the cheapest model is good enough everywhere; ignoring retries and agent loops in cost; comparing self-hosting to API prices without utilization; and false precision (reporting 23.148 requests per second when your assumptions are good to a factor of two).

### 3.8 Practice (with answers)

1. **A chatbot averages 8 turns of 150 tokens each, with the whole conversation re-sent every turn. How many input tokens per conversation?** *Answer:* `chat_input_tokens(8, 150)` = 150 × (1+2+...+8) = 150 × 36 = **5,400** tokens. Trimming history or caching the prefix reduces it.
2. **An agent takes 6 steps. Each step re-sends a context that grows by 800 tokens per step, starting from 1,000 tokens.** *Answer:* inputs are 1,000, 1,800, 2,600, 3,400, 4,200, 5,000 = **18,000** input tokens, about 6 times a single call, before counting the outputs. Steps multiply cost.
3. **Your system has a 99.9% database, 99.95% queue, and a 99.5% model provider in series. What is the availability, and how do you improve it?** *Answer:* about 0.999 × 0.9995 × 0.995 ≈ 99.35%. Add a fallback for the weakest link: a second provider (two 99.5% providers in parallel give 99.9975%) or a degraded mode that doesn't need the model.
4. **Peak traffic is 200 requests per second and the median model call takes 4 seconds. How many concurrent calls?** *Answer:* 200 × 4 = **800**. If your provider allows 500 concurrent requests, you need queuing, a second provider, or caching.

### 3.9 Interview questions

- **How do you estimate the cost of an LLM feature?** Tokens per request (input and output) times price, multiplied by requests per day, then adjusted for retries, agent steps, cache hit rate, and history growth.
- **What is Little's law and why does it matter for AI systems?** Concurrency equals arrival rate times time in system. Because model calls take seconds, concurrency is large even at moderate request rates.
- **How do you handle provider rate limits in the design?** Estimate tokens per minute at peak, request higher quotas, add queues and backpressure, cache, trim prompts, route to smaller models, and fail over to another provider.
- **When does self-hosting a model make sense?** High and steady volume (good GPU utilization), strict data-residency or privacy needs, latency control, or specialized models, weighed against operational cost.

### 3.10 Recap

Estimate with **round numbers, stated assumptions, and peaks**. Know the rough latencies (a model call is thousands of times slower than a database read). Use **QPS, storage, Little's law, tokens per minute, and cost** formulas. Remember **quadratic chat history, multiplying agent steps, chained availability, and the utilization game of self-hosting**. Find the dominant term and let it steer the design.

---

## Chapter 4: Trade-offs, decisions, and communicating

### 4.1 Why this matters

Every design choice gives something up: speed for cost, consistency for availability, flexibility for simplicity, autonomy for safety. A design isn't judged by whether it has the "right" components. It is judged by whether the **trade-offs are understood, made deliberately, and explained clearly**. This is also the skill AI tools can't replace: a model can list options, but only you can weigh them against *your* constraints and answer for the result.

### 4.2 Try it first

Your team must choose between calling a **hosted model API** and **self-hosting an open model** for SupportPilot. Write the **four criteria** you would compare them on, and say which you would start with and why. Then see 4.4.

### 4.3 The idea in plain words

> **Picture: a seesaw with several kids.** Pushing one end down (more speed) lifts another (higher cost). There is no setting where everyone is high. A good engineer knows who is sitting on the seesaw, where they are, and which one matters most **for this problem**.

The main axes in AI-era systems:

| Axis | Pulls against |
|---|---|
| **Quality** (accuracy, faithfulness) | cost and latency (bigger models, more retrieval, more checks) |
| **Latency** | quality and cost (fewer steps, smaller models, streaming) |
| **Cost** | quality and availability (cheaper models, fewer retries, less redundancy) |
| **Autonomy** (what the AI may do alone) | safety and predictability |
| **Consistency and freshness** | availability and cost (index updates, replication) |
| **Availability** | cost and complexity (redundancy, multi-provider failover) |
| **Flexibility** | simplicity and speed to ship |
| **Control and privacy** (self-hosting) | operational effort and quality |

### 4.4 Step by step

#### Stating a trade-off well

Use this sentence shape: **"We choose A over B because [the requirement that matters most]. We give up [cost of A]. We would revisit if [trigger]."**

> "We start with a **hosted model API** behind our own gateway interface, because time to market and quality matter most and our volume doesn't yet justify GPUs. We give up some cost efficiency and data control. We would revisit if monthly spend passes the break-even for self-hosting or a customer requires on-premises processing."

Notice the three parts: the choice, the price paid, and the **trigger for changing your mind**.

#### Build or buy: hosted API versus self-hosted model (an example)

| Factor | Hosted API | Self-hosted open model |
|---|---|---|
| Quality of the best models | often highest | competitive for many tasks, may lag at the frontier |
| Time to start | minutes | weeks (infrastructure, tuning, ops) |
| Cost at low volume | low (pay per use) | high (idle GPUs) |
| Cost at high, steady volume | can be high | can be lower, if GPUs stay busy |
| Latency control | limited | high (placement, batching, quantization) |
| Data privacy and residency | depends on the provider's terms | full control |
| Operational burden | low | high (scaling, upgrades, monitoring, GPU supply) |
| Vendor lock-in | moderate (reduce with an abstraction) | lower |
| Rate limits | provider-imposed | your own capacity |

**A common, sensible path:** start hosted **behind your own interface** (the gateway and adapters from the Python books), measure real usage, and self-host a model later for the cases where volume, privacy, or latency justify it. The interface makes the decision **reversible**.

#### A decision matrix (and why weights matter)

```python
def score_options(options, weights):
    """options: {name: {criterion: score from 1 to 5}}, weights: {criterion: importance}. Best first."""
    totals = {name: sum(weights[c] * scores[c] for c in weights) for name, scores in options.items()}
    return sorted(totals.items(), key=lambda kv: (-kv[1], kv[0]))


options = {
    "hosted_api": {"cost": 3, "latency": 3, "quality": 5, "control": 2},
    "self_hosted_open_model": {"cost": 4, "latency": 4, "quality": 3, "control": 5},
}

weights_a = {"cost": 3, "latency": 2, "quality": 3, "control": 1}
ranking_a = score_options(options, weights_a)
assert ranking_a == [("self_hosted_open_model", 34), ("hosted_api", 32)]

weights_b = {"cost": 3, "latency": 2, "quality": 5, "control": 1}           # quality now matters much more
ranking_b = score_options(options, weights_b)
assert ranking_b == [("hosted_api", 42), ("self_hosted_open_model", 40)]
```

The scores are **judgments** (illustrative here), and a small change in what you value flips the winner. That is the point of the exercise: **the debate is about the weights, not the arithmetic.** Say which criterion matters most and why. Do a quick *sensitivity check* ("if quality mattered more, the answer flips").

#### One-way and two-way doors

| Type | Examples | Approach |
|---|---|---|
| **Easy to reverse** (two-way door) | which model provider, if abstracted; a prompt version; a chunk size | decide quickly, measure, change later |
| **Hard to reverse** (one-way door) | a tenant-isolation scheme; the primary identifiers of data; the choice of embedding model (changing it means **re-embedding everything**); an externally promised API | decide carefully, with more evidence |

Spend your design time on the one-way doors. Make the two-way doors cheap with interfaces and configuration.

#### Decision records

Write down important decisions so the reasoning survives. A lightweight **decision record**:

```markdown
# Decision: <title>
- **Status:** proposed / accepted / superseded
- **Context:** the problem and constraints (with numbers)
- **Options considered:** A, B, C
- **Decision:** we choose A
- **Why:** the requirements that drove it
- **Consequences:** what we gain, what we give up, new risks
- **Revisit when:** the trigger (volume, cost, a new requirement)
```

#### Communicating a design

1. **Headline first:** "I'll build this as a retrieval-augmented assistant with an approval-gated refund workflow. The two hard parts are tenant isolation and cost."
2. **Use the request path as the spine:** "A message arrives at the gateway, is authenticated and rate limited, goes to the orchestrator, retrieval runs with the tenant filter..."
3. **Draw as you talk.** Keep the diagram simple (boxes and arrows with labels).
4. **Attach a number to every claim:** "streaming matters *because* the answer takes about 6 seconds".
5. **Name trade-offs explicitly** (the sentence shape above), and the alternative you rejected.
6. **Check in:** "Does this match what you had in mind? Should I go deeper on retrieval or on the refund workflow?"
7. **When challenged, don't defend blindly or collapse.** Restate the concern, test it against the requirements, and either adjust or explain why the choice still holds.
8. **Close with a summary:** the design in three sentences, the top risks, and what you would build first.

**Useful phrases:** "The assumption I'm making is...", "The bottleneck here is...", "If that number is 10x, then...", "I'd rather start simple and revisit when...", "The failure mode I'm most worried about is...".

#### Using AI assistants in your design process

An assistant is a fast, tireless **sparring partner**, not an architect.

**Good uses:** generate alternative designs; list failure modes you missed; critique your design as a skeptical reviewer ("what would break at 100x? what is the security hole?"); draft a design doc from your notes; check your estimation arithmetic; suggest evaluation cases and attack scenarios.

**Rules:**

1. **You own the numbers.** Verify every figure (prices, limits, throughput). Assistants state confident, out-of-date, or invented values.
2. **You own the decision.** Ask for options with trade-offs, then choose and explain.
3. **Check what it left out:** permissions, cost, evaluation, failure paths, and operational burden are commonly missing from generated designs.
4. **Beware of fashionable complexity.** Assistants often propose microservices, multi-agent systems, and extra layers. Apply the autonomy ladder and YAGNI.
5. **Never paste secrets or private customer data** into it.
6. **Be able to explain every line of your design without the assistant.** An interview (and an incident) will test exactly that.

A useful prompt pattern: *"Here is my design and my requirements. Act as a skeptical senior reviewer. List the five most likely ways this fails in production, the biggest security risks, and anything in the requirements I haven't addressed. Do not praise it."* Then verify and decide.

### 4.5 How to think

1. **Name the options, the criteria, and the constraint that matters most** before choosing.
2. **Prefer the boring, proven option** unless a requirement forces something new. Novelty has a cost (operations, debugging, hiring).
3. **Make choices reversible** where you can (interfaces, configuration, feature flags) and **deliberate** where you can't.
4. **Say what would change your mind.** It shows you understand the decision, not just the answer.
5. **Quantify** (latency in milliseconds, cost in dollars, risk in blast radius), because arguments with numbers end faster.

### 4.6 Tips and traps

**Tips:** one decision per sentence; always give the price you pay; put the revisit trigger in writing; practice explaining out loud; and rehearse changing requirements.

**Traps:** "it depends" with no choice; picking a technology because it is fashionable; hiding the downside of your choice; defensive arguing; unquantified claims; decisions without records, so nobody remembers why; and treating AI-generated designs as authoritative.

### 4.7 Practice (with answers)

1. **State this trade-off properly: you choose a cheaper small model for 80% of requests and a large model for the rest.** *Answer:* "We route simple questions to a small model and escalate complex ones to a large model, because cost per message must stay under 0.5 cent and most questions are routine. We give up some consistency of tone and risk misrouting hard questions to the small model. We'd revisit if the evaluation shows quality drops on misrouted cases or if the cost budget changes."
2. **Classify as one-way or two-way door:** (a) the prompt wording; (b) how tenant IDs are structured in every table; (c) the embedding model; (d) which provider serves the model. *Answers:* (a) two-way; (b) one-way; (c) one-way-ish (costly re-embedding); (d) two-way if abstracted.
3. **An assistant proposes a multi-agent architecture for SupportPilot. How do you evaluate it?** *Answer:* ask what problem it solves that a workflow cannot, estimate the added cost, latency, and debugging burden, and require evaluation evidence. Use the autonomy ladder and start with the simplest level that meets the requirements.

### 4.8 Interview questions

- **How do you decide between two designs?** Define the criteria from the requirements, weigh them, compare with numbers, check sensitivity to the weights, choose, and state the trade-off and the trigger to revisit.
- **How do you make sure a decision can change later?** Hide the choice behind an interface or configuration, keep a record of why it was made, and monitor the signals that would trigger a reassessment.
- **How do you use AI tools in design work responsibly?** For options, critique, and drafting, while verifying every number and owning every decision, and checking for omissions like security, cost, and evaluation.
- **What do you do when an interviewer pushes back on your design?** Clarify the concern, test it against the requirements, and adjust or defend with reasons and numbers.

### 4.9 Recap

Designs are judged by their **trade-offs**: state **the choice, the price, and the trigger to revisit**. Use criteria and weights, check sensitivity, separate **one-way from two-way doors**, and write **decision records**. Communicate **headline first, along the request path, with numbers, checking in often**. Use AI assistants as sparring partners, but **verify the numbers and own the decision**.

---

## Part 1 checkpoint

Before moving to Part 2, produce these in your own words (this is your first real design artifact):

1. **SupportPilot requirements** (functional and non-functional, with numbers) and its **invariants**.
2. **A sizing sheet**: QPS (average and peak), concurrent model calls, tokens per minute, daily and monthly cost, a latency budget. Change one assumption (say, double the output tokens) and see which numbers move.
3. **Three decisions with trade-off statements and revisit triggers** (for example, hosted versus self-hosted model, streaming versus not, one model versus routing).
4. **A critique**: ask an AI assistant to attack your requirements and numbers, then write what it found and what you changed.

**Self-test (no notes):** state the five questions of design plus the sixth AI-era question; list the ten framework steps; compute QPS, concurrency, tokens per minute, and cost for a new scenario in five minutes; and state a trade-off in the three-part sentence.

*End of Part 1. Next: Part 2, the building blocks, each with its classic principle and its AI-era consequence.*

# System Design in the Age of AI

A book on designing systems that are scalable, reliable, and safe, **written for a world where AI applications and agents are ordinary parts of a system, not a special topic at the end.**

---

## The idea behind the book

Classic system design (caches, queues, databases, sharding, consistency) is still the foundation. But AI changes the *constants*:

| | Classic web service | AI-era service |
|---|---|---|
| Latency | milliseconds | seconds to minutes (model calls, agent loops) |
| Cost | mostly fixed servers | **per request** (tokens, GPUs), so cost is a first-class requirement |
| Output | deterministic | probabilistic, so quality needs **evaluation** |
| Failure | crashes, timeouts | plus wrong-but-plausible answers, loops, partial progress |
| Input | validated data | text that may contain **instructions** (prompt injection) |
| State | request and response | **long-running, resumable** workflows with memory and human approvals |
| Capacity | CPU and memory | tokens per minute, provider rate limits, GPUs |
| Observability | logs, metrics, traces | plus prompts, tokens, tool calls, quality scores |
| Security | users and permissions | plus **agent identity**, tool permissions, data-exfiltration paths |

So every chapter has two lanes: **the classic principle** and **the AI-era consequence**. A cache chapter covers HTTP and database caching *and* semantic and prompt caching. A queue chapter covers message brokers *and* durable execution for agents. A security chapter covers authorization *and* least-privilege tools for agents.

## Running example: SupportPilot

One system threads through the whole book: **SupportPilot**, an assistant that answers customer questions from company documents (RAG), looks up orders with a read-only tool, and can issue refunds **only after human approval**. It is multi-tenant, must never leak one customer's data to another, and has a cost budget. We size it in Part 1 and build it in Part 4.

## Structure (one file per part, in `books/system-design/`)

| File | Part | Chapters |
|---|---|---|
| `01-thinking.md` | **Thinking** | 1. What changed in the age of AI. 2. The design framework. 3. Estimation with tokens and dollars. 4. Trade-offs, decisions, and communicating |
| `02-building-blocks.md` | **Building blocks** | APIs, streaming, and agent protocols (MCP, A2A). Gateways, load balancing, and token-based rate limiting. Caching (HTTP, semantic, prompt). Data stores (relational, key-value, object, search, vector). Replication, sharding, consistency. Queues, streams, workflows, and **durable execution**. Reliability (timeouts, retries, failover across providers). Observability (logs, metrics, traces, OpenTelemetry for GenAI, evals as monitoring). Security and trust (tenancy, agent identity, prompt injection, sandboxing) |
| `03-classic-designs.md` | **Classic designs, AI-flavored** | URL shortener, rate limiter (on requests and tokens), notification service, chat with an AI assistant, feed and recommendations, document ingestion pipeline, autocomplete, job scheduler, payments ledger with idempotent agent actions |
| `04-ai-systems.md` | **AI systems** | LLM gateway and router, RAG platform (permissions, freshness, scale), agent platform (state, tools, approvals, durable execution), model serving and batching, evaluation and observability platform, multi-agent systems and protocols, cost and capacity planning, AI safety architecture, **SupportPilot end to end** |
| `05-practice.md` | **Practice** | A scoring rubric, timed mock scripts, failure-mode and safety checklists, writing a design doc and decision records, portfolio designs, interview questions for AI-era roles |

## Interview completion parts (6 to 8)

Parts 1 to 5 were not enough on their own for general interviews, so three parts were added:

| File | Part | Contents |
|---|---|---|
| `06-interview-toolkit.md` | **Interview toolkit** | reference numbers and quick math; CAP, quorums, consensus, leases and fencing; B-tree vs LSM; Bloom filter, count-min sketch, HyperLogLog; Snowflake IDs, geohash, quadtree; WebSocket, SSE, pub/sub, CDN; OT and CRDTs; need-to-tool map |
| `07-more-classic-designs.md` | **Fourteen more classic designs** | key-value store, distributed cache, web crawler, chat, video streaming, file sync, ride sharing, ticket booking, collaborative editor, metrics system, message queue, leaderboard, e-commerce checkout, object storage |
| `08-any-problem-method.md` | **The method for any problem** | seven moves, a worked unseen example (Google Calendar), problem-to-pattern map, cross-cutting concerns, follow-up bank, formats and levels, a 30-attempt schedule, and a final readiness test |

**Suggested order for interview prep:** Parts 1, 2, 6 (concepts), then 3 and 7 (designs, timed), then 4 (AI systems), then 5 and 8 (practice, method, readiness test).

## Where AI appears (three roles)

1. **AI as a feature** inside a system (a RAG answer, a classifier). Design for quality, latency, and cost.
2. **AI as the orchestrator** (an agent choosing actions). Design for bounded autonomy, state, approvals, and recovery.
3. **AI as a tool for designing** (coding and design assistants). Use it to explore options and critique, then **verify the numbers and own every decision.**

## Prerequisites

The Python books (especially P3 for concurrency, HTTP, and databases, and P4 for the AI pipeline). The DSA books are **not** required.

## An 8-week study path (about 8 to 10 hours per week)

| Week | Focus | Output |
|---|---|---|
| 1 | Part 1: framework, requirements, estimation | SupportPilot requirements and sizing |
| 2 | APIs, gateways, load balancing, caching | a design of a gateway with a cache |
| 3 | Data stores, indexing, vector search | a data model for SupportPilot |
| 4 | Replication, sharding, consistency | notes on the consistency choices |
| 5 | Queues, durable execution, reliability, observability | a workflow design for an approval-gated action |
| 6 | Four classic designs, timed | four written designs |
| 7 | Three AI systems (RAG platform, agent platform, gateway) | three written designs |
| 8 | Timed mocks and one full design doc | the SupportPilot design doc |

**The study loop for every design:** attempt it timed on a blank page → compare with the reference → write down what you missed → redo it after 3 days.

## The template every design follows

1. Scope and users. 2. Requirements (functional, and non-functional including **quality, latency, cost per request, safety and autonomy limits, freshness, privacy**). 3. Estimates (traffic, storage, tokens, dollars, concurrency). 4. Interfaces and API. 5. Data model and flows. 6. High-level architecture. 7. Deep dives on the riskiest parts. 8. **Failure modes, security, and blast radius.** 9. **How we evaluate and observe it.** 10. Cost, and what changes at 10x and 100x.

## Status

| File | Status |
|---|---|
| `01-thinking.md` | Written |
| `02-building-blocks.md` | Written |
| `03-classic-designs.md` | Written |
| `04-ai-systems.md` | Written |
| `05-practice.md` | Written |
| `06-interview-toolkit.md` | Written |
| `07-more-classic-designs.md` | Written |
| `08-any-problem-method.md` | Written |

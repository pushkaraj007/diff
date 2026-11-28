# Book 4. AI Economics, Caching and Routing

*Part of the series "LLM Systems Engineering". Layer of the stack: application, orchestration and cost.*

This is the book that decides whether an AI product makes money. It answers the questions an architect asks after the demo works: What does one task really cost? Why does an agent cost 18 times a workflow? When is a trained small model cheaper than calling an API, and why is "training is a one-time cost" only half true? Which caches and routers pay for themselves? How do you price a product when a few users cost ten times the average?

**Prerequisites:** Book 0 (tokens, KV cache), Book 1 Chapter 1 (decode is memory-bound), Book 3 Chapters 1 and 4 (prefill, prefix caching).

**Price data.** Prices below are list prices reported by trackers on or before 28 November 2026. They move monthly. The method matters more than the numbers, so every example shows the arithmetic and you can swap in current prices.

**Contents**

1. The compounding mathematics of agent loops
2. Reliability maths: cost per successful task, retries and cascades
3. CapEx versus OpEx: trained SLMs, open models and frontier APIs
4. Caching and routing as economic levers
5. FinOps for AI products: metering, budgets, margins and GPU contracts
6. Case study: the unit economics of a Lovable-style build
7. Tips, tricks, debates and anti-patterns
8. Drills and interview questions

---

## 0. The price list you will reuse (November 2026)

| Model (list price per million tokens) | Input | Output | Cache read | Notes |
|---|---|---|---|---|
| Claude Haiku 5.5 | $0.10 | $0.50 | 0.1× input (default) | $0.50 / $2.50 above 100K-token prompts |
| Claude Sonnet 5.5 | $2 | $10 | 0.05× input on Sonnet/Opus 5.5 per some trackers (0.1× is the common default) | 1M context |
| Claude Opus 5.5 | $4 | $20 | as above | 1M context |
| Claude Fable 5.2 | $8 | $40 | as low as 0.025× on Fable 5.x | Fable 5.1 listed at $10 / $50 |
| OpenAI GPT-5.5 | $5 | $30 | $0.50 (0.1×) | Prompts over 272K tokens: 2× input, 1.5× output |
| OpenAI GPT-6.1 Sol (short prompts) | $2 | $10 | $0.10 | Batch and Flex halve text rates |
| Cache write (Anthropic) | 1.25× input (5-minute) or 2× (1-hour) | | | OpenAI caches automatically with no write premium |
| Batch API | 50% off input and output | | | Results within hours |

Sources: [Requesty on Claude pricing](https://www.requesty.ai/blog/claude-api-pricing), [Morph](https://www.morphllm.com/anthropic-api-pricing), [Getmaxim](https://www.getmaxim.ai/articles/claude-api-pricing/), [Requesty on OpenAI](https://www.requesty.ai/blog/openai-api-pricing), [GLBGPT on GPT-5.5](https://www.glbgpt.com/hub/gpt-5-5-pricing). Trackers disagree on a few cache multipliers, so confirm on the provider's pricing page before you quote them.

**GPU rental** (Silicon Data neocloud index, 10 October 2026): H100 $2.82, H200 $3.43, B200 $5.93, B300 $6.71 per GPU-hour. Retail on-demand is higher, with hyperscalers at $7 to $12 for an H100 ([IntuitionLabs](https://intuitionlabs.ai/articles/nvidia-ai-gpu-pricing-guide)).

> **The headline pattern.** Each step up the Claude ladder doubles the price (Haiku → Sonnet → Opus → Fable), and output tokens cost 5× input. Cached reads cost 5–10% of input. Everything in this book is about moving traffic **down** those ladders without losing quality.

---

# Chapter 1. The compounding mathematics of agent loops

## 1.1 The intuition: an agent re-reads its whole diary every step

> **Analogy: the goldfish with a diary.** A model has no memory between calls. To "remember", an agent re-sends everything that happened so far, every single step. Step 1 reads one page, step 2 two pages, step 10 ten pages. The total pages read is not 10 but 55. That growth is the single biggest reason agents surprise people with their bills.

An agent step is one model call. After each call the agent appends two things to its context: the model's own output `O` (the tool call it wrote) and the tool's result `R` (a file, a search page, a build log). The next call must send all of it again.

## 1.2 The model

Let `P₀` be the fixed starting context (system prompt, tool definitions, project summary, user request). At step `t` the model call receives

```
C_t = P₀ + Σ_{i=1}^{t−1} (O_i + R_i)
```

If every step adds about `δ = O + R` tokens, then over `T` steps the **total input tokens billed** are

```
Σ_{t=1}^{T} C_t = T·P₀ + δ · T(T − 1)/2
```

The first term is linear in `T`. The second is **quadratic**. Output tokens are just `T · O` (linear). So for agents with long contexts, **input dominates, and doubling the steps more than doubles the cost.**

## 1.3 Worked example: a 10-step agent versus a 2-step workflow

Take `P₀ = 12,000`, each step's model output `O = 300`, tool result `R = 2,500` (so `δ = 2,800`). Price: Claude Sonnet 5.5 at $2 input / $10 output per million.

```
AGENT, T = 10:
  input  = 10 × 12,000 + 2,800 × 45         = 120,000 + 126,000 = 246,000 tokens
  output = 10 × 300                          = 3,000 tokens
  cost   = 246,000 × $2/M + 3,000 × $10/M   = $0.492 + $0.030   = $0.522 per task

WORKFLOW, 2 fixed steps with focused prompts (no growing diary):
  step 1 (classify and plan):  3,000 in /   300 out
  step 2 (generate):           6,000 in /   800 out
  total  = 9,000 in, 1,100 out
  cost   = 9,000 × $2/M + 1,100 × $10/M     = $0.018 + $0.011   = $0.029 per task

Ratio: 0.522 / 0.029 = 18×
At 100,000 tasks a day:   agent $52,200/day ($1.57M/month)    workflow $2,900/day ($87K/month)
```

Doubling the agent to 20 steps (same `δ`): input = `20 × 12,000 + 2,800 × 190 = 772,000` tokens, 3.1× the tokens for 2× the steps.

> **Debate: "Is that 18× real, or did you rig the example?"** The ratio depends on how much work each design needs. A 2-step workflow can't do everything an exploratory agent can, so the right comparison is **cost per successful task** (Chapter 2). The honest lesson: *every step an agent takes should earn its place*. Use a workflow for the predictable parts, and an agent only where the path really depends on what it finds.

## 1.4 Cutting the quadratic: prefix caching

Because step `t`'s context is step `t−1`'s context plus a little, almost all of it can be read from the provider's prefix cache at about 10% of the input price (Book 3, Chapter 4). Per step, only the newly appended `δ` tokens are **written** to the cache (at 1.25× for Anthropic), and everything older is **read**.

For the 10-step agent, assume the shared 12,000-token system prefix is already cached from other users (so step 1 reads 11,000 and writes only a 1,000-token task-specific tail), and later steps write the previous step's 2,800 new tokens:

```
cache reads  = 11,000 + Σ_{t=2}^{10} [12,000 + 2,800(t − 2)] = 11,000 + 108,000 + 100,800 = 219,800 tokens
cache writes = 1,000 + 9 × 2,800                                                         =  26,200 tokens
(check: 219,800 + 26,200 = 246,000)

cost = 219,800 × (0.1 × $2)/M + 26,200 × (1.25 × $2)/M + 3,000 × $10/M
     = $0.0440 + $0.0655 + $0.0300 = $0.1395 per task        (73% cheaper than uncached $0.522)
(if reads are billed at 0.05×, as some trackers report for Sonnet 5.5: $0.1175)
```

Caching didn't remove the quadratic growth in **context size**. It made old tokens nearly free to re-read, so the cost now grows with the **new** tokens per step (`δ`) instead of the whole history.

> **Trap: a broken cache is worse than no cache.** If a timestamp at the top of your system prompt makes every call a cache miss **and** you've marked it for caching, you pay 1.25× on all input. The same 10-step agent costs `246,000 × 1.25 × $2/M + $0.03 = $0.645`, which is 24% more than not caching at all. Monitor the cache **hit rate** as a first-class metric.

## 1.5 Cutting the diary: pruning and context engineering

Each of these shrinks `P₀` or `δ`:

1. **Truncate and summarise tool results.** A 2,500-token file read becomes a 600-token excerpt or a path plus a "read it again if needed" hint. Keeping big observations in files and only references in context is the core of Manus's design.
2. **Lazy tool definitions.** Thirty tool schemas can cost 6,000 tokens on every call. Show a short index and load a tool's full schema only when needed (progressive disclosure).
3. **Clear old tool results** after they've been used. Anthropic's context-management guidance calls this tool-result clearing, and recommends starting compaction well before the window fills (a common rule of thumb is around 60–75% of the window).
4. **Compaction:** summarise old history into a short note and continue. Do it on a side branch and swap it in at a step boundary so the main loop never waits (Lovable's design).
5. **Sub-agents with isolated contexts:** a sub-agent explores in its own small window and returns only a summary. Anthropic's engineers reported that agents use roughly 4× the tokens of a chat and multi-agent systems about 15×, so isolation helps accuracy and focus, not necessarily cost. Measure before you adopt it.

**Worked example: prune and cache together.** Cut tool results from 2,500 to 600 tokens (`δ = 900`) and the starting prefix from 12,000 to 6,000 with lazy tool loading:

```
input total  = 10 × 6,000 + 900 × 45 = 60,000 + 40,500 = 100,500 tokens   (vs 246,000)
with caching: reads = 5,000 + 9 × 6,000 + 900 × 36 = 91,400;  writes = 1,000 + 9 × 900 = 9,100
cost = 91,400 × $0.20/M + 9,100 × $2.50/M + $0.030 = $0.0183 + $0.0228 + $0.0300 = $0.071 per task
```

Progression: **$0.522 → $0.140 (cache) → $0.071 (prune and cache)**, a 86% reduction without touching the model. Now output tokens ($0.03) are 42% of the bill, so the next lever is making the model write less (lazy edits, Book 6).

> **Trap: clearing history breaks the cache.** Removing old tool results from the middle of the context rewrites the prefix and forces a cache miss on everything after the change. Clear in **batches** at defined boundaries (for example once every N steps) so you pay one rewrite instead of one per step. The Manus team keeps context **append-only** for exactly this reason.

## 1.6 Tool payload bloat: where the tokens really hide

| Source | Typical size | Fix |
|---|---|---|
| Tool schemas | 150 tokens each; 40 tools = 6,000 per call | Tool index plus on-demand schemas; group tools |
| Whole-file reads | 2,000–20,000 | Read ranges; use a repo map (signatures, not bodies) |
| Build or test logs | 5,000–50,000 | Extract only error lines with file and line, plus 5 lines of context |
| Web pages and search results | 3,000–30,000 | Extract main text; rank passages; keep the top 3 |
| Model's own reasoning text | 500–5,000 | Don't re-send old thinking; keep only decisions |
| Screenshots | 1,000–3,000 per image | Downscale; send only when needed |

> **Tip: the "token diet" audit.** Log tokens by *source* (system, tools, history, tool results, user) for 1,000 real runs. Sort descending. The top two sources are usually 70% of the bill, and they are rarely the system prompt you've been lovingly editing.

## 1.7 Choosing the agent depth: a cost model for design

For a task that a workflow can do in `w` steps but an agent might do in `a` steps with probability of success `p_a` (versus `p_w` for the workflow), the agent is worth its extra cost only if it improves **cost per success** or opens tasks the workflow can't do:

```
cost per success = cost per attempt / success probability

agent:    $0.071 / p_a        workflow: $0.029 / p_w
agent wins only if p_a / p_w > 0.071 / 0.029 = 2.4   (when the cost gap is 2.4×)
```

So an agent that is 2.4× more likely to succeed on this task class justifies its price. If the workflow already succeeds 90% of the time, the agent can never be 2.4× better (max 1.11×), so keep the workflow.

---

# Chapter 2. Reliability maths: cost per successful task, retries and cascades

## 2.1 Why the price per million tokens lies

A model that costs $0.02 per attempt and succeeds 70% of the time is not "cheaper" than one that costs $0.15 and succeeds 94% of the time until you account for **what happens when it fails**: a retry, an escalation, a human, an unhappy user. The honest metric is **cost per successful outcome** (CPSO):

```
CPSO = total spend (model + retries + human fixes + infrastructure) / number of successful outcomes
```

## 2.2 The expected-cost formula

An attempt costs `c` and succeeds with probability `p`, independently. You try up to `K` times, then **escalate** at cost `C_esc` (a bigger model, a human, a refund). The expected cost per task:

```
E[cost] = Σ_{k=1}^{K} (1 − p)^{k−1} · c   +   (1 − p)^K · C_esc
```

Read it: you pay for attempt `k` only if the first `k − 1` failed (probability `(1−p)^{k−1}`), and you pay the escalation only if all `K` failed. The probability the task is eventually solved *before* escalation is `1 − (1−p)^K`.

For a single model with `K = 1`: `E = c + (1−p)·C_esc`. Cheap models win only when their failure rate times the escalation cost is small.

## 2.3 Worked example: three strategies for the same task

Task: generate a valid database migration. A failure is detected by a verifier (it won't run). Costs: cheap model `c₁ = $0.02`, `p₁ = 0.70`; frontier model `c₂ = $0.15`, `p₂ = 0.94`; a human fix costs `$3`.

```
A. Frontier only, 2 attempts, then human
   E = 0.15 + 0.06·0.15 + 0.06²·3 = 0.15 + 0.009 + 0.0108 = $0.170
   success without human: 1 − 0.06² = 99.64%

B. Cheap only, 3 attempts, then human
   E = 0.02 + 0.30·0.02 + 0.30²·0.02 + 0.30³·3 = 0.02 + 0.006 + 0.0018 + 0.081 = $0.109
   success without human: 1 − 0.30³ = 97.3%

C. Cascade: cheap ×2, then frontier ×1, then human
   E = 0.02 + 0.30·0.02 + 0.30²·[0.15 + 0.06·3] = 0.026 + 0.09 × 0.33 = $0.0557
   success without human: 1 − 0.30² · 0.06 = 99.46%
```

**The cascade costs one third of the frontier-only design and is almost as reliable.** The cheap model absorbs most of the traffic, and the expensive one only sees the 9% of tasks the cheap one couldn't do.

Cost per *success* with unlimited retries and no escalation, for intuition: cheap `0.02 / 0.70 = $0.029`, frontier `0.15 / 0.94 = $0.160`. The cheap model is 5.6× cheaper per success.

> **Trap 1: a cascade without a verifier is a gamble.** The formula assumes you can **tell** when an attempt failed. A code or SQL step with tests, type checks or execution gives you that. A free-text answer doesn't, and cascading on a weak judge sends bad answers to users and good ones to the expensive model.
> **Trap 2: independence is optimistic.** If the cheap model fails on a task because the task is hard, a second try fails too. Real retry success is lower than `p`. For hard-task failures, escalate instead of retrying. Retries help mostly with *random* failures (format glitches, sampling noise).
> **Trap 3: failure has more costs than the next attempt.** Add latency (each retry adds seconds), user trust, and the human cost.

## 2.4 Reliability compounds across steps

If a task needs `n` independent steps and each succeeds with probability `p`, the chain succeeds with `p^n`:

| Per-step success | 5 steps | 10 steps | 20 steps |
|---|---|---|---|
| 99% | 95.1% | 90.4% | 81.8% |
| 95% | 77.4% | 59.9% | 35.8% |
| 90% | 59.0% | 34.9% | 12.2% |

This is why **per-step verification and repair** (each step checked before the next) beats a long unchecked chain, why shorter chains are cheaper *and* more reliable, and why an agent's "pass^k" (the probability of succeeding on **all** `k` trials) is a much harsher measure than pass@k (succeeding on **at least one**). Book 6 covers the estimators.

## 2.5 When is a cheaper model worth it? The break-even success rate

The cheap model (cost `c₁`, success `p₁`) beats the expensive one (`c₂`, `p₂`) on cost per success when

```
c₁ / p₁ < c₂ / p₂      →      p₁ > p₂ · (c₁ / c₂)
```

With `c₁/c₂ = 0.02/0.15 = 0.133` and `p₂ = 0.94`, the cheap model only needs `p₁ > 0.125`, so even a 13% first-pass success rate would be cheaper per success **if failures are free to retry and detect**. In practice the binding constraints are latency (retries take time), the correlation of failures, and the cost of failures you can't detect. So decide by the **full** formula with realistic `C_esc`, not by `p` alone.

## 2.6 Designing escalation chains

```
Request ──► Router (SLM, rules) ──┬─► Tier 1: SLM / Haiku-class      ──verify──► pass ──► done
                                  │        │ fail (cap 1–2 tries)
                                  │        ▼
                                  ├─► Tier 2: Sonnet-class / MoE      ──verify──► pass ──► done
                                  │        │ fail
                                  │        ▼
                                  └─► Tier 3: Opus/Fable-class        ──verify──► pass ──► done
                                           │ fail
                                           ▼
                                      Human / clear failure message
```

Rules of thumb for a good chain:

1. **Order tiers by cost and let each tier's output be checked automatically.**
2. **Cap retries per tier at 1–2.** More retries rarely help on correlated failures.
3. **Start high when the task is high-stakes or the user is waiting**: escalating costs latency. A cascade that takes 3 attempts through 3 tiers might take 25 seconds.
4. **Log which tier solved which task type**, then update the router so repeat tasks skip failing tiers. That log is also your training data for an SLM (Chapter 3).
5. **Put a total budget on every task** (tokens, dollars, wall-clock) and fail clearly when it's spent.

## 2.7 The latency dimension

Cost isn't the only clock. For interactive products, **time to a working result** matters, and each cascade tier adds both a wait and a chance of losing the user. A rough model: `E[latency] = Σ P(reaching tier k) × latency_k`. A fast cheap tier that solves 80% of cases in 3 s and escalates the rest to a 20 s tier has `E[latency] = 3 + 0.2 × 20 = 7 s`, while going straight to the big model costs 20 s every time. Cascades often win on **both** axes, as long as the first tier's verification is fast.

---


# Chapter 3. CapEx versus OpEx: trained SLMs, open models and frontier APIs

This chapter answers the interviewer's sharpest question: *"Training is a one-time cost, but agents cost money at every step. Why use agents and not an SLM?"* The honest answer has two halves. First, "one-time" is wrong. Second, "every step" is right, which is why you reduce steps and tokens instead of ignoring them. Let's do the arithmetic.

## 3.1 Taxi, ride-share, lease, buy

> **Analogy: getting around a city.** A frontier API is a **taxi**: no upfront cost, pay per ride, always available, expensive per kilometre. A serverless open-weight endpoint is a **ride-share subscription**: cheaper per ride, still no garage. A dedicated GPU endpoint is a **leased car**: fixed monthly payment whether you drive or not, cheap per kilometre if you drive a lot. Your own cluster is **buying the car, hiring a driver and renting a garage**: lowest cost per kilometre at huge volume, highest fixed cost, and you fix the flat tyres. Nobody asks "is buying a car cheaper than taxis?" without asking how many kilometres per month.

## 3.2 The cost model

Let `v_api` be the cost per request through an API, and `v_slm` the **marginal** compute cost per request when you self-host. Self-hosting also has fixed monthly costs: `F` (data, training, evaluation, set-up) amortised over `m` months, `I` (reserved GPUs), and `P` (people: on-call, retraining, maintenance). Self-hosting is cheaper when

```
v_api · N  >  v_slm · N + F/m + I + P
              ⇒   N* = ( F/m + I + P ) / ( v_api − v_slm )        requests per month
```

`N*` is the **break-even volume**. Below it, the API wins. Above it, self-hosting wins, as long as the self-hosted model's quality is good enough and your fixed costs don't step up (more GPUs) as volume grows.

## 3.3 What a self-hosted token actually costs

```
cost per million tokens = GPU $/hour ÷ (tokens/second × 3600) × 1,000,000 ÷ utilisation
```

Utilisation is the catch. Traffic isn't flat: if peak traffic is `r` times the daily average and you must size for peak, average utilisation is about `1/r`.

| Peak-to-average ratio `r` | Average utilisation | Effective cost multiplier |
|---|---|---|
| 1.5 | 67% | 1.5× |
| 3 | 33% | 3× |
| 5 | 20% | 5× |

You must also keep at least **two replicas** for availability, so tiny workloads pay for two GPUs 24 hours a day.

> **Tips to raise utilisation.** (1) Autoscale on queue depth and KV-cache pressure. (2) Fill the overnight valley with **batch** jobs (evaluations, backfills, embeddings). (3) Share one GPU between several fine-tunes with multi-LoRA (Book 2, Chapter 5). (4) Use spot or preemptible GPUs for the batch share. (5) Scale to zero for rarely used models, accepting a cold start of tens of seconds to minutes.

## 3.4 Worked example: replacing the context-compaction step

A Lovable-style builder summarises long agent histories before continuing ("compaction"). Volume: 3 million calls per day, each with 8,000 input and 400 output tokens.

**Per-call cost on each option** (prices from Section 0):

```
Claude Sonnet 5.5:  8,000 × $2/M + 400 × $10/M     = $0.0160 + $0.0040 = $0.0200
Claude Haiku 5.5:   8,000 × $0.10/M + 400 × $0.50/M = $0.0008 + $0.0002 = $0.0010

Self-hosted fine-tuned 8B in FP8 on one H100 ($2.82/h, neocloud index):
  prefill: 2 × 8e9 × 8,000 = 1.28e14 FLOPs at ~990 TFLOPS effective FP8  ≈ 0.129 GPU-seconds
  decode:  400 tokens at ~7,700 tokens/s aggregate (Book 3 estimate)     ≈ 0.052 GPU-seconds
  total ≈ 0.181 GPU-seconds  →  0.181 × $2.82/3600 = $0.000142 per call at 100% utilisation
```

**Daily and monthly at 3M calls/day:**

| Option | Daily | Monthly |
|---|---|---|
| Sonnet 5.5 | $60,000 | $1.8M |
| Haiku 5.5 | $3,000 | $90K |
| Self-hosted 8B | GPU need: `3M × 0.181 = 543,000 GPU-s/day` = 6.3 GPUs at 100%, so about 14 GPUs at ~45% utilisation with headroom and HA: `14 × $2.82 × 24 = $947/day` | ~$28K GPUs + ~$5K people + ~$2.5K amortised training = **~$36K** |

At this volume the self-hosted SLM is **98% cheaper than a Sonnet-class model and about 60% cheaper than a Haiku-class model**.

**Now find the break-even** with fixed costs `F/m = $2.5K` (a $30K one-off for data, training and evaluation, amortised over 12 months), `P = $5K` (a quarter of an engineer), and `I = $4.1K` (two H100s for HA, `2 × $2.82 × 730 h`), so `F/m + I + P = $11.6K` per month. Two GPUs handle about `2 × 86,400 × 0.5 / 0.181 ≈ 477,000` calls/day at 50% utilisation.

```
vs Sonnet 5.5:  N* = 11,600 / ($0.0200 − $0.000142) ≈ 584,000 calls/month ≈ 19,000 per day
vs Haiku 5.5:   N* = 11,600 / ($0.0010 − $0.000142) ≈ 13.5M  calls/month ≈ 450,000 per day
```

> **The insight that surprises people.** Cheap hosted small models have moved the goalposts. If your baseline is a Sonnet-class model, a trained SLM pays for itself at about 19,000 calls a day. If your baseline is already Haiku-class at $0.10 per million input tokens, you need roughly **450,000 calls a day** before the extra engineering pays off, unless you need something the API can't give you. *Always compare against the cheapest API model that meets your quality bar, not against the model you started with.*

## 3.5 "Training is one-time." Is it?

| Claim | Reality |
|---|---|
| "Training is a one-time cost" | It recurs: **data refresh** when your product, tools and prompts change; **re-evaluation** on every base-model upgrade; **retraining** when quality drifts; **new base models** that make last year's fine-tune obsolete; **on-call** for the endpoint. Budget a quarter to half an engineer per production SLM, plus GPU hours for retraining every few weeks or months. |
| "A fine-tuned SLM is cheaper than the API forever" | Only until the API price falls or a new small model arrives. API prices for small models fell by an order of magnitude in two years, so you're chasing a moving target. Check the comparison every quarter. |
| "A trained SLM matches the frontier" | On the **narrow, verifiable** slice it was trained on, often yes. On the tail of unusual inputs, no. You still need an escalation path, which means you still pay for the big model on the hard cases. |
| "Agents cost money at every step" | **True**, and it's the real argument. The fix is fewer steps, shorter contexts, caching and cheaper models for routine steps (Chapters 1, 2 and 4), not abandoning agents. |
| "SLMs have no per-call cost" | They have a marginal compute cost and, more importantly, **idle cost**: GPUs you pay for at 3 a.m. |

**Reasons an SLM wins even at lower volume:**

1. **Data can't leave your network** (regulated, defence, health).
2. **Latency:** a small local model answers in tens of milliseconds, versus hundreds for a remote frontier call. For inline completions or tool routing, that's the product.
3. **Offline or edge** operation.
4. **Behaviour you can't get from an API:** a specific output format, house style, or a skill learned from your logs.
5. **Predictable cost:** a fixed GPU bill instead of a usage-based one that scales with success.

**Reasons the API wins:** low volume; fast-changing requirements; tasks needing frontier reasoning; a small team that shouldn't be running GPUs; and the need to keep pace with new models without retraining.

> **Debate: "Why agents and not an SLM?"** The best answer isn't either/or. *Agents are an architecture (a loop with tools and state). SLMs and LLMs are components you can plug into it.* The question is which model should run **each step**. Planning and recovery from surprises need frontier-level reasoning, and they're a small share of calls. Classification, extraction, compaction, applying edits and commit messages are narrow, frequent and verifiable, so move those to cheap models, ideally SLMs once volume justifies it. So: **a frontier-led agent, with SLMs doing the high-volume routine steps behind a router with escalation.** That is also what Lovable describes: its own post-trained models handle routing, summarising and commit messages, while a control plane assigns other parts of a build to different models.

## 3.6 The decision pipeline (what to do in practice)

```
1. START ON APIs. Ship with a frontier or mid-tier model. Measure quality. Log every call (inputs, outputs, tool calls, outcome).
2. PROFILE the bill: tokens by step. Find steps that are high-volume, narrow and verifiable.
3. CHEAPEN FIRST: try prompt trimming, caching, a Haiku-class model for that step. Often this is enough.
4. EVAL before training: build a held-out test set and a verifier for the step.
5. DECIDE with N*: compute break-even against the cheapest API that meets the bar. Include people and retraining.
6. DISTILL / FINE-TUNE an SLM on logged, verified outputs (Book 2). Evaluate against the API baseline on the hard slice too.
7. DEPLOY behind a router: shadow → canary → ramp, with escalation to the API on low confidence or failed verification.
8. RE-CHECK every quarter: new base models, new API prices, drift.
```

This mirrors NVIDIA's "LLM-to-SLM conversion" outline in "Small Language Models are the Future of Agentic AI": log calls, curate, cluster tasks, select models, fine-tune, iterate. Note that **step 1 produces the training data for step 6**. Starting with APIs isn't a detour. It's how you get the dataset.

## 3.7 The deployment tiers

| Tier | You pay for | Fixed cost | Ops burden | Control | Typical sweet spot |
|---|---|---|---|---|---|
| **Closed API** (Anthropic, OpenAI, Google) | Tokens | None | Almost none | Low (no weights; limited fine-tuning) | Prototyping, low volume, frontier needs |
| **Serverless open-weight** (inference providers) | Tokens, usually cheaper | None | Low | Medium (choose model; sometimes host your LoRA) | Medium volume, open models, easy switching |
| **Dedicated endpoint** (provider-managed GPUs) | GPU hours | Yes, per replica | Low to medium | High (custom fine-tunes, config) | Steady volume, custom model, no cluster team |
| **Self-managed GPUs on cloud** | GPU hours plus engineers | Yes | High | Full | Large steady volume, strict data rules |
| **Own cluster / colocation** | Capital, power, staff | Very high | Very high | Full | Hyperscale only |

## 3.8 Reserved versus on-demand GPUs

A reservation is a bet on utilisation. If reserved costs `R` per hour and on-demand costs `D`, reserving wins when your average utilisation `u` satisfies

```
u > R / D
```

For example, reserved at $2.20 versus on-demand at $3.50: break-even utilisation `u* = 0.63`. If you can't keep GPUs busy 63% of the time, don't reserve all of them. A common pattern is to **reserve for the baseline** (the load that's always there) and **burst on demand or spot** for peaks. Remember the 2026 trend: rates have risen, so older "prices always fall" assumptions are risky.

## 3.9 The hidden-cost checklist

- Evaluation compute and human review (often 20–40% of a fine-tuning project).
- Engineer time to maintain the serving stack and on-call.
- Idle and standby GPUs (HA needs at least two replicas).
- Data pipelines, labelling and PII handling.
- Networking and egress, storage for checkpoints and KV tiers.
- Retraining and the regression tests around it.
- Security reviews and compliance for the new surface.
- Migration cost when a better base model arrives.

---

# Chapter 4. Caching and routing as economic levers

Book 3, Chapter 4 explained *how* caches work inside engines. This chapter prices them and shows how to route traffic.

## 4.1 Provider prompt caching: the break-even

Cache a prefix of `P` tokens. A write costs `w × P`, a read costs `ρ × P` (Anthropic: `w = 1.25` for the 5-minute cache, `ρ = 0.1`, or `0.05` on the newest Sonnet and Opus). Used `n` times within its lifetime:

```
with cache:    w + ρ·(n − 1)         (in units of P × base price)
without:       n
wins when      n > (w − ρ) / (1 − ρ)       →    ρ = 0.1:  n > 1.28      ρ = 0.05:  n > 1.26
```

It pays from the **second use** within the lifetime. OpenAI caches automatically with no write premium, so it never loses.

**Choosing the lifetime.** Every hit refreshes the 5-minute timer at no extra charge. If your users pause longer than five minutes between steps, the cache expires and you pay another write. Compare for a prefix used 7 times in an hour with 8-minute gaps:

```
5-minute cache: every use misses (gap > 5 min) → 7 × 1.25 = 8.75 P
1-hour cache:   one write at 2× then six reads   → 2 + 6 × 0.1 = 2.6 P         ← 70% cheaper
```

> **Tip: the "cache keep-alive".** For a long-running agent with idle gaps, a cheap 1-token call every 4 minutes can keep a 5-minute cache alive, but compare it with simply paying for the 1-hour tier.

**Prompt layout for hits.** Most stable first, most volatile last: `[system prompt][tool definitions][design system and component index][project summary][conversation history][latest message]`. No timestamps, user names or request IDs near the top. Serialise JSON with a stable key order. Keep tool lists fixed (mask instead of removing). Put the volatile part last.

## 4.2 Semantic caching: when it pays and when it's dangerous

A semantic cache embeds the request, searches for a near-duplicate earlier request (cosine similarity above a threshold `τ`), and returns the stored answer. Let `h` be the hit rate, `c_LLM` the cost of a normal call, `c_lookup` the embedding plus search cost, `f` the fraction of hits that are **wrong** (similar but not equivalent), and `L` the loss when a wrong answer is served. Per request:

```
net savings = h · c_LLM − c_lookup − h · f · L
effective latency = h · L_cache + (1 − h) · L_LLM
```

**Worked example.** `c_LLM = $0.02`, `c_lookup = $0.0001`, `h = 0.30`:

```
savings before wrong answers = 0.30 × 0.02 − 0.0001 = $0.0059 per request (30%)
if 1% of hits are wrong and each wrong answer costs $2 (a support ticket):
   h · f · L = 0.30 × 0.01 × 2 = $0.0060     → savings wiped out
break-even wrong-hit rate  f* = (c_LLM − c_lookup/h) / L = (0.02 − 0.000333) / 2 ≈ 0.98%
```

A semantic cache must be right more than 99% of the time at that loss to be worth having. Raise `τ` and `h` falls and precision rises. **Where it works:** FAQ and documentation Q&A, repeated analytic questions, where answers are stable and wrong answers are cheap. **Where it's dangerous:** personalised answers, anything with account data, tool or action flows, and code generation ("cancel my order" and "cancel my subscription" are neighbours in embedding space). **Always** scope the cache by tenant, permissions, language and corpus version, and invalidate on document changes. For agents, prefer **exact** caching of deterministic tool results (a repeated file read or search) over semantic caching of model answers.

## 4.3 Component, template and skill registries

These cache **work**, not tokens. A tested React component costs the model about 3,000 output tokens to write and about 100 to import.

```
write from scratch:  3,000 output tokens × $10/M (Sonnet 5.5) = $0.030 and ~50 s at 60 tokens/s
import from registry:  100 tokens × $10/M = $0.001 and ~2 s
saving per use ≈ $0.029 and ~48 s, plus fewer bugs because the component was tested once

1M builds/month × 4 registry components per build ≈ 4M uses × $0.029 ≈ $116K per month saved
```

The registry costs engineering time to build and keep current, and it makes apps look alike unless components are themeable. **Quality and speed matter more than the dollars here**: a registry component has been reviewed once, which is how you stop every generated app from reinventing (and mis-implementing) authentication or payments. Book 6 shows the retrieval design.

## 4.4 Routers: five designs

| Design | How it decides | Strength | Weakness |
|---|---|---|---|
| **Rules** | Task type, size, keywords, user tier | Free, predictable | Brittle on new cases |
| **Classifier router** | A small model or embedding classifier predicts difficulty or the best model | Cheap (milliseconds), improvable with logs | Needs labelled outcomes; can misjudge |
| **LLM router** | A small LLM reads the request and chooses | Flexible | Adds latency and cost per request |
| **Cascade with verifier** | Try cheap first, check the result, escalate on failure | Directly measures success | Adds latency on escalated cases; needs a verifier |
| **Learned bandit** | Explore models, learn which wins for each context (Thompson sampling, UCB) | Adapts to drift | Needs traffic and careful guard rails (Book 6) |

Published work such as FrugalGPT (cascades) and RouteLLM (learned routers) reports large cost reductions at near-frontier quality on benchmark tasks. Treat those as proof of the idea, not as numbers you'll get on your traffic.

### The expected cost of a router

Suppose 60% of tasks are easy, 40% hard. A cheap model costs `$0.01` and solves easy tasks; a strong model costs `$0.05` and solves everything. Sending a hard task to the cheap model fails (cost `$0.01`) and escalates (`$0.05`), so `$0.06`. The router costs `$0.0003` per request and is 90% accurate on each class:

```
easy tasks: 0.9 × $0.01  + 0.1 × $0.05  = $0.014
hard tasks: 0.9 × $0.05  + 0.1 × $0.06  = $0.051
E[cost] = 0.6 × 0.014 + 0.4 × 0.051 + 0.0003 = 0.0084 + 0.0204 + 0.0003 = $0.0291
always-strong: $0.050      perfect router: 0.6 × 0.01 + 0.4 × 0.05 = $0.026
```

A 90%-accurate router captures 87% of the possible saving (`(0.050 − 0.0291) / (0.050 − 0.026)`). **The router must cost far less than the saving, and you must measure quality on each routed slice**, not on the average.

> **Trap: judging the router by its overall quality.** Overall quality can stay flat while the hard slice quietly degrades, because hard tasks are a minority. Always report quality per slice and the escalation rate.

## 4.5 Routing across providers: Lovable's load balancer

At peak, Lovable processes over a billion tokens a minute across several providers (Anthropic, Vertex, Bedrock). A plain ranked fallback list is bad for caching, because when the first choice rate-limits some requests, the same project's consecutive calls scatter across providers and each miss re-processes the whole context. And providers' rate limits are mostly in **non-cached tokens**, so cache misses burn capacity.

Their design, in short ([Lovable, "Routing Billions of Tokens per Minute"](https://lovable.dev/blog/routing-billions-of-tokens-per-minute)):

1. Build **several fallback chains** with different providers first, sampled in proportion to weights; assign a project one chain for a few minutes (**affinity**), so its calls hit the same cache.
2. Every 30 seconds compute a score per provider `successes − 200 × errors + 1` and let a **PID controller** adjust that provider's availability so the score stays near zero (about a 0.5% error target). The `+1` bias keeps probing a provider that has been abandoned.
3. Convert availabilities to weights in preferred order: the first provider's weight is its availability, the second's is `min(availability, 1 − weight₁)`, and so on.

**Lesson:** at scale, load balancing, caching and quality are one problem. Spreading load evenly maximises capacity use and destroys cache hits.

## 4.6 The cost of switching models mid-task

Moving to another model means a cold cache. The new model must read the whole context at the write price. With 60,000 tokens of context on Sonnet 5.5:

```
switch: 60,000 × 1.25 × $2/M = $0.15 one time      stay (cached reads): 60,000 × 0.1 × $2/M = $0.012
```

So a switch costs about $0.14 extra, and may also lose details if history is compressed. It's worth it only if the new model avoids a failure or saves more than that. Lovable says exactly this: a model might be better in isolation and still be the wrong choice for the build in front of it, because the switch loses context and repeats work. Switch at **boundaries** (a new task, a new file), and when recovering from a failure change **the thing that failed** (context, plan, tool or model), not always the model.

## 4.7 Batch, flex and offline work

Anything that can wait should use the **Batch** tier (50% off at Anthropic and OpenAI, results within hours): evaluation runs, nightly summarisation, backfills, embeddings, synthetic data. Evaluations alone can be a large bill: 600 test cases × 3 repeats × a $0.02 generation plus a $0.006 judge ≈ $47 per run at normal prices, or $23 with Batch.

## 4.8 The output-token diet

Output tokens cost 5× input and are generated slowly, so they deserve the most attention once you've cached the input:

- **Edit, don't rewrite:** a frontier model writes a 200-token lazy edit and a small apply model expands it to the full file (Book 3, Chapter 6).
- **Structured outputs** with short field names; no filler text.
- **Cap `max_tokens`** per step and stop on sentinel strings.
- **Set reasoning effort per step.** Thinking tokens are billed as output. Use low effort for routing and extraction.
- **Stream** to hide latency but don't let the model ramble.

---

# Chapter 5. FinOps for AI products: metering, budgets, margins and GPU contracts

## 5.1 Meter everything, once

Every model call goes through one gateway or client that writes a record. Without it you can't answer "why did the bill double?".

```
call_id, trace_id, timestamp
tenant_id, user_id (hashed), feature, step_name, environment
provider, model, model_version, prompt_version, router_decision
input_tokens, cached_read_tokens, cache_write_tokens, output_tokens, reasoning_tokens
latency_ms, ttft_ms, finish_reason, retries, status
cost_usd (computed from a versioned price table), outcome (success / failed / escalated), cache_hit
```

Compute `cost_usd` from a **versioned price table** so history stays correct when prices change. Keep prompts and outputs in a separate, access-controlled store, not in the metrics table.

## 5.2 The unit economics ladder

| Metric | Formula | Use |
|---|---|---|
| Cost per call | tokens × prices | Debugging |
| Cost per task / per build | sum of calls in a task | Product design |
| **Cost per successful outcome** | total spend ÷ successes | The number that matters (Chapter 2) |
| Cost per active user per month | sum over the user's tasks | Pricing |
| Gross margin on model cost | `1 − cost per user ÷ revenue per user` | Business health |
| Contribution margin | margin after infrastructure, support, payment fees | The real margin |

## 5.3 The heavy-user tail

Usage is never evenly spread. A typical AI product sees a long-tail distribution, where the average hides the problem. Illustrative monthly model cost per user:

| Percentile | Cost per user | Reading |
|---|---|---|
| p50 | $3 | Half of users cost under $3 |
| p90 | $18 | |
| p99 | $95 | One user in a hundred costs 30× the median |
| mean | about $8 | Dominated by the tail |

With a $20 plan and an $8 mean cost, the product looks healthy (60% margin), but **the top 5% of users generate roughly 40% of the cost and many of them lose money**. Responses, from gentle to firm: (1) make heavy tasks cheaper (caching, routing, pruning), (2) soft limits that route over-limit usage to a cheaper model, (3) usage-based credits or tiers, (4) hard caps with a clear message.

> **Tip: look at p50, p90 and p99, per plan, not the mean.** Review margin by customer cohort monthly.

## 5.4 Pricing models

| Model | How it works | Pro | Con |
|---|---|---|---|
| **Flat seat** | $X per user per month | Simple, predictable | Heavy users destroy margin |
| **Usage-based** | Pay per token, task or build | Margin protected | Bill shock, harder to sell |
| **Credits** | Plan includes N credits; extra credits purchased | Protects margin, familiar | Credit-to-cost mapping must be tuned |
| **Hybrid** | Seat + usage allowance + overage | Balanced | More complex |
| **Outcome-based** | Pay per resolved ticket or deployed app | Aligns with value | You carry the failure cost (Chapter 2) |

Credit systems work best when the credit price reflects **real cost differences**: a simple edit costs 1 credit, a full new app 10, because the underlying token cost really differs.

## 5.5 Budgets and guard rails

| Level | Control | Example |
|---|---|---|
| Per call | `max_tokens`, stop sequences, reasoning effort | Cap output at 4,000 tokens |
| Per run | Max steps, tool calls, wall-clock, dollars | 40 steps, 20 tool calls, 5 minutes, $1.50 |
| Per user per day | Rate and token limits | 200 runs |
| Per tenant per month | Budget with 80% alert, soft and hard stop | $2,000 |
| Global | Kill switch and per-provider spend alarms | Disable a feature in one click |

**Reserve and settle** (avoids overshooting under concurrency): before a call, reserve the worst-case cost (input tokens plus `max_tokens` × output price) against the tenant's budget atomically; after the call, settle with actual usage and release the rest; run a sweeper that releases reservations of crashed calls.

**Anomaly alerts worth having:** cost per task up more than 30% week on week; **cache hit rate** down more than 10 points; share of traffic on the most expensive model up; average steps per run up; a single user or API key above 10× its usual spend; retries and error rates up.

## 5.6 Forecasting

`monthly cost = users × tasks per user × cost per task`. Forecast each factor separately and run scenarios: usage +30%, a model price cut of 50%, cache hit rate falling from 85% to 60%, a new feature that doubles average steps. Include the 2026 lesson that **GPU rental prices rose** while API prices for small models fell, so don't extrapolate a single direction.

## 5.7 GPU contracts

- **On-demand:** flexibility, highest price.
- **Reserved or committed:** 20–40% cheaper, pays only if utilisation exceeds `R/D` (Chapter 3.8).
- **Spot or preemptible:** cheapest, can be taken away. Use for batch jobs, evaluations, and anything that can checkpoint.
- **Pattern:** reserve for the 24-hour baseline, burst on demand for peaks, spot for batch.
- **Capacity planning:** size for p95 traffic, not the average, then use queueing and degradation (a cheaper model, shorter context) for the rare spikes.

## 5.8 Showback and chargeback

Tag every call with team, product and environment. Give each team its own **virtual key and budget** at the gateway. Send a monthly showback report (cost by team, feature and model, plus cost per outcome). Move to chargeback once teams trust the numbers. Allocate shared costs (vector database, gateway, evaluation) proportionally or as a platform fee.

---

# Chapter 6. Case study: the unit economics of a Lovable-style build

A "build" is one user request that turns into working changes in a project: from "add Stripe checkout" to a verified, previewable app update. We compare three designs on one illustrative task of 25 model calls (the numbers are plausible, not measured from Lovable).

## 6.1 Design A: one frontier model, no tricks

Claude Opus 5.5 ($4 / $20). Starting context `P₀ = 20,000`, each step adds `δ = 3,000`, each call outputs 500 tokens, 25 calls:

```
input  = 25 × 20,000 + 3,000 × 300 = 500,000 + 900,000 = 1,400,000 tokens
output = 25 × 500 = 12,500 tokens
cost   = 1.4M × $4/M + 12,500 × $20/M = $5.60 + $0.25 = $5.85 per build
```

## 6.2 Design B: same model, prefix caching only

Writes 92,000 tokens (the first 20,000 plus 24 × 3,000), reads 1,308,000 (cold first call, then all reads):

```
cost = 92,000 × $5/M (1.25×) + 1,308,000 × $0.40/M (0.1×) + $0.25 = $0.46 + $0.52 + $0.25 = $1.23 per build
```

## 6.3 Design C: the architect's pipeline

Each stage uses the cheapest model that passes its eval, with pruned context and lazy edits.

| Stage | Model | Calls and tokens | Cost |
|---|---|---|---|
| Intent and complexity router | Self-hosted 3B SLM | 1 × (2,000 in, 50 out) | $0.0002 |
| Planner (structured plan from the registry index) | Opus 5.5, cached prefix | 1 × (20,000 read, 2,000 written, 1,500 out) | `20,000 × $0.40/M + 2,000 × $5/M + 1,500 × $20/M` = **$0.048** |
| Code generation (lazy edits, pruned tool results `δ = 2,500`) | Sonnet 5.5 ($2/$10), cached | 8 calls: input `8 × 20,000 + 2,500 × 28 = 230,000` (18,500 written, 211,500 read), 5,600 out | `18,500 × $2.5/M + 211,500 × $0.2/M + 5,600 × $10/M` = **$0.145** |
| Apply edit to full file | Self-hosted fine-tuned 7B + speculative edits | 8 × (3,000 in, 2,000 out) | ~$0.004 |
| Verify and fix loop (build errors, trimmed to the failing lines) | Sonnet 5.5, mostly cached | 3 calls × (20,000 read, 5,000 written, 600 out) | `3 × [20,000 × $0.2/M + 5,000 × $2.5/M + 600 × $10/M]` = **$0.068** |
| Summary and commit message | Self-hosted SLM | 2 calls | ~$0.0005 |
| **Total** | | | **≈ $0.265 per build** |

**Comparison:**

| Design | Cost per build | vs A |
|---|---|---|
| A. One frontier model, uncached | $5.85 | baseline |
| B. Same, cached | $1.23 | −79% |
| C. Pipeline of right-sized models | **$0.27** | **−95%** |

Not included: sandbox compute (a warm microVM for a couple of minutes, on the order of $0.02), storage, hosting and the self-hosted GPU fixed costs. Add them for a true margin.

## 6.4 Turning it into a business

Suppose a $25 per month plan and 40 builds per user per month:

```
Design B: 40 × $1.23 = $49.2 per user → loses money on model cost alone
Design C: 40 × $0.27 = $10.6 per user → 58% gross margin on model cost, before infrastructure
```

The same product is unprofitable or healthy depending on the architecture. A heavy user at 200 builds costs $53 under C, which is why credits or caps still matter.

## 6.5 What each stage contributes to the saving

1. **Caching:** −79% (A to B). By far the biggest single lever for agents.
2. **Right-sizing models per step** and pruning: the next ~78% (B to C).
3. **Lazy edits plus a fast apply model:** cuts the frontier model's output tokens by about 5×, and lets the user see results in seconds, since the apply model can stream at 1,000+ tokens/s (Book 3, Chapter 6).
4. **Registry components:** fewer tokens *and* fewer bugs (Chapter 4.3).
5. **Verification before escalation:** keeps cheap models safe (Chapter 2).

---

# Chapter 7. Tips, tricks, debates and anti-patterns

## 7.1 Twenty tips and tricks

1. **Log tokens by source** (system, tools, history, tool results). Fix the top two sources first.
2. **Measure cache hit rate daily.** It is the best early-warning metric for agent cost.
3. **Put anything that changes at the end of the prompt.** Timestamps and user names are cache killers.
4. **Keep context append-only**; clear or compact in batches at boundaries.
5. **Load tool schemas on demand** once you have more than ~15 tools.
6. **Cap steps, tokens, dollars and time per run**, always.
7. **Verify automatically** after every step that can be verified (compile, parse, test).
8. **Cascade on verified failure; retry only on random failure.**
9. **Compare self-hosting against the cheapest API that meets quality**, not the one you started with.
10. **Re-run the break-even calculation quarterly.** Prices move.
11. **Use Batch for anything that can wait** (evals, backfills, embeddings).
12. **Set reasoning effort per step**; thinking is billed as output.
13. **Prefer edits to rewrites**: diff or lazy-edit formats cut output tokens 5–10×.
14. **Route by slice, evaluate by slice**: overall averages hide regressions.
15. **Don't switch models mid-task without a reason** (cold cache, lost context).
16. **Shadow before you route**: run the new model on live traffic invisibly and compare.
17. **Track cost per successful outcome**, not cost per call.
18. **Keep prompts and model names in config**, so a model swap is a deploy, not a rewrite.
19. **Budget the evaluations.** They can be 10–20% of your model spend.
20. **Write down your assumptions with dates** next to every price and benchmark.

## 7.2 Debates, with both sides

**Agents versus workflows.**
*For agents:* handle open-ended tasks, recover from surprises, less hand-built logic. *For workflows:* 5–20× cheaper, faster, testable, predictable. *How to decide:* if you can draw the flowchart in advance, build a workflow. Use an agent for the steps where the path depends on what is found, with budgets and verification.

**Train an SLM versus use a cheap API.**
*For the SLM:* privacy, latency, control, large steady volume. *For the API:* no ops, always improving, tiny fixed cost. *How to decide:* compute `N*` against the cheapest adequate API (Chapter 3), and include people and retraining.

**Semantic caching versus exact caching.**
*For semantic:* higher hit rates. *Against:* wrong answers cost more than the savings unless precision is above ~99%. *How to decide:* semantic for stable FAQ-like traffic with cheap errors, exact for deterministic tool outputs, neither for personalised or action-taking flows.

**Router versus cascade.**
*Router:* decides before spending, adds a prediction error. *Cascade:* tries then verifies, adds latency on the hard cases. *Rule:* use a cascade when you have a good verifier and can tolerate extra latency on the tail, a router when you can predict difficulty cheaply, and both together at scale.

**Reserved versus on-demand GPUs.**
*Reserved:* cheaper if busy. *On-demand:* flexible. *Rule:* reserve the baseline (utilisation above `R/D`), burst the rest.

## 7.3 Anti-patterns

- Choosing a model by price per million tokens instead of cost per success.
- Sending the full history, every tool schema and every build log on every call.
- Caching a prefix that changes every call (paying the write premium forever).
- A cascade with no verifier, or with a verifier that is itself an unverified LLM.
- Comparing a self-hosted SLM against a frontier model when a Haiku-class model would do.
- Reserving GPUs for a peak you hit one hour a day.
- No per-run budget, so one looping agent costs more than the day's revenue.
- Pricing flat while a tail of users costs 10× the plan.
- Forgetting that evaluations, retries and failed runs are real spend.

---

# Chapter 8. Drills and interview questions

## 8.1 Reasoning drills (do these with a pen)

**D1. A 12-step agent has `P₀ = 15,000`, `δ = 3,200`, output 400 per step. How many input tokens, and what's the cost on Sonnet 5.5 ($2 / $10) with no cache?**
*Answer.* Input = `12 × 15,000 + 3,200 × (12 × 11 / 2 = 66) = 180,000 + 211,200 = 391,200`. Output = 4,800. Cost = `391,200 × $2/M + 4,800 × $10/M = $0.782 + $0.048 = $0.830`.

**D2. With prefix caching (reads at 0.1×, writes at 1.25×, first call reads 14,000 and writes 1,000), what's the cost?**
*Answer.* Writes = `1,000 + 11 × 3,200 = 36,200`. Reads = `391,200 − 36,200 = 355,000`. Cost = `355,000 × $0.20/M + 36,200 × $2.50/M + $0.048 = $0.071 + $0.0905 + $0.048 = $0.2095`, which is 75% below $0.83.

**D3. Cheap model: $0.01, 65% success. Strong model: $0.08, 92%. Cascade = cheap once, then strong once, then a $4 human fix. Expected cost?**
*Answer.* `E = 0.01 + 0.35 × (0.08 + 0.08 × 4) = 0.01 + 0.35 × 0.40 = $0.15`. Strong-only with a human fallback: `0.08 + 0.08 × 4 = $0.40`. The cascade is 62% cheaper.

**D4. A semantic cache has hit rate 25%, `c_LLM = $0.03`, lookup `$0.0002`. Wrong hits cost $1.50 each. What wrong-hit rate wipes out the savings?**
*Answer.* `f* = (0.03 − 0.0002/0.25) / 1.50 = (0.03 − 0.0008)/1.5 = 0.0195`, about 1.9%.

**D5. Reserved H100 at $2.10/h versus on-demand $3.20/h. Break-even utilisation?**
*Answer.* `2.10 / 3.20 = 0.66`. Below 66% average utilisation, on-demand is cheaper.

**D6. Self-hosted marginal cost $0.0002 per call, API $0.004, fixed monthly cost $9,000. Break-even calls per month?**
*Answer.* `N* = 9,000 / (0.004 − 0.0002) = 2.37M` calls per month, about 79,000 per day.

**D7. A 10-step chain has 97% per-step success. End-to-end?**
*Answer.* `0.97¹⁰ = 0.737`. Adding verified repair per step is how production agents avoid this.

## 8.2 Interview questions

**Q1. Why would you use agents and not just a trained SLM? Training is a one-time cost, and agents cost money every step.**
Two corrections and an answer. "One-time" isn't true: training recurs through data refresh, evaluation, retraining when the product or base models change, on-call, and idle GPUs, which I'd model as a quarter to half an engineer plus GPU hours per production SLM. And "agents cost per step" is true, which is why I reduce steps and tokens (workflows for predictable parts, prefix caching, pruning, lazy edits), not why I avoid agents. The architecture I'd propose is a frontier-led agent for planning and recovery with SLMs doing the narrow, high-volume, verifiable steps (routing, compaction, applying edits, commit messages) behind a router that escalates on failure. I'd start on APIs to collect logs, find the high-volume steps, check `N*` against the cheapest adequate API, and only then distil. At 3M compaction calls a day, a trained 8B is about 98% cheaper than Sonnet-class and 60% cheaper than Haiku-class. At about 20K calls a day it only breaks even against Sonnet-class and loses to Haiku-class, so I'd not train it.

**Q2. Your app gets 1 million queries a day. How do you optimise cost?**
Measure first: tokens and cost by step, by source and by user. Then, in order of typical payoff: do less (rules and workflows instead of agent loops; cap steps), send less (prune tool results, lazy tool schemas, summarise history, rerank retrieved passages), cache (prefix caching with a stable, append-only prompt, exact caches for tool results, semantic cache only for FAQ-like traffic), right-size models (a router and a cascade with verification), use Batch for offline work, shorten outputs (edits instead of rewrites, structured outputs, reasoning effort), and only then consider self-hosting an SLM for high-volume narrow steps. Track cost per successful outcome and cache hit rate, set per-run budgets, and review p90 and p99 users.

**Q3. Estimate the cost of one build in a Lovable-style product.**
State assumptions: 25 model calls, 20K starting context, 3K added per step, 500 output tokens per call. On one frontier model without caching that's 1.4M input tokens and 12.5K output, about $5.85 at Opus 5.5 prices; with prefix caching about $1.23. With a pipeline (SLM router, one frontier planning call, a mid-tier code model writing lazy edits, a self-hosted apply model, a mid-tier fix loop), about $0.27. I'd say clearly that these are illustrative and that I'd replace them with measured traces in the first week.

**Q4. When does a semantic cache hurt you?**
When wrong hits cost more than hits save. Net savings per request are `h · c_LLM − c_lookup − h · f · L`. At a 30% hit rate, $0.02 calls and $2 losses, a wrong-hit rate above about 1% erases the benefit. I'd use it only for stable FAQ-like traffic, scope it by tenant, permissions and corpus version, and measure the wrong-hit rate by sampling.

**Q5. How do you decide between routing and a cascade?**
A router predicts difficulty before spending, so it's fast but its mistakes are silent. A cascade tries a cheap model, verifies, and escalates, so it's measured but slower on hard cases. If I have an automatic verifier (tests, type check, schema, execution) I'd use a cascade with at most two tries per tier. If difficulty is predictable from cheap features (task type, size), I'd add a router in front to skip tiers that rarely succeed. I'd evaluate both per slice and report the escalation rate.

**Q6. A CTO says "SLMs are always cheaper". Respond.**
Per token on a busy GPU, yes. Per task for your organisation, only above a break-even volume, after you add people, retraining, idle GPUs and the quality gap on the tail. Haiku-class APIs at about $0.10 per million input tokens moved the break-even from tens of thousands to hundreds of thousands of calls a day for a typical step. I'd show the `N*` calculation with their real numbers and propose a pilot on one high-volume step.

**Q7. How would you stop one runaway agent from costing thousands of dollars?**
Per-run limits on steps, tool calls, wall-clock time and dollars, enforced in the orchestrator, not in the prompt; duplicate-call detection; reserve-and-settle budgets per tenant; alerts on cost per run and per-user spend; and a kill switch per feature. I'd also log the runs that hit limits and use them as test cases.

**Q8. Prompt caching on Anthropic costs 1.25× to write. When is it worth it?**
From the second use inside the cache lifetime: `1.25 + 0.1(n − 1) < n` gives `n > 1.28`. The risk is a low hit rate, for example a changing prefix or users who pause longer than five minutes; in that case use the one-hour cache (2× write, pays from the third use) or fix the prefix. I'd watch cached-token share per route.

**Q9. How do you price an AI product with a long-tail usage distribution?**
Measure cost per user at p50, p90 and p99, then make heavy usage cheaper (caching, routing), add credits or tiers that map to real cost, soft-limit to a cheaper model above the allowance, and keep hard caps as a last resort. The average hides the problem: with a $20 plan and an $8 mean cost, a top-5% cohort can still lose money.

**Q10. How would you justify an SLM project to finance?**
Show the baseline cost of the step by volume, the cheapest adequate API alternative, the fixed and recurring costs of the SLM (training, evaluation, GPUs with HA, people), the break-even volume, a sensitivity table for volume, API price drops and quality, and an exit plan (route back to the API if quality or economics change). Propose a staged rollout with a go/no-go metric at each stage.

# Book 7. The Architect's Playbook: Speakable Answers, Design Drills, Debates, Glossary and Cheat Sheets

*Part of the series "LLM Systems Engineering". Layer of the stack: you. Books 0 to 6 teach the material. This book turns it into things you can say out loud, under pressure, with numbers.*

You failed an interview because you knew the words but could not go **down** (from the product to the GPU) and **back up** (to a cost, a latency and a decision). Knowledge is not the bottleneck now. Retrieval and delivery are. This book trains both.

**How to use it.** Read Books 0 to 6 first, at least their first chapters. Then come here and do three things for every topic: say the 30-second answer out loud, do the design drills on paper with a timer, and argue both sides of each debate with a friend or a mirror. Speaking is a different skill from reading. People who only read freeze on the second "why".

**Prices and benchmarks** are dated 28 November 2026. They change monthly. The *method* in every answer matters more than the figure, and each figure points to the book where its arithmetic lives.

**Contents**

1. What you were asked, mapped to the books
2. Twelve speakable answers (30-second, 2-minute, follow-ups, traps)
3. How to run a design round, and six design drills
4. The debate guide
5. Glossary, A to Z
6. Cheat sheets: formulas, numbers, prices, decision tables
7. A 14-day study plan
8. Mock interview: 40 rapid questions with one-line answers
9. Sources

---

# Chapter 1. What you were asked, mapped to the books

## 1.1 Three fields hiding in one interview

Your interview mixed three fields that sit under one umbrella usually called **LLM systems** or **AI systems engineering**.

| Field | What it covers | Typical job titles | Questions you got from it |
|---|---|---|---|
| **LLM inference and serving** (ML systems, "MLSys") | How a model runs on GPUs: prefill, decode, KV cache, batching, memory management, PD disaggregation, speculative decoding, quantization, parallelism | Inference engineer, ML systems engineer, AI infrastructure engineer | KV caching, prefill and decode, PD, speculative decoding |
| **Model adaptation and efficient models** | Small language models, fine-tuning, distillation, RL post-training, MoE versus dense, open-weight models (DeepSeek, Qwen, Llama, gpt-oss) | Applied scientist, ML engineer, post-training engineer | How to train SLMs, DeepSeek and open models, MoE versus dense |
| **AI product architecture and cost engineering** (plus MLOps and LLMOps) | Agent systems as products: which model runs which step, caching layers, routing, evaluation, operations, unit economics | AI architect, staff AI engineer, forward-deployed engineer | Design Lovable, cache components, agents versus SLMs, evaluate four models, optimise cost |

An architect gets these questions because design decisions depend on them. "Should we fine-tune a 7B model for the apply step?" has no answer unless you know what serving a 7B model costs per token, which depends on decode being memory-bound, which depends on the hardware. The interviewer was checking whether you can travel from the product to the GPU and back to a number.

> **Analogy: the elevator.** A junior engineer lives on one floor (prompts, or kernels). An architect rides the elevator. In one answer you should be able to stop at the product floor ("users wait for a preview"), the model floor ("the apply step is a narrow edit task"), the runtime floor ("decode is memory-bound, so speculate"), the silicon floor ("3.35 TB/s over 16 GB is about 209 tokens per second") and the money floor ("that is $0.004 a build"). Interviewers are checking that the elevator works.

## 1.2 Where each question is answered

| What they asked | Primary home | Supporting chapters |
|---|---|---|
| Design Lovable using agents | Book 6 Chapters 1, 9 | Book 4 Chapter 6 (cost), Book 5 Chapter 11 (platform), this book Chapter 3 (drill D1) |
| How to use and train SLMs | Book 2 Chapters 9 to 12 | Book 2 Chapters 4 to 7 (methods), Book 4 Chapter 3 (economics) |
| Cost optimisation | Book 4 Chapters 1 to 6 | Book 3 Chapters 4 to 8 (cache, speculation, quantization), Book 5 Chapter 9 |
| KV caching | Book 3 Chapter 2 | Book 3 Chapters 3 and 4, Book 0 Chapter 4 |
| Caching components so agents do not reinvent the wheel | Book 4 Chapter 4.3 | Book 6 Chapters 2, 5, 9 |
| DeepSeek, open models, MoE versus dense | Book 1 Chapter 3 | Book 2 Chapters 1 to 3, Book 3 Chapters 2 and 11 |
| Prefill, decode and PD disaggregation | Book 3 Chapters 1 and 5 | Book 1 Chapter 1 (roofline), Book 5 Chapter 4 |
| Speculative decoding | Book 3 Chapter 6 | Book 6 Chapter 3 (speculative edits) |
| Evaluate four coding models, and pick a model per step | Book 6 Chapters 6 to 8 | Book 4 Chapter 2 (cost per success) |
| Why agents and not an SLM ("training is one-time") | Book 4 Chapter 3 | Book 2 Chapter 9 |

## 1.3 The syllabus as a self-test

You know a topic when you can do the sentence on the right **without notes**. Tick them in your first week and again in your last. Anything unticked in the last week is your study list.

**Book 0. Foundations**
- [ ] Explain loss, gradient and backpropagation to a smart non-engineer in 60 seconds.
- [ ] Count the parameters of a transformer from its config (Book 0 Exercise E1).
- [ ] Explain attention as "each token asks a question, every token offers a label, and the best matches get blended".
- [ ] Say why generation is a loop and why that loop is slow.

**Book 1. Hardware and model physics**
- [ ] Draw the roofline and mark where decode and prefill sit.
- [ ] Compute decode speed from bytes and bandwidth for any model and GPU.
- [ ] Explain MoE routing, why total and active parameters differ, and why MoE needs big batches.
- [ ] Name when to use TP, PP, DP and EP, and what each costs in communication.

**Book 2. Training**
- [ ] Estimate training FLOPs (`6ND`), memory (about 16 bytes per parameter for Adam) and GPU-hours.
- [ ] Explain SFT, LoRA, QLoRA, distillation, DPO and GRPO each in one sentence plus one failure mode.
- [ ] Lay out the LLM-to-SLM pipeline and the evaluation gate before deploy.
- [ ] Give three jobs an SLM is good at and three it is bad at.

**Book 3. Inference engines**
- [ ] Derive KV bytes per token and size a cache for N users.
- [ ] Explain continuous batching, PagedAttention, chunked prefill and prefix caching.
- [ ] Explain PD disaggregation, when it pays and when it does not.
- [ ] Compute the speculative-decoding speedup from acceptance rate and draft length.
- [ ] Explain quantization formats and what each does to memory and quality.

**Book 4. Economics**
- [ ] Compute the cost of an agent loop, with and without caching.
- [ ] Compute cost per success and a cascade's expected cost.
- [ ] Compute a break-even volume for self-hosting.
- [ ] Choose among exact, semantic and prefix caches and say when each is dangerous.

**Book 5. MLOps and LLMOps**
- [ ] Draw the serving platform and name what runs where.
- [ ] Say what a gateway does and why every serious stack has one.
- [ ] Define SLOs for an LLM service and the alerts that matter.
- [ ] List the top LLM security risks and the architectural (not prompt) defences.

**Book 6. Code engines and evaluation**
- [ ] Draw the builder pipeline and state what each stage's contract is.
- [ ] Explain lazy edits, the apply model and why they exist.
- [ ] Explain pass@k versus pass^k with numbers.
- [ ] Run the four-model decision method from memory.

## 1.4 What interviewers listen for

Senior interviewers do not grade facts. They listen for five signals, and each is cheap to produce once you know to produce it.

1. **A number.** "Decode is slow" is a claim. "Decode reads 16 GB per step at 3.35 TB/s, so about 5 ms, so about 209 tokens per second per sequence" is an engineer.
2. **A mechanism.** Say *why*, not only *what*. "Caching reduces cost" is empty. "Old tokens are read from the prefix cache at about a tenth of the input price, so cost grows with new tokens instead of the whole history" is a mechanism.
3. **A trade-off and its boundary.** Every technique has a regime where it loses. PD loses on small fleets. Speculative decoding loses at large batch. Semantic caching loses when wrong answers are expensive.
4. **A measurement.** How would you know it worked? Name the metric, the baseline and the test.
5. **A failure mode.** What breaks at 3 a.m.? What is the fallback?

> **Trick: the four beats.** For any "explain X" question, answer in four beats: **what it is** (one sentence), **why it works** (the mechanism), **how much it saves** (a number), **when it fails** (the boundary). Practise until the beats are automatic. Every answer in Chapter 2 follows this shape.

> **Tip: say the level before you answer.** "I'll answer at the product level first and then go down to the runtime if you want." It shows you know there are levels and it gives the interviewer a steering wheel.

## 1.5 The mistakes behind most failed rounds

| Mistake | What it sounds like | Fix |
|---|---|---|
| **Buzzword stacking** | "We would use vLLM with PD disaggregation and speculative decoding and MoE." | Start with the bottleneck, then pick the one tool that fixes it |
| **Solution before problem** | Drawing 12 boxes before asking about volume, latency or budget | Spend the first five minutes on requirements and estimates |
| **No numbers** | "It would be much cheaper" | Give one worked figure, even a rough one, and label it as an estimate |
| **One-sided advocacy** | "MoE is better" | Give both sides and the deciding variable |
| **Averages only** | "Mean latency is fine" | Quote p50, p95, p99 and the slice that fails |
| **Ignoring failure** | An architecture with no timeouts, retries, fallbacks or kill switch | After the happy path, spend a minute on "what breaks" |
| **Training as free** | "It is a one-time cost" | Data refresh, re-evaluation, on-call, new base models (Book 4 Chapter 3.5) |
| **Bluffing** | A confident wrong detail | Use the "I don't know" script in Section 2.13 |

---

# Chapter 2. Twelve speakable answers

Each answer has four parts. **30 seconds** is what you say first. **Two minutes** adds the mechanism and numbers when they say "go on". **If they push** lists the follow-ups that come next, with short answers. **Don't say** lists the sentence that signals a gap. Read them aloud. Every number comes from a worked example in the book named in brackets, so you can rebuild it from scratch instead of memorising it.

## 2.1 "What is the KV cache?"

**30 seconds.** "When a transformer generates a token, attention needs the keys and values of every earlier token. Those never change once computed, so we store them instead of recomputing them. That is the KV cache. It turns each step from reprocessing the whole sequence into one forward pass for one new token plus a read of the cache. The cost is memory: `2 × layers × KV heads × head dim × bytes` per token. That is 128 KB per token for Llama 3 8B and 320 KB for 70B. At scale, the KV cache, not the weights, decides how many users one GPU group can serve." (Book 3, Chapter 2)

**Two minutes.**

- **Why it exists.** Token `t` attends to tokens `1..t`. Their K and V depend only on themselves and what came before, so they are fixed. Only the query for the current token is new. The cache trades compute for memory.
- **How big.** 100 users at 8K context on a 70B GQA model: `100 × 8,192 × 320 KB ≈ 250 GB`, more than the 140 GB of BF16 weights.
- **How we shrink it, in order of how much they matter:**
  - **GQA** shares each K and V head across a group of query heads (Llama 3 70B: 64 query heads, 8 KV heads, so 8× smaller than full MHA).
  - **MLA** (DeepSeek) stores one compressed latent per token per layer: about 69 KB per token for V3, roughly 57× fewer stored values than full MHA with 128 heads.
  - **FP8 KV** halves it.
  - **Sliding-window and sparse or compressed attention** cap or thin it. Hugging Face reports DeepSeek-V4 needs roughly 2% of the KV of an 8-head GQA model in BF16.
- **How we manage it.** PagedAttention stores it in fixed pages so no space is wasted on fragmentation. Prefix caching reuses it across requests that share a beginning. Tiering moves cold blocks from GPU to CPU memory to SSD. KV-aware routing sends a request to the replica that already holds its prefix. PD disaggregation ships it from prefill GPUs to decode GPUs.

**If they push.**

- *"Why not cache queries too?"* A query is used once, for the token being generated. It is never needed again.
- *"Does the cache change the output?"* No. It is exact. Only KV **eviction** or aggressive quantization can change quality.
- *"What is the difference between the KV cache and prefix caching?"* The KV cache lives inside one request. Prefix caching keeps KV blocks after the request ends, so a later request with the same beginning skips that prefill.
- *"What happens when it fills up?"* The scheduler stops admitting requests, then preempts some (recompute or swap out). Utilisation targets (for example 90% of GPU memory) and admission control exist to prevent this.
- *"Is a longer context window free?"* No. A model that supports 128K does not mean you can serve 128K to many users. Per-user KV times users must fit.

**Don't say:** "the KV cache stores previous answers." That is a response cache, a different thing.

## 2.2 "Explain prefill and decode, and why decode is slow."

**30 seconds.** "A request has two phases. Prefill processes the whole prompt in one parallel pass. Thousands of tokens share each weight read, so it is compute-bound and fast per token. Decode then generates one token per step. Each step must read all the weights, and the cache, from memory to produce a single token per user. That makes it memory-bound, limited by bandwidth, not by FLOPs. Users feel two clocks: time to first token (TTFT) from prefill and queueing, and time per output token (TPOT) from decode." (Book 3, Chapter 1)

**Two minutes.** Use the roofline (Book 1, Chapter 1).

- **Arithmetic intensity** is FLOPs per byte moved. An H100 has about 989 TFLOPS BF16 and 3.35 TB/s, so its **ridge point** is about 295 FLOPs per byte. Below that, you wait on memory. Above it, you wait on compute.
- **Decode at batch 1:** each weight is read once and used for one multiply-add per token, about 1 FLOP per byte in BF16. That is 300 times below the ridge. An 8B BF16 model reads 16 GB per step: `16 GB / 3.35 TB/s ≈ 4.8 ms`, so a ceiling of about **209 tokens per second per sequence**, whatever the FLOPs.
- **Batching helps** because one weight read serves `B` sequences. Intensity is about `B`. It stops helping near `B ≈ 295` (the ridge) or when KV reads dominate. KV is per sequence, so it does not amortise.
- **Prefill** for 3,000 tokens on 8B: `2 × 8e9 × 3,000 = 4.8e13` FLOPs, at about 600 TFLOPS effective, roughly 80 ms. Per token, an input costs about 27 µs of GPU time and an output about 110 µs at batch 128, which is why APIs price output at 4 to 5 times input.
- **Worked chat request** (Book 3, Chapter 1.3): 3,000-token prompt, 500-token answer, 8B on one H100, 32 users. TTFT about 0.1 s, TPOT about 13 ms, E2E about `0.1 + 499 × 0.013 ≈ 6.6 s`. Decode dominates the wait.

**If they push.**

- *"Why is agent traffic different?"* Agents re-send long contexts and write short outputs. Manus reports about 100 input tokens per output token. In one example prefill was about 93% of GPU cost, so the lever is **avoiding prefill** (prefix caching), not speeding decode.
- *"What is goodput?"* Requests per second that meet **both** the TTFT and TPOT targets. A system serving 1,000 requests per second with half missing the TPOT target has goodput 500.
- *"Why do prefill chunks hurt streaming users?"* A 2,048-token prefill added to a decode step stretches that step. Without chunking, every streaming user freezes for the prefill's duration.
- *"Why report p99 and not the mean?"* Users feel stalls. A mean hides them.

**Don't say:** "decode is slow because it is sequential" and stop. Sequential is true. The cause of slowness is **bytes per token**, which is why quantization, batching and speculation work.

## 2.3 "What is PD disaggregation? When would you use it?"

**30 seconds.** "In a normal server, prefill and decode share each batch step, so a big prompt arriving in the middle stalls everyone's token stream, and you cannot scale the two phases independently. PD disaggregation puts prefill on one pool of GPUs and decode on another. Prefill computes the KV cache, ships it over a fast link (RDMA or NVLink) and decode continues. You get steady inter-token latency and independent scaling, and you pay with a KV transfer and an operational burden. It is worth it for long prompts, strict p99 inter-token targets and large fleets, and not for small fleets, slow networks or high prefix-hit rates." (Book 3, Chapter 5)

**Two minutes.**

- **Evidence.** DistServe (OSDI 2024) reported up to 7.4× more requests or a 12.6× tighter latency target against colocated serving on its benchmarks. In the vLLM team's September 2026 guide, one 8-GPU MI300X node serving Qwen3-235B-A22B-FP8 met both a 1 s TTFT and a 50 ms inter-token target for 73 of 100 requests, against 30 of 100 colocated (about 2.4× goodput).
- **The transfer is the whole game.** A 10K-token prompt on Llama 3.1 70B produces about 3 GB of KV, which is about 60 to 65 ms at 400 Gb/s before overhead. On a PCIe-only test box it took about 1.3 s for an 8K prompt, making median TTFT worse (2.2 s against 0.7 s). Check the transfer path before anything else.
- **Sizing: xPyD.** x prefill instances, y decode instances. The right ratio depends on prompt length, output length and cache hit rate. With 80% prefix hits, prefill shrinks and the ratio moves toward decode, so orchestrators (Dynamo's planner, llm-d) adjust it live.
- **Who runs it:** DeepSeek serves V3 with 32 prefill GPUs and 320 decode GPUs. Mooncake (Kimi) builds a KV-centric architecture with a shared pool on CPU memory and SSD. vLLM and SGLang support KV connectors (NIXL, LMCache, Mooncake and others). llm-d and Dynamo orchestrate.
- **Decision rule:** start with chunked prefill and prefix caching. Move to PD when measured p99 inter-token latency or goodput at your scale says you must.

**If they push.**

- *"What about multi-turn chats?"* After turn one, the KV sits on a decode worker. Turn two's prefill either recomputes it or pulls it back. Standard one-way PD recomputes, so use bidirectional KV transfer or a shared KV pool, and measure TTFT on turn five.
- *"What if the transfer fails?"* Use a lease timeout and a `recompute` failure policy, so the request survives slower rather than hanging.
- *"Why not just chunk the prefill?"* Chunking bounds the stall, and costs nothing extra. It does not stop prefill and decode competing for the same GPU, or let you scale them separately.
- *"Does PD raise throughput?"* Not necessarily. It raises **goodput under latency targets**.

**Don't say:** "PD is always better." On two or four GPUs it splits the fleet into two pools that each batch poorly.

## 2.4 "How does speculative decoding work, and why is the output identical?"

**30 seconds.** "Decode is memory-bound, so checking five tokens costs about the same as generating one. A cheap draft proposes several tokens. The big model verifies all of them in one forward pass and accepts the prefix that matches what it would have produced, with a correction at the first miss. If the draft is right often, you get several tokens for the price of one big-model step. The accept-or-resample rule makes the output distribution exactly the big model's, so it is lossless." (Book 3, Chapter 6)

**Two minutes.**

- **Algorithm.** Draft proposes `γ` tokens. The target scores all `γ` plus one in a single pass. Accept token `i` with probability `min(1, p/q)`. On the first rejection, resample from `norm(max(0, p − q))`. If all pass, sample a bonus token. Each pass yields 1 to `γ + 1` tokens.
- **Why lossless.** For any token `x`, the chance it is emitted equals `min(p,q) + max(0, p − q) = p(x)`. The acceptance rate is `α = 1 − TV(p, q)`, one minus the total variation distance.
- **Speedup.** Expected tokens per target pass `E = (1 − α^(γ+1)) / (1 − α)`. Speedup `S = E / (γc + 1)` where `c` is the draft's cost relative to the target. At `α = 0.8`, `γ = 4`, `c = 0.05`: `E = 3.36`, `S = 3.36 / 1.2 = 2.8×`. At `α = 0.6` it is 1.9×. At `α = 0.9`, `γ = 8` it is 4.4×.
- **Where the guesses come from:** a small draft model, extra heads on the target (Medusa, EAGLE and EAGLE-3 which reuse the target's hidden states), the model's own multi-token-prediction module (DeepSeek-V3 reports an 85 to 90% acceptance rate on the second token), or **no model at all**: n-gram or prompt lookup copying from the context.
- **The coding special case: speculative edits.** When editing a file, most of the output equals the original file. Use the original as the draft. Acceptance is near 100% on unchanged regions, so a fine-tuned apply model reaches about 1,000 tokens per second (Cursor's published figure, about 13× plain inference).
- **When it helps less.** At large batch the extra verified tokens are no longer free: `B × (γ + 1)` tokens per step reaches the ridge. EAGLE-3 reports up to 6.5× in its experiments but about 1.38× throughput at batch 64 in SGLang. It is a **latency** tool for low-to-moderate load. It also costs draft memory and gets worse at high temperature.

**If they push.**

- *"Is the draft's quality important?"* Only its agreement with the target matters. A bad but agreeable draft is fine. A great but different draft is not.
- *"Why does `γ` have an optimum?"* Each extra drafted token costs `c` and is accepted with probability `α^k`. Past some point the marginal token is rarely accepted and its cost exceeds its benefit.
- *"Can I use it with sampling?"* Yes, that is what the `min(1, p/q)` rule is for. Greedy is the special case "accept if equal".

**Don't say:** "it uses a smaller model to approximate the big one." It uses a smaller model only to **guess**. The big model decides every token.

## 2.5 "MoE versus dense, and what did DeepSeek do?"

**30 seconds.** "A dense model uses all its parameters for every token. An MoE replaces each feed-forward block with many experts and a router that picks a few per token. DeepSeek-V3 has 671B parameters but activates only 37B per token, so its compute per token is like a 37B dense model while its capacity is much larger. The price is memory for all 671B, all-to-all communication between GPUs, load-balancing difficulty, and the need for large batches to keep experts busy." (Book 1, Chapter 3)

**Two minutes.**

- **Numbers.** DeepSeek-V3: 61 layers, the first 3 dense and 58 MoE. Each MoE layer has 256 routed experts plus 1 shared expert, top-8 routing. FLOPs per token `≈ 2 × 37B = 74 GFLOPs` against 140 GFLOPs for a 70B dense model. Weights in FP8 are about 671 GB: they do not fit on 8 H100s (640 GB) but fit on 8 H200s (1,128 GB), leaving room for KV.
- **Why MoE needs big batches.** Each expert is a small weight matrix. With `B` tokens in a step and top-8 of 256, each expert sees about `B × 8 / 256 = B / 32` tokens. Intensity is about one FLOP per byte per token in BF16, so an expert needs about 295 tokens to reach the H100 ridge, which means a global batch near **9,400 tokens**. A dense model needs about 295. DeepSeek says its per-expert decode batch is "usually within 256 tokens", so decode stays memory-bound. That is why DeepSeek runs decode over 320 GPUs with expert parallelism.
- **What DeepSeek actually did** (Book 1, Chapter 3.8):
  - **MLA** for a tiny KV cache.
  - **Fine-grained experts plus a shared expert** (many small specialists, one generalist everyone visits).
  - **Auxiliary-loss-free load balancing** with a bias term on router scores, so no loss term fights the main loss.
  - **Multi-token prediction**, which also acts as a speculative draft.
  - **FP8 training**, and **DualPipe** to overlap communication with compute.
  - **R1**: reasoning from RL with GRPO and rule-based rewards, then distillation into small dense models.
  - **V3.2 and V4**: sparse and compressed attention for million-token contexts.
- **Cost claim.** "$5.6M to train" is `6 × 37B × 14.8T = 3.3e24` FLOPs, about 2.8M GPU-hours at roughly $2 an hour. It is the **final run only**: research, ablations and data work are excluded.

**If they push.**

- *"When is dense the right choice?"* Small deployments with low batch, single-GPU or edge use, simple fine-tuning, predictable latency. A 3B to 8B dense model is easier to serve and to LoRA-tune than a 100B MoE.
- *"Why are MoEs harder to fine-tune?"* Routers can collapse or drift, experts are spread across GPUs, and small datasets under-train most experts. Common practice is to freeze the router, apply LoRA to attention and expert layers and watch expert load (Book 1, Chapter 3.7).
- *"What is expert collapse?"* The router sends most tokens to a few experts, which then train faster and attract more tokens. Prevent it with load-balancing losses or bias updates, and monitor expert load.
- *"What is EPLB?"* Expert-parallel load balancing: replicate hot experts and place experts so each GPU gets similar load, because decode speed is set by the **slowest** GPU.

**Don't say:** "MoE is cheaper." It is cheaper in **FLOPs** and more expensive in **memory and networking**. Which dominates depends on batch size and hardware.

## 2.6 "How would you use and train small language models?"

**30 seconds.** "I use an SLM for steps that are narrow, frequent and verifiable: routing, classification, extraction, tool-call formatting, context compaction, applying edits, commit messages. I do not use one for open-ended planning or novel problems. I get there by shipping on an API first and logging every call. That log becomes the training set. I fine-tune a 1B to 8B model with LoRA on verified outputs, evaluate it against the API baseline on a held-out set including the hard slice, deploy it behind a router in shadow and then canary, and escalate to a bigger model when a verifier fails or confidence is low." (Book 2, Chapters 9 and 10)

**Two minutes.**

- **Why SLMs for agents** (NVIDIA's position paper, 2506.02153): agent calls use a narrow slice of a model's ability, small models are 10 to 30 times cheaper in latency, energy and FLOPs than 70B to 175B models, fine-tuning takes GPU-hours, and agents generate their own training data. Counter-argument the paper admits: a big provider's endpoint is easier to keep busy, and people cost more than per-token comparisons show.
- **The training ladder** (Book 2): SFT teaches format and style ("a few thousand good examples", LIMA). LoRA or QLoRA makes it cheap by training small low-rank adapters. Distillation or rejection sampling from a stronger teacher gives labels, keeping only examples that pass a verifier. DPO uses preference pairs. GRPO or other RLVR uses a verifiable reward (the build passes, the tests pass) and learns from its own attempts. Order of effort: prompts, retrieval, SFT, distillation, DPO, then RL.
- **A concrete first project, the apply model** (Book 2, Chapter 11.1): 30K logged (original file, lazy edit, merged file) examples, LoRA on a 7B to 8B base, two epochs. About 318M tokens, about `4 × 7e9 × 3.18e8 = 8.9e18` FLOPs, about 6 GPU-hours, roughly $18 on one H100 at $2.82. The data is a by-product of production. Gates: exact match at least 98%, build parity at least 99%, no dropped code, at least 1,000 tokens per second.
- **Use them reliably:** one job, fixed input and output formats, constrained decoding (JSON schema or grammar), short context with a few retrieved examples, temperature 0 for structured steps, verification after every call, escalation on failure, and an eval gate and shadow period before each release.
- **Evaluate before you train.** Build the held-out test and the verifier first. If you cannot automatically check the output, you cannot train for it or trust it.

**If they push.**

- *"How much data?"* For format and style, thousands. For a narrow skill with verified labels, tens of thousands. For RL, the constraint is **prompts with pass rate between about 10% and 90%**, so each group has signal.
- *"LoRA rank?"* Start with r = 16 to 64 on all linear layers, and raise only if the eval says capacity is the limit.
- *"How do you avoid forgetting?"* LoRA itself limits drift. Mix in a small replay of general data and run the regression suite on the old capabilities.
- *"Distillation or RL?"* Distil first, since it transfers a teacher's behaviour cheaply. Use RL when you have a verifier and want to exceed or sharpen what the teacher showed. DeepSeek reported distilling R1 into small models worked better than running RL on them directly.

**Don't say:** "we would fine-tune because it is cheaper" without a break-even or a quality gate.

## 2.7 "Training is a one-time cost, agents cost money at every step. Why use agents and not an SLM?"

**30 seconds.** "Agents and SLMs are not alternatives. An agent is an architecture: a loop with tools and state. A model, large or small, is a component you plug into each step. So the real question is which model should run each step. Planning and recovery from surprises need frontier-level reasoning and are a small share of calls. Classification, extraction, compaction and applying edits are narrow, frequent and verifiable, so those go to small models once volume justifies it. Also, training is not one-time. Data goes stale, base models are replaced, quality drifts and someone is on call. And the 'every step' part is right, which is why we cut steps and tokens with caching and pruning instead of ignoring them." (Book 4, Chapter 3)

**Two minutes, with numbers.**

- **Replace one step, the compaction call:** 3 million calls a day, 8,000 input and 400 output tokens each.
  - Sonnet 5.5 at $2 and $10 per million: **$0.0200** per call, $60,000 a day.
  - Haiku 5.5 at $0.10 and $0.50: **$0.0010**, $3,000 a day.
  - Self-hosted fine-tuned 8B in FP8 on an H100 at $2.82 an hour: about 0.18 GPU-seconds a call, **$0.000142** at full utilisation. About 14 GPUs for headroom and high availability, around $36K a month with people and amortised training.
- **Break-even** `N* = (F/m + I + P) / (v_api − v_slm)`. With fixed monthly costs of $11.6K: about **19,000 calls a day against Sonnet**, but about **450,000 calls a day against Haiku**. Cheap hosted small models moved the goalposts. Compare against the cheapest API that meets the quality bar, not against what you started with.
- **What is not one-time:** data refresh when tools and prompts change, re-evaluation on every base-model upgrade, retraining on drift, obsolescence when a better small model ships, and on-call for the endpoint. Budget a quarter to half an engineer per production SLM.
- **Reasons an SLM wins even at lower volume:** data cannot leave your network, latency (tens of milliseconds locally), offline or edge, a behaviour the API cannot give you, and predictable cost.
- **How Lovable frames it:** it trains its own models for routing, summarising and commit messages, and those compete with external models for traffic through the same control plane. Starting on APIs is not a detour: it produces the training data.

**If they push.**

- *"So never train?"* Train when a step is high-volume, narrow, verifiable and priced above your break-even, or when a non-price reason (privacy, latency) forces it.
- *"What would convince you the SLM is ready?"* A held-out set including the hard slice, within a few points of the API baseline, with a verifier and an escalation path, then shadow and canary.
- *"What about the idle GPUs at night?"* Fill the valley with batch work, autoscale on queue depth, share a base model across many LoRA adapters, or use spot capacity for the batch share.

**Don't say:** "SLMs are free to run." They have idle cost and people cost.

## 2.8 "How would you optimise the cost of an agentic product?"

**30 seconds.** "I would measure tokens and dollars by step first. Then I would pull levers in order of payoff: prompt caching, pruning context, routing each step to the cheapest model that passes its eval, cutting output tokens with lazy edits and a fast apply model, and moving non-interactive work to batch pricing. Self-hosting and fine-tuning come after that, only where a break-even says so. And I would price the product against cost per success, with caps for heavy users." (Book 4)

**Two minutes: the ladder with numbers.**

| Lever | What it does | Number |
|---|---|---|
| **Measure** | Tokens by source: system, tools, history, tool results, user | The top two sources are usually 70% of the bill |
| **Prefix caching** | Old context is read at about a tenth of input price | A 10-step agent: **$0.522 to $0.140** (73% less) |
| **Prune and compact** | Truncate tool results, lazy tool schemas, clear used outputs | Same agent, **$0.140 to $0.071** (86% less than the start) |
| **Right-size models per step** | Planner on frontier, code on mid-tier, router, apply, summary on SLMs | A builder: **$5.85 uncached, $1.23 cached, $0.27 with the pipeline** (95% less) |
| **Lazy edits and an apply model** | Frontier model writes a diff-like snippet, a small model expands it | About 5× fewer frontier output tokens, with 1,000+ tokens per second apply |
| **Batch API** | Half price for non-urgent work | 50% on evaluations, backfills, embeddings |
| **Workflow instead of agent where the path is known** | Removes the quadratic term | 2-step workflow $0.029 against 10-step agent $0.522 (18×) |
| **Cap loops and retries** | Retries multiply cost | Budget per task, with worst-case reservation at the gateway |
| **Self-host** | Only past break-even | See Section 2.7 |
| **Quantize, speculate, batch** (if you self-host) | More tokens per GPU-second | FP8 halves bytes, speculation gives 2 to 3× at low batch, continuous batching multiplies throughput |

**Then the business view.** At $25 a month and 40 builds per user, Design B costs $49 per user and loses money on model cost alone. Design C costs $10.6, a 58% gross margin before infrastructure. The same product is unprofitable or healthy depending on architecture. Heavy users at 200 builds still cost $53, so you need credits or caps.

**If they push.**

- *"What is the first thing you do?"* Instrument. You cannot optimise what you cannot attribute.
- *"What is the biggest single lever?"* For agents, caching, because input is about 100 times output in volume. After that, model right-sizing.
- *"What do you not do?"* You do not start by fine-tuning, and you do not cache anything you cannot invalidate.
- *"Could caching hurt?"* Yes. If a timestamp near the top of the prompt breaks the prefix on every call and you pay the 1.25× cache-write premium, the same agent costs 24% **more** than uncached. Watch the hit rate.

**Don't say:** "use a cheaper model" without saying how you know it still works.

## 2.9 "How do you stop the agents reinventing the wheel? What would you cache?"

**30 seconds.** "I would build a registry of proven building blocks: templates, recipes, components and version-pinned docs, indexed compactly in the stable prompt prefix and retrieved by tool call, so the model imports a reviewed component instead of rewriting it. On top of that I cache at several layers: the provider's prefix cache for the stable prompt, a repo map keyed by file content hash, an error-to-fix memory keyed by normalised error signature, and exact-match caches for deterministic tool results. Semantic caches only where a wrong hit is cheap." (Book 4, Chapter 4; Book 6)

**Two minutes.**

- **The economics.** Writing a 3,000-token component from scratch costs $0.030 in output at $10 per million tokens and about 50 s at 60 tokens a second. Importing from the registry is about 100 tokens, $0.001 and 2 s. At 1M builds a month with 4 registry uses each, that is about $116K a month saved.
- **The bigger win is quality.** A registry component was reviewed and tested once. Authentication, payments, file uploads and database policies are exactly where model improvisation causes breaches. Lovable-built apps had a real vulnerability class (CVE-2025-48757) from missing row-level security. Registry recipes plus a verifier that refuses a table without a policy remove that class (Book 6, Chapter 5).
- **Layers of cache**, from safest to riskiest:
  1. **Provider prefix cache.** Stable prefix first: system prompt, tool definitions, design-system and component index, then project summary, then history, then the new message. No timestamps, user names or request IDs near the top. Stable JSON key order. Keep the tool list fixed and mask tools instead of removing them.
  2. **Repo map and parse caches** keyed by file content hash. Re-parse only changed files.
  3. **Error-fix memory** keyed by a normalised error signature (strip paths and line numbers) and the dependency versions, with the fix that worked.
  4. **Tool-result cache** for deterministic, idempotent tools, with explicit invalidation on file change.
  5. **Semantic cache** (similar question, same answer) only for low-stakes, high-repetition traffic, with a similarity threshold tuned on labelled pairs and a per-tenant boundary.
- **Cost of the registry.** Engineering time, staleness and sameness (every app looks alike unless components are themeable). Treat it as a product with owners, versions and tests.

**If they push.**

- *"How does the model find a component without bloating the prompt?"* Put a compact index (name, one-line purpose, props) in the cached prefix, and let the model call `get_component(name)` for the body. The prefix stays stable and the body arrives as a tool result.
- *"How do you keep the registry fresh?"* Version-pin it, test it in CI against the current framework versions, and add the components users actually ask for (mine the logs).
- *"Why not a semantic cache for everything?"* A near-match for a code question can be wrong in a subtle, expensive way, and a cross-tenant hit can leak data.

**Don't say:** "we would cache the responses." Say which layer, what the key is and how it is invalidated.

## 2.10 "Design Lovable using agents."

**30 seconds.** "A user's request goes through a control plane that routes by intent and difficulty. A frontier planner emits a typed plan, not code. A registry supplies proven components. A context builder assembles a small, cache-friendly prompt from a repo map and the few relevant files. A mid-tier model writes lazy edits, a small apply model expands them to full files, and everything runs in a sandbox where a verification waterfall (parse, typecheck, lint, build, run, browser check, security tests) decides whether to preview or to repair, with bounded retries and escalation. The whole conversation is an append-only event log, so runs can fork, resume and replay. I would prove each model assignment with an eval suite and release with shadow, canary and rollback." (Book 6, Chapters 1 and 9)

**Whiteboard script (draw these in order, about eight minutes).**

```
1. Requirements   latency (first preview < 30 s), cost per build, safety (no data leaks), scale (builds per day)
2. Pipeline       router -> planner -> registry -> context -> edit generator -> apply -> verify -> preview
3. Control plane  routing by intent and difficulty, provider fallback with project affinity, budgets
4. State          append-only event log per agent (parent pointers, named heads, forks), inbox + trajectory,
                  prompt = projection of the log, compaction = events, suspend/resume at iteration boundaries
5. Sandbox        microVM per project, warm pool, snapshots, egress allowlist, no long-lived secrets
6. Verification   parse > typecheck > lint > build > run > browser test > security tests, cheapest first
7. Security       RLS generated with every table, secret scan, dependency allowlist, hostile-input handling
8. Evaluation     golden task suite, step-level evals, pass^k, calibrated judges, canary and bandit
9. Cost           caching, pruned context, right-sized models: $5.85 -> $1.23 -> $0.27 per build
```

**What to say at each box**, in one sentence:

- *Router.* A small model or rules decide intent, risk and tier, and escalate when unsure.
- *Planner.* A frontier model writes a structured plan with files, data model, registry recipes and acceptance checks, because a bad plan wastes the entire build and it is only one call.
- *Registry.* Retrieval, no model. It supplies reviewed building blocks (Section 2.9).
- *Context builder.* Repo map of signatures, plus an AST-based dependency subgraph for the files that matter, behind a stable prefix.
- *Edit generator and apply.* Lazy edits (`// ... existing code ...`) keep frontier output short. A fine-tuned 7B to 8B apply model expands them with speculative edits at about 1,000 tokens per second.
- *Verify.* Cheap checks first. Failures return a compressed error trace, not a log dump. Retries are bounded, and the repair tier escalates on the second failure.
- *Event log.* Lovable describes its agents as an append-only, forkable log modelled on Git, with about half a billion events appended on a typical weekday. Cheap forks and replay give you debugging, evaluation and safe deployments for free.
- *Provider routing.* At over a billion tokens a minute they use fallback chains with project-level affinity, so caches survive an outage.

**If they push.**

- *"Why agents and not a single prompt?"* Real work needs observe, act and recover steps (run the build, read the error, fix). A single prompt cannot see the result of its own code. But agents have a quadratic context cost (Book 4, Chapter 1), so we use a workflow where the path is known and an agent only where it is not.
- *"How do you stop it destroying the project?"* Edits are patches applied in a sandbox snapshot. Nothing reaches the user's project until it passes verification. Every step is in the log, so you can revert.
- *"How do you stop the app leaking data?"* Security-critical code comes from registry recipes, RLS is generated and tested with every table (a two-user test asserts user B cannot read user A's rows), and a deterministic scanner blocks migrations that skip policies.
- *"How do you decide which model does what?"* Section 2.11.
- *"How do you roll out a new model?"* Offline gate, shadow, 1 to 5% canary sticky per project, ramp, with automatic rollback triggers.

**Don't say:** "I would use GPT/Claude with a good prompt and tool calling." That describes a demo, not a product.

## 2.11 "We have four candidate coding models. How do you evaluate them, and which do you use where?"

**30 seconds.** "I decompose the pipeline into steps and build step-level evals plus a golden suite of real builds. I run each model several times per task with the same budgets and per-model instructions, grade with deterministic checks (build, tests, browser, security) and calibrated judges, and report success, pass^k, cost per success, time per success and failure categories with confidence intervals. Then I assign by step: frontier for planning and security review, a strong cheaper model for code generation, a fine-tuned small model for apply, routing and summaries, with a cascade that escalates on verifier failure. I validate in shadow then canary, and rerun when a new model ships." (Book 6, Chapter 7)

**Two minutes: the statistics.**

- **Why several runs.** One beautiful result can be luck. Run each task three or more times.
- **Metrics.** E2E@1 (success on the first try), **pass^k** (all `k` runs succeed, the reliability metric: `C(c,k)/C(n,k)`), pass@k (at least one of `k` succeeds, `1 − C(n−c,k)/C(n,k)`, right when you retry internally with a verifier), **cost per success** `= cost per attempt / success rate`, **time per success**, security pass rate, failure categories.
- **Worked example** (illustrative numbers in Book 6, Chapter 7.3):

| | A. Frontier | B. Mid-tier | C. Strong open MoE | D. Tuned 8B SLM |
|---|---|---|---|---|
| E2E@1 | 88% | 81% | 79% | 68% |
| pass^3 | 78% | 66% | 62% | 45% |
| Cost per build | $0.60 | $0.20 | $0.09 | $0.03 |
| Cost per success | $0.68 | $0.25 | $0.11 | $0.044 |
| Security pass | 96% | 90% | 85% | 70% |

- **Reading it.** A wins quality, reliability and security at 6× B's cost per success. C has the best cost-quality trade-off for generation. D is too weak to run the whole pipeline but ideal for single narrow steps. **Averages hide slices**: if D scores 95% on "apply an edit" and 40% on "wire up a database", it belongs only in the first.
- **Assignment.** Router: SLM. Planner: A. Code generation: C by default, B for complex multi-file work, A for the hard 10%. Apply: fine-tuned 7B. Repair: B first, A on the second failure. Security review: A plus deterministic checks. Summaries and commit messages: SLM.
- **The cascade trap.** Multiplying escalation probabilities gives 99.85% success and $0.080 expected cost if failures were independent. They are **correlated**: hard tasks defeat every cheap model together. Measure the whole routing policy on the golden suite as one system.
- **Fairness.** Per-model prompts (best effort, capped tuning), same tools and budgets, same sandbox snapshots, paired tests on identical tasks, and a held-out set you did not tune on.
- **Release.** Shadow, canary sticky per project (so a build does not switch models mid-way and lose its cache), then bandits (UCB or Thompson sampling) for adaptive allocation within safety floors.

**If they push.**

- *"How many tasks do you need?"* For a difference of 5 points at 80% success, hundreds of tasks per arm with paired comparison. Use McNemar's test or a paired bootstrap, report confidence intervals, and say what a "tie" means.
- *"What about LLM judges?"* Calibrate against human labels, check position and length bias, recalibrate, and prefer verifiable checks wherever they exist. Lovable dropped a judge that gave near-identical builds opposite scores.
- *"What about benchmarks such as SWE-bench?"* Useful for a shortlist. They do not measure your stack, your languages or your cost. Contamination is also a risk, so private tasks matter.

**Don't say:** "I would run a benchmark and pick the highest score."

## 2.12 "It is slow (or expensive). What do you do?"

This is the question that separates architects from people who memorised definitions. Do not guess. **Ask which clock** and then walk down a tree.

```
"It is slow."
 |
 +-- Which clock?
      |
      +-- Time to FIRST token (TTFT) is high
      |     +-- queueing?          -> capacity, autoscaling, admission control, KV-aware routing
      |     +-- long prompts?      -> prefix caching, shorter prompts, chunked prefill, more prefill GPUs (PD)
      |     +-- cold cache?        -> stable prefix layout, cache keep-alive, project affinity routing
      |     +-- network/tokenise?  -> CPU-side tokenisation, regional endpoints, connection reuse
      |
      +-- Time PER output token (TPOT / ITL) is high, or it stutters
      |     +-- stalls at p99?     -> prefill interference: chunked prefill, then PD disaggregation
      |     +-- uniformly slow?    -> memory-bound: smaller weights (FP8/FP4), speculative decoding,
      |     |                         higher TP for latency, smaller KV (GQA/MLA/FP8 KV)
      |     +-- big batches?       -> lower max concurrent sequences to meet the SLO, add replicas
      |
      +-- Total time is high because there are MANY STEPS
            +-- agent loop?        -> fewer steps (workflow, better planning), parallel tool calls,
                                      smaller contexts, faster apply, cheaper models for routine steps

"It is expensive."
 |
 +-- Tokens by source -> top two sources first
 +-- Cache hit rate low?       -> fix prefix layout (timestamps, key order, tool list changes)
 +-- Output heavy?             -> lazy edits, structured outputs, stop sequences, max tokens
 +-- Wrong model for the step? -> route down, evaluate, verify, escalate on failure
 +-- Retries/loops?            -> cost per SUCCESS, cap retries, fix the root failure
 +-- Self-hosted GPU idle?     -> utilisation: autoscale on queue depth, batch fill, multi-LoRA, spot
```

> **Trick: ask for the percentile and the slice before answering.** "Is the slowness at p50 or p99? For long prompts or short? For all tenants or one?" The slice usually points at the mechanism.

## 2.13 What to say when you do not know

You will meet a question you cannot answer. How you handle it is itself a signal. Use a three-step script.

1. **State the shape you do know.** "I know it is a KV-centric design with a global prefix-aware scheduler and a pooled cache on CPU memory and SSD, with RDMA transfers."
2. **Reason from the numbers you have.** "From first principles the transfer for a 10K prompt on a 70B model is about 3 GB, so it would need a 400 Gb/s link to stay near 60 ms."
3. **Name how you would check.** "I am not sure how it schedules transfers, and I would read the paper and run a benchmark before relying on it."

Never invent a detail. A confident wrong statement costs more than an honest gap, because it makes the interviewer discount everything else you said.

---

# Chapter 3. How to run a design round, and six design drills

## 3.1 The seven-step rubric

An open-ended design question ("design a Lovable", "design a chat product for a million users") is graded on process as much as on the final diagram. Use this skeleton every time. The times fit a 45-minute round.

| Step | Minutes | What you do | What the interviewer sees |
|---|---|---|---|
| **1. Clarify** | 0 to 5 | Ask about users, volume, latency target, quality bar, budget, data sensitivity, existing stack. State assumptions out loud. | You do not design before knowing the problem |
| **2. Estimate** | 5 to 10 | Requests per second, tokens per request, GPU or API cost, storage. Fermi numbers, labelled as estimates. | You think in orders of magnitude |
| **3. Architecture** | 10 to 20 | The boxes and the data flow, with a contract on each arrow. Mark which models run where. | You can draw the whole system |
| **4. Deep dives** | 20 to 35 | The two or three hardest parts, chosen by you or the interviewer (caching, routing, verification, serving, security). | You go down the elevator shaft |
| **5. Failure** | 35 to 39 | Timeouts, retries, fallbacks, kill switch, poisoned input, noisy neighbours, provider outage. | You have been on call |
| **6. Evaluate** | 39 to 42 | Offline suite, online signals, canary, rollback triggers. | You can prove it works |
| **7. Cost and trade-offs** | 42 to 45 | Cost per request or build, the biggest lever, what you would build first, what you would defer. | You can run a P&L |

> **Tip: write the estimate on the board.** Numbers on the board get referred to, and give you an anchor when the interviewer changes a constraint ("what if volume is ten times higher?"). You only redo one line.

> **Trick: the "first, then later" move.** End step 7 with "In week one I would build X. I would defer Y until Z is true." It shows prioritisation, which is most of what architecture is.

**The Fermi toolkit for LLM systems**

```
requests/s            = daily active users x requests per user / 86,400, then x peak factor (2 to 4)
concurrency           = requests/s x time in system (Little's law)
time in system        = TTFT + (output tokens - 1) x TPOT
KV memory             = concurrency x average context x KV bytes per token
weights memory        = parameters x bytes per parameter
decode ceiling        = memory bandwidth / bytes read per step
prefill time          = 2 x parameters x prompt tokens / (MFU x peak FLOPS)
GPUs for decode       = concurrency / sequences per GPU    (then x 1.3 for prefill, x 1.25 headroom)
API cost per request  = input x price + output x price (cached input at 0.1x)
GPU cost per Mtoken   = GPU $ per hour / (tokens per second x 3,600) x 1,000,000 / utilisation
```

## 3.2 Drill D1: a Lovable-style app builder at scale

**Prompt.** "Design an AI app builder. Users describe an app and get a working, editable preview within seconds, and keep iterating by chat. We expect 300,000 builds a day. Margins must be positive on a $25 monthly plan."

**Clarify (ask these).** What counts as a build (one user message that changes the project)? Latency target for first preview and for later edits? Which stack (a fixed one such as React, TypeScript, Vite and a managed backend simplifies everything)? Do users bring their own data and keys? What is the security bar (multi-tenant, payments)? Which model providers are allowed?

**Estimate.**

```
builds/s average   = 300,000 / 86,400            = 3.5
builds/s peak (x4)                               = 13.9
build duration (p50) about 70 s  ->  concurrent builds at peak = 13.9 x 70 ~ 970
sandboxes          = 970 active + 20% warm pool  ~ 1,200 microVMs
model calls/s      = 13.9 x 25 calls             ~ 350 calls/s at peak
apply output       = 8 calls x 2,000 tokens = 16,000 per build -> 13.9 x 16,000 = 222,000 tokens/s
                     at 7,700 tokens/s per H100 (plain decode): about 29 GPUs. Speculative edits raise
                     tokens per GPU-second, so treat 29 as conservative and measure.
cost per build     = Design A $5.85, B $1.23, C $0.27 (Book 4, Chapter 6)
monthly            = 9M builds: A $52.7M, B $11.1M, C $2.4M against revenue 225K users x $25 = $5.6M
```

(225K users comes from 9M builds a month divided by 40 builds per user. Only Design C is profitable: model cost is 42% of revenue before sandboxes and hosting.)

**Architecture.** The pipeline from Section 2.10, plus: an API gateway with budgets and rate limits; an orchestrator that owns the event log; a context service (repo map, grep, AST); a registry service; a model gateway with caching and fallback; a sandbox manager with warm pools and snapshots; a verification service; a preview service (a real dev server per project, hot reloading); artifact storage and versioning (Git-like).

**Deep dive A: context and caching.** Prompt layout: stable prefix (system prompt, tool schemas, design-system and component index) cached across all users, project prefix (repo map, package summary, plan notes) cached across the session, then the volatile task. Append-only context, no mid-prompt edits, batch compaction at step boundaries, tool results truncated to error lines. Provider routing with **project affinity** so one project keeps hitting the same cache.

**Deep dive B: verification and security.** Waterfall ordered by cost: parse, symbol check against the repo map, typecheck, lint, build, run, browser test, security tests. Failures return a compressed trace (file, line, five lines of context). Generated schemas ship with RLS policies, and a two-user test proves isolation. Dependencies are checked against an allowlist (hallucinated package names get registered by attackers, called slopsquatting).

**Failure modes.**

| Failure | Mitigation |
|---|---|
| Model loops, rewriting the same file | Step and cost budgets per build, repetition detector, escalate then stop with an explanation |
| Provider outage or rate limit | Fallback to the same model on another provider, project affinity, cached-context warm-up |
| Cold cache after a deploy | Suspend and resume agents at iteration boundaries so deploys never kill runs |
| Sandbox escape or noisy neighbour | MicroVM isolation, resource limits, egress allowlist, no long-lived secrets |
| Prompt injection from pasted docs or web pages | Treat all read content as data, tool permissions scoped per step, no secrets in context |
| Cost spike from a viral user | Per-user credits, worst-case budget reservation at the gateway |

**Evaluate.** A golden suite of real builds (hundreds), step-level evals, E2E@1 and pass^3, calibrated judges, security task pass rate, then shadow, canary, bandit.

**A great answer adds.** The numbers above, a clear statement that the product is the loop around the model, the event log as source of truth, a registry for security-critical code, and a phased plan: MVP in weeks (one mid-tier model, template project, search and replace edits, build verification), V1 (router, caching discipline, repo map, security waterfall), V2 (apply SLM, cascade, bandits), V3 (own post-trained models trained with RL on build and test rewards).

**Common mistakes.** Asking one model to rewrite the whole project. No verification loop. Ignoring cache effects of model switching. No security story. No cost model.

## 3.3 Drill D2: a real-time voice assistant

**Prompt.** "Design a phone-call voice assistant. The caller should hear a reply within 800 ms of finishing a sentence. We expect 5,000 simultaneous calls."

**Latency budget** (this is the whole drill):

| Stage | Budget | How |
|---|---|---|
| End-of-speech detection | 120 ms | A voice-activity detector plus a short endpoint timeout, tuned against cutting people off |
| Streaming speech-to-text, final result | 80 ms | Transcribe while the user speaks, so only the last words remain at the end |
| LLM time to first token | 200 ms | Small model, system prompt and history prefix-cached, only the new utterance prefilled |
| Decode to the first sentence or clause | 150 ms | About 10 tokens at 15 ms |
| Text-to-speech, first audio chunk | 100 ms | Streaming TTS that starts on the first clause |
| Network and audio buffering | 80 ms | Regional deployment, WebRTC or SIP close to the user |
| **Total** | **730 ms** | 70 ms spare |

**Sizing the LLM tier.**

```
each caller triggers a reply about every 12 s     -> 5,000 / 12 = 417 requests/s
reply length 60 tokens at TPOT 15 ms              -> time in system = 0.2 + 59 x 0.015 = 1.1 s
concurrent generations (Little's law)             = 417 x 1.1 ~ 460
sequences per GPU at a 15 ms target (tighter than the 25 ms target that gives 193)   about 120
GPUs                                              = 460 / 120 ~ 4, so plan 6 to 8 for headroom and two replicas
```

**Insight.** The LLM tier is small. Streaming ASR and TTS for 5,000 sessions are the larger fleets, and **the latency budget, not throughput, is the design constraint**.

**Key decisions.** A small or mid-sized model (the assistant needs tool calls and short, natural replies, not deep reasoning); stream tokens into TTS at clause boundaries; **barge-in**: cancel the generation and TTS the moment the user speaks, and drop the unspoken text from the context; speculative decoding is useful here because batch is low and latency matters; constrained decoding for tool calls; filler phrases ("let me check") while a slow tool runs; escalate hard questions to a bigger model with a spoken acknowledgement; PD disaggregation is not needed at this prompt size.

**Failure and evaluation.** Dropped audio, ASR errors on names and numbers (read back critical values), runaway silence, tool timeouts. Track end-to-end response latency at p95, word error rate, task completion, barge-in correctness and "talked over the user" rate.

## 3.4 Drill D3: enterprise RAG over 10 million documents

**Prompt.** "Employees ask questions over 10 million internal documents. Answers must cite sources and must never show a document the asker is not allowed to see."

**Five-minute RAG primer** (so every term below is defined).

- **Chunking** splits documents into pieces (about 500 tokens, with a little overlap) so each piece can be retrieved on its own.
- **Embedding** turns each chunk into a vector (for example 1,024 numbers) so that similar meanings are close together.
- **Vector index**: an approximate-nearest-neighbour structure (**HNSW** is a layered graph that finds near neighbours without scanning everything) that returns the closest vectors fast.
- **Hybrid search** combines vector similarity with keyword search (BM25), because exact names, codes and numbers are poorly captured by embeddings.
- **Reranker**: a slower, more accurate model that reads the question and each of the top 50 to 100 candidates together, and reorders them. You pass the top 5 to 10 to the generator.
- **Generation** with the retrieved chunks in the prompt, plus an instruction to cite.

**Estimate.**

```
chunks            = 10M documents x 8 chunks = 80M chunks
vectors           = 80M x 1,024 dims x 2 bytes (FP16) = 164 GB raw. HNSW graph overhead raises it to about 250 GB.
                    int8 quantised vectors cut raw size to 82 GB. Either way it fits in memory across a few nodes.
embedding job     = 80M x 500 tokens = 40B tokens. A 0.3B embedding model: 2 x 0.3e9 x 4e10 = 2.4e19 FLOPs,
                    at 200 TFLOPS effective about 33 GPU-hours, about $94 at $2.82. Indexing is cheap.
rerank per query  = 100 candidates x 512 tokens = 51K tokens x 2 x 0.3e9 = 3e13 FLOPs, about 50 ms on one H100
generation        = 6,000-token prompt, 400-token answer
                    Sonnet 5.5: 6,000 x $2/M + 400 x $10/M = $0.016.  Haiku 5.5: $0.0006 + $0.0002 = $0.0008.
```

**The insight.** Embedding the corpus costs about a hundred dollars. The hard parts are **permissions, freshness and evaluation**, not vector maths.

**Architecture.**

1. **Ingestion:** connectors, text extraction, chunking, embedding, metadata (source, owner, ACL groups, timestamp, version). Idempotent, incremental by content hash.
2. **Permissions:** store each chunk's allowed groups. **Filter inside the search** (pre-filtering, so you retrieve only from allowed chunks), never after the fact. Post-filtering returns the top 10 and discards 9 of them, giving empty answers and, worse, leaking through ranking and citation counts. Re-sync ACLs on a short schedule, and revoke on user off-boarding immediately.
3. **Query path:** query rewriting, hybrid search with the ACL filter, rerank, build the prompt with citations, generate, verify that each citation supports its claim.
4. **Caching:** exact cache of query to results per ACL group, prefix cache for the stable instructions, never a cross-user semantic cache of answers.
5. **Freshness:** change-data-capture or webhooks feed incremental re-embedding. Show the document's date in citations.

**Evaluation.** Retrieval first: recall@k and MRR on labelled question-document pairs. Then generation: faithfulness (every claim supported by a retrieved chunk), answer relevance, citation precision, refusal correctness when nothing relevant exists. Add a **permission test suite**: seeded documents that user B must never retrieve, run on every release. Online: thumbs, citation clicks, "no answer" rate.

**Failure modes.** Stale ACLs, prompt injection inside documents (treat retrieved text as data, never as instructions), too-small chunks that lose context, too-large chunks that dilute relevance, embedding model changes that invalidate the whole index (version the index and migrate with dual-write).

**Long context or RAG?** See Debate 4.6.

## 3.5 Drill D4: an LLM gateway for 200 internal teams

**Prompt.** "Many teams call several model providers directly with their own keys. Centralise this. What do you build?"

**Why a gateway exists.** It is the single choke point where cost, safety, reliability and observability can be enforced (Book 5, Chapter 5).

**Functions.**

| Function | Design |
|---|---|
| **Identity and keys** | Virtual keys per team and per app. Provider keys live only in the gateway |
| **Budgets and rate limits** | Token-bucket limits in tokens, not requests. **Reserve the worst case** (`max_tokens` times output price plus input cost) before the call, refund the difference after |
| **Routing** | Stable model aliases (`fast`, `smart`) mapped to concrete models, so teams do not hard-code versions |
| **Fallback and retries** | Fallback chains with health scores. Retries with jitter. Same model on another provider first, a different model last, because a different model changes behaviour |
| **Caching** | Exact-match cache where safe. Preserve provider prefix caches by routing a project or session consistently |
| **Safety** | Input and output filters, PII redaction, a prompt-injection detector, per-team tool permissions |
| **Observability** | OpenTelemetry GenAI spans (model, tokens, latency, cost, cache hits), per-team dashboards, trace sampling with PII controls |
| **Streaming** | Server-sent events passed through without buffering, with correct handling of client disconnects |
| **Governance** | Audit log, retention policy, model allowlists per data classification |
| **Kill switches** | Per team, per model, per feature |

**Estimate.**

```
peak 1,500 requests/s, average stream lasts 10 s  -> 15,000 concurrent streaming connections
one gateway instance holds about 3,000 connections comfortably -> 5, so deploy 8 across zones (N+1 and rolling deploys)
added latency budget: under 10 ms at p99 (do not call a database on the hot path; keep keys and limits in memory, sync asynchronously)
```

**Availability maths.** Two independent providers at 99.5% give `1 − 0.005² = 99.9975%`. In reality failures correlate (shared cloud region, shared upstream, a bad model update), and a fallback changes the model's behaviour, so quote a lower number and measure it.

**Trade-offs.** Build versus buy (LiteLLM, Portkey, Kong and cloud gateways exist, Book 5 Chapter 5), a gateway as a new single point of failure (deploy it redundantly and fail open or closed by policy), and added latency (keep it thin).

## 3.6 Drill D5: a chat product for one million daily users

**Prompt.** "Capacity-plan a chat assistant with a million daily active users. Self-host or call an API?"

**Estimate.**

```
requests/day       = 1M users x 8 chats = 8M        average 93 requests/s,  peak (x3) = 278 requests/s
per request        = 1,500 input tokens (60% prefix-cached), 350 output tokens
time in system     = 0.2 s TTFT + 349 x 25 ms = 8.9 s
concurrency        = 278 x 8.9 ~ 2,500 sequences
8B FP8 model       : about 193 sequences per H100 at 25 ms TPOT   ->  2,500 / 193 = 13 replicas
                     x 1.33 for prefill share x 1.25 headroom     ->  about 22 H100s
KV memory          = 2,500 sequences x 1,700 tokens x 64 KB (8B with FP8 KV) = 272 GB in total,
                     about 12 GB per GPU, so KV is not the binding constraint here
self-host cost     = 22 x $2.82 x 730 h = $45K a month  ->  240M requests -> $0.00019 per request
API (Haiku 5.5)    = 600 uncached x $0.10/M + 900 cached x $0.01/M + 350 x $0.50/M = $0.00024 per request -> $59K a month
```

**Reading.** At this volume the two options **cost about the same**, and the self-hosted figure excludes engineers, on-call, evaluation and the quality gap to a hosted model. Autoscaling to follow the daily curve might cut the GPU bill to about $27K a month, and people cost then cancels the saving. So: **start on the API**, log everything, and move steps (not the whole product) to your own models when volume is several times higher, when latency or privacy demand it, or when a fine-tuned model clearly beats the API on your task. Re-run this arithmetic each quarter, because both the API price and the GPU price move.

**Design points.** Streaming responses; conversation memory with summarisation and a prefix-stable layout; per-user rate limits; a free tier on the cheapest model with an upgrade path; moderation; regional endpoints; graceful degradation (a smaller model under overload, not a 500); abuse detection.

## 3.7 Drill D6: inline code completion inside an IDE

**Prompt.** "Design the 'ghost text' completion that appears as a developer types. It must feel instant."

**The shape of the problem.** Requests are frequent, mostly wasted (a new keystroke cancels the previous request), tiny in output (10 to 40 tokens), and extremely latency-sensitive. This is the opposite of an agent.

**Latency budget (p50 under 250 ms).**

| Stage | Budget |
|---|---|
| Network round trip (regional endpoint, kept-alive connection) | 60 ms |
| Queueing | 10 ms |
| Prefill of the new part of the prompt (3B model, most of the file prefix cached) | 20 ms |
| Decode 20 tokens at about 6 ms | 120 ms |
| **Total** | **210 ms** |

**Design.**

- **Model:** a small code model (1B to 7B) trained for **fill-in-the-middle (FIM)**: the prompt carries the code before the cursor (prefix) and after it (suffix), and the model writes what goes between. A fine-tuned SLM is exactly the right tool (Book 2).
- **Context:** the current file around the cursor, plus snippets from open tabs and symbol definitions chosen from the repo map. Keep the prompt short and its beginning stable to reuse the prefix cache as the user types.
- **Client:** debounce keystrokes, cancel in-flight requests, show the suggestion only if it arrives in time, and cache the last suggestion so typing the suggested characters keeps it visible.
- **Serving:** speculative decoding with n-gram or prompt-lookup drafts (code repeats itself), early stop at a line or block boundary, request cancellation honoured by the engine so abandoned work frees the GPU, and low-batch settings tuned for latency.
- **Sizing method:** 100,000 active developers each requesting every 3 s while typing 40% of the time gives about 13,000 requests/s. If prefix caching leaves 300 new prompt tokens per request, that is 3.9M tokens/s of prefill, `3.9e6 × 2 × 3e9 = 2.3e16` FLOPs/s, roughly 40 H100s at 600 TFLOPS effective for prefill alone. Decode adds more, sized from measured tokens per second per GPU. Load-test before believing any of it.

**Evaluate.** Offline: exact-match and edit-similarity against held-out code with a hidden middle, and execution-based tests. Online: **acceptance rate**, characters accepted per hour, p95 latency, cancellation rate. Guard rails: license-safe training data, secrets never sent to the model, and an opt-out for sensitive repositories.

---

# Chapter 4. The debate guide

Architects are paid to choose between good options. In an interview, "it depends" is correct and worthless unless you say **on what**. Each debate below gives the strongest case for each side, the variable that decides it, and a sentence you can say. Practise by arguing the side you disagree with.

## 4.1 MoE versus dense

- **For MoE.** Compute per token follows active parameters, so a 671B model costs about 74 GFLOPs per token like a 37B dense model. More capacity per FLOP. Best quality per serving dollar **at scale**.
- **For dense.** Simple to serve, train, fine-tune and shard. Memory follows total parameters, and MoE decode reads far more bytes per token at moderate batch sizes. Predictable latency. Fits edge and single-GPU.
- **Decided by.** Batch size and who serves it. An expert is only compute-bound at about 295 tokens, which for top-8 of 256 means a global batch near 9,400. If you cannot fill that, you pay for 671 GB of memory and get dense-like speed or worse.
- **Say:** "MoE moves cost from FLOPs to memory and networking. It wins when someone can keep a very large batch flowing through expert-parallel GPUs, which is a hyperscaler or a provider, and it is often the wrong choice for a team serving a few hundred requests a minute."

## 4.2 Small model versus frontier API

- **For the SLM.** 10 to 30× cheaper per call, tens of milliseconds, private, tunable overnight, and the agent logs give you free training data.
- **For the API.** No GPUs, no on-call, improves for free every few months, handles the long tail, and the cheapest API tiers (Haiku-class at $0.10 per million input tokens) have raised the bar for self-hosting.
- **Decided by.** Volume against the break-even (about 19,000 calls a day against a Sonnet-class model, 450,000 against a Haiku-class model for the compaction example), whether the step is narrow and verifiable, and non-price needs (privacy, latency, offline).
- **Say:** "Start on the API to learn and to collect data. Move a step to an SLM when it is high-volume, narrow, verifiable and priced above break-even, and keep an escalation path to the big model."

## 4.3 Agent versus workflow

- **For agents.** Handle paths you cannot enumerate: explore, observe, recover. Needed for debugging and open-ended tasks.
- **For workflows.** Fixed steps with focused prompts, no growing diary. A 2-step workflow cost $0.029 against $0.522 for a 10-step agent (18×) in the Book 4 example. Easier to test, trace and bound.
- **Decided by.** Cost per success. The agent is worth its price only if `p_agent / p_workflow` exceeds the cost ratio. If the workflow already succeeds 90% of the time, an agent that costs 2.4× more can never pay for itself (maximum gain 1.11×).
- **Say:** "Workflow for the predictable spine, agent for the branch where the path depends on what it finds, and a hard budget on steps."

## 4.4 Colocated, chunked prefill, or PD disaggregation

- **For colocated with chunked prefill.** No extra network, no second pool, one scheduler setting, and good enough for most fleets.
- **For PD.** Fully removes prefill stalls from decode, scales the phases independently, and wins on goodput for long prompts under tight inter-token targets. DistServe reported up to 7.4× the requests.
- **Decided by.** Measured p99 inter-token latency and goodput at your scale, the KV transfer path (RDMA or NVLink, not PCIe), prompt lengths, prefix hit rate, and whether you can operate two pools.
- **Say:** "Chunked prefill and prefix caching first. PD when the measurements, not the diagrams, say the stalls and the coupled scaling cost more than the transfer and the operations."

## 4.5 Exact, prefix and semantic caching

- **Prefix cache.** Safe, always correct, saves 90% on repeated prefixes. The first thing to turn on. Fragile to prompt-layout mistakes.
- **Exact cache.** Safe for deterministic requests, low hit rate for natural language.
- **Semantic cache.** High hit rates on FAQ-style traffic. Dangerous when two near-identical questions need different answers, when answers depend on user or time, and across tenants.
- **Decided by.** The cost of a wrong hit. For a public FAQ bot, semantic caching is fine. For code, legal or personalised answers, it is a liability.
- **Say:** "I cache from the safest layer outward and stop where a wrong hit becomes expensive. I would never semantically cache across tenants."

## 4.6 RAG versus long context

- **For long context.** Simpler: no chunking, no index. The model sees everything and can reason across documents.
- **For RAG.** Cheaper and faster per query. A 1M-token prompt on a $2-per-million model costs $2.00 uncached, or about $0.20 with a cached read, against about $0.016 for an 8K-token RAG prompt. The KV cache for 1M tokens on a 70B-class model is about 320 GB for one user. Accuracy also degrades in very long contexts ("context rot"), and RAG gives citations and permission control.
- **Decided by.** Corpus size and churn, query volume, need for citations and ACLs, and whether the task needs cross-document synthesis.
- **Say:** "For one-off analysis of a few documents, put them in the context and cache them. For a large, changing, permissioned corpus asked thousands of questions a day, retrieve."

## 4.7 Build your own models or buy

- **For building.** Control, privacy, cost at very large volume, differentiation, and a behaviour no API offers.
- **For buying.** Speed to market, no ML infrastructure team, automatic improvement, and no retraining treadmill.
- **Decided by.** Whether the capability is your moat, the break-even, the hidden-cost checklist (evaluation, on-call, data pipelines, migration), and your team's size.
- **Say:** "Buy the commodity, build the narrow steps where you have unique data and volume, and keep the control plane model-independent so either choice can change."

## 4.8 Prompting, RAG or fine-tuning

- **Prompting** teaches instructions for free, instantly. **RAG** supplies knowledge that changes. **Fine-tuning** changes behaviour: format, style, tool-use discipline, narrow skills.
- **Order of effort:** prompt, then retrieval, then fine-tune, then distil or RL.
- **Decided by.** What is missing. If the model lacks facts, retrieve them. If it knows the facts but ignores the format, fine-tune. Fine-tuning for facts is the classic expensive mistake, since facts go stale and cannot be audited.
- **Say:** "RAG is for what the model should *know*, fine-tuning is for how it should *behave*."

## 4.9 Rewrite whole files or emit edits

- **For whole-file rewrite.** Simplest, no merge errors, best for small files.
- **For edits (search and replace, unified diff, lazy edit plus apply model).** A 3,000-token file edit becomes a 300-token snippet. Frontier output tokens fall by about 5×, and a fast apply model (1,000+ tokens per second) expands it. Preserves caches because unchanged files do not change.
- **Decided by.** File size, edit locality, and model reliability on the format (diff formats are brittle for weaker models).
- **Say:** "Output tokens are the slowest and most expensive tokens, so I make the expensive model write as few as possible and let a cheap specialised model do the mechanical expansion."

## 4.10 One strong model or a routed fleet

- **For one model.** Simple prompts, one set of failure modes, no cache loss from switching, easiest to operate.
- **For routing.** Steps differ enormously in difficulty and value. Lovable argues a model picker is a dead end and the control plane should assign parts of a build to different models. The saving in the Book 4 builder example is a further 78% beyond caching.
- **Decided by.** How heterogeneous your steps are, how much traffic you have, and whether you can afford the evaluation and operations that routing needs. Switching mid-conversation destroys the cache, so switch at step boundaries.
- **Say:** "Be model-independent, not model-indifferent. Start with one model and evaluation per step, then route the steps where the eval shows a cheaper model passes."

---

# Chapter 5. Glossary, A to Z

Entries give a one-line meaning and the place to learn it. "B3 Ch2" means Book 3, Chapter 2. Terms with no chapter reference are defined here or in the drills above.

**ACL (access control list).** The list of users or groups allowed to see a document. In RAG it must be enforced inside retrieval. (Chapter 3.4)

**Active parameters.** In an MoE, the parameters actually used for one token (37B of 671B in DeepSeek-V3). Sets compute per token. (B1 Ch3)

**Activation checkpointing.** Training trick: do not store every intermediate result, recompute them in the backward pass, trading about 30% extra compute for much less memory. (B2 Ch2)

**Adam / AdamW.** The standard optimiser. Keeps a running average of gradients and squared gradients per parameter, which is why training needs about 16 bytes per parameter. (B0 Ch2)

**AFD (attention-FFN disaggregation).** Serving attention and the FFN or experts on different GPU pools, since attention is memory-bound and experts are compute-heavier. (B3 Ch5.10, Ch11)

**Agent.** A loop in which a model chooses actions (tool calls), observes results and continues. An architecture, not a model type. (B4 Ch1)

**All-reduce / all-to-all.** Collective communication operations. All-reduce sums a tensor across GPUs (tensor and data parallelism). All-to-all sends different data to each GPU (expert parallelism). (B1 Ch4)

**Arithmetic intensity.** FLOPs performed per byte moved from memory. Compared with the hardware's ridge point to decide whether a workload is compute- or memory-bound. (B1 Ch1)

**Attention.** The mechanism by which each token takes a weighted blend of other tokens' information. Quadratic in sequence length in compute, linear in KV memory. (B0 Ch4)

**AWQ / GPTQ.** Post-training weight-quantization methods that protect the most important weights or minimise layer-wise error, usually to 4 bits. (B3 Ch8)

**Backpropagation.** Computing the gradient of the loss with respect to every parameter by applying the chain rule backwards through the network. (B0 Ch2)

**Bandit (multi-armed).** An algorithm that allocates traffic among options while learning which is best (UCB, Thompson sampling). (B6 Ch8)

**Batch API.** A provider mode with about 50% off for results returned within hours. (B4 Section 0)

**Bubble (pipeline).** Idle time at the start and end of each pipeline-parallel step, about `(p − 1) / (m + p − 1)` of the schedule for `p` stages and `m` microbatches. (B1 Ch4)

**Cache hit rate.** Fraction of input tokens served from a prefix cache. A first-class metric for agents. (B4 Ch1.4)

**Canary.** Sending a small share of live traffic (1 to 5%) to a new version, with automatic rollback. (B6 Ch8)

**Cascade.** Try a cheap model first, escalate to stronger ones on failure. Expected cost `c₁ + P(fail₁)(c₂ + …)`. Failures are correlated, so measure it. (B4 Ch2, B6 Ch7)

**Chinchilla.** The 2022 scaling-law result that, for a fixed compute budget, parameters and training tokens should grow together (about 20 tokens per parameter). Modern small models intentionally train far beyond it to make inference cheaper. (B2 Ch3)

**Chunked prefill.** Splitting a long prompt into pieces processed alongside decode steps, so streaming users are not stalled. (B3 Ch3)

**Compaction.** Summarising old agent history into a short note to shrink context. (B4 Ch1.5)

**Constrained decoding.** Masking invalid tokens at each step so output matches a grammar or JSON schema. Engines: XGrammar and others. (B3 Ch7)

**Context engineering.** Designing what goes into the context window, in what order, with what pruning, to maximise quality and cache hits (Manus, Anthropic). (B4 Ch1.5)

**Context parallelism (CP).** Splitting one very long sequence across GPUs. (B1 Ch4)

**Continuous batching.** Admitting new requests into the running batch at every decode step instead of waiting for the batch to finish. (B3 Ch3)

**Cost per success.** Cost per attempt divided by success rate. The right unit for comparing models and agents. (B4 Ch2)

**Data parallelism (DP).** Replicating the model on each GPU and splitting the data. (B1 Ch4)

**Decode.** The phase generating one token per step. Memory-bound. (B3 Ch1)

**Distillation.** Training a small model to imitate a larger one's outputs or probabilities. (B2 Ch6)

**DPO (direct preference optimisation).** Training on pairs of preferred and rejected answers with a simple classification-style loss, no separate reward model. (B2 Ch7)

**DualPipe.** DeepSeek's pipeline schedule that overlaps forward, backward and communication, shrinking the bubble. (B1 Ch3.8, Ch4)

**E2E@1.** End-to-end task success on the first attempt. (B6 Ch6)

**EAGLE / EAGLE-3.** Speculative-decoding drafters that predict from the target model's own hidden states. (B3 Ch6)

**Embedding.** A vector representing a token (inside the model) or a chunk of text (for search). (B0 Ch3)

**Epoch.** One pass over the training data. (B0 Ch2)

**EPLB (expert-parallel load balancer).** Replicates and places experts so GPUs receive similar load. (B3 Ch11)

**Expert parallelism (EP).** Placing different MoE experts on different GPUs and routing tokens between them with all-to-all. (B1 Ch4)

**FIM (fill-in-the-middle).** Training and prompt format where the model writes the code between a prefix and a suffix. Used for inline completion. (Chapter 3.7)

**FlashAttention.** An exact attention algorithm that tiles the computation in fast on-chip memory so the large attention matrix never goes to HBM. (B3 Ch3, B1 Ch1)

**FLOPs / FLOPS.** Floating-point operations (count) and per second (rate). Inference about `2N` per token, training about `6N`, with `N` the active parameters. (B0 Ch8)

**FP8 / FP4 / NVFP4 / MXFP4.** Low-precision number formats. Halve or quarter weight bytes against BF16, with block scaling factors to keep accuracy. (B3 Ch8)

**FSDP / ZeRO.** Sharding optimiser state, gradients and then parameters across data-parallel GPUs to fit larger models. (B1 Ch4, B2 Ch2)

**Gateway (LLM).** The proxy through which all model calls pass, enforcing budgets, routing, fallback, safety and logging. (B5 Ch5)

**Goodput.** Requests per second that meet both TTFT and TPOT targets. (B3 Ch1)

**Gradient.** The direction and size of the change to each parameter that reduces the loss. (B0 Ch2)

**GQA / MQA / MHA.** Grouped-, multi-query and multi-head attention: how many KV heads are shared among query heads. Fewer KV heads means a smaller cache. (B3 Ch2)

**GRPO.** An RL method that samples a group of answers per prompt and uses each answer's reward relative to the group, with no critic model. (B2 Ch7)

**Guardrail metric.** A metric that must not regress in a release, such as security findings or cost per build. (B6 Ch8)

**HBM.** High-bandwidth memory on the GPU package. Holds weights and the KV cache. (B1 Ch1)

**HNSW.** A graph-based approximate-nearest-neighbour index for vector search. (Chapter 3.4)

**Idle cost.** What you pay for GPUs that are provisioned but not busy. (B4 Ch3)

**ITL / TPOT.** Inter-token latency and time per output token: the gap between streamed tokens. (B3 Ch1)

**KV cache.** Stored keys and values of all earlier tokens so they are not recomputed. (B3 Ch2)

**KV-aware routing.** Sending a request to the replica holding the longest matching cached prefix. (B3 Ch4)

**KV tiering.** Moving cold KV blocks from GPU to CPU memory to SSD. LMCache and Mooncake do this. (B3 Ch4)

**Little's law.** Concurrency equals arrival rate times time in system. The basis of capacity planning. (B3 Ch1.7)

**LoRA / QLoRA.** Training small low-rank adapter matrices on a frozen base (LoRA), optionally over a 4-bit quantized base (QLoRA). Adapters can be swapped per request. (B2 Ch5)

**Loss.** A number measuring how wrong the model is. For language models, cross-entropy on the next token. (B0 Ch3)

**Lazy edit.** An edit that writes only the changed lines with a marker such as `// ... existing code ...`, expanded to a full file by an apply model. (B6 Ch3)

**Medusa.** Speculative decoding with extra prediction heads on the target model. (B3 Ch6)

**MFU / MBU.** Model FLOPs utilisation and memory-bandwidth utilisation: achieved share of peak compute or peak bandwidth. Training is judged by MFU, decode by MBU. (B1 Ch1)

**MLA (multi-head latent attention).** DeepSeek's attention that caches a compressed latent per token, about 57× fewer values than full MHA. (B3 Ch2.6)

**MoE.** Mixture of experts: many FFN experts with a router choosing a few per token. (B1 Ch3)

**MTP (multi-token prediction).** Training the model to predict more than one future token, usable as a built-in speculative draft. (B3 Ch6)

**Muon.** An optimiser that orthogonalises each weight matrix's momentum update. The Moonlight paper reports about 2× the compute efficiency of AdamW in compute-optimal training, with a more nuanced picture after fine-tuning. (B2 Ch2.6)

**NIXL / Mooncake / LMCache.** KV-transfer and KV-storage libraries used for PD disaggregation and tiering. (B3 Ch4, Ch5)

**NVLink / InfiniBand / RDMA.** Fast GPU-to-GPU links inside a node (NVLink), between nodes (InfiniBand), and direct memory access across the network (RDMA). (B1 Ch1, Ch4)

**OpenTelemetry GenAI conventions.** Standard span and metric names for LLM calls. (B5 Ch6)

**Orchestrator (inference).** A layer above engines that routes, scales and disaggregates: NVIDIA Dynamo, llm-d, KServe. (B3 Ch9)

**PagedAttention.** Storing the KV cache in fixed-size blocks mapped through a table, like virtual memory, which eliminates fragmentation. (B3 Ch3)

**pass@k / pass^k.** Probability that at least one of `k` attempts succeeds, and that all `k` do. pass^k measures reliability. (B6 Ch6)

**PD disaggregation.** Running prefill and decode on separate GPU pools and transferring the KV cache. (B3 Ch5)

**Pipeline parallelism (PP).** Splitting layers across GPUs in stages, with microbatches to keep them busy. (B1 Ch4)

**Prefill.** Processing the prompt in one parallel pass. Compute-bound. (B3 Ch1)

**Prefix caching.** Reusing KV blocks for requests that share a beginning (vLLM's automatic prefix caching, SGLang's RadixAttention). (B3 Ch4)

**Quantization.** Storing numbers in fewer bits. (B3 Ch8)

**RadixAttention.** SGLang's radix-tree structure for finding and sharing cached prefixes. (B3 Ch4)

**RAG.** Retrieval-augmented generation: fetch relevant text and put it in the prompt. (Chapter 3.4)

**Reranker.** A model that reorders retrieved candidates by reading the query and each candidate together. (Chapter 3.4)

**Ridge point.** The arithmetic intensity where a GPU switches from memory- to compute-bound, about 295 FLOPs per byte in BF16 on an H100. (B1 Ch1)

**RLVR.** Reinforcement learning with verifiable rewards: the reward is checked by code (tests pass, answer matches), not by a human or a learned model. (B2 Ch7, B0 Ch5)

**Roofline.** The chart of achievable FLOPs against arithmetic intensity, capped by memory bandwidth on the left and peak compute on the right. (B1 Ch1)

**RoPE.** Rotary position embeddings: encode position by rotating query and key vectors. (B0 Ch4)

**Router (MoE).** The small network that scores experts for each token. (B1 Ch3)

**Router (application).** A component choosing which model handles a request: rules, a classifier, an SLM, or a cascade. (B4 Ch4)

**Sandbox.** An isolated environment (often a microVM) where generated code is run and verified. (B6 Ch4)

**Scaling laws.** Empirical formulas relating loss to parameters, data and compute. (B2 Ch3)

**Semantic cache.** A cache keyed by embedding similarity of the question. (B4 Ch4.2)

**SFT.** Supervised fine-tuning on example prompts and ideal responses. (B2 Ch4)

**Sliding-window attention.** Attending only to the last `W` tokens in some layers, which caps their KV. (B3 Ch2)

**SLM.** Small language model: a model small enough to run on a single consumer device or a small slice of a GPU, typically under about 10B parameters. (B2 Ch9)

**Slopsquatting.** Attackers registering package names that models hallucinate. (B6 Ch4)

**Speculative decoding.** A cheap draft proposes several tokens, and the target verifies them in one pass. Lossless. (B3 Ch6)

**Speculative edits.** Speculative decoding where the original file is the draft. (B3 Ch6.7)

**Tensor parallelism (TP).** Splitting each layer's matrices across GPUs, with an all-reduce per layer. Needs NVLink. Lowers latency. (B1 Ch4)

**Thompson sampling.** A bandit that samples each arm's success rate from its posterior and picks the largest. (B6 Ch8)

**Token.** A piece of text, about 0.75 English words, that the model reads and writes. (B0 Ch3)

**TTFT.** Time to first token: queueing plus prefill. (B3 Ch1)

**Tool-result clearing.** Removing used tool outputs from the context. Do it in batches to protect the cache. (B4 Ch1.5)

**Warm pool.** Pre-started sandboxes ready for instant use. (B6 Ch4)

**xPyD.** `x` prefill instances and `y` decode instances. (B3 Ch5.5)

**XGrammar.** An efficient engine for grammar-constrained decoding. (B3 Ch7)

---

# Chapter 6. Cheat sheets

Print this chapter. Read it the evening before and the morning of an interview.

## 6.1 Sixteen formulas

```
KV bytes per token         = 2 x layers x kv_heads x head_dim x bytes per value
weights memory             = parameters x bytes per parameter
decode ceiling (per seq)   = memory bandwidth / (weight bytes + KV bytes read per step)
prefill time               = 2 x N x prompt tokens / (MFU x peak FLOPS)
inference FLOPs per token  = 2 x active parameters
training FLOPs             = 6 x active parameters x training tokens
training memory (Adam)     = about 16 bytes x parameters + activations
E2E latency                = TTFT + (output tokens - 1) x TPOT
concurrency (Little)       = arrival rate x time in system
speculative decoding       : E = (1 - a^(g+1)) / (1 - a)      speedup S = E / (g x c + 1)
MoE compute-bound batch    = ridge tokens x experts / top-k   (about 295 x 256 / 8 = 9,400)
agent input tokens         = T x P0 + delta x T(T-1)/2        (quadratic in steps)
cost per success           = cost per attempt / success rate
self-host break-even       : N* = (F/m + I + P) / (v_api - v_slm)
reserve instead of on-demand when utilisation u > reserved price / on-demand price
GPU cost per M tokens      = $/GPU-hour / (tokens/s x 3,600) x 1e6 / utilisation
```

Plus the two evaluation formulas: `pass^k = C(c,k) / C(n,k)`, `pass@k = 1 - C(n-c,k) / C(n,k)`, and UCB1 `mean + sqrt(2 ln N / n)`.

## 6.2 Numbers worth knowing cold

| Quantity | Value |
|---|---|
| Bytes per parameter | FP32 4, BF16 2, FP8 1, 4-bit about 0.53 with scales |
| 8B model, BF16 / 70B, FP8 | 16 GB / 70 GB |
| KV per token, BF16 | Llama 3 8B 128 KB; Llama 3 70B 320 KB; DeepSeek-V3 (MLA) about 69 KB |
| Tokens per word | about 1.33 in English |
| H100 | 80 GB, 3.35 TB/s, 989 TFLOPS BF16, ridge about 295 FLOPs per byte |
| H200 / B200 / B300 | 141 GB, 4.8 TB/s / 192 GB, 8 TB/s / 288 GB, 8 TB/s, 15 PFLOPS dense FP4 |
| Rubin | 288 GB HBM4, up to 22 TB/s, about 50 PFLOPS NVFP4 inference |
| Decode ceiling, 8B BF16, one sequence | H100 about 209 tok/s; B300 about 498; Rubin about 1,370 |
| NVLink vs a 400 Gb/s network | about 450 GB/s against 50 GB/s |
| Prefill, 3,000 tokens, 8B on H100 | about 80 ms. Decode of 500 tokens at 13 ms is about 6.5 s |
| Concurrent 8B FP8 streams per H100 at 25 ms TPOT | about 190 (7,700 tokens/s in aggregate) |
| Speculative decoding at a = 0.8, g = 4, c = 0.05 | 3.36 tokens per pass, 2.8× speedup |
| KV transfer, 10K tokens, 70B | about 3 GB, 60 to 65 ms at 400 Gb/s |
| Output price against input price | 4 to 5× |
| Cache read / write (Anthropic) / batch | about 0.1× input / 1.25× (5 min) or 2× (1 h) / 0.5× |
| Agent input to output tokens | about 100 to 1 (Manus) |
| DeepSeek-V3 | 671B total, 37B active, 256 routed plus 1 shared experts, top-8, 14.8T tokens, 2.788M H800 GPU-hours |
| DeepSeek serving | 32 prefill GPUs and 320 decode GPUs (V3) |
| Llama 3 405B training run (Meta) | 466 interruptions in 54 days (47 planned, 419 unexpected), about 78% of the unexpected ones from hardware |
| Self-hosted 8B FP8 on H100 | about $0.10 per million output tokens at 100% utilisation, about $0.25 at 40% |
| GPU rental index, 10 Oct 2026 | H100 $2.82, H200 $3.43, B200 $5.93, B300 $6.71 per GPU-hour |
| Lovable (from its own posts) | about half a billion events appended on a weekday; over a billion tokens a minute routed |

## 6.3 The price table (28 November 2026, verify before quoting)

| Model | Input per M | Output per M | Cache read |
|---|---|---|---|
| Claude Haiku 5.5 | $0.10 | $0.50 | about 0.1× |
| Claude Sonnet 5.5 | $2 | $10 | 0.1× (some trackers say 0.05×) |
| Claude Opus 5.5 | $4 | $20 | as above |
| Claude Fable 5.2 | $8 | $40 | as low as 0.025× |
| GPT-5.5 | $5 | $30 | $0.50 |
| GPT-6.1 Sol (short prompts) | $2 | $10 | $0.10 |

Anthropic cache write: 1.25× input (5 minutes) or 2× (1 hour). OpenAI caches automatically with no write premium. Batch halves both rates. Trackers disagree on a few cache multipliers, so check the provider page.

## 6.4 Symptom to first fix

| Symptom | First thing to try | Why |
|---|---|---|
| High TTFT on long prompts | Prefix caching, stable prompt layout, chunked prefill | Avoid or shrink prefill |
| p99 inter-token latency spikes | Chunked prefill, then PD disaggregation | Prefill is stalling decode |
| GPU memory is free but throughput is low | More concurrent sequences, quantize weights | Decode is memory-bound and batching amortises weight reads |
| Out of memory at long context | FP8 KV, a GQA or MLA model, lower max context, more tensor parallelism | KV cache scales with context times users |
| Agent bill is too high | Tokens by source, then cache and prune | Quadratic input growth |
| Cache hit rate collapses | Check the prefix for timestamps, IDs, key order, changing tool lists | Any early change invalidates everything after it |
| File edits are slow and expensive | Lazy edits, an apply model, speculative edits | Output tokens are the slow ones |
| Invalid JSON or tool calls | Constrained decoding | Output is valid by construction |
| Quality drops after quantization | FP8 before INT4, AWQ or GPTQ, keep sensitive layers in higher precision, re-run evals | Outliers carry signal |
| GPU idle overnight | Autoscale on queue depth, batch fill, multi-LoRA, spot | Utilisation sets cost per token |
| Insecure generated apps | Registry recipes, generated RLS, two-user isolation test | Do not let the model improvise security |
| Regression after a model upgrade | Golden suite, shadow, canary, rollback triggers | Prove before ramping |
| Router sends hard tasks to a weak model | Measure under-routing, lower the escalation threshold | Failures cost more than over-routing |

## 6.5 Model per step (starting point, then verify with your evals)

| Step | Start with | Escalate to |
|---|---|---|
| Intent and complexity router | SLM or rules | Mid-tier on low confidence |
| Planner | Frontier | None |
| Code generation | Strong cheaper model | Frontier on verifier failure |
| Edit apply | Fine-tuned 7B to 8B with speculative edits | Mid-tier |
| Error repair | Mid-tier | Frontier on the second failure |
| Security and schema review | Frontier plus deterministic checks | Human |
| Summaries, titles, commit messages | SLM | Mid-tier |

## 6.6 The evening-before card

1. Decode is **memory-bound**, prefill is **compute-bound**. Everything follows.
2. The KV cache, not the weights, limits users. Know your bytes per token.
3. Agents are quadratic in steps, input-heavy, and cache-friendly. **Cache first.**
4. PD buys **goodput under latency targets**, at the price of a KV transfer and complexity.
5. Speculative decoding is **lossless** and best at **low batch**.
6. MoE saves FLOPs, not memory. It needs big batches.
7. SLMs fit **narrow, frequent, verifiable** steps. Compare against the cheapest API, not the first one.
8. Training is **not** one-time.
9. Compare models by **cost per success**, **pass^k**, slices and security, with confidence intervals.
10. Be **model-independent**, switch models at step boundaries, release with shadow, canary and rollback.
11. Numbers, mechanism, trade-off, measurement, failure mode. Four beats. Say "I don't know, here is how I'd find out" when needed.

---

# Chapter 7. A 14-day study plan

About two to three hours a day. Each day has three jobs: **Read** (the chapters), **Do** (on paper, no calculator beyond arithmetic), **Say** (out loud, timed, ideally recorded). Skipping "Say" is the most common reason people still stumble in the room.

| Day | Read | Do (paper) | Say (out loud, timed) |
|---|---|---|---|
| 1 | Book 0 Chapters 1 to 4 | Book 0 Exercise E1 (parameters from a config) | Attention and the generation loop in 60 seconds |
| 2 | Book 0 Chapters 5 to 9 | Remaining Book 0 exercises | The training pipeline using the school analogy |
| 3 | Book 1 Chapters 1 and 2 | Decode ceiling for three models on three GPUs | Answer 2.2 (prefill, decode, memory-bound) |
| 4 | Book 1 Chapters 3 and 4 | MoE compute-bound batch; choose TP, PP, EP for a 70B on 8 GPUs | Answer 2.5 (MoE and DeepSeek) |
| 5 | Book 3 Chapters 1 and 2 | KV sizing for 100 users; Little's law capacity plan | Answer 2.1 (KV cache) |
| 6 | Book 3 Chapters 3 to 5 | PD sizing xPyD; KV transfer time at 400 Gb/s | Answer 2.3 (PD) |
| 7 | Book 3 Chapters 6 to 8; **review week 1** | Speculative speedup table by hand; quantized memory for a 70B | Answer 2.4 (speculative decoding) |
| 8 | Book 4 Chapters 1 to 3 | Agent cost with and without cache; break-even `N*` | Answers 2.7 and 2.8 |
| 9 | Book 4 Chapters 4 to 6; Book 2 Chapters 9 and 10 | Cascade expected cost; the builder cost comparison | Answers 2.9 and 2.6 |
| 10 | Book 2 Chapters 4 to 7 | LoRA memory arithmetic; GRPO group advantage on a toy example | One sentence plus one failure mode each for SFT, LoRA, distillation, DPO, GRPO |
| 11 | Book 5 Chapters 1 to 7 | Write SLOs and alerts for a chat service | Drill D4 (gateway) |
| 12 | Book 6 Chapters 1 to 5 | Draw the builder pipeline from memory with contracts | Answer 2.10 (design Lovable) |
| 13 | Book 6 Chapters 6 to 9 | pass^k and pass@k from counts; UCB by hand; the four-model table | Answer 2.11 (evaluate four models) |
| 14 | This book, Chapters 3, 4 and 8 | Drills D1 and D5 against a 45-minute timer | A full mock round with a friend; record it and listen back |

**If you have three days.** Day A: Book 3 Chapters 1, 2, 4, 5, 6 and Answers 2.1 to 2.4. Day B: Book 1 Chapters 1 and 3, Book 4 Chapters 1 to 3 and Answers 2.5, 2.7, 2.8. Day C: Book 6 Chapters 1, 6, 7, this book's Chapter 3 drills D1 and D5, and the evening-before card.

**If you only have a day.** Read Chapter 6 of this book, Answers 2.1 to 2.11, and practise saying five of them out loud.

> **Tip: teach it.** The cheapest accurate test of understanding is explaining a topic to someone who does not know it. If you cannot explain PD disaggregation to a friend in two minutes with the restaurant analogy, you do not yet own it.

---

# Chapter 8. Mock interview: forty rapid questions

Cover the answers and say each aloud in one or two sentences. These come last, as in every book.

**Q1. KV cache size formula?** `2 × layers × KV heads × head dim × bytes per value`, per token.

**Q2. Why is decode memory-bound?** Each step reads all the weights (and the cache) to produce one token per sequence, about one FLOP per byte against a ridge near 295.

**Q3. Why is prefill compute-bound?** Thousands of prompt tokens share each weight read, so intensity is in the thousands.

**Q4. What is goodput?** Requests per second that meet both the TTFT and the TPOT targets.

**Q5. Decode ceiling for an 8B BF16 model on an H100?** `3.35 TB/s ÷ 16 GB ≈ 209` tokens per second per sequence.

**Q6. What does GQA do?** Shares each K and V head across a group of query heads, shrinking the cache (8× for Llama 3 70B against MHA).

**Q7. What is MLA?** DeepSeek's attention that caches one compressed latent per token per layer (about 69 KB per token in V3), reconstructing K and V on the fly or absorbing the up-projections.

**Q8. What is PagedAttention?** The KV cache stored in fixed-size blocks mapped by a table, so there is no fragmentation and blocks can be shared.

**Q9. What is continuous batching?** New requests join the running batch at every decode step instead of waiting for a whole batch to finish.

**Q10. Why chunked prefill?** It splits a long prompt into pieces mixed with decode, so streaming users are not frozen.

**Q11. When is PD not worth it?** Small fleets, slow interconnect, high prefix-cache hit rates, TTFT-bound traffic, or a team that cannot run two pools.

**Q12. What must be true for a prefix cache hit?** The beginning of the prompt must be token-for-token identical, so keep stable content first and volatile content last.

**Q13. Speculative speedup at α 0.8, γ 4, c 0.05?** `E = 3.36` tokens per pass, `S = 3.36 / 1.2 = 2.8×`.

**Q14. Is speculative decoding lossless?** Yes. The accept-or-resample rule makes the output distribution exactly the target's.

**Q15. Why does it help less at large batch?** Verifying `γ + 1` tokens per sequence pushes the target toward the ridge, so the extra tokens stop being free.

**Q16. What are speculative edits?** Speculative decoding with the original file as the draft, so unchanged regions are accepted in long runs.

**Q17. DeepSeek-V3 total and active parameters?** 671B total, 37B active.

**Q18. Why does MoE need large batches?** Each expert sees about `B / 32` tokens with top-8 of 256, and needs about 295 to be compute-bound, so about 9,400 tokens per step.

**Q19. What is expert collapse?** The router favours a few experts, which train faster and attract more tokens. Prevent it with balance losses or bias updates.

**Q20. TP, PP and EP?** TP splits matrices inside layers (an all-reduce per layer, needs NVLink), PP splits layers into stages (small activations, bubbles), EP puts experts on different GPUs (all-to-all).

**Q21. Training memory per parameter with mixed-precision Adam?** About 16 bytes: BF16 weights and gradients, plus FP32 master weights and two moments.

**Q22. Training FLOPs?** About `6 × active parameters × tokens`.

**Q23. LoRA in one sentence?** Freeze the base and train a low-rank update `ΔW = BA`, a small fraction of the parameters.

**Q24. QLoRA?** LoRA on top of a base model stored in 4 bits.

**Q25. DPO versus GRPO?** DPO is an offline loss on preferred and rejected pairs. GRPO is online RL that scores a group of sampled answers per prompt by a verifier and uses each reward relative to the group.

**Q26. Distillation versus SFT?** Distillation trains on a teacher's outputs or probabilities, so the labels carry the teacher's judgement.

**Q27. When do SLMs fail?** Open-ended planning, novel problems, broad knowledge, long-context reasoning, and multi-step recovery.

**Q28. Agent input tokens over `T` steps?** `T·P₀ + δ·T(T−1)/2`, quadratic in `T`.

**Q29. Anthropic cache multipliers?** Write 1.25× (5 minutes) or 2× (1 hour), read about 0.1×.

**Q30. Cost per success?** Cost per attempt divided by the success rate.

**Q31. Self-host break-even?** `N* = (F/m + I + P) / (v_api − v_slm)`: fixed monthly costs divided by the per-call saving.

**Q32. When is a semantic cache dangerous?** When a wrong hit is costly, when answers depend on user or time, and across tenants.

**Q33. What does an LLM gateway do?** One choke point for keys, budgets, routing, fallback, caching, safety and observability.

**Q34. pass@k versus pass^k?** At least one of `k` succeeds versus all `k` succeed. pass^k measures reliability for user-facing agents.

**Q35. Model-independent versus model-indifferent?** Keep the architecture swappable, but tune instructions, tools and context per model.

**Q36. Why switch models only at step boundaries?** Switching mid-trajectory cold-starts the cache and forces history to be compressed.

**Q37. What did CVE-2025-48757 teach?** Generated apps shipped without proper row-level security and exposed data, so generate policies with every table and test isolation automatically.

**Q38. What is slopsquatting?** Attackers registering package names that models hallucinate, so verify dependencies against an allowlist.

**Q39. The agent bill doubled overnight. First step?** Tokens by source and the cache hit rate, then check recent prompt, tool or model changes.

**Q40. The four-model method in one sentence?** Decompose into steps, build step and task evals, run each model several times under equal budgets with per-model prompts, report success, pass^k, cost per success and slices with confidence intervals, assign by step with a cascade, then shadow, canary and re-evaluate on every new model.

---

# Chapter 9. Sources

Inline links appear throughout Books 0 to 6. This is the consolidated list of the main ones, grouped. Prices and hardware figures are third-party tracker data from October to November 2026 and move quickly: check the provider's own page before quoting a number to anyone.

**Papers and technical reports**

- Kwon et al., [PagedAttention](https://arxiv.org/abs/2309.06180). Zheng et al., [SGLang](https://arxiv.org/abs/2312.07104). Agrawal et al., [Sarathi-Serve](https://arxiv.org/abs/2403.02310). Zhong et al., [DistServe](https://arxiv.org/abs/2401.09670). [Mooncake](https://github.com/kvcache-ai/Mooncake).
- Li et al., [EAGLE-3](https://arxiv.org/abs/2503.01840).
- [DeepSeek-V3 technical report](https://arxiv.org/abs/2412.19437). [Meta, The Llama 3 herd of models](https://arxiv.org/abs/2407.21783). [Kimi Linear](https://arxiv.org/abs/2510.26692). [Moonlight and Muon](https://arxiv.org/abs/2502.16982).
- [Pretraining LLMs with NVFP4](https://arxiv.org/abs/2509.25149). [FP4 All the Way](https://arxiv.org/abs/2505.19115).
- Belcak et al., [Small Language Models are the Future of Agentic AI](https://arxiv.org/abs/2506.02153).
- [EchoLeak](https://arxiv.org/abs/2509.10540) and [CaMeL](https://arxiv.org/abs/2503.18813) for agent security.

**Company and project engineering posts**

- Lovable: [The model picker is a dead end](https://lovable.dev/blog/the-model-picker-is-a-dead-end), [How Lovable's agents work together](https://lovable.dev/blog/how-lovable-agents-work-together), [Routing billions of tokens per minute](https://lovable.dev/blog/routing-billions-of-tokens-per-minute), [Faster previews](https://lovable.dev/blog/faster-previews-oj), [How Lovable secures connected data](https://lovable.dev/blog/how-lovable-secures-connected-data).
- Manus: [Context engineering for AI agents](https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus).
- Cursor: [Instant apply](https://cursor.com/blog/instant-apply) and [Fireworks on Cursor](https://fireworks.ai/blog/cursor). [Morph fast apply](https://morphllm.com/fast-apply-model).
- vLLM: [Disaggregated serving guide, 29 September 2026](https://vllm.ai/blog/2026-09-29-disaggregated-serving-guide). Hugging Face: [DeepSeek-V4](https://huggingface.co/blog/deepseekv4). NVIDIA: [Dynamo](https://developer.nvidia.com/blog/nvidia-dynamo-1-production-ready) and [Rubin](https://developer.nvidia.com/blog/inside-nvidia-rubin-gpu-architecture-powering-the-era-of-agentic-ai/).
- [MLflow 3](https://mlflow.org/docs/3.5.0/genai/mlflow-3/).

**Prices, hardware and incidents (third-party, volatile)**

- API prices: [Requesty on Claude](https://www.requesty.ai/blog/claude-api-pricing), [Requesty on OpenAI](https://www.requesty.ai/blog/openai-api-pricing), [Morph](https://www.morphllm.com/anthropic-api-pricing), [Getmaxim](https://www.getmaxim.ai/articles/claude-api-pricing/), [GLBGPT](https://www.glbgpt.com/hub/gpt-5-5-pricing).
- GPUs: [IntuitionLabs pricing](https://intuitionlabs.ai/articles/nvidia-ai-gpu-pricing-guide), [IntuitionLabs specs](https://intuitionlabs.ai/articles/nvidia-data-center-gpu-specs), [Spheron on B300](https://www.spheron.network/blog/nvidia-b300-blackwell-ultra-guide/), [Uvik](https://uvik.net/blog/gpu-price-index/), [Neurohive](https://neurohive.io/en/guides/cloud-gpu-pricing/).
- Security incidents: [CVE-2025-48757 record](https://www.sentinelone.com/vulnerability-database/cve-2025-48757/), [Superblocks analysis](https://www.superblocks.com/blog/lovable-vulnerabilities). The April 2026 Lovable incident write-ups ([Bastion](https://bastion.tech/blog/lovable-april-2026-data-breach/)) are third-party and should be verified before you cite them.

**Before an interview, refresh these** (they change fastest): API prices and any new model tiers, GPU rental rates, the current vLLM, SGLang and Dynamo versions and what they support, new open-weight releases (DeepSeek, Qwen, Kimi, gpt-oss and successors), and any new Lovable, Cursor or Anthropic engineering posts.

---

*End of Book 7. Series order: 0, 1, 3, 4, 2, 5, 6, 7. Questions live at the end of each book, and this book is the rehearsal room for all of them.*

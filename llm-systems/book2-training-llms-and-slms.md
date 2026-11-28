# Book 2. Training LLMs and SLMs: Pretraining, Post-Training, Distillation, RL and Shipping Small Models

*Part of the series "LLM Systems Engineering". Layer of the stack: training and specialisation.*

This book follows a model's whole life before it serves a single user: how trillions of tokens become a base model, how a cluster of thousands of GPUs survives a two-month run, how scaling laws decide the size and data budget, and then everything you can do **yourself**: supervised fine-tuning, LoRA and QLoRA, distillation, preference optimisation, reinforcement learning with verifiable rewards, and the full pipeline for turning a frontier model's logged calls into a small specialist.

You were asked how to use SLMs and how to train them. The practical answer sits in Parts B and C. Part A explains the machinery underneath, so the choices in B and C make sense and you can debate them.

**Prerequisites:** Book 0 (backpropagation, tokens, attention, scaling-law intro) and Book 1 (parameter and FLOP maths, parallelism). Book 3 covers serving the result.

> **The school analogy, used throughout.** Pretraining is *reading the whole library*. SFT is an *apprenticeship*: watching an expert and copying. Preference tuning is a *teacher saying which of two answers is better*. RL with verifiable rewards is *homework with an answer key and many attempts*. Distillation is *copying the professor's notes*. LoRA is *sticky notes in the margins instead of rewriting the textbook*.

**Contents**

*Part A. Pretraining and scale*
1. The pretraining pipeline: data, tokenizer, recipe and run economics
2. Distributed training in practice: parallelism layouts, numerics, optimisers, stability and failure
3. Scaling laws and compute budgeting

*Part B. Post-training you can do yourself*
4. Supervised fine-tuning and data engineering
5. Training memory, LoRA, QLoRA and multi-LoRA serving
6. Knowledge distillation
7. Preference optimisation and RL with verifiable rewards (DPO, GRPO)
8. Tooling and recipes

*Part C. Small language models in practice*
9. What SLMs are good and bad at, and the 2026 landscape
10. The LLM-to-SLM pipeline
11. Project blueprints
12. Evaluating, deploying and maintaining SLMs

*Drills and interview questions*

---

# PART A. PRETRAINING AND SCALE

# Chapter 1. The pretraining pipeline: data, tokenizer, recipe and run economics

## 1.1 Intuition: three ingredients

> **Analogy: becoming fluent by reading.** To learn a language by immersion you need *lots of good text* (data), *time and effort to read it* (compute) and *a method for studying* (the recipe). Skimp on any one and the others can't compensate. Most of the gap between a good model and a great one is data quality, not a cleverer architecture.

## 1.2 Data: where 15 trillion tokens come from

Llama 3 pretrained on about 15 trillion tokens, DeepSeek-V3 on 14.8T. Scale intuition: 15T tokens is about 11 trillion words, equal to roughly **125 million books** of 90,000 words, read once.

**The pipeline from raw crawl to training mix:**

```
raw web crawl (petabytes)
  → text extraction (HTML → main content, drop boilerplate)
  → language identification
  → heuristic filters (length, symbol ratios, repetition, "bad words")
  → quality classification (a model scores each page; keep the top slice)
  → deduplication (exact hashes + near-duplicates)
  → PII and toxic-content removal
  → decontamination (remove text that overlaps evaluation benchmarks)
  → mixing (web, code, maths, books, papers, multilingual, synthetic) with chosen proportions
  → tokenisation and packing into fixed-length sequences
```

Typically only a small fraction (single-digit percent) of the raw crawl survives into the final mix.

**Quality filtering, the biggest lever.** Instead of hand rules, labs ask a strong LLM to rate a sample of pages for quality (for example "is this educational?"), train a small fast classifier on those ratings, and use it to score billions of pages (the FineWeb-Edu approach). Training on the top slice gives large benchmark gains per token.

**Deduplication, explained simply.** Repeated text makes models memorise instead of generalise. *Exact* duplicates are removed by hashing. *Near-duplicates* (the same article with a different header) are found with **MinHash**: represent each document as a set of word-shingles, compute `k` hash signatures per document, and treat two documents as duplicates if their estimated **Jaccard similarity** `|A ∩ B| / |A ∪ B|` exceeds about 0.8. Locality-sensitive hashing makes the search near-linear instead of comparing every pair.

**Code and maths.** Upsampled because they teach structured reasoning and help even non-coding tasks. **Synthetic data** (text rewritten, explained or verified by other models) now supplies a large share of high-quality tokens, with a risk of **model collapse** if you train on your own unfiltered outputs repeatedly, so labs use verification and diversity controls.

**Curriculum and annealing.** Near the end of training, the learning rate decays while the data mix shifts towards the best sources (clean, high-quality, long documents). Models also go through a **long-context extension** stage (for example from 8K to 128K tokens) on hundreds of billions of tokens at the end, because training on long sequences from the start is too expensive.

> **Tip: data beats architecture for small teams.** If you're training anything yourself, spend your effort on data quality and a clean evaluation. A 2% better data filter often beats a month of architecture tuning.

## 1.3 The tokenizer

Trained with BPE on a representative sample (Book 0, Chapter 3). Decisions: **vocabulary size** (100K–260K; bigger means shorter sequences but a larger embedding table), **digit and whitespace handling** (splitting digits individually helps arithmetic; preserving whitespace matters for code), **special tokens** (end-of-text, chat-role markers, tool-call markers, reasoning markers), and the **chat template**. Changing a tokenizer after pretraining is nearly impossible, and mismatched chat templates between training and serving are a top cause of "it worked in training and fails in production".

## 1.4 The recipe: decisions made before the big run

| Decision | Typical choice (2026) | Why |
|---|---|---|
| Architecture | Decoder-only transformer, RMSNorm, SwiGLU, RoPE, GQA or MLA; MoE at large scale; hybrid linear attention for long context | Book 0 Ch 7, Book 1 Ch 3 |
| Width/depth | Depth about 32–80 layers; width scales with size | Tuned by small-scale ablations |
| Context | Train at 4K–8K, extend to 128K–1M | Cost |
| Batch size | 4M–16M+ tokens per step | Larger batches use more GPUs in parallel up to a "critical batch size" |
| Optimiser | AdamW (β₁ 0.9, β₂ 0.95, weight decay 0.1, grad clip 1.0), or Muon | Chapter 2.6 |
| LR schedule | Warmup 1–2K steps, then cosine or warmup-stable-decay | Book 0 Ch 2.6 |
| Precision | BF16, increasingly FP8, NVFP4 on Blackwell | Chapter 2.5 |

**How labs choose without gambling the whole budget.** They train **dozens to hundreds of small models** (10M to 3B parameters) across settings, fit scaling curves, and extrapolate to the target size. **Hyperparameter transfer** methods (such as μP) keep good learning rates stable as width grows, so tuning on a small model transfers to a large one.

## 1.5 What a training step looks like

```
for step in 1..S:                                    # S ≈ 100K–1M steps
    batch = next(data_loader)                        # B tokens, e.g. 4M tokens = 1024 sequences × 4096
    logits = model(batch.inputs)                     # forward across all GPUs (parallelism!)
    loss = cross_entropy(logits, batch.targets)
    loss.backward()                                  # backward (about 2× the forward cost)
    clip_grad_norm_(model.parameters(), 1.0)
    optimizer.step(); scheduler.step(); optimizer.zero_grad()
    if step % N == 0: save_checkpoint(); run_quick_evals()
```

## 1.6 Run economics: the numbers behind famous models

```
Llama 3 405B:  N = 405B parameters, D ≈ 15.6T tokens
   FLOPs ≈ 6·N·D = 6 × 4.05e11 × 1.56e13 = 3.8e25                    (matches the ~3.8e25 reported)
   16,384 H100s at ~40% MFU (396 TFLOPS each):  3.8e25 / (16,384 × 3.96e14) ≈ 5.9e6 s ≈ 68 days
   (the paper reports roughly 30M GPU-hours, so slightly lower MFU and downtime push it to about 2.5 months)
   at $2.82 per GPU-hour rented: 30M × $2.82 ≈ $85M of compute (owners pay less; rental is the opportunity cost)

DeepSeek-V3:   active N = 37B, D = 14.8T:   6 × 3.7e10 × 1.48e13 = 3.3e24 FLOPs
   2.788M H800 GPU-hours (reported) at $2/h ≈ $5.6M for the final run only (no research, failed runs, data or salaries)
```

The two lessons: **compute scales with `N × D`**, and **active parameters are what count** for FLOPs (MoE), while **total parameters** determine memory.

---

# Chapter 2. Distributed training in practice

## 2.1 Putting the parallelisms together

Book 1, Chapter 4 explained each scheme in isolation. Real runs combine them, because each fixes a different wall:

```
                       data parallel (DP):  replicate the model across groups; split the batch; sync gradients
                       pipeline parallel (PP): split layers into stages across nodes
                       tensor parallel (TP):  split each matrix across GPUs inside a node (NVLink)
                       context parallel (CP): split very long sequences across GPUs
                       expert parallel (EP):  spread MoE experts across GPUs
total GPUs = TP × PP × DP × (CP) × (EP interacts with DP)
```

**An illustrative layout in the spirit of the Llama 3 paper (verify details in the paper):** a 405B model on 16,384 GPUs with TP = 8 (one node), PP = 16 (stages across nodes) and DP = 128: `8 × 16 × 128 = 16,384`. TP stays inside the NVLink domain, PP crosses nodes (small activations travel), and DP replicates the whole 128-GPU pipeline 128 times with ZeRO or FSDP-style sharding of optimiser state.

**Memory per GPU in that layout.** Each GPU holds `405B / (TP × PP) = 405B / 128 ≈ 3.2B` parameters. At 16 bytes per parameter that's 51 GB of weights, gradients and optimiser state, which fits in 80 GB with activation recomputation and some DP sharding.

## 2.2 Communication cost: why DP is cheap and TP is not

Gradient synchronisation in DP is an all-reduce of each GPU's shard of gradients. With 3.2B parameters per GPU in BF16, that's 6.3 GB per all-reduce. A ring all-reduce moves about `2 × 6.3 GB = 12.6 GB` per GPU over a 50 GB/s network link: about **0.25 seconds**, and because it's overlapped with the backward pass (as layers finish, their gradients start syncing), it's mostly hidden. TP, by contrast, needs two all-reduces per layer on the critical path, which is why it must run on NVLink (Book 1, Chapter 4.2).

## 2.3 Throughput and MFU

```
tokens per second per GPU = (peak FLOPS × MFU) / (6 × N_active)
H100 BF16 at 40% MFU = 396 TFLOPS:
   8B model:    396e12 / (6 × 8e9)    ≈ 8,250 tokens/s/GPU
   70B model:   396e12 / (6 × 70e9)   ≈   943 tokens/s/GPU
   405B model:  396e12 / (6 × 405e9)  ≈   163 tokens/s/GPU   → 16,384 GPUs ≈ 2.7M tokens/s → 15.6T tokens in ≈ 68 days
```

Where MFU is lost: exposed communication (pipeline bubbles, un-overlapped all-reduces), memory-bound operations (normalisation, element-wise), data-loading stalls, the optimiser step, checkpointing, restarts and stragglers. Well-tuned large runs land at 35–55% MFU. The Llama 3 paper reported 38–43% for its largest runs.

> **Tip: always compute the tokens-per-second you *should* get.** If your measured throughput is half the formula's number, you have a bug (data loader, a slow node, mis-sized micro-batches), not bad luck.

## 2.4 Activation memory and recomputation

Training stores intermediate activations for the backward pass, roughly `34 · d` bytes per token per layer with FlashAttention. **Activation checkpointing** stores only layer inputs and recomputes the rest during backward, cutting activation memory by about 10× for about 30% extra compute. Choose it when memory, not compute, limits your batch.

## 2.5 Numerics: BF16, FP8 and FP4

Lower precision means more FLOPS and less memory traffic, but a smaller dynamic range and precision.

- **BF16** (the default): same range as FP32, 8 bits of precision. Keep master weights and optimiser state in FP32.
- **FP8 training** (DeepSeek-V3): store and multiply in 8 bits with **fine-grained scaling**: one scale per 1×128 activation tile and per 128×128 weight block, calculated online, with higher-precision accumulation to avoid error build-up. DeepSeek's report shows FP8 matches BF16 quality at large scale.
- **NVFP4 pretraining (Blackwell)**: 4-bit values (E2M1) in blocks of 16 sharing an FP8 scale; **random Hadamard transforms** to spread outliers, **stochastic rounding** on gradients, round-to-nearest on forward passes, and a few sensitive layers kept in BF16. NVIDIA's study reports a 12B model reaching downstream accuracy comparable to an FP8 baseline (for example MMLU-Pro 62.58% versus 62.62%) ([Pretraining LLMs with NVFP4](https://arxiv.org/abs/2509.25149); related work: [FP4 All the Way](https://arxiv.org/abs/2505.19115)). Rubin's NVFP4 throughput (about 35 PFLOPS training) is designed around this.

> **Why it matters to you.** The same formats reach serving (Book 3, Chapter 8). A model trained or post-trained with quantisation awareness loses far less when quantised.

## 2.6 Optimisers

- **AdamW** is the baseline: per-parameter running averages of gradient and squared gradient plus decoupled weight decay.
- **Muon** (2024 onward) treats each 2-D weight matrix as a matrix, **orthogonalising** its momentum update (via a few Newton–Schulz iterations), which spreads learning across directions. The Moonlight paper reports about **2× computational efficiency versus AdamW** in compute-optimal training ([arXiv 2502.16982](https://arxiv.org/abs/2502.16982)), and the Kimi K-series models use Muon with a stabilising "QK-clip" variant. Subsequent work finds the picture more nuanced: after very large pretraining data budgets, AdamW-based fine-tuning can overtake Muon-based fine-tuning ([arXiv 2611.03633](https://arxiv.org/abs/2611.03633)), and switching optimisers between training stages has a cost ([arXiv 2610.22650](https://arxiv.org/abs/2610.22650)).
- **Practical rule for SLM fine-tuners:** use AdamW for SFT, LoRA, DPO and GRPO unless the model card says otherwise. If a base model was pretrained with Muon, expect to need a lower learning rate and some care.

## 2.7 Stability: loss spikes and how to survive them

Sudden jumps in loss or NaNs have a handful of usual causes: learning rate too high, a bad batch (corrupt or repetitive data), numerical overflow in attention logits or in low precision, and optimiser state corruption after a hardware fault. Standard defences: gradient clipping, **QK-norm** and logit soft-capping, z-loss on the output logits, careful initialisation, a lower peak learning rate, **skipping or re-shuffling** the offending batch, and **rewinding to an earlier checkpoint**. Monitor the **gradient norm**, per-layer activation statistics and loss on a fixed evaluation set. Spikes that recover are normal. Spikes that don't mean rewind.

## 2.8 Failure is normal: what 16,000 GPUs teach you

During a 54-day snapshot of Llama 3 405B pretraining on 16,384 H100s, Meta logged **466 job interruptions: 47 planned (maintenance) and 419 unexpected**. About **78% of the unexpected ones traced to hardware**, with GPUs and their HBM3 memory the largest category (58.7% of unexpected interruptions were GPU-related). That's a failure roughly **every three hours**, and the run still trained for more than 90% of the time ([Meta's report, via DCD](https://www.datacenterdynamics.com/en/news/meta-report-details-hundreds-of-gpu-and-hbm3-related-interruptions-to-llama-3-training-run/), [Tom's Hardware](https://www.tomshardware.com/tech-industry/artificial-intelligence/faulty-nvidia-h100-gpus-and-hbm3-memory-caused-half-of-the-failures-during-llama-3-training-one-failure-every-three-hours-for-metas-16384-gpu-training-cluster)).

At that scale reliability engineering is as important as the model:

- **Frequent, fast checkpoints** (asynchronous, to local NVMe, then to durable storage).
- **Automatic detection and restart** with health checks that cordon bad nodes.
- **Straggler detection**: one slow GPU slows all of them (synchronous training waits for the slowest).
- **Deterministic data loaders** that resume at the exact sample.

### How often should you checkpoint? (Young/Daly)

Let `C` be the time to write a checkpoint, `M` the mean time between failures. Checkpointing too often wastes time writing. Too rarely wastes time redoing work. The optimum interval is about

```
T_opt ≈ √(2 · C · M)
with C = 1 min (async) and M = 180 min:   T_opt = √360 ≈ 19 min
```

**Effective training time**, with restart time `R = 10 min`: `1 − C/T − (T/2 + R)/M = 1 − 1/19 − (9.5 + 10)/180 = 1 − 0.053 − 0.108 ≈ 84%`. Faster restarts, spare nodes held ready and cheaper checkpoints push this above 90%, which is what the Llama team achieved. **The checkpoint size matters too**: 405B parameters × 16 bytes ≈ 6.5 TB of training state, so you need sharded, parallel writes.

## 2.9 The cluster

- **Interconnect:** NVLink inside a node (about 900 GB/s per H100), InfiniBand or RoCE across nodes (400 Gb/s ≈ 50 GB/s per NIC, typically one per GPU), arranged in **rail-optimised** fat-tree topologies so GPU `i` on every node talks to the same switch rail.
- **Collective communication:** NCCL implements all-reduce, all-gather, reduce-scatter and all-to-all; its algorithm (ring, tree) and the network topology determine efficiency. Overlap communication with compute wherever possible.
- **Storage and data loading:** the dataset streams from a parallel file system or object store; shuffling and tokenised, packed shards avoid CPU bottlenecks.

## 2.10 Tips and traps

> **Tip: the smoke-test ladder.** Before a big run, climb: (1) overfit 8 examples to near-zero loss; (2) a 1-GPU run reproduces known loss curves; (3) 8 GPUs give the same loss as 1 at the same global batch; (4) a 64-GPU run hits your computed tokens/s; (5) kill a node on purpose and verify automatic recovery. Each rung catches a different class of bug for a tiny fraction of the cost of finding it at scale.
> **Trap: comparing loss across tokenizers.** Loss per token isn't comparable between models with different vocabularies. Compare **bits per byte** or downstream metrics.
> **Trap: forgetting that evaluation is part of the run.** Slow evals in the training loop can cost several percent of throughput.

---

# Chapter 3. Scaling laws and compute budgeting

## 3.1 The three questions

Scaling laws let you answer, with a pencil, questions that cost millions to answer by experiment:

1. *Given a compute budget `C`, what model size `N` and data `D` minimise loss?* (compute-optimal)
2. *Given a target quality, what's the cheapest way to reach it?*
3. *Given I'll serve this model for years, what size and data minimise **total** cost?* (inference-optimal)

## 3.2 The formulas, recapped

```
L(N, D) = E + A/N^α + B/D^β          (Chinchilla fit: E ≈ 1.69, A ≈ 406.4, B ≈ 410.7, α ≈ 0.34, β ≈ 0.28)
C_train ≈ 6·N·D
compute-optimal:  D ≈ 20·N,   N* = √(C / 120),   D* = 20·N*
```

## 3.3 Worked example: a fixed budget

You rent **256 H100s for 30 days**.

```
GPU-hours = 256 × 24 × 30 = 184,320                     cost at $2.82/h ≈ $520K
usable FLOPs = 184,320 × 3,600 × 989e12 × 0.40 (MFU) = 2.6e23

Compute-optimal:   N* = √(2.6e23 / 120) = 4.7e10 (47B parameters),   D* = 0.93T tokens
Inference-oriented (8B):  D = C / (6N) = 2.6e23 / (6 × 8e9) = 5.5T tokens (690 tokens per parameter)
```

Same budget, two very different models: a 47B model trained on 0.93T tokens, or an 8B model trained on 5.5T tokens. If you will serve it heavily, the 8B is the better product. That's the reason modern small models are trained far beyond the Chinchilla ratio.

## 3.4 Lifetime cost: when does over-training pay?

Total cost ≈ training FLOPs + serving FLOPs (a proxy: decode cost is really bytes read, which scales with parameters too). With `S` tokens served over the model's life:

```
total ≈ 6·N·D  +  2·N·S
70B, 1.4T tokens (Chinchilla-optimal): 5.9e23 + 1.4e11 · S
 8B, 15T tokens (over-trained, similar loss): 7.2e23 + 1.6e10 · S

S = 1e11:  70B 6.0e23    8B 7.2e23    → 70B cheaper (training dominates)
S = 1e12:  70B 7.3e23    8B 7.4e23    → about equal  (break-even S ≈ 1e12 tokens)
S = 1e13:  70B 2.0e24    8B 8.8e23    → 8B is 2.3× cheaper
```

**Break-even is about one trillion served tokens.** For perspective: Lovable reports peaks above a billion tokens a minute, about 1.4 trillion tokens a day. At that scale the break-even is reached in a day, which is why providers over-train small and mid-size models so aggressively.

## 3.4b Caveats that keep you honest

- **Fits are local.** They were measured on dense models and English web text over a range of scales. Extrapolating far beyond it, or to MoE (where active parameters and expert count both matter) or to heavily synthetic data, loses accuracy.
- **Loss is not capability.** Two models with equal loss can differ on code, maths or tool use. Data mix and post-training matter.
- **Data repetition:** repeating data up to about 4 epochs is nearly as valuable as fresh data. Beyond that returns drop quickly (Muennighoff et al., data-constrained scaling).
- **New axes:** RL post-training and **test-time compute** (thinking longer) trade training for inference compute in a new way, so "bigger" is no longer the only way to be smarter.

## 3.5 What a small team should take from this

- **Don't pretrain from scratch** unless you have a data advantage and several hundred thousand dollars. Start from an open base model.
- **Continued pretraining** on your domain (billions of tokens of internal text or code) is a middle path when fine-tuning isn't enough. Mix in general data to avoid forgetting.
- **Post-train** (Part B): SFT, distillation, preference tuning and RL give the biggest gains per dollar for a product team.

---


# PART B. POST-TRAINING YOU CAN DO YOURSELF


# Chapter 4. Supervised fine-tuning and data engineering

> **Analogy: the apprenticeship.** A base model has read the whole library but doesn't know how to *behave* as your assistant. SFT is a master craftsperson showing worked examples: "when someone asks this, you answer like this". The surprising finding (LIMA, 2023) is how few examples it takes to teach *style and format*: about a thousand carefully chosen ones. SFT mostly **elicits** abilities pretraining already built, rather than creating new knowledge. That's why quality and diversity of examples matter far more than count.

> **Tip: read your data.** Before training, decode 50 random examples with the exact chat template and read them. Most "model problems" are visible data problems: wrong roles, truncated answers, duplicated prompts, answers that contradict the instructions.

## 4.1 The SFT loss

Supervised fine-tuning trains the model to produce a target response `y` for an input `x`, one token at a time:

```
L_SFT = − (1 / |y|) · Σ_{t ∈ response tokens} log p_θ( y_t | x, y_<t )
```

**Loss masking.** Only the response tokens count. The system prompt, user message and tool results are in the context but excluded from the loss, so the model learns to answer, not to imitate users or tool outputs. For agent traces with several turns, compute loss only on the assistant turns (the model's tool calls and messages).

**Packing.** Short examples are concatenated into full-length sequences (with attention masks so examples don't see each other) to avoid wasting compute on padding.

**Chat templates.** The training data must use exactly the same chat template and special tokens as serving. A mismatch (a missing end-of-turn token, a different tool-call wrapper) is one of the most common causes of a fine-tune that "works in training and produces garbage in production".

## 4.2 Data for coding and agent SLMs

**Edit formats.** How the model expresses a change decides both quality and cost:

| Format | How it looks | Strength | Weakness |
|---|---|---|---|
| Whole file | The complete new file | Simplest to apply, robust | Many output tokens on large files |
| Unified diff | `@@ -10,6 +10,8 @@` hunks | Compact | Models get line numbers wrong, so diffs fail to apply |
| Search and replace | "Find this exact block, replace with this" | Compact, no line numbers | The search text must match exactly (fuzzy matching helps) |
| Lazy edit | The changed code with `// ... existing code ...` markers | Very short for the frontier model | Needs an apply model to expand it (Book 3, Chapter 6.7) |

For an apply SLM, the training pair is (original file + lazy edit) → full new file. For an edit-writing SLM, it's (task + relevant code) → search-and-replace blocks or lazy edits.

**Tool calls.** Train on the exact tool schemas you serve, including multi-step traces where a tool returns an error and the model recovers.

**Negative and abstention examples.** Include cases where the right output is "can't do this here, escalate" or "ask a clarifying question". Without them a fine-tuned SLM confidently attempts everything.

## 4.3 How much data, and of what quality

- **Quantity.** NVIDIA's paper gives 10,000 to 100,000 examples as a rule of thumb for fine-tuning a small model on one task. Format-only tasks can need far fewer. Quality matters more than size.
- **Filter by outcome.** Keep traces where the workflow succeeded: the build passed, the user accepted the change and didn't revert it, the tests passed.
- **Deduplicate,** exactly and approximately (MinHash), so frequent requests don't dominate.
- **Decontaminate:** remove anything that overlaps the eval set.
- **Balance** across task clusters and difficulty, and oversample hard cases.
- **Remove sensitive data** (personal data, secrets, customer code you're not allowed to train on) before training.
- **Check licences and terms.** Many API providers' terms restrict using their outputs to train competing models. Read them before distilling from an API.

## 4.4 Preventing catastrophic forgetting

A model fine-tuned hard on one narrow task can lose general abilities (instruction following, safety behaviour, other formats). Mitigations:

- **Replay:** mix 5 to 20% general instruction data into the fine-tuning set.
- **LoRA** instead of full fine-tuning, a low learning rate and few epochs (1 to 3).
- **Evaluate both** the target task and a general regression set after every run.

## 4.5 A starting hyperparameter sheet

| Setting | LoRA | Full fine-tuning |
|---|---|---|
| Learning rate | 1e-4 to 2e-4 | 1e-5 to 2e-5 |
| Rank `r`, `α` | 16 to 64, `α = r` or `2r` | n/a |
| Epochs | 1 to 3 | 1 to 3 |
| Schedule | Cosine, about 3% warmup | Same |
| Batch | 32 to 128 sequences (via gradient accumulation) | Same |
| Sequence length | Long enough for 95% of examples, with packing | Same |
| Stop when | The task metric on a held-out set stops improving | Same |

Watch the task metric, not only the validation loss. Loss can keep falling while the model overfits to the training formats.

## 4.6 Anti-patterns

- **Training on every logged trace,** including failed ones, so the model learns the failures.
- **Computing loss on the prompt tokens.**
- **A chat template mismatch** between training and serving.
- **No abstention examples,** so the SLM never escalates.
- **Training once and never refreshing** while the product, libraries and user behaviour change.

---


# Chapter 5. Training memory math, LoRA, QLoRA and multi-LoRA serving

> **Analogy: sticky notes in a textbook.** Full fine-tuning rewrites every page of the textbook (expensive, and you need a copy of the textbook per subject). LoRA leaves the printed pages untouched and adds a small set of **sticky notes** in the margins that adjust what you read. You can carry a different set of sticky notes for each task and swap them in seconds.

> **Why does this work at all?** Research on fine-tuning found that the *change* a task needs is low-dimensional: a few directions in weight space capture most of it ("low intrinsic rank"). Teaching a model a format or a skill doesn't require rewiring everything, just nudging a few directions.

**A tiny LoRA by hand.** Take a 3×3 weight matrix (9 numbers) and a rank-1 update: `B = [[1],[2],[0]]` (3×1), `A = [[3, 0, 1]]` (1×3).

```
B·A = [[1·3, 1·0, 1·1],        [[3, 0, 1],
       [2·3, 2·0, 2·1],    =    [6, 0, 2],
       [0·3, 0·0, 0·1]]         [0, 0, 0]]
```

Six trainable numbers (3 + 3) express a whole 3×3 update, and every row is a multiple of `A`: a rank-1 matrix. At real sizes (4096×4096 with rank 16) it's 131,072 trainable numbers instead of 16.8M. `B` starts at zero so the model begins exactly as the original.

## 5.1 Why full fine-tuning is memory-hungry

Mixed-precision training with the AdamW optimizer keeps, for every parameter:

| Item | Bytes per parameter |
|---|---|
| BF16 weights (used in forward and backward) | 2 |
| BF16 gradients | 2 |
| FP32 master copy of the weights | 4 |
| Adam first moment `m` (FP32) | 4 |
| Adam second moment `v` (FP32) | 4 |
| **Total** | **16** |

**14B model:** `16 × 14e9 = 224 GB` before any activations. That's at least three 80 GB GPUs with sharding (ZeRO-3 or FSDP, Book 1, Chapter 4.5), in practice 4 to 8.

**Activations.** Training must keep each layer's intermediate results for the backward pass. With FlashAttention, a rough figure is about `34 · d` bytes per token per layer in BF16 (from Korthikanti et al., 2022). For an 8B model (`d = 4,096`, 32 layers) and a 4,096-token sequence:

```
34 × 4,096 × 4,096 tokens × 32 layers ≈ 18 GB per sequence
```

**Gradient checkpointing** stores only each layer's input (`2 · d` bytes per token per layer, about 1 GB for the same sequence) and recomputes the rest during the backward pass, for roughly 30% more compute.

## 5.2 LoRA: the math

**Idea.** The change a fine-tune makes to a weight matrix tends to have low "intrinsic rank": a few directions carry most of it. So freeze the original weight `W₀` and learn a low-rank update.

```
h = W₀·x + (α / r) · B·A·x

W₀ ∈ ℝ^(d × k)  frozen
A  ∈ ℝ^(r × k)  trainable, initialised with small random values
B  ∈ ℝ^(d × r)  trainable, initialised to zero   → the update B·A starts at exactly zero
r  much smaller than d and k (typically 8 to 64)
α  a scaling constant (often r or 2r)
```

- **Trainable parameters per matrix:** `r · (d + k)` instead of `d · k`. For `d = k = 4,096` and `r = 16`: 131,072 instead of 16.8M, about 0.8%.
- **The `α / r` scale** keeps the update's size roughly stable when you change `r`, so the learning rate doesn't need retuning. (rsLoRA scales by `α / √r` instead, which behaves better at high ranks.)
- **No inference cost if merged:** `W = W₀ + (α / r)·B·A` is the same shape as `W₀`. Keep it unmerged to serve many adapters on one base (2.6).
- **Which matrices:** applying LoRA to all linear layers (Q, K, V, O, and the gate, up and down projections) usually beats attention-only at the same parameter budget.
- **Learns less, forgets less.** Research comparing the two found that LoRA changes behaviour less than full fine-tuning but also damages general ability less. For format and behaviour specialisation, LoRA is usually enough. For a big domain shift (teaching a model a new programming language), full fine-tuning or continued pretraining does better.

**Worked count: LoRA r = 16 on every linear layer of a 14B model** (a Qwen2.5-14B-like shape: `d = 5,120`, 48 layers, KV width 1,024, `d_ff = 13,824`):

```
q, o:            16 × (5,120 + 5,120)  = 163,840 each
k, v:            16 × (5,120 + 1,024)  =  98,304 each
gate, up, down:  16 × (5,120 + 13,824) = 303,104 each
per layer = 2 × 163,840 + 2 × 98,304 + 3 × 303,104 = 1,433,600
× 48 layers ≈ 69M trainable parameters (about 0.5% of the model)
```

## 5.3 QLoRA: LoRA on a 4-bit base

QLoRA (Dettmers et al., 2023) stores the frozen base in 4 bits and trains BF16 LoRA adapters on top. Three ideas:

- **NF4 (4-bit NormalFloat):** 16 levels placed at quantiles of a normal distribution, applied per block of 64 weights after scaling by the block's absolute maximum. Pretrained weights are roughly normal, so every level gets used about equally (Book 3, Chapter 8).
- **Double quantization:** each block of 64 weights needs a scale. In FP32 that's `32 / 64 = 0.5` extra bits per weight. QLoRA quantizes those scales to 8 bits in blocks of 256, giving `8/64 + 32/(64 × 256) ≈ 0.127` bits per weight, saving about 0.37 bits per weight (about 3 GB on a 65B model).
- **Paged optimizers:** optimizer states can spill to CPU memory during memory spikes instead of crashing the job.

The paper fine-tuned a 65B model on a single 48 GB GPU.

## 5.4 Memory budgets compared

| Model | Full fine-tune (16 B/param + activations) | LoRA r=16, BF16 base | QLoRA r=16, NF4 base |
|---|---|---|---|
| 8B | ~128 GB + activations → 2 to 4 × 80 GB | 16 GB base + ~0.7 GB adapter state + activations → one 24 to 48 GB GPU | ~4.2 GB base + adapters + activations → one 16 GB GPU |
| 14B | ~224 GB + activations → 4 to 8 × 80 GB | 28 GB + ~1.1 GB + activations → one 48 to 80 GB GPU | ~7.2 GB + 1.1 GB + activations → one 16 to 24 GB GPU |
| 70B | ~1.1 TB + activations → 16+ × 80 GB | 141 GB + ~3.3 GB → 2 to 4 × 80 GB | ~36 GB + ~3.3 GB + activations → one 48 GB (tight) or 80 GB GPU |

(Adapter state = trainable parameters × 16 bytes. Activations assume gradient checkpointing and short sequences.)

## 5.5 Fine-tuning compute and time

```
LoRA training FLOPs per token ≈ 4N     (forward 2N + backward through activations 2N; frozen weights need no weight gradients)
full fine-tuning FLOPs per token ≈ 6N
```

**Example.** LoRA on an 8B model, 20,000 examples of 1,500 tokens, 3 epochs = 90M training tokens:

```
4 × 8e9 × 9e7 ≈ 2.9e18 FLOPs
one H100 at 40% MFU (396 TFLOPS): 2.9e18 / 3.96e14 ≈ 7,300 s ≈ 2 hours ≈ $6 at $2.75/hour
```

QLoRA is slower per step (dequantizing on the fly), but still a few hours. **The GPU bill for fine-tuning an SLM is small.** The real costs are collecting and cleaning the data, building the eval, the engineers' time and retraining when things change (Book 4, Chapter 3).

## 5.6 Multi-LoRA serving

Since adapters are small (tens to hundreds of MB), one GPU holding one base model can serve **many adapters at once**, one per task or per tenant. Each request names its adapter, and requests with different adapters are batched together. Specialised kernels (from the Punica and S-LoRA work) compute the batched low-rank products efficiently, and adapters can be loaded and evicted like pages. vLLM and SGLang support this, with limits on the number of resident adapters and the maximum rank.

The extra compute is small (`r` is much smaller than `d`), so a 14B base with 50 task adapters costs roughly the same to run as the base alone. Remember that prefix caches are keyed by adapter, because different adapters produce different K and V.

## 5.7 Anti-patterns

- **Full fine-tuning for a format change** that LoRA would handle, paying for 16 bytes per parameter and losing general ability.
- **A very high rank with the default `α / r` scaling,** which shrinks the effective learning rate. Use rsLoRA scaling or retune.
- **Merging adapters into the base** when you need to serve many specialists on one GPU.
- **Forgetting gradient checkpointing** and blaming LoRA for out-of-memory errors that come from activations.

---


# Chapter 6. Knowledge distillation

> **Analogy: copying the professor's notes, then checking them.** A student who sees only the final grade learns slowly. A student who sees the professor's working, and which wrong answers are *almost* right, learns fast. Distillation hands a small model the big model's outputs (or its full probability judgments) as lesson material. Rejection sampling adds a grader: only copy the notes that actually passed the exam.

> **Tip: the cheapest distillation is "teacher plus verifier".** For code, SQL or structured output, you rarely need the teacher's logits. Sample several teacher answers, keep the ones that pass your tests, and fine-tune on those. It works with any API teacher (check the terms of service) and the verifier guarantees quality.

## 6.1 Intuition

Distillation trains a small **student** to imitate a large **teacher**. The teacher's outputs carry more information than labels alone: its probabilities over wrong answers say which mistakes are "close". DeepSeek showed how far this goes: distilling R1 into dense models from 1.5B to 70B with about 800,000 R1-generated samples produced strong small reasoning models, and the R1 paper reports that distillation beat applying the same large-scale RL to small models directly.

## 6.2 Logit (soft-label) distillation

With teacher logits `z_T`, student logits `z_S` and temperature `T`:

```
p_T^(T) = softmax(z_T / T),    p_S^(T) = softmax(z_S / T)

L_KD = (1 − λ) · CE(y, p_S)  +  λ · T² · KL( p_T^(T) ‖ p_S^(T) )
```

- **Temperature `T > 1`** softens the distributions so the small probabilities on alternative tokens (the "dark knowledge") have weight.
- **The `T²` factor:** the gradient of the softened KL term scales as `1/T²`, so multiplying by `T²` keeps it balanced against the hard-label term as `T` changes (Hinton et al., 2015).
- **Requirements:** access to the teacher's logits (an open-weight teacher, or an API that returns log-probabilities), and the same tokenizer, or a mapping between vocabularies. Storing full distributions over a 150K vocabulary per token is huge, so in practice you store the teacher's top 20 to 100 log-probabilities per position.

**Forward versus reverse KL.** `KL(p_T ‖ p_S)` (forward) makes the student cover every mode the teacher puts probability on, which can make a small student spread itself thin. `KL(p_S ‖ p_T)` (reverse) makes it concentrate on the teacher's main modes, which suits small students and is used in on-policy methods (4.5).

## 6.3 Sequence-level distillation

Generate outputs with the teacher and fine-tune the student on them with the plain SFT loss (Kim and Rush, 2016). It needs only the teacher's text, so it works with closed API teachers (subject to their terms). Most practical SLM distillation is this.

## 6.4 Rejection-sampled trajectory distillation: the practical playbook

For code and agent tasks, filter the teacher's outputs through deterministic checks before training:

```
for each of ~50,000 real prompts from production:
    sample k outputs from the teacher (for example k = 4, temperature 0.7)
    run each through the verifiers: apply the diff, tree-sitter parse, tsc --noEmit, eslint, build, tests
    keep passing outputs (often the shortest passing one, to teach concise edits)
fine-tune the student on the kept (prompt, output) pairs
```

**Yield math.** If the teacher passes a prompt with probability `p` per sample, the chance at least one of `k` samples passes is `1 − (1 − p)^k`. With `p = 0.6` and `k = 4`: `1 − 0.4⁴ ≈ 0.97`. Sampling several times rescues prompts the teacher solves only sometimes, which are often the most valuable training examples.

**Cost example.** 50,000 prompts × 4 samples × about $0.04 per teacher call ≈ $8,000 in API cost, plus about 200,000 sandbox runs. Small compared with the serving savings if the step is high-volume.

This is also called rejection-sampling fine-tuning, and it's closely related to self-training methods such as STaR, where a model trains on its own verified outputs.

## 6.5 On-policy distillation

Plain distillation trains the student on the teacher's prefixes, but at inference the student continues its **own** prefixes, so small early mistakes compound (exposure bias). **On-policy distillation** lets the student generate, then asks the teacher for per-token log-probabilities on the student's tokens, and minimises the reverse KL on the student's own samples (methods such as GKD and MiniLLM). It fixes exposure bias but needs teacher log-probabilities, so it's mostly done with open-weight teachers.

## 6.6 Distilling reasoning

You can train a student on the teacher's chain-of-thought plus answer. Two practical points: filter by answer correctness (otherwise the student imitates the style of reasoning without its accuracy), and consider training on shortened reasoning traces when latency matters, since every reasoning token is an output token you pay for.

## 6.7 Anti-patterns

- **Distilling unfiltered teacher outputs** for code, so the student learns the teacher's broken builds.
- **Ignoring provider terms** on using outputs for training.
- **A tokenizer mismatch** in logit distillation.
- **Evaluating the student only against the teacher's outputs** instead of against task success. The student can match the teacher's style and still fail the tests.

---


# Chapter 7. Preference optimisation and RL with verifiable rewards (DPO, GRPO)

> **Analogy: homework with an answer key.** SFT is copying worked solutions. RL with verifiable rewards is doing problems yourself, many attempts each, and checking against an answer key (the tests pass, the maths answer matches). You learn from your **own** mistakes, including strategies the textbook never showed you. That's how DeepSeek-R1's long reasoning emerged. Preference tuning (DPO) is the softer cousin: a teacher says "answer A is better than B" without an answer key.

> **The 2026 picture.** Reasoning and agentic models are now defined by their RL stage: large-scale RL with verifiable rewards (tests, maths checkers, build results, environments) after SFT. If your task has an automatic checker, RL on that checker is the most powerful tool in this book, and also the one with the most ways to go wrong (reward hacking, instability, infrastructure).

## 7.0 RLHF in a nutshell (the classic pipeline, so you can place the others)

1. **Collect preferences:** for a prompt, humans (or a strong model) choose the better of two answers.
2. **Train a reward model** `r_φ(x, y)` with the Bradley–Terry loss `−log σ(r(x, y_w) − r(x, y_l))`, so preferred answers score higher.
3. **Optimise the policy with PPO** to maximise reward, with a **KL penalty** `β · KL(π ‖ π_ref)` so it can't drift into reward-hacking gibberish. PPO needs four models in memory (policy, reference, reward model and a value network), which is why it's heavy.
4. **DPO** (Section 7.2) skips steps 2 and 3 with a closed-form loss. **GRPO** (7.3) keeps RL but drops the value network and, for verifiable tasks, the reward model.

## 7.1 Why SFT plateaus

SFT learns only from good examples. It can't learn from "almost right" outputs, such as code that nearly compiles, and it trains on the teacher's prefixes while the model must continue its own at inference. Preference optimisation and reinforcement learning use the model's **own** outputs and a signal of which are better, so the model learns what to avoid.

## 7.2 From rewards to DPO

**Bradley-Terry preference model.** The probability that response `y_w` is preferred to `y_l` is

```
P(y_w ≻ y_l | x) = σ( r(x, y_w) − r(x, y_l) )
```

**The RLHF objective** maximises reward while staying close to a reference model:

```
max_π  E[ r(x, y) ]  −  β · KL( π(·|x) ‖ π_ref(·|x) )
```

Its optimal policy has a closed form, `π*(y|x) = π_ref(y|x) · exp(r(x,y)/β) / Z(x)`. Solve for the reward, `r(x,y) = β · log(π*(y|x)/π_ref(y|x)) + β · log Z(x)`, and substitute into Bradley-Terry: `Z(x)` cancels in the difference, leaving a loss on the policy alone. That's **Direct Preference Optimization**:

```
L_DPO = − E_(x, y_w, y_l) [ log σ( β · log(π_θ(y_w|x) / π_ref(y_w|x))  −  β · log(π_θ(y_l|x) / π_ref(y_l|x)) ) ]
```

No reward model and no RL loop: just a classification-style loss on preference pairs. `β` controls how far the model may move from the reference. The gradient pushes up the chosen response's likelihood and down the rejected one's, most strongly on pairs the model currently gets wrong.

**Preference pairs for a coding product:** for the same prompt, *chosen* = an edit that built and that the user kept, *rejected* = an edit that failed to build or that the user reverted. Related methods worth naming: IPO, KTO (works with unpaired thumbs-up and thumbs-down), ORPO and SimPO.

## 7.3 GRPO: RL without a critic

PPO, the classic RLHF algorithm, needs a value model (critic) about as large as the policy to estimate advantages. **Group Relative Policy Optimization** (DeepSeekMath, then DeepSeek-R1) drops it: sample a group of `G` outputs per prompt and use the group's own statistics as the baseline.

```
for prompt q: sample outputs o_1 … o_G from π_old, score rewards r_1 … r_G

advantage  A_i = ( r_i − mean(r_1…r_G) ) / std(r_1…r_G)          (same A_i for every token of o_i)

ratio      ρ_(i,t) = π_θ(o_(i,t) | q, o_(i,<t)) / π_old(o_(i,t) | q, o_(i,<t))

J(θ) = E[ (1/G) Σ_i (1/|o_i|) Σ_t min( ρ_(i,t)·A_i ,  clip(ρ_(i,t), 1 − ε, 1 + ε)·A_i ) ]  −  β · D_KL(π_θ ‖ π_ref)
```

The clipping (PPO-style, `ε ≈ 0.2`) stops any one update from moving the policy too far. DeepSeek estimates the KL per token as `π_ref/π_θ − log(π_ref/π_θ) − 1`, which is always non-negative.

**Worked advantages.** `G = 4` attempts at a coding task, rewards `[1, 0, 0, 1]`:

```
mean = 0.5, std = 0.5   →   A = [ +1, −1, −1, +1 ]
```

Passing attempts are reinforced, failing ones discouraged. If all four pass (or all fail), the standard deviation is zero and there's **no learning signal** from that prompt. That's why later variants such as DAPO filter out prompts that are too easy or too hard ("dynamic sampling"), and why Dr. GRPO removes the length and standard-deviation normalisations, which it showed bias the policy towards longer wrong answers.

## 7.4 Designing verifiable rewards for code and SQL

```
if the edit doesn't apply or the file doesn't parse:      r = 0
else:
    r = 0.2 · applies
      + 0.2 · type-check passes
      + 0.2 · build passes
      + 0.4 · (fraction of tests passing)
      − 0.1 · format violations
      − small penalty per 1,000 output tokens beyond a budget
```

For SQL: execute against a test database and compare the result with the reference query's result, using a read-only connection.

**Reward hacking is guaranteed if you allow it.** Models will learn to delete or skip failing tests, add `// @ts-ignore` or `as any`, disable lint rules, hard-code expected outputs or special-case the test inputs. Defences: tests the model can't edit, hidden held-out tests, explicit penalties for those patterns, diff review on samples, and sandboxed execution.

## 7.5 The cost of RL

```
rollouts = prompts × G × epochs = 5,000 × 8 × 3 = 120,000
generation: 120,000 × 2,000 tokens = 240M tokens; at ~3,000 tokens/s per GPU on a 7B model → ~22 GPU-hours
sandbox runs: 120,000 × ~10 s ≈ 330 CPU-hours
plus the policy updates (comparable to SFT on those tokens)
```

Affordable for one narrow task. The engineering (fast sandboxes, reward checks, stable training) is the hard part.

## 7.6 Anti-patterns

- **Rewards the model can satisfy without solving the task.**
- **No KL anchor** (or a very small `β`), so the model drifts and loses general ability.
- **Prompts that are always solved or never solved,** which give zero advantage and waste compute.
- **Starting RL from a weak model.** RL sharpens what the model can sometimes do. SFT or distillation first, then RL.

---


# Chapter 8. Tooling, RL infrastructure and recipes

Names and APIs in this chapter change quickly (one 2026 study found a new RL method reached TRL three days after its first paper, and four other frameworks within a week). Treat the code as **shape, not gospel**, check the library's current docs, and run everything yourself before relying on it. I wrote it by reading, without running it.

## 8.1 The tooling map

| Job | Tools | Notes |
|---|---|---|
| SFT, LoRA, QLoRA, DPO on one to a few GPUs | **TRL** (Hugging Face), **Axolotl** (YAML-driven), **LLaMA-Factory**, **Unsloth** (memory-efficient kernels), **torchtune**, NVIDIA **NeMo** | Start with TRL or Unsloth. Axolotl if you prefer configs |
| Large-scale RL (GRPO, PPO, agentic RL) | **verl**, **OpenRLHF**, **NeMo RL**, **slime**, **ROLL**, TRL (smaller scale) | Ray orchestrates most of them. A survey of 16 open-source RL libraries found Ray in 8 and NCCL broadcast as the default way to push new weights to the inference engine ([Hugging Face](https://huggingface.co/blog/async-rl-training-landscape)) |
| Rollout generation | **vLLM**, **SGLang** | Rollouts usually dominate RL wall-clock time, so use a fast engine |
| Environments, sandboxes for code and tools | E2B, Daytona, Modal, your own microVMs (Book 6, Chapter 4) | Verifier throughput is a bottleneck |
| Experiment tracking | Weights & Biases, MLflow, TensorBoard | Book 5 |
| Evaluation | lm-evaluation-harness, your own task suite | Book 6, Chapter 6 |

## 8.2 The anatomy of an RL training system

```
┌─────────────┐   prompts    ┌───────────────────┐  G samples each  ┌────────────────────────┐
│ Dataset     │ ───────────► │ Rollout engine    │ ───────────────► │ Environment / verifier │
│ of tasks    │              │ (vLLM / SGLang)   │                  │ (sandbox: build, tests)│
└─────────────┘              └─────────▲─────────┘                  └───────────┬────────────┘
                                       │ updated weights (NCCL broadcast)       │ rewards
                              ┌────────┴──────────────┐                         ▼
                              │ Trainer (FSDP/Megatron)│ ◄──── advantages (group-normalised, GRPO)
                              │  policy update + KL    │
                              └────────────────────────┘
```

**Synchronous versus asynchronous.** In synchronous RL the trainer waits for all rollouts, trains, then updates the rollout engine. Simple, but GPUs idle while the slowest (longest) rollout finishes. **Asynchronous** systems keep generating with a slightly stale policy while training, which raises utilisation but requires **off-policy corrections** (importance ratios, staleness limits). Long agentic rollouts, with many tool calls, make async attractive.

**Where the time goes.** Rollouts are decode-bound (Book 3), usually 60–90% of step time, so: use prefix caching (all `G` samples share the prompt), quantised or smaller rollout models where quality allows, and make the verifier fast and parallel.

**GRPO variants you'll see named** (details change; read the papers): **Dr. GRPO** (removes length and standard-deviation normalisations that biased the policy towards long wrong answers), **DAPO** (dynamic sampling that drops all-correct and all-wrong groups, "clip-higher", token-level loss, overlong-answer shaping), **GSPO** (sequence-level importance ratios, which helps stability for MoE models). They differ in how they weight tokens, clip updates and filter prompts, not in the core idea of group-relative advantages.

## 8.3 Recipe 1: SFT with LoRA (TRL and PEFT)

```python
from datasets import load_dataset
from peft import LoraConfig
from trl import SFTConfig, SFTTrainer

ds = load_dataset("json", data_files={"train": "train.jsonl", "eval": "eval.jsonl"})
# each row: {"messages": [{"role": "system"|"user"|"assistant", "content": "..."}, ...]}

peft_cfg = LoraConfig(r=32, lora_alpha=32, lora_dropout=0.05,
                      target_modules="all-linear", task_type="CAUSAL_LM")

cfg = SFTConfig(
    output_dir="out/sft-apply-v1",
    num_train_epochs=2,
    per_device_train_batch_size=4,
    gradient_accumulation_steps=8,        # effective batch = 4 × 8 × (number of GPUs)
    learning_rate=2e-4,                   # LoRA: ~1e-4 to 2e-4
    lr_scheduler_type="cosine",
    warmup_ratio=0.03,
    bf16=True,
    gradient_checkpointing=True,
    max_length=4096,
    packing=True,
    assistant_only_loss=True,             # loss on assistant tokens only (needs a compatible chat template)
    eval_strategy="steps", eval_steps=200,
    save_steps=200, logging_steps=10,
    report_to="wandb",
)

trainer = SFTTrainer(model="Qwen/Qwen3-8B", args=cfg, peft_config=peft_cfg,
                     train_dataset=ds["train"], eval_dataset=ds["eval"])
trainer.train()
trainer.save_model("out/sft-apply-v1/adapter")      # a few hundred MB: the LoRA adapter only
```

## 8.4 Recipe 2: DPO on preference pairs

```python
from trl import DPOConfig, DPOTrainer
# each row: {"prompt": [...messages...], "chosen": [...assistant message...], "rejected": [...assistant message...]}
cfg = DPOConfig(output_dir="out/dpo-v1", beta=0.1, learning_rate=5e-6,   # LoRA DPO ~5e-6; full ~5e-7
                num_train_epochs=1, per_device_train_batch_size=2, gradient_accumulation_steps=16,
                bf16=True, gradient_checkpointing=True, max_length=4096)
trainer = DPOTrainer(model=sft_model_path, args=cfg, train_dataset=pairs,
                     processing_class=tokenizer, peft_config=peft_cfg)   # reference model = the frozen base (or adapter-disabled)
trainer.train()
```

## 8.5 Recipe 3: GRPO with a verifiable reward

```python
from trl import GRPOConfig, GRPOTrainer

def reward_build(prompts, completions, **kwargs) -> list[float]:
    """Return one reward per completion. Run each patch in a sandbox and score it."""
    rewards = []
    for prompt, completion in zip(prompts, completions):
        result = run_in_sandbox(prompt, completion)         # your verifier: apply, tsc, build, tests
        r  = 0.2 * result.applies
        r += 0.2 * result.typecheck_ok
        r += 0.2 * result.build_ok
        r += 0.4 * result.test_pass_fraction
        r -= 0.1 * result.suppression_count                  # penalise @ts-ignore / `as any` / skipped tests
        rewards.append(r)
    return rewards

cfg = GRPOConfig(output_dir="out/grpo-fix-v1", num_generations=8,        # G
                 max_completion_length=1024, learning_rate=1e-5,          # LoRA RL ~1e-5; full ~1e-6
                 per_device_train_batch_size=8, gradient_accumulation_steps=4,
                 beta=0.0, use_vllm=True, bf16=True, logging_steps=5)    # beta = KL weight (many recipes use 0 to 0.04)
trainer = GRPOTrainer(model=sft_model_path, reward_funcs=[reward_build], args=cfg,
                      train_dataset=tasks, peft_config=peft_cfg)
trainer.train()
```

## 8.6 Hyperparameter cheat sheet

| Method | Learning rate | Key knobs | Typical size |
|---|---|---|---|
| SFT full fine-tune | 1e-5 – 2e-5 | 1–3 epochs, warmup 3%, packing | 10K–1M examples |
| SFT with LoRA | 1e-4 – 2e-4 | `r` 16–64, `α = r` or `2r`, all linear layers | Same |
| DPO | 5e-7 (full) – 5e-6 (LoRA) | `β` 0.05–0.3, 1 epoch, a clean SFT model as the start | 5K–100K pairs |
| GRPO | 1e-6 (full) – 1e-5 (LoRA) | `G` 8–16, KL `β` 0–0.04, completion cap, filter all-pass/all-fail prompts | 1K–50K prompts |
| Distillation (SFT on teacher outputs) | As SFT | Quality filtering matters more than volume | 10K–100K |

## 8.7 The debugging playbook

| Symptom | Likely cause | Check or fix |
|---|---|---|
| Loss doesn't decrease | LR too low or wrong; frozen parameters; data not what you think | Overfit 8 examples; print trainable parameter count; decode a batch |
| Loss NaN or spikes | LR too high; bad batch; fp16 overflow | Lower LR; use BF16; clip grads; find the batch |
| Training loss falls, eval doesn't | Overfitting; duplicates leaking train into eval | More data or fewer epochs; dedupe; check split |
| Model outputs garbage after training | Chat template or EOS token mismatch; wrong padding side | Compare template at train and serve; verify EOS handling |
| Model never stops generating | EOS not in the loss or labels | Include the end-of-turn token in the assistant target |
| Model got worse at other things | Catastrophic forgetting | Lower LR; fewer epochs; mix in replay data; use LoRA |
| GRPO reward rises but real quality doesn't | Reward hacking | Read top-reward samples; add penalties; hidden held-out tests |
| GRPO reward flat | All groups all-pass or all-fail; bad advantages | Filter prompts by pass rate (0.1–0.9); raise `G`; start from a stronger SFT model |
| OOM | Activations, sequence length, batch | Gradient checkpointing; shorter sequences; QLoRA; smaller micro-batch with more accumulation |

## 8.8 Experiment hygiene

Version the **dataset** (hash it), the **config**, the **base model revision**, the **code commit** and the **seed** together, log them with the run, and register the resulting adapter with its evaluation results (Book 5). Compare any new run against the **same eval suite** and the **same baseline**, with confidence intervals (Book 6, Chapter 6.7). One undocumented run is a rumour.

---


# PART C. SMALL LANGUAGE MODELS IN PRACTICE


# Chapter 9. What SLMs are good at, bad at, and how to use them in agents

## 9.1 Definition and families

NVIDIA's position paper defines an SLM as a model that fits on a common consumer device and answers one user's agentic requests with practical latency, and says that as of 2025 most models under about 10B parameters qualify ([Belcak et al., "Small Language Models are the Future of Agentic AI"](https://arxiv.org/abs/2506.02153)). Common open families (check for newer releases): Qwen3 (0.6B to 8B dense, plus the 30B-A3B MoE), Llama 3.2 (1B, 3B), Gemma 3 (1B to 27B), Phi-4-mini (3.8B), SmolLM, Ministral and Mistral Small, gpt-oss-20b (21B total, 3.6B active), and coding-tuned variants of several of these.

## 9.2 Why SLMs fit agents

The paper's core arguments, which are what an architect wants you to articulate:

- **Agents use a narrow slice of a model's ability.** An agent step is a heavily instructed, tightly formatted call: classify this, extract that, produce this tool call. A general-purpose frontier model is mostly unused.
- **Cost and latency.** The paper says serving a 7B SLM is 10 to 30 times cheaper in latency, energy and FLOPs than a 70B to 175B LLM. Book 1 explains why: fewer bytes to read per token and fewer GPUs to coordinate.
- **Fine-tuning agility.** LoRA or full fine-tuning of an SLM takes a few GPU-hours, so a behaviour can be fixed overnight.
- **Format alignment.** A model fine-tuned on one output format makes fewer format mistakes than a generalist asked to follow a format.
- **Heterogeneous systems are natural.** Each call in an agent can use a different model, so you can use a frontier model where it's needed and SLMs elsewhere.
- **Agents produce their own training data.** Every logged call is a prompt and response pair that can be filtered by whether the workflow succeeded.

**The counter-arguments, which the paper acknowledges:** a large provider's endpoint is easier to keep busy than your own specialist endpoint, and the people and infrastructure to run SLMs cost money that per-token comparisons leave out. Book 4, Chapter 3 does that math.

**Real-world example.** Lovable writes that it started training its own models on clearly defined jobs (routing requests, summarising responses, writing commit messages), that its post-trained models now handle a meaningful share of app-building work, and that its own models still compete with outside models for traffic through the same control plane ([Lovable](https://lovable.dev/blog/the-model-picker-is-a-dead-end)).

## 9.3 Where SLMs fail

- **Open-ended planning** and long-horizon tasks with many dependent steps and recovery from surprises.
- **Novel problems** that weren't in the fine-tuning distribution.
- **Broad world or API knowledge,** for example remembering the details of a library version.
- **Long-context reasoning:** quality usually drops faster with context length than for frontier models.
- **Multi-step tool chains** where an early mistake must be noticed and repaired.

Rule of thumb: an SLM is a good fit for a step if the step is **narrow, frequent and verifiable**. If you can't write an automatic check for its output, you'll struggle to train it and to trust it.

## 9.4 How to use SLMs reliably

1. **Give it one job** with a fixed input format and a fixed output format.
2. **Constrain the output** with a grammar or JSON schema (Book 3, Chapter 7), so format errors are impossible.
3. **Keep the context short and relevant:** retrieve two or three similar solved examples instead of a long instruction block.
4. **Decode deterministically** (temperature 0) for structured steps. Use self-consistency (several samples and a vote) only for critical steps.
5. **Verify after it runs:** parse, type-check, run the test, check the schema's business rules.
6. **Escalate on failure or low confidence** to a bigger model, and log those cases as new training data. Confidence signals: verifier failure, low average token log-probability, disagreement between samples.
7. **Version it like code:** an eval gate before every release and a shadow period before taking traffic.

## 9.5 Anti-patterns

- **Asking an SLM to plan a whole multi-step task** that a frontier model barely handles.
- **Fine-tuning before writing the eval.** You won't know if the SLM is good enough.
- **No escalation path,** so SLM failures go straight to users.
- **Judging SLMs on general benchmarks** instead of your task. The NVIDIA paper lists generalist benchmarks as a barrier to SLM adoption for exactly this reason.


## 9.6 The 2026 landscape: which small model for which job

Leaderboards move weekly, so this is a map of **families and what each is known for**, not a ranking. Check model cards and your own eval before choosing (sources: [Turing Post SLM list](https://www.turingpost.com/p/slmslist), [Kanerika, checked 3 Nov 2026](https://kanerika.com/blogs/small-language-models/), [Hashnode comparison](https://minhleduc.hashnode.dev/5-tiny-language-models-you-need-to-know-in-2026-part-2), [Thunder Compute](https://www.thundercompute.com/blog/best-open-source-llms)).

| Family (size options) | Known for | Typical use |
|---|---|---|
| **Qwen3.5** (about 0.8B–9B) and **Qwen3.8-27B** | Long context, tool calling, strong multilingual and coding; the 27B fits a single GPU | General-purpose base for fine-tuning; agents |
| **Gemma 4** (E2B, E4B edge variants, larger siblings) | Multimodal on-device models | Phone and laptop assistants, vision plus text |
| **Phi-4-mini** (3.8B) | Reasoning and function calling for its size; long context | Tool-calling and reasoning at small scale |
| **Ministral 3** (3B and up) | Permissive licence, edge deployment | Embedded products with licence constraints |
| **SmolLM3-3B** | Fully open training recipe and data, easy to reproduce and study | Research and teaching; transparent base |
| **Granite 4.x** (IBM), **LFM3** (Liquid) | Enterprise focus; efficient non-pure-transformer architectures | Enterprise and on-device |
| **Llama 3.2** (1B, 3B) | Broad tooling compatibility | Legacy and widely supported stacks |
| **gpt-oss-20b** (21B total, 3.6B active MoE, MXFP4) | Reasoning, runs in 16 GB | Local reasoning assistants |
| **Hosted small models**: Claude Haiku 5.5, GPT-5.4 mini | Cheapest API tier | The baseline you must beat (Book 4, Chapter 3) |
| **Open large models used as teachers**: Kimi K3 (2.8T total / 104B active), DeepSeek V4.1-Flash, GLM-5.3, MiMo-V2.6-Pro | Near-frontier open weights (October 2026 Artificial Analysis index placed MiMo-V2.6-Pro, GLM-5.3 and DeepSeek V4.1-Flash at 45–46) | Distillation sources where licences allow |

> **Tip: pick three, test on your task.** Choose one small dense model (3–4B), one mid (8–9B) and one 14–27B, fine-tune each with the same recipe on a small slice, and evaluate on your held-out set. The best one for *your* job is rarely the leaderboard leader, and the knee in the size-versus-quality curve tells you how small you can go.

## 9.7 Memory fit: what runs where

Weights only (parameters × bytes). 4-bit includes scales (about 0.56 bytes per parameter). **Add KV cache and workspace** (Book 3, Chapter 2).

| Size | BF16 | FP8 | 4-bit | Fits comfortably on |
|---|---|---|---|---|
| 1B | 2.0 GB | 1.0 GB | 0.6 GB | A phone, a Raspberry Pi 5 class device |
| 3–4B | 7–8 GB | 3.5–4 GB | 2.0–2.3 GB | A phone (4-bit), a laptop |
| 8–9B | 16–18 GB | 8–9 GB | 4.5–5 GB | A 16–24 GB GPU, a laptop (4-bit) |
| 14B | 28 GB | 14 GB | 7.8 GB | A 24 GB GPU (4-bit or FP8), 48 GB (BF16) |
| 27–32B | 54–64 GB | 27–32 GB | 15–18 GB | A 24 GB GPU (4-bit), an 80 GB GPU (BF16 or FP8) |

## 9.8 The evidence for SLMs in agents (what NVIDIA's paper cites)

Reported in "Small Language Models are the Future of Agentic AI" ([arXiv 2506.02153](https://arxiv.org/abs/2506.02153)), by the authors, on selected benchmarks: Phi-3-small (7B) matching models up to 70B of its generation on language understanding and commonsense reasoning; DeepSeek-R1-Distill-Qwen-7B outperforming some larger proprietary models on reasoning benchmarks; Salesforce's xLAM-2-8B reaching state-of-the-art tool calling; and a statement that serving a 7B model is **10–30× cheaper** in latency, energy and FLOPs than a 70–175B model. These are **narrow-benchmark claims from advocates**. They tell you SLMs can be strong on a slice, and say nothing about your slice, which is why you evaluate on your own data.

## 9.9 SLM or not? A decision path

```
Is the step narrow (a fixed input/output shape)?                  no → keep a frontier model
  yes ↓
Is there an automatic check on the output (parse, test, schema)?  no → hard to train and trust; try a cheaper API model first
  yes ↓
Is the volume high enough (compare N*, Book 4 Chapter 3)?         no → use the cheapest adequate API model
  yes ↓
Do data rules, latency or offline use force local inference?      yes → SLM even at modest volume
  ↓
Fine-tune an SLM (Chapters 4–7), put it behind a router with escalation, monitor (Chapter 12)
```

---


# Chapter 10. The LLM-to-SLM pipeline, end to end

## 10.1 The steps

NVIDIA's paper outlines an LLM-to-SLM conversion algorithm. Here it is with the practical detail added.

```
S1 Log      every non-human-facing model call: inputs, outputs, tool calls, latency, outcome signals
S2 Curate   remove sensitive data; filter by success; deduplicate; 10K–100K examples per task
S3 Cluster  group calls into recurring tasks (embedding clustering of prompts and actions)
S4 Select   per task, pick 1–3 candidate base models by capability, licence, size, context, tokenizer
S5 Train    SFT or distillation (LoRA/QLoRA or full), then DPO or GRPO where a verifier exists
S6 Evaluate task success, cost per success, latency, format errors, regression set, OOD slice
S7 Deploy   shadow mode → small canary behind a router with escalation → ramp by measured quality
S8 Iterate  failed and escalated cases flow back to S2; retrain on a schedule or on drift
```

(S1 to S6 follow the paper's outline. S7 and S8 are the deployment and maintenance steps an architect adds.)

## 10.2 Worked example: replacing the context-compaction step

A Lovable-style builder summarises long agent histories ("compaction") about 3 million times a day, each with 8,000 input tokens and 400 output tokens.

1. **S1 to S3:** two weeks of logs give 300,000 compaction calls. Keep those where the agent continued successfully after the summary (no repeated exploration, the build passed). Deduplicate to 60,000.
2. **S4:** candidates are a 3B and an 8B dense model with 32K context and a permissive licence.
3. **S5:** SFT with LoRA on the frontier model's summaries, then DPO on pairs where one summary led to a successful continuation and another (from a different model or sample) didn't.
4. **S6:** eval on 2,000 recent held-out histories: an LLM judge checks that key facts (files changed, decisions, open errors) survive, calibrated against 200 human-labelled cases, plus the downstream signal of whether the agent succeeded after the summary. The 3B model matches the frontier model on 96% of cases. The 8B on 98%.
5. **S7:** run the 8B in shadow for a week, then 10% of traffic, with escalation to the frontier model when the summary fails a fact-coverage check.
6. **S8:** retrain monthly and whenever the agent's tools or prompts change.

Book 4, Chapter 3 works out whether this pays for itself (it does at this volume, by a wide margin).

## 10.3 Serving the result

- Serve on a self-hosted engine (vLLM or SGLang) with multi-LoRA if there are several specialists on one base, FP8 weights and KV, prefix caching, and n-gram speculation for steps whose output copies input.
- Or use a managed fine-tune host (cloud custom-model hosting or an inference provider) to avoid running GPUs.
- Put every SLM behind the same router as the external models, with a confidence check and an escalation path, so an external model can win the traffic back if it becomes better (Lovable's rule that its own models must earn their traffic).

---


# Chapter 11. Project blueprints: five SLMs you can actually build

Each blueprint gives the job, the data, the method, the cost, the evaluation gate and what goes wrong. They are ordered from easiest to hardest. Numbers are illustrative planning figures, not measurements.

## 11.1 Blueprint 1: the apply model (lazy edit → full file)

- **Job:** merge a short "lazy edit" with `// ... existing code ...` markers into the original file, producing the complete new file (Book 6, Chapter 3).
- **Data:** logged pairs (original file, lazy edit) → final file from production, kept only when the patch parsed and the build passed. 20K–50K examples.
- **Example:**

```json
{"messages":[
  {"role":"user","content":"<original>…300 lines…</original>\n<edit>// ... existing code ...\n<Button onClick={pay}>Pay</Button>\n// ... existing code ...</edit>"},
  {"role":"assistant","content":"…the complete merged 300-line file…"}]}
```

- **Method:** SFT with LoRA (r = 64, all linear layers) on a 7B–8B base, 2 epochs, sequences up to 8K. Serve with **speculative edits** (the original file as the draft) or n-gram speculation (Book 3, Chapter 6).
- **Cost:** 30K examples × 5,300 tokens × 2 epochs = 318M tokens; LoRA FLOPs `4 × 7e9 × 3.18e8 = 8.9e18`; at 396 TFLOPS effective, about 22,500 s ≈ **6.2 GPU-hours ≈ $18** on one H100 at $2.82. The data is a by-product of production.
- **Eval gate:** exact match against the verified output ≥ 98%; build-pass parity with the teacher-merged result ≥ 99%; zero "dropped code" regressions on a diff-based check (no deleted lines outside the edit region); speed ≥ 1,000 tokens/s per request.
- **Failure modes:** dropping or duplicating unchanged code on long files (test files over 1,000 lines), indentation drift, edit markers left in output, rare languages.

## 11.2 Blueprint 2: the intent and complexity router

- **Job:** read a request and return the cheapest tier likely to succeed (SLM, mid, frontier) and a risk flag.
- **Data:** logged requests labelled by outcome. For each, the **cheapest tier that passed verification** in a cascade. 50K–200K examples. Label noise is real (a task passing on a cheaper tier by luck), so smooth labels using repeated runs where you can.
- **Method:** fine-tune a 0.5B–1.7B model (or an embedding classifier) with a classification head, plus calibrated probabilities. Classification, not generation, so latency is milliseconds.
- **Metrics:** per-class accuracy; **cost regret** `= cost with the router − cost with an oracle`; under-routing rate (hard tasks sent too low, which causes failures and escalations); over-routing rate (wasted spend).
- **Threshold:** send to a higher tier whenever `max probability < τ`; choose `τ` from the cost curves (Chapter 12.2).
- **Failure modes:** drift as the product changes; feedback loops (the router decides what data it sees); a router that learns task *type* but not *difficulty*.

## 11.3 Blueprint 3: the context compactor

- **Job:** summarise long agent histories into a short note that preserves the facts the agent needs next (Chapter 10.2).
- **Data:** 60K histories with the frontier model's summaries, kept where the agent subsequently succeeded.
- **Method:** SFT, then DPO on pairs where one summary led to a successful continuation and another didn't.
- **Eval:** **fact coverage** (a checklist of files changed, decisions made, open errors, user constraints, checked by a calibrated judge and by rule-based extraction), and **downstream success** (replay the next steps with the summary and compare).
- **Failure modes:** dropping a constraint the user stated once; hallucinating that something was done.

## 11.4 Blueprint 4: the tool-call and argument model

- **Job:** given a request and tool schemas, output the right call with valid arguments, or say no tool is needed.
- **Data:** synthetic. For each tool schema, have a teacher generate varied user requests and the correct calls, then **verify** with schema validation and execution against mocks. Add negative cases ("no tool applies", missing required information → ask), and multi-turn examples.
- **Method:** SFT with constrained decoding on the call grammar (Book 3, Chapter 7).
- **Eval:** exact function-name match, argument-level accuracy, correct abstention, and multi-step success, as in tool-calling benchmarks such as the Berkeley Function-Calling Leaderboard. Include tool sets the model hasn't seen to test generalisation.
- **Failure modes:** over-calling tools; wrong argument types the grammar permits; schema drift after you change tools.

## 11.5 Blueprint 5: the error fixer (with RL)

- **Job:** given a failing build or type-check, produce a patch that fixes it without side effects.
- **Data and method:** SFT on teacher-verified fixes first; then **GRPO** with the verifiable reward from Chapter 8.5 (applies, type-checks, builds, tests pass, no suppressions, minimal diff). Select prompts whose pass rate is between 10% and 90% so groups carry signal. Budget about 22 GPU-hours of rollouts plus a few hundred sandbox CPU-hours for a first run (Chapter 7.5).
- **Eval:** held-out real failures; fix rate within one attempt; no new errors introduced; diff size; hidden tests; review a random sample of high-reward patches for hacks.
- **Failure modes:** reward hacking (suppressing errors, editing tests); regression on rare error types; instability. This is the hardest of the five, so do it last.

## 11.6 Bonus: commit messages, titles and labels

SFT on 20K examples from your repository history; a 0.5B–1B model suffices and can run on CPU. Gate: a judge score ≥ 4/5 on 200 samples and zero leaked secrets. Low value per call, but a good *first* project to exercise the whole pipeline.

## 11.7 A two-week plan for your first SLM

| Days | Work | Output |
|---|---|---|
| 1–2 | Pick the step; define the input/output format; write the verifier and the eval set (200 recent cases, 50 hard ones) | A measurable baseline: current model's score, cost and latency |
| 3–4 | Extract and clean logged data; decontaminate against the eval; look at 100 samples | A versioned dataset |
| 5–6 | Smoke-test ladder (overfit 8 examples; 1-GPU run) | A working training script |
| 7–8 | Train 2–3 base-model candidates with LoRA; evaluate | A model comparison table with CIs |
| 9 | Error analysis: read 50 failures; fix data or format | v2 dataset |
| 10 | Train v2; tune escalation threshold | Calibration curve |
| 11–12 | Serve behind a router in shadow mode | Live agreement and cost data |
| 13–14 | Canary 5%; write the model card and rollback plan | Go or no-go decision with numbers |

---

# Chapter 12. Evaluating, deploying and maintaining SLMs

## 12.1 What to evaluate

| Set | Purpose | Gate (example) |
|---|---|---|
| **In-distribution test:** recent production cases, never trained on | Does it do the job? | ≥ baseline minus 1 point, with confidence interval |
| **Hard slice:** failures and long or unusual cases | Tail behaviour | No slice worse than baseline by more than 3 points |
| **Out-of-distribution:** new tools, languages, formats | Robustness; tells you what to escalate | Report only; sets the escalation policy |
| **General regression:** a small general benchmark | Catastrophic forgetting check | No drop beyond noise |
| **Safety and security:** injection, secrets, policy tasks | Don't make things unsafe | Must pass |
| **Format validity** | Parse and schema pass rate | ≥ 99.5% with constrained decoding |

Compare against the **current production model** on the same cases with a **paired test** and **bootstrap confidence intervals** (Book 6, Chapter 6.7). Report cost, latency (p50, p95) and per-slice results, not a single score.

## 12.2 Escalation thresholds: choosing `τ` with cost curves

An SLM that knows when it isn't sure is far more useful. Signals: the verifier (parse, test, schema), the model's own token probabilities, agreement between several samples, and an auxiliary classifier. Sweep a confidence threshold `τ` on your held-out set and plot **coverage** (share handled by the SLM) against **accuracy on the covered cases**:

| τ | Coverage by SLM | Accuracy when SLM answers | Escalated to big model |
|---|---|---|---|
| 0.9 | 72% | 97% | 28% |
| 0.7 | 90% | 94% | 10% |
| 0.5 | 98% | 90% | 2% |

Expected cost per request `= c_small + (1 − coverage)·c_big + coverage·(1 − accuracy)·L`, where `L` is the loss from a wrong answer reaching the user. With `c_small = $0.0002`, `c_big = $0.02`, `L = $0.50`:

```
τ = 0.9:  0.0002 + 0.28×0.02 + 0.72×0.03×0.5 = 0.0002 + 0.0056 + 0.0108 = $0.0166
τ = 0.7:  0.0002 + 0.10×0.02 + 0.90×0.06×0.5 = 0.0002 + 0.0020 + 0.0270 = $0.0292
τ = 0.5:  0.0002 + 0.02×0.02 + 0.98×0.10×0.5 = 0.0002 + 0.0004 + 0.0490 = $0.0496
```

When errors are costly, a strict threshold wins even though it escalates more. When errors are cheap (and verifiable downstream), loosen `τ`. The best `τ` depends on `L`, so ask the business what a wrong answer costs.

## 12.3 Rollout and monitoring

Roll out as in Book 6, Chapter 8: **shadow** (invisible comparison), **canary** (1–5%, sticky), **ramp**, with **automatic rollback** on regression. Monitor:

| Metric | Signals |
|---|---|
| Verifier-failure rate; escalation rate | Quality drift (the best single dashboard for SLMs) |
| Input drift | Embedding distance to the training set; length distribution; new tool or file types |
| Output drift | Length, format-error rate, refusal rate |
| Sampled quality score | A judge on 1–2% of traffic, plus human spot checks |
| Latency p50 and p95, GPU utilisation, queue depth | Capacity health |
| Cost per call and per success | Economics (compare to the API baseline monthly) |

## 12.4 Retraining and the data flywheel

Every escalation, verifier failure and user revert is a candidate training example (Chapter 10, step S8). Retrain when: escalation or failure rates rise by a set margin; the product, tools or prompts change; a better base model appears; or on a schedule (monthly or quarterly). Use **champion–challenger**: the new model must beat the current one on a **frozen** test set *and* a **fresh** recent one. Keep the frozen set frozen, so you can see progress across versions, and refresh the recent set so you see today's traffic.

## 12.5 Serving configuration (shape, not gospel)

```bash
# one 8B base serving many LoRA adapters, FP8 weights, prefix caching on (flag names vary by version; check the docs)
vllm serve Qwen/Qwen3-8B \
  --quantization fp8 --enable-prefix-caching \
  --enable-lora --max-lora-rank 64 \
  --lora-modules apply=out/apply-v3 router=out/router-v7 compact=out/compact-v2 \
  --max-model-len 16384 --gpu-memory-utilization 0.90
```

Autoscale on **queue depth and KV-cache usage** (vLLM exports Prometheus metrics that KEDA can read), keep at least two replicas for availability, use n-gram speculation for copy-heavy outputs (apply, compaction), and route per request by adapter name. Details in Book 3, Chapter 10 and Book 5.

## 12.6 Governance

- A **model card** per release: purpose, data sources and filters, training recipe, evaluation results with slices, known failure modes, licence of the base model, owner, rollback plan.
- **Data lineage:** which logs fed which training run, so a deletion request can be honoured by retraining.
- **Privacy:** strip personal data before training; consider whether training on customer content is permitted by your contracts.
- **Licences:** check the base model and any teacher's terms of use for derivative models.
- **Sunset policy:** review every quarter whether the SLM still beats the cheapest adequate API (Book 4, Chapter 3). If a Haiku-class price drop halves the API cost, the break-even volume `N*` doubles.

## 12.7 Tips and anti-patterns

> **Tip: keep the escalation path forever.** The SLM is a cache of the big model's competence on the common cases, not a replacement for it.
> **Tip: version everything together.** Adapter, base model revision, tokenizer, chat template, prompt, grammar and threshold are one deployable unit.
> **Anti-pattern: evaluating only on training-like data.** You'll miss the tail, which is where users get hurt.
> **Anti-pattern: no baseline.** If you didn't measure the API model on the same set, you can't say whether the SLM is good.
> **Anti-pattern: silently retraining.** Every new version goes through the full gate and a staged rollout.

---

# DRILLS AND INTERVIEW QUESTIONS

## Reasoning drills (pen and paper)

**D1. A LoRA with rank 16 on a 4096 × 11008 matrix. Trainable parameters?**
*Answer.* `16 × (4096 + 11008) = 241,664`, versus `4096 × 11008 = 45.1M` for the full matrix (0.54%).

**D2. Memory to full fine-tune a 14B model with mixed-precision AdamW, versus LoRA on a BF16 base with 69M trainable parameters?**
*Answer.* Full: `16 × 14e9 = 224 GB` before activations. LoRA: weights `28 GB` plus adapter states `16 × 69e6 ≈ 1.1 GB`, about 29 GB plus activations.

**D3. GRPO group rewards `[0.2, 0.8, 0.8, 0.2, 0.5, 0.5]`. Advantages?**
*Answer.* Mean 0.5; deviations `−0.3, +0.3, +0.3, −0.3, 0, 0`; variance `0.36/6 = 0.06`; std 0.245. Advantages `[−1.22, +1.22, +1.22, −1.22, 0, 0]`.

**D4. Checkpoint takes 2 minutes, mean time between failures 240 minutes. Young/Daly interval?**
*Answer.* `√(2 × 2 × 240) = √960 ≈ 31 minutes`.

**D5. Tokens per second per GPU for a 70B model on an H100 at 45% MFU?**
*Answer.* `0.45 × 989e12 / (6 × 70e9) = 4.45e14 / 4.2e11 ≈ 1,060 tokens/s`.

**D6. Compute budget `10²⁵` FLOPs. Compute-optimal size and tokens?**
*Answer.* `N = √(1e25/120) = 2.9e11 (289B)`, `D = 20N = 5.8T tokens`.

**D7. Teacher probabilities `[0.7, 0.2, 0.1]`, student `[0.5, 0.3, 0.2]`, `T = 1`. The KL term `KL(teacher ‖ student)`?**
*Answer.* `0.7 ln(0.7/0.5) + 0.2 ln(0.2/0.3) + 0.1 ln(0.1/0.2) = 0.2355 − 0.0811 − 0.0693 = 0.085` nats.

**D8. DPO with `β = 0.1`, chosen log-ratio `+0.4`, rejected `−0.2`. Loss?**
*Answer.* Margin `= 0.1 × (0.4 − (−0.2)) = 0.06`. Loss `= −ln σ(0.06) = ln(1 + e^{−0.06}) ≈ 0.664`. The gradient pushes the chosen likelihood up and the rejected down until the margin grows.

**D9. When does over-training an 8B model beat a Chinchilla-optimal 70B model on lifetime compute?**
*Answer.* Total `= 6ND + 2NS`. Break-even `S ≈ (7.2e23 − 5.9e23)/(1.4e11 − 1.6e10) ≈ 1e12` served tokens (Chapter 3.4).

**D10. Training cost of the apply model (Blueprint 1) on an H100 at $2.82/h?**
*Answer.* 318M tokens; LoRA FLOPs `4 × 7e9 × 3.18e8 = 8.9e18`; at 3.96e14 FLOPS → 22,500 s ≈ 6.2 h ≈ $18.

## Interview questions (by chapter)

**Q4.1 How would you build the training set for an SLM that writes code edits?**
From production traces of the current frontier model: the task, the context the model saw and the edit it produced, kept only where the edit applied cleanly, the build and type-check passed and the user didn't revert it. I'd deduplicate, balance across task types and difficulty, remove secrets and personal data, decontaminate against the eval set, add abstention examples for tasks the SLM shouldn't attempt, and use the same edit format and chat template as serving. Then I'd hold out a slice of recent traffic as the eval.

**Q4.2 Why mask the prompt tokens in the loss?**
The model should learn to produce responses given the context, not to predict system prompts, user text or tool outputs. Including them wastes capacity and can teach the model to generate text that looks like tool output or user messages.


**Q5.1 Why does full fine-tuning of a 14B model need more than 200 GB?**
Mixed-precision AdamW keeps 16 bytes per parameter: BF16 weights and gradients (2 + 2), an FP32 master copy (4) and two FP32 Adam moments (4 + 4). That's 224 GB for 14B parameters, plus activations for the backward pass, which can add tens of GB per long sequence without gradient checkpointing.

**Q5.2 Explain LoRA.**
Freeze the pretrained weight `W₀` and learn a low-rank update `ΔW = B·A` with `A` of shape `r × k` and `B` of shape `d × r`, scaled by `α / r`. `B` starts at zero so training starts from the original model. Trainable parameters drop from `d·k` to `r·(d + k)`, under 1% of the model at rank 16, and optimizer memory drops with them. The update can be merged into `W₀` for zero inference overhead, or kept separate so many adapters share one base.

**Q5.3 What does QLoRA add?**
It stores the frozen base in 4-bit NormalFloat, which suits normally distributed weights, quantizes the per-block scales themselves (double quantization, saving about 0.37 bits per weight) and pages optimizer states to CPU memory during spikes. Adapters stay in BF16. It cuts base memory about four times compared with BF16, so a 70B model can be fine-tuned on one 80 GB GPU.

**Q5.4 How do you serve 40 fine-tuned variants cheaply?**
Train them as LoRA adapters on one base model and serve them with multi-LoRA: one copy of the base weights, adapters loaded on demand, requests for different adapters batched together with specialised kernels. Cost is close to serving the base alone. I'd watch adapter count limits, the extra latency of loading cold adapters, and that prefix caches are per adapter.


**Q6.1 Write the knowledge distillation loss and explain the temperature.**
`L = (1 − λ)·CE(y, p_S) + λ·T²·KL(softmax(z_T/T) ‖ softmax(z_S/T))`. The temperature softens both distributions so the student learns the teacher's relative preferences among wrong tokens, not just its top choice. The `T²` factor compensates for the soft term's gradients shrinking as `1/T²`, keeping the two terms balanced.

**Q6.2 How would you distill a frontier model into a 7B coding SLM?**
Collect real prompts for the step, sample several teacher outputs per prompt, keep only outputs that pass deterministic checks (applies, parses, type-checks, builds, passes tests), and fine-tune the 7B student on those with LoRA or full SFT. Evaluate on held-out recent prompts by task success and cost per success, not by similarity to the teacher. If an open teacher is available, add on-policy distillation to fix exposure bias, and finish with RL on the same verifiers (Chapter 7).


**Q7.1 Derive DPO in a few lines.**
The KL-regularised RL objective `max E[r] − β·KL(π ‖ π_ref)` has optimal policy `π* ∝ π_ref · exp(r/β)`, so the reward can be written as `r = β·log(π*/π_ref) + β·log Z`. Plug that into the Bradley-Terry model `P(y_w ≻ y_l) = σ(r_w − r_l)`: the partition function cancels, giving the loss `−log σ(β·log(π_θ(y_w)/π_ref(y_w)) − β·log(π_θ(y_l)/π_ref(y_l)))`. It trains the policy directly on preference pairs with no reward model or sampling loop.

**Q7.2 What is GRPO and why did DeepSeek use it?**
A PPO-style method that drops the value network. For each prompt it samples a group of outputs, scores them, and uses each output's reward relative to the group's mean, divided by the group's standard deviation, as the advantage. It saves the memory and instability of training a critic as large as the policy, and with rule-based rewards (correct answer, passing tests) it scales well. DeepSeek used it for math reasoning and for R1.

**Q7.3 How would you design the reward for an SLM that fixes TypeScript build errors?**
Zero if the patch doesn't apply or doesn't parse. Otherwise credit for the original error disappearing, for `tsc` passing with no new errors, for the build passing and for existing tests still passing, with penalties for suppressions (`@ts-ignore`, `any` casts, disabling rules), for touching files unrelated to the error and for excess length. Tests and config are read-only to the model, and I'd review a sample of high-reward patches each run to catch new hacks.


**Q9.1 When would you use an SLM in an agent system?**
For steps that are narrow, high-volume and verifiable: routing and intent classification, extraction into a schema, tool-argument generation, summarising or compacting context, commit messages, applying edits, fixing common lint and type errors. Those steps use a small slice of a frontier model's ability, run constantly, and have automatic checks, so a fine-tuned 1B to 8B model with constrained decoding can match the large model's quality at a fraction of the cost and latency. I'd keep a frontier model for planning, open-ended code generation and recovery from unusual failures, and route between them.

**Q9.2 What's the risk of replacing an LLM step with an SLM?**
Quality loss on the tail: inputs unlike the training data, long contexts, unusual failures. I'd manage it with an eval that includes hard and out-of-distribution cases, a verifier after every call, escalation to the larger model on failure or low confidence, a shadow period, and monitoring of escalation rates. If escalation stays high, the SLM isn't saving money.


**Q10.1 Walk me through turning an LLM step in our agent into an SLM.**
Log every call to that step with its inputs, outputs and an outcome signal. Filter to successful cases, remove sensitive data, deduplicate and balance, and hold out recent traffic as an eval with automatic checks. Choose a base model sized for the latency budget, fine-tune with LoRA on verified teacher outputs, then add DPO or GRPO if there's a verifier. Compare against the current model on task success, cost per success and latency, including the hard and unusual cases. Deploy in shadow, then canary behind a router with escalation on failure, and feed escalations back into the next training round on a fixed cadence.

**Q10.2 What makes a step a bad candidate for an SLM?**
Low volume (savings don't cover the people cost), no automatic verifier (hard to train or trust), open-ended reasoning or planning, inputs that change rapidly, or a step where a failure is very expensive and hard to detect. Main code generation in an app builder is usually in this group, while apply, summarise, route and commit-message steps are good candidates.


# Book 3. Inference Engines: Prefill and Decode, the KV Cache, Batching, Caching, PD Disaggregation, Speculative Decoding and Quantization

*Part of the series "LLM Systems Engineering". Layer of the stack: the serving runtime (vLLM, SGLang, TensorRT-LLM, Dynamo, llm-d).*

This book explains every mechanism inside a modern inference server that turns model weights into a fast, cheap API: the two phases of a request, the KV cache and how to shrink it, batching and memory management, prefix caching and KV tiering, separating prefill from decode, speculative decoding, constrained decoding, quantization, and how to configure, benchmark and operate an engine in production. Almost every buzzword your interviewer used lives here.

**Prerequisites:** Book 0 (the generation loop) and Book 1, Chapter 1 (the roofline and why decode is memory-bound). The key facts are repeated where needed.

> **The restaurant, again (from Book 1).** Prefill is reading the customer's whole order at once. Decode is plating one dish at a time, each needing a fetch from the fridge (the weights). The KV cache is each table's order notepad. Continuous batching is a rolling table service. Prefix caching is the shared mise en place. PD disaggregation is splitting the prep kitchen from the plating line. Speculative decoding is a junior cook drafting several dishes and the head chef approving them in one glance. Quantisation is smaller containers. If a technique doesn't reduce fridge trips, notepad size or kitchen idle time, it isn't helping.

**How each chapter is built:** intuition and the problem, the formal model, worked numbers on an H100 (and newer hardware where it matters), diagrams, tips, anti-patterns. **Interview questions are at the end.**

All arithmetic was checked by hand, not by running code. Engine flags and APIs change quickly (this book cites vLLM v0.31 and later behaviours as of late 2026), so check the current docs before copying a command.

## Contents

1. Prefill, decode and the latency metrics
2. The KV cache: what a transformer must remember
3. Batching, PagedAttention, chunked prefill and scheduling
4. Prefix caching, KV tiering and KV-aware routing
5. PD disaggregation
6. Speculative decoding, from the math to fast apply
7. Constrained and structured decoding
8. Quantization math
9. The engines and orchestration layers, compared
10. Operating an engine: configuration, benchmarking and failure modes
11. The 2026 serving frontier: hybrid attention, long context, MoE and agent serving
12. Drills and interview questions

---
# Chapter 1. Prefill, decode and the latency metrics

> **Analogy.** A table's order arrives as a long paragraph. *Prefill* is the chef reading the whole paragraph at once (fast per word, uses all the chefs' brains). *Decode* is then plating one dish at a time, each requiring a trip to the fridge (slow per dish, mostly walking). The customer measures two clocks: how long until the first dish arrives (**TTFT**) and how fast later dishes keep coming (**TPOT**).

> **Tip.** When someone says "it's slow", ask *which clock*. Slow first dish is usually queueing or a big prefill. Slow stream is memory bandwidth, batch size or KV size.

## 1.1 The two phases of every request

**Prefill.** The model processes the whole prompt in one forward pass, all tokens in parallel. It writes K and V for every prompt token into the cache and produces the logits for the first output token. Thousands of tokens go through each weight matrix together, so intensity is in the thousands and prefill is **compute-bound**.

```
prefill time ≈ (2 · N · prompt_tokens + attention FLOPs) / (MFU × peak_FLOPS)
```

**Decode.** The model generates one token per step per sequence, reading all weights and that sequence's KV cache each step. Intensity is about the batch size, so decode is **memory-bound**.

```
decode step time ≈ (weight bytes + KV bytes read for the whole batch) / (MBU × bandwidth)
```

## 1.2 The metrics an architect uses

| Metric | Meaning | Mostly set by |
|---|---|---|
| **TTFT** (time to first token) | Request arrival to first output token | Queue wait + prefill time |
| **TPOT** (time per output token) | Average gap between output tokens after the first | Decode step time |
| **ITL** (inter-token latency) | The distribution of those gaps (look at p95 and p99, not the mean) | Decode step time, plus stalls when big prefills run in the same batch |
| **E2E latency** | Arrival to last token | `TTFT + (output_tokens − 1) × TPOT` |
| **Throughput** | Tokens or requests per second for the whole system | Batch size, utilization |
| **Goodput** | Requests per second that meet **all** latency SLOs | The thing you actually optimize (term from the DistServe paper) |
| **SLO** | The target, for example "p90 TTFT under 1 s and p90 TPOT under 50 ms" | Product requirements |

Throughput and latency pull against each other. Bigger batches raise throughput and slow each user down. Goodput combines them: a system that serves 1,000 requests per second but misses its TPOT target on half of them has a goodput of 500.

## 1.3 Worked example: a chat request on an 8B model

3,000-token prompt, 500-token answer, Llama 3 8B on one H100, about 32 concurrent users.

- **Prefill:** `2 × 8e9 × 3,000 = 4.8e13 FLOPs`. Attention adds about 5% at this length. At 60% MFU (593 TFLOPS), that's about **85 ms**.
- **Decode step:** weights 16 GB + KV for 32 users at about 3,500 tokens each (32 × 3,500 × 128 KB ≈ 14.7 GB) ≈ 30.7 GB per step. At 70% MBU (2.35 TB/s), about **13 ms per step**.
- **E2E:** about 0.1 s TTFT (if no queue) + 499 × 13 ms ≈ **6.6 s**. For chat, decode dominates the user's wait.

## 1.4 Agent requests are different: prefill dominates the cost

An agent step re-sends a long context (system prompt, tool definitions, files, earlier tool results) and writes a short output (a tool call). Manus reports about **100 input tokens for every output token** in its agent, and about 50 tool calls per task ([Manus, context engineering](https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus)).

**Example.** One agent step on the same 8B model: 40,000 tokens of context, 300 output tokens.

- Prefill without any caching: `2 × 8e9 × 40,000 = 6.4e14 FLOPs`, plus about 4.2e14 for attention at this length, about **1.8 s of the whole GPU**. Prefill is compute-bound, so this time can't be shared with other users.
- Decode: 300 steps of about 15 ms, but each step is shared with about 31 other users, so this request's share is about `300 × 15 ms ÷ 32 ≈ 0.14 GPU-seconds`.

Prefill is about **93% of the GPU cost** of this step. That's why for agents the biggest lever is avoiding prefill, which is prefix caching (Chapter 4). With 37,000 of the 40,000 tokens cached, prefill drops to roughly 0.2 s.

## 1.5 Why APIs charge more for output tokens

Per token, prefill is a cheap, efficient compute-bound pass. On the 8B model, one input token costs `2 × 8e9 ÷ 593e12 ≈ 27 µs` of GPU time. One output token costs its share of a memory-bound step. At batch 128 and short contexts, that's about `14 ms ÷ 128 ≈ 110 µs`, about 4 times more. At smaller batches or longer contexts, the ratio is higher still. That's roughly why API prices put output at 4 to 5 times the input price.


## 1.6 The formal latency model

Putting the pieces together, with `N` parameters, `L` layers, width `d`, weights of `W` bytes, KV bytes per token `κ`, utilizations MFU and MBU:

```
TTFT  = T_queue + T_prefill + T_network

T_prefill ≈ [ 2·N·L_new  +  4·d·L·L_new·(L_cached + L_new/2) ] / (MFU · peak_FLOPS)
            (L_new = uncached prompt tokens, L_cached = tokens served from the prefix cache)

TPOT(B, S̄) ≈ [ W + B · S̄ · κ ] / (MBU · bandwidth)  +  T_communication  +  T_overhead
            (B = sequences in the batch, S̄ = their average context length)

E2E   = TTFT + (n_out − 1) · TPOT
throughput (tokens/s) = B / TPOT
```

**Two limits on batch size:**

```
memory limit:    B_mem = free_memory / (S̄_max · κ)
latency limit:   TPOT(B) ≤ SLO   →   B_lat = (SLO · MBU · bandwidth − W) / (S̄ · κ)
usable batch     B* = min(B_mem, B_lat)
```

**Worked example.** Llama 3 8B on one H100, average context 4,000 tokens, TPOT target 25 ms, MBU 70% (2.35 TB/s effective), 60 GB free for KV.

| Setup | Per-sequence KV at 4K | B_lat | B_mem | B* | Throughput |
|---|---|---|---|---|---|
| BF16 weights, BF16 KV | 0.52 GB | (58.6 − 16) / 0.52 ≈ 81 | 60 / 0.52 ≈ 114 | 81 | ~3,240 tok/s |
| BF16 weights, FP8 KV | 0.26 GB | (58.6 − 16) / 0.26 ≈ 162 | ≈ 229 | 162 | ~6,500 tok/s |
| FP8 weights, FP8 KV | 0.26 GB | (58.6 − 8) / 0.26 ≈ 193 | ≈ 260 | 193 | ~7,700 tok/s |

(`58.6 GB = 25 ms × 2.35 TB/s` is the byte budget of one step.) The latency target, not memory, is the binding limit here, and halving the KV cache doubles the throughput you can sell at the same SLO. That's the economic case for FP8 KV caches, GQA and MLA in one table.

## 1.7 Capacity planning with Little's law

**Scenario.** Peak traffic 90 requests per second. Each request has a 2,000-token prompt (60% served from the prefix cache) and 400 output tokens. Replicas are the FP8 setup above (193 concurrent sequences at 25 ms TPOT).

1. **Decode time per request:** 400 × 25 ms = 10 s. Little's law: `90 × 10 = 900` sequences decoding at once at peak.
2. **Decode slots per replica:** 193, so about 4.7 replicas for decode alone.
3. **Prefill load:** 800 uncached tokens per request, `2 × 8e9 × 800 ≈ 1.3e13` FLOPs, about 22 ms at 60% MFU. Per replica at `90 / 4.7 ≈ 19` requests per second, that's about 0.42 s of compute per second, competing with decode. With chunked prefill the prefill fills idle compute, but steps get longer, so budget roughly a third more capacity.
4. **Headroom** for traffic spikes and failures: 20 to 30%.
5. **Result:** about 4.7 × 1.33 × 1.25 ≈ **8 H100 replicas**. Then load-test, because utilizations are assumptions.

## 1.8 The interference problem

In a colocated server, prefill and decode share each batch step. A prefill of `P` tokens added to a step makes that step last `T_decode + T_prefill(P)`, and every streaming user waits for it.

**Example.** The 8B server above decodes in 25 ms steps. A 16,384-token agent prompt arrives with no cache hit:

```
T_prefill ≈ (2 × 8e9 × 16,384 + 2 × 16,384² × 4,096 × 32) / 593e12 ≈ (2.6e14 + 0.7e14) / 5.93e14 ≈ 0.56 s
```

Without chunking, every user's stream freezes for about 560 ms. With 2,048-token chunks, about eight consecutive steps stretch to roughly 90 to 100 ms each: no freeze, but p99 inter-token latency quadruples during the burst. Three fixes, in increasing complexity: chunked prefill (Chapter 3), more prefix cache hits so prefills are small (Chapter 4), and running prefill on separate GPUs (Chapter 5).

## 1.9 Anti-patterns

- **Reporting mean ITL.** Users feel the p99 stalls. Report p50, p95 and p99 for TTFT and ITL.
- **Benchmarking with short prompts** when production traffic is long agent contexts. Prefill behaviour and cache hits decide the real numbers.
- **Leaving queueing out of TTFT.** Under load, queue time is often bigger than prefill time.
- **Using per-user tokens per second as a capacity metric.** Capacity is goodput at your SLO.
- **Setting the maximum batch size without checking KV memory** at your real context lengths, which leads to preemption storms.

---

# Chapter 2. The KV cache: what a transformer must remember

> **Analogy: the order notepad.** Every table has a notepad listing everything they've ordered and said. Without it, the waiter would re-ask the whole table's history before every dish. The notepad saves effort but takes space, and a busy restaurant has hundreds of notepads. **GQA** writes shorter notes, **MLA** keeps a compressed shorthand, **FP8 KV** uses a smaller font, and **sliding window** only keeps the last few pages.

> **Trick: memorise one number per model.** KV bytes per token (Llama 3 8B: 128 KB; 70B: 320 KB). Multiply by tokens in flight and you know whether you're memory-bound before running anything.

## 2.1 One step of generation

For each new token, the model runs one forward pass:

1. **Embed** the token into a vector of size `d` (4,096 for Llama 3 8B).
2. For each of the `n_layers` layers:
   - **Attention.** Project the vector into a query `q`, a key `k` and a value `v` (several heads). Compare `q` with the keys of every earlier token: `scores = q · Kᵀ / √d_head`. Softmax the scores into weights and take the weighted sum of earlier values `V`. Project the result back to size `d`.
   - **MLP.** Expand to a larger size (14,336 for Llama 3 8B), apply a gated activation (SwiGLU), and project back. Most of the parameters and FLOPs live here.
   - Residual connections and normalization around both.
3. **LM head.** Project to vocabulary size (128K for Llama 3) to get logits.
4. **Sample** the next token (greedy, temperature, top-p) and append it.

## 2.2 Why the KV cache exists

In causal attention, token `t` attends only to tokens `1..t`. The key and value of an earlier token depend only on that token and the ones before it, so **they never change once computed**. The query is only needed for the token being generated now.

So you store every layer's K and V for every token generated so far: that's the **KV cache**. Without it, generating token `t` would recompute the K and V projections for all `t` earlier tokens, and generating `n` tokens would cost `O(n²)` projection work. With it, each step computes projections for one new token and reads the cached K and V.

The KV cache trades compute for memory. That trade is why memory, not compute, becomes the bottleneck in serving.

## 2.3 How big is it?

```
KV bytes per token = 2 (K and V) × n_layers × n_kv_heads × head_dim × bytes_per_value
```

| Model | Layers | KV heads | Head dim | Bytes per token (BF16) | 8K-token sequence |
|---|---|---|---|---|---|
| Llama 3 8B (GQA) | 32 | 8 | 128 | 2×32×8×128×2 = **128 KB** | 1.0 GB |
| Llama 3 70B (GQA) | 80 | 8 | 128 | 2×80×8×128×2 = **320 KB** | 2.5 GB |
| A 70B model with full MHA (64 KV heads) | 80 | 64 | 128 | **2.5 MB** | 20 GB |
| DeepSeek-V3 (MLA, explained below) | 61 | n/a | 512 + 64 latent | 576 × 61 × 2 ≈ **69 KB** | 0.55 GB |

At 100 concurrent users with 8K context, a 70B GQA model needs 250 GB of KV cache, which is more than its 140 GB of weights. **At scale, the KV cache is the dominant memory cost**, so most serving innovations are about storing, sharing, moving or shrinking it.

## 2.4 Shrinking the KV cache

- **MHA (multi-head attention):** every query head has its own K and V head. The largest cache.
- **MQA (multi-query attention):** all query heads share one K and V head. The smallest cache, with some quality loss.
- **GQA (grouped-query attention):** query heads are grouped and each group shares one K and V head. Llama 3 70B has 64 query heads and 8 KV heads, so the cache is 8 times smaller than MHA with little quality loss. Most open models use GQA now.
- **MLA (multi-head latent attention, DeepSeek-V2 and V3):** instead of storing K and V per head, store one compressed latent vector `c` per token per layer (size 512 in V3) plus a small decoupled RoPE key (size 64). K and V for all 128 heads are reconstructed from `c` by up-projection matrices. At inference, those up-projections can be folded ("absorbed") into the query and output projections, so the full K and V are never materialised. DeepSeek-V3 stores 576 values per token per layer, where full MHA with 128 heads of size 128 would need `2 × 128 × 128 = 32,768`, about 57 times fewer.
- **Sliding-window attention:** some layers attend only to the last W tokens (Mistral, Gemma's local layers), so their cache is capped at W tokens.
- **Sparse and compressed attention:** DeepSeek-V3.2 introduced DeepSeek Sparse Attention, where a cheap indexer picks the top-k past tokens to attend to. DeepSeek-V4 compresses KV along the sequence (one entry per 4 tokens in its CSA layers, per 128 tokens in its HCA layers) and stores most entries in FP8. Hugging Face reports that V4 needs roughly 2% of the KV cache of an 8-head GQA model in BF16 ([Hugging Face on DeepSeek-V4](https://huggingface.co/blog/deepseekv4)).
- **KV quantization:** store K and V in FP8 or INT8 instead of BF16, halving the cache and doubling the users that fit.

## 2.5 KV capacity planning, step by step

1. Free memory for KV = GPU memory × number of GPUs − weights − activation workspace − framework overhead.
2. Tokens that fit = free memory ÷ KV bytes per token.
3. Concurrent sequences = tokens that fit ÷ average context per sequence.
4. Check against Little's law: needed concurrency = arrival rate × average time in system.

**Example.** Llama 3 70B in FP8 (70 GB of weights) on 4 H100s (320 GB). Leave 20 GB for workspace: 230 GB free. KV in FP8 is 160 KB per token, so about 1.4 million tokens fit, or about 340 users at 4K context. If traffic is 20 requests per second and each request lasts 15 seconds, you need 300 in flight, which fits with some headroom.


## 2.6 MLA, with the math

Standard attention computes, for head `h` and token `t` with hidden state `h_t`:

```
k_t^h = W_K^h · h_t ,   v_t^h = W_V^h · h_t        cache: 2 · n_h · d_h values per token per layer
```

**Multi-head latent attention** (DeepSeek-V2 and V3) first compresses the hidden state into one small latent vector, and rebuilds every head's key and value from it:

```
c_t      = W_DKV · h_t                 c_t has d_c = 512 values       (down-projection, cached)
k_t^C,h  = W_UK^h · c_t                per-head key part             (up-projection, not cached)
v_t^h    = W_UV^h · c_t                per-head value                (up-projection, not cached)
k_t^R    = RoPE( W_KR · h_t )          d_R = 64 values, shared by all heads (cached)

cache per token per layer = d_c + d_R = 576 values      (vs 2 × 128 × 128 = 32,768 for full MHA in V3's shape)
```

**The absorption trick.** If you rebuilt full keys and values every step, you'd save memory but spend compute. Instead, fold the up-projections into neighbouring matrices:

```
score(t, s) for head h = (q_t^C,h)ᵀ · W_UK^h · c_s  +  (q_t^R,h)ᵀ · k_s^R
                        = (q̃_t^h)ᵀ · c_s  +  …        where q̃_t^h = (W_UK^h)ᵀ · q_t^C,h   (computed once per step)

output for head h = Σ_s a_ts · W_UV^h · c_s = W_UV^h · ( Σ_s a_ts · c_s )   → W_UV^h is folded into W_O
```

Attention then runs directly over the 512-value latents, which all 128 heads share. Each cached number is reused by 128 heads instead of 8 (GQA), so the attention part of decode does about 16 times more work per byte read. MLA makes decode attention far less memory-bound, on top of shrinking the cache.

**Why the separate RoPE key?** RoPE rotates queries and keys by position-dependent matrices. That rotation would sit between `W_UK^h` and the query and change with every position pair, so it couldn't be folded in. DeepSeek carries position in a small separate key (64 values) that is shared across heads and cached as is.

## 2.7 Worked example: 100 users at 16K context on a 70B model

Llama 3 70B shape (80 layers, head size 128), 100 concurrent users, 16,384 tokens each:

| Attention design | KV per token | Per user at 16K | 100 users |
|---|---|---|---|
| Full MHA, 64 KV heads, BF16 (counterfactual) | 2.62 MB | 42.9 GB | **4.29 TB** |
| GQA, 8 KV heads, BF16 (the real Llama 3 70B) | 320 KB | 5.37 GB | **537 GB** |
| GQA, FP8 KV | 160 KB | 2.68 GB | **268 GB** |
| MLA-style latent (576 values × 80 layers, BF16), for comparison | 90 KB | 1.51 GB | **151 GB** |

Add the weights: 141 GB in BF16 or 71 GB in FP8.

- **GQA with BF16 everything:** 537 + 141 = 678 GB, more than a full 8×H100 node (640 GB). You'd need 8×H200 (1,128 GB) or two nodes.
- **GQA with FP8 weights and FP8 KV:** 268 + 71 = 339 GB. It fits on one 8×H100 node with room for workspace and spikes, or on 4×H200.
- **MHA:** impossible at any sensible cost, which is why nobody ships long-context models with full MHA any more.

## 2.8 KV quantization and KV eviction

**Quantization** (lossless enough for most uses):
- **FP8 KV** (E4M3 with per-tensor or per-head scales) halves the cache. Supported by vLLM, SGLang and TensorRT-LLM. Quality loss is usually small. Check it on long-context retrieval evals.
- **INT4 or 2-bit KV** (for example KIVI, which quantizes keys per channel and values per token, because their outliers sit in different dimensions) saves more but is riskier.

**Eviction** (lossy, the model forgets tokens):
- **Attention sinks plus a sliding window (StreamingLLM):** keep the first few tokens (models put a lot of attention on them) and the most recent window.
- **Heavy hitters (H2O), SnapKV and similar:** keep the tokens that got the most attention and drop the rest.

Eviction is acceptable for long casual chats. It's dangerous for code and agents, where the model must recall an exact identifier from 30,000 tokens ago. For those workloads, prefer compression designs built into the model (GQA, MLA, sparse attention) and offloading over eviction.

## 2.9 Anti-patterns

- **"The model supports 128K, so we can serve 128K."** The context window is what the model can attend to. What you can afford to serve is set by KV memory per user × users.
- **Forgetting that KV grows linearly with context and with users** while the weights are a fixed cost.
- **Lossy KV eviction for coding agents.** Exact recall matters there.
- **Rebuilding full K and V for MLA at every step** instead of absorbing the up-projections, which throws away MLA's compute advantage.

---

# Chapter 3. Batching, PagedAttention, chunked prefill and scheduling

> **Analogy: rolling table service.** Old style: seat a group, serve everyone, wait for the slowest eater, only then seat the next group (static batching). Modern style: the moment one table finishes, seat someone new (continuous batching). **PagedAttention** is keeping each notepad in a binder of fixed-size pages so no space is wasted. **Chunked prefill** is reading a huge order in instalments so the rest of the room keeps getting served.

## 3.1 Static, dynamic and continuous batching

- **Static batching:** collect N requests, run them together until the longest one finishes. Short requests sit idle, and new requests wait for the whole batch.
- **Dynamic batching:** form batches by time window or size. Better, but still at the request level.
- **Continuous batching** (also called in-flight or iteration-level batching, from the Orca paper, OSDI 2022): the scheduler decides **at every decode step** which sequences are in the batch. A finished sequence leaves immediately and a waiting one joins at the next step. GPUs stay full, and this alone gives several times the throughput of static batching. Every modern engine (vLLM, SGLang, TensorRT-LLM, TGI) does it.

## 3.2 PagedAttention

**The problem.** Older servers reserved a contiguous KV region for each request's maximum length. Most requests never used it all, so memory was lost to reservation and fragmentation, and fewer requests fit in a batch.

**The fix (vLLM, SOSP 2023).** Split the KV cache into fixed-size **blocks** (for example 16 tokens). Each sequence has a **block table** mapping logical token positions to physical blocks, exactly like an operating system's page table. Blocks are allocated only when needed, so almost no memory is wasted. Blocks can be **shared** between sequences (copy-on-write), which makes parallel sampling, beam search and shared prompt prefixes cheap. The paper reports 2 to 4 times the throughput of FasterTransformer and Orca at the same latency ([PagedAttention paper](https://arxiv.org/abs/2309.06180)).

Block sharing is also the base for prefix caching (Chapter 4).

## 3.3 Chunked prefill

**The problem.** With continuous batching, when a 30,000-token prompt arrives its prefill runs in the same step as everyone's decode. That step takes hundreds of milliseconds, and every streaming user sees a stall. Inter-token latency spikes at p99.

**The fix (Sarathi and Sarathi-Serve).** Split the long prefill into chunks (say 512 to 2,048 tokens) and run one chunk per step alongside the ongoing decodes. Each step has a token budget. Decodes never pause, and the extra compute of the prefill chunk fills the idle compute units left by the memory-bound decodes ([Sarathi-Serve](https://arxiv.org/abs/2403.02310)).

**The trade-off.** The long prompt's TTFT goes up a little, because its prefill is spread over several steps, and each chunk must reread the KV of earlier chunks. In exchange, p99 ITL becomes smooth for everyone else. vLLM enables chunked prefill by default in its current engine.

## 3.4 When memory runs out: preemption

If the KV cache fills, the scheduler must evict something. It can **swap** a sequence's KV blocks to CPU memory and bring them back later, or **recompute** them by re-running prefill. Recompute is usually cheaper for short sequences, swapping for long ones. Both add latency to the evicted request.

## 3.5 Scheduling policies

- **FCFS** (first come, first served): simple and fair, but suffers head-of-line blocking.
- **Priority classes:** interactive before batch, paid tier before free tier.
- **Prefix-aware or cache-aware:** schedule requests that share a cached prefix together, and prefer requests with high cache hits (SGLang does this with its radix tree).
- **SLO-aware:** admit a request only if the batch will still meet its TPOT target.
- **Per-tenant fairness:** caps so one tenant can't take the whole GPU.

## 3.6 Kernel-level tricks you should name

- **FlashAttention:** computes exact attention in tiles that fit in on-chip SRAM, never writing the full `L × L` score matrix to HBM. The FLOPs are the same, but memory traffic drops, so it's much faster for long sequences. FlashAttention-3 targets Hopper GPUs with FP8 support.
- **FlashDecoding (split-KV):** at decode with small batch and long context, there's too little parallel work per sequence. Split the KV cache along the sequence dimension across thread blocks and combine the partial results.
- **CUDA graphs:** record the decode step's kernel launches once and replay them, removing CPU launch overhead, which matters when each step takes only a few milliseconds.
- **Kernel fusion:** combine operations such as normalization, activation and quantization into one kernel to avoid extra HBM round trips.


## 3.7 PagedAttention block math

With a block size of `b_s` tokens, a sequence wastes at most `b_s − 1` token slots (the unfilled part of its last block), and on average about `(b_s − 1) / 2`.

**Worked comparison.** Llama 3 8B (128 KB per token), 60 GB free for KV, maximum context 8K, average actual context 1,500 tokens.

```
reserve the maximum per sequence:   8,192 × 128 KB = 1 GB per sequence  → 60 sequences
paged, 16-token blocks:              1,500 × 128 KB + ~7.5 × 128 KB ≈ 193 MB per sequence  → ~310 sequences
```

About five times more sequences fit, which means a larger batch, which (Book 1, Chapter 1.4) means cheaper tokens.

**The block table.** Each sequence keeps a list mapping its logical blocks (tokens 0–15, 16–31, …) to physical block ids anywhere in GPU memory. The attention kernel follows the table to gather K and V.

**Sharing and copy-on-write.** Physical blocks carry reference counts. When you sample 4 answers for one prompt, all 4 sequences point at the same prompt blocks, so memory is one prompt plus 4 sets of generated tokens. A block is copied only when a sequence needs to write into a shared, partly filled block. The same reference counting powers prefix caching across requests (Chapter 4).

**Block size trade-off.** Smaller blocks waste less memory but make block tables bigger and gather operations less efficient. 16 tokens is a common default.

## 3.8 Swap or recompute? The math

When the KV cache is full and a sequence must be preempted, the engine either copies its blocks to CPU memory (swap) or drops them and runs prefill again later (recompute).

```
swap cost (out and back in)  ≈ 2 · S · κ / PCIe_bandwidth
recompute cost               ≈ T_prefill(S) ≈ 2 · N · S / (MFU · peak_FLOPS)   (+ attention)
```

Per token on Llama 3 8B (`κ = 128 KB`, about 50 GB/s effective PCIe, 593 TFLOPS at 60% MFU):

```
swap:      2 × 128 KB / 50 GB/s ≈ 5.2 µs per token
recompute: 2 × 8e9 / 5.93e14      ≈ 27 µs per token
```

Swapping moves less work per token, but it ties up PCIe and CPU memory, needs careful asynchronous copies, and helps little for short sequences. Recomputing reuses compute that is idle during memory-bound decode and is simpler, and with prefix caching often only part of the prompt needs recomputing. vLLM's current engine preempts by recomputation. Either way, frequent preemption means the batch limit is set too high for the real context lengths.

## 3.9 FlashAttention: the online softmax

**The problem.** Plain attention computes the score matrix `S = Q·Kᵀ` of size `L × L`, writes it to HBM, reads it back for the softmax, writes `P`, then reads it again to multiply by `V`. At `L = 32K` that's about a billion scores per head per layer, and the HBM traffic, not the FLOPs, makes it slow.

**The trick.** Process keys and values in blocks that fit in on-chip SRAM, keeping a running maximum and running sum for each query row so the softmax can be computed incrementally. For each new key block `j`:

```
m_j = max( m_(j−1), rowmax(S_j) )                                 running maximum
ℓ_j = e^(m_(j−1) − m_j) · ℓ_(j−1)  +  rowsum( e^(S_j − m_j) )        running denominator
O_j = e^(m_(j−1) − m_j) · O_(j−1)  +  e^(S_j − m_j) · V_j            running (unnormalised) output
final output = O_last / ℓ_last
```

The rescaling factor `e^(m_old − m_new)` corrects earlier partial results whenever a larger score appears, so the result is **exactly** standard softmax attention. The `L × L` matrix never touches HBM. FLOPs are the same, HBM traffic drops sharply, and for training the backward pass recomputes scores block by block instead of storing them.

## 3.10 Anti-patterns

- **Turning off chunked prefill to get a better TTFT number** and then wondering why p99 inter-token latency exploded.
- **Setting the batch limit from GPU memory alone,** without checking the TPOT target and real context lengths, which leads to preemption thrash.
- **Shortest-job-first scheduling without aging.** It lowers mean latency but can starve long requests. Output length also has to be predicted, which is unreliable.
- **Ignoring CPU overhead** (no CUDA graphs, Python on the hot path) when steps are only a few milliseconds.

---

# Chapter 4. Prefix caching, KV tiering and KV-aware routing

> **Analogy: shared mise en place.** If every dish starts with the same sauce base, prepare it once and reuse it. Prefix caching is exactly that: the system prompt, tool definitions and project context are the sauce base, and the notepad entries for them are cooked once. KV tiering is moving unused sauce from the counter (GPU) to the fridge (CPU memory) to the freezer (SSD), and **KV-aware routing** is sending each customer to the chef who already has their sauce prepared.

## 4.0 Intuition

Agents and chats send the same long prefix again and again: the system prompt, the tool definitions, the project files, the conversation so far. The K and V for those tokens are identical every time, because K and V at position `t` depend only on tokens `1..t`. This chapter is about never computing them twice, inside one GPU, across memory tiers and across a fleet of servers. Book 4, Chapter 4 covers the application side: provider prompt caching prices and how to structure prompts so the cache hits.

## 4.1 Prefix caching inside the engine

When two requests start with the same tokens, their K and V for that shared prefix are identical, because K and V at position `t` depend only on tokens `1..t`. So the engine can keep those KV blocks and skip prefill for them.

**vLLM's automatic prefix caching** hashes each full KV block (say 16 tokens) together with the hash of the block before it, plus extra keys such as the LoRA adapter id. A table maps block hashes to physical blocks. When a request arrives, the engine walks its prompt block by block, reuses the longest chain of hits, and runs prefill only for the rest. Unreferenced blocks are evicted least-recently-used first. Only full blocks are cached, and the chained hash means a block matches only if everything before it also matches.

**SGLang's RadixAttention** stores cached prefixes in a radix tree whose edges are token sequences, matches the longest prefix of each new request, evicts least-recently-used leaves, and orders the waiting queue to favour requests with long cached prefixes so hits go up ([SGLang paper](https://arxiv.org/abs/2312.07104)).

**What it saves.** Prefill compute is proportional to the uncached tokens (plus attention from new tokens to the cached ones). At a 90% hit rate on a long agent context, prefill cost drops by roughly 85 to 90% and TTFT drops with it.

**The rule everything follows:** the cache matches an **exact prefix**. Change one token near the start of the prompt and every block after it misses.


## 4.2 The savings math, and why memory limits the hit rate

**TTFT with a prefix hit.** Use the formula from 1.6 with `L_cached` tokens served from cache.

**Example.** An agent step on Llama 3 70B with TP4 (4 × 593 TFLOPS at 60% MFU ≈ 2.37e15 FLOPS), 30,000-token prompt.

```
no cache:          2 × 70e9 × 30,000  +  2 × 30,000² × 8,192 × 80
                 = 4.2e15 + 1.18e15 = 5.4e15 FLOPs   → ~2.3 s
28,000 cached:     2 × 70e9 × 2,000  +  4 × 8,192 × 80 × 2,000 × (28,000 + 1,000)
                 = 2.8e14 + 1.5e14 = 4.3e14 FLOPs    → ~0.18 s
```

TTFT drops about 13 times, and so does the GPU time the request consumes. That's how providers can sell cached tokens at a 90% discount.

**Hit rate is bounded by memory.** A prefix cache only helps if the prefix is still in memory when the next request arrives. For a coding agent with 30,000-token project contexts on a 70B model with FP8 KV (160 KB per token), each project's context is about 4.9 GB. An 8×H100 node with about 300 GB free for KV holds about **60 projects' contexts**. If thousands of projects are active and users pause for minutes between messages, most of their caches will have been evicted from GPU memory. Two consequences:

1. Provider caches have short lifetimes (minutes), and you pay extra for longer ones.
2. Long-context agent serving needs **KV tiering** (4.3) and **routing that keeps a project on the server that holds its cache** (4.4).

**Hashing details that matter.**
- A block's hash includes its parent's hash, so a block matches only if the entire prefix before it matches.
- Extra keys go into the hash: the LoRA adapter id (different adapters produce different K and V), image or file hashes for multimodal input, and in some engines a per-tenant **cache salt**. Without a salt, one tenant can sometimes detect, through faster responses, whether another tenant recently sent a given prompt. A salt keeps tenants from sharing cache entries.
- Only full blocks are cached, so the last partial block of a prefix is always recomputed.

**Cache-aware scheduling.** When memory is tight, the order in which you run waiting requests changes the hit rate. SGLang prioritises requests with the longest matched prefix and evicts least-recently-used leaves of its radix tree, so related requests run while their shared prefix is still resident.

## 4.3 KV tiering and offload

GPU memory is small, so cold KV blocks are evicted. If the same long context comes back later (the user returns to the project after ten minutes), you either recompute its prefill or bring its KV back from a cheaper tier.

**Worked example.** A 70B model, a 20,000-token project context.
- **Recompute:** `2 × 70e9 × 20,000 = 2.8e15 FLOPs`, plus about 5e14 for attention, about 3.3e15. On 4 H100s at 60% MFU (2.4e15 FLOPS), about **1.4 s**.
- **KV size:** 20,000 × 320 KB ≈ 6.5 GB in BF16.
- **Load from CPU DRAM** over PCIe Gen5, each of the 4 GPUs loading its 1.6 GB share at about 50 GB/s: about **33 ms**.
- **Load from local NVMe** at about 10 GB/s: about **0.65 s**.
- **Load from another machine** over a 50 GB/s RDMA link: about **0.13 s**.

Every tier beats recomputing. Storage is far cheaper than GPU time, so for long, reused contexts it pays to keep KV in a hierarchy (HBM, then DRAM, then SSD, then a shared pool). That's the idea behind **Mooncake**, the serving platform of Moonshot's Kimi, whose FAST '25 paper is titled "Trading More Storage for Less Computation" ([Mooncake](https://github.com/kvcache-ai/Mooncake)). Other implementations: **LMCache** (a KV caching layer for vLLM), and the KV block manager in **NVIDIA Dynamo**.


## 4.4 KV-aware routing

With many replicas, a request only gets a cache hit if it lands on the replica that holds its prefix. **KV-aware routers** (NVIDIA Dynamo's router, the SGLang router, llm-d's prefix-aware scheduling) track which prefixes live on which workers and route accordingly, while still balancing load. The trade-off is between hit rate (always send to the same worker) and load balance (send to the least busy). Typical policies score each worker by `expected prefix hit − load penalty`. Lovable's per-project provider affinity is the same idea one level up, across API providers.


## 4.5 Anti-patterns

- **Round-robin load balancing in front of prefix-cached servers.** Each request lands on a random replica, so the cache hit rate falls by roughly the number of replicas.
- **Sizing the GPU-resident cache and assuming it covers all active sessions.** With long contexts it holds only dozens of them. Plan the tiers.
- **Sharing one prefix cache across tenants without a salt** when prompts are confidential.
- **Treating prefix caching as an optimization to add later.** For agent workloads it decides the cost structure, so design the prompt layout and routing for it from the start.

---

# Chapter 5. PD disaggregation

> **Analogy: prep kitchen versus plating line.** A big order arriving in the middle of service interrupts the plating line. So build two stations: a *prep kitchen* that reads and prepares orders (prefill) and a *plating line* that serves dishes continuously (decode). The notepad (KV cache) is handed from prep to plating through a window. The window must be fast, or you've traded a stall for a queue.

## 5.1 Intuition and the problem

"PD" means separating **prefill** and **decode** onto different GPUs. In a normal (colocated) server they share each batch step, which causes three problems:

1. **Interference.** A large prefill stretches the step for every decoding user (Chapter 1.8), so inter-token latency spikes. Chunked prefill reduces the spikes but doesn't remove them.
2. **Conflicting tuning.** Prefill is compute-bound and wants settings that minimise TTFT. Decode is bandwidth-bound and wants large batches and settings that meet a TPOT target. One server configuration can't be best for both.
3. **Coupled scaling.** If your traffic becomes more prompt-heavy (agents, long documents), you can't add prefill capacity without also adding decode capacity, and vice versa.

## 5.2 The architecture

```
                 ┌──────────── router / scheduler (SLO-aware, KV-aware) ─────────────┐
 request ───────►│ 1. pick a decode worker with free KV memory, pick a prefill worker │
                 └──────────────┬─────────────────────────────────────────────────────┘
                                ▼
        Prefill pool (compute-heavy)                         Decode pool (bandwidth-heavy)
        - runs prompt tokens, big compute batches            - large decode batches
        - tuned for TTFT                                     - tuned for TPOT
        - computes KV + the first token ── KV transfer ──►   - receives KV, keeps generating
                                          (NVLink / RDMA,       and streams tokens to the user
                                           layer by layer)
```

The prefill worker computes the prompt's K and V and the first token, then transfers the KV cache to a decode worker, which continues the generation. The transfer is usually pipelined layer by layer: layer `i`'s KV is sent while layer `i + 1` is being computed.

## 5.3 Why it helps

- **No interference:** decode workers never run prefill, so inter-token latency is steady.
- **Each pool is tuned to its own SLO:** different tensor parallel sizes, batch limits and even different GPU types. Microsoft's Splitwise ran the two phases on different hardware generations, since decode needs bandwidth and memory more than raw compute.
- **Independent scaling** in proportion to your traffic mix.
- **Higher goodput.** DistServe reports serving up to 7.4 times more requests, or meeting a 12.6 times tighter SLO, than colocated systems on its benchmarks ([DistServe](https://arxiv.org/abs/2401.09670)).

## 5.4 The KV transfer cost

```
KV bytes to move = prompt_tokens × κ
```

| Case | KV to move | Over RDMA (50 GB/s) | Over NVLink (~450 GB/s) | Prefill time it follows |
|---|---|---|---|---|
| 70B (GQA, BF16), 4K prompt | 4,096 × 320 KB ≈ 1.3 GB | ~27 ms | ~3 ms | ~0.25 s on TP4 |
| 70B, 30K agent prompt | ≈ 9.8 GB | ~0.2 s | ~22 ms | ~2.3 s |
| MLA model (V3 shape), 30K prompt | 30K × 69 KB ≈ 2.1 GB | ~42 ms | ~5 ms | n/a |

The transfer is roughly 10% of the prefill time over RDMA, and layer-wise pipelining hides most of it. Models with small KV caches (MLA, sparse or compressed attention) make PD cheaper.

**The multi-turn subtlety.** After a turn, the conversation's KV lives on the **decode** worker. The next turn's prefill needs it. Either the next prefill goes back to a worker that can reach that KV, the KV is shipped back, or the system keeps a shared, tiered KV pool that both pools read from. That last design is Mooncake's KV-centric architecture.

## 5.5 Sizing the pools: xPyD

Configurations are written as "xPyD": x prefill instances and y decode instances.

**Example.** Llama 3 70B, every instance is 4 H100s with TP4. Requests: 4K-token prompts (no cache hits), 500-token outputs, peak 40 requests per second.

```
prefill instance:  ~0.25 s of compute per request (compute-bound, so batching adds little)  →  ~4 requests/s
decode instance:   TPOT ≈ (141 GB weights + 64 × 4.5K × 320 KB ≈ 92 GB KV) / (4 × 2.35 TB/s) ≈ 25 ms
                   at 64 concurrent streams; each request needs 500 × 25 ms = 12.5 s
                   → 64 / 12.5 ≈ 5.1 requests/s

at 40 requests/s:  prefill 40 / 4 = 10 instances,  decode 40 / 5.1 ≈ 8 instances   →  "10P8D", 72 GPUs
```

If prefix cache hits cut the prompt work by 80%, prefill needs only about 2 instances, and the ratio flips towards decode. That's why orchestration layers (for example NVIDIA Dynamo's planner) adjust the ratio as traffic changes.

## 5.6 Who uses it

DistServe (OSDI 2024) introduced the goodput framing. Splitwise (Microsoft) split phases across hardware types. **Mooncake**, Kimi's serving platform, built a KV-cache-centric architecture with a shared pool on CPU memory and SSDs. **DeepSeek** serves V3 with separate prefill units (32 GPUs) and decode units (320 GPUs). **NVIDIA Dynamo** and **llm-d** (a Kubernetes-native project started by Red Hat with Google, IBM and others) provide disaggregated serving, KV-aware routing and KV transfer as orchestration layers on top of engines. **vLLM** and **SGLang** both support disaggregated prefill through KV transfer connectors.

## 5.7 When PD is worth it, and when it isn't

| Worth it | Not worth it |
|---|---|
| Long prompts (agents, RAG, documents) mixed with streaming outputs | Short prompts, where prefill is cheap anyway |
| Strict p99 inter-token latency targets | A few GPUs total: two pools leave each too small to batch well |
| Large scale with fast interconnect (RDMA, NVLink) | No fast network between GPUs |
| Large MoE models, which already need many GPUs | High prefix-cache hit rates, which make prefill small |
| Traffic mix that changes, needing independent scaling | Teams without the operational capacity for two pools, KV transfer failures and a smarter scheduler |

## 5.8 Chunked prefill or PD?

| | Chunked prefill (colocated) | PD disaggregation |
|---|---|---|
| Removes decode stalls | Mostly (bounded slowdowns) | Fully |
| Extra hardware or network | None | Fast KV transfer path |
| Complexity | A scheduler setting | Two pools, routing, KV movement, failure handling |
| Best at | Small and medium deployments | Large deployments with strict SLOs and long prompts |

Start with chunked prefill and prefix caching. Move to PD when measured p99 ITL or goodput at your scale says you must.

## 5.9 Anti-patterns

- **Adopting PD on two or four GPUs.** Splitting a small fleet makes both pools inefficient.
- **Forgetting multi-turn KV placement,** so every second turn misses its cache.
- **A fixed P:D ratio** while the traffic mix changes daily.
- **Ignoring transfer failures.** A decode worker that never receives its KV leaves the user hanging, so it needs timeouts and a fallback to colocated execution.

## 5.10 PD in practice in 2026: what vLLM, llm-d and Dynamo teach

The vLLM team's practical guide to disaggregated serving (for vLLM v0.31 and later, September 2026) is the best current reference ([vLLM blog](https://vllm.ai/blog/2026-09-29-disaggregated-serving-guide)). Its main points:

- **Goodput, not throughput, is the pitch.** With no latency target, splitting the same GPUs into prefill and decode pools doesn't necessarily move more tokens per second. What it buys is the request rate you can sustain **while meeting both TTFT and ITL targets**.
- **Measured example.** On two L40S GPUs with 8K-token prompts, collocated p99 inter-token latency jumped from 23 ms to 169 ms at just 0.4 requests/s, while prefill/decode stayed between 25 and 52 ms. On one 8-GPU MI300X node serving Qwen3-235B-A22B-FP8, 73 of 100 requests met both a 1 s TTFT and a 50 ms ITL target with disaggregation versus 30 of 100 collocated (about 2.4× goodput). llm-d reports about 59% lower mean and 67% lower p95 end-to-end latency for gpt-oss-120b on 16 H200s versus aggregated replicas.
- **The transfer is the whole game.** KV for a 10K-token prompt on Llama 3.1 70B is about 3 GB, roughly 65 ms at 400 Gb/s *before overhead*, and it lands on every first token. On the PCIe-only test box with no peer-to-peer copies, an 8K prompt took about **1.3 s** to hand over, so median TTFT was 2.2 s versus 0.7 s collocated. **Check the transfer path first** (RDMA or NVLink between pools; `nvidia-smi topo -p2p r`), and read the decode instance's KV-transfer metrics.
- **Connectors.** More than a dozen KV connectors are upstream, including **NIXL, LMCache, Mooncake, FlexKV and AMD MoRI-IO**, plus a chaining `MultiConnector`. A prefill instance runs as `kv_producer` and a decode instance as `kv_consumer`.
- **How a request flows.** A proxy sends the request to prefill with `max_tokens=1` and `do_remote_decode`, prefill computes and holds the KV blocks and returns transfer parameters, the proxy forwards the original request to decode with those parameters, and decode pulls the blocks over RDMA before generating. The example proxy is for development; use llm-d or Dynamo in production.
- **Two settings to know.** `kv_lease_duration` (default 30 s) is how long the prefiller holds blocks waiting for the decoder (the timeout you'll tune under load). `kv_load_failure_policy` decides what happens on a failed transfer: `fail` errors the request, `recompute` has decode recompute the KV (slower, but the request survives).
- **Multi-turn chat and agents.** Standard PD moves KV one way, so on turn two prefill recomputes the answer decode already has. **Bidirectional KV transfer** lets prefill pull those blocks back, computing only new tokens (measure TTFT on turn five, not turn one). Warning for reasoning models: if the next prompt drops the thinking tokens (as some chat templates do) the blocks no longer match and you get *wrong* output, not just slow output.
- **A CPU-only frontend.** Chat templating, tokenisation, reasoning and tool-call parsing are CPU work. vLLM can move them to a render/derender tier so the engine speaks only token IDs. Tokenising and templating a 9K-token prompt cost about 15 ms of CPU. A router can then pick replicas by prefix-cache hits on the *real* token IDs.
- **Other disaggregations** use the same idea at different cut points: **encoder disaggregation** for multimodal models (a separate encoder tier; vLLM reports 44–47% lower p90 TTFT on multimodal workloads), and an **attention-FFN disaggregation (AFD)** plugin that separates attention from the FFN/experts in MoE models. P/D also now covers hybrid state-space models by transferring Mamba state.
- **Who runs it:** llm-d (native vLLM remote prefill/decode with NIXL, and a router and scheduler that orchestrate hand-off), NVIDIA Dynamo (aggregated or disaggregated with its own router and planner), KServe (via `LLMInferenceService`, built on llm-d), the vLLM production stack and AIBrix.

**Decision table (from the vLLM guide, condensed):**

| Your situation | Do this |
|---|---|
| p99 ITL misses the SLO under production load | Disaggregate (the main use case) |
| Long prompts at high concurrency | Disaggregate, if KV transfer is fast |
| Chat or agent loops over growing context | Disaggregate with bidirectional transfer, plus KV offload or a shared KV cache (LMCache, Mooncake) |
| TTFT is the binding constraint | Stay collocated or measure first (the transfer lands on every first token) |
| KV transfer is slow | Fix the fabric or stay collocated |
| Low, bursty or latency-insensitive traffic | Stay collocated |

---

# Chapter 6. Speculative decoding, from the math to fast apply

> **Analogy: the junior cook and the head chef.** The junior cook quickly drafts the next five dishes. The head chef glances at all five at once (one fridge trip) and says "first three are right, redo the fourth". Three dishes for the price of one inspection. If the junior is usually right (copying a recipe the kitchen has already made, like editing a file), the speed-up is enormous. And because the head chef approves every dish, the final menu is exactly what the head chef would have cooked alone.

## 6.1 Intuition

Decode is memory-bound: a step that processes 1 token per sequence takes almost the same time as a step that processes 5, because the cost is reading the weights. So if someone could **guess** the next few tokens cheaply, the big model could **check** all of them in one step. Correct guesses become free tokens. That's speculative decoding.

## 6.2 The algorithm

With a target model `p` (the big one) and a draft `q` (cheap):

1. The draft proposes `γ` tokens `x_1 … x_γ`, one at a time (cheap).
2. The target runs **one** forward pass over all `γ` proposed tokens, which gives its own probabilities at all `γ + 1` positions (like a tiny prefill).
3. For `i = 1 … γ`: accept `x_i` with probability `min(1, p(x_i) / q(x_i))`. On the first rejection, sample a replacement from the corrected distribution `norm(max(0, p − q))` and stop.
4. If all `γ` are accepted, also sample one bonus token from the target's distribution at position `γ + 1`.

Each target pass therefore yields between 1 and `γ + 1` tokens.

With greedy decoding the rule simplifies: accept the draft token if it equals the target's top choice.

## 6.3 Why the output is identical to the target model's (the proof)

For one position, the probability that the final token is `x`:

```
P(x) = q(x) · min(1, p(x)/q(x))        (the draft proposed x and it was accepted)
     + P(reject) · p'(x)                (rejected, then x sampled from the correction)

first term  = min( q(x), p(x) )
P(reject)   = 1 − Σ_y min(q(y), p(y))  =  Σ_y max(0, p(y) − q(y))
p'(x)       = max(0, p(x) − q(x)) / Σ_y max(0, p(y) − q(y))
second term = max(0, p(x) − q(x))

P(x) = min(q(x), p(x)) + max(0, p(x) − q(x)) = p(x)
```

The output distribution is exactly the target's. Speculative decoding is **lossless**: it changes speed, never quality. The acceptance probability at a position is `α = Σ_x min(p(x), q(x)) = 1 − TV(p, q)`, one minus the total variation distance between the two distributions. The more the draft agrees with the target, the higher `α`.

## 6.4 The speedup math

Assume each draft token is accepted independently with probability `α` (Leviathan et al., 2023). With `γ` draft tokens per round:

```
expected tokens per target pass   E = (1 − α^(γ+1)) / (1 − α)
draft cost ratio                  c = (time of one draft step) / (time of one target step)
expected speedup                  S = E / (γ·c + 1)
```

**Table: speedup with c = 0.05** (a draft about 20 times cheaper than the target):

| Acceptance α | γ = 2 | γ = 4 | γ = 8 |
|---|---|---|---|
| 0.6 | 1.78× | 1.92× | 1.77× |
| 0.7 | 1.99× | 2.31× | 2.28× |
| 0.8 | 2.22× | 2.80× | 3.09× |
| 0.9 | 2.46× | 3.41× | 4.38× |

(Example: `α = 0.8`, `γ = 4`: `E = (1 − 0.8⁵) / 0.2 = 3.36` tokens per pass, `S = 3.36 / 1.2 = 2.80`.)

Two lessons. The best `γ` grows with `α`: guessing far ahead only pays when guesses are usually right. And acceptance matters more than anything else, so drafts are trained or chosen to imitate the target closely.

## 6.5 Why it helps less at large batch sizes

At batch `B`, verifying `γ + 1` tokens per sequence means the target processes `B · (γ + 1)` tokens per step. While that number is well below the ridge point (about 295 on an H100 in BF16), the extra tokens are nearly free. At `B = 64` and `γ = 4`, it's 320, already at the ridge, so verification starts costing real compute, and rejected tokens are wasted compute. That's why speculative decoding gives its biggest gains for low-batch, latency-sensitive serving. EAGLE-3 reports speedups up to 6.5 times in its experiments, but about 1.38 times throughput at batch 64 in SGLang ([EAGLE-3](https://arxiv.org/abs/2503.01840)).

Other costs: the draft model's memory and KV cache, the extra scheduler complexity, and lower acceptance at high sampling temperatures.

## 6.6 Where the guesses come from

| Draft source | How it works | Strength | Weakness |
|---|---|---|---|
| **Separate small model** | A small model with the same tokenizer proposes tokens | Simple, general | Extra memory, must match the target's style |
| **N-gram or prompt lookup** | Copy the continuation of a matching n-gram from the prompt or recent output | Free, no model | Only helps when output repeats input |
| **Suffix decoding** | Match against a suffix tree of earlier outputs and the prompt | Good for repetitive agent outputs | Same limits as n-gram |
| **Medusa heads** | Extra heads on the target predict tokens +1, +2, …; a tree of candidates is verified with tree attention | No separate model | Needs training the heads |
| **EAGLE family** | A small network drafts at the feature level using the target's hidden states | High acceptance | Needs training per target model |
| **MTP heads** | The model was trained with modules that predict the next few tokens (DeepSeek-V3) | Built in | Only for models trained that way |
| **Lookahead decoding** | Jacobi-style parallel guessing inside the target | No draft model | Lower gains |

DeepSeek-V3's MTP module gives an 85 to 90% acceptance rate for the second token and about 1.8 times the tokens per second, according to its technical report.

## 6.7 Speculative edits and fast apply: why code is the best case

When an agent edits a file, most of the new file is identical to the old one. So the **old file itself is an excellent draft**: copy it forward, and the target only has to generate the changed lines.

**The math.** On unchanged regions acceptance can be around 0.95, the draft costs almost nothing (`c ≈ 0`), and you can guess far ahead:

```
α = 0.95, γ = 16:   E = (1 − 0.95¹⁷) / 0.05 ≈ 11.6 tokens per target pass  →  roughly 11× faster on unchanged code
```

At a changed region, acceptance drops to near zero, the target generates normally, and as soon as the output matches the old file again, copying resumes.

**In practice.** Cursor trained a "fast apply" model on a fine-tuned 70B base and, with this "speculative edits" variant, reported about 1,000 tokens per second, about 13 times faster than plain inference ([Cursor](https://cursor.com/blog/instant-apply), [Fireworks](https://fireworks.ai/blog/cursor)). Morph sells a 7B apply model that merges "lazy" edit snippets (edits that write `// ... existing code ...` for unchanged parts) and claims over 10,000 tokens per second ([Morph](https://morphllm.com/fast-apply-model)). This is a direct technique for a Lovable-style builder (Book 6, Chapter 3): the expensive frontier model writes only a short lazy edit, and a small, fast apply model with speculative edits writes the full file.

## 6.8 Anti-patterns

- **Turning speculation on for a high-throughput batch service** and measuring lower throughput.
- **A draft with a different tokenizer** than the target. Tokens can't be compared directly.
- **Measuring speedup on a different workload than production.** Acceptance varies widely by task, position and temperature.
- **Thinking speculation changes output quality.** It doesn't, if implemented correctly. If outputs changed, the implementation is wrong (usually in the sampling correction).

---

# Chapter 7. Constrained and structured decoding

> **Analogy: a pre-printed order form.** If the order form has boxes for "dish", "table number" and "allergies", the waiter can't write the wrong thing in the wrong box. Constrained decoding hands the model a form: at each position only the allowed characters are available, so the output is valid by construction.

## 7.1 Intuition

Agents need outputs that parse: JSON tool calls, schemas, SQL, diffs. Instead of generating freely and hoping, the engine can **forbid every token that would break the format** at each step. The output is then valid by construction. This is also one of the main reasons a small model can replace a large one for structured jobs: the most common SLM failure in agents is a broken format, and constrained decoding removes it.

## 7.2 The mechanism

1. Compile the target format (a JSON Schema, a regular expression, a context-free grammar) into an **automaton**. Regular formats become a finite automaton (DFA). Nested formats such as JSON with arbitrary depth need a pushdown automaton (a DFA plus a stack).
2. At each decode step, in automaton state `s`, compute the allowed token set `A(s)`: the vocabulary tokens whose characters keep the automaton in a valid state.
3. Apply a mask to the logits and sample:

```
mask_t = 0 if t ∈ A(s) else −∞
p = softmax( z + mask )            (probability renormalised over the allowed tokens)
```

4. Advance the automaton by the chosen token's characters.

**The hard part is speed.** With a 128K to 150K vocabulary, checking every token at every step is expensive, and tokens don't align with grammar symbols (one token can contain `":` plus the start of a value).
- For a DFA there are finitely many states, so each state's mask can be **precomputed** once (the approach popularised by Outlines for regular expressions).
- With a stack, the states are unbounded. **XGrammar** splits tokens into *context-independent* ones, whose validity depends only on the current grammar position and can be precomputed, and a small set of *context-dependent* ones checked at runtime. It caches masks and computes them on the CPU while the GPU runs the forward pass, so the overhead almost disappears. It's the default structured-output backend in several engines.

## 7.3 Jump-forward decoding

Often the grammar allows exactly one continuation. After `{"name": "Ana", ` a schema with fixed key order may force `"age": ` next. Instead of spending a decode step per token, the engine appends the forced text directly and processes it in one pass, like a small prefill (SGLang calls this jump-forward decoding). Boundaries need care: the forced text must be re-tokenized together with the previous token so the model sees normal tokenization.

## 7.4 What constraints can and can't do

- **They guarantee shape, not truth.** A valid JSON object can still contain a wrong value. Validate values in code.
- **Field order matters.** The model generates fields in order, so put a short reasoning field before the answer field if the answer needs thought.
- **Masking changes the distribution.** It renormalises locally at each step, which isn't the same as the model's probability of producing a valid answer overall. Badly designed grammars can push the model into awkward outputs. Keep schemas simple and give an escape value (an `"unknown"` option or a reason field).
- **Interaction with speculation:** draft tokens must also pass the mask, and forced (jump-forward) tokens count as free accepted tokens.

APIs expose this as structured outputs (strict JSON Schema modes), engines as guided or structured decoding options, and llama.cpp as GBNF grammars.

## 7.5 Anti-patterns

- **Relying on "please respond in JSON" in the prompt** for a production SLM step, instead of a grammar.
- **Huge schemas with deep nesting and many optional fields,** which slow compilation and confuse the model.
- **Forcing the final answer first** and the explanation after, which removes the model's chance to reason.
- **Treating a valid parse as success** without checking business rules.

---

# Chapter 8. Quantization math

> **Analogy: smaller containers.** Store the same ingredients in smaller containers and each fridge trip carries more per trip. You lose a little precision (rounding) but gain speed and room. The craft is knowing which ingredients (weights) tolerate small containers and which need special handling (outliers).

## 8.1 Intuition

Decode reads every weight once per step (Book 1, Chapter 1). Store each weight in fewer bits and each step reads fewer bytes, so it's faster and more users fit in memory. The question is how few bits you can use before quality drops, and the answer depends on how the numbers are distributed, especially on outliers.

## 8.2 The number formats

| Format | Bits | Layout (sign, exponent, mantissa) | Notes |
|---|---|---|---|
| FP32 | 32 | 1, 8, 23 | Master weights in training |
| BF16 | 16 | 1, 8, 7 | Same range as FP32, less precision. The usual training and serving default |
| FP16 | 16 | 1, 5, 10 | More precision, max about 65,504, so overflow is possible |
| FP8 E4M3 | 8 | 1, 4, 3 | Max ±448. Weights and activations |
| FP8 E5M2 | 8 | 1, 5, 2 | Max ±57,344. Gradients |
| INT8 | 8 | integer with a scale | −128 to 127 |
| INT4 | 4 | integer with scale (and zero point) | Usually per group of 64 or 128 weights |
| NF4 | 4 | 16 levels at quantiles of a normal distribution | QLoRA (Book 2, Chapter 5) |
| MXFP4 | 4 + shared scale | E2M1 values, one 8-bit power-of-two scale per 32 values | Open microscaling standard. gpt-oss ships its MoE weights in it |
| NVFP4 | 4 + scales | E2M1 values, one FP8 scale per 16 values, plus a per-tensor scale | NVIDIA Blackwell |

**Effective bits per weight** include the scales: INT4 with a 16-bit scale and zero point per 128 weights is `4 + 32/128 = 4.25` bits. MXFP4 is `4 + 8/32 = 4.25`. NVFP4 is about `4 + 8/16 = 4.5`.

## 8.3 The quantization equations

**Asymmetric (affine), `b` bits:**

```
s = (w_max − w_min) / (2^b − 1)              scale
z = round(−w_min / s)                         zero point
q = clamp( round(w / s) + z, 0, 2^b − 1 )     stored integer
ŵ = s · (q − z)                               dequantized value
```

**Symmetric:**

```
s = max|w| / (2^(b−1) − 1)
q = clamp( round(w / s), −(2^(b−1) − 1), 2^(b−1) − 1 )
ŵ = s · q
```

**The error.** Rounding error is roughly uniform on `[−s/2, s/2]`, so the mean squared error per weight is

```
MSE ≈ s² / 12
```

Doubling the range doubles `s` and **quadruples** the error. That's why outliers are the enemy.

**Worked example: one outlier ruins a group.** A group of weights lies in `[−0.05, 0.05]`, except one weight of 1.0. Symmetric INT4 (levels −7 to 7):

```
with the outlier:     s = 1.0 / 7 ≈ 0.143, half-step 0.071 > 0.05
                      → every small weight rounds to 0: all their information is lost
without the outlier:  s = 0.05 / 7 ≈ 0.0071, MSE ≈ 0.0071² / 12 ≈ 4.2e-6
```

Hence small groups (one scale per 64 or 128 weights) to contain the damage, and the methods below.

## 8.4 Handling outliers: the main methods

- **LLM.int8():** in large models, a few activation feature dimensions have very large values. The matrix multiply is split: those outlier dimensions (magnitude above a threshold such as 6) stay in 16-bit, and the rest run in INT8.
- **SmoothQuant** (for W8A8, quantizing weights and activations): activations are hard to quantize, weights are easy. Move the difficulty with a per-channel scale `s`:

```
Y = X · W = (X · diag(s)⁻¹) · (diag(s) · W)
s_j = max|X_j|^α / max|W_j|^(1−α)            (α ≈ 0.5)
```

- **GPTQ** (weight-only): quantize one column of a layer at a time, then adjust the not-yet-quantized columns to cancel the error just introduced, using second-order information from calibration data (`H = 2·X·Xᵀ`, the Hessian of the layer's squared output error). The update for quantizing column `q` is `δ = −((w_q − quant(w_q)) / [H⁻¹]_qq) · (H⁻¹)_(:,q)`. It runs in hours on one GPU even for very large models.
- **AWQ** (activation-aware weight quantization): roughly 1% of weight channels matter most, the ones multiplied by large activations. Scale those channels up by `s` before quantizing (and scale the matching activation down), which lowers their relative error. `s` is chosen per layer by searching `s = s_X^α` over `α` on calibration data. No backpropagation needed.
- **NF4:** pretrained weights are roughly normally distributed, so instead of evenly spaced levels, put the 16 levels at quantiles of a normal distribution (after scaling each block by its absolute maximum). Every level is then used about equally often.

## 8.5 What speeds up and what doesn't

- **Weight-only quantization (INT4, INT8)** reduces bytes per weight, so **decode** speeds up almost in proportion at small batches. Compute still runs in 16-bit after on-the-fly dequantization (fast kernels such as Marlin do this inside the matrix multiply). Prefill, being compute-bound, gains little.
- **W8A8 FP8** on Hopper and Blackwell halves bytes *and* doubles tensor-core throughput, so both prefill and decode speed up.
- **FP4 formats** on Blackwell push this further.
- **KV cache quantization** (Chapter 2.8) speeds up long-context decode and raises capacity.

**Worked numbers (Llama 3 70B, decode ceilings from Book 1):**

| Precision | Weights | Fits on | Batch-1 decode ceiling |
|---|---|---|---|
| BF16 | 141 GB | 2+ H100s (TP2) | ~48 tok/s on TP2 |
| FP8 | 71 GB | 1 H100 (tight) or TP2 | ~47 tok/s on one GPU, ~95 on TP2 |
| INT4 (AWQ/GPTQ) | ~37 GB | 1 H100 with room for KV | ~90 tok/s on one GPU |

## 8.6 Quality: what to expect

- **FP8** weights and activations: usually near-lossless.
- **INT8 weight-only:** usually near-lossless.
- **INT4 weight-only** with AWQ or GPTQ: small average drops, larger on code, math and long-context tasks. Measure it on your eval.
- **3 bits and below:** clearly noticeable for most models.
- **Smaller models suffer more** from aggressive quantization than larger ones.
- **Quantization-aware training (QAT)** recovers most of the loss by training with quantization in the loop. Post-training quantization (PTQ) is cheaper and common.
- For CPU and edge use, **GGUF** files with llama.cpp's "k-quant" schemes (for example Q4_K_M) are the standard.

## 8.7 Related compression: pruning and distillation

- **Structured pruning** removes whole heads, channels or layers, then **distills** the pruned model from the original to recover quality (NVIDIA's Minitron models were built this way).
- **2:4 sparsity** (two of every four weights zero) is supported by NVIDIA tensor cores and can double compute throughput, but it's rarely used for LLM serving because of its quality cost.
- **Distillation** into a smaller model is usually the biggest compression of all (Book 2, Chapter 6).

## 8.8 Anti-patterns

- **Picking INT4 for a model that runs at large batch on Hopper.** At large batch you're compute-bound and FP8 W8A8 is usually faster and more accurate.
- **Calibrating on generic text** and deploying on code. Calibration data should look like production inputs.
- **Comparing perplexity only.** Small perplexity changes can hide large drops on reasoning or tool-calling tasks.
- **Quantizing the KV cache aggressively for agents** that need exact recall from long contexts.

---

# Chapter 9. The engines and orchestration layers, compared

> **Tip: engines are the kitchen, orchestrators are the restaurant manager.** vLLM and SGLang run the GPU. Dynamo, llm-d and KServe decide which kitchen gets which customer, and when to split prep from plating.

Names change fast, so treat this as a map and check current documentation.

| Layer | Examples | What it does |
|---|---|---|
| **Inference engines** | vLLM, SGLang, TensorRT-LLM, LMDeploy | Run the model on GPUs: continuous batching, paged KV, prefix caching, chunked prefill, speculative decoding, quantization, structured output, multi-LoRA |
| **Local and edge runtimes** | llama.cpp, Ollama (built on llama.cpp), MLX on Apple silicon | Single-machine inference, GGUF quantization, CPU and Apple GPU support |
| **Orchestration for distributed serving** | NVIDIA Dynamo, llm-d, Ray Serve, KServe | PD disaggregation, KV-aware routing, KV offload tiers, autoscaling, multi-node deployment |
| **KV cache layers** | LMCache, Mooncake store | Store and move KV across GPU, CPU memory, SSD and the network |
| **Managed hosting** | Cloud services (Bedrock, SageMaker, Vertex AI), inference providers (Together, Fireworks, Baseten, DeepInfra and others) | Hosted open-weight and custom models, often with fine-tune hosting and per-token pricing |

**How to choose an engine:** support for your model architecture (MLA, MoE and new attention types arrive at different speeds), the features you need (structured output, multi-LoRA, speculative decoding, PD), hardware support, and measured goodput on your own traffic. vLLM has the broadest model coverage. SGLang is strong on prefix-heavy and structured workloads and on large MoE deployments. TensorRT-LLM gives top performance on NVIDIA hardware at the cost of more build complexity.

---

# Chapter 10. Operating an engine: configuration, benchmarking and failure modes

> **Analogy: tuning the restaurant before opening night.** You decide how many tables (concurrent sequences), how big the notepads can be (max context), how big a batch of orders the kitchen takes per round (batched tokens), how much of the fridge you reserve for notepads (GPU memory utilisation), and how to split the building (parallelism). Then you run a dress rehearsal with realistic customers and measure.

## 10.1 The five budgets every configuration balances

```
MEMORY      weights + KV cache + activation workspace  ≤  GPU memory × utilisation target
CONCURRENCY max sequences running at once (max-num-seqs)       ← limited by KV memory and TPOT SLO
TOKENS/STEP max tokens processed per iteration (max-num-batched-tokens)   ← the chunked-prefill budget
CONTEXT     max tokens per sequence (max-model-len)            ← drives worst-case KV per sequence
PARALLELISM TP × PP × DP (× EP) across GPUs                    ← latency, capacity, communication
```

## 10.2 A cheat sheet of the settings that matter (vLLM-style names; check your version)

| Setting | What it controls | Guidance |
|---|---|---|
| `--max-model-len` | Longest prompt plus output allowed | Set to what you really serve, not the model's maximum. It decides worst-case KV reservation and startup memory checks |
| `--gpu-memory-utilization` | Fraction of GPU memory the engine may use (weights + KV + workspace) | 0.90–0.95. Leave headroom for CUDA graphs and fragmentation; lower it if you see OOM mid-run |
| `--max-num-seqs` | Max concurrent sequences | Raise for throughput until TPOT hits the SLO or KV fills |
| `--max-num-batched-tokens` | Tokens processed per step (prefill chunk budget) | Larger raises prefill throughput and TTFT efficiency, but lengthens steps and worsens ITL for decodes sharing the batch |
| `--enable-chunked-prefill` | Split long prefills across steps | Usually on by default in current engines; keep it on |
| `--enable-prefix-caching` | Reuse KV for shared prefixes | On for agents and chat; turn **off** in benchmarks when you reuse prompts, or hits hide interference |
| `--kv-cache-dtype fp8` | Store KV in FP8 | Halves KV memory; verify long-context quality |
| `--quantization` (fp8, awq, gptq, ...) | Weight format | FP8 on Hopper/Blackwell; 4-bit for memory-bound small-batch decode |
| `--tensor-parallel-size` | GPUs per replica (NVLink domain) | Smallest TP that fits weights plus KV; more TP means more communication |
| `--data-parallel-size`, replicas | Independent copies | For throughput; behind a KV-aware router |
| `--enable-expert-parallel` | Expert parallelism for MoE | For large MoE across many GPUs |
| `--speculative-config` | n-gram, draft model, EAGLE, MTP | Great at low batch and for copy-heavy outputs; measure acceptance |
| `--enable-lora --max-loras --max-lora-rank` | Multi-LoRA serving | Set rank to your largest adapter; watch adapter swap latency |
| `--kv-transfer-config` | PD connectors | Producer and consumer roles (Chapter 5.10) |
| `--reasoning-parser`, `--tool-call-parser` | Split thinking and tool calls in outputs | Must match the model; keep identical across render and engine tiers |

## 10.3 A sizing walk-through

**Problem.** Serve Llama 3 70B in FP8 (70 GB) to about 200 concurrent users at 8K tokens of context, keeping TPOT under 40 ms, on H100s.

```
KV per token (FP8) = 160 KB  →  one 8K sequence = 1.31 GB;  200 sequences = 262 GB
Option A: one TP4 replica (320 GB): usable 0.9×320 = 288 GB − 70 = 218 GB KV → 166 sequences → too few
Option B: two TP4 replicas (8 GPUs): 332 sequences of capacity; 100 per replica at the target load
   per-step bytes per replica = 70 GB weights + 100 × 1.31 GB = 201 GB
   effective bandwidth = 4 × 3.35 TB/s × 70% = 9.4 TB/s       →   step ≈ 201 / 9,400 = 21 ms   ✓ under 40 ms
   headroom: capacity 166 vs load 100 per replica (1.66×), good for bursts and a failed replica
```

Choose **two TP4 replicas behind a KV-aware router.** Then confirm by load testing (10.4), since MBU, communication overhead and real context lengths will move the numbers.

## 10.4 Benchmarking properly

Use the engine's own tool. For vLLM (the example from the project's blog, adapt to your setup):

```bash
vllm bench serve --model <model> --port 8000 \
  --dataset-name random --random-input-len 8192 --random-output-len 256 --ignore-eos \
  --request-rate 0.4 --num-prompts 100 \
  --percentile-metrics ttft,tpot,itl --metric-percentiles 50,99 \
  --goodput ttft:2000 tpot:30
```

**Procedure:**

1. **Replay realistic traffic:** real prompt-length distribution and shared-prefix ratio (random data hides or fakes caching), real output lengths, Poisson arrivals with bursts.
2. **Sweep the request rate** upwards and record TTFT p50/p99, ITL p99 and **goodput at your SLO**. The rate where goodput stops growing is the **knee**: that's your capacity per replica.
3. **Isolate effects:** change one flag at a time; start with prefix caching off when you reuse a seed.
4. **Run long enough** to reach steady state (KV pressure, preemption, thermal effects).
5. **Compute cost:** `dollars per million tokens = price per GPU-hour × GPUs / (goodput tokens per second × 3600) × 1,000,000`. At 5,000 tokens/s on one $2.82 H100: `2.82 / (5,000 × 3,600) × 1e6 ≈ $0.157` per million tokens at full load. Divide by realistic utilisation.
6. **Compare against the ceiling** (`bandwidth / bytes per step`) to know whether to tune software or change the model.

## 10.5 What to watch in production

| Metric | Why |
|---|---|
| Requests waiting and running | The earliest saturation signal; autoscaling input |
| KV-cache usage % | Near 100% means preemptions and latency spikes |
| Preemption count | Rising means the batch limit is too high for real context lengths |
| TTFT and ITL histograms (p50, p95, p99) | Your SLOs |
| Prefix-cache hit rate | The cost lever for agents |
| Speculative acceptance rate and tokens accepted per step | If it drops, speculation may have turned into a cost |
| Tokens per second per GPU, MBU | Efficiency against the ceiling |
| Grammar compile time and queueing (structured outputs) | A hidden latency source |
| Engine restarts, NCCL errors, XID errors | Hardware and software health |

## 10.6 Failure modes and fixes

| Symptom | Likely cause | Fix |
|---|---|---|
| OOM at startup | `max-model-len` too large for KV; weights bigger than expected; another process holding memory | Lower `max-model-len`; raise TP; quantise; free memory |
| OOM mid-run | KV growth, fragmentation, activation spikes on long prompts | Lower `gpu-memory-utilization` or `max-num-seqs`; cap prompt length |
| Latency spikes every few seconds | Long prefills interfering with decodes | Chunked prefill with a sane token budget; PD disaggregation; more prefix hits |
| Throughput collapses with long prompts | Prefill-bound; KV preemption | Prefix caching; more GPUs for prefill; PD |
| First request very slow | CUDA graph capture and kernel compilation | Warm up before taking traffic (readiness probe after warm-up) |
| Hangs under multi-GPU | NCCL or network misconfiguration; mismatched versions | Check topology, interfaces, timeouts; test all-reduce alone |
| Garbled output | Chat template or tokenizer mismatch; wrong dtype; quantisation bug | Compare against a reference implementation; check template and EOS handling |
| Speculative decoding slower | Batch too large; low acceptance; draft too heavy | Disable at high batch; tune number of speculative tokens; change draft source |
| LoRA slow | Adapters swapping in and out; rank above `max-lora-rank` | Increase resident adapters; consolidate; pre-load |
| Structured output slow or failing | Huge schemas; grammar compile per request | Cache compiled grammars; simplify schemas |
| Output differs after an engine upgrade | Kernel or sampler changes; numerics | Pin versions; run a regression eval on upgrades |

## 10.7 Upgrading an engine safely

Pin versions and container digests. Read release notes for changed defaults (prefix caching, chunked prefill, flags renamed). Canary one replica; compare output quality (a fixed prompt set with tolerant comparison and your eval suite), latency and throughput; check numerical drift for quantised models; then roll out gradually.

## 10.8 Tips

> **Tip: write down the ceiling.** For each deployment keep a one-line card: `model, precision, GPUs, TP, KV bytes/token, decode ceiling, measured MBU, concurrency capacity, goodput at SLO, $/M tokens`. It makes reviews and debates fast.
> **Tip: tune last.** Right model and precision, prefix caching and routing, chunked prefill and batching limits first. Exotic kernels and custom flags later.
> **Trap: optimising a number nobody asked for.** Raising raw tokens per second while p99 ITL breaks the SLO isn't an improvement. Optimise goodput.

---

# Chapter 11. The 2026 serving frontier: hybrid attention, long context, MoE and agent serving

> **Why this chapter exists.** Three things changed serving between 2024 and 2026: **agents** made contexts long and mostly repeated (input-to-output about 100:1), **reasoning** made outputs long, and **models** adapted with hybrid and compressed attention, huge MoEs and FP4. Each shifts which technique matters most.

## 11.1 Hybrid and linear attention: a KV cache that doesn't grow

Linear-attention and state-space layers (Mamba, Gated DeltaNet, Kimi Delta Attention) replace the growing KV cache with a **fixed-size recurrent state**. Hybrid models keep a few full-attention layers for exact recall and use the cheap layers elsewhere. The Kimi Linear paper reports, versus full MLA with the same training recipe, up to **75% less KV cache and up to 6× decoding throughput at 1M context**, with better quality on its evaluations ([arXiv 2510.26692](https://arxiv.org/abs/2510.26692)). Kimi K3 uses KDA and an MXFP4 MoE, and vLLM shipped day-zero support with disaggregated serving and speculative decoding ([vLLM](https://vllm.ai/blog/2026-07-27-k3)).

**Serving consequences:**

- **KV capacity** is dominated by the few full-attention layers; recurrent state per sequence is constant, so very long contexts fit.
- **Prefix caching is harder.** A KV cache can be sliced by token, but a recurrent state is one snapshot. Engines store **state checkpoints** at chosen positions, which increases storage per cached prefix and complicates eviction. SGLang built a "Unified Radix Cache" because its original radix cache assumed full-attention KV. Check support for your exact architecture.
- **PD disaggregation** works by transferring the (small, fixed-size) state, which vLLM now supports for hybrid SSM models.
- **Research frontier:** KV-cache *translation* between hybrid models so one model can take over another's conversation without re-reading it (arXiv 2611.12062), and state-compression methods for checkpoints (DASC).
- **Trade-off:** compressed memory can lose exact details. Evaluate long-context retrieval and exact-recall tasks (identifiers, numbers) before trusting a hybrid model for coding agents.

## 11.2 Sparse and compressed attention

DeepSeek-V3.2 introduced **DeepSeek Sparse Attention**: a lightweight "lightning indexer" scores past tokens so each query attends to only the top-k. **DeepSeek-V4** combines **Compressed Sparse Attention** (KV compressed 4× along the sequence, with indexed top-k selection plus a sliding window for recent tokens) and **Heavily Compressed Attention** (128× compression, dense attention over the short compressed stream), alternating across layers, with FP8 storage for most KV entries. At 1M tokens V4-Pro needs about **27% of V3.2's single-token FLOPs and 10% of its KV cache** (V4-Flash: 10% and 7%), and roughly **2% of the KV cache of an 8-head GQA model in BF16** ([Hugging Face](https://huggingface.co/blog/deepseekv4), [paper](https://arxiv.org/abs/2606.19348)).

**Why it matters:** with KV this small, **1M-token contexts for many users become affordable**, long-horizon agents stop being KV-bound, and the bottleneck shifts to weights, communication and the expert layers. It also means your KV-capacity formulas must use the *actual* per-token cache of the model (compressed, mixed precision), not the textbook GQA numbers.

## 11.3 Mixture-of-experts at serving scale

- **Expert parallelism** spreads experts over many GPUs, with all-to-all dispatch and combine each layer. Rack-scale NVLink domains (72 GPUs in one domain) make this far cheaper than across InfiniBand.
- **Load balancing at serving time:** replicate hot experts ("redundant experts") and rebalance from live statistics (DeepSeek re-picks about every 10 minutes); engines expose expert-parallel load balancers (EPLB).
- **DP attention:** for MLA models, attention runs data-parallel (each rank holds different requests and their latent caches) while experts run expert-parallel (Book 1, Chapter 4.7).
- **Attention-FFN disaggregation (AFD):** separate GPU pools for attention (memory-bound, KV-heavy) and for the FFN/experts (compute-heavier), connected by fast links. Now available as a vLLM plugin.
- **Low-precision experts:** MXFP4 and NVFP4 weights make 100B–1T-parameter MoEs fit on fewer GPUs (gpt-oss-120b fits on one 80 GB GPU; Kimi K3 ships an MXFP4 MoE).
- **Megakernels:** fusing the whole MoE layer into one kernel for NVL72 racks (Cursor open-sourced one) reduces launch and communication overheads.

## 11.4 Serving for agents

Agent traffic has a distinct shape: **long, mostly shared prefixes, bursts of tool calls, many short outputs, long idle gaps while tools run.** NVIDIA's Dynamo 1.0 reports agent-specific optimisations in its frontend API, KV-aware router and KV cache manager delivering **up to 4× lower time to first token and 1.5× higher throughput** on Hopper with its Agent Toolkit ([NVIDIA](https://developer.nvidia.com/blog/nvidia-dynamo-1-production-ready)). The ideas to know:

1. **Session-aware routing** to the replica that holds the conversation's KV.
2. **Priority and pinning** for prefixes that will be reused within seconds (the agent framework can *hint* "this prefix returns after the tool call").
3. **KV offload tiers** (CPU, SSD, remote) so idle sessions don't hold GPU memory (Chapter 4.3).
4. **Bidirectional KV transfer** in PD so generated tokens aren't recomputed (Chapter 5.10).
5. **Speculation for copy-heavy outputs** (edits, JSON echoing).
6. **Short-output efficiency:** because most calls output tens of tokens, TTFT dominates user-visible latency, so prefill capacity and cache hits matter more than decode speed.

## 11.5 Reasoning-model serving

Thinking tokens are **output tokens**: thousands per answer, generated at decode speed, growing the KV cache for the whole generation. So decode throughput and KV memory dominate, speculation and MTP pay off, per-request token budgets and reasoning-effort settings control cost, and the **reasoning parser** separates thinking from the final answer. Be careful with multi-turn: whether earlier thinking tokens are kept in context changes prefix-cache hits and, with disaggregated KV reuse, correctness (Chapter 5.10).

## 11.6 Heterogeneous decode hardware

SRAM-based decode chips (Cerebras, Groq-derived LPX) deliver thousands of tokens per second per user (Book 1, Chapter 5.5). The emerging pattern is **GPUs for prefill and for large-batch throughput, SRAM silicon for ultra-low-latency decode**, which is PD disaggregation with different hardware on each side. Expect more of it for agentic coding, where decode latency per user is the experience.

## 11.7 Tokens in, tokens out

Engines that accept and return **token IDs** (with tokenisation and parsing in a CPU tier) give routers exact prefix-hit information and give RL and evaluation pipelines the *exact* tokens the model saw and produced, which text round-trips can't guarantee. It's a small interface change with large operational benefits (Chapter 5.10).

## 11.8 What to watch over the next year

- Rubin and Blackwell Ultra capacity coming online; FP4 serving becoming standard (calibrate quality first).
- Hybrid and compressed-attention models becoming the default for long context, with engine support for state checkpoints.
- KV-cache sharing across replicas and tenants (with salting), and standard KV connectors.
- More SRAM or specialised decode hardware in racks.
- API prices for small models continuing to fall, which keeps moving the SLM break-even (Book 4).

> **Debate: "Will hybrid attention replace full attention?"** *For:* constant-size state means 1M-token agents at a fraction of the memory. *Against:* exact recall, ecosystem support (kernels, prefix caching, speculation), and quality risk on retrieval-heavy coding tasks. *Guidance:* judge by your evals and your engine's support, not by the architecture's novelty.

---

# Chapter 12. Drills and interview questions

## 12.1 Reasoning drills (do these with a pen)

**D1. An 8B BF16 model on one H100 at 60% MFU. A 20,000-token prompt: prefill time with no cache, and with 18,000 tokens cached? (Model: `d = 4096`, 32 layers.)**
*Answer.* Uncached: weights `2 × 8e9 × 20,000 = 3.2e14`; attention `4·d·L·n·(prefix + n/2) = 4 × 4096 × 32 × 20,000 × 10,000 = 1.05e14`; total `4.25e14` FLOPs at `5.93e14` FLOPS = **0.72 s**. Cached: 2,000 new tokens: weights `3.2e13`, attention `4 × 4096 × 32 × 2,000 × (18,000 + 1,000) = 2.0e13`; total `5.2e13` = **0.088 s**. About 8× faster.

**D2. KV cache for a model with 64 layers, 8 KV heads, head dim 128, FP8 KV, at 128K tokens?**
*Answer.* `2 × 64 × 8 × 128 × 1 byte = 131,072 B = 128 KB/token`; at 131,072 tokens: **16.8 GB** per sequence.

**D3. Speculative decoding with `α = 0.7`, `γ = 3`, draft cost ratio `c = 0.1`. Expected tokens per pass and speedup?**
*Answer.* `E = (1 − 0.7⁴)/(1 − 0.7) = 0.7599/0.3 = 2.53`; `S = 2.53 / (3 × 0.1 + 1) = 1.95×`.

**D4. An 8B BF16 model (16 GB), 8K contexts at 128 KB/token (1.05 GB each), effective bandwidth 2.35 TB/s, TPOT target 30 ms. Max concurrent sequences?**
*Answer.* Byte budget per step `= 0.030 × 2,350 GB/s = 70.5 GB`. `(70.5 − 16) / 1.05 ≈ 52` sequences.

**D5. How long does it take to move the KV for a 10,000-token prompt on Llama 3 70B (BF16, 320 KB/token) over a 400 Gb/s link?**
*Answer.* `10,000 × 320 KB = 3.2 GB`; `3.2 / 50 GB/s = 64 ms` before overhead, added to every first token.

**D6. Memory of a 70B model with 4-bit symmetric weights, group size 128, 16-bit scale and 16-bit zero-point per group?**
*Answer.* Effective bits `= 4 + 32/128 = 4.25`; `70e9 × 4.25 / 8 = 37.2 GB`.

**D7. Cost per million output tokens at 7,700 tokens/s on a $2.82/hour GPU, at 100% and 40% utilisation?**
*Answer.* `2.82 / (7,700 × 3,600) × 1e6 = $0.102`; at 40% `= $0.254`.

**D8. Two TP4 replicas hold 218 GB of KV each at 1.31 GB per 8K FP8 sequence on a 70B model. Capacity in sequences?**
*Answer.* `218 / 1.31 ≈ 166` per replica, 332 across the pair.

**D9. Prefix cache hit rate is 90% on a 40K-token agent step. Fraction of prefill compute remaining (ignoring attention to the cached prefix)?**
*Answer.* About 10% (4K new tokens of 40K), plus the attention cost of those tokens reading the cached prefix, so roughly 10–15%.

**D10. A chunked-prefill token budget of 2,048 per step and a 16,384-token prompt. Steps to finish its prefill?**
*Answer.* `16,384 / 2,048 = 8` steps, during which decodes keep running in the same batches.

## 12.2 Interview questions
### From Chapter 1


**Q1.1 What is the difference between prefill and decode?**
Prefill processes the whole prompt in one parallel pass, fills the KV cache and produces the first token. It's compute-bound because thousands of tokens reuse each weight. Decode generates one token per step per sequence, reading all weights and the KV cache each step. It's memory-bound, and its intensity is about the batch size. Prefill sets time to first token, decode sets tokens per second.

**Q1.2 How do you improve TTFT versus TPOT?**
TTFT: reduce queueing (more prefill capacity, priority), shorten prompts, prefix caching so cached tokens skip prefill, chunked prefill so long prompts don't block, or separate prefill workers. TPOT: read fewer bytes per step (quantized weights, FP8 KV, GQA or MLA models, smaller model), keep batches at a size that meets the TPOT target, speculative decoding, and keep big prefills from stalling decode (chunked prefill or PD disaggregation).

**Q1.3 What is goodput and why is it better than throughput?**
Goodput is the rate of requests that meet every latency SLO. Raw throughput can be raised by making batches huge, which wrecks per-user latency. Optimizing goodput forces you to serve as many requests as possible at the quality users actually experience.

**Q1.4 For an agent product, would you optimize prefill or decode first?**
Prefill. Agent steps have input-to-output ratios around 100:1, and prefill of a long context is compute-bound and can't be shared across users, so it's most of the GPU cost. The first lever is the prefix cache hit rate. Then context size. Decode speed matters for user-visible streaming and for long code outputs, where speculative edits help.


**Q1.5 How many GPUs do we need for 90 requests per second with 2K prompts and 400-token answers on an 8B model?**
Work it from Little's law. Each request decodes for about 400 × 25 ms = 10 s at a 25 ms TPOT target, so 900 sequences are decoding at peak. One H100 with FP8 weights and FP8 KV can hold about 190 sequences at that target with 4K contexts, so decode alone needs about 5 GPUs. Prefill of the uncached part adds roughly a third more load on colocated servers, and I'd add 20 to 30% headroom, so about 8 GPUs. Then I'd confirm with a load test using real prompt lengths and cache hit rates.

**Q1.6 How does an FP8 KV cache change what we can serve?**
At a fixed TPOT target, the number of sequences per GPU is limited by the bytes each step can read. Halving the bytes per cached token roughly doubles the sequences that fit inside the step budget once the weights are paid for. In the 8B example, throughput at a 25 ms target goes from about 3,200 to about 6,500 tokens per second per GPU. The quality cost is usually small, but I'd check it on long-context evals.

### From Chapter 2


**Q2.1 Explain KV caching to me as if I'm a backend engineer.**
It's memoisation for attention. Each generated token needs to attend to all earlier tokens through their keys and values. Those never change once computed, so we store them per layer instead of recomputing them every step. That turns generation from quadratic recomputation into one new token's worth of computation plus a memory read per step. The price is memory: 128 KB per token for an 8B model and 320 KB for a 70B model in BF16, so the cache, not the weights, ends up limiting how many users a GPU can serve.

**Q2.2 Why cache K and V but not Q?**
The query is only used by the token being generated right now. Past queries are never used again. Past keys and values are used by every future token.

**Q2.3 How does GQA reduce memory, and what's the trade-off?**
Several query heads share one key-value head, so the cache shrinks by the group factor (8 times for Llama 3 70B). Attention quality drops slightly compared with full MHA because heads can't have fully independent keys and values. In practice the loss is small, which is why nearly all recent models use it.

**Q2.4 What does MLA do differently from GQA?**
GQA reduces the number of KV heads. MLA keeps all heads but stores a low-rank compressed latent per token, and the per-head keys and values are reconstructed from it, with the reconstruction folded into other matrices at inference. DeepSeek-V3 caches 576 values per token per layer instead of the 32,768 that full multi-head attention would need, and the DeepSeek-V2 paper reported better quality than standard MHA.

**Q2.5 A customer wants 128K-token contexts for 200 users on a 70B model. Is that realistic?**
KV per user in BF16 is 320 KB × 128K ≈ 42 GB, so 200 users would need about 8.4 TB of KV cache, which is roughly 100 H100s just for cache. Options: FP8 KV (halves it), prefix sharing if users share documents, offloading cold caches to CPU or SSD, a model with MLA or sparse attention, or RAG to cut the context. I'd push back on the requirement first and ask how many users really need 128K at the same moment.


**Q2.6 Explain MLA's absorption trick.**
MLA caches one 512-value latent per token per layer instead of per-head keys and values. Each head's key is `W_UK^h · c`, so the score `qᵀ · W_UK^h · c` can be rewritten as `(W_UKᵀ · q)ᵀ · c`: multiply the query by the up-projection once per step and attend directly over the latents. On the value side, `W_UV^h` is folded into the output projection. So the full keys and values are never built, all 128 heads share each cached number, and decode attention does far more work per byte. Position is handled by a small separate RoPE key, because RoPE's position-dependent rotation can't be folded into the matrices.

**Q2.7 We need 100 users at 16K context on a 70B model. How much hardware?**
Llama 3 70B uses GQA with 320 KB of KV per token in BF16, so 16K tokens is about 5.4 GB per user and 537 GB for 100 users, plus 141 GB of weights. That doesn't fit in one 8×H100 node. With FP8 weights (71 GB) and FP8 KV (268 GB) it's about 340 GB, which fits on one 8×H100 node with headroom, or on 4×H200. I'd also ask how many of the 100 users are really at 16K at once, and whether they share a prefix (a shared document or codebase), which prefix caching would store once.

### From Chapter 3


**Q3.1 What problem does PagedAttention solve?**
KV memory waste. Reserving each request's maximum length up front wasted most of the cache through reservation and fragmentation, which capped batch size. Paging allocates KV in small blocks on demand through a block table, wastes almost nothing, and lets sequences share blocks, which enables prefix caching and cheap parallel sampling.

**Q3.2 Continuous batching versus chunked prefill?**
Continuous batching decides batch membership at every step, so finished requests leave and new ones join without waiting. Chunked prefill decides how much of a new request's prompt is processed per step, so a long prompt doesn't stall everyone's decode. They work together.

**Q3.3 Users complain that streaming stutters every few seconds. What's going on?**
Probably long prefills landing in the same batch as decodes, which stretches those steps. Check ITL p99 against prefill arrivals. Fixes: enable chunked prefill with a sensible token budget, cap the prefill tokens per step, raise the prefix cache hit rate so prefills are smaller, or move prefill to separate workers.


**Q3.4 Why can't the server just reserve each request's maximum length?**
Most requests use a fraction of the maximum, so reserved memory sits empty. In the 8B example, reserving 8K tokens per request fits 60 sequences in 60 GB, while paging in 16-token blocks fits about 310 at a 1,500-token average. Batch size sets cost per token, so the reservation approach makes every token several times more expensive.

**Q3.5 Explain FlashAttention's trick in one minute.**
Attention is slow mostly because of memory traffic: the `L × L` score matrix is written to HBM and read back several times. FlashAttention computes attention in tiles held in on-chip SRAM and uses an online softmax, a running maximum and running sum per query row, rescaling earlier partial outputs when a bigger score appears. The result is exact, the score matrix never goes to HBM, FLOPs are unchanged and the memory traffic falls by a large factor. In training, the backward pass recomputes scores instead of storing them.

### From Chapter 4



**Q4.2 How does prefix caching work inside vLLM?**
The KV cache is split into blocks of, say, 16 tokens. Each full block gets a hash computed from its tokens, its parent block's hash and extra keys such as the LoRA id. A table maps hashes to physical blocks. For a new request the engine hashes its prompt block by block, reuses the longest chain of matching blocks (incrementing their reference counts) and runs prefill only for the rest. Blocks nobody references are evicted least-recently-used first. Because the hash chains through parents, a block only matches if the entire prefix before it matches.

**Q4.3 Our agent's prompts are 30K tokens and users pause for several minutes between messages. Why is our cache hit rate poor, and what do you do?**
Each 30K context on a 70B model is several GB of KV, so a node's GPU memory holds only a few dozen of them, and during a user's pause other sessions evict it. Options: offload evicted KV blocks to CPU memory or SSD and reload them (far faster than recomputing), route each session to the same replica so it finds its blocks, keep the stable part of the prompt (system prompt, tools, project summary) identical across users so it's shared, and on an API use a longer cache lifetime if the reuse pattern justifies the higher write price.

**Q4.4 What's the difference between RadixAttention and vLLM's block hashing?**
Both reuse KV for exact shared prefixes. vLLM keys fixed-size blocks by a chained hash in a flat table. SGLang stores prefixes in a radix tree at token granularity, which makes longest-prefix matching and LRU eviction of leaves natural and supports cache-aware scheduling that runs requests with the longest matches first. The effect on hit rates is similar for typical workloads. The scheduling integration is SGLang's distinguishing feature.

### From Chapter 5


**Q5.1 What is PD disaggregation and why would you use it?**
Running prefill and decode on separate GPU pools. Prefill computes the prompt's KV cache and the first token, transfers the KV to a decode worker, and the decode worker generates the rest. It removes the interference where large prefills stall everyone's token stream, lets each pool use the parallelism and batch size that suits its SLO (TTFT for prefill, TPOT for decode), and lets you scale them independently. The costs are moving KV between machines (about 1.3 GB for a 4K prompt on a 70B model, tens of milliseconds over RDMA) and running two pools with a smarter scheduler, so it pays off at scale with long prompts and strict latency targets.

**Q5.2 How would you decide the ratio of prefill to decode instances?**
From per-request work. Measure prefill GPU-seconds per request (it scales with uncached prompt tokens) and decode throughput per instance at the TPOT target (concurrent streams divided by output tokens × TPOT). Divide peak request rate by each capacity. With 4K uncached prompts and 500-token outputs on a 70B TP4 setup, that gives about 10 prefill and 8 decode instances at 40 requests per second. Prefix caching or longer outputs shift it towards decode, so the ratio should adapt.

**Q5.3 Does PD reduce cost or only latency?**
Mostly it raises goodput: more requests served within SLO per GPU, which is a cost reduction at a fixed quality of service. It can also allow cheaper hardware for one phase. It adds network and operational cost, and at small scale it can increase cost per token, so I'd only adopt it after measuring the interference it would remove.

**Q5.4 How does PD interact with prefix caching in multi-turn agents?**
The conversation's KV ends up on the decode worker after each turn, but the next turn starts with prefill. Without care, every turn recomputes the history. Solutions: route the next prefill to a worker with access to that KV, transfer it back, or keep a shared tiered KV store (GPU, CPU memory, SSD) that both pools can read, which is Mooncake's design.

### From Chapter 6


**Q6.1 Explain speculative decoding and why it works.**
Decode is memory-bound, so checking several tokens in one forward pass costs about the same as generating one. A cheap draft proposes `γ` tokens, the target scores all of them in one pass, and each is accepted with probability `min(1, p/q)`, with a corrected resample on the first rejection. That rule makes the output distribution exactly the target's, so quality is unchanged. Expected tokens per pass are `(1 − α^(γ+1)) / (1 − α)`, so with 80% acceptance and 4 draft tokens you get about 3.4 tokens per pass and, with a cheap draft, about 2.8 times the speed.

**Q6.2 When does speculative decoding not help?**
At large batch sizes, where verification tokens push the target past the compute ridge and stop being free. With low acceptance (creative tasks, high temperature, a poorly matched draft). When the draft is too slow relative to the target. And when memory is tight, since the draft needs its own weights and KV.

**Q6.3 How would you speed up file edits in a coding agent?**
Have the main model write a short edit (a lazy edit or a search-and-replace block) instead of the whole file, then use a small apply model with speculative edits, using the original file as the draft. Unchanged code is accepted in long runs, so the full file is produced at around 1,000 tokens per second or more. That cuts both latency and the expensive model's output tokens.

**Q6.4 What is MTP?**
Multi-token prediction: extra modules trained alongside the model to predict tokens beyond the next one. It improves training signal, and at inference the extra predictions serve as speculative drafts. DeepSeek-V3 reports 85 to 90% acceptance for the second token, giving about 1.8 times the decode speed.

### From Chapter 7


**Q7.1 How does constrained decoding work?**
The schema or grammar is compiled into an automaton. At each step the engine computes which vocabulary tokens keep the output valid from the current state, sets the logits of all others to minus infinity, samples, and advances the state. Libraries precompute masks for most tokens per state and check only a few at runtime, overlapping that work with the GPU forward pass, so the overhead is small.

**Q7.2 Why does constrained decoding matter for using SLMs in agents?**
Small models mostly fail agent steps by producing slightly wrong formats: a missing brace, a wrong field name, an invented tool. A grammar makes those failures impossible, so what remains is whether the content is right, which a narrow fine-tune handles well. Constrained decoding plus a task-specific fine-tune is how a 3B to 8B model reliably replaces a frontier model for routing, extraction and tool-argument generation.

### From Chapter 8


**Q8.1 Why does 4-bit quantization make decode faster?**
Decode is memory-bound: each step reads every weight once, so the step time is about bytes ÷ bandwidth. 4-bit weights are about a quarter of BF16, so each step reads a quarter of the bytes and small-batch decode gets up to about 3 to 4 times faster, minus dequantization overhead. Prefill is compute-bound, so weight-only quantization helps it little unless the compute also runs in lower precision.

**Q8.2 Why are outliers a problem, and how do GPTQ and AWQ handle them?**
Quantization error grows with the square of the scale, and one large value stretches the scale for the whole group, so small weights lose their information. GPTQ quantizes column by column and updates the remaining columns to cancel each error using second-order statistics from calibration data. AWQ finds the small set of salient channels (those that meet large activations) and scales them up before quantizing so their relative error shrinks. Both work without retraining.

**Q8.3 FP8 or INT4 for serving a 70B model?**
On Hopper or Blackwell at moderate to large batches, FP8 for weights and activations: near-lossless, and it speeds up both prefill and decode. INT4 weight-only when memory is the constraint (fitting 70B on one GPU with room for KV) or for low-batch, latency-sensitive decode, after checking quality on my own eval.

### From Chapter 9


**Q9.1 How would you pick between vLLM and SGLang for an agent product?**
I'd benchmark both on recorded production traffic: long shared prefixes, multi-turn sessions, structured tool calls, our real output lengths. I'd measure goodput at our TTFT and TPOT targets, prefix cache hit rate and memory use. Agent traffic is prefix-heavy, which favours strong prefix caching and cache-aware scheduling (an SGLang strength), but model support, operational maturity in our stack and features like multi-LoRA and PD connectors can decide it.

### From Chapter 11


**Q11.1 How does a hybrid linear-attention model change your serving design?**
Most layers keep a fixed-size state instead of a growing KV cache, so memory per sequence is dominated by a few full-attention layers and long contexts fit. I'd verify prefix caching (needs state checkpoints), PD transfer of the state, speculation support, and exact-recall quality on my own tasks before adopting it.

**Q11.2 What does DeepSeek-V4 do to the KV cache, and why does it matter?**
It alternates compressed sparse attention (4× KV compression plus top-k selection) and heavily compressed attention (128× compression), with FP8 storage, cutting KV to about 10% of V3.2's at 1M tokens (about 2% of a GQA-8 BF16 model). That makes million-token contexts affordable per user and moves the bottleneck from KV to weights and experts.

**Q11.3 How would you tune an engine for an agent workload?**
Maximise prefix-cache hits (stable prompts, session-affine routing, KV offload tiers), size prefill capacity for long inputs, keep chunked prefill on, use n-gram or MTP speculation for copy-heavy outputs, consider PD with bidirectional transfer if p99 ITL suffers, and judge by goodput at TTFT and ITL SLOs on replayed agent traces.

**Q11.4 You have a 2.4T-parameter MoE to serve. Outline the deployment.**
Quantise experts to FP4 where quality allows, run expert parallelism inside rack-scale NVLink domains, DP attention for MLA-style caches, redundant experts with live rebalancing, PD disaggregation with fast KV transfer, a KV-aware router, and autoscaling units of whole racks. Validate on goodput at SLO and compare with an API price before committing to self-hosting (Book 4, Chapter 3).

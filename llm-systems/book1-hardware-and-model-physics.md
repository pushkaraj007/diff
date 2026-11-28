# Book 1. Hardware and Model Physics: GPUs, Dense and MoE Transformers, and Multi-GPU Parallelism

*Part of the series "LLM Systems Engineering". Layer of the stack: silicon and model architecture.*

This book explains what physically happens when a model runs: how many parameters a transformer has and where they sit, how many FLOPs each token costs, why a GPU waits on memory far more often than on arithmetic, how mixture-of-experts models trade memory for compute, how a model is split across many GPUs, and what the 2026 hardware landscape (H100 to Rubin, AMD, TPUs, SRAM chips) means for all of it. Every later idea (KV caching, PD disaggregation, speculative decoding, quantization, SLM serving costs) is a consequence of the numbers here.

**Prerequisites:** Book 0 (tokens, attention, the generation loop). Matrix multiplication and a willingness to follow arithmetic.

> **The running story: a restaurant.** Imagine a restaurant kitchen.
> - The **GPU** is the kitchen, with 132 chefs (streaming multiprocessors). Each chef is a very fast cook (tensor cores).
> - **HBM** is the *walk-in fridge down the hall*: huge, but every trip takes time. The ingredients are the model's **weights**.
> - **SRAM** is the *cutting board*: tiny, but right under the chef's hands.
> - Each **order** is a user's request. Each **dish** is one output token. A dish needs *every ingredient in the fridge* (the whole model).
> - **Decode with one customer:** fetch all ingredients from the fridge, cook one dish, repeat. Chefs spend most of their time walking.
> - **Batching:** cook 64 customers' dishes using **one** trip to the fridge. The fridge trip is shared, so each dish gets cheaper.
> - The **KV cache** is each table's *order notepad*: what they've already ordered and said. Every table has its own, and it keeps growing.
> - **Prefill** is reading a whole long order at once. **Decode** is plating one dish at a time.
> - **NVLink** is the corridor between kitchens in the same building. **InfiniBand** is the delivery van between buildings.
> Whenever a later chapter feels abstract, ask: "where is the fridge trip?"

**How each chapter is built:** intuition and the problem first, the formal model with equations, worked numbers, diagrams, tips and tricks, anti-patterns, and **interview questions at the end of the book**.

All arithmetic was checked by hand, not by running code. Hardware numbers are dense (non-sparse) peak figures from vendor sheets and the 2026 sources cited inline. Check current sheets before quoting them, because vendors revise them and prices move monthly.

## Contents

1. GPU hardware and the roofline: arithmetic is cheap, memory is expensive
2. The exact parameter and FLOP math of dense transformers
3. Mixture of experts: routing math, serving math and the DeepSeek case study
4. Multi-GPU parallelism: DP, TP, PP, EP, SP and CP
5. The hardware landscape in 2026 and how to read a spec sheet
6. Profiling and performance debugging
7. Drills and interview questions

---
# Chapter 1. GPU hardware and the roofline: arithmetic is cheap, memory is expensive

## 1.1 The parts of a GPU that matter

Think of a GPU as a huge calculator fed through a narrow straw.

- **Compute.** An H100 has 132 streaming multiprocessors (SMs), each with tensor cores that do matrix multiplies. Peak dense throughput is about **989 TFLOPS in BF16** and about **1,979 TFLOPS in FP8**. (Spec sheets often quote twice these numbers, which assume 2:4 sparsity.)
- **HBM (high-bandwidth memory).** This is where weights and the KV cache live. An H100 SXM has **80 GB at about 3.35 TB/s**. An H200 has 141 GB at about 4.8 TB/s. Blackwell B200 has roughly 180 to 192 GB at about 8 TB/s.
- **On-chip SRAM.** Shared memory and L1 (up to about 228 KB per SM) and about 50 MB of L2. It's an order of magnitude faster than HBM but tiny. Kernels such as FlashAttention are fast because they keep work in SRAM and avoid HBM round trips.
- **Links between GPUs.** NVLink inside a node gives about 900 GB/s per H100 (both directions combined). Between nodes, InfiniBand or RoCE NICs give 400 Gb/s each, which is 50 GB/s. PCIe Gen5 x16 to the CPU is about 64 GB/s each way.
- **Host tiers.** CPU DRAM (hundreds of GB to TBs), local NVMe SSD (a few to tens of GB/s), remote storage.

Two numbers rule everything: **989 TFLOPS** of compute and **3.35 TB/s** of memory bandwidth.

## 1.2 Two costs: moving bytes and doing arithmetic

Every GPU operation reads some bytes and does some floating-point operations (FLOPs). If the GPU overlaps them well, the time is set by whichever is slower:

```
time ≈ max( FLOPs / peak_FLOPS ,  bytes_moved / memory_bandwidth )
```

## 1.3 Arithmetic intensity and the roofline

**Arithmetic intensity** is how many FLOPs you do per byte you read:

```
intensity I = FLOPs / bytes_moved            (unit: FLOPs per byte)
```

The GPU has its own balance point, the **ridge point**:

```
I* = peak_FLOPS / bandwidth = 989e12 / 3.35e12 ≈ 295 FLOPs per byte   (H100, BF16)
```

- If your operation has `I < 295`, the compute units wait for memory. It is **memory-bound** and adding compute does nothing. Only reading fewer bytes or reading faster helps.
- If `I > 295`, memory keeps up and the compute units are the limit. It is **compute-bound**.

The **roofline model** draws this as a graph: attainable performance is `min(peak_FLOPS, bandwidth × I)`. It rises with intensity on a slope set by bandwidth until it hits the flat roof of peak compute.

## 1.4 The single most important derivation

Take one linear layer, `y = x · W`, where `W` is `d × d` in BF16 (2 bytes per number), and you push `B` tokens through it at once.

```
FLOPs  = 2 · B · d · d          (each weight: one multiply, one add, per token)
bytes  ≈ 2 · d · d              (read the weights once)
       + 2 · B · d · 2          (read inputs and write outputs, small when B is much less than d)

I ≈ (2 · B · d²) / (2 · d²) = B
```

**The arithmetic intensity of a matrix multiply is roughly the number of tokens processed together.** Every weight read from memory gets reused once per token in the batch.

From this one line:

| Situation | Tokens processed together (B) | Intensity | Result |
|---|---|---|---|
| Prefill of a 4,000-token prompt | 4,000 | ~4,000 | Compute-bound |
| Decode, one user | 1 | ~1 | Badly memory-bound: 99.7% of compute idle |
| Decode, batch of 64 users | 64 | ~64 | Still memory-bound, but 64 times more useful work per byte read |
| Decode, batch of 300+ | 300+ | ~300 | Reaches the ridge point |

This explains why batching makes tokens cheap, why decode is slow per user, why speculative decoding works (verify several tokens per weight read), why weight quantization speeds up decode (fewer bytes per weight), why MoE needs huge batches, and why PD disaggregation exists. Keep coming back to this table.

With FP8 weights (1 byte) and FP8 compute (1,979 TFLOPS), the intensity doubles to about `2B` but the ridge point also doubles to about 590, so you still need about 295 tokens. With INT4 weights (0.5 bytes) and BF16 compute, intensity is about `4B` and the ridge stays at 295, so about 74 tokens is enough. That's why weight-only 4-bit quantization helps small-batch decode so much.

## 1.5 FLOPs per token

```
inference forward pass  ≈ 2 · N FLOPs per token        (N = number of parameters)
training (fwd + bwd)    ≈ 6 · N FLOPs per token        (backward is about twice forward)
attention extra         ≈ 4 · L · d FLOPs per token per layer   (L = context length so far)
```

The attention term computes scores against every earlier token and then the weighted sum of values. It's small compared with `2N` at short contexts and grows linearly with context, so total attention work across a sequence is quadratic.

## 1.6 How well are you using the GPU? MFU and MBU

- **MFU (model FLOPs utilization)** = achieved FLOPs per second ÷ peak. Good training runs reach 35 to 55%.
- **MBU (model bandwidth utilization)** = achieved bytes per second ÷ peak bandwidth. This is the right metric for decode. Good decode reaches 60 to 80%.

If someone says "our GPU is at 30% utilization during decode", ask whether they mean MFU (expected to be low) or MBU (should be high).

## 1.7 Little's law

```
requests in flight = arrival rate × time each request spends in the system
```

50 requests per second, each taking 12 seconds end to end, means 600 requests in flight. That number sets how much KV cache memory you need and how many sandboxes or streams you hold open.

## 1.8 Worked examples

**Example 1: the fastest possible decode for one user on an 8B model.**
Weights are 8 × 10⁹ × 2 bytes = 16 GB. Each token must read all of them once.
`16 GB ÷ 3.35 TB/s = 4.8 ms per token`, which is about **209 tokens per second** at most. Real systems hit 60 to 75% MBU, so about 130 to 160 tokens per second.

**Example 2: a 70B model.**
BF16 weights are 140 GB, which doesn't fit on one 80 GB GPU. With tensor parallelism across 2 H100s (6.7 TB/s combined): `140 ÷ 6,700 = 21 ms`, about 48 tokens per second at most. Across 4 GPUs it's about 96 tokens per second before communication overhead. With 4-bit weights (about 35 to 40 GB) on one H100: about 11 ms, roughly 90 tokens per second.

**Example 3: a batch at long context.**
Llama 3 8B, 32 users, 8,000 tokens of context each. The KV cache per token is 128 KB (derived in Book 3, Chapter 2), so each user's cache is about 1 GB, and a decode step reads 32 GB of KV plus 16 GB of weights = 48 GB. `48 GB ÷ 3.35 TB/s ≈ 14 ms` per step. That gives about 70 steps per second × 32 users ≈ 2,200 tokens per second in total. Notice that at long context **the KV cache reads are bigger than the weight reads**, which is why GQA, MLA and KV quantization matter so much.

**Example 4: does it fit?**
8B model on one H100: 80 GB − 16 GB weights − about 4 GB for activations and overhead leaves about 60 GB for KV. At 128 KB per token that's about 470,000 tokens in flight, for example 57 users at 8K context or 230 users at 2K.


## 1.9 GEMM versus GEMV: the formal proof

Section 1.4 used one linear layer. Here is the general version, because interviewers like to hear "GEMM is compute-bound and GEMV is memory-bound" proved, not asserted.

Multiply a weight matrix `W` of shape `M × K` by an input `X` of shape `K × N`, with `b` bytes per number. Assume the ideal case where each number crosses HBM once (good kernels get close to this by tiling in SRAM).

```
FLOPs  = 2 · M · K · N
bytes  = b · (M·K  +  K·N  +  M·N)          (read W, read X, write the output)

I = 2·M·K·N / ( b · (M·K + K·N + M·N) )
```

**GEMV (matrix times vector, N = 1).** This is decode with one sequence.

```
I = 2·M·K / ( b · (M·K + K + M) )  ≈  2 / b      (since M·K is much bigger than M + K)
BF16 (b = 2):  I ≈ 1 FLOP per byte
```

One FLOP per byte against a ridge of 295 means the tensor cores are idle more than 99% of the time. No kernel trick fixes this, because the weights must be read and each is used once.

**Square GEMM (M = K = N = n).**

```
I = 2·n³ / (3·b·n²) = 2n / (3b)
BF16, n = 4,096:  I ≈ 1,365 FLOPs per byte     → compute-bound
```

**The transformer case** (M = d_out, K = d_in, N = tokens in the batch, with N much smaller than d):

```
I ≈ 2·N·d² / (b·d²) = 2N / b       BF16: I ≈ N
```

That's the rule from 1.4 again, now derived: the intensity equals the number of tokens that share one read of the weights.

**The batch size where decode becomes compute-bound** is the ridge point times `b/2`:

| GPU | BF16 dense TFLOPS | HBM bandwidth | Ridge (FLOPs/byte) | Batch needed to be compute-bound in BF16 |
|---|---|---|---|---|
| A100 SXM 80 GB | 312 | 2.0 TB/s | ~153 | ~153 |
| H100 SXM 80 GB | 989 | 3.35 TB/s | ~295 | ~295 |
| H200 141 GB | 989 | 4.8 TB/s | ~206 | ~206 |
| B200 (~180 GB) | ~2,250 | ~8 TB/s | ~280 | ~280 |
| L4 24 GB (inference card) | ~121 | 0.3 TB/s | ~400 | ~400 |

Two things to notice. The H200 has the same compute as the H100 but 43% more bandwidth, so it decodes about 43% faster at the same batch. And cheap inference cards such as the L4 have very little bandwidth, so they decode slowly even though their price per hour is low.

## 1.10 Batching amortizes the weights, never the KV cache

This is the second most important fact in this book, after 1.4.

In a decode step, every sequence in the batch shares the **same weights**, so the weight read is amortized across the batch. But each sequence has its **own KV cache**, and attention for that sequence reads only its own K and V. Nothing about that read is shared.

The intensity of the attention part of decode, for one KV head shared by `g` query heads (GQA), is:

```
for each cached K or V value (b bytes), the g query heads each do one multiply-add (2 FLOPs)
I_attention ≈ 2·g / b          BF16, g = 8 (Llama 3):  I ≈ 8 FLOPs per byte
```

That's far below the ridge at any batch size. So:

- The **weight part** of decode gets more efficient as the batch grows.
- The **attention part** stays memory-bound forever, and its cost grows with context length × batch size.
- At long contexts the KV reads become larger than the weight reads (Example 3 in 1.8), and then bigger batches stop helping.

This explains why model designers attack the KV cache. GQA raises `g` (more query heads per KV head means more work per byte), MLA shares one compressed latent across all 128 heads (very high reuse), and KV quantization lowers `b`. It's also why long-context serving is expensive per token even on a busy GPU.

## 1.11 Anti-patterns

- **Quoting sparse TFLOPS.** Spec sheets often print the 2:4-sparsity number, twice the dense number. LLM inference almost never uses structured sparsity, so use the dense figure.
- **Choosing inference GPUs by TFLOPS.** Decode is bandwidth-bound. Compare GB/s per dollar and memory capacity per dollar, not TFLOPS per dollar.
- **Reading `nvidia-smi` "GPU utilization" as efficiency.** That number is the fraction of time *any* kernel is running. A memory-bound decode kernel can show 100% while the tensor cores sit idle 95% of the time. Measure MFU and MBU instead.
- **Assuming a bigger batch is always better.** Throughput rises, but each user's tokens per second fall and KV memory runs out. The right batch size comes from the latency target.
- **Ignoring KV reads in decode estimates.** At 8K+ contexts, they can be more than half of all bytes read per step.
- **Forgetting the CPU.** At a few milliseconds per decode step, Python overhead and kernel-launch latency matter. That's why engines use CUDA graphs.

```
The memory hierarchy (H100 SXM), fastest and smallest at the top

  registers + shared memory/L1   ~228 KB per SM, tens of TB/s aggregate
  L2 cache                       ~50 MB
  HBM3                           80 GB, 3.35 TB/s          ← weights and KV cache live here
  NVLink to other GPUs           ~900 GB/s per GPU (both directions)
  PCIe Gen5 to CPU               ~64 GB/s each way
  CPU DRAM                       hundreds of GB to TBs
  NVMe SSD                       a few to tens of GB/s
  network (InfiniBand/RoCE)      50 GB/s per 400 Gb/s NIC
```


---

# Chapter 2. The exact parameter and FLOP math of dense transformers

> **Analogy: counting the ingredients in a cookbook.** Before you can say how long a recipe takes or how big a fridge you need, you count the ingredients. A transformer's "ingredients" are its weight matrices. The shapes are written in the model's `config.json`, so with a pencil you can predict the size, memory and cost of any model you meet. This chapter is that pencil exercise, made routine.

> **Trick: the 60-second model audit.** Given `hidden_size d`, `layers L`, `heads`, `kv_heads`, `ffn width`, `vocab V`: parameters ≈ `L × (2d² + 2d·kv_dim + 3·d·ffn) + 2·V·d`; weight bytes = parameters × bytes per weight; KV per token = `2 × L × kv_heads × head_dim × bytes`; FLOPs per token ≈ `2 × parameters`. If your answer is within 3% of the model card, you've read the config right.

## 2.1 Intuition

A transformer is a stack of identical layers, each made of a few big matrices. If you know the shapes, you can count the parameters, the memory and the FLOPs exactly, and check any model card in a minute. Architects use this to sanity-check vendor claims ("is this really a 7B model?"), to size GPUs, and to estimate cost before anything runs.

## 2.2 Tensor shapes through one layer

Notation: batch `B`, sequence length `S`, model width `d`, query heads `n_h`, KV heads `n_kv`, head size `d_h` (usually `n_h · d_h = d`), FFN width `d_ff`, layers `L`, vocabulary `V`.

```
input x                       [B, S, d]
Q = x · W_Q                   [B, S, n_h,  d_h]        W_Q: d × (n_h · d_h)
K = x · W_K                   [B, S, n_kv, d_h]        W_K: d × (n_kv · d_h)
V = x · W_V                   [B, S, n_kv, d_h]        W_V: d × (n_kv · d_h)
scores = Q · Kᵀ / √d_h        [B, n_h, S, S]           (each KV head shared by n_h / n_kv query heads)
attn = softmax(scores) · V    [B, S, n_h, d_h]
out = attn · W_O              [B, S, d]                W_O: (n_h · d_h) × d

SwiGLU FFN:
gate = x · W_gate             [B, S, d_ff]             W_gate: d × d_ff
up   = x · W_up               [B, S, d_ff]             W_up:   d × d_ff
h    = silu(gate) ⊙ up        [B, S, d_ff]
y    = h · W_down             [B, S, d]                W_down: d_ff × d
```

## 2.3 Parameter count equations

```
P_attention per layer = d·(n_h·d_h) + 2·d·(n_kv·d_h) + (n_h·d_h)·d
                      = 2d² + 2·d·n_kv·d_h                  (when n_h·d_h = d)
P_ffn per layer       = 3 · d · d_ff                        (SwiGLU has three matrices)
P_norm per layer      = 2d                                  (two RMSNorm weight vectors)
P_embedding           = V · d
P_lm_head             = V · d                               (0 if tied to the embedding)

N = L · (P_attention + P_ffn + 2d) + P_embedding + P_lm_head + d   (final norm)
```

**The old "12·L·d²" rule.** In the original GPT design (full MHA, `d_ff = 4d`, two-matrix FFN), attention is `4d²` and the FFN is `8d²`, so each layer is `12d²`. Modern models differ: Llama 3 8B has GQA attention of `2.5d²` and a SwiGLU FFN of `3 · d · 3.5d = 10.5d²`, which totals `13d²` per layer. The rule is still a useful first guess.

## 2.4 Worked calculations

**Llama 3 8B** (`d = 4,096`, `L = 32`, `n_h = 32`, `n_kv = 8`, `d_h = 128`, `d_ff = 14,336`, `V = 128,256`, untied head):

```
attention:  W_Q 4096×4096 = 16.78M,  W_K 4096×1024 = 4.19M,  W_V 4.19M,  W_O 16.78M   → 41.94M
FFN:        3 × 4096 × 14,336                                                         → 176.16M
per layer ≈ 218.1M      × 32 layers = 6.98B
embedding + LM head = 2 × 128,256 × 4,096 = 1.05B
total ≈ 8.03B        (matches the published 8.03B)
```

**Llama 2 7B** (full MHA: `n_kv = 32`, `d_ff = 11,008`, `V = 32,000`):

```
attention 4 × 4096² = 67.1M;  FFN 3 × 4096 × 11,008 = 135.3M;  per layer 202.4M × 32 = 6.48B
embedding + head = 2 × 32,000 × 4,096 = 0.26B;   total ≈ 6.74B   (published 6.74B)
```

**A 32B GQA model** (a Qwen2.5-32B-like config: `d = 5,120`, `L = 64`, `n_h = 40`, `n_kv = 8`, `d_h = 128`, `d_ff = 27,648`, `V = 152,064`):

```
attention: 2 × 5120² + 2 × 5120 × 1024 = 52.4M + 10.5M = 62.9M
FFN: 3 × 5120 × 27,648 = 424.7M;  per layer 487.6M × 64 = 31.2B
embedding + head = 2 × 152,064 × 5,120 = 1.56B;   total ≈ 32.8B
```

The published Qwen2.5-32B figure is 32.5B. Formula results within a percent or two are normal, because real configs add biases or differ slightly.

**Llama 3 70B** (`d = 8,192`, `L = 80`, `n_h = 64`, `n_kv = 8`, `d_h = 128`, `d_ff = 28,672`):

```
attention: W_Q 67.11M + W_K 8.39M + W_V 8.39M + W_O 67.11M = 151.0M
FFN: 3 × 8192 × 28,672 = 704.6M;   per layer 855.6M × 80 = 68.45B
embedding + head = 2 × 128,256 × 8,192 = 2.10B;   total ≈ 70.55B   (published 70.6B)
```

| Model | Parameters | BF16 weights | FP8 weights | 4-bit weights (plus ~5% for scales) |
|---|---|---|---|---|
| Llama 3 8B | 8.03B | 16.1 GB | 8.0 GB | ~4.2 GB |
| Llama 2 7B | 6.74B | 13.5 GB | 6.7 GB | ~3.5 GB |
| 32B GQA | ~32.8B | ~65.5 GB | ~33 GB | ~17 GB |
| Llama 3 70B | 70.6B | 141 GB | 71 GB | ~37 GB |

**Small models are dominated by embeddings.** Llama 3.2 1B has `d = 2,048` and the same 128K vocabulary, so its tied embedding is `128,256 × 2,048 ≈ 263M` parameters, about a fifth of the model. That matters when you shrink a model for an SLM: the vocabulary doesn't shrink with it.

## 2.5 FLOPs per token, including attention

**The weight part.** Each parameter in a matrix does one multiply and one add per token, so the forward pass costs about `2N` FLOPs per token. The input embedding is a lookup, not a multiply, so strictly it's `2 × (N − V·d)` when the head is untied. For Llama 3 8B that's `2 × 7.5B ≈ 15 GFLOPs` per token. For Llama 3 70B it's about 139 GFLOPs.

**The attention part.** For a token at position `S`, each layer computes `Q·Kᵀ` against `S` keys and then the weighted sum of `S` values:

```
attention FLOPs per token per layer ≈ 2·S·(n_h·d_h)  +  2·S·(n_h·d_h)  =  4·S·d
```

GQA does **not** reduce these FLOPs, because there are still `n_h` query heads. It reduces KV memory and memory traffic.

**When does attention dominate?** Set `4·S·d·L = 2·N_matrices` and solve for `S`:

```
S* = N_matrices / (2·d·L)

Llama 3 8B:   7.5e9  / (2 × 4,096 × 32) ≈ 28,600 tokens
Llama 3 70B:  69.5e9 / (2 × 8,192 × 80) ≈ 53,000 tokens
```

Below about 28K tokens on the 8B model, the weights dominate the FLOPs. Above it, attention does. A rough rule is `S* ≈ 6d` for models built like Llama.

**Prefill attention for a whole prompt** (causal, so each token attends to about half the sequence on average):

```
total prefill attention FLOPs ≈ 2 · S² · d · L
```

For an 8B model with a 32K prompt: `2 × (32,768)² × 4,096 × 32 ≈ 2.8e14`, compared with `2 × 7.5e9 × 32,768 ≈ 4.9e14` for the weights. Attention is more than a third of the prefill at that length.

## 2.6 Training FLOPs and a sanity check on DeepSeek-V3

```
training FLOPs ≈ 6 · N · D          (D = training tokens; forward 2N, backward 4N)
compute-optimal (Chinchilla) data:  D ≈ 20 · N
```

**Example.** An 8B model trained on 15 trillion tokens (far past Chinchilla, as modern small models are, because a smaller model trained longer is cheaper to serve):

```
6 × 8e9 × 15e12 = 7.2e23 FLOPs
at 40% MFU on H100s (396 TFLOPS each): 7.2e23 / 3.96e14 ≈ 1.8e9 GPU-seconds ≈ 505,000 GPU-hours
```

**Check DeepSeek-V3's reported cost.** It's an MoE model with 37B active parameters per token, trained on 14.8T tokens. Use active parameters, since only those do work per token:

```
6 × 37e9 × 14.8e12 ≈ 3.3e24 FLOPs
reported: 2.788M H800 GPU-hours = 1.0e10 GPU-seconds   (DeepSeek-V3 technical report)
implied throughput ≈ 3.3e24 / 1.0e10 ≈ 330 TFLOPS per GPU
```

330 TFLOPS per GPU is plausible for FP8 training on H800-class hardware, so the 6N rule with active parameters reproduces the reported number. At the report's assumed $2 per GPU-hour, that's about $5.6M for the final run only, not counting research, failed runs, data or salaries ([DeepSeek-V3 technical report](https://arxiv.org/abs/2412.19437)).

## 2.7 Anti-patterns

- **Saying GQA reduces compute.** It reduces KV memory and bandwidth. Attention FLOPs depend on query heads, which GQA keeps.
- **Using 2N FLOPs per token at long context.** Past `S* ≈ 6d`, attention dominates.
- **Forgetting the embeddings when sizing an SLM.** At 1B parameters, a 128K vocabulary can be a fifth of the model.
- **Confusing training tokens with parameters.** Modern small models train on 15T+ tokens, hundreds of times their parameter count, which is why a 2025 3B model can beat a 2022 13B model.
- **Comparing MoE and dense models by total parameters.** Compute follows active parameters, memory follows total (Chapter 3).

---


# Chapter 3. Mixture of experts: routing math, serving math and the DeepSeek case study

> **Analogy: a food hall with 256 specialist chefs.** A dense model is one chef who cooks everything, so every order uses all of their skills. An MoE is a food hall: a **host (the router)** reads each order and sends it to 8 of 256 specialists (sushi, pasta, grill…). Each order only occupies 8 chefs, so the hall can employ *far more total chefs* (knowledge) than any single order uses. The catch: all 256 chefs must be on the payroll (**memory for every expert**), the hall needs a big, steady crowd or most chefs stand idle (**batch size**), and if everyone orders pasta the pasta chef is swamped (**load balance**). Mixtral had 8 big chefs; DeepSeek has 256 small ones plus one shared "head chef" every order visits.

> **Debate to be ready for: "Why not make everything MoE?"** MoE saves compute per token, but it costs memory, communication and operational complexity, and it only pays off with large batches or a provider who has them. For your own small-scale serving, a dense 8B–32B model or a small MoE is often simpler and cheaper. Always ask *who serves it, at what batch size.*

## 3.1 Intuition

In a dense model, every token passes through every parameter. Most of the parameters sit in the FFN layers, and research suggests different tokens need different "knowledge". A **mixture-of-experts (MoE)** model replaces each FFN with many smaller FFNs (experts) and a small **router** that sends each token to a few of them. The model can hold far more parameters (knowledge capacity) while each token only pays the compute of the few experts it visits.

The catch: compute follows the **active** parameters, but memory follows the **total** parameters, and serving efficiently needs very large batches. That trade-off is what your interviewer meant by "MoE versus dense".

```
Dense layer                          MoE layer
x ─► Attention ─► FFN ─► out          x ─► Attention ─► Router ─► top-k of E experts ─► weighted sum ─► out
                                                          │
                                                          └─► shared expert (DeepSeek style, always on)
```

## 3.2 The routing equations

For a token's hidden vector `x` and `E` experts with router weights `W_g`:

```
router logits       z = x · W_g                              shape [E]
classic top-k gate  G(x) = softmax( TopK(z, k) )            (logits outside the top k set to −∞)
layer output        y = Σ_{i ∈ TopK} G(x)_i · E_i(x)          (+ shared expert output, if any)
```

Mixtral uses `E = 8`, `k = 2`. DeepSeek-V3 uses a different gate:

```
affinity            s_i = sigmoid(x · e_i)                   (e_i = a learned vector per expert)
selection           TopK over (s_i + b_i)                    (b_i = balancing bias, used ONLY to choose)
gate weight         g_i = s_i / Σ_{j ∈ selected} s_j         (bias not used here)
output              y = shared_expert(x) + Σ_{i ∈ selected} g_i · E_i(x)
```

**Why fine-grained experts plus a shared expert (DeepSeekMoE).** Splitting each expert into smaller ones and activating more of them gives the router far more combinations to express a token's needs. Top-2 of 8 experts allows `C(8,2) = 28` combinations. Top-8 of 256 allows about `4 × 10¹⁴`. A shared expert that every token uses holds common knowledge, so the routed experts don't all have to relearn it and can specialise.

## 3.3 Load balancing: keeping the experts busy

**Expert collapse.** Early in training, if the router slightly prefers some experts, they get more tokens, get trained more, become better, and attract even more tokens. Soon a few experts do all the work and the rest are wasted.

**The auxiliary load-balancing loss (Switch Transformer).** With `f_i` the fraction of tokens routed to expert `i` and `P_i` the average router probability for expert `i` over a batch:

```
L_aux = α · E · Σ_{i=1}^{E} f_i · P_i            (α ≈ 0.01)
```

The minimum is reached when routing is uniform (`f_i = P_i = 1/E`), so the loss pushes towards balance. Its downside is that it also pushes against what the language-modelling loss wants, which can cost quality.

**Router z-loss (ST-MoE).** It keeps router logits small so the softmax stays numerically stable, especially in low precision:

```
L_z = (1/B) · Σ_x ( log Σ_j exp(z_j(x)) )²        (small coefficient, about 1e-3)
```

**Capacity factor and token dropping.** In training, each expert has a capacity of `CF × (tokens × k / E)` slots. Tokens beyond that are dropped from the expert (they pass through the residual connection unchanged). A capacity factor of 1.25 is typical. Dropping hurts quality, so many recent models avoid it.

**DeepSeek's auxiliary-loss-free balancing.** Instead of a loss term, DeepSeek-V3 keeps a bias `b_i` per expert that is used only when choosing experts. After each training step, overloaded experts get their bias lowered by a small step `γ` and underloaded ones get it raised. Balance is enforced without a gradient that fights the main loss. They add only a very small sequence-level balance loss, and they limit each token to experts on at most 4 nodes to cap cross-node traffic ([DeepSeek-V3 report](https://arxiv.org/abs/2412.19437)).

## 3.4 Total versus active parameters: the worked numbers

**Mixtral 8x7B** (32 layers, `d = 4,096`, each expert a SwiGLU FFN with `d_ff = 14,336`, top-2 of 8):

```
one expert = 3 × 4,096 × 14,336 = 176M
all experts: 8 × 32 × 176M = 45.1B;  attention, embeddings, router ≈ 1.6B   → total ≈ 46.7B
active: 2 × 32 × 176M = 11.3B + 1.6B                                       → active ≈ 12.9B
```

It isn't "8 × 7B = 56B", because only the FFNs are duplicated.

**DeepSeek-V3** (61 layers, the first 3 dense and 58 MoE, `d = 7,168`, 1 shared and 256 routed experts per MoE layer, each with intermediate size 2,048, top-8 routed):

```
one expert = 3 × 7,168 × 2,048 = 44.0M
routed experts:   256 × 58 × 44.0M  = 653.9B
shared experts:     1 × 58 × 44.0M  =   2.6B
dense FFN layers:   3 × 3 × 7,168 × 18,432 = 1.2B
MLA attention:    about 187M per layer × 61 = 11.4B
embedding + head: 2 × 129,280 × 7,168 = 1.9B
total ≈ 671B          (the published figure; Hugging Face lists 685B because it adds the 14B MTP module)

active per token:  8 routed × 58 × 44.0M = 20.4B,  plus shared 2.6B, dense 1.2B, attention 11.4B, head ~0.9B
active ≈ 37B
```

| Model | Total parameters | Active per token | Experts (routed, active) | Notes |
|---|---|---|---|---|
| Mixtral 8x7B | 46.7B | 12.9B | 8, top-2 | Classic coarse MoE |
| Qwen3-30B-A3B | ~30.5B | ~3.3B | 128, top-8 | Runs fast on one GPU or a large-memory laptop |
| gpt-oss-20b | 21B | 3.6B | 32, top-4 | MXFP4 weights, fits in 16 GB |
| gpt-oss-120b | 117B | 5.1B | 128, top-4 | MXFP4 weights, fits on one 80 GB GPU |
| DeepSeek-V3 / R1 | 671B | 37B | 256 + 1 shared, top-8 | MLA attention, MTP |
| DeepSeek-V4-Flash | 284B | 13B | n/a | 1M-token context, compressed sparse attention |
| DeepSeek-V4-Pro | 1.6T | 49B | n/a | 1M-token context |

(V4 figures from [Hugging Face's V4 write-up](https://huggingface.co/blog/deepseekv4). Check model cards for current numbers.)

## 3.5 The serving math: why MoE needs huge batches

**Compute per token** follows active parameters: DeepSeek-V3 costs about `2 × 37B = 74 GFLOPs` per token, like a 37B dense model.

**Memory** follows total parameters: 671B parameters in FP8 is about 671 GB before any KV cache, so you need at least a node of 8 H200s (1,128 GB) or more than one node of H100s.

**Bytes read per decode step** depend on how many distinct experts the batch touches. If `B` tokens each pick `k` of `E` experts roughly uniformly and independently:

```
expected distinct experts per layer = E · (1 − (1 − k/E)^B)
tokens per expert                   = B · k / E
```

For DeepSeek-V3 (`E = 256`, `k = 8`, so `k/E = 1/32`):

| Batch B | Distinct experts per layer | Tokens per expert | MoE weight bytes read per step (FP8) | Per token |
|---|---|---|---|---|
| 1 | 8 | 0.03 | ~20 GB (+ ~17 GB fixed) ≈ 37 GB | 37 GB |
| 16 | ~102 | 0.5 | ~260 GB + 17 | ~17 GB |
| 64 | ~222 | 2 | ~567 GB + 17 | ~9 GB |
| 256 | ~256 | 8 | ~654 GB + 17 | ~2.6 GB |
| 8,192 | 256 | 256 | ~654 GB + 17 | ~0.08 GB |

(Each expert across all 58 MoE layers is `44M × 58 ≈ 2.55 GB` in FP8. The "fixed" 17 GB is attention, shared experts, dense layers and the head, read every step.)

Compare a dense 37B model in FP8: it reads 37 GB per step whatever the batch, so at batch 64 that's about 0.58 GB per token. **At moderate batch sizes, an MoE reads far more bytes per generated token than a dense model with the same active parameters.** Only at very large batches does each expert see enough tokens to amortize its weights.

To make each expert compute-bound in FP8 on Hopper (about 590 FLOPs per byte, so roughly 295 tokens per expert), the global batch must be about `295 × 32 ≈ 9,400` tokens per step. DeepSeek says its per-expert decode batch is "usually within 256 tokens" and still memory-bound, which matches this math.

That's why DeepSeek serves V3 with expert parallelism over hundreds of GPUs. According to the technical report, the minimum prefill unit is 4 nodes (32 GPUs) with 32-way expert parallelism, and the minimum **decode unit is 40 nodes (320 GPUs)** with 320-way expert parallelism, one expert per GPU, plus redundant copies of hot experts re-chosen about every 10 minutes from live load statistics ([DeepSeek-V3 report, section 3.4](https://arxiv.org/abs/2412.19437)).

**The architect's conclusion:**
- For a **large provider** with enormous traffic, MoE is very cheap per token: the batch is always large enough.
- For **you as an API customer**, MoE models like DeepSeek and Qwen are often the cheapest good models available, because the provider has the traffic.
- For **self-hosting at small scale**, a big MoE is awkward: you pay memory for every expert and can't fill the batches. A dense model or a small MoE (Qwen3-30B-A3B, gpt-oss-20b) fits better.
- On **one machine with a single user** (a laptop, an edge box), a small MoE can be very fast, because batch 1 reads only the active experts: about 3B parameters per token for Qwen3-30B-A3B. It still needs memory for all 30B.

## 3.6 Dense or MoE: the decision table

| Situation | Choose | Why |
|---|---|---|
| Calling an API at any scale | Whatever wins your eval per dollar, often MoE | The provider absorbs the serving complexity |
| Self-hosting with modest, spiky traffic | Dense (or a small MoE) | Can't fill MoE batches, and memory for all experts is wasted |
| Self-hosting at very high, steady volume across many nodes | Large MoE with expert parallelism | Batches are big enough to amortize experts |
| Edge or on-device, one user | Small dense, or a small MoE if memory allows | Batch 1 reads only active experts |
| You need to fine-tune often | Dense is simpler | MoE fine-tuning has router stability and memory issues |
| Long context matters most | Look at the attention design (MLA, sparse, compressed), not just MoE versus dense | KV cache size decides long-context cost |

## 3.7 Fine-tuning MoE models

Fine-tuning an MoE needs memory for all experts, even though each token trains only a few. The router can become unstable on a small, narrow dataset (a domain dataset can push most tokens to a few experts). Common practice: freeze the router, apply LoRA to attention and expert layers, keep the auxiliary balancing terms on, use a lower learning rate, and watch the expert load statistics during training. Many teams distil an MoE teacher into a dense student instead (Book 2, Chapter 6).

## 3.8 The DeepSeek case study

This comes up because DeepSeek showed that open-weight models can compete with frontier closed models at a fraction of the cost.

- **DeepSeek-V3 (December 2024).** MoE with 671B total and 37B active parameters. **MLA** to shrink the KV cache (Book 3, Chapter 2.6). Auxiliary-loss-free load balancing. **Multi-token prediction (MTP)**, an extra module trained to predict the token after next, which also works as a draft for speculative decoding: the report gives an 85 to 90% acceptance rate for the second token and about 1.8 times the tokens per second (Book 3, Chapter 6). **FP8 mixed-precision training** with fine-grained block scaling. A pipeline schedule (DualPipe) that overlaps communication with compute. 14.8T training tokens, 2.788M H800 GPU-hours. Prefill and decode served on separate GPU pools, which is PD disaggregation (Book 3, Chapter 5).
- **DeepSeek-R1 (January 2025).** Reasoning trained mainly with reinforcement learning using **GRPO** with rule-based rewards. They then distilled R1 into small dense models (1.5B to 70B, based on Qwen and Llama) by fine-tuning on about 800,000 samples generated by R1, and reported that distilling worked better for small models than running the same RL on them directly. Both techniques are covered in Book 2, Chapters 6 and 7.
- **DeepSeek-V3.2 (2025).** DeepSeek Sparse Attention: a cheap "lightning indexer" chooses which past tokens each query attends to, cutting long-context cost.
- **DeepSeek-V4 (April 2026).** V4-Pro (1.6T total, 49B active) and V4-Flash (284B, 13B active), both with 1M-token contexts. A hybrid of compressed sparse attention and heavily compressed attention brings KV cache down to about 10% of V3.2's at 1M tokens for V4-Pro ([Hugging Face](https://huggingface.co/blog/deepseekv4)).

**Why an architect cares about open-weight models:**
- **Control:** you can self-host in your own cloud or network for data residency.
- **Adaptation:** you can fine-tune, distil and serve multiple LoRA adapters.
- **Cost:** open-weight models are often the cheapest per token through third-party hosts, and you can switch hosts.
- **Speculation and caching control:** self-hosting gives you prefix caching, speculative decoding and quantization choices that APIs hide.
- **The costs:** you take on operations (GPUs, scaling, upgrades, on-call), license terms vary, safety tuning may be lighter, and closed frontier models may still lead on the hardest tasks. Decide per step of your system, with an eval.

## 3.9 Anti-patterns

- **"MoE is cheaper to run."** Cheaper per FLOP, yes. Cheaper for you only if you can fill large batches, or if someone else serves it.
- **Sizing MoE memory by active parameters.** Every expert must be in memory (or quickly loadable).
- **Assuming tokens spread evenly across experts in production.** Real traffic has hot experts, which is why DeepSeek runs redundant copies of them.
- **Fine-tuning an MoE with an unfrozen router on a tiny, narrow dataset.** It's an easy way to collapse expert usage.

---

# Chapter 4. Multi-GPU parallelism: DP, TP, PP, EP, SP and CP

> **Analogy: one banquet, many kitchens.** A banquet too big for one kitchen can be split four ways.
> **Data parallel (DP):** open identical kitchens; each cooks for different guests (copies of the model, different requests). Simple, scales throughput, needs a full set of ingredients per kitchen.
> **Tensor parallel (TP):** several chefs work *on the same dish at one counter*, each chopping part of the ingredients and handing pieces across constantly. Fast, but they must stand shoulder to shoulder (NVLink).
> **Pipeline parallel (PP):** an assembly line, one station per stage. One dish takes just as long, but many dishes flow through.
> **Expert parallel (EP):** specialist stations (sushi bar, grill) with orders routed between them.
> Real systems combine all four, matched to the building's layout (which corridors are fast).

## 4.1 Intuition: the two walls

A model gets split across GPUs for two reasons. The **memory wall**: a 70B model in BF16 (141 GB) doesn't fit on one 80 GB GPU. The **latency wall**: even if it fits, one GPU's bandwidth limits tokens per second, and splitting the weights across GPUs lets each GPU read only its share. Every parallelism scheme splits something different and pays a different communication cost.

| Scheme | What is split | Communication | Use it for |
|---|---|---|---|
| **DP** (data parallel) | Requests (inference) or batches (training); each GPU holds a full replica | None in inference; gradient all-reduce in training | Throughput |
| **TP** (tensor parallel) | Each weight matrix, across GPUs | Two all-reduces per layer, on the critical path | Fitting a model and cutting per-token latency, inside one NVLink node |
| **PP** (pipeline parallel) | Layers into stages | Activations sent between stages | Fitting very large models across nodes |
| **EP** (expert parallel) | MoE experts | All-to-all per MoE layer | MoE models |
| **SP** (sequence parallel) | Activations along the sequence inside TP regions | Reduce-scatter and all-gather instead of all-reduce | Saving activation memory with TP |
| **CP** (context parallel, ring attention) | The sequence itself, for attention | K and V blocks passed around a ring | Very long prompts in prefill and training |

## 4.2 Tensor parallelism: the math

Take the FFN, `Y = X·A` then `Z = Y·B`, on `p` GPUs.

- **Column-parallel first matrix:** split `A` by columns, `A = [A_1 … A_p]`. GPU `i` computes `Y_i = X·A_i`. No communication: every GPU has all of `X`.
- **Row-parallel second matrix:** split `B` by rows to match. GPU `i` computes `Z_i = Y_i·B_i`, a partial sum. The true output is `Z = Σ Z_i`, which needs one **all-reduce**.

Attention works the same way: heads split column-wise across GPUs, then the output projection is row-parallel with one all-reduce. So TP needs **two all-reduces per layer** in the forward pass.

**All-reduce cost** (ring algorithm, message of `M` bytes, `p` GPUs, link bandwidth `BW`, per-hop latency `λ`):

```
data each GPU sends ≈ 2 · (p − 1) / p · M
time ≈ 2 · (p − 1) / p · M / BW  +  2 · (p − 1) · λ
```

**Worked example: Llama 3 70B decode with TP = 4, batch 64, BF16.**

```
message per all-reduce M = batch × d × 2 bytes = 64 × 8,192 × 2 ≈ 1 MiB
all-reduces per step     = 2 per layer × 80 layers = 160

inside a node (NVLink, ~450 GB/s each way, λ ≈ 2–3 µs):
   bandwidth part 1.5 × 1 MiB / 450 GB/s ≈ 3.5 µs, latency part 6 × ~2.5 µs ≈ 15 µs → ~20 µs each
   160 × ~20 µs ≈ 3 ms per step

compute-and-memory part of the step: 141 GB of weights / (4 GPUs × 3.35 TB/s × 70%) ≈ 15 ms (+ KV)
→ TP overhead ≈ 20% inside a node

across nodes (50 GB/s, λ ≈ 10 µs):
   1.5 × 1 MiB / 50 GB/s ≈ 31 µs + 6 × 10 µs = ~90 µs each
   160 × ~90 µs ≈ 14 ms per step → nearly doubles the step
```

These are rough estimates with stated assumptions, but the conclusion is standard: **keep TP inside one NVLink domain** (usually 8 GPUs), and at small batch sizes the per-hop latency, not the bandwidth, dominates.

## 4.3 Pipeline parallelism: bubbles

Split `L` layers into `p` stages, one per GPU or node. A single input must pass through every stage in order, so for one sequence PP doesn't reduce latency. Throughput comes from keeping several micro-batches in flight.

In training with `m` micro-batches per step, the pipeline fills and drains, leaving idle "bubbles":

```
bubble fraction = (p − 1) / (m + p − 1)
p = 4 stages, m = 16 micro-batches:  3 / 19 ≈ 16% idle
p = 4, m = 64:                       3 / 67 ≈ 4.5% idle
```

**1F1B scheduling** (one forward, one backward, alternating once the pipeline is full) doesn't shrink the bubble, but it caps how many micro-batches' activations each stage holds, which saves memory. Interleaved schedules and DeepSeek's DualPipe shrink the bubble further by overlapping forward and backward chunks with communication.

In **inference**, PP is used when a model doesn't fit in one node: the activation sent between stages is small (`batch × d × 2` bytes, about 1 MiB for the example above), so cross-node links are fine, unlike TP.

## 4.4 Expert parallelism: the all-to-all

With EP, each GPU holds a subset of experts. In each MoE layer, every token's hidden vector is sent to the GPUs holding its chosen experts (**dispatch**), processed, and sent back (**combine**). Both steps are all-to-all.

```
bytes per token per MoE layer ≈ k · d · (bytes_dispatch + bytes_combine)

DeepSeek-V3: 8 × 7,168 × (1 byte FP8 + 2 bytes BF16) ≈ 172 KB
× 58 MoE layers ≈ 10 MB per token          (an upper bound: tokens routed to local experts don't cross the network)
```

At thousands of tokens per step, that's tens of GB per step across the cluster, which is why DeepSeek limits each token to 4 nodes, sends FP8 activations, uses direct point-to-point InfiniBand transfers in decode, and overlaps two micro-batches so communication hides behind compute.

## 4.5 Data parallelism, ZeRO and FSDP

In inference, DP just means more replicas behind a load balancer: throughput scales, latency per request doesn't change.

In training, plain DP keeps a full copy of everything on every GPU. With mixed-precision Adam that's about 16 bytes per parameter (Book 2, Chapter 5). **ZeRO** (and PyTorch's **FSDP**) shard those states across the `p` data-parallel GPUs:

```
per-GPU memory (N parameters, 16 bytes/param total)
ZeRO-1 (shard optimizer states):          4N + 12N / p
ZeRO-2 (also shard gradients):            2N + 14N / p
ZeRO-3 / FSDP (also shard the weights):   16N / p        (weights gathered just in time per layer)

70B on 64 GPUs with ZeRO-3: 16 × 70e9 / 64 = 17.5 GB per GPU, plus activations
```

## 4.6 Sequence and context parallelism

- **Sequence parallelism (Megatron-style):** inside TP regions, LayerNorm and dropout activations would otherwise be replicated on every TP rank. SP splits them along the sequence, replacing each all-reduce with a reduce-scatter plus an all-gather (the same total traffic), and cuts activation memory.
- **Context parallelism (ring attention):** for very long sequences, split the sequence across GPUs. Each GPU computes attention for its query block while K and V blocks rotate around a ring. Used for long-context training and for prefilling very long prompts.

## 4.7 DP attention: why MLA models are served differently

With MLA, the KV cache is one compressed latent per token shared by all heads. Under tensor parallelism, every TP rank would need the full latent, so the cache would be duplicated `p` times. Serving engines such as SGLang therefore use **data parallelism for attention** (each rank holds different requests and their caches) and **expert parallelism for the MoE layers**. DeepSeek's own decode setup is attention with small TP (4) and 80-way DP, and MoE with 320-way EP.

## 4.8 Choosing parallelism for inference

| Situation | Typical layout |
|---|---|
| Model fits on one GPU | DP only: one replica per GPU |
| Model needs 2 to 8 GPUs, latency matters | TP inside one node |
| Model bigger than one node | TP inside nodes, PP across nodes |
| Large MoE | EP for experts, DP (or small TP) for attention, across many nodes |
| Very long prompts | Add CP for prefill |
| 8 GPUs, a 70B model, mixed traffic | Compare TP8 (lowest latency, most communication) against two TP4 replicas (more throughput, slightly slower per token) by measuring goodput |

## 4.9 Anti-patterns

- **TP across nodes over InfiniBand.** Two all-reduces per layer on the critical path, at 50 GB/s and microsecond-scale latency, can double each decode step.
- **Expecting PP to cut latency.** It adds capacity, not speed, for a single sequence.
- **Replicating MLA caches across TP ranks.** Use DP attention.
- **Choosing TP8 by default.** For throughput-oriented serving, several smaller replicas often give more goodput.

---

# Chapter 5. The hardware landscape in 2026 and how to read a spec sheet

## 5.1 Why this matters to an architect

Every number in Books 3 and 4 (decode speed, KV capacity, cost per token) comes from a spec sheet and a price list. Hardware changes every year, so what lasts is the **method**: read six numbers off any datasheet, turn them into four derived numbers, and you can compare a 2023 GPU, a 2026 GPU, a TPU and a wafer-scale chip on equal footing.

## 5.2 The NVIDIA ladder (dense figures; checked 28 November 2026)

| GPU (year) | Memory | Bandwidth | Compute (dense) | Scale-up link | Notes |
|---|---|---|---|---|---|
| A100 (2020) | 80 GB HBM2e | 2.0 TB/s | 312 TFLOPS BF16 | NVLink 3: 600 GB/s | Still widely rented for small models |
| H100 SXM (2022) | 80 GB HBM3 | 3.35 TB/s | 989 BF16, 1,979 FP8 TFLOPS | NVLink 4: 900 GB/s | 2023–2025 workhorse; FP8 Transformer Engine |
| H200 (2024) | 141 GB HBM3e | 4.8 TB/s | same as H100 | NVLink 4 | More capacity and bandwidth, same compute |
| B200 (2025) | 192 GB HBM3e (about 180 usable) | 8 TB/s | about 2.25 PFLOPS BF16, 4.5 FP8, 9–10 FP4 | NVLink 5: 1.8 TB/s | Native FP4; dual-die |
| B300 "Blackwell Ultra" (shipped Jan 2026) | 288 GB HBM3e | 8 TB/s | 15 PFLOPS dense FP4 (1.5× B200) | NVLink 5 | Memory-heavy variant for large models, long context, reasoning |
| GB200 / GB300 NVL72 rack | 72 GPUs in **one NVLink domain** | about 130 TB/s aggregate NVLink | | | Makes 72-way tensor and expert parallelism practical |
| **Rubin** (in full production from June 2026; first cloud capacity from H2 2026) | 288 GB HBM4 | **up to 22 TB/s** | about 50 PFLOPS NVFP4 inference, about 35 training | NVLink 6 (about 2× NVLink 5) | 336B transistors; Vera CPU; NVL72 racks of 72 GPUs (3,600 PFLOPS NVFP4 inference per rack; earlier branded NVL144) |

Sources: [Spheron on B300](https://www.spheron.network/blog/nvidia-b300-blackwell-ultra-guide/), [NVIDIA on Rubin](https://developer.nvidia.com/blog/inside-nvidia-rubin-gpu-architecture-powering-the-era-of-agentic-ai/), [TechPowerUp on Rubin](https://www.techpowerup.com/350947/nvidia-details-the-rubin-architecture-die-annotation-vera-cpu-hbm4-and-disaggregated-inference), [IntuitionLabs spec guide](https://intuitionlabs.ai/articles/nvidia-data-center-gpu-specs). FP4 figures vary by SKU and power setting, so treat them as ranges.

**What the trend tells you.** Peak compute grew about 160× from A100 BF16 (312 TFLOPS) to Rubin NVFP4 (50 PFLOPS), and about 7× from A100 to B200 at the *same* BF16 precision, while memory bandwidth grew about 11× (2.0 → 22 TB/s). **Compute has outrun bandwidth** (the "memory wall"), so the ridge point keeps climbing and **decode stays memory-bound** on every generation. That's why KV-cache compression, quantisation and speculation matter more each year, not less.

## 5.3 AMD

| GPU | Memory | Bandwidth | Compute | Notes |
|---|---|---|---|---|
| MI300X (2023) | 192 GB HBM3 | 5.3 TB/s | about 1.3 PFLOPS BF16 | Large memory made it attractive for big models |
| **MI355X** (June 2025) | 288 GB HBM3E | 8 TB/s | FP4 and FP6 support (MXFP4); 1,400 W board power | CDNA 4; strong inference results in MLPerf |
| **MI400** (2026, announced) | 432 GB HBM4 | 19.6 TB/s | up to 40 PFLOPS FP4 / 20 FP8 (AMD's claim) | Rack-scale "Helios" systems |

vLLM supports AMD GPUs and has published AMD-specific disaggregated-serving results (a single 8-GPU MI300X node reached about 2.5× higher goodput with prefill/decode disaggregation than collocated serving, per the vLLM blog). AMD's draw is memory capacity per dollar and price competition. Its cost is a younger software stack (ROCm), so **verify that your engine, kernels and quantisation formats are supported before committing**.

## 5.4 Google TPUs

**Ironwood (TPU7x, seventh generation):** per chip about **4,614 TFLOPS FP8 (2,307 BF16), 192 GB HBM3E and about 7.3–7.4 TB/s**; a **pod of 9,216 chips** gives about 42.5 EFLOPS FP8 and 1.77 PB of shared HBM ([Google Cloud docs](https://docs.cloud.google.com/tpu/docs/tpu7x), [TechRadar](https://www.techradar.com/pro/googles-most-powerful-supercomputer-ever-has-a-combined-memory-of-1-77pb-apparently-a-new-world-record-for-shared-memory-multi-cpu-setups)). TPUs use a **3D-torus interconnect** with optical circuit switching, programmed through **JAX and XLA** rather than CUDA. Their strengths are very large, well-networked pods and cost efficiency for Google-scale workloads. Their friction is a different software ecosystem (though vLLM and others support TPUs).

## 5.5 SRAM-first chips: Cerebras and Groq

> **Analogy: a restaurant with no fridge, only a giant cutting board.** If the ingredients fit on the cutting board itself, nobody walks to the fridge.

Decode is limited by how fast weights can be read. GPUs keep weights in HBM (off-chip, TB/s). **Wafer-scale and SRAM chips keep them on the silicon:**

- **Cerebras WSE-3:** a wafer-sized chip with 44 GB of on-wafer SRAM and about 21 PB/s of aggregate memory bandwidth (thousands of times an H100's HBM bandwidth).
- **Groq LPU:** about 230 MB of SRAM per chip with up to 80 TB/s on-die bandwidth. A model is spread across many chips.

Results reported by Artificial Analysis and vendors: roughly **3,000 tokens per second for gpt-oss-120B on Cerebras versus roughly 490 on Groq**, and GPU serving typically in the low hundreds per user ([Cerebras](https://www.cerebras.ai/blog/cerebras-cs-3-vs-groq-lpu)). OpenAI's "ultrafast" mode runs at around 750 tokens per second on Cerebras silicon, and 2026 reporting describes NVIDIA pairing Rubin with a Groq-derived SRAM decode platform ("LPX") in heterogeneous racks.

**The trade-offs:** blistering per-user speed, ideal for agent loops and interactive coding; but **SRAM capacity is tiny per chip**, so large models need many chips, the economics depend on keeping them busy, and the flexibility (new architectures, huge MoE models, long contexts) is lower than on GPUs. This is the "specialised decode hardware" half of the same PD idea: **put prefill on compute-rich GPUs and decode on bandwidth-rich silicon** (Book 3, Chapter 5).

## 5.6 Reading any spec sheet: six numbers, four derived

**Six numbers to find:**

1. **Memory capacity** (GB). 2. **Memory bandwidth** (TB/s). 3. **Peak FLOPS per precision, dense** (ignore sparse unless you use it). 4. **Scale-up interconnect** (bandwidth per GPU *and the size of the domain*: 8, 72, 144 chips). 5. **Power** (W per chip, kW per rack, cooling). 6. **Software ecosystem and supported formats** (kernels, engines, FP8/FP4).

**Four derived numbers:**

```
ridge point         = peak FLOPS / bandwidth                    (FLOPs per byte; batch needed ≈ ridge × bytes_per_weight / 2)
decode ceiling      = bandwidth / bytes read per token          (≈ bandwidth / weight bytes at small context)
KV capacity         = (memory − weights − workspace) / KV bytes per token
tokens/s per dollar = (decode ceiling at your batch) / price per hour × 3600
```

**Worked example: serve Llama 3 70B in FP8 (70 GB of weights).**

| Hardware | Weights fit? | KV room | Batch-1 decode ceiling | Notes |
|---|---|---|---|---|
| 2× H100 (TP2, 160 GB) | yes | about 80 GB | `6.7 TB/s / 70 GB ≈ 96 tok/s` | Needs TP communication |
| 1× B200 (192 GB) | yes, one GPU | about 110 GB usable | `8 / 0.070 ≈ 114 tok/s` | No tensor-parallel overhead |
| 1× B300 (288 GB) | yes | about 210 GB | about 114 tok/s | 2× the KV capacity of a B200 for long contexts |
| 1× Rubin (288 GB, 22 TB/s) | yes | about 210 GB | `22 / 0.070 ≈ 314 tok/s` | About 3× B200 per user |

**Batch-compute crossover on B200.** Ridge point in FP8: `4.5e15 / 8e12 ≈ 560` FLOPs/byte, so batch to compute-bound ≈ `560 × 1 / 2 ≈ 280`. In FP4: `1.0e16 / 8e12 = 1,250` and `1,250 × 0.5 / 2 ≈ 310`. Notice the batch needed to saturate compute stays around **280–310 tokens in every precision** on B200, because compute doubles each time bytes per weight halve. Lower precision *speeds up* decode (fewer bytes) but doesn't change how big a batch you need to use the compute.

## 5.7 Scale-up versus scale-out: why the NVLink domain size matters

| Link | Bandwidth per GPU | Domain |
|---|---|---|
| NVLink 4 (H100) | 900 GB/s | 8 GPUs (HGX node) |
| NVLink 5 (B200) | 1.8 TB/s | 8 GPUs, or **72 in NVL72 racks** |
| NVLink 6 (Rubin) | about 3.6 TB/s | 72 Rubin GPUs per rack (NVL72, earlier branded NVL144) |
| InfiniBand / RoCE (400 Gb/s NIC) | 50 GB/s | Between racks and nodes |
| PCIe Gen5 x16 | about 64 GB/s each way | GPU to CPU |

NVLink 5 is **36× faster than a 400 Gb/s network link** (1,800 / 50). **Anything that needs frequent, large exchanges (tensor parallelism, expert-parallel all-to-all) wants to live inside one NVLink domain.** A 72-GPU NVLink domain turns DeepSeek-style expert parallelism and wide tensor parallelism from "cross-node and slow" into "one big machine", which is a large part of why rack-scale systems exist.

## 5.8 The collective operations cheat-sheet

For `p` GPUs and a per-GPU message of `M` bytes (ring algorithms):

| Collective | What it does | Data each GPU sends | Used for |
|---|---|---|---|
| **All-reduce** | Sum across GPUs, everyone gets the result | `2(p−1)/p · M` | Tensor parallelism; DP gradient sync (without sharding) |
| **Reduce-scatter** | Sum, each GPU keeps a shard | `(p−1)/p · M` | ZeRO/FSDP gradients; sequence parallelism |
| **All-gather** | Everyone collects all shards | `(p−1)/p · M` | ZeRO/FSDP parameters; sequence parallelism |
| **All-to-all** | Every GPU sends a distinct slice to every other | `(p−1)/p · M` | MoE expert dispatch and combine |
| **Broadcast** | One GPU sends to all | `M` (tree-pipelined) | Weight sync in RL; initial parameters |
| **Point-to-point** | One GPU to one GPU | `M` | Pipeline-parallel activations; KV transfer in PD |

Note `all-reduce = reduce-scatter + all-gather`. **Small messages are latency-bound** (decode steps move only a few MiB, so per-hop latency dominates), **large messages are bandwidth-bound** (training gradients).

## 5.9 Number formats at the hardware level

| Format | Bits | Tensor-core throughput vs BF16 | Where used |
|---|---|---|---|
| FP32 / TF32 | 32 / 19 | 0.5× / ~1× | Master weights, some accumulations |
| BF16 / FP16 | 16 | 1× | Default training and serving |
| FP8 (E4M3 / E5M2) | 8 | 2× | Hopper onwards: training (DeepSeek-V3) and serving |
| FP6 / FP4 (E2M1: MXFP4, NVFP4) | 6 / 4 (+ block scales) | 4× at FP4 on Blackwell | Blackwell and later: serving; NVFP4 pretraining recipes (Book 2, Chapter 2.5) |
| INT8 / INT4 | 8 / 4 | 2× / 4× | Quantised inference (weight-only mostly) |

Each halving of bits roughly doubles tensor-core throughput **and** halves the bytes moved, so low precision wins twice.

## 5.10 Power, cooling and "tokens per watt"

H100 draws about 700 W, B200 about 1,000–1,200 W, MI355X about 1,400 W, and a GB200 NVL72 rack is on the order of 120 kW and **liquid-cooled**. Power and cooling, not chips, now limit many data centres, so vendors increasingly market **tokens per second per watt** and **tokens per rack**. For an architect, it matters because (1) cloud prices include power, (2) new generations are only available where liquid cooling exists, and (3) efficiency per token keeps dropping, which is why last year's price per token is a poor guide to next year's.

## 5.11 Anti-patterns

- Comparing GPUs by headline PFLOPS (often sparse FP4) when your workload is bandwidth-bound decode in FP8.
- Assuming a bigger NVLink domain helps you when your model fits on one GPU.
- Buying capacity on a spec sheet without checking that your inference engine supports the new format or architecture on that hardware.
- Ignoring price per hour: at October 2026 neocloud rates, bandwidth per dollar was roughly flat from H100 to B300, with H200 and B200 slightly ahead (Book 5, Chapter 9.2).

---

# Chapter 6. Profiling and performance debugging

## 6.1 The method

> **Model first, measure second, then diagnose.** Before you run a profiler, compute what the hardware *should* achieve (the roofline bound, the decode ceiling, tokens per second from FLOPs). A measurement is only meaningful against that bound.

```
1. COMPUTE the bound               (e.g. 8B BF16 on H100: 16 GB / 3.35 TB/s = 4.8 ms per token)
2. MEASURE the real number         (tokens/s, step time, MFU or MBU)
3. COMPARE: what fraction of the bound are we at?   (MBU = achieved bandwidth / peak)
4. DIAGNOSE the gap with a profiler (CPU gaps? communication? small kernels? memory-bound ops?)
5. FIX one thing, re-measure, repeat
```

## 6.2 The toolbox

| Tool | Shows | Use it when |
|---|---|---|
| `nvidia-smi` | Memory, clocks, power, "utilisation" | Quick health check. **Utilisation is misleading** (it only says a kernel ran) |
| **DCGM** (exporter) | SM activity, tensor-core activity, memory-bandwidth utilisation, ECC and XID errors | Fleet monitoring (Book 5, Chapter 9) |
| **Nsight Systems** | A timeline of CPU threads, CUDA kernels, memory copies and NCCL calls | Finding gaps, launch overhead, exposed communication |
| **Nsight Compute** | Per-kernel roofline, achieved bandwidth, occupancy, stall reasons | Optimising one kernel |
| **PyTorch profiler** | Operator-level timings, memory, traces | Model-level hotspots |
| `torch.cuda.memory_summary()` | Allocated, reserved, fragmentation | Debugging OOM |
| Engine benchmarks (vLLM, SGLang, GuideLLM) | TTFT, TPOT, goodput under load | Serving capacity (Book 5, Chapter 4.9) |
| `py-spy` | Python CPU stacks | Finding CPU-bound hot paths |

## 6.3 Reading a timeline

```
GPU kernels:  ▇▇ ▇ ▇▇  ▇  ▇▇ ▇  ▇▇   ← lots of gaps: CPU can't launch fast enough (launch-bound)
NCCL bars:    ━━━━━━━━━━━━━━━━━      ← long all-reduce not overlapped with compute (communication-bound)
One huge kernel, memory throughput near peak   ← memory-bound, working as designed
Small kernels with low occupancy               ← launch- or latency-bound; fuse them
One GPU finishing late every step             ← straggler (thermal, bad link, data skew)
```

## 6.4 Symptoms and likely causes

| Symptom | Likely cause | Fixes |
|---|---|---|
| Decode tokens/s far below `bandwidth / bytes` | CPU launch overhead; no CUDA graphs; Python in the hot loop; small batch | CUDA graphs; `torch.compile`; fused kernels; larger batch; check engine flags |
| Low MFU in training | Exposed communication; pipeline bubbles; data loader stalls; small micro-batches | Overlap comms; more micro-batches; faster loader; bigger tensors; check topology |
| Prefill slower than FLOPs predict | Attention not using FlashAttention; poor kernels; low precision unused | Enable fused attention; FP8; chunking |
| Latency spikes (p99) | Prefill interference; KV preemption; GC pauses; noisy neighbour | Chunked prefill; PD; more KV memory; isolate |
| OOM during serving | KV cache sized for the wrong context length; fragmentation | Lower `max-model-len` or batch; quantise KV; paged attention; more GPUs |
| One slow node | Thermal throttling; ECC errors; bad NIC | Cordon and replace; monitor DCGM |
| GPU "100% utilised" but slow | Memory-bound kernels, tiny kernels | Look at memory-bandwidth utilisation, not utilisation |

## 6.5 Techniques worth being able to name

- **Kernel fusion:** combine operations (norm, activation, quantise) so data makes one trip through memory.
- **Tiling:** split a matrix multiply into blocks that fit in SRAM, reusing data (the reason GEMM is compute-bound).
- **FlashAttention and FlashDecoding:** exact attention without the `S × S` matrix; split-KV for long-context decode (Book 3, Chapter 3.9).
- **CUDA graphs:** record a step's kernel launches once, replay with almost no CPU cost.
- **`torch.compile` and Triton:** automatic fusion and hand-written GPU kernels in Python; **CUTLASS** for tuned matrix kernels.
- **Overlap communication and compute:** start the next all-reduce while computing the next layer.
- **Persistent and "mega" kernels:** fuse entire layers (for example Cursor's open-source MoE megakernel for NVL72 racks, and its MXFP8/NVFP4 training kernels).
- **Quantised kernels:** FP8/FP4 matmuls; Marlin-style fused dequantisation for 4-bit weights.

## 6.6 Benchmarking hygiene

- **Warm up** (the first iterations compile kernels and fill caches). **Run to steady state.**
- **Use realistic inputs:** real length distributions and shared-prefix ratios, not random tokens.
- **Report percentiles** (p50, p95, p99), not means; run at least three times and report spread.
- **Control the environment:** pinned clocks, no other jobs, cooled hardware (thermal throttling lies).
- **Compare to the bound.** "We get 140 tokens/s" means little. "We get 140 of a 209 ceiling (67% MBU)" tells you how much headroom remains.
- **Change one variable at a time.**

## 6.7 Worked debugging example

*"Our 8B BF16 model on an H100 generates 90 tokens/s for a single user. Why?"*

1. **Bound:** `3.35 TB/s / 16.06 GB = 209 tok/s`. Healthy single-stream engines reach 60–75% of that: 125–155 tok/s. 90 is 43%.
2. **Hypotheses, cheapest first:** (a) CUDA graphs disabled or an eager-mode engine; (b) the model runs in FP32 or a slower dtype by mistake (32 GB read per token, bound drops to 104 tok/s); (c) Python or tokenizer overhead per step; (d) a long context making KV reads significant; (e) speculative decoding or logits processors adding work; (f) GPU clocks throttled.
3. **Measure:** check `dtype` and memory use (is it 32 GB?), profile one step in Nsight Systems (gaps between kernels?), check `nvidia-smi -q -d PERFORMANCE` for throttle reasons.
4. **Likely finding:** gaps between kernels, so launch-bound. Enable CUDA graphs, use a fused sampler, remove per-token Python callbacks. Re-measure.

---

# Chapter 7. Drills and interview questions

## 7.1 Reasoning drills (do these with a pen)

**D1. Ridge point and the batch needed to be compute-bound for an H200 in BF16?**
*Answer.* `989e12 / 4.8e12 ≈ 206` FLOPs per byte, so a batch of about 206 tokens per weight read.

**D2. B200 in FP8: ridge point and batch needed?**
*Answer.* `4.5e15 / 8e12 ≈ 562`. Batch ≈ `562 × 1 byte / 2 ≈ 281`.

**D3. Batch-1 decode ceiling for an 8B BF16 model (16.06 GB) on a B300 and on a Rubin GPU?**
*Answer.* B300: `8e12 / 16.06e9 ≈ 498 tok/s`. Rubin: `22e12 / 16.06e9 ≈ 1,370 tok/s` (about 6.6× an H100's 209).

**D4. How many KV tokens fit on 8×H100 (640 GB) serving Llama 3 70B in FP8 (70 GB) with an FP8 KV cache (160 KB per token), keeping 10% free?**
*Answer.* Usable `0.9 × 640 = 576 GB`; minus weights `506 GB`; `506e9 / 160e3 ≈ 3.2M` tokens (about 790 users at 4K context).

**D5. An all-reduce of a 2 GB message across 8 GPUs. Data each GPU sends, and the time over NVLink (450 GB/s per direction) versus a 50 GB/s network link?**
*Answer.* `2 × (7/8) × 2 GB = 3.5 GB`. NVLink: `3.5 / 450 ≈ 7.8 ms`. Network: `3.5 / 50 = 70 ms`, 9× slower.

**D6. DeepSeek-V3 (256 experts, top-8). With a batch of 256 tokens, how many distinct experts does a layer touch, and how many tokens does each get?**
*Answer.* `256 × (1 − (31/32)^256) ≈ 256 × 0.9997 ≈ 256`: essentially all experts, with `256 × 8 / 256 = 8` tokens each, so every expert's weights are read to do 8 tokens of work (memory-bound).

**D7. Pipeline bubble fraction for 8 stages and 32 micro-batches?**
*Answer.* `(8 − 1) / (32 + 8 − 1) = 7/39 ≈ 17.9%`. With 128 micro-batches: `7/135 ≈ 5.2%`.

**D8. Prefill of an 8K-token prompt on an 8B model on one H100 at 50% MFU?**
*Answer.* `2 × 8e9 = 16 GFLOPs/token`; tokens/s `= 0.5 × 989e12 / 16e9 ≈ 30,900`; time `= 8,192 / 30,900 ≈ 0.27 s`.

**D9. Batch-1 decode tokens per second per dollar-hour for an 8B BF16 model on H100 ($2.82), H200 ($3.43), B200 ($5.93) and B300 ($6.71)?**
*Answer.* Ceilings: 209, 299, 498, 498 tok/s. Per $: `74, 87, 84, 74`. For a small model at batch 1, the B300 is no better value than an H100. Its advantage appears with big models, long contexts and FP4.

**D10. How much faster is NVLink 5 than a 400 Gb/s NIC?**
*Answer.* `1,800 / 50 = 36×`, which is why tensor parallelism stays inside the NVLink domain.

## 7.2 Interview questions
### From Chapter 1


**Q1.1 Why is LLM decoding memory-bound?**
Each decode step generates one token per sequence, so every weight read from HBM is used for only one multiply-add per sequence in the batch. The arithmetic intensity is about equal to the batch size, while an H100 needs about 295 FLOPs per byte to keep its compute busy. At typical batch sizes the tensor cores wait on memory, so the step time is set by bytes read (weights plus KV cache) divided by bandwidth.

**Q1.2 Why does batching make each token cheaper, and what's the catch?**
The weights are read once per step regardless of batch size, so 64 users share the cost of one weight read. Throughput rises almost linearly with batch size until either compute becomes the limit (around 300 tokens per step on an H100 in BF16) or the KV cache fills memory. The catch is that each user's step gets a bit slower as the batch grows (more KV reads per step), so per-user tokens per second fall while total throughput rises. You tune batch size against your inter-token latency target.

**Q1.3 What would you check first if a team says their inference is "slow"?**
Which phase and which metric. Slow time to first token points at queueing, long prompts, no prefix caching or prefill interference. Slow tokens per second points at memory bandwidth: model size, precision, batch size, KV size. Then I'd compute the theoretical floor (bytes per step ÷ bandwidth) and compare with what they measure. If they're far from the floor, it's a software problem (kernels, CPU overhead, no CUDA graphs). If they're near it, they need fewer bytes (quantization, smaller model, GQA) or speculation.

**Q1.4 What is the roofline model?**
A plot of attainable FLOPs per second against arithmetic intensity. Below the ridge point the limit is bandwidth × intensity, above it the limit is peak compute. It tells you whether to optimize memory traffic or compute for a given kernel.


**Q1.5 Which GPU would you pick to serve an 8B SLM: an L4, an A100 or an H100?**
It depends on load, because decode cost is set by memory bandwidth per dollar and by whether you can keep the GPU busy. An H100 gives about 3.35 TB/s and an L4 about 0.3 TB/s. At illustrative prices of $2.75 and $0.75 per hour, that's about 1,200 GB/s per dollar-hour for the H100 against 400 for the L4, so under steady high traffic the H100 is cheaper per token. The L4 has 24 GB, so an 8B model in BF16 (16 GB) leaves only about 6 GB for KV cache, which forces small batches or 4-bit weights. The L4 wins for low or spiky traffic, where you'd waste most of an H100, and for edge or per-tenant isolation. I'd model tokens per dollar at my expected utilization before choosing.

**Q1.6 "Batching amortizes the weights but not the KV cache." Explain.**
All sequences in a decode batch use the same weights, so one weight read serves the whole batch, and the weight cost per token falls as batch size grows. Each sequence attends only over its own cached keys and values, so those reads can't be shared. The attention part of decode stays memory-bound at around `2g/b` FLOPs per byte (about 8 for Llama 3's 8 query heads per KV head in BF16) no matter the batch. At long contexts the KV reads dominate, so bigger batches stop helping. That's why GQA, MLA and FP8 KV caches exist.

**Q1.7 `nvidia-smi` shows 100% GPU utilization during decode. Is the GPU saturated?**
Not necessarily. That metric is the share of time some kernel is running, not how much of the compute or bandwidth is used. A memory-bound decode kernel keeps the GPU "busy" while using a few percent of the tensor cores. I'd look at achieved memory bandwidth against the 3.35 TB/s peak (MBU), or use a profiler such as Nsight Systems or DCGM's tensor-core activity counters.

### From Chapter 2


**Q2.1 Estimate the parameters of a model with d = 4,096, 32 layers, GQA with 8 KV heads, SwiGLU d_ff = 14,336 and a 128K vocabulary.**
Attention per layer is `2d² + 2·d·1,024 ≈ 33.6M + 8.4M = 42M`. FFN is `3 × 4,096 × 14,336 ≈ 176M`. That's about 218M per layer, so 7.0B for 32 layers. Embedding and untied head add `2 × 128K × 4,096 ≈ 1.05B`, giving about 8.0B in total, which is Llama 3 8B.

**Q2.2 How many FLOPs does generating one token take on a 70B model, and why might that be the wrong number to use?**
About `2N`, so roughly 140 GFLOPs. It's the wrong number for latency in two ways. At decode, the time is set by bytes read, not FLOPs, because the GPU is memory-bound. And at long contexts the attention FLOPs (`4·S·d` per layer) add a lot: past about 53K tokens on a 70B model they exceed the weight FLOPs.

**Q2.3 DeepSeek-V3 has 671B parameters but trained for about $5.6M. How is that possible?**
Two things. Compute per token follows active parameters, and V3 is an MoE that activates 37B per token, so `6 × 37B × 14.8T ≈ 3.3e24` FLOPs. They also trained in FP8, which roughly doubles throughput per GPU. At about 330 effective TFLOPS per GPU, that's 2.8M GPU-hours, which at $2 per hour is about $5.6M. That figure is the final training run only. It excludes research, ablations, data work and staff, so it isn't the cost of building the model.

**Q2.4 Why are modern small models trained on far more tokens than Chinchilla recommends?**
Chinchilla minimizes training compute for a given quality. Products care about total cost, which includes serving. A smaller model that has seen more data costs more to train per unit of quality but much less to serve on every request for years. When inference volume is large, over-training a small model is the cheaper choice overall.

### From Chapter 3


**Q3.1 MoE versus dense: explain the trade-off.**
An MoE replaces each FFN with many experts and a router that sends each token to a few. Compute per token follows the active parameters, so DeepSeek-V3 with 37B active out of 671B costs about the FLOPs of a 37B dense model while holding the knowledge capacity of a much larger one. The costs: memory for all 671B parameters, all-to-all communication between GPUs, load balancing during training and serving, and the need for very large batches. At moderate batch sizes most experts are read every step but each sees only a few tokens, so an MoE reads many more bytes per token than a dense model with the same active size. MoE is great for providers with huge traffic and for API customers. Dense is simpler for small-scale self-hosting and fine-tuning.

**Q3.2 Why does DeepSeek need 320 GPUs to decode V3 efficiently?**
Each token uses 8 of 256 routed experts per layer, so a batch of `B` tokens gives each expert about `B/32` tokens. To give every expert enough tokens to amortize reading its weights, the global batch must be thousands of tokens. Spreading one expert per GPU across 320 GPUs (expert parallelism) lets each GPU read one small expert per layer while a large global batch keeps them all fed. Attention runs with small tensor parallelism and wide data parallelism.

**Q3.3 What is expert collapse and how do you prevent it?**
A feedback loop where the router favours a few experts, which get more training and become even more favoured, leaving the rest unused. Prevention: an auxiliary load-balancing loss (`α · E · Σ f_i · P_i`), router z-loss for stability, capacity limits, or DeepSeek's bias-based balancing that adjusts per-expert selection biases after each step without adding a competing gradient.

**Q3.4 Would you self-host DeepSeek-V3 for our product?**
Only at very high, steady volume. FP8 weights alone are about 671 GB, so at least a full node of H200s per replica, and efficient decode needs a large global batch and expert parallelism across many GPUs. Below that scale I'd use it through an API or a third-party host and compare cost per successful task against closed models and smaller open models on our own eval. If data can't leave our network, I'd look first at a smaller open model or a small MoE that fits one node.

**Q3.5 What did DeepSeek do differently to train so cheaply?**
MoE with 37B active parameters, so FLOPs per token are low. FP8 training with fine-grained scaling. A pipeline schedule that hides communication behind compute. Load balancing without an auxiliary loss. Node-limited routing to cap cross-node traffic. MLA to cut memory. And a lot of systems engineering. The headline cost covers only the final run.

### From Chapter 4


**Q4.1 Why does tensor parallelism need NVLink?**
It splits each layer's matrices across GPUs, and every layer needs two all-reduces of the activations before the next layer can start. With 80 layers that's 160 synchronizations per decode step, each on the critical path. Over NVLink each costs microseconds. Over a 50 GB/s network with higher latency, the communication can match or exceed the compute time. So TP stays inside a node, and you use pipeline or expert parallelism across nodes.

**Q4.2 What's the pipeline bubble and how do you reduce it?**
The idle time while the pipeline fills and drains: `(p − 1) / (m + p − 1)` of the step for `p` stages and `m` micro-batches. More micro-batches shrink it. Interleaved schedules (each GPU holds several non-contiguous stages) and schedules that overlap forward, backward and communication (DeepSeek's DualPipe) shrink it further. 1F1B mainly saves activation memory.

**Q4.3 You have 8 H100s and a 70B model. One TP8 instance or two TP4 instances?**
TP8 gives the lowest per-token latency, because each GPU reads only an eighth of the weights, but it doubles the number of GPUs in every all-reduce and leaves less parallel capacity. Two TP4 replicas each hold the model in 4 GPUs (141 GB in BF16 across 320 GB, leaving room for KV), give more aggregate throughput and isolate failures, at slightly slower tokens per second per user. With a strict TPOT SLO I'd test TP8. For throughput and goodput I'd usually pick two TP4 replicas, ideally with FP8 weights to free memory for KV. I'd decide by measuring goodput at our real traffic.

**Q4.4 What memory does ZeRO-3 save?**
All of it scales down with the number of GPUs: weights, gradients and optimizer states are sharded, about `16N / p` bytes per GPU, with weights gathered layer by layer when needed. The cost is extra communication (an all-gather per layer in forward and backward, plus a reduce-scatter of gradients).



# Book 0. Foundations: From Neuron to Transformer

*Part of the series "LLM Systems Engineering". Read this first if any word in Books 1 to 7 ever felt like magic. Read it last if you want a clean recap.*

You do not need a maths degree for this book. You need to be willing to follow small numbers with a pen. Every idea appears three ways: a picture in words (an analogy), the formula, and a tiny worked example where you can check the arithmetic yourself. By the end you will know how a language model is built, trained and run, and you will have the vocabulary and the napkin maths to follow the rest of the series.

**Contents**

1. The map: what "LLM systems" is, and who does what
2. Numbers that learn: neurons, loss, gradients, backprop and Adam
3. Language as numbers: tokens, embeddings, probabilities, loss
4. Attention and the transformer, built from scratch
5. How a model is made: the training pipeline, scaling laws and reasoning models
6. How a model talks: sampling and the generation loop
7. The zoo: architecture variants and what each changes for systems
8. Napkin maths: the numbers worth memorising
9. Exercises with answers and a self-test

---

# Chapter 1. The map: what "LLM systems" is, and who does what

## 1.1 Three jobs that sound alike

| Name | What it means | Typical question it answers |
|---|---|---|
| **ML research / modelling** | Inventing architectures, training recipes, datasets | Which design makes the model smarter per FLOP? |
| **MLSys** (machine learning systems) | Making models train and run fast and cheap on real hardware | How do I serve a 70B model at 25 ms per token? |
| **MLOps** | The engineering practice that gets models from a notebook to production and keeps them healthy | How do we version, deploy, monitor and roll back a model? |
| **LLMOps** | MLOps adapted to LLMs: prompts, evals, tracing, guardrails, token costs, GPU fleets | How do we ship a prompt change safely and know if quality dropped? |
| **AI engineering / architecture** | Building products on top of models | Which model runs which step, and what does it cost per task? |

An **AI architect** has to speak all of them, because a product decision ("use an SLM for this step") depends on a serving fact ("a 7B model decodes at about 140 tokens per second on one GPU") which depends on a hardware fact ("decode is limited by memory bandwidth"). That chain is the spine of this series.

## 1.2 The lifecycle of a model, end to end

```
 DATA ──► PRETRAIN ──► POST-TRAIN ──► EVALUATE ──► PACKAGE ──► SERVE ──► OBSERVE ──► (improve) ─┐
 web,     learn to       SFT, DPO,      benchmarks    quantize,   engine,    traces,    logs →     │
 code,    predict the    RL (GRPO),     + your own    container,  GPUs,      cost,      new data   │
 books    next token     distillation   task evals    registry    routing    quality               │
   ▲                                                                                              │
   └──────────────────────────────────────────────────────────────────────────────────────────────┘
        Book 0, 2                          Book 2, 6          Book 5          Books 1, 3, 4, 5        Book 5, 6
```

> **Analogy: the restaurant.** Training is the culinary school and the recipe development: slow, expensive, done once in a while. Serving is the restaurant itself: it runs every night, and every plate costs money. MLOps is the health inspector, the supply chain and the manager's dashboard. Most of the lifetime cost of a popular model is in the restaurant, not the school.

## 1.3 The stack, layer by layer (and which book covers it)

```
┌───────────────────────────────────────────────────────────────┐
│ Product        app builder, assistant, agent, copilot         │  Book 6
│ Orchestration  agent loop, tools, context engineering, routing│  Books 4, 6
│ Platform       gateway, eval, registry, CI/CD, observability  │  Book 5
│ Serving        vLLM / SGLang / TensorRT-LLM, KV cache, PD     │  Book 3
│ Model          transformer, MoE, attention variants           │  Books 0, 1
│ Training       pretrain, SFT, RL, distillation                │  Book 2
│ Systems        parallelism, collectives, precision            │  Books 1, 2
│ Hardware       GPU (SMs, HBM), interconnect, network          │  Book 1
└───────────────────────────────────────────────────────────────┘
```

> **Tip.** When you meet a new term, ask which layer it lives in. "KV cache" is serving. "LoRA" is training. "Router" can be orchestration (which model gets a request) or model architecture (which expert gets a token). Naming the layer prevents most confusion.

## 1.4 The three clocks

Every system decision runs on a different clock, and mixing them up is a classic architecture mistake.

- **Training clock:** days to months, millions of dollars, done rarely. A bad decision is expensive but infrequent.
- **Deployment clock:** hours to days. New model versions, prompt changes, rollouts.
- **Request clock:** milliseconds to seconds. Latency, tokens, cost per call, happening millions of times.

The question "agents or a trained SLM?" is really a question about **which clock pays**. Training is a one-time cost on the slow clock. Calling a frontier model is a cost on the request clock, every time. Book 4 does the arithmetic.

---

# Chapter 2. Numbers that learn: neurons, loss, gradients, backprop and Adam

## 2.1 A model is a big pile of adjustable numbers

A **parameter** (or **weight**) is a number the model can adjust. A model "knows" things only through the values of its parameters. A 7B model has seven billion of them. Storing one takes 2 bytes in BF16, so the model is about 14 GB of numbers, and **running** the model means doing arithmetic with those numbers.

> **Analogy: a mixing desk.** Imagine a studio mixing desk with seven billion knobs. Training is the process of nudging every knob a tiny amount, billions of times, until the music (the model's outputs) sounds right.

## 2.2 The smallest possible model

One input `x`, one weight `w`, prediction `ŷ = w · x`. Suppose the truth is `y = 3x`, but the model starts with `w = 0`. We have one example: `x = 2, y = 6`.

**Loss** measures how wrong we are. Use squared error: `L = (ŷ − y)²`.

**Gradient** tells us which way to move `w` to make `L` smaller. Calculus gives `dL/dw = 2 · (ŷ − y) · x`.

**Gradient descent** moves against the gradient: `w ← w − lr · dL/dw`, where `lr` is the **learning rate** (step size). Take `lr = 0.05`:

| Step | w | ŷ = w·2 | Error (ŷ − 6) | Loss | Gradient 2·err·2 | New w |
|---|---|---|---|---|---|---|
| 0 | 0.000 | 0.00 | −6.00 | 36.00 | −24.00 | 1.200 |
| 1 | 1.200 | 2.40 | −3.60 | 12.96 | −14.40 | 1.920 |
| 2 | 1.920 | 3.84 | −2.16 | 4.67 | −8.64 | 2.352 |
| 3 | 2.352 | 4.70 | −1.30 | 1.68 | −5.18 | 2.611 |

Each step shrinks the error by the same factor, `1 − 2·lr·x² = 1 − 2(0.05)(4) = 0.6`: errors 6, 3.6, 2.16, 1.30. The weight creeps from 0 towards 3. **That is all "training" is**: repeat "predict, measure the error, nudge the weights" until the error is small.

> **Analogy: a hiker in fog.** You can't see the valley, but you can feel the slope under your feet. Step downhill, a small step at a time. The learning rate is your stride length: too long and you overshoot the valley and bounce around (try `lr = 0.3` here: the error multiplies by `1 − 2(0.3)(4) = −1.4` each step, growing and flipping sign, so it diverges). Too short and you take forever.

## 2.3 From one weight to a deep network, and backpropagation

A **neuron** computes a weighted sum of its inputs and passes it through a non-linearity: `h = f(w₁x₁ + w₂x₂ + … + b)`. A **layer** is many neurons side by side, which is a **matrix multiply**: `h = f(W·x + b)`. A **deep network** stacks layers. Without the non-linearity `f` (for example ReLU, which is `max(0, z)`), a stack of layers collapses into one big matrix multiply and can't learn anything interesting.

**Backpropagation** computes the gradient for every weight in a deep network efficiently by applying the **chain rule** backwards from the loss. A tiny example, two weights: `h = relu(w₁·x)`, `ŷ = w₂·h`, with `x = 1, w₁ = 2, w₂ = 3`, target `y = 10`.

```
Forward:   h = relu(2·1) = 2       ŷ = 3·2 = 6        L = (6 − 10)² = 16

Backward (chain rule, from the output back to the inputs):
  dL/dŷ  = 2(ŷ − y)            = 2(6 − 10)            = −8
  dL/dw₂ = dL/dŷ · h           = −8 · 2               = −16
  dL/dh  = dL/dŷ · w₂          = −8 · 3               = −24
  dL/dw₁ = dL/dh · relu′(2) · x = −24 · 1 · 1          = −24

Update with lr = 0.01:   w₂ = 3 + 0.16 = 3.16     w₁ = 2 + 0.24 = 2.24
New forward:             h = 2.24    ŷ = 3.16 · 2.24 = 7.078    L = (7.078 − 10)² = 8.54   (was 16)
```

One round of "forward, backward, update" cut the loss almost in half. Real training does this for trillions of tokens, over billions of weights, and the computation is almost entirely matrix multiplies, which is why GPUs are the right machine.

> **Trick: the 3x rule.** The backward pass costs about **twice** the forward pass (it needs gradients with respect to both the activations and the weights). So a training step is about `forward + 2 × forward = 3 × forward`. That is where "training costs `6N` FLOPs per token, inference costs `2N`" comes from (Book 1, Chapter 2).

## 2.4 Batches, epochs and why noise is fine

You don't compute the gradient on all the data at once. You take a **mini-batch** (say 4 million tokens at large scale), compute the gradient on it, and update. The batch gradient is a noisy estimate of the true one, and that's fine: it's cheap and the noise even helps escape bad spots. One pass over the whole dataset is an **epoch**. Modern LLM pretraining often sees each token about once (or a handful of times for high-quality data), because there's so much data that repeating it isn't needed.

## 2.5 Optimisers: from SGD to Adam(W)

- **SGD** (stochastic gradient descent) is the update you just did: `w ← w − lr · g`.
- **Momentum** adds a fraction of the previous step, like a ball rolling downhill, smoothing out noise.
- **Adam** keeps two running averages per weight: `m` (average gradient, the direction) and `v` (average squared gradient, how bumpy this weight's slope is). It moves each weight by `lr · m / (√v + ε)`, so weights with big, noisy gradients take smaller steps and quiet ones take larger steps. It's the default for transformers.
- **AdamW** fixes how weight decay (a gentle pull towards zero that discourages huge weights) interacts with Adam.
- **Muon** (2024 to 2026) orthogonalises the update matrix for each layer. The Moonlight paper reports about 2 times the compute efficiency of AdamW in compute-optimal training, and Kimi's K-series models use it. Later work finds the picture is more nuanced after fine-tuning (see Book 2, Chapter 2.6).

**The memory cost of Adam is the reason fine-tuning is expensive.** For every weight Adam keeps `m` and `v` (two more numbers, usually in 32-bit). Add the 32-bit master copy of the weights and the gradients and you get about 16 bytes per parameter. A 7B model needs 112 GB to train versus 14 GB to run. Book 2 uses this number constantly.

## 2.6 Learning-rate schedules, in one paragraph

You rarely use a constant learning rate. The standard recipe is **warmup** (start tiny and ramp up over the first few thousand steps, because early gradients are wild), then a long **decay** (cosine or linear) to a small value, or recently a **warmup-stable-decay (WSD)** schedule that holds the rate flat and then drops it near the end, which lets you pause and extend training easily. If a loss curve suddenly spikes to infinity, the usual suspects are a learning rate that's too high, bad data in a batch, or numerical overflow.

## 2.7 Overfitting, regularisation and evaluation splits

A model can memorise its training data instead of learning general patterns (**overfitting**). You detect it by holding out data the model never trains on (a **validation** or **test** set) and checking that the loss on it improves too. Remedies: more data, weight decay, dropout, early stopping, and, for LLMs, simply not repeating data too many times. A recurring theme in this series: **a metric is only meaningful on data the model hasn't seen** (Book 6, Chapter 6 on evaluation and contamination).

## 2.8 Tensors, dtypes and devices (the PyTorch vocabulary)

A **tensor** is a box of numbers with three properties you must always know:

- **Shape**, for example `[batch, sequence, width] = [8, 4096, 4096]`.
- **dtype**, the number format: FP32 (4 bytes), BF16 or FP16 (2 bytes), FP8 or INT8 (1 byte), 4-bit (0.5 bytes).
- **Device**: CPU memory or a particular GPU's memory.

Most bugs, and most memory problems, come from one of the three. Mixed-precision training keeps most maths in BF16 for speed and a few things (master weights, optimiser state) in FP32 for stability. BF16 has the same range as FP32 but less precision, which is why it replaced FP16 for training: no overflow headaches.

---

# Chapter 3. Language as numbers: tokens, embeddings, probabilities, loss

## 3.1 Step one: cut text into tokens

A neural network can't read letters. First, a **tokenizer** cuts text into **tokens**: pieces that are common enough to deserve their own ID. "unbelievable" might become `un`, `believ`, `able`. English averages about 4 characters or three quarters of a word per token. Code and non-English text usually need more tokens per character, which is a hidden "token tax" on cost and latency.

**Byte-pair encoding (BPE)** builds the vocabulary automatically. Start with single characters, then repeatedly merge the most frequent adjacent pair into a new token. Worked example with the classic toy corpus (word counts: `low` ×5, `lowest` ×2, `newer` ×6, `wider` ×3, each ending with an end-of-word mark `_`):

```
start:     l o w _ (5)    l o w e s t _ (2)    n e w e r _ (6)    w i d e r _ (3)

pair counts: (e,r) = 6 + 3 = 9    (r,_) = 9    (l,o) = 7    (o,w) = 7    (w,e) = 2 + 6 = 8 ...

merge 1: e + r  → "er"        (count 9)
merge 2: er + _ → "er_"       (count 9)
merge 3: l + o  → "lo"        (count 7)
merge 4: lo + w → "low"       (count 7)

now:     low _ (5)    low e s t _ (2)    n e w er_ (6)    w i d er_ (3)
```

Four merges created the tokens `er`, `er_`, `lo`, `low`. Real vocabularies do this tens of thousands of times. Modern LLMs use **byte-level BPE**, working on UTF-8 bytes so that any input can be encoded, with vocabularies of roughly 100K to 260K tokens (Llama 3: 128,256, DeepSeek-V3: 129,280, Gemma: about 256K).

> **Why vocabulary size matters for systems.** The embedding table and the output head each have `vocab × width` parameters (Book 1, Chapter 2). A 256K vocabulary with a 2,048-wide model is over half a billion parameters per table, which is why tiny models are mostly embedding. A bigger vocabulary also means fewer tokens per text, so shorter sequences, so a smaller KV cache and cheaper attention. It's a trade-off.

> **Trap: the token tax.** The same sentence can cost 1× tokens in English and 2 to 4× in some languages or in minified code. API bills and context limits are in tokens, not words. Always count with the target model's own tokenizer.

## 3.2 Step two: embeddings, a meaning-space

Each token ID looks up a row in a big table (the **embedding matrix**, shape `[vocab, width]`), returning a vector of `width` numbers (4,096 for an 8B model). Training adjusts these vectors so that tokens used in similar ways end up close together.

> **Analogy: a map of meaning.** Imagine every word is a pin on a giant map with 4,096 dimensions instead of two. "King" and "queen" are close, "banana" is far away. The model never sees letters again after this step. It only moves pins around on the map.

**Similarity** between two vectors `a` and `b` is usually the **cosine**: `cos(a,b) = (a·b) / (‖a‖·‖b‖)`, which is 1 for identical directions, 0 for unrelated, −1 for opposite. Worked example in 2D: `a = (1, 0)`, `b = (1, 1)`: `a·b = 1`, `‖a‖ = 1`, `‖b‖ = 1.414`, so cosine = 0.707, which is a 45° angle. Retrieval systems (RAG, semantic caches in Book 4) use the same maths on whole-sentence embeddings.

## 3.3 Step three: probabilities over the next token

The model's final layer produces one number per vocabulary token, a **logit**. The **softmax** function turns logits into probabilities: `p_i = e^(z_i) / Σ_j e^(z_j)`. Worked example with three candidate tokens:

```
logits z = [2.0, 1.0, 0.1]
e^z      = [7.389, 2.718, 1.105]        sum = 11.212
softmax  = [0.659, 0.242, 0.099]        (sums to 1)
```

The model "believes" the first token is 66% likely to come next. Notice that softmax preserves order and amplifies gaps: a 1.0 logit gap became a 2.7× probability gap.

## 3.4 Training signal: cross-entropy and perplexity

The training task is **next-token prediction**: given all tokens so far, predict the next one. The loss for one position is the negative log of the probability the model gave to the **correct** token:

```
loss = −ln p(correct token)

if p = 0.659:  loss = 0.417     (confident and right: small loss)
if p = 0.099:  loss = 2.313     (mostly wrong: big loss)
if p = 0.010:  loss = 4.605     (very wrong: huge loss)
```

Average this over trillions of tokens and you get the training loss. **Perplexity** is `e^loss`: the effective number of equally likely choices the model is torn between. A loss of 2.0 means perplexity 7.4, as if guessing among 7.4 equally likely tokens at each step. Better models have lower loss. Loss values for modern LLMs on web text sit around 1.8 to 2.2 nats (the unit when you use the natural log).

> **Why such a plain task produces intelligence.** To predict the next token of a physics paper, a bug-fix commit or a chess game, you must model physics, code and chess. Compressing the internet well forces the model to learn the structures that generate it. Everything later (instruction-following, reasoning) is shaping what the model does with that learned structure.

## 3.5 Context windows and why length costs

The **context window** is how many tokens the model can look at when predicting the next one. Every token in the window is something later tokens can attend to (Chapter 4), so the cost of attention grows with length, and, at serving time, so does the memory the model must keep for each user (the KV cache, Book 3, Chapter 2). A 1M-token window is a capability, not a free lunch.

---


# Chapter 4. Attention and the transformer, built from scratch

## 4.1 The problem: meaning depends on neighbours

"The **bank** raised interest rates" and "We sat on the river **bank**" use the same token with different meanings. A model needs a mechanism that lets each token look at the other tokens and **update its own meaning** based on what it finds. That mechanism is **attention**. Older designs (RNNs) passed a single memory along one token at a time, which was slow to train and forgot things. The transformer (2017) lets every token look at every other token **in parallel**, which is why it scales to trillions of training tokens on GPUs.

## 4.2 The library analogy: query, key, value

> **Analogy: the library.** Each token is a researcher in a library holding three things. A **query** (Q): "what am I looking for?" A **key** (K): a label on its own shelf saying "here is what I contain". A **value** (V): the actual content on that shelf. Each researcher compares their query with every shelf's key, gets a relevance score for each shelf, and walks away with a **blend of the contents** weighted by relevance.

Formally, for each token the model computes three vectors from its embedding with three learned matrices: `q = x·W_Q`, `k = x·W_K`, `v = x·W_V`. Then:

```
score(i, j)   = q_i · k_j / √d_k                 how relevant is token j to token i?
weights(i, :) = softmax over j of score(i, j)    turn scores into proportions that sum to 1
output_i      = Σ_j weights(i, j) · v_j           blend the values
```

The division by `√d_k` stops the dot products from growing with vector size, which would push softmax into extreme, near-one-hot territory where gradients vanish.

## 4.3 A worked example you can check

Three tokens, vectors of size 2 (to keep it small). We compute what **token 3** sees. Given:

```
q₃ = [1, 0]
keys:    k₁ = [1, 0]    k₂ = [0, 1]    k₃ = [1, 1]
values:  v₁ = [10, 0]   v₂ = [0, 10]   v₃ = [5, 5]
```

**Scores:** `q₃·k₁ = 1`, `q₃·k₂ = 0`, `q₃·k₃ = 1`. Divide by `√2 = 1.414`: `[0.707, 0, 0.707]`.

**Softmax:** `e^0.707 = 2.028`, `e^0 = 1`, `e^0.707 = 2.028`, sum `5.056`. Weights: `[0.401, 0.198, 0.401]`.

**Output:** `0.401·[10,0] + 0.198·[0,10] + 0.401·[5,5] = [4.01 + 0, 0 + 1.98] + [2.005, 2.005] = [6.015, 3.985]`.

Token 3 paid 40% attention to token 1, 20% to token 2 and 40% to itself, and its new representation is that blend. (Check: each value vector sums to 10, weights sum to 1, so the output sums to 10: `6.015 + 3.985 = 10` ✓.)

## 4.4 In matrix form, with the causal mask

For a whole sequence of `S` tokens in one go, stack everything into matrices:

```
X: [S, d]                  token vectors
Q = X·W_Q   [S, d_k]       K = X·W_K   [S, d_k]       V = X·W_V   [S, d_v]
Scores = Q·Kᵀ / √d_k       [S, S]      ← the S×S matrix is why attention cost grows with S²
Scores = Scores + Mask     (causal mask: −∞ above the diagonal)
Weights = softmax(Scores, per row)
Output  = Weights·V        [S, d_v]
```

The **causal mask** forbids token `i` from looking at tokens `j > i` (the future), because at generation time the future doesn't exist yet. With 3 tokens:

```
allowed to look at:     tok1   tok2   tok3
token 1 sees:            ✓      ✗      ✗
token 2 sees:            ✓      ✓      ✗
token 3 sees:            ✓      ✓      ✓
```

Masked entries get `−∞` before softmax, so their weight becomes exactly 0. This lower-triangular structure is why **training** can process every position of a sequence in parallel (each position predicts its own next token), while **generation** must go one token at a time.

> **Trick: the S×S matrix is the villain.** For a 32K sequence that's a billion scores per head per layer. Storing it is what made old attention slow and memory-hungry. FlashAttention (Book 3, Chapter 3) computes the same result without ever writing that matrix to memory.

## 4.5 Many heads: several libraries at once

One attention computation can only ask one kind of question. **Multi-head attention** runs several in parallel, each with its own `W_Q, W_K, W_V` of a smaller size (`d_head = d / n_heads`, typically 128), then concatenates the results and mixes them with an output matrix `W_O`. One head might track "which noun does this pronoun refer to", another "which line did this variable get defined on", another "the previous token".

The memory-saving variants matter for serving (Book 1, Chapter 2 and Book 3, Chapter 2):

- **MHA:** every query head has its own K and V head.
- **GQA:** several query heads share one K/V head (Llama 3 8B: 32 query heads, 8 KV heads).
- **MQA:** all query heads share a single K/V head.
- **MLA:** K and V are rebuilt from one small compressed vector per token (DeepSeek).

## 4.6 Position: telling the model where each token is

Attention as written is **order-blind**: shuffle the tokens and each token's blend is the same. Models therefore inject position. The dominant method is **RoPE (rotary position embedding)**: before computing scores, rotate each pair of dimensions of `q` and `k` by an angle proportional to the token's position. Rotation has a lovely property: the dot product of a rotated `q` at position `i` and a rotated `k` at position `j` depends only on **`i − j`**, the relative distance. The model learns "about three tokens back" naturally. Long-context extension tricks (position interpolation, NTK scaling, YaRN) adjust the rotation speeds so a model trained on 8K can be stretched to 128K and beyond with some extra training.

## 4.7 The rest of the block: norm, residual, feed-forward

A **transformer block** has two sub-layers, each wrapped the same way:

```
x ──► RMSNorm ──► Attention ──► (+) ──► RMSNorm ──► FFN (SwiGLU) ──► (+) ──► next block
│                              ▲  │                                  ▲
└──────────── residual ────────┘  └─────────── residual ─────────────┘
```

- **Residual connection** (`x + sublayer(x)`): the "residual stream" is a highway carrying information through the stack; each sub-layer reads from it and writes small updates back. This is what lets us stack 80+ layers without the signal dying.
- **RMSNorm:** rescale each token's vector so its root-mean-square is 1, then multiply by a learned gain: `y = x / √(mean(x²) + ε) · g`. It keeps numbers in a healthy range. (Older models used LayerNorm, which also subtracts the mean.)
- **FFN (feed-forward network), where most parameters live.** Modern models use **SwiGLU**: `FFN(x) = W_down · ( silu(W_gate · x) ⊙ (W_up · x) )`. Think of attention as *moving information between tokens* and the FFN as *processing each token on its own*, a bank of learned facts and patterns. Mixture-of-experts models replace this FFN with many smaller ones (Book 1, Chapter 3).

**The whole model**: embedding lookup → `L` blocks (32 for an 8B model, 80 for 70B) → final RMSNorm → **LM head** (a `[width, vocab]` matrix) → logits → softmax → next-token probabilities.

## 4.8 Reading a model's config like an architect

Open any open-weight model's `config.json`. The fields tell you everything the serving and training books use:

| Field (Llama 3 8B) | Value | What you derive from it |
|---|---|---|
| `hidden_size` | 4096 | Width `d`. Per-layer activations are `[S, 4096]` |
| `num_hidden_layers` | 32 | Depth `L`. KV bytes scale with it |
| `num_attention_heads` | 32 | Query heads. `head_dim = 4096/32 = 128` |
| `num_key_value_heads` | 8 | GQA. KV cache = `2 × 32 × 8 × 128 × 2 B = 128 KB/token` |
| `intermediate_size` | 14336 | FFN width. 3 matrices of `4096 × 14336` per layer |
| `vocab_size` | 128256 | Embedding and head size: `2 × 128,256 × 4,096 ≈ 1.05B` params |
| `max_position_embeddings` | 8192 (128K in 3.1) | Trained context length |
| `rope_theta` | 500000 | RoPE base; bigger means slower rotation, better for long context |

> **Tip: the 60-second model audit.** From a config you can compute: total parameters (Book 1, Chapter 2), weight memory at any precision, KV bytes per token, FLOPs per token, and the batch size needed to be compute-bound. Make that a habit whenever you hear a new model name.

## 4.9 Code: attention and a block (not run; read it line by line)

```python
import numpy as np

def softmax(z, axis=-1):
    z = z - z.max(axis=axis, keepdims=True)          # subtract max for numerical stability
    e = np.exp(z)
    return e / e.sum(axis=axis, keepdims=True)

def causal_attention(X, Wq, Wk, Wv):
    """X: [S, d]. Wq/Wk/Wv: [d, d_head]. Returns [S, d_head]."""
    Q, K, V = X @ Wq, X @ Wk, X @ Wv
    S, d_head = Q.shape
    scores = Q @ K.T / np.sqrt(d_head)                # [S, S]
    mask = np.triu(np.ones((S, S), dtype=bool), k=1)  # True above the diagonal = the future
    scores = np.where(mask, -np.inf, scores)
    return softmax(scores) @ V
```

```python
import torch, torch.nn as nn, torch.nn.functional as F

class RMSNorm(nn.Module):
    def __init__(self, d, eps=1e-6):
        super().__init__(); self.g = nn.Parameter(torch.ones(d)); self.eps = eps
    def forward(self, x):
        return x * torch.rsqrt(x.pow(2).mean(-1, keepdim=True) + self.eps) * self.g

class Block(nn.Module):
    def __init__(self, d=512, n_heads=8, d_ff=1536):
        super().__init__()
        self.n_heads, self.d_head = n_heads, d // n_heads
        self.norm1, self.norm2 = RMSNorm(d), RMSNorm(d)
        self.qkv = nn.Linear(d, 3 * d, bias=False)
        self.o = nn.Linear(d, d, bias=False)
        self.gate = nn.Linear(d, d_ff, bias=False)
        self.up = nn.Linear(d, d_ff, bias=False)
        self.down = nn.Linear(d_ff, d, bias=False)

    def forward(self, x):                                       # x: [B, S, d]
        B, S, d = x.shape
        q, k, v = self.qkv(self.norm1(x)).chunk(3, dim=-1)
        q, k, v = (t.view(B, S, self.n_heads, self.d_head).transpose(1, 2) for t in (q, k, v))
        a = F.scaled_dot_product_attention(q, k, v, is_causal=True)   # fused FlashAttention kernel
        x = x + self.o(a.transpose(1, 2).reshape(B, S, d))      # residual 1
        h = self.norm2(x)
        return x + self.down(F.silu(self.gate(h)) * self.up(h)) # residual 2 (SwiGLU)
```

The training loop around it is five lines of idea: `logits = model(tokens[:, :-1])`, `loss = F.cross_entropy(logits.flatten(0,1), tokens[:, 1:].flatten())`, `loss.backward()`, `optimizer.step()`, `optimizer.zero_grad()`. RoPE and the KV cache are omitted here to keep the block readable.

---

# Chapter 5. How a model is made: the pipeline, scaling laws and reasoning models

## 5.1 The pipeline, as a school

| Stage | What happens | The school analogy | Typical size |
|---|---|---|---|
| **Pretraining** | Predict the next token on trillions of tokens of web, books, code | Reading the entire library | 1–36T tokens; weeks to months on thousands of GPUs |
| **Mid-training / annealing** | Re-weight towards high-quality data (code, maths), extend the context window | Intensive study of the best textbooks | 100B–1T tokens |
| **SFT** (supervised fine-tuning) | Learn from curated (instruction, ideal response) pairs | Apprenticeship: watch an expert and copy | 10K–1M examples |
| **Preference tuning** (RLHF, DPO) | Learn which of two answers people prefer | Feedback from teachers: "this one is better" | 10K–1M comparisons |
| **RL with verifiable rewards** (PPO, GRPO) | Practise on problems with automatic graders (tests, maths answers) | Homework with an answer key and many attempts | thousands of prompts × many samples |
| **Distillation** | A small model learns from a big model's outputs | Copying the professor's notes | 10K–1M examples |
| **Evaluation and red-teaming** | Measure capability and safety | Exams and stress tests | continuous |

A **base model** is the output of pretraining: it continues text but doesn't follow instructions well. An **instruct** or **chat** model has been through post-training. A **reasoning model** has additionally been trained with RL to produce long internal chains of thought.

## 5.2 Pretraining: data is most of the secret

- **Sources:** filtered web crawls, books, papers, code repositories, forums, and increasingly **synthetic data** (text written or rewritten by other models, such as textbook-style explanations or verified solutions).
- **Cleaning:** language identification, quality filtering with classifiers, **deduplication** (exact and near-duplicate; repeated text makes models memorise), removing personal data and toxic content, and **decontamination** against benchmarks so test questions aren't memorised.
- **The mix:** the proportion of web, code, maths and multilingual data is a major design lever. Llama 3 was trained on about 15 trillion tokens ([Llama 3 paper](https://arxiv.org/abs/2407.21783)); DeepSeek-V3 on 14.8T.
- **Tokens, not epochs:** at this scale a dataset is seen about once.

## 5.3 Scaling laws: the maths that guides million-dollar decisions

Researchers found that a model's loss follows a smooth curve in the number of parameters `N` and training tokens `D`. The Chinchilla paper (Hoffmann et al., 2022) fit:

```
L(N, D) = E + A / N^α + B / D^β          E ≈ 1.69 (irreducible),  A ≈ 406.4,  B ≈ 410.7,  α ≈ 0.34,  β ≈ 0.28
training compute  C ≈ 6 · N · D          (FLOPs)
compute-optimal:  D ≈ 20 · N             (about 20 tokens per parameter)
```

Read it as: loss has a floor `E`, and two terms that shrink as you add parameters or data. Both help, with diminishing returns.

**A fun, important example.** Compare two real recipes using the fitted formula (a rough guide; fits extrapolate imperfectly):

```
Recipe A: 70B parameters, 1.4T tokens (Chinchilla-optimal, 20 tokens/param)
   A/N^α = 406.4 / (7e10)^0.34 = 0.0835     B/D^β = 410.7 / (1.4e12)^0.28 = 0.1631
   L = 1.69 + 0.0835 + 0.1631 = 1.937        compute = 6 × 70e9 × 1.4e12 = 5.9e23 FLOPs

Recipe B: 8B parameters, 15T tokens (about 1,900 tokens/param, "over-trained")
   A/N^α = 406.4 / (8e9)^0.34  = 0.1746     B/D^β = 410.7 / (1.5e13)^0.28 = 0.0840
   L = 1.69 + 0.1746 + 0.0840 = 1.949        compute = 6 × 8e9 × 1.5e13 = 7.2e23 FLOPs
```

The 8B model, fed 10 times more data, reaches almost the same predicted loss as the 70B model, for about 20% more training compute. But serving it is roughly **9 times cheaper per token** (Book 1: decode cost follows bytes read, and 8B reads 9 times fewer). **If you will serve a model billions of times, over-training a smaller model is the cheaper choice overall.** This one calculation explains why small models in 2026 are so much better than small models in 2022, and why your architect cares about SLMs.

> **Debate: "bigger is better" versus "smaller, longer-trained, better-fed".** Compute-optimal (Chinchilla) minimises *training* cost for a quality target. Inference-optimal (Llama-style over-training) minimises *lifetime* cost when serving volume is huge. Which is right depends on expected tokens served. For a research lab running a model briefly: Chinchilla. For a product with millions of users: over-train.

**The data wall.** High-quality web text is finite. Responses: repeat data a few times (returns diminish after about 4 epochs), use more code and maths, and generate synthetic data. Current frontier work spends as much effort on data quality and synthetic data as on architecture.

## 5.4 Post-training in one page (details in Book 2)

- **SFT** teaches the *format and style* of being an assistant by imitation.
- **Preference optimisation** (RLHF with a reward model, or DPO directly on pairs) nudges the model towards answers people prefer.
- **RL with verifiable rewards (RLVR)**, popularised by DeepSeek-R1 using GRPO, lets the model practise on tasks with automatic checks (tests pass, maths answer correct) and discover long reasoning strategies on its own.
- **Distillation** transfers a big model's behaviour into a small one, which is why 2026 SLMs punch above their size.

## 5.5 Reasoning models and test-time compute

A reasoning model "thinks" before answering: it generates a long hidden chain of thought, often thousands of tokens, then the final answer. Quality rises with the **thinking budget**, a new axis called **test-time compute**. For systems and cost, this has three consequences:

1. **Reasoning tokens are output tokens**, billed at the (high) output price and generated one at a time at decode speed. A 10× longer answer is 10× the cost and latency.
2. **Latency is dominated by decode**, so everything in Book 3 about decode speed (batching, quantization, speculation) matters more.
3. **Pick effort per step.** Use low effort or no thinking for routing and extraction, and high effort only where it measurably improves success (Book 4, Chapter 2 on cost per success).

## 5.6 Open weights: what you actually get

- **Open-weight** means you can download the trained parameters and run, fine-tune and serve them yourself, under a licence. It does not mean the training data or code are released.
- **Licences vary:** MIT and Apache-2.0 (very permissive), community licences with usage thresholds or restrictions, and research-only licences. Always check before building a product.
- **Why it matters to an architect:** control (data stays in your network), adaptation (fine-tune, distil, LoRA), cost transparency, and the ability to choose any host. The cost: you operate the GPUs, you own safety tuning and upgrades.

---


# Chapter 6. How a model talks: sampling and the generation loop

## 6.1 The loop

A language model never "writes a sentence". It computes a probability distribution for **one** next token, we pick one, append it, and repeat.

```
tokens = tokenize(prompt)
PREFILL:  run the model over all prompt tokens at once; store K and V for each layer (the KV cache)
          → logits for the position after the last prompt token
loop:
    probs   = softmax(logits / temperature)       # optionally filtered by top-k / top-p
    next    = sample(probs)                       # or argmax for greedy
    if next is a stop token or length limit: break
    tokens.append(next)
DECODE:   run the model on just the new token; reuse the cached K and V of all earlier tokens
          → append this token's K and V to the cache → new logits
```

Two phases, two personalities: **prefill** (many tokens at once, compute-heavy) and **decode** (one token at a time, memory-heavy). Book 3 is largely about making these two phases fast and cheap.

## 6.2 Sampling methods

Take next-token probabilities `[0.50, 0.30, 0.10, 0.05, 0.05]` for five candidate tokens.

- **Greedy:** always pick the highest (token 1). Deterministic in principle, repetitive in practice. Used for extraction, SQL, tool calls.
- **Temperature `T`:** divide the logits by `T` before softmax. Worked on logits `[2.0, 1.0, 0.1]` from Chapter 3:

| T | Probabilities | Behaviour |
|---|---|---|
| 0.5 | [0.864, 0.117, 0.019] | Sharper: the top choice dominates |
| 1.0 | [0.659, 0.242, 0.099] | The model's native belief |
| 2.0 | [0.502, 0.304, 0.194] | Flatter: more variety, more errors |

As `T → 0` you get greedy. As `T → ∞` you get uniform random.

- **Top-k:** keep only the `k` most likely tokens, renormalise, sample.
- **Top-p (nucleus):** keep the smallest set whose cumulative probability reaches `p`. With `p = 0.9` on the example: cumulative sums are 0.50, 0.80, 0.90, so keep three tokens and renormalise: `[0.556, 0.333, 0.111]`. The set size adapts: confident steps keep few tokens, uncertain steps keep many.
- **Min-p:** keep tokens whose probability is at least `min_p × (top probability)`. Another adaptive cut-off.
- **Penalties:** repetition, frequency and presence penalties subtract from the logits of tokens already used, to discourage loops.
- **Beam search:** keep the `b` best partial sequences. Good for translation, rare for chat because it produces bland text.
- **Stop sequences and max tokens:** the guard rails that end a response.

```python
import numpy as np

def sample(logits, temperature=1.0, top_p=1.0, rng=np.random.default_rng()):
    if temperature == 0:
        return int(np.argmax(logits))                      # greedy
    z = logits / temperature
    z = z - z.max()                                        # stability
    p = np.exp(z); p /= p.sum()
    order = np.argsort(-p)                                 # most likely first
    csum = np.cumsum(p[order])
    keep = order[: int(np.searchsorted(csum, top_p)) + 1]  # smallest set reaching top_p
    q = p[keep] / p[keep].sum()
    return int(rng.choice(keep, p=q))
```

## 6.3 Why temperature 0 still isn't perfectly repeatable

Floating-point addition isn't associative: `(a + b) + c` can differ from `a + (b + c)` in the last bits. A GPU sums in an order that depends on **how requests were batched together**, so the same prompt can produce slightly different logits on different runs, and a near-tie between two tokens can flip. Providers can also change kernels or model versions. Treat "temperature 0" as "nearly deterministic", cache by input when you need exact repeatability, and use fixed-batch or batch-invariant modes when reproducibility matters.

> **Tips for defaults.** Extraction, SQL, code edits, tool arguments: temperature 0 to 0.2. Chat and drafting: 0.6 to 0.8 with top-p 0.9 to 0.95. Reasoning models often recommend specific settings in their model cards; follow them. Sampling several answers and picking the most common (**self-consistency**) or the one a verifier accepts (**best-of-n**) trades extra cost for accuracy.

## 6.4 Log-probabilities: the model's own confidence

APIs and engines can return the log-probability of each generated token. The average log-probability of an answer, or the probability of its first token, is a cheap signal of how sure the model was. It's used to route low-confidence outputs to a bigger model (Book 4, Chapter 4) and to detect likely hallucinations, with the caveat that confidence is imperfectly calibrated, especially after RL tuning.

## 6.5 Constraining the output

Sampling can be restricted so only tokens that keep the output valid (for example valid JSON) are allowed, by masking logits at each step. Details in Book 3, Chapter 7. The point to remember now: constrained decoding changes **which tokens may be picked**, never what the model "thinks" is likely.

---

# Chapter 7. The zoo: architecture variants and what each changes for systems

The 2017 transformer has many descendants. For a systems engineer the questions are always the same: **how many parameters are touched per token** (compute), **how many bytes must be read** (memory bandwidth), **how large is the per-token state** (KV cache), and **how hard is it to split across GPUs** (communication).

| Variant | Idea | Compute per token | KV state per token | Systems consequence |
|---|---|---|---|---|
| **Dense decoder** (Llama 3, Qwen dense, Gemma) | Every parameter works on every token | ∝ all parameters | GQA: moderate | Simple to serve and fine-tune |
| **MoE** (Mixtral, DeepSeek-V3/V4, Qwen3-MoE, gpt-oss, Kimi K3) | Many experts, a router picks a few per token | ∝ active parameters (small) | Same as attention design | Big memory, needs big batches and expert parallelism (Book 1, Chapter 3) |
| **GQA / MQA** | Share K/V heads | Same | 4–8× smaller than MHA | Standard now |
| **MLA** (DeepSeek-V2/V3) | Cache one small latent per token | Same | ~50× smaller than MHA | Needs MLA-aware kernels; DP attention |
| **Sliding-window attention** (Mistral, Gemma local layers) | Attend only to a recent window | Smaller | Capped at the window | Cheap long context in those layers |
| **Sparse / compressed attention** (DeepSeek V3.2, V4) | Select or compress which past tokens to read | Much smaller at long context | V4-Pro reported ~10% of V3.2's at 1M tokens | Long-context agents become affordable |
| **Linear attention / state-space hybrids** (Mamba, Gated DeltaNet, Kimi Delta Attention, Qwen3-Next style) | Replace attention in most layers with a fixed-size recurrent state | Linear in length | **Constant** per layer, not growing | Kimi Linear reports up to 75% less KV and up to 6× decoding throughput at 1M context |
| **Multimodal** (vision, audio encoders) | An encoder turns images or audio into tokens that join the sequence | Extra encoder pass | Image tokens occupy cache | Encoder-prefill-decode disaggregation appears |

> **Analogy: how a student takes notes.** Full attention is keeping every page of every lecture on the desk and re-reading what's relevant. GQA and MLA are keeping shorter summaries of each page. Sliding window is keeping only the last few pages. Linear attention is one running notebook of fixed size that you keep rewriting: cheap to carry, but you can lose details. Hybrids keep a few "full lecture binders" for exact recall plus the notebook for everything else.

> **Why it matters now (2026).** Open models for agents are converging on "MoE for compute, compressed or hybrid attention for memory". Kimi K3 is reported at 2.8T total / 104B active parameters with a 1M context and relies on KDA, an MXFP4 MoE and disaggregated serving ([vLLM day-0 post](https://vllm.ai/blog/2026-07-27-k3)). DeepSeek V4 reports needing 27% of V3.2's per-token FLOPs and 10% of its KV cache at 1M tokens ([paper](https://arxiv.org/abs/2606.19348)). The agent workloads that drive your cost have long contexts, so KV-light architectures change the economics (Book 4).

> **Trap: prefix caching on hybrid models.** Prefix reuse is easy for a KV cache you can slice by token. A recurrent state is a single snapshot, so engines must store checkpoints of that state at chosen positions. SGLang's "Unified Radix Cache" exists because the original radix cache was designed for full-attention KV only. Always check that your engine supports prefix caching for the exact architecture you plan to run.

---

# Chapter 8. Napkin maths: the numbers worth memorising

## 8.1 Sizes

| Quantity | Rule |
|---|---|
| Bytes per parameter | FP32 4, BF16 / FP16 2, FP8 / INT8 1, 4-bit about 0.53 (with scales) |
| Weight memory | parameters × bytes. 8B in BF16 = 16 GB. 70B in FP8 = 70 GB |
| Training memory | about 16 bytes per parameter (mixed-precision Adam) before activations |
| Words to tokens | tokens ≈ 1.33 × words in English (0.75 words per token); code and other languages more |
| KV cache per token | `2 × layers × kv_heads × head_dim × bytes`. Llama 3 8B: 128 KB. Llama 3 70B: 320 KB |
| Qualitative | a long agent context of 40K tokens on an 8B model is about 5 GB of KV |

## 8.2 Speed

| Quantity | Rule |
|---|---|
| FLOPs per token (inference) | `2 × active parameters` |
| FLOPs per token (training) | `6 × active parameters` |
| Decode ceiling per sequence | `bandwidth / bytes read per token` ≈ `bandwidth / weight bytes` at small context |
| Prefill time | `2 × N × prompt tokens / (MFU × peak FLOPS)` |
| Compute ridge (BF16) | H100: ~295 FLOPs per byte. You need roughly that many tokens per weight read to be compute-bound |
| Attention overtakes weights | when context `S > ~6 × width` (28K for an 8B model) |

## 8.3 The hardware ladder (verify before quoting; checked 28 Nov 2026)

| GPU | Memory | Bandwidth | Peak compute (dense) | Notes |
|---|---|---|---|---|
| A100 80GB (2020) | 80 GB | 2.0 TB/s | 312 TFLOPS BF16 | Still common for small models |
| H100 SXM (2022) | 80 GB | 3.35 TB/s | 989 TFLOPS BF16, 1,979 FP8 | The 2023–2025 workhorse |
| H200 (2024) | 141 GB | 4.8 TB/s | same as H100 | More memory and bandwidth for the same compute |
| B200 (Blackwell, 2025) | 192 GB (about 180 usable) | 8 TB/s | about 9 PFLOPS dense FP4 | Native FP4 |
| B300 (Blackwell Ultra, shipped Jan 2026) | 288 GB HBM3e | 8 TB/s | 15 PFLOPS dense FP4 | 50% more memory and FP4 compute than B200, same bandwidth |
| Rubin (Vera Rubin, in production from mid 2026) | 288 GB HBM4 | up to 22 TB/s | about 50 PFLOPS NVFP4 inference | Roughly 2.75× B300 bandwidth; NVL72 rack of 72 GPUs (earlier branded NVL144) |

Sources: [Spheron on B300](https://www.spheron.network/blog/nvidia-b300-blackwell-ultra-guide/), [NVIDIA on Rubin](https://developer.nvidia.com/blog/inside-nvidia-rubin-gpu-architecture-powering-the-era-of-agentic-ai/), [IntuitionLabs spec guide](https://intuitionlabs.ai/articles/nvidia-data-center-gpu-specs).

**Rental prices.** Silicon Data's neocloud rental index on 10 October 2026 stood at **$2.82 per GPU-hour for H100, $3.43 for H200, $5.93 for B200 and $6.71 for B300**, up from $2.37 for H100 when the index launched in May 2025 ([IntuitionLabs](https://intuitionlabs.ai/articles/nvidia-ai-gpu-pricing-guide)). Retail on-demand is higher: a median of about $4.20 for an H100 in October, with hyperscalers at $7 to $12 ([Uvik](https://uvik.net/blog/gpu-price-index/), [Neurohive](https://neurohive.io/en/guides/cloud-gpu-pricing/)). **Rental rates stopped falling and rose in 2026**, a good reminder that cost models need a price-update habit.

## 8.4 Cost per million tokens from first principles

```
cost per million tokens = GPU price per hour / (tokens per second × 3600) × 1,000,000
```

**Example.** An 8B model in FP8 on one H100 at about 7,700 output tokens per second in aggregate (the estimate from Book 3, Chapter 1.6 at a 25 ms per-token target) at the $2.82 index price:

```
2.82 / (7,700 × 3,600) × 1e6 = 2.82 / 27.72e6 × 1e6 ≈ $0.10 per million output tokens at 100% utilisation
at 40% utilisation (idle time, uneven traffic): about $0.25
```

Compare a hosted small model such as Claude Haiku 5.5 at about $0.50 per million output tokens, or a mid-tier model such as GPT-6.1 Sol at about $10 (list prices reported by price trackers in November 2026; Book 4 has the full table). The self-hosted number looks tempting, but it **excludes** the engineers who run it, the idle GPUs overnight, the evaluation and retraining, and the quality gap. Book 4, Chapter 3 shows the full break-even.

## 8.5 Rules of thumb for sanity checks

- **If it fits in one GPU's memory and traffic is steady, one GPU can serve a lot.** An 8B FP8 model at 25 ms per token is about 190 concurrent streams per H100.
- **Decode time ≈ bytes ÷ bandwidth.** If someone quotes a speed that beats that, they're batching, speculating, or quantising.
- **Output tokens cost about 4–5× input tokens** at API prices (output is decode-bound, input is prefill-bound).
- **Cached input costs about 0.1× (sometimes 0.05× or less) of normal input** at major providers in late 2026.
- **Agent steps are ~100:1 input to output**, so input and caching decide the bill.

---

# Chapter 9. Exercises with answers

Try each before reading the answer. They use only what this book taught.

**E1. Parameters from a config.** Llama 3.2 1B: `hidden = 2048`, `layers = 16`, `q heads = 32`, `kv heads = 8`, `head_dim = 64`, `ffn = 8192`, `vocab = 128,256`, tied embeddings. How many parameters?
*Answer.* Attention per layer: `W_Q = 2048 × 2048 = 4.19M`, `W_K = 2048 × (8 × 64) = 1.05M`, `W_V = 1.05M`, `W_O = 4.19M`: 10.49M. FFN: `3 × 2048 × 8192 = 50.33M`. Per layer 60.82M, times 16 = 973M. Embedding (tied, shared with the head): `128,256 × 2048 = 262.7M`. Total about **1.236B** (the published figure is 1.24B). Notice embeddings are over a fifth of the model.

**E2. One gradient step by hand.** `ŷ = w·x`, `w = 1`, `x = 3`, `y = 12`, loss `(ŷ − y)²`, `lr = 0.02`. What's the new `w`?
*Answer.* `ŷ = 3`, error `= −9`, gradient `= 2 · (−9) · 3 = −54`, new `w = 1 − 0.02 × (−54) = 2.08`. The prediction moves from 3 to 6.24, towards 12.

**E3. Temperature.** Logits `[3, 1, 0]`. Probabilities at `T = 1` and `T = 0.5`?
*Answer.* `T = 1`: exp = `[20.09, 2.718, 1]`, sum 23.81 → `[0.844, 0.114, 0.042]`. `T = 0.5`: logits become `[6, 2, 0]`, exp = `[403.4, 7.389, 1]`, sum 411.8 → `[0.980, 0.018, 0.002]`. Lower temperature sharpens.

**E4. KV cache size.** Llama 3.2 1B (above). KV bytes per token in BF16, and for a 128K-token context?
*Answer.* `2 × 16 layers × 8 kv heads × 64 dim × 2 bytes = 32,768 B = 32 KB` per token. At 131,072 tokens: **4.3 GB**, bigger than the model's own 2.5 GB of weights. At long contexts the cache outgrows the weights even on a tiny model.

**E5. Decode ceiling.** An 8B model in BF16 (16.06 GB) on an H100 (3.35 TB/s). Maximum tokens per second for one sequence? With 4-bit weights (about 4.2 GB)?
*Answer.* `3,350 / 16.06 ≈ 209` tokens/s. With 4-bit: `3,350 / 4.2 ≈ 800` tokens/s (before dequantisation and KV overheads, so realistically 400 to 550).

**E6. Compute-optimal sizing.** You have a budget of `10²⁴` FLOPs. What model size and token count does the Chinchilla rule suggest?
*Answer.* `C = 6ND` and `D = 20N` give `C = 120N²`, so `N = √(10²⁴ / 120) = √(8.33 × 10²¹) = 9.1 × 10¹⁰`, about **91B parameters** and **1.83T tokens**. (Check: `6 × 9.1e10 × 1.83e12 = 1.0e24`.) If you plan to serve it heavily, shrink `N` and raise `D` (Chapter 5.3).

**E7. Attention by hand.** Same keys and values as Chapter 4.3, but `q = [0, 1]`. What is the output?
*Answer.* Scores `q·k` = `[0, 1, 1]`, divided by 1.414 = `[0, 0.707, 0.707]`. Softmax: `[1, 2.028, 2.028] / 5.056 = [0.198, 0.401, 0.401]`. Output: `0.198·[10,0] + 0.401·[0,10] + 0.401·[5,5] = [1.98 + 2.005, 4.01 + 2.005] = [3.985, 6.015]`. Now the query favours the second shelf, so the output leans towards `v₂`.

**E8. Self-hosting cost.** A GPU costs $2.82 per hour and an engine produces 5,000 tokens/s overall. Cost per million tokens at 100% and 50% utilisation?
*Answer.* `2.82 / (5,000 × 3,600) × 1e6 = $0.157` at 100%. At 50%: **$0.313**.

**E9. Why does the KV cache exist, in one sentence?**
*Answer.* The keys and values of earlier tokens never change, so we store them and each new token needs one token's worth of new computation instead of recomputing the whole history.

**E10. Training memory.** How much GPU memory does full fine-tuning of a 7B model need before activations, using mixed-precision AdamW?
*Answer.* `16 bytes × 7e9 = 112 GB`, more than one 80 GB GPU, which is why LoRA and sharding exist (Book 2).

## Self-test

You are ready for Books 1 to 3 if you can explain, aloud and without notes:

- What a gradient is, and why a batch gradient is good enough.
- Why the model never sees letters after the tokenizer, and what an embedding is.
- Q, K and V with the library analogy, and why we divide by `√d`.
- What the causal mask forbids, and why that lets training run in parallel while generation can't.
- What temperature and top-p do to the probabilities, with a number.
- Why an 8B model trained on 15T tokens can match a 70B model trained on 1.4T tokens, and why a product team cares.
- The two phases of generation, and which is compute-heavy and which is memory-heavy.

Next: **Book 1** explains the machine all of this runs on.

# Part 1: How models work

*Part 1 of 4 of "LLM Fundamentals for Engineers". No prior machine learning is assumed.*

---

## How to use this part

This part builds the mental model you will use for the rest of the book. By the end you should be able to explain, in plain words and with small examples:

- what a language model does on each step,
- what a token is and why it matters for cost and for strange failures,
- what an embedding is and how similarity search works,
- what attention does inside a transformer, and what limits context length.

Each idea comes with a tiny pure-Python model. These are **teaching toys**, not real models, but the mechanisms are the real ones.

---

## Contents

1. What an LLM is
2. Tokens and tokenization
3. Embeddings and vectors
4. Attention and the transformer

---

## Chapter 1: What an LLM is

### 1.1 Why this matters

If your mental model of an LLM is wrong, your designs will be wrong. People who think "it looks things up" build systems that trust it with facts. People who think "it understands like a person" give it authority it has not earned. People who think "it is just autocomplete" miss that it can follow instructions and use tools. The correct model is more specific and more useful than any of these.

### 1.2 Try it first

A model is asked, "What is the capital of Australia?" and answers "Canberra". Another time it is asked about a made-up law and answers confidently with invented details. Using only the idea "the model predicts the most plausible next piece of text", explain **why both happen**. (Compare with 1.4.)

### 1.3 The idea in plain words

> **Picture: a very well-read person who must finish your sentence.** You give them the start of a text. They have read a huge part of the written internet and many books. They cannot look anything up and they cannot ask you questions. For each next piece, they say how likely every possible continuation is, and then one piece is picked. Then they do it again, with the new piece added to the end.

That is a **language model**:

1. The input is a sequence of **tokens** (pieces of text, Chapter 2).
2. The model outputs a **probability for every possible next token** (a list of tens of thousands of numbers that sum to 1).
3. One token is **chosen** from those probabilities (Chapter 8).
4. The chosen token is **appended** to the input.
5. Repeat until a stop condition.

This is called **autoregressive generation**: the model's own output becomes part of its next input. Everything an LLM does, including answering questions, writing code, and calling tools, is this loop.

Three consequences that matter for engineering:

- **The model has no memory between calls.** Each call is a fresh function from input tokens to probabilities. A "conversation" works because **you resend the earlier turns every time**. The chat history lives in your system, not in the model.
- **The model has no database of facts.** It has **parameters** (billions of numbers) adjusted during training so that likely text is predicted well. Facts are stored **implicitly and lossily**, as patterns. That is why common facts are usually right and rare facts are often wrong.
- **The model produces plausible text, not verified text.** "Plausible" and "true" overlap a lot but are not the same. When the training pattern says "a confident answer follows a question like this", it produces one, true or not.

### 1.4 Step by step: a toy language model

Here is the smallest real language model: a **bigram model**. It predicts the next word using only the previous word, by counting how often each word followed each other word in a small text.

```python
from collections import Counter, defaultdict

corpus = "the cat sat on the mat the cat ate".split()

counts: dict[str, Counter] = defaultdict(Counter)
for prev, nxt in zip(corpus, corpus[1:]):
    counts[prev][nxt] += 1


def next_word_probs(prev: str) -> dict[str, float]:
    total = sum(counts[prev].values())
    return {w: c / total for w, c in counts[prev].items()}


probs = next_word_probs("the")
assert set(probs) == {"cat", "mat"}
assert abs(probs["cat"] - 2 / 3) < 1e-9 and abs(probs["mat"] - 1 / 3) < 1e-9
assert abs(sum(probs.values()) - 1.0) < 1e-9          # a probability distribution

def greedy(start: str, steps: int) -> list[str]:
    out = [start]
    for _ in range(steps):
        options = counts[out[-1]]
        if not options:
            break
        out.append(options.most_common(1)[0][0])      # pick the most likely next word
    return out

assert greedy("the", 3) == ["the", "cat", "sat", "on"]
```

Look at what this toy already shows:

- It outputs a **distribution**, not an answer.
- Generation is a **loop**: choose, append, repeat.
- It knows only what is in its **counts**. Ask about "dog" and it has nothing (`counts["dog"]` is empty).
- It never says "I don't know". It continues with whatever the counts say.

A real LLM replaces the counting table with a **neural network with billions of parameters** that looks at the **whole preceding text** (thousands to millions of tokens), not just one word. The loop and the output type are the same.

### 1.5 The answer to the "try it first" question

"Canberra" appears in countless texts right after "capital of Australia", so its probability is very high, and the model gets it right. A made-up law has no real text behind it, but the **shape** of a confident legal explanation is very familiar, so the model produces text of that shape. It is not lying and not looking anything up. It is continuing a pattern. The engineering lesson: **when the stakes require facts, give the model the facts in the prompt (retrieval) and check the output.**

### 1.6 Base models and chat models

- A **base model** (pretrained only) continues text. Given "Q: capital of France? A:" it will likely continue with "Paris", but it might also continue with another question, because that is also plausible text.
- An **instruction-tuned or chat model** has been further trained (Chapter 5) to **follow instructions and converse**: it treats your input as a request and replies as an assistant. Almost all APIs expose chat models.
- A chat model still runs the same loop. The "conversation" is a **specially formatted text** with markers such as system, user, and assistant roles (the **chat template**), and the model continues the assistant part.

### 1.7 What an LLM is good and bad at

| Strong | Weak (without help) |
|---|---|
| Understanding and rewriting text, summarizing, translating | Exact arithmetic on long numbers, counting letters |
| Following instructions in natural language | Facts that are rare, recent, or private |
| Writing and explaining code | Knowing what it does not know |
| Extracting structure from messy text | Long exact recall and precise multi-step logic with no checking |
| Classifying, ranking, judging text | Being the same every time (it is probabilistic) |
| Choosing which tool to call, given descriptions | Being safe with untrusted text (it cannot tell data from instructions) |

**The engineer's model of an LLM:** *a fast, flexible, probabilistic text function with a limited input window, no memory, no live knowledge, and no built-in guarantees.* Your job is to **surround it with the guarantees**: give it the right context, constrain its output, check what it says, and limit what it can do.

### 1.8 How to think

1. **Ask what the model sees.** Everything the model knows for this call is in its parameters plus the prompt. If the needed information is in neither, it will guess.
2. **Ask what the output is used for.** If a plausible wrong answer is acceptable, fine. If not, add retrieval, validation, or a human.
3. **Treat it as a function with noise,** not a person. Test it on many inputs.
4. **Separate judgment from guarantees.** The model judges. Your code guarantees.

### 1.9 Traps

- "It remembers our chat." No, you resend it, and it costs tokens each time.
- "It looked it up." It did not, unless a tool or retrieval step did.
- "It said it was sure." Fluent confidence is a style, not a measurement.
- "It gave the right answer once, so it works." One sample of a probabilistic system proves little.
- Anthropomorphizing: "it wants", "it knows", "it lied". Useful as shorthand, dangerous as design logic.

### 1.10 Practice (with answers)

1. In the bigram toy, what happens if you generate from "mat"? *Answer:* `counts["mat"]` has only "the", so it outputs "the" next, then "cat" (more common than "mat"), and so on. It cycles through the text it has seen.
2. Why would adding more text to the corpus change the output? *Answer:* The counts, and so the probabilities, change. Real models are the same: **training data determines the probabilities**.
3. Give two reasons an LLM may not know your company's refund policy. *Answer:* It was never in the training data (private), and policies change after training (stale). You must supply it in the prompt.
4. Why does a chat application cost more per message as the conversation grows? *Answer:* Each turn resends the whole history as input tokens.

### 1.11 Interview questions

1. **How does an LLM generate text?** (One token at a time, predicting a distribution over the next token, choosing one, appending it, and repeating.)
2. **Does an LLM remember previous conversations?** (No. The application resends the history. Memory features are built outside the model.)
3. **Why do LLMs hallucinate?** (They produce plausible continuations. When the needed fact is absent or rare, the most plausible continuation can still be a confident wrong one.)
4. **What is the difference between a base model and a chat model?** (A base model continues text. A chat model is further trained to follow instructions in a conversation format.)

### 1.12 Recap

An LLM is a **next-token predictor** run in a loop. It has **no memory, no lookup, and no guarantees**. Facts live in its parameters as lossy patterns. Give it the information it needs, constrain and check its output, and treat it as a probabilistic component.

---

## Chapter 2: Tokens and tokenization

### 2.1 Why this matters

You pay per token. Context limits are in tokens. Latency scales with tokens. And a surprising number of "dumb" LLM mistakes (counting letters, reversing words, doing arithmetic) come from the fact that the model **does not see characters, it sees tokens**. Knowing this saves money and debugging time.

### 2.2 Try it first

"How many times does the letter r appear in strawberry?" Models often get this wrong. If the model sees the word as two or three **chunks** (for example "str", "aw", "berry") rather than ten letters, why is the task hard?

### 2.3 The idea in plain words

> **Picture: Lego bricks of text.** Instead of letters or whole words, the model's alphabet is a set of **common fragments**: whole common words ("the"), word pieces ("ing", "un"), punctuation, and single characters as a fallback. The text is cut into these bricks, and each brick has a number (its **token id**). The model works only with the numbers.

- The set of all tokens is the **vocabulary**, usually **30,000 to 250,000** entries.
- Common words are one token. Rare words split into several. Unknown text can always be spelled out from small pieces (or bytes), so **nothing is "out of vocabulary"**.
- Rule of thumb for English: **1 token is about 4 characters, or three quarters of a word**. 100 tokens is about 75 words. Code, numbers, and **non-English text usually take more tokens** per word (sometimes 2 to 4 times more), which makes those languages **more expensive and slower**.
- The **tokenizer** (the program that cuts text into tokens) belongs to the model. **Use the matching tokenizer**, or your counts and any manual truncation will be wrong.

**Byte pair encoding (BPE)** is the most common method for building the vocabulary:

1. Start with each character (or byte) as its own token.
2. Find the **most frequent adjacent pair** of tokens in a large text.
3. **Merge** that pair into a new token, and add it to the vocabulary.
4. Repeat until the vocabulary reaches the desired size.

Frequent patterns become single tokens, rare ones stay in pieces.

### 2.4 Step by step: BPE in a few lines

```python
from collections import Counter


def most_frequent_pair(tokens: list[str]) -> tuple[str, str] | None:
    pairs = Counter(zip(tokens, tokens[1:]))
    if not pairs:
        return None
    # highest count wins; ties broken by the larger pair so the result is deterministic
    return max(pairs, key=lambda p: (pairs[p], p))


def merge(tokens: list[str], pair: tuple[str, str]) -> list[str]:
    out, i = [], 0
    while i < len(tokens):
        if i + 1 < len(tokens) and (tokens[i], tokens[i + 1]) == pair:
            out.append(tokens[i] + tokens[i + 1])
            i += 2
        else:
            out.append(tokens[i])
            i += 1
    return out


tokens = list("aaabdaaabac")                       # start from single characters
pair1 = most_frequent_pair(tokens)
assert pair1 == ("a", "a")                          # "aa" appears 4 times
tokens = merge(tokens, pair1)
assert tokens == ["aa", "a", "b", "d", "aa", "a", "b", "a", "c"]

pair2 = most_frequent_pair(tokens)
assert pair2 == ("aa", "a")                         # ties at 2: ("aa","a") beats ("a","b")
tokens = merge(tokens, pair2)
assert tokens == ["aaa", "b", "d", "aaa", "b", "a", "c"]
```

Each merge makes the text **shorter in tokens** (11, then 9, then 7), and adds one entry to the vocabulary. A real tokenizer does this on gigabytes of text, with thousands of merges, then **applies the learned merges in order** to any new text.

**What a real tokenizer also does:**
- Works on **bytes**, so any text (including emoji and rare scripts) can be encoded.
- Treats **spaces** as part of tokens (" the" and "the" can be different tokens).
- Has **special tokens** for structure: start and end of text, role markers in chat (system, user, assistant), tool-call markers. The **chat template** inserts these. Wrong templates degrade quality noticeably.

### 2.5 Consequences for engineers

| Observation | Why |
|---|---|
| Counting letters, reversing strings, and spelling tasks fail | The model sees chunks, not letters |
| Arithmetic on long numbers is error-prone | Numbers split into arbitrary chunks (for example "12345" as "123" and "45"), and the model learned arithmetic only as a pattern |
| Non-English text costs more | The vocabulary was built mostly on English, so other languages split into more pieces |
| Code with unusual indentation or long identifiers costs more | Whitespace and rare names fragment |
| The same text has different token counts across models | Different tokenizers |
| A trailing space or odd formatting changes output | It changes the token sequence the model sees |
| Output is billed per token and usually costs more than input | Each output token needs a full model pass (Chapter 8) |

**Estimating cost before you build.** Count tokens with the **model's own tokenizer library** (providers publish them, or return token usage with every response). Do not guess from words, unless you only need a rough estimate (words × 1.3 for English).

```python
def rough_tokens(text: str) -> int:
    """A rough English estimate: about 4 characters per token. For real counts use the model's tokenizer."""
    return max(1, round(len(text) / 4))


def cost_usd(in_tokens: int, out_tokens: int, price_in_per_m: float, price_out_per_m: float) -> float:
    return in_tokens / 1e6 * price_in_per_m + out_tokens / 1e6 * price_out_per_m


assert rough_tokens("a" * 400) == 100
# 3,000 input tokens and 300 output tokens at an illustrative $1 and $4 per million:
assert round(cost_usd(3_000, 300, 1.0, 4.0), 6) == 0.0042
```

### 2.6 How to think

1. **Think in tokens** whenever you think about cost, speed, or limits.
2. **Do not ask a model to manipulate characters** when a line of Python can. Letters, counting, sorting, and exact arithmetic belong to code. Give the model a **tool** for them (Chapter 11).
3. **Measure, don't guess,** for any language or content type that matters to you.
4. **Keep prompts compact.** Repeated boilerplate costs money on every call.

### 2.7 Traps

- Using one provider's tokenizer to count tokens for another model.
- Truncating by characters or words and cutting in the middle of a structure.
- Forgetting that **special tokens and the chat template** add tokens (a small fixed overhead per message).
- Assuming a long context is free: tokens are the unit of cost **and** of latency.

### 2.8 Practice (with answers)

1. A page of English has about 500 words. Roughly how many tokens? *Answer:* about 500 / 0.75 ≈ 670 tokens.
2. Why might the same document cost 3 times as much in Hindi as in English? *Answer:* More tokens per word, because the tokenizer's vocabulary has fewer whole-word pieces for that script.
3. Apply one more BPE merge to `["aaa","b","d","aaa","b","a","c"]`. What is the most frequent pair? *Answer:* ("aaa","b") appears 2 times (the others appear once), so it merges to `["aaab","d","aaab","a","c"]`.
4. How would you make an LLM app reliably count characters? *Answer:* Give it a tool (or do it in code), and let the model call it.

### 2.9 Interview questions

1. **What is a token and why does it matter?** (A subword unit. It is the unit of context, cost, and latency.)
2. **Explain byte pair encoding.** (Start from characters, repeatedly merge the most frequent adjacent pair, build a vocabulary of frequent pieces.)
3. **Why do LLMs struggle with counting letters?** (They see tokens, not characters.)
4. **Why are non-English prompts more expensive?** (The vocabulary is optimized for common training languages, so other languages split into more tokens.)

### 2.10 Recap

The model reads **token ids**, not characters. Tokens are subword pieces from a learned vocabulary, built by merging frequent pairs. Cost, latency, and context limits are all in tokens. Use the model's tokenizer, avoid asking the model to do character-level work, and give it tools for exact tasks.

---

## Chapter 3: Embeddings and vectors

### 3.1 Why this matters

Embeddings are how a computer represents **meaning as numbers**, and they power **semantic search, retrieval (RAG), clustering, deduplication, and recommendations**. They are also the first layer inside every LLM. Understanding them makes the RAG book easy.

### 3.2 Try it first

You want to find a document that answers "how do I get my money back?" among documents that say "refund policy" and "returns procedure" but never use the word "money". A keyword search finds nothing. What kind of representation would place these texts **near** each other?

### 3.3 The idea in plain words

> **Picture: a map of meaning.** Every piece of text gets a **location** on a map with hundreds or thousands of dimensions instead of two. Texts that mean similar things sit **close together**. "Refund policy" and "get my money back" are neighbors. "Banana bread recipe" is far away.

An **embedding** is that location: a list of numbers (a **vector**), for example 1,024 floating-point numbers. A neural network (an **embedding model**) is trained so that similar meanings get similar vectors.

**Two different things share the name:**
1. **Token embeddings inside an LLM:** each token id is looked up in a table to give the starting vector for the model's computation. These are internal.
2. **Text embedding models:** separate models that take a **whole text** (a sentence, a paragraph) and return **one vector** that represents it. These are what you call through an API for search.

### 3.4 Measuring similarity

Given two vectors, how close are they?

- **Dot product:** multiply matching entries and add. Larger means more aligned (and also depends on length).
- **Cosine similarity:** the dot product of the **normalized** vectors (each scaled to length 1). It measures the **angle** between them, from **-1** (opposite) through **0** (unrelated) to **1** (same direction). It ignores length, which is usually what you want.
- **Euclidean distance:** straight-line distance. If vectors are normalized, ranking by Euclidean distance and by cosine similarity gives the **same order**.

```python
import math


def dot(a: list[float], b: list[float]) -> float:
    return sum(x * y for x, y in zip(a, b))


def norm(a: list[float]) -> float:
    return math.sqrt(dot(a, a))


def cosine(a: list[float], b: list[float]) -> float:
    return dot(a, b) / (norm(a) * norm(b))


assert round(cosine([1, 0], [1, 0]), 6) == 1.0       # same direction
assert round(cosine([1, 0], [0, 1]), 6) == 0.0       # unrelated (perpendicular)
assert round(cosine([1, 0], [-1, 0]), 6) == -1.0     # opposite
assert round(cosine([1, 0], [5, 0]), 6) == 1.0       # length does not matter

# A hand-made toy map with two dimensions: (royalty, gender).
king, queen = [1, 1], [1, -1]
man, woman = [0, 1], [0, -1]
analogy = [k - m + w for k, m, w in zip(king, man, woman)]      # king - man + woman
assert analogy == queen                                          # the famous analogy, in a toy space
```

(Real embeddings have hundreds of dimensions that are not individually interpretable. The analogy only works so cleanly because we built the toy space by hand.)

### 3.5 Nearest-neighbor search

To search, **embed every document once** and store the vectors. At query time, **embed the query** and find the stored vectors with the highest similarity.

```python
def top_k(query: list[float], docs: dict[str, list[float]], k: int = 2) -> list[str]:
    scored = sorted(docs, key=lambda d: cosine(query, docs[d]), reverse=True)
    return scored[:k]


docs = {
    "refund policy": [0.9, 0.1, 0.0],
    "returns procedure": [0.8, 0.2, 0.1],
    "banana bread": [0.0, 0.1, 0.95],
}
query = [0.85, 0.15, 0.05]                         # pretend: the embedding of "get my money back"
assert top_k(query, docs, k=2) == ["refund policy", "returns procedure"]
```

Comparing the query to every stored vector costs time proportional to the number of documents. For millions of vectors, **approximate nearest neighbor (ANN)** indexes (HNSW graphs, IVF clusters, quantization) trade a little accuracy for large speedups. The RAG book covers these.

### 3.6 What embeddings do well and badly

| Good at | Bad at |
|---|---|
| Finding text with **similar meaning**, even with different words | **Exact matches**: part numbers, error codes, names (keyword search is better here) |
| Handling paraphrase and typos | **Negation**: "I want a refund" and "I do not want a refund" are very close |
| Cross-lingual matching (with multilingual models) | **Numbers and dates** ("under $50") |
| Clustering and deduplication | Very long text: one vector cannot capture everything, so you **chunk** |
| | Domain jargon the model never saw |

### 3.7 Rules for working with embeddings

1. **Never mix vectors from different models.** Their spaces are unrelated. Store the **model name and version** with every vector.
2. **Use the same model for queries and documents** (some models want a different prefix for queries versus documents, so check the documentation).
3. **Chunk long texts.** Chunks of a few hundred tokens usually work better than whole documents.
4. **Combine with keyword search** (hybrid) when exact terms matter.
5. **Evaluate on your own data.** A general benchmark winner may not win on your documents.
6. **Normalize** vectors if your store expects it.
7. **Dimensions cost memory.** 1,024 float32 numbers is 4 KB per vector. 100 million chunks is about 400 GB. Smaller dimensions or quantization reduce this, with some quality loss.
8. **Changing the model means re-embedding everything.**

### 3.8 Traps

- Treating a high similarity score as proof of relevance. Scores are **relative**: compare among results, and set thresholds using your own labeled data.
- Comparing scores from different models or different queries as if they were on one scale.
- Embedding private data with a provider you have not approved.
- Expecting the nearest neighbor to **answer** the question. It only finds related text, and a model must still read it.

### 3.9 Practice (with answers)

1. Why is cosine similarity preferred over raw dot product for text? *Answer:* It ignores vector length, so a long or short text of the same meaning compares fairly.
2. You switch embedding models next month. What must you do? *Answer:* Re-embed all documents and rebuild the index (build the new index in parallel, evaluate, then switch).
3. "Cancel my order" and "Don't cancel my order" have a similarity of 0.93. Is that a bug? *Answer:* No, it is a known limitation: embeddings capture topic more than polarity. A reranker or the generating model must handle it.
4. 20 million chunks with 768-dimension float32 vectors. How much memory? *Answer:* 768 × 4 = 3,072 bytes each, times 20 million ≈ 61 GB.

### 3.10 Interview questions

1. **What is an embedding?** (A vector that represents text such that similar meanings are close.)
2. **Cosine similarity versus dot product?** (Cosine normalizes length and measures angle.)
3. **Why not use only embeddings for search?** (Poor at exact terms, negation, and numbers, so use hybrid search and reranking.)
4. **What happens when you change embedding models?** (All vectors must be recomputed, as spaces are incompatible.)
5. **How do you search millions of vectors fast?** (Approximate nearest neighbor indexes.)

### 3.11 Recap

An embedding turns text into a **vector** where **distance means difference in meaning**. Search is "embed the query, find the nearest vectors". It is strong on meaning and weak on exact terms, negation, and numbers. Keep model versions consistent and evaluate on your own data.

---

## Chapter 4: Attention and the transformer

### 4.1 Why this matters

The transformer is the architecture behind essentially all modern LLMs. You do not need to build one, but you need its **vocabulary and its costs**: why context length is expensive, why models are described by parameter counts, what "layers" and "heads" are, and why generation needs a KV cache (Chapter 9).

### 4.2 Try it first

In the sentence "The trophy did not fit in the suitcase because **it** was too big", what does "it" refer to? To resolve it you must look **back at other words** and weigh them. How could a model let each word **look at** the other words and decide which matter?

### 4.3 The idea in plain words

> **Picture: a meeting where every word gets to ask a question of all the earlier words.** Each word writes a **query** ("what am I looking for?"). Each earlier word holds a **key** ("here is what I am about") and a **value** ("here is what I can tell you"). A word compares its query with every key, decides **how much to listen** to each one (the **attention weights**, which sum to 1), and takes a **weighted blend of the values**. That blend becomes its updated representation.

This is **attention**. In math: for one query vector **q**, key vectors **K**, and value vectors **V**:

1. Scores = q · each key (how well they match), divided by √d (d = vector size) to keep numbers well-behaved.
2. Weights = **softmax**(scores): turns scores into positive numbers that sum to 1.
3. Output = the weights-weighted sum of the values.

**Causal masking.** An LLM generating text must not peek at the **future** tokens. So each position can attend only to **itself and earlier positions**. Future scores are set to minus infinity, which gives them a weight of zero.

```python
import math


def softmax(scores: list[float]) -> list[float]:
    m = max(scores)                                    # subtract the max for numerical stability
    exps = [math.exp(s - m) for s in scores]
    total = sum(exps)
    return [e / total for e in exps]


def attention(q: list[float], keys: list[list[float]], values: list[list[float]],
              mask: list[bool] | None = None) -> tuple[list[float], list[float]]:
    d = len(q)
    scores = [sum(a * b for a, b in zip(q, k)) / math.sqrt(d) for k in keys]
    if mask is not None:                               # mask[i] False means "may not attend"
        scores = [s if ok else float("-inf") for s, ok in zip(scores, mask)]
    weights = softmax(scores)
    out = [sum(w * v[j] for w, v in zip(weights, values)) for j in range(len(values[0]))]
    return weights, out


q = [1.0, 0.0]
K = [[1.0, 0.0], [0.0, 1.0]]
V = [[10.0, 0.0], [0.0, 10.0]]
weights, out = attention(q, K, V)
assert abs(sum(weights) - 1.0) < 1e-9
assert weights[0] > weights[1]                          # the query matches key 0 better
assert [round(x, 1) for x in out] == [6.7, 3.3]         # a blend, weighted toward value 0

weights, out = attention(q, K, V, mask=[True, False])   # the second position is "in the future"
assert weights == [1.0, 0.0]
assert out == [10.0, 0.0]
```

### 4.4 From attention to a transformer

A **transformer layer** (block) combines:

1. **Self-attention** (many "**heads**" in parallel, each learning to look for different relations, such as syntax, reference, or position). Outputs are combined.
2. A **feed-forward network** (also called MLP) applied to each position independently, where much of the stored "knowledge" is thought to live.
3. **Residual connections and normalization**, which keep training stable by letting each layer add a change to its input rather than replace it.

The model stacks **many layers** (dozens to 100+). Around the stack:

- **Input:** token ids go through the **embedding table** (Chapter 3). Since attention by itself ignores order, **position information** is added (modern models often use **rotary position embeddings, RoPE**).
- **Output:** the last layer's vector at the final position goes through a linear layer to produce a **score for every token in the vocabulary** (the **logits**), and softmax turns them into probabilities (Chapter 8).

Modern chat LLMs are **decoder-only transformers**: the causal-masked stack described here. (Other variants, such as encoder models for embeddings and encoder-decoder models for translation, exist.)

```text
tokens -> embeddings (+ positions)
   -> [ attention -> feed-forward ] x N layers      (each with residuals and normalization)
   -> logits over the vocabulary -> softmax -> probabilities for the next token
```

### 4.5 Parameters and size

The model's **parameters** are the numbers learned in training (embedding table, attention projections, feed-forward weights). "A 7-billion-parameter model" has 7 billion such numbers. A useful approximation for a standard transformer:

**parameters ≈ 12 × layers × d_model² + vocabulary × d_model**

where d_model is the vector width. (The first term covers attention and feed-forward weights, the second the embedding table.)

```python
def approx_params(layers: int, d_model: int, vocab: int) -> int:
    return 12 * layers * d_model ** 2 + vocab * d_model


p = approx_params(layers=32, d_model=4096, vocab=32_000)
assert 6.4e9 < p < 6.7e9                    # about 6.6 billion, in the "7B" class

def weights_gb(params: float, bytes_per_param: float) -> float:
    return params * bytes_per_param / 1e9

assert round(weights_gb(7e9, 2)) == 14      # 16-bit weights: 14 GB
assert round(weights_gb(7e9, 0.5), 1) == 3.5    # 4-bit quantized: 3.5 GB
assert round(weights_gb(70e9, 2)) == 140    # a 70B model needs about 140 GB: more than one GPU
```

**Memory for weights = parameters × bytes per parameter.** This is why large models need several GPUs and why **quantization** (storing weights in 8 or 4 bits) makes models fit on smaller hardware at a small quality cost.

**Mixture of experts (MoE).** Some models have many "expert" feed-forward blocks and **route each token to only a few of them**. The model has a large **total** parameter count (knowledge capacity, and memory to hold it) but a smaller **active** count per token (compute per token). Total parameters set memory needs, active parameters set speed.

### 4.6 What limits context length

Attention compares **every token with every earlier token**, so the compute and memory for attention **grow with the square of the sequence length** in the basic form. Doubling the context roughly **quadruples** the attention work. Real systems use optimizations (efficient attention kernels, sparse or sliding-window patterns, caching) to push context to hundreds of thousands or millions of tokens, but **longer context still costs more and is slower**, and models are typically **less reliable at using information buried in the middle** of very long inputs. Chapter 9 covers this in depth.

### 4.7 How to think

1. **Attention is a soft lookup:** "which earlier tokens matter for this one?" Everything the model can use must be **inside the context** for it to attend to.
2. **Layers refine representations.** Early layers capture simple patterns, later layers capture more abstract ones.
3. **Size means capacity and cost.** More parameters generally give more capability, and more memory and compute. A smaller model can be enough for narrow tasks.
4. **The prompt is the model's whole world for this call.** Order, clarity, and what is included all affect attention.

### 4.8 Traps

- Imagining the model as "searching its memory". It computes a new representation of the whole input every time.
- Assuming parameters count equals quality. Training data, training method, and size together matter.
- Forgetting that **MoE** models need memory for **all** experts.
- Assuming long context is fully usable. Test retrieval from the middle of long inputs on your own task.

### 4.9 Practice (with answers)

1. In the attention example, what happens to the weights if the query is `[0, 1]`? *Answer:* Weights flip toward key 1, so the output moves toward value 1: weights of about `[0.33, 0.67]`.
2. A model has 40 layers and d_model of 5,120 and a vocabulary of 100,000. Approximate parameters? *Answer:* 12 × 40 × 5120² = 12 × 40 × 26,214,400 = 12,582,912,000, plus 100,000 × 5,120 = 512,000,000, total about **13.1 billion**.
3. Memory for those weights in 16-bit? *Answer:* about 26 GB.
4. Why does a causal mask exist? *Answer:* So training and generation both predict each token **without seeing the future**, matching how text is generated one token at a time.

### 4.10 Interview questions

1. **Explain attention in a few sentences.** (Each token forms a query, compares it with keys of other tokens, turns scores into weights with softmax, and takes a weighted sum of values.)
2. **Why does context length make models slow and costly?** (Attention scales quadratically in the basic form, and the cached state grows with length.)
3. **What is a decoder-only transformer?** (A stack of causal self-attention and feed-forward layers that predicts the next token.)
4. **What is a mixture-of-experts model?** (Routes each token to a few expert blocks, so total parameters are large but active parameters per token are fewer.)
5. **How much memory does a 70B model need?** (About 140 GB for 16-bit weights, less with quantization, plus memory for the KV cache.)

### 4.11 Recap

A transformer is a stack of **attention** (tokens look at earlier tokens, weighted by relevance) and **feed-forward** layers, ending in a probability for the next token. Parameters set capacity and memory. Attention cost grows with context, so long context is expensive. A causal mask keeps each position from seeing the future.

---

## Checkpoint for Part 1

**Check yourself (answers below).**

1. Describe the generation loop in four steps.
2. Where does a chatbot's "memory" of the conversation live?
3. Why can't a model reliably count the letters in a word, and what is the fix?
4. How many tokens is a 1,500-word English document, roughly?
5. What does an embedding model return, and how do you compare two results?
6. Why must you never mix embeddings from two different models?
7. What does the softmax in attention produce?
8. Why is a 7B-parameter model about 14 GB in 16-bit?
9. What is the difference between total and active parameters?

**Answers.**

1. Predict a distribution over the next token, choose one, append it to the input, repeat until a stop.
2. In your application, which resends the history on every call. The model is stateless.
3. It sees tokens, not characters. Use code or a tool for exact character work.
4. About 1,500 / 0.75 = 2,000 tokens.
5. One vector per text. Compare with cosine similarity (or dot product on normalized vectors).
6. Each model has its own coordinate system, so distances across models are meaningless.
7. Positive weights over the context positions that sum to 1.
8. 7 billion × 2 bytes = 14 GB.
9. Total is every parameter (sets memory). Active is what is used per token in a mixture-of-experts model (sets compute).

**Next: Part 2 explains how these models are trained and how the landscape of models is organized.**

# Part 2: Finding the right text

*Part 2 of 6 of "RAG: The Complete Book". Read Part 1 first.*

---

## How to use this part

Retrieval is the **ceiling of a RAG system**: the model cannot use evidence it was never shown. This part covers every stage between the user's question and the passages that go into the prompt: embeddings and vector indexes, keyword search, hybrid fusion, query understanding, reranking, and advanced patterns for hard questions.

**About the stand-ins.** The code uses a **bag-of-words "embedding"** that matches words (plus a tiny synonym table that pretends to be semantic understanding), and exact scoring formulas (BM25, reciprocal rank fusion, MMR). The scoring formulas are the real ones. The embedding is a transparent toy that lets you **see** mechanisms without a model. A real embedding model captures meaning far better than word overlap, and also has failure modes the toy cannot show, which the text explains.

---

## Contents

6. Embeddings and vector indexes
7. Keyword search and hybrid retrieval
8. Query understanding
9. Reranking and the funnel
10. Advanced retrieval patterns

(Chapter numbers continue from Part 1.)

---

## Chapter 6: Embeddings and vector indexes

### 6.1 Why this matters

Dense (vector) retrieval is what lets "get my money back" find "refund policy". The choice of embedding model and index shapes recall, latency, memory, and cost. Most teams pick a model by a leaderboard and an index by a tutorial, then wonder why recall is mediocre on their documents.

### 6.2 Try it first

You embed 50 million chunks with 1,024 dimensions as 32-bit floats. How much memory do the vectors alone need? Is a single machine realistic? What two techniques reduce it, and what do they cost? (Compare with 6.4.)

### 6.3 The idea in plain words

An **embedding model** maps text to a vector so that **similar meaning gives nearby vectors** (LLM book, Chapter 3). Retrieval embeds the query and returns the **nearest chunk vectors**. Three practical questions:

1. **Which embedding model** gives good recall on **my** documents and queries?
2. **How do I search millions of vectors quickly?** (An index.)
3. **How do I combine search with filters** (tenant, permissions, date) correctly?

### 6.4 Choosing an embedding model

| Criterion | Why it matters |
|---|---|
| **Quality on your data** | the only number that counts: measure recall at k on **your** questions |
| **Languages** | multilingual corpora need multilingual models, and many models are weak outside English |
| **Domain** | legal, medical, code, and product-specific jargon may need a domain model or fine-tuning |
| **Maximum input length** | chunks longer than the limit are silently truncated |
| **Dimensions** | more dimensions can mean better quality but cost memory and speed. Some models support **truncating dimensions** (Matryoshka-style) with a small quality loss |
| **Query versus document handling** | some models need **different prefixes or instructions** for queries and documents (asymmetric). Use the documented ones |
| **Cost and latency** | API price per token versus running your own, and embedding speed during backfills |
| **Hosting and privacy** | can the data leave your environment? |
| **Stability** | versions change, and **changing models means re-embedding everything** |

**Public benchmark leaderboards** (for example, retrieval benchmarks across many datasets) are good for **building a shortlist**, not for deciding. Evaluate 2 to 4 candidates on a labeled set from your own corpus (Chapter 16).

**Types of retrieval representations:**
- **Dense single-vector** (one vector per chunk): the default. Fast and compact.
- **Sparse learned** (weighted terms from a model, in the spirit of keyword search but with expansion): good with exact terms and mixes well with dense.
- **Multi-vector or late interaction** (one vector per token, matched at query time): often more accurate, more storage and compute.

**Fine-tuning embeddings** on your own (query, relevant passage) pairs can lift recall noticeably for specialized domains. It requires labeled pairs (from logs, or generated and filtered) and a held-out evaluation. Do it **after** you have fixed extraction, chunking, and hybrid search.

### 6.5 The toy embedding and exact search

```python
import math
import re
from collections import Counter

STOP = {"the", "a", "an", "is", "are", "of", "to", "for", "and", "in", "on", "do", "does", "how", "what",
        "who", "my", "i", "can", "we", "you", "it", "this", "that", "be", "by", "with", "at", "take", "takes",
        "within", "after", "over"}
SYN = {"money": "refund", "return": "refund", "returns": "refund"}      # pretends to be "semantic" knowledge


def stem(w: str) -> str:
    return w[:-1] if len(w) > 3 and w.endswith("s") else w


def embed_tokens(text: str) -> list[str]:
    out = []
    for w in re.findall(r"[a-z0-9]+", text.lower()):
        if w in STOP:
            continue
        w = stem(w)
        out.append(SYN.get(w, w))
    return out


def embed(text: str) -> dict[str, float]:
    counts = Counter(embed_tokens(text))
    norm = math.sqrt(sum(v * v for v in counts.values())) or 1.0
    return {t: v / norm for t, v in counts.items()}


def cosine(a: dict[str, float], b: dict[str, float]) -> float:
    return sum(v * b.get(k, 0.0) for k, v in a.items())


def top_k(query: str, docs: list[str], k: int = 2) -> list[int]:
    q = embed(query)
    scored = sorted(range(len(docs)), key=lambda i: (-cosine(q, embed(docs[i])), i))
    return [i for i in scored[:k] if cosine(q, embed(docs[i])) > 0]


docs = ["refund policy damaged items", "shipping times and costs", "refund timeline five days"]
assert top_k("money back", docs) == [0, 2]            # "money" pretends to be understood as "refund"
assert top_k("customer support phone", docs) == []    # nothing matches at all
assert round(cosine(embed("refund"), embed("refund")), 6) == 1.0
```

(Exact search compares the query with **every** vector. That is fine for thousands of chunks, and too slow for millions.)

### 6.6 Approximate nearest neighbor (ANN) indexes

For large collections, an **ANN index** finds *nearly* the best neighbors much faster, trading a little recall for large speedups.

| Index family | Idea | Knobs | Notes |
|---|---|---|---|
| **Flat (exact)** | compare with all vectors | none | perfect recall, slow at scale |
| **HNSW** (graph) | a layered graph of neighbors, searched greedily from the top layer | `M` (links per node), `efConstruction`, `efSearch` | very common, high recall and speed, memory-hungry, updates are fine, deletions are awkward |
| **IVF** (clusters) | cluster vectors, search only the nearest clusters | number of clusters, `nprobe` (clusters searched) | smaller memory, needs training on data |
| **PQ and quantization** | compress vectors (product quantization, 8-bit or binary) | code size | big memory savings, some accuracy loss, often followed by re-scoring with full vectors |
| **Disk-based graphs** | keep most data on SSD | cache settings | huge collections on cheaper hardware |

**The core trade-off triangle: recall, latency, memory.** You can increase search effort (`efSearch`, `nprobe`) to raise recall at higher latency. Measure **recall of the ANN index against exact search** on a sample, in addition to the end-to-end metrics.

Here is the IVF idea in a tiny 2-dimensional example, showing **how approximation misses a true neighbor**:

```python
def dist(p, q):
    return math.dist(p, q)


points = {"A": (0, 0), "B": (1, 0), "C": (4, 0), "D": (5, 0), "E": (2.4, 0)}
centroids = {"c1": (0.5, 0), "c2": (4.5, 0)}
assigned = {c: [] for c in centroids}
for name, p in points.items():                       # assign each point to its nearest centroid
    nearest = min(centroids, key=lambda c: dist(p, centroids[c]))
    assigned[nearest].append(name)
assert assigned == {"c1": ["A", "B", "E"], "c2": ["C", "D"]}


def ivf_search(q, nprobe: int) -> str:
    probed = sorted(centroids, key=lambda c: dist(q, centroids[c]))[:nprobe]
    candidates = [n for c in probed for n in assigned[c]]
    return min(candidates, key=lambda n: dist(q, points[n]))


q = (2.7, 0)
exact = min(points, key=lambda n: dist(q, points[n]))
assert exact == "E"                                  # the true nearest neighbor
assert ivf_search(q, nprobe=1) == "C"                # searched only the closest cluster, and missed E
assert ivf_search(q, nprobe=2) == "E"                # searching more clusters recovers it
```

The query sat near the border between two clusters, and its true neighbor lived in the other one. That is why **`nprobe` and `efSearch` matter**, and why recall must be measured.

### 6.7 Memory and cost math

```python
def vector_gb(n: int, dim: int, bytes_per_value: float) -> float:
    return n * dim * bytes_per_value / 1e9


def hnsw_graph_gb(n: int, m: int, bytes_per_link: int = 4) -> float:
    return n * m * 2 * bytes_per_link / 1e9           # a rough estimate of link storage


n, dim = 50_000_000, 1024
assert vector_gb(n, dim, 4) == 204.8                  # 32-bit floats
assert vector_gb(n, dim, 1) == 51.2                   # 8-bit quantization
assert vector_gb(n, dim, 1 / 8) == 6.4                # binary (1 bit per dimension)
assert hnsw_graph_gb(n, 16) == 6.4                    # plus a graph overhead for HNSW
```

**The answer to the "try it first" question:** about **205 GB** for the vectors alone, plus index overhead, which is large for one machine's RAM. Two reductions: **quantization** (8-bit gives about a quarter of the memory, binary far less, with some accuracy loss, usually recovered by re-scoring the top candidates with the full vectors) and **fewer dimensions** (truncate if the model supports it, with a quality check). Others: **shard** by tenant or hash across machines, keep **cold data on disk-based indexes**, and **do not embed text you will never retrieve** (boilerplate, duplicates).

### 6.8 Filtering and vector search

You nearly always need **filters** (tenant, permissions, language, date, document status). How the filter combines with ANN matters:

| Approach | How | Problem |
|---|---|---|
| **Post-filter** | find the top k by similarity, then drop the ones that fail the filter | may return **fewer than k, or none**, when most top hits are filtered out |
| **Pre-filter** | restrict to allowed vectors first, then search | exact but can be slow if the filter is very selective and the index cannot skip |
| **In-index filtered search** | the index applies the filter during graph or cluster traversal | the practical default in modern engines, can still lose recall for very restrictive filters |
| **Partition by filter** | separate index per tenant or large category | strong isolation and speed, many small indexes to manage |

**For permissions, the filter must be applied inside the search (or by partition), never after generation,** and you must **test** that restrictive filters still return enough results (Chapter 18).

### 6.9 Similarity scores and thresholds

- **Scores are relative.** A cosine of 0.78 means different things for different models and queries. Compare **within** one query's results.
- **Normalization:** with unit-length vectors, cosine, dot product, and (monotonically) Euclidean distance rank identically. Match your index's metric to your model's training.
- **Thresholds** (for "nothing relevant found") must be **calibrated on labeled data** per model and corpus, and recalibrated when the model changes (Chapter 13).
- **Do not return k results just because you asked for k.** Weak results lower answer quality. Combine rank with a score or reranker cutoff.

### 6.10 Where embeddings fail (and what the toy cannot show)

| Failure | Example | Mitigation |
|---|---|---|
| **Exact identifiers** | error code `E-4471`, SKU, ticket id | keyword or hybrid search (Chapter 7) |
| **Negation and polarity** | "refund allowed" versus "refund not allowed" embed close | reranker, careful reading in generation, evaluation on negation cases |
| **Numbers and units** | "under 50 dollars" versus "over 50 dollars" | structured filters and query understanding |
| **Rare jargon or new terms** | internal project names | glossaries, hybrid, fine-tuned or domain embeddings |
| **Long, multi-topic chunks** | one vector averages several topics | smaller, focused chunks |
| **Short ambiguous queries** | "policy" | query rewriting, clarification |
| **Query versus document style gap** | users ask questions, documents state facts | asymmetric models, hypothetical questions or HyDE (Chapter 8 and 10) |
| **Language mismatch** | query in one language, documents in another | multilingual embeddings, or translate |
| **Out-of-domain drift** | a general model on specialized text | fine-tune or switch model, check on your data |

### 6.11 How to think

1. **Measure on your own queries.** Build 50 to 200 question and source-chunk pairs first.
2. **Treat embeddings as one signal,** not the retrieval system.
3. **Plan for model changes:** store the model version, support parallel indexes.
4. **Budget memory early.** Index size drives hardware cost.
5. **Measure the ANN's recall,** separately from the model's quality.

### 6.12 Traps

- Choosing the top leaderboard model without testing on your documents.
- Mixing vectors from two models or two versions in one index.
- Forgetting query and document prefixes required by the model.
- Silent truncation of long chunks.
- Setting ANN parameters once and never measuring recall.
- Post-filtering that returns zero results for restrictive filters.
- Comparing scores across queries as if they were probabilities.
- Embedding duplicate and boilerplate text.

### 6.13 Practice (with answers)

1. 10 million chunks, 768 dimensions, 32-bit floats. Memory? *Answer:* 10e6 × 768 × 4 = 30.72 GB.
2. In the IVF example, what happens at `nprobe=3` with 2 clusters? *Answer:* Same as probing all clusters: exact results.
3. Why must query and documents use the same model? *Answer:* Their vectors must live in the same space for distances to mean anything.
4. A restrictive filter keeps 0.1% of the vectors. Which filtering approach risks returning too few results? *Answer:* Post-filtering (and some in-graph filtering). Prefer partitioning or an engine with filtered search, and test.

### 6.14 Scenario questions

**S23. "Vector search finds topically similar but wrong passages (a different product's policy)."**
*Answer:* Embeddings capture topic, not scope. Add metadata filters (product, country), prepend scope to chunks (title and heading path), use hybrid search for product names, and add a reranker. Check chunks for missing context.

**S24. "Users search error codes and get random results."**
*Answer:* Dense embeddings blur identifiers. Add keyword (BM25) search and fuse, and use field-specific exact matching for codes.

**S25. "Recall dropped after we moved to a quantized index."**
*Answer:* Quantization lost accuracy. Measure ANN recall versus exact, raise the candidate count and **re-score top candidates with full-precision vectors**, or use a less aggressive quantization.

**S26. "We switched embedding models and some queries got worse."**
*Answer:* Expected on some queries. Compare per-slice on the golden set (query type, language, document type), tune thresholds (score scales changed), consider hybrid, and decide with the evaluation, not the average alone.

**S27. "Our multilingual users ask in Spanish about English documents."**
*Answer:* Use a multilingual embedding model (cross-lingual retrieval), evaluate on Spanish queries, consider translating queries, and keep the answer language controlled in the prompt.

**S28. "Filtered queries for a small tenant return nothing, though documents exist."**
*Answer:* Post-filtering after top-k from a huge shared index. Use per-tenant partitions or filtered search, and raise the candidate pool, then test with small tenants.

### 6.15 Interview questions

1. **How do you choose an embedding model?** (Shortlist from benchmarks, then evaluate on your own labeled queries. Consider language, domain, input length, dimensions, cost, and privacy.)
2. **What is HNSW and what are its parameters?** (A layered neighbor graph with `M`, `efConstruction`, and `efSearch`, trading recall, latency, and memory.)
3. **How do you reduce vector storage costs?** (Quantization, dimension truncation, deduplication, tiering, and partitioning.)
4. **What happens when you change the embedding model?** (Re-embed everything, build a parallel index, evaluate, switch.)
5. **Why use hybrid rather than vector-only search?** (Dense misses exact terms and identifiers, and sparse misses paraphrase.)
6. **How do filters interact with ANN search?** (Pre, post, or in-index filtering, with recall and result-count risks for restrictive filters.)

### 6.16 Recap

Pick the embedding model by **evaluating on your data**, and know its **input limit, language coverage, and query/document conventions**. Use an **ANN index** for scale and **measure its recall**. Mind **memory** (quantize, truncate, partition) and **filtering** (inside the search). Embeddings are **one signal**, weak on identifiers, negation, and numbers.

---

## Chapter 7: Keyword search and hybrid retrieval

### 7.1 Why this matters

Keyword search is old, cheap, and **excellent at exactly what embeddings are bad at**: rare terms, names, codes, and quoted phrases. Embeddings are excellent at paraphrase, which keyword search cannot do. **Hybrid retrieval combines them**, and it is one of the most reliable improvements you can make to a RAG system.

### 7.2 Try it first

A user asks "error E-4471 payment declined". The right chunk says "Error E-4471 means the card issuer rejected the transaction". Another chunk, about "payment failures in general", is semantically closer to the question overall. Which retrieval method finds the right chunk first, and which finds the general one? Now the user asks "how do I get my money back". Which method wins? (Compare with 7.4.)

### 7.3 How keyword search works

An **inverted index** maps each **term** to the list of documents containing it (like the index at the back of a book). To search, look up each query term and score the documents that contain them.

**BM25** is the standard scoring function. Intuition:

- **Term frequency:** a document that mentions the term more is more relevant (with diminishing returns).
- **Inverse document frequency (IDF):** **rare terms matter more** than common ones. "E4471" is rare, "payment" is common.
- **Length normalization:** a match in a short document counts more than the same match in a very long one.

With `k1` controlling term-frequency saturation (about 1.2 to 2) and `b` controlling length normalization (about 0.75):

score(q, d) = Σ over query terms t of IDF(t) × tf × (k1 + 1) / (tf + k1 × (1 − b + b × len(d) / avglen))

```python
import math
import re
from collections import Counter

STOP = {"the", "a", "an", "is", "are", "of", "to", "for", "and", "in", "on", "do", "does", "how", "what",
        "who", "my", "i", "can", "we", "you", "it", "this", "that", "be", "by", "with", "at", "take", "takes",
        "within", "after", "over"}
SYN = {"money": "refund", "return": "refund", "returns": "refund"}


def stem(w: str) -> str:
    return w[:-1] if len(w) > 3 and w.endswith("s") else w


def bm25_tokens(text: str) -> list[str]:                  # lexical: no synonym knowledge
    return [stem(w) for w in re.findall(r"[a-z0-9]+", text.lower()) if w not in STOP]


def embed_tokens(text: str) -> list[str]:                 # "semantic" stand-in: with synonyms
    return [SYN.get(t, t) for t in bm25_tokens(text)]


class BM25:
    def __init__(self, docs: list[list[str]], k1: float = 1.5, b: float = 0.75) -> None:
        self.docs, self.k1, self.b = docs, k1, b
        self.n = len(docs)
        self.avgdl = sum(len(d) for d in docs) / self.n
        self.df: Counter = Counter()
        for d in docs:
            for t in set(d):
                self.df[t] += 1

    def idf(self, t: str) -> float:
        n_t = self.df.get(t, 0)
        return math.log(1 + (self.n - n_t + 0.5) / (n_t + 0.5))

    def score(self, query: list[str], i: int) -> float:
        tf, dl, s = Counter(self.docs[i]), len(self.docs[i]), 0.0
        for t in query:
            if t in tf:
                f = tf[t]
                s += self.idf(t) * f * (self.k1 + 1) / (f + self.k1 * (1 - self.b + self.b * dl / self.avgdl))
        return s

    def rank(self, query: list[str]) -> list[int]:
        scored = sorted(((self.score(query, i), i) for i in range(self.n)), key=lambda p: (-p[0], p[1]))
        return [i for s, i in scored if s > 0]


texts = ["refund policy damaged items", "shipping times and costs",
         "error e1234 means payment declined", "refund timeline five days"]
bm = BM25([bm25_tokens(t) for t in texts])

assert bm.rank(bm25_tokens("E1234")) == [2]                       # an exact code: only one document has it
assert sorted(bm.rank(bm25_tokens("refund"))) == [0, 3]
assert bm.rank(bm25_tokens("refund damaged"))[0] == 0             # matching two terms beats matching one
assert bm.rank(bm25_tokens("money back")) == []                   # vocabulary mismatch: no shared words
assert bm.idf("e1234") > bm.idf("refund")                         # rarer terms get more weight
```

The last two assertions show both sides: BM25 **nails exact codes and weighs rare terms heavily**, and **finds nothing** when the user's words differ from the document's words.

### 7.4 Answers to the "try it first" question

For "error E-4471 payment declined", **keyword search** ranks the exact-code chunk first because the rare token carries a large IDF weight, while **dense search** may favor the general payment-failure chunk. For "how do I get my money back", **dense search** wins because the right chunk shares meaning ("refund") but not words, and BM25 finds nothing. **You need both.**

### 7.5 Text analysis details that matter

Keyword quality depends on **how text is turned into terms** (the analyzer):

- **Lowercasing and Unicode normalization.**
- **Tokenization rules:** how to treat `E-4471`, `user@example.com`, `v2.3.1`, and `C++`. Wrong rules break exact matches. Index identifiers in a **keyword (untokenized) field** too.
- **Stemming or lemmatization:** "refunds" matches "refund". Language-specific, and can over-merge.
- **Stop words:** removing "the" saves space but can hurt phrases ("to be or not to be"). Modern setups often keep them and rely on IDF.
- **Synonyms and acronym expansion:** from a **curated glossary** ("PTO" equals "paid time off").
- **Language analyzers:** separate handling per language, especially for languages without spaces.
- **Fields and boosts:** match in the **title** or heading counts more than in the body.
- **Phrase and proximity matching:** quoted phrases, words near each other.
- **Fuzzy matching:** tolerate typos for names and terms, carefully (it can add noise).

### 7.6 Fusing results (hybrid)

Run **keyword** and **vector** search in parallel, each returning a ranked list, then **fuse**. The scores are on **different scales**, so adding them is unreliable. Two robust choices:

**Reciprocal rank fusion (RRF):** each list gives a document the score 1 / (k + rank), where k is about 60, and the scores are added. It needs no score calibration, and documents ranked well in **both** lists rise.

**Weighted score fusion:** normalize each list's scores (for example min-max) and combine with weights. More tunable and more fragile.

```python
def rrf(rankings: list[list[int]], k: int = 60, weights: list[float] | None = None) -> list[int]:
    weights = weights or [1.0] * len(rankings)
    scores: dict[int, float] = {}
    for w, ranking in zip(weights, rankings):
        for rank, doc in enumerate(ranking, start=1):
            scores[doc] = scores.get(doc, 0.0) + w / (k + rank)
    return sorted(scores, key=lambda d: (-scores[d], d))


def cosine(a: dict, b: dict) -> float:
    return sum(v * b.get(k, 0.0) for k, v in a.items())


def vec(text: str) -> dict[str, float]:
    counts = Counter(embed_tokens(text))
    norm = math.sqrt(sum(v * v for v in counts.values())) or 1.0
    return {t: v / norm for t, v in counts.items()}


def vector_rank(query: str) -> list[int]:
    q = vec(query)
    scored = sorted(range(len(texts)), key=lambda i: (-cosine(q, vec(texts[i])), i))
    return [i for i in scored if cosine(q, vec(texts[i])) > 0]


def hybrid(query: str, weights: list[float] | None = None) -> list[int]:
    return rrf([bm.rank(bm25_tokens(query)), vector_rank(query)], weights=weights)


assert rrf([[0, 1, 2], [1, 2, 3]]) == [1, 2, 0, 3]                # documents in both lists win
assert hybrid("money back") == [0, 3]                              # the vector side rescues a vocabulary mismatch
assert hybrid("e1234") == [2]                                      # the keyword side finds the exact code
assert hybrid("refund damaged")[0] == 0


def fusion_weights(query: str) -> list[float]:
    """[keyword weight, vector weight]. Identifier-like queries lean on keyword search."""
    has_code = re.search(r"[a-z]+-?\d+|\d+-?[a-z]+", query.lower()) is not None
    return [0.7, 0.3] if has_code else [0.4, 0.6]


assert fusion_weights("error E1234") == [0.7, 0.3]
assert fusion_weights("how long do refunds take") == [0.4, 0.6]
```

**Tuning hybrid:** the rank constant k (smaller emphasizes top ranks), the weights (by query type), and **how many candidates** each retriever contributes (30 to 100 is common) before reranking. **Evaluate** keyword-only, vector-only, and hybrid on your golden set, **per query type**.

### 7.7 When hybrid helps most

- Product names, SKUs, error codes, and legal citations.
- Mixed vocabulary (users paraphrase, documents are technical).
- Acronyms and internal jargon.
- Corpora with many near-topic documents that differ in **specific terms**.
- Code and logs.

It helps less when the corpus is small and uniform, or queries are always natural-language paraphrases of a handful of topics.

### 7.8 How to think

1. **Start hybrid.** The cost is small and the gains on exact terms are large.
2. **Treat the analyzer as a first-class component.** Test how your identifiers tokenize.
3. **Use fusion by rank (RRF) first,** then tune weights if evidence says so.
4. **Retrieve wide (50 to 100), rerank narrow** (Chapter 9).
5. **Evaluate per query type** to see where each retriever earns its place.

### 7.9 Traps

- Tokenizers that split `E-4471` into `E` and `4471`, so the code never matches.
- Fusing raw scores from different scales.
- Removing stop words or stemming so aggressively that meaning is lost.
- Indexing metadata fields as text and getting accidental matches.
- Keeping a stale keyword index while the vector index is fresh (or the reverse). **Both must update together.**
- Assuming BM25 is obsolete. It remains a strong baseline.

### 7.10 Practice (with answers)

1. Fuse `[3, 7, 9]` (keyword) and `[7, 3, 5]` (vector) with RRF (k = 60). Which document is first? *Answer:* Doc 3 scores 1/61 + 1/62 = 0.03252, and doc 7 scores 1/62 + 1/61 = 0.03252: a tie, broken by the lower id, so **3** first in our function.
2. Why is IDF useful? *Answer:* Rare terms discriminate between documents, so they should weigh more than common ones.
3. A query "C++ templates" retrieves nothing relevant from keyword search. Likely cause? *Answer:* The tokenizer dropped the plus signs, leaving "c", which is a very common token. Use an analyzer that preserves such tokens, or a keyword field.
4. When would you weight keyword search higher? *Answer:* For queries containing identifiers, codes, or quoted phrases.

### 7.11 Scenario questions

**S29. "Our assistant cannot find documents by ticket number."**
*Answer:* Dense search blurs numbers. Add keyword search with an analyzer that preserves identifiers (and an exact-match field), plus a rule to route identifier-like queries to exact lookup.

**S30. "Hybrid made things worse on some questions."**
*Answer:* Check by query type. Perhaps keyword search is matching generic words and pushing noise up. Adjust weights, remove noisy fields from the keyword index, add stop-word handling or minimum-should-match, and evaluate before and after on the same set.

**S31. "Searching 'PTO policy' returns nothing but 'paid time off policy' works."**
*Answer:* Vocabulary mismatch for an acronym. Add a glossary expansion at query time (and optionally at index time), and rely on the vector side for paraphrase.

**S32. "Keyword results show an old version of a document that vector search no longer returns."**
*Answer:* The two indexes are out of sync (the keyword index did not receive the deletion or update). Drive both from the same change events, and check status filters on both.

**S33. "Users paste a whole sentence from a document and expect an exact match."**
*Answer:* Support phrase search or an exact-substring step for long quoted queries, and boost exact-phrase matches.

### 7.12 Interview questions

1. **What is BM25?** (A keyword scoring function based on term frequency, inverse document frequency, and length normalization.)
2. **Why hybrid search?** (Keyword search handles exact terms, dense search handles paraphrase, and fusion gets both.)
3. **What is reciprocal rank fusion and why use it?** (Sum 1/(k + rank) across lists, which avoids calibrating incompatible score scales.)
4. **How do you handle acronyms and jargon?** (Curated glossary expansion, synonym handling, hybrid search, and possibly fine-tuned embeddings.)
5. **What goes wrong with identifier search?** (Tokenization splits them, and dense embeddings blur them.)

### 7.13 Recap

**BM25** rewards rare, matching terms and fails on vocabulary mismatch. **Dense** retrieval handles paraphrase and blurs identifiers. **Hybrid with rank fusion** gets both, and the **analyzer** (tokenization, stemming, synonyms, fields) deserves real attention. Keep both indexes in sync, retrieve wide, and rerank.

---

## Chapter 8: Query understanding

### 8.1 Why this matters

Users do not write good search queries. They ask follow-ups ("what about for Germany?"), use pronouns, make typos, bundle several questions, and expect filters to be understood ("last year's policy"). **A large share of retrieval failures are really query failures.** A small amount of query processing can fix many of them.

### 8.2 Try it first

A chat goes: "What is the parental leave policy?" ... answer ... "And for contractors?" What does the retrieval system receive for the second turn, and why does it fail? What **one** transformation fixes it? (Compare with 8.4.)

### 8.3 Problems and their fixes

| Problem | Example | Technique |
|---|---|---|
| **Follow-up or pronoun** | "and for contractors?" | **condense** into a standalone question using the history |
| **Vocabulary mismatch** | "get my money back" vs "refund" | expansion, synonyms, HyDE, hybrid search |
| **Ambiguity** | "policy" | ask a clarifying question, or retrieve broadly and let the user choose |
| **Multi-part question** | "compare plan A and B pricing and limits" | **decompose** into sub-queries |
| **Implicit filters** | "last year's policy for Germany" | **extract filters** (date, country, product) from the query |
| **Typos and acronyms** | "refnd polcy", "PTO" | spelling correction, glossary |
| **Wrong question type** | "how many tickets last month?" | **route** to SQL or analytics, not retrieval |
| **Out of scope or small talk** | "hello", "what is the weather" | route to a simple response, skip retrieval |
| **Language mismatch** | Spanish query, English documents | multilingual embeddings or translation |
| **Very long input** | a pasted email with a question buried in it | extract the actual question first |

### 8.4 The answer to the "try it first" question

The retriever receives only **"And for contractors?"**, which has **no topic**, so it matches random text about contractors. The fix is **query condensation**: rewrite using the conversation into a standalone query, "What is the parental leave policy for contractors?" (Chapter 14 covers conversations in more depth.)

### 8.5 Techniques in detail

**Condensation (rewriting with history).** A model turns (history, latest message) into one standalone query. Use a **small, fast model** with a strict instruction: keep all names, numbers, and constraints, add the needed context, and output only the query. **Verify** the rewrite does not drop entities from the original:

```python
def preserves_entities(original: str, rewritten: str) -> bool:
    """Capitalized words and numbers in the original must survive the rewrite."""
    must_keep = re.findall(r"\b(?:[A-Z][a-zA-Z0-9-]+|\d+)\b", original)
    return all(tok.lower() in rewritten.lower() for tok in must_keep)


assert preserves_entities("what about Contractors in Germany?", "parental leave policy for Contractors in Germany")
assert not preserves_entities("what about Contractors in Germany?", "parental leave policy for employees")
```

**Expansion.** Add synonyms or related terms (from a glossary, a thesaurus, or a model). **Multi-query:** generate several paraphrases, retrieve for each, and fuse results (with RRF). Raises recall, costs more calls, and can add noise.

**HyDE (hypothetical document embeddings).** Ask a model to **write a short hypothetical answer**, and embed **that** instead of the question. Answers look more like documents than questions do. Helps with the query and document style gap. Risk: the hypothetical answer may contain **wrong facts that steer retrieval**, so use it as one extra retriever, fused with the normal one.

**Step-back queries.** For a very specific question, also retrieve for a **more general question** ("What is the refund policy?") to find governing context.

**Decomposition.** Split a multi-part question into sub-questions, retrieve for each, and merge. Required for comparisons and multi-hop questions (Chapter 10).

**Self-query (filter extraction).** Pull structured constraints from the question and apply them as **metadata filters**, while the rest becomes the semantic query. Always have a **fallback** when a filter finds nothing, and never let extracted values bypass **security filters**, which come from the session.

```python
COUNTRIES = {"germany", "france", "spain", "india"}


def extract_filters(query: str) -> dict:
    q = query.lower()
    filters: dict = {}
    countries = [c for c in COUNTRIES if re.search(rf"\b{c}\b", q)]
    if countries:
        filters["country"] = sorted(countries)
    year = re.search(r"\b(20\d\d)\b", q)
    if year:
        filters["year"] = int(year.group(1))
    return filters


assert extract_filters("parental leave in Germany for 2024") == {"country": ["germany"], "year": 2024}
assert extract_filters("what is the refund policy") == {}
```

**Routing.** Classify the query and send it to the right place: **retrieval** for knowledge questions, **SQL or analytics** for counts and aggregates, a **specific index** (HR versus engineering docs), **an API** for live data, or a **canned response** for small talk. Start with **rules**, move to a small classifier or model when needed, and always **measure routing accuracy**:

```python
def route(query: str) -> str:
    q = query.lower().strip()
    if re.fullmatch(r"(hi|hello|hey|thanks|thank you)[!. ]*", q):
        return "smalltalk"
    if re.search(r"\b(how many|count of|average|total number|sum of)\b", q):
        return "analytics"
    return "retrieval"


assert route("Hello!") == "smalltalk"
assert route("How many tickets were opened last month?") == "analytics"
assert route("What is the refund window for damaged items?") == "retrieval"
```

**Spelling and normalization.** Correct typos (carefully, since correcting a product name wrongly is worse than leaving it), expand acronyms from a glossary, normalize units and dates.

**Clarification.** If the query is too vague and retrieval confidence is low, **ask the user a question** instead of guessing. This is often the best product decision.

### 8.6 Costs and risks

- Every model call adds **latency and cost** to every query. Use small models, cache rewrites, and apply techniques **selectively** (only when the query needs them).
- Rewrites can **change meaning** or **drop constraints**. Log the original and rewritten queries, and evaluate rewrites.
- Extracted filters that are wrong **hide the right documents**. Prefer soft boosts to hard filters unless confident, or retry without the filter.

### 8.7 How to think

1. **Read real queries.** Sort 100 of them by type before choosing techniques.
2. **Apply the cheapest fix first** (glossary, filters, routing) before model-based rewriting.
3. **Never lose the original query.** Retrieve with both original and rewritten if unsure.
4. **Measure retrieval with and without each technique** on your set.
5. **Separate security filters from convenience filters.** Security comes from the session, never from the query text.

### 8.8 Traps

- Rewriting every query with a big model (slow, costly, sometimes harmful).
- Rewrites that drop negations or numbers.
- Filter extraction that mishandles synonyms and returns nothing.
- Letting a user's query text set the tenant or permission filter.
- HyDE generating a confidently wrong hypothetical answer that retrieves wrong passages.
- Treating all questions as retrieval questions.

### 8.9 Practice (with answers)

1. Rewrite "and what about the second one?" without history. *Answer:* It cannot be done: you need the history, or ask a clarifying question.
2. Which technique for "compare the Basic and Pro plans on price and limits"? *Answer:* Decomposition into sub-queries per plan (or per attribute), then merge.
3. Why keep the original query when using multi-query? *Answer:* A rewrite may drift, and the original often retrieves exactly what the user meant.
4. Is "How many orders shipped yesterday?" a retrieval question? *Answer:* No, route to a database query.

### 8.10 Scenario questions

**S34. "Follow-up questions get irrelevant answers, but first questions are fine."**
*Answer:* Missing condensation. Rewrite with the last few turns into a standalone query, verify entity preservation, and log both versions.

**S35. "The rewrite step sometimes turns 'not eligible' into 'eligible'."**
*Answer:* Rewriter dropped the negation. Tighten the rewrite instructions, use a better model for rewriting, add a check that negations and numbers survive, and test on negation cases. Consider retrieving with the original as well.

**S36. "Questions with 'Germany' return documents about France."**
*Answer:* Missing scope. Extract country filters (or boost), prepend scope to chunks, and ensure documents have country metadata. Retry without the filter if no results.

**S37. "Users ask 'how many open tickets?' and the assistant invents a number."**
*Answer:* An analytics question sent to retrieval. Route it to SQL or an analytics tool, and have the assistant say it cannot answer if no data source exists.

**S38. "Our query rewriting adds 800 ms and we cannot afford it."**
*Answer:* Apply it only when needed (a follow-up in a conversation, or low retrieval confidence), use a small fast model, cache results, and run it in parallel with an initial retrieval on the raw query.

### 8.11 Interview questions

1. **How do you handle follow-up questions in conversational RAG?** (Condense history and the new message into a standalone query, verify, and retrieve.)
2. **What is HyDE and when does it help?** (Embed a hypothetical answer to bridge query and document style. It helps with vocabulary and style mismatch, and risks steering by wrong facts.)
3. **How do you handle multi-part questions?** (Decompose, retrieve per part, merge, and generate with all evidence.)
4. **What is self-query?** (Extracting metadata filters from the natural-language question.)
5. **Why route queries?** (Not all questions are retrieval questions: aggregates, live data, and small talk need other paths.)

### 8.12 Recap

**Fix the query before blaming the index.** Condense follow-ups, expand with glossaries or multiple queries, decompose multi-part questions, extract filters, route non-retrieval questions, and clarify when unsure. Keep the original query, **verify rewrites**, and apply model-based steps selectively for cost.

---

## Chapter 9: Reranking and the funnel

### 9.1 Why this matters

First-stage retrieval is **fast but rough**: it must scan millions of chunks, so it compares compact vectors or term statistics. A **reranker** looks at the query and each candidate **together**, which is slower and much more accurate. The standard pattern is a **funnel**: retrieve wide, rerank narrow. It is one of the best accuracy-per-effort improvements in RAG.

### 9.2 Try it first

Your first stage returns 50 candidates. The right chunk is at rank 14, but you can only afford to send 5 chunks to the model. What happens, and what could rescue it? (Compare with 9.4.)

### 9.3 The idea in plain words

> **Picture: hiring.** The first stage is a resume screen (fast, based on keywords and summary). The reranker is a real interview (slow, but it reads the candidate against the actual job). You cannot interview a thousand applicants, so you screen, then interview the best fifty.

A **bi-encoder** (the embedding model) encodes the query and each chunk **separately**, so chunk vectors are precomputed. A **cross-encoder** (reranker) reads **query and chunk together** in one pass and outputs a relevance score. It can notice negation, qualifiers, and exact relations that a single vector cannot, but it must run **per candidate at query time**, so you limit it to the top 20 to 100.

### 9.4 The answer to the "try it first" question

With only 5 chunks sent, the right chunk at rank 14 is **never shown**, and the model answers from weaker evidence (often with a confident wrong answer). **Rerank the 50 candidates** with a stronger scorer, which can lift the rank-14 chunk into the top 5. Also check whether first-stage recall at 50 is high enough (it was: the chunk was in the 50), and track "rank of the gold chunk" as a metric.

### 9.5 The funnel in numbers

```text
corpus: millions of chunks
  -> stage 1 (hybrid retrieval): top 50 to 100      cost: milliseconds, recall-oriented
  -> stage 2 (reranker):          top 5 to 10        cost: 50 to 500 ms, precision-oriented
  -> stage 3 (context builder):  dedupe, order, budget, then to the model
```

**Choosing sizes:** the first stage's **recall at N** must be high (the right chunk must be inside the N). The reranker's **precision at K** decides what the model sees. Increase N until recall plateaus, and choose K from answer quality, context budget, and cost.

### 9.6 Kinds of rerankers

| Reranker | Notes |
|---|---|
| **Cross-encoder models** (trained to score query and passage) | fast enough for 50 to 100 candidates, strong default, check the input length limit |
| **LLM-based pointwise** (ask a model to rate each passage) | flexible, follows custom criteria, slower and costlier, scores can be inconsistent |
| **LLM-based listwise** (give the model the candidates and ask for a ranking) | can consider relations between passages, sensitive to order and length |
| **Rule and feature rerankers** (recency, authority, document type, exact-phrase match) | cheap, transparent, combine with model scores |
| **Learning to rank from feedback** | uses clicks, ratings, and expert labels, needs data |

**Typical extra signals added to the final score:** recency (for time-sensitive content), **source authority** (official policy over a forum post), document status (active over superseded), and **exact-match boosts**.

### 9.7 A toy reranker and the funnel

```python
import re

STOP = {"the", "a", "an", "is", "are", "of", "to", "for", "and", "in", "on", "do", "does", "how", "what",
        "who", "my", "i", "can", "we", "you", "it", "this", "that", "be", "by", "with", "at", "take", "takes",
        "within", "after", "over"}


def toks(text: str) -> list[str]:
    return [(w[:-1] if len(w) > 3 and w.endswith("s") else w)
            for w in re.findall(r"[a-z0-9]+", text.lower()) if w not in STOP]


def rerank(query: str, candidates: list[tuple[str, str]], k: int) -> list[str]:
    """candidates: (id, text) in first-stage order. Scores the share of query terms found in the text."""
    q = set(toks(query))
    scored = []
    for pos, (cid, text) in enumerate(candidates):
        overlap = len(q & set(toks(text))) / len(q)
        scored.append((-overlap, pos, cid))              # ties keep the first-stage order
    return [cid for _, _, cid in sorted(scored)[:k]]


first_stage = [
    ("x", "general refund policy overview"),
    ("y", "damaged items qualify for refund"),
    ("z", "shipping times"),
]
assert rerank("refund damaged items", first_stage, k=2) == ["y", "x"]   # y matches all three terms
```

A real cross-encoder understands meaning rather than overlap, but the **flow** is identical: take the first-stage list, rescore jointly, cut to the top K.

### 9.8 Diversity: avoiding five copies of the same chunk

After reranking, the top K can contain **near-duplicates**, which waste context and hide other useful evidence. **Maximal marginal relevance (MMR)** picks items that are **relevant but different from those already chosen**:

MMR score = λ × relevance − (1 − λ) × (highest similarity to anything already selected)

```python
def mmr(relevance: dict[str, float], sim: dict[frozenset, float], k: int, lam: float = 0.5) -> list[str]:
    selected: list[str] = []
    remaining = set(relevance)
    while remaining and len(selected) < k:
        def score(d: str) -> float:
            redundancy = max((sim[frozenset((d, s))] for s in selected), default=0.0)
            return lam * relevance[d] - (1 - lam) * redundancy
        best = max(sorted(remaining), key=score)
        selected.append(best)
        remaining.remove(best)
    return selected


relevance = {"a": 0.9, "b": 0.85, "c": 0.7}
sim = {frozenset(("a", "b")): 0.95, frozenset(("a", "c")): 0.1, frozenset(("b", "c")): 0.1}
assert mmr(relevance, sim, k=2) == ["a", "c"]       # b is almost a copy of a, so c is chosen instead
assert mmr(relevance, sim, k=2, lam=1.0) == ["a", "b"]   # with no diversity penalty, plain relevance order
```

(Diversity helps broad questions. For a precise fact, the near-duplicate may be the evidence you want, so keep the penalty mild.)

### 9.9 Score cutoffs

Reranker scores let you **drop weak candidates** rather than always sending K: keep results above a threshold (calibrated on labeled data), up to K. If **nothing** passes, treat the question as **unanswerable from the corpus** (Chapter 13). Never lower the threshold just to fill the prompt.

### 9.10 How to think

1. **Make stage 1 recall-oriented** (wide) and **stage 2 precision-oriented** (narrow).
2. **Measure both:** recall at N for stage 1, and precision or nDCG at K after reranking.
3. **Add a reranker when** recall at 50 is good but the right chunk is often below the cutoff.
4. **Watch latency:** rerank only as many as you need, and truncate long passages sensibly.
5. **Keep business signals explicit** (authority, status, recency) rather than hoping a model infers them.

### 9.11 Traps

- Reranking only 5 items (nothing to reorder) or 500 (too slow).
- A reranker with a short input limit truncating the part of the passage that holds the answer.
- Trusting reranker scores across queries as absolute.
- Using an LLM judge for reranking without controlling for position bias.
- Forgetting that permissions must be applied **before** reranking (never rerank forbidden content).
- Reranking after generation instead of before it.

### 9.12 Practice (with answers)

1. Stage 1 recall at 20 is 70%, at 50 is 92%, at 100 is 94%. What N would you choose? *Answer:* About 50: the gain from 50 to 100 is small and costs reranking time.
2. In `mmr`, what does λ = 1 mean? *Answer:* No diversity penalty: pure relevance order.
3. A cross-encoder accepts 512 tokens, and your chunks are 800 tokens. Risk? *Answer:* The tail is cut, so evidence at the end of a chunk is invisible to the reranker. Chunk smaller or split for reranking.
4. Why rerank after permission filtering? *Answer:* So no unauthorized text is ever processed or scored, and so reranking spends effort only on allowed candidates.

### 9.13 Scenario questions

**S39. "Retrieval recall at 10 is 60%, but recall at 100 is 95%."**
*Answer:* The right chunk is retrieved but ranked low. Add a reranker over the top 50 to 100 and send the top 5 to 8. Measure the new precision and answer quality.

**S40. "The reranker makes some answers worse."**
*Answer:* Check by query slice. It may be penalizing short chunks, tables, or code, truncating long chunks, or mismatched to the domain. Blend its score with first-stage scores, fine-tune it, or skip it for certain query types.

**S41. "The top 5 results are all from the same document."**
*Answer:* Add diversity (MMR or per-document caps), or this may be correct for a single-source question. Check whether other documents hold complementary evidence.

**S42. "Rerank latency pushes us over our SLA."**
*Answer:* Rerank fewer candidates, use a smaller or distilled reranker, truncate passages, run on GPU, cache for repeated queries, and rerank only when first-stage confidence is low.

### 9.14 Interview questions

1. **Bi-encoder versus cross-encoder?** (Bi-encoders embed separately, allowing precomputation and fast search. Cross-encoders read query and passage together, which is more accurate but must run per candidate.)
2. **Why retrieve more than you send to the model?** (To maximize recall, then rerank to pick the best few.)
3. **How do you choose N and K?** (N from recall curves, K from precision, context budget, and cost.)
4. **What is MMR?** (A method that balances relevance and diversity.)
5. **Where would you use business rules in ranking?** (Authority, recency, status, and exact-match boosts, combined with model scores.)

### 9.15 Recap

Use a **funnel**: wide, cheap recall, then a **cross-encoder or other reranker** for precision, then diversity and cutoffs. Measure recall at N and quality at K, watch input limits and latency, and **apply permissions before reranking**.

---

## Chapter 10: Advanced retrieval patterns

### 10.1 Why this matters

Some questions defeat simple "top-k chunks" retrieval: they need **context around a fact**, **several documents combined**, **structured data**, or **iterative searching**. This chapter is a toolbox. Reach for a tool **only when your evaluation shows the simple pipeline failing in that way**.

### 10.2 Try it first

For each question, say what plain top-k retrieval will struggle with: (a) "Why did revenue drop in Q3?" (the answer is spread across six documents), (b) "Who manages the team that owns the billing service?" (needs two lookups), (c) "How many customers churned last quarter?", (d) "Summarize the main themes across all our customer interviews." (Compare with 10.3.)

### 10.3 The toolbox

| Problem | Pattern | Notes |
|---|---|---|
| Fact found but surrounding context needed | **small-to-big / parent-document retrieval, neighbor expansion** | index small, return big |
| Question and document styles differ | **HyDE, hypothetical questions per chunk** | adds an indexing or query model call |
| Many documents, need to find the right one first | **hierarchical retrieval** (document or section summaries, then chunks) | two-step search |
| Several facts across documents (multi-hop) | **iterative retrieval, query decomposition, agentic retrieval** | multiple model calls |
| Relationships between entities | **graph-based retrieval** (entities and relations) | indexing cost, good for "global" or connected questions |
| Counts, sums, comparisons over records | **text-to-SQL or analytics tools** | needs schema, validation, and safety |
| Tables and spreadsheets | **table-aware retrieval** (row sentences, schema-aware queries) | Chapter 15 |
| Weak or irrelevant retrieval | **corrective retrieval** (grade the results, re-query or fall back) | adds a grading step |
| Time-dependent facts | **time-aware retrieval** (dates, versions, recency) | needs validity metadata |
| Corpus small enough | **long-context reading** of retrieved documents | cost and position effects |

**Answers to the "try it first" question:** (a) needs **multi-document synthesis**: decomposition and several retrievals. (b) needs **multi-hop**: the second query depends on the first answer. (c) is **aggregate**: use SQL, not retrieval. (d) is **global summarization**: top-k cannot see "all", so use hierarchical summaries, map-reduce over documents, or graph community summaries.

### 10.4 Small-to-big (parent-document) retrieval

Index **small units** (a sentence or a short chunk) for **precise matching**, but store a pointer to the **parent** (the full section or surrounding window). After matching, **return the parent** (deduplicated if several children hit the same parent).

```python
# (This block and the next one reuse `toks` from Chapter 9.)
parents = {
    "p1": "Returns. Ship back within 30 days. Damaged items qualify for a full refund. Refunds take 5 days.",
    "p2": "Shipping. Standard shipping takes 3 to 5 days. Orders over 50 dollars ship free.",
}
children = [                                 # (child text, parent id): the small units that are searched
    ("Ship back within 30 days.", "p1"),
    ("Damaged items qualify for a full refund.", "p1"),
    ("Refunds take 5 days.", "p1"),
    ("Orders over 50 dollars ship free.", "p2"),
]


def small_to_big(query: str, k: int = 2) -> list[str]:
    q = set(toks(query))
    scored = sorted(range(len(children)),
                    key=lambda i: (-len(q & set(toks(children[i][0]))), i))
    out: list[str] = []
    for i in scored:
        if not (q & set(toks(children[i][0]))):
            continue
        pid = children[i][1]
        if pid not in out:                  # several children from one parent return that parent once
            out.append(pid)
        if len(out) == k:
            break
    return [parents[p] for p in out]


result = small_to_big("how long do refunds take")
assert result == [parents["p1"]]            # matched the small sentence, returned the whole section
assert "Damaged items qualify" in result[0]
```

**Neighbor expansion** is a lighter variant: return the matched chunk plus the previous and next chunks. **Windowing** around a match is useful for procedures and narratives.

### 10.5 Multi-hop and iterative retrieval

Some questions need an answer from one retrieval to form the **next** query. The loop: retrieve, read, decide whether more information is needed, form a new query, repeat, with a **step limit**.

```python
facts = [
    "Team Atlas owns the billing service.",
    "Priya manages Team Atlas.",
    "Team Orion owns the search service.",
]


def retrieve_one(query: str) -> str:
    q = set(toks(query))
    best = max(range(len(facts)), key=lambda i: (len(q & set(toks(facts[i]))), -i))
    return facts[best]


def multi_hop(questions: list[str]) -> list[str]:
    """`questions` is a scripted plan: each step's query (a real system lets a model write each next query)."""
    evidence = []
    for query in questions[:3]:             # a hard step limit
        evidence.append(retrieve_one(query))
    return evidence


plan = ["who owns billing service", "who manages Team Atlas"]
assert multi_hop(plan) == ["Team Atlas owns the billing service.", "Priya manages Team Atlas."]
```

In a real **agentic RAG** loop, a model chooses the next query or tool based on evidence so far. It is powerful and **costly, slower, and harder to evaluate**, so: set **step and token budgets**, log every query and result, stop when evidence is sufficient, and compare against a **non-agentic baseline**.

### 10.6 Hierarchical and global questions

For "which document covers X?" or "summarize across everything":

- **Document and section summaries** indexed as a first level: search summaries to pick documents, then search chunks inside them.
- **Map-reduce summarization:** summarize each document (map), then summarize the summaries (reduce). Costly, run offline and cache.
- **Graph-based approaches:** extract entities and relations into a graph, detect communities, summarize each community, and answer global questions from the summaries. Strong for "themes across the corpus", with significant indexing cost and extraction errors to manage.

### 10.7 Structured data: text-to-SQL and tools

When the answer is in a **database**, retrieval is the wrong tool. The model **writes a query**, and **code validates and runs it** (Chapter 15). Keep SQL generation behind an allowlist of tables, read-only access, row limits, and logging.

### 10.8 Corrective and self-checking retrieval

Add a **grading step** after retrieval: is each passage actually relevant to the question? If few or none are relevant, **rewrite the query and retry**, widen the search, or **abstain**. Variants (sometimes named corrective or self-reflective RAG) differ in who grades (a model or a reranker score) and what fallback is used (another index, the web, or a human). Costs an extra call per query, so use it when your failures are mostly "retrieved junk, then generated from junk".

### 10.9 Time-aware retrieval

For questions about **a time** ("what was the policy in 2023?") or **latest** ("current pricing"): store `effective_from` and `effective_to`, extract the time from the query, filter or boost by validity, and prefer the **latest active version** by default. Without this, old and new versions compete on text similarity and the wrong one can win.

### 10.10 Choosing among patterns

1. **Collect failures** from your evaluation and classify them (Chapter 17).
2. **Match each failure family to a pattern** using the table.
3. **Implement one pattern at a time** and measure.
4. **Prefer cheap deterministic patterns** (neighbor expansion, filters, hybrid, reranking) before model-driven loops.
5. **Cap cost:** every added model call multiplies per-query cost and latency.

### 10.11 How to think

1. **Small-to-big is the first pattern to reach for** when answers are "found but incomplete".
2. **Multi-hop needs a loop with limits,** not a bigger k.
3. **Aggregates are not retrieval.**
4. **Global summaries are a precomputation problem.**
5. **Complex pipelines are harder to debug,** so keep traces for every sub-step.

### 10.12 Traps

- Reaching for agentic RAG to fix what is really a chunking or ranking problem.
- Unbounded loops that spend money.
- Using graph methods before checking whether plain hybrid retrieval already meets quality.
- Text-to-SQL without validation or read-only credentials.
- Returning a parent that is so large it floods the context.
- Ignoring document validity dates.

### 10.13 Practice (with answers)

1. Why index sentences but return sections? *Answer:* Sentences match precisely, sections give the model the surrounding conditions and exceptions.
2. Which questions need a loop? *Answer:* Those where the second query depends on the first result (multi-hop).
3. How do you answer "how many refund requests last week" correctly? *Answer:* A validated SQL query over the requests table, not retrieval.
4. What stops an agentic retrieval loop? *Answer:* A step limit, a token or cost budget, and a sufficiency check.

### 10.14 Scenario questions

**S43. "The model quotes the exception clause but misses the rule it modifies."**
*Answer:* The small chunk with the exception was retrieved without its parent rule. Use parent retrieval or neighbor expansion, and keep rules and exceptions in the same chunk when chunking.

**S44. "Questions comparing two products get an answer about only one."**
*Answer:* One query retrieved evidence for one product. Decompose into per-product queries (or per-entity), retrieve each, and tell the model to compare using both sets of evidence.

**S45. "Users ask for 'the main complaints across all interviews' and get three random quotes."**
*Answer:* Top-k cannot summarize a corpus. Precompute summaries per interview and a theme aggregation, or cluster and summarize, and answer from those.

**S46. "Agentic retrieval sometimes loops and costs 20 times more than a normal query."**
*Answer:* Add hard step and budget limits, detect repeated queries, stop when new queries return already-seen results, route simple questions to the single-pass path, and monitor cost per query.

**S47. "Who is the current owner of service X?" returns a person who left last year."**
*Answer:* Missing temporal handling. Store validity dates, prefer the latest active record, and filter superseded facts. For frequently changing data, use a live system of record instead of documents.

### 10.15 Interview questions

1. **What is parent-document retrieval?** (Search small chunks, return their larger parents for context.)
2. **How do you answer multi-hop questions?** (Decompose or iterate retrieval with limits, passing evidence between steps.)
3. **When is graph RAG useful?** (Global or relationship-heavy questions over a corpus, accepting indexing cost.)
4. **How do you handle aggregate questions?** (Route to SQL or analytics with validation.)
5. **What is corrective RAG?** (Grade retrieved passages and rewrite, widen, or fall back when they are poor.)

### 10.16 Recap

Advanced patterns each solve **one family of failures**: parent retrieval for incomplete context, decomposition and loops for multi-hop, hierarchy or graphs for global questions, SQL for aggregates, grading for junk retrieval, and time metadata for versions. **Add them one at a time, with limits, when the evaluation demands them.**

---

## Checkpoint for Part 2

**Check yourself (answers below).**

1. Why do embedding models struggle with an error code like `E-4471`?
2. What does `nprobe` or `efSearch` trade?
3. Why can post-filtering return fewer than k results?
4. What does IDF capture in BM25?
5. What does RRF compute, and why is it popular?
6. Name three query-understanding steps and when each applies.
7. Bi-encoder versus cross-encoder: which can precompute document representations?
8. What is MMR for?
9. When do you use small-to-big retrieval?
10. Why is "how many tickets last month" not a retrieval question?

**Answers.**

1. Dense vectors blur exact tokens and numbers, and identifiers have little semantic meaning. Use keyword or hybrid search.
2. Recall against latency (and cost): more search effort finds more true neighbors but takes longer.
3. Top-k is chosen before the filter, and many top hits may be removed by it.
4. How rare a term is across documents, so rare terms weigh more.
5. For each document, the sum over lists of 1/(k + rank). It avoids calibrating incompatible score scales and rewards agreement across retrievers.
6. Condense follow-ups (conversations), extract filters (queries naming country, date, or product), route (analytics, small talk), and decompose (multi-part questions).
7. The bi-encoder. The cross-encoder must read the query with each candidate.
8. Selecting results that are relevant but not redundant with those already selected.
9. When matching needs small units but the answer needs surrounding context (conditions, exceptions, steps).
10. It requires counting records, which needs a structured query on a database.

**Next: Part 3 covers building context, grounded generation, citations, abstention, conversations, and structured and multimodal content.**

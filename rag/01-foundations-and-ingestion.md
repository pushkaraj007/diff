# Part 1: From documents to chunks

*Part 1 of 6 of "RAG: The Complete Book". Prerequisite: the LLM Fundamentals book (tokens, embeddings, prompting).*

---

## How to use this part

Most RAG failures that look like "the model hallucinated" are **born here**, in how documents were turned into chunks. This part teaches the offline half of RAG: **what RAG is, how the pipeline is laid out, how to extract clean text from messy sources, how to chunk it, and what to store alongside it.**

Each chapter has small runnable models, practice with answers, and **scenario questions** of the kind you will meet at work and in interviews.

---

## Contents

1. What RAG is and when to use it
2. The pipeline and where it fails
3. Extraction and parsing
4. Chunking
5. Metadata, enrichment, and what to store

---

## Chapter 1: What RAG is and when to use it

### 1.1 Why this matters

RAG is the most common way to make a language model useful on **private, current, or specialized knowledge**. It is also easy to build badly: a demo takes an afternoon, a dependable system takes careful engineering. Knowing **when RAG is the right tool**, and what it can and cannot guarantee, prevents wasted months.

### 1.2 Try it first

A company wants an assistant that answers employee questions about HR policy, which lives in 400 documents updated monthly and has different rules per country. Name **four reasons** the model alone (no retrieval) will fail, and say what RAG changes for each. (Compare with 1.4.)

### 1.3 The idea in plain words

> **Picture: an open-book exam.** A closed-book student answers from memory and sometimes invents answers. An open-book student looks up the relevant pages first, then writes the answer from those pages and cites them. RAG makes the model an open-book student: **retrieve** relevant passages, **augment** the prompt with them, and **generate** an answer from them.

```text
question -> [retrieve relevant passages from your documents] -> [put them in the prompt] -> [model answers from them, with citations]
```

The key idea: the model's **parameters** hold general language ability, and your **documents** hold the facts. You keep the facts **outside** the model, where they can be **updated, permissioned, cited, and deleted**.

### 1.4 What RAG solves (and the four reasons from 1.2)

| Problem without RAG | What RAG changes |
|---|---|
| **Private knowledge:** the model never saw your HR documents | The documents are retrieved at question time |
| **Staleness:** training data has a cutoff, policies change monthly | Update the index, not the model |
| **Hallucination:** the model guesses when it does not know | The answer can be grounded in text, and checked against it |
| **No citations:** users cannot verify | Passages have ids, so answers can cite them |
| **Per-user permissions:** country A staff must not see country B rules | Retrieval can be **filtered by who is asking** |
| **Cost:** stuffing everything into the prompt is expensive | Only the relevant few passages are sent |
| **Deletion:** you must remove a document on request | Delete it from the index (you cannot delete a fact from model weights) |

### 1.5 What RAG does **not** guarantee

- It does **not** guarantee the right passage is found (retrieval can miss).
- It does **not** guarantee the model uses the passage faithfully (generation can drift).
- It does **not** fix wrong or outdated documents (garbage in, garbage out).
- It does **not** make the model good at **aggregation** ("how many tickets last month?"), **multi-document reasoning**, or **exact computation**.
- It does **not** by itself provide security: untrusted retrieved text can carry **prompt injection**.

A RAG answer is correct only if **three things are true**: the answer exists in the corpus, the right text was retrieved and shown to the model, and the model stayed faithful to it. Every debugging question in this book reduces to **which of the three failed**.

### 1.6 RAG versus the alternatives

| Approach | Best for | Weakness |
|---|---|---|
| **Prompting only** | general knowledge, small tasks | no private or fresh facts |
| **RAG** | large or changing corpora, citations, permissions, deletion | retrieval quality is the ceiling, more moving parts |
| **Long context** (paste everything) | small corpora (a few documents), whole-document tasks | cost, latency, "lost in the middle", no permission filtering, no citations by default |
| **Fine-tuning** | style, format, narrow task skill, cost reduction | poor for facts, cannot update or permission or cite |
| **Tools and structured queries (SQL, APIs)** | exact, live, or aggregate data | needs schemas and safe query generation |
| **Search only** (no generation) | when users can read results themselves | no synthesis |

**Typical production systems combine them:** retrieval for knowledge, tools for exact data, fine-tuning or prompts for style, and long context for reading the retrieved set.

### 1.7 When RAG is the wrong tool

- The corpus **fits comfortably in the context window** and rarely changes (just include it, maybe with prompt caching).
- The question is **aggregate or analytical** ("average resolution time by region"): use SQL or an analytics tool.
- The answer needs **exact current values** (balance, stock): call an API.
- The task is **reasoning or generation without external knowledge**.
- The documents are so poor (unstructured, contradictory, outdated) that **no retrieval will help** until they are fixed.

### 1.8 Naive RAG and advanced RAG

**Naive RAG:** split documents into fixed chunks, embed them, retrieve the top k by vector similarity, paste them into a prompt, generate. It works for demos and fails on real corpora in predictable ways.

**Advanced RAG adds, where evidence shows it is needed:** better extraction, structure-aware chunking, metadata filters, hybrid (keyword plus vector) search, query rewriting, reranking, context building, grounded generation with citation checks, abstention, evaluation, permissions, and monitoring. **This book teaches each addition and when it earns its cost.**

### 1.9 How to think

1. **Name the knowledge source of truth.** If you cannot say where the answer lives, RAG cannot find it.
2. **Think in three questions:** *Is the answer in the corpus? Was it retrieved? Was it used faithfully?*
3. **Start simple, measure, then add.** Every component must beat the simpler version on your evaluation set.
4. **Treat the retrieved text as untrusted data,** and the index as a **data product** with owners, versions, and quality checks.

### 1.10 Traps

- Building the whole pipeline before collecting 30 real user questions.
- Assuming "more documents" improves answers. Noise lowers precision.
- Believing citations guarantee truth. A citation shows what the model **used**, not that the document is correct.
- Skipping evaluation because "it looks good".
- Treating RAG as a model problem when it is mostly a **data and search** problem.

### 1.11 Practice (with answers)

1. Which of these is a poor fit for RAG: (a) "What is our parental leave policy?" (b) "How many employees joined last quarter?" (c) "Summarize this 5-page contract." *Answer:* (b) needs a database query. (c) can use long context directly. (a) is a good RAG fit.
2. Why can a RAG system delete knowledge but a fine-tuned model cannot? *Answer:* Documents live in an index you control. Facts in weights cannot be located or removed.
3. A user asks about a policy that changed yesterday. Which approach handles it fastest? *Answer:* RAG with an incremental index update, as nothing needs retraining.

### 1.12 Scenario questions

**S1. "Our assistant is accurate in the demo but users say it is often wrong."**
*Answer:* The demo used easy, handpicked questions. Collect real user questions (logs, interviews), label expected sources, and measure recall and answer quality on that set. Expect failures in extraction, chunking, and retrieval before generation.

**S2. "The business asks: should we fine-tune the model on our documents instead of building RAG?"**
*Answer:* Not for knowledge. Fine-tuning does not give citations, cannot be permission-filtered or updated quickly, and poorly stores many facts. Use RAG for knowledge. Consider fine-tuning only for format, style, or cost, after a baseline.

**S3. "We have 12 documents of 5 pages each. Do we need a vector database?"**
*Answer:* Probably not. 60 pages may fit in the context window. Try long context with prompt caching first. Add retrieval when the corpus grows or needs permissions and citations.

### 1.13 Interview questions

1. **What is RAG and why use it?** (Retrieve relevant passages and give them to the model so it answers from them. It adds private, fresh, citable, permissioned knowledge without retraining.)
2. **RAG versus fine-tuning?** (RAG for knowledge, fine-tuning for behavior. They combine well.)
3. **RAG versus long context?** (Long context is simple for small corpora. RAG scales and enables permissions, citations, and lower cost.)
4. **What are the main failure points of RAG?** (Extraction, chunking, retrieval, ranking and context selection, generation faithfulness, and stale or wrong source data.)
5. **When would you not use RAG?** (Small static corpus, aggregate or exact data questions, or tasks without external knowledge.)

### 1.14 Recap

RAG is an **open-book exam for the model**: retrieve, augment, generate. It brings **private, fresh, citable, permissioned, deletable** knowledge. A correct answer needs the answer to exist, to be retrieved, and to be used faithfully. Start simple, measure, and add components that earn their keep.

---

## Chapter 2: The pipeline and where it fails

### 2.1 Why this matters

A RAG system has about ten stages. A user only sees the final answer, so **every failure looks the same from outside**. A skilled engineer can look at a bad answer and quickly say **which stage** caused it. This chapter gives you the map.

### 2.2 Try it first

A user asks "What is the refund window for damaged items?" and the system answers "30 days", but the correct answer in the policy is "45 days". List **at least six different stages** where the mistake could have been introduced. (Compare with 2.4.)

### 2.3 The two paths

```text
OFFLINE (indexing): run when documents change
  sources -> [1 extract/parse] -> [2 clean] -> [3 chunk] -> [4 enrich + metadata]
          -> [5 embed] -> [6 index (vector + keyword)] -> stored with ids, versions, ACLs

ONLINE (query): run for every question
  question -> [7 understand/rewrite] -> [8 retrieve (filtered)] -> [9 rerank/select]
           -> [10 build context] -> [11 generate (grounded)] -> [12 verify/post-process]
           -> answer + citations -> [13 log, evaluate, learn]
```

**Offline errors persist:** a parsing bug is baked into every query until you reindex. **Online errors vary per question.**

### 2.4 Where each stage fails (and answers the "try it first" question)

| Stage | Typical failure | Symptom in answers |
|---|---|---|
| **1 Extraction** | wrong text order, lost tables, OCR errors, missing pages | wrong numbers, missing facts, nonsense |
| **2 Cleaning** | headers and footers left in, boilerplate, duplicated text | irrelevant matches, duplicate citations |
| **3 Chunking** | answer split across chunks, chunk too big or small, lost context | partial answers, missed facts, wrong scope |
| **4 Metadata** | missing version, date, ACL, or source | stale answers, permission leaks, bad citations |
| **5 Embedding** | wrong model for the domain or language, truncation of long chunks | related text not found |
| **6 Index** | stale index, wrong filters, approximate-search misses | missing recent documents |
| **7 Query understanding** | follow-up not rewritten, ambiguous or multi-part question | retrieves about the wrong topic |
| **8 Retrieval** | low recall, exact terms missed, permission filter wrong | the evidence is not even in the candidates |
| **9 Rerank/select** | right chunk retrieved but ranked below the cutoff | answer from a weaker chunk |
| **10 Context building** | duplicates, wrong order, truncation, conflicting sources | the model sees contradictory or buried evidence |
| **11 Generation** | ignores context, mixes in its own knowledge, over-answers | confident claims not in the text |
| **12 Verification** | no citation or claim check | unsupported claims pass through |
| **Source data** | outdated, conflicting, or wrong documents | "correct" answer to a wrong document |

**Answer to the "try it first" question** (the "30 versus 45 days" error could come from): (a) extraction flipped or misread the number, (b) the table row was split from its header in chunking, (c) an **old version** of the policy was indexed (metadata or freshness), (d) retrieval returned another document with "30 days" (for example, a general return policy), (e) reranking or context cutoff dropped the right chunk, (f) the model blended the retrieved text with its own prior ("30 days" is a common default), (g) the source document itself conflicts. A good debugger **checks them in this order of cost**, starting with "what did the model actually see?"

### 2.5 The three questions that locate any failure

```text
Q1. Is the answer in the corpus (and correctly extracted)?       -> if no: data or extraction problem
Q2. Was the right chunk retrieved AND placed in the final prompt? -> if no: retrieval, ranking, or context problem
Q3. Given the right chunk in the prompt, did the model use it?   -> if no: generation problem
```

Here is the idea as a runnable **trace**: each stage appends what it produced, so you can inspect any request after the fact.

```python
from dataclasses import dataclass, field


@dataclass
class Trace:
    steps: list[tuple[str, object]] = field(default_factory=list)

    def record(self, name: str, output: object) -> object:
        self.steps.append((name, output))
        return output


def run(question: str, trace: Trace) -> str:
    q = trace.record("rewrite", question.lower().strip("?"))
    chunks = trace.record("retrieve", ["Refunds take 45 days for damaged items.", "Standard returns: 30 days."])
    top = trace.record("rerank", chunks[:1])
    prompt = trace.record("context", "Context: " + " ".join(top) + "\nQuestion: " + q)
    return trace.record("answer", "45 days")                     # scripted stand-in for the model


t = Trace()
assert run("What is the refund window for damaged items?", t) == "45 days"
assert [name for name, _ in t.steps] == ["rewrite", "retrieve", "rerank", "context", "answer"]
assert "45 days" in t.steps[3][1]                                   # the right fact was in the final prompt
```

**Rule:** log a trace like this for **every** request (with sensitive data redacted). It turns "it's wrong" into "stage 8 returned the wrong chunk".

### 2.6 How to think

1. **Look at the final prompt first.** It shows what the model saw. If the right evidence is missing, the problem is upstream. If it is present, the problem is generation.
2. **Fix upstream before downstream.** Better chunks beat a cleverer prompt.
3. **Make stages inspectable and independently testable.** Evaluate retrieval separately from generation.
4. **Version everything** (parser, chunker, embedding model, prompt, index) so you can tell what changed.

### 2.7 Traps

- Tuning the prompt to cover an extraction bug.
- Evaluating only end-to-end answers, so you cannot tell which stage broke.
- No trace logs, so failures cannot be reproduced.
- Changing several stages at once.

### 2.8 Practice (with answers)

1. Where would a "page header repeated in every chunk" problem be fixed? *Answer:* Stage 2 (cleaning), then re-chunk and reindex.
2. The right chunk is retrieved at rank 9 but you send only the top 5 to the model. Which stage? *Answer:* Stage 9 (rerank or selection), possibly stage 8's ranking quality.
3. Which stages are offline, and why does that matter? *Answer:* Stages 1 to 6. Errors persist in the index until reprocessed, so fixes need a reindex.

### 2.9 Scenario questions

**S4. "Everything looks correct in the logs: the right chunk is in the prompt, but the answer is wrong."**
*Answer:* It is a **generation** problem (Q3). Check: conflicting passages in the same prompt, the instruction not forcing grounding, the answer drawing on the model's prior knowledge, the chunk being truncated mid-sentence, or ambiguity. Chapter 17 covers a full tree.

**S5. "Quality dropped after we updated the embedding model."**
*Answer:* Vectors from different models are incomparable. Check that **all** documents and queries use the same model version, that the index was rebuilt, and compare retrieval recall on the golden set before and after. Roll back if needed.

**S6. "Answers are right for new documents and wrong for old ones."**
*Answer:* Suspect extraction or chunking differences between pipeline versions, missing metadata on old documents, or old index entries. Compare chunks of an old and a new document.

### 2.10 Interview questions

1. **Walk through a RAG pipeline end to end.** (Extract, clean, chunk, enrich, embed, index. Then query rewrite, retrieve, rerank, build context, generate, verify, log.)
2. **How do you find which stage caused a bad answer?** (Inspect the trace: is the answer in the corpus, was it retrieved and included, did the model use it?)
3. **Which failures are baked in until reindexing?** (Extraction, cleaning, chunking, metadata, and embedding errors.)
4. **Why evaluate retrieval separately from generation?** (To attribute failures and fix the right stage.)

### 2.11 Recap

RAG has an **offline indexing path** and an **online query path** with about ten stages, each with its own failure modes. Locate failures with **three questions**: in the corpus, retrieved and included, used faithfully. Log traces and version every component.

---

## Chapter 3: Extraction and parsing

### 3.1 Why this matters

If the text is wrong, everything downstream is wrong, however good your embeddings and prompts are. Extraction is the **least glamorous and most underestimated** stage. A column shifted in a table, a header glued into a sentence, or an OCR error in a number can produce **confident, wrong answers that look like hallucination but are not**.

### 3.2 Try it first

A price table in a PDF has columns "Plan | Monthly | Yearly". After extraction, the text reads "Basic Pro Enterprise 10 25 90 100 250 900". A user asks "What does the Pro plan cost per month?" and the assistant says "100". What went wrong, and which stage should you fix? (Compare with 3.4.)

### 3.3 Source types and their traps

| Source | Typical traps |
|---|---|
| **Digital PDF** (text layer) | multi-column reading order, headers and footers, hyphenation at line ends, tables flattened, footnotes inserted mid-sentence, ligatures and odd encodings |
| **Scanned PDF or images** | needs **OCR** (reads pixels as text): confusions like 0 and O, 1 and l, "rn" and "m", skewed pages, handwriting, stamps |
| **Word, PowerPoint, Excel** | tracked changes and comments, hidden text, speaker notes, slide fragments without context, merged cells, formulas versus values |
| **HTML and web pages** | navigation, cookie banners, ads, footers, duplicated menus, dynamic content that needs JavaScript |
| **Wikis and docs tools** | nested pages, embedded databases, macros, permissions per page, page history |
| **Markdown and plain text** | usually good, check structure |
| **Email and chat logs** | quoted replies repeated, signatures, threading, short messages without context |
| **Tickets and CRM records** | structured fields plus free text, internal notes versus customer-visible text |
| **Code repositories** | split by function or class, comments and docstrings, language-specific parsing |
| **Spreadsheets and CSVs** | headers, units, formulas, many sheets |
| **Slides** | titles carry meaning, bullet fragments, images with text |
| **Images, diagrams, charts** | text inside images, meaning in shapes |
| **Audio and video** | speech recognition errors, speaker labels, timestamps |

### 3.4 Answer to the "try it first" question

The table was **flattened row-by-column in the wrong order**. The text loses the association between a plan and its prices, so a model guesses a mapping ("Pro" is the second name, so maybe the second number... it picked the wrong one). The fix belongs at **extraction**: keep the table as a **structured table** (or convert each row into a sentence such as "Pro plan: monthly 25, yearly 250") so that every number stays attached to its row and column header. No prompt change fixes lost structure.

### 3.5 Three families of parsers

1. **Library-based text extraction** (reads the PDF's text layer or the document XML): fast and cheap, good for clean digital documents, weak on layout.
2. **Layout-aware and ML parsers** (detect columns, tables, headings, figures, and reading order, and run OCR for scanned pages): slower, better on complex documents, output often as Markdown or structured JSON.
3. **Vision-language model parsing** (a multimodal model reads the page image and produces text or Markdown): strong on tables, charts, and messy layouts, slower and costlier, and **can hallucinate** text, so verify important numbers.

**A practical strategy is a router:** try cheap extraction, **score the quality** (Section 3.8), and send low-quality pages to a stronger parser. Keep the **parser name and version** with the output.

### 3.6 Cleaning steps (with runnable models)

**Remove repeated headers and footers.** Lines that appear on most pages (company name, "Confidential", "Page 3 of 20") are noise that pollutes every chunk. Normalize digits and detect repeats:

```python
import re
from collections import Counter


def normalize_line(line: str) -> str:
    return re.sub(r"\d+", "#", line.strip().lower())


def remove_repeated_lines(pages: list[list[str]], min_fraction: float = 0.6) -> list[list[str]]:
    counts = Counter()
    for page in pages:
        for norm in {normalize_line(l) for l in page if l.strip()}:
            counts[norm] += 1
    limit = min_fraction * len(pages)
    return [[l for l in page if counts[normalize_line(l)] < limit] for page in pages]


pages = [
    ["ACME Corp Confidential", "Refunds take 5 days.", "Page 1"],
    ["ACME Corp Confidential", "Damaged items qualify.", "Page 2"],
    ["ACME Corp Confidential", "Shipping is free over 50.", "Page 3"],
]
cleaned = remove_repeated_lines(pages)
assert cleaned == [["Refunds take 5 days."], ["Damaged items qualify."], ["Shipping is free over 50."]]
```

**Fix hyphenation at line breaks** ("inter-\nnational" becomes "international"). Careful: real hyphens in words like "well-known" at a line end are ambiguous, so apply only when the next piece is lowercase:

```python
def dehyphenate(text: str) -> str:
    return re.sub(r"(\w)-\n([a-z])", r"\1\2", text)


assert dehyphenate("inter-\nnational orders") == "international orders"
assert dehyphenate("Self-\nService portal") == "Self-\nService portal"     # the next piece is capitalized: left alone
```

**Strip web boilerplate and keep headings** (using only the standard library):

```python
from html.parser import HTMLParser


class TextExtractor(HTMLParser):
    SKIP = {"script", "style", "nav", "footer"}
    BLOCKS = {"h1", "h2", "h3", "p", "li"}

    def __init__(self) -> None:
        super().__init__()
        self.out: list[str] = []
        self.skip = 0
        self.heading: str | None = None

    def handle_starttag(self, tag, attrs):
        if tag in self.SKIP:
            self.skip += 1
        elif tag in {"h1", "h2", "h3"}:
            self.heading = "#" * int(tag[1])

    def handle_endtag(self, tag):
        if tag in self.SKIP:
            self.skip = max(0, self.skip - 1)
        elif tag in self.BLOCKS:
            self.out.append("\n")

    def handle_data(self, data):
        text = data.strip()
        if self.skip or not text:
            return
        if self.heading:
            text, self.heading = f"{self.heading} {text}", None
        self.out.append(text)


def html_to_markdown(html: str) -> str:
    parser = TextExtractor()
    parser.feed(html)
    return "".join(parser.out).strip()


html = "<nav>Menu</nav><h1>Refunds</h1><p>Refunds take 5 days.</p><script>x()</script><footer>Contact</footer>"
assert html_to_markdown(html) == "# Refunds\nRefunds take 5 days."
```

**Keep tables attached to their headers.** Convert each row into a self-describing sentence (and also keep the raw table when useful):

```python
def table_to_sentences(headers: list[str], rows: list[list[str]], subject_col: int = 0) -> list[str]:
    out = []
    for row in rows:
        subject = row[subject_col]
        parts = [f"{h} {v}" for i, (h, v) in enumerate(zip(headers, row)) if i != subject_col]
        out.append(f"{subject}: " + ", ".join(parts) + ".")
    return out


headers = ["Plan", "Monthly", "Yearly"]
rows = [["Basic", "10", "100"], ["Pro", "25", "250"], ["Enterprise", "90", "900"]]
assert table_to_sentences(headers, rows) == [
    "Basic: Monthly 10, Yearly 100.",
    "Pro: Monthly 25, Yearly 250.",
    "Enterprise: Monthly 90, Yearly 900.",
]
```

### 3.7 Preserving structure and provenance

Output **Markdown (or structured JSON)** with headings, lists, and tables, not a flat string, so chunking can respect structure (Chapter 4). Keep, for every piece of text:

- **source** (file path or URL, document id, version or modified date),
- **location** (page number, section path, slide number, row range),
- **extraction method and version,**
- **language,** and
- **permissions** (inherit the source's access rules).

Provenance is what makes **citations, debugging, deletion, and permission checks** possible later.

### 3.8 Quality checks (catch bad extraction before it is indexed)

Compute simple quality signals per page or document and **quarantine failures for review** rather than indexing garbage:

- **Empty or near-empty pages** (scanned pages with no text layer).
- **Garbage ratio:** the share of unusual characters (encoding errors, OCR noise).
- **Average word length** far from normal, or many single-letter words (broken spacing).
- **Repeated lines** (leftover headers).
- **Language detection mismatches.**
- **Tables detected but no table output.**
- **Size outliers** (a 2 GB file, a 1-line file).
- **Spot checks:** a human compares 10 random pages with their extracted text. Keep a **golden set** of hard pages and rerun it when you change the parser.

```python
def garbage_ratio(text: str) -> float:
    ok_punct = set(".,;:!?'\"()-/%$&")
    bad = sum(1 for ch in text if not (ch.isalnum() or ch.isspace() or ch in ok_punct))
    return bad / len(text) if text else 0.0


assert garbage_ratio("Refunds take 5 days.") == 0.0
assert garbage_ratio("R€f■nds t@ke 5 d@ys") > 0.15           # 4 unusual characters out of 19
```

### 3.9 OCR and numbers

OCR errors cluster on **digits, symbols, and small print**, which are exactly the facts people ask about. Mitigations: higher scan resolution, OCR engines with confidence scores (flag low-confidence words), **dictionary and format checks** (a date must parse, a currency must match a pattern), **cross-checking** two engines or a vision model on important fields, and **human review for critical documents** (contracts, prices, medical or legal data).

### 3.10 How to think

1. **Look at the parsed text with your own eyes,** for ten random pages from each source type. This single habit catches most extraction bugs.
2. **Preserve structure.** Tables, headings, and lists carry meaning that flat text destroys.
3. **Clean conservatively.** Do not delete real content. Test cleaning rules on samples.
4. **Treat parsing as a versioned, testable component** with a golden set.
5. **Match effort to risk.** A wiki of FAQs needs light parsing. A scanned price list needs verification.

### 3.11 Traps

- Trusting a parser because it "ran without errors".
- Flattening tables.
- Concatenating multi-column pages in the wrong reading order.
- Leaving page headers inside text that gets embedded.
- Indexing scanned pages that produced no text (silent gaps in coverage).
- Applying aggressive cleaning that removes legitimate repeated text (a legal disclaimer you need).
- Losing the page number and section, so citations cannot point anywhere.
- Using one parser for every format.

### 3.12 Practice (with answers)

1. A two-column PDF extracts as alternating left and right lines. Effect on retrieval? *Answer:* Sentences are interleaved from two unrelated paragraphs, so chunks are incoherent. Use a layout-aware parser that detects reading order.
2. A footer "Confidential - Internal Use Only" appears in 200 pages. What happens if you embed it in every chunk? *Answer:* Every chunk gets a shared "confidential" signal that adds noise to similarity, and queries about confidentiality match everything. Remove it during cleaning.
3. Why store the parser version with each chunk? *Answer:* To reprocess only affected documents when the parser improves, and to explain behavior changes.
4. How do you verify a parser choice? *Answer:* Run it on a golden set of representative and hard pages, compare against ground truth, and measure downstream retrieval on questions about those pages.

### 3.13 Scenario questions

**S7. "Users report wrong numbers from price tables, but the model is quoting the retrieved text correctly."**
*Answer:* The retrieved text itself is wrong or detached from its headers. Inspect the extracted text of the table. Fix extraction to keep structure, convert rows to self-describing sentences, reindex, and add numeric test questions.

**S8. "Some documents never show up in answers, however specific the question."**
*Answer:* Probably empty extraction (scanned PDFs without OCR, protected files, parse failures swallowed by a try-except), or documents filtered out by a metadata or permission bug. Count documents ingested versus chunks produced per document, and alert on zero-chunk documents.

**S9. "The assistant quotes footers and navigation text in answers."**
*Answer:* Cleaning missed boilerplate that is now part of chunks. Strip repeated lines and navigation at extraction, and reindex.

**S10. "Scanned contracts give wrong dates and amounts."**
*Answer:* OCR errors on digits. Use higher quality OCR with confidence flags, validate formats, cross-check with a second method on key fields, and route critical documents to human review. Do not let the model "correct" numbers from memory.

**S11. "Ingestion is right according to the pipeline logs, but I never looked at the parsed text."**
*Answer:* "No errors" is not "correct". Open the parsed output for sampled documents next to the source. Add automated quality metrics and a golden parse set.

### 3.14 Interview questions

1. **How do you handle PDFs in a RAG pipeline?** (Detect digital versus scanned, use layout-aware parsing and OCR as needed, preserve tables and headings, strip headers and footers, keep page provenance, quality-check output.)
2. **How do you handle tables?** (Extract structure, keep headers attached, convert rows to self-describing sentences, store the raw table too, consider a summary, and verify numbers.)
3. **What are the risks of using a vision model to parse documents?** (It can hallucinate text. Cost and latency. Verify critical values.)
4. **How do you know extraction is good?** (Quality metrics, spot checks, golden pages, and downstream retrieval tests.)
5. **Why keep provenance?** (Citations, debugging, deletion, permissions, and selective reprocessing.)

### 3.15 Recap

Extraction errors are silent and fatal. **Look at the parsed text,** preserve structure (especially tables), strip boilerplate, keep provenance, route hard pages to stronger parsers, and **quality-check before indexing**. Many "hallucinations" are faithful answers to garbled text.

---

## Chapter 4: Chunking

### 4.1 Why this matters

You cannot embed or retrieve a whole library, so you cut documents into **chunks**. Where you cut decides **what can be found and what the model can read**. Chunking is one of the highest-leverage decisions in RAG, and one of the most often done with a default.

### 4.2 Try it first

A policy says: "Damaged items qualify for a full refund. **This applies** within 45 days of delivery." A fixed-size chunker cuts between the two sentences. A user asks "What is the refund window for damaged items?" What can go wrong with each of the two chunks? (Compare with 4.4.)

### 4.3 What a good chunk is

A good chunk is:

1. **Self-contained:** understandable alone (no dangling "this", "it", "the above").
2. **Focused:** about one idea, so its embedding represents that idea.
3. **Right-sized:** big enough to hold a complete fact with its qualifiers, small enough to be specific and cheap to include.
4. **Annotated:** carries its title and section path so it knows where it came from.
5. **Faithful:** not splitting tables, lists, or code in the middle.

### 4.4 The answer to the "try it first" question

- **Chunk A** ("Damaged items qualify for a full refund.") matches the question's topic but **lacks the number**. The model may answer from its own prior ("30 days").
- **Chunk B** ("This applies within 45 days of delivery.") contains the number but **lacks the subject**. It may not be retrieved at all for a question about damaged items, and "this" is ambiguous even if it is.

Both halves are individually incomplete. The cut destroyed the fact. This is the core chunking risk: **splitting a fact from its qualifiers.**

### 4.5 Strategies

**1. Fixed-size with overlap.** Cut every N tokens (or words), repeating the last few tokens at the start of the next chunk. Simple and predictable. Ignores meaning, so it can cut mid-sentence or mid-table. Overlap reduces, but does not remove, split-fact errors.

```python
def fixed_chunks(words: list[str], size: int, overlap: int) -> list[list[str]]:
    assert 0 <= overlap < size
    out, i = [], 0
    while True:
        out.append(words[i:i + size])
        if i + size >= len(words):
            break
        i += size - overlap
    return out


words = [str(n) for n in range(10)]
chunks = fixed_chunks(words, size=4, overlap=1)
assert [len(c) for c in chunks] == [4, 4, 4]
assert chunks[0][-1] == chunks[1][0]            # one word of overlap
assert chunks[-1] == ["6", "7", "8", "9"]       # the tail is covered
```

**2. Recursive splitting.** Try the largest natural separators first (sections, then paragraphs, then sentences, then words) and only fall back to a smaller separator when a piece is still too big. Respects structure better than fixed cuts, and is a common default.

**3. Structure-aware chunking.** Use the document's own structure: **headings, sections, list items, table rows, slides, Q&A pairs, functions or classes in code, email messages**. Prepend the **heading path** to each chunk so it carries its context:

```python
def chunk_by_headings(md: str) -> list[dict]:
    stack: list[tuple[int, str]] = []
    lines: list[str] = []
    chunks: list[dict] = []

    def flush() -> None:
        text = " ".join(lines).strip()
        if text:
            chunks.append({"path": " > ".join(t for _, t in stack), "text": text})
        lines.clear()

    for line in md.splitlines():
        m = re.match(r"^(#+)\s+(.*)$", line)
        if m:
            flush()                                   # close the previous section first
            level = len(m.group(1))
            while stack and stack[-1][0] >= level:
                stack.pop()
            stack.append((level, m.group(2)))
        else:
            lines.append(line.strip())
    flush()
    return chunks


md = "# Returns\nIntro line.\n## International\nShip back within 30 days.\n## Domestic\nShip back within 14 days."
assert chunk_by_headings(md) == [
    {"path": "Returns", "text": "Intro line."},
    {"path": "Returns > International", "text": "Ship back within 30 days."},
    {"path": "Returns > Domestic", "text": "Ship back within 14 days."},
]
```

Notice what the path adds: "Ship back within 30 days." alone is ambiguous (which country?), and with its path "Returns > International" it is not.

**4. Semantic chunking.** Embed sentences and **cut where the topic changes** (where the similarity of neighboring sentences drops). Adapts to content, costs more, and its gains over structure-aware splitting are often modest. Evaluate before adopting.

**5. Small-to-big (sentence-window, parent-child).** **Index small pieces** (sentences or short chunks) for **precise matching**, but **return a larger parent** (the surrounding section) to the model for **context**. Gives precision in search and completeness in reading (Chapter 10).

**6. Hierarchical (document, section, chunk).** Index document or section **summaries** too, so queries can first find the right document, then the right chunk.

**7. Proposition or atomic-fact chunking.** Rewrite text into short, standalone statements ("Damaged items qualify for a full refund within 45 days of delivery."). Very precise and self-contained, but costs a model pass per document and can introduce errors.

**8. Contextual chunk enrichment.** For each chunk, **prepend a short generated or templated context** ("This chunk is from the Returns policy, International section, effective 2025") before embedding. Reported to reduce retrieval failures noticeably, at an indexing cost. A cheap version uses the **title and heading path**, with no model call.

**9. Special content:**
- **Tables:** one chunk per table (if small) or per row group, always with headers repeated, plus row sentences (Chapter 3).
- **Lists:** keep a list with its introductory sentence.
- **Code:** split by function or class, keep the signature and docstring, include the file path.
- **Q&A and FAQs:** one chunk per question and answer pair.
- **Chat and email threads:** split by message or by topic, with metadata for sender and time, and strip quoted replies.
- **Slides:** one chunk per slide with its title, maybe merged with speaker notes.

### 4.6 Choosing a size

There is no universal size. The trade-off:

| Smaller chunks | Larger chunks |
|---|---|
| precise matches, cheaper prompts | more complete context |
| facts may be split from qualifiers | embeddings are diluted (several topics in one vector) |
| more chunks to store and search | more tokens per retrieved chunk, more noise |
| need small-to-big or neighbors to read well | may exceed the embedding model's input limit (it truncates silently) |

**A common starting point:** about **200 to 500 tokens** per chunk with **10 to 20 percent overlap** for prose, aligned to structure. Treat it as a **hypothesis**. Then **sweep sizes on your own evaluation set** and compare **retrieval recall** and **answer quality**.

```python
def chunk_stats(chunks: list[str]) -> dict[str, float]:
    sizes = sorted(len(c.split()) for c in chunks)
    return {"count": len(sizes), "min": sizes[0], "max": sizes[-1], "median": sizes[len(sizes) // 2]}


def too_long(chunks: list[str], max_words: int) -> list[int]:
    """Indexes of chunks above the embedding model's limit (in words, as a rough guard)."""
    return [i for i, c in enumerate(chunks) if len(c.split()) > max_words]


sample = ["a b c", "a b c d e f g h", "a"]
assert chunk_stats(sample) == {"count": 3, "min": 1, "max": 8, "median": 3}
assert too_long(sample, max_words=5) == [1]
```

**The embedding model has a maximum input length.** Text beyond it is **ignored** by many models without an error. A "1,000-token chunk" embedded with a 512-token model silently loses its second half. Check the limit.

### 4.7 Self-containment checks

Cheap heuristics to flag weak chunks for review or repair:

```python
def dangling_start(chunk: str) -> bool:
    first = chunk.strip().split(" ", 1)[0].lower().strip(",.")
    return first in {"this", "that", "these", "those", "it", "they", "such", "however", "also", "therefore"}


assert dangling_start("This applies within 45 days of delivery.")
assert not dangling_start("Damaged items qualify for a full refund.")
```

Repairs: merge with the previous chunk, prepend the heading path or the previous sentence, or use a model to **resolve references** ("This" becomes "The refund policy for damaged items"), and recheck.

### 4.8 Overlap, duplicates, and neighbors

- **Overlap** helps with boundary cuts but creates **near-duplicate chunks**, which waste context and can crowd the top results. Deduplicate at context-building time (Chapter 11).
- Store **previous and next chunk ids** so you can **expand** a hit to its neighbors at read time. This often beats large overlap.
- Chunk **ids must be stable** (Chapter 5) so updates replace instead of duplicate.

### 4.9 How to think

1. **Chunk for the questions,** not for the documents. What facts will users ask for, and what must sit together to answer them?
2. **Look at 30 chunks by eye.** If a chunk would not make sense to you alone, it will not make sense to the model.
3. **Respect structure first, size second.**
4. **Experiment with data.** Sweep size and strategy against a labeled question set.
5. **Index for matching, read for context** (small-to-big) when facts need surrounding text.

### 4.10 Traps

- Using the default chunker without ever reading a chunk.
- Splitting tables, code, and lists.
- Chunks that begin with "This" or "However".
- Ignoring the embedding model's input limit.
- Huge overlap that multiplies near-duplicates.
- Boilerplate-only chunks (tables of contents, disclaimers) that match many queries.
- Mixing very different content types with one chunker.
- Changing the chunker without reindexing everything (mixed old and new chunks).

### 4.11 Practice (with answers)

1. 1,000 words, chunks of 200 with 20 overlap. How many chunks? *Answer:* Step 180. Starts at 0, 180, 360, 540, 720, with the last start 720 covering 720 to 920, so a sixth chunk starts at 900 covering 900 to 1,000. That is **6 chunks**. (Check: i = 720, 720 + 200 = 920 < 1,000, so continue, i = 900, 900 + 200 >= 1,000, stop.)
2. Why prepend a heading path? *Answer:* It supplies the topic and scope that a short chunk lacks, improving both retrieval and the model's reading.
3. A chunk of 900 tokens is embedded with a 512-token model. What happens? *Answer:* Often the last 388 tokens are silently ignored, so facts in the tail are unsearchable.
4. When prefer small-to-big? *Answer:* When precise matching needs small units but understanding needs surrounding context.

### 4.12 Scenario questions

**S12. "The model gives half of a procedure (steps 1 to 3 of 6)."**
*Answer:* The procedure was split across chunks and only one was retrieved. Chunk by structure (keep a numbered list with its heading together), use parent retrieval or neighbor expansion, and raise k for procedure questions.

**S13. "Questions about 'Germany' return text about France."**
*Answer:* Chunks lack the country context (the heading said "Germany" but the chunk text did not). Prepend section path and metadata, filter by country when the query names one, and verify with a test set.

**S14. "Retrieval recall improved when we made chunks smaller, but answers got worse."**
*Answer:* Small chunks are matched precisely but lack context for generation. Use small-to-big: index small, return the parent section.

**S15. "Our index has many near-identical chunks."**
*Answer:* Overlap plus repeated boilerplate or versioned duplicates. Deduplicate documents and chunks at ingestion (hash or Jaccard), reduce overlap, and dedupe again when building context.

**S16. "A table was split into two chunks and the second one has no header."**
*Answer:* Repeat the header row in every table chunk, or chunk by row group with headers, or convert rows to sentences.

**S17. "How do we choose the chunk size for a new corpus?"**
*Answer:* Start at 300 to 500 tokens, structure-aligned, with overlap of 10 to 20 percent. Build a labeled question set and sweep sizes. Choose by retrieval recall at k and answer quality, and also check cost and latency.

### 4.13 Interview questions

1. **How do you choose a chunking strategy?** (Based on document structure and question types: structure-aware first, recursive as a fallback, small-to-big for precision plus context, tuned by evaluation.)
2. **What are the trade-offs of chunk size?** (Small is precise but loses context. Large is complete but dilutes embeddings and adds noise and cost.)
3. **What is overlap for, and what are its costs?** (Reduces boundary cuts. Creates near-duplicates and storage cost.)
4. **How do you chunk tables, code, and FAQs?** (Keep headers with rows, split code by function with signature, one chunk per question and answer.)
5. **What is contextual retrieval or chunk enrichment?** (Prepending document and section context, or a generated summary, to each chunk before embedding.)

### 4.14 Recap

Chunking decides what can be found and read. Aim for **self-contained, focused, right-sized, annotated** chunks that respect **structure**. Start with structure-aware or recursive splitting at a few hundred tokens, **add heading paths**, use **small-to-big** when needed, mind the **embedding input limit**, and **tune against your own questions**.

---

## Chapter 5: Metadata, enrichment, and what to store

### 5.1 Why this matters

Chunks without metadata are anonymous strings. **Metadata makes retrieval controllable** (filter by country, date, or document type), **answers verifiable** (citations), **access safe** (permissions), and the system **maintainable** (versions, deletion, reprocessing). Many "mysterious" production failures are missing or wrong metadata.

### 5.2 Try it first

A policy was updated in March. Both the old and new versions are in the index. A user asks about the policy and gets the old rule. What **metadata** would have prevented this, and **where** would you use it? (Compare with 5.4.)

### 5.3 What to store with each chunk

| Group | Fields | Used for |
|---|---|---|
| **Identity** | `chunk_id` (stable), `doc_id`, `ordinal`, `parent_id`, `prev_id`, `next_id` | updates, neighbors, small-to-big, deduplication |
| **Provenance** | `source_uri`, `title`, `section_path`, `page`, `url_anchor`, `extraction_method`, `parser_version` | citations, debugging, reprocessing |
| **Version and time** | `doc_version`, `effective_date`, `modified_at`, `ingested_at`, `status` (active, superseded, deleted) | freshness, "latest only" filtering, audit |
| **Access** | `tenant_id`, `acl` (users, groups), `visibility` (public, staff) | permission filtering |
| **Classification** | `doc_type` (policy, FAQ, ticket), `language`, `country`, `product`, `audience`, `tags` | filters, boosting, routing |
| **Trust** | `source_trust` (official, user-generated, external web), `owner`, `review_status` | ranking, injection risk, authority |
| **Content hashes** | `text_hash`, `doc_hash` | change detection, duplicate detection, embedding cache |
| **Embedding info** | `embedding_model`, `embedding_version`, `chunker_version` | safe model upgrades |
| **Enrichment** | `summary`, `keywords`, `entities`, `hypothetical_questions` | better retrieval |
| **Quality** | `quality_score`, `pii_flags`, `language_confidence` | filtering and compliance |

**Answer to the "try it first" question:** `doc_version`, `effective_date`, and `status` (with `superseded` for old versions). Use them as a **retrieval filter** (`status = active`), or as a **tie-breaker** that prefers the latest effective version when versions of the same document appear. Also keep `valid_from` and `valid_to` if questions can be about a past date.

### 5.4 Stable ids and idempotent ingestion

Ids must be **deterministic**, so reprocessing the same document **replaces** chunks instead of duplicating them:

```python
import hashlib


def text_hash(text: str) -> str:
    return hashlib.sha256(text.encode()).hexdigest()[:12]


def chunk_id(doc_id: str, ordinal: int, text: str) -> str:
    return hashlib.sha256(f"{doc_id}:{ordinal}:{text_hash(text)}".encode()).hexdigest()[:12]


a = chunk_id("policy-7", 0, "Refunds take 5 days.")
assert a == chunk_id("policy-7", 0, "Refunds take 5 days.")        # the same input gives the same id
assert a != chunk_id("policy-7", 0, "Refunds take 7 days.")        # a changed text gives a new id
assert a != chunk_id("policy-7", 1, "Refunds take 5 days.")        # a different position gives a new id
```

With ids and hashes you can **diff** a new version against the old: unchanged chunks keep their vectors (no re-embedding cost), new chunks are embedded, and removed chunks are deleted (Chapter 19).

### 5.5 Deduplication

Duplicates waste context, skew results (the same text three times looks like consensus), and cause stale copies to surface.

- **Exact duplicates:** compare `doc_hash` or `text_hash`.
- **Near duplicates** (the same document with small edits, mirrored pages, email quotes): compare **sets of word shingles** with **Jaccard similarity** (the size of the intersection divided by the size of the union), or use MinHash for scale.
- **Version duplicates:** keep the latest, mark older ones `superseded`.

```python
def shingles(text: str, n: int = 3) -> set[tuple[str, ...]]:
    words = text.lower().split()
    return {tuple(words[i:i + n]) for i in range(len(words) - n + 1)}


def jaccard(a: set, b: set) -> float:
    return len(a & b) / len(a | b) if a | b else 0.0


a = shingles("refunds are issued within five business days after approval by the team")
b = shingles("refunds are issued within five business days after approval by our team")
c = shingles("shipping is free for orders over fifty dollars")
assert round(jaccard(a, b), 3) == 0.667          # 8 shared shingles out of 12 in the union
assert jaccard(a, c) == 0.0
```

### 5.6 Enrichment techniques

| Technique | What it adds | Cost and risk |
|---|---|---|
| **Heading path and title prefix** | context for ambiguous chunks | free, always do it |
| **Document and section summaries** | a "table of contents" level for coarse retrieval | model cost, summaries can be wrong |
| **Hypothetical questions** (generate questions each chunk answers, index them) | bridges the gap between how users ask and how documents are written | model cost, quality varies |
| **Keywords and entities** (products, people, error codes) | exact-match filters and boosts | extraction errors |
| **Classification** (document type, audience, country) | filters and routing | misclassification hides documents |
| **Language detection** | language-specific handling and filtering | errors on short text |
| **PII and sensitivity tagging** | compliance and filtering | missed items |
| **Quality scoring** | down-rank or drop junk | threshold tuning |
| **Canonicalization** (normalize product names, units, dates) | consistent matching | needs rules |

**Rule:** every enrichment is **a model or rule that can be wrong**. Store it as metadata (not by silently rewriting the source text), version it, and evaluate whether it **improves retrieval** before keeping it.

### 5.7 A chunk record with checks

```python
from dataclasses import dataclass, field

REQUIRED = ("chunk_id", "doc_id", "text", "tenant_id", "acl", "doc_version", "status", "source_uri")


@dataclass
class Chunk:
    chunk_id: str
    doc_id: str
    text: str
    tenant_id: str
    acl: list[str]
    doc_version: int
    status: str
    source_uri: str
    section_path: str = ""
    page: int | None = None
    extra: dict = field(default_factory=dict)


def validate_chunk(c: Chunk) -> list[str]:
    problems = []
    for name in REQUIRED:
        value = getattr(c, name)
        if value in ("", None, []):
            problems.append(f"missing {name}")
    if c.status not in {"active", "superseded", "deleted"}:
        problems.append("bad status")
    return problems


ok = Chunk("c1", "d1", "Refunds take 5 days.", "acme", ["public"], 3, "active", "wiki/refunds")
assert validate_chunk(ok) == []
bad = Chunk("c2", "d1", "Text", "acme", [], 3, "live", "wiki/refunds")
assert validate_chunk(bad) == ["missing acl", "bad status"]        # an empty ACL must never mean "everyone"
```

Fail ingestion on invalid records. **A chunk with no ACL or tenant must never reach the index.**

### 5.8 Pipeline versioning

Store `parser_version`, `chunker_version`, `embedding_model`, and `enrichment_version` on each chunk (or document). When any of them changes you can **find exactly which documents are stale**, reprocess **only those**, and **run old and new indexes side by side** to evaluate before switching.

### 5.9 How to think

1. **Decide the filters you will need before you index.** Retrofitting metadata means reprocessing everything.
2. **Make ids and hashes deterministic.** It makes updates cheap and idempotent.
3. **Metadata is for control, text is for meaning.** Do not bury filterable facts only in the chunk text.
4. **Enrichment is a hypothesis.** Test it.
5. **Treat the index as a product** with a schema, validation, and owners.

### 5.10 Traps

- Indexing without document versions, then serving superseded text.
- Missing or empty ACLs treated as "public".
- Rewriting source text with generated summaries, then citing the summary as if it were the source.
- No stable ids, so every reindex duplicates the corpus.
- Too many free-form tags that nobody maintains.
- Embedding the metadata as text when it should be a filter (and then failing to filter).
- No record of which embedding model produced each vector.

### 5.11 Practice (with answers)

1. Why store `text_hash`? *Answer:* Change detection and an embedding cache: unchanged text keeps its vector.
2. What should ingestion do with a chunk whose ACL is empty? *Answer:* Reject it, or default to the most restrictive visibility. Never default to public.
3. How do you prefer newer policy versions without deleting old ones? *Answer:* Filter `status = active` by default, and support `as_of_date` filtering for historical questions.
4. Two near-duplicate pages have Jaccard 0.92. What do you do? *Answer:* Keep one canonical version (or the latest), mark the other as a duplicate or superseded, and avoid retrieving both.

### 5.12 Scenario questions

**S18. "The assistant cites a document the user is not allowed to see."**
*Answer:* The ACL was missing, wrong, or not applied in retrieval. Check the chunk's ACL, check that the filter is applied **inside** the search (not after), and check ACL sync from the source. Add cross-user tests.

**S19. "After re-ingesting, the number of chunks doubled and answers show duplicates."**
*Answer:* Ids were not deterministic, so new chunks were added instead of replacing old ones. Use stable ids from document id, ordinal, and content hash, and delete chunks no longer present.

**S20. "Users ask about 'last year's policy' and get today's."**
*Answer:* Support time-aware retrieval: store effective dates and statuses, extract the date from the query, and filter or prefer by it. Without validity dates, historical questions cannot be answered correctly.

**S21. "Our generated chunk summaries sometimes contain wrong facts, and answers repeat them."**
*Answer:* The summary was indexed as if it were source text. Store summaries as **retrieval aids only**, always return and cite the **original text**, and evaluate summaries for faithfulness.

**S22. "We changed the embedding model and want to roll back if it is worse."**
*Answer:* Build a **second index** with the new model (with `embedding_model` recorded), evaluate both on the golden set, switch queries gradually, and keep the old index until confident.

### 5.13 Interview questions

1. **What metadata do you store for each chunk and why?** (Identity, provenance, version, access, classification, trust, hashes, and embedding info, for filtering, citation, security, and maintenance.)
2. **How do you make ingestion idempotent?** (Deterministic ids from document, position, and content hash, with diffing and deletion of removed chunks.)
3. **How do you handle multiple versions of a document?** (Status and effective dates, filter active versions, optionally support as-of queries.)
4. **How do you deduplicate content?** (Exact hashes, shingle Jaccard or MinHash for near duplicates, and version rules.)
5. **Why version the embedding model and chunker?** (To reprocess selectively and compare indexes safely.)

### 5.14 Recap

Store **identity, provenance, version, access, classification, trust, hashes, and pipeline versions** with every chunk. Use **stable ids** and **hashes** for idempotent updates, **dedupe** aggressively, treat enrichment as testable hypotheses, and **validate records** so a chunk without an ACL never enters the index.

---

## Checkpoint for Part 1

**Check yourself (answers below).**

1. State the three questions that locate any RAG failure.
2. Name four stages where a wrong number in an answer could originate.
3. Why is a flattened table dangerous, and what is the fix?
4. Why remove repeated headers and footers before chunking?
5. Why does a chunk beginning with "This applies..." cause trouble?
6. What is small-to-big retrieval?
7. What happens when a chunk exceeds the embedding model's input limit?
8. Why must chunk ids be deterministic?
9. What metadata prevents serving an outdated policy?
10. What should happen to a chunk with an empty ACL?

**Answers.**

1. Is the answer in the corpus and correctly extracted? Was it retrieved and included in the final prompt? Did the model use it faithfully?
2. Extraction (misread or shifted), chunking (split from qualifiers), source versioning (old document indexed), retrieval or ranking (wrong chunk), and generation (prior knowledge blended in).
3. It loses which value belongs to which row and column, so the model guesses. Keep the structure or convert rows to self-describing sentences.
4. Otherwise noise appears in every chunk, polluting similarity and wasting tokens.
5. The chunk is ambiguous alone ("this" has no referent), so it is poorly embedded and poorly understood by the model.
6. Index small units for precise matching, and return the larger parent (or neighbors) to the model for context.
7. Many models silently truncate, so the tail of the chunk is unsearchable.
8. So reprocessing replaces chunks instead of duplicating them, and diffs can skip unchanged ones.
9. Document version, effective date, and status, used as filters or tie-breakers.
10. Reject it (or default to the most restrictive visibility). Never treat it as public.

**Next: Part 2 covers retrieval: embeddings and indexes, hybrid search, query understanding, reranking, and advanced patterns.**

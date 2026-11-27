# The Books

This folder holds the final book series: **4 Python books** and **7 DSA books**. Each book teaches the concepts *and* how to think with them: how to build logic, how to recognize which tool a problem needs, how to solve it step by step, and the tips, tricks, and traps that make it stick.

The 12-week roadmap (`../PYTHON_AI_ENGINEER_ROADMAP_12_WEEKS.md`) tells you *what to do and when*. These books teach you *how*.

---

## Reading order

| Step | Books | Why this order |
|---|---|---|
| 1 | **P1, P2** | The Python you need for both DSA and AI engineering |
| 2 | **DSA 1 to 6** | Start the logic warm-up (CSES, Codeforces 800 to 1000) at the same time |
| 3 | **P3, P4** | Before AI engineering. Can run alongside DSA 4 to 6 |
| 4 | **DSA 7** | Once contests feel comfortable |

---

## Python series (`books/python/`)

| # | File | Book | Contents |
|---|---|---|---|
| P1 | `p1-python-foundations.md` | **Python Foundations** | How Python runs, thinking like a programmer, values and types, mutability, operators and logic, strings, control flow and loop patterns, functions, scope, recursion basics, lists, tuples, dicts, sets, comprehensions, files, JSON and CSV, exceptions, modules and packages, virtual environments and `uv`, standard library tour, regex, dates and times, a logic-building workshop |
| P2 | `p2-objects-idioms-typing.md` | **Objects, Idioms, and Typing** *(chapters 10 to 14 compact)* | Classes, special methods, properties and class methods, dataclasses, inheritance vs. composition and protocols, iterators and generators, decorators, context managers, type hints, Pydantic, design patterns, `pytest`, professional practice |
| P3 | `p3-advanced-python.md` | **Advanced Python** *(compact)* | Performance and CPython internals (profiling, memory, reference counting, the GIL), threads and processes, `asyncio`, reliable HTTP clients, logging and configuration, databases and security, packaging and Docker |
| P4 | `p4-python-for-data-and-ai.md` | **Python for Data and AI Work** | The shape of an AI application, NumPy, pandas, statistics and evaluation metrics, text processing and chunking, embeddings and vector search, calling language models (adapters, retry, cache, structured output, cost), a RAG pipeline, an agent loop, evaluating AI systems, safety and reliability, and a capstone blueprint |

## DSA series (`books/dsa/`)

| # | File | Book | Contents |
|---|---|---|---|
| 1 | `01-thinking-and-measuring.md` | **Thinking and Measuring** | The thinking loop, the brute-force toolkit, the seven upgrade moves, the trigger sheet, Big-O, the cost of Python operations, how to learn DSA |
| 2 | `02-arrays-strings-hashing-two-pointers-sliding-window.md` | **Arrays, Hashing, Two Pointers, Sliding Window** | Arrays, hashing, sorting as a technique, two pointers, sliding window, prefix sums, strings, grids |
| 3 | `03-stacks-queues-linked-lists-recursion-binary-search.md` | **Stacks, Queues, Linked Lists, Recursion, Binary Search** | Stack, monotonic stack, queue and monotonic queue, linked-list pointer tricks, recursion, binary search on indices and on the answer, sorting algorithms |
| 4 | `04-trees-heaps-tries.md` | **Trees, Heaps, Tries** | Tree DFS and BFS, binary search trees, heaps (top K, two heaps, K-way merge), tries |
| 5 | `05-graphs-backtracking.md` | **Graphs and Backtracking** | Graph BFS and DFS, grids, topological sort, union-find, shortest paths, backtracking |
| 6 | `06-dp-greedy-intervals-bits-math.md` | **DP, Greedy, Intervals, Bits, Math** | Dynamic programming (1D, 2D, knapsack, LIS, and more), greedy, intervals, bit manipulation, math |
| 7 | `07-competitive-programming-and-logic.md` | **Competitive Programming and Logic Building** | Ad hoc and constructive problems, number theory, combinatorics, Fenwick and segment trees, advanced graphs, string algorithms, contest strategy, fast Python |

---

## The chapter standard (every chapter follows it)

Each chapter moves slowly from "why" to "I can do this myself". The sections, in order:

| # | Section | What it does |
|---|---|---|
| 1 | **Why this matters** | Where this shows up in DSA, AI engineering, and interviews |
| 2 | **Try it first** | A small problem to attempt *before* the explanation, for 10 to 20 minutes. Failing is fine. The chapter then answers a question you already have |
| 3 | **The idea in plain words** | The concept explained simply, with **one picture** to remember it by |
| 4 | **Step by step** | Small concepts in order, each with a short code example and its output |
| 5 | **How to recognize it** | Trigger words and signals that tell you to reach for this tool |
| 6 | **How to think** | The reasoning: brute force first, what it repeats, how to improve it, the invariant |
| 7 | **Tips, tricks, and memory hooks** | One-line rules you can say out loud, shortcuts, mnemonics |
| 8 | **Traps and debugging** | Mistakes people really make, and a checklist to find them |
| 9 | **Logic-building drills** | Predict the output, trace by hand, fix broken code, write from a spec without help |
| 10 | **Exercises with answers** | Graded from easy to hard. Try them before reading the answers |
| 11 | **Interview questions with answers** | Including the follow-up questions interviewers ask |
| 12 | **Corner** | Python books: an *AI engineering corner*. DSA books: a *pattern card* (signal, idea, template, invariant, traps) and a problem list |
| 13 | **Recap** | A short cheat sheet for revision |

Every book also has:
- A **"How to use this book"** opening.
- A **mixed review** at the end, with problems from all chapters in random order, so you must choose the tool yourself.
- A **level test** (DSA books) or a **mastery checklist** (Python books).

### Writing rules

- Go slowly. Never introduce two new ideas in one step.
- Explain *why* before *how*.
- Every code example is short, runnable, and shows its output.
- Plain language. Define every term the first time it appears.
- Brute force first, then improve. Always state time and space cost in DSA books.

---

## Status

| Book | Status |
|---|---|
| P1 Python Foundations | **Written** (24 chapters, `python/p1-python-foundations.md`) |
| P2 Objects, Idioms, and Typing | **Written** (14 chapters, chapters 10 to 14 compact) |
| P3 Advanced Python | **Written** (8 chapters, compact) |
| P4 Python for Data and AI Work | **Written** (12 chapters) |

*All Python code examples were checked by reading, not by running. Run each file's examples before relying on them, and expect to fix a few.*
| DSA Roadmap and Trigger Sheet (`dsa/00-dsa-roadmap.md`, `dsa/00-trigger-sheet.md`) | **Written** |
| DSA 1 Thinking and Measuring (`dsa/01-thinking-and-measuring.md`) | **Written** (11 chapters, training-manual format, Level 0 test) |
| Python for Problem Solving (`dsa/01-python-for-problem-solving.md`) | Kept as the Python toolkit for DSA. Audited: about 80% of the needed Python. Missing: bit operations, typing imports, ceiling division, generators, design-problem classes, `__repr__`. Still in documentation format, to be reworked to the training format |
| DSA 2 to 7 (`dsa/02-...` to `dsa/07-...`) | **Written** in the deep Part A/B/C training format. Each book ends with a mixed review, a level test and a recognition-training chapter. Code was checked by hand-tracing, not run |
| System Design in the Age of AI (`system-design/`, 8 files: thinking, building blocks, classic designs, AI systems, practice, interview toolkit, more classic designs, any-problem method) | **Written** |
| LLM Fundamentals for Engineers (`llm/`, README plus 4 parts, 17 chapters) | **Written** |
| RAG: The Complete Book (`rag/`, README plus 6 parts, 21 chapters) | **Written** |
| Agents book (`agents/`) | After RAG |

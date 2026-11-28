# LLM Systems Engineering: the 8-book series

**What this is.** A self-contained library that takes you from "what is a neuron" to "design a Lovable-style app builder, defend the GPU bill, and win the architecture debate". It exists because an architect's interview went below the API into KV caching, prefill and decode, PD disaggregation, speculative decoding, MoE versus dense, SLM training and cost. Those topics live in a field called **LLM systems** (MLSys for models, MLOps and LLMOps for operating them), and most AI-engineer prep never touches it.

**Last research pass:** 28 November 2026. Hardware, prices, models and benchmarks change monthly. Every volatile number carries its source and date, so you can re-check it.

**Status: complete.** All eight books are written (about 104,000 words), cross-references are checked, and each book keeps its questions at the end.

---

## 1. Your 5-volume pipeline versus what I had built, and the merge

| Dimension | Your 5-volume pipeline | What I had built | Verdict |
|---|---|---|---|
| Organising idea | One book per layer of the stack, in a clean order (economics, silicon, serving, post-training, product) | Part-based monolith that followed the interview questions | **Yours.** Layers are easier to learn and to reuse |
| Chapter template | Intuition, formal model, worked example, ASCII diagram, anti-patterns | Worked examples and questions, less consistent | **Yours.** I adopted it for every chapter |
| Math coverage | Very explicit: expected cost with retries, break-even `N*`, MoE aux loss, pipeline bubble, TP all-reduce volume, speculative speedup, LoRA, KD, DPO, GRPO, Pass@k, bandits | Strong on roofline, KV, FLOPs, caching break-even, speculative math | **Merged.** Both sets are now in |
| Application economics (agent loops, quadratic context, routing, CapEx versus OpEx) | A whole volume | Scattered | **Yours** (Book 4) |
| Code-engine internals (AST, tree-sitter, repo map, DFA masks, sandboxes, Pass@k, bandits) | A whole volume | Only a Lovable sketch | **Yours** (Book 6) |
| Real data and sources | None cited, no 2026 figures | Sourced facts (Lovable, Manus, DeepSeek, DistServe, Mooncake) and 2026 prices | **Mine.** Added GPU, price and model data from Nov 2026 |
| Fundamentals (neurons, backprop, tokens, attention from scratch) | Assumed | Assumed | **Gap in both.** New Book 0 |
| Pretraining, scaling laws, distributed training failures | Missing | Missing | **Gap in both.** New chapters in Book 2 |
| MLOps and LLMOps (registry, CI/CD, Kubernetes, autoscaling, observability, rollouts) | Missing | Missing | **Gap in both.** New Book 5 |
| Context engineering (Manus, Anthropic), hybrid and linear attention, FP4 | Missing | Partly | **Added** |
| Security of generated apps (the Lovable RLS CVE) | Missing | Missing | **Added** to Book 6 |
| Hardware generations (H100, H200, B200, B300, Rubin) | H100 and A100 only | H100 only | **Updated** to Rubin |
| Interview material | None | Q&A interleaved in chapters | **Moved to the end** of each book, plus a playbook (Book 7) |
| Delivery method | One chapter per chat, wait for confirmation | Written in large chunks | Chunks, with this file tracking progress |

**Result:** your layered structure and chapter template, my sourced data and worked numbers, plus the three layers neither of us had (foundations, pretraining and training operations, MLOps).

---

## 2. The books

| Book | File | Title | Layer | Words | You will be able to |
|---|---|---|---|---|---|
| **0** | `book0-foundations.md` | Foundations: from neuron to transformer | Concepts | 8.9k | Explain how an LLM is built and run, with real numbers |
| **1** | `book1-hardware-and-model-physics.md` | Hardware and model physics: GPUs, dense and MoE models, parallelism | Silicon and architecture | 13.5k | Count parameters, FLOPs and bytes; explain why decode is memory-bound |
| **2** | `book2-training-llms-and-slms.md` | Training LLMs and SLMs: pretraining, post-training, distillation, RL | Training | 14.5k | Plan a training run, fine-tune an SLM, design a reward |
| **3** | `book3-inference-engines.md` | Inference engines: KV cache, batching, caching, PD, speculation, quantization | Serving runtime | 18.1k | Size a serving fleet; explain every term an inference engineer uses |
| **4** | `book4-economics-caching-routing.md` | AI economics, caching and routing | Application and cost | 10.2k | Model agent cost, choose API versus self-host, design routers |
| **5** | `book5-mlops-llmops-platform.md` | MLOps and LLMOps platform | Operations | 9.2k | Ship, monitor, roll back and cost-control model systems |
| **6** | `book6-code-engines-and-evals.md` | Autonomous code engines and evaluation (a Lovable-style builder) | Product | 11.3k | Architect the builder and prove which model to use where |
| **7** | `book7-playbook-drills-debates-glossary.md` | The architect's playbook: speakable answers, design drills, debates, glossary | Interview and practice | 18.3k | Defend designs live; speak every buzzword correctly |

**Reading order:** 0, 1, 3, 4, 2, 5, 6, 7. (Books 1 and 3 give you the vocabulary your interviewer used. Book 4 gives the business reasoning. Book 2 is the deep training dive.) If you have only a weekend: Book 1 Chapter 1, Book 3 Chapters 1, 2, 4 and 5, Book 4 Chapters 1 to 3, then Book 7 (its Chapter 7 has a 14-day plan and a 3-day plan).

## 3. Conventions

Every chapter has: an intuition, the formal model with equations, worked numbers, diagrams, tips and tricks, anti-patterns, and "debate" boxes for the arguments architects actually have. Interview questions live at the **end** of each book.

> **Analogy.** A running story that makes the idea stick.
> **Tip / Trick.** Practical shortcuts.
> **Trap.** Where people go wrong.
> **Debate.** Both sides of a real argument, and how to decide.

The running metaphor for serving is **the restaurant**: the GPU is a kitchen, HBM is the walk-in fridge down the hall, SRAM is the cutting board, the KV cache is each table's order notepad, prefill is reading the whole order, decode is plating one dish at a time. For training it is **school**: pretraining is reading the whole library, SFT is an apprenticeship, RL is graded practice, distillation is copying the professor's notes, LoRA is sticky notes in the margins instead of rewriting the textbook.

All arithmetic and code was checked by hand and by reading, never run. Prices and benchmarks are time-stamped. Numbers in worked examples that are labelled "illustrative" (parts of Books 4 and 6) teach a method and are not measurements of any real product.

## 4. Progress

- [x] Book 0 Foundations
- [x] Book 1 Hardware and model physics (restaurant analogy, hardware landscape, profiling, drills)
- [x] Book 2 Training (new pretraining, distributed training and scaling-law chapters; SLM landscape, blueprints, evaluate and deploy; drills)
- [x] Book 3 Inference engines (PD in practice, operating engines, 2026 frontier, drills)
- [x] Book 4 Economics
- [x] Book 5 MLOps and LLMOps
- [x] Book 6 Code engines and evals
- [x] Book 7 Playbook
- [x] Cleanup: old monolith removed, cross-references fixed to the Book and Chapter numbering below, structural checks run

## 5. What the interview asked, and where it is answered

| Interview topic | Where |
|---|---|
| Build Lovable with agents | Book 6 Chapters 1 and 9; Book 7 Section 2.10 and Drill D1 |
| SLMs: use, train | Book 2 Chapters 9 to 12 (methods in 4 to 7); Book 4 Chapter 3; Book 7 Section 2.6 |
| Cost optimisation | Book 4 Chapters 1 to 6; Book 3 Chapters 4 to 8; Book 7 Section 2.8 |
| KV caching | Book 3 Chapters 2 to 4; Book 7 Section 2.1 |
| Caching components so agents don't reinvent the wheel | Book 4 Chapter 4.3; Book 6 Chapters 2, 5, 9; Book 7 Section 2.9 |
| DeepSeek, open models, MoE versus dense | Book 1 Chapter 3; Book 7 Section 2.5 and Debate 4.1 |
| Prefill, decode, PD | Book 3 Chapters 1 and 5; Book 7 Sections 2.2 and 2.3 |
| Speculative decoding | Book 3 Chapter 6; Book 7 Section 2.4 |
| Evaluating four coding models, model per step | Book 6 Chapters 6 and 7; Book 4 Chapter 2; Book 7 Section 2.11 |
| Why agents and not an SLM (training is one-time) | Book 4 Chapter 3.5; Book 7 Section 2.7 |
| "It is slow" or "it is expensive": what do you do? | Book 7 Section 2.12 |
| Words you might not know | Book 7 Chapter 5 (glossary) |

## 6. Contents at a glance

**Book 0.** 1 The map. 2 Numbers that learn (neurons, loss, backprop, Adam). 3 Language as numbers (tokens, embeddings). 4 Attention and the transformer from scratch. 5 How a model is made (pipeline, scaling laws, reasoning models). 6 Sampling and the generation loop. 7 The architecture zoo. 8 Napkin maths. 9 Exercises with answers.

**Book 1.** 1 GPU hardware and the roofline. 2 Parameter and FLOP math of dense transformers. 3 Mixture of experts and the DeepSeek case study. 4 Multi-GPU parallelism (DP, TP, PP, EP, SP, CP). 5 The 2026 hardware landscape. 6 Profiling and performance debugging. 7 Drills and interview questions.

**Book 2.** Part A: 1 Pretraining pipeline. 2 Distributed training in practice. 3 Scaling laws and compute budgeting. Part B: 4 SFT and data engineering. 5 Training memory, LoRA, QLoRA, multi-LoRA. 6 Distillation. 7 DPO, GRPO and RL with verifiable rewards. 8 Tooling and recipes. Part C: 9 SLMs: good, bad, and in agents. 10 The LLM-to-SLM pipeline. 11 Five project blueprints. 12 Evaluate, deploy, maintain. Then drills and interview questions.

**Book 3.** 1 Prefill, decode and latency metrics. 2 The KV cache. 3 Batching, PagedAttention, chunked prefill. 4 Prefix caching, tiering, KV-aware routing. 5 PD disaggregation. 6 Speculative decoding. 7 Constrained decoding. 8 Quantization. 9 Engines and orchestrators compared. 10 Operating an engine. 11 The 2026 serving frontier. 12 Drills and interview questions.

**Book 4.** 1 Agent-loop mathematics. 2 Reliability maths and cost per success. 3 CapEx versus OpEx. 4 Caching and routing. 5 FinOps. 6 Unit economics of a Lovable-style build. 7 Tips, debates, anti-patterns. 8 Drills and interview questions.

**Book 5.** 1 What is different about LLM MLOps. 2 Data, experiments, reproducibility. 3 CI/CD for models, prompts, configs. 4 The serving platform on Kubernetes. 5 The LLM gateway. 6 Observability, SLOs, online evaluation. 7 Security and safety operations. 8 Reliability engineering. 9 GPU fleet and FinOps. 10 Governance. 11 Reference architecture and roadmap. 12 Tips and anti-patterns. 13 Drills and interview questions.

**Book 6.** 1 What an app builder really is. 2 Understanding code (parsing, repo maps). 3 Making edits (apply models, patching). 4 Sandboxes and verification. 5 Backend, security, headline failures. 6 Evaluation maths. 7 Choosing among four models. 8 Online evaluation and bandits. 9 Reference architecture and build plan. 10 Tips and anti-patterns. 11 Drills and interview questions.

**Book 7.** 1 What you were asked, mapped to books. 2 Twelve speakable answers. 3 Design rubric and six design drills. 4 Ten debates. 5 Glossary. 6 Cheat sheets. 7 14-day study plan. 8 Forty-question mock interview. 9 Sources.

## 7. Known limits

- **Nothing was executed.** Code, commands and arithmetic were checked by reading and by hand. Run code before you rely on it. Library flags and APIs (vLLM, TRL, verl, Dynamo, llm-d) change between releases.
- **Volatile data.** API prices, GPU rental rates, benchmark rankings and model releases are dated 28 November 2026. Third-party trackers sometimes disagree (some cache multipliers). Confirm on the provider's page before quoting.
- **Company claims.** Statements about how Lovable, Cursor, Manus and others work come from their own public posts, linked inline. Where something is my design suggestion, the text says so. Third-party incident write-ups (for example the April 2026 Lovable report) are flagged for verification.
- **Illustrative numbers.** Worked examples that say "illustrative" are teaching figures, not measurements.

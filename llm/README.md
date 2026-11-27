# LLM Fundamentals for Engineers

One book, in four files, that teaches **how large language models work, how to use them well, how they fail, and how to adapt them**, at the depth an AI engineer needs. It is the foundation for the RAG book and the Agents book that follow.

---

## Who this is for and what you get

You can already write Python (books P1 to P4) and you know the system design ideas (system design books). This book gives you the **model-side knowledge** that those books treated as a black box:

- what a model actually does when it "answers",
- why tokens, context windows, and sampling behave the way they do,
- how models are trained, and why that explains their strengths and failures,
- how to prompt, force structure, and call tools reliably,
- how to evaluate models without fooling yourself,
- when to fine-tune, and when not to,
- what a model call costs and how long it takes.

**The goal is judgment, not trivia.** After this book you should be able to look at a failing LLM feature and say *why* it fails and *what to change*.

## How each chapter is built

Every chapter has: **why it matters**, a **try it first** question, **the idea in plain words**, **worked material** (often a tiny runnable model in pure Python), **how to think**, **traps**, **practice with answers**, **interview questions**, and a **recap**.

## About the code

- The code is small, pure Python, standard library only, with `assert` lines that state what must hold.
- **No API key and no model download is needed.** Where a real model would be used, the code uses a **toy or scripted stand-in** that shows the mechanism. Real calls are shown as short, clearly marked sketches.
- The toy models teach **mechanisms** (tokenization, attention, sampling). They are not real language models.
- All code was checked by reading, not by running. Run it before relying on it.

## About numbers and names

Model names, prices, context sizes, and benchmark scores **change every few months**. Anything of that kind in this book is **illustrative** and dated by the time you read it. The **mechanisms and the judgment** are what last. Always check the provider's current documentation for real numbers.

## Structure

| File | Part | Chapters |
|---|---|---|
| `01-foundations.md` | **How models work** | 1. What an LLM is. 2. Tokens and tokenization. 3. Embeddings and vectors. 4. Attention and the transformer |
| `02-training.md` | **How models are made** | 5. Pretraining, instruction tuning, and preference tuning. 6. Scale, data, and compute. 7. The model landscape and how to choose |
| `03-using-models.md` | **How to use models** | 8. Inference and sampling. 9. Context windows, KV cache, and long context. 10. Prompting. 11. Structured output and tool calling. 12. Reasoning models |
| `04-reliability.md` | **Making models dependable** | 13. Failure modes. 14. Evaluating models. 15. Fine-tuning and adaptation. 16. Cost, latency, and the API landscape. 17. Safety and security. Final checkpoint and a 6-week study path |

## Prerequisites

Python books P1 to P4 (especially P4, which builds an adapter around a model call). Math needed: basic algebra and the idea of a probability. Everything else is explained as it appears.

## Status

| File | Status |
|---|---|
| `01-foundations.md` | Written |
| `02-training.md` | Written |
| `03-using-models.md` | Written |
| `04-reliability.md` | Written (includes the final checkpoint, a capstone, and a 6-week study path) |

# AI Agents: The Complete Book

One book, in six files, that teaches how to **design, build, secure, evaluate, debug, and operate AI agents**: systems where a language model decides which tools to call, in a loop, to finish a task. It is written to be self-contained. You should not need an outside source to understand the ideas, build a working agent, and answer interview and incident questions about it.

It builds on the **LLM Fundamentals** book (tool calling, structured output, evaluation, safety) and the **RAG** book (retrieval as a tool, permissions, verification).

---

## What "complete" means here

An agent is a pipeline of decisions, and each decision can fail. The book follows the whole life of an agent:

```text
decide if you need an agent at all -> the loop -> tools -> context and memory -> patterns (workflows, planning)
   -> protocols (MCP, A2A) and multi-agent systems -> durability and approvals -> safety and security
   -> evaluation -> debugging -> observability and cost -> rollout and the autonomy ladder
```

For every topic you get the **idea**, **how it breaks**, **how to detect it**, **how to fix it**, a **small runnable model of the mechanism**, and **scenario and interview questions with answers**.

## Questions this book is built around

- *"When should I use an agent, and when is a plain workflow better?"*
- *"My agent loops, calls the wrong tool, or stops too early. Why?"*
- *"It worked in the demo, but one run in ten fails. How do I measure and fix that?"*
- *"A web page told my agent to email our data to someone. What now?"*
- *"The server restarted in the middle of a run. How do I avoid repeating the email?"*
- *"The agent needs approval for refunds. How do I make approval meaningful, not a rubber stamp?"*
- *"Should I use several agents? MCP? A framework?"*
- *"How do I evaluate an agent, not just its final answer?"*
- *"The bill for one run was 40 times what we expected."*

## How each chapter is built

**Why it matters, try it first, the idea in plain words, step by step with worked material, how to think, traps, practice with answers, scenario questions with answers, interview questions, and a recap.**

## About the code

- Pure Python, standard library only, ending in `assert` lines that state what must hold.
- **No API key and no model.** The "model" is a **scripted function** that returns a prepared sequence of decisions. This is how you test real agents too: the model is the unpredictable part, so tests replace it with a script and check that **your code** behaves correctly around it.
- The code shows **mechanisms** (the loop, validation, journals, approvals, budgets). A real agent swaps the scripted model for a real one behind the same interface.
- All code was checked by reading, not by running. Run it before relying on it.

## About names and numbers

Protocol details (MCP, A2A), framework names, prices, and model features change quickly. Where the book describes them, treat the description as a **snapshot** and check the current specification. The **principles** (bounded autonomy, least privilege, idempotency, durable state, evaluation, defense in depth) are what last.

## Structure

| File | Part | Chapters |
|---|---|---|
| `01-foundations.md` | **What an agent is and how it works** | 1. What an agent is, and when not to use one. 2. The agent loop. 3. Designing tools. 4. Prompts and context for agents |
| `02-patterns.md` | **Patterns that make agents work** | 5. Workflow patterns. 6. Planning, reasoning, and verification. 7. Memory. 8. Retrieval, code execution, and computer use as tools |
| `03-protocols-and-multi-agent.md` | **Connecting agents** | 9. MCP. 10. A2A and agent interoperability. 11. Multi-agent systems. 12. Frameworks and choosing |
| `04-reliability-and-safety.md` | **Making agents dependable and safe** | 13. Durable execution, idempotency, and approvals. 14. Security. 15. Limits, budgets, approvals by design, and kill switches |
| `05-evaluation-and-operations.md` | **Knowing, fixing, and running** | 16. Evaluating agents. 17. The debugging playbook. 18. Observability, cost, and latency. 19. Rollout and the autonomy ladder |
| `06-scenarios-interviews-capstone.md` | **Practice** | Scenario bank, interview questions by stage, agent system design problems, rapid-fire, and a complete runnable capstone |

## Prerequisites

The LLM Fundamentals book and the Python books. The RAG and system design books help for Chapters 8, 13, and 14.

## Status

| File | Status |
|---|---|
| `01-foundations.md` | Written |
| `02-patterns.md` | Written |
| `03-protocols-and-multi-agent.md` | Written |
| `04-reliability-and-safety.md` | Written |
| `05-evaluation-and-operations.md` | Written |
| `06-scenarios-interviews-capstone.md` | Written (170 scenarios across the book, 120 interview questions, 8 design problems, 50 rapid-fire, runnable capstone) |

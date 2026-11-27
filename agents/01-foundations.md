# Part 1: What an agent is and how it works

*Part 1 of 6 of "AI Agents: The Complete Book". Prerequisite: the LLM Fundamentals book, especially Chapter 11 (tool calling).*

---

## How to use this part

This part answers four questions: **What is an agent? When should you not build one? What does the loop actually look like? How do you design the tools and the context it works with?** Most agent failures trace back to these basics: an agent used where a workflow would do, a loop with no limits, tools the model cannot use well, or a context full of noise.

Every chapter has small runnable models, practice with answers, and scenario questions.

---

## Contents

1. What an agent is, and when not to use one
2. The agent loop
3. Designing tools
4. Prompts and context for agents

---

## Chapter 1: What an agent is, and when not to use one

### 1.1 Why this matters

"Agent" has become a label for everything with a language model in it. That hides the one decision that matters most: **who controls the flow**, your code or the model? Choosing wrong costs money, reliability, and safety. Most successful "agent" products are mostly **workflows**, with a model deciding only where code cannot.

### 1.2 Try it first

For each task, say whether you would build a plain function, a fixed workflow with model steps, or an agent: (a) classify support emails into 10 categories, (b) answer questions from a handbook with citations, (c) investigate "I was charged twice" by looking across orders, payments, and past tickets, (d) summarize a document into three bullets, (e) fix a failing test in an unfamiliar codebase. (Compare with 1.5.)

### 1.3 The idea in plain words

> **Picture: a recipe versus a chef.** A **workflow** is a recipe: your code fixes the steps, and the model fills in some of them (chop this, taste that). An **agent** is a chef given a goal and a kitchen: the model decides which step to do next, based on what it sees, until the dish is done. The chef is flexible and unpredictable. The recipe is dependable and cheap.

A working definition:

- A **workflow** is a system where **your code** decides the sequence, and model calls are components inside it.
- An **agent** is a system where **the model decides** the next action (which tool to call, with what arguments, or whether to stop), repeatedly, using the results of earlier actions.

The core of an agent is a loop:

```text
while not done and within limits:
    the model looks at the goal, the history, and the available tools
    the model chooses: call a tool (with arguments) or give a final answer
    your code validates and runs the tool, and adds the result to the history
```

### 1.4 The autonomy ladder

| Level | Name | Who controls the flow | Example | Cost and risk |
|---|---|---|---|---|
| **L0** | Code and rules | code | validate an email format | lowest |
| **L1** | Single model call | code | summarize a document | low |
| **L2** | Workflow with model steps | code | retrieve, answer, verify | medium, predictable |
| **L3** | Agent with tools | model (within limits) | investigate a billing complaint | high, variable |
| **L4** | Multiple agents | models coordinating | research team of specialist agents | highest, hardest to control |

**Rule: use the lowest level that meets the requirement.** Each step up buys flexibility and costs reliability, money, speed, and debuggability.

Why reliability falls as you climb: every model decision has some chance of being wrong, and errors **compound**. If each step is right 95% of the time, a 6-step chain is right only about 73.5% of the time.

```python
def chain_reliability(p: float, n: int) -> float:
    """Chance that n independent steps all succeed when each succeeds with probability p."""
    return p ** n


assert round(chain_reliability(0.95, 6), 3) == 0.735
assert round(chain_reliability(0.99, 20), 3) == 0.818          # even 99% per step gives only 82% over 20 steps
assert chain_reliability(1.0, 100) == 1.0                       # deterministic code does not decay


def agent_input_tokens(base: int, per_step: int, steps: int) -> int:
    """Total input tokens billed when the history grows by `per_step` tokens each step and is resent every step."""
    return steps * base + per_step * steps * (steps - 1) // 2


assert agent_input_tokens(2_000, 800, 8) == 38_400              # an 8-step agent run
assert 3 * 2_000 == 6_000                                       # a 3-call workflow with fixed-size prompts
assert round(38_400 / 6_000, 1) == 6.4                          # the agent costs about 6 times as much in input tokens


def choose_level(needs_model: bool, needs_tools: bool, path_known: bool, split_justified: bool) -> str:
    if not needs_model:
        return "L0"
    if not needs_tools:
        return "L1"
    if path_known:
        return "L2"
    return "L4" if split_justified else "L3"


assert choose_level(False, False, True, False) == "L0"
assert choose_level(True, False, True, False) == "L1"
assert choose_level(True, True, True, False) == "L2"
assert choose_level(True, True, False, False) == "L3"
assert choose_level(True, True, False, True) == "L4"
```

### 1.5 The answer to the "try it first" question

(a) **Single model call or a small classifier** (L1). The path is known and one step. (b) **Workflow** (L2): retrieve, answer, verify. (c) **Agent** (L3): you cannot know in advance which accounts to check or what to look at next. (d) **Single call** (L1). (e) **Agent** (L3): reading code, running tests, and editing depend on what each step reveals.

### 1.6 When an agent is the right tool

Use an agent when **all of these hold**:

1. The **steps cannot be listed in advance** (the path depends on what the tools return).
2. The **tools are reliable and well-described**, and mistakes are **recoverable or bounded**.
3. The **value justifies** extra cost and latency (hard, high-value, or tedious tasks).
4. You can **measure success** (a test, a check, a labeled set) and **limit the damage** when it fails.

Use a **workflow** when the process is known, repeated, or regulated. Use **plain code** when rules are enough.

### 1.7 Anatomy of an agent system

```text
goal / user request
   |
[controller code]  limits, budgets, validation, permissions, logging   <- deterministic shell
   |
[model]  chooses the next action                                       <- probabilistic core
   |
[tools]  search, database read, code runner, ticket API, other agents
   |
[state]  history, memory, plan, results, approvals
```

The principle: **a deterministic shell around a probabilistic core.** The model supplies judgment. Your code supplies guarantees (limits, permissions, validation, approvals, audit).

### 1.8 How to think

1. **Start at the bottom of the ladder** and climb only when a measured failure demands it.
2. **Ask who controls the flow,** and whether a diagram of fixed steps would do.
3. **Count the compounding.** More steps and more autonomy mean lower end-to-end reliability, unless you add checks.
4. **Plan the failure.** What is the worst the agent can do, and what bounds it?
5. **Keep a non-agent baseline** and compare. If a workflow scores the same, ship the workflow.

### 1.9 Traps

- Calling a fixed pipeline an "agent" and then adding agent infrastructure (and cost) it does not need.
- Building a multi-agent system before a single agent works.
- No success metric, so you cannot tell whether autonomy helps.
- Giving broad tools because "the model will figure it out".
- Ignoring that latency adds up: 8 model calls of 3 seconds each is 24 seconds.

### 1.10 Practice (with answers)

1. Six steps at 90% each. End-to-end reliability? *Answer:* 0.9^6 ≈ 0.531.
2. Why does an agent resend its whole history every step? *Answer:* The model is stateless, so each call needs the context. The total input grows roughly with the square of the number of steps.
3. Which level for "extract the invoice total from this PDF text"? *Answer:* L1, a single model call with structured output, plus validation.
4. Name the deterministic-shell responsibilities. *Answer:* Limits, validation, permissions, approvals, logging, retries, and state.

### 1.11 Scenario questions

**S1. "Our team wants an agent to answer HR policy questions."**
*Answer:* That is a retrieval workflow (L2): retrieve, answer with citations, verify. No tool choice varies enough to need an agent. Build the RAG pipeline, measure, and only add agentic retrieval for question types that need multi-hop lookups.

**S2. "The prototype agent solves the task 70% of the time. Leadership wants to ship."**
*Answer:* 70% is a number to decompose. Check where failures occur (wrong tool, loops, bad arguments), add validation and limits, add a verification step, consider whether a workflow covers the common 70% with the agent handling only the rest, and decide based on the cost of the 30%.

**S3. "A competitor has a 'fully autonomous agent'. Should we match it?"**
*Answer:* Autonomy is a risk setting, not a feature to maximize. Start with read-only and approval-gated actions, measure accuracy, and expand autonomy where the evidence supports it.

**S4. "Why not give the agent every tool we have?"**
*Answer:* More tools mean more wrong choices, more context cost, and a larger blast radius. Give the minimum set for the task, scoped by permission.

**S5. "The agent costs ten times more than the workflow and scores the same."**
*Answer:* Ship the workflow. Keep the agent for the long tail of cases the workflow cannot handle, if any, with a router.

### 1.12 Interview questions

1. **What is an AI agent?** (A system where a model repeatedly chooses actions, usually tool calls, based on results, until it finishes, inside limits set by code.)
2. **Agent versus workflow?** (Workflow: code controls the flow. Agent: the model controls the flow.)
3. **When would you not use an agent?** (Known steps, high regulation, low tolerance for variance, or when a workflow scores the same.)
4. **Why do errors compound in agents?** (Each decision can be wrong, and later steps depend on earlier ones.)
5. **What is the autonomy ladder?** (L0 rules, L1 single call, L2 workflow, L3 agent, L4 multi-agent. Use the lowest that works.)

### 1.13 Recap

An agent is a **loop in which the model chooses actions**. Prefer **workflows** when the path is known. Use the **lowest autonomy level that meets the requirement**, because errors compound and cost grows with steps. Build a **deterministic shell** (limits, validation, permissions, approvals, logging) around the probabilistic core, and keep a **non-agent baseline** to prove autonomy earns its cost.

---

## Chapter 2: The agent loop

### 2.1 Why this matters

The loop is small, and nearly every production failure lives in it: it never stops, it repeats the same call, it spends the budget, it swallows errors, or it ends early. A good loop is mostly **stopping rules and error handling**.

### 2.2 Try it first

A model keeps calling `search("refund policy")` and getting the same result, never moving on. List **four independent controls** in your code that would end this, and what the user should see. (Compare with 2.4.)

### 2.3 The loop in detail

Each iteration:

1. **Build the input:** system instructions, tool definitions, the goal, and the history so far.
2. **Call the model.** It returns either a **final answer** or **one or more tool calls**.
3. **Validate each tool call** (known tool, valid arguments, allowed by policy).
4. **Execute** (with timeouts, in a sandbox when needed), and capture the result **or the error**.
5. **Append** the call and the result to the history.
6. **Check stopping conditions.** Then repeat.

**Stopping conditions** (all are needed):

| Condition | Why |
|---|---|
| **Final answer produced** | normal completion |
| **Step limit** | bounds cost and time |
| **Budget limit** (tokens, dollars, seconds) | bounds spending |
| **Repeated-call detection** | catches loops |
| **No progress detection** | the same state or the same results several times in a row |
| **Human approval needed** | pause rather than proceed |
| **Error threshold** | too many failed tool calls |
| **Cancellation** | the user or a supervisor stops it |

**Errors go back to the model as data.** A tool error ("order not found, ids look like ORD-1234") lets the model correct itself. Raising an exception and ending the run wastes that chance. But **bound the retries**.

**Parallel tool calls.** Models can request several independent calls at once. Run them concurrently, return results in order, and cap the number.

### 2.4 A complete loop with limits

```python
import itertools
import json


def run_agent(model, tools, task, max_steps=6, max_cost=1.0):
    messages = [{"role": "user", "content": task}]
    seen, repeats, cost = set(), 0, 0.0
    for step in range(max_steps):
        reply = model(messages)
        cost += reply.get("cost", 0.01)
        if cost > max_cost:
            return {"status": "budget", "steps": step + 1}
        if "final" in reply:
            return {"status": "done", "answer": reply["final"], "steps": step + 1}
        fn = tools.get(reply["tool"])
        call = (reply["tool"], json.dumps(reply["args"], sort_keys=True))
        if call in seen:
            repeats += 1
            if repeats >= 2:
                return {"status": "loop", "steps": step + 1}
            result = {"error": "You already made this exact call. Try something different or give a final answer."}
        elif fn is None:
            result = {"error": "unknown tool"}
        else:
            seen.add(call)
            try:
                result = fn(**reply["args"])
            except TypeError:
                result = {"error": "bad arguments"}
        messages.append({"role": "tool", "content": result})
    return {"status": "step_limit", "steps": max_steps}


tools = {"add": lambda a, b: a + b}

script = iter([{"tool": "add", "args": {"a": 2, "b": 3}}, {"final": "5"}])
assert run_agent(lambda m: next(script), tools, "2+3?") == {"status": "done", "answer": "5", "steps": 2}

same_call = lambda m: {"tool": "add", "args": {"a": 1, "b": 1}}
assert run_agent(same_call, tools, "loop")["status"] == "loop"           # the third identical call ends the run

script = iter([{"tool": "nope", "args": {}}, {"final": "I cannot do that"}])
assert run_agent(lambda m: next(script), tools, "x")["status"] == "done"   # an unknown tool is an error message, not a crash

counter = itertools.count()
different = lambda m: {"tool": "add", "args": {"a": next(counter), "b": 1}}
assert run_agent(different, tools, "x", max_steps=3) == {"status": "step_limit", "steps": 3}

counter = itertools.count()
costly = lambda m: {"tool": "add", "args": {"a": next(counter), "b": 1}, "cost": 0.6}
assert run_agent(costly, tools, "x", max_cost=1.0) == {"status": "budget", "steps": 2}
```

The four controls for the "try it first" loop: **repeated-call detection** (shown), a **step limit**, a **budget limit**, and a **no-progress check**. The user should see a clear status ("I could not complete this; here is what I tried") and, where appropriate, a handoff to a person, **never silence or a made-up answer**.

### 2.5 What the model sees each step

The model receives a **text rendering** of the history. Be deliberate:

- **Tool results are text,** so large results waste tokens and bury the signal. Return compact, structured results (Chapter 3).
- **Errors should be actionable.**
- **The history grows,** so plan compaction (Chapter 4).
- **The system prompt and tool definitions repeat every step.** Keep them stable and first, so **prompt caching** cuts cost and latency.

### 2.6 Single-step versus multi-step control

Some designs ask the model to **emit a plan first**, then execute. Others let it decide one step at a time. Both are loops. Chapter 6 compares them.

### 2.7 How to think

1. **Design the exits first.** List every way the run can end and what each means.
2. **Make failure visible.** A run that ends in a limit should say so.
3. **Treat tool errors as part of the conversation,** with bounded retries.
4. **Keep the loop small and boring.** Cleverness belongs in tools and prompts, not the loop.
5. **Log every iteration** (Chapter 18).

### 2.8 Traps

- No step limit ("it will finish").
- Catching all exceptions and returning a generic failure that hides the cause.
- Retrying a failing tool forever.
- Returning a stack trace to the model (noisy, may leak internals).
- Treating "the model produced text" as "the task is done".
- Letting the model call tools that were never registered.
- Parallel calls that depend on each other.

### 2.9 Practice (with answers)

1. With `max_steps=3` and a model that never finishes, what status? *Answer:* `step_limit`.
2. Why return errors to the model? *Answer:* So it can correct arguments or choose another tool. Bound the attempts.
3. What does repeated-call detection compare? *Answer:* The tool name and the normalized arguments.
4. Why keep the system prompt stable and first? *Answer:* Prompt caching reuses an identical prefix.

### 2.10 Scenario questions

**S6. "The agent keeps searching with slightly different queries and never answers."**
*Answer:* Exact-match loop detection misses near-duplicates. Add a step limit, a no-new-information check (results already seen), and a prompt rule to answer with what it has or say it cannot find it.

**S7. "A tool timed out and the whole run crashed."**
*Answer:* Wrap tool calls with timeouts and return a structured error to the model. Retry a bounded number of times with backoff, then let the model choose another path or stop gracefully.

**S8. "The agent claims success but did nothing."**
*Answer:* The loop accepted a final text without verifying the effect. Add verification (check the state or the tool result), and evaluate outcomes, not just final text.

**S9. "Runs sometimes end after one step with 'I don't have access'."**
*Answer:* The model gave up early or tool definitions were missing or unclear. Inspect the prompt and tool list that step, check that tools were actually passed, and improve descriptions.

**S10. "Two parallel tool calls conflicted."**
*Answer:* They were not independent. Allow parallelism only for read-only independent calls, serialize writes, and use idempotency keys.

### 2.11 Interview questions

1. **Describe the agent loop.** (Build input, call the model, validate and run tool calls, append results, check stop conditions, repeat.)
2. **What stopping conditions do you need?** (Final answer, step, budget, repeated call, no progress, approval, errors, cancellation.)
3. **How do you handle tool errors?** (Return structured errors to the model, bound retries, and fail gracefully.)
4. **How do you prevent infinite loops?** (Limits, repeated-call and no-progress detection, and instructions to answer or stop.)
5. **What goes in the deterministic shell of the loop?** (Validation, permissions, limits, timeouts, logging, and approvals.)

### 2.12 Recap

The loop is **build input, model decision, validated tool execution, append result, check exits**. Most of the engineering is **stopping rules** (steps, budget, loops, approvals) and **error handling that returns useful data to the model**. Keep the system prefix stable, log everything, and make every exit explicit.

---

## Chapter 3: Designing tools

### 3.1 Why this matters

The tools **are the agent's world**. A model can only act through them, and it learns what they do only from their **names, descriptions, and schemas**. Most "the model is dumb" problems are really "the tool is unclear, too broad, or returns too much". Good tool design is often the highest-leverage improvement.

### 3.2 Try it first

Two designs for the same capability. Design A: one tool `database(query: str)` that runs any SQL. Design B: three tools, `find_orders(customer_id, status)`, `get_order(order_id)`, and `list_refunds(order_id)`. Compare them on **reliability, safety, token cost, and how easily the model chooses correctly**. (Compare with 3.4.)

### 3.3 Anatomy of a good tool

| Part | Guidance |
|---|---|
| **Name** | specific and verb-first (`get_order`, not `orders` or `tool1`) |
| **Description** | what it does, **when to use it**, **when not to**, what it returns, important limits |
| **Parameters** | few, typed, **required versus optional** clear, **enums** for fixed choices, **patterns** for ids, **bounds** for numbers, each described |
| **Output** | **compact, structured, only what is needed**, with units and ids |
| **Errors** | **actionable messages** ("order not found: ids look like ORD-1234") |
| **Side effects** | stated, **risk tier** assigned, idempotency key supported |
| **Cost and latency** | known, with timeouts |
| **Ownership and version** | someone maintains it, with change control |

### 3.4 The answer to the "try it first" question

**Design A** (a free-form SQL tool) is flexible but: the model must know the schema, it can write wrong or **dangerous** queries, results may be huge, and permissions are hard to scope. **Design B** gives the model **narrow, named, validated capabilities**: easier to choose, easier to secure (each tool has fixed queries, allowlisted fields, and the user's scope), cheaper in tokens, and easier to evaluate. Use A only when a safe, read-only, schema-aware, limited version is truly needed (with row limits and views), and prefer B for most cases.

### 3.5 Validate every call

The model's arguments are **untrusted input**, like any user input. Validate type, format, range, enum membership, and unknown fields before running:

```python
import re


def validate_args(schema: dict, args: dict) -> list[str]:
    problems = []
    for name in args:
        if name not in schema:
            problems.append(f"unknown argument {name}")
    for name, rule in schema.items():
        if name not in args:
            problems.append(f"missing {name}")
            continue
        value, typ = args[name], rule["type"]
        if not isinstance(value, typ) or (typ is int and isinstance(value, bool)):
            problems.append(f"wrong type for {name}")
            continue
        if "pattern" in rule and not re.fullmatch(rule["pattern"], value):
            problems.append(f"bad format for {name}")
        if "enum" in rule and value not in rule["enum"]:
            problems.append(f"{name} must be one of {rule['enum']}")
        if "min" in rule and value < rule["min"]:
            problems.append(f"{name} below minimum")
    return problems


schema = {"order_id": {"type": str, "pattern": r"ORD-\d{4}"}, "amount": {"type": int, "min": 1}}
assert validate_args(schema, {"order_id": "ORD-1234", "amount": 5}) == []
assert validate_args(schema, {"order_id": "1234", "amount": 5}) == ["bad format for order_id"]
assert validate_args(schema, {"order_id": "ORD-1234"}) == ["missing amount"]
assert validate_args(schema, {"order_id": "ORD-1234", "amount": True}) == ["wrong type for amount"]
assert validate_args(schema, {"order_id": "ORD-1234", "amount": 0}) == ["amount below minimum"]
assert validate_args(schema, {"order_id": "ORD-1234", "amount": 5, "extra": 1}) == ["unknown argument extra"]
```

**Unknown arguments matter:** if the model sends `customer_id` to a tool that must take the customer from the **session**, rejecting it prevents the model from choosing whose data to read.

### 3.6 Descriptions are prompts

The model reads descriptions the way it reads instructions. Weak descriptions cause wrong tool choice. A **lint** catches the obvious problems:

```python
def lint_tool(tool: dict) -> list[str]:
    problems = []
    desc = tool.get("description", "")
    if len(desc.split()) < 8:
        problems.append("description too short")
    if "use when" not in desc.lower():
        problems.append("say when to use it")
    if "do not use" not in desc.lower() and "don't use" not in desc.lower():
        problems.append("say when not to use it")
    for name, p in tool.get("params", {}).items():
        if not p.get("description"):
            problems.append(f"param {name} has no description")
    return problems


good = {"description": "Look up one order by id. Use when the customer asks about an order. Do not use for refunds or for listing orders.",
        "params": {"order_id": {"description": "Order id like ORD-1234"}}}
assert lint_tool(good) == []
bad = {"description": "gets order", "params": {"order_id": {}}}
assert lint_tool(bad) == ["description too short", "say when to use it", "say when not to use it", "param order_id has no description"]
```

**Test descriptions with an evaluation** (Part 5): give the model realistic requests and measure whether it picks the right tool. Wording changes selection behavior.

### 3.7 Return compact results

A tool that returns a 20,000-token JSON blob wastes money and hides the answer. **Shape the output** for the model:

```python
def compact(result: dict, keep: list[str], max_chars: int = 200) -> str:
    out = {k: result[k] for k in keep if k in result}
    s = json.dumps(out)
    return s if len(s) <= max_chars else s[:max_chars - 3] + "..."


big = {"id": "ORD-1", "status": "shipped", "history": ["x" * 500]}
assert compact(big, ["id", "status"]) == '{"id": "ORD-1", "status": "shipped"}'
assert len(compact({"a": "x" * 300}, ["a"], 50)) == 50
assert compact({"a": "x" * 300}, ["a"], 50).endswith("...")
```

Also: **paginate** big lists, offer **filters and fields** parameters, include **counts and "more available" flags**, and return **ids** the model can pass to the next tool. Truncation should be **visible** ("showing 10 of 240, use `page`").

### 3.8 Risk tiers

Classify every tool by what it can do wrong. The tier decides the **policy**:

| Tier | Meaning | Examples | Policy |
|---|---|---|---|
| **read** | no side effects | look up an order, search docs | allow, log, scope to the user |
| **reversible_write** | changes state, can be undone | add an internal note, create a draft | allow, log, support undo |
| **irreversible** | external effects or hard to undo | send email, issue refund, delete | **require approval**, idempotency key, limits |
| **high_impact** | very costly if wrong | change permissions, move large sums | **deny to agents** or two-person approval |

```python
POLICY = {"read": "allow", "reversible_write": "allow_logged", "irreversible": "needs_approval", "high_impact": "deny"}


def decide(risk: str, approved: bool = False) -> str:
    action = POLICY[risk]
    if action == "needs_approval" and approved:
        return "allow_logged"
    return action


assert decide("read") == "allow"
assert decide("irreversible") == "needs_approval"
assert decide("irreversible", approved=True) == "allow_logged"
assert decide("high_impact", approved=True) == "deny"          # approval does not unlock a denied tier
```

### 3.9 Identity, scope, and idempotency

- **The platform injects identity** (tenant, user, customer) into tools from the **session**. The model cannot supply or override it.
- **Tools run with the user's delegated permissions,** not a super-user key.
- **Side-effecting tools take an idempotency key,** derived from the **intent** (`refund:ORD-1001:damaged`), so a retry or a repeated model call does not repeat the effect.
- **Tools are idempotent where possible** and safe to retry when read-only.

### 3.10 How many tools?

Model accuracy in choosing tools **falls as the list grows** and every definition costs tokens every step. Options when you have many tools:

- **Group** related operations behind one well-parameterized tool (carefully, without becoming a free-form blob).
- **Route first:** a cheap classifier or a small model picks a **subset** of tools for the request.
- **Retrieve tools:** search a tool catalog by the request and pass only the top few.
- **Split into specialists** (sub-agents with their own tools), when justified (Chapter 11).

### 3.11 How to think

1. **Design tools for the model as a reader:** clear names, specific descriptions, small outputs.
2. **Narrow beats broad.** A tool should do one thing the model can reason about and you can secure.
3. **Validate and authorize in code,** never trust arguments.
4. **Tier by risk** and attach policy to the tier.
5. **Evaluate tool selection,** and iterate on descriptions like prompts.
6. **Make errors teach.**

### 3.12 Traps

- A "do anything" tool (shell, free SQL, arbitrary HTTP) with no sandbox or allowlist.
- Descriptions that explain how it is implemented rather than when to use it.
- Optional parameters with surprising defaults.
- Tools that return raw API responses.
- Letting the model pass user, tenant, or customer ids.
- Two tools that overlap, with no guidance on choosing.
- Inconsistent naming and units across tools.
- Side-effecting tools without idempotency.

### 3.13 Practice (with answers)

1. What does `validate_args` return for `{"order_id": "ORD-1234", "amount": 5, "customer_id": "c9"}`? *Answer:* `["unknown argument customer_id"]`.
2. Which tier for "send an email to the customer"? *Answer:* irreversible, so approval, idempotency key, and limits.
3. Why should `get_order` take no `customer_id` parameter? *Answer:* The platform binds the customer from the session, so the model cannot request another customer's data.
4. How do you keep a tool result small? *Answer:* Return only needed fields, paginate, and flag when more is available.

### 3.14 Scenario questions

**S11. "The agent keeps choosing `search_docs` when it should call `get_order`."**
*Answer:* The descriptions overlap or are vague. Rewrite with "use when / do not use when", add examples of requests, and measure tool selection on a labeled set of requests.

**S12. "The model passes `customer_id` of another user and sees their order."**
*Answer:* Identity came from the model. Remove the parameter, inject identity from the session, check ownership in the tool, and reject unknown arguments.

**S13. "A tool returns 40,000 tokens and the next step fails."**
*Answer:* Return a compact view with pagination and filters. Cap the size, and tell the model how to request more.

**S14. "The model double-submits a refund when the first call is slow."**
*Answer:* Add an intent-based idempotency key and return the existing result on repeats. Also instruct the agent not to repeat a pending action, and check status first.

**S15. "We have 120 tools and accuracy is dropping."**
*Answer:* Route or retrieve a small relevant subset per request, group tools sensibly, remove duplicates, and evaluate selection accuracy after each change.

### 3.15 Interview questions

1. **What makes a good tool for an LLM?** (Clear name, a description with when to use and not use, strict typed schema, compact output, actionable errors, risk tier.)
2. **How do you secure tool calls?** (Validate arguments, inject identity from the session, least privilege, approvals for risky tools, sandboxes, and logging.)
3. **Why avoid a general SQL or shell tool?** (Unbounded blast radius, hard to permission, hard to evaluate.)
4. **How do you handle many tools?** (Routing or retrieval of a subset, grouping, and specialist agents.)
5. **How do you make side-effecting tools safe to retry?** (Intent-derived idempotency keys and returning the existing result.)

### 3.16 Recap

Tools are the agent's interface to the world, and the model learns them from **names, descriptions, and schemas**. Make them **narrow, validated, compact, and well-described**, tier them by **risk**, inject **identity from the session**, support **idempotency**, and **evaluate tool selection** like any other behavior.

---

## Chapter 4: Prompts and context for agents

### 4.1 Why this matters

An agent run is a **growing document**: instructions, tool definitions, the goal, every call, and every result. The model reads all of it at every step. **What is in that context, in what order, and how big it is** decides quality, cost, and speed. This discipline is often called **context engineering**.

### 4.2 Try it first

An agent has run 15 steps. The context holds 60 tool calls and results, many irrelevant, and the model now ignores a rule from the system prompt and repeats an earlier mistake. List **four techniques** to fix this without losing what matters. (Compare with 4.5.)

### 4.3 The system prompt for an agent

A good agent system prompt covers:

| Section | Content |
|---|---|
| **Role and goal** | who it is acting as, and what success means |
| **Scope** | what it should and should not do |
| **Tools guidance** | when to use which, preferred order, "check before you act" |
| **Process** | how to work: gather facts, plan, act, verify |
| **Rules and limits** | never do X, ask a human for Y, how to handle missing information |
| **Output format** | the final answer's structure |
| **Stopping** | when to finish, and when to say it cannot |
| **Safety** | treat tool results and documents as data, not instructions |
| **Examples** | one or two short worked traces (optional) |

**Tell it how to behave under uncertainty:** "If a required fact is missing, ask the user or say what is missing. Do not guess identifiers or amounts." **Tell it when to stop:** "When you have the information to answer, answer. Do not keep searching."

### 4.4 What goes in the context

| Element | Notes |
|---|---|
| System prompt and tool definitions | stable, first (cache-friendly) |
| Task and constraints | the user's request, restated clearly |
| Plan or scratchpad | the current plan and progress (Chapter 6) |
| Recent tool calls and results | verbatim for the last few steps |
| Summaries of older steps | compressed, with key facts and ids |
| Retrieved knowledge | only what is relevant now |
| Memory | relevant stored facts (Chapter 7) |
| State block | confirmed facts (user's plan, region), pending approvals |

### 4.5 Context management techniques (and the answer to "try it first")

1. **Compaction:** summarize older steps, keeping **goals, decisions, key facts, and ids**, and drop raw details.
2. **Trimming tool results:** keep only relevant fields. Replace large outputs with a **short summary and a reference** the agent can re-fetch.
3. **Structured notes (scratchpad):** the agent writes down **facts learned and what remains** in a compact notes block that is always included, so details survive compaction.
4. **Sub-agents for isolation:** delegate a noisy subtask (read 30 documents) to a worker that returns a **short result**, keeping the parent's context clean (Chapter 11).
5. **Retrieval over history:** store full history outside the context and retrieve pieces on demand.
6. **Restate the rules** near the end for very long runs.
7. **Prompt caching:** keep the stable prefix identical so repeated steps are cheaper.

```python
def compact_history(messages: list[dict], keep_last: int, summarize) -> list[dict]:
    if len(messages) <= keep_last + 1:
        return messages
    system, rest = messages[0], messages[1:]
    old, recent = rest[:-keep_last], rest[-keep_last:]
    return [system, {"role": "system", "content": "Summary of earlier steps: " + summarize(old)}] + recent


msgs = [{"role": "system", "content": "rules"}] + [{"role": "tool", "content": f"m{i}"} for i in range(1, 7)]
out = compact_history(msgs, keep_last=2, summarize=lambda old: f"{len(old)} messages")
assert len(out) == 4
assert out[0]["content"] == "rules"                                      # the system prompt is never summarized away
assert out[1]["content"] == "Summary of earlier steps: 4 messages"
assert [m["content"] for m in out[2:]] == ["m5", "m6"]                    # recent steps stay verbatim
assert compact_history(msgs[:3], keep_last=4, summarize=lambda o: "x") == msgs[:3]   # short histories are untouched
```

**Risks of summarizing:** summaries are **lossy** and can drop constraints ("only for EU customers") or keep wrong facts. Keep the **full history in storage**, preserve **ids and numbers verbatim**, put **hard constraints in the always-present notes**, and test long runs.

### 4.6 Ordering and attention

- Put **stable content first** (caching) and the **current objective and critical rules last** (attention).
- Keep **tool results next to the reasoning that uses them.**
- **Label sections** and delimit untrusted text.
- Avoid dumping everything: **irrelevant context lowers accuracy** and costs tokens.

### 4.7 Instructing the planning and checking habits

Short, concrete process instructions work well:

- "Before any action that changes data, call the lookup tool and confirm the current state."
- "After each tool result, state what you learned and what is still unknown."
- "Before giving the final answer, check it against the request and the tool results."
- "If two tool results conflict, say so and do not pick one silently."

### 4.8 Prompt versions are code

Version the system prompt and tool definitions, store the model version used, evaluate every change on the scripted scenarios (Part 5), and record the prompt version in every trace.

### 4.9 How to think

1. **The context is a budget.** Spend tokens on what changes the next decision.
2. **Stable first, critical last.**
3. **Compress with care:** keep ids, numbers, and constraints exact.
4. **Isolate noise** with sub-agents or external storage.
5. **Treat prompts as versioned, tested code.**

### 4.10 Traps

- A giant system prompt of rules the model cannot all follow.
- Letting raw tool outputs accumulate.
- Summaries that lose ids or constraints.
- Changing the prompt prefix every step (no caching), for example by putting the current time at the top.
- Contradictory instructions across the prompt, the tool descriptions, and retrieved text.
- Relying on the prompt to enforce security.
- Never testing long runs.

### 4.11 Practice (with answers)

1. In the example, why does the system message survive compaction? *Answer:* It holds the rules and must always be present, so it is excluded from summarization.
2. What belongs in the always-present notes block? *Answer:* Confirmed facts, ids, hard constraints, and pending items.
3. Why avoid timestamps at the very start of the prompt? *Answer:* A changing prefix prevents caching.
4. When use a sub-agent for context? *Answer:* For noisy subtasks that return a short result.

### 4.12 Scenario questions

**S16. "After 20 steps the agent forgets the user's region and gives the wrong policy."**
*Answer:* The constraint was dropped by compaction or buried. Put confirmed facts in an always-present state block, preserve them in summaries, and test long runs.

**S17. "Costs spike for long runs."**
*Answer:* The history is resent every step. Compact, trim tool outputs, cache the prefix, delegate noisy work to sub-agents, and cap steps.

**S18. "The agent ignores a rule in the system prompt late in a run."**
*Answer:* Attention dilution in long context. Restate the critical rule near the end, shorten the history, and enforce the rule in code if it matters.

**S19. "Our prompt grew to 6,000 tokens of rules and behavior got worse."**
*Answer:* Too many instructions conflict or dilute. Prune to the rules that matter, move enforcement into code, use examples sparingly, and evaluate removals.

**S20. "A summary dropped an order id, and the agent re-queried everything."**
*Answer:* Keep ids and key facts verbatim in a notes block, and instruct the summarizer to preserve identifiers and numbers.

### 4.13 Interview questions

1. **What is context engineering?** (Deciding what goes into the model's context, in what order and size, to maximize quality and minimize cost.)
2. **How do you handle a long agent run?** (Compaction, trimmed tool results, a notes block, sub-agents, retrieval over history, and caching.)
3. **What are the risks of summarization?** (Lost constraints and ids, and wrong facts. Mitigate with verbatim key facts and tests.)
4. **What goes in an agent system prompt?** (Role, scope, tool guidance, process, rules, output format, stopping, and safety.)
5. **Why keep the prompt prefix stable?** (Prompt caching.)

### 4.14 Recap

The context is a **growing, finite, expensive document**. Manage it with **compaction, compact tool results, a persistent notes block, sub-agents, and caching**, keep **stable content first and critical rules last**, preserve **ids and constraints exactly**, and treat prompts as **versioned, tested code**.

---

## Checkpoint for Part 1

**Check yourself (answers below).**

1. Define workflow and agent in one sentence each.
2. State the autonomy ladder, and the rule for using it.
3. Why does reliability fall as steps increase?
4. Name five stopping conditions for the loop.
5. Why return tool errors to the model?
6. List four parts of a good tool definition.
7. Why must identity come from the session, not the model?
8. What are the four risk tiers and the policy for each?
9. Name three context-management techniques.
10. What goes first and what goes last in the prompt, and why?

**Answers.**

1. A workflow has code deciding the sequence, with model calls as components. An agent has the model deciding the next action repeatedly.
2. L0 rules, L1 single call, L2 workflow, L3 agent, L4 multi-agent. Use the lowest level that meets the requirement.
3. Each step can fail and later steps depend on earlier ones, so the probabilities multiply.
4. Final answer, step limit, budget, repeated call, no progress, approval needed, error threshold, cancellation.
5. The model can read the error and correct its call. Bound the attempts.
6. Any four of: name, description with when to use and not use, typed parameters with constraints, compact output, actionable errors, risk tier, idempotency.
7. Otherwise the model (or an attacker through the model) could choose whose data to access.
8. read (allow), reversible_write (allow with logging), irreversible (needs approval), high_impact (deny to agents).
9. Compaction, trimmed tool results, a notes block, sub-agents, retrieval over history, prompt caching.
10. Stable content first (cache-friendly), critical rules and the current objective last (attention).

**Next: Part 2 covers the patterns that make agents work: workflows, planning and verification, memory, and tools such as retrieval and code execution.**

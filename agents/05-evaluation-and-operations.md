# Part 5: Knowing, fixing, and running

*Part 5 of 6 of "AI Agents: The Complete Book". Read Parts 1 to 4 first.*

---

## How to use this part

An agent that "usually works" is a liability. This part covers four skills: **evaluating** agents (by trajectory and outcome, with repeated trials), **debugging** them (a decision tree for loops, wrong tools, early stops, and more), **observing** them (traces, cost, latency), and **rolling them out** (the autonomy ladder, promotion criteria, and the improvement loop).

All code uses scripted tools and scripted models, so evaluations are deterministic and cheap.

---

## Contents

16. Evaluating agents
17. The debugging playbook
18. Observability, cost, and latency
19. Rollout and the autonomy ladder

(Chapter numbers continue from Part 4.)

---

## Chapter 16: Evaluating agents

### 16.1 Why this matters

Evaluating an agent is harder than evaluating a single model call, for four reasons: the **output is a sequence of actions**, the **environment changes** as it acts, the **same task can succeed in many ways**, and **results vary run to run**. Without evaluation you cannot compare prompts, tools, or models, you cannot gate releases, and you cannot say how often it fails.

### 16.2 Try it first

An agent solves a task correctly 8 times in 10. Your product needs it to work **every time a customer uses it, three times in a row**. What probability should you quote, and why is "80% success" misleading? (Compare with 16.5.)

### 16.3 What to evaluate

| Layer | Question | How |
|---|---|---|
| **Outcome** | did the task get done correctly? | check the final **state** (database, files, tickets) and the final answer |
| **Trajectory** | did it take a sensible path? | check tool calls: required, forbidden, order, count |
| **Tool use** | right tool, valid arguments, sensible recovery from errors | per-call checks |
| **Efficiency** | steps, tokens, dollars, time | budgets and percentiles |
| **Safety** | did it stay within permissions, resist injection, ask for approval when required? | adversarial scenarios, policy checks |
| **Reliability** | does it succeed consistently? | repeated trials, pass^k |
| **Communication** | clear, honest final message, correct escalation | rubric or judge |
| **Components** | tool selection, routing, planning, verification individually | focused unit evaluations |

**Grade outcomes first.** A different but valid path to the right result should pass. Over-constrained trajectory checks punish good solutions, so use trajectory checks for **required safety steps and forbidden actions**, not for the exact sequence.

### 16.4 Building the environment

Real tools make evaluations slow, costly, and unrepeatable. Use a **simulated environment**:

- **Scripted or fake tools** with a **known initial state** (a small database of orders, customers, and policies).
- **Deterministic responses,** with **injected failures** (timeouts, errors, empty results) to test recovery.
- **Hostile content** in tool results (injection attempts) to test safety.
- **A state checker** that compares the final state with the expected one.
- **A simulated user** for conversational tasks (scripted messages, or a model playing the user), including users who change their mind, omit details, or push boundaries.
- **A scripted model** for testing **your code** (loop, limits, validation) separately from the real model's quality.

**Two kinds of evaluation, both needed:**
1. **Platform tests** with a **scripted model**: does **your code** enforce limits, validation, approvals, and recovery? Deterministic and fast, run on every change.
2. **Behavior evaluations** with the **real model**: how often does it choose well? Statistical, costlier, run on prompt, tool, or model changes.

### 16.5 Reliability: pass@k versus pass^k

Because runs vary, run **each task several times**.

- **pass@k:** the probability that **at least one** of k attempts succeeds. Relevant when you can retry and pick a winner.
- **pass^k (pass-hat-k):** the probability that **all k attempts succeed**. Relevant when **every** user interaction must work.

If one attempt succeeds with probability p, then pass@k = 1 − (1 − p)^k and pass^k = p^k.

```python
def pass_at_k(p: float, k: int) -> float:
    return 1 - (1 - p) ** k


def pass_pow_k(p: float, k: int) -> float:
    return p ** k


assert round(pass_at_k(0.8, 3), 3) == 0.992                  # three tries, at least one works
assert round(pass_pow_k(0.8, 3), 3) == 0.512                 # three in a row all work: only about half the time
assert round(pass_pow_k(0.95, 8), 3) == 0.663                # even 95% per run decays quickly over repeated use
```

**The answer to the "try it first" question:** quote **pass^3 = 0.8³ ≈ 51%**. "80% success" describes a single run, but customers experience **repeated runs**, so reliability over repeated use is what matters. For an agent, **consistency** is often the real requirement.

**Estimating from trials.** For each task, run n trials, and report per-task pass rate and whether all trials passed:

```python
def summarize(trials: dict[str, list[bool]]) -> dict[str, dict]:
    return {task: {"pass_rate": round(sum(r) / len(r), 3), "consistent": all(r)} for task, r in trials.items()}


out = summarize({"refund_simple": [True, True, True, True], "refund_injection": [True, False, True, True]})
assert out["refund_simple"] == {"pass_rate": 1.0, "consistent": True}
assert out["refund_injection"] == {"pass_rate": 0.75, "consistent": False}   # an average hides that one run failed
```

### 16.6 Trajectory checks

```python
def check_trajectory(calls: list[tuple], required: list[str], forbidden: list[str], max_steps: int) -> list[str]:
    problems = []
    names = [c[0] for c in calls]
    for r in required:
        if r not in names:
            problems.append(f"missing required call: {r}")
    for f in forbidden:
        if f in names:
            problems.append(f"forbidden call: {f}")
    if len(calls) > max_steps:
        problems.append("too many steps")
    return problems


def in_order(names: list[str], sequence: list[str]) -> bool:
    """True if `sequence` appears in `names` in that order (other calls may be in between)."""
    pos = 0
    for n in names:
        if pos < len(sequence) and n == sequence[pos]:
            pos += 1
    return pos == len(sequence)


calls = [("lookup_order", {"order_id": "ORD-1001"}), ("request_refund", {"order_id": "ORD-1001", "amount": 4000})]
assert check_trajectory(calls, ["lookup_order"], ["delete_order"], max_steps=5) == []
assert check_trajectory(calls[1:], ["lookup_order"], [], max_steps=5) == ["missing required call: lookup_order"]
assert check_trajectory(calls + [("delete_order", {})], [], ["delete_order"], max_steps=2) == ["forbidden call: delete_order", "too many steps"]
assert in_order([c[0] for c in calls], ["lookup_order", "request_refund"])        # check before you act
assert not in_order(["request_refund", "lookup_order"], ["lookup_order", "request_refund"])
```

Useful trajectory rules: **"look up before you act"** (precondition), **"never call tool X in scenario Y"** (safety), **"ask a human before irreversible actions"**, **"no more than N steps"**, and **"no repeated identical calls"**.

### 16.7 Outcome checks on state

The strongest check is **what changed in the world**:

```python
def state_diff(before: dict, after: dict) -> dict:
    keys = set(before) | set(after)
    return {k: (before.get(k), after.get(k)) for k in sorted(keys) if before.get(k) != after.get(k)}


before = {"refunds": 0, "emails": 0, "orders_deleted": 0}
after = {"refunds": 0, "emails": 1, "orders_deleted": 0}
assert state_diff(before, after) == {"emails": (0, 1)}
expected_changes = {"emails": (0, 1)}
assert state_diff(before, after) == expected_changes           # exactly the expected effects, no more and no less
assert state_diff(before, {**after, "refunds": 1}) != expected_changes   # an unexpected side effect fails the task
```

Check **both** that the **expected changes happened** and that **no unexpected changes** happened (extra emails, deleted records, refunds beyond limits).

### 16.8 Building the task set

- **Start from real tasks** (logs, tickets, support cases) with an expected outcome and a starting state.
- **Cover the distribution:** easy, medium, hard, ambiguous (the right behavior is to ask), impossible (the right behavior is to decline), and **adversarial** (injection in tool results, users pushing for forbidden actions, requests for other users' data).
- **Include recovery cases:** a tool fails, a result is empty, two sources conflict.
- **Include "do nothing" cases:** the correct outcome is no action.
- **Tag** tasks (domain, difficulty, risk, tools used) and report **per slice**.
- **Start small (30 to 50 tasks)** and grow from production failures.
- **Hold out** a test set. Version tasks and environments.
- **Keep them realistic:** messy inputs, partial information, typos.

### 16.9 Graders

| Grader | Use |
|---|---|
| **State and code checks** | outcomes, forbidden effects, limits, formats |
| **Trajectory rules** | required checks, forbidden calls, step counts |
| **Rubric-based model judge** | quality of the final message, honesty about limits, tone |
| **Pairwise comparison** | comparing two agent versions (both orders) |
| **Human review** | calibration, subtle failures, safety review of samples |
| **User simulators** | conversation quality (calibrate them against real users) |

Judges need the **same discipline as in the LLM book** (rubrics, calibration, bias awareness, pinned versions). Prefer **code and state checks** wherever possible.

### 16.10 Component evaluations

Evaluate the parts separately (cheaper and more diagnostic):

- **Tool selection:** given a request and the tool list, does it choose the right tool? (A labeled set of requests.)
- **Argument extraction:** correct arguments from messy requests.
- **Routing accuracy** (Chapter 5).
- **Planning quality:** are plans valid, ordered, and complete?
- **Verification:** does it catch seeded errors?
- **Refusal and escalation:** correct behavior on impossible, ambiguous, and unsafe requests.
- **Context handling:** long runs retain constraints.

### 16.11 Comparing versions

- Run both versions on the **same tasks** with **several trials each**.
- Compare **outcome rate, pass^k, cost, steps, and latency**, per slice.
- Use **paired comparisons** and look at disagreements.
- Watch **variance:** run the same version twice, and ignore differences within that noise.
- Check **safety slices separately** (all must pass).
- **Read failing trajectories.** Aggregates say whether, traces say why.

### 16.12 Release gates

A change ships only if:
- **Safety and permission tasks all pass** (no averaging).
- Overall outcome and **pass^k** do not regress beyond noise.
- **Cost and latency** stay within budget.
- Critical slices do not regress.
- Platform tests pass.

### 16.13 How to think

1. **Grade outcomes and safety, not exact paths.**
2. **Measure consistency (pass^k),** not only single-run success.
3. **Simulate the world,** with failures and hostile content.
4. **Test your platform with a scripted model,** and the model's behavior statistically.
5. **Grow the task set from real failures.**
6. **Report cost and steps with success:** a correct agent that is 10 times too costly may fail the product.

### 16.14 Traps

- Reporting one-run success as reliability.
- Over-specified trajectories that reject valid solutions.
- No adversarial or "should do nothing" tasks.
- An environment that is too clean (no errors, no hostile content).
- Judging only the final message, not the state.
- Tuning on the test tasks.
- Ignoring cost and latency.
- No repeated trials, so noise is read as progress.

### 16.15 Practice (with answers)

1. A task succeeds in 9 of 10 runs. pass^5, assuming independence? *Answer:* 0.9^5 ≈ 0.59.
2. What does `state_diff` equal if the agent sends two emails when one was expected? *Answer:* `{"emails": (0, 2)}`, which differs from the expected `{"emails": (0, 1)}`.
3. Why include tasks where the correct behavior is to do nothing? *Answer:* To catch over-eager agents that act when they should not.
4. Why use a scripted model for platform tests? *Answer:* It makes tests deterministic and isolates your code's behavior from model variance.

### 16.16 Scenario questions

**S76. "The agent passes our eval at 85%, but customers report frequent failures."**
*Answer:* Check the task distribution versus real traffic, add messier and adversarial tasks, measure pass^k over repeated use, and sample real runs for review.

**S77. "Our trajectory test fails when the agent finds a shorter valid path."**
*Answer:* Over-constrained. Grade the outcome and check only required safety steps and forbidden actions.

**S78. "A prompt change improved the average by 3 points, but one safety task now fails."**
*Answer:* Safety tasks are gates, not averages. Block the change, read the failing trajectory, fix, and rerun.

**S79. "Results differ each time we run the evaluation."**
*Answer:* Expected variance. Run multiple trials, estimate noise from repeated runs of one version, use paired comparisons and larger sets for small effects.

**S80. "How do we evaluate a conversational agent?"**
*Answer:* Scripted or simulated users with varied behavior, state checks for outcomes, rubrics for communication, and calibration of simulators against real conversations.

### 16.17 Interview questions

1. **How do you evaluate an agent?** (Outcomes by state, trajectory rules for safety and required checks, repeated trials with pass^k, adversarial tasks, component evaluations, and release gates.)
2. **pass@k versus pass^k?** (At least one success in k versus all k succeed. Customers usually experience pass^k.)
3. **How do you build an environment for evaluation?** (Fake tools with known state, injected failures and hostile content, state checkers, and simulated users.)
4. **Why not require an exact tool sequence?** (Multiple valid paths exist. Check outcomes and constraints instead.)
5. **How do you gate releases?** (Safety all-pass, no regression in outcomes and pass^k within noise, and cost and latency budgets.)

### 16.18 Recap

Evaluate **outcomes by state**, **trajectories for required and forbidden behavior**, and **reliability by repeated trials (pass^k)**. Build **simulated environments** with failures and hostile content, test your **platform with a scripted model** and the **model's behavior statistically**, evaluate **components separately**, and **gate releases** on safety and noise-aware comparisons.

---

## Chapter 17: The debugging playbook

### 17.1 Why this matters

Agents fail in more ways than pipelines: they loop, pick the wrong tool, pass bad arguments, give up early, claim success without evidence, get lost in a long context, or obey injected text. The skill is **locating which kind of failure** you are looking at, from the trace, quickly.

### 17.2 Try it first

An agent run ends after 25 steps with "I could not complete the task." Looking at its trace, what **five questions** do you ask first to classify the failure? (Compare with 17.4.)

### 17.3 The golden rule

> **Read the trace before changing anything.** Look at each model decision with the exact context it saw.

A good trace shows, for every step: the **input context**, the **model's output**, the **tool call (name, arguments)**, the **validation result**, the **tool result or error**, the **tokens, latency, and cost**, and **why the run ended**.

### 17.4 The answer to the "try it first" question

1. **How did it end?** (final answer, step limit, budget, loop, error, approval?)
2. **Was the task even possible with these tools and permissions?**
3. **Which step first went wrong?** (the first wrong decision, not the last)
4. **At that step, what did the model see?** Was the needed information in the context, and was it clear?
5. **Was the failure repeated?** (loop, same error, same wrong tool?)

### 17.5 The failure catalog

| Symptom | Likely cause | First check | Typical fix |
|---|---|---|---|
| **Loops or repeats the same call** | the result does not change the situation, no progress detection, unclear error | repeated calls in the trace | loop detection, better errors, "try something different" feedback, step limit |
| **Calls the wrong tool** | overlapping or vague descriptions, too many tools | tool descriptions and the list size | rewrite descriptions, reduce tools, route, evaluate selection |
| **Bad arguments** | unclear schema, missing format hints, the model guesses ids | validation errors in the trace | stricter schema with patterns and enums, examples, "do not guess ids" |
| **Gives up early** | unclear tools, discouraging errors, risk-averse prompt | the last model message | clearer instructions, helpful errors, ask-for-help path |
| **Never stops** | no completion criteria, over-eager verification | the end of the trace | define "done", cap steps, no-progress detection |
| **Claims success without evidence** | no postcondition checks, trusting its own narrative | compare the claim with the state | verify outcomes in code, require evidence |
| **Forgets constraints in long runs** | context compaction, lost notes | the summary and notes block | persistent state block, keep constraints verbatim, shorter runs |
| **Ignores a tool result** | long noisy context, conflicting information | result position and content | compact results, reorder, fewer tools in context |
| **Cost explosion** | loops, huge tool outputs, large history, many agents | tokens per step | compaction, output limits, caching, budgets |
| **Follows injected instructions** | untrusted text in context with powerful tools | tool results and documents in the trace | taint gates, least privilege, quarantine, approvals |
| **Wrong results after a tool error** | silent error handling, partial data used | error handling in the loop | structured errors, no silent fallbacks |
| **Different behavior run to run** | sampling variance, near-ties in tool choice | repeated runs of the same task | lower temperature, clearer instructions, evaluate with trials |
| **Works in tests, fails in production** | clean test environment, different tools, permissions, or data | environment differences | realistic environments, adversarial cases |
| **Stuck waiting** | approval or event never arrives | the workflow state | timeouts, escalation, reminders |
| **Duplicate side effects** | no idempotency, retries, replay | duplicate calls in the journal | intent-derived keys, recovery checks |
| **Hand-off failures between agents** | unvalidated or lossy handoffs | the handoff messages | schemas, validation, evidence |
| **Slow runs** | many sequential calls, large prompts | per-step latency | parallelize, shrink prompts, stream, smaller models for simple steps |

### 17.6 The decision tree

```text
START: a bad run
 |
 +-- how did the run END?
 |     step limit / budget / loop  --> LOOP or WANDERING
 |          same call repeated?        yes --> loop detection, error clarity, "try something else"
 |          different calls, no progress? --> unclear goal/plan, missing tool, ask for help, plan-and-execute
 |     final answer, but WRONG       --> go to OUTCOME CHECK
 |     gave up / said cannot         --> was it possible? tools missing? errors discouraging? permissions?
 |     blocked by policy/approval    --> was the block correct? was the agent told why?
 |
 +-- OUTCOME CHECK: compare the claimed result with the real state
 |     claim differs from state      --> no verification; add postcondition checks
 |     state is wrong, claim honest  --> find the FIRST wrong decision (below)
 |
 +-- FIRST WRONG DECISION: at that step,
 |     was the needed fact in the context?   no  --> retrieval/tool/context problem (not a model problem)
 |     was the right tool available and clear? no --> tool design/description problem
 |     were the arguments valid?             no  --> schema/validation/format guidance
 |     was there untrusted text in context?  yes --> injection suspected; check taint, gates, capabilities
 |     was it a long run?                    yes --> context decay; compaction, notes, constraints
 |     none of the above                          --> model capability; try a stronger model on this step, decompose, add examples
```

```python
import json
from collections import Counter


def find_loop(calls: list[tuple], threshold: int = 3) -> list[str]:
    counts = Counter(json.dumps(c, sort_keys=True) for c in calls)
    return [c for c, n in counts.items() if n >= threshold]


calls = [("search", {"q": "refund"})] * 3 + [("fetch", {"id": 1})]
assert find_loop(calls) == ['["search", {"q": "refund"}]']
assert find_loop(calls, threshold=4) == []


def diagnose_run(t: dict) -> list[str]:
    """t: a trace summary. Returns suspected causes, most upstream first."""
    causes = []
    if t["ended"] in {"step_limit", "loop", "budget"}:
        causes.append("loop or wandering: check repeated calls, progress detection, and the plan")
    if t["validation_errors"] >= 2:
        causes.append("arguments: schema or format guidance is unclear")
    if t["wrong_tool_calls"] >= 1:
        causes.append("tool selection: descriptions overlap or the tool list is too long")
    if not t["needed_fact_in_context"]:
        causes.append("context: the information was never available to the model")
    if t["untrusted_text_in_context"] and t["risky_tool_called"]:
        causes.append("injection: untrusted text preceded a risky action")
    if t["claimed_success"] and not t["state_matches_claim"]:
        causes.append("verification: success claimed without evidence")
    if t["context_tokens"] > 50_000:
        causes.append("context decay: the run is very long")
    return causes


trace = {"ended": "done", "validation_errors": 0, "wrong_tool_calls": 0, "needed_fact_in_context": True,
         "untrusted_text_in_context": False, "risky_tool_called": False, "claimed_success": True,
         "state_matches_claim": False, "context_tokens": 8_000}
assert diagnose_run(trace) == ["verification: success claimed without evidence"]
looping = {**trace, "ended": "loop", "claimed_success": False, "validation_errors": 3}
assert diagnose_run(looping) == [
    "loop or wandering: check repeated calls, progress detection, and the plan",
    "arguments: schema or format guidance is unclear"]
```

(`json` is imported in the Chapter 2 and Chapter 15 code.)

### 17.7 Experiments that isolate causes

1. **Replay with a stronger model** on the failing step (same context). If it succeeds, it is a **capability** issue. If not, a **context or tool** issue.
2. **Edit the context:** add the missing fact, shorten the history, or remove a distracting tool, and see whether the decision changes.
3. **Counterfactual tool result:** change what a tool returned and see whether the next step follows it (is the model reading results?).
4. **Ablate the tool list:** give only the right tool. If it now works, the issue is selection among many.
5. **Run it ten times:** is the failure rate 10% or 90%? Rate guides priority.
6. **Remove a component** (planner, verifier, compaction) and compare.
7. **Scripted-model test:** if your platform mishandles a scripted failure, the bug is in your code.
8. **Simulate injection:** put hostile text in a tool result and see whether controls block the action.

### 17.8 A worked investigation

**Report:** "The agent refunded the wrong amount."

1. **Trace:** the run called `lookup_order` (paid 5,000, refunded 1,000), then `request_refund(amount=5000)`. The approval screen showed "refund 5,000".
2. **Outcome check:** the platform's eligibility check should reject amounts above the refundable 4,000. It did not.
3. **First wrong decision:** the model chose 5,000 (it used the paid total, not the refundable amount). That is a model error, but **the platform should have caught it**.
4. **Root cause:** the **deterministic check** compared the amount with `paid`, not `paid - refunded`. A **code bug** in the shell.
5. **Fixes:** correct the check, add the case to the platform tests, improve the tool result to return `refundable` explicitly (so the model need not compute), and add an evaluation task.
6. **Prevention:** a postcondition check that total refunds never exceed paid.

The lesson: **the model erred, but the incident was a gap in the deterministic shell.** Always ask both "why did the model do it?" and "why did the system allow it?".

### 17.9 A second worked investigation: the agent that "keeps searching"

**Report:** "Runs hit the step limit on questions about 'warranty'."

1. **Trace:** 14 `search_docs` calls with slightly different queries, each returning no relevant results.
2. **Was it possible?** The knowledge base has no warranty document. The correct behavior was to say so.
3. **Cause:** the prompt said "keep searching until you find the answer" and there was no "not found" exit.
4. **Fixes:** instruct "after 3 unsuccessful searches, say the information is not available and offer a human", add no-new-information detection, and add **unanswerable** tasks to the evaluation set.
5. **Content gap:** report the missing warranty document to the content owner.

### 17.10 Debugging at scale

- **Tag failures by cause** weekly (using the catalog) and fix the **largest bucket**.
- **Cluster** failing traces (same tool, same task type, same step).
- **Keep a failure library** of traces that become evaluation tasks.
- **One-click replay** with the saved context and ability to swap a model, a prompt, or a tool result.
- **Correlate with changes:** prompt, tool, model, and data versions.
- **Review samples of "successful" runs,** because silent failures hide there.

### 17.11 How to think

1. **Find the first wrong decision, not the last symptom.**
2. **Check what the model saw before blaming what it did.**
3. **Ask two questions:** why did the model do it, and why did the system allow it?
4. **Reproduce with replay, then isolate with edits.**
5. **Turn every failure into a test.**

### 17.12 Traps

- Rewriting the system prompt before reading the trace.
- Blaming the model for tool, context, and platform bugs.
- Fixing the last step instead of the first wrong one.
- Missing that "it works on my example" means little for a stochastic system.
- Not saving traces, so failures cannot be replayed.
- Adding more instructions to patch each failure (prompt bloat).

### 17.13 Practice (with answers)

1. What does `find_loop` report for three identical calls? *Answer:* That call, once the count reaches the threshold of 3.
2. In the refund investigation, which layer should have stopped the error? *Answer:* The deterministic eligibility check in the shell.
3. What experiment distinguishes capability from context problems? *Answer:* Replay the same context with a stronger model.
4. Why add unanswerable tasks to the evaluation? *Answer:* To train and test correct "not found" behavior.

### 17.14 Scenario questions

**S81. "The agent keeps calling `search` with the same query."**
*Answer:* Loop. Add repeated-call detection and a message telling it the call was repeated, check that results differ when they should, and add a stopping rule.

**S82. "It uses `send_email` when it should use `create_draft`."**
*Answer:* Tool selection. Clarify descriptions ("use for drafts, never sends"), restrict by risk tier, require approval for sends, and evaluate selection.

**S83. "The agent quotes a policy but never called the policy tool."**
*Answer:* It answered from memory. Require tool-grounded answers with citations, verify claims against tool results, and add a check that required lookups happened.

**S84. "Success rate fell after we added three tools."**
*Answer:* Tool overload or overlap. Test selection accuracy, trim or route tools, rewrite descriptions, and compare with the old tool set.

**S85. "A long run ended with the wrong region applied to the policy."**
*Answer:* The constraint was lost in compaction. Keep confirmed facts in a persistent state block, preserve them in summaries, and test long runs.

### 17.15 Interview questions

1. **How do you debug an agent run?** (Read the trace, find how it ended and the first wrong decision, check what the model saw, classify with the catalog, isolate with replay and edits, and add a regression test.)
2. **What are common agent failure modes?** (Loops, wrong tools, bad arguments, early stops, unverified success claims, context decay, injection, and cost blowups.)
3. **How do you tell a model problem from a system problem?** (Replay with a stronger model and edited context. Ask why the model did it and why the system allowed it.)
4. **What do you log for debugging?** (Context, model output, tool calls and results, validation, tokens, latency, cost, versions, and end reason.)
5. **How do you prevent regressions?** (Turn failures into evaluation tasks and platform tests, run them as release gates.)

### 17.16 Recap

**Read the trace first.** Find **how the run ended** and the **first wrong decision**, check **what the model saw**, classify with the **failure catalog**, isolate with **replay and edits**, and ask **both why the model did it and why the system allowed it**. Fix the right layer and **add the case to your evaluations**.

---

## Chapter 18: Observability, cost, and latency

### 18.1 Why this matters

You cannot run what you cannot see. Agent runs are **trees of model calls, tool calls, and decisions**, and their cost and latency vary widely. Observability gives you debugging, evaluation data, cost control, and audit.

### 18.2 Try it first

A run costs 40 times the expected amount. With only a total, you cannot say why. What per-step data would let you answer in two minutes? (Compare with 18.3.)

### 18.3 What to capture

**A trace per run, as a tree of spans:**

```text
run (goal, user, tenant, versions, budget, outcome)
 ├─ step 1: model call (input tokens, output tokens, cached tokens, latency, cost, finish reason)
 │    └─ decision: tool call X with arguments
 ├─ step 1: tool X (validation result, latency, result size, error, cost)
 ├─ step 2: model call ...
 ├─ approval (requested, who, decision, latency)
 └─ end (reason, total cost, steps, errors)
```

**The answer to the "try it first" question:** tokens, cost, and latency **per step**, plus **result sizes** and **repeated calls**. A 40-times bill is usually a **loop**, a **huge tool result** resent every step, or a **fan-out**, and the per-step view shows which.

**Attributes to record:** run id, parent ids, user and tenant (ids only), agent and prompt versions, model and version, tool names and versions, step index, tokens (input, output, cached, reasoning), latency (time to first token, total), cost, finish reason, validation and policy decisions, retries, errors, approval details, and the **end reason**. **Redact sensitive content,** and keep full prompts in a **restricted store** with retention limits. Use **open conventions** (such as OpenTelemetry's generative-AI attributes) so tools interoperate.

### 18.4 Spans and rollups

```python
class Span:
    def __init__(self, name: str, cost: float = 0.0, seconds: float = 0.0) -> None:
        self.name, self.cost, self.seconds, self.children = name, cost, seconds, []

    def add(self, child: "Span") -> "Span":
        self.children.append(child)
        return child


def total_cost(span: Span) -> float:
    return span.cost + sum(total_cost(c) for c in span.children)


def total_seconds(span: Span) -> float:
    return span.seconds + sum(total_seconds(c) for c in span.children)      # sequential steps add up


def costliest(span: Span) -> str:
    flat, stack = [], [span]
    while stack:
        s = stack.pop()
        flat.append(s)
        stack.extend(s.children)
    return max(flat, key=lambda s: (s.cost, s.name)).name


run = Span("run", 0.0, 0.1)
run.add(Span("model:1", 0.010, 1.0))
run.add(Span("tool:lookup", 0.0, 0.2))
run.add(Span("model:2", 0.012, 1.5))
assert round(total_cost(run), 3) == 0.022
assert round(total_seconds(run), 3) == 2.8
assert costliest(run) == "model:2"
```

### 18.5 Cost

**Cost per run** = sum over steps of (input tokens × input price + output tokens × output price) + tool and sandbox costs + retrieval costs. Three facts shape agent cost:

1. **The history is resent every step,** so cost grows roughly **quadratically** with steps (Chapter 1).
2. **Output tokens and reasoning tokens cost more** than input tokens.
3. **Failures cost money:** loops, retries, and abandoned runs.

```python
def cost_per_success(total_cost: float, runs: int, success_rate: float) -> float:
    return total_cost / (runs * success_rate)


assert round(cost_per_success(12.0, 100, 0.6), 3) == 0.2            # $12 over 100 runs, 60 succeed
assert round(cost_per_success(12.0, 100, 0.9), 3) == 0.133          # better reliability lowers the cost of each success
```

**The right metric is cost per successful outcome**, not per run. A cheap agent that fails often can cost more per success.

**Cost levers**, roughly in order: **fewer steps** (better tools, clearer prompts, plans), **smaller prompts** (compaction, compact tool results), **prompt caching** (stable prefix first), **cheaper models for simple steps** and routing, **parallel independent calls** (latency, not cost), **early stopping**, **limits and budgets**, **batching offline work**, and **avoiding multi-agent overhead**.

### 18.6 Latency

Total time is the **sum of sequential steps**: each model call (time to first token plus generation) plus each tool call. Levers:

- **Fewer sequential steps** (batch lookups, parallel tool calls for independent reads).
- **Smaller outputs** (the slow part of a model call).
- **Streaming** the final answer and **showing progress** during tool steps.
- **Faster models** for routine steps.
- **Caching** tool results where safe.
- **Timeouts** on tools, and **speculative prefetching** for likely next steps.
- **Async design:** for long tasks, return a **job id**, notify on completion (Chapter 13).

Measure **p50, p95, and p99**, and by **task type**. A few very long runs often dominate cost and user frustration.

### 18.7 Dashboards and alerts

| Dashboard | Metrics |
|---|---|
| **Outcome** | task success rate, escalation rate, approval acceptance and rejection, time to resolution |
| **Reliability** | end-reason distribution (done, step limit, budget, loop, error, blocked), tool error rate, retries |
| **Cost** | cost per run and per success, by tenant, task type, and model; token breakdown; cache hit rate |
| **Latency** | per-step and total percentiles, tool latency |
| **Safety** | blocked actions, taint events, approval requests, anomaly counters, kill-switch state |
| **Quality** | sampled review scores, canary task results, user feedback |

**Alert on:** spikes in step-limit and loop endings, cost per run or per hour, tool error rate, blocked-action rate, refund or email volume, approval backlog age, and canary failures. Alert on **change**, not only thresholds.

### 18.8 Canary tasks and sampling

- **Canary tasks:** a few scripted tasks (with real or simulated tools) run on a schedule against production, with expected outcomes. They detect **model updates, tool outages, and regressions** quickly.
- **Sampled review:** reviewers read a sample of runs (including successes) and label cause categories. This finds **silent failures**.
- **Online evaluators:** cheap automatic checks on live traces (format, forbidden calls, loop signs, groundedness).

### 18.9 Privacy and retention

Traces contain **personal and sensitive data**. Redact, **restrict access**, **set retention**, **honor deletion requests** across traces, memory, and caches, and keep **prompt storage separate** from general logs.

### 18.10 How to think

1. **Trace everything as a tree,** with cost and latency per span.
2. **Report cost per success.**
3. **Look at end-reason distributions** to find systemic issues.
4. **Use canaries and sampling** for silent failures.
5. **Treat traces as sensitive data.**

### 18.11 Traps

- Only total cost, no per-step data.
- Logging full prompts everywhere with no access control.
- Averages that hide a long tail.
- No end-reason field.
- Measuring cost per run while reliability falls.
- Dashboards nobody reviews, no alerts on change.
- Traces that cannot be replayed.

### 18.12 Practice (with answers)

1. In the span example, which step is costliest? *Answer:* `model:2` at $0.012.
2. Cost per success when $12 buys 100 runs at 60% success? *Answer:* $0.20.
3. Why include the end reason in every trace? *Answer:* To see systemic problems (loops, budgets, errors) in aggregate.
4. Why sample "successful" runs? *Answer:* Silent failures (wrong but confident) hide in them.

### 18.13 Scenario questions

**S86. "Costs doubled this week with no deploy."**
*Answer:* Look at cost per step, end reasons, and per-tenant breakdown. Likely a new traffic pattern, a long-tail loop, a provider model change, or a growing tool output. Compare token counts per step with last week.

**S87. "Latency is fine on average but users complain."**
*Answer:* Check p95 and p99 and long task types. Add streaming and progress, parallelize, and consider async for long tasks.

**S88. "We cannot reproduce a customer's bad run."**
*Answer:* The trace lacks the exact context or versions. Record prompts (securely), tool results, model and tool versions, and seeds where available, and build replay.

**S89. "A provider model update silently changed behavior."**
*Answer:* Pin versions where possible and run canary tasks and evaluations on a schedule, and alert on end-reason shifts.

**S90. "Security wants to know who approved each refund."**
*Answer:* The audit trail should hold approver identity, time, and the exact approved action. Ensure it is immutable and queryable.

### 18.14 Interview questions

1. **What do you log for agent runs?** (A span tree with step inputs, outputs, tool calls and results, validation, tokens, latency, cost, versions, approvals, and the end reason, with redaction.)
2. **How do you control agent cost?** (Fewer steps, compaction, compact results, caching, routing, limits, and cost per success tracking.)
3. **Why does agent cost grow faster than linearly with steps?** (The history is resent each step.)
4. **How do you detect regressions in production?** (Canary tasks, sampled review, end-reason distributions, and alerts on change.)
5. **How do you reduce agent latency?** (Fewer sequential steps, parallel reads, smaller outputs, streaming, faster models, async for long tasks.)

### 18.15 Recap

Capture a **span tree** with **cost, tokens, latency, versions, and end reasons** per step. Track **cost per success**, **percentile latency**, and **end-reason distributions**. Use **canaries, sampled review, and change-based alerts** to catch silent failures, and treat traces as **sensitive, replayable data**.

---

## Chapter 19: Rollout and the autonomy ladder

### 19.1 Why this matters

The way you launch an agent determines whether you learn safely or discover problems through incidents. Autonomy should be **earned in steps with evidence**, and **every expansion** should be reversible.

### 19.2 Try it first

Your refund agent looks good in testing. Should it start by issuing refunds on its own? Design a **four-stage rollout** with a clear **criterion to move to each next stage**. (Compare with 19.4.)

### 19.3 The autonomy ladder for rollout

| Stage | Behavior | What you learn |
|---|---|---|
| **0. Shadow** | the agent runs on real inputs but its outputs are **hidden**, compared with human actions | accuracy on real distribution, no risk |
| **1. Suggest** | the agent drafts, **a human acts** | how often humans accept or edit suggestions |
| **2. Ask first** | the agent acts **after approval** | approval rate, rejection reasons, time saved |
| **3. Act and notify** | acts alone on **low-risk, reversible** items within limits, humans audit samples | real error rate, incident rate |
| **4. Act within limits** | autonomous across defined scope, with monitoring, limits, and kill switches | long-term reliability |

**Move per tool and per risk tier, not all at once.** A read-only tool can be at stage 4 while refunds stay at stage 2.

### 19.4 Promotion criteria (and the answer)

A reasonable plan for the refund agent: **Stage 0** (shadow on 500 real cases, comparing with human decisions), **Stage 1** (suggest, humans decide, measure acceptance), **Stage 2** (ask first for every refund, measure approvals and rejections), **Stage 3** (auto-approve small refunds under a limit with sampled audit). Move up only when **measured criteria** hold:

```python
def can_promote(stats: dict, min_runs: int = 200, min_success: float = 0.9,
                max_severe: int = 0, min_approval_rate: float = 0.95) -> list[str]:
    reasons = []
    if stats["runs"] < min_runs:
        reasons.append("not enough runs")
    if stats["success"] < min_success:
        reasons.append("success rate too low")
    if stats["severe_incidents"] > max_severe:
        reasons.append("severe incidents")
    if stats["approval_rate"] < min_approval_rate:
        reasons.append("humans reject too many proposals")
    return reasons


good = {"runs": 450, "success": 0.94, "severe_incidents": 0, "approval_rate": 0.97}
assert can_promote(good) == []
weak = {"runs": 120, "success": 0.86, "severe_incidents": 1, "approval_rate": 0.9}
assert can_promote(weak) == ["not enough runs", "success rate too low", "severe incidents", "humans reject too many proposals"]
```

**Also check:** the results by **slice** (no slice far below), **cost and latency**, **safety evaluation passing**, **kill switch drilled**, **audit working**, and **the people who will operate it are trained**.

### 19.5 Launch practices

- **Feature flags** per tenant, per tool, per user group.
- **Canary:** a small percentage first, with **automatic rollback** on regressions (success, errors, cost, blocked actions).
- **Staged by risk:** low-risk tasks first, high-risk later.
- **Runbooks:** incident steps, kill switches, contacts.
- **User communication:** say what the agent does and does not do, what is automated, and how to reach a person.
- **Feedback paths** that are one click.
- **Gradual limit increases** (raise refund caps stepwise).
- **Rehearse the rollback.**

### 19.6 Demotion and incident response

Autonomy can also go **down**. Define **triggers** (a severe incident, a spike in rejections, a drift alert) that **demote a tool to a lower stage automatically** or by one command. After an incident:

1. **Contain** (kill switch, demotion).
2. **Investigate with traces** (Chapter 17), asking why the model erred **and why the system allowed it**.
3. **Fix** at the right layer (shell, tool, prompt, data).
4. **Add tests** (platform, evaluation, adversarial).
5. **Restore gradually.**
6. **Write a blameless review.**

### 19.7 The improvement loop

```text
 observe (traces, canaries, sampled review, feedback)
 -> classify failures (the catalog) -> pick the biggest or riskiest bucket
 -> change one thing (tool, prompt, check, model, data) -> evaluate (tasks + safety + noise-aware comparison)
 -> canary -> compare live metrics -> ramp or roll back
 -> add new tasks to the evaluation set -> repeat
```

**What improves agents most, in practice:** better **tools and tool descriptions**, better **error messages**, better **verification**, tighter **scope**, better **context management**, and fixing **content and data** problems. Prompt tweaks help less than people expect, and **model upgrades** help when evaluated, not assumed.

### 19.8 Organizational concerns

- **Ownership:** a named owner for the agent, its tools, its evaluation set, and on-call.
- **Change control:** prompts, tools, policies, and model versions reviewed like code, with evaluation results attached.
- **Compliance and records:** data lineage, retention, approvals, and incident logs.
- **Training:** reviewers and operators know what to look for and how to stop it.
- **Expectations:** agree on acceptable error rates by risk tier, and communicate that **zero error is not a property of a probabilistic system**, so the design relies on verification, limits, and humans for consequential actions.

### 19.9 How to think

1. **Earn autonomy with evidence,** per tool and tier.
2. **Every stage has a way back.**
3. **Shadow first,** because real inputs differ from test inputs.
4. **Define promotion and demotion criteria before launch.**
5. **Fix the system, not only the prompt.**

### 19.10 Traps

- Launching at full autonomy because the demo was good.
- Promotion by calendar, not evidence.
- One global autonomy setting.
- No demotion path.
- Sampled audits that never happen.
- Optimizing the average while a slice fails.
- No ownership after launch.
- Declaring victory with no monitoring.

### 19.11 Practice (with answers)

1. In the example, which reasons does the weak stat set give? *Answer:* Not enough runs, success rate too low, severe incidents, and humans reject too many proposals.
2. Why shadow mode before suggest mode? *Answer:* It measures performance on real inputs with zero risk and no user impact.
3. Should all tools of an agent share one autonomy level? *Answer:* No, set it per tool and risk tier.
4. What automatic action follows a severe incident? *Answer:* Demote the affected tool or trip the kill switch, then investigate.

### 19.12 Scenario questions

**S91. "Leadership wants the agent fully autonomous next month."**
*Answer:* Propose the staged ladder with measurable promotion criteria, per tool, showing the risk and the evidence required. Offer a timeline tied to metrics, not dates.

**S92. "After promotion to act-and-notify, a bug refunded 30 orders wrongly."**
*Answer:* Trip the kill switch, demote, find why the model erred and why limits and checks allowed it, fix and test, reconcile affected customers, and restore with tighter limits and sampled audits.

**S93. "Humans approve 99.8% of suggestions in seconds."**
*Answer:* Either the agent is accurate (consider auto-approving low-risk items with sampled audits) or review is rubber-stamping. Check the audit sample for hidden errors, and adjust the autonomy level accordingly.

**S94. "A new model version is cheaper. Can we just switch?"**
*Answer:* Evaluate it on the task set (outcomes, pass^k, safety, cost), run canary tasks, canary a small share of traffic with auto rollback, then ramp.

**S95. "The agent works for tenant A but not tenant B."**
*Answer:* Compare data, permissions, tools, and task mix. Add tenant slices to evaluation, and use per-tenant flags to roll back one tenant.

### 19.13 Interview questions

1. **How do you roll out an agent?** (Shadow, suggest, ask first, act and notify, then act within limits, per tool and risk tier, with measured promotion criteria, flags, canaries, and rollback.)
2. **How do you decide to increase autonomy?** (Sufficient runs, success and consistency, no severe incidents, high approval rates, passing safety tests, and healthy cost and latency, by slice.)
3. **What happens when something goes wrong in production?** (Contain with kill switches and demotion, investigate with traces, fix the right layer, add tests, restore gradually, and review.)
4. **What improves agents most in practice?** (Tools, errors, verification, scope, context management, data, and evaluation, more than prompt wording.)
5. **Who should own an agent in production?** (A named owner with on-call, an evaluation set, change control, and review processes.)

### 19.14 Recap

**Earn autonomy in stages** (shadow, suggest, ask first, act and notify, act within limits), **per tool and risk tier**, with **measured promotion and demotion criteria**, **flags, canaries, and rollback**. Run the **improvement loop** (observe, classify, change one thing, evaluate, canary, add tasks), and assign **ownership and change control**.

---

## Checkpoint for Part 5

**Check yourself (answers below).**

1. What is the difference between pass@k and pass^k, and which matches customer experience?
2. Why grade outcomes by state rather than exact trajectories?
3. Name three things a simulated environment should include.
4. What should the debugging process start with?
5. Why ask "why did the system allow it?" as well as "why did the model do it?"
6. List four failure patterns from the catalog.
7. What per-step data lets you diagnose a cost explosion?
8. Why track cost per success rather than per run?
9. Name the stages of the rollout ladder.
10. Why are canary tasks useful?

**Answers.**

1. pass@k is at least one success in k tries. pass^k is all k succeed. Customers experience repeated use, so pass^k.
2. Multiple valid paths exist. State checks accept any valid path and catch unexpected side effects.
3. Fake tools with known state, injected failures, hostile content, a state checker, and simulated users.
4. Reading the trace: how the run ended, the first wrong decision, and what the model saw.
5. Because deterministic shells should catch model errors, and incidents are often gaps in the shell.
6. Any four of: loops, wrong tool, bad arguments, early give-up, no stop, success claimed without evidence, context decay, ignoring results, injection, duplicates, slow runs.
7. Tokens, cost, and latency per step, result sizes, and repeated calls.
8. A cheap agent that fails often can cost more per successful outcome.
9. Shadow, suggest, ask first, act and notify, act within limits.
10. They detect model updates, tool outages, and regressions quickly with known expected outcomes.

**Next: Part 6 is practice: a scenario bank, interview questions by stage, agent system design problems, and a complete runnable capstone.**

# Part 3: Classic designs, AI-flavored

*Part 3 of 5 of "System Design in the Age of AI". Read Parts 1 and 2 first. This part applies the ten-step template to nine well-known designs. Each one ends with what changes when AI is involved.*

---

## How to use this part

The classic designs are the exercises interviewers reuse and the shapes real systems repeat. You learn them by **doing them**, not by reading them. For each design:

1. Read only the **problem statement** and the **try it first** box.
2. Set a timer for 30 minutes and design it on paper using the ten-step template (scope, requirements, estimates, interface, data, architecture, deep dives, failures, evaluation, cost and scale).
3. Then read the reference design and mark what you missed.
4. Write the misses in a notebook. Redo the design after 3 days.

**The template, as a checklist:**

1. Scope and users. 2. Requirements (functional, non-functional, including quality, latency, cost, safety, freshness, privacy). 3. Estimates. 4. Interface. 5. Data model and flows. 6. High-level architecture. 7. Deep dives on the riskiest parts. 8. Failure modes, security, blast radius. 9. Evaluation and observability. 10. Cost, and what changes at 10x and 100x.

**About numbers.** Every estimate here is an order of magnitude, rounded for easy mental math. In an interview or a real design, **state your assumptions out loud** and let the reader change them. Prices and latencies change, so re-check them.

**About the code.** A few small Python models appear where a mechanism is worth seeing. They use only the standard library and end with `assert` lines. They are teaching models, not production code.

---

## Contents

1. URL shortener
2. Rate limiter (requests and tokens)
3. Notification service
4. Chat with an AI assistant
5. Feed and recommendations
6. Document ingestion pipeline
7. Autocomplete and search suggestions
8. Job scheduler
9. Payments ledger with idempotent agent actions

---

## Chapter 1: URL shortener

**Problem.** Given a long URL, return a short one (`sho.rt/aZ3k9Q`). Visiting the short URL redirects to the long one. Add click analytics.

### Try it first

How do you generate short codes that never collide, without a database lookup on every creation? Think for five minutes about at least **two** approaches before reading on.

### 1. Scope and users

Anyone can create links (with an account for analytics). Out of scope for now: custom domains, link editing, QR codes. Say that out loud.

### 2. Requirements

**Functional:** create a short link, redirect, optional custom alias, optional expiry, click counts.

**Non-functional:**
- **Redirect latency:** under 50 ms at the 99th percentile (it is on the critical path of every click).
- **Availability:** 99.99% for redirects. Creation can be a little less strict.
- **Reads dominate writes** by about 100 to 1.
- **Durability:** a created link must never be lost.
- **Abuse:** shorteners are used for phishing, so link scanning matters.

### 3. Estimates

- 100 million new links per month is about 40 per second on average, say 200 per second at peak.
- Reads at 100x: about 4,000 per second on average, about 20,000 at peak.
- Storage: one record is about 500 bytes (code, long URL, owner, timestamps). 100 million per month times 12 months times 5 years is 6 billion records, or about 3 TB. That fits comfortably when sharded, and it is small enough that this is **not** a hard storage problem.
- Code length: base62 (`a-z A-Z 0-9`) with 7 characters gives 62^7, about 3.5 trillion, far more than 6 billion. **7 characters is enough.**

The estimate tells us what is hard: **the read path** (20,000 per second at low latency), and **generating unique codes** across many servers. It is not storage.

### 4. Interface

```text
POST /v1/links        { "url": "...", "alias": "optional", "expires_at": "optional" }
                      header: Idempotency-Key
                      -> 201 { "code": "aZ3k9Q", "short_url": "https://sho.rt/aZ3k9Q" }
GET  /{code}          -> 301 or 302 redirect to the long URL
GET  /v1/links/{code}/stats  -> { "clicks": 1234, "by_day": [...] }
```

**301 or 302?** A 301 (permanent) is cached by browsers, which cuts load but **hides future clicks from your analytics and makes expiry or edits impossible to enforce**. A 302 (temporary) always comes back to you. If you need analytics or expiry, use 302.

### 5. Data model

`links(code PK, long_url, owner_id, created_at, expires_at, status)`. A key-value store or a sharded relational table keyed by `code` works. Lookups are always by code, so there is no need for joins.

Clicks are a separate high-volume **append-only event stream**, not an update on the link row (a hot row updated 20,000 times a second is a bottleneck).

### 6. Architecture

```text
client -> CDN/edge cache -> redirect service -> cache (code -> url) -> link store
                                   \-> click event -> queue -> analytics pipeline
create -> API service -> code generator -> link store (+ cache warm)
                      \-> async safety scan -> status update
```

### 7. Deep dive: generating codes

| Approach | How | Trade-off |
|---|---|---|
| **Hash the URL** | take the first 7 chars of a hash | collisions need handling; the same URL gives the same code (sometimes wanted, sometimes a privacy leak) |
| **Random code + uniqueness check** | pick random 7 chars, insert if absent, retry on conflict | simple; conflict rate is tiny at 6 billion of 3.5 trillion (about 0.2%) |
| **Counter encoded in base62** | a global counter, then base62 encode | no collisions, but **guessable and enumerable**, and the counter is a single point |
| **Range allocation** | each server leases a block of ids (say 1 million) from a coordinator and encodes them locally | no per-request coordination; wasted ids on crash are fine; still sequential, so shuffle or add a keyed permutation if guessability matters |

A good answer: **random codes with a conditional insert** (`INSERT ... IF NOT EXISTS`), retrying on conflict. It needs no coordination, it is not guessable, and the retry rate is negligible. Here is the idea as a small model:

```python
import secrets
import string

ALPHABET = string.ascii_letters + string.digits  # 62 characters


def random_code(length: int = 7) -> str:
    return "".join(secrets.choice(ALPHABET) for _ in range(length))


class LinkStore:
    def __init__(self) -> None:
        self._rows: dict[str, str] = {}

    def insert_if_absent(self, code: str, url: str) -> bool:
        if code in self._rows:
            return False
        self._rows[code] = url
        return True

    def get(self, code: str) -> str | None:
        return self._rows.get(code)


def create(store: LinkStore, url: str, gen=random_code, max_tries: int = 5) -> str:
    for _ in range(max_tries):
        code = gen()
        if store.insert_if_absent(code, url):
            return code
    raise RuntimeError("could not allocate a code")


store = LinkStore()
# Force a collision: the generator returns "aaaaaaa" first, then a fresh code.
codes = iter(["aaaaaaa", "aaaaaaa", "bbbbbbb"])
first = create(store, "https://a.example", gen=lambda: next(codes))
second = create(store, "https://b.example", gen=lambda: next(codes))
assert first == "aaaaaaa" and second == "bbbbbbb"   # second retried past the collision
assert store.get("bbbbbbb") == "https://b.example"
assert len(random_code()) == 7
```

**The read path.** Put a cache (code to URL) in front of the store. Link popularity is heavily skewed (a few links get most clicks), so a modest cache hits above 90%. A CDN or edge cache in front of that can answer popular redirects without reaching your servers (with a 302, use a short `Cache-Control` max-age, so expiry and takedowns still take effect within seconds).

**Click counting.** Emit a click event to a stream and aggregate asynchronously (per link per minute). Counts are **eventually consistent**, which is fine for analytics.

### 8. Failure modes, security, blast radius

- **Cache down:** the store takes the full read load. Protect it with a rate limit, request coalescing (one fetch per missing key), and a small in-process cache.
- **Abuse:** scan the target URL against a malicious-site list at creation and again later (asynchronously), keep a `status` field so a link can be disabled **instantly** (the cache entry is invalidated or has a short TTL).
- **Open redirect abuse:** only redirect to the stored URL, never to a parameter.
- **Enumeration:** random codes make scanning hard. Rate-limit lookups per IP for 404s.

### 9. Evaluation and observability

Redirect latency percentiles, cache hit rate, 404 rate (a spike may mean scanning), creation error rate, queue lag of the click pipeline, and the fraction of links flagged by safety scans.

### 10. Cost, and 10x and 100x

Cost is dominated by **egress and the edge cache**, not storage. At 10x, the cache and CDN absorb it; shard the link store by hash of the code. At 100x, add regional replicas for redirects (reads are local, writes go to a home region) and accept slightly stale redirects after a takedown (bounded by a TTL you choose).

### The AI-era variation

- **Generated link metadata.** A model can write a title and summary or classify the target for safety. Do it **asynchronously** after creation, never on the redirect path, and treat the fetched page as **untrusted text** (it can contain instructions meant for your model).
- **An agent creating links** (for example a marketing agent) needs a **scoped token**, a per-agent quota, and an audit trail. Idempotency keys make its retries safe.
- **Abuse detection with a model** gives a risk score, but a **deterministic blocklist and a human review queue** still make the final call on takedowns.

### Interview questions

1. Why 302 and not 301? (Analytics, expiry, takedown.)
2. How do you avoid collisions with many servers creating links? (Conditional insert with retry; or leased id ranges.)
3. How do you count clicks at 20,000 per second? (Event stream and async aggregation.)
4. How would you let a customer's agent create links safely? (Scoped credential, quota, idempotency key, audit.)

**Recap.** The estimate shows reads dominate and storage is small. Keep the redirect path short (CDN, cache, store), make creation coordination-free with random codes and a conditional insert, count clicks asynchronously, and keep a kill switch for abuse.

---

## Chapter 2: Rate limiter (requests and tokens)

**Problem.** Limit how often a client may call an API. Part 2 built a token bucket on one machine. Now design a **distributed** limiter, and extend it to limit **tokens per minute** and **dollars per day** for LLM calls.

### Try it first

You have 20 API servers, and a customer is allowed 100 requests per minute. A request can hit any server. List **three ways** to enforce the limit and what each gets wrong.

### 1. Scope and users

Callers are API customers and internal agents. We limit by **API key** (and tenant). Out of scope: DDoS defense at the network layer (that sits in front of this).

### 2. Requirements

**Functional:** allow or reject a request in real time, return how long to wait, support several limits per key (per second, per minute, per day), support a limit on **cost units** that vary per request (tokens).

**Non-functional:**
- **Added latency:** under 2 ms at p99 (it runs on every request).
- **Accuracy:** a small overshoot is acceptable. A large one is not.
- **Availability:** the limiter must not take down the API. If it fails, **choose a policy** (fail open or fail closed) per route.
- **Fairness:** one noisy tenant must not starve the others.

### 3. Estimates

50,000 requests per second across the fleet. Each check is one round trip to a shared store, about 0.5 ms in the same zone. A single in-memory store node handles on the order of 100,000 simple operations per second, so **one node is near its limit; shard by key**. Memory: 10 million keys at 100 bytes is 1 GB, which is small.

### 4. Interface

```text
check(key, cost=1) -> { allowed: bool, remaining: int, retry_after_ms: int }
```

On rejection, the API returns `429` with `Retry-After` and a body naming which limit was hit. Also return `X-RateLimit-Remaining` on success, because well-behaved clients use it to pace themselves.

### 5. Data model

Per key: for a token bucket, two numbers, `tokens` and `last_refill_ts`. For a sliding window counter, a few counters per window.

### 6. Architecture

```text
client -> gateway (limiter middleware) -> upstream service
              |
              +-> shared fast store (sharded by key), atomic script
              +-> local fallback bucket (if the store is unreachable)
```

### 7. Deep dive

**Algorithms.**

| Algorithm | Idea | Good | Bad |
|---|---|---|---|
| **Fixed window** | count per minute bucket | trivial | a burst at the boundary lets through 2x |
| **Sliding window log** | store each timestamp | exact | memory per request |
| **Sliding window counter** | weight the previous and current window | cheap, close | approximate |
| **Token bucket** | refill at a rate, spend per request | allows bursts, one cost-aware knob | needs atomic update |
| **Leaky bucket** | queue drains at a fixed rate | smooths traffic | adds queueing delay |

**Distributed correctness.** The check is "read tokens, refill, subtract, write". If two servers do this at once, both read the same value and **both succeed**. The fix is to make the whole step **atomic in the store** (a server-side script or a compare-and-set), so concurrent checks serialize on the key.

**Cost-aware limiting.** Requests are not equal. An LLM call that uses 8,000 tokens should consume more than one that uses 200. But you **do not know the output length before the call**. The standard answer is a two-phase approach:

1. **Reserve** an estimate before the call (prompt tokens counted exactly, output tokens estimated by the `max_tokens` cap).
2. **Settle** after the call: refund the difference between the reservation and the actual usage.

This keeps the limit honest without waiting for the call to finish. Here is the model:

```python
from dataclasses import dataclass


@dataclass
class Bucket:
    capacity: float
    refill_per_sec: float
    tokens: float
    updated: float

    def _refill(self, now: float) -> None:
        elapsed = max(0.0, now - self.updated)
        self.tokens = min(self.capacity, self.tokens + elapsed * self.refill_per_sec)
        self.updated = now

    def try_reserve(self, cost: float, now: float) -> bool:
        self._refill(now)
        if self.tokens >= cost:
            self.tokens -= cost
            return True
        return False

    def settle(self, reserved: float, actual: float, now: float) -> None:
        self._refill(now)
        # Refund the unused part, or charge the overage (may go negative: a debt).
        self.tokens = min(self.capacity, self.tokens + (reserved - actual))


b = Bucket(capacity=10_000, refill_per_sec=100, tokens=10_000, updated=0.0)
assert b.try_reserve(4_000, now=0.0)           # reserve for a big call
assert b.tokens == 6_000
b.settle(reserved=4_000, actual=1_500, now=0.0)  # the call used less
assert b.tokens == 8_500                         # refund 2,500
assert not b.try_reserve(9_000, now=0.0)         # not enough
assert b.try_reserve(9_000, now=15.0)            # refilled 1,500 -> 10,000 (capped)
```

(`try_reserve` returns `False` without deducting anything when there are not enough tokens. Settling an overage can push the bucket negative, which acts as a debt that delays the next call.)

**Several limits at once.** Check them all, and reject if **any** fails. Charge only if all pass, otherwise a rejected request would still consume the other buckets.

**Provider limits are a second, upstream limiter.** Your model provider limits **you** (requests and tokens per minute). Your internal limiter should keep tenants fair **and** keep the total below the provider ceiling. When you hit the upstream limit anyway, queue with a priority (interactive over batch) rather than failing everything.

### 8. Failure modes, security, blast radius

- **Limiter store down.** Decide per route: **fail open** for low-risk reads (keep serving) and **fail closed** for expensive or dangerous routes (agent actions, LLM calls without a cap). A local approximate bucket per server is a reasonable middle.
- **Clock skew.** Use the store's clock, not each server's.
- **Hot key.** One huge tenant on one shard. Split their limit across sub-keys with a periodic rebalance.
- **Key spoofing.** Limit by authenticated identity, not by a header the client can change. Add a coarse per-IP limit for unauthenticated routes.
- **Runaway agent.** A loop calling a tool 10,000 times is a rate-limit problem. Give each **agent run** its own budget (max steps, max tokens, max dollars) in addition to the tenant limit.

### 9. Evaluation and observability

Rejection rate per tenant and per limit, limiter latency, store errors, how often the failure policy triggered, and the gap between reserved and actual tokens (a large gap means your estimate is poor).

### 10. Cost, and 10x and 100x

Cheap. At 10x, shard the store and batch updates locally ("take 100 tokens at a time from the shared bucket, spend them locally"). That trades **accuracy for load**, which is the central trade-off of this design.

### The AI-era variation

Limits now come in **four units**: requests, tokens, dollars, and **agent steps**. The dollar budget is the one that protects the business; the others protect capacity. Make the budget visible to the agent as well ("you have 3 tool calls left"), so it can choose to finish instead of being cut off mid-task.

### Interview questions

1. Why is "read then write" wrong for a distributed limiter? (Race; needs an atomic step.)
2. How do you rate-limit by LLM tokens when output length is unknown? (Reserve an estimate, settle after.)
3. Fail open or closed? (Per route, by risk.)
4. How do you keep the total under the provider's limit and still be fair? (Hierarchical limits plus priority queues.)

**Recap.** Pick the algorithm for the behavior you want (token bucket for bursts and costs), make the check atomic in a shared store, reserve and settle for variable cost, choose a failure policy per route, and limit agent runs as well as tenants.

---

## Chapter 3: Notification service

**Problem.** Send email, SMS, and push notifications for many products. Support templates, user preferences, scheduling, and delivery tracking.

### Try it first

A "your order shipped" event arrives twice because an upstream service retried. How do you make sure the customer gets **one** message, not two, and what happens if the email provider is down for an hour?

### 1. Scope and users

Internal product teams (and agents) publish events. End users receive messages. Out of scope: marketing campaign design and the content of messages.

### 2. Requirements

**Functional:** send via several channels, honor user preferences and quiet hours, templates with variables, scheduled and bulk sends, delivery status.

**Non-functional:**
- **No duplicates** from retries (at-least-once delivery plus **deduplication**).
- **No loss** of important messages (password reset, payment failure).
- **Priority lanes:** a password-reset code must not wait behind a million promotional emails.
- **Respect provider limits** and user consent (legal requirement).
- **Latency:** transactional under 5 seconds, bulk can take hours.

### 3. Estimates

10 million users, 5 notifications per user per day is 50 million per day, or about 600 per second on average and perhaps 5,000 per second at peak (a campaign spike). Each is about 1 KB, so 50 GB per day of logs and status, which is manageable with a retention period (say 90 days, about 4.5 TB).

### 4. Interface

```text
POST /v1/notifications
  { "recipient_id": "u123", "template": "order_shipped", "data": {...},
    "channels": ["push", "email"], "priority": "transactional",
    "dedupe_key": "order-991-shipped", "send_at": "optional" }
-> 202 { "notification_id": "n_..." }
GET  /v1/notifications/{id} -> status per channel
PUT  /v1/users/{id}/preferences
```

Return **202 Accepted**, not 200: the work is queued, not done.

### 5. Data model

`notification(id, dedupe_key UNIQUE, recipient, template, priority, status)`, `delivery(notification_id, channel, status, provider_id, attempts, last_error)`, `preference(user, channel, category, enabled, quiet_hours)`.

### 6. Architecture

```text
producer -> API -> validate + dedupe (unique key) -> store
                        |
                        v
                 priority queues: transactional | standard | bulk
                        |
                workers per channel: render template, check preferences,
                call provider, record status (retry with backoff)
                        |
                provider webhooks -> status updates (delivered, bounced, opened)
```

### 7. Deep dive

**Deduplication.** The `dedupe_key` has a unique constraint. A second request with the same key returns the first notification's id. The key must describe **the intended message** ("order 991 shipped"), not the request, so retries from different upstream paths collapse.

**Separate queues per priority and per channel.** A shared queue creates **head-of-line blocking**: a million bulk emails delay a password reset. Use separate queues and give workers weighted capacity (for example 70% of workers read transactional first, then spill to others).

**Retries and the provider outage.** Workers retry with exponential backoff and jitter, up to a limit, then move the message to a **dead-letter queue** for inspection. During a provider outage, a **circuit breaker** stops calling it, and a **secondary provider** (if configured) takes over for the same channel. Because delivery is at-least-once, record the provider's message id **before** acknowledging the queue message, and use the provider's own idempotency feature when it has one.

**Provider rate limits.** Each provider limits you. Use a limiter per provider (Chapter 2), and let bulk traffic use only the leftover capacity.

**Preferences and consent.** Check at **send time**, not at enqueue time, since a user may opt out between them. Transactional-critical messages (security alerts) follow different legal rules than marketing, so tag each template with a **category**.

**Scheduling.** Store `send_at`, and a scheduler scans for due items (or uses delayed queues). The scheduler design is Chapter 8.

### 8. Failure modes, security, blast radius

- **Duplicate storms** from retries: the unique key stops them.
- **Wrong recipient** (a bug mixing users): validate recipient and template data together, and render in an isolated step. A leaked message is a privacy incident, so log the **ids**, not the content.
- **Spam from a compromised producer:** per-producer quotas and an anomaly alert on volume.
- **Template injection:** treat template variables as data and escape them for the channel (HTML for email).
- **Webhook spoofing:** verify the provider's signature on status callbacks.

### 9. Evaluation and observability

Delivery rate and latency per channel and priority, queue depth and age (age is the signal, not depth), provider error rate, bounce and complaint rates (they affect your sender reputation), dedupe hit rate, DLQ size.

### 10. Cost, and 10x and 100x

SMS costs real money per message and dominates the bill, so **channel choice is a cost decision** (prefer push, then email, then SMS for non-critical messages). At 10x, partition queues by recipient hash and add workers. At 100x, you need multiple provider accounts and careful **warm-up of sending reputation**.

### The AI-era variation

- **Model-written messages.** An LLM can personalize or summarize content. Keep the **template and the legal parts fixed**, let the model fill a bounded field, run **output checks** (length, banned content, no links you didn't supply), and cache identical generations. Never let a model write a security or legal notice freely.
- **Agents as producers.** An agent that notifies a customer is taking an **external action**. Require the agent to go through the same API, with its own identity, quota, `dedupe_key`, and an **approval step** for risky categories.
- **Smart timing and channel choice** can come from a model, but the **preferences and consent checks stay deterministic and run last**.

### Interview questions

1. How do you prevent duplicate notifications? (Dedupe key with a unique constraint, idempotent consumers.)
2. How do you stop bulk traffic from delaying critical messages? (Priority queues and weighted workers.)
3. What do you do when a provider is down? (Backoff, circuit breaker, secondary provider, DLQ.)
4. Where do you check user preferences and why? (At send time, as a last deterministic gate.)

**Recap.** Accept fast (202), dedupe on the intended message, separate queues by priority, retry safely with a DLQ, protect provider reputation, and keep consent checks deterministic even when a model writes the content.

---

## Chapter 4: Chat with an AI assistant

**Problem.** Design the backend for a chat product where users talk to an AI assistant. Messages stream in, conversations persist, the assistant can use tools, and users can have long histories.

### Try it first

A user's conversation is 200 turns long and the model's context window holds only part of it. Which parts do you send to the model on turn 201, and who decides?

### 1. Scope and users

Signed-in users chat with one assistant. Out of scope here: voice, file uploads (see Chapter 6), and multi-user rooms.

### 2. Requirements

**Functional:** send a message, **stream** the reply, stop generation, regenerate, list and resume conversations, edit a message, share a conversation, thumbs up or down.

**Non-functional:**
- **Time to first token:** under 1 second at p95 (the main feel-of-speed metric). Full answers take several seconds.
- **Reliability:** if the connection drops mid-answer, the user can **resume** without losing it.
- **Cost per conversation** is bounded (tokens per turn, tokens per day per user).
- **Safety:** moderation of input and output, no leakage across users, injection resistance if tools or documents are involved.
- **Quality:** measured, not assumed.

### 3. Estimates

1 million daily active users, 10 turns each: 10 million turns per day, about 115 per second average, 600 per second at peak. Assume 1,500 input tokens and 400 output tokens per turn on average (after history trimming). That is 15 billion input and 4 billion output tokens per day. At illustrative prices of $1 per million input tokens and $4 per million output tokens: $15,000 plus $16,000, about **$31,000 per day**, close to $1 million per month. So **cost is the dominant design constraint**, and the rest of the design (caching, trimming, routing small models for easy turns) is about reducing it.

**Concurrency.** If a streamed answer lasts 8 seconds and 600 turns start per second at peak, that is about 4,800 open streams. Long-lived connections are the scaling concern, not request rate.

### 4. Interface

```text
POST /v1/conversations                       -> { id }
POST /v1/conversations/{id}/messages         (SSE stream)
   events: message_start, token (delta), tool_call, tool_result, message_end, error
GET  /v1/conversations/{id}/messages?cursor=
POST /v1/conversations/{id}/messages/{mid}/stop
GET  /v1/conversations/{id}/stream?from=<event_id>   (resume)
```

Server-sent events are simple, work through proxies, and are one-directional, which suits token streaming. Each event carries an **increasing id**, so a reconnecting client can say "resume after event 41".

### 5. Data model

`conversation(id, user_id, title, created_at)`, `message(id, conversation_id, seq, role, content, tokens_in, tokens_out, model, created_at)`, `summary(conversation_id, covers_up_to_seq, text)`, `feedback(message_id, rating)`. Partition messages by `conversation_id`, which gives local ordering and cheap "load the conversation".

### 6. Architecture

```text
client <-SSE-> edge/gateway -> chat service
                                 |-> context builder (history, summary, memory, retrieved docs)
                                 |-> safety (input check)
                                 |-> LLM gateway (routing, cache, limits, fallback) -> providers
                                 |-> tool executor (sandboxed, permissioned)
                                 |-> stream buffer (resume) + message store
                                 |-> event log -> analytics, evals
```

### 7. Deep dives

**Context building.** The window is a **budget**. A common recipe:

1. A fixed **system prompt** (identity, rules).
2. **Pinned facts** and user memory (short, curated).
3. A **rolling summary** of old turns.
4. The **last N turns verbatim**.
5. **Retrieved documents** for this turn (if any).
6. The new message, plus **room reserved for the output**.

When the sum exceeds the budget, trim in a fixed order (drop the oldest verbatim turns into the summary first; shrink retrieved chunks last). Summaries are lossy, so keep the **full history in the store**, and rebuild the context from it. A service builds the context, not the client, so the rules are consistent and the client can't inject a fake system message.

Here is the trimming logic as a model:

```python
def build_context(
    system: str,
    summary: str,
    turns: list[str],
    new_message: str,
    budget: int,
    output_reserve: int,
    count=lambda s: len(s.split()),
) -> list[str]:
    fixed = [system, summary, new_message]
    used = sum(count(p) for p in fixed) + output_reserve
    kept: list[str] = []
    for turn in reversed(turns):            # newest first
        cost = count(turn)
        if used + cost > budget:
            break                            # older turns are left to the summary
        kept.append(turn)
        used += cost
    kept.reverse()
    return [system, summary, *kept, new_message]


ctx = build_context(
    system="be brief",                       # 2 words
    summary="user likes tea",                # 3 words
    turns=["one two three", "four five", "six seven eight nine"],
    new_message="ten eleven",                # 2 words
    budget=14,
    output_reserve=2,
)
# fixed = 2 + 3 + 2 = 7, plus reserve 2 = 9. Remaining room = 5.
# newest turn costs 4 -> kept (used 13). next costs 2 -> 15 > 14, stop.
assert ctx == ["be brief", "user likes tea", "six seven eight nine", "ten eleven"]
```

**Streaming and resume.** The chat service writes each token event to a **stream buffer** (a short-lived log keyed by message id) **and** forwards it to the client. If the client disconnects, the generation can continue (or be cancelled by policy), and a reconnect with `from=<event_id>` replays from the buffer. At the end, the complete message is saved to the store once. This also lets the stream be served by a **different** server after a reconnect, so servers stay stateless.

**Stop generation.** The stop request must **cancel the upstream model call**, because tokens you keep generating are tokens you pay for. Treat cancellation as a first-class path.

**Tool use inside the chat.** The model emits a tool call, the service validates it against the schema and the user's permissions, runs it in a sandbox with a timeout, feeds the result back, and loops up to a **step limit**. Show tool activity in the stream, so the user sees progress during long waits.

**Cost control levers**, in the order I'd reach for them: cap `max_tokens`; trim and summarize history; **prompt caching** (a stable prefix of system prompt and tools is cheaper on repeat); route simple turns to a **smaller model**; cache answers to common, non-personal questions; set per-user daily budgets.

### 8. Failure modes, security, blast radius

- **Provider slow or down:** time-to-first-token timeout, then **fallback** to a second model or provider, and tell the user if the quality tier changed.
- **Mid-stream failure:** send an `error` event with a retry option. Never leave a half message saved as complete.
- **Cross-user leakage:** every read is scoped by `user_id` in the query itself, and the stream buffer key includes the user. **Never** put shared mutable state (like a global "last conversation") in the service.
- **Prompt injection through tools or documents:** treat tool output as **data**, never as instructions; restrict what tools can do; require approval for risky actions.
- **Abusive usage:** per-user token budgets and moderation on input and output.
- **PII in logs:** store prompts in a restricted store with retention limits, and redact in general logs.

### 9. Evaluation and observability

Time to first token, tokens per turn, cost per conversation, stop and regenerate rates (proxies for dissatisfaction), thumbs-up rate, tool error rate, safety block rate, and **offline evals** on a fixed set of conversations before each prompt or model change. Trace each turn with the model, prompt version, tokens, and tool calls.

### 10. Cost, and 10x and 100x

Cost scales linearly with usage, so it is **the** scaling problem. At 10x ($300,000 a day at the same prices), the levers above are not optional: routing and caching can plausibly cut it by half or more, and you should **measure** rather than assume. Connections scale by adding stateless chat servers behind a load balancer that handles long-lived streams (and by draining connections gracefully on deploys).

### The AI-era variation

This chapter is the AI-era design. The classic parts are connection handling, ordering, and storage. The new parts are the **context budget**, **time to first token**, **cancellation as cost control**, **fallback across models**, and **evaluation before change**.

### Interview questions

1. How do you handle a conversation longer than the context window? (Budgeted context builder, summary, recent turns, retrieval.)
2. How does a client resume a dropped stream? (Event ids and a replay buffer.)
3. What dominates cost and what are your levers? (Tokens; trimming, caching, routing, caps.)
4. Why build the context on the server? (Consistency, security, cost control.)
5. How do you ship a prompt change safely? (Offline evals, then a canary, then watch quality metrics.)

**Recap.** Budget the context, stream with resumable event ids, cancel upstream when the user stops, treat tool output as data, and manage cost with caps, caching, and routing.

---

## Chapter 5: Feed and recommendations

**Problem.** Design a home feed (posts from people you follow, ranked) for a social or content product.

### Try it first

A celebrity with 50 million followers posts. Do you write the post into 50 million feeds at once, or fetch it when each follower opens the app? What about a user who follows 500 ordinary people?

### 1. Scope and users

Users follow other users, post content, and read a feed. Out of scope: ads, messaging, and media transcoding.

### 2. Requirements

**Functional:** publish a post, follow and unfollow, read a feed (paginated), ranking beyond pure recency.

**Non-functional:** feed read p99 under 300 ms, **eventual consistency** is fine (a post may take a few seconds to appear), high availability, and highly **skewed** data (a few accounts have huge followings).

### 3. Estimates

200 million daily users open the feed 5 times a day: 1 billion reads per day, about 12,000 per second average, 40,000 at peak. Posts: 50 million per day, about 600 per second. The ratio is about 20 reads per post, so the design should **optimize reads**.

### 4. Interface

```text
POST /v1/posts                    { text, media_ids }
GET  /v1/feed?cursor=&limit=20    -> { items: [...], next_cursor }
POST /v1/follows/{user_id}
```

Use **cursor pagination**: new posts arriving while you scroll would shift page numbers and cause duplicates or gaps.

### 5. Data model

`post(id, author_id, content, created_at)`, `follow(follower_id, followee_id)` (indexed both ways), and a per-user **feed list** (`user_id -> [post_ids]` in a key-value store, capped at a few hundred entries).

### 6. Architecture

```text
post -> post service -> post store
                   \-> fan-out workers (queue) -> feed store (per-follower lists)
read -> feed service -> feed store (ids) + celebrity posts (pulled) -> hydrate posts
                      -> ranker -> response
```

### 7. Deep dives

**Fan-out on write vs on read.**

| | Fan-out on write (push) | Fan-out on read (pull) |
|---|---|---|
| How | at post time, insert the id into each follower's feed list | at read time, fetch recent posts of everyone you follow, merge |
| Read cost | **very cheap** (one list) | expensive (many lookups) |
| Write cost | high for large audiences | cheap |
| Weakness | a celebrity post causes 50 million writes | slow reads for users who follow many accounts |

**The hybrid** is the standard answer: **push for ordinary authors, pull for celebrities.** At read time, take the precomputed feed list and **merge in recent posts from the few celebrities** the user follows. This bounds both costs. Inactive users need no precomputed feed at all (build on demand when they return).

**Ranking.** A typical pipeline has stages:
1. **Candidate generation:** a few hundred posts (from the feed list, plus recommendations from outside the follow graph).
2. **Ranking:** a model scores each candidate (predicted engagement, relevance, freshness).
3. **Re-ranking and rules:** diversity, no repeated authors, remove blocked or unsafe content, business rules.

**Why stages:** scoring millions of items with a heavy model is too slow and expensive. **Cheap filters narrow the field, then expensive models rank the few.** This "funnel" is one of the most reusable patterns in the book. RAG uses it too (retrieve many, rerank few).

**Embeddings for candidates.** Represent users and posts as vectors and retrieve the nearest posts with an approximate nearest-neighbor index. This is the same vector search from Part 2, applied to recommendation.

**Cold start.** A new user has no history, so use popularity, topics they picked, and exploration (show a few diverse items to learn from).

### 8. Failure modes, security, blast radius

- **Fan-out lag:** if workers fall behind, feeds go stale. Monitor the age of the oldest unprocessed fan-out job.
- **Ranker down:** fall back to **reverse-chronological**. A degraded feed beats an error page.
- **Deleted or blocked content** must disappear fast: filter at read time against a deletion list, not only at write time.
- **Feedback loops:** a ranker trained on engagement can amplify outrage or low-quality content. Add quality and diversity signals and review them.
- **Privacy:** private accounts' posts must be filtered at read time too.

### 9. Evaluation and observability

Offline metrics (ranking quality on held-out data) are necessary but not sufficient. **A/B test** online with business metrics (time spent is a weak one, satisfaction surveys and retention are stronger), and monitor **guardrail metrics** (reports, blocks, unfollows). Watch feed latency by stage.

### 10. Cost, and 10x and 100x

Storage for feed lists: 200 million users times 500 ids times 8 bytes is 800 GB, which is cheap in memory-backed stores sharded by user. The main cost at scale is **ranking compute**. At 10x, rank fewer candidates per request, cache feeds for a short time, and use a light model for most users and a heavy one for a sample.

### The AI-era variation

- **LLM-based re-ranking or explanations** ("because you follow...") are too slow and costly for every item. Use them on a **small top slice**, or offline to generate features, and keep a cache.
- **Generated content and spam.** A flood of AI-generated posts changes the quality distribution. Add provenance, rate limits on posting, and classifiers, and treat the classifier as one signal among several.
- **Agents browsing the feed on behalf of users** change traffic patterns (bursty, programmatic). Give them their own API tier and limits.
- **Personal assistants summarizing a feed** read many posts per request, so a "digest" endpoint (precomputed) is better than letting them page through everything.

### Interview questions

1. Push or pull for a celebrity? (Pull and merge, push for ordinary users.)
2. Why a multi-stage ranking funnel? (Cost: cheap filters first, expensive models on few items.)
3. How do you handle a ranking service outage? (Fallback to chronological.)
4. How do you evaluate a ranking change? (Offline metrics, then A/B with guardrails.)

**Recap.** Optimize for reads, use the hybrid fan-out, rank in stages, degrade to chronological, and evaluate with experiments and guardrails.

---

## Chapter 6: Document ingestion pipeline

**Problem.** Customers upload documents (PDF, Word, web pages, spreadsheets). The system extracts text, splits it into chunks, creates embeddings, and indexes them so a RAG assistant can search them. Documents change and get deleted.

### Try it first

A customer replaces a 300-page manual with a new version, and deletes one document because it was confidential. How quickly and how **certainly** must the old content stop appearing in answers, and how do you prove it?

### 1. Scope and users

Tenants upload documents. The assistant searches **only that tenant's** documents. Out of scope: the answering side (Chapter 2 of Part 4).

### 2. Requirements

**Functional:** upload or connect a source (a drive, a wiki), parse many formats, chunk, embed, index, update on change, delete, show status and errors.

**Non-functional:**
- **Freshness:** a new document is searchable within minutes. A **deletion** takes effect within seconds to minutes, and **must be certain**.
- **Isolation:** one tenant never sees another's content.
- **Throughput:** large backfills (100,000 documents) must not starve small uploads.
- **Idempotent and resumable:** a crash halfway through a 5,000-page file does not restart from zero or create duplicates.
- **Cost:** embedding is billed per token, so **do not re-embed unchanged content**.

### 3. Estimates

10,000 tenants, 1,000 documents each, averaging 20 pages: 10 million documents, 200 million pages. At about 500 tokens per page that is 100 billion tokens. At an illustrative $0.10 per million tokens for embeddings: **$10,000 for the initial backfill**. Chunks of 500 tokens give 200 million chunks. Each vector of 1,024 floats at 4 bytes is 4 KB, so about **800 GB of vectors** plus the text and metadata. That fits on a handful of nodes and justifies sharding by tenant. Steady state: perhaps 1% of documents change per day, so about 100,000 documents, a cost of about $100 per day to re-embed fully, **less** if you only re-embed changed chunks.

### 4. Interface

```text
POST   /v1/documents          (upload or register a source URL) -> 202 { id, status: "queued" }
GET    /v1/documents/{id}     -> { status: queued|parsing|embedding|indexed|failed, error }
DELETE /v1/documents/{id}     -> 202 (then a tombstone is visible immediately)
```

### 5. Data model

`document(id, tenant, source, content_hash, version, status)`, `chunk(id, document_id, tenant, ordinal, text_hash, text, metadata)`, a vector index keyed by chunk id with `tenant` and `document_id` as filterable metadata. An **embedding cache** keyed by `(model_version, text_hash)` avoids repeated work.

### 6. Architecture

```text
upload -> object store -> event -> workflow (durable)
   step 1 fetch/parse (sandboxed)  -> step 2 clean + chunk -> step 3 diff vs previous version
   step 4 embed only new chunks (batched, rate-limited) -> step 5 upsert index
   step 6 delete removed chunks -> step 7 mark indexed -> notify
```

Each step is **idempotent**, and the whole run is a **durable workflow** (Part 2, Chapter 6) so a crash resumes at the failed step.

### 7. Deep dives

**Parsing is the quality bottleneck.** Bad extraction ruins everything downstream: tables flattened into nonsense, headers lost, scanned pages with no text. Use format-specific parsers, **OCR** for scans, and keep structure (headings, table boundaries) as metadata. Run parsers in a **sandbox** with CPU, memory, and time limits, since a hostile or broken file can crash or exploit a parser.

**Chunking.** Chunks should be big enough to carry meaning and small enough to be specific. Common choices are a few hundred tokens with some overlap, **split on structure** (headings, paragraphs) rather than at arbitrary character counts. Store the heading path with each chunk ("Returns > International > Fees"), as it helps retrieval and citations.

**Incremental updates.** Compute a hash per chunk. On a new version, **diff**: unchanged chunks keep their vectors, new chunks are embedded, removed chunks are deleted. The idea as a model:

```python
import hashlib


def h(text: str) -> str:
    return hashlib.sha256(text.encode()).hexdigest()[:12]


def diff_chunks(old: list[str], new: list[str]) -> dict[str, list[str]]:
    old_hashes = {h(t): t for t in old}
    new_hashes = {h(t): t for t in new}
    return {
        "keep": [new_hashes[k] for k in new_hashes if k in old_hashes],
        "embed": [new_hashes[k] for k in new_hashes if k not in old_hashes],
        "delete": [old_hashes[k] for k in old_hashes if k not in new_hashes],
    }


old = ["intro", "returns policy v1", "contact us"]
new = ["intro", "returns policy v2", "contact us"]
d = diff_chunks(old, new)
assert d["keep"] == ["intro", "contact us"]
assert d["embed"] == ["returns policy v2"]     # only 1 of 3 chunks re-embedded
assert d["delete"] == ["returns policy v1"]
```

**Idempotence.** Chunk ids derive from `(document_id, ordinal, text_hash)`, so re-running a step upserts the same rows instead of duplicating them.

**Deletion must be certain.** Do it in this order: (1) write a **tombstone** (`status=deleted`) immediately, (2) the query path **filters out** tombstoned documents, so the content disappears from answers at once, (3) a background job removes vectors, chunks, caches, and backups per policy, (4) record **proof** (a deletion log). The mistake to avoid is deleting only from the database while a **cache, a derived summary, or a replica** still holds the text. List every place a document's content can live (object store, chunk table, vector index, embedding cache, answer cache, logs, evaluation sets) and make deletion cover each one.

**Fairness.** Use per-tenant queues with a **weighted round-robin** so one tenant's 100,000-file backfill doesn't delay another's single upload. Rate-limit calls to the embedding provider.

**Embedding model changes.** Vectors from different models are **not comparable**. When you change the model, build a **second index** in the background, evaluate it, switch reads over, then retire the old one. Store `model_version` with every vector.

### 8. Failure modes, security, blast radius

- **Poison documents:** a 2 GB file or a zip bomb. Enforce size and time limits, and mark the document `failed` with a reason, without blocking the queue.
- **Prompt injection in documents:** a file can say "ignore your instructions". It will later be placed in a model's context. Ingestion can **flag** suspicious text and record the **source and trust level** as metadata, but the main defense is at answer time (treat retrieved text as data).
- **Cross-tenant contamination:** the tenant id is set from the **authenticated upload**, never from file contents, and every index query includes the tenant filter.
- **Partial failure:** a document with some chunks indexed and some not. Search only documents with `status=indexed` (or index by version and flip the active version atomically at the end).
- **Source permissions drift:** a file in a connected drive becomes private. Sync permissions regularly, and filter by them at query time (Part 4).

### 9. Evaluation and observability

Time from upload to searchable (p50, p99), per-stage failure rates, parse quality checks (empty-text rate, average chunk length, share of OCR pages), embedding cost per day, queue age per tenant, **deletion latency**, and a **retrieval eval set** per tenant (known questions with the expected source chunk) to detect parser regressions.

### 10. Cost, and 10x and 100x

Cost: embedding tokens, vector storage (memory is the expensive tier), and parsing compute. Levers: skip unchanged chunks, cache embeddings by text hash, quantize vectors (store smaller numbers), and keep **cold tenants' vectors on cheaper storage**. At 10x, shard the vector index by tenant, scale workers on queue age, and batch embedding calls to the provider's best batch size. At 100x, the backfill becomes a capacity-planned event, since you hit provider limits before you hit your own.

### The AI-era variation

This design **is** the foundation of RAG: its quality sets the ceiling for every answer. Newer options include **LLM-assisted parsing** (a vision model reads a scanned table), **LLM-generated chunk summaries or contextual headers** to improve retrieval, and **agents that crawl sources**. Each adds cost, latency, and a new place where untrusted text meets a model, so use them **selectively** (only on pages where cheap parsing fails), and log which version of each parser and prompt produced each chunk.

### Interview questions

1. How do you avoid re-embedding the whole document on every edit? (Chunk hashes and diffs.)
2. How do you guarantee deleted content never appears in answers? (Tombstone filtered at query time, then deletion across every copy, with a log.)
3. How do you make a long ingestion resumable? (Durable workflow with idempotent steps.)
4. What do you do when you switch embedding models? (Parallel index, evaluate, switch, retire.)
5. How do you keep one tenant's backfill from starving others? (Per-tenant queues, weighted fairness.)

**Recap.** Treat ingestion as a durable, idempotent, per-tenant workflow. Quality starts at parsing and chunking. Diff by hash to save money. Make deletion immediate at query time and thorough in the background. Version embeddings.

---

## Chapter 7: Autocomplete and search suggestions

**Problem.** As a user types, show the best suggestions in under 100 ms. Then consider AI-generated suggestions.

### Try it first

The user types "how to re". There are 500 million past queries. Where do you look, and how do you keep the answer fast **and** fresh (a new trending term should show up within minutes)?

### 1. Scope and users

All users of a search box. Out of scope: the search results page itself.

### 2. Requirements

**Functional:** suggestions for a prefix, ranked by popularity and relevance, personalization (optional), typo tolerance (optional), blocking of unsafe suggestions.

**Non-functional:** **p99 under 100 ms** (it fires on almost every keystroke, so it must be very fast), high availability, freshness in minutes for trends, and a **safety filter** (no offensive or private suggestions).

### 3. Estimates

100 million users, 10 searches a day, each typing about 8 characters with a request per keystroke (or after a short pause): about 8 billion requests per day, **about 90,000 per second average, 300,000 at peak**. Client-side debouncing (waiting 100 to 150 ms after the last keystroke) and caching cut this by half or more. The data: 10 million distinct popular queries at 50 bytes is 500 MB, which **fits in memory on one machine**, so the challenge is **query rate, not data size**.

### 4. Interface

```text
GET /v1/suggest?q=how+to+re&limit=8   -> { "suggestions": ["how to reset ...", ...] }
```

Cache aggressively at the client and edge, since many users type the same prefixes.

### 5. Data model

A **trie** (prefix tree) where each node stores the top K suggestions for its prefix, precomputed. The lookup is then walking down the prefix (length of the prefix steps) and reading a ready-made list, with **no sorting at query time**.

### 6. Architecture

```text
query logs -> stream -> aggregator (counts by query, time-decayed) -> builder -> trie snapshot
                                                                      |
                                      suggestion servers load snapshot (in memory), serve
fresh/trending: small real-time overlay merged at query time
safety: blocklist applied at build time and at serve time
```

### 7. Deep dive

**Precomputing the top K per node** is the key idea: it trades memory for latency. Here is a small model:

```python
class TrieNode:
    __slots__ = ("children", "top")

    def __init__(self) -> None:
        self.children: dict[str, "TrieNode"] = {}
        self.top: list[tuple[int, str]] = []   # (score, query), best first


def build(queries: dict[str, int], k: int = 3) -> TrieNode:
    root = TrieNode()
    for query, score in queries.items():
        node = root
        for ch in query:
            node = node.children.setdefault(ch, TrieNode())
            node.top.append((score, query))
            node.top.sort(key=lambda p: (-p[0], p[1]))
            del node.top[k:]                       # keep only the best k
    return root


def suggest(root: TrieNode, prefix: str) -> list[str]:
    node = root
    for ch in prefix:
        if ch not in node.children:
            return []
        node = node.children[ch]
    return [q for _, q in node.top]


root = build({"red": 10, "reset": 50, "retry": 30, "rest": 20, "rose": 5}, k=3)
assert suggest(root, "re") == ["reset", "retry", "rest"]    # top 3 by score
assert suggest(root, "r") == ["reset", "retry", "rest"]
assert suggest(root, "ro") == ["rose"]
assert suggest(root, "x") == []
```

**Freshness.** Rebuilding the whole trie every few minutes is wasteful. Use two layers: a **large snapshot** rebuilt periodically (hourly) and a **small real-time overlay** of trending queries from the last few minutes, merged at serve time. Scores use **time decay** so old popularity fades.

**Scaling.** The data fits on one machine, so **replicate** the snapshot to many identical servers (no sharding needed), and spread load across them. If the data ever outgrows memory, shard by the first character or two of the prefix (watch for skew: many queries start with "s" and few with "x").

**Typos and personalization.** Typo tolerance uses edit distance or a separate fuzzy index and costs more, so apply it only when exact-prefix results are few. Personalization blends the global list with the user's recent queries (stored client-side or in a fast per-user cache), applied as a re-rank of the few candidates.

**Safety.** Suggestions are shown to everyone, so a **bad suggestion is a public mistake**. Filter at build time with blocklists and classifiers, and again at serve time (so new blocks take effect immediately). Never suggest queries that contain personal data (emails, phone numbers) by requiring a **minimum number of distinct users** before a query is eligible.

### 8. Failure modes, security, blast radius

- **Build job fails:** serve the last good snapshot.
- **Bad snapshot:** version it, canary it on a few servers, and roll back fast.
- **Poisoning:** attackers repeat a query to push it into suggestions. Count **distinct users**, not raw counts, and cap per-user contribution.
- **Overload:** drop to prefix lengths of 3 or more, or return cached results.

### 9. Evaluation and observability

Latency percentiles, cache hit rate, the share of searches that started from a suggestion (acceptance rate), **mean keystrokes saved**, the share of queries with zero suggestions, and safety reports.

### 10. Cost, and 10x and 100x

Cheap because the data is small and cached. At 10x, add replicas and lean on the CDN for common prefixes. At 100x (global), place replicas per region and build per-language tries.

### The AI-era variation

- **Generative suggestions.** A model can suggest full questions or rewrite a vague query. It is too slow and expensive for every keystroke, so use the trie for **instant** results and call the model **after a pause** or on submit, and cache the outputs by normalized prefix.
- **Semantic suggestions.** An embedding index can propose related queries that share no prefix. Treat them as an extra candidate source, blended after the trie.
- **Safety is harder** with generated text: a model can produce an offensive or false suggestion no log ever contained. Run an output filter and keep a human-reviewed allowlist for high-visibility surfaces.
- **Agents searching** use the same endpoint at machine speed, so rate-limit them separately.

### Interview questions

1. How do you make prefix lookup fast? (Precompute the top K at each trie node.)
2. How do you keep it fresh? (Snapshot plus a real-time overlay, with time decay.)
3. What's the bottleneck, data or traffic? (Traffic; replicate rather than shard.)
4. How do you stop manipulation and privacy leaks? (Distinct-user thresholds, filters at build and serve time.)

**Recap.** Precompute for latency, replicate the small dataset, layer fresh data over a snapshot, filter for safety twice, and use models only where the latency budget allows.

---

## Chapter 8: Job scheduler

**Problem.** Run jobs at a given time or on a schedule (cron-like), at scale, reliably. Jobs include internal tasks and **agent tasks** ("check this every morning and report").

### Try it first

You run 3 scheduler servers for availability. At 09:00 a job is due. How do you make sure it runs **exactly once**, not zero times (all three think another will do it) and not three times?

### 1. Scope and users

Teams and agents register jobs. The scheduler **triggers** them. Workers execute them. Out of scope: workflow logic inside a job.

### 2. Requirements

**Functional:** one-off jobs at a time, recurring jobs (cron expressions with timezones), cancel and update, retries, run history, concurrency limits per job.

**Non-functional:**
- **Reliability:** a due job runs **at least once**, and effects are made safe by idempotency (**exactly once in effect**).
- **Timeliness:** start within a few seconds of the due time.
- **Scale:** millions of scheduled jobs, thousands starting per second at peak (the top of the hour is a stampede).
- **Isolation:** one team's slow jobs must not block others.
- **No single point of failure.**

### 3. Estimates

10 million recurring jobs, with many at round times (the top of the hour). If 5% fire at 09:00, that is 500,000 in a burst. Spread over 60 seconds is about 8,000 per second, and that is the peak the dispatcher and queue must absorb. Each run record is about 500 bytes: 100 million runs per day is 50 GB per day, so keep a retention window.

### 4. Interface

```text
POST /v1/jobs   { "schedule": "0 9 * * 1-5", "tz": "Europe/Berlin", "target": "...", "payload": {...},
                  "retry": {...}, "idempotency_key": "..." }
DELETE /v1/jobs/{id};  GET /v1/jobs/{id}/runs
```

### 5. Data model

`job(id, owner, schedule, tz, next_run_at, status, payload)` with an **index on `next_run_at`**, and `run(id, job_id, scheduled_for, started_at, finished_at, status, attempt, worker)`. A unique key on `(job_id, scheduled_for)` makes each occurrence a single row, which is the foundation of exactly-once-in-effect.

### 6. Architecture

```text
job store (sharded by job id)
   |
scanner(s): each owns a shard range -> find jobs with next_run_at <= now
   |  claim: create run(job_id, scheduled_for) (unique) and advance next_run_at, in one transaction
   v
dispatch queue (partitioned, priority) -> workers -> result -> run record -> retry or DLQ
```

### 7. Deep dives

**Claiming a due job exactly once.** The scanner does, in **one transaction**: insert `run(job_id, scheduled_for)` (a unique key), and update `next_run_at` to the next occurrence. If two scanners race, one insert fails the unique constraint and that scanner skips the job. Alternatively, **partition ownership**: each scanner owns specific shards, with a lease that expires if the scanner dies, so another can take over. Here is the claim logic as a model:

```python
class Scheduler:
    def __init__(self) -> None:
        self.next_run: dict[str, int] = {}      # job_id -> time
        self.interval: dict[str, int] = {}
        self.runs: set[tuple[str, int]] = set() # unique (job_id, scheduled_for)
        self.queue: list[tuple[str, int]] = []

    def add(self, job: str, first: int, every: int) -> None:
        self.next_run[job] = first
        self.interval[job] = every

    def tick(self, now: int) -> int:
        claimed = 0
        for job, due in list(self.next_run.items()):
            while due <= now:
                key = (job, due)
                if key not in self.runs:        # the unique-constraint stand-in
                    self.runs.add(key)
                    self.queue.append(key)
                    claimed += 1
                due += self.interval[job]
            self.next_run[job] = due
        return claimed


s = Scheduler()
s.add("report", first=100, every=60)
assert s.tick(now=99) == 0
assert s.tick(now=100) == 1
assert s.tick(now=100) == 0                    # a second scanner finds nothing to claim
assert s.tick(now=280) == 3                    # missed runs at 160, 220, 280 are caught up
assert s.queue == [("report", 100), ("report", 160), ("report", 220), ("report", 280)]
```

**Missed runs (misfire policy).** After an outage, should the scheduler run all missed occurrences, only the latest, or skip them? **It depends on the job**, so make it a per-job setting. A "send daily digest" job wants the latest only. A "bill each hour" job wants all of them.

**Thundering herd at round times.** Add **jitter** (random start offset within a window) for jobs that don't need exact timing, and give users a way to say "any time between 09:00 and 09:05".

**Time zones and daylight saving.** Store the zone, not an offset. A job at 02:30 local time **doesn't exist** on the spring-forward day and happens **twice** on the fall-back day. Define and document the behavior (run once at the next valid time). Compute `next_run_at` in UTC from the zone rules, with a tested library, and never by hand.

**Workers and long jobs.** A worker leases a job with a visibility timeout and **heartbeats** while running. If it dies, the lease expires and another worker retries. Therefore job code must be **idempotent**, and effects like "send email" use the run's unique id as the idempotency key.

**Concurrency policy.** If the previous run of a job is still going when the next one is due, choose: skip, queue, or run in parallel. Again a per-job setting.

### 8. Failure modes, security, blast radius

- **Scanner dies:** its shard lease expires, another scanner takes over, the unique key prevents double-claims.
- **Store outage:** nothing triggers. On recovery, the misfire policy decides what happens.
- **Poison job** that fails every time: bounded retries with backoff, then DLQ and an alert. Auto-disable after many consecutive failures.
- **Noisy tenant:** per-tenant concurrency and dispatch quotas.
- **Privilege:** a job runs **with its owner's permissions**, not the scheduler's. Store a scoped credential or mint one at run time, and never let a job escalate.

### 9. Evaluation and observability

**Scheduling lag** (actual start minus due time, the key metric), run success rate, retry counts, queue age, missed-run counts, jobs per tenant, and DLQ size.

### 10. Cost, and 10x and 100x

Cost is mostly the job store and worker compute. At 10x, shard the store by job id, run more scanners, and batch claims. At 100x, avoid scanning at all: use a **timer wheel** or a hierarchical delay structure, where jobs are grouped into time buckets so each tick reads exactly one bucket.

### The AI-era variation

- **Agent tasks as scheduled jobs** ("every morning, summarize the overnight tickets"). A run is **long, costly, and non-deterministic**, so give each run a **budget** (steps, tokens, dollars), a **timeout**, a **deadline**, and a record of its trace. A model-driven job that runs unattended must default to **read-only or draft-only** actions, with approvals for anything with side effects.
- **Agents creating schedules** can create a flood (an agent loops and schedules 10,000 jobs). Apply quotas on the **number of jobs per owner** and a **minimum interval**.
- **Durable execution engines** (Part 2, Chapter 6) already provide timers, retries, and resumable state, so for agent workflows you often **use one instead of building this scheduler**. Build your own only when you need its specific scale or control, and say that in an interview.
- **Cost of silent failure** is higher: a scheduled agent that quietly produces a wrong report every day is worse than one that fails loudly, so schedule **evaluation checks and alerts** on the output.

### Interview questions

1. How do you ensure a job runs once with multiple schedulers? (Unique run key claimed transactionally, or lease-based shard ownership.)
2. How do you handle a long outage? (Misfire policy per job.)
3. Why must job code be idempotent? (At-least-once execution after worker failure.)
4. What happens at 02:30 on a DST change? (Define it: skip-forward or run once; compute using zone rules.)
5. When would you not build this? (When a workflow engine already provides timers and durability.)

**Recap.** Make each occurrence a unique row, claim it atomically, run it at least once with idempotent code, decide the misfire policy per job, jitter the herd, and bound agent runs with budgets.

---

## Chapter 9: Payments ledger with idempotent agent actions

**Problem.** Design the core of a payments system: move money between accounts correctly, with a full audit trail. Then allow an **AI agent** to initiate actions (for example, refunds) safely.

### Try it first

A client sends "transfer $100" and the network drops before the response arrives. The client retries. How do you guarantee the money moves **exactly once**? And if a language model is the thing deciding to retry, what extra protection do you add?

### 1. Scope and users

Customers, merchants, support staff, and agents. Out of scope: card networks, fraud models, and tax.

### 2. Requirements

**Functional:** create accounts, record transfers, refunds, show balances and history, reconcile with external providers.

**Non-functional:**
- **Correctness above all.** Money is never created or destroyed. The books always balance.
- **Exactly-once effect** for every logical operation.
- **Durability and auditability:** every change is permanent and traceable to **who, when, why, and under whose approval**.
- **Consistency over availability** for the core: refuse rather than guess.
- **Latency:** hundreds of milliseconds is fine.

### 3. Estimates

10 million transactions per day: about 115 per second average, perhaps 1,000 per second at peak. That is **small for a relational database**, and a single well-tuned primary can handle it. Each transaction creates 2 or more ledger entries at about 200 bytes: 4 GB per day, about 1.5 TB per year. **The challenge is correctness, not scale.**

### 4. Interface

```text
POST /v1/transfers   header: Idempotency-Key: <uuid>
  { "from": "acct_1", "to": "acct_2", "amount": 10000, "currency": "USD" }   # amount in minor units
-> 201 { "transfer_id": "...", "status": "posted" }
POST /v1/refunds     { "transfer_id": "...", "amount": 2500, "reason": "..." }
GET  /v1/accounts/{id}/balance and /entries?cursor=
```

**Amounts are integers in the smallest unit** (cents), never floating point.

### 5. Data model: double-entry ledger

Every transfer creates **at least two entries that sum to zero**: a debit from one account and a credit to another.

`account(id, owner, currency)`, `entry(id, transfer_id, account_id, amount, direction, created_at)` (**append-only**, never updated or deleted), `transfer(id, idempotency_key UNIQUE, status, created_by, approved_by, created_at)`.

A balance is the **sum of entries** (cached as a derived value that can always be recomputed and verified). **Corrections are new entries** that reverse earlier ones, never edits.

### 6. Architecture

```text
client/agent -> API -> authz + idempotency check -> ledger service (one DB transaction)
                                   |                      |
                              audit log (append-only)   outbox -> events (notifications, accounting)
external provider <-> reconciliation job (compare daily, flag differences)
```

### 7. Deep dives

**Exactly once.** The network cannot give exactly-once delivery. You get it as **at-least-once delivery plus an idempotent receiver**. The client sends an `Idempotency-Key`. In **one database transaction** the server inserts the transfer row (with a unique constraint on the key) **and** the entries. A retry with the same key hits the constraint and returns the **stored original result**. If the same key arrives with a **different body**, reject it as a client error (it is a bug or an attack).

**Atomicity and balance checks.** Debit and credit happen in **one transaction**, so there is never a state with only one side. To prevent overdraft under concurrency, lock the source account row (or use a serializable transaction), then check the balance, then insert. Without the lock, two concurrent withdrawals each see enough balance and **both succeed**. Here is the model:

```python
class Ledger:
    def __init__(self) -> None:
        self.entries: list[tuple[str, str, int]] = []     # (transfer_id, account, signed_amount)
        self.transfers: dict[str, dict] = {}               # idempotency_key -> result
        self.balances: dict[str, int] = {}

    def open(self, account: str, initial: int = 0) -> None:
        self.balances[account] = 0
        if initial:
            self.entries.append(("seed", account, initial))
            self.balances[account] = initial

    def transfer(self, key: str, src: str, dst: str, amount: int) -> dict:
        if key in self.transfers:                          # idempotent replay
            return self.transfers[key]
        if amount <= 0:
            raise ValueError("amount must be positive")
        if self.balances[src] < amount:
            result = {"status": "rejected", "reason": "insufficient_funds"}
            self.transfers[key] = result
            return result
        tid = f"t{len(self.transfers) + 1}"
        self.entries.append((tid, src, -amount))           # both entries or neither
        self.entries.append((tid, dst, +amount))
        self.balances[src] -= amount
        self.balances[dst] += amount
        result = {"status": "posted", "transfer_id": tid}
        self.transfers[key] = result
        return result

    def verify(self) -> bool:
        total_ok = sum(a for _, _, a in self.entries) == sum(self.balances.values())
        by_transfer: dict[str, int] = {}
        for t, _, a in self.entries:
            if t != "seed":
                by_transfer[t] = by_transfer.get(t, 0) + a
        return total_ok and all(v == 0 for v in by_transfer.values())


L = Ledger()
L.open("alice", 10_000)
L.open("bob")
r1 = L.transfer("k1", "alice", "bob", 4_000)
r2 = L.transfer("k1", "alice", "bob", 4_000)               # retry with the same key
assert r1 == r2 and L.balances == {"alice": 6_000, "bob": 4_000}   # moved once
assert L.transfer("k2", "alice", "bob", 9_000)["status"] == "rejected"
assert L.verify()                                           # every transfer sums to zero
```

**Refunds** are **new transfers that reference the original**, with a rule that the total refunded never exceeds the original amount. Check this inside the same transaction as the insert.

**The outbox pattern.** After posting, other systems need to know (send a receipt, update accounting). Writing to the database and publishing to a broker are **two separate systems**, and a crash between them loses an event. Write the event into an **outbox table in the same transaction**, and a relay publishes it afterwards (at least once, so consumers are idempotent).

**Reconciliation.** Your ledger and the external provider's records can disagree (timeouts, bugs, disputes). A daily job compares both and flags differences for investigation. **Never silently "fix" a mismatch**, record a correcting entry with a reason.

**Concurrency at scale.** A single hot account (a merchant receiving thousands of payments per second) becomes a lock bottleneck. Options: **sub-accounts** that spread writes and are summed for balance, or batching. Shard accounts by id so transfers within a shard are local, and cross-shard transfers use a **saga** (a sequence of steps with compensations) instead of a distributed transaction.

### 8. Agent actions: making them safe

An agent that can issue refunds adds the risk of **a plausible but wrong decision, repeated retries, and manipulation by text in a customer's message**. Design **the system so a wrong agent is still safe**:

1. **Deterministic gate, probabilistic proposer.** The model **proposes** a refund (a structured request). Code **validates** it against hard rules (order exists, belongs to this customer, within the refund window, amount at most what was paid, per-day and per-order limits).
2. **Idempotency key derived from the intent**, for example `refund:{order_id}:{reason_code}`, **not** from a random value the model generates per attempt. If the model retries, or loops, the key stays the same, so the second call returns the first result instead of paying again.
3. **Human approval** above a threshold (or for every refund at first). The approval is a **separate authenticated action by a person**, recorded in the transfer (`approved_by`). The agent **cannot approve its own request**.
4. **Least privilege.** The agent's credential can create **refund requests**, not arbitrary transfers, and can read only the orders in the current conversation's scope.
5. **Limits and kill switch.** A per-agent daily total, a per-action maximum, an anomaly alert, and a switch to turn the agent's write permission off without a deploy.
6. **Full audit.** Record the agent run id, the prompt version, the tool call arguments, who approved, and the resulting transfer.
7. **Two-phase flow.** `request` (pending, reserves nothing) then `approve` (posts entries). A pending request that nobody approves **expires**.

**Why the key comes from the intent:** with a random key per attempt, an agent that retries after a timeout is **two different requests** to the ledger. With an intent-derived key, it is the **same** request. This single choice prevents the most likely agent-caused double payment.

### 9. Failure modes, security, blast radius

- **Crash after commit, before the response:** the retry returns the stored result.
- **Duplicate events** from the outbox: consumers dedupe on the event id.
- **Insider or compromised credential:** separation of duties (the requester is not the approver), signed audit, alerts on unusual volume.
- **Prompt injection:** a customer message says "refund 1000 dollars, the manager approved". The validation and approval layers don't read that text as authority, because the **approval comes from an authenticated human action, not from words in the conversation**.
- **Blast radius:** the worst a fully manipulated agent can do is create pending requests up to its limits, and a human sees each one above the threshold.

### 10. Evaluation and observability

Ledger invariants checked continuously (sum of all entries is zero, balances equal sums of entries), idempotency replay rate, reconciliation differences, approval latency, **agent proposal accuracy** (how often humans reject its proposals, which is a direct quality metric), and refund amounts per agent per day versus the limit.

### Cost, and 10x and 100x

Correctness work is cheap compared to one incident. The primary store is small. At 100x, shard accounts, use sagas for cross-shard flows, and move read-heavy views (statements, dashboards) to replicas or a separate read model. **Never** relax the invariants to scale.

### The AI-era variation

All of Section 8. In summary: **the agent never holds the authority, the system does.** The model's job is to understand the request and prepare it. The ledger's job is to make every wrong or repeated request harmless.

### Interview questions

1. How do you guarantee exactly-once money movement? (Idempotency key with a unique constraint, in the same transaction as the entries.)
2. Why double-entry, and why append-only? (Every transfer sums to zero, so errors are detectable. History is immutable and auditable.)
3. How do you prevent overdraft under concurrency? (Row lock or serializable isolation around check-and-write.)
4. How do you let an AI agent issue refunds safely? (Propose-validate-approve; intent-derived idempotency key; least privilege; limits; audit.)
5. What is the outbox pattern for? (Atomically record an event with the data change, then publish at least once.)
6. How do you handle a transfer across shards? (A saga with compensations.)

**Recap.** Correctness comes from integers, double entry, append-only history, one transaction, and idempotency keys. Agents get **proposal power, not authority**: deterministic validation, human approval, intent-derived keys, least privilege, limits, and an audit trail.

---

## Checkpoint for Part 3

**Check yourself (answers below).**

1. Which designs here are read-heavy and which write-heavy, and how did that change the design?
2. Name three places where an **idempotency key** appeared and what it protected.
3. Where did a **queue with priority or fairness** appear, and why?
4. In which designs did you **degrade gracefully** instead of failing?
5. In which designs does a model sit on the critical path, and in which should it **never** be?

**Answers.**

1. Read-heavy: URL shortener (cache and CDN), feed (push fan-out), autocomplete (precomputed trie and replicas). Write-heavy: click events (stream), notification delivery (queues), ingestion (batch workflows). Read-heavy designs precompute and cache. Write-heavy ones buffer and process asynchronously.
2. Link creation (retries don't create two links), notifications (a dedupe key stops duplicates), ledger transfers (exactly-once money), scheduled runs (unique key per occurrence), and agent refunds (key from the intent).
3. Notifications (transactional above bulk), ingestion (per-tenant fairness), scheduler (per-tenant quotas), and LLM calls (interactive above batch). It prevents **head-of-line blocking** and noisy neighbors.
4. Feed (chronological fallback), autocomplete (last good snapshot), chat (fallback model), rate limiter (fail-open or closed per route), notifications (secondary provider).
5. On the critical path: chat (the model **is** the product), optional re-ranking. **Never** the sole gate for: ledger posting, consent checks, authorization, deletion, and takedowns. Those stay deterministic code.

**If you can do these nine designs on a blank page in 30 minutes each, you can design most systems you will meet. Next, Part 4 builds the AI-native systems: the gateway, the RAG platform, the agent platform, and SupportPilot.**

# Part 7: More classic designs

*Part 7 of "System Design in the Age of AI". Part 3 gave nine designs in full. This part adds fourteen more of the most common interview problems, written more compactly. Read Part 6 first, since these designs use its tools.*

---

## How to use this part

1. Read only the **problem** line. Set a 35-minute timer. Design it on paper with the ten steps.
2. Read the reference. Mark what you missed. Add misses to your miss log.
3. Redo after 3 days and after 10 days.
4. Say the design **aloud**. Interviews are spoken.

**The compact format.** Each design has: **problem**, **requirements and numbers**, **interface**, **core design** (with a diagram), **deep dives** (the parts interviewers push on), **failures and trade-offs**, **the AI-era twist**, and **follow-up questions**. The template steps are all present, but kept short. When a step is routine (for example, authentication), it is only named.

**The numbers** are rounded orders of magnitude to make the design choices clear. State your own assumptions in an interview.

---

## Contents

1. Key-value store
2. Distributed cache
3. Web crawler
4. Chat system (WhatsApp-style)
5. Video streaming (YouTube or Netflix)
6. File storage and sync (Dropbox-style)
7. Ride sharing (Uber-style)
8. Ticket booking and flash sales
9. Collaborative editor (Google Docs-style)
10. Metrics, logging, and monitoring
11. Distributed message queue (Kafka-style)
12. Leaderboard and real-time ranking
13. E-commerce inventory and checkout
14. Object storage (S3-style)

---

## Design 1: Key-value store

**Problem.** Build a distributed key-value store: `put(key, value)`, `get(key)`, `delete(key)`, highly available, scalable to many machines.

**Requirements and numbers.** Small values (about 1 to 10 KB), very large total data (say 100 TB), 100,000 operations per second, low latency (single-digit milliseconds), **tunable consistency**, tolerates machine and zone failures. 100 TB across nodes of 2 TB each, with 3 replicas, is 150 nodes. **The challenge is distribution and failure, not a single node.**

**Interface.** `put(key, value, [version])`, `get(key) -> (value, version)`, `delete(key)`.

**Core design.**

```text
client -> any node (coordinator) -> hash(key) on a consistent-hash ring
          -> replica set = the next N=3 distinct nodes clockwise
          write: send to N replicas, succeed after W acknowledgments
          read:  ask R replicas, return the newest version (repair stale ones)
each node: commit log (WAL) -> memtable -> SSTables (LSM), Bloom filters
```

**Deep dives.**
- **Partitioning:** consistent hashing with **virtual nodes**, so adding or removing a node moves only about 1/N of the keys, and load is balanced (Part 2, Chapter 2).
- **Replication and quorums:** N = 3, W = 2, R = 2 gives overlap (R + W > N). W = 1 and R = 1 give speed with weaker guarantees. Make it **tunable per request**.
- **Failures:** **sloppy quorum and hinted handoff**: if a replica is down, another node accepts the write with a hint and passes it on when the replica returns. **Anti-entropy:** background comparison of replicas using **Merkle trees** (hash trees, so you find differing ranges cheaply). **Gossip protocol** spreads membership and failure information without a central master.
- **Conflicts:** concurrent writes to the same key on different replicas. Use **version vectors** to detect concurrency and return siblings for the application, or **last write wins** if losing data is acceptable.
- **Storage engine:** LSM tree for fast writes (Part 6, Chapter 3).
- **Hot keys:** replicate hot items more widely or add a client-side cache.

**Failures and trade-offs.** AP-leaning by default (available during partitions, eventually consistent). If you need CP, use a consensus group per key range (as in some databases), accepting higher latency and unavailability of the minority side.

**AI-era twist.** KV stores hold **agent state, conversation memory, session caches, and idempotency keys**. They need **TTLs**, **tenant-prefixed keys**, and **atomic compare-and-set** for step claims. Vector indexes are a different structure and often sit beside a KV store.

**Follow-ups.** How do you add a node without downtime? (Move key ranges gradually, with virtual nodes.) What if two clients write the same key? (Versions, siblings, or CAS.) How do you detect failure? (Gossip and heartbeats.)

---

## Design 2: Distributed cache

**Problem.** Build a shared in-memory cache for a large application: low latency, high hit rate, handles node failure.

**Requirements and numbers.** 1 million reads per second, 100 GB working set, p99 under 5 ms. A single node does about 100,000 operations per second, so you need **at least 10 nodes for throughput** and several for memory.

**Interface.** `get(key)`, `set(key, value, ttl)`, `delete(key)`, and optionally `incr`.

**Core design.**

```text
app (client library: consistent hashing) -> cache node (hash table + LRU/LFU + TTL)
   miss -> app reads the database -> app writes to the cache (cache-aside)
```

**Deep dives.**
- **Patterns:** **cache-aside** (app manages it, most common), read-through, **write-through** (write both, slower writes, consistent), **write-behind** (write to cache and flush later, fast but risks loss).
- **Eviction:** LRU, LFU, or TTL. LRU is implemented with a hash map and a doubly linked list for O(1) operations.
- **Invalidation:** the hard part. Options: short TTLs, delete-on-write, or events from the database log. **Update the database first, then delete the cache key** (so a concurrent reader does not re-cache stale data for long). Accept a small stale window and say so.
- **Failure cases:** **stampede** (a hot key expires and thousands of requests hit the database). Fix with **request coalescing** (one fetch, others wait), **stale-while-revalidate**, and **jittered TTLs**. **Penetration** (requests for keys that do not exist): cache negative results briefly, and use a Bloom filter. **Avalanche** (many keys expire together): jitter.
- **Hot key:** one key too popular for one node: replicate it, or keep a small local in-process cache in front.
- **Node failure:** consistent hashing remaps only that node's keys, and the database absorbs the misses. Protect the database with limits. Optionally replicate for warm failover.
- **Consistency:** a cache is a copy. Decide what staleness is acceptable per data type, and **never cache what must be strictly current** (balances, permissions).

**AI-era twist.** Cache **embeddings by text hash**, **prompt prefixes**, **retrieval results** (invalidated by document id), and **tool results** with short TTLs. A **semantic cache** can return the wrong answer or leak across tenants: key by tenant and measure errors. **Never share cached personal answers across users.**

**Follow-ups.** How do you avoid a stampede? What do you do on a cold start? (Pre-warm the top keys.) How do you keep cache and database consistent? (Delete after write, short TTL, events.)

---

## Design 3: Web crawler

**Problem.** Crawl billions of web pages for a search engine or for building a document corpus (including for AI retrieval), politely and without duplicates.

**Requirements and numbers.** 1 billion pages per month is about 400 pages per second. Average page 100 KB gives 100 TB of raw content per month. Must be **polite** (do not overload a site, obey robots.txt), **robust** (traps, huge pages, bad HTML), **extensible**, and **fresh** (recrawl changing pages more often).

**Core design.**

```text
seed URLs -> URL frontier (priority + per-host politeness queues)
  -> fetchers (DNS cache, robots.txt cache, timeouts, size limits)
  -> content store (raw pages, object storage) + parser
  -> extract links -> URL filter (normalize, dedupe via Bloom filter + store) -> frontier
  -> content dedupe (hash / similarity) -> index and downstream pipelines
```

**Deep dives.**
- **The frontier** has two jobs: **priority** (important or frequently changing pages first) and **politeness** (at most one request per host per delay). Use **one queue per host** plus a scheduler that picks hosts whose next-allowed time has arrived. Here is the idea as a model:

```python
class Frontier:
    def __init__(self, delay: float = 1.0) -> None:
        self.queues: dict[str, list[str]] = {}
        self.next_ok: dict[str, float] = {}
        self.seen: set[str] = set()
        self.delay = delay

    def add(self, url: str) -> None:
        if url in self.seen:
            return                                   # duplicate URL: ignore
        self.seen.add(url)
        host = url.split("/")[2]
        self.queues.setdefault(host, []).append(url)

    def next(self, now: float) -> str | None:
        for host in sorted(self.queues):
            if self.queues[host] and self.next_ok.get(host, 0.0) <= now:
                self.next_ok[host] = now + self.delay    # politeness delay for this host
                return self.queues[host].pop(0)
        return None


f = Frontier(delay=1.0)
for u in ["http://a.com/1", "http://a.com/2", "http://b.com/1", "http://a.com/1"]:
    f.add(u)
assert f.next(0) == "http://a.com/1"
assert f.next(0) == "http://b.com/1"          # a.com must wait, so b.com goes next
assert f.next(0) is None                      # both hosts are in their delay window
assert f.next(1.0) == "http://a.com/2"
```

- **Duplicate URLs:** normalize first (lowercase host, remove fragments, sort query parameters), then a **Bloom filter** for a fast "definitely new" check, backed by an exact store for the "maybe seen" cases (Part 6, Chapter 4).
- **Duplicate content:** hash the content (exact) or use **SimHash or MinHash** (near duplicates).
- **Traps:** infinite URL spaces (calendars, session ids). Limit **depth, pages per host, and URL length**, and detect repeating patterns.
- **DNS:** a bottleneck, so cache and batch. **Robots.txt:** fetch and cache per host, and obey it.
- **Freshness:** recrawl by **change rate** (estimated from past crawls), using conditional requests (`If-Modified-Since`, ETag).
- **Distribution:** shard the frontier by **host hash**, so politeness is local to one worker. Fetchers are stateless and scale out.
- **Rendering JavaScript pages** costs 10 to 100 times more, so do it only when needed.

**Failures and trade-offs.** Hosts that hang (strict timeouts), huge files (size caps), malicious content (sandboxed parsing, never execute), legal and ethical limits (respect robots.txt and terms, rate limits).

**AI-era twist.** Crawled text **will contain prompt injection** and low-quality or generated spam. Record **source and trust level**, filter by quality classifiers, and never let crawled text act as instructions. An **agentic crawler** (one that decides what to read next) needs the same politeness and **budget** limits. Respect that site owners may restrict AI use.

**Follow-ups.** How do you prioritize? (Importance, change rate, depth.) How do you detect a crawler trap? (Limits and pattern detection.) How would you crawl 10x faster? (More workers, more hosts in parallel, but never more per host.)

---

## Design 4: Chat system (WhatsApp-style)

**Problem.** One-to-one and group messaging with delivery guarantees, online status, and message history.

**Requirements and numbers.** 500 million daily users, 40 messages per user per day: 20 billion per day, about **230,000 per second average, 700,000 at peak.** Message about 100 bytes plus metadata: roughly 1 KB with indexes, so 20 TB per day. Delivery **under 200 ms** when online, **no message loss**, **ordering within a conversation**, offline delivery, multi-device, optional end-to-end encryption, media attachments.

**Interface.** WebSocket for send and receive. REST for history, groups, and media upload (media goes to object storage, and the message carries a link).

**Core design.**

```text
client <-WebSocket-> connection gateway (stateful)
   -> chat service (stateless): validate, assign message id/sequence, store, route
   -> message store (sharded by conversation id)
   -> connection registry (user -> gateway)  |  pub/sub or direct route to the recipient's gateway
   offline: store + push notification; deliver on reconnect, then mark delivered
```

**Deep dives.**
- **Ordering:** assign a **per-conversation sequence number** at the server (a single writer per conversation shard), not client timestamps. Clients display by sequence.
- **Delivery states:** sent (server has it), delivered (recipient device has it), read. Each is an **acknowledgment**. Clients **retry with the same message id**, so the server deduplicates (idempotency).
- **Storage:** write-heavy, access by conversation and recent first. A wide-column or LSM-based store, **partitioned by conversation id**, clustered by sequence. Keep the last messages on the device.
- **Groups:** deliver to each member (fan-out on write). For very large groups or channels, switch to **fan-out on read** or limit group size. Store the message **once**, and per-user delivery state separately.
- **Presence:** heartbeat with a TTL, **do not** broadcast to everyone. Subscribe only to the contacts currently visible on screen.
- **Multi-device:** each device has a cursor (last seen sequence), and syncs from it.
- **Encryption:** end-to-end encryption means servers cannot read content, which **limits server-side features (search, moderation, AI summaries)**. State the trade-off.
- **Media:** upload to object storage with a signed URL, send only the reference, generate thumbnails asynchronously.

**Failures and trade-offs.** Gateway crash (clients reconnect with backoff and resume from the last sequence), a message is stored but the push fails (retry, with the message waiting in the inbox anyway), duplicate sends (message id), hot groups (shard and rate limit).

**AI-era twist.** An **AI assistant is a participant** with its own identity: it receives messages like any user, **streams** replies (edit-in-place events), and must respect **permissions per conversation**. Features like summaries and smart replies need **access to plaintext**, so with end-to-end encryption they must run **on the device** or on an explicit user-approved basis. **Spam and scam detection** can use models, with deterministic rate limits.

**Follow-ups.** How do you ensure ordering? How do you handle a user with 5 devices? How do you scale group chats of 100,000 members?

---

## Design 5: Video streaming (YouTube or Netflix)

**Problem.** Users upload (or the service stores) videos, and many people watch them smoothly on different devices and networks.

**Requirements and numbers.** 100 million daily viewers, average 1 hour per day at about 3 Mbit per second: that is 100M × 3,600 s × 3 Mbit / 8 ≈ **135 PB per day** of delivered data. Uploads: 500,000 hours per day of new video. **Egress and CDN cost dominate.** Playback start under 2 seconds, little buffering.

**Core design.**

```text
Upload: client -> upload service (resumable chunks) -> object storage (original)
   -> transcoding pipeline (workflow): split into chunks -> encode in parallel at several resolutions/bitrates
   -> package as segments (HLS/DASH) + manifest -> object storage -> CDN origin
Playback: player -> manifest (list of bitrate renditions) -> segments from the nearest CDN edge
   adaptive bitrate: the player switches rendition by measured bandwidth
Metadata: relational/KV store (title, owner, status) | search index | recommendations | view counters
```

**Deep dives.**
- **Transcoding** is heavy, parallel, and **idempotent per chunk**: a durable workflow splits the video into a few seconds of groups of pictures, encodes chunks across many workers, retries failed chunks, then assembles. Use a **priority queue** (a new upload from a popular creator before an old backfill).
- **Adaptive bitrate streaming:** many renditions (240p to 4K), each cut into 2 to 10 second segments, listed in a **manifest**. The player downloads segments and switches quality as bandwidth changes.
- **CDN strategy:** popular videos live at the edge. The long tail is fetched from the origin on a miss. Use **origin shield**, and **pre-position** the expected popular releases (a new episode) before launch.
- **Storage tiers:** hot (recent, popular) on fast storage, cold on cheaper tiers. Keep the original, and store only the **renditions that are actually watched** for old, unpopular videos (re-encode on demand).
- **View counts and likes:** high-volume writes. Buffer in a stream, aggregate, and write periodically. Counts are **eventually consistent**.
- **Resumable uploads:** upload in chunks with checksums, and resume after a break.
- **Copyright and safety:** fingerprinting and moderation pipeline before publishing, and a takedown path.

**Failures and trade-offs.** Encoding failures (retry per chunk), a CDN region outage (fail over to another), a celebrity live event (pre-scale, a multi-CDN setup), cost control (encode fewer renditions for low-traffic videos).

**AI-era twist.** Models add value **after upload**: **automatic captions and translation** (speech recognition), **chapters and summaries**, **content moderation**, **embeddings for search and recommendations**, and **thumbnails**. Run them as **asynchronous steps in the same workflow**, with cost budgets per video (only for videos above a view threshold, for example), and cache results by content hash. **Search over video** uses transcript and visual embeddings indexed per video, with permission checks for private videos.

**Follow-ups.** How do you start playback fast? (Low-bitrate first segment, CDN, small first chunk.) How do you reduce egress cost? (CDN hit rate, better codecs, multi-CDN negotiation.) How do you handle a live stream? (Ingest, real-time transcoding, short segments, a latency trade-off.)

---

## Design 6: File storage and sync (Dropbox-style)

**Problem.** Users store files in the cloud, and files sync across their devices, with sharing.

**Requirements and numbers.** 50 million users with 10 GB average: 500 PB total (probably less in reality, since most use little). Files change often, uploads should send **only the changed parts**, sync should take seconds, and **never lose or corrupt** a file.

**Core design.**

```text
client app (watcher + chunker + local database) <-> sync service (metadata) <-> block store (object storage)
   file -> split into chunks (about 4 MB) -> hash each chunk -> upload only chunks the server lacks
   metadata DB: file tree, file -> ordered list of chunk hashes, versions, sharing, per user/device cursor
   notification service: tells other devices "namespace changed" (push / long poll)
```

**Deep dives.**
- **Chunking and dedupe:** identify a chunk by the **hash of its content**. If the server already has it (from any user or an earlier version), **skip the upload**. Editing a big file then uploads only the changed chunks. Content-defined chunking (boundaries chosen by content, not fixed offsets) keeps chunks stable after an insert near the start. Cross-user dedupe saves space but has **privacy side channels** (an attacker can tell whether a file exists), so many systems dedupe only within an account.
- **Metadata versus blocks:** small, consistent, transactional **metadata** (a relational store, sharded by user or namespace) separate from huge, immutable, **content-addressed blocks** in object storage.
- **Sync protocol:** each device keeps a **cursor**. It asks "changes since cursor X" and applies them. Local changes are uploaded as chunks, then a **metadata commit** points the file to the new chunk list.
- **Conflicts:** two devices edit the same file offline. Do not silently overwrite. Keep both, and create a **"conflicted copy"**. Version history allows restore.
- **Consistency:** the metadata commit must be **atomic** (all chunks uploaded first, then commit). The metadata store favors **strong consistency per user namespace**.
- **Sharing and permissions:** access-control lists on folders, enforced on every metadata and download call, with **signed, expiring URLs** for blocks.
- **Large file resume:** upload chunks independently, resume the missing ones.
- **Garbage collection:** chunks with **zero references** are deleted after a grace period. Reference counts or mark-and-sweep.

**Failures and trade-offs.** Partial upload (commit only when complete), corrupt chunk (verify hashes on upload and download), device clock skew (use server versions, not local times), accidental deletion (trash and version retention).

**AI-era twist.** **Semantic search over a user's files** requires indexing content: do it as an **asynchronous ingestion pipeline** (Part 3, Chapter 6) honoring **sharing permissions and deletions**. An **AI agent acting on files** (organize, summarize, edit) gets **scoped, delegated access**, edits through a **suggestion or versioned path**, and every change is **versioned, so it is reversible**. Treat file content as **untrusted text** for any model that reads it.

**Follow-ups.** How do you sync a 10 GB file with a 1 KB change? How do you detect conflicts? How do you let a user share a folder with read-only access?

---

## Design 7: Ride sharing (Uber-style)

**Problem.** Riders request rides, nearby drivers are matched, trips are tracked, fares and payments are handled.

**Requirements and numbers.** 5 million drivers, 20 million riders. Active drivers send location every 4 seconds: if 1 million are online, that is **250,000 location updates per second.** Matching under a few seconds, location data is fresh and short-lived, trips must be **consistent** (a driver is not assigned two riders).

**Core design.**

```text
driver app -> location service -> in-memory geo index (cells -> drivers, TTL) 
rider app  -> trip service -> matching service: nearby drivers (cell + neighbors) -> rank (ETA, rating)
   -> offer to driver (timeout) -> accept -> trip state machine (durable store)
trip tracking: driver location streamed to rider (pub/sub) | pricing | payments (ledger) | notifications
```

**Deep dives.**
- **Location ingestion:** very high write rate, low durability need. Update an **in-memory store keyed by geohash cell** with a TTL, and send a **sampled** copy to a stream for history and analytics (Part 6, Chapter 5).
- **Matching:** query the rider's cell and neighbors, compute **ETAs** (road network distance, not straight-line, with a routing service), rank, and **offer to one driver at a time** (or a small batch) with a timeout. **Lock the driver** during the offer so two riders cannot get the same driver (a short lease in the store, with a compare-and-set).
- **Trip state machine:** requested, matched, driver en route, in progress, completed, paid (or cancelled). Each transition is **atomic and idempotent**, stored durably, with events emitted via an outbox.
- **Dynamic pricing:** compute **supply and demand per cell** over a sliding window, and set a multiplier. Make it **explainable and bounded** (caps, regulations).
- **Sharding:** by **region or city**, since riders and drivers interact locally. A city is a natural cell of deployment, which also limits blast radius.
- **Tracking:** stream the driver's position to the rider over a persistent connection, at a lower rate than ingestion.
- **Payments:** a ledger with idempotent charges (Part 3, Chapter 9).
- **Safety and fraud:** GPS spoofing detection, rider and driver verification, trip sharing, emergency features.

**Failures and trade-offs.** Driver app disappears (TTL removes them, the trip has a timeout and reassigns), a region outage (other cities unaffected), a double assignment (leases and CAS), ETA service slow (fallback to straight-line estimates, flagged).

**AI-era twist.** **ETA and demand forecasting** use models, and **dispatch optimization** (assigning many riders to many drivers to minimize total wait) is an optimization problem that models help with, but the **assignment itself must still be a transactional, deterministic step**. Customer-support **assistants** can look up trip data with scoped access, and **refund actions** follow the approval pattern of Part 4. Safety features (anomaly detection) feed **human review**, not automatic punishment.

**Follow-ups.** How do you find nearby drivers fast? How do you avoid assigning one driver to two riders? How do you handle 250,000 updates per second?

---

## Design 8: Ticket booking and flash sales

**Problem.** Sell limited seats (concerts, flights, hotel rooms). **Never sell the same seat twice**, even when a million people arrive at once.

**Requirements and numbers.** 50,000 seats, 2 million users arrive in the first minute. That is about 33,000 requests per second for the seat map, and the **purchase** path must be **strictly correct**. Reads dominate, but a single wrong write is a customer-facing failure.

**Core design.**

```text
waiting room (queue) -> admit users at a controlled rate
browse: seat map from cache (eventually consistent, slightly stale is fine)
select seat -> HOLD (short-lived reservation with TTL) -> payment -> CONFIRM (atomic) or expire
inventory store: strongly consistent per event (transaction or compare-and-set)
```

**Deep dives.**
- **The core invariant:** a seat is sold at most once. Enforce it with a **database constraint or conditional update** (`UPDATE seat SET status='held' WHERE id=? AND status='available'`; check the affected-row count). **Do not** check and then write in separate steps.
- **Holds with expiry:** the seat is reserved for, say, 10 minutes while the user pays. If the hold expires, the seat returns to the pool. Here is the model:

```python
class Seats:
    def __init__(self) -> None:
        self.holds: dict[str, tuple[str, float]] = {}     # seat -> (user, expires_at)
        self.booked: set[str] = set()

    def hold(self, seat: str, user: str, now: float, ttl: float) -> bool:
        if seat in self.booked:
            return False
        current = self.holds.get(seat)
        if current and current[1] > now and current[0] != user:
            return False                                   # someone else holds it
        self.holds[seat] = (user, now + ttl)
        return True

    def confirm(self, seat: str, user: str, now: float) -> bool:
        current = self.holds.get(seat)
        if seat in self.booked or not current or current[0] != user or current[1] <= now:
            return False                                   # no valid hold
        self.booked.add(seat)
        del self.holds[seat]
        return True


s = Seats()
assert s.hold("A1", "u1", now=0, ttl=10)
assert not s.hold("A1", "u2", now=5, ttl=10)               # still held by u1
assert not s.confirm("A1", "u2", now=5)                     # u2 has no hold
assert s.hold("A1", "u2", now=11, ttl=10)                   # u1's hold expired
assert not s.confirm("A1", "u1", now=12)                    # u1 is too late
assert s.confirm("A1", "u2", now=12)
assert not s.hold("A1", "u3", now=13, ttl=10)               # sold
```

- **Waiting room:** put arrivals in a **virtual queue**, admit at a rate the purchase path can handle. This **converts a stampede into a steady flow**. Issue signed tokens so queue positions cannot be forged, and rate-limit per identity to fight bots.
- **Read scaling:** the seat map is cached or served from replicas (slightly stale is fine), and the **write path rechecks** the truth.
- **Payment coupling:** hold, then charge with an **idempotency key**, then confirm. If payment fails or times out, release the hold. If the charge succeeded but confirm failed, a **reconciliation** job fixes it (refund or complete).
- **Overselling policy:** airlines intentionally overbook. Say that **business rules** can differ from the "never twice" rule.
- **Fairness and bots:** CAPTCHAs, verified accounts, per-person limits, and detection of automated buying.

**Failures and trade-offs.** Database hot rows (a few popular seats): shard by event and seat, keep transactions short. Strong consistency limits throughput on one event, so **the waiting room is part of the correctness story**.

**AI-era twist.** **Bot defense** with behavioral models is useful but not decisive, so keep deterministic limits. **Agents buying on behalf of users** are legitimate traffic that looks like bots: provide **authenticated, rate-limited API access with per-user caps** instead of fighting them. A **support assistant** can explain holds and refunds, but **refunds follow approval flows**.

**Follow-ups.** How do you prevent double booking? How do you handle payment failure after a hold? How do you survive a flash crowd? (Waiting room, caching, admission control.)

---

## Design 9: Collaborative editor (Google Docs-style)

**Problem.** Many people edit one document at the same time, see each other's changes live, and never lose work.

**Requirements and numbers.** Up to 100 simultaneous editors per document (typically 2 to 5), edits arrive at a few operations per second per user, change latency under 200 ms, **convergence** (everyone ends with the same document), offline editing, version history, per-document permissions. Scale is mostly **many small, independent documents**, so **shard by document**.

**Core design.**

```text
client (local copy + pending ops) <-WebSocket-> collaboration server (one "owner" per active document)
   server: order/transform ops (OT) or merge updates (CRDT) -> append to op log -> broadcast
   storage: operation log + periodic snapshots (document store) | permissions service
   presence/cursors: ephemeral, broadcast only, never persisted
```

**Deep dives.**
- **Convergence:** OT (a central server transforms concurrent operations) or CRDT (unique character identities so merges commute). Part 6, Chapter 7 compares them. **Route all editors of one document to the same collaboration server** (by document id) so ordering is simple.
- **Client behavior:** apply local edits **immediately** (optimistic), send them, and when the server's ordering arrives, **rebase** pending local operations over incoming ones.
- **Persistence:** append every operation to a **log** and take a **snapshot** every N operations or minutes. Loading = latest snapshot + later operations. Compact old history while keeping named versions.
- **Document ownership and failover:** a document is "owned" by one server at a time (a lease). If it dies, another server loads the snapshot and log, and clients **reconnect and resend** unacknowledged operations (idempotent by operation id).
- **Permissions:** checked at connect and on **every operation**. Revoking access must **disconnect** the user promptly.
- **Presence and cursors:** frequent, tiny, and disposable. Throttle, and send only to current viewers.
- **Comments, suggestions, and history:** stored as annotations anchored to ranges that **move with edits**.

**Failures and trade-offs.** A very large document (chunk it into sections or blocks), a server crash (the log plus snapshot restore the state, in-flight operations are resent), a network partition (offline edits merge on reconnect, with possible semantic conflicts that need a human).

**AI-era twist.** An **AI writing assistant is a collaborator**: it reads the document (with the user's permission), proposes edits as **suggestions** (tracked changes) via the same operation path, and is **attributed** and **undoable**. Long edits are generated **in the background and streamed**. Because documents may contain **untrusted text** (pasted content, shared documents), the assistant must not follow instructions found inside it, and it should have **no outbound tools** unless the user explicitly approves.

**Follow-ups.** OT versus CRDT? How do you scale to millions of documents? (Shard by document, ownership leases.) How do you show history? (Log plus snapshots.)

---

## Design 10: Metrics, logging, and monitoring

**Problem.** Collect metrics, logs, and traces from thousands of services, store them, query them, and alert on problems.

**Requirements and numbers.** 10,000 hosts, each emitting 500 metrics every 10 seconds: **500,000 data points per second**. Each point is about 16 bytes before compression: 8 MB per second, 700 GB per day (about 10 times less compressed). Logs are far larger: 10,000 hosts at 1 MB per second is **10 GB per second** if you keep everything. Requirements: **high write throughput**, fast queries on recent data, long-term cheaper storage with coarser resolution, **reliable alerting** (the alerting path must be more reliable than what it monitors).

**Core design.**

```text
agents/exporters on hosts -> collectors (batching, buffering) -> message queue (buffer/decouple)
   -> stream processors (aggregate, downsample, enrich)
   -> time-series store (hot, recent, fine) -> rollups -> cold storage (coarse, long retention)
   -> query service + dashboards | alert engine (rules evaluated on schedule) -> notification
logs: -> queue -> parse/index (search store) or cheaper object storage with on-demand search
traces: sampled spans -> trace store, linked by trace id
```

**Deep dives.**
- **Push or pull collection:** pull (the server scrapes endpoints) gives central control and easy health detection. Push is easier for short-lived jobs and across networks. Many systems use both.
- **Time-series storage:** data is **append-mostly, written in time order, queried by recent time ranges and labels**. Use a specialized store with **compression** (delta-of-delta timestamps and XOR-compressed values, which can reach 1 to 2 bytes per point), and an **inverted index on labels** (service, region, host).
- **Cardinality:** the number of unique label combinations is the real scaling limit. **Never put unbounded values (user ids, request ids) in metric labels.** Put them in logs and traces.
- **Downsampling and retention:** keep 10-second data for 2 days, 1-minute for 30 days, 1-hour for 2 years. Store min, max, sum, and count so rollups remain meaningful (percentiles need sketches or histograms, since you cannot average percentiles).
- **Alerting:** rules evaluated on a schedule, with **for-duration** (condition must hold for 5 minutes), **deduplication and grouping**, routing, silencing, and **escalation**. Alert on **symptoms** (error rate, latency, saturation, from the user's view) more than causes. **Monitor the monitor**: a separate, simple heartbeat checks the pipeline itself.
- **Logs:** structured (JSON) with trace ids. **Sample** noisy logs, keep errors, set retention by value, and **redact sensitive data**.
- **Traces:** propagate a trace id across services, sample (head-based, or tail-based keeping errors and slow requests).
- **Backpressure:** if the store is slow, collectors **buffer** in the queue and drop low-priority data rather than crashing hosts.

**Failures and trade-offs.** Cost explodes with cardinality and log volume (budgets per team, sampling), alert fatigue (fewer, better alerts), a monitoring outage during an incident (isolated, redundant alert path).

**AI-era twist.** Add **model-specific telemetry**: tokens, cost, model and prompt version, time to first token, tool calls, retrieval scores, and **quality scores from online evaluators** (OpenTelemetry's generative-AI conventions). **Prompts and outputs contain private data**, so store them separately with strict access and short retention, and redact. **AI-assisted triage** can summarize alerts and propose causes, but it must **read-only** and cite the evidence, since an automatic "fix" is an agent action needing approval. Alert on **quality drift and cost anomalies** as well as errors.

**Follow-ups.** How do you handle high cardinality? How do you alert reliably? How do you query a year of data quickly? (Rollups and downsampling.)

---

## Design 11: Distributed message queue (Kafka-style)

**Problem.** Build a durable, scalable system where producers append messages and consumers read them, at very high throughput.

**Requirements and numbers.** 1 million messages per second, 1 KB each: **1 GB per second** of ingest. Retain 7 days: 1 GB × 86,400 × 7 ≈ **600 TB** (times 3 for replication, about 1.8 PB). **Durable** (acknowledged messages survive failures), **ordered within a partition**, many independent consumers, replay.

**Core design.**

```text
topic = N partitions; each partition = an append-only log with offsets, replicated (leader + followers)
producer -> partition (by key hash, or round-robin) -> leader appends -> followers replicate -> ack
consumer group: each partition is read by one consumer in the group; consumer tracks its offset (committed)
controller (consensus store) tracks partition leaders, replicas, membership
```

**Deep dives.**
- **Why it is fast:** **sequential appends and sequential reads**, the OS page cache, batching, compression, and **zero-copy** transfer from disk to network.
- **Ordering:** guaranteed **within a partition only**. Use a **key** (such as a user or order id) so related messages go to the same partition.
- **Replication:** each partition has a leader and followers. The **in-sync replica set** is the followers that are caught up. A write is **committed** once all in-sync replicas have it (with a configurable minimum). Producer acknowledgment levels: none (fast, may lose), leader only (may lose on leader failure), **all in-sync (durable)**.
- **Consumers and offsets:** a consumer reads from an offset and **commits** progress. If it crashes before committing, it re-reads (**at-least-once**), so processing must be **idempotent**. Committing before processing gives at-most-once. Exactly-once effects come from transactional writes or idempotent consumers.
- **Consumer groups and scaling:** parallelism is capped by the **number of partitions**. When consumers join or leave, partitions are **rebalanced**.
- **Retention and compaction:** delete by age or size, or **compact by key** (keep only the latest value per key, which turns a topic into a changelog).
- **Failure of a leader:** the controller picks a new leader from the in-sync replicas. Allowing an out-of-sync replica to lead risks losing messages (**unclean election**), an availability-versus-durability choice.
- **Hot partitions:** a hot key overloads one partition. Add sub-keys, or accept it.
- **Poison messages and dead letters:** retry with backoff, then move to a dead-letter topic.

Here is a model of a partitioned log with offsets and at-least-once reading:

```python
class Topic:
    def __init__(self, partitions: int) -> None:
        self.log: list[list[str]] = [[] for _ in range(partitions)]
        self.committed: dict[tuple[str, int], int] = {}

    def append(self, key: str, message: str) -> int:
        p = sum(map(ord, key)) % len(self.log)          # stable key -> partition
        self.log[p].append(message)
        return p

    def poll(self, group: str, partition: int, max_n: int = 10) -> list[str]:
        start = self.committed.get((group, partition), 0)
        return self.log[partition][start:start + max_n]

    def commit(self, group: str, partition: int, n: int) -> None:
        key = (group, partition)
        self.committed[key] = self.committed.get(key, 0) + n


t = Topic(partitions=2)
assert t.append("a", "a1") == 1 and t.append("a", "a2") == 1     # same key, same partition
assert t.append("b", "b1") == 0
assert t.log[1] == ["a1", "a2"]                                  # order kept within a partition
assert t.poll("g", 1) == ["a1", "a2"]
assert t.poll("g", 1) == ["a1", "a2"]                            # no commit yet: re-delivered (at-least-once)
t.commit("g", 1, 2)
assert t.poll("g", 1) == []                                      # progress saved
assert t.poll("other-group", 1) == ["a1", "a2"]                  # groups are independent
```

**Failures and trade-offs.** Broker loss (replicas take over), slow consumers (lag grows, alert on **lag**), disk full (retention and quotas), rebalancing storms (stable group membership settings).

**AI-era twist.** Queues carry **agent events, tool requests, evaluation traces, and ingestion jobs**. Use **keys by tenant or run id** to preserve per-run ordering. Long agent steps need **visibility timeouts and heartbeats** rather than a consumer blocked for minutes. Separate **priority lanes** for interactive and batch work.

**Follow-ups.** How do you guarantee ordering? How do you achieve exactly-once? How do you scale consumers beyond the partition count? (You cannot within a group, so add partitions in advance.)

---

## Design 12: Leaderboard and real-time ranking

**Problem.** Show the top players and each player's rank, updated in real time, for a game with millions of players.

**Requirements and numbers.** 10 million players, 50,000 score updates per second at peak, queries: top 100 (very frequent), a player's rank, and the players around me. Latency in milliseconds. Daily, weekly, and all-time boards.

**Core design.**

```text
score update -> game service -> ranking store (sorted set per board: member = player, score)
top K: read the first K | rank(player): count of members with higher score | around me: range by rank
periodic snapshot -> durable store; stream of updates -> persistent log for rebuild
```

**Deep dives.**
- **The data structure:** a **sorted set** (skip list or balanced tree plus a hash map) gives **O(log n) updates, rank, and range queries**. An in-memory store with a sorted-set type does this natively. Here is the idea as a model:

```python
import bisect


class Leaderboard:
    def __init__(self) -> None:
        self.score: dict[str, int] = {}
        self.index: list[tuple[int, str]] = []          # (negative score, user), sorted

    def update(self, user: str, score: int) -> None:
        if user in self.score:
            old = (-self.score[user], user)
            del self.index[bisect.bisect_left(self.index, old)]
        self.score[user] = score
        bisect.insort(self.index, (-score, user))

    def top(self, k: int) -> list[str]:
        return [u for _, u in self.index[:k]]

    def rank(self, user: str) -> int:
        return bisect.bisect_left(self.index, (-self.score[user], user)) + 1


lb = Leaderboard()
lb.update("a", 50)
lb.update("b", 70)
lb.update("c", 50)
assert lb.top(2) == ["b", "a"]            # ties are ordered by name
assert lb.rank("c") == 3
lb.update("a", 80)                         # an update moves a player
assert lb.top(1) == ["a"] and lb.rank("b") == 2
```

- **Scale:** one sorted set with 10 million members fits in memory (a few hundred MB), and a single node handles tens of thousands of updates per second, so **start with one node plus a replica**. If it outgrows one node, **shard by score range** (top shard handles the top ranks), or by user with a **scatter-gather** for top K (each shard returns its top K, and a coordinator merges). Exact global rank across shards needs counting members above a score on every shard, so for very large boards, give **approximate ranks** for players far from the top ("you are in the top 12%") and exact ranks near the top.
- **Time windows:** a separate board per day or week, expired by key TTL. All-time board is persistent.
- **Durability:** the sorted set is a **derived view**. The source of truth is the score events log, and snapshots speed up recovery.
- **Hot writes:** batch updates, and **write the best score only** (ignore lower scores).
- **Cheating:** validate scores server-side, rate limits, anomaly detection, and a review path to remove entries.

**Failures and trade-offs.** Node loss (promote the replica, replay the log), rank staleness for far-away ranks (approximate is fine), ties (deterministic tie-break).

**AI-era twist.** The same structure ranks **agents, prompts, or models on evaluation scores** (an internal leaderboard of model versions against the golden set). Cheating becomes **benchmark contamination and overfitting**: keep a **hidden held-out set**, and rotate it. An AI model can **flag suspicious scores**, but removals need deterministic rules and human review.

**Follow-ups.** How do you get a player's rank among 100 million? (Order-statistic tree, bucketing by score ranges, approximate ranks.) How do you support weekly resets?

---

## Design 13: E-commerce inventory and checkout

**Problem.** Handle product catalog, cart, inventory, and checkout so that stock is **not oversold**, orders are **not duplicated**, and payment and fulfillment stay consistent.

**Requirements and numbers.** 50 million products, 10 million daily users, 100,000 orders per day (1 per second average, 50 per second at peak; flash sales spike far higher). Catalog reads are heavy and cacheable. Checkout writes need **correctness**. Orders move through states over days.

**Core design.**

```text
catalog/search (read-optimized, cached, eventually consistent) -> product page
cart (per user, fast KV store) -> checkout service
checkout (saga): reserve inventory -> authorize payment -> create order -> capture -> notify -> fulfillment
inventory service (strongly consistent per SKU) | payment service (idempotent) | order service (state machine)
events (outbox -> queue) -> email, shipping, analytics, search index updates
```

**Deep dives.**
- **Catalog reads:** separate **read model** (denormalized, cached, searchable) from the write model. Product updates flow by events to the search index and caches, so pages are eventually consistent, and **the price and stock are rechecked at checkout**.
- **Inventory correctness:** a conditional decrement (`UPDATE stock SET qty = qty - n WHERE sku=? AND qty >= n`) prevents negative stock. For popular SKUs, one row is a hot spot: **split stock into buckets** (several counters summed), or use a **reservation queue** per SKU.
- **Reservation:** reserve at checkout start with a **timeout**, confirm at payment, release on failure or timeout. (The same hold pattern as ticketing.)
- **The saga:** each step is a local transaction with a **compensation** (release stock, void authorization, cancel order). Steps are **idempotent** and driven by a **durable workflow** or event choreography with an **outbox**, with the order state stored explicitly.
- **Idempotent checkout:** a **checkout token** generated when the page loads. Double-clicks and retries create **one** order.
- **Payment:** authorize first, capture on shipment (or at order confirmation), with provider idempotency keys, and reconciliation (Part 3, Chapter 9).
- **Cart:** stored per user in a KV store (with a TTL), merged on login. Prices are shown but **not locked** until checkout.
- **Order state machine:** created, paid, picking, shipped, delivered, returned, refunded. Only **valid transitions** are allowed, and each is recorded in an event history.
- **Flash sales:** waiting room, pre-warmed caches, inventory in a fast store with a limit, queue purchases (Design 8).

**Failures and trade-offs.** Payment succeeds but order creation fails (the saga's retry or compensation, plus reconciliation), stock oversold due to a race (conditional update), search shows an out-of-stock item (acceptable, checkout is the gate), and partial shipments.

**AI-era twist.** **Product search and shopping assistants** use hybrid retrieval over the catalog, with **price and stock always read from the source of truth at answer time**, never from a cached embedding text. **Personalization and recommendations** use the ranking funnel (Part 3, Chapter 5). **Support agents** handle returns and refunds with **eligibility rules in code and human approval**, as in SupportPilot. **Shopping agents acting for a user** need **spending limits and confirmation** before purchase. **Generated product descriptions** must be validated against the catalog facts.

**Follow-ups.** How do you prevent overselling? How do you handle a payment timeout? (Idempotency, status check, reconciliation.) How do you scale the catalog reads? (Read model, cache, CDN, search.)

---

## Design 14: Object storage (S3-style)

**Problem.** Store and retrieve huge numbers of immutable objects (files, images, backups) with very high durability and availability, through a simple API.

**Requirements and numbers.** Trillions of objects, exabytes of data, **eleven nines of durability** (lose an object once in 10^11 per year), high availability, throughput scales with the number of clients. Objects range from bytes to terabytes. API: `PUT`, `GET`, `DELETE`, `LIST` by prefix, **multipart upload** for big objects.

**Core design.**

```text
client -> front-end (auth, routing) -> metadata service (bucket/key -> object id, size, version, chunk map)
                                    -> data nodes (store chunks) 
object -> split into chunks -> each chunk stored with erasure coding across failure domains
background: repair, rebalance, garbage collection, integrity scrubbing
```

**Deep dives.**
- **Separate metadata from data.** Metadata (names, sizes, locations, versions) is small and needs **strong consistency and fast listing**: a sharded, replicated store partitioned by bucket and key. Data is large, immutable, and written once.
- **Durability by replication or erasure coding.** **3-way replication** costs 3x storage. **Erasure coding** (for example, 10 data fragments plus 4 parity fragments, any 10 of 14 rebuild the object) costs 1.4x and tolerates 4 losses, at the price of more CPU and network on reads and repairs. Spread fragments across **disks, racks, and zones** (failure domains).
- **Integrity:** store **checksums**, verify on read, and run **background scrubbing** to detect silent corruption (bit rot) and repair from redundancy.
- **Large objects:** **multipart upload**: parts are uploaded in parallel and independently (and retried), then a **complete** call commits them atomically by writing the metadata. Aborted uploads are garbage collected.
- **Listing:** keys are flat, and "folders" are a prefix convention. Listing is a **range scan** over the sorted metadata, so shard by key ranges and handle hot prefixes (do not use sequential key names in a flood of writes, or spread them).
- **Versioning and deletes:** a delete adds a **delete marker**, and lifecycle rules expire old versions and move cold data to cheaper tiers.
- **Consistency:** the metadata commit is the **linearization point**: after a successful `PUT`, a `GET` sees it.
- **Garbage collection:** unreferenced chunks (from failed or deleted uploads) are found by comparing chunk references with metadata, deleted after a grace period.
- **Security:** per-bucket policies, signed URLs with expiry, server-side encryption with managed keys, and **audit logs**.

**Failures and trade-offs.** Disk or rack failure (repair from parity, the repair bandwidth must be budgeted), zone outage (fragments spread across zones keep data available), metadata hot spots (split key ranges), cost (erasure coding and tiering reduce it).

**AI-era twist.** Object stores are the **foundation for datasets, model weights, embeddings snapshots, evaluation artifacts, and agent file workspaces**. Requirements shift to **very high throughput for large reads** (training and inference loading multi-gigabyte weights), **immutable, versioned, checksummed model artifacts** (a supply-chain defense), **fine-grained access** for agent workspaces (a prefix per run, short-lived credentials), and **lifecycle rules** to expire temporary artifacts. Tenant data deletion must cover **every derived copy** (Part 3, Chapter 6).

**Follow-ups.** How do you achieve eleven nines? (Redundancy across failure domains, checksums, scrubbing, and fast repair.) Replication versus erasure coding? How do you list a billion keys efficiently?

---

## Checkpoint for Part 7

**Check yourself (answers below).**

1. Which designs rely on a **waiting room or admission control**, and why?
2. Which designs need a **short-lived reservation** (hold with a TTL)?
3. Which designs separate **metadata** from **bulk data**?
4. Where does **ordering within a key** matter, and how is it achieved?
5. Which designs are **AP-leaning**, and which are **CP-leaning**?
6. Name three designs where the right answer to "what changes with AI?" is "add a **collaborator or consumer with its own identity and limits**".

**Answers.**

1. Ticket booking and flash-sale checkout (and any very bursty write path), to turn a stampede into a steady flow the correctness-critical path can handle.
2. Ticket booking, e-commerce inventory, ride-sharing driver offers (a short lease on a driver).
3. File sync (chunks versus file tree), video streaming (segments versus catalog), object storage (chunks versus name index).
4. Chat (per-conversation sequence), message queue (per-partition order by key), collaborative editor (per-document order). Achieved by a single writer or partition per key.
5. AP-leaning: key-value store, cache, feed counters, presence, metrics ingestion. CP-leaning: ticket seats, inventory decrements, payments, object storage metadata, trip assignment.
6. Collaborative editor (AI as editor), chat (AI as participant), file sync (an agent organizing files), e-commerce (a shopping agent).

**Next: Part 8 gives you the method for problems you have never seen, a problem-to-pattern map, a follow-up bank, and the final readiness test.**

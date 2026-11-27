# Part 6: The interview toolkit

*Part 6 of "System Design in the Age of AI". This part fills the gaps that Parts 1 to 5 left for **general** system design interviews. Read it before Part 7, which uses it.*

---

## An honest answer first: were Parts 1 to 5 enough?

**Not by themselves.** Parts 1 to 5 teach the method, the building blocks, nine classic designs, nine AI systems, and the practice routine. That is a strong base, and it is more AI-era depth than most books give. But interviews at large companies draw from a wider pool of problems and concepts. Gaps I found:

| Gap | Why interviews ask about it |
|---|---|
| **Fast reference numbers** and quick math | every estimate starts here |
| **Consensus, quorums, leader election, locks with fencing** | "how do replicas agree?", "how do you build a distributed lock?" |
| **Storage engine internals** (B-tree vs LSM, write-ahead log) | "why is this database fast for writes?" |
| **Probabilistic data structures** (Bloom filter, count-min sketch, HyperLogLog) | "count unique visitors", "is this URL already crawled?" |
| **IDs and geospatial indexing** (Snowflake, geohash, quadtree) | ride sharing, "nearby" search, unique ID generation |
| **Real-time delivery** (long polling, WebSockets, pub/sub, presence) and **CDN** | chat, notifications, live updates, video |
| **Collaboration** (operational transform, CRDTs) | collaborative editing |
| **Many more classic problems**: key-value store, distributed cache, web crawler, WhatsApp, YouTube, Dropbox, Uber, Ticketmaster, Google Docs, metrics system, message queue, leaderboard | these are the actual questions |
| **A method for problems you have never seen** | the interview will often be a variation |

Part 6 (this file) covers the concepts. Part 7 (`07-more-classic-designs.md`) covers fourteen more classic problems in the ten-step template, each with an AI-era twist. Part 8 (`08-any-problem-method.md`) gives you the method for **any unseen problem**, a problem-to-pattern map, a follow-up question bank, and a final readiness test.

**What no book can give you:** speaking fluently under pressure. That comes only from timed practice with feedback. Plan for at least **30 timed attempts** across the whole problem list, with redo after 3 and 10 days. With Parts 1 to 8 and that practice, you can handle almost any system design round.

**About the code.** Small standard-library Python models with `assert` lines, as before. They are teaching tools, checked by reading only. Numbers are rough orders of magnitude.

---

## Contents

1. Numbers and quick math
2. Consistency, consensus, and coordination
3. Storage engines
4. Probabilistic data structures
5. IDs and geospatial indexing
6. Real-time delivery and content delivery
7. Collaboration: operational transform and CRDTs
8. A toolbox map: need to tool

---

## Chapter 1: Numbers and quick math

### 1.1 Why this matters

An estimate is only as good as the numbers under it. Interviewers want to see that you know **which operations are cheap and which are expensive**, and can do arithmetic quickly.

### 1.2 Latency numbers to remember (orders of magnitude)

| Operation | Rough time |
|---|---|
| CPU cache or memory reference | 1 to 100 nanoseconds |
| Read 1 MB from memory | about 50 to 100 microseconds |
| Round trip inside one data center | about 0.5 milliseconds |
| Read 1 MB from an SSD | about 0.1 to 1 millisecond |
| Random SSD read | about 0.1 millisecond |
| Disk seek (spinning) | about 5 to 10 milliseconds |
| Round trip across a continent | about 50 to 100 milliseconds |
| Round trip across oceans | about 150 to 300 milliseconds |
| **LLM call, first token** | **0.3 to 2 seconds** |
| **LLM full answer** | **2 to 30 seconds** |

**Rules of thumb:** memory is about 100x faster than SSD, SSD about 100x faster than a network hop across regions, and a model call is thousands of times slower than a database read. **Avoid cross-region calls on the hot path. Avoid disk seeks. Batch small writes.**

### 1.3 Sizes and units

- 1 KB = 10^3 bytes, 1 MB = 10^6, 1 GB = 10^9, 1 TB = 10^12, 1 PB = 10^15 (use powers of ten in interviews).
- A character is 1 byte (ASCII) to 4 bytes. A typical tweet-size text record is about 300 bytes with metadata. A photo is about 200 KB to 3 MB. A minute of video is about 5 to 50 MB depending on quality.
- A 1,024-dimension float32 vector is 4 KB.
- A token is roughly 4 characters or three quarters of an English word.

### 1.4 Time shortcuts

- **1 day = 86,400 seconds, call it 10^5** for quick math (then correct by about 14%).
- **1 million per day is about 12 per second.** 100 million per day is about 1,200 per second. 1 billion per day is about 12,000 per second.
- **Peak is typically 2 to 5 times the average.** Say which you assume.
- **1 month is about 2.5 million seconds. 1 year is about 30 million seconds.**

### 1.5 Availability in numbers

| Availability | Downtime per year | Per month |
|---|---|---|
| 99% | 3.65 days | 7.3 hours |
| 99.9% | 8.8 hours | 43 minutes |
| 99.99% | 53 minutes | 4.3 minutes |
| 99.999% | 5.3 minutes | 26 seconds |

Two services in series with 99.9% each give about 99.8%. A dependency caps what you can promise unless you add a fallback.

### 1.6 Throughput orders of magnitude (single machine, rough)

| Component | Order of magnitude |
|---|---|
| Web or API server (simple handler) | thousands to tens of thousands of requests per second |
| Relational database primary | thousands to tens of thousands of simple queries or writes per second |
| In-memory key-value store node | 100,000 or more simple operations per second |
| Message broker partition | tens of thousands of messages per second; a cluster, millions |
| Disk throughput | hundreds of MB per second (SSD, sequential) |
| Network | 1 to 25 Gbit per second per host, which is 125 MB to 3 GB per second |

These numbers help you say "one database node is enough" or "this needs sharding" with a reason.

### 1.7 A small calculator to check your arithmetic

```python
SECONDS_PER_DAY = 86_400


def per_second(per_day: float) -> float:
    return per_day / SECONDS_PER_DAY


def storage_bytes(records_per_day: float, bytes_per_record: float, days: int, replicas: int = 1) -> float:
    return records_per_day * bytes_per_record * days * replicas


def bandwidth_mb_per_s(requests_per_s: float, bytes_per_response: float) -> float:
    return requests_per_s * bytes_per_response / 1e6


def servers_needed(peak_rps: float, rps_per_server: float, headroom: float = 0.4) -> int:
    import math
    return math.ceil(peak_rps / rps_per_server * (1 + headroom))


assert round(per_second(1_000_000)) == 12
assert round(per_second(1_000_000_000)) == 11_574
# 100 million new records per day, 500 bytes each, kept 5 years, 3 replicas:
assert storage_bytes(100e6, 500, 365 * 5, replicas=3) == 100e6 * 500 * 1825 * 3   # about 274 TB
assert round(bandwidth_mb_per_s(20_000, 50_000)) == 1_000      # 20k responses/s at 50 KB is 1 GB/s
assert servers_needed(peak_rps=20_000, rps_per_server=2_000, headroom=0.5) == 15   # 10 servers + 50% headroom
```

### 1.8 How to think

1. **Find the dominant term.** Which of reads, writes, storage, bandwidth, or cost is largest? Design around it.
2. **Round aggressively, and say so.** "About 12,000 per second" is better than "11,574.07".
3. **Cross-check** one number by another route (storage from traffic, and traffic from storage).
4. **End every estimate with the decision it drives.** "One node holds the data, so I do not need sharding yet."

### 1.9 Traps

- Mixing **bits and bytes** (network is often in bits).
- Forgetting **replication** (3 copies means 3x storage).
- Forgetting **peak** versus average.
- Forgetting **overhead** (indexes, metadata, and unused space, often 1.5x to 2x).

### 1.10 Interview questions

1. **Estimate the storage for a photo-sharing service with 10 million uploads per day.** (10M × 2 MB = 20 TB per day, about 7 PB per year before replication and thumbnails, so object storage and a CDN, and no relational store for blobs.)
2. **How many servers for 50,000 requests per second at 5,000 per server?** (10, plus headroom, so about 14, spread across zones.)

**Recap.** Memorize the latency ladder, the "1 million per day is 12 per second" rule, the availability table, and the throughput orders of magnitude. Always finish with the decision.

---

## Chapter 2: Consistency, consensus, and coordination

### 2.1 Why this matters

When data lives on several machines, **they can disagree**. Interviews probe whether you understand how systems decide who is right, who is in charge, and what happens when the network splits.

### 2.2 Try it first

A database has three replicas. A network split cuts one replica off from the other two. A client writes to the isolated replica. Should it accept the write? What does each answer cost you?

### 2.3 The ideas in plain words

**CAP, stated carefully.** When a **network partition** happens (some nodes cannot talk to others), a distributed system must choose between **consistency** (refuse some requests so everyone sees the same data) and **availability** (answer every request, possibly with stale or conflicting data). You cannot have both **during** a partition. When there is no partition, you still trade **latency** against **consistency** (this extension is called **PACELC**: if Partition, choose A or C; Else, choose Latency or Consistency).

- **CP-leaning systems** (a bank ledger, a lock service, a metadata store) refuse writes on the minority side of a split.
- **AP-leaning systems** (a shopping cart, a feed, a like counter) accept writes on both sides and **reconcile later**.

**Quorums.** With N replicas, a write waits for W acknowledgments, and a read asks R replicas. If **R + W > N**, every read set overlaps every write set, so a read sees at least one copy with the latest write. For N = 3, W = 2, R = 2 is the common choice. Lower W makes writes faster and less durable. Lower R makes reads faster and staler.

**Consensus.** To make several nodes **agree on one value or one order of operations** even when some fail, systems use a consensus protocol (**Raft** or **Paxos**). Raft's idea, in plain words:

1. Nodes elect one **leader** for a numbered **term**. A candidate needs votes from a **majority**.
2. Clients send writes to the leader. The leader appends them to its **log** and sends them to followers.
3. A write is **committed** once a **majority** has stored it. After that, it survives any failure of a minority.
4. If the leader dies, followers time out, and a new election starts. A new term number prevents old leaders from acting.

A cluster of **2f + 1** nodes tolerates **f** failures. So 3 nodes tolerate 1 failure, 5 tolerate 2. **Use odd sizes.** More nodes means slower commits, not more speed.

You will rarely implement consensus. You **use** it through systems built on it (etcd, ZooKeeper, Consul, a replicated database) for **configuration, leader election, locks, and metadata**, and you should say so in an interview.

**Leader election and leases.** A leader holds a **lease**: a lock that expires. It must renew the lease before it ends. If the leader is slow or paused (a long garbage-collection pause, or a network delay), the lease can expire **while it still believes it is the leader**. Two leaders then act at once. That is the danger the next idea solves.

**Fencing tokens.** Each time a lock is granted, the lock service returns an **increasing number** (the token). Every write to the protected resource includes the token, and the resource **rejects any token lower than the highest it has seen**. A paused old leader wakes up with a stale token and its writes are refused.

```python
class LockService:
    def __init__(self) -> None:
        self.token = 0
        self.holder: str | None = None

    def acquire(self, who: str) -> int:
        self.token += 1               # each grant gets a higher token
        self.holder = who
        return self.token


class Storage:
    def __init__(self) -> None:
        self.highest = 0
        self.value = None

    def write(self, token: int, value: str) -> bool:
        if token < self.highest:
            return False               # a stale holder: reject
        self.highest = token
        self.value = value
        return True


locks, store = LockService(), Storage()
t_a = locks.acquire("A")               # A gets token 1, then pauses
t_b = locks.acquire("B")               # the lease expired, B gets token 2
assert store.write(t_b, "from B")
assert not store.write(t_a, "from A")  # A wakes up late; its write is rejected
assert store.value == "from B"


def quorum_overlaps(n: int, r: int, w: int) -> bool:
    return r + w > n


assert quorum_overlaps(3, 2, 2)
assert not quorum_overlaps(3, 1, 1)
assert (2 * 2 + 1) == 5                # 2f + 1 nodes tolerate f = 2 failures
```

**Conflict resolution for AP systems.** If both sides of a split accepted writes, you must merge:
- **Last write wins** (by timestamp): simple, **loses data**, and clocks can lie.
- **Version vectors**: detect that two writes were concurrent, and keep both ("siblings") for the application to merge.
- **CRDTs** (Chapter 7): data types designed so that merges always converge.
- **Business rules**: for a cart, take the union of items.

**Time and ordering.** Clocks on different machines disagree. Do not use wall-clock time to decide who wrote first when it matters. Use a **single sequencer**, a **logical clock** (a counter that increases with each event and with messages received), or consensus.

**Transactions across services.** A **two-phase commit** coordinates several databases but blocks if the coordinator fails. Most large systems prefer a **saga**: a sequence of local transactions with a **compensating action** for each step ("refund the payment if shipping fails"), plus idempotent steps and an **outbox** for events.

**Delivery guarantees.** At-most-once (may lose), at-least-once (may duplicate), and **exactly-once in effect** (at-least-once plus idempotent processing). Real exactly-once delivery across systems does not exist. You build the effect.

### 2.4 How to think

1. **Ask what a wrong answer costs.** Money, permissions, and inventory lean CP. Feeds, counters, and recommendations lean AP.
2. **Narrow the strict part.** Often only one small piece (the ledger, the lock) needs strong consistency, and the rest can be eventually consistent.
3. **Say "I would use an existing consensus-based store for this."** Do not offer to implement Raft.
4. **Always add fencing** when a lease or lock protects something.

### 2.5 Traps

- "We chose CA." A network partition is not optional. The choice is C or A **during** one.
- A **distributed lock** with only a timeout and no fencing.
- Trusting **timestamps** from different machines.
- An even number of nodes (4 tolerates the same 1 failure as 3).
- Using strong consistency everywhere "to be safe" and paying latency for nothing.

### 2.6 Interview questions

1. **Explain CAP in your own words.** (During a partition you pick consistency or availability. Else, latency versus consistency.)
2. **How do you build a distributed lock?** (Use a consensus store, a lease, a fencing token checked by the resource.)
3. **How does Raft elect a leader?** (Timeout, a candidate requests votes for a new term, a majority wins.)
4. **Why are 5 nodes better than 4?** (Same majority size problem: 4 tolerates 1 failure like 3, 5 tolerates 2.)
5. **How do you handle a transaction across three services?** (A saga with compensations and idempotency.)
6. **Last write wins: what is wrong?** (Silent data loss, clock skew.)

**Recap.** Pick C or A per piece of data. Quorums overlap when R + W > N. Consensus gives agreement for small, critical metadata. Leases need fencing tokens. Use sagas, not distributed transactions, across services.

---

## Chapter 3: Storage engines

### 3.1 Why this matters

"Why is this database fast at writes?" and "why did you pick this store?" are common. The answer is how data is laid out on disk.

### 3.2 Try it first

Which is faster to write: updating a value **in place** inside a large sorted file on disk, or **appending** the new value to the end of a log? Why does that decide what kind of workload a database favors?

### 3.3 The ideas in plain words

**Disks like sequential access.** Appending is much faster than scattered in-place updates. Two designs follow from that:

**B-tree (used by most relational databases).** Data is kept in a sorted tree of fixed-size pages. A read follows a few page hops (the tree is shallow, often 3 to 4 levels for billions of rows). A write finds the page and **updates it in place**, with a **write-ahead log (WAL)** first for crash safety. Good for **read-heavy workloads and range queries**. Writes cause random I/O and page splits.

**LSM tree (log-structured merge tree; used by many write-heavy stores).** Writes go to an in-memory sorted table (the **memtable**), plus a WAL. When it is full, it is **flushed** to disk as an immutable sorted file (an **SSTable**). Reads check the memtable and then the files from newest to oldest. A background **compaction** merges files, removes overwritten values and **tombstones** (delete markers). Good for **write-heavy workloads**. Reads may check several files (so **Bloom filters** skip files that cannot contain the key, Chapter 4), and compaction uses background I/O.

| | B-tree | LSM tree |
|---|---|---|
| Writes | random I/O, in place | sequential appends, fast |
| Reads | few page reads | may check several files |
| Range scans | excellent | good |
| Space | some waste from page fragmentation | some duplicates until compaction |
| Typical use | relational databases | write-heavy key-value, time series, logs |

**The write-ahead log.** Before changing data, append the intended change to a log on disk. After a crash, replay the log. This gives **durability and atomicity**, and the same log idea powers **replication** (ship the log to replicas) and **change data capture** (stream changes to other systems).

**Indexes.** An index is an extra sorted structure that trades **write cost and space for read speed**. Know: primary versus secondary index, composite index (column order matters, since it serves the leftmost prefix), covering index (answers from the index alone), and the cost of too many indexes on write-heavy tables.

**Row stores and column stores.** Row stores keep whole records together (good for transactions that touch one record). **Column stores** keep each column together (good for analytics that scan a few columns across billions of rows, and for compression).

Here is a tiny LSM model:

```python
TOMB = object()   # tombstone marker


class TinyLSM:
    def __init__(self, limit: int = 2) -> None:
        self.mem: dict = {}
        self.segments: list[dict] = []     # oldest first, each sorted and immutable
        self.limit = limit

    def put(self, key, value) -> None:
        self.mem[key] = value
        if len(self.mem) >= self.limit:
            self.flush()

    def delete(self, key) -> None:
        self.put(key, TOMB)                # a delete is a write of a marker

    def flush(self) -> None:
        self.segments.append(dict(sorted(self.mem.items())))
        self.mem = {}

    def get(self, key):
        for source in [self.mem, *reversed(self.segments)]:   # newest first
            if key in source:
                value = source[key]
                return None if value is TOMB else value
        return None

    def compact(self) -> None:
        merged: dict = {}
        for seg in self.segments:          # later segments overwrite earlier ones
            merged.update(seg)
        self.segments = [{k: v for k, v in merged.items() if v is not TOMB}]


db = TinyLSM(limit=2)
db.put("a", 1)
db.put("b", 2)                 # memtable is full: flushed as segment 1
db.put("a", 10)
db.delete("b")                 # flushed as segment 2
assert db.get("a") == 10 and db.get("b") is None
assert len(db.segments) == 2
db.compact()
assert db.segments == [{"a": 10}]       # old values and the tombstone are gone
assert db.get("a") == 10
```

**Choosing a store (a decision map).**

| Need | Likely fit |
|---|---|
| Transactions, joins, flexible queries, moderate scale | relational database |
| Huge scale key lookups, simple access patterns | key-value or wide-column store |
| Documents with flexible shape | document database |
| Full-text search and relevance | search engine (inverted index) |
| Similarity search on embeddings | vector index (often inside a database or search engine) |
| Relationships and traversals | graph database (or a relational one for small graphs) |
| Time-stamped metrics | time-series store |
| Large files | object storage with metadata in a database |
| Analytics over huge data | column store or a data warehouse |
| Caching, counters, queues, leaderboards | in-memory store |

**Default advice for interviews:** start with a relational database unless the numbers or access pattern say otherwise, and **justify** any switch.

### 3.4 Traps

- Picking a store because it is fashionable, not because of the access pattern.
- Ignoring **write amplification** (one logical write causing many physical writes during compaction).
- Too many indexes on a write-heavy table.
- Forgetting **backups and restore testing**.

### 3.5 Interview questions

1. **Why are LSM trees good for writes?** (Sequential appends, batching in memory, background merging.)
2. **What does a Bloom filter do in an LSM store?** (Skips files that cannot hold the key.)
3. **What is a write-ahead log for?** (Crash recovery, replication, change data capture.)
4. **How do you choose between SQL and NoSQL?** (By access patterns, consistency needs, scale, and team skill. Default to relational until numbers say otherwise.)
5. **Why does composite index column order matter?** (It serves leftmost-prefix queries.)

**Recap.** B-trees favor reads and range queries, LSM trees favor writes. The log is the foundation of durability and replication. Choose a store from the access pattern and the numbers, and justify the choice.

---

## Chapter 4: Probabilistic data structures

### 4.1 Why this matters

At huge scale, exact answers cost too much memory. These structures give **small, fast, approximate answers** with known error. They appear in crawlers, analytics, caches, and databases.

### 4.2 Try it first

You crawl a billion URLs and must avoid fetching one twice. A set of a billion URLs of 100 bytes each is 100 GB. Can you answer "have I seen this?" in about 1 GB, accepting a small chance of a wrong "yes", but never a wrong "no"?

### 4.3 The structures

**Bloom filter: "is this item in the set?"** A bit array of m bits and k hash functions. To **add** an item, set the k bits its hashes choose. To **check**, test those k bits. If any bit is 0, the item is **definitely not** in the set. If all are 1, it is **probably** in the set (false positives are possible, **false negatives are not**). It cannot delete items (the plain version) and cannot list them.

Sizing for n items and false-positive rate p: **m = -n ln(p) / (ln 2)^2** bits and **k = (m / n) ln 2** hashes. For one million items and 1% false positives: about 9.6 million bits (**1.2 MB**) and 7 hashes. That is roughly **10 bits per item** for 1%, regardless of item size.

**Count-min sketch: "how many times did I see this?"** A small grid of counters with several hash functions. To add, increment one counter per row. To estimate, take the **minimum** across rows. It **never undercounts**, and may overcount slightly due to collisions. Good for **heavy hitters** (top searched terms) in streams.

**HyperLogLog: "how many distinct items?"** Hash each item, and track the longest run of leading zero bits seen. Seeing a hash with 20 leading zeros suggests about 2^20 distinct items were hashed, since such rare patterns need many samples. By splitting the stream into many buckets and averaging, the estimate becomes accurate to about 1 to 2%, using **a few kilobytes**, even for billions of items. Used for "unique visitors" and "distinct queries". Sketches can be **merged** across machines.

**Others to name:** a **cuckoo filter** (a Bloom filter that supports deletes), **MinHash and locality-sensitive hashing** (find near-duplicate documents), **reservoir sampling** (a uniform random sample of a stream of unknown length), and **T-digest** (approximate percentiles).

```python
import hashlib
import math


class Bloom:
    def __init__(self, n_items: int, fp_rate: float) -> None:
        self.m = math.ceil(-n_items * math.log(fp_rate) / (math.log(2) ** 2))
        self.k = max(1, round(self.m / n_items * math.log(2)))
        self.bits = bytearray((self.m + 7) // 8)

    def _positions(self, item: str):
        for seed in range(self.k):
            digest = hashlib.sha256(f"{seed}:{item}".encode()).digest()
            yield int.from_bytes(digest[:8], "big") % self.m

    def add(self, item: str) -> None:
        for pos in self._positions(item):
            self.bits[pos // 8] |= 1 << (pos % 8)

    def might_contain(self, item: str) -> bool:
        return all(self.bits[pos // 8] & (1 << (pos % 8)) for pos in self._positions(item))


bf = Bloom(n_items=1_000_000, fp_rate=0.01)
assert 9_500_000 < bf.m < 9_700_000        # about 9.6 million bits = 1.2 MB
assert bf.k == 7
for url in ["a.com", "b.com", "c.com"]:
    bf.add(url)
assert all(bf.might_contain(u) for u in ["a.com", "b.com", "c.com"])   # no false negatives


class CountMin:
    def __init__(self, width: int = 50, depth: int = 4) -> None:
        self.width, self.depth = width, depth
        self.table = [[0] * width for _ in range(depth)]

    def _col(self, row: int, item: str) -> int:
        digest = hashlib.sha256(f"{row}:{item}".encode()).digest()
        return int.from_bytes(digest[:8], "big") % self.width

    def add(self, item: str, count: int = 1) -> None:
        for row in range(self.depth):
            self.table[row][self._col(row, item)] += count

    def estimate(self, item: str) -> int:
        return min(self.table[row][self._col(row, item)] for row in range(self.depth))


cm = CountMin()
true = {"x": 40, "y": 7, "z": 1}
for key, c in true.items():
    cm.add(key, c)
assert all(cm.estimate(k) >= v for k, v in true.items())     # never undercounts
```

### 4.4 How to think

Ask: **can I tolerate a small, one-sided error?** If a wrong "yes" is cheap (an extra lookup) and a wrong "no" is not allowed, use a **Bloom filter**. If you need approximate counts of many keys, a **count-min sketch**. If you need distinct counts, **HyperLogLog**. If the answer must be exact (money, permissions), do not use these.

### 4.5 Traps

- Using a Bloom filter where a false positive is **harmful** (for security decisions).
- Forgetting that a Bloom filter **fills up**: past its planned n, the false-positive rate rises quickly.
- Expecting to **delete** from a plain Bloom filter.

### 4.6 Interview questions

1. **How do you avoid recrawling a URL cheaply?** (A Bloom filter in front of an exact store, since a "no" is certain and a "yes" is verified.)
2. **How do you count unique visitors per page across a fleet?** (HyperLogLog per page, merged.)
3. **How do you find the top 100 search terms in a stream?** (Count-min sketch plus a heap of candidates.)
4. **Where else do Bloom filters appear?** (LSM stores to skip files, caches to avoid negative lookups, and email or URL safety checks.)

**Recap.** Trade a little accuracy for a lot of memory: Bloom for membership, count-min for frequency, HyperLogLog for distinct counts. Know which direction the error goes.

---

## Chapter 5: IDs and geospatial indexing

### 5.1 Why this matters

"Generate unique IDs across servers" and "find nearby drivers or restaurants" are classic building blocks.

### 5.2 Unique ID generation

Requirements: unique across machines, **roughly time-ordered** (so indexes stay efficient and sorting is cheap), generated **without coordination**, and compact (64 bits is convenient).

| Option | Pros | Cons |
|---|---|---|
| Database auto-increment | simple | single point, hard to scale writes |
| Random UUID (128-bit) | no coordination | large, **not time-ordered**, bad for index locality |
| Time-ordered UUID variants | ordered, no coordination | 128-bit |
| **Snowflake-style** 64-bit | ordered, compact, no coordination | needs machine ids and a sane clock |

**Snowflake layout (typical):** 1 unused bit, **41 bits of milliseconds** since a custom epoch (about 69 years), **10 bits of machine id** (1,024 machines), and **12 bits of sequence** (4,096 ids per millisecond per machine, or about 4 million per second per machine).

```python
class Snowflake:
    def __init__(self, machine: int, epoch_ms: int = 0) -> None:
        assert 0 <= machine < 1024
        self.machine, self.epoch = machine, epoch_ms
        self.last = -1
        self.seq = 0

    def next(self, now_ms: int) -> int:
        if now_ms < self.last:
            raise RuntimeError("clock moved backwards")     # refuse, never reuse
        if now_ms == self.last:
            self.seq += 1
            if self.seq > 4095:
                raise OverflowError("sequence exhausted in this millisecond")
        else:
            self.seq = 0
            self.last = now_ms
        return ((now_ms - self.epoch) << 22) | (self.machine << 12) | self.seq


gen = Snowflake(machine=5, epoch_ms=1000)
a, b, c = gen.next(2000), gen.next(2000), gen.next(2001)
assert a < b < c                                   # time-ordered
assert (a >> 22) == 1000 and ((a >> 12) & 0x3FF) == 5 and (a & 0xFFF) == 0
assert (b & 0xFFF) == 1                            # same millisecond: sequence advances
try:
    gen.next(1999)
    raised = False
except RuntimeError:
    raised = True
assert raised
```

**Problems to mention:** clock going backward (refuse or wait), machine id assignment (a coordination service or configuration), and that **IDs reveal creation time and volume**, which may matter for security.

### 5.3 Geospatial indexing

Question: **find points within a radius** (drivers near a rider, restaurants near a user). Scanning every point is too slow. Index space:

- **Geohash.** Interleave bits of longitude and latitude to produce a short string. **Nearby points share a prefix**, so a prefix query finds a cell, and a longer prefix is a smaller cell. Store points by geohash in an ordinary sorted index. **Edge problem:** two close points on opposite sides of a cell border have different prefixes, so you also query the **neighboring cells**.
- **Quadtree.** Recursively split a region into four quadrants when a cell has too many points. Dense areas (cities) get small cells, empty areas get big ones. Good for **uneven density**, usually in memory.
- **S2 or H3** (cell systems on a sphere or hexagonal grid): uniform cells, good neighbor handling. Name them as production options.
- **Specialized indexes** (R-tree, or the spatial index built into a database) for general shapes.

Precision guide for geohash: 4 characters is a cell of roughly 40 km by 20 km, 5 about 5 km by 5 km, 6 about 1.2 km by 0.6 km, 7 about 150 m by 150 m.

```python
BASE32 = "0123456789bcdefghjkmnpqrstuvwxyz"


def geohash(lat: float, lon: float, precision: int = 5) -> str:
    lat_lo, lat_hi, lon_lo, lon_hi = -90.0, 90.0, -180.0, 180.0
    out, bit, ch, even = [], 0, 0, True
    while len(out) < precision:
        if even:                                   # longitude bit
            mid = (lon_lo + lon_hi) / 2
            if lon >= mid:
                ch, lon_lo = ch * 2 + 1, mid
            else:
                ch, lon_hi = ch * 2, mid
        else:                                      # latitude bit
            mid = (lat_lo + lat_hi) / 2
            if lat >= mid:
                ch, lat_lo = ch * 2 + 1, mid
            else:
                ch, lat_hi = ch * 2, mid
        even = not even
        bit += 1
        if bit == 5:
            out.append(BASE32[ch])
            bit, ch = 0, 0
    return "".join(out)


assert geohash(42.605, -5.603, 5) == "ezs42"                       # a well-known test point
assert geohash(57.64911, 10.40744, 5) == geohash(57.64912, 10.40745, 5)   # close points share a cell
```

**A design for "nearby drivers":** drivers send location updates every few seconds. Keep **current positions in an in-memory store keyed by geohash cell** (a set of driver ids per cell, with a time-to-live so stale drivers drop out). A rider query computes the rider's cell, reads that cell and its eight neighbors, filters by exact distance, and ranks. Updates are frequent and the data is short-lived, so **memory plus a time-to-live fits better than a durable database**. Keep a separate durable log of trips.

### 5.4 Interview questions

1. **How do you generate unique IDs across servers?** (Snowflake-style: time, machine, sequence.)
2. **Why not random UUIDs as primary keys?** (Not ordered, so poor index locality and large size.)
3. **How do you find the nearest drivers?** (Geohash or quadtree cells, query neighbors, filter by distance.)
4. **What about the boundary problem?** (Query adjacent cells.)
5. **Quadtree versus geohash?** (Quadtree adapts to density, geohash is simple and works with ordinary indexes.)

**Recap.** Use time-ordered 64-bit IDs without coordination, and index space by cells, remembering to check neighbors.

---

## Chapter 6: Real-time delivery and content delivery

### 6.1 Why this matters

Chat, notifications, live scores, collaborative apps, and video all need data to reach clients **without the client asking each time**.

### 6.2 Ways to push data to a client

| Technique | How | Use when | Trade-off |
|---|---|---|---|
| **Polling** | client asks every few seconds | rare updates, simplest | wasteful, delayed |
| **Long polling** | server holds the request open until there is data | modest scale, broad compatibility | a request per event, reconnect overhead |
| **Server-sent events (SSE)** | one-way stream over HTTP | token streaming, live feeds, notifications | one direction only |
| **WebSocket** | persistent two-way connection | chat, games, collaboration | stateful connections, harder to scale and load balance |
| **Mobile push** | the OS delivers a notification | the app is closed | not guaranteed, no content guarantees |

### 6.3 Scaling persistent connections

A server can hold tens to hundreds of thousands of idle connections (memory and file descriptors are the limit). Design points:

- **Gateway tier for connections** (stateful) separate from **business logic** (stateless).
- A **connection registry**: which user is connected to which gateway server (a fast store with a time-to-live, refreshed by heartbeats).
- **Pub/sub fan-out**: a message for user U is published to a topic or routed to U's gateway, which writes to the socket. For group chat, deliver to each member's gateway.
- **Heartbeats** detect dead connections. Clients **reconnect with backoff and jitter**, and resume from the last event id (so no gaps).
- **Presence** (online or offline) is high-volume and low-value: use time-to-live keys and do not broadcast every change to everyone (fan out only to people who care, and rate-limit it).
- **Draining on deploys:** tell clients to reconnect gradually, or you cause a **reconnect storm**.
- **Offline users:** store undelivered messages and deliver on reconnect, and send a push notification.

### 6.4 CDN: content delivery network

A CDN is a network of **edge caches near users**. For static assets and video, it removes load from your origin and cuts latency.

- **Pull CDN:** the edge fetches from the origin on a miss and caches by URL (simple, common).
- **Push CDN:** you upload content ahead of time (good for large, predictable assets).
- Control freshness with **cache headers**, **versioned file names** (`app.9f3c.js`), and **purge** APIs.
- **Origin shield:** a mid-tier cache so that many edges do not all hit the origin on a miss.
- **Signed URLs** for private content, with expiry.
- **Video:** the file is split into **segments** of a few seconds at **several bitrates** (adaptive bitrate streaming). The player chooses a bitrate based on bandwidth, and segments are cached by the CDN.

### 6.5 AI-era notes

- **Streaming model output** is SSE-like delivery of tokens (Part 2, Chapter 1), with resume ids.
- **Agent progress** and approvals are **events pushed to the client** (an approval request appears in a staff UI).
- **Do not cache personalized or private model output at a shared edge** unless the key includes the user and tenant.

### 6.6 Interview questions

1. **How would you deliver a chat message to a user connected to a different server?** (A registry plus pub/sub or direct routing to that gateway.)
2. **WebSocket versus SSE versus long polling?** (Two-way versus one-way versus compatibility.)
3. **What is a reconnect storm and how do you prevent it?** (Everyone reconnects at once after a failure: backoff with jitter, gradual draining.)
4. **How does a CDN reduce origin load for video?** (Segments cached at the edge, and a shield layer.)

**Recap.** Separate stateful connection servers from stateless logic, route with a registry and pub/sub, resume with event ids, and use a CDN with versioned assets and segmented video.

---

## Chapter 7: Collaboration: operational transform and CRDTs

### 7.1 Why this matters

Two people editing the same document at once is the hard version of "replicas disagree". It is a classic ("design Google Docs") and increasingly relevant for AI co-editing, where an **agent edits alongside a human**.

### 7.2 The problem

Document "ab". User 1 inserts "X" at position 1 (giving "aXb"). User 2, at the same time, deletes position 1 ("b" is deleted, giving "a"). If each applies the other's operation naively, they diverge. The system needs a rule so that **all replicas converge to the same document** and preserve intent.

### 7.3 Two approaches

**Operational transformation (OT).** A central server orders operations. When an operation arrives that was made against an older version, the server **transforms** it against the operations it missed (shifting positions) before applying. It works well with a central server, but the transformation rules are hard to get right.

**CRDTs (conflict-free replicated data types).** Data structures designed so that **any order of delivery of the same set of operations gives the same result**. For text, each character gets a **unique, ordered identifier** (not a numeric position), so inserts and deletes never conflict on position. Works peer to peer and offline, at the cost of **extra metadata per character** and more memory.

**A tiny CRDT example: a grow-only counter.** Each replica keeps its own count. Merge takes the **maximum per replica**, and the value is the sum. Merging is commutative, associative, and idempotent, so replicas converge regardless of order or duplicates:

```python
def merge(a: dict[str, int], b: dict[str, int]) -> dict[str, int]:
    return {r: max(a.get(r, 0), b.get(r, 0)) for r in a.keys() | b.keys()}


def value(counter: dict[str, int]) -> int:
    return sum(counter.values())


r1 = {"r1": 3}                 # replica 1 counted 3 likes
r2 = {"r2": 5}                 # replica 2 counted 5 likes
assert merge(r1, r2) == merge(r2, r1)                  # order does not matter
assert merge(r1, merge(r2, r1)) == merge(r1, r2)       # duplicates do not matter
assert value(merge(r1, r2)) == 8
```

**Designing the collaborative editor:** clients send operations to a collaboration server over WebSockets. The server assigns order (OT) or relays CRDT updates, **persists an operation log plus periodic snapshots** (so loading does not replay millions of operations), broadcasts to others, and handles **presence and cursors** (ephemeral, not persisted). Permissions are checked **per document on every connection and operation**. Offline edits merge on reconnect.

**AI-era twist:** an AI assistant that edits a document is **another collaborator**. Have it propose **suggestions** (tracked changes) rather than overwriting the text, apply its edits through the **same operation path** (so permissions, history, and undo work), and attribute them to the agent's identity.

### 7.4 Interview questions

1. **How do two users edit the same document at once?** (OT with a central server, or a CRDT with unique character ids.)
2. **OT versus CRDT?** (OT: central, compact, complex rules. CRDT: peer to peer and offline friendly, more metadata.)
3. **How do you store a document with a long history?** (Operation log plus snapshots.)
4. **How do you handle an AI editing assistant?** (A collaborator with its own identity, suggestions mode, same operation path.)

**Recap.** Convergence needs a rule: central ordering and transformation, or data types whose merges always agree.

---

## Chapter 8: A toolbox map: need to tool

When a problem statement contains a **need**, reach for the matching **tool**. Part 8 expands this into a full method.

| Need | Tool | Where |
|---|---|---|
| Reads far exceed writes | cache, replicas, precomputation, CDN | Part 2 Ch. 3 and 5, this part Ch. 6 |
| Writes far exceed reads | queue, log, LSM store, batching | Part 2 Ch. 6, this part Ch. 3 |
| Spike absorption | queue with backpressure and shedding | Part 2 Ch. 6 |
| One hot key | split key, local cache, replicate the hot item | Part 2 Ch. 3 and 5 |
| Data too big for one machine | sharding, consistent hashing | Part 2 Ch. 5 |
| Duplicate requests | idempotency keys | Part 2 Ch. 1 |
| Long-running work | async job, durable workflow | Part 2 Ch. 6 |
| "Have I seen this?" at huge scale | Bloom filter | this part Ch. 4 |
| Distinct counts, top items | HyperLogLog, count-min sketch | this part Ch. 4 |
| Unique ordered IDs | Snowflake-style | this part Ch. 5 |
| Nearby search | geohash, quadtree | this part Ch. 5 |
| Push to clients | SSE, WebSocket, pub/sub | this part Ch. 6 |
| Only one leader or lock | consensus store, lease, fencing token | this part Ch. 2 |
| Multi-service transaction | saga, outbox | Part 3 Ch. 9, this part Ch. 2 |
| Concurrent editing | OT or CRDT | this part Ch. 7 |
| Search quality | inverted index, hybrid, rerank | Part 2 Ch. 4, Part 4 Ch. 2 |
| Cost of model calls | gateway, cache, routing, budgets | Part 4 Ch. 1 and 7 |
| Untrusted text with powerful tools | least privilege, break the trifecta, approvals | Part 2 Ch. 9, Part 4 Ch. 8 |

---

## Checkpoint for Part 6

**Check yourself (answers below).**

1. A database has N = 5 replicas and you choose W = 3. What R is the smallest that guarantees a read sees the latest write?
2. Why do locks need fencing tokens?
3. A write-heavy workload with few reads: B-tree or LSM, and why?
4. You need to know whether a URL has been crawled, using little memory. Which structure, and which error is possible?
5. What does geohash prefix length control, and what edge problem remains?
6. Why are 41 bits of milliseconds roughly 69 years?
7. Which push technique suits streaming LLM tokens to a browser?
8. What property makes a CRDT merge safe?

**Answers.**

1. R + W > N, so R > 2, which means **R = 3** (3 + 3 = 6 > 5).
2. A paused holder can wake up after its lease expired and still write. The resource rejects the lower token.
3. **LSM**: sequential appends and in-memory batching.
4. A **Bloom filter**. It may give a false "yes" (verify against the exact store), never a false "no".
5. Cell size (longer prefix, smaller cell). Close points across a cell border, so query neighbor cells too.
6. 2^41 ms ≈ 2.2 × 10^12 ms ≈ 2.2 × 10^9 s ≈ 69.7 years.
7. **Server-sent events** (one-way over HTTP, with resume ids). WebSockets also work, but are not needed for one-way streaming.
8. Merge is **commutative, associative, and idempotent**, so order and duplicates do not matter.

**Next: Part 7 applies these tools to fourteen more classic problems.**

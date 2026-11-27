# Book P3: Advanced Python

*Book P3 of 4 in the Python series. Read P1 and P2 first. This book is deliberately compact: each chapter gives you the mental model, the working code, and the traps, without the long drills of P1.*

---

## How to use this book

P1 taught the language. P2 taught how to organize and verify code. P3 teaches what you need to run Python **in the real world**: making it fast enough, doing many things at once, calling other services reliably, recording what happens, storing data safely, and shipping it.

**Each chapter has:** why it matters, a "try it first" question, the idea in plain words, worked examples, traps, a few exercises with answers, interview questions, an AI engineering corner, and a recap.

**About the code.** Standard-library blocks end with `assert` lines that state what must be true. Blocks marked `# needs: ...` use a third-party package (`uv add httpx`, for example). Blocks marked `# fragment` are not meant to run alone. Timing and concurrency examples avoid asserting on exact durations, because those vary between machines. Python 3.12 or newer is assumed.

---

## Contents

1. Performance and how CPython works
2. Concurrency: threads and processes
3. `asyncio`
4. Calling other services reliably (HTTP clients)
5. Logging, configuration, and observability
6. Databases and security
7. Packaging, Docker, and shipping
8. Mixed review and mastery checklist

---

## Chapter 1: Performance and how CPython works

### 1.1 Why this matters

"Make it faster" is the most misused instruction in programming. Most slow code is slow for one or two reasons, and guessing which ones wastes days. This chapter gives you the discipline (**measure first**), the tools (timers, profilers, memory tracers), the short list of fixes that account for most speedups, and enough understanding of how CPython works (objects, reference counting, garbage collection) to know *why* those fixes work.

**Try it first.** A script that processes 100,000 records takes 40 seconds. Your colleague says "rewrite it in a faster language." What do you do **first**? (Answer: find out where the 40 seconds go.)

> **Picture: a doctor before surgery.** Never operate on a guess. Run the tests (profile), find the problem, treat that, and re-test.

### 1.2 The performance loop

```text
1. Make it CORRECT (with tests).     2. MEASURE it.     3. Find the HOT SPOT (profile).
4. Fix the biggest cost (algorithm first).     5. MEASURE again.     6. Stop when it is fast enough.
```

**Rule of thumb:** a better **algorithm or data structure** (a set instead of a list scan) gives 100× to 10,000×. Micro-tuning gives 1.1× to 2×. Always try the first kind of fix first.

### 1.3 Measuring

```python
import time
import timeit

start = time.perf_counter()                     # the right clock for durations
total = sum(range(100_000))
elapsed = time.perf_counter() - start
assert elapsed >= 0

seconds = timeit.timeit("sum(range(100))", number=1000)       # repeats the code to average out noise
assert seconds >= 0

# Compare two ways to do the same thing (equal results first, then compare time by hand)
as_list = list(range(2000))
as_set = set(as_list)
assert (1999 in as_list) == (1999 in as_set)
# timeit.timeit("1999 in as_list", globals=globals(), number=10000)   vs   "... in as_set"  -> the set is far faster
```

Remember: timings vary run to run. Repeat, use the **minimum** of several runs for micro-benchmarks, and compare **ratios**, not absolute numbers.

**Profiling** shows *where* time goes:

```python
import cProfile
import io
import pstats


def slow_part():
    return sum(i * i for i in range(20_000))


def fast_part():
    return 1


def work():
    slow_part()
    fast_part()


profiler = cProfile.Profile()
profiler.enable()
work()
profiler.disable()

stream = io.StringIO()
pstats.Stats(profiler, stream=stream).sort_stats("cumulative").print_stats(5)
report = stream.getvalue()
assert "slow_part" in report and "work" in report
```

From a terminal: `python -m cProfile -s cumulative script.py`. Read the columns `ncalls` (how many times), `tottime` (time in the function itself), and `cumtime` (including what it calls). **Fix the function with the largest cumulative time that you can actually change.** (Third-party tools such as `py-spy` profile a running program without changing it, and `scalene` and `line_profiler` give line-level detail.)

**Memory:**

```python
import tracemalloc

tracemalloc.start()
data = [str(i) for i in range(10_000)]
current, peak = tracemalloc.get_traced_memory()
tracemalloc.stop()
assert peak > 0
```

### 1.4 The short list of fixes that matter

| Fix | Example | Typical gain |
|---|---|---|
| **Better data structure** | `x in a_list` in a loop → `x in a_set` | 100× or more |
| **Better algorithm** | nested loops over pairs → one pass with a dictionary; sort + binary search | 10× to 10,000× |
| **Do less work** | don't recompute inside loops (hoist invariants out), stop early (`any`, `next`, `break`), filter before transform | 2× to 100× |
| **Cache repeated results** | `functools.cache` for pure functions; a dictionary for lookups | 10× to 1,000× |
| **Use built-ins and the standard library** | `sum`, `min`, `sorted`, `Counter`, `"".join(parts)`. They run in C | 2× to 50× |
| **Don't build big intermediate lists** | generators; `itertools` | memory, sometimes time |
| **Batch I/O** | one query for 100 rows, not 100 queries; one request with many items | 10× to 100× |
| **Vectorize numeric work** | NumPy arrays instead of Python loops (P4) | 10× to 100× |
| **Parallelize** | threads or `asyncio` for I/O waits; processes for CPU work (next chapters) | up to N× |
| **Change the runtime or write the hot loop in a faster tool** | PyPy, Numba, Cython, Rust extensions | only after everything above |

Typical wins in code you have seen already: string `+=` in a loop (collect pieces, then `"".join`), `list.pop(0)` (use `deque`), and `x in list` (use a set).

```python
# Same result, very different cost
def common_slow(a, b):
    return [x for x in a if x in b]              # `x in b` scans the list b each time: O(len(a) * len(b))

def common_fast(a, b):
    b_set = set(b)                                # build once
    return [x for x in a if x in b_set]           # O(len(a) + len(b))

assert common_slow([1, 2, 3, 4], [3, 4, 5]) == common_fast([1, 2, 3, 4], [3, 4, 5]) == [3, 4]
```

### 1.5 How CPython works (just enough)

- **Everything is an object**: integers, functions, classes. A name is a reference to an object (P1, Chapter 3). Each object carries overhead, which is why a list of a million ints uses far more memory than a C array.
- **Your code is compiled to bytecode**, then executed by a virtual machine. You can look at it:

```python
import dis

def add(a, b):
    return a + b

ops = [ins.opname for ins in dis.get_instructions(add)]
assert "BINARY_OP" in ops
```

- **Reference counting:** every object counts how many names/containers refer to it. When the count reaches zero, the memory is freed **immediately**.

```python
import sys

x = []
base = sys.getrefcount(x)
y = x                                       # another reference
assert sys.getrefcount(x) == base + 1
```

- **The cyclic garbage collector** handles objects that refer to each other (`a.other = b; b.other = a`), which reference counting alone can't free. `gc.collect()` runs it on demand. You rarely need to touch it.
- **Weak references** let you refer to an object *without* keeping it alive (useful for caches):

```python
import weakref

class Thing:
    pass

t = Thing()
ref = weakref.ref(t)
assert ref() is t
del t
assert ref() is None            # in CPython the object is freed as soon as the last strong reference disappears
```

- **Memory shortcuts you can use:** `__slots__` (no per-instance dictionary), generators (no full list), `array`/NumPy for large numeric data, and storing tuples instead of dictionaries for many small records. `sys.getsizeof` reports only an object's **shallow** size.
- **The GIL (global interpreter lock)**, in the standard build, lets only one thread run Python bytecode at a time. That is why threads don't speed up CPU-bound Python (next chapter). Experimental *free-threaded* builds exist, and their status keeps evolving, so check the current documentation before relying on them.
- **Integers cache:** small integers and some strings are reused (this is why `is` on numbers is unreliable. Use `==`).

### 1.6 Traps

Optimizing before measuring or before it is correct; tuning code that runs once; trusting a single timing; measuring with debug prints inside; comparing different work; caching impure functions or unhashable arguments; unbounded caches that grow forever; premature use of threads or C extensions; and "clever" code that nobody can maintain. **Readable and fast enough beats unreadable and fastest.**

### 1.7 Exercises (with answers)

1. A function checks `if word in banned_words` for each of 1 million words, where `banned_words` is a list of 5,000. How do you speed it up? *Answer:* `banned = set(banned_words)` once, outside the loop (about 5,000× fewer comparisons).
2. You profile and find 90% of the time in one function that calls the same pure function with repeated arguments. *Answer:* add `@functools.cache` (or an explicit dictionary).
3. Why is `"".join(parts)` faster than `s += part` in a loop for large inputs? *Answer:* `+=` can copy the growing string every time (quadratic work). `join` computes the total once.

### 1.8 Interview questions

- **How do you find why a Python program is slow?** Measure, profile (`cProfile`, `py-spy`), find the hot function, fix the algorithm or data structure first, then re-measure.
- **What is the GIL?** A lock allowing one thread at a time to execute Python bytecode in standard CPython, so threads don't speed up CPU-bound work. They still help I/O-bound work.
- **How does Python manage memory?** Reference counting frees objects immediately at zero references, plus a cyclic garbage collector for reference cycles.
- **When would you use `__slots__`?** For many small objects, to save memory and prevent stray attributes.
- **`list` vs generator for a large sequence?** A list stores everything. A generator produces items lazily with tiny memory, but can be consumed once.

### 1.9 AI engineering corner

In AI applications the slow step is usually **waiting**: model calls, embedding calls, and database queries take seconds, while your own Python takes milliseconds. So the highest-value optimizations are **doing fewer calls** (cache repeated prompts and embeddings, batch inputs, trim prompts), **doing them concurrently** (the next chapters), and **choosing the right model size for each step**. Measure latency and cost per stage before changing anything. For numeric work (similarity over many vectors), vectorize with NumPy (P4) rather than looping in Python.

### 1.10 Recap

**Measure, profile, fix the biggest cost, re-measure.** Algorithms and data structures beat micro-tuning. Use built-ins, caching, batching, and generators. CPython: objects, bytecode, reference counting plus a cycle collector, and the GIL. Don't optimize what you haven't measured.

---

## Chapter 2: Concurrency: threads and processes

### 2.1 Why this matters

A program that calls 50 web APIs one after another spends nearly all its time **waiting**. Doing the waits at the same time can cut minutes to seconds. Python offers threads, processes, and `asyncio` (next chapter), and picking the wrong one gives you no speedup or subtle bugs. This chapter gives you the decision rule and the safe patterns.

**Try it first.** You must (a) download 100 web pages and (b) compute a heavy mathematical function on 100 big inputs. Do threads help each job? (Answer: (a) yes, because the time is spent waiting; (b) no, because threads share one Python interpreter lock. Use processes for (b).)

> **Picture: a kitchen.** **Concurrency** is one cook handling several dishes by switching while something simmers. **Parallelism** is several cooks working at the same moment. Threads (in standard CPython) are like cooks sharing one stove burner for Python code: they take turns, but they can all *wait* (for the oven, the delivery) at once.

### 2.2 The decision rule

| Your work is… | Examples | Use |
|---|---|---|
| **I/O-bound** (mostly waiting) | HTTP calls, database queries, files | threads, or `asyncio` (Chapter 3) |
| **CPU-bound** (mostly computing) | parsing huge data, image work, heavy math | processes (`multiprocessing`, `ProcessPoolExecutor`), or NumPy and other C code |
| **Many thousands** of simultaneous waits | a server, a crawler | `asyncio` |

### 2.3 Threads

```python
import threading

results = []

def worker(n):
    results.append(n * n)

threads = [threading.Thread(target=worker, args=(i,)) for i in range(4)]
for t in threads:
    t.start()                    # begin running
for t in threads:
    t.join()                     # wait until it finishes
assert sorted(results) == [0, 1, 4, 9]
```

**Shared state needs a lock.** Two threads changing the same value can overwrite each other (a *race condition*):

```python
import threading

counter = 0
lock = threading.Lock()

def work():
    global counter
    for _ in range(1000):
        with lock:                  # only one thread at a time inside this block
            counter += 1

threads = [threading.Thread(target=work) for _ in range(4)]
for t in threads:
    t.start()
for t in threads:
    t.join()
assert counter == 4000
```

Without the lock, `counter += 1` (read, add, write) can interleave between threads and lose updates.

### 2.4 Thread and process pools (the usual tool)

`concurrent.futures` hides the thread bookkeeping:

```python
import time
from concurrent.futures import ThreadPoolExecutor, as_completed


def slow_square(n):
    time.sleep(0.01)                   # pretend to wait on a network call
    return n * n


with ThreadPoolExecutor(max_workers=4) as pool:
    results = list(pool.map(slow_square, range(5)))        # results come back IN ORDER
assert results == [0, 1, 4, 9, 16]

with ThreadPoolExecutor(max_workers=4) as pool:
    futures = {pool.submit(slow_square, n): n for n in range(3)}
    done = {}
    for future in as_completed(futures):                    # as each finishes, in completion order
        done[futures[future]] = future.result()
assert done == {0: 0, 1: 1, 2: 4}


def fails(n):
    raise ValueError(f"bad {n}")

with ThreadPoolExecutor(max_workers=2) as pool:
    future = pool.submit(fails, 1)
    try:
        future.result()                                     # re-raises the worker's exception here
    except ValueError:
        pass
```

For CPU-bound work, swap in `ProcessPoolExecutor`. It starts separate Python processes, each with its own interpreter and lock:

```python
# fragment
from concurrent.futures import ProcessPoolExecutor


def cpu_heavy(n):
    return sum(i * i for i in range(n))


if __name__ == "__main__":                       # REQUIRED on Windows and macOS (processes are "spawned")
    with ProcessPoolExecutor() as pool:
        print(list(pool.map(cpu_heavy, [1_000_000] * 4)))
```

Process-pool rules: the function must be defined at the **top level** of a module (so it can be sent to the other process), arguments and results must be **picklable**, there is a startup and data-copying cost (so each task should be big enough to pay for it), and always use the `__main__` guard.

### 2.5 Queues: a safe way to share work

```python
import queue
import threading

q = queue.Queue()
results = []

def consumer():
    while True:
        item = q.get()
        if item is None:                 # a "stop" signal (sentinel)
            break
        results.append(item * 2)

t = threading.Thread(target=consumer)
t.start()
for i in range(3):
    q.put(i)
q.put(None)
t.join()
assert results == [0, 2, 4]
```

`queue.Queue` is thread-safe. **Prefer passing messages through queues over sharing mutable variables.**

### 2.6 Rules for safe concurrency

1. **Avoid shared mutable state.** If you must share, protect it with a lock or use a thread-safe structure (`queue.Queue`).
2. **Keep tasks independent** and return results rather than mutating globals.
3. **Limit the workers.** `max_workers` of 5 to 20 is typical for network calls. Hundreds of threads can overload the other side (and you may hit rate limits).
4. **Use timeouts** on every external call. A hung call otherwise blocks a worker forever. You **cannot kill a thread** from outside, so design tasks to finish or time out themselves.
5. **Handle exceptions per task.** Collect them and decide what to do. Don't let one failure silently vanish.
6. **Lock ordering:** if code takes two locks, always take them in the same order everywhere, otherwise two threads can wait for each other forever (a *deadlock*).
7. **Respect rate limits.** Parallelism makes it easy to exceed them.

### 2.7 Traps

Using threads for CPU work and expecting speedups; races on shared counters or lists-of-lists; forgetting `join` (the program ends while threads still run); unbounded thread creation; deadlocks; forgetting the `__main__` guard with processes; unpicklable arguments (lambdas, open files); daemon threads killed mid-write; and relying on output order from `as_completed`.

### 2.8 Exercises (with answers)

1. Fetch 20 URLs with a thread pool, limited to 5 workers, collecting results and errors separately. *Answer:* `submit` each URL, loop `as_completed`, and put `future.result()` in a try/except into `results` or `errors`.
2. Why does `list(pool.map(f, items))` keep input order but `as_completed` does not? *Answer:* `map` yields results in submission order. `as_completed` yields futures as they finish.
3. Two threads each do `x += 1` 1 million times with no lock. Is the final value guaranteed to be 2,000,000? *Answer:* no. Updates can be lost. Use a lock, or give each thread its own counter and add them at the end.

### 2.9 Interview questions

- **Threads vs processes?** Threads share memory and are light but are limited by the GIL for CPU work. Processes have separate memory and real parallelism, with higher startup and communication cost.
- **What is a race condition?** A bug where results depend on the timing of concurrent access to shared data. Fix with locks, queues, or by not sharing state.
- **What is a deadlock?** Threads waiting on each other's locks forever. Avoid with consistent lock ordering and timeouts.
- **When do threads help in Python?** When tasks spend time waiting on I/O, because waiting releases the GIL.

### 2.10 AI engineering corner

Calling a model for 1,000 documents one at a time can take an hour. A thread pool (or `asyncio`) with a **concurrency limit** (and retry on rate limits) can finish in minutes. Cap workers to stay inside the provider's rate limits, add a timeout to every call, collect failures separately from successes, and keep results in a thread-safe way (return values, not shared lists). For CPU-heavy steps (parsing big PDFs, local embedding models), use processes.

### 2.11 Recap

**I/O-bound → threads or asyncio. CPU-bound → processes.** Use `ThreadPoolExecutor`/`ProcessPoolExecutor`, queues for sharing, locks when you must mutate shared state. Always set timeouts and worker limits, handle exceptions per task, and use the `__main__` guard with processes.

---

## Chapter 3: `asyncio`

### 3.1 Why this matters

`asyncio` is Python's way to wait on **thousands** of things at once on a single thread, with explicit switching points. It is the foundation of modern async web frameworks (FastAPI), async HTTP clients, and streaming model clients. The concept is small, and the traps (forgetting `await`, blocking the loop) are well known.

**Try it first.** Three tasks each take 1 second of waiting. Done one after another it takes 3 seconds. With `asyncio`, how long should it take, and what does the program have to do at each wait? (About 1 second: at each wait, it must say "I'm waiting, run something else".)

> **Picture: one chef, many pots.** The chef never stands staring at one pot. When a pot needs time (`await`), the chef moves to another. Everything happens on **one thread**, switching only at the points you mark with `await`.

### 3.2 The basics

```python
import asyncio


async def greet(name, delay):
    await asyncio.sleep(delay)            # "pause me here, let others run"
    return f"hello {name}"


async def main():
    return await asyncio.gather(greet("a", 0.02), greet("b", 0.01))    # run both concurrently


assert asyncio.run(main()) == ["hello a", "hello b"]         # gather keeps argument order
```

- `async def` defines a **coroutine function**. Calling it returns a coroutine object. **It does not run yet.**
- `await x` runs the coroutine `x` and pauses the current one until it finishes, letting others run meanwhile.
- `asyncio.run(main())` starts the event loop, runs `main`, and closes the loop. Use it **once**, at the top.
- `await` only works inside `async def`.

#### Tasks and `TaskGroup`

```python
import asyncio


async def work(name, delay):
    await asyncio.sleep(delay)
    return name


async def main():
    async with asyncio.TaskGroup() as group:             # structured concurrency (Python 3.11+)
        t1 = group.create_task(work("a", 0.01))
        t2 = group.create_task(work("b", 0.01))
    return [t1.result(), t2.result()]                    # all tasks are finished when the block exits


assert asyncio.run(main()) == ["a", "b"]
```

A `TaskGroup` waits for all its tasks, and if one fails it **cancels the rest and raises**. That is safer than loose `create_task` calls.

#### Timeouts and cancellation

```python
import asyncio


async def main():
    try:
        async with asyncio.timeout(0.01):                # Python 3.11+
            await asyncio.sleep(1)
    except TimeoutError:
        return "timed out"


assert asyncio.run(main()) == "timed out"
```

A cancelled task receives `asyncio.CancelledError` at its `await`. **Don't swallow it**: let it propagate (do cleanup in `finally`).

#### Limiting concurrency with a semaphore

```python
import asyncio


async def fetch(i, sem, active, peak):
    async with sem:                                      # at most N tasks inside at once
        active.append(i)
        peak.append(len(active))
        await asyncio.sleep(0.01)
        active.remove(i)
        return i


async def main():
    sem = asyncio.Semaphore(2)
    active, peak = [], []
    results = await asyncio.gather(*(fetch(i, sem, active, peak) for i in range(6)))
    return results, max(peak)


results, peak = asyncio.run(main())
assert results == list(range(6)) and peak <= 2
```

This is the standard pattern for "call an API 1,000 times, but at most 10 at once".

#### Handling errors in a batch

```python
import asyncio


async def maybe_fail(i):
    if i == 1:
        raise ValueError("bad")
    return i


async def main():
    return await asyncio.gather(*(maybe_fail(i) for i in range(3)), return_exceptions=True)


results = asyncio.run(main())
assert results[0] == 0 and isinstance(results[1], ValueError) and results[2] == 2
```

`return_exceptions=True` returns exceptions as values instead of raising at the first failure, so you can process the successes and report the failures.

#### Calling blocking code

Anything slow and **non-async** (a `requests` call, a file read, heavy CPU work, `time.sleep`) **freezes the entire loop**. Move it to a thread:

```python
import asyncio
import time


def blocking(x):
    time.sleep(0.01)
    return x * 2


async def main():
    return await asyncio.to_thread(blocking, 21)          # runs in a worker thread, the loop stays free


assert asyncio.run(main()) == 42
```

#### Async iteration, context managers, and queues

```python
import asyncio


async def ticker(n):                                      # an async generator
    for i in range(n):
        await asyncio.sleep(0)
        yield i


async def producer(q):
    for i in range(3):
        await q.put(i)
    await q.put(None)                                     # sentinel


async def consumer(q, out):
    while (item := await q.get()) is not None:
        out.append(item * 10)


async def main():
    ticks = [i async for i in ticker(3)]                  # "async for" / async comprehension
    q, out = asyncio.Queue(), []
    await asyncio.gather(producer(q), consumer(q, out))
    return ticks, out


assert asyncio.run(main()) == ([0, 1, 2], [0, 10, 20])
```

`async with` works with async context managers (HTTP clients, database connections), and `contextlib.asynccontextmanager` makes one from an async generator.

#### A retry with backoff, async version

```python
import asyncio


async def retry_async(func, attempts=3, base_delay=0.0, sleep=asyncio.sleep):
    for attempt in range(1, attempts + 1):
        try:
            return await func()
        except ConnectionError:
            if attempt == attempts:
                raise
            await sleep(base_delay * 2 ** (attempt - 1))


calls = {"n": 0}

async def flaky():
    calls["n"] += 1
    if calls["n"] < 3:
        raise ConnectionError("temporary")
    return "ok"


assert asyncio.run(retry_async(flaky)) == "ok" and calls["n"] == 3
```

### 3.3 When to use what

| Situation | Choice |
|---|---|
| A few blocking calls in a normal script | `ThreadPoolExecutor` |
| Many concurrent network calls, or a web server | `asyncio` with an async client |
| CPU-heavy work | `ProcessPoolExecutor` (or `asyncio.to_thread` won't help for CPU. Use processes) |
| Existing blocking libraries | `asyncio.to_thread`, or threads |

**Async is viral:** to `await` something, the caller must be `async` too. Keep an async program async from the entry point down, and wrap blocking calls with `to_thread`.

### 3.4 Traps

- **Forgetting `await`:** the coroutine never runs (you get a "coroutine was never awaited" warning) and you hold a coroutine object instead of a result.
- **Blocking the loop** (`time.sleep`, `requests.get`, heavy loops): everything else freezes.
- **Fire-and-forget tasks:** `asyncio.create_task(...)` with no reference can be garbage collected mid-run. Keep references, or use a `TaskGroup`.
- **Swallowing `CancelledError`.**
- **Calling `asyncio.run` inside a running loop** (notebooks, async frameworks). Use `await`.
- **Sharing mutable state** across tasks without thinking. It is safer than threads (switches happen only at `await`), but logic can still interleave.
- **Unbounded concurrency** (`gather` over 100,000 items) overwhelming a service or your memory. Use a semaphore or batches.
- **Debug:** `asyncio.run(main(), debug=True)` reports slow callbacks and never-awaited coroutines.

### 3.5 Exercises (with answers)

1. Run 5 tasks that each `await asyncio.sleep(0.01)` and show they finish together, not one after another (compare `gather` with a plain loop of awaits). *Answer:* the loop of awaits takes about 5 × 0.01 s, `gather` about 0.01 s. (Measure it with `perf_counter`, and compare ratios.)
2. Write `gather_limited(coros, limit)` that runs coroutine functions with at most `limit` at once. *Answer:* create a `Semaphore(limit)`, wrap each coroutine in `async with sem:`, and `gather`.
3. Why does `time.sleep(1)` inside an `async def` hurt? *Answer:* it blocks the single thread, so no other task can run for that second. Use `await asyncio.sleep(1)`.

### 3.6 Interview questions

- **What is the event loop?** The scheduler that runs coroutines, switching between them at `await` points on one thread.
- **`async`/`await` vs threads?** Async switches cooperatively at explicit `await`s on one thread (cheap, scales to thousands of tasks, but any blocking call freezes everything). Threads switch preemptively and can run blocking code, with more overhead and race risks.
- **What does `gather` do?** Runs awaitables concurrently and returns results in argument order (optionally returning exceptions instead of raising).
- **How do you run blocking code from async code?** `await asyncio.to_thread(func, ...)`.
- **What is a `TaskGroup`?** A structured way to run tasks together, waiting for all and cancelling the rest on failure.

### 3.7 AI engineering corner

Model clients and web frameworks are async. Typical patterns: **fan out** many model or embedding calls with a semaphore; **stream** a reply with `async for chunk in stream`; **race** with timeouts so one slow call doesn't hold up the user; **run tools concurrently** when an agent requests several independent ones; and **wrap blocking SDK calls** with `to_thread`. Always bound concurrency, always set timeouts, and always retry only transient errors.

### 3.8 Recap

`async def` makes a coroutine, `await` pauses it, `asyncio.run` starts the loop once. Use `gather`/`TaskGroup` for concurrency, `timeout` for deadlines, a `Semaphore` for limits, `to_thread` for blocking code, and don't swallow cancellation. Never block the loop, and never forget `await`.

---

## Chapter 4: Calling other services reliably (HTTP clients)

### 4.1 Why this matters

Nearly every real program talks to something over a network: a weather API, a payment provider, a model provider. Networks are slow, flaky, and rate-limited, and calls can hang, fail halfway, or succeed twice. A script that ignores this works on your laptop and fails in production. This chapter shows how to call services **defensively**: timeouts, retries only when sensible, clear handling of status codes, and tests that need no network.

*Install:* `uv add httpx` (the modern client with sync and async APIs). The `requests` library is similar for synchronous code. Everything below applies to both.

**Try it first.** Your code calls an API with `requests.get(url)` and no other arguments. List three ways it can go wrong in production. (A hung connection that never returns, a `429` or `503` that you treat as success, an exception you don't catch, a response that isn't JSON.)

> **Picture: phoning a busy office.** Decide how long you'll wait on hold (**timeout**), whether to call back (**retry**) and how long to wait before calling again (**backoff**), what to do if they say "call later" (**rate limit**), and don't call five hundred times at once (**concurrency limit**).

### 4.2 The basics

```python
# needs: httpx
import httpx

# A "mock transport" answers requests in-process, so this example needs no network.
def handler(request: httpx.Request) -> httpx.Response:
    if request.url.path == "/items":
        return httpx.Response(200, json={"items": [1, 2, 3]})
    return httpx.Response(404, json={"error": "not found"})


client = httpx.Client(transport=httpx.MockTransport(handler), base_url="https://api.test")

response = client.get("/items", params={"limit": 3}, headers={"Accept": "application/json"})
assert response.status_code == 200
assert response.json() == {"items": [1, 2, 3]}
assert client.get("/nope").status_code == 404

try:
    client.get("/nope").raise_for_status()               # turns 4xx and 5xx into an exception
except httpx.HTTPStatusError as err:
    assert err.response.status_code == 404
```

With a real server, you write `httpx.Client(base_url="https://...", timeout=10.0)`. Key ideas:

- **Reuse one `Client`** (a connection pool) for many requests, and close it (`with httpx.Client() as client:`).
- **Always set a timeout.** Without one, a stuck connection can wait forever. `httpx` has a default of a few seconds, but set it deliberately (for example `timeout=httpx.Timeout(30.0, connect=5.0)`). Slow model replies need longer read timeouts.
- **Check the status.** A `200` means success. `4xx` means *you* did something wrong (don't retry, except `429`). `5xx` means the *server* had a problem (often worth retrying).
- **`.json()` can fail** (invalid JSON). Validate the shape afterwards (P2, Chapter 10).
- **Send secrets in headers** (`Authorization: Bearer ...`) loaded from configuration, and never log them.

### 4.3 Which failures to retry

| Outcome | Meaning | Retry? |
|---|---|---|
| connection error, timeout | network trouble | **yes**, with backoff |
| `429` Too Many Requests | rate limited | **yes**, wait as long as `Retry-After` says (or back off) |
| `500`, `502`, `503`, `504` | server trouble | **yes**, a limited number of times |
| `400`, `401`, `403`, `404`, `422` | your request is wrong | **no**: fix it. Retrying repeats the failure |
| `2xx` | success | done |

**Idempotency:** retrying is only safe if repeating the request has the same effect as doing it once. `GET` is. A `POST` that creates an order or sends an email is not, unless the API supports an **idempotency key**. Never blindly retry non-idempotent calls.

### 4.4 A robust retry helper (testable with no network)

```python
# needs: httpx
import time
import httpx

RETRYABLE_STATUS = {429, 500, 502, 503, 504}


def get_with_retries(client, url, attempts=3, sleep=time.sleep):
    for attempt in range(1, attempts + 1):
        try:
            response = client.get(url)
        except (httpx.TimeoutException, httpx.TransportError):
            if attempt == attempts:
                raise
            sleep(2 ** (attempt - 1))                          # 1s, 2s, 4s ... (exponential backoff)
            continue
        if response.status_code not in RETRYABLE_STATUS or attempt == attempts:
            response.raise_for_status()                         # raises for non-retryable errors and for the last failure
            return response
        sleep(float(response.headers.get("Retry-After", 2 ** (attempt - 1))))


calls = {"n": 0}

def flaky(request):
    calls["n"] += 1
    if calls["n"] < 3:
        return httpx.Response(503)
    return httpx.Response(200, json={"ok": True})


client = httpx.Client(transport=httpx.MockTransport(flaky))
waits = []
response = get_with_retries(client, "https://x.test/a", sleep=waits.append)      # a fake sleep records the delays
assert response.json() == {"ok": True}
assert calls["n"] == 3 and waits == [1, 2]
```

Improve it in real use with **jitter** (a little random variation so many clients don't retry in lockstep) and a **maximum total time**. Because `sleep` is injected, the test runs instantly.

### 4.5 Pagination, streaming, and async

**Pagination** is a generator (P2, Chapter 6):

```python
def paginate(fetch_page):
    page = 1
    while True:
        items = fetch_page(page)
        if not items:
            return
        yield from items
        page += 1

pages = {1: ["a", "b"], 2: ["c"]}
assert list(paginate(lambda n: pages.get(n, []))) == ["a", "b", "c"]
```

**Streaming** (a long reply read as it arrives, as with model output) uses `client.stream(...)` in a `with` block and iterates the lines or chunks, so you can show progressive output and stop early:

```python
# fragment
with client.stream("POST", "/chat", json={"prompt": "hi"}) as response:
    response.raise_for_status()
    for line in response.iter_lines():
        handle(line)
```

**Async** is the same, with `async with httpx.AsyncClient() as client:` and `await client.get(...)`, combined with a semaphore (Chapter 3) to cap concurrency:

```python
# fragment
async def fetch_all(urls, limit=10):
    sem = asyncio.Semaphore(limit)
    async with httpx.AsyncClient(timeout=30) as client:
        async def one(url):
            async with sem:
                response = await client.get(url)
                response.raise_for_status()
                return response.json()
        return await asyncio.gather(*(one(u) for u in urls), return_exceptions=True)
```

### 4.6 Designing a client wrapper

Wrap each external service in **your own small class** (an adapter, P2 Chapter 11) rather than scattering raw HTTP calls:

```python
# fragment
class WeatherClient:
    def __init__(self, base_url, api_key, client=None):
        self._client = client or httpx.Client(base_url=base_url, timeout=10)
        self._headers = {"Authorization": f"Bearer {api_key}"}

    def forecast(self, city: str) -> Forecast:               # returns a validated model, not raw JSON
        response = get_with_retries(self._client, f"/forecast?city={city}")
        return Forecast.model_validate(response.json())
```

Benefits: one place for timeouts, retries, authentication, and parsing; a clear error type for callers; and a `client=` parameter lets tests inject a `MockTransport`.

### 4.7 Traps

No timeout; retrying non-idempotent calls; retrying `4xx` errors; treating any response as success without `raise_for_status`; ignoring `Retry-After`; unbounded concurrency; building query strings by string formatting (use `params=`); logging secrets or full request bodies; creating a new client for every request (slow); calling `.json()` without handling invalid JSON; and tests that hit the real network.

### 4.8 Exercises (with answers)

1. Write a test using `MockTransport` that returns `429` with `Retry-After: 3` once, then `200`. Assert the fake `sleep` received `3.0`. *Answer:* `httpx.Response(429, headers={"Retry-After": "3"})` then `200`, and `waits == [3.0]` with the helper above.
2. Why shouldn't you retry a `404`? *Answer:* the resource doesn't exist, and asking again won't change that.
3. How do you make a retried `POST` safe? *Answer:* send an **idempotency key** that the server uses to recognize repeats, or check whether the first attempt succeeded before retrying.

### 4.9 Interview questions

- **What do you do when an API is flaky?** Timeouts, limited retries with exponential backoff and jitter, retrying only transient errors, respecting `Retry-After`, idempotency, and good logging.
- **Why use a `Client` instead of calling `get` each time?** Connection reuse (speed), shared configuration, and cleaner resource management.
- **What does `raise_for_status` do?** Raises an error for 4xx/5xx responses so failures aren't silently treated as data.
- **How do you test code that calls an API?** Inject the client and use a mock transport or fake. Test success, error statuses, retries, and malformed bodies, with no real network.

### 4.10 AI engineering corner

Model APIs are exactly this: slow (seconds), rate-limited (`429`), occasionally overloaded (`5xx`), and billed per call. Wrap each provider in an adapter with timeouts, retries on transient errors, `Retry-After` handling, and usage logging. Use **streaming** to show progress and to stop early. Cap concurrency to stay within provider limits. Never retry a request that may have charged you without thinking about idempotency, and never put an API key in logs or error messages. Validate every response body.

### 4.11 Recap

**Timeouts always. Retry only transient failures, with backoff and a cap. Respect `Retry-After`. Check statuses. Mind idempotency. Reuse clients. Wrap services in adapters. Test with mock transports. Never log secrets.**

---

## Chapter 5: Logging, configuration, and observability

### 5.1 Why this matters

When something goes wrong in production, you can't attach a debugger. All you have is what the program **recorded**. **Observability** is designing your program so you can answer "what happened, to whom, how long did it take, and why did it fail?" from its logs, metrics, and traces. Together with clean configuration, it is what makes a program operable by someone who isn't you, at 3 a.m.

**Try it first.** A user says "my request failed around 14:05." What would you need to have logged to find that exact request among 100,000? (A timestamp, a **request id**, the user or tenant, the inputs' sizes or ids, the outcome, and the duration.)

> **Picture: an aircraft's flight recorder.** You don't know in advance what you will need to investigate. So you record the right things, consistently, and keep them where they can be found.

### 5.2 Logging done properly

```python
import io
import logging

stream = io.StringIO()                                    # captured here so we can check the output
handler = logging.StreamHandler(stream)
handler.setFormatter(logging.Formatter("%(levelname)s %(name)s: %(message)s"))

logger = logging.getLogger("billing")                     # one logger per module: getLogger(__name__)
logger.setLevel(logging.INFO)
logger.addHandler(handler)
logger.propagate = False

logger.info("charged %s cents to %s", 1250, "user-7")     # pass values as arguments: formatted lazily
logger.debug("hidden: below INFO")
try:
    1 / 0
except ZeroDivisionError:
    logger.exception("charge failed")                      # message PLUS the full traceback

text = stream.getvalue()
assert "INFO billing: charged 1250 cents to user-7" in text
assert "hidden" not in text
assert "ERROR billing: charge failed" in text and "ZeroDivisionError" in text
logger.removeHandler(handler)
```

**The structure:** *loggers* (named, per module) produce records; *handlers* send them somewhere (the console, a file, a service); *formatters* shape them; *levels* filter them (`DEBUG < INFO < WARNING < ERROR < CRITICAL`).

**Rules:**
- **Libraries** create loggers and log. **Applications** configure handlers and levels once, at startup (`logging.basicConfig(...)` or `logging.config.dictConfig(...)`).
- **Use `logger.info("... %s", value)`**, not f-strings, so formatting is skipped when the level is off.
- **`logger.exception(...)`** inside an `except` records the traceback.
- **Levels:** `INFO` for normal milestones, `WARNING` for recoverable oddities (a retry), `ERROR` for failed operations, `DEBUG` for details.
- **Never log secrets or personal data.** Redact or omit them.
- In containers, log to **standard output** and let the platform collect it.

### 5.3 Structured logs (machine-readable)

Plain text is hard to search. Logging one **JSON object per line** lets tools filter by field:

```python
import io
import json
import logging


class JsonFormatter(logging.Formatter):
    def format(self, record):
        payload = {"level": record.levelname, "logger": record.name, "message": record.getMessage()}
        payload.update(getattr(record, "context", {}))                 # extra fields passed by the caller
        if record.exc_info:
            payload["exception"] = self.formatException(record.exc_info)
        return json.dumps(payload)


stream = io.StringIO()
handler = logging.StreamHandler(stream)
handler.setFormatter(JsonFormatter())
log = logging.getLogger("svc")
log.setLevel(logging.INFO)
log.addHandler(handler)
log.propagate = False

log.info("request done", extra={"context": {"request_id": "r1", "ms": 12}})
record = json.loads(stream.getvalue())
assert record == {"level": "INFO", "logger": "svc", "message": "request done", "request_id": "r1", "ms": 12}
log.removeHandler(handler)
```

### 5.4 Correlation: one id across a whole request

Pass a **request id** through every log line without threading it through every function, using `contextvars` (it works correctly with threads and `asyncio`):

```python
import contextvars
import io
import logging

request_id = contextvars.ContextVar("request_id", default="-")


class RequestIdFilter(logging.Filter):
    def filter(self, record):
        record.request_id = request_id.get()
        return True


stream = io.StringIO()
handler = logging.StreamHandler(stream)
handler.setFormatter(logging.Formatter("%(request_id)s | %(message)s"))
handler.addFilter(RequestIdFilter())
log = logging.getLogger("web")
log.setLevel(logging.INFO)
log.addHandler(handler)
log.propagate = False

log.info("before")
token = request_id.set("req-42")
log.info("handling")
request_id.reset(token)
log.info("after")

assert stream.getvalue().splitlines() == ["- | before", "req-42 | handling", "- | after"]
log.removeHandler(handler)
```

### 5.5 Metrics and traces (the other two pillars)

| Signal | What it is | Answers |
|---|---|---|
| **Logs** | discrete events with details | "what happened to this request?" |
| **Metrics** | numbers over time: counters, gauges, histograms | "how many errors per minute? what is p95 latency?" |
| **Traces** | the path of one request through stages (spans, with timings) | "where did the time go?" |

Use **percentiles, not averages**, for latency: the average hides the slow tail. A tiny in-process example:

```python
import statistics

latencies_ms = [50, 52, 49, 51, 53, 48, 50, 900]            # one very slow request
assert statistics.mean(latencies_ms) > 100                   # the mean (about 157) is dragged far above the typical 50
assert statistics.median(latencies_ms) == 50.5               # the median shows the typical case
assert max(latencies_ms) == 900                              # the tail shows the problem
```

For real systems use a standard (OpenTelemetry) and a backend that collects them. The habits matter more than the tool: **name your stages, time them, count errors by type, and carry ids across calls.**

### 5.6 Configuration

Separate **code** (which doesn't change per environment) from **configuration** (which does: keys, URLs, limits, model names).

- **Layers:** defaults in code → config file → **environment variables** → command-line flags. Later layers override earlier ones.
- **Validate at startup** (Pydantic settings, P2 Chapter 10) and fail with a clear message.
- **Secrets** (keys, passwords) come from the environment or a secret manager, never from the repository, and are never logged. Use `SecretStr`.
- **Keep one settings object** and pass it down. Don't read `os.environ` all over the code.
- **Feature flags** (booleans in config) allow turning a feature on or off without redeploying.

### 5.7 Traps

`print` instead of logging; logging secrets or whole prompts and personal data; f-strings in log calls; configuring logging inside library code; duplicate log lines from configuring handlers twice; swallowing exceptions without logging; too much `DEBUG` noise in production; no request ids; logging only successes; reading averages instead of percentiles; and hard-coded configuration.

### 5.8 Exercises (with answers)

1. Add a `duration_ms` field to the structured log line using a timing context manager (P2, Chapter 8). *Answer:* time the block with `perf_counter`, then `log.info("done", extra={"context": {"duration_ms": ...}})` in the exit.
2. How would you make sure an API key never appears in logs? *Answer:* store it as `SecretStr`, never format it into messages, redact `Authorization` headers when logging requests, and add a logging filter that masks known secret patterns as a backstop.
3. Why prefer `logger.info("x=%s", x)` to `logger.info(f"x={x}")`? *Answer:* the formatting only happens if the level is enabled, and log systems can group messages by their template.

### 5.9 Interview questions

- **How is logging better than `print`?** Levels, timestamps, formatters, handlers (files and services), per-module control, and traceback support, all configurable without changing the code.
- **What are the three pillars of observability?** Logs, metrics, and traces.
- **Why use percentiles for latency?** Averages hide slow outliers. p95/p99 show what unlucky users experience.
- **How do you correlate logs across a request?** Generate a request id at the entry point, store it in a `contextvar`, and attach it to every log record.
- **Where should configuration and secrets live?** Environment or a secret manager, validated at startup, not in code or Git.

### 5.10 AI engineering corner

For every model call, record: a **request id**, the **model name and parameters**, the **prompt version** (not necessarily the full text), **input and output token counts**, **latency**, **cost**, **retries**, and the **outcome**. Trace each stage (retrieve, rank, generate, validate, tool call) as a span, so you can see where time and money go. Store traces and evaluation results as JSON Lines. Redact personal data and secrets. These records are also the raw material for your evaluation datasets: real failures become regression tests.

### 5.11 Recap

**Log with levels, per-module loggers, structured fields, and request ids. Use percentiles. Separate configuration from code, validate it at startup, keep secrets out of logs and Git.** Logs say what happened, metrics say how much, traces say where the time went.

---

## Chapter 6: Databases and security

### 6.1 Why this matters

Almost every application stores data, and almost every data breach starts with a handful of preventable mistakes: building SQL from strings, trusting user input, storing passwords badly, leaking secrets. This chapter teaches the database basics with the standard-library `sqlite3` (a full SQL database in one file, perfect for learning, tools, caches, and experiment results), and then the security habits that apply to any Python code.

**Try it first.** A search box passes the user's text into `f"SELECT * FROM users WHERE name = '{name}'"`. What happens if the user types `x' OR '1'='1`? (Every user is returned. This is **SQL injection**.)

### 6.2 SQL from Python

```python
import sqlite3

conn = sqlite3.connect(":memory:")                         # or a file path like "app.db"
conn.execute("PRAGMA foreign_keys = ON")
conn.execute("CREATE TABLE users (id INTEGER PRIMARY KEY, name TEXT NOT NULL, role TEXT NOT NULL)")
conn.executemany("INSERT INTO users (name, role) VALUES (?, ?)", [("ada", "admin"), ("bob", "user")])

rows = conn.execute("SELECT name, role FROM users ORDER BY name").fetchall()
assert rows == [("ada", "admin"), ("bob", "user")]

conn.row_factory = sqlite3.Row                              # rows you can read by column name
row = conn.execute("SELECT * FROM users WHERE name = ?", ("ada",)).fetchone()
assert row["role"] == "admin"
```

**Placeholders (`?`) are not optional. They separate the SQL from the data**:

```python
import sqlite3

conn = sqlite3.connect(":memory:")
conn.execute("CREATE TABLE users (id INTEGER PRIMARY KEY, name TEXT)")
conn.executemany("INSERT INTO users (name) VALUES (?)", [("ada",), ("bob",)])

evil = "x' OR '1'='1"

unsafe = conn.execute(f"SELECT name FROM users WHERE name = '{evil}'").fetchall()
assert len(unsafe) == 2                     # injection: the condition became true for every row

safe = conn.execute("SELECT name FROM users WHERE name = ?", (evil,)).fetchall()
assert safe == []                           # treated purely as a (non-matching) value
```

**Never build SQL with f-strings, `+`, or `%` using outside values.** (Table and column names can't be parameters, so choose them from a fixed allow-list.) Every database library supports placeholders (`?`, `%s`, or `:name` depending on the driver).

### 6.3 Transactions

A **transaction** groups changes so they all happen or none do:

```python
import sqlite3

conn = sqlite3.connect(":memory:")
conn.execute("CREATE TABLE accounts (name TEXT PRIMARY KEY, cents INTEGER NOT NULL CHECK (cents >= 0))")
conn.executemany("INSERT INTO accounts VALUES (?, ?)", [("ada", 1000), ("bob", 0)])
conn.commit()


def transfer(conn, src, dst, cents):
    with conn:                                                  # commits on success, rolls back on any exception
        conn.execute("UPDATE accounts SET cents = cents - ? WHERE name = ?", (cents, src))
        conn.execute("UPDATE accounts SET cents = cents + ? WHERE name = ?", (cents, dst))


transfer(conn, "ada", "bob", 300)
assert dict(conn.execute("SELECT name, cents FROM accounts")) == {"ada": 700, "bob": 300}

try:
    transfer(conn, "ada", "bob", 5000)                          # the CHECK constraint fails halfway
except sqlite3.IntegrityError:
    pass
assert dict(conn.execute("SELECT name, cents FROM accounts")) == {"ada": 700, "bob": 300}      # rolled back
```

Design tables with **constraints** (`NOT NULL`, `UNIQUE`, `CHECK`, foreign keys) so the database itself refuses bad data, and add an **index** on columns you search by.

For bigger systems you will use PostgreSQL with a driver or an ORM (SQLAlchemy), plus migrations to evolve the schema. The principles (placeholders, transactions, constraints, indexes) are identical. Hide the storage behind a **repository** class (P2, Chapter 11) so the rest of your code doesn't care.

### 6.4 Security habits for Python code

**Injection is the central idea:** *untrusted data must never be interpreted as code or commands.*

| Threat | Don't | Do |
|---|---|---|
| **SQL injection** | f-strings in queries | placeholders / ORM |
| **Command injection** | `os.system(f"convert {name}")`, `subprocess(..., shell=True)` with user text | `subprocess.run([...list...], check=True)`; validate arguments |
| **Code execution** | `eval`, `exec`, `pickle.load` on untrusted data | parse with `json`, validate with Pydantic |
| **Path traversal** | `open(base + user_path)` (`"../../etc/passwd"`) | resolve and check the path stays inside the base folder |
| **Secrets leakage** | keys in code, Git, logs, error messages | environment or secret manager, `SecretStr`, redaction |
| **Weak passwords storage** | plain text, or a fast hash (`md5`, `sha256`) | a slow salted function (`scrypt`, `argon2`, `bcrypt`) |
| **Untrusted dependencies** | installing random packages, typo-squatted names | few well-known dependencies, a lock file, `pip-audit` |
| **Prompt injection** *(AI)* | treating retrieved text or tool output as trusted instructions | keep untrusted text clearly separated, limit tool permissions, validate outputs |

```python
import tempfile
from pathlib import Path


def safe_join(base, user_path):
    base = Path(base).resolve()
    target = (base / user_path).resolve()
    if not target.is_relative_to(base):                         # Python 3.9+
        raise ValueError("path escapes the base directory")
    return target


with tempfile.TemporaryDirectory() as tmp:
    assert safe_join(tmp, "notes/a.txt") == Path(tmp).resolve() / "notes" / "a.txt"
    try:
        safe_join(tmp, "../outside.txt")
    except ValueError:
        pass
```

```python
import hashlib
import hmac
import os


def hash_password(password, salt=None):
    salt = salt or os.urandom(16)                                # a unique random salt per password
    digest = hashlib.scrypt(password.encode(), salt=salt, n=2**14, r=8, p=1)
    return salt, digest


def verify_password(password, salt, expected):
    candidate = hashlib.scrypt(password.encode(), salt=salt, n=2**14, r=8, p=1)
    return hmac.compare_digest(candidate, expected)              # constant-time comparison


salt, digest = hash_password("correct horse")
assert verify_password("correct horse", salt, digest)
assert not verify_password("wrong", salt, digest)
```

(In production prefer a maintained library such as `argon2-cffi` or `bcrypt`, and never invent your own scheme.)

**More habits:** validate input **at the boundary** (type, length, range, allowed values); apply **least privilege** (a database user that can only read what it needs; an agent tool that can only do one narrow thing); keep error messages **generic for users, detailed in logs**; **rate-limit** public endpoints; keep software **updated**; and write **tests for the abuse cases**, not just the happy path.

### 6.5 Traps

String-built SQL; trusting `Content-Type`, file names, or any client-supplied value; `shell=True`; `pickle` or `eval` on outside data; secrets in code or in committed `.env` files; logging request bodies with passwords or keys; catching exceptions and returning internal details to the user; storing passwords with a fast hash; and assuming "it's an internal tool" means "it's safe".

### 6.6 Exercises (with answers)

1. Write `get_user(conn, name)` that is safe against injection and returns `None` if not found. *Answer:* `row = conn.execute("SELECT * FROM users WHERE name = ?", (name,)).fetchone()` and return `row` (which is `None` when there is no match).
2. A table name comes from the user (`"users"` or `"orders"`). How do you query it safely? *Answer:* placeholders can't hold identifiers, so check it against an allow-list (`if table not in {"users", "orders"}: raise ValueError`) before formatting it into the SQL.
3. Why is `sha256(password)` not good enough? *Answer:* it is fast, so attackers can test billions of guesses per second, and without a per-user salt identical passwords hash identically. Use a deliberately slow, salted algorithm.

### 6.7 Interview questions

- **What is SQL injection and how do you prevent it?** Untrusted input altering the structure of a query. Prevent it with parameterized queries (or an ORM), never string-built SQL, plus least-privilege database accounts.
- **What is a transaction?** A group of operations that are applied atomically: all succeed or all are rolled back.
- **Why is `pickle` dangerous?** Unpickling can execute arbitrary code embedded in the data.
- **How should passwords be stored?** Hashed with a slow, salted algorithm (argon2, bcrypt, scrypt), compared in constant time. Never plain text.
- **What is path traversal?** Using `..` or absolute paths to escape an intended directory. Resolve and verify the path is inside the base.

### 6.8 AI engineering corner

AI systems add two big security issues to the usual ones. **Tool arguments from a model are untrusted input**: validate them (Pydantic), run SQL tools with **read-only database users**, parameterize queries, allow-list tables and columns, and cap rows and time. **Text the model reads (documents, web pages, emails) can contain instructions** (prompt injection): keep it separate from your instructions, never let it directly trigger privileged actions, require human approval for risky actions, and grant tools the minimum permissions. Keep keys out of prompts and logs, and log tool calls for audit.

### 6.9 Recap

**Placeholders for SQL. Transactions and constraints for integrity. Never `eval`/`pickle`/`shell=True` on untrusted data. Verify paths. Hash passwords slowly with a salt. Secrets out of code and logs. Validate at the boundary, use least privilege, and test the abuse cases.**

---

## Chapter 7: Packaging, Docker, and shipping

### 7.1 Why this matters

Code that only runs on your laptop is a draft. **Shipping** means others (or a server) can install it, run it the same way every time, and get updates safely. The pieces are small: a proper `pyproject.toml`, a command-line entry point, a lock file, a container image, and an automated pipeline.

**Try it first.** A teammate says "I cloned it but I can't run it." List what they might be missing. (Python version, dependencies, environment variables, the command to start it, and any data files.)

### 7.2 A proper project

```text
myapp/
    pyproject.toml          # name, version, Python version, dependencies, entry points, tool settings
    uv.lock                 # exact dependency versions (commit it)
    README.md
    src/myapp/
        __init__.py
        __main__.py         # makes "python -m myapp" work
        cli.py
    tests/
```

```toml
[project]
name = "myapp"
version = "0.1.0"
requires-python = ">=3.12"
dependencies = ["httpx>=0.27", "pydantic>=2"]

[project.scripts]
myapp = "myapp.cli:main"        # installs a "myapp" command that calls myapp.cli.main()

[dependency-groups]
dev = ["pytest", "ruff", "mypy"]
```

`uv init --package myapp` creates this layout (with a build system). Key points:

- **`src/` layout** keeps tests from accidentally importing the uninstalled source.
- **`[project.scripts]`** gives users a command, and `__main__.py` gives `python -m myapp`.
- **Version numbers** follow *major.minor.patch* (SemVer): bump **patch** for fixes, **minor** for backward-compatible features, **major** for breaking changes. Keep a **CHANGELOG**.
- **Build** distributable files with `uv build` (a wheel and a source archive), which you could publish to a package index. For private applications you usually deploy the project directly instead.

A minimal command-line entry point:

```python
import argparse


def main(argv=None):
    parser = argparse.ArgumentParser(prog="myapp", description="Greet someone")
    parser.add_argument("name")
    parser.add_argument("--shout", action="store_true")
    args = parser.parse_args(argv)
    message = f"Hello, {args.name}!"
    print(message.upper() if args.shout else message)
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

Taking `argv` as a parameter makes `main` testable: `main(["Ada", "--shout"])`.

### 7.3 Containers with Docker

A **container image** bundles your code, Python, and dependencies, so it runs identically everywhere. An illustrative `Dockerfile` for a `uv` project (adapt names and check the current uv image documentation):

```dockerfile
FROM python:3.12-slim

COPY --from=ghcr.io/astral-sh/uv:latest /uv /usr/local/bin/uv

WORKDIR /app
COPY pyproject.toml uv.lock ./
RUN uv sync --frozen --no-dev --no-install-project      # install dependencies first (cached layer)

COPY src ./src
RUN uv sync --frozen --no-dev                           # install the project itself

RUN useradd --create-home appuser
USER appuser                                            # do not run as root

CMD ["uv", "run", "python", "-m", "myapp"]
```

Good container habits:

- **Order layers from least to most frequently changing** (dependencies before code) so rebuilds are fast.
- **A `.dockerignore`** (like `.gitignore`): exclude `.venv`, `.git`, `.env`, caches, tests, and data.
- **Run as a non-root user.** Keep images small (`-slim`).
- **No secrets in the image or the Dockerfile.** Pass them at run time as environment variables.
- **Log to standard output.** Add a **health check** endpoint for services. Handle shutdown signals so in-flight work finishes.
- **One process per container**, with configuration from the environment (the "twelve-factor" approach).

### 7.4 From commit to production

```text
git push  →  CI: lint, type-check, test  →  build image  →  deploy to staging  →  smoke test  →  deploy to production  →  monitor
```

- **Reproducible builds:** lock file plus pinned base image.
- **Environments:** development, staging, production, each with its own configuration and secrets.
- **Deploy gradually** (a small share of traffic first), watch your logs and metrics (Chapter 5), and keep a **fast rollback**.
- **Migrations** (database changes) must be backward compatible with the previous version of the code during the rollout.
- **Dependency hygiene:** scheduled updates, a vulnerability scan (`pip-audit`), and as few dependencies as practical.

### 7.5 Traps

Missing `requires-python`; unpinned dependencies; committing `.venv` or `.env`; secrets baked into images; running containers as root; huge images; `latest` tags that change under you; no health check; configuration hard-coded per environment; migrations that break the running version; and "it works on my machine" because of undeclared dependencies.

### 7.6 Exercises (with answers)

1. Write a test for the `main` function above. *Answer:* `assert main(["Ada"]) == 0` and use `capsys` (pytest) to check that stdout is `Hello, Ada!`.
2. Why copy `pyproject.toml` and `uv.lock` into the image before the source code? *Answer:* so Docker caches the (slow) dependency layer and only reinstalls dependencies when those files change.
3. List what a new teammate needs to run your project, and put it in the README in five lines. *Answer:* install uv; `uv sync`; copy `.env.example` to `.env` and fill it in; `uv run pytest`; `uv run python -m myapp`.

### 7.7 Interview questions

- **What is `pyproject.toml`?** The standard project file: metadata, Python version, dependencies, entry points, and tool configuration.
- **Why use a lock file?** To make installs reproducible by pinning exact versions of every dependency.
- **What are the benefits of containers?** Consistent environments, isolation, easy deployment and scaling.
- **How do you handle secrets in containers?** Inject them at run time (environment variables or a secret manager), never bake them into the image.
- **What does semantic versioning communicate?** Whether a release is a fix, a compatible feature, or a breaking change.

### 7.8 AI engineering corner

Your deployable unit is more than code: it is **code + prompts + model names + library versions + evaluation results**. Version prompts like code, pin model versions where the provider allows, and record which combination produced which results. Make the **model name, keys, and limits configuration**, not constants, so you can change them without a rebuild. Gate releases on your **evaluation suite** in CI. Roll out prompt or model changes gradually and watch quality, latency, and cost.

### 7.9 Recap

A proper project has a `pyproject.toml`, a lock file, a `src/` layout, an entry point, and a README. Containers give reproducible runtime (cache layers, non-root, no secrets in images). A pipeline lints, type-checks, tests, builds, and deploys, with environments, gradual rollout, monitoring, and rollback.

---

## Chapter 8: Mixed review and mastery checklist

### 8.1 Predict

1. A pool has 4 workers and 10 tasks of 1 second each (network waiting). Roughly how long do they take with a thread pool? *Answer:* about 3 seconds (3 rounds). With 10 workers, about 1 second.
2. `asyncio.run(main())` where `main` calls `time.sleep(1)` in each of 3 concurrent tasks. How long? *Answer:* about 3 seconds. The blocking call freezes the loop so nothing overlaps. `await asyncio.sleep(1)` would take about 1 second.
3. Two threads each run `counter += 1` a million times with no lock. *Answer:* the result can be less than 2,000,000 (lost updates).
4. A cached function (`@cache`) takes a list as an argument. *Answer:* `TypeError: unhashable type: 'list'`. Cached arguments must be hashable (use a tuple).
5. `logger.info(f"user={user}")` vs `logger.info("user=%s", user)`. *Answer:* the f-string is formatted even when INFO is disabled. The second defers formatting and groups messages by template.

### 8.2 Find the bug

1. `requests.get(url)` with no timeout and no status check. *Answer:* can hang forever, and treats `500` pages as data. Add `timeout=` and `raise_for_status()`.
2. `conn.execute(f"DELETE FROM notes WHERE id = {note_id}")` where `note_id` comes from a URL. *Answer:* SQL injection. Use `?` placeholders.
3. An `async def` handler that calls a blocking `requests.get`. *Answer:* it freezes the event loop for every other request. Use an async client or `asyncio.to_thread`.
4. `ProcessPoolExecutor` used without `if __name__ == "__main__":` on Windows. *Answer:* each spawned process re-imports the module and tries to start new pools (errors or a runaway). Add the guard.
5. A retry loop around a `POST /charge` that retries on any exception. *Answer:* it can charge the customer twice. Use an idempotency key, and retry only when the first attempt provably didn't go through.

### 8.3 Write it

1. `gather_limited(coro_funcs, limit)` for `asyncio`. 2. `get_with_retries` with an injected sleep and a test using `MockTransport`. 3. A JSON log formatter with a request id from a `contextvar`. 4. `safe_join(base, user_path)`. 5. A `transfer` function using a transaction, plus a test that a failure rolls back.

*Reference:* each is worked out in Chapters 3, 4, 5, and 6. If you can't write one from memory, redo that chapter's example.

### 8.4 Design questions

1. **Process 10,000 documents through a model API with a rate limit of 50 requests per minute.** *Answer:* an `asyncio` (or thread pool) worker setup with a concurrency limit, a rate limiter, retries with backoff on `429`/`5xx`, per-item error capture, progress logs with ids, results written incrementally as JSON Lines (so a crash loses nothing), and a resumable run (skip ids already done).
2. **Your service is slow only some of the time.** *Answer:* look at **p95/p99** latency, trace stages to find the slow one, check for retries and rate limits, then fix the largest cost. Don't guess.
3. **A tool lets an agent run SQL.** *Answer:* a read-only database account, parameterized queries, an allow-list of tables and columns, a row limit and a statement timeout, validated arguments, and an audit log.
4. **How do you ship a new prompt version safely?** *Answer:* version the prompt in code, run the evaluation suite in CI, deploy gradually, monitor quality, cost, and latency, and keep a fast rollback.

### 8.5 Mastery checklist

- [ ] I measure and profile before optimizing, and I know the common fixes (data structure, algorithm, caching, batching, built-ins).
- [ ] I can explain reference counting, the garbage collector, and the GIL.
- [ ] I choose threads, processes, or `asyncio` correctly, and I use locks and queues safely.
- [ ] I can write `asyncio` code with `gather`, `TaskGroup`, timeouts, semaphores, and `to_thread`, and I never block the loop.
- [ ] I call external services with timeouts, retries (transient only), backoff, status handling, idempotency awareness, and tests that use mock transports.
- [ ] I configure logging properly, use structured logs and request ids, and think in percentiles.
- [ ] I keep configuration and secrets out of code, and validate settings at startup.
- [ ] I use parameterized SQL and transactions, and I know the main security habits (no `eval`/`pickle` on untrusted data, safe paths, slow salted password hashing, least privilege).
- [ ] I can set up a project with `pyproject.toml`, a lock file, an entry point, CI, and a Dockerfile.

### 8.6 What next

**Book P4:** NumPy, pandas, statistics, text processing, embeddings, calling LLMs, building a RAG pipeline, agents, evaluation, and safety, all in Python.

---

*End of Book P3.*

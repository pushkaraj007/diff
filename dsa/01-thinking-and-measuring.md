# Book 1: Thinking and Measuring

*Book 1 of 7 in the DSA series. Level 0. This is the book that makes every other book work. Read it before anything else, even if you already know some DSA.*

---

## How to use this book

Most DSA books explain algorithms. This one trains **how to think and how to practice**, because the research on skill learning is clear: reading about a skill builds very little of it. This series is built as a *training manual*, not a reference.

**What you will be able to do after this book**

- Read a piece of code and predict, step by step, what it does (tracing).
- Attack any unfamiliar problem with a fixed process, and always produce a correct brute force.
- Name the seven shapes brute force usually takes, and the seven moves that speed it up.
- Estimate how fast a solution is from its code, and how fast you need it to be from the input size.
- Test your own solution without an online judge, by comparing it to your brute force on thousands of random inputs.
- Explain your thinking clearly in an interview.

**Who it is for.** A fresher should read every chapter in order. An experienced engineer should take the **placement test** below. If you pass, read Chapters 3, 5, 9, and 10 and do the mixed review in Chapter 11.

### How every chapter works

Every chapter in this series follows the same workout. Do the steps in order, and do them with a pencil, not just your eyes.

| Step | What you do | Why |
|---|---|---|
| **Why this matters** | Read it. 2 minutes. | Know where this is used. |
| **Try it first** | Attempt the problem for 10 to 15 minutes **before** reading on. Failing is fine. | A lesson sticks better when it answers a question you already have. |
| **The idea** | Read the plain-words explanation and look at the picture. | Build the mental model. |
| **Trace and explain** | Fill in trace tables by hand. Explain each step of a worked example **before** you reveal it. | Tracing and explaining come before writing. |
| **Rearrange (Parsons)** | Put scrambled lines in the right order. | An easier bridge to writing code. |
| **Write it** | Complete half-written code, then write it from memory. | Fade the support. |
| **Drills and exercises** | Solve cold. Use staged hints only after 25 to 30 minutes. | Practice just past your comfort level. |
| **Recall quiz** | Close the book. Answer from memory. | Retrieval beats re-reading. |
| **Recap** | Read the cheat sheet last, not first. | Revision, not learning. |

**The hint rule.** Every problem has hints in stages: (1) a nudge, (2) the pattern name, (3) the approach, (4) the code skeleton. Wait **25 to 30 minutes** before reading stage 1. Use the lowest stage that unblocks you. Read the full solution only after an honest attempt, then close it and write it from memory.

**About the code.** Python 3.12 or newer. Blocks that use only the standard library end with `assert` lines. If an assert fails, your understanding (or the book) is wrong, and finding out which is the point. Blocks marked `# fragment` are not meant to run alone. Later blocks in a chapter may use functions defined in earlier blocks of the same chapter, and a few use helpers from earlier chapters (for example `compare` from Chapter 9).

---

## Contents

**Part 1: Learning how to learn**
1. How to study with this series
2. Tracing: reading code like a computer

**Part 2: Thinking**
3. The thinking loop
4. The brute-force toolkit
5. The seven upgrade moves
6. Logic-building tools

**Part 3: Measuring and checking**
7. Big-O: how to measure an algorithm
8. Amortized cost, Python costs, and space
9. Testing your own solutions
10. Interview communication

**Part 4: Review**
11. Mixed review, the Level 0 test, and the cheat sheet

---

## Placement test (10 minutes, no notes)

Answer all five. If you get all five right, you can skim Parts 1 and 3.

1. What does this return? `def f(a): s = 0; for i in range(len(a)): s += a[i] * (i % 2); return s` for `a = [5, 6, 7, 8]`.
2. What is the time complexity of: `for i in range(n): for j in range(i, n): work()`?
3. You must find two numbers in an unsorted list of 100,000 that add up to a target. Name an approach faster than checking every pair, and its time complexity.
4. Why is `x in some_list` slower than `x in some_set` for large collections?
5. Write the brute force (not the clever solution) for "longest substring without repeating characters," and state its complexity.

*Answers.* (1) `6 + 8 = 14`. (2) `O(n²)`, because the inner loop runs `n + (n-1) + ... + 1` times. (3) Remember what you have seen in a hash set or map: for each `x`, check whether `target - x` was seen. `O(n)` time, `O(n)` space. (4) A list scans item by item (`O(n)`). A set hashes the value and jumps to its slot (`O(1)` on average). (5) For every start, extend to the right until a repeat appears, tracking a set. `O(n²)` time, `O(n)` space at worst (or `O(n³)` if you recheck each substring from scratch).

---

# Part 1: Learning how to learn

---

## Chapter 1: How to study with this series

### 1.1 Why this matters

Two people spend 200 hours on DSA. One re-reads solutions and solves new problems every day. The other solves fewer new problems, redoes old ones on a schedule, and writes down every mistake. The second person is much better after the same hours. The reason is how memory works: **pulling something out of memory strengthens it more than putting it in again**, and **revisiting after a gap strengthens it more than revisiting right away**.

This chapter is short. It sets the habits that the rest of the series depends on.

### 1.2 Try it first

Spend 10 minutes on this before reading on.

> **Problem.** Given a list of integers, return the second largest *distinct* value, or `None` if there isn't one. Examples: `[4, 1, 9, 7]` → `7`; `[3, 3]` → `None`; `[5]` → `None`.

Write down: (a) your first idea, (b) what edge cases you thought of, (c) how long you were stuck. Keep this note. We use it in Section 1.4.

### 1.3 The idea: skill is built by recall, spacing, and explaining

Studies that compare study techniques rank them like this:

| Technique | Verdict |
|---|---|
| **Practice testing** (recall from memory, solve without notes) | Highest utility |
| **Spaced practice** (revisit after gaps) | Highest utility |
| **Interleaving** (mix problem types) | Moderate |
| **Self-explanation** ("why is this step right?") | Moderate |
| Re-reading, highlighting, summarizing | Low |

**One picture.** Think of memory as a path through grass. Each time you walk it from memory, the path gets clearer. Reading about the path is like looking at a map. It does not wear in the path.

So the series is built to make you *walk the path* constantly: tracing, rearranging, completing, solving cold, redoing from an empty file.

### 1.4 The six-stage learning cycle (use it for every pattern)

| Stage | What you do | Time |
|---|---|---|
| 1. Teaser | Attempt a problem that needs the pattern. Fail on purpose if you must. | 10 to 15 min |
| 2. Hook | Learn the triggers, picture, one-line rule, template, invariant, traps. | 20 to 30 min |
| 3. Worked example | Study a solution going brute force → bottleneck → upgrade. **Self-explain each step.** | 20 min |
| 4. Faded practice | Rearrange scrambled lines, complete half-written code, then write the template from memory. | 20 min |
| 5. Independent practice | 3 easy problems, then 3 to 5 medium ones, using the thinking loop. | 1 to 3 hours |
| 6. Mix and recall | Signal drills, mixed sets, spaced redos, flashcards. | Daily, short |

Back to your second-largest problem. Compare your note with this. If your first idea was "sort, then take the second last," you have the brute force. Did you handle duplicates (`[3, 3]`)? Duplicates are the classic trap. The book returns to this problem in Chapter 3.

### 1.5 How to self-explain a worked example

Do not nod along. For each line or step of a solution, answer these questions in writing:

1. **Why** is this step here? What would go wrong if I removed it?
2. What is **true** at this point (the invariant)?
3. What does the solution **assume** about the input?
4. Where would this **fail** on an edge case?
5. What **other problem** could this same idea solve?

In this series, worked examples contain a **cover-and-predict** marker. Cover the next step with your hand, predict what it must be, then uncover. If you were wrong, that is the most valuable moment in the page. Write down why.

### 1.6 The pattern notebook

For every pattern, write one page in your own words:

| Part | Question it answers |
|---|---|
| **Signal** | How do I recognize it? |
| **Idea** | One sentence. |
| **Template** | The code skeleton, from memory. |
| **Invariant** | What stays true on every step? |
| **Traps** | Where do I fail? |

The writing is where the learning happens. Do not copy from the book. If you cannot write a part without looking, you do not know it yet.

### 1.7 The practice log and the review calendar

Keep a log:

| Date | Problem | Pattern | Alone? | Time | What I missed | Redo on |
|---|---|---|---|---|---|---|
| 12-01 | Two Sum | Hash map | Yes | 12 min | Forgot to store index | 12-03, 12-08, 12-22, 01-30 |

The redo gaps are Day 2, Day 7, Day 21, Day 60 (see `00-dsa-roadmap.md`, Section 5). A redo means **an empty file, the thinking loop, no hints**.

### 1.8 The mistakes notebook

For every failed attempt or redo, write one line:

| Problem | What I did | What was wrong | The rule that would have saved me |
|---|---|---|---|
| Second largest | Sorted and took `a[-2]` | Duplicates: `[3, 3]` gives `3` | Deduplicate first, or track two distinct values |

Reread this notebook weekly. It is a list of *your* traps and it is more useful than any pattern card.

### 1.9 Rearranging (Parsons) problems

A Parsons problem gives you the right lines in the wrong order. You put them in order. It trains you to see the **shape** of a solution without the burden of typing every character. Research found it is faster than writing from scratch with equal learning, which is why every chapter has some.

**Try it.** These lines compute the second largest distinct value. Put them in order (indentation shows structure, and one line is a distractor that does not belong):

```text
A.     return None
B. def second_largest(nums):
C.     return sorted(distinct)[-2]
D.     distinct = set(nums)
E.     if len(distinct) < 2:
F.     return sorted(distinct)[-1]       # distractor
```

*Answer.* B, D, E, A, C. Line F is the distractor. Line A is indented under the `if`, which is line E. (Writing it with correct indentation:)

```python
def second_largest(nums):
    distinct = set(nums)
    if len(distinct) < 2:
        return None
    return sorted(distinct)[-2]

assert second_largest([4, 1, 9, 7]) == 7
assert second_largest([3, 3]) is None
assert second_largest([5]) is None
```

This is correct but does extra work (sorting is `O(n log n)`). You will improve it with a single pass in Chapter 5.

### 1.10 A good session, a bad session

| Good | Bad |
|---|---|
| 1 pattern chapter, 4 problems, 2 redos, notebook updated | 15 new problems, no notes |
| Stuck for 25 minutes, then one hint, then solved | Read the solution after 3 minutes |
| Redid last week's miss from an empty file | Re-read last week's solution and felt familiar |
| Stopped when tired | Pushed through four hours of fog |

Feeling that something is "familiar" after reading it is **not** knowing it. Only recall tells you what you know.

### 1.11 Traps

- **Grinding with no reflection.** Fifty problems with no notes teach less than ten studied well.
- **Memorizing solutions.** Memorize ideas and invariants.
- **Skipping easy problems.** They teach the template. Hard problems combine templates.
- **Never redoing.** The calendar is not optional.
- **Marathon days.** Deep focus has a ceiling of a few hours. Stop, sleep, and come back.
- **Comparing yourself with others.** Compare with last month's you.

### 1.12 Recall quiz (close the book)

1. Name the two highest-utility study techniques.
2. What are the six stages of the learning cycle?
3. What are the five parts of a pattern notebook page?
4. What are the redo gaps, and what counts as a redo?
5. How long do you wait before the first hint?

### 1.13 Recap

- Skill comes from **recall, spacing, and explaining**, not from re-reading.
- Cycle: **teaser → hook → worked example → faded practice → independent practice → mix and recall**.
- Keep a **notebook**, a **log**, and a **mistakes notebook**.
- Redo on **Days 2, 7, 21, 60**, from an empty file.
- **Hints are staged**, and come after 25 to 30 minutes.

---

## Chapter 2: Tracing: reading code like a computer

### 2.1 Why this matters

Studies of programming students found a hierarchy: people who cannot **trace** code (predict what it does, line by line) usually cannot **explain** it, and people who can trace and explain are the ones who can **write** correct code. Tracing is not a beginner chore. Experts do it constantly: when debugging, when checking an idea on a small input, and when an interviewer says "walk me through your code."

Every algorithm in this series is explained with a **state table**: a row per step, a column per variable. Learn to read and to make them.

### 2.2 Try it first

Predict, by hand, with no running:

```python
def mystery(nums):
    total = 0
    for i, x in enumerate(nums):
        if x % 2 == 0:
            total += x * i
    return total

print(mystery([3, 4, 6, 5, 8]))
```

Write your answer, then read on.

### 2.3 The idea: a trace table is a movie, one frame per step

A computer does one tiny thing at a time. If you write down the value of every variable after each tiny thing, you can see exactly what happens, and you cannot fool yourself.

**One picture.** A trace table is a flip-book. Each row is one page. Flip through it to see the program move.

### 2.4 Step by step: how to build a trace table

1. List **every variable** that changes as a column. Add a column for the line or loop step.
2. Make **one row per iteration** (or per line, when learning).
3. Write the **starting values** first.
4. Update **only what that step changes**. Copy everything else down.
5. Write the **result** at the bottom.

**Example 1: the mystery function.** `nums = [3, 4, 6, 5, 8]`

| step | i | x | x even? | total |
|---|---|---|---|---|
| start | | | | 0 |
| 1 | 0 | 3 | no | 0 |
| 2 | 1 | 4 | yes | 0 + 4×1 = 4 |
| 3 | 2 | 6 | yes | 4 + 6×2 = 16 |
| 4 | 3 | 5 | no | 16 |
| 5 | 4 | 8 | yes | 16 + 8×4 = 48 |

It returns `48`. In words: *"the sum of each even number times its position."* Writing the plain-English meaning is the next skill (Section 2.6).

```python
def mystery(nums):
    total = 0
    for i, x in enumerate(nums):
        if x % 2 == 0:
            total += x * i
    return total

assert mystery([3, 4, 6, 5, 8]) == 48
```

**Example 2: a loop that ends on a condition.**

```python
def steps_to_one(n):
    steps = 0
    while n != 1:
        n = n // 2 if n % 2 == 0 else 3 * n + 1
        steps += 1
    return steps

assert steps_to_one(6) == 8
```

| step | n (after) | steps (after) |
|---|---|---|
| start | 6 | 0 |
| 1 | 3 | 1 |
| 2 | 10 | 2 |
| 3 | 5 | 3 |
| 4 | 16 | 4 |
| 5 | 8 | 5 |
| 6 | 4 | 6 |
| 7 | 2 | 7 |
| 8 | 1 | 8 |

The loop test `n != 1` is checked *before* each step, so once `n` is `1` it stops with `steps = 8`.

**Example 3: two pointers (a pattern you will use constantly).**

```python
def reverse(a):
    left, right = 0, len(a) - 1
    while left < right:
        a[left], a[right] = a[right], a[left]
        left += 1
        right -= 1

nums = [1, 2, 3, 4, 5]
reverse(nums)
assert nums == [5, 4, 3, 2, 1]
```

| step | left | right | a after the swap |
|---|---|---|---|
| start | 0 | 4 | [1, 2, 3, 4, 5] |
| 1 | 0 → 1 | 4 → 3 | [5, 2, 3, 4, 1] |
| 2 | 1 → 2 | 3 → 2 | [5, 4, 3, 2, 1] |
| stop | 2 | 2 | `left < right` is false |

Notice the middle item (`3`) never moves, and the loop stops when the pointers meet. That is the **invariant**: *everything outside `[left, right]` is already in its final place.*

**Example 4: tracing aliasing (references).** This is a place where even experienced people guess wrong.

```python
def h(a, b):
    a.append(1)         # changes the list the caller passed in
    b = b + [1]         # makes a NEW list and rebinds the local name b
    return a, b

x = [0]
y = [0]
result = h(x, y)
assert x == [0, 1]                  # changed
assert y == [0]                     # not changed
assert result == ([0, 1], [0, 1])
```

Draw the names as sticky notes on objects:

```text
before the call:     x ─► [0]      y ─► [0]
inside h:            a ─┘          b ─┘          (a and x point at the same list)
after a.append(1):   x,a ─► [0, 1]  y,b ─► [0]
after b = b + [1]:   x,a ─► [0, 1]  y ─► [0]   b ─► [0, 1]   (b moved to a new list)
```

**Example 5: tracing recursion with a call stack.**

```python
def total(n):
    if n == 0:
        return 0
    return n + total(n - 1)

assert total(3) == 6
```

| call | does | waits for | returns |
|---|---|---|---|
| total(3) | 3 + total(2) | total(2) | 3 + 3 = 6 |
| total(2) | 2 + total(1) | total(1) | 2 + 1 = 3 |
| total(1) | 1 + total(0) | total(0) | 1 + 0 = 1 |
| total(0) | base case | none | 0 |

The calls go **down** the table, then the answers come **back up**.

### 2.5 Cover-and-predict practice

Cover the answers and make the tables yourself first.

**P1.** What does this return?

```python
def f(a):
    best = a[0]
    for x in a[1:]:
        if x > best:
            best = x
    return best
print(f([2, 9, 4]))
```

**P2.** What are `a` and `b` afterward?

```python
a = [1, 2, 3]
b = a
b.append(4)
c = a[:]
c.append(5)
```

**P3.** What does this print?

```python
count = 0
for i in range(1, 4):
    for j in range(i):
        count += 1
print(count)
```

**P4.** What does `g("abca")` return?

```python
def g(s):
    seen = set()
    for ch in s:
        if ch in seen:
            return ch
        seen.add(ch)
    return None
```

*Answers.* P1: `9` (it finds the maximum). P2: `a` and `b` are the *same* list `[1, 2, 3, 4]`. `c` is a copy: `[1, 2, 3, 4, 5]`. P3: `1 + 2 + 3 = 6` (the inner loop runs `i` times). P4: `"a"` (the first repeated character).

### 2.6 Explain it in plain English

After tracing, say what the code *does* in one sentence, with no variable names. This is the "explain" step in the research hierarchy.

| Code | Plain English |
|---|---|
| `mystery` above | "Adds up each even number multiplied by its position." |
| `steps_to_one` | "Counts how many halve-or-triple-plus-one steps it takes to reach 1." |
| `reverse` | "Swaps items from both ends moving inward, so the list ends up backward." |
| `g` | "Returns the first character that has already appeared before." |

If your sentence mentions `i`, `x`, or "the loop," you are narrating, not explaining. Try again at a higher level.

### 2.7 Traps and debugging

- **Skipping steps** because "it's obvious." The one you skip is where you are wrong.
- **Tracing the code you meant,** not the code you wrote. Read each line literally.
- **Updating a variable too early.** In `a, b = b, a + b` the right side uses the *old* values.
- **Forgetting when the loop condition is checked.** Before each pass, including the first.
- **Confusing the list and the name** (Example 4).
- **Off-by-one in `range`.** `range(1, 4)` is `1, 2, 3`.

**Debugging checklist when output is wrong:**
1. Pick the smallest input that fails.
2. Make the trace table by hand.
3. Run it with `print` statements of the same variables.
4. Find the first row where the table and the program disagree. That row is the bug.

### 2.8 Rearranging (Parsons) practice

Put these lines in order to make a function `count_evens(nums)` that returns how many even numbers are in a list:

```text
A.         count += 1
B.     return count
C.     for x in nums:
D. def count_evens(nums):
E.     count = 0
F.         if x % 2 == 0:
G.     count = 1        # distractor
```

*Answer.* D, E, C, F, A, B. Line G is the distractor (it starts the count at 1, a classic off-by-one).

Now one with a twist. Order these to make binary search (Book 3 teaches why it works. Just see the shape):

```text
A.         if nums[mid] == target:
B.     lo, hi = 0, len(nums) - 1
C.             hi = mid - 1
D.     return -1
E.         mid = (lo + hi) // 2
F.     while lo <= hi:
G.             lo = mid + 1
H.         elif nums[mid] < target:
I.             return mid
J.         else:
K. def search(nums, target):
```

*Answer.* K, B, F, E, A, I, H, G, J, C, D. (The `return mid` line I is under `if` A. The `lo = mid + 1` is under `elif` H, and `hi = mid - 1` under `else` J.)

### 2.9 Faded completion

Fill in the blanks (`___`), then check.

```python
# fragment: fill in the blanks
def count_pairs_with_sum(nums, target):
    """Count pairs (i, j), i < j, with nums[i] + nums[j] == target."""
    count = 0
    for i in range(len(nums)):
        for j in range(___, len(nums)):      # blank 1
            if nums[i] + nums[j] == ___:     # blank 2
                count += ___                 # blank 3
    return count
```

*Answers.* Blank 1: `i + 1` (so each pair is counted once and an item is not paired with itself). Blank 2: `target`. Blank 3: `1`.

```python
def count_pairs_with_sum(nums, target):
    count = 0
    for i in range(len(nums)):
        for j in range(i + 1, len(nums)):
            if nums[i] + nums[j] == target:
                count += 1
    return count

assert count_pairs_with_sum([1, 5, 3, 3, 7], 6) == 2     # (1,5) and (3,3)
assert count_pairs_with_sum([2, 2, 2], 4) == 3        # (0,1), (0,2), (1,2)
assert count_pairs_with_sum([], 4) == 0
```

### 2.10 Exercises with answers

**Easy**

E1. Trace `def f(n): s = 0; i = 1; while i <= n: s += i; i += 2; return s` for `n = 7`. What is the plain-English meaning?
E2. After `a = [1, 2, 3]; b = a; b = b + [4]`, what is `a`?
E3. What does `"".join(sorted("banana"))` give?

**Medium**

E4. Trace this and give the result:

```python
def h(nums):
    out = []
    for x in nums:
        while out and out[-1] < x:
            out.pop()
        out.append(x)
    return out
print(h([5, 3, 4, 2, 7, 1]))
```

E5. What is wrong with this function meant to return the sum of a list? Find it by tracing a 2-item list.

```python
def total(a):
    s = 0
    for x in a:
        s += x
        return s
```

**Hard**

E6. Trace `fib_calls(4)`, where each call to `fib` counts itself, and report the total number of calls:

```python
def fib(n, calls):
    calls[0] += 1
    if n < 2:
        return n
    return fib(n - 1, calls) + fib(n - 2, calls)
```

*Answers.*
E1: odd numbers up to 7: `1 + 3 + 5 + 7 = 16`. "Sum of the odd numbers up to n."
E2: `[1, 2, 3]`. `b + [4]` makes a new list, so `a` is unchanged.
E3: `"aaabnn"`.
E4: this keeps a *decreasing* stack (a monotonic stack, Book 3). Trace: `5` → `[5]`; `3` → `[5,3]`; `4` pops `3` → `[5,4]`; `2` → `[5,4,2]`; `7` pops `2`, `4`, `5` → `[7]`; `1` → `[7,1]`. Result `[7, 1]`.
E5: `return s` is inside the loop, so it returns after the first item. For `[2, 3]` it returns `2`. Fix: dedent the `return`.
E6: `fib(4)` calls `fib(3)` and `fib(2)`. `fib(3)` calls `fib(2)`, `fib(1)`. `fib(2)` calls `fib(1)`, `fib(0)`. Count: `fib(4)`:1, `fib(3)`:1, `fib(2)` (under 4):1, `fib(2)` (under 3):1, `fib(1)` x3 and `fib(0)` x2: 5. Total `1+1+1+1+5 = 9`. Verify: `calls(n) = 1 + calls(n-1) + calls(n-2)` with `calls(0)=calls(1)=1`, giving 1, 1, 3, 5, 9.

```python
def fib(n, calls):
    calls[0] += 1
    if n < 2:
        return n
    return fib(n - 1, calls) + fib(n - 2, calls)

counter = [0]
assert fib(4, counter) == 3
assert counter[0] == 9
```

### 2.11 Interview questions

**Q: How do you debug a function that gives the wrong answer on one input?**
Shrink the input to the smallest failing case, build a trace table by hand, run the same prints in code, and look for the first row where they disagree.

**Q: What is the difference between `a = b` and `a = b[:]` for lists?**
The first makes both names point at the same list. The second makes `a` a new shallow copy.

**Q: Can you walk me through your code on this input?**
Say the starting state, then go one iteration at a time, saying what changes. This is a trace table, spoken aloud.

### 2.12 Corner: what this gives you later

- **Pattern chapters** all begin with a trace of the template. You will read them faster after this chapter.
- **Debugging in real work** (including AI engineering code) is mostly tracing: where does the value stop being what I expect?
- **Explaining AI-written code.** When an assistant gives you code, trace it on a small input before trusting it.

### 2.13 Recall quiz (close the book)

1. What goes in the columns of a trace table?
2. When is a `while` condition checked?
3. What does `a, b = b, a + b` use on the right side, the old values or the new?
4. What is the first step when a function gives a wrong answer?
5. Write the plain-English meaning of `reverse(a)` without using variable names.

### 2.14 Recap

- **Trace** = one row per step, one column per variable. Update only what changes.
- **Explain** = a one-sentence meaning with no variable names.
- **Rearrange and complete** before you write from scratch.
- Tracing asserts is also a skill: check the expected value by hand.

---

# Part 2: Thinking

---

## Chapter 3: The thinking loop

### 3.1 Why this matters

When you meet a problem you have never seen, you have no memory to lean on. Experts do not "just see it." They follow a process that works *even when they see nothing*, and the process usually produces an idea within a few minutes. The same process is what interviewers watch for. A named, repeatable loop turns "thinking" into something you can practice.

The loop is a combination of two well-known frameworks: George Pólya's four steps (understand, plan, carry out, look back) and CodePath's UMPIRE (Understand, Match, Plan, Implement, Review, Evaluate). We add one rule: **always write the brute force first.**

### 3.2 Try it first

Give this 15 minutes, with a pencil, before reading on.

> **Problem: Shortest Subarray With Sum at Least S.** Given a list of **positive** integers `nums` and a positive integer `s`, return the length of the shortest contiguous subarray whose sum is at least `s`. If none exists, return `0`.
> Examples: `nums = [2, 3, 1, 2, 4, 3], s = 7` → `2` (the subarray `[4, 3]`). `nums = [1, 1], s = 5` → `0`.

Write down: your first idea, whether it is correct, its time cost, and what you tried next. Do not worry if you only get the slow version.

### 3.3 The idea in plain words

**The thinking loop** has six steps:

| Step | Name | One-line job |
|---|---|---|
| **U** | Understand | Make sure you are solving the right problem. |
| **M** | Match | Guess which known pattern this resembles, and how fast you need to be. |
| **P** | Plan | Write the brute force, find what it repeats, upgrade it. |
| **I** | Implement | Code the plan with clear names. |
| **R** | Review | Trace examples and edge cases. Compare with the brute force. |
| **E** | Evaluate | State time and space. Ask if it can be better. |

**One picture.** A detective. First read the case file and list the facts (**U**). Think about similar past cases (**M**). Make a plan, starting with the obvious but slow approach (**P**). Act (**I**). Check the evidence (**R**). Write the report (**E**).

### 3.4 Step by step

#### U: Understand (3 to 5 minutes)

Ask and answer, in writing:

1. **Inputs.** What types? Can the list be empty? How large (look at the constraints)?
2. **Values.** Negatives? Zero? Duplicates? Sorted? Distinct?
3. **Output.** What exactly is returned? A value, an index, a list? What if there are several answers? What if there is none?
4. **Examples.** Work **two** examples by hand: one normal and one edge. A third that is tricky if you can.
5. **Restate** the problem in your own words in one sentence.

#### M: Match (2 minutes)

1. Read the trigger words (see `00-trigger-sheet.md`).
2. Read the **constraints** and write the target speed (Chapter 7).
3. Name two or three candidate patterns. Say them out loud.

#### P: Plan (5 to 15 minutes)

1. **Brute force first.** Write it in words or code. State its time and space cost.
2. **Find the repeated work.** Ask: *"What does the brute force compute over and over?"*
3. **Pick an upgrade move** (Chapter 5).
4. **State the invariant:** what is true on every step of the better version?
5. **Hand-run the plan** on your example before writing any code.

#### I: Implement

Use descriptive names. Write helper functions for any step that needs a name. Do not optimize prematurely.

#### R: Review

1. Trace your code on your examples with a trace table.
2. Try the edge cases: empty, one item, all equal, already sorted, the largest allowed size.
3. If you have a brute force, **compare the two** on small random inputs (Chapter 9).

#### E: Evaluate

State time and space aloud. Ask: *Is there a trade, for example more memory for less time?* Can any step be removed?

### 3.5 Worked example with self-explanation

We solve the problem from 3.2. **Cover the text below each marker** (`◆ COVER`), predict, then reveal.

**U: Understand.**
`[2, 3, 1, 2, 4, 3]`, `s = 7`. Subarrays of length 1 never reach 7 (max is 4). Length 2: `4 + 3 = 7`. ✓ So the answer is `2`. Edge: no subarray works → `0`. Edge: a single big number ≥ `s` → `1`. The numbers are **positive**. Remember this. It will matter.

**M: Match.** "Contiguous subarray", "shortest", "sum at least s" → sliding window is a candidate. Constraints unknown here, so assume `n` up to 10⁵ → aim for `O(n)` or `O(n log n)`.

**P: Plan.**

◆ COVER: *What is the brute force? What does it cost?*

**Brute force:** for every start index, extend the end until the sum reaches `s`, then record the length and stop that start. Cost `O(n²)`.

```python
def min_len_brute(nums, s):
    n = len(nums)
    best = n + 1                       # larger than any possible length
    for start in range(n):
        total = 0
        for end in range(start, n):
            total += nums[end]
            if total >= s:
                best = min(best, end - start + 1)
                break                  # a longer end from this start can't be shorter
    return 0 if best == n + 1 else best

assert min_len_brute([2, 3, 1, 2, 4, 3], 7) == 2
assert min_len_brute([1, 1], 5) == 0
assert min_len_brute([7], 7) == 1
```

◆ COVER: *What work does the brute force repeat? (Hint: look at what happens when you move `start` from 0 to 1.)*

When `start` moves from `0` to `1`, the brute force **throws away** the partial sum of `nums[1..end]` and rebuilds it. That sum is already known: it is the old window sum minus `nums[0]`.

◆ COVER: *Which upgrade move is this? And what must be true about the numbers for it to be safe?*

This is **squeeze** (two pointers / sliding window): keep a window `[left, right]` and its running sum. Add `nums[right]`. While the sum is `≥ s`, record the length and **shrink from the left**. It is safe because the numbers are **positive**: removing an item can only *lower* the sum, adding can only *raise* it. (If negatives were allowed, shrinking could raise the sum, and the window logic breaks. That is why we noted "positive" in U.)

**Invariant.** After handling each `right`, the window `[left, right]` is the *shortest window ending at `right`* whose sum is `≥ s`, or `left` has moved past `right` if no window ending at `right` works.

**I: Implement.**

```python
def min_len(nums, s):
    n = len(nums)
    best = n + 1
    left = 0
    total = 0
    for right in range(n):
        total += nums[right]                 # grow the window
        while total >= s:                    # valid: try to shrink
            best = min(best, right - left + 1)
            total -= nums[left]
            left += 1
    return 0 if best == n + 1 else best

assert min_len([2, 3, 1, 2, 4, 3], 7) == 2
assert min_len([1, 1], 5) == 0
assert min_len([7], 7) == 1
assert min_len([], 3) == 0
```

**R: Review.** Trace `[2, 3, 1, 2, 4, 3]`, `s = 7`:

Each `right` below lists the shrink steps. A shrink step records a length, then removes `nums[left]`.

| right | total after adding | shrink steps (length recorded → total, left after) | best after |
|---|---|---|---|
| 0 | 2 | none | 7 (no answer yet; 7 is the "none" marker `n + 1`) |
| 1 | 5 | none | 7 |
| 2 | 6 | none | 7 |
| 3 | 8 | length 4 → total 6, left 1 | 4 |
| 4 | 10 | length 4 → total 7, left 2; length 3 → total 6, left 3 | 3 |
| 5 | 9 | length 3 → total 7, left 4; length 2 → total 3, left 5 | 2 |

The answer is `2` (the window `[4, 3]`). Look at rows 4 and 5: each needed **two** shrink steps. That is why the loop must be a **`while`, not an `if`**: after adding one item you may need to shrink several times.

Compare with the brute force on random inputs (Chapter 9 shows the harness).

**E: Evaluate.** Each index enters the window once and leaves once. So the loop does at most `2n` steps: `O(n)` time, `O(1)` space. The brute force was `O(n²)`.

### 3.6 How to recognize it

You do not "recognize" the thinking loop. You *run* it on every problem. What you recognize is **when you are skipping steps**:

- You started coding before writing a single example. (Skipped U.)
- You do not know the target speed. (Skipped M.)
- You cannot say what the brute force is. (Skipped P.)
- You say "it works" without a trace. (Skipped R.)

### 3.7 How to think: questions to ask when you are stuck

Print this list. Use it at the 10-minute mark.

1. Can I solve a **smaller** version (fewer items, smaller values)?
2. What is the **brute force**? Can I just write that?
3. What does the brute force **repeat**?
4. What if the input were **sorted**? Why does that help?
5. What if I knew the **answer** and only had to check it? (Binary search on the answer.)
6. Is there a **structure** I could build once and query many times? (Hash, prefix sums, heap.)
7. What is the **simplest case** (n = 0, 1, 2)? What changes for n + 1?
8. Does the problem look like one I know, **with one rule changed**?
9. Can I **draw** it?
10. What would I do **by hand**, on a piece of paper? Then, can I write that down as steps?

### 3.8 Tips, tricks, and memory hooks

- **U-M-P-I-R-E.** Say it before each problem.
- **"What am I repeating?"** is the most productive question in algorithm design.
- Always write down **the invariant**. If you cannot, you do not yet know why it is correct.
- **Brute force is not a failure.** It is the first step *and* your test oracle.
- When the problem says "positive", ask if the algorithm depends on it.
- **Spend the first 5 minutes on U.** Most wrong solutions solve a different problem.

### 3.9 Traps and debugging

- **Solving before understanding.** Fix: write the two examples first.
- **Optimizing too early.** Fix: brute force first. A correct slow answer beats a broken fast one.
- **Ignoring constraints.** An `O(n²)` solution for `n = 10⁵` times out.
- **No edge cases.** Empty, single item, all equal, all negative, huge values.
- **Using `if` where `while` is needed** (the window shrink above).
- **Changing the code without re-tracing.** Every edit needs a fresh trace.

**Debugging checklist:** shrink the failing input → trace by hand → compare with brute force → check the invariant at the failing step.

### 3.10 Logic-building drills

**D1. Predict.** For `min_len([5, 1, 3, 5, 10, 7, 4, 9, 2, 8], 15)`, what is the answer? (Hint: look for a short run of big numbers.)

**D2. Spot the skipped step.** A learner reads "find two numbers that sum to a target in a *sorted* list," writes a nested loop, and submits. Which steps of the loop did they skip?

**D3. Fix.** This window code returns wrong answers on `[1, 4, 4], s = 4`. Why?

```python
def bad(nums, s):
    best, left, total = len(nums) + 1, 0, 0
    for right in range(len(nums)):
        total += nums[right]
        if total >= s:               # should be while
            best = min(best, right - left + 1)
            total -= nums[left]
            left += 1
    return 0 if best == len(nums) + 1 else best
```

**D4. Write.** Without looking, write the U-M-P-I-R-E steps and one question for each.

*Answers.* D1: `[10, 7]` is `17 ≥ 15`, length 2. Single items are all `< 15`. So `2`. D2: they skipped **M** (sorted → two pointers) and **P** (never compared against better options). D3: for `[1, 4, 4]` and `s = 4`, with `if`: at `right=1`, `total=5 ≥ 4`: record 2, remove `1` → `total = 4`, `left = 1`. It only shrinks once, so it misses that `[4]` alone works (length 1). With `while`, it would keep shrinking while `total ≥ 4`, giving length 1. D4: see Section 3.3.

### 3.11 Exercises with answers

**Easy**

1. *Contains Duplicate.* Given a list of integers, return `True` if any value appears at least twice. Write the brute force, then the better version.
2. *Maximum of a list* using only a loop (no `max`). Trace `[3, 9, 2]`.

**Medium**

3. *Longest Substring Without Repeating Characters.* Given a string, return the length of the longest substring without repeated characters. Do **U, M, P** in writing. Write the brute force. Then try the window idea.
4. *Two Sum.* Given a list and a target, return the indices of two items that add up to it. Exactly one solution exists. Brute force, then hash map.

**Hard**

5. *Subarray with sum ≥ S when numbers may be negative.* Explain why the window code from 3.5 fails, and what pattern would be needed instead (a hint: Chapter 6, Tool 5).

*Answers.*

```python
# 1. brute force and better
def has_dup_brute(a):
    for i in range(len(a)):
        for j in range(i + 1, len(a)):
            if a[i] == a[j]:
                return True
    return False

def has_dup(a):
    return len(set(a)) != len(a)

assert has_dup_brute([1, 2, 3, 1]) and has_dup([1, 2, 3, 1])
assert not has_dup_brute([1, 2, 3]) and not has_dup([1, 2, 3])
```

```python
# 3. brute force (O(n^2) with a set per start) and window
def longest_unique_brute(s):
    best = 0
    for i in range(len(s)):
        seen = set()
        for j in range(i, len(s)):
            if s[j] in seen:
                break
            seen.add(s[j])
            best = max(best, j - i + 1)
    return best

def longest_unique(s):
    last = {}                    # char -> most recent index
    left = best = 0
    for right, ch in enumerate(s):
        if ch in last and last[ch] >= left:
            left = last[ch] + 1  # jump the left edge past the previous copy
        last[ch] = right
        best = max(best, right - left + 1)
    return best

for word, want in [("abcabcbb", 3), ("bbbbb", 1), ("pwwkew", 3), ("", 0), ("abba", 2)]:
    assert longest_unique_brute(word) == want
    assert longest_unique(word) == want
```

```python
# 4. Two Sum
def two_sum_brute(a, target):
    for i in range(len(a)):
        for j in range(i + 1, len(a)):
            if a[i] + a[j] == target:
                return [i, j]

def two_sum(a, target):
    seen = {}                         # value -> index
    for i, x in enumerate(a):
        if target - x in seen:
            return [seen[target - x], i]
        seen[x] = i

assert two_sum_brute([2, 7, 11, 15], 9) == [0, 1]
assert two_sum([2, 7, 11, 15], 9) == [0, 1]
assert two_sum([3, 3], 6) == [0, 1]
```

(2) is a simple loop, as in Chapter 2. (5) With negatives, removing an item from the left can *increase* the sum, so "shrink while valid" no longer finds the shortest. You need prefix sums and a structure that can answer "what is the nearest earlier prefix at most this value," which is a harder problem (monotonic deque, Book 3).

### 3.12 Interview questions

**Q: What do you do when you do not see the solution right away?**
I restate the problem, work small examples by hand, write the brute force, and ask what it repeats. A correct slow solution is a good starting point.

**Q: Why write the brute force?**
It proves I understand the problem, gives a correct baseline, and later serves as a test oracle for my faster solution.

**Q: How do you know your solution is correct?**
I state an invariant, trace the examples and edge cases, and compare against the brute force on random small inputs.

**Q: How do you decide which approach to use?**
The constraints give a target speed. The wording suggests patterns. Then I check which one removes the brute force's repeated work.

### 3.13 Corner: the loop with an AI assistant

When you use an AI assistant to learn, give it your **U** and **P** and ask it to *critique* them, not to produce the code. Ask: "What edge case am I missing?" or "Is my invariant true at every step?" Then write the code yourself. Always trace any code an assistant gives you on a small input before trusting it.

### 3.14 Recall quiz (close the book)

1. Write the six letters of the loop and what each step means.
2. List five questions you ask in the Understand step.
3. What do you do right after writing the brute force?
4. What is the invariant of the window in `min_len`?
5. Why must the window code use `while` and not `if` to shrink?

### 3.15 Recap

- **U-M-P-I-R-E**, with the **brute force always first**.
- The key question: **"What am I repeating?"**
- State the **invariant** and the **cost** every time.
- Note **special inputs** ("positive", "sorted") because algorithms depend on them.
- Stuck? Use the **ten questions** in 3.7.

---

## Chapter 4: The brute-force toolkit

### 4.1 Why this matters

Most people freeze on a hard problem because they search for the clever answer. The better move is to **write the dumb answer**. It is almost always possible, because nearly every problem can be solved by trying everything. The skill is knowing *how to try everything* in a clean way, and that comes in just **seven shapes**. Each shape also points to its usual upgrade, so the brute force is the first step toward the fast answer.

### 4.2 Try it first

For each statement, write one sentence on how you would "try everything." Do not make it fast.

1. Is there a pair of numbers in the list adding to `target`?
2. What is the largest sum of any run of consecutive numbers?
3. Can some of the numbers (any subset) add up to exactly `target`?
4. What is the best way to arrange these numbers to form the largest possible number?
5. What is the smallest eating speed that finishes all piles in `h` hours?

### 4.3 The idea: seven shapes

**One picture.** A locksmith with a keyring: when nothing else works, try each key. The shapes are the seven kinds of keyrings.

| # | Shape | "Try everything" means | Typical cost | Usual upgrade |
|---|---|---|---|---|
| 1 | **Every pair or triple** | Nested loops | `O(n²)`, `O(n³)` | hash map; sort + two pointers |
| 2 | **Every subarray or substring** | Loop over start and end | `O(n²)` | sliding window; prefix sums; Kadane |
| 3 | **Every subset** | Include or skip each item | `O(2ⁿ)` | DP; backtracking with pruning |
| 4 | **Every ordering** | All permutations | `O(n!)` | greedy with sorting; DP on subsets |
| 5 | **Every possible answer value** | Loop over candidate answers and test each | `O(range × check)` | binary search on the answer |
| 6 | **Every path** | Recursion that follows each choice | exponential | memoization; DP; BFS |
| 7 | **Simulate the rules** | Do exactly what the problem says | varies | a better data structure; a formula |

### 4.4 Step by step: one example for each shape

#### Shape 1: every pair

```python
def has_pair_sum(nums, target):
    n = len(nums)
    for i in range(n):
        for j in range(i + 1, n):          # j > i: each pair once, no self-pairing
            if nums[i] + nums[j] == target:
                return True
    return False

assert has_pair_sum([8, 3, 5, 1], 8) is True      # 3 + 5
assert has_pair_sum([8, 3, 5, 1], 100) is False
```

Cost `O(n²)`. For triples, add a third loop: `O(n³)`.

#### Shape 2: every subarray

```python
def max_subarray_brute(nums):
    best = nums[0]
    for start in range(len(nums)):
        total = 0
        for end in range(start, len(nums)):
            total += nums[end]             # extend the running sum, don't re-add
            best = max(best, total)
    return best

assert max_subarray_brute([-2, 1, -3, 4, -1, 2, 1, -5, 4]) == 6
assert max_subarray_brute([-3, -1, -2]) == -1
```

Cost `O(n²)`. (Re-adding from scratch for each pair would be `O(n³)`. Keeping a running total is the first small improvement.)

#### Shape 3: every subset

A subset can be described by a **bitmask**: bit `i` says whether item `i` is in.

```python
def all_subsets(nums):
    n = len(nums)
    result = []
    for mask in range(1 << n):                             # 2^n masks
        subset = [nums[i] for i in range(n) if (mask >> i) & 1]
        result.append(subset)
    return result

assert len(all_subsets([1, 2, 3])) == 8
assert [1, 3] in all_subsets([1, 2, 3])
assert [] in all_subsets([1, 2, 3])

def subset_sum_brute(nums, target):
    return any(sum(sub) == target for sub in all_subsets(nums))

assert subset_sum_brute([3, 34, 4, 12, 5, 2], 9) is True      # 4 + 5
assert subset_sum_brute([3, 34, 4], 100) is False
```

Cost `O(2ⁿ · n)`. Only usable for `n ≤ 20` or so.

#### Shape 4: every ordering

```python
from itertools import permutations

def largest_number_brute(nums):
    words = [str(x) for x in nums]
    best = max("".join(p) for p in permutations(words))   # compares as strings of equal length
    return best

assert largest_number_brute([3, 30, 34, 5, 9]) == "9534330"
assert largest_number_brute([10, 2]) == "210"
```

Cost `O(n!)`. Usable for `n ≤ 9` or so. The upgrade is a **sort with a custom order** (a greedy rule), which Book 6 explains. For now, notice the *brute force still gives the right answer* and can check your fast solution.

#### Shape 5: every answer value

**Problem.** *Eating Bananas.* `piles[i]` bananas in pile `i`. Each hour you pick one pile and eat up to `k` bananas from it (finishing a pile early wastes the rest of the hour). Find the **smallest integer `k`** that lets you finish all piles in `h` hours.

```python
def hours_needed(piles, k):
    return sum((p + k - 1) // k for p in piles)         # ceiling of p / k

def min_speed_brute(piles, h):
    for k in range(1, max(piles) + 1):                 # try every speed
        if hours_needed(piles, k) <= h:
            return k

assert min_speed_brute([3, 6, 7, 11], 8) == 4
assert min_speed_brute([30, 11, 23, 4, 20], 5) == 30
assert min_speed_brute([30, 11, 23, 4, 20], 6) == 23
```

Cost `O(max(piles) × n)`. The checks give `True` for all `k` above some point and `False` below it. That monotone pattern means **binary search** (Book 3).

#### Shape 6: every path

**Problem.** A robot starts at the top-left of an `m × n` grid and can move only right or down. How many different paths reach the bottom-right?

```python
def paths_brute(m, n):
    if m == 1 or n == 1:
        return 1
    return paths_brute(m - 1, n) + paths_brute(m, n - 1)

assert paths_brute(3, 7) == 28
assert paths_brute(1, 5) == 1
assert paths_brute(3, 2) == 3
```

This explores every path, so it is exponential in `m + n`. It recomputes `paths_brute(2, 2)` many times. **Remembering results** (memoization) makes it `O(m × n)`. That is dynamic programming (Book 6).

#### Shape 7: simulate

**Problem.** *The Circle.* `n` people stand in a circle numbered `1..n`. Starting at person 1, count `k` people (including the starter) and remove the person where you stop. Continue counting from the next person. Return the number of the last person remaining.

```python
def last_survivor(n, k):
    people = list(range(1, n + 1))
    idx = 0
    while len(people) > 1:
        idx = (idx + k - 1) % len(people)     # step k-1 further (the starter counts as 1)
        people.pop(idx)                       # the next count starts at this same index
    return people[0]

assert last_survivor(7, 3) == 4
assert last_survivor(1, 5) == 1
assert last_survivor(5, 2) == 3
```

Cost `O(n²)` because of `pop`. A better data structure or a formula (it has a known recurrence) makes it `O(n)`.

### 4.5 How to recognize which shape you are in

| Problem says... | Brute-force shape |
|---|---|
| "pair", "two numbers", "triple" | 1 |
| "subarray", "substring", "contiguous" | 2 |
| "any selection", "choose some", "subset", "each item in or out" | 3 |
| "arrange", "order", "sequence", "schedule" | 4 |
| "smallest value such that...", "minimum capacity / speed / limit" | 5 |
| "number of ways", "paths", "routes" | 6 |
| a process described step by step, with rules | 7 |

### 4.6 How to think

1. Pick the shape.
2. Write the **loops or recursion** for it.
3. Write the **check** for one candidate (a pair, a window, a subset, a speed...).
4. Count the **candidates** (this is the cost).
5. Ask what the check **recomputes** between neighboring candidates. That is the opening for the upgrade.

### 4.7 Tips, tricks, and memory hooks

- **Brute force is the test oracle.** Keep it forever and use it to check the fast version.
- Bitmask for subsets, `itertools.permutations` for orderings, nested loops for pairs and windows, a plain `for k in range(...)` for answer values.
- The count of candidates tells you the largest `n` you can run: `2ⁿ` → about 20; `n!` → about 9; `n²` → about 5,000 in Python.
- Neighboring candidates in shapes 2 and 5 usually share work. This is what upgrades exploit.

### 4.8 Traps and debugging

- **Counting a pair twice** (`j` starts at `0` instead of `i + 1`).
- **Including or excluding the empty subset** wrongly.
- **Forgetting that `permutations` on duplicates** produces repeated results.
- **Off-by-one in the answer range** (the largest pile is a valid speed).
- **Brute force that is itself wrong.** Check it by hand on a tiny input first.

### 4.9 Logic-building drills

**D1. Classify.** Give the shape number for: (a) "longest run of 1s after flipping one 0", (b) "can the cards be split into two equal-sum groups", (c) "minimum days to ship all packages", (d) "count paths in a maze", (e) "play a card game by the rules and report the winner".

**D2. Count.** How many subsets of 5 items exist? How many orderings of 5 items? How many subarrays does a 5-item array have?

**D3. Predict.** What does `len(all_subsets([1, 2, 3, 4]))` return?

**D4. Fix.** This pair finder counts each pair twice. Fix it.

```python
def count_pairs(nums, target):
    c = 0
    for i in range(len(nums)):
        for j in range(len(nums)):
            if i != j and nums[i] + nums[j] == target:
                c += 1
    return c
```

*Answers.* D1: (a) 2, (b) 3, (c) 5, (d) 6, (e) 7. D2: `2⁵ = 32` subsets; `5! = 120` orderings; `5 × 6 / 2 = 15` subarrays (counting `n(n+1)/2`). D3: `16`. D4: start `j` at `i + 1` and drop the `i != j` check.

### 4.10 Exercises with answers

**Easy**

1. Brute force: *Is any value repeated in a list?* (Shape 1.)
2. Brute force: *Largest sum of `k` consecutive items.* (Shape 2, fixed size.)

**Medium**

3. Brute force: *Can you pick some of the numbers to reach exactly `target`?* (Shape 3.) Use the bitmask version above.
4. Brute force: *Smallest integer `x` so that `x * x >= n`.* (Shape 5.)

**Hard**

5. Brute force: *Number of distinct subsets of `[1, 2, 2]`* (duplicates, so `[1, 2]` made from the first or the second `2` counts once). (Shapes 3 and the trap about duplicates.)

*Answers.*

```python
# 2.
def best_k_sum(nums, k):
    best = None
    for start in range(len(nums) - k + 1):
        total = sum(nums[start:start + k])
        best = total if best is None else max(best, total)
    return best

assert best_k_sum([1, 4, 2, 10, 2, 3], 3) == 16          # 4 + 2 + 10

# 4.
def isqrt_ceil_brute(n):
    x = 0
    while x * x < n:
        x += 1
    return x

assert isqrt_ceil_brute(10) == 4
assert isqrt_ceil_brute(16) == 4
assert isqrt_ceil_brute(0) == 0

# 5.
def distinct_subsets_brute(nums):
    seen = set()
    n = len(nums)
    for mask in range(1 << n):
        sub = tuple(sorted(nums[i] for i in range(n) if (mask >> i) & 1))
        seen.add(sub)                                      # a set removes duplicates
    return len(seen)

assert distinct_subsets_brute([1, 2, 2]) == 6              # (), (1), (2), (1,2), (2,2), (1,2,2)
```

(1) Same as `has_dup_brute` in Chapter 3. (3) Same as `subset_sum_brute` above.

### 4.11 Interview questions

**Q: You cannot find the optimal solution. What do you do?**
Say the brute force and its cost. Interviewers often accept it as a starting point, and discussing what it repeats usually leads to the better solution.

**Q: How can you tell if a brute force is feasible?**
Count the candidates: `n²`, `2ⁿ`, `n!`. Compare with the input size and the limit.

**Q: How do you use a brute force to test a fast solution?**
Run both on many random small inputs and compare outputs. A mismatch gives a small failing case to debug.

### 4.12 Corner: pattern card for "brute force first"

| Part | Content |
|---|---|
| **Signal** | Every problem. Especially when stuck. |
| **Idea** | Try everything in one of seven shapes. |
| **Template** | Loops / bitmask / permutations / answer-range loop / recursion / simulation. |
| **Invariant** | Every candidate is checked exactly once. |
| **Traps** | Double counting, wrong ranges, a buggy brute force. |

### 4.13 Recall quiz (close the book)

1. Name the seven shapes.
2. Which shape has `O(2ⁿ)` candidates? Which has `O(n!)`?
3. What is the usual upgrade for "every answer value"?
4. What do you do with a brute force after you have a fast solution?
5. How many subarrays does an `n`-item array have?

### 4.14 Recap

- **Seven shapes:** pair, subarray, subset, ordering, answer value, path, simulate.
- Each shape has **usual upgrades** (Chapter 5).
- Brute force is **always the first step** and the **test oracle**.
- Count candidates to know how large an input it can handle.

---

## Chapter 5: The seven upgrade moves

### 5.1 Why this matters

Once you have a brute force, the next step is to ask: *what is it repeating?* Almost every speed-up in this entire series is one of **seven moves**. If you know all seven, you can look at any brute force and walk through them like a checklist. This chapter shows each move on a real before-and-after.

### 5.2 Try it first

Here is a slow function. Spend 10 minutes: what does it repeat, and how would you remove the repetition?

```python
def range_sums_slow(nums, queries):
    """Each query is (i, j): return the sum of nums[i..j], both inclusive."""
    out = []
    for i, j in queries:
        out.append(sum(nums[i:j + 1]))
    return out
```

With `n` = 10⁵ items and 10⁵ queries, how long does this take?

### 5.3 The idea: seven moves

**One picture.** A toolbox with seven drawers. When a brute force is slow, open each drawer in turn and ask "does this tool fit?"

| # | Move | In words | Replaces | Result |
|---|---|---|---|---|
| 1 | **Remember** | Store what you have seen | searching again | hash map or set |
| 2 | **Order** | Sort the data | comparing every pair | adjacent comparisons, two pointers |
| 3 | **Squeeze** | Two pointers or a window | restarting from scratch | one pass |
| 4 | **Precompute** | Build a table once | recomputing per query | prefix sums, lookup tables |
| 5 | **Halve** | Discard half each step | scanning everything | binary search |
| 6 | **Prioritize** | Keep the best candidates ready | re-finding the best each time | heap |
| 7 | **Cache** | Save results of sub-problems | recomputing sub-problems | memoization, DP |

### 5.4 Step by step: each move on one problem

#### Move 1: Remember (hash map or set)

*Problem.* Return indices of two numbers adding to `target`.

- Brute force (Chapter 3): for each item, scan the rest. `O(n²)`.
- **What repeats:** scanning to ask "is `target - x` somewhere?"
- **Move:** keep a dict of values already seen. The question becomes a lookup. `O(n)` time, `O(n)` space.

(The code is in Chapter 3, exercise 4.) *Trade:* extra memory for speed.

#### Move 2: Order (sort)

*Problem.* Find the smallest absolute difference between any two numbers.

```python
def min_diff_brute(nums):
    best = float("inf")
    for i in range(len(nums)):
        for j in range(i + 1, len(nums)):
            best = min(best, abs(nums[i] - nums[j]))
    return best

def min_diff(nums):
    nums = sorted(nums)                              # O(n log n)
    return min(b - a for a, b in zip(nums, nums[1:]))     # only neighbors can be closest

assert min_diff_brute([8, 1, 15, 4]) == 3
assert min_diff([8, 1, 15, 4]) == 3
assert min_diff([5, 5]) == 0
```

**What repeats:** comparing a number to far-away numbers that can never be the closest. After sorting, the closest to any number is one of its two neighbors. `O(n²)` → `O(n log n)`.

#### Move 3: Squeeze (two pointers / window)

*Problem.* In a **sorted** list, is there a pair that sums to `target`?

```python
def has_pair_sorted(nums, target):
    left, right = 0, len(nums) - 1
    while left < right:
        s = nums[left] + nums[right]
        if s == target:
            return True
        if s < target:
            left += 1            # need a bigger sum: the smallest item can't help
        else:
            right -= 1           # need a smaller sum: the largest item can't help
    return False

assert has_pair_sorted([1, 3, 4, 6, 8, 11], 10) is True      # 4 + 6
assert has_pair_sorted([1, 3, 4, 6, 8, 11], 2) is False
```

**What repeats:** the brute force retests pairs that an earlier comparison already ruled out. Each step discards one item for good. `O(n²)` → `O(n)`. **Invariant:** if a valid pair exists, both of its members are inside `[left, right]`.

#### Move 4: Precompute (prefix sums)

Back to the Try-it-first problem. **What repeats:** each query re-adds the same numbers.

**Idea:** let `prefix[k]` be the sum of the first `k` items. Then `sum(nums[i..j]) = prefix[j + 1] - prefix[i]`, like an odometer: distance from `i` to `j` is one reading minus another.

```python
def range_sums(nums, queries):
    prefix = [0]
    for x in nums:
        prefix.append(prefix[-1] + x)                       # prefix[k] = sum of first k items
    return [prefix[j + 1] - prefix[i] for i, j in queries]

nums = [3, 1, 4, 1, 5, 9]
assert range_sums(nums, [(0, 2), (2, 5), (3, 3)]) == [8, 19, 1]
```

Building takes `O(n)`, each query `O(1)`. Total `O(n + q)` instead of `O(n × q)`. With 10⁵ items and 10⁵ queries, the slow version does about 10¹⁰ steps in the worst case, and the fast one about 2 × 10⁵.

#### Move 5: Halve (binary search)

*Problem.* In a sorted list, find the index of the first item `≥ target` (or `len(nums)` if none).

```python
def lower_bound(nums, target):
    lo, hi = 0, len(nums)                # the answer lies in [lo, hi]
    while lo < hi:
        mid = (lo + hi) // 2
        if nums[mid] < target:
            lo = mid + 1                 # everything up to mid is too small
        else:
            hi = mid                     # mid could be the answer; keep it
    return lo

nums = [1, 3, 3, 5, 8]
assert lower_bound(nums, 3) == 1
assert lower_bound(nums, 4) == 3
assert lower_bound(nums, 9) == 5
assert lower_bound(nums, 0) == 0
```

**What repeats:** scanning from the left through items that are clearly too small. Sortedness lets us discard half each time. `O(n)` → `O(log n)`. (Book 3 teaches this in depth.)

#### Move 6: Prioritize (heap)

*Problem.* Find the `k`-th largest number in a list.

```python
import heapq

def kth_largest_sort(nums, k):
    return sorted(nums, reverse=True)[k - 1]          # O(n log n)

def kth_largest(nums, k):
    heap = []                                         # a min-heap holding the k largest so far
    for x in nums:
        heapq.heappush(heap, x)
        if len(heap) > k:
            heapq.heappop(heap)                       # drop the smallest of the k+1
    return heap[0]                                    # the smallest of the k largest

assert kth_largest_sort([3, 2, 1, 5, 6, 4], 2) == 5
assert kth_largest([3, 2, 1, 5, 6, 4], 2) == 5
assert kth_largest([3, 2, 3, 1, 2, 4, 5, 5, 6], 4) == 4
```

**What repeats:** fully sorting everything when only the top `k` matter. The heap keeps just `k` items: `O(n log k)`. For `k` much smaller than `n` this is a real win. (Book 4.)

#### Move 7: Cache (memoization)

*Problem.* The Fibonacci numbers, `fib(n) = fib(n-1) + fib(n-2)`.

```python
def fib_slow(n, calls):
    calls[0] += 1
    if n < 2:
        return n
    return fib_slow(n - 1, calls) + fib_slow(n - 2, calls)

def fib_fast(n, memo=None, calls=None):
    memo = {} if memo is None else memo
    calls = [0] if calls is None else calls
    calls[0] += 1
    if n < 2:
        return n
    if n not in memo:
        memo[n] = fib_fast(n - 1, memo, calls) + fib_fast(n - 2, memo, calls)
    return memo[n]

slow_calls = [0]
assert fib_slow(20, slow_calls) == 6765
assert slow_calls[0] == 21891
fast_calls = [0]
assert fib_fast(20, None, fast_calls) == 6765
assert fast_calls[0] == 39
```

**What repeats:** the same `fib(k)` is computed thousands of times. A dictionary saves each result the first time. Calls: 21,891 → 39. Exponential → linear. (Book 6.)

### 5.5 Closing the loop from Chapter 1: second largest in one pass

Remember the second-largest-distinct problem. The sorted version is `O(n log n)`. The upgrade is **squeeze**: keep the best two values and make one pass.

```python
def second_largest_fast(nums):
    first = second = None
    for x in nums:
        if first is None or x > first:
            first, second = x, first          # old first becomes second
        elif x != first and (second is None or x > second):
            second = x
    return second

assert second_largest_fast([4, 1, 9, 7]) == 7
assert second_largest_fast([3, 3]) is None
assert second_largest_fast([5]) is None
assert second_largest_fast([1, 2, 2]) == 1
assert second_largest_fast([9, 9, 8]) == 8
```

Invariant: `first` is the largest value so far and `second` is the largest value *strictly less* than `first`. The `x != first` test is what handles duplicates.

### 5.6 How to recognize which move

| What the brute force repeats | Move |
|---|---|
| searching for a value again and again | 1 Remember |
| comparing far-apart items that cannot matter | 2 Order |
| restarting a scan or recomputing a window | 3 Squeeze |
| answering many queries on the same data | 4 Precompute |
| scanning a sorted or monotone range | 5 Halve |
| repeatedly finding the max or min | 6 Prioritize |
| the same sub-problem solved many times | 7 Cache |

### 5.7 How to think: the move-picker

After writing the brute force:

1. Write what it does **per candidate** (the check).
2. Write what is **the same between two neighboring candidates**.
3. Look at the table above and ask which move would stop recomputing that.
4. If two moves fit, prefer the **simpler** (hash map before DP).
5. Re-estimate the cost and confirm it meets the target from the constraints.

### 5.8 Tips, tricks, and memory hooks

- **R-O-S-P-H-P-C:** Remember, Order, Squeeze, Precompute, Halve, Prioritize, Cache. Say "Rosy Orange Sun, Pink Hat, Pink Cap" or invent your own.
- If a problem mentions **many queries**, think Precompute first.
- If it says **sorted**, think Squeeze or Halve.
- If it says **top K**, think Prioritize.
- If the recursion tree has **repeated nodes**, think Cache.
- The moves **combine**: sort then two pointers; hash map plus prefix sums.

### 5.9 Traps and debugging

- **Applying a move that the input does not allow** (two pointers on unsorted data).
- **Forgetting the cost of the move itself** (sorting is `O(n log n)`).
- **Prefix sum off-by-one** (`prefix` has `n + 1` entries).
- **Binary search on data that is not monotone.**
- **Memoizing with unhashable arguments** (lists cannot be dict keys; use tuples).
- **Heap direction.** Python's `heapq` is a **min**-heap.

### 5.10 Logic-building drills

**D1. Name the move.** (a) A function re-sorts a list before every lookup. (b) A function computes `sum(nums[i:j])` 10⁵ times. (c) A function calls `max(items)` inside a loop of 10⁵ iterations where `items` changes by one element each time. (d) A recursion computes the same `(i, j)` pair many times.

**D2. Predict.** What does `lower_bound([2, 4, 4, 4, 9], 4)` return? What about `lower_bound([2, 4, 4, 4, 9], 5)`?

**D3. Fix.** This prefix-sum code gives wrong answers. Why?

```python
prefix = []
total = 0
for x in nums:
    total += x
    prefix.append(total)
def query(i, j):
    return prefix[j] - prefix[i]
```

**D4. Write.** Using Remember: return `True` if a list has two values that differ by exactly `k` (`k > 0`).

*Answers.* D1: (a) Remember (sort once, or use a set/dict), (b) Precompute, (c) Prioritize, (d) Cache. D2: `1`, then `4`. D3: here `prefix[k]` is the sum of the first `k + 1` items (items `0..k`). So `prefix[j] - prefix[i]` is the sum of items `i + 1..j`, and it leaves out `nums[i]`. The correct sum of `nums[i..j]` is `prefix[j] - prefix[i - 1]`, which needs a special case when `i = 0`. Starting `prefix` with a leading `0` (so `prefix[k]` is the sum of the first `k` items) removes the special case: the sum is `prefix[j + 1] - prefix[i]`. D4:

```python
def has_diff_k(nums, k):
    seen = set()
    for x in nums:
        if x - k in seen or x + k in seen:
            return True
        seen.add(x)
    return False

assert has_diff_k([1, 5, 3, 4, 2], 2) is True
assert has_diff_k([1, 5, 9], 2) is False
```

### 5.11 Exercises with answers

**Easy**

1. Return `True` if the list has a duplicate in `O(n)` time. (Remember.)
2. Given a sorted list, count how many numbers are `< x` in `O(log n)`. (Halve. Use `lower_bound`.)

**Medium**

3. For each query `(i, j)`, return the **count of even numbers** in `nums[i..j]` in `O(1)` per query. (Precompute.)
4. Return the **three largest** distinct values of a list in one pass using `O(1)` space. (Squeeze.)

**Hard**

5. A list is changing: items arrive one at a time, and after each arrival you must report the median. What brute force would you write, and which move helps? (Prioritize; two heaps, Book 4.)

*Answers.*

```python
def count_less(sorted_nums, x):
    return lower_bound(sorted_nums, x)

assert count_less([1, 3, 3, 5, 8], 4) == 3

def even_counts(nums, queries):
    prefix = [0]
    for x in nums:
        prefix.append(prefix[-1] + (1 if x % 2 == 0 else 0))
    return [prefix[j + 1] - prefix[i] for i, j in queries]

assert even_counts([1, 2, 4, 5, 6], [(0, 4), (1, 2), (3, 3)]) == [3, 2, 0]

def top3_distinct(nums):
    a = b = c = None
    for x in nums:
        if x in (a, b, c):
            continue
        if a is None or x > a:
            a, b, c = x, a, b
        elif b is None or x > b:
            b, c = x, b
        elif c is None or x > c:
            c = x
    return [v for v in (a, b, c) if v is not None]

assert top3_distinct([5, 2, 5, 9, 1, 7, 9]) == [9, 7, 5]
assert top3_distinct([4, 4]) == [4]
```

(5) Brute force: after each arrival, sort everything and pick the middle. `O(n² log n)`. Two heaps (a max-heap of the lower half, a min-heap of the upper half) give `O(log n)` per arrival.

### 5.12 Interview questions

**Q: How do you go from a brute force to a better solution?**
I look at what the brute force recomputes between neighboring candidates, then match that to a technique: hashing, sorting, two pointers, prefix sums, binary search, a heap, or caching.

**Q: What does a hash map cost you?**
Extra space, and an average `O(1)` lookup that is not guaranteed in the worst case. Also it cannot give sorted order.

**Q: When would you sort first?**
When the problem is about comparing neighbors, finding pairs by value, merging ranges, or when sorting costs less than the repeated work it saves.

### 5.13 Corner: pattern card for "upgrade moves"

| Part | Content |
|---|---|
| **Signal** | A correct but too-slow brute force. |
| **Idea** | Find the repeated work and remove it with one of seven moves. |
| **Template** | Write the check per candidate, then find what neighbors share. |
| **Invariant** | The faster version returns the same answers as the brute force. |
| **Traps** | Applying a move the input does not allow; forgetting the move's own cost. |

### 5.14 Recall quiz (close the book)

1. List the seven moves in order.
2. What does each of Remember, Precompute, and Cache trade for speed?
3. What is the key question you ask a brute force?
4. What does `prefix[j + 1] - prefix[i]` compute?
5. Is Python's `heapq` a min-heap or a max-heap?

### 5.15 Recap

- **R-O-S-P-H-P-C:** Remember, Order, Squeeze, Precompute, Halve, Prioritize, Cache.
- Match the move to **what the brute force repeats**.
- Moves can **combine**. Always re-estimate the cost.
- The brute force is the **oracle** for the new version.

---

## Chapter 6: Logic-building tools

### 6.1 Why this matters

Sometimes you do not recognize a pattern, and the brute force is not obvious either. Then you need **general thinking tools** that mathematicians and strong programmers use on unfamiliar problems. They are habits, and habits can be trained. This chapter gives ten tools, each with a small problem so you feel it work. Book 7 adds more advanced ones (invariants, parity, pigeonhole, constructive proofs).

### 6.2 Try it first

> **Problem.** `n` people are in a room. Everyone shakes hands with everyone else exactly once. How many handshakes happen? Write a function `handshakes(n)`.

Do not search for a formula. Use small cases: what is the answer for 1, 2, 3, 4 people? Find the pattern. 10 minutes.

### 6.3 The idea: ten tools

**One picture.** A multitool knife. You do not use every blade on every job. You open the one that fits.

| # | Tool | The move |
|---|---|---|
| 1 | **Small cases** | Solve for `n = 1, 2, 3, 4` and look for the pattern |
| 2 | **Draw it** | Put the problem on paper |
| 3 | **Trace** | Run the process by hand (Chapter 2) |
| 4 | **Work backward** | Start from the goal and ask what must come before |
| 5 | **Relax a rule** | Solve an easier version, then add the rule back |
| 6 | **Split into cases** | Handle each situation on its own |
| 7 | **Find the invariant** | Ask what stays true |
| 8 | **Change the representation** | Describe the same data differently |
| 9 | **Reduce to a known problem** | Make it look like one you can solve |
| 10 | **Count contributions** | Instead of building results, ask what each item adds |

### 6.4 Step by step

#### Tool 1: Small cases

For the handshake problem: 1 person → 0; 2 people → 1; 3 people → 3; 4 people → 6. The increments are 1, 2, 3, so the answer for `n` is `0 + 1 + ... + (n-1) = n(n-1)/2`. Why: each of `n` people shakes `n - 1` hands, which counts every handshake twice.

```python
def handshakes(n):
    return n * (n - 1) // 2

assert [handshakes(n) for n in (1, 2, 3, 4)] == [0, 1, 3, 6]
assert handshakes(10) == 45
```

**When to use:** counting, sequences, "how many ways." Always check your guessed formula against a case you did not use to find it (here, `n = 5` gives 10, which you can count by hand).

#### Tool 2: Draw it

Draw arrays as boxes, linked lists as arrows, trees as trees, a grid as a grid. Write the pointers under the boxes. Half of the difficulty in pointer problems vanishes once you can see them.

#### Tool 3: Trace

See Chapter 2. When an idea does not work, trace it on a tiny input to see where it breaks.

#### Tool 4: Work backward

**Problem.** *Jump Game.* `nums[i]` is the maximum jump length from position `i`. Starting at index 0, can you reach the last index?

Think backward: the last index is "good." Position `i` is good if you can jump from `i` to some good position. Walk from the end, keeping the leftmost good position.

```python
def can_jump(nums):
    goal = len(nums) - 1                    # leftmost position known to reach the end
    for i in range(len(nums) - 2, -1, -1):
        if i + nums[i] >= goal:             # from i, we can reach the goal
            goal = i
    return goal == 0

assert can_jump([2, 3, 1, 1, 4]) is True
assert can_jump([3, 2, 1, 0, 4]) is False
assert can_jump([0]) is True
```

`O(n)` time, `O(1)` space. Working backward turned a search over many paths into one pass.

#### Tool 5: Relax a rule

**Problem.** *Subarray Sum Equals K.* Count contiguous subarrays with sum exactly `k`.

Relax: if all numbers are **positive**, a sliding window works (Chapter 3). Now add the rule back: negatives are allowed, so the window breaks. What survives? The prefix-sum idea: the sum of `nums[i..j]` is `prefix[j+1] - prefix[i]`. We want `prefix[j+1] - prefix[i] = k`, so for each `j` we count earlier prefixes equal to `prefix[j+1] - k`. That is **Remember** (a dict of prefix counts).

```python
from collections import defaultdict

def subarray_sum_k(nums, k):
    seen = defaultdict(int)
    seen[0] = 1                    # the empty prefix
    running = 0
    count = 0
    for x in nums:
        running += x
        count += seen[running - k]     # earlier prefixes that make a subarray ending here sum to k
        seen[running] += 1
    return count

assert subarray_sum_k([1, 1, 1], 2) == 2
assert subarray_sum_k([1, -1, 0], 0) == 3
assert subarray_sum_k([3], 3) == 1
```

#### Tool 6: Split into cases

**Problem.** *Almost Palindrome.* Can a string become a palindrome by deleting **at most one** character?

Walk inward from both ends. While the characters match, continue. At the first mismatch there are exactly **two cases**: delete the left character or delete the right character. Check each remaining piece.

```python
def is_pal(s, lo, hi):
    while lo < hi:
        if s[lo] != s[hi]:
            return False
        lo += 1
        hi -= 1
    return True

def almost_palindrome(s):
    lo, hi = 0, len(s) - 1
    while lo < hi:
        if s[lo] != s[hi]:
            return is_pal(s, lo + 1, hi) or is_pal(s, lo, hi - 1)    # the two cases
        lo += 1
        hi -= 1
    return True

assert almost_palindrome("aba") is True
assert almost_palindrome("abca") is True
assert almost_palindrome("abc") is False
```

#### Tool 7: Find the invariant

**Problem.** *Sort Colors.* An array holds only 0s, 1s, and 2s. Sort it in place in one pass.

Keep three regions. **Invariant:** `[0, low)` are all 0s, `[low, mid)` all 1s, `(high, end]` all 2s, and `[mid, high]` is unknown.

```python
def sort_colors(a):
    low, mid, high = 0, 0, len(a) - 1
    while mid <= high:
        if a[mid] == 0:
            a[low], a[mid] = a[mid], a[low]
            low += 1
            mid += 1
        elif a[mid] == 1:
            mid += 1
        else:
            a[mid], a[high] = a[high], a[mid]
            high -= 1                       # don't advance mid: the swapped item is unknown

nums = [2, 0, 2, 1, 1, 0]
sort_colors(nums)
assert nums == [0, 0, 1, 1, 2, 2]
```

The invariant tells you **why** `mid` does not move after the `2` swap: the item swapped in from `high` has not been examined yet.

#### Tool 8: Change the representation

- A 2D grid with `R` rows and `C` columns can be a 1D list: cell `(r, c)` is index `r * C + c`.
- A string can be a **count of letters** (anagram checks) or a **sorted key**.
- A set of choices can be a **bitmask** (Chapter 4).
- A date range can be a number of days since a start date.

```python
from collections import Counter

def is_anagram(a, b):
    return Counter(a) == Counter(b)       # change the string to a letter-count table

assert is_anagram("listen", "silent") is True
assert is_anagram("abc", "abd") is False

R, C = 3, 4
def to_index(r, c): return r * C + c
def to_cell(i): return divmod(i, C)
assert to_index(2, 1) == 9
assert to_cell(9) == (2, 1)
```

#### Tool 9: Reduce to a known problem

"Find three numbers that sum to zero" becomes: for each number `x`, solve **Two Sum** on the rest with target `-x`. "Largest of a stream" becomes "keep a heap." Most new problems are old problems in a costume. Ask: *which problem that I can already solve does this one resemble if I fix one choice?*

#### Tool 10: Count contributions

**Problem.** Return the sum of the sums of **all subarrays** of a list.

Brute force: for every subarray, add up its items (`O(n³)` or `O(n²)`). Instead, ask: how many subarrays contain `nums[i]`? There are `i + 1` choices for the start (any index up to `i`) and `n - i` choices for the end (any index from `i` on). So `nums[i]` contributes `nums[i] × (i + 1) × (n - i)`.

```python
def sum_of_subarray_sums_brute(nums):
    total = 0
    for i in range(len(nums)):
        for j in range(i, len(nums)):
            total += sum(nums[i:j + 1])
    return total

def sum_of_subarray_sums(nums):
    n = len(nums)
    return sum(x * (i + 1) * (n - i) for i, x in enumerate(nums))

assert sum_of_subarray_sums_brute([1, 2, 3]) == 20
assert sum_of_subarray_sums([1, 2, 3]) == 20
assert sum_of_subarray_sums([5]) == 5
```

`O(n²)` or worse → `O(n)`. This "what does each item contribute" move appears in counting problems, in the monotonic-stack problems of Book 3, and in combinatorics.

### 6.5 How to recognize which tool

| Situation | Tool |
|---|---|
| "How many...", a sequence in `n` | 1 Small cases |
| Pointers, trees, grids | 2 Draw it |
| Your idea does not work and you don't know why | 3 Trace |
| One clear goal state, many ways to get there | 4 Work backward |
| The full problem feels too hard | 5 Relax a rule |
| An "if" in the problem with several outcomes | 6 Split into cases |
| An in-place algorithm; a loop that should "make progress" | 7 Invariant |
| Awkward data | 8 Change representation |
| It feels like a problem you know | 9 Reduce |
| Counting over all subarrays, pairs, or subsets | 10 Contributions |

### 6.6 How to think

When stuck, **cycle through the tools** like a checklist. Write one line for each: *"Small cases: n = 1: ..., n = 2: ..."* Often, writing the line triggers the idea.

### 6.7 Tips, tricks, and memory hooks

- **"Smaller, Sketch, Step, Back, Simplify, Split, Stay-true, Switch, Shrink to known, Share-out."** (Ten S-words for the ten tools.) Use your own.
- **If you can solve it for 3 and 4 by hand, you can often solve it for `n`.**
- **A formula guess must survive a fresh case.**
- **Working backward** shines when the end state is simple and the start is complicated.
- **The invariant is the proof.** If you can state it, you can usually trust the code.

### 6.8 Traps and debugging

- **Overfitting small cases.** A pattern in 1, 2, 3 may not continue. Test `n = 5`.
- **Forgetting the original rule** after relaxing it (Tool 5).
- **Missing a case** in a split (Tool 6): list them all, then check they cover everything.
- **Changing representation but losing information** (a sorted key throws away order).
- **Double-counting contributions** (Tool 10): check against the brute force.

### 6.9 Logic-building drills

**D1. Small cases.** How many different ways can you climb `n` stairs if you take 1 or 2 steps at a time? Fill in `n = 1, 2, 3, 4, 5` by hand. What sequence appears?

**D2. Work backward.** Starting from `1`, you can double a number or add 1. What is the fewest steps to reach `10`? Try backward: from `10`, halve if even, otherwise subtract 1.

**D3. Contributions.** In `[1, 2, 3]`, in how many subarrays does `2` appear?

**D4. Cases.** For `a, b` real numbers, list the cases that determine `|a - b|` without calling `abs`.

*Answers.* D1: 1, 2, 3, 5, 8: Fibonacci (the last step was 1 or 2, so `ways(n) = ways(n-1) + ways(n-2)`). D2: backward from 10: 10 → 5 (halve), 5 → 4 (subtract 1), 4 → 2, 2 → 1: 4 steps back. So forward: 1 → 2 → 4 → 5 → 10, **4 steps**. D3: start choices 2 (index 0 or 1), end choices 2 (index 1 or 2): `2 × 2 = 4`. D4: if `a ≥ b` the result is `a - b`, otherwise `b - a`.

### 6.10 Exercises with answers

**Easy**

1. *Sum of the first `n` odd numbers.* Use small cases to guess the formula, then check `n = 6`.
2. *Is a string a palindrome?* Draw it with two arrows and write the loop.

**Medium**

3. *Product of array except self,* without division: `out[i]` is the product of all items except `nums[i]`. Hint: Tool 10 (contributions) and Tool 5 (what if division were allowed?).
4. *Count pairs `(i, j)`, `i < j`, with `nums[i] + nums[j] == target`.* Use Tool 9 (reduce to Two Sum) and Chapter 5 Move 1.

**Hard**

5. *Valid triangle count.* Count triples `(a, b, c)` from a list that can be the sides of a triangle (`a + b > c` for all arrangements). Use Tool 1 (sorting makes only one inequality matter) and the idea of Move 3 (squeeze).

*Answers.*

```python
# 1. 1, 4, 9, 16, ... squares: n^2.
assert sum(2 * i + 1 for i in range(6)) == 36

# 3.
def product_except_self(nums):
    n = len(nums)
    out = [1] * n
    left = 1
    for i in range(n):               # out[i] = product of everything to the left
        out[i] = left
        left *= nums[i]
    right = 1
    for i in range(n - 1, -1, -1):   # multiply by the product of everything to the right
        out[i] *= right
        right *= nums[i]
    return out

assert product_except_self([1, 2, 3, 4]) == [24, 12, 8, 6]
assert product_except_self([2, 0, 3]) == [0, 6, 0]

# 4.
from collections import Counter
def count_pairs(nums, target):
    seen = Counter()
    pairs = 0
    for x in nums:
        pairs += seen[target - x]       # earlier items that complete a pair with x
        seen[x] += 1
    return pairs

assert count_pairs([1, 5, 3, 3, 7], 6) == 2
assert count_pairs([2, 2, 2], 4) == 3

# 5.
def triangle_count(nums):
    nums = sorted(nums)
    count = 0
    for c in range(len(nums) - 1, 1, -1):         # c is the largest side
        a, b = 0, c - 1
        while a < b:
            if nums[a] + nums[b] > nums[c]:
                count += b - a                    # every a' in [a, b) works with this b
                b -= 1
            else:
                a += 1
    return count

assert triangle_count([2, 2, 3, 4]) == 3
assert triangle_count([4, 2, 3, 4]) == 4
```

Check of (5): `[2, 2, 3, 4]`: the valid triples are `(2, 2, 3)`, `(2, 3, 4)`, `(2, 3, 4)` (using the other `2`) = 3. `(2, 2, 4)` fails because `2 + 2 = 4` is not greater than 4.

### 6.11 Interview questions

**Q: You've never seen this type of problem. What do you do?**
I work small examples, look for a pattern, draw it, and try to relate it to a problem I know. If there's a constraint making it hard, I solve a relaxed version first.

**Q: How do you check a formula you derived?**
Against a case I didn't use to derive it, and against a brute force.

**Q: What is an invariant, and why does it matter?**
A condition true before and after every loop step. It explains why the algorithm is correct and tells you where bugs can hide.

### 6.12 Corner: the toolbox as a habit

Strong problem solvers do not wait for inspiration. They **run a list**. Write the ten tools on a card and, at the 10-minute mark of any stuck problem, go through them with a pencil. Over weeks, the ones that fit you will become automatic.

### 6.13 Recall quiz (close the book)

1. Name all ten tools.
2. Which tool turns "subarray sum equals k with negatives" into a hash map problem?
3. What is the invariant in Sort Colors?
4. How many subarrays contain the item at index `i` in an `n`-item array?
5. Why must you test a guessed formula on a fresh case?

### 6.14 Recap

- Ten tools: small cases, draw, trace, work backward, relax, split, invariant, representation, reduce, contributions.
- When stuck, **cycle through them** with a pencil.
- Guesses need a **fresh test**; invariants **explain** code.
- Book 7 extends these with invariants, parity, pigeonhole, and constructive thinking.

---

# Part 3: Measuring and checking

---

## Chapter 7: Big-O: how to measure an algorithm

### 7.1 Why this matters

Two correct solutions can differ by a factor of a million in speed. Big-O is the language for saying *how the work grows as the input grows*. You need it for three things: to **choose** an approach before coding (using the input size), to **explain** your solution in an interview, and to **spot** a slow solution by reading it.

### 7.2 Try it first

Count the number of times `work()` is called for each snippet, as a function of `n`. Then rank them from slowest-growing to fastest-growing. 10 minutes.

```python
# fragment
# A
for i in range(n):
    work()

# B
for i in range(n):
    for j in range(n):
        work()

# C
i = 1
while i < n:
    work()
    i *= 2

# D
for i in range(n):
    for j in range(i, n):
        work()

# E
work()
work()
work()
```

Which one is the "doubling" loop? What does `n = 1000` give in each?

### 7.3 The idea in plain words

**Big-O** describes how the **number of basic steps** grows when the input size `n` grows. We ignore constants and small terms, because for large `n` only the fastest-growing part matters.

**One picture.** Imagine doubling the input and watching the time:

- Time stays the same → `O(1)`.
- Time grows a little (one extra step) → `O(log n)`.
- Time doubles → `O(n)`.
- Time a bit more than doubles → `O(n log n)`.
- Time quadruples → `O(n²)`.
- Time squares → `O(2ⁿ)`.

| Name | Doubling `n` does this | `n = 10` | `n = 1,000` | `n = 100,000` |
|---|---|---|---|---|
| `O(1)` constant | same | 1 | 1 | 1 |
| `O(log n)` logarithmic | +1 step | 3 | 10 | 17 |
| `O(n)` linear | ×2 | 10 | 1,000 | 100,000 |
| `O(n log n)` | a bit over ×2 | 33 | 10,000 | 1,700,000 |
| `O(n²)` quadratic | ×4 | 100 | 1,000,000 | 10,000,000,000 |
| `O(n³)` cubic | ×8 | 1,000 | 10⁹ | 10¹⁵ |
| `O(2ⁿ)` exponential | squares | 1,024 | ~10³⁰¹ | impossible |
| `O(n!)` factorial | worse | 3,628,800 | impossible | impossible |

The `n = 100,000` column shows why `O(n²)` fails for large inputs: ten billion steps takes minutes to hours, while `O(n log n)` is instant.

### 7.4 Step by step

#### Rule 1: Count the steps of the loops

Answer for the Try-it-first snippets:

| Snippet | Steps | Big-O |
|---|---|---|
| A | `n` | `O(n)` |
| B | `n × n` | `O(n²)` |
| C | `i` doubles: 1, 2, 4, 8, ... until `n` → about `log₂ n` | `O(log n)` |
| D | `n + (n-1) + ... + 1 = n(n+1)/2` | `O(n²)` |
| E | 3 | `O(1)` |

```python
def steps_single(n):
    count = 0
    for i in range(n):
        count += 1
    return count

def steps_square(n):
    count = 0
    for i in range(n):
        for j in range(n):
            count += 1
    return count

def steps_doubling(n):
    count, i = 0, 1
    while i < n:
        count += 1
        i *= 2
    return count

def steps_triangle(n):
    count = 0
    for i in range(n):
        for j in range(i, n):
            count += 1
    return count

assert steps_single(1000) == 1000
assert steps_square(100) == 10000
assert steps_doubling(1000) == 10
assert steps_triangle(10) == 55           # 10 * 11 / 2
```

Triangle `D` does `n(n+1)/2` steps, which is half of `n²` plus a bit. We drop the `1/2` (a constant) and the `+ n/2` (a smaller term). The result is `O(n²)`.

#### Rule 2: Drop constants and smaller terms

- `3n + 5` → `O(n)`.
- `n² + n` → `O(n²)`.
- `2n + n log n` → `O(n log n)`.
- `100` steps no matter what → `O(1)`.

Constants matter in real life (a loop with a heavy body is slower), but Big-O tells you what happens when `n` gets large.

#### Rule 3: Sequential adds, nested multiplies

```python
# fragment
for x in a:        # O(n)
    work()
for y in b:        # O(m)
    work()
# total: O(n + m)

for x in a:        # O(n)
    for y in b:    # O(m) for each x
        work()
# total: O(n * m)
```

If the inputs are different things (two lists), use **different letters**. Writing `O(n²)` for two lists of different sizes is wrong.

#### Rule 4: Halving gives `log n`

A loop that cuts the problem in half each step runs `log₂ n` times. Binary search, balanced trees, and `i *= 2` loops all work this way. (`log₂ 1,000,000` is about 20.)

#### Rule 5: Hidden costs inside a line

A single line can hide a loop:

| Line | Hidden cost |
|---|---|
| `x in some_list` | `O(n)` |
| `some_list.pop(0)`, `some_list.insert(0, x)` | `O(n)` |
| `sorted(a)`, `a.sort()` | `O(n log n)` |
| `a + b` for lists | `O(len(a) + len(b))` |
| `a[i:j]` | `O(j - i)` |
| `s += "x"` in a loop (strings) | `O(n²)` total |
| `max(a)`, `min(a)`, `sum(a)` | `O(n)` |

So `for x in a: if x in other_list: ...` is `O(n × m)`, not `O(n)`. Chapter 8 has the full table.

#### Rule 6: Worst, best, average

Big-O usually means the **worst case** unless said otherwise. Quicksort is `O(n log n)` on average and `O(n²)` in the worst case. A hash lookup is `O(1)` on average, `O(n)` in a rare worst case. In an interview, say which you mean.

#### Rule 7: Recursion costs

| Recurrence | Meaning | Result |
|---|---|---|
| `T(n) = T(n-1) + O(1)` | one call each level, constant work | `O(n)` |
| `T(n) = T(n-1) + O(n)` | one call, linear work | `O(n²)` |
| `T(n) = 2 T(n-1) + O(1)` | two calls, one level smaller | `O(2ⁿ)` |
| `T(n) = T(n/2) + O(1)` | one call, half the size | `O(log n)` |
| `T(n) = 2 T(n/2) + O(n)` | two halves, linear merge | `O(n log n)` |

Picture the recursion as a tree: cost = (number of nodes) × (work per node).

#### Rule 8: Space complexity

Space is the **extra** memory used besides the input. Count: new lists or dicts you build, plus the recursion depth (each pending call takes space).

| Code | Extra space |
|---|---|
| A few variables | `O(1)` |
| A set of seen items | `O(n)` |
| An `n × m` table | `O(n × m)` |
| Recursion depth `d` | `O(d)` |

### 7.5 From constraints to the algorithm

Before coding, read the **input size** and decide the target:

| Input size `n` | Target | Typical approaches |
|---|---|---|
| ≤ 12 | `O(n!)` | all orderings |
| ≤ 25 | `O(2ⁿ)` | all subsets |
| ≤ 500 | `O(n³)` | triple loops, Floyd-Warshall |
| ≤ 5,000 | `O(n²)` | double loops, 2D DP |
| ≤ 10⁵ | `O(n log n)` | sort, heap, binary search |
| ≤ 10⁶ | `O(n)` | single pass, prefix sums |
| ≥ 10⁹ | `O(log n)` | binary search, math |

Python does roughly 10⁶ to 10⁷ simple operations per second in a loop, so aim for about 10⁷ steps at most.

**Example.** "`n ≤ 10⁵`, find two numbers summing to a target." Nested loops: `10¹⁰` steps, too slow. Hash map: `10⁵` steps. Fine.

### 7.6 How to recognize the cost of code

Ask three questions while reading code:

1. **How many times does each loop run?** In terms of which input?
2. **What does each line cost?** Watch for `in` on a list, slicing, string `+`.
3. **Does a recursive call split the problem or just shrink it by one?**

### 7.7 Tips, tricks, and memory hooks

- **"Count the loops."** One loop `n`, nested `n²`, halving `log n`.
- **`n log n` is the cost of sorting.** If sorting is allowed, it is a cheap first step.
- **Two inputs, two letters.**
- **Double the input in your head.** What happens to the time?
- **Anything with `2ⁿ` or `n!` only works for tiny `n`.**
- **State space too.** Interviewers often ask.

### 7.8 Traps and debugging

- **Thinking `O(2n)` and `O(n)` differ.** They do not.
- **Calling every nested loop `O(n²)`.** An inner loop that runs `i` times is `n²/2` in total, still `O(n²)`. But an inner loop whose bound shrinks fast (for example, one that runs `n / i` times) can total only `O(n log n)`. Count the inner loop's *total* work.
- **Hiding a loop in `in`, slicing, or `+`.**
- **Using Big-O to claim one solution is always faster.** For small `n`, constants dominate.
- **Mixing up average and worst case.**
- **Forgetting recursion stack in space.**

### 7.9 Logic-building drills

**D1. Predict.** `steps_triangle(100)` returns? `steps_doubling(1024)` returns?

**D2. Rank.** Order from fastest to slowest at large `n`: `O(n log n)`, `O(n)`, `O(2ⁿ)`, `O(log n)`, `O(n²)`, `O(1)`.

**D3. Cost.** What is the cost of each?

```python
# (a)
def f(a):
    for x in a:
        if x in a:         # a is a list
            pass

# (b)
def g(n):
    if n == 0:
        return
    g(n - 1)
    g(n - 1)

# (c)
def h(s):
    out = ""
    for ch in s:
        out += ch
    return out
```

**D4. Choose.** `n ≤ 3,000` and you must count pairs with a property. Is `O(n²)` acceptable in Python?

*Answers.* D1: `5050`; `10`. D2: `O(1)`, `O(log n)`, `O(n)`, `O(n log n)`, `O(n²)`, `O(2ⁿ)`. D3: (a) `O(n²)` (the `in` scans the list); (b) `O(2ⁿ)` (two calls per level, depth `n`); (c) `O(n²)` in principle for building a string by repeated `+=` (CPython often optimizes this, but you should not count on it; use `"".join`). D4: `3000² = 9 × 10⁶` simple steps. Yes, a few seconds at worst.

### 7.10 Exercises with answers

**Easy**

1. State the time and space of `def f(a): return sum(a) / len(a)`.
2. State the time of a loop `for i in range(n): for j in range(10): work()`.

**Medium**

3. What is the time of this?

```python
def count(a):
    total = 0
    for i in range(len(a)):
        j = 1
        while j < len(a):
            total += a[j]
            j *= 2
    return total
```

4. What is the time and space of building `prefix` sums of a list and answering `q` queries?

**Hard**

5. A recursion `def r(n): if n <= 1: return 1; return r(n // 2) + r(n // 2) + n`. Find its time. (Hint: `T(n) = 2T(n/2) + n`.)

*Answers.* 1: time `O(n)`, space `O(1)`. 2: `O(n)` (the inner loop is a constant 10). 3: `n` iterations of an inner loop that runs about `log₂ n` times: `O(n log n)`. 4: build `O(n)`, queries `O(q)`; total `O(n + q)` time, `O(n)` space. 5: `O(n log n)`: there are `log n` levels and each does `n` total work.

### 7.11 Interview questions

**Q: What is the time complexity of your solution?**
Give the final form, and say what `n` is. For example: "`O(n log n)` for sorting plus `O(n)` for the scan, so `O(n log n)` overall, and `O(n)` extra space."

**Q: Why do we drop constants?**
Because Big-O describes growth for large inputs. `3n` and `n` both double when the input doubles.

**Q: What is the difference between `O(n)` and `Θ(n)`?**
`O` is an upper bound, `Θ` is a tight bound. Most interviews use `O` loosely to mean the tight bound.

**Q: Is `O(n²)` always bad?**
No. For `n ≤ 5,000` it is fine. Check the constraints.

### 7.12 Corner: pattern card for "measuring"

| Part | Content |
|---|---|
| **Signal** | Every solution. Every interview. |
| **Idea** | Count how steps grow with `n`. Drop constants. |
| **Template** | Loops multiply, sequences add, halving is `log`. |
| **Invariant** | Cost is judged for the **worst case** unless stated. |
| **Traps** | Hidden loops (`in`, slicing, `+`), forgetting space, two inputs. |

### 7.13 Recall quiz (close the book)

1. What is the Big-O of a loop that doubles `i` each step?
2. What does `x in list` cost? What about `x in set`?
3. What is the cost of recursion `T(n) = 2T(n-1) + O(1)`?
4. For `n = 10⁵`, which complexities are feasible?
5. What does "extra space" include?

### 7.14 Recap

- Big-O = **growth**, not seconds. Drop constants and smaller terms.
- **Loops multiply, sequences add, halving is `log n`.**
- Watch for **hidden costs** (`in` on lists, slicing, string `+`).
- Use the input size to pick the **target complexity** before coding.
- Always state **time and space**.

---

## Chapter 8: Amortized cost, Python costs, and space

### 8.1 Why this matters

Big-O for a single operation can mislead. Appending to a Python list is "usually instant but sometimes copies everything." Is it `O(1)` or `O(n)`? The answer, **amortized `O(1)`**, explains why two pointers and sliding windows are linear even though they have loops inside loops. This chapter also gives the **cost table of Python operations**, which decides many real choices (list vs `deque`, string `+` vs `join`).

### 8.2 Try it first

A dynamic array doubles its capacity when full. You append `n` items, starting from capacity 1. Roughly how many **item copies** happen in total (not per append)? Guess, then simulate it on paper for `n = 8`.

### 8.3 The idea in plain words

**Amortized cost** is the *average cost per operation over a whole sequence of operations*, even if some single operations are expensive. A rare costly step is paid for by many cheap steps.

**One picture.** A monthly gym fee. One big payment each month looks expensive, but spread over 30 days it is cheap per day.

### 8.4 Step by step

#### The dynamic array

A Python `list` has spare room. When it fills up, it allocates a bigger block (about 1.125× in CPython, but the doubling model gives the same conclusion) and copies everything. Let us simulate doubling and count copies:

```python
def count_copies(n):
    capacity, size, copies = 1, 0, 0
    for _ in range(n):
        if size == capacity:
            copies += size            # copy every existing item
            capacity *= 2
        size += 1
    return copies

assert count_copies(8) == 7           # copies at sizes 1, 2, 4 -> 1 + 2 + 4
assert count_copies(1000) < 2 * 1000
assert count_copies(10**5) < 2 * 10**5
```

The copies are `1 + 2 + 4 + ... + n/2 < n`. So `n` appends cost at most about `2n` steps in total: **`O(1)` amortized per append**.

#### Where amortized shows up in algorithms

**Sliding window / two pointers.** Inside a `for right` loop there is a `while left < ...` loop. It looks like `O(n²)`, but `left` only moves forward and never exceeds `n`. Over the *whole* run, `right` moves `n` times and `left` moves at most `n` times: `O(n)`.

**Monotonic stack.** Each item is pushed once and popped at most once, so `n` items cost at most `2n` operations (Book 3).

**Counting argument.** Whenever an inner loop's total number of iterations across the entire run is bounded, the whole thing is linear. Ask: *how many times can a single item be processed by the inner loop in total?*

```python
def window_step_count(nums, s):
    """Counts how many times the window loops run in total."""
    steps = 0
    left = 0
    total = 0
    for right in range(len(nums)):
        total += nums[right]
        steps += 1
        while total >= s:
            total -= nums[left]
            left += 1
            steps += 1
    return steps

nums = [1] * 1000
assert window_step_count(nums, 5) <= 2 * len(nums)
```

#### The Python cost table

| Operation | List | Deque | Set / dict | String |
|---|---|---|---|---|
| Index `a[i]` | `O(1)` | `O(n)` in the middle | n/a | `O(1)` |
| `len` | `O(1)` | `O(1)` | `O(1)` | `O(1)` |
| Append at end | amortized `O(1)` | `O(1)` | add: avg `O(1)` | n/a |
| Pop from end | `O(1)` | `O(1)` | `pop`: avg `O(1)` | n/a |
| **Pop / insert at front** | **`O(n)`** | **`O(1)`** | n/a | n/a |
| Insert / delete in middle | `O(n)` | `O(n)` | delete: avg `O(1)` | n/a |
| `x in a` | **`O(n)`** | `O(n)` | **avg `O(1)`** | `O(n)` |
| Slice `a[i:j]` | `O(j - i)` | n/a | n/a | `O(j - i)` |
| Concatenate `a + b` | `O(len a + len b)` | n/a | n/a | `O(len a + len b)` |
| Sort | `O(n log n)` | n/a | n/a | n/a |
| `min`, `max`, `sum` | `O(n)` | `O(n)` | `O(n)` | n/a |
| Reverse | `O(n)` | `O(n)` | n/a | `s[::-1]` is `O(n)` |

Other standard-library costs:

| Tool | Cost |
|---|---|
| `heapq.heappush`, `heappop` | `O(log n)` |
| `heapq.heapify(list)` | `O(n)` |
| `heap[0]` (peek the min) | `O(1)` |
| `bisect.bisect_left(a, x)` | `O(log n)` search (insertion with `insort` is `O(n)`) |
| `collections.Counter(a)` | `O(n)` |
| `"".join(parts)` | `O(total length)` |
| `sorted(a, key=...)` | `O(n log n)` plus the key calls |

**Why `pop(0)` is slow.** Removing the first item shifts every other item one slot left. Use `collections.deque` and `popleft()` for queues.

```python
from collections import deque

q = deque([1, 2, 3])
q.append(4)                    # O(1)
assert q.popleft() == 1        # O(1); list.pop(0) would be O(n)
assert list(q) == [2, 3, 4]
```

**Why string `+=` in a loop is slow.** Strings are immutable. Each `+=` may build a new string, copying everything so far. Collect pieces in a list and `join` once:

```python
pieces = []
for ch in "hello":
    pieces.append(ch.upper())
result = "".join(pieces)
assert result == "HELLO"
```

**Timing demonstration (illustrative: the numbers vary by machine).**

```python
import time
from collections import deque

def time_it(fn):
    start = time.perf_counter()
    fn()
    return time.perf_counter() - start

n = 20000

def list_pop_front():
    a = list(range(n))
    while a:
        a.pop(0)

def deque_popleft():
    d = deque(range(n))
    while d:
        d.popleft()

t_list = time_it(list_pop_front)
t_deque = time_it(deque_popleft)
print(f"list.pop(0): {t_list:.4f}s   deque.popleft(): {t_deque:.4f}s")
```

You will usually see the list version many times slower, and the gap grows with `n`. Do not assert on timings, because machines differ.

#### Recursion depth in Python

Python limits recursion depth (by default about 1,000). Deep recursion raises `RecursionError`:

```python
def depth(n):
    return 0 if n == 0 else 1 + depth(n - 1)

assert depth(500) == 500
try:
    depth(10**6)
except RecursionError:
    print("RecursionError: use a loop or an explicit stack for deep recursion")
```

Options: rewrite as a loop or use an explicit stack (Books 3 and 5). In contests, people raise the limit with `sys.setrecursionlimit`, which can crash the interpreter if overdone.

#### How much memory?

Python objects are heavy: a small `int` object takes about 28 bytes, and a list stores an 8-byte pointer for each item. A list of `10⁷` ints can already use hundreds of MB. For huge data in a contest you would use arrays of fixed-size numbers (`array` module, or NumPy). For interviews, memory limits rarely matter beyond "do not build an `n²` table when `n = 10⁵`."

### 8.5 How to recognize

| You see... | Think |
|---|---|
| A loop inside a loop, but the inner index only moves forward | Amortized `O(n)` |
| A queue with `pop(0)` | Change to `deque` |
| `s += piece` in a loop | Use `join` |
| `x in list` inside a loop | Use a set |
| Deep recursion on a long chain | Convert to a loop or stack |

### 8.6 How to think

When evaluating a nested loop, **do not multiply blindly**. Ask: *Is the inner loop's total across all outer iterations bounded?* If a pointer only moves forward, or each item is pushed and popped once, the total is linear.

### 8.7 Tips, tricks, and memory hooks

- **"Each item enters once and leaves once."** That is the usual amortized argument.
- **`deque` for queues, `list` for stacks.**
- **`set` for membership, `dict` for lookup.**
- **`join`, not `+=`, for strings.**
- Know that `x in list` hides a loop.

### 8.8 Traps and debugging

- **Calling a two-pointer solution `O(n²)`** because there is a loop inside a loop.
- **Using `list.pop(0)` for BFS.**
- **Slicing inside a loop** (`a[i:]` copies `O(n)` each time).
- **Believing hash operations are always `O(1)`.** Average only.
- **Recursion on 10⁵ items** without checking the depth limit.

### 8.9 Logic-building drills

**D1. Predict.** `count_copies(16)`? (Copies at sizes 1, 2, 4, 8.)
**D2. Cost.** What is the time of `for x in nums: if x in set(nums): ...`? (Careful: `set(nums)` is built every iteration.)
**D3. Fix.** This BFS is slow for large queues. What one-line change helps?

```python
# fragment
queue = [start]
while queue:
    node = queue.pop(0)
    ...
```

**D4. Explain.** Why is a monotonic stack linear even though a `while` loop runs inside the `for` loop?

*Answers.* D1: `15`. D2: `O(n²)`, because `set(nums)` costs `O(n)` and it runs `n` times. Build the set once. D3: use `deque` and `popleft()`. D4: each item is pushed once and popped at most once, so the total number of pops across the whole run is at most `n`.

### 8.10 Exercises with answers

**Easy**

1. Which is faster for checking membership among `10⁶` items: a list or a set? Why?
2. Rewrite `s = ""; for w in words: s += w + " "` using `join`.

**Medium**

3. Prove that two pointers (`left`, `right` both only moving forward) cost `O(n)`.
4. Count the steps of this and state its complexity:

```python
def f(n):
    i = 1
    total = 0
    while i < n:
        for j in range(i):
            total += 1
        i *= 2
    return total
```

**Hard**

5. A list-based queue does `n` pushes and `n` pops from the front. What is the total time? How does `deque` change it?

*Answers.* 1: a set (`O(1)` average vs `O(n)`). 2: `s = " ".join(words) + " "` (or `"".join(w + " " for w in words)`). 3: `right` moves at most `n` times and `left` at most `n` times; each step does constant work, so at most `2n` steps. 4: the inner loop runs `1 + 2 + 4 + ... < 2n` times in total, so `O(n)`:

```python
def f(n):
    i = 1
    total = 0
    while i < n:
        for j in range(i):
            total += 1
        i *= 2
    return total

assert f(8) == 7            # 1 + 2 + 4
assert f(1024) == 1023
```

5: the list version is `O(n²)` (each pop shifts up to `n` items). A `deque` makes it `O(n)`.

### 8.11 Interview questions

**Q: What does amortized `O(1)` mean?**
Average cost per operation over a sequence, even though a few operations are expensive. List `append` is the classic example.

**Q: Why is your window solution `O(n)` and not `O(n²)`?**
`left` only moves right and never passes `right`, so each index is added once and removed at most once.

**Q: What is the cost of `x in some_set` vs `x in some_list`?**
Average `O(1)` vs `O(n)`. Hashing computes a slot directly.

**Q: What are the downsides of recursion in Python?**
A depth limit (around 1,000 by default) and function-call overhead. For deep recursion, use iteration or an explicit stack.

### 8.12 Corner: pattern card for "amortized"

| Part | Content |
|---|---|
| **Signal** | A loop inside a loop where the inner index only moves one way. |
| **Idea** | Count total work across the whole run, not per outer step. |
| **Template** | "Each item is added once and removed once." |
| **Invariant** | A pointer never moves backward. |
| **Traps** | Resetting a pointer (it breaks the argument), `pop(0)`, hidden slices. |

### 8.13 Recall quiz (close the book)

1. What is the amortized cost of list `append`? Why?
2. What replaces `list.pop(0)` for a queue?
3. What is the cost of `heapq.heapify`?
4. Why is string `+=` in a loop slow?
5. What is Python's default recursion limit, approximately?

### 8.14 Recap

- **Amortized**: average per operation over the whole run.
- **Total work counting** proves two pointers and monotonic stacks are linear.
- Memorize the **cost table**: list vs `deque` vs set/dict vs string.
- `join` for strings, `deque` for queues, set for membership.
- Recursion depth is limited in Python.

---

## Chapter 9: Testing your own solutions

### 9.1 Why this matters

On LeetCode a judge tells you if you are right. In an interview, in a contest with hidden tests, and in real work, nobody does. **You** must be able to find your own bugs. There is a method for it: compare your fast solution to a brute force on thousands of random small inputs. It finds nearly every bug that matters, and it is the main reason we write the brute force first.

### 9.2 Try it first

This code is supposed to count the pairs `(i, j)` with `i < j` and `nums[i] + nums[j] == target`. It looks fine. Without running it, try to find an input where it gives a wrong answer.

```python
def count_pairs_fast(nums, target):
    seen = set()
    count = 0
    for x in nums:
        if target - x in seen:
            count += 1
        seen.add(x)
    return count
```

### 9.3 The idea in plain words

A **stress test** feeds the same random input to two solutions that should agree, and stops at the first disagreement. The slow one (brute force) is simple, so it is almost certainly right. If the fast one disagrees, you have a **small, reproducible failing input**.

**One picture.** Two clocks, one slow but trustworthy, one fast but new. If they ever show different times, you have found the bug.

### 9.4 Step by step

#### Step 1: The comparison harness

```python
import copy
import random

def compare(fast, brute, make_input, trials=1000, seed=0):
    """Return None if fast and brute always agree, else (args, fast_result, brute_result)."""
    rng = random.Random(seed)
    for _ in range(trials):
        args = make_input(rng)
        got = fast(*copy.deepcopy(args))      # deepcopy: functions may modify their input
        want = brute(*copy.deepcopy(args))
        if got != want:
            return args, got, want
    return None
```

#### Step 2: Use it on the Try-it-first function

```python
def count_pairs_brute(nums, target):
    count = 0
    for i in range(len(nums)):
        for j in range(i + 1, len(nums)):
            if nums[i] + nums[j] == target:
                count += 1
    return count

def count_pairs_fast(nums, target):
    seen = set()
    count = 0
    for x in nums:
        if target - x in seen:
            count += 1                 # BUG: counts at most one partner per x
        seen.add(x)
    return count

def make_pair_input(rng):
    n = rng.randint(0, 6)
    return [rng.randint(0, 4) for _ in range(n)], rng.randint(0, 8)   # small values -> many duplicates

failure = compare(count_pairs_fast, count_pairs_brute, make_pair_input)
assert failure is not None             # the harness caught the bug
args, got, want = failure
assert got != want
```

Say `nums = [2, 2, 2]`, `target = 4`. There are 3 valid pairs, but the set holds one `2`, so the fast code finds 2. **Duplicates** are the trap. The fix is to count with a counter of how many times each value has appeared:

```python
from collections import Counter

def count_pairs_fixed(nums, target):
    seen = Counter()
    count = 0
    for x in nums:
        count += seen[target - x]       # all earlier partners, not just one
        seen[x] += 1
    return count

assert compare(count_pairs_fixed, count_pairs_brute, make_pair_input, trials=2000) is None
```

Notice why the generator used **small values in a small range**: it forces collisions and duplicates. **Random tests with huge ranges rarely hit edge cases.** Choose the range to make coincidences likely.

#### Step 3: Shrink the failing input

A failing input with 6 items is harder to debug than one with 2. Remove items while it still fails:

```python
def shrink_list(nums, target, still_fails):
    """Remove items one at a time as long as the failure remains."""
    nums = list(nums)
    changed = True
    while changed:
        changed = False
        for i in range(len(nums)):
            smaller = nums[:i] + nums[i + 1:]
            if still_fails(smaller, target):
                nums = smaller
                changed = True
                break
    return nums

def fails(nums, target):
    return count_pairs_fast(nums, target) != count_pairs_brute(nums, target)

args, got, want = compare(count_pairs_fast, count_pairs_brute, make_pair_input)
small = shrink_list(args[0], args[1], fails)
assert fails(small, args[1])
assert len(small) <= len(args[0])
assert len(small) <= 3
```

Smaller inputs are easier to trace by hand (Chapter 2).

#### Step 4: Testing when you have no brute force

Sometimes a brute force is hard to write. Then check **properties** that any correct answer has:

| Problem | Property to check |
|---|---|
| Sorting | output is in order; same items as the input |
| Search | the returned index holds the target (or no item matches) |
| Shortest-length problems | no shorter valid answer exists on tiny inputs |
| Merge | output length equals the sum of the input lengths |

```python
def my_sort(a):
    return sorted(a)

def check_sort(rng):
    a = [rng.randint(-5, 5) for _ in range(rng.randint(0, 8))]
    out = my_sort(a)
    assert all(out[i] <= out[i + 1] for i in range(len(out) - 1))     # ordered
    assert sorted(a) == sorted(out)                                    # same items

rng = random.Random(1)
for _ in range(500):
    check_sort(rng)
```

#### Step 5: Edge-case checklist

Run this list before saying "done":

| Case | Example |
|---|---|
| Empty input | `[]`, `""` |
| One item | `[5]` |
| Two items | `[1, 2]` |
| All items equal | `[7, 7, 7]` |
| Already sorted / reverse sorted | `[1, 2, 3]`, `[3, 2, 1]` |
| Duplicates | `[2, 2, 3]` |
| Negatives and zero | `[-1, 0, 1]` |
| Largest size allowed | `n = 10⁵` (check speed, not just correctness) |
| Answer at the very start or the very end | |
| No answer exists | |

#### Step 6: Test the speed on a worst case

A correct solution that times out is still wrong. Build the biggest, nastiest input and time it:

```python
import time

def timed(fn, *args):
    start = time.perf_counter()
    result = fn(*args)
    return result, time.perf_counter() - start

def two_sum_fast(nums, target):
    seen = {}
    for i, x in enumerate(nums):
        if target - x in seen:
            return [seen[target - x], i]
        seen[x] = i

big = list(range(200_000))
result, seconds = timed(two_sum_fast, big, 199_998 + 199_999)     # the pair sits at the very end
assert result == [199_998, 199_999]
assert seconds < 5                  # generous limit; the point is that it finishes quickly
```

Worst-case inputs depend on the algorithm: sorted data for naive quicksort, all-equal values for hashing collisions in some designs, the answer at the end for early-exit loops, a long chain for recursion depth.

### 9.5 How to recognize the need

- Always, for any solution you wrote without a judge.
- Especially when the code has **indices, boundaries, or duplicates**.
- When a trace on one example works but you are not sure about others.

### 9.6 How to think: a debugging recipe

1. **Reproduce:** get a failing input (random compare or a hand-picked case).
2. **Shrink:** make it as small as possible.
3. **Trace:** build the trace table by hand (Chapter 2).
4. **Locate:** find the first row where your table and the code differ, or the first place the fast and brute versions diverge.
5. **Fix** one thing. Re-run the full comparison.
6. **Add** the failing input to your list of permanent tests.

### 9.7 Tips, tricks, and memory hooks

- **"Small values, small sizes, many trials."**
- **`deepcopy` the input** if your function mutates it.
- **Fix the seed** so a failure can be reproduced.
- **A brute force you do not trust is worthless.** Test it by hand on three tiny cases.
- **Keep a file of regression tests** (the failing cases you found).

### 9.8 Traps and debugging

- **Random ranges too wide**, so duplicates never occur.
- **Comparing floats with `==`** (use `abs(a - b) < 1e-9`).
- **A brute force with the same bug** as the fast version because you copied the logic. Write it a different way.
- **Multiple valid answers.** If the problem allows several answers (e.g., "any pair"), do not compare outputs. Check that the output is *valid*.
- **Mutating the input** inside the solution, so the brute force receives a changed input. (`deepcopy` solves this.)

### 9.9 Logic-building drills

**D1. Spot the gap.** Which of these generators would you use to find bugs in a sliding-window solution that handles duplicates: (a) `n` up to 10⁵ with values up to 10⁹; (b) `n` up to 8 with values 1 to 3?

**D2. Multiple answers.** *Two Sum* may have several valid index pairs. How should you test the fast version against the brute force?

**D3. Properties.** List two properties you would check for a function `merge_sorted(a, b)`.

**D4. Fix.** The harness compares a function that sorts its input in place with one that returns a new list, and reports a mismatch every time. Why?

*Answers.* D1: (b). Small ranges produce collisions and duplicates. Use (a) separately for speed testing. D2: check that the fast result is a **valid** pair (`nums[i] + nums[j] == target`, `i != j`), and that "no answer" agrees with the brute force. D3: the output is sorted; its length equals `len(a) + len(b)`; sorted(a + b) equals the output. D4: the in-place function returns `None`. Compare the modified list instead.

### 9.10 Exercises with answers

**Easy**

1. Write a generator for lists of 0 to 8 integers between -3 and 3.
2. Write a brute-force `max_subarray_brute` and test Kadane's algorithm against it.

**Medium**

3. Stress test `lower_bound` against a linear-scan version.
4. Is this window solution correct? Use `compare` against a brute force to decide, and say what evidence you have:

```python
# fragment: the function to check
def longest_unique_check(s):
    seen = set()
    left = best = 0
    for right, ch in enumerate(s):
        while ch in seen:
            seen.remove(s[left])
            left += 1
        seen.add(ch)
        best = max(best, right - left + 1)
    return best
```

(This one is correct. The exercise is to *confirm that with the harness*, and notice that you cannot be sure from a few examples.)

**Hard**

5. Write a stress test for `sort_colors` (Chapter 6) using properties only.

*Answers.*

```python
import random
from bisect import bisect_left

def make_list(rng):
    return ([rng.randint(-3, 3) for _ in range(rng.randint(0, 8))],)

def max_subarray_brute(nums):
    best = nums[0]
    for i in range(len(nums)):
        total = 0
        for j in range(i, len(nums)):
            total += nums[j]
            best = max(best, total)
    return best

def kadane(nums):
    best = cur = nums[0]
    for x in nums[1:]:
        cur = max(x, cur + x)
        best = max(best, cur)
    return best

def make_nonempty(rng):
    return ([rng.randint(-3, 3) for _ in range(rng.randint(1, 8))],)

assert compare(kadane, max_subarray_brute, make_nonempty, trials=2000) is None

def lower_bound(nums, target):
    lo, hi = 0, len(nums)
    while lo < hi:
        mid = (lo + hi) // 2
        if nums[mid] < target:
            lo = mid + 1
        else:
            hi = mid
    return lo

def lower_bound_linear(nums, target):
    for i, x in enumerate(nums):
        if x >= target:
            return i
    return len(nums)

def make_sorted_and_target(rng):
    nums = sorted(rng.randint(0, 6) for _ in range(rng.randint(0, 8)))
    return nums, rng.randint(-1, 7)

assert compare(lower_bound, lower_bound_linear, make_sorted_and_target, trials=2000) is None
assert compare(lower_bound, lambda a, t: bisect_left(a, t), make_sorted_and_target) is None

def longest_unique_ok(s):
    seen = set()
    left = best = 0
    for right, ch in enumerate(s):
        while ch in seen:
            seen.remove(s[left])
            left += 1
        seen.add(ch)
        best = max(best, right - left + 1)
    return best

def longest_unique_brute(s):
    best = 0
    for i in range(len(s)):
        seen = set()
        for j in range(i, len(s)):
            if s[j] in seen:
                break
            seen.add(s[j])
            best = max(best, j - i + 1)
    return best

def make_string(rng):
    return ("".join(rng.choice("abc") for _ in range(rng.randint(0, 8))),)

assert compare(longest_unique_ok, longest_unique_brute, make_string, trials=2000) is None
```

```python
# 5. properties only
def sort_colors(a):
    low, mid, high = 0, 0, len(a) - 1
    while mid <= high:
        if a[mid] == 0:
            a[low], a[mid] = a[mid], a[low]
            low += 1
            mid += 1
        elif a[mid] == 1:
            mid += 1
        else:
            a[mid], a[high] = a[high], a[mid]
            high -= 1

rng = random.Random(7)
for _ in range(1000):
    a = [rng.randint(0, 2) for _ in range(rng.randint(0, 10))]
    before = sorted(a)
    sort_colors(a)
    assert a == before            # sorted, and the same items
```

### 9.11 Interview questions

**Q: How do you test your solution when there is no judge?**
I trace the given examples, test edge cases, and compare against a brute force on small random inputs. I also think about the worst-case input for speed.

**Q: Your brute force and optimized solution disagree. Which is wrong?**
Usually the optimized one. I shrink the input, trace both by hand, and find the first step where they diverge.

**Q: What edge cases do you always check?**
Empty, one item, all equal, sorted and reverse sorted, duplicates, negatives and zero, minimum and maximum sizes, and no answer.

### 9.12 Corner: using this with AI-generated code

AI assistants write plausible but sometimes wrong code. The harness is the best defense. Ask for the brute force version as well, then run `compare`. If you can't write the brute force yourself, you probably do not yet understand the problem.

### 9.13 Recall quiz (close the book)

1. What are the two inputs to `compare` besides the generator?
2. Why do random tests use small ranges?
3. What does shrinking do?
4. Name three items on the edge-case checklist.
5. What do you check when there are several valid answers?

### 9.14 Recap

- **Stress test:** same random input into brute force and fast, compare.
- **Small sizes and small values** produce edge cases.
- **Shrink** a failure, then **trace** it.
- With no brute force, check **properties**.
- Test **worst-case speed**, not just correctness.

---

## Chapter 10: Interview communication

### 10.1 Why this matters

An interview is a conversation about a problem. Interviewers judge how you think, not only your final code. A clear explanation of a good approach often beats a perfect solution delivered in silence. Communication is also a skill you can train, like the others in this book.

### 10.2 Try it first

Pick the problem from Chapter 3 (shortest subarray with sum ≥ S). Set a timer for 5 minutes and **explain it out loud** to an empty room as if to an interviewer: restate it, give your brute force, and say what you'd improve. Record yourself if you can. Then listen back. Count the filler words ("um", "so basically") and the silent gaps.

### 10.3 The idea in plain words

A good interview answer has a shape, so the interviewer always knows where you are. **One picture:** a tour guide. They say where they are going, point at each landmark, and check the group is still with them.

**The six-beat structure**, the same as the thinking loop, spoken aloud:

| Beat | What you say |
|---|---|
| **1. Clarify** | "Let me restate the problem... Can the list be empty? Are values negative? What should I return if none exists?" |
| **2. Examples** | "Take `[2,3,1,2,4,3]` with `s = 7`. The answer is `2` because of `[4,3]`." |
| **3. Brute force** | "The simplest approach is to try every start and end. That's `O(n²)` time and `O(1)` space." |
| **4. Improve** | "That repeats the work of re-summing. If I keep a running sum and move the left edge forward, each item enters and leaves once." |
| **5. Code** | "I'll write it. `left`, `total`, a loop over `right`..." (narrate key lines) |
| **6. Test and analyze** | "Let me trace the example... Edge cases: empty list, a single item, no answer. Time is `O(n)`, space `O(1)`." |

### 10.4 Step by step

#### Clarifying questions to ask

| Topic | Questions |
|---|---|
| Input | Size range? Empty allowed? Sorted? Duplicates? Negatives? Types? |
| Output | Return values or indices? What if several answers? What if none? |
| Constraints | Time or memory limits? Can I modify the input? |
| Scale | Does it fit in memory? Is it a stream? |

Do not ask questions you can answer from the problem statement. Ask the ones whose answers change your algorithm.

#### Think aloud

Say what you are **considering**, not just what you decided:

- "I could sort first, which is `O(n log n)`, but a hash map gets `O(n)`."
- "This looks like a sliding window because we want a contiguous range with a condition."
- "I'm worried about duplicates here. Let me check an example."

Silence makes it impossible for the interviewer to help or to give you credit.

#### Take hints well

A hint is not a failure. It is the interviewer trying to help you succeed. Say "That's helpful: so I should think about *X*," and use it. Visible adaptation is a plus.

#### Narrate the code lightly

Explain **intent**, not syntax: "this loop grows the window", not "for right in range n". Name variables well (`left`, `right`, `best`), which makes narration almost unnecessary.

#### Test aloud

Trace one example **out loud** in a table or on a whiteboard. Then say the edge cases and check each. Interviewers watch whether you find your own bugs.

#### State the complexity

"Time `O(n)`, because each element is added to the window once and removed once. Space `O(1)`, because I use a few variables."

#### Handle being stuck

Say it plainly: "I'm stuck on how to avoid recomputing the sum. Let me go back to the brute force and see what it repeats." This shows process. Then use the Chapter 3 questions.

### 10.5 A model dialogue (Two Sum)

> **Interviewer:** Given a list of integers and a target, return the indices of two numbers that add up to the target.
> **You:** Let me check I have it. I get a list and a target, and I return two *indices*, not values. Is there always exactly one answer? Can I use the same element twice?
> **Interviewer:** Exactly one answer, no reuse.
> **You:** Could there be negatives or duplicates?
> **Interviewer:** Yes to both.
> **You:** Let me try an example: `[2, 7, 11, 15]`, target `9`. The answer is `[0, 1]`. And with duplicates, `[3, 3]`, target `6` gives `[0, 1]`.
> The brute force is two nested loops over every pair. That's `O(n²)` time, `O(1)` space.
> The repeated work is searching for the partner. If I store each number I've seen with its index in a hash map, then for each `x` I look up `target - x` in `O(1)`. That's `O(n)` time and `O(n)` space.
> *(codes it, narrating)* ...
> Let me trace `[3, 3]` with target `6`: at the first `3`, the map is empty, so I store `3 → 0`. At the second, I look for `6 - 3 = 3`, find index `0`, and return `[0, 1]`. Duplicates are fine because I check before I insert.
> Edge cases: if no pair exists the function returns `None`, but the problem guarantees an answer. Time `O(n)`, space `O(n)`.

### 10.6 How to recognize what is being tested

| Interviewer asks... | They are checking... |
|---|---|
| "Any questions about the problem?" | Do you clarify before diving in? |
| "Can you do better?" | Do you know the upgrade moves? |
| "What if the input is sorted / huge / streaming?" | Can you adapt? |
| "Walk me through your code with this input." | Can you trace? |
| "What's the complexity?" | Do you understand cost? |

### 10.7 How to think about seniority

If you have 10+ years of experience, interviewers expect **more than a working solution**:

- **Trade-offs.** "A hash map is faster but uses `O(n)` memory. If memory is tight, I would sort and use two pointers."
- **Alternatives.** Mention one or two other approaches and why you chose this one.
- **Production concerns.** Input validation, overflow, very large inputs, concurrency, and how you would test it.
- **Follow-ups.** "If the data does not fit in memory, I'd..."
- **Leading the conversation.** You set the structure instead of waiting to be asked.

### 10.8 Tips, tricks, and memory hooks

- **"Clarify, Examples, Brute, Better, Build, Break it, Big-O."**
- Practice out loud, not in your head.
- Keep a **one-sentence summary** ready for every pattern ("a window that grows and shrinks").
- Write code **top-down**: main idea first, helpers after.
- If you made a mistake, say so and fix it calmly.
- Treat the interviewer as a teammate.

### 10.9 Traps and debugging

- **Starting to code immediately.**
- **Long silences.**
- **Reciting memorized solutions.** Interviewers spot it. Derive it aloud.
- **Arguing with a hint.**
- **Skipping the test.**
- **Claiming a complexity you have not verified.**
- **Over-apologizing.**

### 10.10 Logic-building drills

**D1. Rewrite.** Turn this into a good clarification: "Uh, so is it sorted or whatever?"
**D2. Narrate.** Write two sentences explaining `while left < right:` in a two-pointer solution, in terms of purpose, not syntax.
**D3. Spot.** In the model dialogue, which beat is each paragraph (clarify, examples, brute, better, code, test)?
**D4. Respond.** The interviewer says "What if the list had a billion numbers?" Give a two-sentence answer.

*Answers.* D1: "Is the input guaranteed to be sorted? That changes whether I can use two pointers." D2: "The loop keeps shrinking the range between the two pointers. Each step discards one end that cannot be part of the answer." D3: clarify (first block), examples (the example line), brute ("The brute force..."), better ("The repeated work..."), code ("(codes it...)"), test ("Let me trace..."). D4: "It would not fit in memory, so I'd stream it. A hash map of seen values would not fit either, so I'd either partition by hash across machines, or sort externally and use two pointers."

### 10.11 Exercises with answers

**Easy**

1. Write the six-beat structure from memory.
2. Write five clarifying questions for "Merge Intervals."

**Medium**

3. Take any problem from Chapters 3 to 6. Record yourself solving it aloud. Count the silent gaps longer than 10 seconds. Repeat until you have none.
4. Write the 30-second summary of the sliding-window pattern, without code.

**Hard**

5. Give the *trade-off speech* for Two Sum: hash map vs sorting plus two pointers vs brute force. Include time, space, and when each is best.

*Answers.* 1: Clarify, Examples, Brute force, Improve, Code, Test and analyze. 2: "Are intervals sorted? Can they touch at endpoints (`[1,2]` and `[2,3]`)? Can the list be empty? Do I return a new list or modify the input? Are the values integers?" 3 and 4: self-check; a good 30-second summary is "A window `[left, right]` grows by moving `right`. When the window breaks the rule, I move `left` until it is valid again. Each index enters and leaves once, so it is linear." 5: "Brute force: `O(n²)` time, `O(1)` space, fine for tiny inputs. Hash map: `O(n)` time, `O(n)` space, best in general, returns original indices easily. Sort plus two pointers: `O(n log n)` time, `O(1)` extra space if I can modify the input, but I must track original indices, so it suits the memory-tight case."

### 10.12 Interview questions

**Q: Why do you start with the brute force?**
It confirms I understand the problem and gives a correct baseline. It also shows what to optimize.

**Q: How do you handle a problem you've seen before?**
Say so honestly and still walk through the reasoning. Honesty is valued, and interviewers can see if you understand the solution.

**Q: What do you do if you realize midway your approach is wrong?**
Say it out loud, explain why, and go back to the last good point. Recovering well is a good signal.

### 10.13 Corner: mock interviews

Practice with another person when you can. If not, record yourself. Once a week in Level 3 and above, do a 45-minute mock: one medium problem, six beats, followed by 5 minutes of self-review using the table in 10.6.

### 10.14 Recall quiz (close the book)

1. Write the six beats.
2. Give three clarifying questions that change the algorithm.
3. What do you say when you're stuck?
4. What extra do seniors add beyond a working solution?
5. What do you say when you state the complexity?

### 10.15 Recap

- Follow the **six beats** and narrate.
- **Think aloud**, **ask smart questions**, **take hints**.
- **Trace and test aloud**, then **state time and space**.
- Seniors add **trade-offs, alternatives, and production concerns**.
- Practice **out loud**, ideally with a person.

---

# Part 4: Review

---

## Chapter 11: Mixed review, the Level 0 test, and the cheat sheet

### 11.1 Why this matters

Practicing one topic at a time tells you the answer before you start ("this is the sliding-window chapter, so use a window"). Real problems do not announce their pattern. **Mixed practice**, where you must choose the tool yourself, is what trains recognition. It feels harder, and that is the point: research on interleaved practice found it improves performance on new problems even though it feels worse while you do it.

### 11.2 Mixed review: 20 unlabeled problems

For each statement, write three things in under a minute: the **brute-force shape** (Chapter 4), the **upgrade move** (Chapter 5), and the **pattern name** if you know it. Do not solve. Books 2 to 6 teach the patterns you do not know yet. The point is to practice the habit.

1. Count the contiguous subarrays whose sum is exactly `k`. The numbers may be negative.
2. Find the smallest divisor `d` such that the sum of `ceil(a / d)` over the list is at most a threshold.
3. Return all permutations of a list of distinct numbers.
4. Decide whether a string of brackets is balanced.
5. Return the `k` most frequent elements of a list.
6. Count the ways to make an amount using unlimited coins of given denominations.
7. Decide whether two strings are anagrams.
8. Find the longest substring that contains at most two distinct characters.
9. Decide whether you can reach the last index, where each item is your maximum jump from that index.
10. Merge all overlapping intervals.
11. Decide whether a linked list has a cycle.
12. Report the `k`-th largest element in a stream after each arrival.
13. Find the minimum number of steps to get from one cell to another in a grid with walls.
14. Return the sum of the minimum of every contiguous subarray.
15. In an array of length `n` with values in `1..n`, find all duplicates using no extra space.
16. Rotate an array right by `k` places in place.
17. In a sorted array, decide whether two numbers differ by exactly `k`.
18. Count the distinct subsets of a list that may contain duplicates.
19. Report the median after each new number arrives.
20. Find the maximum sum of any contiguous subarray.

#### Answers

| # | Shape | Move | Pattern |
|---|---|---|---|
| 1 | 2 (subarray) | Remember + Precompute | prefix sum + hash map |
| 2 | 5 (answer value) | Halve | binary search on the answer |
| 3 | 4 (ordering) | (the brute force is the answer) | backtracking |
| 4 | 7 (simulate) | Remember (the open brackets) | stack |
| 5 | 1/7 | Remember + Prioritize | hash count + heap |
| 6 | 6 (path) | Cache | dynamic programming |
| 7 | 7 | Remember (counts) | hash / representation change |
| 8 | 2 (subarray) | Squeeze | variable sliding window |
| 9 | 6 (path) | Work backward / greedy | greedy |
| 10 | 7 | Order | sort + sweep (intervals) |
| 11 | 7 | Squeeze (two speeds) | fast and slow pointers |
| 12 | 7 | Prioritize | min-heap of size `k` |
| 13 | 6 (path) | (BFS explores by distance) | BFS on a grid |
| 14 | 2 (subarray) | Count contributions | monotonic stack |
| 15 | 1 | Remember (using the array's own indexes) | index marking |
| 16 | 7 | (reversal trick) | three reversals |
| 17 | 1 (pair) | Squeeze (sorted) | two pointers |
| 18 | 3 (subset) | Order + prune duplicates | backtracking with dedup |
| 19 | 7 | Prioritize | two heaps |
| 20 | 2 (subarray) | Cache (best ending here) | Kadane's algorithm |

Score yourself on shape and move first. The pattern name matters less now. Redo this review in a week, then again after Book 3.

### 11.3 Flashcards (recall, not reread)

Cover the right side and answer aloud. Put these in a deck (an app such as Anki, or paper cards). Review a few cards each day.

| Front | Back |
|---|---|
| The six steps of the thinking loop | Understand, Match, Plan, Implement, Review, Evaluate |
| The key question after the brute force | What am I repeating? |
| The seven brute-force shapes | pair, subarray, subset, ordering, answer value, path, simulate |
| The seven upgrade moves | Remember, Order, Squeeze, Precompute, Halve, Prioritize, Cache |
| Usual upgrade for "every answer value" | Binary search on the answer |
| Usual upgrade for "every subarray" | Sliding window, prefix sums, Kadane |
| Usual upgrade for "every pair" | Hash map, or sort plus two pointers |
| Usual upgrade for "every path" | Memoization, DP, BFS |
| What is a trace table? | One row per step, one column per variable |
| Cost of `x in list` / `x in set` | `O(n)` / average `O(1)` |
| Cost of `list.pop(0)` and the fix | `O(n)`; use `deque.popleft()` |
| Why is a sliding window `O(n)`? | Each index enters once and leaves at most once |
| Why `join` instead of `+=`? | `+=` can copy the string each time: `O(n²)` |
| Target complexity for `n ≤ 10⁵` | `O(n log n)` or `O(n)` |
| Target complexity for `n ≤ 5,000` | `O(n²)` |
| Target complexity for `n ≤ 20` | `O(2ⁿ)` |
| What does amortized `O(1)` mean? | Average per operation over a whole sequence |
| What is a stress test? | Compare fast vs brute force on many small random inputs |
| Why use small value ranges in random tests? | To force duplicates and collisions |
| What to do when multiple answers are valid | Check validity, not equality |
| Redo gaps | Day 2, 7, 21, 60 |
| Wait before the first hint | 25 to 30 minutes |
| Ten logic tools (first five) | small cases, draw, trace, work backward, relax a rule |
| Ten logic tools (last five) | split cases, invariant, change representation, reduce, count contributions |
| The six interview beats | Clarify, Examples, Brute, Better, Build, Break it + Big-O |

### 11.4 The Level 0 test

**Time:** about 2 hours. **No notes, no hints.** Use an empty file.

**Part A: Templates from memory.** Write each in an empty file. Explain each in one sentence.

1. The six letters of the thinking loop, with a one-line job for each.
2. In-place reverse with two pointers.
3. A prefix-sum builder and a range-sum query.
4. A lower-bound binary search.
5. The `compare(fast, brute, make_input)` harness.
6. The variable-size window skeleton (grow right, shrink left while invalid).

**Part B: Trace.** Predict the output by hand with a trace table.

*B1.*

```python
def f(a):
    out = []
    for x in a:
        while out and out[-1] > x:
            out.pop()
        out.append(x)
    return out
print(f([3, 5, 2, 4, 1, 6]))
```

*B2.*

```python
def g(n):
    r = 0
    while n > 0:
        r = r * 10 + n % 10
        n //= 10
    return r
print(g(1203))
```

**Part C: Six unseen problems.** Use the thinking loop. Write the brute force first, then the improvement. Targets: solve **4 of 6** alone, within 25 minutes each for easy and 45 for medium.

| # | Problem | Level |
|---|---|---|
| C1 | **First Unique Character.** Return the index of the first character in `s` that appears exactly once, or `-1`. | easy |
| C2 | **Maximum Average Subarray.** Given `nums` and `k`, return the largest average of any contiguous subarray of length `k`. | easy |
| C3 | **Best Time to Buy and Sell.** `prices[i]` is the price on day `i`. Buy once and sell later once. Return the maximum profit, or `0` if no profit is possible. | easy |
| C4 | **Squares of a Sorted Array.** Given a sorted list that may hold negatives, return the squares in sorted order in `O(n)`. | easy |
| C5 | **Longest Consecutive Sequence.** Given an unsorted list, return the length of the longest run of consecutive integers (like `4, 5, 6`) it contains, in `O(n)`. | medium |
| C6 | **Container With Most Water.** `heights[i]` is the height of a vertical line at position `i`. Choose two lines that, with the x-axis, hold the most water. Return the area `min(h[i], h[j]) × (j - i)`. | medium |

**Staged hints** (use them one at a time, and only after 25 to 30 minutes):

| Problem | Hint 1 (nudge) | Hint 2 (pattern) | Hint 3 (approach) |
|---|---|---|---|
| C1 | What do you need to know about each character? | Count them | Count all characters first, then scan for the first with count 1 |
| C2 | Do neighboring windows share items? | Fixed window | Slide the window: add the new item, drop the old one |
| C3 | For each day, what is the best day to have bought on? | Running minimum | Track the lowest price so far and the best profit |
| C4 | Where are the largest squares? | Two pointers | Compare the two ends and fill the result from the back |
| C5 | Where does a sequence *start*? | Hash set | Only start counting at `x` when `x - 1` is not in the set |
| C6 | Which side limits the area? | Two pointers | Move the pointer at the shorter line inward |

**Solutions (read after your attempt).** They use `compare` from Chapter 9.

```python
import random
from collections import Counter

# C1
def first_unique_brute(s):
    for i, ch in enumerate(s):
        if s.count(ch) == 1:
            return i
    return -1

def first_unique(s):
    counts = Counter(s)
    for i, ch in enumerate(s):
        if counts[ch] == 1:
            return i
    return -1

assert first_unique("leetcode") == 0
assert first_unique("loveleetcode") == 2
assert first_unique("aabb") == -1
assert first_unique("") == -1

# C2
def max_average_brute(nums, k):
    return max(sum(nums[i:i + k]) for i in range(len(nums) - k + 1)) / k

def max_average(nums, k):
    window = sum(nums[:k])
    best = window
    for i in range(k, len(nums)):
        window += nums[i] - nums[i - k]          # add the new item, drop the old one
        best = max(best, window)
    return best / k

assert max_average([1, 12, -5, -6, 50, 3], 4) == 12.75
assert max_average([5], 1) == 5.0

# C3
def max_profit_brute(prices):
    best = 0
    for i in range(len(prices)):
        for j in range(i + 1, len(prices)):
            best = max(best, prices[j] - prices[i])
    return best

def max_profit(prices):
    lowest = float("inf")
    best = 0
    for p in prices:
        lowest = min(lowest, p)
        best = max(best, p - lowest)
    return best

assert max_profit([7, 1, 5, 3, 6, 4]) == 5
assert max_profit([7, 6, 4, 3, 1]) == 0
assert max_profit([]) == 0

# C4
def sorted_squares_brute(nums):
    return sorted(x * x for x in nums)

def sorted_squares(nums):
    n = len(nums)
    out = [0] * n
    left, right = 0, n - 1
    for write in range(n - 1, -1, -1):           # fill from the back: the largest square first
        if abs(nums[left]) > abs(nums[right]):
            out[write] = nums[left] ** 2
            left += 1
        else:
            out[write] = nums[right] ** 2
            right -= 1
    return out

assert sorted_squares([-4, -1, 0, 3, 10]) == [0, 1, 9, 16, 100]
assert sorted_squares([-7, -3, 2, 3, 11]) == [4, 9, 9, 49, 121]
assert sorted_squares([]) == []

# C5
def longest_consecutive_brute(nums):
    best = 0
    for x in nums:
        length = 1
        while x + length in nums:                # `in` on a list is O(n): the brute force is slow
            length += 1
        best = max(best, length)
    return best

def longest_consecutive(nums):
    present = set(nums)
    best = 0
    for x in present:
        if x - 1 not in present:                 # x starts a run
            length = 1
            while x + length in present:
                length += 1
            best = max(best, length)
    return best

assert longest_consecutive([100, 4, 200, 1, 3, 2]) == 4
assert longest_consecutive([0, 3, 7, 2, 5, 8, 4, 6, 0, 1]) == 9
assert longest_consecutive([]) == 0

# C6
def max_area_brute(h):
    best = 0
    for i in range(len(h)):
        for j in range(i + 1, len(h)):
            best = max(best, min(h[i], h[j]) * (j - i))
    return best

def max_area(h):
    left, right = 0, len(h) - 1
    best = 0
    while left < right:
        best = max(best, min(h[left], h[right]) * (right - left))
        if h[left] < h[right]:
            left += 1            # the shorter line can't do better with a narrower container
        else:
            right -= 1
    return best

assert max_area([1, 8, 6, 2, 5, 4, 8, 3, 7]) == 49
assert max_area([1, 1]) == 1

# Stress tests against the brute forces
def mk_str(rng): return ("".join(rng.choice("abc") for _ in range(rng.randint(0, 8))),)
def mk_win(rng):
    n = rng.randint(1, 8)
    return [rng.randint(-5, 5) for _ in range(n)], rng.randint(1, n)
def mk_list(rng): return ([rng.randint(0, 6) for _ in range(rng.randint(0, 8))],)
def mk_sorted(rng): return (sorted(rng.randint(-5, 5) for _ in range(rng.randint(0, 8))),)
def mk_heights(rng): return ([rng.randint(0, 6) for _ in range(rng.randint(2, 8))],)

assert compare(first_unique, first_unique_brute, mk_str) is None
assert compare(max_average, max_average_brute, mk_win) is None
assert compare(max_profit, max_profit_brute, mk_list) is None
assert compare(sorted_squares, sorted_squares_brute, mk_sorted) is None
assert compare(longest_consecutive, longest_consecutive_brute, mk_list) is None
assert compare(max_area, max_area_brute, mk_heights) is None
```

*Part B answers.* B1: `[1, 6]`. Trace: `3` → `[3]`; `5` → `[3, 5]`; `2` pops `5` and `3` → `[2]`; `4` → `[2, 4]`; `1` pops `4` and `2` → `[1]`; `6` → `[1, 6]`. B2: `3021`. It reverses the digits: `r` goes `3`, `30`, `302`, `3021`.

**Scoring.**

| Result | What to do |
|---|---|
| Part A all correct from memory, Part B both right, Part C at least 4 of 6 | **Pass.** Go to Book 2. |
| Part A weak | Redo Chapters 3, 5, 7 recall quizzes, then retest A |
| Part B weak | Redo Chapter 2 drills |
| Part C below 4 | Redo Chapters 3 to 6 exercises, then retest with fresh problems |

Record your result and the date in your log. Schedule a retest if you did not pass.

### 11.5 The cheat sheet (read last)

**Learning**
- Recall and spacing beat re-reading. Redo on Days 2, 7, 21, 60 from an empty file.
- Hints after 25 to 30 minutes, in stages. Notebook, log, mistakes notebook.

**Tracing**
- One row per step, one column per variable. Explain the code in plain English.

**Thinking loop:** Understand, Match, Plan, Implement, Review, Evaluate. Brute force first.

**Seven brute-force shapes**

| Shape | Usual upgrade |
|---|---|
| pair / triple | hash map; sort + two pointers |
| subarray / substring | window; prefix sums; Kadane |
| subset | DP; pruned backtracking |
| ordering | greedy; DP on subsets |
| answer value | binary search on the answer |
| path | memoization, DP, BFS |
| simulate | better structure; formula |

**Seven upgrade moves:** Remember, Order, Squeeze, Precompute, Halve, Prioritize, Cache.

**Ten logic tools:** small cases, draw, trace, work backward, relax a rule, split cases, invariant, change representation, reduce to a known problem, count contributions.

**Big-O:** loops multiply, sequences add, halving is `log`. Constants are dropped. State time and space.

| `n` | Aim for |
|---|---|
| ≤ 20 | `2ⁿ` |
| ≤ 500 | `n³` |
| ≤ 5,000 | `n²` |
| ≤ 10⁵ | `n log n` |
| ≤ 10⁶ | `n` |
| ≥ 10⁹ | `log n` or a formula |

**Python costs:** `x in list` is `O(n)`; `x in set` is average `O(1)`; `list.pop(0)` is `O(n)`, use `deque`; `s += x` in a loop is `O(n²)`, use `join`; `sorted` is `O(n log n)`; `heapq` push/pop is `O(log n)`.

**Testing:** compare against brute force on small random inputs with small value ranges, shrink the failure, trace it, check the edge-case list and the worst case.

**Interview:** Clarify, Examples, Brute, Better, Build, Break it, Big-O. Think aloud. Seniors add trade-offs and production concerns.

### 11.6 What comes next

- **Book 2** (Arrays, Hashing, Two Pointers, Sliding Window) is Level 1. It applies everything here to the most common patterns in interviews.
- Keep doing the **daily blocks** from `00-dsa-roadmap.md`: recall, signal drill, template sprint.
- Run the **mixed review** (11.2) again in one week.
- Keep your **notebook, log, and mistakes notebook** current. They will matter more as problems get harder.

---

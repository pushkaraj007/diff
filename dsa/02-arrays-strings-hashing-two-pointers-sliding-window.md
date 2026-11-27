# Book 2: Arrays, Hashing, Two Pointers, Sliding Window

*Book 2 of 7 in the DSA series. Level 1. Read Book 1 first. You need the thinking loop, the seven brute-force shapes, the seven upgrade moves, and the cost tables.*

---

## How to use this book

Roughly half of all interview problems are solved with the tools in this book. They are also the best place to learn **how to think about patterns**, because each pattern is small, visual, and used everywhere.

**By the end you will be able to:**

- Explain how arrays and hash tables work and what each operation costs.
- Turn an `O(n²)` pair search into `O(n)` with a hash map, and explain why it is correct.
- Use **two pointers** (opposite ends, same direction) and prove why the pointer you move is safe to move.
- Use a **sliding window** (fixed and variable) and know exactly when it breaks.
- Use **prefix sums** and **difference arrays** to answer range questions in `O(1)`.
- Work with strings and 2D grids without off-by-one errors.
- Choose among these techniques by reading the problem.

**How every chapter is built.** Each teaching chapter (1 to 8) has three parts, and you should read them in order:

| Part | What it does | What you do |
|---|---|---|
| **A. Understand the tool** | Builds the idea from nothing on a small example, shows the recipe, proves it is correct, and states its cost | Try the warm-ups **before** reading. At each **◆ Cover** marker, cover the next paragraph and predict it |
| **B. Use the tool** | When to use it (three questions), when **not** to (with an input that breaks it), the key design skill, the families, and how to turn harder problems into this one | Write the "three questions" for each new problem you meet |
| **C. Practice** | Problems solved with the thinking written out, variations, mistakes with failing inputs, drills, exercises, interview questions, a basic-to-advanced ladder, a recall quiz | Solve cold; use hints only after 25 to 30 minutes; redo on the review calendar |

**Why it is built this way.** The design follows the learning research summarized in `00-dsa-roadmap.md`: attempting a problem before instruction, self-explaining worked examples (the ◆ markers), tracing before writing, rearranging and completing code before writing from scratch, practice testing (recall quizzes), spacing (the review calendar), and mixed practice (Chapters 9 and 10). Do not read the answers before you try. Feeling that something is familiar after reading it is not the same as being able to do it.

**Hints.** Every problem has staged hints in its chapter's problem list. Wait 25 to 30 minutes before stage 1.

**About the code.** Python 3.12+. Blocks that end in `assert` lines state what must be true. Blocks marked `# fragment` are not meant to run alone. Later blocks in a chapter may use functions defined earlier in the same chapter. Code in this book is checked by hand-tracing, not by running; if an assert fails when you run it, trust the failure, find the cause with a trace table, and note it in your mistakes notebook.

**Placement test (10 minutes, no notes).** If you get 4 of 5, skim the chapter bodies and do the pattern cards, the mixed review, and the Level 1 test (Chapter 9).

1. Write the code that returns indices of two numbers summing to a target, in `O(n)`.
2. In a sorted array, how do you find a pair summing to a target in `O(n)` time and `O(1)` space? Why is it safe to move a pointer?
3. Write the loop for the longest substring with no repeated characters.
4. How do you answer `10⁵` range-sum queries on a fixed array quickly?
5. What is wrong with `grid = [[0] * 3] * 3`?

*Answers.* (1) Hash map of value → index; check `target - x` before inserting `x`. (2) Pointers at both ends; if the sum is too small move the left pointer right (the left value cannot pair with anything in the remaining range to reach the target, because the right value is already the largest available), else move the right pointer left. (3) A window with a `last_seen` dict or a set; move `left` past the previous copy. (4) Build prefix sums once; each query is `prefix[j+1] - prefix[i]`. (5) It makes three references to the same row, so a change to one row changes all.

---

## Contents

1. Arrays: memory, in-place work, and classic techniques
2. Hashing: hash maps and sets
3. Sorting as a technique
4. Two pointers
5. Sliding window
6. Prefix sums and difference arrays
7. String techniques
8. Matrices and grids
9. Mixed review, the Level 1 test, and the cheat sheet
10. Recognition training and the problem bank (brute force to optimized, look-alikes, extra problems)

---

## Chapter 1: Arrays: memory, in-place work, and classic techniques

**How to read this chapter.** **Part A** explains what an array (a Python `list`) really is, what each operation costs and why, and how to loop over one safely. Everything else in this book stands on it. **Part B** builds five techniques from a pencil-and-paper start: swapping, read/write pointers, filling from the back, keeping a running fact, and using the values as positions. For each one you will learn when to use it and why it is correct. **Part C** is practice.

---

### Part A: Understand the array

#### 1.1 What problem does this solve?

Almost every problem gives you a list. The difference between a slow and a fast solution is often a single operation used in the wrong place: inserting at the front of a list, removing inside a loop, slicing on every step. Each looks like one line, and each secretly costs `O(n)`.

This chapter gives you two things:

1. **A correct mental model of the array**, so you can predict the cost of every line you write.
2. **Five in-place techniques** (techniques that change the list itself using `O(1)` extra memory). Interviewers love the phrase "do it in place". These techniques are also the building blocks of two pointers, sliding windows and dynamic programming.

#### 1.2 Try it first

Fifteen minutes, with a pencil.

> **Warm-up A: Move Zeroes.** Move every `0` in `[0, 1, 0, 3, 12]` to the end, keeping the other numbers in their order: `[1, 3, 12, 0, 0]`. Do it **in the same list**, without making a second list.
>
> **Warm-up B: Maximum Subarray.** In `[−2, 1, −3, 4, −1, 2, 1, −5, 4]`, which run of **consecutive** numbers has the largest sum? (Answer: `6`, from `[4, −1, 2, 1]`.) How would you find it without trying every start and end?

#### 1.3 The array from nothing

##### Step 1: A row of boxes

Memory is a long row of numbered boxes. An **array** takes a block of **consecutive** boxes, all the same size.

```text
index:      0      1      2      3      4
          ┌──────┬──────┬──────┬──────┬──────┐
          │  10  │  20  │  30  │  40  │  50  │
          └──────┴──────┴──────┴──────┴──────┘
address:   1000   1008   1016   1024   1032       (8 bytes per box, as an example)
```

**◆ Cover this. How does the computer find item 3 without looking at items 0, 1 and 2?** It computes the address: `start + 3 × 8 = 1000 + 24 = 1024`. One multiplication and one addition, whatever the length. **That is why indexing `a[i]` is `O(1)`.**

##### Step 2: Inserting in the middle

To insert `15` at index 1, the boxes must stay consecutive. So every item after index 1 must move one box to the right **first**.

```text
before:            [10, 20, 30, 40]
move 40, 30, 20:   [10, __, 20, 30, 40]
write 15:          [10, 15, 20, 30, 40]
```

Inserting at position `i` moves `n − i` items. At the **front** that is all `n` items. **Inserting or deleting anywhere except the end is `O(n)`.** This one fact explains why `list.insert(0, x)`, `list.pop(0)` and `list.remove(x)` are slow, and why many techniques in this chapter avoid them.

##### Step 3: Growing at the end

Appending writes into the next free box: `O(1)`. When the block is full, Python allocates a bigger block and copies everything, which is `O(n)` *once in a while*. Because the new block is proportionally larger, those copies are rare: over many appends, the average is `O(1)` (called **amortized `O(1)`**, Book 1, Chapter 8).

##### Step 4: A Python list holds references

A Python `list` is an array of **references** (arrows) to objects. The costs are the same, but two names can point at the same list:

```python
a = [1, 2, 3]
b = a                    # b is a second name for the SAME list
b.append(4)
assert a == [1, 2, 3, 4]

c = a[:]                 # a COPY (a new list with the same items)
c.append(5)
assert a == [1, 2, 3, 4] and c == [1, 2, 3, 4, 5]
```

When a function receives a list and changes it, the caller sees the change. "In place" problems rely on this: you change the list you were given and often return nothing.

#### 1.4 The Python list toolkit, with costs

| What you want | Code | Cost |
|---|---|---|
| make `n` zeros | `[0] * n` | `O(n)` |
| read / write item `i` | `a[i]`, `a[i] = x` | `O(1)` |
| last item | `a[-1]` | `O(1)` |
| length | `len(a)` | `O(1)` |
| add at the end | `a.append(x)` | amortized `O(1)` |
| remove from the end | `a.pop()` | `O(1)` |
| insert / remove at position `i` | `a.insert(i, x)`, `a.pop(i)`, `del a[i]` | `O(n − i)` |
| search for a value | `x in a`, `a.index(x)`, `a.count(x)`, `a.remove(x)` | `O(n)` |
| a slice (it is a copy) | `a[i:j]` | `O(j − i)` |
| join two lists | `a + b` | `O(len(a) + len(b))` |
| reverse in place / a reversed view | `a.reverse()`, `reversed(a)` | `O(n)` / `O(1)` to create |
| sort | `a.sort()`, `sorted(a)` | `O(n log n)` |
| min, max, sum | `min(a)`, `max(a)`, `sum(a)` | `O(n)` |

```python
a = [5, 3, 8]
assert a[0] == 5 and a[-1] == 8
assert a[1:] == [3, 8]                   # slicing makes a new list
assert a[::-1] == [8, 3, 5]              # reversed copy
a.append(1)
assert a.pop() == 1                      # pop from the end
assert sorted(a) == [3, 5, 8] and a == [5, 3, 8]   # sorted() does not change a
a.sort()
assert a == [3, 5, 8]                    # sort() changes a and returns None
```

**Two traps to remember now:**

```python
grid_bad = [[0] * 3] * 2                 # two references to the SAME row
grid_bad[0][0] = 9
assert grid_bad == [[9, 0, 0], [9, 0, 0]]

grid = [[0] * 3 for _ in range(2)]       # two separate rows
grid[0][0] = 9
assert grid == [[9, 0, 0], [0, 0, 0]]

result = [3, 1, 2].sort()
assert result is None                    # never write a = a.sort()
```

#### 1.5 Looping over an array safely

**Four loop shapes you will use constantly:**

```python
nums = [4, 7, 1]

for x in nums:                           # 1. values only
    pass

for i in range(len(nums)):               # 2. positions only (when you need to write nums[i])
    nums[i] *= 2
assert nums == [8, 14, 2]

for i, x in enumerate(nums):             # 3. position and value together
    pass

pairs = [(a, b) for a, b in zip(nums, nums[1:])]   # 4. neighbors: (nums[0], nums[1]), (nums[1], nums[2]), ...
assert pairs == [(8, 14), (14, 2)]
```

**The rule: never add or remove items in the list you are looping over.** Watch what happens:

```python
def remove_zeros_bad(nums):
    for x in nums:
        if x == 0:
            nums.remove(x)

data = [0, 0, 1]
remove_zeros_bad(data)
assert data == [0, 1]                    # a zero survived
```

| loop step | position the loop reads | list at that moment | action |
|---|---|---|---|
| 1 | 0 | `[0, 0, 1]` | sees `0`, removes it → `[0, 1]` |
| 2 | 1 | `[0, 1]` | sees `1` (the second `0` slid into position 0 and was **skipped**) |
| 3 | 2 | `[0, 1]` | past the end: stop |

Removing an item shifts everything after it one place left, but the loop still moves forward one place. One item is jumped over every time. **The fix is a technique, not a patch:** Section 1.7.

---

### Part B: Five techniques

#### 1.6 Technique 1: swap, reverse, and three reversals

**Swapping** two items is the smallest in-place move. Python swaps in one line: `a[i], a[j] = a[j], a[i]` (the right side is evaluated fully before anything is assigned).

**Reversing in place** is "swap the two ends, step inward":

```python
def reverse_range(a, lo, hi):
    while lo < hi:
        a[lo], a[hi] = a[hi], a[lo]
        lo += 1
        hi -= 1

nums = [1, 2, 3, 4, 5]
reverse_range(nums, 0, len(nums) - 1)
assert nums == [5, 4, 3, 2, 1]
```

**Rotate right by `k`, in place.** `[1, 2, 3, 4, 5, 6, 7]` with `k = 3` becomes `[5, 6, 7, 1, 2, 3, 4]`.

**Build the idea.** Call the first `n − k` items block `A` and the last `k` items block `B`. Rotation turns `A B` into `B A`. Write `X'` for "X reversed".

- Reverse everything: `(A B)' = B' A'`. The blocks swapped places, but each is backward.
- Reverse each block back: `B A`. Done.

```text
A = [1,2,3,4]   B = [5,6,7]
reverse all:         [7,6,5,4,3,2,1]     = B' A'
reverse first k=3:   [5,6,7,4,3,2,1]     = B  A'
reverse the rest:    [5,6,7,1,2,3,4]     = B  A
```

```python
def rotate(nums, k):
    n = len(nums)
    if n == 0:
        return
    k %= n                                   # rotating by n changes nothing
    reverse_range(nums, 0, n - 1)
    reverse_range(nums, 0, k - 1)
    reverse_range(nums, k, n - 1)

a = [1, 2, 3, 4, 5, 6, 7]
rotate(a, 3)
assert a == [5, 6, 7, 1, 2, 3, 4]
b = [1, 2]
rotate(b, 5)
assert b == [2, 1]
c = []
rotate(c, 2)
assert c == []
```

`O(n)` time, `O(1)` extra space. (`nums[-k:] + nums[:-k]` is simpler but builds a new list: `O(n)` extra space.)

**When to use:** "in place", "rotate", "reverse a part", "reverse the words" (reverse the whole string, then each word).

#### 1.7 Technique 2: read and write pointers

**Build it by hand (Warm-up A).** Write `[0, 1, 0, 3, 12]`. Move your eyes left to right. Every time you see a non-zero, put it in the **next free place at the front**. You are using two positions:

- `r`, where you are **reading** (it visits every item);
- `w`, where the next kept item should be **written** (it moves only when you keep something).

```python
def move_zeroes(nums):
    w = 0                                    # next slot for a kept item
    for r in range(len(nums)):
        if nums[r] != 0:                     # the KEEP rule
            nums[w], nums[r] = nums[r], nums[w]
            w += 1

nums = [0, 1, 0, 3, 12]
move_zeroes(nums)
assert nums == [1, 3, 12, 0, 0]
```

| r | nums[r] | kept? | swap | w after | list after |
|---|---|---|---|---|---|
| 0 | 0 | no | | 0 | `[0, 1, 0, 3, 12]` |
| 1 | 1 | yes | slots 0 ↔ 1 | 1 | `[1, 0, 0, 3, 12]` |
| 2 | 0 | no | | 1 | `[1, 0, 0, 3, 12]` |
| 3 | 3 | yes | slots 1 ↔ 3 | 2 | `[1, 3, 0, 0, 12]` |
| 4 | 12 | yes | slots 2 ↔ 4 | 3 | `[1, 3, 12, 0, 0]` |

**Why it is correct (the invariant).** After each step: `nums[0..w−1]` are the kept items, in their original order, and `nums[w..r]` are all zeros. It starts true (`w = r = 0`, nothing processed). A kept item is swapped into slot `w` (which held a zero, or itself), so both parts stay true. `w` never passes `r`, because `w` moves only when `r` has found something. So nothing unread is ever overwritten.

**The recipe:**

1. Decide the **keep rule**.
2. `w = 0`. Loop `r` over every position.
3. If `nums[r]` is kept, write it to `nums[w]` (swap if the rest must be preserved, copy if not) and `w += 1`.
4. The answer is `nums[:w]` (and `w` is its length).

**Only the keep rule changes between problems:**

| Problem | Keep rule | Write by |
|---|---|---|
| Move Zeroes | `x != 0` | swap (the zeros must end up at the back) |
| Remove Element `val` | `x != val` | copy (the tail does not matter) |
| Remove Duplicates (sorted) | `w == 0 or x != nums[w − 1]` (differs from the last **kept** item) | copy |
| Remove Duplicates, at most twice | `w < 2 or x != nums[w − 2]` | copy |

```python
def remove_element(nums, val):
    w = 0
    for r in range(len(nums)):
        if nums[r] != val:
            nums[w] = nums[r]
            w += 1
    return w

def remove_duplicates(nums):
    w = 0
    for r in range(len(nums)):
        if w == 0 or nums[r] != nums[w - 1]:     # compare with the OUTPUT, not with nums[r - 1]
            nums[w] = nums[r]
            w += 1
    return w

def remove_duplicates_two(nums):
    w = 0
    for r in range(len(nums)):
        if w < 2 or nums[r] != nums[w - 2]:
            nums[w] = nums[r]
            w += 1
    return w

a = [3, 2, 2, 3]
assert remove_element(a, 3) == 2 and a[:2] == [2, 2]
b = [0, 0, 1, 1, 1, 2, 2, 3, 3, 4]
k = remove_duplicates(b)
assert k == 5 and b[:k] == [0, 1, 2, 3, 4]
c = [1, 1, 1, 2, 2, 3]
k = remove_duplicates_two(c)
assert k == 5 and c[:k] == [1, 1, 2, 2, 3]
```

**Why compare with `nums[w − 2]` for "at most twice"?** The last two **kept** items are `nums[w − 2]` and `nums[w − 1]`. In a sorted list, if the new value equals `nums[w − 2]`, it also equals `nums[w − 1]`, so keeping it would make three copies.

**When to use:** "in place", "remove", "filter", "compact", "keep the order", "return the new length".

#### 1.8 Technique 3: fill from the back

**Problem: Merge Sorted Array.** `nums1` has `m` real items followed by `n` empty slots; `nums2` has `n` items. Both are sorted. Merge `nums2` into `nums1`, sorted, in place.

**Build it by hand.** `nums1 = [1, 2, 3, _, _, _]`, `nums2 = [2, 5, 6]`. If you start writing at the **front**, the first write (`1`) is fine, but soon you must put `2` from `nums2` into slot 1 and the `2` from `nums1` would be overwritten before you used it.

**◆ Cover this. Where is the free space?** At the **back**. The largest item overall is the larger of the two **last** items. Put it in the last slot. Then repeat. Writing at the back only overwrites empty slots or `nums1` items you have already moved.

```python
def merge(nums1, m, nums2, n):
    i, j, write = m - 1, n - 1, m + n - 1
    while j >= 0:                                 # once nums2 is used up, nums1's rest is already in place
        if i >= 0 and nums1[i] > nums2[j]:
            nums1[write] = nums1[i]
            i -= 1
        else:
            nums1[write] = nums2[j]
            j -= 1
        write -= 1

a = [1, 2, 3, 0, 0, 0]
merge(a, 3, [2, 5, 6], 3)
assert a == [1, 2, 2, 3, 5, 6]
b = [0]
merge(b, 0, [1], 1)
assert b == [1]
c = [4, 5, 6, 0, 0, 0]
merge(c, 3, [1, 2, 3], 3)
assert c == [1, 2, 3, 4, 5, 6]
```

| write | i (nums1) | j (nums2) | compare | write value | nums1 after |
|---|---|---|---|---|---|
| 5 | 2 (3) | 2 (6) | 3 > 6? no | 6 | `[1,2,3,0,0,6]` |
| 4 | 2 (3) | 1 (5) | 3 > 5? no | 5 | `[1,2,3,0,5,6]` |
| 3 | 2 (3) | 0 (2) | 3 > 2? yes | 3 | `[1,2,3,3,5,6]` |
| 2 | 1 (2) | 0 (2) | 2 > 2? no | 2 | `[1,2,2,3,5,6]` |

Now `j < 0`, so we stop. `nums1[0..1]` already holds `1, 2`.

**Why the loop only checks `j >= 0`:** when `nums2` is used up, the remaining `nums1` items are already in their correct places at the front.

**The general question to ask:** *which direction of writing never overwrites data I still need?*

#### 1.9 Technique 4: keep one running fact about the past

Many problems look like "compare every pair" or "try every subarray". The trick is to ask:

> **"Standing at position `i`, what single fact about everything before `i` would let me finish the job here?"**

**Example 1: Best Time to Buy and Sell Stock.** `prices[i]` is the price on day `i`. Buy once and sell later once. Maximum profit?

- Brute force: every buy day and later sell day, `O(n²)`.
- *If I sell today, what do I need to know about the past?* Only **the lowest price so far**. Profit today = today − lowest so far.

```python
def max_profit(prices):
    lowest = float("inf")
    best = 0
    for p in prices:
        lowest = min(lowest, p)                   # the running fact
        best = max(best, p - lowest)              # finish the job for "sell today"
    return best

assert max_profit([7, 1, 5, 3, 6, 4]) == 5
assert max_profit([7, 6, 4, 3, 1]) == 0
assert max_profit([]) == 0
```

**Example 2: Maximum Subarray (Warm-up B), Kadane's algorithm.**

- Brute force: every start and end, `O(n²)` with a running sum.
- *What single fact about the past helps at position `i`?* Not "all subarrays". Try: **"the best sum of a subarray that ends exactly at `i − 1`"**. Call it `cur`.
- Then the best subarray ending at `i` either **extends** that one (`cur + nums[i]`) or **starts fresh** at `i` (`nums[i]`). Whichever is larger.
- The answer is the best `cur` seen anywhere.

```python
def max_subarray(nums):
    best = cur = nums[0]
    for x in nums[1:]:
        cur = max(x, cur + x)                     # extend, or start over here
        best = max(best, cur)
    return best

assert max_subarray([-2, 1, -3, 4, -1, 2, 1, -5, 4]) == 6
assert max_subarray([-3, -1, -2]) == -1
assert max_subarray([5]) == 5
```

| x | extend (`cur + x`) | restart (`x`) | cur | best |
|---|---|---|---|---|
| −2 | | | −2 | −2 |
| 1 | −1 | 1 | 1 | 1 |
| −3 | −2 | −3 | −2 | 1 |
| 4 | 2 | 4 | 4 | 4 |
| −1 | 3 | −1 | 3 | 4 |
| 2 | 5 | 2 | 5 | 5 |
| 1 | 6 | 1 | 6 | 6 |
| −5 | 1 | −5 | 1 | 6 |
| 4 | 5 | 4 | 5 | 6 |

**Why it is correct.** Every subarray ends somewhere. For each end `i`, `cur` is the best sum of a subarray ending at `i` (it is either just `nums[i]` or `nums[i]` added to a subarray ending at `i − 1`, and the best of those is the best one ending at `i − 1` plus `nums[i]`). The best over all ends is the answer.

**Example 3: when one fact is not enough (Maximum Product Subarray).** With products, a very **negative** product can become the **largest** after multiplying by another negative. So keep **two** facts: the largest and the smallest product ending here.

```python
def max_product(nums):
    best = cur_max = cur_min = nums[0]
    for x in nums[1:]:
        options = (x, cur_max * x, cur_min * x)
        cur_max, cur_min = max(options), min(options)
        best = max(best, cur_max)
    return best

assert max_product([2, 3, -2, 4]) == 6
assert max_product([-2, 0, -1]) == 0
assert max_product([-2, 3, -4]) == 24
```

Choosing the right fact to carry is the central skill of **dynamic programming** (Book 6). You are already doing it.

#### 1.10 Technique 5: cancellation and values as positions

**Majority Element (Boyer-Moore voting).** A value appears more than `n / 2` times. Find it in `O(n)` time and `O(1)` space.

**Build the intuition.** Imagine every vote for the majority fights one vote for something else, and both leave. Because the majority has **more** votes than all others combined, some of its votes are left standing.

The algorithm does the fights on the fly: keep a candidate and a count. A matching vote adds one; a different vote cancels one. When the count hits zero, the next vote becomes the candidate.

```python
def majority_element(nums):
    candidate, count = None, 0
    for x in nums:
        if count == 0:
            candidate = x
        count += 1 if x == candidate else -1
    return candidate

assert majority_element([2, 2, 1, 1, 1, 2, 2]) == 2
assert majority_element([3, 2, 3]) == 3
```

| x | candidate | count |
|---|---|---|
| 2 | 2 | 1 |
| 2 | 2 | 2 |
| 1 | 2 | 1 |
| 1 | 2 | 0 |
| 1 | 1 | 1 |
| 2 | 1 | 0 |
| 2 | 2 | 1 |

If a majority is **not** guaranteed, the candidate may be wrong: count it in a second pass.

**Values as positions.** When the values lie in `1..n`, value `x` has a natural "home": index `x − 1`. The list can then act as its own lookup table.

*Find all duplicates* (each value appears once or twice): visit `x`, go to its home, and flip the sign there to mean "seen".

```python
def find_duplicates(nums):
    out = []
    for x in nums:
        home = abs(x) - 1                         # abs: the sign may already be flipped
        if nums[home] < 0:
            out.append(abs(x))                    # home already marked: x is a repeat
        else:
            nums[home] = -nums[home]
    return out

assert sorted(find_duplicates([4, 3, 2, 7, 8, 2, 3, 1])) == [2, 3]
assert find_duplicates([1]) == []
```

*First Missing Positive* (hard): place each value `x` in `1..n` at its home by swapping, then the first position without its own value is the answer.

```python
def first_missing_positive(nums):
    n = len(nums)
    for i in range(n):
        while 1 <= nums[i] <= n and nums[nums[i] - 1] != nums[i]:
            j = nums[i] - 1                       # compute the home first: the swap changes nums[i]
            nums[i], nums[j] = nums[j], nums[i]
    for i in range(n):
        if nums[i] != i + 1:
            return i + 1
    return n + 1

assert first_missing_positive([1, 2, 0]) == 3
assert first_missing_positive([3, 4, -1, 1]) == 2
assert first_missing_positive([7, 8, 9, 11, 12]) == 1
assert first_missing_positive([1, 1]) == 2
```

Each swap puts one value in its home for good, so there are at most `n` swaps: `O(n)` in total.

**When to use:** values in `1..n` (or `0..n`), "no extra space", and you are allowed to change the input. Say so in an interview and ask.

#### 1.11 Choosing a technique

| The problem says... | Technique |
|---|---|
| "in place", "rotate", "reverse part of" | swap / three reversals |
| "remove", "filter", "move to the end", "return the new length" | read/write pointers |
| "merge into the first array", free space at the back | fill from the back |
| "best / maximum / minimum over a contiguous stretch", "buy then sell" | a running fact (Kadane, running min) |
| "more than half" | voting |
| values in `1..n` and "no extra space" | values as positions |

```text
Do I need to change the list without a second list?
   ├─ items must keep order, some removed      → read/write pointers
   ├─ blocks must move (rotate)                → three reversals
   └─ two sorted inputs into one buffer        → fill from the back
Do I need a best value over stretches?         → keep one running fact
Are values in 1..n with O(1) space required?   → values as positions
```

---

### Part C: Practice

#### 1.12 Worked problems, with the thinking written out

##### Problem 1: Plus One

**Restate.** A number is stored as a list of digits, most significant first. Add 1.

**By hand.** `[1, 2, 9]` + 1: the last digit `9` becomes `0` and carries 1; the `2` becomes `3`; stop. `[1, 3, 0]`. If every digit is `9`, the result gets a new leading `1`.

**Technique.** Work from the back (where addition starts), keeping the carry.

```python
def plus_one(digits):
    digits = digits[:]                            # do not change the caller's list
    for i in range(len(digits) - 1, -1, -1):
        if digits[i] < 9:
            digits[i] += 1
            return digits                         # no carry left: done
        digits[i] = 0                             # 9 + 1 = 10: write 0, carry 1
    return [1] + digits                           # every digit was 9

assert plus_one([1, 2, 3]) == [1, 2, 4]
assert plus_one([1, 2, 9]) == [1, 3, 0]
assert plus_one([9, 9]) == [1, 0, 0]
assert plus_one([0]) == [1]
```

##### Problem 2: Kadane with the subarray's position

**Restate.** Return the best sum **and** the start and end indices.

**Think.** Track where the current run started. When you restart, the start moves to `i`. When `cur` beats `best`, remember the current start and `i`.

```python
def max_subarray_indices(nums):
    best = cur = nums[0]
    start = best_start = best_end = 0
    for i in range(1, len(nums)):
        if nums[i] > cur + nums[i]:               # restarting is better
            cur = nums[i]
            start = i
        else:
            cur += nums[i]
        if cur > best:
            best, best_start, best_end = cur, start, i
    return best, best_start, best_end

assert max_subarray_indices([-2, 1, -3, 4, -1, 2, 1, -5, 4]) == (6, 3, 6)
assert max_subarray_indices([-1]) == (-1, 0, 0)
```

##### Problem 3: Reverse Words in a String (in place on a character list)

**Restate.** Reverse the order of the words. `"the sky is blue"` → `"blue is sky the"`.

**Think.** It is a rotation of blocks. Reverse the whole thing (words are now in the right order but each word is backward), then reverse each word back.

```python
def reverse_words_inplace(chars):
    reverse_range(chars, 0, len(chars) - 1)
    start = 0
    for i in range(len(chars) + 1):
        if i == len(chars) or chars[i] == " ":
            reverse_range(chars, start, i - 1)    # fix one word
            start = i + 1

s = list("the sky is blue")
reverse_words_inplace(s)
assert "".join(s) == "blue is sky the"
```

(In everyday Python, `" ".join(reversed(text.split()))` is the right answer. The in-place version is what an interviewer asks for when they say "`O(1)` extra space on a character array".)

#### 1.13 Variations: what changes in a new problem

| Variation | What changes |
|---|---|
| Remove duplicates allowing `k` copies | compare with `nums[w − k]` |
| Move all evens before odds | keep rule `x % 2 == 0`, write by swap |
| Rotate left by `k` | rotate right by `n − k` |
| Max subarray of a **circular** list | max of (normal Kadane, total − minimum subarray), unless all are negative |
| Buy and sell many times | add every positive day-to-day rise |
| Majority more than `n / 3` | two candidates (Chapter 2) |

```python
def max_profit_many(prices):
    return sum(max(0, b - a) for a, b in zip(prices, prices[1:]))     # take every rise

assert max_profit_many([7, 1, 5, 3, 6, 4]) == 7
assert max_profit_many([1, 2, 3, 4, 5]) == 4
```

#### 1.14 Mistakes, with inputs that expose them

| Mistake | Failing input | What goes wrong |
|---|---|---|
| Removing items inside a `for` loop | remove zeros from `[0, 0, 1]` | a zero is skipped (Section 1.5) |
| `del nums[i]` inside `for i in range(len(nums))` | `[0, 0, 1]` | the list shrinks: `IndexError` |
| Comparing with `nums[r − 1]` instead of the output | remove duplicates allowing two, `[1, 1, 1, 2]` | compares with an overwritten slot |
| Merging from the front | `[1, 2, 3, _, _, _]` + `[2, 5, 6]` | overwrites unread items |
| Kadane starting `best = 0` | `[−3, −1, −2]` | returns 0; the answer is −1 |
| Tracking only the max product | `[−2, 3, −4]` | returns 3; the answer is 24 |
| Swapping `nums[i], nums[nums[i] − 1]` in one line | First Missing Positive | the left side changes `nums[i]` before the index is used; compute `j` first |
| `rotate` without `k %= n` | `rotate([1, 2], 5)` | reverses ranges past the end |

#### 1.15 Logic-building drills

**D1. Predict.** After `remove_duplicates_two([1, 1, 1, 2, 2, 2, 3])`, what is the returned length and the first part of the list?
**D2. Spot the bug.**

```python
def max_profit_bad(prices):
    best = 0
    lowest = prices[0]
    for p in prices:
        best = max(best, p - lowest)
        lowest = min(lowest, p)
    return best
```

Is it actually wrong? Try `[7, 1, 5]` and `[]`.

**D3. Choose the technique.** (a) "Given a sorted list with duplicates, return how many unique values and put them at the front." (b) "Move all negative numbers to the front, order does not matter." (c) "Given daily temperature changes, find the largest total change over any run of consecutive days."
**D4. Rearrange** to make `rotate(nums, k)`:

```text
A.     reverse_range(nums, k, n - 1)
B.     k %= n
C.     reverse_range(nums, 0, n - 1)
D. def rotate(nums, k):
E.     reverse_range(nums, 0, k - 1)
F.     n = len(nums)
G.     if n == 0: return
```

*Answers.* D1. Length `5`; `[1, 1, 2, 2, 3]`. D2. For `[7, 1, 5]` it returns 4, which is correct: it updates the profit before the minimum, which is fine because selling on the same day as buying gives 0. It crashes on `[]` (`prices[0]`). Guard the empty case. D3. (a) read/write pointers (Remove Duplicates). (b) read/write pointers with swap, keep rule `x < 0`. (c) Kadane. D4. D, F, G, B, C, E, A.

#### 1.16 Exercises with answers

**Easy.** (1) *Find the maximum without `max`.* (2) *Check if the list is sorted.* (3) *Missing Number* (`0..n`, one missing).
**Medium.** (4) *Sort Array By Parity* (evens first, in place). (5) *Maximum Sum Circular Subarray.*
**Hard.** (6) *First Missing Positive* (done above: redo it from memory, then explain why it is `O(n)`).

```python
# 2
def is_sorted(nums):
    return all(a <= b for a, b in zip(nums, nums[1:]))
assert is_sorted([1, 2, 2, 5]) is True
assert is_sorted([3, 1]) is False
assert is_sorted([]) is True

# 3
def missing_number(nums):
    n = len(nums)
    return n * (n + 1) // 2 - sum(nums)          # expected total minus actual total
assert missing_number([3, 0, 1]) == 2
assert missing_number([0]) == 1

# 4
def sort_by_parity(nums):
    w = 0
    for r in range(len(nums)):
        if nums[r] % 2 == 0:
            nums[w], nums[r] = nums[r], nums[w]
            w += 1
    return nums
out = sort_by_parity([3, 1, 2, 4])
assert all(x % 2 == 0 for x in out[:2]) and all(x % 2 == 1 for x in out[2:])

# 5
def max_subarray_circular(nums):
    best = cur_max = nums[0]
    worst = cur_min = nums[0]
    for x in nums[1:]:
        cur_max = max(x, cur_max + x)
        best = max(best, cur_max)
        cur_min = min(x, cur_min + x)
        worst = min(worst, cur_min)
    if best < 0:
        return best                               # all negative: wrapping would mean taking nothing
    return max(best, sum(nums) - worst)           # a wrapping stretch = total minus a middle stretch

assert max_subarray_circular([1, -2, 3, -2]) == 3
assert max_subarray_circular([5, -3, 5]) == 10
assert max_subarray_circular([-3, -2, -3]) == -2
```

(5) **The idea:** a stretch that wraps around the end is everything **except** a middle stretch. The best wrapping stretch is the total minus the **smallest** middle stretch (Kadane for the minimum).

#### 1.17 Interview questions

**Q: Why is `list.insert(0, x)` slow?** Every item must move one place right to keep the items consecutive: `O(n)`. Use `collections.deque` for fast insertion at the front.

**Q: How do you remove items in place?** A read pointer visits every item; a write pointer marks where the next kept item goes. Return the write pointer as the new length. `O(n)` time, `O(1)` space.

**Q: Explain Kadane's algorithm.** The best subarray ending at `i` either extends the best one ending at `i − 1` or starts at `i`. Keep that running value and the best seen. `O(n)`.

**Q: How do you rotate an array in place?** Reverse everything, then reverse the first `k` and the remaining `n − k`.

**Q: When can you use the values as indices?** When they lie in `1..n` (or `0..n`) and you may modify the input.

#### 1.18 The ladder: from basic to advanced

Work down in order. Each rung adds one idea.

| Rung | Problem | New idea | The question that unlocks it |
|---|---|---|---|
| 1 | Reverse in place | swap from both ends | "Which two positions can I exchange?" |
| 2 | Move Zeroes | read and write pointers | "Where does the next kept item go?" |
| 3 | Remove Duplicates | compare with the output | "Which item do I compare against?" |
| 4 | Merge Sorted Array | fill from the back | "Which direction never overwrites?" |
| 5 | Rotate Array | three reversals | "Can I build this from reversals?" |
| 6 | Best Time to Buy and Sell | a running minimum | "What one fact about the past do I need?" |
| 7 | Maximum Subarray | best ending here | "What is the best that ends exactly here?" |
| 8 | Majority Element | cancellation | "What survives if unlike votes cancel?" |
| 9 | Maximum Product Subarray | two running facts | "What if the best can flip sign?" |
| 10 | First Missing Positive | values as positions | "Where is each value's home?" |

#### 1.19 Pattern card and problem list

| Part | Content |
|---|---|
| **Signal** | in place; remove/move/filter; merge into a buffer; best contiguous stretch; values in `1..n` |
| **Idea** | change the list itself with pointers, swaps, a running fact, or the values as positions |
| **Template** | `w = 0; for r in range(n): if keep(a[r]): a[w] = a[r]; w += 1` |
| **Invariant** | `a[:w]` is the finished answer; nothing unread is overwritten |
| **Traps** | removing while looping; `best = 0` in Kadane; front-to-back merging; swap order |

| Problem | Difficulty | Hint 1 | Hint 2 |
|---|---|---|---|
| Remove Duplicates from Sorted Array II | medium | Compare with `nums[w − 2]` | Copy, not swap |
| Sort Colors | medium | Three regions | Book 1, Chapter 6 |
| Best Time to Buy and Sell Stock II | medium | Many transactions | Take every rise |
| Maximum Sum Circular Subarray | medium | A wrapping stretch is total minus a middle one | Kadane for the minimum |
| Find All Numbers Disappeared | easy | Values as positions | Indices still positive are missing |
| First Missing Positive | hard | Put each value at its home | Then scan |

#### 1.20 Recall quiz (close the book)

1. Why is `a[i]` `O(1)`, and why is `a.insert(0, x)` `O(n)`?
2. What goes wrong if you remove items from a list while looping over it?
3. State the invariant of the read/write pointer technique.
4. Explain three reversals using `A B → B A`.
5. Why fill from the back in Merge Sorted Array?
6. What "running fact" does Kadane keep, and why are two facts needed for products?
7. When can the list serve as its own hash table?

#### 1.21 Recap

- An **array** is consecutive boxes: indexing `O(1)`; inserting or deleting except at the end `O(n)`; appending amortized `O(1)`. A Python list holds references, so names can share a list.
- **Never resize a list while looping over it.**
- **Five techniques:** swap and three reversals; read/write pointers (only the keep rule changes); fill from the back; one running fact (running min, Kadane, two facts for products); cancellation (voting) and values as positions.
- Ask: *which direction never overwrites?* and *what single fact about the past do I need?*

---

## Chapter 2: Hashing: hash maps and sets

**How to read this chapter.** **Part A** builds a hash table from nothing (a row of boxes and a rule for choosing a box), so you know *why* lookups are instant and *when* they are not. **Part B** teaches the skill that decides almost every hashing problem: **designing the key** ("what exactly am I looking for?" and "what makes two things the same?") and **designing the value** ("what will I need to know later?"). **Part C** is practice with the thinking written out.

---

### Part A: Understand the tool

#### 2.1 What problem does this solve?

A very large share of problems contain, somewhere inside, the question **"have I seen this before?"** or **"how many times have I seen it?"** or **"where did I see it?"**

- Is there a duplicate?
- Is there an earlier number that completes a pair with this one?
- Which words are anagrams of each other?
- How often does each value appear?

If you keep what you have seen in a list, every question scans the list: `O(n)` per question, `O(n²)` in total. For `n = 100,000` that is billions of steps.

**A hash table answers each of those questions in `O(1)` on average.** It does not search. It computes *where the answer would be* and looks only there.

In one sentence: *trade memory for speed by remembering what you have seen, in a structure you can jump into instead of searching.*

#### 2.2 Try it first

Fifteen minutes, with a pencil.

> **Warm-up A: Contains Duplicate.** Does `[7, 3, 9, 3, 1]` contain a value twice? Count how many comparisons you make if you check each number against all the ones before it.
>
> **Warm-up B: Group Anagrams.** Group `["eat", "tea", "tan", "ate", "nat", "bat"]` so that anagrams (same letters, any order) are together. What could you write next to each word so that anagrams get the *same* label?

#### 2.3 Building the idea from nothing

##### Step 1: The slow guest list

Warm-up A the obvious way: for each number, compare it with every earlier number.

| number | compared with | comparisons |
|---|---|---|
| 7 | (none) | 0 |
| 3 | 7 | 1 |
| 9 | 7, 3 | 2 |
| 3 | 7, 3 → **found** | 2 |

For `n` numbers with no duplicate this is `0 + 1 + 2 + ... + (n − 1) ≈ n²/2` comparisons. The waste: every question "have I seen `x`?" re-reads the whole list.

##### Step 2: Direct addressing: one box per possible value

Suppose every value is a small integer from `0` to `9`. Then make **ten boxes**, one per value, all starting "empty". To record a value, tick its box. To ask "have I seen 3?", look **only at box 3**.

```text
box:      0   1   2   3   4   5   6   7   8   9
after 7:  .   .   .   .   .   .   .   ✓   .   .
after 3:  .   .   .   ✓   .   .   .   ✓   .   .
after 9:  .   .   .   ✓   .   .   .   ✓   .   ✓
next 3:   box 3 is ticked → duplicate found, one look
```

Every question is **one look**, whatever the size of the list. This is the whole idea of hashing. The rest is making it work when the values are not small integers.

```python
def has_duplicate_small(nums):           # only valid if every value is in 0..9
    seen = [False] * 10
    for x in nums:
        if seen[x]:
            return True
        seen[x] = True
    return False

assert has_duplicate_small([7, 3, 9, 3, 1]) is True
assert has_duplicate_small([1, 2, 3]) is False
```

##### Step 3: When values are big or are words: the hash function

What if the values are words, or numbers up to a billion? You cannot make a billion boxes. So use a **small** number of boxes and a rule, called a **hash function**, that turns any value into a box number.

A toy rule for words: *add up the letter positions (a = 1, b = 2, ...), then take the remainder after dividing by 5.* Five boxes, numbered 0 to 4.

| word | letter sum | box (sum mod 5) |
|---|---|---|
| ant | 1 + 14 + 20 = 35 | 0 |
| dog | 4 + 15 + 7 = 26 | 1 |
| fish | 6 + 9 + 19 + 8 = 42 | 2 |
| bird | 2 + 9 + 18 + 4 = 33 | 3 |
| cat | 3 + 1 + 20 = 24 | 4 |
| act | 1 + 3 + 20 = 24 | 4 |

```text
box 0: [ant]
box 1: [dog]
box 2: [fish]
box 3: [bird]
box 4: [cat, act]      ← a COLLISION: two different words in one box
```

To ask "is `fish` in the table?", compute its box (2) and look only there. To ask "is `act` there?", go to box 4 and compare with the few words inside.

**◆ Cover this. Why is a collision not a disaster?** The box holds a short list, and you compare only with the items in that box. With a good hash function and enough boxes, boxes hold about one item each, so a lookup is still about one comparison. That is why we say hashing is `O(1)` **on average**. In the rare worst case (everything lands in one box) it degrades to `O(n)`.

Python's `set` and `dict` do all of this for you, with a far better hash function and a table that grows automatically when it gets full.

##### Step 4: Why keys must not change

**◆ Cover this. Suppose you store a list `[1, 2]` as a key, then append `3` to it. What goes wrong?**

The list was placed in the box chosen from its *old* contents. After the change, its hash would point to a *different* box. Now looking for it checks the wrong box, and it is lost. So Python only allows **hashable** (unchangeable) keys: numbers, strings, tuples of hashables, frozensets. Lists, sets and dicts cannot be keys. When you need a list-like key, convert it to a **tuple**.

```python
d = {}
d[(1, 2)] = "ok"                     # a tuple can be a key
try:
    d[[1, 2]] = "no"                 # a list cannot
except TypeError as e:
    assert "unhashable" in str(e)
assert d[(1, 2)] == "ok"
```

##### Step 5: The four questions a hash table answers

| Question | Python | Example |
|---|---|---|
| **Have I seen it?** | `set` | duplicates, visited cells |
| **How many times?** | `Counter` / `dict` of counts | anagrams, frequency |
| **Where / what was it?** | `dict` value → index or data | Two Sum, first occurrence |
| **Which items belong together?** | `defaultdict(list)` keyed by a shared label | group anagrams |

> **The idea in plain words.** Decide where a value *would* live, and look only there. Remember what you have seen so that you never search for it again.

**One picture.** A coat check. You hand in your coat and get a numbered ticket. To get it back, the attendant goes straight to that number. Nobody searches the whole room.

#### 2.4 The tool: its parts and the recipe

Every hashing solution answers four design questions. **Write them down before coding.**

| Part | Question | In Two Sum |
|---|---|---|
| **Key** | what do I look up by? | a number's value |
| **Value** | what do I need to know about it later? | its index |
| **Look up** | what exact key am I searching for at each step? | `target − x` |
| **Order** | look up first, or insert first? | look up first, then insert |

**The toolkit and its costs.**

| Operation | Python | Average cost |
|---|---|---|
| add / check / remove in a set | `s.add(x)`, `x in s`, `s.discard(x)` | `O(1)` |
| read / write a dict | `d[k]`, `d[k] = v`, `k in d` | `O(1)` |
| read with a default | `d.get(k, 0)` | `O(1)` |
| count everything | `Counter(items)` | `O(n)` |
| auto-create missing values | `defaultdict(list)`, `defaultdict(int)` | `O(1)` per access |
| hash a string of length `L` | (automatic) | `O(L)` |

The last row matters: a key that is a long string or a long tuple costs its length to hash. A 26-count tuple is cheap; a 10,000-character string is not.

```python
from collections import Counter, defaultdict

seen = set()
seen.add(3)
assert 3 in seen and 4 not in seen

counts = Counter("banana")
assert counts["a"] == 3 and counts["z"] == 0          # missing keys count as 0

where = {}
for i, x in enumerate([10, 20, 10]):
    where.setdefault(x, i)                            # keep the FIRST index of each value
assert where == {10: 0, 20: 1}

groups = defaultdict(list)
for w in ["ab", "ba", "cd"]:
    groups[tuple(sorted(w))].append(w)
assert sorted(groups.values()) == [["ab", "ba"], ["cd"]]
```

#### 2.5 Why it is correct (Two Sum)

```python
def two_sum(nums, target):
    seen = {}                                         # value -> index, for items BEFORE i
    for i, x in enumerate(nums):
        if target - x in seen:                        # look up first
            return [seen[target - x], i]
        seen[x] = i                                   # then insert
    return []

assert two_sum([2, 7, 11, 15], 9) == [0, 1]
assert two_sum([3, 2, 4], 6) == [1, 2]
assert two_sum([3, 3], 6) == [0, 1]
assert two_sum([1, 2], 7) == []
```

**Claim.** If a valid pair exists, the function returns one.

**Invariant.** At the start of step `i`, `seen` holds every value at positions `0..i−1`.

**Proof.** Take any valid pair at positions `a < b`. At step `b`, the invariant says `nums[a]` is in `seen`, and `nums[a] = target − nums[b]`. So the lookup succeeds at step `b` at the latest. ∎

**Why look up *before* inserting?** If you insert `x` first, then when `x = target − x` (for example `3` with target `6`) the lookup finds `x` itself and returns `[i, i]`, using one item twice. Looking up first guarantees the partner is an *earlier* item.

Trace `[3, 2, 4]`, target `6`:

| i | x | looking for | in seen? | seen after |
|---|---|---|---|---|
| 0 | 3 | 3 | no (empty) | {3: 0} |
| 1 | 2 | 4 | no | {3: 0, 2: 1} |
| 2 | 4 | 2 | **yes**, index 1 | return `[1, 2]` |

#### 2.6 What it costs

- **Time:** `O(1)` average per operation, so most hashing solutions are `O(n)` overall. Worst case `O(n)` per operation (all collisions), which is rare with Python's hashing.
- **Space:** `O(n)` for the table. This is the price. If memory is very tight and the data can be sorted, two pointers may be better (Chapter 4).
- **Keys:** hashing a key costs its size. Sorting a word to make a key costs `O(L log L)`.

---

### Part B: Use the tool

#### 2.7 When to use it: three questions

1. **Am I searching the same collection again and again?** If the brute force has an inner loop that *looks for something*, hashing can replace that loop.
2. **Does the question depend only on equality** (same value, same group, seen or not), **not on order or closeness**? Hashing knows nothing about "smaller", "closest" or "next".
3. **Can I name the exact key I am looking for?** "`target − x`", "the sorted letters", "`x − 1`", "the running sum minus `k`". If you cannot name it exactly, a hash table cannot find it.

**Words that point to it:** "duplicate", "contains", "seen", "unique", "pair that sums to" (unsorted), "anagram", "group", "frequency", "most common", "first unique", "isomorphic", "pattern".

#### 2.8 When NOT to use it (and what to use instead)

| Situation | Why hashing fails | Use instead |
|---|---|---|
| "Closest", "smallest greater than", "in range `[a, b]`" | a hash table has no order | sort + binary search (Book 3), or two pointers |
| The data is sorted and memory must be `O(1)` | the table costs `O(n)` memory | two pointers (Chapter 4) |
| You need the min or max repeatedly | a hash table cannot find the max quickly | heap (Book 4) |
| Keys are floats from calculations | `0.1 + 0.2 != 0.3`, so equal values may get different keys | round to fixed precision, or use exact fractions |
| A small fixed alphabet (`a..z`) | a dict works, but is slower than needed | an array of 26 counts (direct addressing) |

#### 2.9 Designing the key and the value (the key skill)

Almost every hashing problem is solved by answering two questions well.

**Question 1: "What exactly am I looking for?"** Turn a vague search into an exact key.

| Vague search in the brute force | Exact key to look up |
|---|---|
| "a partner that adds to the target" | `target − x` |
| "a value that differs from me by `k`" | `x − k` and `x + k` |
| "the number just before me in a run" | `x − 1` |
| "an earlier stretch whose sum makes this one `k`" | `running − k` (Chapter 6) |
| "a word I have seen with the same letters" | the word's canonical form |

**Question 2: "What makes two things the same?"** For grouping, invent a **canonical form**: a label that is identical for items in the same group and different otherwise.

| Things that are "the same" | Canonical form (key) |
|---|---|
| anagrams (`eat`, `tea`) | sorted letters `('a','e','t')`, or a 26-count tuple |
| shifted strings (`abc`, `bcd`, `xyz`) | the gaps between letters mod 26: `(1, 1)` |
| same pattern (`egg`, `add`; `paper`, `title`) | the first-occurrence pattern: `(0, 1, 1)`; `(0, 1, 0, 2, 3)` |
| points on the same line through a fixed point | the slope as a reduced fraction `(dy // g, dx // g)` |
| the same multiset of numbers | `tuple(sorted(nums))` |

**Question 3: "What will I need to know later?"** That decides the value.

| Later I need... | Store |
|---|---|
| only whether it appeared | nothing (a `set`) |
| how many times | a count |
| where (to return indices or measure a distance) | an index (first or latest) |
| the items themselves | a list |

**Worked derivation: Group Shifted Strings.** *Group strings that can be shifted into each other, letter by letter (`abc → bcd → ... → xyz`; `az → ba`).*

1. *What do `abc`, `bcd` and `xyz` share?* Not their letters. The **gaps** between neighboring letters: `b − a = 1`, `c − b = 1`.
2. *What about wrap-around (`az` and `ba`)?* `z − a = 25`; `a − b = −1`, which is `25` mod 26. Take the gaps **mod 26**.
3. *Key:* the tuple of gaps mod 26. *Value:* a list of words.

```python
from collections import defaultdict

def group_shifted(words):
    groups = defaultdict(list)
    for w in words:
        key = tuple((ord(b) - ord(a)) % 26 for a, b in zip(w, w[1:]))
        groups[key].append(w)
    return list(groups.values())

result = group_shifted(["abc", "bcd", "acef", "xyz", "az", "ba", "a", "z"])
assert sorted(sorted(g) for g in result) == [["a", "z"], ["abc", "bcd", "xyz"], ["acef"], ["az", "ba"]]
```

Single letters have no gaps: the key is the empty tuple `()`, so all single letters group together, which is correct (any letter can be shifted into any other).

**Worked derivation: Isomorphic Strings.** *Can the letters of `s` be replaced, consistently and one-to-one, to get `t`?*

1. *What does "consistent" mean in the data?* Each letter of `s` always maps to the same letter of `t`, **and** no two letters of `s` map to the same letter of `t`.
2. *Option 1:* two dicts, `s → t` and `t → s`, checked at every position.
3. *Option 2 (a canonical form):* two strings are isomorphic exactly when they have the same **first-occurrence pattern**.

```python
def pattern(word):
    first = {}
    return tuple(first.setdefault(ch, len(first)) for ch in word)   # number letters by first appearance

def is_isomorphic(s, t):
    return len(s) == len(t) and pattern(s) == pattern(t)

assert pattern("paper") == (0, 1, 0, 2, 3)
assert is_isomorphic("egg", "add") is True
assert is_isomorphic("foo", "bar") is False
assert is_isomorphic("paper", "title") is True
assert is_isomorphic("badc", "baba") is False
```

`first.setdefault(ch, len(first))` gives a new letter the next unused number and an old letter its existing number. Two words with the same shape get the same tuple.

#### 2.10 The families: how to set each one up

| Family | Structure | Key | Value | Typical problem |
|---|---|---|---|---|
| **Seen** | `set` | the item | none | Contains Duplicate, visited |
| **Count** | `Counter` | the item | its count | Valid Anagram, Top K |
| **Index** | `dict` | the item | its index | Two Sum, first unique |
| **Group** | `defaultdict(list)` | a canonical form | items | Group Anagrams |
| **Two-way map** | two dicts | each side | the other side | Isomorphic, Word Pattern |
| **Meet in the middle** | `Counter` of half-results | a partial sum | count | 4Sum II |

**Which family? Use this flow:**

```text
"Is there any repeat / have I been here?"           → Seen (set)
"How many / most frequent / same letters?"           → Count (Counter)
"Return the positions / distance between equals"    → Index (dict of positions)
"Group things that are alike"                        → Group (canonical key)
"Consistent one-to-one mapping"                      → Two-way map or pattern key
"Four lists / two halves that must combine"          → Meet in the middle
```

#### 2.11 Reductions: making a problem fit a hash table

**Meet in the middle (4Sum II).** *Count `(i, j, k, l)` with `a[i] + b[j] + c[k] + d[l] = 0`.* Four loops is `O(n⁴)`. Rewrite as `a[i] + b[j] = −(c[k] + d[l])`. Count all `a + b` once (`n²` sums), then for each `c + d` look up its negative.

```python
from collections import Counter

def four_sum_count(a, b, c, d):
    ab = Counter(x + y for x in a for y in b)
    return sum(ab[-(x + y)] for x in c for y in d)

assert four_sum_count([1, 2], [-2, -1], [-1, 2], [0, 2]) == 2
assert four_sum_count([0], [0], [0], [0]) == 1
```

**Start only at the start (Longest Consecutive Sequence).** *Find the length of the longest run of consecutive integers, in `O(n)`, in an unsorted list.* Sorting would cost `O(n log n)`. With a set, you can ask "is `x + 1` present?" in `O(1)`. But if you count a run from **every** member, a run of length `L` is counted `L` times: `O(n²)` in the worst case. **Only start counting at `x` if `x − 1` is absent**, meaning `x` is the first number of its run.

```python
def longest_consecutive(nums):
    present = set(nums)
    best = 0
    for x in present:
        if x - 1 not in present:                      # x starts a run
            length = 1
            while x + length in present:
                length += 1
            best = max(best, length)
    return best

assert longest_consecutive([100, 4, 200, 1, 3, 2]) == 4
assert longest_consecutive([0, 3, 7, 2, 5, 8, 4, 6, 0, 1]) == 9
assert longest_consecutive([]) == 0
```

| x | `x − 1` present? | counted? | run | length |
|---|---|---|---|---|
| 100 | 99: no | yes | 100 | 1 |
| 4 | 3: yes | **skip** | | |
| 200 | 199: no | yes | 200 | 1 |
| 1 | 0: no | yes | 1, 2, 3, 4 | 4 |
| 3 | 2: yes | skip | | |
| 2 | 1: yes | skip | | |

Each number is visited by at most one `while` loop, so the total work is `O(n)`.

---

### Part C: Practice

#### 2.12 Worked problems, with the thinking written out

##### Problem 1: Contains Duplicate, three ways

| Approach | Time | Extra space | When to choose it |
|---|---|---|---|
| compare every pair | `O(n²)` | `O(1)` | never, except tiny inputs |
| sort, then compare neighbors | `O(n log n)` | `O(1)` if sorting in place is allowed | memory is tight |
| set | `O(n)` | `O(n)` | the default |

```python
def contains_duplicate_sort(nums):
    a = sorted(nums)
    return any(a[i] == a[i + 1] for i in range(len(a) - 1))

def contains_duplicate(nums):
    seen = set()
    for x in nums:
        if x in seen:
            return True
        seen.add(x)
    return False

for data, want in [([1, 2, 3, 1], True), ([1, 2, 3, 4], False), ([], False)]:
    assert contains_duplicate_sort(data) is want
    assert contains_duplicate(data) is want
```

Being able to name all three, with their costs, is what interviewers look for.

##### Problem 2: Valid Anagram

**Think.** Anagrams have the same letters with the same counts. Compare counts. For lowercase letters only, an array of 26 is direct addressing (Step 2) and avoids the dict.

```python
from collections import Counter

def is_anagram(a, b):
    return Counter(a) == Counter(b)

def is_anagram_26(a, b):
    if len(a) != len(b):
        return False
    counts = [0] * 26
    for x, y in zip(a, b):
        counts[ord(x) - ord("a")] += 1
        counts[ord(y) - ord("a")] -= 1
    return all(c == 0 for c in counts)

for x, y, want in [("anagram", "nagaram", True), ("rat", "car", False), ("a", "ab", False)]:
    assert is_anagram(x, y) is want
    assert is_anagram_26(x, y) is want
```

##### Problem 3: Group Anagrams

```python
from collections import defaultdict

def group_anagrams(words):
    groups = defaultdict(list)
    for w in words:
        groups[tuple(sorted(w))].append(w)            # sorted letters: the canonical form
    return list(groups.values())

result = group_anagrams(["eat", "tea", "tan", "ate", "nat", "bat"])
assert sorted(sorted(g) for g in result) == [["ate", "eat", "tea"], ["bat"], ["nat", "tan"]]
assert group_anagrams([""]) == [[""]]
```

| word | key | groups after |
|---|---|---|
| eat | (a, e, t) | {aet: [eat]} |
| tea | (a, e, t) | {aet: [eat, tea]} |
| tan | (a, n, t) | {..., ant: [tan]} |
| ate | (a, e, t) | {aet: [eat, tea, ate], ...} |
| nat | (a, n, t) | {..., ant: [tan, nat]} |
| bat | (a, b, t) | {..., abt: [bat]} |

**Cost:** `n` words of length `L`: `O(n · L log L)` with sorted keys, `O(n · L)` with 26-count keys.

##### Problem 4: Top K Frequent Elements (count, then bucket)

**Think.** Count with a `Counter`. Then we need the `k` largest counts. Sorting by count is `O(n log n)`. But a count is an integer between 1 and `n`, so put each value in **bucket number `count`** (direct addressing again), then read buckets from the top.

```python
from collections import Counter

def top_k_frequent(nums, k):
    count = Counter(nums)
    buckets = [[] for _ in range(len(nums) + 1)]      # buckets[c] = values that appear c times
    for value, c in count.items():
        buckets[c].append(value)
    out = []
    for c in range(len(nums), 0, -1):
        for value in buckets[c]:
            out.append(value)
            if len(out) == k:
                return out
    return out

assert sorted(top_k_frequent([1, 1, 1, 2, 2, 3], 2)) == [1, 2]
assert top_k_frequent([1], 1) == [1]
assert sorted(top_k_frequent([4, 4, 5, 5, 6], 2)) == [4, 5]
```

For `[1, 1, 1, 2, 2, 3]`: counts `{1: 3, 2: 2, 3: 1}`; buckets `[[], [3], [2], [1], [], [], []]`. Reading from 6 down: bucket 3 gives `1`, bucket 2 gives `2`. Done. `O(n)`.

##### Problem 5: Valid Sudoku

**Restate.** Check that each row, each column and each 3 × 3 box of a partly filled board has no repeated digit.

**Think.** Three "seen" questions at every filled cell: seen in this row? this column? this box? Give each a set. **The box number** is `(r // 3, c // 3)`: integer division groups rows 0–2, 3–5, 6–8.

```python
def is_valid_sudoku(board):
    rows = [set() for _ in range(9)]
    cols = [set() for _ in range(9)]
    boxes = [set() for _ in range(9)]
    for r in range(9):
        for c in range(9):
            v = board[r][c]
            if v == ".":
                continue
            b = (r // 3) * 3 + c // 3                 # boxes numbered 0..8
            if v in rows[r] or v in cols[c] or v in boxes[b]:
                return False
            rows[r].add(v)
            cols[c].add(v)
            boxes[b].add(v)
    return True

empty_row = ["."] * 9
board = [list("53..7...."), list("6..195..."), list(".98....6."),
         list("8...6...3"), list("4..8.3..1"), list("7...2...6"),
         list(".6....28."), list("...419..5"), list("....8..79")]
assert is_valid_sudoku(board) is True
bad = [row[:] for row in board]
bad[0][0] = "8"                                       # 8 already appears in column 0 (row 3)
assert is_valid_sudoku(bad) is False
assert is_valid_sudoku([empty_row[:] for _ in range(9)]) is True
```

##### Problem 6: First Unique Character

**Think.** Two passes: count everything, then return the first character whose count is 1. Counting first is what makes the second pass `O(1)` per character.

```python
from collections import Counter

def first_unique_char(s):
    counts = Counter(s)
    for i, ch in enumerate(s):
        if counts[ch] == 1:
            return i
    return -1

assert first_unique_char("leetcode") == 0
assert first_unique_char("loveleetcode") == 2
assert first_unique_char("aabb") == -1
```

#### 2.13 Variations: what changes in a new problem

| Variation | What changes |
|---|---|
| Two Sum → count all pairs | store counts instead of an index; add `count[target − x]` |
| Two Sum → pairs with difference `k` | look up `x − k` and `x + k` |
| Duplicates → duplicates within distance `k` | keep only the last `k` items in the set (a window) |
| Anagrams of one word → all anagrams in a text | a fixed sliding window of counts (Chapter 5) |
| Group Anagrams → group shifted strings | the canonical form (gaps mod 26) |
| Isomorphic → Word Pattern | map letters to words instead of letters to letters |
| Majority (`> n/2`) | voting needs `O(1)` space; a Counter is `O(n)` |

#### 2.14 Mistakes, with inputs that expose them

| Mistake | Failing input | What goes wrong |
|---|---|---|
| Insert before looking up (Two Sum) | `[3, 2, 4]`, target `6` | returns `[0, 0]`: the 3 pairs with itself |
| A list as a key | `d[[1, 2]] = ...` | `TypeError: unhashable type: 'list'` |
| Reading a missing key from a `defaultdict` "just to check" | `if groups[k]:` | silently creates `groups[k] = []` |
| Changing a dict while looping over it | deleting keys inside `for k in d` | `RuntimeError` |
| One-way map for isomorphism | `"badc"` vs `"baba"` | `s → t` alone says yes; `t → s` catches `a` and `c` both mapping to `a` |
| Counting a run from every member | `range(10⁵)` shuffled, in Longest Consecutive | `O(n²)`: the run start check is missing |
| Float keys | `0.1 + 0.2` vs `0.3` | different keys for "equal" values |

#### 2.15 Logic-building drills

**D1. Predict.** `pattern("abba")` and `pattern("cddc")`. Are the words isomorphic?
**D2. Design the key.** (a) Group numbers by their digit sum. (b) Group words that become equal after removing vowels. (c) Group intervals that have the same length.
**D3. Spot the bug.**

```python
def has_pair_with_diff(nums, k):
    seen = set(nums)
    for x in nums:
        if x + k in seen:
            return True
    return False
```

It is wrong for one value of `k`. Which, and why?

**D4. Rearrange** to build "return the indices of the first repeated value's two occurrences":

```text
A.         first[x] = i
B.     first = {}
C.     return None
D.         if x in first:
E. def first_repeat(nums):
F.     for i, x in enumerate(nums):
G.             return first[x], i
H.         first[x] = i if x not in first else first[x]   # distractor: also correct but redundant
```

*Answers.* D1: both are `(0, 1, 1, 0)`, so yes. D2: (a) `sum(int(d) for d in str(n))`; (b) the word with vowels removed; (c) `end − start`. D3: when `k = 0`, every `x` finds itself (`x + 0` is in the set), so it always returns `True` unless the list is empty. For `k = 0` you need a real duplicate: count values. D4: E, B, F, D, G, A, C. (Line H is the distractor.)

#### 2.16 Exercises with answers

**Easy.** (1) *Intersection of Two Arrays* (unique values). (2) *Word Pattern* (`"abba"` vs `"dog cat cat dog"`).
**Medium.** (3) *Intersection of Two Arrays II* (with multiplicity). (4) *Encode and Decode Strings* (a list of strings to one string and back; strings may contain any character). (5) *Majority Element II* (more than `n/3`, `O(1)` space).
**Hard.** (6) *Max Points on a Line.*

```python
from collections import Counter
from math import gcd

# 1
def intersection(a, b):
    return sorted(set(a) & set(b))
assert intersection([4, 9, 5], [9, 4, 9, 8, 4]) == [4, 9]

# 2
def word_pattern(pat, s):
    words = s.split()
    return len(pat) == len(words) and pattern(pat) == pattern(words)
assert word_pattern("abba", "dog cat cat dog") is True
assert word_pattern("abba", "dog cat cat fish") is False
assert word_pattern("aaaa", "dog cat cat dog") is False

# 3
def intersect(a, b):
    count = Counter(a)
    out = []
    for x in b:
        if count[x] > 0:
            out.append(x)
            count[x] -= 1
    return out
assert sorted(intersect([1, 2, 2, 1], [2, 2])) == [2, 2]

# 4 (length-prefix encoding: "<length>#<text>", so any character is safe)
def encode(strs):
    return "".join(f"{len(s)}#{s}" for s in strs)

def decode(data):
    out, i = [], 0
    while i < len(data):
        j = data.index("#", i)
        length = int(data[i:j])
        out.append(data[j + 1:j + 1 + length])
        i = j + 1 + length
    return out
for strs in (["neet", "code"], ["", "#", "a#b", "12#"], []):
    assert decode(encode(strs)) == strs

# 5
def majority_third(nums):
    c1 = c2 = None
    n1 = n2 = 0
    for x in nums:
        if x == c1:
            n1 += 1
        elif x == c2:
            n2 += 1
        elif n1 == 0:
            c1, n1 = x, 1
        elif n2 == 0:
            c2, n2 = x, 1
        else:
            n1 -= 1
            n2 -= 1
    return [c for c in (c1, c2) if c is not None and nums.count(c) > len(nums) // 3]
assert sorted(majority_third([3, 2, 3])) == [3]
assert sorted(majority_third([1, 1, 1, 3, 3, 2, 2, 2])) == [1, 2]

# 6: for each point, group the others by reduced slope
def max_points(points):
    if len(points) <= 2:
        return len(points)
    best = 0
    for i, (x1, y1) in enumerate(points):
        slopes = Counter()
        for x2, y2 in points[i + 1:]:
            dx, dy = x2 - x1, y2 - y1
            g = gcd(dx, dy)
            dx, dy = dx // g, dy // g
            if dx < 0 or (dx == 0 and dy < 0):
                dx, dy = -dx, -dy                     # one sign convention for each direction
            slopes[(dx, dy)] += 1
        if slopes:
            best = max(best, max(slopes.values()) + 1)
    return best

assert max_points([[1, 1], [2, 2], [3, 3]]) == 3
assert max_points([[1, 1], [3, 2], [5, 3], [4, 1], [2, 3], [1, 4]]) == 4
```

(6) The key design: a slope is a fraction `dy/dx`, and floats would give wrong groups. Reduce the fraction by the gcd and fix the sign, so equal slopes get the **same tuple**. The points are distinct, so `g` is never 0.

#### 2.17 Interview questions

**Q: How does a hash map work?** A hash function turns the key into a slot in an array. Lookups jump to that slot. Collisions are handled inside the table. Average `O(1)` operations, worst case `O(n)`, `O(n)` space.

**Q: Which Python objects can be keys?** Hashable ones: numbers, strings, tuples of hashables, frozensets. Not lists, sets or dicts, because their contents can change.

**Q: Set vs sorting for duplicates?** Set: `O(n)` time, `O(n)` space. Sorting: `O(n log n)` time, `O(1)` extra if in place. Choose by memory limits.

**Q: How do you group anagrams?** Map each word to a canonical form (sorted letters or a 26-count tuple) and group by it.

**Q: When is a hash map the wrong tool?** When you need order, the closest value, a range, or the min/max; or when keys are floats from calculations.

#### 2.18 Pattern card and problem list

| Part | Content |
|---|---|
| **Signal** | duplicate, seen, pair (unsorted), count, frequency, anagram, group, pattern |
| **Idea** | compute where a value would be and look only there; remember instead of searching |
| **Template** | `seen = {}; for i, x in enumerate(a): if key(x) in seen: ...; seen[x] = info` |
| **Invariant** | the table holds exactly the items processed so far |
| **Traps** | insert before lookup; unhashable keys; `defaultdict` side effects; one-way maps; floats |

| Problem | Difficulty | Hint 1 | Hint 2 | Hint 3 |
|---|---|---|---|---|
| Ransom Note | easy | Counts | Each letter used once | `Counter(note) - Counter(magazine)` is empty |
| Group Anagrams | medium | Canonical form | Sorted letters | `defaultdict(list)` |
| Longest Consecutive Sequence | medium | A set | Start only at run starts | `x − 1` absent |
| Brick Wall | medium | Count edge positions | Prefix sums per row | Most common edge |
| Subarray Sum Equals K | medium | Prefix sums | Count readings | Chapter 6 |
| Max Points on a Line | hard | Slope as a key | Reduce by gcd | Fix the sign |

#### 2.19 Recall quiz (close the book)

1. Explain, without code, why a hash lookup does not need to search.
2. What is a collision, and why does it not make lookups slow on average?
3. Why can a list not be a dict key?
4. What are the four design parts of a hashing solution?
5. Give canonical forms for anagrams, shifted strings and isomorphic words.
6. Why does Longest Consecutive Sequence only start counting at `x` when `x − 1` is absent?
7. Name two situations where a hash map is the wrong tool.

#### 2.20 Recap

- **Hashing:** compute where a value would live, look only there. **Average `O(1)`**, worst `O(n)`, space `O(n)`.
- **Four jobs:** seen (set), count (Counter), index (dict), group (canonical key).
- **The skill:** name the **exact key** you are looking for (`target − x`, `x − 1`, `running − k`), invent a **canonical form** for "the same", and store only what you will need later.
- **Look up, then insert.** Keys must be hashable; use tuples.
- **Not for:** order, closeness, ranges, repeated min/max, float keys.

---

## Chapter 3: Sorting as a technique

**How to read this chapter.** This chapter is not about *how* sorting algorithms work (Book 3 covers that). It is about **using `sorted` as a thinking tool**: paying `O(n log n)` once so that the problem becomes easy. **Part A** shows, on pictures, why sorted data makes answers *local* and proves it. **Part B** teaches the decisive skill: **choosing the sort key** and the sweep that follows. **Part C** is practice with the thinking written out.

---

### Part A: Understand the tool

#### 3.1 What problem does this solve?

In a jumbled list, any item might relate to any other: the closest value, an equal value, an overlapping interval could be anywhere. So the brute force compares **every pair**: `O(n²)`.

**After sorting by the right key, the items that matter to each other become neighbors.** Then one pass that looks only at neighbors (or at the most recent group) is enough.

In one sentence: *pay `O(n log n)` to put things in order, so that you only ever need to look next door.*

#### 3.2 Try it first

Fifteen minutes, with a pencil.

> **Warm-up A.** Which two numbers in `[8, 1, 15, 4, 11]` are closest to each other? How many differences did you compute?
>
> **Warm-up B: Merge Intervals.** Merge the overlapping intervals in `[[8, 10], [1, 3], [15, 18], [2, 6]]`. Draw them as line segments on a number line first.

#### 3.3 Building the idea from nothing

##### Step 1: Closest pair: from all pairs to neighbors

Unsorted, you compute every difference:

```text
        8    1   15    4   11
  8          7    7    4    3
  1               14   3   10
 15                   11    4
  4                         7
```

Ten differences; the smallest is 3 (`8, 11` and `1, 4`). Now sort: `[1, 4, 8, 11, 15]`. The neighbors' differences are `3, 4, 3, 4`. The smallest is 3, found with four subtractions.

**◆ Cover this. Why must the closest pair be neighbors in sorted order?** Suppose the closest pair is `a < c`, and some `b` sits between them in sorted order (`a ≤ b ≤ c`). Then `b − a ≤ c − a`, so `(a, b)` is at least as close. So we can always choose a closest pair with nothing between them: **neighbors**.

##### Step 2: Equal values become a block

`[3, 1, 3, 2, 1]` sorted is `[1, 1, 2, 3, 3]`. Every group of equal values sits together. "Is there a duplicate?" becomes "are any two neighbors equal?"; "count each value" becomes "measure each block".

##### Step 3: Intervals on a number line

Warm-up B, drawn in the given order:

```text
[8,10]               ████
[1,3]   ███
[15,18]                          ████
[2,6]     █████
        1 2 3 4 5 6 7 8 9 10 ... 15 16 17 18
```

In this order, `[2, 6]` overlaps `[1, 3]`, which came two steps earlier. A pass in the given order would have to remember everything. Now **sort by start**:

```text
[1,3]   ███
[2,6]     █████
[8,10]               ████
[15,18]                          ████
```

**◆ Cover this. When you reach a new interval in start order, which earlier interval(s) can it overlap?** Only the **group you are currently building**. Every earlier group ended before this group started, and this interval starts even later. So compare the new interval with the **end of the last merged group** only:

- if `start <= last_end`, it overlaps: extend `last_end = max(last_end, end)`;
- otherwise, it starts a new group.

```text
[1,3]   → new group [1,3]
[2,6]   → 2 ≤ 3: extend to [1,6]
[8,10]  → 8 > 6: new group [8,10]
[15,18] → 15 > 10: new group [15,18]
result: [[1,6], [8,10], [15,18]]
```

##### Step 4: What sorting costs you

- **Time:** `O(n log n)`. For `n = 100,000` that is about 1.7 million steps: cheap.
- **Positions:** the original order is gone. If the answer needs original indices, sort **pairs** `(value, index)`, or sort a list of indices.
- **The input:** `a.sort()` changes the caller's list. Use `sorted(a)` if you must not.

> **The idea in plain words.** Sorting makes relationships local. After sorting by the right key, the answer is decided by neighbors, or by the most recent group.

**One picture.** Books on a shelf: finding two with similar titles is hard in a pile, trivial when they are shelved alphabetically.

#### 3.4 The Python sorting toolkit

| You want | Code |
|---|---|
| a sorted copy | `sorted(a)` |
| sort in place (returns `None`) | `a.sort()` |
| largest first | `sorted(a, reverse=True)` |
| sort by some property | `sorted(words, key=len)` |
| sort by two things | `key=lambda x: (first_thing, second_thing)` |
| one part descending (numbers) | put a minus sign: `key=lambda p: (-p.score, p.name)` |
| keep the original positions | `sorted(range(n), key=lambda i: a[i])` (indices in sorted order) |
| a rule comparing two items | `functools.cmp_to_key(compare)` |
| small integer values `0..k` | counting sort, `O(n + k)` |

```python
people = [("ann", 30), ("bob", 25), ("cy", 30)]
by_age_desc_then_name = sorted(people, key=lambda p: (-p[1], p[0]))
assert by_age_desc_then_name == [("ann", 30), ("cy", 30), ("bob", 25)]

a = [30, 10, 20]
order = sorted(range(len(a)), key=lambda i: a[i])      # positions in sorted order
assert order == [1, 2, 0]

words = ["bb", "a", "cc", "d"]
assert sorted(words, key=len) == ["a", "d", "bb", "cc"]  # stable: equal lengths keep their order
```

**Stability.** Python's sort is **stable**: items with equal keys keep their original order. That is why `"a"` stays before `"d"` above. It also means you can sort by several keys in **passes**: sort by the less important key first, then by the more important one.

#### 3.5 Why it is correct (Merge Intervals)

```python
def merge_intervals(intervals):
    out = []
    for start, end in sorted(intervals):            # sorted by start (then end)
        if out and start <= out[-1][1]:             # overlaps the group being built
            out[-1][1] = max(out[-1][1], end)       # extend it
        else:
            out.append([start, end])                # start a new group
    return out

assert merge_intervals([[8, 10], [1, 3], [15, 18], [2, 6]]) == [[1, 6], [8, 10], [15, 18]]
assert merge_intervals([[1, 4], [4, 5]]) == [[1, 5]]
assert merge_intervals([[1, 4], [2, 3]]) == [[1, 4]]
assert merge_intervals([]) == []
```

**Invariant.** After processing some intervals in start order, `out` holds disjoint groups, in order, and every processed interval lies inside one of them.

**Why only `out[-1]` matters.** The next interval starts at `s`, which is at least the start of every processed interval. Every group before `out[-1]` ended **before** `out[-1]` started (they are disjoint and ordered), so it also ended before `s`. Only `out[-1]` can reach `s`. ∎

**Why `max(...)` when extending.** In `[[1, 4], [2, 3]]`, the second interval ends earlier. Without `max`, the group would shrink to `[1, 3]`.

#### 3.6 What it costs

- Sorting: `O(n log n)` time; `sorted` uses `O(n)` extra space.
- The sweep after it: usually `O(n)`.
- Total: `O(n log n)`. If a hash map can solve the same problem in `O(n)` (for example, duplicates), say so and explain why you might still prefer sorting (less memory, or the problem needs order).

---

### Part B: Use the tool

#### 3.7 When to use it: three questions

1. **Does the answer depend on order, closeness, overlap or grouping** rather than on the original positions?
2. **Is `O(n log n)` fast enough?** For `n` up to about `10⁵`–`10⁶`, yes.
3. **Am I allowed to lose (or can I keep) the original positions?**

**Words that point to it:** "closest", "smallest difference", "overlapping", "merge", "meeting", "schedule", "minimum number of rooms/arrows/removals", "group", "largest number formed", "order to maximize", "H-index", "pair or triple sum with `O(1)` space".

#### 3.8 When NOT to use it (and what to use instead)

| Situation | Why sorting is wrong | Use instead |
|---|---|---|
| The answer must keep the **original order** | sorting scrambles it | a hash map, or sort `(value, index)` pairs |
| An `O(n)` hash solution exists and memory is fine | sorting is slower | hash map (Chapter 2) |
| Items arrive **one at a time** (a stream) | you cannot re-sort after every arrival | a heap (Book 4) |
| You only need the **k-th** smallest | a full sort does more than needed | quickselect or a heap (Books 3–4) |
| The problem is about **contiguous** stretches | sorting destroys contiguity | windows or prefix sums |

#### 3.9 Choosing the sort key (the key skill)

The sort key decides everything. Ask:

> **"After sorting by this key, what single comparison with the previous item (or group) settles the next step? Can I prove that nothing further back matters?"**

| Problem | Key | Why this key |
|---|---|---|
| Merge overlapping intervals | **start** | only the current group can overlap the next one |
| Maximum number of non-overlapping intervals | **end** | the earliest-finishing interval leaves the most room |
| Minimum arrows to burst all balloons | **end** | shoot at the earliest end: it bursts everything that started by then |
| Can one person attend all meetings | start | each meeting must start after the previous ends |
| Minimum rooms | starts and ends **separately** (events) | only *how many* are running matters |
| Largest number formed by concatenating | a **pairwise rule** `a + b > b + a` | no single number describes the right order |
| H-index | citations, **descending** | the `i`-th paper (1-based) must have at least `i` citations |
| Car fleets | starting position, **closest to the target first** | a car can only be blocked by cars ahead of it |

**Worked derivation: Non-overlapping Intervals.** *Remove the fewest intervals so the rest do not overlap.* Equivalently: **keep as many as possible.**

1. *Which interval should we keep first?* Try "the shortest": in `[[1, 10], [2, 3], [4, 5]]`... it works there, but in `[[1, 4], [3, 5], [4, 8]]` the shortest is `[3, 5]`, which blocks both others. Keep only 1, but 2 were possible (`[1, 4]` and `[4, 8]`).
2. *Try "the one that **ends** first".* Whatever we keep first, everything after it must start after it ends. Ending earliest leaves the **most room** for the rest.
3. *Proof (exchange argument).* Take any best answer. Its first interval ends at or after the earliest-ending interval `E`. Replace that first interval with `E`: everything else still fits, because `E` ends no later. So some best answer starts with `E`. Repeat on what is left. ∎
4. *Sweep:* sort by end; keep an interval if it starts at or after the last kept end.

```python
def erase_overlap_intervals(intervals):
    if not intervals:
        return 0
    intervals = sorted(intervals, key=lambda iv: iv[1])     # by END
    kept, last_end = 1, intervals[0][1]
    for start, end in intervals[1:]:
        if start >= last_end:                               # fits after the last kept one
            kept += 1
            last_end = end
    return len(intervals) - kept

assert erase_overlap_intervals([[1, 2], [2, 3], [3, 4], [1, 3]]) == 1
assert erase_overlap_intervals([[1, 2], [1, 2], [1, 2]]) == 2
assert erase_overlap_intervals([[1, 2], [2, 3]]) == 0
assert erase_overlap_intervals([[1, 4], [3, 5], [4, 8]]) == 1
```

The exchange argument is how you **prove a greedy choice** (Book 6 uses it everywhere).

**Worked derivation: Largest Number.** *Arrange numbers to form the largest number: `[3, 30, 34, 5, 9]` → `"9534330"`.*

1. *Sort by value descending?* That puts `34, 30, 9, 5, 3` → `"34309..."`, wrong.
2. *Sort as strings descending?* `"9", "5", "34", "30", "3"` → `"9534303"`, but `"9534330"` is bigger: `"3"` should come before `"30"`.
3. *What decides between two items?* Just try both orders: `a` first if `a + b > b + a` (as strings). For `"3"` and `"30"`: `"330" > "303"`, so `"3"` first.
4. *A rule comparing two items* → `cmp_to_key`. (This rule is consistent: if `a` beats `b` and `b` beats `c`, then `a` beats `c`, so sorting with it is valid.)

```python
from functools import cmp_to_key

def largest_number(nums):
    strs = [str(x) for x in nums]

    def compare(a, b):
        if a + b > b + a:
            return -1                               # a goes first
        if a + b < b + a:
            return 1
        return 0

    strs.sort(key=cmp_to_key(compare))
    out = "".join(strs)
    return "0" if out[0] == "0" else out            # [0, 0] must give "0", not "00"

assert largest_number([3, 30, 34, 5, 9]) == "9534330"
assert largest_number([10, 2]) == "210"
assert largest_number([0, 0]) == "0"
```

#### 3.10 The families: how to set each one up

| Family | After sorting | Example |
|---|---|---|
| **Sort + neighbors** | compare `a[i]` with `a[i + 1]` | closest pair, duplicates, gaps |
| **Sort + sweep** | compare with the last group | merge intervals, insert interval |
| **Sort + two pointers** | squeeze from both ends | 3Sum, boats (Chapter 4) |
| **Sort + greedy** | take items in key order if they fit | non-overlapping, arrows, H-index |
| **Events sweep** | split into `+1` / `−1` events, sort, keep a running count | meeting rooms, max overlap |
| **Custom order** | sort with a pairwise rule | largest number |
| **Counting sort** | count values in a small range | colors, grades, ages |

**Which family? Use this flow:**

```text
Closest / duplicate / gap between values?          → sort + neighbors
Overlapping intervals to combine?                  → sort by start + sweep
Pick as many non-conflicting items as possible?    → sort by end + greedy
How many things happen at the same time?           → events sweep
"Arrange to make the biggest/smallest result"?     → custom pairwise order
Values in a small range?                           → counting sort
```

#### 3.11 Reductions: the events sweep

**Meeting Rooms II.** *The minimum number of rooms for all meetings.*

You do not need to know **which** meeting uses which room, only **how many** are running at once. So split each meeting into two events: `+1` at its start, `−1` at its end. Sort all events by time. At equal times, process the **end first** (a room freed at 10 can be reused by a meeting starting at 10). Keep a running count; the answer is its maximum.

```python
def min_meeting_rooms(intervals):
    events = []
    for start, end in intervals:
        events.append((start, 1))
        events.append((end, -1))
    events.sort()                                    # at equal times, (t, -1) sorts before (t, 1)
    running = best = 0
    for _, change in events:
        running += change
        best = max(best, running)
    return best

assert min_meeting_rooms([[0, 30], [5, 10], [15, 20]]) == 2
assert min_meeting_rooms([[7, 10], [2, 4]]) == 1
assert min_meeting_rooms([[1, 5], [5, 10]]) == 1
```

| time | event | running | best |
|---|---|---|---|
| 0 | start | 1 | 1 |
| 5 | start | 2 | 2 |
| 10 | end | 1 | 2 |
| 15 | start | 2 | 2 |
| 20 | end | 1 | 2 |
| 30 | end | 0 | 2 |

The events sweep is the same idea as a difference array (Chapter 6), with times that are not small integers.

---

### Part C: Practice

#### 3.12 Worked problems, with the thinking written out

##### Problem 1: Insert Interval

**Restate.** The intervals are already sorted by start and do not overlap. Insert one new interval and merge where needed.

**Think.** No sort is needed: the input is sorted. Split the list into three parts: intervals entirely **before** the new one (they end before it starts), those that **overlap** it (absorb them into the new one), and those entirely **after** it.

```python
def insert_interval(intervals, new):
    out = []
    i, n = 0, len(intervals)
    while i < n and intervals[i][1] < new[0]:        # 1. entirely before
        out.append(intervals[i])
        i += 1
    while i < n and intervals[i][0] <= new[1]:       # 2. overlapping: absorb
        new = [min(new[0], intervals[i][0]), max(new[1], intervals[i][1])]
        i += 1
    out.append(new)
    out.extend(intervals[i:])                         # 3. entirely after
    return out

assert insert_interval([[1, 3], [6, 9]], [2, 5]) == [[1, 5], [6, 9]]
assert insert_interval([[1, 2], [3, 5], [6, 7], [8, 10], [12, 16]], [4, 8]) == [[1, 2], [3, 10], [12, 16]]
assert insert_interval([], [5, 7]) == [[5, 7]]
assert insert_interval([[1, 5]], [6, 8]) == [[1, 5], [6, 8]]
```

`O(n)`: one pass. Using the sorted input is the whole point.

##### Problem 2: Minimum Number of Arrows to Burst Balloons

**Restate.** Each balloon is an interval on the x-axis. An arrow shot at `x` bursts every balloon with `start <= x <= end`. Minimum arrows?

**Think (3.9).** Sort by **end**. The balloon that ends first must be hit by some arrow at or before its end. Shooting **exactly at its end** bursts it and every balloon that has already started by then. Next arrow: the first balloon that starts after that point.

```python
def find_min_arrows(points):
    arrows = 0
    arrow_x = float("-inf")
    for start, end in sorted(points, key=lambda p: p[1]):
        if start > arrow_x:                           # not burst by the last arrow
            arrows += 1
            arrow_x = end
    return arrows

assert find_min_arrows([[10, 16], [2, 8], [1, 6], [7, 12]]) == 2
assert find_min_arrows([[1, 2], [3, 4], [5, 6], [7, 8]]) == 4
assert find_min_arrows([[1, 2], [2, 3], [3, 4], [4, 5]]) == 2
```

Sorted by end: `[1,6], [2,8], [7,12], [10,16]`. Arrow at 6 bursts `[1,6]` and `[2,8]`. `[7,12]` starts after 6: arrow at 12 bursts it and `[10,16]`. Two arrows.

##### Problem 3: H-Index

**Restate.** A researcher has index `h` if `h` papers have at least `h` citations each. Return the largest `h`.

**Think.** Sort citations **descending**. If the `i`-th paper (1-based) has at least `i` citations, then the top `i` papers all have at least `i`. Walk while that holds.

```python
def h_index(citations):
    c = sorted(citations, reverse=True)
    h = 0
    while h < len(c) and c[h] >= h + 1:
        h += 1
    return h

assert h_index([3, 0, 6, 1, 5]) == 3
assert h_index([1, 3, 1]) == 1
assert h_index([0]) == 0
assert h_index([10, 10]) == 2
```

Sorted `[6, 5, 3, 1, 0]`: paper 1 has 6 ≥ 1, paper 2 has 5 ≥ 2, paper 3 has 3 ≥ 3, paper 4 has 1 < 4. So `h = 3`.

##### Problem 4: Car Fleet

**Restate.** Cars at `position[i]` drive toward `target` at `speed[i]`. A car cannot pass the car in front; when it catches up they move together as a **fleet**. How many fleets arrive?

**Think.**
1. A car can only be slowed by cars **ahead** of it. So process cars from the one **closest to the target** backward: sort by position, descending.
2. For each car compute its arrival time alone: `(target − position) / speed`.
3. If a car would arrive **later** than the fleet in front, it never catches up: a new fleet. Otherwise it joins that fleet (and takes the fleet's slower time).

```python
def car_fleet(target, position, speed):
    cars = sorted(zip(position, speed), reverse=True)     # closest to the target first
    fleets = 0
    slowest_ahead = 0.0
    for pos, spd in cars:
        t = (target - pos) / spd
        if t > slowest_ahead:                             # cannot catch the fleet ahead
            fleets += 1
            slowest_ahead = t
    return fleets

assert car_fleet(12, [10, 8, 0, 5, 3], [2, 4, 1, 1, 3]) == 3
assert car_fleet(10, [3], [3]) == 1
assert car_fleet(100, [0, 2, 4], [4, 2, 1]) == 1
```

| car (pos, speed) | time alone | slowest ahead | new fleet? |
|---|---|---|---|
| (10, 2) | 1.0 | 0 | yes (1) |
| (8, 4) | 1.0 | 1.0 | no: catches up |
| (5, 1) | 7.0 | 1.0 | yes (2) |
| (3, 3) | 3.0 | 7.0 | no |
| (0, 1) | 12.0 | 7.0 | yes (3) |

#### 3.13 Variations: what changes in a new problem

| Variation | What changes |
|---|---|
| Touching intervals count as overlapping or not | `<=` vs `<` in the overlap test (ask!) |
| Return the merged intervals vs count them | what you record |
| Remove fewest vs keep most | the same greedy; `answer = n − kept` |
| Rooms vs maximum simultaneous events | the same events sweep |
| Need original indices | sort `(value, index)` pairs |
| Sort by frequency | `key=lambda x: (-count[x], x)` |

#### 3.14 Mistakes, with inputs that expose them

| Mistake | Failing input | What goes wrong |
|---|---|---|
| `a = a.sort()` | any | `a` becomes `None` |
| Forgetting `max` when extending | `[[1, 4], [2, 3]]` | the merged group shrinks to `[1, 3]` |
| Sorting intervals by **start** for "keep the most" | `[[1, 10], [2, 3], [4, 5]]` | keeps `[1, 10]` first and only 1 interval; the answer is 2 |
| Processing starts before ends at equal times | `[[1, 5], [5, 10]]` in Meeting Rooms II | reports 2 rooms instead of 1 |
| Comparing numbers as strings | `"10" < "9"` | sorts `10` before `9` |
| Sorting when positions are needed | "return the indices" | the indices refer to the sorted list |
| `"00"` in Largest Number | `[0, 0]` | must return `"0"` |

#### 3.15 Logic-building drills

**D1. Predict.** `merge_intervals([[1, 10], [2, 3], [4, 5], [11, 12]])`.
**D2. Choose the key.** (a) "Minimum number of platforms at a train station" (arrival and departure times). (b) "Can all tasks be finished before their deadlines if each takes one hour?" (c) "Group people so each group's ages differ by at most 2, using as few groups as possible."
**D3. Spot the bug.** This code sorts by start for "maximum non-overlapping". Give an input where it keeps too few.

```python
def keep_most_bad(intervals):
    intervals = sorted(intervals)
    kept, last_end = 0, float("-inf")
    for s, e in intervals:
        if s >= last_end:
            kept += 1
            last_end = e
    return kept
```

**D4. Rearrange** to build Merge Intervals:

```text
A.             out[-1][1] = max(out[-1][1], end)
B.     return out
C.     for start, end in sorted(intervals):
D.         else:
E.     out = []
F.             out.append([start, end])
G.         if out and start <= out[-1][1]:
H. def merge(intervals):
```

*Answers.* D1. `[[1, 10], [11, 12]]`. D2. (a) Events sweep: `+1` on arrival, `−1` on departure; the maximum running count. (b) Sort by deadline; the `i`-th task (1-based) must have deadline `>= i`. (c) Sort by age; start a group at the youngest unassigned person and include everyone within 2 years. D3. `[[1, 10], [2, 3], [4, 5]]`: it keeps `[1, 10]` (then nothing fits): 1. Sorting by end keeps `[2, 3]` and `[4, 5]`: 2. D4. H, E, C, G, A, D, F, B.

#### 3.16 Exercises with answers

**Easy.** (1) *Meeting Rooms* (can one person attend all?). (2) *Minimum absolute difference pairs:* return every pair with the minimum difference.
**Medium.** (3) *Sort Characters By Frequency.* (4) *Relative ranks:* replace each score by its rank (1 = highest).
**Hard.** (5) *Minimum Number of Taps to Open to Water a Garden* (preview of interval covering; a sorted sweep with the farthest reach).

```python
from collections import Counter

# 1
def can_attend_all(intervals):
    iv = sorted(intervals)
    return all(prev[1] <= cur[0] for prev, cur in zip(iv, iv[1:]))
assert can_attend_all([[0, 30], [5, 10], [15, 20]]) is False
assert can_attend_all([[7, 10], [2, 4]]) is True

# 2
def minimum_abs_difference(arr):
    a = sorted(arr)
    best = min(y - x for x, y in zip(a, a[1:]))
    return [[x, y] for x, y in zip(a, a[1:]) if y - x == best]
assert minimum_abs_difference([4, 2, 1, 3]) == [[1, 2], [2, 3], [3, 4]]
assert minimum_abs_difference([1, 3, 6, 10, 15]) == [[1, 3]]

# 3
def frequency_sort(s):
    count = Counter(s)
    return "".join(sorted(s, key=lambda ch: (-count[ch], ch)))
assert frequency_sort("tree") == "eert"
assert frequency_sort("cccaaa") == "aaaccc"

# 4
def relative_ranks(scores):
    order = sorted(range(len(scores)), key=lambda i: -scores[i])   # positions, highest score first
    ranks = [0] * len(scores)
    for rank, i in enumerate(order, start=1):
        ranks[i] = rank
    return ranks
assert relative_ranks([5, 4, 3, 2, 1]) == [1, 2, 3, 4, 5]
assert relative_ranks([10, 3, 8, 9, 4]) == [1, 5, 3, 2, 4]

# 5: each tap i covers [i - r, i + r]; cover [0, n] with as few as possible
def min_taps(n, ranges):
    reach = [0] * (n + 1)                             # reach[s] = farthest end of a tap starting at s
    for i, r in enumerate(ranges):
        left, right = max(0, i - r), min(n, i + r)
        reach[left] = max(reach[left], right)
    taps = current_end = farthest = 0
    for i in range(n):                                # we must get past every point 0..n-1
        farthest = max(farthest, reach[i])
        if i == current_end:                          # we have to open another tap here
            if farthest <= i:
                return -1                             # nothing reaches beyond i: impossible
            taps += 1
            current_end = farthest
    return taps

assert min_taps(5, [3, 4, 1, 1, 0, 0]) == 1
assert min_taps(3, [0, 0, 0, 0]) == -1
assert min_taps(7, [1, 2, 1, 0, 2, 1, 0, 1]) == 3
```

(5) is a jump-game style sweep (Book 6). The trick is the **key**: for each start position, store the farthest end, which is a counting-sort style bucketing of intervals by start.

#### 3.17 Interview questions

**Q: When is sorting first a good idea?** When the answer depends on closeness, equality, overlap or order, and `O(n log n)` is acceptable. It makes relationships local, so one pass over neighbors suffices.

**Q: What is a stable sort and why does it matter?** Equal keys keep their original order. It lets you sort by several keys in passes and keeps ties predictable.

**Q: Why sort intervals by end to keep the most non-overlapping?** The earliest-ending interval leaves the most room; an exchange argument shows some optimal answer starts with it.

**Q: How do you count the maximum number of overlapping intervals?** Events sweep: `+1` at each start, `−1` at each end, sorted by time with ends first at ties; track the running maximum.

**Q: How do you sort but keep original positions?** Sort the indices by their values: `sorted(range(n), key=lambda i: a[i])`, or sort `(value, index)` pairs.

#### 3.18 The ladder: from basic to advanced

| Rung | Problem | New idea | The question that unlocks it |
|---|---|---|---|
| 1 | Minimum difference | neighbors after sorting | "Who must be next to whom?" |
| 2 | Contains Duplicate (sort) | equal values form blocks | "Where do equal values end up?" |
| 3 | Meeting Rooms | compare with the previous end | "What must hold between consecutive meetings?" |
| 4 | Merge Intervals | extend the last group | "What can the next interval overlap?" |
| 5 | Insert Interval | three phases, no sort | "Which intervals are untouched?" |
| 6 | Sort by frequency | tuple keys | "How do I sort by two things?" |
| 7 | Meeting Rooms II | events sweep | "Do I need *which* or just *how many*?" |
| 8 | Non-overlapping Intervals | sort by end + exchange argument | "Which choice leaves the most room?" |
| 9 | Car Fleet | sort by position, compare times | "Who can block whom?" |
| 10 | Largest Number | pairwise rule | "Which of two items goes first?" |

#### 3.19 Pattern card and problem list

| Part | Content |
|---|---|
| **Signal** | closest, overlap, merge, schedule, minimum rooms/arrows, arrange to maximize |
| **Idea** | sort by the right key so only neighbors (or the last group) matter |
| **Template** | `for item in sorted(items, key=...): compare with out[-1] or with the previous item` |
| **Invariant** | everything before the current item is already settled |
| **Traps** | the wrong key; touching intervals; `a = a.sort()`; losing indices; ties in event sweeps |

| Problem | Difficulty | Hint 1 | Hint 2 |
|---|---|---|---|
| Merge Intervals | medium | Sort by start | Extend `out[-1]` with `max` |
| Insert Interval | medium | Already sorted | Before / overlap / after |
| Non-overlapping Intervals | medium | Sort by end | Keep if it starts after the last end |
| Minimum Arrows | medium | Sort by end | Shoot at the end |
| Meeting Rooms II | medium | Events | Ends before starts at ties |
| Largest Number | medium | Pairwise rule | `a + b > b + a` |
| Car Fleet | medium | Sort by position, closest first | Compare arrival times |

#### 3.20 Recall quiz (close the book)

1. Prove that the closest pair in a sorted list is a pair of neighbors.
2. Why does Merge Intervals only compare with `out[-1]`?
3. Which key do you sort by to keep the most non-overlapping intervals, and why?
4. Describe the events sweep for Meeting Rooms II, including how to break ties.
5. Why can't Largest Number be solved with a plain key?
6. How do you sort while keeping the original positions?

#### 3.21 Recap

- **Sorting makes relationships local.** Pay `O(n log n)`; then look only next door or at the last group.
- **The skill is the key:** start to merge; **end** to keep the most (exchange argument); events to count simultaneous things; a pairwise rule when no single key works.
- Python: `sorted` (copy) vs `.sort()` (in place, returns `None`); tuple keys; minus for descending; stable.
- **Not for:** keeping original order, streams, contiguous stretches, or when `O(n)` hashing is enough.

---

## Chapter 4: Two pointers

**How to read this chapter.** It has three parts. **Part A** teaches the tool from nothing: what it is, how it works, why it is correct, what it costs. **Part B** teaches how to *use* it: when to reach for it, when not to, and how to decide each move. **Part C** is practice: problems solved with the thinking written out, then drills and exercises. Do not skip to Part C. The problems only make sense once you can answer the question "why is this move safe?"

---

### Part A: Understand the tool

#### 4.1 What problem does this solve?

Many problems ask you about **two positions** in a list: two numbers that add to a target, two ends that must match, two lines that hold the most water.

The obvious way is to check **every pair of positions**. With `n` items there are `n(n-1)/2` pairs. For `n = 100,000` that is about 5 billion pairs. Far too slow.

**Two pointers is a way to check only about `n` pairs, and still be sure you did not miss the answer.** It works by proving, with each comparison, that a whole group of pairs can never be the answer, so you can skip them.

In one sentence: *keep two positions in the data, and move them by a rule so that every move permanently rules out some candidates.*

#### 4.2 Try it first

Do this before reading further. Fifteen minutes, with a pencil.

> **Problem: Two Sum II.** The list is **sorted** from smallest to largest. Find two different positions whose values add to `target`. Return their positions (1-based). Exactly one answer exists. Use only `O(1)` extra memory.
> Example: `[2, 7, 11, 15]`, target `9` gives `[1, 2]`.

Write the brute force first. Then try this on paper: take `[1, 3, 4, 6, 8, 11]` with target `10`. Put one finger on the first number and one finger on the last number. Look at their sum. **What does that single sum tell you about the other pairs?** Write down what you can rule out.

#### 4.3 Building the idea from nothing

Let us do exactly what you just tried, slowly, on `[1, 3, 4, 6, 8, 11]` with target `10`.

**Step 1: List every candidate pair.** Positions are `0..5`. Write each pair's sum. Each row is the first position `i`; each column is the second position `j > i`.

```text
values:   pos0=1   pos1=3   pos2=4   pos3=6   pos4=8   pos5=11

sums of pair (i, j):
             j=1    j=2    j=3    j=4    j=5
   i=0 (1)     4      5      7      9     12
   i=1 (3)            7      9     11     14
   i=2 (4)                  10     12     15
   i=3 (6)                         14     17
   i=4 (8)                                19
```

There are 15 pairs. Only one sums to `10`: `(i=2, j=3)`, the values `4 + 6`. A brute force checks all 15.

**Step 2: Look at the pattern in the table.** Because the list is sorted:
- Going **right** along a row, the sums **increase** (`4, 5, 7, 9, 12`).
- Going **down** a column, the sums **increase** (`12, 14, 15, 17, 19`).

The table is sorted both ways. That is the structure we will use.

**Step 3: Make one comparison, from a corner.** Start with the pair `(0, 5)`: values `1` and `11`, sum `12`. Compare with the target `10`: it is **too big**.

What does this tell us? Not just "this pair is wrong." Look at the whole column `j = 5`: `12, 14, 15, 17, 19`. They are all at least `12`, because the numbers above `11` in the column are larger still. So **every pair that includes position 5 is too big.** One comparison crossed out five pairs.

```text
             j=1    j=2    j=3    j=4    j=5
   i=0 (1)     4      5      7      9    [12]   ← too big
   i=1 (3)            7      9     11    [14]   ← whole column j=5 is out
   i=2 (4)                  10     12    [15]
   i=3 (6)                         14    [17]
   i=4 (8)                                [19]
```

In words: *the value 11 is the largest number in the list. Paired with the smallest possible partner (1), it is already too big. So 11 can never be part of the answer. Throw it away.* That means: move the right finger one step left.

**Step 4: Now compare `(0, 4)`:** values `1` and `8`, sum `9`. It is **too small**. Look at the whole row `i = 0`: `4, 5, 7, 9`. All are at most `9`, because the partners to the right of `8` are already thrown away and the ones to its left are smaller. So **every pair that includes position 0 is too small.** Throw position 0 away: move the left finger one step right.

```text
             j=1    j=2    j=3    j=4
   i=0 (1)    [4]    [5]    [7]    [9]   ← whole row i=0 is out
   i=1 (3)            7      9     11
   i=2 (4)                  10     12
   i=3 (6)                         14
```

**Step 5: Keep going.** `(1, 4)`: `3 + 8 = 11`, too big, so cross out column 4 (move right left). `(1, 3)`: `3 + 6 = 9`, too small, so cross out row 1 (move left right). `(2, 3)`: `4 + 6 = 10`. Found.

| Step | left | right | values | sum | vs target 10 | what we learned | move |
|---|---|---|---|---|---|---|---|
| 1 | 0 | 5 | 1, 11 | 12 | too big | 11 can pair with nothing | right ← 4 |
| 2 | 0 | 4 | 1, 8 | 9 | too small | 1 can pair with nothing | left → 1 |
| 3 | 1 | 4 | 3, 8 | 11 | too big | 8 can pair with nothing left | right ← 3 |
| 4 | 1 | 3 | 3, 6 | 9 | too small | 3 can pair with nothing left | left → 2 |
| 5 | 2 | 3 | 4, 6 | 10 | **equal** | found | done |

**Five comparisons instead of fifteen.** Each comparison removed a whole row or a whole column of candidates. That is two pointers.

> **The idea in plain words.** The sum of the two numbers under your fingers is a **question** to the data: "is the answer to the left, or to the right?" Because the list is sorted, the answer tells you which *end* is useless forever. Remove that end and ask again.

**One picture to remember.** Two people walk toward each other along a corridor of numbers. At each step, the person standing on the "bad" value steps inward, because that value can never help again.

#### 4.4 The tool: its parts and the recipe

Every two-pointer solution has the same five parts. Write them down before you code.

| Part | What it is | In Two Sum II |
|---|---|---|
| **Start** | where the two pointers begin | `left = 0`, `right = n - 1` |
| **Measure** | the quantity you compute from the two positions | `s = nums[left] + nums[right]` |
| **Move rule** | which pointer moves, depending on the measure | too small: `left += 1`. Too big: `right -= 1` |
| **Stop** | when the loop ends | `left == right` (the pointers meet) |
| **Result** | what you return | the pair when equal, else "none" |

**The recipe (follow it every time):**

1. Check that the data has **order** (sorted, or a symmetric structure like a palindrome).
2. Place the pointers at the two ends (opposite ends), or both at the start (same direction).
3. **Measure** the pair.
4. **Compare** the measure to what you want. Decide which pointer's value is now *useless*.
5. **Move that pointer.** Never move both unless the comparison proves both are useless.
6. Repeat until the pointers meet. Return the result.

```python
def two_sum_sorted(nums, target):
    left, right = 0, len(nums) - 1                 # Start
    while left < right:                            # Stop: the pointers have not met
        s = nums[left] + nums[right]               # Measure
        if s == target:
            return [left + 1, right + 1]           # Result (1-based)
        if s < target:
            left += 1                              # Move: nums[left] is too small for any partner
        else:
            right -= 1                             # Move: nums[right] is too large for any partner
    return []

assert two_sum_sorted([2, 7, 11, 15], 9) == [1, 2]
assert two_sum_sorted([1, 3, 4, 6, 8, 11], 10) == [3, 4]
assert two_sum_sorted([2, 3, 4], 6) == [1, 3]
assert two_sum_sorted([-1, 0], -1) == [1, 2]
assert two_sum_sorted([1, 2], 10) == []
```

#### 4.5 Why it is correct (so you can trust it, and adapt it)

You should never use a technique you cannot justify. Here is the argument. It is short.

**Claim.** If a valid pair exists, the loop finds it.

**Setup.** Suppose the answer is the pair at positions `a < b` (so `nums[a] + nums[b] = target`). We show that the pointers **never jump over** `a` or `b`. Precisely: at every step, `left <= a` and `right >= b`.

**It starts true:** `left = 0 <= a` and `right = n - 1 >= b`.

**It stays true.** Assume it is true now, and look at the sum `s = nums[left] + nums[right]`.

- Suppose `s < target`, so we would move `left` up. Could `left == a` right now? If so, `right >= b`, so `nums[right] >= nums[b]` (sorted). Then `s = nums[a] + nums[right] >= nums[a] + nums[b] = target`, which contradicts `s < target`. So `left < a`, and moving `left` up still keeps `left <= a`. ✓
- Suppose `s > target`, so we would move `right` down. Symmetric: if `right == b` then `left <= a`, so `nums[left] <= nums[a]`, so `s <= target`, a contradiction. So `right > b`, and moving it keeps `right >= b`. ✓
- If `s == target`, we are done.

Each step moves one pointer toward the other, so the loop must end. It cannot end without finding the answer, because the pointers cannot pass `a` and `b`. ∎

**The lesson:** the proof says "a pointer only moves when the comparison proves its value is useless." Whenever you build a new two-pointer solution, *write that sentence for your problem.* If you cannot, the method is not valid.

#### 4.6 What it costs

- **Time:** each loop step moves one pointer by one place, and the two pointers together can move at most `n - 1` places before they meet. So at most `n - 1` steps: **`O(n)`**.
- **Extra space:** two integers: **`O(1)`**.
- If you first have to **sort**, add `O(n log n)`. The total becomes `O(n log n)`.

Compare: the brute force is `O(n²)`. For `n = 100,000` that is the difference between about 100,000 steps and 5 billion.

---

### Part B: Use the tool

#### 4.7 When to use it: three questions

Reach for two pointers when you can answer **yes** to all three:

1. **Is the answer made of two positions** (or a range with two ends, or two moving frontiers)? *Pairs, ends, boundaries, "two numbers", "palindrome", "container".*
2. **Is there an order** (the data is sorted, or the structure is symmetric)? Order is what lets a comparison tell you *which side* is wrong.
3. **Is the measure monotone?** That means: moving one particular pointer in one particular direction changes the measure in **one known direction**. In Two Sum II, moving `left` right can only make the sum bigger. If moving a pointer might make the measure go up *or* down, you cannot reason about it, and two pointers does not apply.

**Words that point to it:** "sorted array", "pair", "two numbers that", "from both ends", "palindrome", "in place", "remove duplicates", "merge two sorted", "container", "closest to".

#### 4.8 When NOT to use it (and what to use instead)

| Situation | Why two pointers fails | Use instead |
|---|---|---|
| The list is **not sorted** and you cannot sort it | A comparison tells you nothing about which side is wrong | hash map (Chapter 2) |
| You need the **original indices** and the list is unsorted | Sorting destroys positions (you can sort `(value, index)` pairs, but a hash map is simpler) | hash map |
| The question is about a **contiguous range** with a size/validity rule | The ends move by a validity rule, not by a sum comparison | sliding window (Chapter 5) |
| A sum condition with **negative numbers** over a range | Moving an end can raise or lower the sum | prefix sums + hash map (Chapter 6) |
| You must **count all pairs** that work, including many equal values | Two pointers finds one pair or skips equal values | hash counts, or careful counting on sorted data |
| The measure is **not monotone** | You cannot tell which pointer to move | rethink (often a different structure) |

**A test case that breaks it.** Try two pointers for Two Sum on the *unsorted* list `[3, 2, 4]`, target `6`. Pointers at `3` and `4`: sum `7`, too big, so you move `right` to `2`: sum `5`, too small, move `left`, the pointers meet. Answer: none. But `2 + 4 = 6` was a valid pair. The comparison "too big" did not prove that `4` was useless, because the list was not ordered. **Without order, the argument in 4.5 collapses.**

#### 4.9 How to decide the move rule (the key skill)

This is the part most books skip. The move rule is not a rule you memorize. You **derive** it by asking one question:

> **"If I move this pointer in this direction, what happens to the thing I am measuring? And which pointer, if left alone, can still improve things?"**

**Method.**
1. Write the measure as a formula in terms of the two pointers.
2. For each pointer, ask what moving it inward does to each part of the formula.
3. Pick the move that is *safe*: it throws away only candidates that cannot be the answer.
4. Write the one-sentence justification.

**Example 1: pair sum.** Measure `nums[left] + nums[right]`. Moving `left` right increases the sum (or keeps it). Moving `right` left decreases it. If the sum is too small, only increasing it can help, and the only pointer that increases it is `left`. Justification: *`nums[left]` is the smallest value left, and even with the largest partner it is too small.*

**Example 2: Container With Most Water.** Given heights `h[0..n-1]`, pick two lines `i < j`. The water held is `min(h[i], h[j]) × (j - i)`. The measure is a **product** of the shorter height and the width.

- Start with the widest pair: `left = 0`, `right = n - 1`.
- Moving either pointer inward **shrinks the width** by 1. So to get a *larger* area, the **shorter height must grow**.
- Look at the shorter side. Say `h[left] < h[right]`. If we keep `left` and move `right` inward, the width is smaller *and* the height is still limited by `h[left]` (it can only stay the same or get lower). So **no pair that includes this `left` and anything narrower can beat the current area.** The `left` line is now useless. Move `left` inward.
- If we instead moved `right`, we would be throwing away a line that might still help. So the *shorter* side moves.

Justification (one sentence): *the shorter line cannot do better with any narrower container, so discard it.*

```python
def max_area(heights):
    left, right = 0, len(heights) - 1
    best = 0
    while left < right:
        area = min(heights[left], heights[right]) * (right - left)    # Measure
        best = max(best, area)
        if heights[left] < heights[right]:                             # Move the shorter side
            left += 1
        else:
            right -= 1
    return best

assert max_area([1, 8, 6, 2, 5, 4, 8, 3, 7]) == 49
assert max_area([1, 1]) == 1
assert max_area([4, 3, 2, 1, 4]) == 16
```

Trace for `[1, 8, 6, 2, 5, 4, 8, 3, 7]`:

| left | right | heights | width | area | best | which is shorter | move |
|---|---|---|---|---|---|---|---|
| 0 | 8 | 1, 7 | 8 | 8 | 8 | left | left → 1 |
| 1 | 8 | 8, 7 | 7 | 49 | 49 | right | right ← 7 |
| 1 | 7 | 8, 3 | 6 | 18 | 49 | right | right ← 6 |
| 1 | 6 | 8, 8 | 5 | 40 | 49 | equal | right ← 5 |
| 1 | 5 | 8, 4 | 4 | 16 | 49 | right | right ← 4 |
| 1 | 4 | 8, 5 | 3 | 15 | 49 | right | right ← 3 |
| 1 | 3 | 8, 2 | 2 | 4 | 49 | right | right ← 2 |
| 1 | 2 | 8, 6 | 1 | 6 | 49 | right | right ← 1 |

Then the pointers meet. The answer is `49`.

Notice that the *move rule is different* from Two Sum, because the *measure* is different. This is why you derive the rule instead of memorizing "move left when too small."

**Example 3: palindrome.** Measure: "do the two end characters match?" If they match, both ends are fine, so **move both inward**. If they do not match, the answer is "not a palindrome" and you stop. Here both pointers move together.

#### 4.10 The three families: how to set each one up

**Family A: opposite ends.**

| | |
|---|---|
| Picture | two walkers moving toward each other |
| Start | `left = 0`, `right = n - 1` |
| Loop | `while left < right` |
| Move | decided by the comparison (Section 4.9) |
| Use for | pair sums, palindromes, container, trapping rain water, "closest to a target" |
| Needs | order or symmetry |

**Family B: same direction (a reader and a writer, or two readers).**

| | |
|---|---|
| Picture | a worker on a conveyor belt: the reader looks at every item, the writer marks the next free slot |
| Start | `write = 0` (or 1), `read` loops over everything |
| Loop | `for read in range(n)` |
| Move | `read` always moves; `write` moves only when an item is kept |
| Use for | remove duplicates, move zeroes, remove an element, partition in place |
| Needs | nothing about order, but you must define the **keep rule** |
| Invariant | everything before `write` is final |

(This is the same technique you met in Chapter 1.)

**Family C: two sequences, one pointer in each.**

| | |
|---|---|
| Picture | zipping two sorted zip-fasteners |
| Start | `i = 0`, `j = 0` |
| Loop | `while i < len(a) and j < len(b)` |
| Move | advance the pointer at the **smaller** value (or both on a match) |
| Use for | merge two sorted lists, intersection, is-subsequence, comparing two sorted lists |
| Needs | both inputs sorted (or ordered) |

```python
def intersect_sorted(a, b):
    i = j = 0
    out = []
    while i < len(a) and j < len(b):
        if a[i] == b[j]:
            out.append(a[i])
            i += 1
            j += 1
        elif a[i] < b[j]:
            i += 1                      # a[i] is smaller than everything left in b: no match for it
        else:
            j += 1
    return out

assert intersect_sorted([1, 2, 2, 3], [2, 2, 4]) == [2, 2]
assert intersect_sorted([], [1]) == []
assert intersect_sorted([1, 2, 3], [4, 5]) == []
```

**Which family do I need? Use this flow:**

```text
Is the answer built from the two ENDS of one sorted/symmetric list?  → Family A
Am I filtering / compacting / partitioning ONE list in place?         → Family B
Do I have TWO sorted lists to combine or compare?                     → Family C
Is the answer a contiguous RANGE controlled by a rule (not a sum)?    → sliding window (Chapter 5)
```

#### 4.11 Reducing a harder problem to this tool

Often a new problem is not two pointers, but it **becomes** one after you fix some choices. 3Sum is the standard example.

**Problem: 3Sum.** Return all unique triplets `[a, b, c]` from the list with `a + b + c = 0`.

**Think it through.**

1. *Brute force.* Three loops, `O(n³)`. For `n = 3,000` that is 27 billion steps.
2. *Ask: can I turn this into a problem I can already solve?* If I **fix the first number** `a`, then I need two numbers `b + c = -a`. That is exactly Two Sum II on the remaining items.
3. *What does Two Sum II need?* A **sorted** list. So sort first. Sorting costs `O(n log n)`, which is cheap next to what it saves.
4. *Cost.* For each of `n` choices of `a`, one two-pointer pass costing `O(n)`: total `O(n²)`.
5. *The new difficulty: duplicates.* The problem wants *unique* triplets. In a sorted list, equal values are neighbors, so duplicates are easy to skip:
   - Skip a **first** value `a` if it equals the previous first value (otherwise you would redo the same search).
   - After recording a triplet, move `left` past equal values (otherwise the same triplet appears again).

```python
def three_sum(nums):
    nums = sorted(nums)
    out = []
    for i in range(len(nums) - 2):
        if i > 0 and nums[i] == nums[i - 1]:
            continue                                    # same first value as before: skip
        left, right = i + 1, len(nums) - 1
        while left < right:
            s = nums[i] + nums[left] + nums[right]
            if s < 0:
                left += 1
            elif s > 0:
                right -= 1
            else:
                out.append([nums[i], nums[left], nums[right]])
                left += 1
                right -= 1
                while left < right and nums[left] == nums[left - 1]:
                    left += 1                           # skip equal second values
    return out

assert three_sum([-1, 0, 1, 2, -1, -4]) == [[-1, -1, 2], [-1, 0, 1]]
assert three_sum([0, 0, 0]) == [[0, 0, 0]]
assert three_sum([]) == []
assert three_sum([-2, 0, 0, 2, 2]) == [[-2, 0, 2]]
```

**Trace** `[-1, 0, 1, 2, -1, -4]`. Sorted: `[-4, -1, -1, 0, 1, 2]`.

| i | nums[i] | left | right | sum | action | recorded |
|---|---|---|---|---|---|---|
| 0 | -4 | 1 | 5 | -4-1+2 = -3 | too small → left | |
| 0 | -4 | 2 | 5 | -4-1+2 = -3 | too small → left | |
| 0 | -4 | 3 | 5 | -4+0+2 = -2 | too small → left | |
| 0 | -4 | 4 | 5 | -4+1+2 = -1 | too small → left; left meets right | |
| 1 | -1 | 2 | 5 | -1-1+2 = 0 | **record**, left → 3, right → 4 | `[-1,-1,2]` |
| 1 | -1 | 3 | 4 | -1+0+1 = 0 | **record**, left → 4, right → 3 | `[-1,0,1]` |
| 2 | -1 | | | | same as `nums[1]`: skip | |
| 3 | 0 | 4 | 5 | 0+1+2 = 3 | too big → right; pointers meet | |

**What happens without the skip rules?** On `[-1, -1, 0, 1]`, `i = 0` finds `[-1, 0, 1]`. Then `i = 1` (also `-1`) finds `[-1, 0, 1]` again. The output would contain the same triplet twice.

**The reduction method, in general.** *Fix some of the choices, so that what is left is a smaller problem you already know how to solve.* `k`-Sum works the same way: fix `k - 2` numbers and run two pointers on the rest.

---

### Part C: Practice

#### 4.12 Worked problems, with the thinking written out

For each problem: **restate**, **work an example by hand**, **write the brute force**, **find what it wastes**, **choose the family and the move rule**, **code**, **trace**, **edge cases**.

##### Problem 1: Valid Palindrome

**Restate.** Ignore case and anything that is not a letter or digit. Is what remains the same when read forwards and backwards?

**By hand.** `"A man, a plan, a canal: Panama"` → `amanaplanacanalpanama`. Read from both ends: a-a, m-m, a-a ... all match. Yes.

**Brute force.** Build a cleaned copy, reverse it, compare. `O(n)` time but `O(n)` extra memory.

**What it wastes.** The copies. A palindrome is symmetric, so you only need to compare **the two ends, then move inward**.

**Family and move rule.** Family A (symmetric structure instead of sorting). Measure: do the two characters match? If they match, both ends are fine, so move **both**. If either end is not a letter or digit, skip *just that pointer*. If they differ, stop with `False`.

```python
def is_palindrome(s):
    left, right = 0, len(s) - 1
    while left < right:
        while left < right and not s[left].isalnum():
            left += 1                                  # skip junk on the left
        while left < right and not s[right].isalnum():
            right -= 1                                 # skip junk on the right
        if s[left].lower() != s[right].lower():
            return False
        left += 1
        right -= 1
    return True

assert is_palindrome("A man, a plan, a canal: Panama") is True
assert is_palindrome("race a car") is False
assert is_palindrome("") is True
assert is_palindrome(".,") is True
```

**Edge cases.** Empty string (loop never runs, `True`). A string with no letters (`".,"`): both inner loops run until the pointers meet, `True`. The inner `left < right` checks stop the skip loops from running past each other.

**Cost.** `O(n)` time, `O(1)` space.

##### Problem 2: Trapping Rain Water

**Restate.** `heights[i]` is the height of a bar. After rain, how much water is trapped between the bars?

**By hand.** `[3, 0, 2, 0, 4]`. Water above a bar is held up by the tallest bar to its left and the tallest bar to its right. The water level is the **lower** of those two walls. Water above bar `i` is `min(tallest_left, tallest_right) - heights[i]`.

| bar | height | tallest left | tallest right | level | water |
|---|---|---|---|---|---|
| 0 | 3 | 3 | 4 | 3 | 0 |
| 1 | 0 | 3 | 4 | 3 | 3 |
| 2 | 2 | 3 | 4 | 3 | 1 |
| 3 | 0 | 3 | 4 | 3 | 3 |
| 4 | 4 | 4 | 4 | 4 | 0 |

Total: `7`.

**Brute force.** For each bar, scan left and right for the tallest: `O(n²)`.

**What it wastes.** It rescans the same stretch for every bar. We want to know the two tallest walls *without rescanning*.

**Move rule: derive it.** Keep `left_max` (tallest seen so far from the left, including the bar at `left`) and `right_max` (the same from the right). Think about the bar *next to* the lower of the two walls.

- Suppose `left_max < right_max`. The tallest wall anywhere to the right of `left` is **at least `right_max`**, which is taller than `left_max`. So for the bar at `left + 1`, the lower wall is surely on the **left side**, and the water level is exactly `left_max`. We do not need to know the right side any better. So move `left` and add `left_max - height[left]`.
- Otherwise do the mirror move from the right.

Justification: *the smaller wall decides the water level, and we can see that wall exactly.* That is why we always advance the pointer on the **smaller** side.

```python
def trap(height):
    if not height:
        return 0
    left, right = 0, len(height) - 1
    left_max, right_max = height[left], height[right]
    water = 0
    while left < right:
        if left_max < right_max:
            left += 1
            left_max = max(left_max, height[left])
            water += left_max - height[left]          # the left wall is the lower one
        else:
            right -= 1
            right_max = max(right_max, height[right])
            water += right_max - height[right]        # the right wall is the lower one
    return water

assert trap([0, 1, 0, 2, 1, 0, 1, 3, 2, 1, 2, 1]) == 6
assert trap([4, 2, 0, 3, 2, 5]) == 9
assert trap([3, 0, 2, 0, 4]) == 7
assert trap([]) == 0
assert trap([5]) == 0
```

**Trace** `[3, 0, 2, 0, 4]`:

| left | right | left_max | right_max | smaller | move | water added | total |
|---|---|---|---|---|---|---|---|
| 0 | 4 | 3 | 4 | left | left → 1 | `3 - 0 = 3` | 3 |
| 1 | 4 | 3 | 4 | left | left → 2 | `3 - 2 = 1` | 4 |
| 2 | 4 | 3 | 4 | left | left → 3 | `3 - 0 = 3` | 7 |
| 3 | 4 | 3 | 4 | left | left → 4 | `4 - 4 = 0` (left_max becomes 4) | 7 |

The pointers meet. Answer `7`. It matches the hand table.

**Cost.** `O(n)` time, `O(1)` space.

##### Problem 3: 3Sum Closest

**Restate.** Return the sum of three numbers that is **closest** to `target`.

**Think.** Same shape as 3Sum, but instead of testing `== 0`, track how close each sum is. Fix `nums[i]`, run the pair-sum pointers: if the sum is below the target, move `left` (to raise it), otherwise move `right`.

```python
def three_sum_closest(nums, target):
    nums = sorted(nums)
    best = nums[0] + nums[1] + nums[2]
    for i in range(len(nums) - 2):
        left, right = i + 1, len(nums) - 1
        while left < right:
            s = nums[i] + nums[left] + nums[right]
            if abs(s - target) < abs(best - target):
                best = s
            if s < target:
                left += 1
            elif s > target:
                right -= 1
            else:
                return s                             # exact match: nothing can be closer
    return best

assert three_sum_closest([-1, 2, 1, -4], 1) == 2
assert three_sum_closest([0, 0, 0], 1) == 0
```

**Notice:** the same move rule as pair sum, because the measure (a sum) behaves the same way. Only what you *record* changed.

#### 4.13 Variations: what changes in a new problem

| Variation | What changes | What stays |
|---|---|---|
| Return **indices** | sort `(value, index)` pairs, or use a hash map | the pointer logic |
| Count **all** pairs with sum `< target` | when `s < target`, every pair `(left, left+1..right)` counts: add `right - left` | the move rule |
| **Closest** to target | record the best difference | the move rule |
| `k`-Sum | fix `k - 2` values, then run the pair logic | pair logic |
| Remove duplicates **allowing two** | compare with the item two behind the writer | read/write idea |
| Palindrome with **one deletion** | at the first mismatch, try skipping the left char, then the right char | the inward walk |
| Merge **k** lists | use a heap instead of one pointer per list | the "advance the smaller" idea (Book 4) |

**Count pairs example** (Variation 2): how many pairs have a sum **less than** `target`?

```python
def count_pairs_less_than(nums, target):
    nums = sorted(nums)
    left, right = 0, len(nums) - 1
    count = 0
    while left < right:
        if nums[left] + nums[right] < target:
            count += right - left                # nums[left] pairs with every item in (left, right]
            left += 1
        else:
            right -= 1
    return count

assert count_pairs_less_than([-1, 1, 2, 3, 1], 2) == 3
assert count_pairs_less_than([3, 5], 4) == 0
```

If `nums[left] + nums[right] < target`, then `nums[left]` also works with every value *between* `left` and `right` (they are no larger than `nums[right]`). That counts `right - left` pairs at once, then `left` moves on.

#### 4.14 Mistakes, with inputs that expose them

| Mistake | Failing input | What goes wrong |
|---|---|---|
| Using it on **unsorted** data | `[3, 2, 4]`, target `6` | returns "none" though `2 + 4 = 6` (see 4.8) |
| `left <= right` in a pair problem | `[3]`, target `6` | the single item pairs with itself and returns `[1, 1]` |
| Moving the **wrong** pointer when the sum is too small | `[1, 2, 3, 4]`, target `6`: the first pair `1 + 4 = 5` is too small. Moving `right` (to `3`) makes the sum smaller still, and the walk never reaches `2 + 4` | the justification "this value is useless" is false for `4` |
| No skip rule in 3Sum | `[-1, -1, 0, 1]` | the triplet `[-1, 0, 1]` is reported twice |
| Not guarding the inner skip loops in palindrome | `".,"` | an inner loop runs past the other pointer: `IndexError` |
| Forgetting 1-based output | `[2, 7, 11, 15]`, target `9` | returns `[0, 1]` when `[1, 2]` was asked |

**Debugging recipe.** Write the failing input. Make a trace table with columns `left`, `right`, the measure, and the move. The first row where your move does not match your justification sentence is the bug.

#### 4.15 Logic-building drills

**D1. Predict.** What does `two_sum_sorted([1, 2, 3, 4, 6], 6)` return? Trace it.
**D2. Spot the bug.** What is wrong with this code?

```python
def bad(nums, target):
    left, right = 0, len(nums) - 1
    while left < right:
        s = nums[left] + nums[right]
        if s == target:
            return [left, right]
        if s < target:
            right -= 1
        else:
            left += 1
    return []
```

**D3. Derive the move rule.** You are asked: in a sorted list, find the pair with the **largest sum that is `<= target`**. Which pointer moves when the sum is too big? When it is `<= target`? (Write the one-sentence justification.)
**D4. Rearrange** to make `reverse(a)` (in place):

```text
A.         a[left], a[right] = a[right], a[left]
B.     left, right = 0, len(a) - 1
C.         right -= 1
D. def reverse(a):
E.     while left < right:
F.         left += 1
G.     a.sort()      # distractor
```

*Answers.* D1: `(0,4)`: `1 + 6 = 7 > 6` → right ← 3; `(0,3)`: `1 + 4 = 5 < 6` → left → 1; `(1,3)`: `2 + 4 = 6` found → `[2, 4]` (1-based). D2: the moves are swapped. When the sum is too small, moving `right` down makes it even smaller. The code walks away from the answer. D3: too big → move `right` down (that value is too large for every partner). If `<= target`, record it as a candidate, then move `left` up to try for a bigger sum, because a smaller `left` can only make the sum smaller. D4: D, B, E, A, F, C.

#### 4.16 Exercises with answers

**Easy.** (1) *Reverse String* in place. (2) *Squares of a Sorted Array* in `O(n)`.
**Medium.** (3) *Container With Most Water* (done above: re-do it from memory). (4) *Remove Duplicates from a Sorted Array* (Chapter 1) using the read/write family.
**Hard.** (5) *4Sum.* (6) *Boats to Save People:* each boat holds at most two people and a weight limit. Minimize boats.

```python
# 2
def sorted_squares(nums):
    n = len(nums)
    out = [0] * n
    left, right = 0, n - 1
    for write in range(n - 1, -1, -1):             # fill from the largest square
        if abs(nums[left]) > abs(nums[right]):
            out[write] = nums[left] ** 2
            left += 1
        else:
            out[write] = nums[right] ** 2
            right -= 1
    return out

assert sorted_squares([-4, -1, 0, 3, 10]) == [0, 1, 9, 16, 100]
assert sorted_squares([-7, -3, 2, 3, 11]) == [4, 9, 9, 49, 121]

# 5
def four_sum(nums, target):
    nums = sorted(nums)
    n = len(nums)
    out = []
    for i in range(n - 3):
        if i > 0 and nums[i] == nums[i - 1]:
            continue
        for j in range(i + 1, n - 2):
            if j > i + 1 and nums[j] == nums[j - 1]:
                continue
            left, right = j + 1, n - 1
            while left < right:
                s = nums[i] + nums[j] + nums[left] + nums[right]
                if s < target:
                    left += 1
                elif s > target:
                    right -= 1
                else:
                    out.append([nums[i], nums[j], nums[left], nums[right]])
                    left += 1
                    right -= 1
                    while left < right and nums[left] == nums[left - 1]:
                        left += 1
    return out

assert four_sum([1, 0, -1, 0, -2, 2], 0) == [[-2, -1, 1, 2], [-2, 0, 0, 2], [-1, 0, 0, 1]]

# 6
def num_boats(people, limit):
    people = sorted(people)
    left, right = 0, len(people) - 1
    boats = 0
    while left <= right:
        if people[left] + people[right] <= limit:
            left += 1                              # the lightest fits with the heaviest
        right -= 1                                 # the heaviest always leaves in a boat
        boats += 1
    return boats

assert num_boats([1, 2], 3) == 1
assert num_boats([3, 2, 2, 1], 3) == 3
assert num_boats([3, 5, 3, 4], 5) == 4
```

(6) Why this is safe: the heaviest person must take a boat. Pairing them with the **lightest** person is the best chance of fitting two. If even the lightest cannot join, the heaviest goes alone.

#### 4.17 Interview questions

**Q: When do two pointers apply?** When the answer is made of two positions, the data has an order or symmetry, and one comparison tells you which end is useless.

**Q: Prove your solution is correct.** State the invariant: "any valid answer lies inside `[left, right]`." Show that each move only discards a position that cannot be part of an answer.

**Q: Why `O(n)` and not `O(n²)`?** Each step moves a pointer toward the other and neither moves back, so at most `n - 1` steps.

**Q: Two pointers or a hash map for Two Sum?** The hash map works unsorted in `O(n)` time and `O(n)` space. Two pointers need sorted data, `O(1)` extra space, and `O(n log n)` if you must sort first. If you need original indices on unsorted data, prefer the hash map.

**Q: How would you handle duplicates?** Skip equal neighbors after recording an answer or when choosing the fixed element.

#### 4.18 Pattern card and problem list

| Part | Content |
|---|---|
| **Signal** | sorted/symmetric data; pair, ends, boundary; in place; merge two sorted |
| **Idea** | each comparison proves one end can never help, so discard it |
| **Template** | `left, right = 0, n - 1; while left < right: measure; compare; move one pointer` |
| **Invariant** | any valid answer lies in `[left, right]` |
| **Traps** | unsorted input, `<` vs `<=`, wrong pointer, missing duplicate skips |

| Problem | Difficulty | Hint 1 | Hint 2 | Hint 3 |
|---|---|---|---|---|
| Valid Palindrome II | easy | At the first mismatch there are two cases | Skip left or skip right | Check the remaining middle |
| Boats to Save People | medium | Sort | Pair heaviest with lightest | Heaviest always leaves |
| 4Sum | medium | Fix two | Pair pointers on the rest | Skip duplicates at both levels |
| Sort Colors | medium | Three regions | Chapter 6 of Book 1 | Dutch flag |
| Trapping Rain Water | hard | Smaller wall decides | `left_max`, `right_max` | Advance the smaller side |
| Max Number of K-Sum Pairs | medium | Sort | Pair pointers | Count and move both |

#### 4.19 Recall quiz (close the book)

1. In one sentence, what does each comparison in Two Sum II tell you?
2. State the three questions that tell you two pointers applies.
3. Why does two pointers fail on an unsorted list? Give a failing input.
4. How do you derive the move rule for Container With Most Water?
5. How does 3Sum reduce to Two Sum II, and why is sorting needed?
6. Which family (A, B or C) is: merging two sorted lists? removing duplicates in place? checking a palindrome?

#### 4.20 Recap

- **Two pointers:** two positions, moved by a rule so each move **discards candidates for good**. `O(n)` instead of `O(n²)`.
- **Parts:** start, measure, move rule, stop, result. **Derive** the move rule from the measure; write the one-sentence justification.
- **Applies when:** two-position answer, an order or symmetry, a monotone measure. **Not** for unsorted data, windows with a validity rule, or negatives in range sums.
- **Families:** A opposite ends, B read/write, C two sequences.
- **Reduction:** fix some choices to turn a harder problem into pair sum (3Sum, 4Sum).
- Test with a trace table. Check duplicates, empty input, and one item.

---

## Chapter 5: Sliding window

**How to read this chapter.** **Part A** builds the tool from nothing and proves it works. **Part B** teaches you to *design* a window for a new problem: when it applies, when it does not, and how to choose its state and its rule. **Part C** is practice with the thinking written out. The single most important idea is in Section 5.3, Step 4 (the "staircase"). Do not move on until you can explain it in your own words.

---

### Part A: Understand the tool

#### 5.1 What problem does this solve?

A huge number of problems ask about a **contiguous** part of a list or string: a *subarray* or a *substring*. "The longest substring with no repeated letter." "The smallest stretch of days whose sales reach a goal." "The best 7-day average."

A list of `n` items has `n(n + 1) / 2` contiguous parts. For `n = 100,000`, that is about 5 billion. The brute force checks them all, and for each one often re-adds or re-counts its items from scratch.

**A sliding window looks at only about `2n` of those parts and still finds the answer.** It does this by keeping one range `[left, right]` and a small summary of what is inside it, and by moving the two ends forward only. When the window moves by one place, it does not recompute anything: it **adds** the item that enters and **removes** the item that leaves.

In one sentence: *keep a range and a running summary of it; grow the range on the right, shrink it on the left, and never move either end backward.*

#### 5.2 Try it first

Two warm-ups. Fifteen minutes total, with a pencil.

> **Warm-up A.** Daily sales: `[2, 1, 5, 1, 3, 2]`. What is the best total over any **3 consecutive** days?
>
> **Warm-up B: Longest Substring Without Repeating Characters.** In `"abcabcbb"`, what is the length of the longest stretch with no letter used twice?

For A, count how many additions you did. For B, write every substring that starts at index 0 and stop when it gets a repeat; then do the same from index 1. Do you notice anything about where the "stops" happen?

#### 5.3 Building the idea from nothing

##### Step 1: The fixed window, and the waste in the brute force

Warm-up A by brute force: add every group of 3.

```text
days:     2   1   5   1   3   2
window 1: 2 + 1 + 5            = 8
window 2:     1 + 5 + 1        = 7
window 3:         5 + 1 + 3    = 9
window 4:             1 + 3 + 2 = 6
```

That is 4 windows × 3 additions = 12 additions. Look at windows 1 and 2. They share `1 + 5`. We added those two numbers twice. With a window of size 1,000 we would re-add 999 numbers every time.

**◆ Cover the next paragraph. How do you get window 2's total from window 1's total in one step?**

Window 2 = window 1 − the day that **left** (2) + the day that **entered** (1). So `8 − 2 + 1 = 7`. Each new window costs **one subtraction and one addition**, however wide it is.

```text
total = 8
slide: drop 2, add 1  → 7
slide: drop 1, add 3  → 9
slide: drop 5, add 2  → 6
best = 9
```

That is the fixed window. The deeper idea, which the rest of the chapter builds on, is: **neighboring windows overlap, so update the summary instead of rebuilding it.**

##### Step 2: The variable window: list every candidate

Warm-up B is harder because the window has no fixed size. Let us look at every substring of `"abcabcbb"` and mark which ones have no repeat (✓) and which do (✗). Row = start, column = end.

```text
end →      0   1   2   3   4   5   6   7
          (a) (b) (c) (a) (b) (c) (b) (b)
start 0    ✓   ✓   ✓   ✗   ✗   ✗   ✗   ✗
start 1        ✓   ✓   ✓   ✗   ✗   ✗   ✗
start 2            ✓   ✓   ✓   ✗   ✗   ✗
start 3                ✓   ✓   ✓   ✗   ✗
start 4                    ✓   ✓   ✗   ✗
start 5                        ✓   ✓   ✗
start 6                            ✓   ✗
start 7                                ✓
```

The longest ✓ has length 3 (`"abc"`, `"bca"`, `"cab"`). The brute force fills in all 36 cells.

##### Step 3: Two facts about the table

**◆ Cover this step. Look at any single row. Once a ✗ appears, what follows it in that row? Look at any column. If a cell is ✓, what about the cells below it?**

- **Fact 1 (growing breaks things for good).** In each row, once you hit ✗, every cell to the right is also ✗. *If a substring contains a repeat, any longer substring that contains it also contains that repeat.*
- **Fact 2 (shrinking repairs things for good).** In each column, once you hit ✓, every cell below is also ✓. *If a substring has no repeat, removing letters from its start cannot create one.*

These two facts are the **monotonicity** that makes a sliding window possible. Remember them. In every new problem, you will check them.

##### Step 4: The staircase

Because of the two facts, the ✓ cells form a **staircase**: for each end column, the ✓ cells are a block at the bottom, starting at some row. Call that row `left(end)`: the *smallest start that still makes the window valid*.

```text
end:        0   1   2   3   4   5   6   7
left(end):  0   0   0   1   2   3   5   7
```

**◆ Cover the next sentence. As `end` grows, can `left(end)` ever go down?**

No. `left(end)` never decreases. If start `s` was already too early for `end` (✗), it is still too early for `end + 1`, by Fact 1. So the boundary of the staircase only moves **right** and **down**.

So we do not need the whole table. We need to walk along the edge of the staircase:

- Move `end` (call it `right`) one step to the right.
- If the window `[left, right]` is now invalid, move `left` forward until it is valid again.
- Record `right − left + 1`.

Both pointers only move forward. Each moves at most `n` times. **About `2n` steps instead of `n²` cells.**

##### Step 5: Do it on the example

To test "is the window valid?" quickly, keep the **set of letters inside the window**. Adding a letter: add it to the set. Removing the leftmost letter: remove it from the set.

| right | letter | repeat? | shrink steps | window after | length | best |
|---|---|---|---|---|---|---|
| 0 | a | no | none | `a` | 1 | 1 |
| 1 | b | no | none | `ab` | 2 | 2 |
| 2 | c | no | none | `abc` | 3 | 3 |
| 3 | a | yes | drop `a` (left 1) | `bca` | 3 | 3 |
| 4 | b | yes | drop `b` (left 2) | `cab` | 3 | 3 |
| 5 | c | yes | drop `c` (left 3) | `abc` | 3 | 3 |
| 6 | b | yes | drop `a`, drop `b` (left 5) | `cb` | 2 | 3 |
| 7 | b | yes | drop `c`, drop `b` (left 7) | `b` | 1 | 3 |

Check the `left` column against the staircase in Step 4: `0 0 0 1 2 3 5 7`. They match. The answer is `3`.

Look at rows 6 and 7: **one new letter needed two removals**. That is why the shrink step is a loop (`while`), not a single `if`.

> **The idea in plain words.** A window is a caterpillar on the list. Its head (`right`) eats one item at a time. When its body breaks the rule, its tail (`left`) pulls in until the body is fine again. The caterpillar never walks backward.

#### 5.4 The tool: its parts and the recipe

Every sliding window has six parts. **Write them down before coding.**

| Part | Question it answers | In "longest substring without repeats" |
|---|---|---|
| **Window** | which range is it? | `s[left..right]` |
| **State** | what summary of the window do I keep? | the set of letters inside |
| **Add** | how does the state change when `s[right]` enters? | `seen.add(s[right])` |
| **Remove** | how does it change when `s[left]` leaves? | `seen.remove(s[left])` |
| **Rule** | when is the window valid? | the new letter is not already inside |
| **Record** | what do I save, and when? | the length, after the window is valid |

**The four recipes.**

```python
# fragment: FIXED size k
state = summary of nums[0:k]
best = value(state)
for right in range(k, n):
    add(nums[right]); remove(nums[right - k])
    best = better(best, value(state))

# fragment: VARIABLE, MAXIMIZE (longest valid window)
left = 0
for right in range(n):
    add(nums[right])
    while not valid():               # shrink until valid again
        remove(nums[left]); left += 1
    best = max(best, right - left + 1)   # record AFTER the loop: the window is valid

# fragment: VARIABLE, MINIMIZE (shortest valid window)
left = 0
for right in range(n):
    add(nums[right])
    while valid():                   # it is valid: record, then try to make it shorter
        best = min(best, right - left + 1)   # record INSIDE the loop
        remove(nums[left]); left += 1

# fragment: COUNT valid windows ("at most" rules)
left = 0
for right in range(n):
    add(nums[right])
    while not valid():
        remove(nums[left]); left += 1
    count += right - left + 1        # every start in [left, right] gives a valid window ending at right
```

The two simplest complete examples:

```python
def max_sum_k(nums, k):
    window = sum(nums[:k])
    best = window
    for right in range(k, len(nums)):
        window += nums[right] - nums[right - k]      # add the entering item, drop the leaving one
        best = max(best, window)
    return best

assert max_sum_k([2, 1, 5, 1, 3, 2], 3) == 9
assert max_sum_k([5], 1) == 5
assert max_sum_k([-1, -2, -3], 2) == -3

def longest_unique(s):
    seen = set()
    left = best = 0
    for right, ch in enumerate(s):
        while ch in seen:                            # the new letter would repeat: shrink
            seen.remove(s[left])
            left += 1
        seen.add(ch)
        best = max(best, right - left + 1)
    return best

assert longest_unique("abcabcbb") == 3
assert longest_unique("bbbbb") == 1
assert longest_unique("pwwkew") == 3
assert longest_unique("") == 0
```

In `longest_unique`, notice a small reordering: we test the rule *before* adding (`while ch in seen`) so that the set never holds two copies of a letter. That is the same recipe, with the "add" moved after the shrink.

#### 5.5 Why it is correct

**Claim (maximize).** After processing each `right`, the window `[left, right]` is the **longest valid window that ends at `right`**. So the best of those lengths is the answer.

**Needed:** the two facts from Step 3, stated in general:
- *Shrinking keeps validity:* if `[l, r]` is valid, so is `[l + 1, r]`.
- *Growing keeps invalidity:* if `[l, r]` is invalid, so is `[l, r + 1]`.

**Proof sketch.** Suppose that after step `r − 1`, `left` was the smallest valid start for `r − 1`. For end `r`, could a start *smaller* than `left` be valid? Such a start was invalid for `r − 1` (because `left` was the smallest valid one), and growing keeps invalidity, so it is invalid for `r` too. So the smallest valid start for `r` is **at least** `left`. The `while` loop moves `left` forward exactly until the window becomes valid, and by "shrinking keeps validity" it stops at the smallest valid start. ∎

**What to check for a new problem:** write the two facts for your rule. If either is false, a sliding window will give wrong answers (Section 5.8 shows an example).

#### 5.6 What it costs

- `right` moves `n` times. `left` only moves forward and never passes `right`, so it moves at most `n` times **in total**, across the whole run (not per step).
- Each move does `O(1)` work if `add` and `remove` are `O(1)`.
- **Time `O(n)`.** **Space** = the size of the state: `O(1)` for a sum, up to `O(alphabet)` or `O(k)` for a set or counter.

A loop inside a loop is usually `O(n²)`. Here it is `O(n)` because the inner loop's work is **shared across the whole run** (amortized, Book 1 Chapter 8). Say this in interviews.

---

### Part B: Use the tool

#### 5.7 When to use it: three questions

1. **Is the answer a contiguous range?** Words: *subarray, substring, consecutive, window, stretch, run, in a row*. (If the problem says *subsequence*, the items need not be adjacent: a window does **not** apply.)
2. **Can the summary be updated in `O(1)` when one item enters or leaves?** A sum, a count, a set, a counter: yes. "The maximum inside the window": not with a plain variable (when the max leaves, what is the new max?). That needs a monotonic deque (Book 3).
3. **Is the rule monotone?** Check the two facts: shrinking keeps validity, growing keeps invalidity (or the reverse, for minimize problems: growing keeps validity).

#### 5.8 When NOT to use it (and what to use instead)

| Situation | Why it fails | Use instead |
|---|---|---|
| Sum condition with **negative numbers** | adding a negative lowers the sum, so "growing keeps invalidity" is false | prefix sums + hash map (Chapter 6), or a monotonic deque |
| "Exactly `K`" of something | exactly-`K` is not monotone (growing can go from too few to exactly to too many) | `atMost(K) − atMost(K − 1)` (Section 5.11) |
| Not contiguous (**subsequence**) | there is no range | counting, DP (Book 6) |
| The state needs the **max/min** of the window | removing the max cannot be undone in `O(1)` | monotonic deque (Book 3) |
| Pairs from both ends of a **sorted** list | the ends move by a sum comparison, not by a validity rule | two pointers (Chapter 4) |

**A test that breaks it.** Shortest subarray with sum at least `S = 4` in `[3, −5, 4]`. The true answer is `1` (the subarray `[4]`). The minimize window adds `3` (sum 3), adds `−5` (sum −2), adds `4` (sum 2). The window `[3, −5, 4]` never reaches 4, so it never shrinks, and the code returns "none". It missed `[4]` because the `−5` made "growing makes the sum bigger" false.

```python
def min_len_window(nums, s):
    left = total = 0
    best = len(nums) + 1
    for right, x in enumerate(nums):
        total += x
        while total >= s:
            best = min(best, right - left + 1)
            total -= nums[left]
            left += 1
    return 0 if best == len(nums) + 1 else best

assert min_len_window([2, 3, 1, 2, 4, 3], 7) == 2      # positives: correct
assert min_len_window([3, -5, 4], 4) == 0              # WRONG: the true answer is 1
```

The second assert passes, which is exactly the problem: the code confidently returns a wrong answer. **Always check monotonicity first.**

#### 5.9 How to design the state and the rule (the key skill)

This is the part to practice. Given a new problem, ask:

> **"What must I know about the window to decide whether it obeys the rule? Can I keep that up to date when one item enters or leaves?"**

Work it out for several rules:

| The rule in the problem | What you need to know | State | Valid when |
|---|---|---|---|
| no repeated letters | which letters are inside | `set` (or `dict` of last index) | the new letter is not inside |
| at most `k` distinct values | how many distinct values | `dict` of counts (delete zeros!) | `len(counts) <= k` |
| at most `k` zeros | how many zeros | one integer | `zeros <= k` |
| sum at least `S` (positives) | the sum | one integer | `total >= S` |
| product less than `k` (positives) | the product | one integer | `prod < k` |
| contains every letter of `t` | how many required letters are still missing | `Counter` of needs + `missing` | `missing == 0` |
| a permutation of `p` | the exact counts | `Counter` | `window == need` |
| can become all one letter with `k` changes | the length and the most common letter's count | `dict` of counts | `length − max_count <= k` |

**Worked derivation: "Longest Repeating Character Replacement."** You may change at most `k` letters. What is the longest substring you can turn into one repeated letter?

1. *What do I need to know about a window?* If I keep the **most common** letter and change the others, I change `length − max_count` letters. So I need the length and the count of the most common letter.
2. *Rule:* valid when `length − max_count <= k`.
3. *Monotone?* Removing a letter lowers the length by 1 and lowers `max_count` by at most 1, so `length − max_count` never increases when you shrink. ✓ Adding a letter raises the length by 1 and `max_count` by at most 1, so it never decreases when you grow. ✓
4. *Updatable?* Counts: yes. `max_count`: recompute `max(counts.values())`, which costs `O(26)` for capital letters. Fine.

```python
def character_replacement(s, k):
    counts = {}
    left = best = 0
    for right, ch in enumerate(s):
        counts[ch] = counts.get(ch, 0) + 1
        while (right - left + 1) - max(counts.values()) > k:      # too many changes needed
            counts[s[left]] -= 1
            left += 1
        best = max(best, right - left + 1)
    return best

assert character_replacement("ABAB", 2) == 4
assert character_replacement("AABABBA", 1) == 4
assert character_replacement("A", 0) == 1
```

#### 5.10 The four families: how to set each one up

| Family | Words in the problem | Shrink when | Record where | Example |
|---|---|---|---|---|
| **Fixed size `k`** | "of size `k`", "every `k` consecutive" | every step, by exactly one | after each slide | max sum of `k` days; anagrams of `p` |
| **Maximize** | "longest", "maximum length", "at most" | while **invalid** | after the loop | longest without repeats; at most `k` distinct |
| **Minimize** | "shortest", "minimum length", "at least", "contains all" | while **valid** | inside the loop | smallest sum `>= S`; minimum window substring |
| **Count** | "number of subarrays with at most / less than" | while invalid | add `right − left + 1` | product `< k`; at most `k` distinct |

**Which family? Use this flow:**

```text
Is the size fixed?                                          → Fixed
Do they want the LONGEST window obeying an "at most" rule?  → Maximize
Do they want the SHORTEST window reaching an "at least" goal? → Minimize
Do they want HOW MANY windows?                              → Count (and maybe atMost − atMost)
```

#### 5.11 Reductions: turning a non-window problem into a window problem

**Exactly `K` = at most `K` minus at most `K − 1`.** "Number of subarrays with exactly `K` distinct values" is not monotone. But "at most `K`" is. Every subarray with exactly `K` distinct values is counted in `atMost(K)` and not in `atMost(K − 1)`:

```python
from collections import defaultdict

def at_most_distinct(nums, k):
    if k < 0:
        return 0
    counts = defaultdict(int)
    left = total = 0
    for right, x in enumerate(nums):
        counts[x] += 1
        while len(counts) > k:
            counts[nums[left]] -= 1
            if counts[nums[left]] == 0:
                del counts[nums[left]]          # keep len(counts) == number of distinct values
            left += 1
        total += right - left + 1               # all windows ending at right with start in [left, right]
    return total

def exactly_distinct(nums, k):
    return at_most_distinct(nums, k) - at_most_distinct(nums, k - 1)

assert exactly_distinct([1, 2, 1, 2, 3], 2) == 7
assert exactly_distinct([1, 2, 1, 3, 4], 3) == 3
```

**"Take from the ends" = "keep the middle".** If a problem lets you take items from either end, what you leave is one contiguous window. Optimize the window instead (Chapter 10, Extras 2 and 4).

**Circular lists.** Walk the list twice (indices `0 .. 2n − 1`, using `i % n`), keeping the window at most `n` long.

---

### Part C: Practice

#### 5.12 Worked problems, with the thinking written out

##### Problem 1: Longest Substring Without Repeating Characters (the faster version)

We solved it in 5.4 by removing letters one by one. **Ask:** when the new letter `ch` is already inside, where must `left` end up? Just after the **previous copy** of `ch`. So instead of removing one letter at a time, **jump**. Keep the last index of each letter.

```python
def longest_unique_jump(s):
    last = {}                                  # letter -> most recent index
    left = best = 0
    for right, ch in enumerate(s):
        if ch in last and last[ch] >= left:    # the previous copy is inside the window
            left = last[ch] + 1                # jump just past it
        last[ch] = right
        best = max(best, right - left + 1)
    return best

assert longest_unique_jump("abcabcbb") == 3
assert longest_unique_jump("abba") == 2
assert longest_unique_jump("") == 0
```

**Why the check `last[ch] >= left`?** Try `"abba"` without it. At the final `a`, `last["a"] = 0`, but `left` is already `2`. Jumping to `0 + 1 = 1` would move `left` **backward**, which breaks the staircase rule. The check says: only jump if the old copy is still inside the window.

##### Problem 2: Minimum Window Substring

**Restate.** Find the shortest substring of `s` that contains every character of `t`, counting repeats.

**Family.** "Shortest", "contains all" → minimize. Shrink while valid, record inside.

**State design (5.9).** We need to know whether the window still lacks anything. Keep `need[c]` = how many more copies of `c` the window still needs (it can go **negative**, meaning spare copies). Keep `missing` = the number of required characters not yet covered. The window is valid when `missing == 0`.

- **Add** `c`: if `need[c] > 0`, this copy was required, so `missing −= 1`. Then `need[c] −= 1`.
- **Remove** `c`: `need[c] += 1`. If `need[c] > 0` now, we just lost a required copy, so `missing += 1`.

```python
from collections import Counter

def min_window(s, t):
    if not t or len(t) > len(s):
        return ""
    need = Counter(t)
    missing = len(t)
    left = 0
    best_len, best_start = len(s) + 1, 0
    for right, ch in enumerate(s):
        if need[ch] > 0:
            missing -= 1
        need[ch] -= 1
        while missing == 0:                          # valid: record, then shrink
            if right - left + 1 < best_len:
                best_len, best_start = right - left + 1, left
            out_ch = s[left]
            need[out_ch] += 1
            if need[out_ch] > 0:
                missing += 1
            left += 1
    return "" if best_len > len(s) else s[best_start:best_start + best_len]

assert min_window("ADOBECODEBANC", "ABC") == "BANC"
assert min_window("BAAC", "AC") == "AC"
assert min_window("a", "aa") == ""
assert min_window("a", "a") == "a"
```

**Trace** `s = "BAAC"`, `t = "AC"`. Start: `need = {A: 1, C: 1}`, `missing = 2`.

| right | ch | need before → after | missing | while valid: record and shrink | best |
|---|---|---|---|---|---|
| 0 | B | B: 0 → −1 | 2 | not valid | none |
| 1 | A | A: 1 → 0 (required) | 1 | not valid | none |
| 2 | A | A: 0 → −1 (spare) | 1 | not valid | none |
| 3 | C | C: 1 → 0 (required) | 0 | record `BAAC` (4); drop B (B: 0, still fine); record `AAC` (3); drop A (A: 0, still fine); record `AC` (2); drop A (A: 1 > 0, so missing 1) | `AC` |

The negative count is the trick: when the extra `A` leaves, `need[A]` goes from `−1` to `0`, which is not `> 0`, so the window is still valid. Only the *last* required `A` leaving makes it invalid.

**Cost.** `O(len(s) + len(t))`.

##### Problem 3: Permutation in String (fixed window)

**Restate.** Does `s2` contain some rearrangement of `s1` as a substring?

**Think.** A rearrangement has the same length and the same letter counts. So slide a window of length `len(s1)` across `s2` and compare counts.

```python
from collections import Counter

def check_inclusion(s1, s2):
    need = Counter(s1)
    window = Counter()
    k = len(s1)
    for right, ch in enumerate(s2):
        window[ch] += 1
        if right >= k:                                # the window is one too long: drop the oldest
            old = s2[right - k]
            window[old] -= 1
            if window[old] == 0:
                del window[old]                       # so the two Counters compare equal
        if window == need:
            return True
    return False

assert check_inclusion("ab", "eidbaooo") is True
assert check_inclusion("ab", "eidboaoo") is False
assert check_inclusion("adc", "dcda") is True
```

##### Problem 4: Subarray Product Less Than K (count family)

**Restate.** All numbers are positive. Count the contiguous subarrays whose product is less than `k`.

**Think.** Positives make the product grow when the window grows: monotone. ✓ "How many" → count family. After shrinking, every subarray that ends at `right` and starts anywhere in `[left, right]` has a product no bigger than the whole window's product, so all of them are valid: add `right − left + 1`.

```python
def num_subarray_product_less_than_k(nums, k):
    if k <= 1:
        return 0                                     # every product of positive integers is >= 1
    prod, left, count = 1, 0, 0
    for right, x in enumerate(nums):
        prod *= x
        while prod >= k:
            prod //= nums[left]
            left += 1
        count += right - left + 1
    return count

assert num_subarray_product_less_than_k([10, 5, 2, 6], 100) == 8
assert num_subarray_product_less_than_k([1, 2, 3], 0) == 0
```

Trace for `[10, 5, 2, 6]`, `k = 100`:

| right | x | prod after add | shrink | left | windows added | count |
|---|---|---|---|---|---|---|
| 0 | 10 | 10 | none | 0 | `[10]` → 1 | 1 |
| 1 | 5 | 50 | none | 0 | `[5]`, `[10,5]` → 2 | 3 |
| 2 | 2 | 100 | drop 10 → 10 | 1 | `[2]`, `[5,2]` → 2 | 5 |
| 3 | 6 | 60 | none | 1 | `[6]`, `[2,6]`, `[5,2,6]` → 3 | 8 |

##### Problem 5: Max Consecutive Ones III (a budget)

**Restate.** You may flip at most `k` zeros to ones. What is the longest run of ones?

**Think.** "Flip at most `k` zeros" means "a window with at most `k` zeros inside". State: one integer, the zero count.

```python
def longest_ones(nums, k):
    left = zeros = best = 0
    for right, x in enumerate(nums):
        if x == 0:
            zeros += 1
        while zeros > k:
            if nums[left] == 0:
                zeros -= 1
            left += 1
        best = max(best, right - left + 1)
    return best

assert longest_ones([1, 1, 1, 0, 0, 0, 1, 1, 1, 1, 0], 2) == 6
assert longest_ones([0, 0, 1, 1, 0, 0, 1, 1, 1, 0, 1, 1, 0, 0, 0, 1, 1, 1, 1], 3) == 10
assert longest_ones([0, 0], 0) == 0
```

The trick is not the code, it is the **rewording**: "flip at most `k`" became "contains at most `k`". Many window problems are a budget in disguise.

#### 5.13 Variations: what changes in a new problem

| Variation | What changes | What stays |
|---|---|---|
| Longest with at most `k` distinct | the state (`Counter`), the rule (`len <= k`) | maximize recipe |
| Longest with at most 2 distinct ("fruit baskets") | `k = 2` | everything |
| Shortest with sum `>= S` | minimize; state = sum | positives required |
| Count with exactly `K` | two "at most" calls | count recipe |
| All anagrams of `p` | fixed window; record every match instead of returning | counter comparison |
| Longest after deleting one item | at most one zero; answer `length − 1` | maximize |
| Max average of size `k` | fixed sum, divide at the end | fixed recipe |
| Maximum of each window | state = monotonic deque | fixed recipe (Book 3) |

#### 5.14 Mistakes, with inputs that expose them

| Mistake | Failing input | What goes wrong |
|---|---|---|
| `if` instead of `while` to shrink | shortest sum `>= 4` in `[1, 4, 4]` | returns 2; the true answer is 1, because after adding a `4` you must shrink twice |
| Window on **negatives** | shortest sum `>= 4` in `[3, −5, 4]` | returns "none"; the answer is 1 (Section 5.8) |
| Not deleting zero counts | at most 1 distinct in `"aba"` | `len(counts)` stays 2 with a `0` entry, so the loop shrinks past `right` |
| Recording inside the loop for **maximize** | any input | you record lengths of *invalid* windows |
| Recording after the loop for **minimize** | `[2, 3, 1, 2, 4, 3]`, `S = 7` | after the loop the window is invalid, so you record the wrong lengths |
| Jumping `left` backward | `"abba"` with the last-index trick and no `>= left` check | returns 3; the answer is 2 |
| Length off by one | any | the length of `[left, right]` is `right − left + 1` |

**Debugging recipe.** Make a trace table with columns `right`, the item, the state after adding, the shrink steps, `left`, and what you recorded. Compare `left` with the staircase you get by hand. The first row that differs is the bug.

#### 5.15 Logic-building drills

**D1. Predict.** `longest_ones([1, 0, 1, 1, 0], 1)`? Trace `right`, `zeros`, `left`, `best`.

**D2. Check monotonicity.** For each rule, say whether a sliding window can work, and why: (a) "all values in the window are even"; (b) "the window's sum is exactly 10" (positives); (c) "the window has at most 3 distinct letters"; (d) "the maximum minus the minimum is at most 5".

**D3. Design the state.** "The **shortest** substring that contains every vowel (`a e i o u`) at least once." What state, what rule, which family?

**D4. Rearrange** to build the minimize recipe for "shortest subarray with sum `>= S`". One line is a distractor.

```text
A.             left += 1
B.     for right, x in enumerate(nums):
C.             best = min(best, right - left + 1)
D.         total += x
E.         while total >= s:
F.             total -= nums[left]
G.     left = total = 0; best = len(nums) + 1
H.         if total >= s:
I.     return 0 if best == len(nums) + 1 else best
J. def shortest(nums, s):
```

*Answers.*
D1. right 0: x=1, zeros 0, best 1. right 1: x=0, zeros 1, best 2. right 2: best 3. right 3: best 4. right 4: x=0, zeros 2 > 1, so drop `nums[0] = 1` (left 1); still 2 > 1, drop `nums[1] = 0` (zeros 1, left 2). Length `4 − 2 + 1 = 3`. Final best `4`.
D2. (a) Yes: shrinking keeps "all even", growing keeps "not all even". (b) Not directly: "exactly 10" is not monotone. With positive numbers, "sum at most 10" *is* monotone, so count with `atMost(10) − atMost(9)`; with negatives, use prefix sums. (c) Yes (maximize). (d) Yes, but the state needs the window's max and min, which a plain variable cannot track on removal: use two monotonic deques (Book 3).
D3. State: a counter of the vowels inside, plus how many different vowels are present. Rule: valid when all 5 are present. "Shortest ... at least once" is the **minimize** family: shrink while valid, record inside. (If they asked for the *longest* window with all vowels, the answer is the whole string whenever it contains all five, so always check which direction the rule pushes.)
D4. J, G, B, D, E, C, F, A, I. Line H is the distractor: an `if` shrinks only once.

#### 5.16 Exercises with answers

**Easy.** (1) *Maximum Average Subarray I.* (2) *Contains Nearby Duplicate* (a set holding the last `k` items).
**Medium.** (3) *Fruit Into Baskets* (at most 2 distinct). (4) *Find All Anagrams in a String.* (5) *Minimum Size Subarray Sum.*
**Hard.** (6) *Subarrays with K Different Integers* (Section 5.11). (7) *Count Number of Nice Subarrays* (exactly `k` odd numbers).

```python
from collections import Counter

# 1
def find_max_average(nums, k):
    window = sum(nums[:k])
    best = window
    for i in range(k, len(nums)):
        window += nums[i] - nums[i - k]
        best = max(best, window)
    return best / k

assert find_max_average([1, 12, -5, -6, 50, 3], 4) == 12.75

# 2
def contains_nearby_duplicate(nums, k):
    window = set()
    for i, x in enumerate(nums):
        if x in window:
            return True
        window.add(x)
        if len(window) > k:
            window.remove(nums[i - k])                 # keep only the last k items
    return False

assert contains_nearby_duplicate([1, 2, 3, 1], 3) is True
assert contains_nearby_duplicate([1, 2, 3, 1, 2, 3], 2) is False

# 3
def total_fruit(fruits):
    counts = {}
    left = best = 0
    for right, f in enumerate(fruits):
        counts[f] = counts.get(f, 0) + 1
        while len(counts) > 2:
            counts[fruits[left]] -= 1
            if counts[fruits[left]] == 0:
                del counts[fruits[left]]
            left += 1
        best = max(best, right - left + 1)
    return best

assert total_fruit([1, 2, 1]) == 3
assert total_fruit([1, 2, 3, 2, 2]) == 4

# 4
def find_anagrams(s, p):
    need, window, k, out = Counter(p), Counter(), len(p), []
    for right, ch in enumerate(s):
        window[ch] += 1
        if right >= k:
            old = s[right - k]
            window[old] -= 1
            if window[old] == 0:
                del window[old]
        if window == need:
            out.append(right - k + 1)
    return out

assert find_anagrams("cbaebabacd", "abc") == [0, 6]
assert find_anagrams("abab", "ab") == [0, 1, 2]

# 7: odd numbers count as 1, even as 0; exactly k = atMost(k) - atMost(k - 1)
def number_of_subarrays(nums, k):
    def at_most(limit):
        if limit < 0:
            return 0
        left = odd = total = 0
        for right, x in enumerate(nums):
            odd += x % 2
            while odd > limit:
                odd -= nums[left] % 2
                left += 1
            total += right - left + 1
        return total
    return at_most(k) - at_most(k - 1)

assert number_of_subarrays([1, 1, 2, 1, 1], 3) == 2
assert number_of_subarrays([2, 4, 6], 1) == 0
assert number_of_subarrays([2, 2, 2, 1, 2, 2, 1, 2, 2, 2], 2) == 16
```

(5) is `min_len_window` from Section 5.8, which is correct for positive numbers.

#### 5.17 Interview questions

**Q: How do you recognize a sliding-window problem?** Contiguous range; a summary that updates in `O(1)` per item; a rule where shrinking keeps validity and growing keeps invalidity.

**Q: Why is it `O(n)` with a nested loop?** `left` and `right` only move forward, each at most `n` times in total, so the total work is at most `2n` updates.

**Q: Where do you record the answer?** Maximize: after the shrink loop (the window is valid). Minimize: inside the shrink loop (before removing, while still valid).

**Q: When does it fail?** Negative numbers with sum rules, "exactly K" rules, non-contiguous selections, and states that need the window's max or min without a deque.

**Q: How do you count subarrays with exactly K of something?** `atMost(K) − atMost(K − 1)`.

#### 5.18 Pattern card and problem list

| Part | Content |
|---|---|
| **Signal** | contiguous; longest / shortest / count; at most / at least; size `k` |
| **Idea** | a range plus a running summary; both ends only move forward |
| **Template** | the four recipes in 5.4 |
| **Invariant** | maximize: `[left, right]` is the longest valid window ending at `right` |
| **Traps** | `if` for `while`; negatives; zero counts; record in the wrong place; `left` going back |

| Problem | Difficulty | Hint 1 | Hint 2 | Hint 3 |
|---|---|---|---|---|
| Longest Substring with At Most K Distinct | medium | Maximize | `Counter`, delete zeros | `len <= k` |
| Longest Repeating Character Replacement | medium | What do you change? | `length − max_count` | Maximize |
| Minimum Window Substring | hard | Minimize | `need` and `missing` | Negative counts mean spare |
| Permutation in String | medium | Fixed size | Compare counters | Delete zeros |
| Get Equal Substrings Within Budget | medium | Cost per position | Sum of costs `<= budget` | Maximize |
| Maximum Points from Cards | medium | Take from ends = keep middle | Fixed window of `n − k` | Minimize the kept sum |
| Sliding Window Maximum | hard | State needs the max | Monotonic deque | Book 3 |

#### 5.19 Recall quiz (close the book)

1. State the two monotonicity facts in your own words.
2. Draw the staircase for `"abba"` and write `left(end)` for each end.
3. List the six parts of a window.
4. Where do you record in maximize and in minimize, and why?
5. Give an input where a window fails because of negative numbers.
6. How do you count windows with exactly `K` distinct values?
7. What state do you keep for "contains every letter of `t`"?

#### 5.20 Recap

- **Sliding window:** a range and a running summary. **Add** the entering item, **remove** the leaving one. Both ends only move **forward**. `O(n)`.
- It works because of **monotonicity**: shrinking keeps validity, growing keeps invalidity. The valid starts form a **staircase**.
- **Design:** window, state, add, remove, rule, record. Ask: *what must I know about the window to test the rule?*
- **Families:** fixed, maximize (shrink while invalid, record after), minimize (shrink while valid, record inside), count (add `right − left + 1`).
- **Not for:** negatives in sums, "exactly", subsequences, window max without a deque. Use `atMost(K) − atMost(K − 1)` for "exactly".

---

## Chapter 6: Prefix sums and difference arrays

**How to read this chapter.** **Part A** builds prefix sums from a car's odometer and turns "subarray sum" into a problem you already know (Two Sum). **Part B** teaches the real skill: choosing **what to accumulate** (sums, counts, balances, remainders, parities) and **what to remember** about earlier prefixes. **Part C** is practice. The key moment is Section 6.3, Step 4: "a subarray is a *pair* of prefixes." Once you see that, a whole family of problems collapses into one.

---

### Part A: Understand the tool

#### 6.1 What problem does this solve?

Two kinds of questions keep coming up:

1. **Many range questions on fixed data.** "What is the total of items 3 to 9? And 0 to 4? And 12 to 15?" thousands of times. Adding each range from scratch costs up to `n` per question.
2. **Questions about subarrays whose sum (or count, or balance) hits a value**, where the numbers may be **negative**, so a sliding window does not work (Chapter 5, Section 5.8).

**Prefix sums answer any range-sum question with one subtraction**, after a single pass to build a table. Combined with a hash map, they also count or measure subarrays with a given sum in one pass, with negatives allowed.

In one sentence: *store the running total at every position; the total of any stretch is the difference of two running totals.*

#### 6.2 Try it first

Fifteen minutes, with a pencil.

> **Warm-up A.** For `nums = [3, 1, 4, 1, 5, 9]`, answer three questions: the sum of positions `0..2`, of `2..5`, and of `3..3`. Then imagine 100,000 such questions. What would you precompute so each is instant?
>
> **Warm-up B: Subarray Sum Equals K.** How many contiguous subarrays of `[1, 2, 1, 3]` sum to `3`? Now try `[1, −1, 1]` with `k = 1`. Why would a sliding window struggle with the second one?

#### 6.3 Building the idea from nothing

##### Step 1: The odometer

A car's odometer shows the total distance since the car was new. To find how far you drove between two towns, you do not re-drive the road. You subtract: *reading at the second town − reading at the first town.*

Do the same with a list. Write the running total, starting with **0 before any item**:

```text
position:          0     1     2     3     4     5
nums:              3     1     4     1     5     9
prefix:      0     3     4     8     9    14    23
             ↑ before anything
```

`prefix[k]` is the **sum of the first `k` items** (items `0 .. k−1`). It has `n + 1` entries.

##### Step 2: A range is a difference of two readings

The items `i .. j` (inclusive) lie **between** the reading taken before item `i` and the reading taken after item `j`:

```text
sum(nums[i..j]) = prefix[j + 1] − prefix[i]
```

Check Warm-up A:
- `0..2`: `prefix[3] − prefix[0] = 8 − 0 = 8` (that is `3 + 1 + 4`). ✓
- `2..5`: `prefix[6] − prefix[2] = 23 − 4 = 19` (that is `4 + 1 + 5 + 9`). ✓
- `3..3`: `prefix[4] − prefix[3] = 9 − 8 = 1`. ✓

**◆ Cover this. Why do we put a `0` at the front?** Without it, the formula for a range starting at position `0` would need a special case ("there is nothing before"). The leading `0` is the reading "before the trip began". It removes the special case.

##### Step 3: Every subarray is a pair of readings

Warm-up B by brute force: list every subarray of `[1, 2, 1, 3]` and its sum.

```text
prefix: P0=0  P1=1  P2=3  P3=4  P4=7

subarray       sum   as readings
[1]             1    P1 − P0
[1,2]           3    P2 − P0   ✓
[1,2,1]         4    P3 − P0
[1,2,1,3]       7    P4 − P0
[2]             2    P2 − P1
[2,1]           3    P3 − P1   ✓
[2,1,3]         6    P4 − P1
[1]             1    P3 − P2
[1,3]           4    P4 − P2
[3]             3    P4 − P3   ✓
```

Three subarrays sum to 3. Now read the right-hand column: **each subarray is one pair of readings `(Pi, Pj)` with `i < j`**, and its sum is `Pj − Pi`. There is exactly one subarray per pair.

##### Step 4: It is Two Sum in disguise

**◆ Cover this step. "Count subarrays with sum `k`" becomes "count pairs `i < j` with `Pj − Pi = k`". Which earlier problem is that?**

Rearrange: `Pi = Pj − k`. Walking `j` from left to right, we need: *how many earlier readings equal `Pj − k`?* That is "have I seen this value, and how many times?": a **hash map of counts**, exactly like Two Sum (Chapter 2).

| x | reading `Pj` | looking for `Pj − 3` | how many earlier | count so far | readings seen |
|---|---|---|---|---|---|
| start | 0 | | | 0 | {0: 1} |
| 1 | 1 | −2 | 0 | 0 | {0:1, 1:1} |
| 2 | 3 | 0 | 1 | 1 | {0:1, 1:1, 3:1} |
| 1 | 4 | 1 | 1 | 2 | {..., 4:1} |
| 3 | 7 | 4 | 1 | 3 | {..., 7:1} |

Answer `3`, in one pass. Nothing in this method cares whether the numbers are positive. Try `[1, −1, 1]` with `k = 1`: readings `0, 1, 0, 1`. Pairs with difference `1`: `(P0, P1)`, `(P0, P3)`, `(P2, P3)`. Three subarrays: `[1]`, `[1, −1, 1]`, `[1]`. ✓

> **The idea in plain words.** Keep a running total. A stretch of the list is the difference of two totals. To count stretches with a given value, count how often you have *already seen* the total you need.

**One picture to remember.** The odometer: distance between towns = reading B − reading A.

##### Step 5: The reverse direction: difference arrays

Now the opposite job. Start with zeros and apply many updates "add `v` to every position from `l` to `r`". Updating each position one by one is slow.

Think of a light switch. An update says: *turn on `+v` at position `l`, turn it off just after `r`.* Write only the two switches:

```text
updates: (1..3, +2), (2..4, +3)

positions:      0    1    2    3    4    5
diff:           0   +2   +3    0   −2   −3     (+2 at 1, −2 at 4; +3 at 2, −3 at 5)
running total:  0    2    5    5    3    0
```

The running total of the switches is the final array. Two writes per update, one pass at the end. A **difference array** is the reverse of a prefix sum.

#### 6.4 The tool: its parts and the recipe

**Prefix sums for range queries.**

| Part | What it is |
|---|---|
| **Accumulate** | `prefix[0] = 0`, `prefix[k + 1] = prefix[k] + nums[k]` |
| **Query** | `sum(i..j) = prefix[j + 1] − prefix[i]` |
| **Cost** | build `O(n)`, each query `O(1)` |

```python
class NumArray:
    def __init__(self, nums):
        self.prefix = [0]
        for x in nums:
            self.prefix.append(self.prefix[-1] + x)

    def sum_range(self, i, j):                        # inclusive i..j
        return self.prefix[j + 1] - self.prefix[i]

na = NumArray([3, 1, 4, 1, 5, 9])
assert na.sum_range(0, 2) == 8
assert na.sum_range(2, 5) == 19
assert na.sum_range(3, 3) == 1
```

**Prefix sums + hash map for subarray questions.**

| Part | Question | Answer for "count subarrays with sum `k`" |
|---|---|---|
| **Accumulate** | what running quantity? | the sum |
| **Seed** | what is the reading before any item? | `{0: 1}` (seen once) |
| **Look up** | which earlier reading completes a valid subarray? | `running − k` |
| **Store** | what do I remember about each reading? | how many times it appeared |
| **Order** | look up before or after storing? | **before** (a subarray needs at least one item) |

```python
from collections import defaultdict

def subarray_sum(nums, k):
    seen = defaultdict(int)
    seen[0] = 1                                       # the reading before the first item
    running = count = 0
    for x in nums:
        running += x
        count += seen[running - k]                    # earlier readings that complete a subarray here
        seen[running] += 1
    return count

assert subarray_sum([1, 2, 1, 3], 3) == 3
assert subarray_sum([1, -1, 1], 1) == 3
assert subarray_sum([1, 1, 1], 2) == 2
assert subarray_sum([3], 3) == 1
assert subarray_sum([], 0) == 0
```

**What to store depends on the question:**

| Question | Store for each reading | Update rule |
|---|---|---|
| **How many** subarrays | its **count** | always `+= 1` |
| The **longest** subarray | its **first** index | only if not already present |
| The **shortest** subarray | its **latest** index | always overwrite |
| **Does one exist** | just presence (a set) | add |

**Difference array for range updates.**

```python
def range_add(n, updates):
    diff = [0] * (n + 1)                              # one extra slot for r + 1 = n
    for l, r, v in updates:                           # inclusive l..r
        diff[l] += v
        diff[r + 1] -= v
    out, running = [], 0
    for i in range(n):
        running += diff[i]
        out.append(running)
    return out

assert range_add(6, [(1, 3, 2), (2, 4, 3)]) == [0, 2, 5, 5, 3, 0]
assert range_add(3, []) == [0, 0, 0]
```

#### 6.5 Why it is correct

**Range query.** `prefix[j + 1]` adds items `0..j`. `prefix[i]` adds items `0..i−1`. Subtracting cancels items `0..i−1` and leaves exactly `i..j`. ∎

**Counting with a map.** Each subarray `nums[i..j]` corresponds to exactly one pair of readings `(prefix[i], prefix[j+1])` with `i < j + 1`, and its sum is their difference. When the loop is at reading `prefix[j+1]`, the map holds every earlier reading `prefix[0..j]`, each with its count. So `seen[running − k]` is exactly the number of subarrays ending at `j` with sum `k`. Summing over all `j` counts each subarray once. ∎

**Difference array.** The running total at position `p` is the sum of `diff[0..p]`. An update `(l, r, v)` contributes `+v` if `l ≤ p` and another `−v` if `r + 1 ≤ p`. So it contributes `v` exactly when `l ≤ p ≤ r`. ∎

#### 6.6 What it costs

| Use | Build | Each query / update | Space |
|---|---|---|---|
| range sums | `O(n)` | `O(1)` | `O(n)` |
| prefix + map | one pass `O(n)` | n/a | `O(n)` (the map) |
| difference array | `O(n)` final pass | `O(1)` per update | `O(n)` |
| 2D prefix | `O(rows × cols)` | `O(1)` | `O(rows × cols)` |

---

### Part B: Use the tool

#### 6.7 When to use it: three questions

1. **Is the question about a contiguous range** (a subarray, a substring, a rectangle, an interval of positions)?
2. **Can the quantity be "subtracted"?** Sums, counts, XOR and balances can: the part you do not want cancels out. **Maximum and minimum cannot**: knowing the max of `0..9` and of `0..3` tells you nothing about the max of `4..9`.
3. **Is there a reason a window will not do?** Many queries on fixed data, negative numbers, an "exactly equals" condition, or a "divisible by" condition.

**Words that point to it:** "sum of the range", "many queries", "subarray sum equals", "equal number of", "divisible by", "balanced", "add to every element between", "bookings", "submatrix sum".

#### 6.8 When NOT to use it (and what to use instead)

| Situation | Why it fails | Use instead |
|---|---|---|
| Range **max / min** | max cannot be subtracted | sparse table or segment tree (Book 7); monotonic deque for sliding windows (Book 3) |
| The array **changes** between queries | each change shifts every later prefix: `O(n)` per update | Fenwick tree (Book 7) |
| All numbers positive, one "at least / at most" question | prefix + map works, but a window is `O(1)` space | sliding window (Chapter 5) |
| A **product** with zeros | "dividing out" a zero is impossible | track zeros separately, or prefix and suffix products |
| The selection is not contiguous | no range | counting, DP |

#### 6.9 Choosing what to accumulate (the key skill)

The method works for **any running quantity whose difference between two positions describes the stretch between them**. The skill is to **turn the question into such a quantity**. Ask:

> **"What running number would tell me, by a difference or a match, that the stretch in between is what I want?"**

| The problem asks for a stretch where... | Accumulate | A good stretch means... | Store |
|---|---|---|---|
| the sum is `k` | the sum | `P[j] − P[i] = k` | counts of each sum |
| the number of 0s equals the number of 1s | `+1` for a 1, `−1` for a 0 (a **balance**) | equal balances | first index |
| the sum is divisible by `k` | the sum **mod `k`** | equal remainders | counts |
| there are exactly `k` odd numbers | count of odd numbers | `P[j] − P[i] = k` | counts |
| every vowel appears an even number of times | a 5-bit **parity mask** (flip a bit for each vowel) | equal masks | first index |
| the XOR is `k` | running XOR | `P[j] XOR P[i] = k` | counts |

**Worked derivation: Contiguous Array.** *The longest subarray with equally many 0s and 1s.*

1. *What would tell me a stretch is balanced?* If I count `+1` for each 1 and `−1` for each 0, a balanced stretch adds up to `0`.
2. *As a difference of readings:* `balance[j] − balance[i] = 0`, so the two readings are **equal**.
3. *Longest* → for each balance, remember the **first** index where it appeared.

```python
def find_max_length(nums):
    first = {0: -1}                                   # balance 0 "appears" before index 0
    balance = best = 0
    for i, x in enumerate(nums):
        balance += 1 if x == 1 else -1
        if balance in first:
            best = max(best, i - first[balance])      # the stretch after first[balance] up to i is balanced
        else:
            first[balance] = i                        # keep only the earliest index
    return best

assert find_max_length([0, 1]) == 2
assert find_max_length([0, 1, 0]) == 2
assert find_max_length([0, 1, 1, 0, 1]) == 4
assert find_max_length([1, 1, 1]) == 0
```

Trace `[0, 1, 1, 0, 1]`:

| i | x | balance | seen before at | length | best | first after |
|---|---|---|---|---|---|---|
| | | 0 | | | 0 | {0: −1} |
| 0 | 0 | −1 | no | | 0 | {0:−1, −1:0} |
| 1 | 1 | 0 | −1 | 1 − (−1) = 2 | 2 | same |
| 2 | 1 | 1 | no | | 2 | {..., 1:2} |
| 3 | 0 | 0 | −1 | 3 − (−1) = 4 | 4 | same |
| 4 | 1 | 1 | 2 | 4 − 2 = 2 | 4 | same |

The answer is `4`: the stretch `[0, 1, 1, 0]`.

**Worked derivation: Subarray Sums Divisible by K.**

1. *A stretch is divisible by `k` when `P[j] − P[i]` is a multiple of `k`.*
2. *That happens exactly when `P[j]` and `P[i]` leave the **same remainder** mod `k`.* (Two numbers with the same remainder differ by a multiple of `k`.)
3. *Count pairs of equal remainders* → counts of each remainder.

```python
from collections import Counter

def subarrays_div_by_k(nums, k):
    count = Counter({0: 1})
    s = answer = 0
    for x in nums:
        s = (s + x) % k                               # Python's % is never negative when k > 0
        answer += count[s]
        count[s] += 1
    return answer

assert subarrays_div_by_k([4, 5, 0, -2, -3, 1], 5) == 7
assert subarrays_div_by_k([5], 9) == 0
```

Trace with `k = 5`:

| x | running remainder | earlier with the same remainder | answer |
|---|---|---|---|
| | 0 | | 0 |
| 4 | 4 | 0 | 0 |
| 5 | 4 | 1 | 1 |
| 0 | 4 | 2 | 3 |
| −2 | 2 | 0 | 3 |
| −3 | 4 | 3 | 6 |
| 1 | 0 | 1 | 7 |

**In other languages** `−1 % 5` is `−1`, so you would write `((s + x) % k + k) % k`. Python returns `4`, which is what we want.

**Worked derivation (advanced): Longest substring where every vowel appears an even number of times.**

1. *Even/odd only matters*, so track the **parity** of each vowel: a 5-bit number, one bit per vowel. Seeing a vowel flips its bit (`mask ^= bit`).
2. *A stretch has all-even counts* exactly when the mask is **the same** at both ends (each vowel was flipped an even number of times in between).
3. *Longest* → first index of each mask.

```python
def find_the_longest_substring(s):
    first = {0: -1}
    mask = best = 0
    for i, ch in enumerate(s):
        pos = "aeiou".find(ch)
        if pos >= 0:
            mask ^= 1 << pos                          # flip this vowel's parity bit
        if mask in first:
            best = max(best, i - first[mask])
        else:
            first[mask] = i
    return best

assert find_the_longest_substring("eleetminicoworoep") == 13
assert find_the_longest_substring("leetcodeisgreat") == 5
assert find_the_longest_substring("bcbcbc") == 6
```

Same shape as Contiguous Array. Only the accumulated quantity changed. That is the point of this section.

#### 6.10 The families: how to set each one up

| Family | Accumulate | Seed | Store | Example |
|---|---|---|---|---|
| **Range query (1D)** | sum | `prefix[0] = 0` | the whole table | Range Sum Query |
| **Range query (2D)** | rectangle sums | a row and column of zeros | the table | Range Sum Query 2D |
| **Count subarrays** | sum / count / remainder / XOR | `{0: 1}` | counts | Subarray Sum Equals K |
| **Longest subarray** | sum / balance / mask | `{0: −1}` | first index | Contiguous Array |
| **Shortest subarray** | sum | `{0: −1}` | latest index | Make Sum Divisible by P |
| **Range updates** | difference array | zeros | `diff` | Car Pooling, flight bookings |
| **Everything except me** | prefix and suffix products | 1 | two passes | Product Except Self |

**Which family? Use this flow:**

```text
Many range questions, data fixed?                  → range query (1D or 2D)
"How many subarrays ..."?                          → count family, seed {0: 1}
"Longest subarray ..."?                            → first-index family, seed {0: -1}
"Shortest subarray ..." with negatives?            → latest-index family
"Add v to every position from l to r" many times?  → difference array
```

#### 6.11 Reductions

**2D to 1D.** To count submatrices with a target sum: fix a top row and a bottom row; the column sums between them form a 1D list; run Subarray Sum Equals K on it. `O(rows² × cols)`.

**Product except self.** Not a difference (division is banned and zeros break it), but the same idea: "everything left of me" times "everything right of me", each built by a running product.

**"Exactly `k` odd numbers"** is "subarray sum equals `k`" on a list of `0`s and `1`s. (Chapter 5 solved it with `atMost`; both work.)

---

### Part C: Practice

#### 6.12 Worked problems, with the thinking written out

##### Problem 1: Find Pivot Index

**Restate.** Return the first index where the sum of everything to the left equals the sum of everything to the right.

**Think.** Left sum + `nums[i]` + right sum = total. So right sum = `total − left − nums[i]`. Keep the left sum as you walk.

```python
def pivot_index(nums):
    total = sum(nums)
    left = 0
    for i, x in enumerate(nums):
        if left == total - left - x:
            return i
        left += x
    return -1

assert pivot_index([1, 7, 3, 6, 5, 6]) == 3
assert pivot_index([1, 2, 3]) == -1
assert pivot_index([2, 1, -1]) == 0
```

Check `[2, 1, −1]`: at index 0, left is `0` and right is `1 + (−1) = 0`. So index `0`.

##### Problem 2: Product of Array Except Self

**Restate.** `out[i]` = product of all items except `nums[i]`, without division, in `O(n)`.

**Think.** `out[i]` = (product of items left of `i`) × (product of items right of `i`). Build the left products in one pass from the left, then multiply in the right products in one pass from the right.

```python
def product_except_self(nums):
    n = len(nums)
    out = [1] * n
    left = 1
    for i in range(n):
        out[i] = left                                 # product of nums[0..i-1]
        left *= nums[i]
    right = 1
    for i in range(n - 1, -1, -1):
        out[i] *= right                               # times product of nums[i+1..n-1]
        right *= nums[i]
    return out

assert product_except_self([1, 2, 3, 4]) == [24, 12, 8, 6]
assert product_except_self([2, 0, 3]) == [0, 6, 0]
assert product_except_self([0, 0]) == [0, 0]
```

| i | left before | out after pass 1 | right before | out after pass 2 |
|---|---|---|---|---|
| 0 | 1 | 1 | 24 | 24 |
| 1 | 1 | 1 | 12 | 12 |
| 2 | 2 | 2 | 4 | 8 |
| 3 | 6 | 6 | 1 | 6 |

(For `[1, 2, 3, 4]`; pass 2 runs from `i = 3` down to `0`.)

##### Problem 3: Range Sum Query 2D

**Restate.** Many questions: the sum of the rectangle from `(r1, c1)` to `(r2, c2)`.

**Think with a picture.** Let `P[i][j]` be the sum of the rectangle from the top-left corner to `(i−1, j−1)`. The rectangle we want is the big corner rectangle **minus** the strip above it **minus** the strip to its left, **plus** the corner we subtracted twice.

```text
 ┌─────────────┬───────┐
 │      A      │   B   │      wanted = (A+B+C+D) − (A+B) − (A+C) + A
 ├─────────────┼───────┤             = D
 │      C      │   D   │  ← D is the query rectangle
 └─────────────┴───────┘
```

```python
class NumMatrix:
    def __init__(self, matrix):
        rows = len(matrix)
        cols = len(matrix[0]) if rows else 0
        self.p = [[0] * (cols + 1) for _ in range(rows + 1)]
        for i in range(rows):
            for j in range(cols):
                self.p[i + 1][j + 1] = (matrix[i][j] + self.p[i][j + 1]
                                        + self.p[i + 1][j] - self.p[i][j])

    def sum_region(self, r1, c1, r2, c2):
        p = self.p
        return p[r2 + 1][c2 + 1] - p[r1][c2 + 1] - p[r2 + 1][c1] + p[r1][c1]

nm = NumMatrix([[3, 0, 1, 4, 2],
                [5, 6, 3, 2, 1],
                [1, 2, 0, 1, 5],
                [4, 1, 0, 1, 7],
                [1, 0, 3, 0, 5]])
assert nm.sum_region(2, 1, 4, 3) == 8
assert nm.sum_region(1, 1, 2, 2) == 11
assert nm.sum_region(1, 2, 2, 4) == 12
```

The build line is the same picture: a cell plus the rectangle above plus the rectangle to the left, minus the overlap.

##### Problem 4: Car Pooling (difference array, and the end-point question)

**Restate.** Each trip is `[passengers, start, end]`. Passengers board at `start` and leave at `end`. Can a car with `capacity` seats do all trips?

**Think.** Each trip "adds passengers to every location from `start` up to just before `end`". That is a range update. **The end-point question matters:** passengers leave *at* `end`, so they are not in the car at `end`. The switch-off goes at `end`, not `end + 1`.

```python
def car_pooling(trips, capacity):
    last = max((end for _, _, end in trips), default=0)
    diff = [0] * (last + 1)
    for passengers, start, end in trips:
        diff[start] += passengers
        diff[end] -= passengers                       # they have left by location `end`
    load = 0
    for change in diff:
        load += change
        if load > capacity:
            return False
    return True

assert car_pooling([[2, 1, 5], [3, 3, 7]], 4) is False
assert car_pooling([[2, 1, 5], [3, 3, 7]], 5) is True
assert car_pooling([[2, 1, 5], [3, 5, 7]], 3) is True        # the first group leaves as the second boards
```

**Always ask: is the end inclusive or exclusive?** It decides whether the switch-off goes at `end` or `end + 1`.

##### Problem 5: Count Number of Nice Subarrays

**Restate.** Count the subarrays with exactly `k` odd numbers.

**Think (6.9).** Accumulate the *count of odd numbers*. A stretch has exactly `k` odds when `P[j] − P[i] = k`. Count with a map.

```python
from collections import Counter

def number_of_nice_subarrays(nums, k):
    count = Counter({0: 1})
    odd = answer = 0
    for x in nums:
        odd += x % 2
        answer += count[odd - k]
        count[odd] += 1
    return answer

assert number_of_nice_subarrays([1, 1, 2, 1, 1], 3) == 2
assert number_of_nice_subarrays([2, 4, 6], 1) == 0
assert number_of_nice_subarrays([2, 2, 2, 1, 2, 2, 1, 2, 2, 2], 2) == 16
```

Same answers as the window version in Chapter 5. Two tools, one problem. Choose the one you can justify fastest.

##### Problem 6: Maximum Size Subarray Sum Equals k (longest)

```python
def max_subarray_len(nums, k):
    first = {0: -1}
    s = best = 0
    for i, x in enumerate(nums):
        s += x
        if s - k in first:
            best = max(best, i - first[s - k])
        if s not in first:                            # keep the EARLIEST index for the longest stretch
            first[s] = i
    return best

assert max_subarray_len([1, -1, 5, -2, 3], 3) == 4
assert max_subarray_len([-2, -1, 2, 1], 1) == 2
assert max_subarray_len([1, 2], 10) == 0
```

#### 6.13 Variations: what changes in a new problem

| Variation | What changes |
|---|---|
| Count vs longest vs shortest | what the map stores (counts / first index / latest index) |
| Sum vs balance vs remainder vs parity vs XOR | what is accumulated |
| Any length vs length at least 2 | check `i − first[...] >= 2` (Continuous Subarray Sum) |
| Inclusive vs exclusive range end | where the difference array's `−v` goes |
| 1D vs 2D | the table and the inclusion-exclusion formula |
| Static vs changing array | prefix sums vs a Fenwick tree (Book 7) |

#### 6.14 Mistakes, with inputs that expose them

| Mistake | Failing input | What goes wrong |
|---|---|---|
| No seed `{0: 1}` | `subarray_sum([3], 3)` | returns 0; the single item `[3]` uses the empty prefix |
| Off-by-one: `prefix[j] − prefix[i]` | sum of `0..2` in `[3, 1, 4]` | gives `3 + 1 = 4` instead of `8` |
| Overwriting the first index in "longest" | `max_subarray_len([1, −1, 5, −2, 3], 3)` | returns 2 instead of 4, because the reading `0` at index 1 replaced the one at −1 |
| Using a window on negatives | `[1, −1, 1]`, `k = 1` | misses `[1, −1, 1]` |
| Difference array too small | update ending at `n − 1` | `diff[n]` is out of range; allocate `n + 1` |
| Wrong end convention | Car Pooling with `end + 1` | counts passengers who already left |
| Negative remainders (other languages) | `−3 % 5` in Java | gives −3, so equal remainders are missed |

#### 6.15 Logic-building drills

**D1. Predict.** For `nums = [2, −1, 3]`, write the prefix table. What is `sum(1..2)`?
**D2. Predict.** `subarray_sum([0, 0, 0], 0)`. (Careful: every subarray qualifies.)
**D3. Choose what to accumulate.** (a) "Longest subarray with more 1s than 0s" (hint: balance, and you need an *earlier* reading that is **smaller**). (b) "Count subarrays whose XOR is `k`". (c) "Number of subarrays with an equal number of `a`s and `b`s in a string of `a`, `b` and `c`".
**D4. Rearrange** the counting recipe:

```text
A.         seen[running] += 1
B.     seen = {0: 1}
C.         count += seen.get(running - k, 0)
D.     return count
E.         running += x
F. def count_k(nums, k):
G.     running = count = 0
H.     for x in nums:
```

*Answers.* D1. `prefix = [0, 2, 1, 4]`. `sum(1..2) = prefix[3] − prefix[1] = 4 − 2 = 2` (that is `−1 + 3`). D2. 6 (there are `3 × 4 / 2 = 6` subarrays, all summing to 0). D3. (a) Balance (+1/−1); a stretch has more 1s when `balance[j] − balance[i] > 0`. For the *longest*, you want the earliest reading smaller than the current one; since the balance changes by ±1, it is enough to check `first[balance − 1]` (and if `balance > 0`, the whole prefix works). (b) Running XOR; count earlier readings equal to `running ^ k`. (c) Balance with `+1` for `a`, `−1` for `b`, `0` for `c`; count equal readings. D4. F, B, G, H, E, C, A, D.

#### 6.16 Exercises with answers

**Easy.** (1) *Running Sum of 1D Array.* (2) *Find Pivot Index* (done above, re-do from memory).
**Medium.** (3) *Continuous Subarray Sum* (length ≥ 2, sum a multiple of `k`). (4) *Corporate Flight Bookings.* (5) *Subarray XOR equals `k`* (count).
**Hard.** (6) *Number of Submatrices That Sum to Target.*

```python
from collections import Counter, defaultdict

# 1
def running_sum(nums):
    out, total = [], 0
    for x in nums:
        total += x
        out.append(total)
    return out

assert running_sum([1, 2, 3, 4]) == [1, 3, 6, 10]

# 3
def check_subarray_sum(nums, k):
    first = {0: -1}
    s = 0
    for i, x in enumerate(nums):
        s = (s + x) % k
        if s in first:
            if i - first[s] >= 2:                     # the length condition
                return True
        else:
            first[s] = i
    return False

assert check_subarray_sum([23, 2, 4, 6, 7], 6) is True
assert check_subarray_sum([23, 2, 6, 4, 7], 13) is False
assert check_subarray_sum([5, 0, 0, 0], 3) is True        # [0, 0] sums to 0, a multiple of 3

# 4 (bookings are 1-based and inclusive)
def corp_flight_bookings(bookings, n):
    diff = [0] * (n + 2)
    for first, last, seats in bookings:
        diff[first] += seats
        diff[last + 1] -= seats
    out, running = [], 0
    for i in range(1, n + 1):
        running += diff[i]
        out.append(running)
    return out

assert corp_flight_bookings([[1, 2, 10], [2, 3, 20], [2, 5, 25]], 5) == [10, 55, 45, 25, 25]

# 5
def count_xor_k(nums, k):
    count = Counter({0: 1})
    x_run = answer = 0
    for x in nums:
        x_run ^= x
        answer += count[x_run ^ k]                    # P[i] = P[j] ^ k
        count[x_run] += 1
    return answer

assert count_xor_k([4, 2, 2, 6, 4], 6) == 4
assert count_xor_k([5, 6, 7, 8, 9], 5) == 2

# 6
def num_submatrix_sum_target(matrix, target):
    rows, cols = len(matrix), len(matrix[0])
    total = 0
    for top in range(rows):
        col_sums = [0] * cols
        for bottom in range(top, rows):
            for c in range(cols):
                col_sums[c] += matrix[bottom][c]      # the column sums between top and bottom
            seen = defaultdict(int)
            seen[0] = 1
            running = 0
            for x in col_sums:                        # now it is Subarray Sum Equals K
                running += x
                total += seen[running - target]
                seen[running] += 1
    return total

assert num_submatrix_sum_target([[0, 1, 0], [1, 1, 1], [0, 1, 0]], 0) == 4
assert num_submatrix_sum_target([[1, -1], [-1, 1]], 0) == 5
```

#### 6.17 Interview questions

**Q: How do you answer many range-sum queries fast?** Build prefix sums once in `O(n)`; each query is `prefix[j + 1] − prefix[i]` in `O(1)`.

**Q: Why does Subarray Sum Equals K need a hash map and not a window?** With negatives, the sum is not monotone as the window grows or shrinks. Prefix sums turn it into counting pairs of readings that differ by `k`, which a map does in one pass.

**Q: Why seed the map with `{0: 1}` (or `{0: −1}`)?** It is the reading before the first item, needed for subarrays that start at index 0.

**Q: What if the array changes between queries?** Prefix sums would need `O(n)` per change. Use a Fenwick tree or segment tree for `O(log n)` updates and queries.

**Q: How do you apply many range increments efficiently?** A difference array: `diff[l] += v`, `diff[r + 1] −= v`, then one running sum.

#### 6.18 Pattern card and problem list

| Part | Content |
|---|---|
| **Signal** | range queries; subarray sum equals / divisible by / balanced; negatives; range updates |
| **Idea** | a stretch is the difference (or match) of two running readings |
| **Template** | `seen = {0: 1}; for x: run += x; ans += seen[run − k]; seen[run] += 1` |
| **Invariant** | the map holds every earlier reading |
| **Traps** | the seed; off-by-one; first vs latest index; end conventions; max/min are not subtractable |

| Problem | Difficulty | Hint 1 | Hint 2 | Hint 3 |
|---|---|---|---|---|
| Subarray Sums Divisible by K | medium | Equal remainders | Counts | Python `%` is non-negative |
| Contiguous Array | medium | +1 / −1 balance | Equal balances | First index |
| Make Sum Divisible by P | medium | Remove the shortest stretch with remainder `total % p` | Latest index | Map of remainders |
| Range Addition | medium | Difference array | Two writes per update | One pass |
| Shortest Subarray with Sum at Least K | hard | Negatives allowed | Prefix sums | Monotonic deque (Book 3) |
| Number of Submatrices That Sum to Target | hard | Fix two rows | Column sums | Subarray Sum Equals K |

#### 6.19 Recall quiz (close the book)

1. Write the range-sum formula and explain the leading `0`.
2. Why is "count subarrays with sum `k`" the same as Two Sum?
3. What do you store for count, longest and shortest questions?
4. What do you accumulate for "equal 0s and 1s"? For "divisible by `k`"? For "every vowel even"?
5. Why can't prefix sums answer range maximum?
6. Write the difference-array update and say where the `−v` goes for an exclusive end.

#### 6.20 Recap

- **Prefix sums:** `prefix[0] = 0`; range `i..j` is `prefix[j + 1] − prefix[i]`. Build `O(n)`, query `O(1)`.
- **A subarray is a pair of readings.** Counting subarrays with a value is **Two Sum on the readings**: a hash map, seeded with the empty prefix.
- **The skill:** choose what to accumulate (sum, balance, remainder, count, parity mask, XOR) and what to store (count, first index, latest index).
- **Difference arrays** reverse the idea: two writes per range update, one pass at the end. Watch the end convention.
- **Not for:** range max/min, changing arrays, non-contiguous selections.

---

## Chapter 7: String techniques

**How to read this chapter.** A string is an array of characters with two special features: it **cannot be changed** after it is made, and its characters are **small numbers in disguise**. **Part A** explains both and gives the Python toolkit with costs. **Part B** builds six techniques from scratch: building strings efficiently, counting characters, walking **runs**, **expanding around a center**, arithmetic with a **carry**, and **parsing** step by step. **Part C** is practice. Many string problems are earlier patterns (hashing, two pointers, windows) wearing a disguise; this chapter shows you how to see through it.

---

### Part A: Understand strings

#### 7.1 What problem does this solve?

Strings appear in a large share of problems: palindromes, anagrams, parsing numbers, compressing text, comparing versions, building output. Two things make them tricky:

1. **They are immutable.** `s[0] = "x"` is an error, and `s = s + ch` builds a **whole new string**. Written in a loop, that quietly turns `O(n)` into `O(n²)`.
2. **Their rules are fiddly:** spaces, signs, case, leading zeros, empty input. Most string bugs are edge cases, not algorithms.

This chapter gives you a correct model of strings, a toolkit with costs, and six techniques that cover most string-specific problems.

#### 7.2 Try it first

Fifteen minutes, with a pencil.

> **Warm-up A: Longest Palindromic Substring.** In `"babad"`, find the longest substring that reads the same both ways (`"bab"` or `"aba"`). How many substrings would a brute force check?
>
> **Warm-up B: String to Integer.** Turn `"   -42abc"` into the number `−42`. Write the steps you take, in order, as a list of rules.

#### 7.3 Strings from nothing

##### Step 1: An array of characters that cannot change

A string is stored like an array: indexing `s[i]` and `len(s)` are `O(1)`. But you cannot change it in place:

```python
s = "cat"
assert s[0] == "c" and s[-1] == "t" and len(s) == 3
try:
    s[0] = "b"
except TypeError:
    pass                                     # strings are immutable
t = "b" + s[1:]                              # build a NEW string instead
assert t == "bat" and s == "cat"
```

##### Step 2: Why `+=` in a loop is slow

**◆ Cover this. How much copying does this do for a result of length `n`?**

```python
# fragment
out = ""
for ch in text:
    out += ch          # may build a new string of length 1, 2, 3, ..., n
```

Each `+=` may create a new string and copy everything so far: `1 + 2 + ... + n ≈ n²/2` character copies. (CPython sometimes optimizes this, but you must not rely on it.) The fix: collect pieces in a **list** (appends are `O(1)`), then **join once** (`O(n)`):

```python
pieces = []
for ch in "hello":
    pieces.append(ch.upper())
assert "".join(pieces) == "HELLO"
```

##### Step 3: Characters are numbers

Every character has a code: `ord("a") == 97`, `ord("b") == 98`, ..., and `chr(97) == "a"`. Lowercase letters are **consecutive**, so `ord(ch) − ord("a")` maps `a..z` to `0..25`. That lets you use a list of 26 counts instead of a dictionary (direct addressing, Chapter 2), and do arithmetic on letters (shifting, distances).

```python
assert ord("c") - ord("a") == 2
assert chr(ord("a") + 25) == "z"
assert ord("7") - ord("0") == 7              # a digit character to its value
```

##### Step 4: Comparison is letter by letter

Strings compare **lexicographically** (dictionary order, by character code): the first different character decides; a prefix is smaller than the longer string.

```python
assert "apple" < "banana"
assert "ab" < "abc"                          # a prefix comes first
assert "Z" < "a"                             # uppercase codes are smaller than lowercase
assert "10" < "9"                            # "1" < "9": strings are NOT compared as numbers
```

#### 7.4 The Python string toolkit, with costs

| You want | Code | Cost |
|---|---|---|
| a character / the length | `s[i]`, `len(s)` | `O(1)` |
| a piece (a copy) | `s[i:j]` | `O(j − i)` |
| reversed copy | `s[::-1]` | `O(n)` |
| join many pieces | `"".join(parts)`, `" ".join(words)` | `O(total length)` |
| split on whitespace (any amount) | `s.split()` | `O(n)` |
| split on a separator | `s.split(",")` | `O(n)` |
| trim spaces | `s.strip()`, `lstrip`, `rstrip` | `O(n)` |
| case | `s.lower()`, `s.upper()` | `O(n)` |
| tests | `ch.isalpha()`, `ch.isdigit()`, `ch.isalnum()`, `ch.isspace()` | `O(1)` per character |
| find a substring | `s.find(t)` (−1 if missing), `t in s` | up to `O(n × m)` |
| count / replace | `s.count(t)`, `s.replace(a, b)` | `O(n)` and more |
| prefix / suffix | `s.startswith(p)`, `s.endswith(p)` | `O(len(p))` |
| char ↔ code | `ord(ch)`, `chr(code)` | `O(1)` |
| a mutable copy | `chars = list(s)` ... `"".join(chars)` | `O(n)` |

```python
s = "  Hello, World  "
assert s.strip() == "Hello, World"
assert "a,b,,c".split(",") == ["a", "b", "", "c"]       # empty pieces are kept
assert "  a   b ".split() == ["a", "b"]                  # no argument: any whitespace, no empties
assert "hello".find("l") == 2 and "hello".find("z") == -1
chars = list("hello")
chars[0] = "j"
assert "".join(chars) == "jello"
```

#### 7.5 Looping over strings: characters, indices, and runs

Three loop shapes:

```python
s = "aaabcc"

for ch in s:                                 # 1. characters
    pass

for i in range(len(s)):                      # 2. indices (when you compare s[i] with s[i + 1] etc.)
    pass

def runs(text):                              # 3. RUNS: blocks of equal consecutive characters
    out = []
    i = 0
    while i < len(text):
        j = i
        while j < len(text) and text[j] == text[i]:
            j += 1                           # text[i:j] is one run
        out.append((text[i], j - i))
        i = j                                # jump to the next run
    return out

assert runs("aaabcc") == [("a", 3), ("b", 1), ("c", 2)]
assert runs("") == []
```

The **runs loop** is worth memorizing. Compression, "count and say", "longest repeated block", and "number of homogeneous substrings" are all runs problems. Each character is visited once (the outer `i` jumps to `j`), so it is `O(n)`.

---

### Part B: Six techniques

#### 7.6 Technique 1: count characters

When only **which letters and how many** matter (not their order), turn the string into counts.

```python
from collections import Counter

def letter_counts(word):                     # lowercase only: a fixed 26-slot array
    counts = [0] * 26
    for ch in word:
        counts[ord(ch) - ord("a")] += 1
    return counts

assert letter_counts("abca")[0] == 2
assert Counter("abca") == Counter({"a": 2, "b": 1, "c": 1})
```

Counts answer: anagram? (equal counts), can `note` be built from `magazine`? (every count in `note` ≤ the count in `magazine`), first unique character? (count 1). In windows (Chapter 5) you update counts as characters enter and leave.

```python
def can_construct(note, magazine):
    have = Counter(magazine)
    need = Counter(note)
    return all(have[ch] >= c for ch, c in need.items())

assert can_construct("aa", "aab") is True
assert can_construct("aa", "ab") is False
```

#### 7.7 Technique 2: two pointers on strings

The techniques of Chapter 4 work directly on strings. Three are especially common:

```python
def is_palindrome_alnum(s):                  # opposite ends, skipping junk
    left, right = 0, len(s) - 1
    while left < right:
        while left < right and not s[left].isalnum():
            left += 1
        while left < right and not s[right].isalnum():
            right -= 1
        if s[left].lower() != s[right].lower():
            return False
        left += 1
        right -= 1
    return True

def is_subsequence(s, t):                    # two sequences: one pointer per string
    i = 0
    for ch in t:
        if i < len(s) and s[i] == ch:
            i += 1                           # matched the next needed character of s
    return i == len(s)

assert is_palindrome_alnum("A man, a plan, a canal: Panama") is True
assert is_subsequence("abc", "ahbgdc") is True
assert is_subsequence("axc", "ahbgdc") is False
assert is_subsequence("", "abc") is True
```

**Why `is_subsequence` is correct (greedy matching).** Matching each needed character of `s` at its **earliest** possible place in `t` never hurts: it leaves the most of `t` for the remaining characters.

#### 7.8 Technique 3: expand around the center (palindromes)

**Build it from nothing.** A palindrome is a mirror. Look at `"racecar"`: fold it at its middle `e` and the two halves match. **Every palindrome has a center**, and it is symmetric around it. Some palindromes have a center **on a letter** (odd length: `"aba"`), others **between two letters** (even length: `"abba"`).

**◆ Cover this. If you stand at a center and the two letters next to it match, what do you know?** The longer string is a palindrome **if and only if** the shorter one inside it was. So start at the center and spread outward while the two ends match. When they stop matching, you have the longest palindrome around that center.

A string of length `n` has `n` letter-centers and `n − 1` gap-centers: `2n − 1` centers. Try them all.

```python
def longest_palindrome(s):
    def expand(l, r):
        while l >= 0 and r < len(s) and s[l] == s[r]:
            l -= 1
            r += 1
        return l + 1, r                          # s[l+1:r] is the palindrome found

    best = (0, 0)
    for i in range(len(s)):
        for l, r in (expand(i, i), expand(i, i + 1)):    # odd center, even center
            if r - l > best[1] - best[0]:
                best = (l, r)
    return s[best[0]:best[1]]

assert longest_palindrome("babad") == "bab"
assert longest_palindrome("cbbd") == "bb"
assert longest_palindrome("a") == "a"
assert longest_palindrome("") == ""
assert longest_palindrome("racecar") == "racecar"
```

**Trace** `"babad"` (showing only centers that matter):

| center | start (l, r) | expansions | palindrome found | best |
|---|---|---|---|---|
| letter 0 `b` | (0, 0) | none possible | `b` | `b` |
| letter 1 `a` | (1, 1) | `s[0] = b` == `s[2] = b` ✓; next would be `s[−1]`: stop | `bab` | `bab` |
| letter 2 `b` | (2, 2) | `a == a` ✓; `b` vs `d` ✗ | `aba` | `bab` (not longer) |
| gaps | (i, i+1) | the two neighbors never match | empty | `bab` |

**Why it is correct.** The longest palindrome has some center. When we expand from that center, every inner part matches (it is a palindrome), so we reach at least its full length. ∎

**Cost.** `2n − 1` centers, each expanding up to `n / 2` steps: `O(n²)` time, `O(1)` space. The brute force (every substring, each checked in `O(n)`) is `O(n³)`.

**Count all palindromic substrings** with the same expansion: every successful step is one more palindrome.

```python
def count_palindromes(s):
    count = 0
    for center in range(2 * len(s) - 1):
        l = center // 2
        r = l + center % 2                       # even centers sit between l and l + 1
        while l >= 0 and r < len(s) and s[l] == s[r]:
            count += 1
            l -= 1
            r += 1
    return count

assert count_palindromes("abc") == 3
assert count_palindromes("aaa") == 6
```

#### 7.9 Technique 4: runs (run-length thinking)

**String Compression.** Replace each run with the letter followed by its length (if the length is more than 1), **in place** in a list of characters; return the new length.

**Think.** Two loops you already know: the **runs loop** (Section 7.5) to find each block, and **read/write pointers** (Chapter 1) to write the result over the input. The write pointer never passes the read pointer, because a run of length `k ≥ 2` is written as at most `1 + len(str(k)) ≤ k` characters.

```python
def compress(chars):
    w = i = 0
    while i < len(chars):
        j = i
        while j < len(chars) and chars[j] == chars[i]:
            j += 1                               # chars[i:j] is one run
        chars[w] = chars[i]
        w += 1
        if j - i > 1:
            for digit in str(j - i):
                chars[w] = digit
                w += 1
        i = j
    return w

c = list("aabbccc")
k = compress(c)
assert k == 6 and c[:k] == list("a2b2c3")
c = list("abbbbbbbbbbbb")
k = compress(c)
assert c[:k] == list("ab12")
assert compress(["a"]) == 1
```

#### 7.10 Technique 5: digit arithmetic with a carry

Numbers too large for the problem's rules ("do not convert to an integer") are added the way you learned in school: **from the right**, one digit at a time, with a carry.

```python
def add_strings(a, b):
    i, j, carry = len(a) - 1, len(b) - 1, 0
    out = []
    while i >= 0 or j >= 0 or carry:             # keep going while any digit or carry is left
        total = carry
        if i >= 0:
            total += ord(a[i]) - ord("0")
            i -= 1
        if j >= 0:
            total += ord(b[j]) - ord("0")
            j -= 1
        out.append(chr(ord("0") + total % 10))
        carry = total // 10
    return "".join(reversed(out))

assert add_strings("11", "123") == "134"
assert add_strings("999", "1") == "1000"
assert add_strings("0", "0") == "0"
```

**Multiplication** is the same idea with one more observation: the digit at position `i` of `a` times the digit at position `j` of `b` lands at position `i + j + 1` of the result (counting from the left, with `len(a) + len(b)` slots).

```python
def multiply_strings(a, b):
    if a == "0" or b == "0":
        return "0"
    res = [0] * (len(a) + len(b))
    for i in range(len(a) - 1, -1, -1):
        for j in range(len(b) - 1, -1, -1):
            total = (ord(a[i]) - 48) * (ord(b[j]) - 48) + res[i + j + 1]
            res[i + j + 1] = total % 10
            res[i + j] += total // 10            # the carry moves one place left
    return "".join(map(str, res)).lstrip("0")

assert multiply_strings("2", "3") == "6"
assert multiply_strings("123", "456") == "56088"
assert multiply_strings("99", "99") == "9801"
```

#### 7.11 Technique 6: parse step by step (a small state machine)

Parsing problems have many rules. The way to stay correct is to **write the rules in order, as phases**, and move through them with one index.

**String to Integer (atoi), Warm-up B.** The rules, in order:

1. Skip leading spaces.
2. Read an optional `+` or `−`.
3. Read digits until a non-digit.
4. Apply the sign; clamp to the 32-bit range `[−2³¹, 2³¹ − 1]`.
5. If there were no digits, the result is `0`.

```python
def my_atoi(s):
    i, n = 0, len(s)
    while i < n and s[i] == " ":                 # phase 1
        i += 1
    sign = 1
    if i < n and s[i] in "+-":                   # phase 2
        sign = -1 if s[i] == "-" else 1
        i += 1
    num = 0
    while i < n and "0" <= s[i] <= "9":          # phase 3 (only ASCII digits)
        num = num * 10 + (ord(s[i]) - ord("0"))
        i += 1
    num *= sign                                  # phase 4
    return max(-2**31, min(2**31 - 1, num))

assert my_atoi("42") == 42
assert my_atoi("   -42") == -42
assert my_atoi("4193 with words") == 4193
assert my_atoi("words and 987") == 0
assert my_atoi("-91283472332") == -2147483648
assert my_atoi("+-12") == 0
assert my_atoi("") == 0
```

**The habit:** each phase is one `while` or `if` that advances `i`. You never go back. This is how parsers are written in real systems, and it is much less error-prone than a tangle of `if` statements.

#### 7.12 Choosing a technique

| The problem says... | Technique |
|---|---|
| "anagram", "can be built from", "rearrange", "same letters" | count characters |
| "palindrome" (whole string), "reverse", "subsequence" | two pointers |
| "longest / count palindromic **substrings**" | expand around the center |
| "compress", "consecutive equal", "groups of the same character" | runs |
| "numbers as strings", "add / multiply / do not convert" | carry arithmetic |
| "convert", "parse", "valid number", "version strings" | phases with one index |
| "substring with at most / containing all" | sliding window (Chapter 5) |
| "group strings that are alike" | canonical keys (Chapter 2) |

```text
Does order inside the string matter?
   no  → count characters (or a canonical key)
   yes → is it about a contiguous piece?
           yes → window (rule) / center expansion (palindromes) / runs (equal blocks)
           no  → two pointers (subsequence)
Is the string really a number or a format?  → carry arithmetic / phased parsing
```

---

### Part C: Practice

#### 7.13 Worked problems, with the thinking written out

##### Problem 1: Valid Palindrome II (at most one deletion)

**Restate.** Can the string become a palindrome by deleting **at most one** character?

**Think.** Walk inward from both ends. While the ends match, keep going. At the **first** mismatch, the deleted character must be one of the two (any palindrome we can make must remove one of them). So there are exactly **two cases**: skip the left one, or skip the right one. Check whether the middle that remains is a palindrome.

```python
def valid_palindrome(s):
    def is_pal(l, r):
        while l < r:
            if s[l] != s[r]:
                return False
            l += 1
            r -= 1
        return True

    l, r = 0, len(s) - 1
    while l < r:
        if s[l] != s[r]:
            return is_pal(l + 1, r) or is_pal(l, r - 1)
        l += 1
        r -= 1
    return True

assert valid_palindrome("aba") is True
assert valid_palindrome("abca") is True
assert valid_palindrome("abc") is False
assert valid_palindrome("deeee") is True
```

`O(n)`: the outer walk plus at most two inner walks.

##### Problem 2: Longest Common Prefix

**Think.** Compare **column by column** (character `i` of every word). Stop at the first column where a word is too short or has a different character.

```python
def longest_common_prefix(words):
    if not words:
        return ""
    for i, ch in enumerate(words[0]):
        for w in words[1:]:
            if i >= len(w) or w[i] != ch:
                return words[0][:i]
    return words[0]

assert longest_common_prefix(["flower", "flow", "flight"]) == "fl"
assert longest_common_prefix(["dog", "racecar", "car"]) == ""
assert longest_common_prefix(["a"]) == "a"
assert longest_common_prefix(["ab", "a"]) == "a"
```

Cost: at most (number of words) × (length of the prefix) character comparisons.

##### Problem 3: Is one string a rotation of another?

**Think.** Every rotation of `s` appears inside `s + s`. `"abcde"` doubled is `"abcdeabcde"`, which contains `"cdeab"`. So: same length, and `t in s + s`.

```python
def is_rotation(s, t):
    return len(s) == len(t) and t in s + s

assert is_rotation("abcde", "cdeab") is True
assert is_rotation("abcde", "abced") is False
assert is_rotation("", "") is True
```

This "double it" trick also handles circular windows (Chapter 5).

##### Problem 4: Reverse Words in a String

**Think.** `split()` with no argument handles any number of spaces; reverse the list; join with single spaces.

```python
def reverse_words(s):
    return " ".join(reversed(s.split()))

assert reverse_words("  the sky   is blue ") == "blue is sky the"
assert reverse_words("a") == "a"
```

(Chapter 1 shows the in-place version on a character list.)

##### Problem 5: Compare Version Numbers (parsing)

**Restate.** Compare `"1.01"` and `"1.001"` (equal: leading zeros do not matter), `"1.0"` and `"1.0.0"` (equal: missing parts count as 0), `"0.1"` and `"1.1"` (less).

**Think.** Split on `"."`, turn each piece into an integer (that removes leading zeros), and compare piece by piece, treating missing pieces as `0`.

```python
def compare_version(a, b):
    pa = [int(x) for x in a.split(".")]
    pb = [int(x) for x in b.split(".")]
    for i in range(max(len(pa), len(pb))):
        x = pa[i] if i < len(pa) else 0
        y = pb[i] if i < len(pb) else 0
        if x != y:
            return 1 if x > y else -1
    return 0

assert compare_version("1.01", "1.001") == 0
assert compare_version("1.0", "1.0.0") == 0
assert compare_version("0.1", "1.1") == -1
assert compare_version("1.2", "1.10") == -1              # 2 < 10 as numbers, though "2" > "10" as text
```

The last assert is exactly the string-comparison trap from Step 4.

#### 7.14 Variations: what changes in a new problem

| Variation | What changes |
|---|---|
| Palindrome ignoring case and punctuation | skip non-alphanumerics, compare lowercase |
| Longest palindromic **subsequence** | not contiguous: dynamic programming (Book 6) |
| Count palindromic substrings | count each successful expansion |
| Compression returning a string | build with a list and `join` |
| Add binary numbers | base 2: `% 2` and `// 2` |
| Parse with more rules (valid number, decimals) | more phases, same single-index style |

#### 7.15 Mistakes, with inputs that expose them

| Mistake | Failing input | What goes wrong |
|---|---|---|
| `out += ch` in a long loop | a 10⁶-character string | may become `O(n²)` |
| Only odd centers | `"cbbd"` | misses `"bb"` |
| Comparing numbers as strings | `"1.2"` vs `"1.10"` | `"2" > "10"`, the wrong answer |
| `s.split(" ")` with repeated spaces | `"a  b"` | gives `["a", "", "b"]` |
| `str.isdigit()` for parsing | `"²"` | `True` for a non-ASCII digit; use `"0" <= ch <= "9"` |
| Forgetting the final carry | `add_strings("999", "1")` | returns `"000"` |
| Not clamping in atoi | `"-91283472332"` | returns a number outside 32 bits |
| Slicing in a loop | `s[i:]` each step | `O(n²)` copies |

#### 7.16 Logic-building drills

**D1. Predict.** `runs("aabbbaa")`. `count_palindromes("aba")`.
**D2. Spot the bug.**

```python
def reverse_words_bad(s):
    return " ".join(s.split(" ")[::-1])
```

What does it return for `"  hello world  "`?
**D3. Choose the technique.** (a) "Is `s` an anagram of a palindrome (can its letters be rearranged into a palindrome)?" (b) "Count the substrings that consist of a single repeated letter." (c) "Return the string with every run of spaces replaced by a single space."
**D4. Rearrange** `add_strings`:

```text
A.         carry = total // 10
B.     return "".join(reversed(out))
C.     while i >= 0 or j >= 0 or carry:
D.         out.append(chr(ord("0") + total % 10))
E.     i, j, carry, out = len(a) - 1, len(b) - 1, 0, []
F.         total = carry + (int(a[i]) if i >= 0 else 0) + (int(b[j]) if j >= 0 else 0)
G.         i, j = i - 1, j - 1
H. def add_strings(a, b):
```

*Answers.* D1. `[("a", 2), ("b", 3), ("a", 2)]`; `4` (`a`, `b`, `a`, `aba`). D2. `split(" ")` keeps empty pieces, so the result has extra spaces: `"  world hello  "`. Use `split()`. D3. (a) count characters: at most one letter may have an odd count. (b) runs: a run of length `k` has `k(k + 1)/2` such substrings. (c) `" ".join(s.split())` (runs of spaces). D4. H, E, C, F, G, D, A, B.

#### 7.17 Exercises with answers

**Easy.** (1) *Palindrome Permutation* (D3a). (2) *Ransom Note.* (3) *Length of Last Word.*
**Medium.** (4) *Count Homogeneous Substrings* (D3b, modulo `10⁹ + 7`). (5) *Count and Say* (the `n`-th term).
**Hard.** (6) *Shortest Palindrome* by adding characters in front (a brute force is enough here: find the longest palindromic prefix; Book 7 shows the `O(n)` KMP version).

```python
from collections import Counter

# 1
def can_permute_palindrome(s):
    odd = sum(1 for c in Counter(s).values() if c % 2)
    return odd <= 1
assert can_permute_palindrome("carerac") is True
assert can_permute_palindrome("code") is False

# 3
def length_of_last_word(s):
    words = s.split()
    return len(words[-1]) if words else 0
assert length_of_last_word("   fly me   to   the moon  ") == 4

# 4
def count_homogenous(s):
    total = 0
    for _, k in runs(s):
        total += k * (k + 1) // 2
    return total % (10**9 + 7)
assert count_homogenous("abbcccaa") == 13
assert count_homogenous("xy") == 2

# 5
def count_and_say(n):
    term = "1"
    for _ in range(n - 1):
        term = "".join(f"{k}{ch}" for ch, k in runs(term))   # say each run: count, then digit
    return term
assert [count_and_say(i) for i in range(1, 6)] == ["1", "11", "21", "1211", "111221"]

# 6 (O(n^2) brute force)
def shortest_palindrome(s):
    for end in range(len(s), -1, -1):
        prefix = s[:end]
        if prefix == prefix[::-1]:                    # the longest palindromic prefix
            return s[end:][::-1] + s
    return s
assert shortest_palindrome("aacecaaa") == "aaacecaaa"
assert shortest_palindrome("abcd") == "dcbabcd"
assert shortest_palindrome("") == ""
```

#### 7.18 Interview questions

**Q: Why are strings immutable in Python, and what does it cost you?** It makes them safe to use as dict keys and to share. The cost: every "change" builds a new string. Build with a list and `join`.

**Q: How do you find the longest palindromic substring?** Expand around all `2n − 1` centers. `O(n²)` time, `O(1)` space.

**Q: How do you check if two strings are anagrams?** Compare character counts: a `Counter` or a 26-slot array. `O(n)`.

**Q: How would you parse an integer from a messy string?** In phases with one index: skip spaces, read a sign, read digits, clamp. Never move backward.

**Q: How do you add two huge numbers given as strings?** Digit by digit from the right with a carry; reverse the result.

#### 7.19 The ladder: from basic to advanced

| Rung | Problem | New idea | The question that unlocks it |
|---|---|---|---|
| 1 | Reverse a string | two pointers | "Which two characters swap?" |
| 2 | Valid Anagram | counts | "Does order matter?" |
| 3 | First Unique Character | count, then scan | "What do I need to know before I scan?" |
| 4 | Is Subsequence | greedy matching | "Is matching early ever worse?" |
| 5 | Longest Common Prefix | column by column | "Where does the first difference appear?" |
| 6 | String Compression | runs + read/write | "Can the output overwrite the input safely?" |
| 7 | Add Strings | carry | "Where does school addition start?" |
| 8 | Longest Palindromic Substring | center expansion | "Where is a palindrome symmetric?" |
| 9 | Valid Palindrome II | two cases at the mismatch | "Which character could be deleted?" |
| 10 | String to Integer | phased parsing | "What are the rules, in order?" |
| 11 | Multiply Strings | digit `i × j` lands at `i + j + 1` | "Where does each product land?" |

#### 7.20 Pattern card and problem list

| Part | Content |
|---|---|
| **Signal** | palindrome, anagram, compress, numbers as strings, parse, prefix |
| **Idea** | strings are immutable arrays of small numbers: count them, walk runs, expand centers, carry, parse in phases |
| **Template** | build with a list + `join`; `expand(l, r)`; runs loop; carry loop; phased parsing |
| **Invariant** | expand: `s[l+1:r]` is a palindrome; runs: `s[i:j]` is one block |
| **Traps** | `+=` in loops, even centers, comparing numbers as text, `split(" ")`, the final carry |

| Problem | Difficulty | Hint 1 | Hint 2 |
|---|---|---|---|
| Palindromic Substrings | medium | Count while expanding | `2n − 1` centers |
| Group Anagrams | medium | Counts as a key | Chapter 2 |
| Encode and Decode Strings | medium | Length prefix | Chapter 2 |
| Zigzag Conversion | medium | Row index bounces | Collect per row, then join |
| Decode Ways | medium | Choices at each digit | Dynamic programming (Book 6) |
| Minimum Window Substring | hard | Window + counts | Chapter 5 |

#### 7.21 Recall quiz (close the book)

1. Why is `out += ch` in a loop risky, and what is the fix?
2. Why does `"10" < "9"` hold?
3. How many centers does a string of length `n` have, and why?
4. Write the runs loop from memory.
5. In Multiply Strings, where does the product of digits `i` and `j` land?
6. List the phases of atoi in order.

#### 7.22 Recap

- A string is an **immutable** array of characters; characters are **numbers** (`ord`, `chr`); comparison is **letter by letter**.
- **Build with a list and `join`.** Use `split()` (no argument) for words.
- **Six techniques:** count characters; two pointers; **expand around `2n − 1` centers**; **runs**; **carry** arithmetic; **phased parsing** with one index.
- Many string problems are earlier patterns in disguise: windows, canonical keys, two pointers.

---

## Chapter 8: Matrices and grids

**How to read this chapter.** A grid is a list of rows. Grid problems are rarely about clever algorithms; they are about **coordinates**: knowing exactly which cell you are at, which cells are its neighbors, and where a cell goes when the grid is turned or flipped. **Part A** builds that coordinate thinking from nothing. **Part B** gives five techniques: **coordinate transformations** (rotate, transpose, mirror), **shrinking walls** (spiral order), **record first, apply later** (set zeros, game of life), **staircase search** in a sorted matrix, and **neighbor sweeps** (with diagonal keys). **Part C** is practice. Book 5 turns grids into graphs (islands, shortest paths); the habits you build here carry straight over.

---

### Part A: Understand grids

#### 8.1 What problem does this solve?

Images, game boards, maps, spreadsheets and seating plans are all grids. The typical questions: turn it, read it in a special order, update cells based on their neighbors, find a value, measure a shape.

The common failure is not the idea. It is **mixing up rows and columns, walking off the edge, or overwriting cells you still need**. This chapter gives you a small set of rules that prevent all three.

#### 8.2 Try it first

Fifteen minutes, with a pencil.

> **Warm-up A: Rotate Image.** Rotate `[[1, 2, 3], [4, 5, 6], [7, 8, 9]]` by 90° clockwise **in place**. The result is `[[7, 4, 1], [8, 5, 2], [9, 6, 3]]`. Where does each corner go? Can you describe the move with simpler moves?
>
> **Warm-up B: Spiral Matrix.** Read `[[1, 2, 3, 4], [5, 6, 7, 8], [9, 10, 11, 12]]` in clockwise spiral order: `1 2 3 4 8 12 11 10 9 5 6 7`. What tells you when to turn?

#### 8.3 Grids from nothing

##### Step 1: Rows first, then columns

A grid in Python is a list of rows; each row is a list. Cell `(r, c)` is `grid[r][c]`: **row first, then column**.

```text
            c=0  c=1  c=2  c=3
   r=0  [    1,   2,   3,   4 ]
   r=1  [    5,   6,   7,   8 ]
   r=2  [    9,  10,  11,  12 ]

rows = len(grid) = 3        cols = len(grid[0]) = 4        grid[1][2] = 7
```

Moving **down** increases `r`. Moving **right** increases `c`. Say it as "row, column" every time you index, especially for non-square grids, where swapping them crashes or silently reads the wrong cell.

```python
grid = [[1, 2, 3, 4], [5, 6, 7, 8], [9, 10, 11, 12]]
rows, cols = len(grid), len(grid[0])
assert (rows, cols) == (3, 4)
assert grid[1][2] == 7
assert [grid[r][0] for r in range(rows)] == [1, 5, 9]       # a column
```

##### Step 2: Neighbors are directions

The four neighbors of `(r, c)` are one step up, down, left or right. Write each step as a pair **(change in row, change in column)**:

```text
            (−1, 0)
               ↑
  (0, −1)  ←  (r, c)  →  (0, +1)
               ↓
            (+1, 0)
```

A **direction list** turns four copy-pasted blocks into one loop. A **bounds check** (`0 <= nr < rows and 0 <= nc < cols`) stops you from walking off the edge.

```python
DIRS4 = [(-1, 0), (1, 0), (0, -1), (0, 1)]
DIRS8 = DIRS4 + [(-1, -1), (-1, 1), (1, -1), (1, 1)]    # include diagonals

def neighbors(r, c, rows, cols, dirs=DIRS4):
    for dr, dc in dirs:
        nr, nc = r + dr, c + dc
        if 0 <= nr < rows and 0 <= nc < cols:
            yield nr, nc

assert sorted(neighbors(0, 0, 3, 4)) == [(0, 1), (1, 0)]
assert len(list(neighbors(1, 1, 3, 4))) == 4
assert len(list(neighbors(1, 1, 3, 4, DIRS8))) == 8
```

**Watch out for negative indices.** `grid[-1]` is the **last** row in Python, not an error. Without a bounds check, stepping "up" from row 0 silently reads the bottom row.

##### Step 3: Transformations are coordinate maps

**◆ Cover this. In Warm-up A, cell `(0, 0)` (value 1) ends up at `(0, 2)`. Cell `(0, 2)` (value 3) ends up at `(2, 2)`. Can you find the rule?**

Check every corner of a 3 × 3 grid (`n = 3`):

| value | before `(r, c)` | after rotation | pattern |
|---|---|---|---|
| 1 | (0, 0) | (0, 2) | |
| 3 | (0, 2) | (2, 2) | the old column becomes the new row |
| 9 | (2, 2) | (2, 0) | the new column is `n − 1 − old row` |
| 7 | (2, 0) | (0, 0) | |

So **rotate clockwise: `(r, c) → (c, n − 1 − r)`.** Now split that into two simpler moves:

- **Transpose:** `(r, c) → (c, r)` (flip over the main diagonal).
- **Mirror left-right:** `(r, c) → (r, n − 1 − c)`.

Transpose then mirror: `(r, c) → (c, r) → (c, n − 1 − r)`. That is exactly the rotation. Both moves are easy to do in place with swaps.

| Transformation | Coordinate map | In place by |
|---|---|---|
| transpose | `(r, c) → (c, r)` | swap `m[r][c]` with `m[c][r]` for `c > r` |
| mirror left-right | `(r, c) → (r, n−1−c)` | reverse each row |
| mirror top-bottom | `(r, c) → (n−1−r, c)` | reverse the list of rows |
| rotate 90° clockwise | `(r, c) → (c, n−1−r)` | transpose, then reverse each row |
| rotate 90° counter-clockwise | `(r, c) → (n−1−c, r)` | transpose, then reverse the list of rows |
| rotate 180° | `(r, c) → (n−1−r, n−1−c)` | reverse rows, then reverse each row |

##### Step 4: Lines through the grid have keys

Every cell on one **diagonal** (going down-right) has the same `r − c`. Every cell on one **anti-diagonal** (going down-left) has the same `r + c`.

```text
r − c:        r + c:
 0 −1 −2 −3    0  1  2  3
 1  0 −1 −2    1  2  3  4
 2  1  0 −1    2  3  4  5
```

That turns "cells on the same diagonal" into "cells with the same key", which a dictionary groups instantly (Chapter 2). N-Queens (Book 5) uses exactly this.

##### Step 5: Flattening

A grid with `cols` columns can be read as one long list: cell `(r, c)` is position `r × cols + c`, and position `i` is cell `divmod(i, cols)`. This lets you binary-search a fully sorted matrix as one list, or store cells in a 1D array.

```python
cols = 4
assert 2 * cols + 1 == 9                    # (2, 1) -> 9
assert divmod(9, cols) == (2, 1)            # 9 -> (2, 1)
```

> **The idea in plain words.** Name every cell by `(row, column)`. Neighbors are a list of steps. Turns and flips are rules that move coordinates. Lines through the grid have numeric keys.

**One picture.** A city map with streets (rows) and avenues (columns): "3rd street, 5th avenue". Directions are "one block north", "one block east". Rotating the map just renames every address by a rule.

#### 8.4 The grid toolkit

```python
rows, cols = 2, 3
grid = [[0] * cols for _ in range(rows)]                # CORRECT: separate rows
bad = [[0] * cols] * rows                                # WRONG: the same row twice
bad[0][0] = 5
assert bad == [[5, 0, 0], [5, 0, 0]]

copy = [row[:] for row in grid]                          # copy each row (a deep enough copy)
transposed = [list(col) for col in zip(*[[1, 2, 3], [4, 5, 6]])]
assert transposed == [[1, 4], [2, 5], [3, 6]]
assert sum(sum(row) for row in [[1, 2], [3, 4]]) == 10
assert [row[1] for row in [[1, 2], [3, 4]]] == [2, 4]     # a column
```

| You want | Code |
|---|---|
| an `R × C` grid of zeros | `[[0] * C for _ in range(R)]` |
| a copy | `[row[:] for row in grid]` |
| a column | `[row[c] for row in grid]` |
| the transpose (any shape) | `[list(col) for col in zip(*grid)]` |
| visit every cell | `for r in range(R): for c in range(C):` |
| neighbors | direction list + bounds check |

#### 8.5 Orders of visiting

| Order | Loops |
|---|---|
| row by row (row-major) | `for r: for c:` |
| column by column | `for c: for r:` |
| anti-diagonals | group by `r + c`, or `for k in range(R + C − 1)` and pick the cells with `r + c = k` |
| layer by layer (onion) | shrinking walls (Section 8.7) |

---

### Part B: Five techniques

#### 8.6 Technique 1: transformations in place

```python
def rotate_image(m):
    n = len(m)
    for r in range(n):
        for c in range(r + 1, n):                        # only above the diagonal: each pair once
            m[r][c], m[c][r] = m[c][r], m[r][c]          # transpose
    for row in m:
        row.reverse()                                    # mirror left-right

m = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]
rotate_image(m)
assert m == [[7, 4, 1], [8, 5, 2], [9, 6, 3]]
m = [[5, 1, 9, 11], [2, 4, 8, 10], [13, 3, 6, 7], [15, 14, 12, 16]]
rotate_image(m)
assert m == [[15, 13, 2, 5], [14, 3, 4, 1], [12, 6, 8, 9], [16, 7, 10, 11]]
```

```text
original      transposed     each row reversed
1 2 3         1 4 7          7 4 1
4 5 6    →    2 5 8     →    8 5 2
7 8 9         3 6 9          9 6 3
```

**Why `c` starts at `r + 1`.** Swapping `(r, c)` with `(c, r)` for **every** pair would swap each pair twice, undoing the transpose. Only the cells above the diagonal are swapped, once each.

**When to use:** "rotate", "flip", "transpose", "mirror", "in place". Find the coordinate map first (Step 3), then build it from the in-place moves in the table.

#### 8.7 Technique 2: shrinking walls (spiral order)

**Build it from nothing.** Think of four walls around the part of the grid you have not read yet: `top`, `bottom`, `left`, `right`. Reading the spiral is:

1. Walk along the **top** row from `left` to `right`. That row is done: move the top wall down.
2. Walk down the **right** column from `top` to `bottom`. Done: move the right wall left.
3. Walk along the **bottom** row from `right` to `left`. Done: move the bottom wall up.
4. Walk up the **left** column from `bottom` to `top`. Done: move the left wall right.
5. Repeat while there is still space between the walls.

```text
step 1: top row        step 2: right col      step 3: bottom row     step 4: left col
→ → → →                . . . .                . . . .                . . . .
. . . .                . . . ↓                . . . .                ↑ . . .
. . . .                . . . ↓                ← ← ← .                . . . .
```

**◆ Cover this. What can go wrong when only one row or one column is left?** Step 3 would read that row a **second** time, backward (or step 4 would re-read a column). So check that the walls have not crossed before steps 3 and 4.

```python
def spiral_order(m):
    if not m:
        return []
    top, bottom, left, right = 0, len(m) - 1, 0, len(m[0]) - 1
    out = []
    while top <= bottom and left <= right:
        for c in range(left, right + 1):
            out.append(m[top][c])
        top += 1
        for r in range(top, bottom + 1):
            out.append(m[r][right])
        right -= 1
        if top <= bottom:                                # a row is still left
            for c in range(right, left - 1, -1):
                out.append(m[bottom][c])
            bottom -= 1
        if left <= right:                                # a column is still left
            for r in range(bottom, top - 1, -1):
                out.append(m[r][left])
            left += 1
    return out

assert spiral_order([[1, 2, 3, 4], [5, 6, 7, 8], [9, 10, 11, 12]]) == [1, 2, 3, 4, 8, 12, 11, 10, 9, 5, 6, 7]
assert spiral_order([[1, 2, 3], [4, 5, 6], [7, 8, 9]]) == [1, 2, 3, 6, 9, 8, 7, 4, 5]
assert spiral_order([[1], [2], [3]]) == [1, 2, 3]
assert spiral_order([[1, 2, 3]]) == [1, 2, 3]
```

**Trace** for the 3 × 4 grid:

| pass | read | walls after (top, bottom, left, right) |
|---|---|---|
| top row | 1 2 3 4 | (1, 2, 0, 3) |
| right column | 8 12 | (1, 2, 0, 2) |
| bottom row | 11 10 9 | (1, 1, 0, 2) |
| left column | 5 | (1, 1, 1, 2) |
| top row | 6 7 | (2, 1, 1, 2) |
| right column | (range 2..1 is empty) | (2, 1, 1, 1) |
| bottom row | skipped: `top > bottom` | |
| left column | `range(1, 1, −1)` is empty | (2, 1, 2, 1) |

The loop ends because `top > bottom`. **Invariant:** the walls enclose exactly the cells not yet read.

#### 8.8 Technique 3: record first, apply later

**Problem: Set Matrix Zeroes.** If a cell is `0`, set its entire row and column to `0`.

**◆ Cover this. What goes wrong if you zero rows and columns as soon as you find a zero, while still scanning?** The zeros you just wrote look like *original* zeros later in the scan, and they spread to rows and columns that should not change.

**The rule: first record what must change, then apply.**

```python
def set_zeroes(m):
    zero_rows, zero_cols = set(), set()
    for r, row in enumerate(m):
        for c, v in enumerate(row):
            if v == 0:
                zero_rows.add(r)
                zero_cols.add(c)
    for r in range(len(m)):
        for c in range(len(m[0])):
            if r in zero_rows or c in zero_cols:
                m[r][c] = 0

g = [[1, 1, 1], [1, 0, 1], [1, 1, 1]]
set_zeroes(g)
assert g == [[1, 0, 1], [0, 0, 0], [1, 0, 1]]
```

`O(R × C)` time, `O(R + C)` space. **In `O(1)` extra space:** use the **first row and first column as the record**, and remember separately whether they themselves had a zero.

```python
def set_zeroes_constant_space(m):
    rows, cols = len(m), len(m[0])
    first_row_zero = any(m[0][c] == 0 for c in range(cols))
    first_col_zero = any(m[r][0] == 0 for r in range(rows))
    for r in range(1, rows):
        for c in range(1, cols):
            if m[r][c] == 0:
                m[r][0] = 0                              # mark the row in column 0
                m[0][c] = 0                              # mark the column in row 0
    for r in range(1, rows):
        for c in range(1, cols):
            if m[r][0] == 0 or m[0][c] == 0:
                m[r][c] = 0
    if first_row_zero:
        for c in range(cols):
            m[0][c] = 0
    if first_col_zero:
        for r in range(rows):
            m[r][0] = 0

g = [[0, 1, 2, 0], [3, 4, 5, 2], [1, 3, 1, 5]]
set_zeroes_constant_space(g)
assert g == [[0, 0, 0, 0], [0, 4, 5, 0], [0, 3, 1, 0]]
```

**Game of Life** is the same principle: every cell's next state depends on the **old** states of its neighbors. Either work on a copy, or **encode both states in one cell** so the old state is still readable: `2` = "was alive, will die", `3` = "was dead, will live". A cell was alive if its value is `1` or `2`.

```python
def game_of_life(board):
    rows, cols = len(board), len(board[0])
    for r in range(rows):
        for c in range(cols):
            alive = sum(1 for nr, nc in neighbors(r, c, rows, cols, DIRS8) if board[nr][nc] in (1, 2))
            if board[r][c] == 1 and (alive < 2 or alive > 3):
                board[r][c] = 2                          # alive now, dead next
            elif board[r][c] == 0 and alive == 3:
                board[r][c] = 3                          # dead now, alive next
    for r in range(rows):
        for c in range(cols):
            board[r][c] = 1 if board[r][c] in (1, 3) else 0

b = [[0, 1, 0], [0, 0, 1], [1, 1, 1], [0, 0, 0]]
game_of_life(b)
assert b == [[0, 0, 0], [1, 0, 1], [0, 1, 1], [0, 1, 0]]
```

#### 8.9 Technique 4: staircase search in a sorted matrix

**Problem: Search a 2D Matrix II.** Each row is sorted left to right; each column is sorted top to bottom. Is `target` present?

**Build it.** Start at the **top-right** corner. Everything to its left in the row is smaller; everything below it in the column is larger. So one comparison tells you a whole row or column is useless:

- If the value is **too big**, the whole **column** below it is even bigger: move **left**.
- If it is **too small**, the whole **row** to its left is even smaller: move **down**.

This is two pointers (Chapter 4) on a grid: each step discards a row or a column.

```python
def search_matrix_sorted(m, target):
    if not m or not m[0]:
        return False
    r, c = 0, len(m[0]) - 1
    while r < len(m) and c >= 0:
        v = m[r][c]
        if v == target:
            return True
        if v > target:
            c -= 1                                       # this column is too big below here
        else:
            r += 1                                       # this row is too small to the left
    return False

grid = [[1, 4, 7, 11, 15], [2, 5, 8, 12, 19], [3, 6, 9, 16, 22], [10, 13, 14, 17, 24], [18, 21, 23, 26, 30]]
assert search_matrix_sorted(grid, 5) is True
assert search_matrix_sorted(grid, 20) is False
assert search_matrix_sorted([[]], 1) is False
```

`O(R + C)`. Starting at the top-left would not work: both moves (right and down) increase the value, so a comparison cannot tell you which way to go. **Pick a corner where the two directions disagree.**

If the matrix is **fully sorted** (each row starts after the previous row ends), flatten it and binary-search positions `0 .. R·C − 1` (Book 3).

#### 8.10 Technique 5: neighbor sweeps and diagonal keys

**Island Perimeter.** Land cells are `1`, water `0`; there is one island. Its perimeter?

**Think.** Each land cell has 4 edges. Every edge shared with another land cell is not on the perimeter, and each shared edge removes 2 from the total (one from each cell). Count shared edges by looking only **up** and **left**, so each one is counted once.

```python
def island_perimeter(grid):
    p = 0
    for r in range(len(grid)):
        for c in range(len(grid[0])):
            if grid[r][c] == 1:
                p += 4
                if r > 0 and grid[r - 1][c] == 1:
                    p -= 2                               # shared edge with the cell above
                if c > 0 and grid[r][c - 1] == 1:
                    p -= 2                               # shared edge with the cell to the left
    return p

assert island_perimeter([[0, 1, 0, 0], [1, 1, 1, 0], [0, 1, 0, 0], [1, 1, 0, 0]]) == 16
assert island_perimeter([[1]]) == 4
assert island_perimeter([[1, 0]]) == 4
```

**Diagonal Traverse (zigzag).** Group cells by `r + c` (Step 4); output the groups in order, reversing every other one.

```python
from collections import defaultdict

def find_diagonal_order(m):
    if not m:
        return []
    groups = defaultdict(list)
    for r in range(len(m)):
        for c in range(len(m[0])):
            groups[r + c].append(m[r][c])                # in each group, r increases
    out = []
    for k in range(len(m) + len(m[0]) - 1):
        out.extend(reversed(groups[k]) if k % 2 == 0 else groups[k])   # even k goes upward
    return out

assert find_diagonal_order([[1, 2, 3], [4, 5, 6], [7, 8, 9]]) == [1, 2, 4, 7, 5, 3, 6, 8, 9]
assert find_diagonal_order([[1, 2], [3, 4]]) == [1, 2, 3, 4]
```

**Toeplitz Matrix** (every down-right diagonal has equal values): each cell must equal its up-left neighbor, because they share the key `r − c`.

```python
def is_toeplitz(m):
    return all(m[r][c] == m[r - 1][c - 1]
               for r in range(1, len(m)) for c in range(1, len(m[0])))

assert is_toeplitz([[1, 2, 3, 4], [5, 1, 2, 3], [9, 5, 1, 2]]) is True
assert is_toeplitz([[1, 2], [2, 2]]) is False
```

#### 8.11 Choosing a technique

| The problem says... | Technique |
|---|---|
| "rotate", "flip", "transpose", "mirror" | coordinate map, then in-place moves |
| "spiral", "layer by layer", "clockwise order" | shrinking walls |
| "set row and column", "next state from neighbors" | record first, apply later (or encode two states) |
| rows **and** columns sorted, "search" | staircase from the top-right |
| fully sorted matrix | flatten + binary search |
| "perimeter", "count neighbors", "adjacent cells" | neighbor sweep with a direction list |
| "diagonal", "same diagonal", "zigzag" | keys `r − c` / `r + c` |
| "islands", "regions", "shortest path in a grid" | BFS / DFS (Book 5) |

```text
Is the grid being TURNED or FLIPPED?        → coordinate map
Read it in a special ORDER?                 → walls (spiral) or keys (diagonals)
New values DEPEND on old ones?              → record first / encode two states
Searching for a VALUE in sorted rows/cols?  → staircase
Looking at each cell's NEIGHBORS?           → direction list + bounds check
```

---

### Part C: Practice

#### 8.12 Worked problems, with the thinking written out

##### Problem 1: Spiral Matrix II (fill instead of read)

**Restate.** Build an `n × n` matrix filled with `1 .. n²` in spiral order.

**Think.** The same walls; write instead of read.

```python
def generate_matrix(n):
    m = [[0] * n for _ in range(n)]
    top, bottom, left, right = 0, n - 1, 0, n - 1
    k = 1
    while top <= bottom and left <= right:
        for c in range(left, right + 1):
            m[top][c] = k
            k += 1
        top += 1
        for r in range(top, bottom + 1):
            m[r][right] = k
            k += 1
        right -= 1
        if top <= bottom:
            for c in range(right, left - 1, -1):
                m[bottom][c] = k
                k += 1
            bottom -= 1
        if left <= right:
            for r in range(bottom, top - 1, -1):
                m[r][left] = k
                k += 1
            left += 1
    return m

assert generate_matrix(3) == [[1, 2, 3], [8, 9, 4], [7, 6, 5]]
assert generate_matrix(1) == [[1]]
assert generate_matrix(2) == [[1, 2], [4, 3]]
```

##### Problem 2: Transpose a rectangular matrix

**Think.** In place only works for square grids (the shape changes). Build a new grid: the new cell `(c, r)` gets the old cell `(r, c)`.

```python
def transpose(m):
    rows, cols = len(m), len(m[0])
    return [[m[r][c] for r in range(rows)] for c in range(cols)]

assert transpose([[1, 2, 3], [4, 5, 6]]) == [[1, 4], [2, 5], [3, 6]]
assert transpose([[1]]) == [[1]]
```

##### Problem 3: Search a fully sorted matrix

```python
def search_matrix_flat(m, target):
    if not m or not m[0]:
        return False
    rows, cols = len(m), len(m[0])
    lo, hi = 0, rows * cols - 1
    while lo <= hi:
        mid = (lo + hi) // 2
        v = m[mid // cols][mid % cols]                   # position -> (row, column)
        if v == target:
            return True
        if v < target:
            lo = mid + 1
        else:
            hi = mid - 1
    return False

grid = [[1, 3, 5, 7], [10, 11, 16, 20], [23, 30, 34, 60]]
assert search_matrix_flat(grid, 3) is True
assert search_matrix_flat(grid, 13) is False
```

##### Problem 4: Count live neighbors (the building block of many simulations)

```python
def live_neighbors(board, r, c):
    rows, cols = len(board), len(board[0])
    return sum(board[nr][nc] for nr, nc in neighbors(r, c, rows, cols, DIRS8))

board = [[1, 1, 0], [0, 1, 0], [1, 0, 0]]
assert live_neighbors(board, 1, 1) == 3
assert live_neighbors(board, 0, 0) == 2
```

#### 8.13 Variations: what changes in a new problem

| Variation | What changes |
|---|---|
| Rotate counter-clockwise | transpose, then reverse the list of rows |
| Rotate a rectangular grid | build a new grid with `(r, c) → (c, R − 1 − r)` |
| Spiral counter-clockwise | the order of the four walks |
| 4 vs 8 neighbors | the direction list |
| Game of Life on an infinite board | store live cells in a set of `(r, c)` |
| Search a matrix sorted only by rows | binary search each row, `O(R log C)` |

#### 8.14 Mistakes, with inputs that expose them

| Mistake | Failing input | What goes wrong |
|---|---|---|
| `[[0] * C] * R` | any write | every row changes together |
| Swapping rows and columns | a 3 × 4 grid | `IndexError` or the wrong cells |
| No bounds check | neighbors of `(0, 0)` | `grid[-1]` silently reads the last row |
| Transposing every pair | swap for all `c` instead of `c > r` | the grid returns to its original |
| No `top <= bottom` / `left <= right` checks | spiral of `[[1, 2, 3]]` | `2` and `1` are read twice |
| Zeroing while scanning | `[[1, 0], [1, 1]]` | zeros spread to the wrong rows |
| Staircase from the top-left | any sorted matrix | both moves increase the value: no decision possible |
| Reading new states in Game of Life | updating `board` directly | neighbors see the next state too early |

#### 8.15 Logic-building drills

**D1. Predict.** Rotate `[[1, 2], [3, 4]]` clockwise. Then counter-clockwise.
**D2. Coordinates.** In a 4 × 4 grid, where does `(1, 3)` go under a clockwise rotation? Under a top-bottom mirror?
**D3. Spot the bug.**

```python
def spiral_bad(m):
    top, bottom, left, right = 0, len(m) - 1, 0, len(m[0]) - 1
    out = []
    while top <= bottom and left <= right:
        out += [m[top][c] for c in range(left, right + 1)]; top += 1
        out += [m[r][right] for r in range(top, bottom + 1)]; right -= 1
        out += [m[bottom][c] for c in range(right, left - 1, -1)]; bottom -= 1
        out += [m[r][left] for r in range(bottom, top - 1, -1)]; left += 1
    return out
```

What does it return for `[[1, 2, 3]]`?
**D4. Rearrange** to build `rotate_image`:

```text
A.     for row in m:
B.             m[r][c], m[c][r] = m[c][r], m[r][c]
C.         row.reverse()
D.     n = len(m)
E. def rotate_image(m):
F.         for c in range(r + 1, n):
G.     for r in range(n):
```

*Answers.* D1. Clockwise: `[[3, 1], [4, 2]]`. Counter-clockwise: `[[2, 4], [1, 3]]`. D2. Clockwise: `(r, c) → (c, n − 1 − r) = (3, 2)`. Top-bottom mirror: `(n − 1 − r, c) = (2, 3)`. D3. `[1, 2, 3, 2, 1]`. The top walk reads `1, 2, 3` and sets `top = 1`, which is already past `bottom = 0`. The right walk is empty and sets `right = 1`. Without a guard, the bottom walk still reads row 0 backward from column 1: `2, 1`. The guards `if top <= bottom` and `if left <= right` prevent this. D4. E, D, G, F, B, A, C.

#### 8.16 Exercises with answers

**Easy.** (1) *Flipping an Image* (reverse each row, then invert `0 ↔ 1`). (2) *Matrix Diagonal Sum* (both diagonals; do not count the center twice).
**Medium.** (3) *Rotate a rectangular matrix clockwise* (new grid). (4) *Rotating the Box* (preview: let stones fall right, then rotate).
**Hard.** (5) *Spiral Matrix III* (walk a spiral from a starting cell, staying in bounds when you record).

```python
# 1
def flip_and_invert(image):
    return [[1 - v for v in reversed(row)] for row in image]
assert flip_and_invert([[1, 1, 0], [1, 0, 1], [0, 0, 0]]) == [[1, 0, 0], [0, 1, 0], [1, 1, 1]]

# 2
def diagonal_sum(m):
    n = len(m)
    total = sum(m[i][i] + m[i][n - 1 - i] for i in range(n))
    return total - (m[n // 2][n // 2] if n % 2 else 0)      # the center was counted twice
assert diagonal_sum([[1, 2, 3], [4, 5, 6], [7, 8, 9]]) == 25
assert diagonal_sum([[1, 1], [1, 1]]) == 4

# 3
def rotate_rect(m):
    rows, cols = len(m), len(m[0])
    out = [[0] * rows for _ in range(cols)]
    for r in range(rows):
        for c in range(cols):
            out[c][rows - 1 - r] = m[r][c]
    return out
assert rotate_rect([[1, 2, 3], [4, 5, 6]]) == [[4, 1], [5, 2], [6, 3]]

# 5: walk east, south, west, north with step lengths 1, 1, 2, 2, 3, 3, ...
def spiral_matrix_iii(rows, cols, r, c):
    out = [[r, c]]
    dirs = [(0, 1), (1, 0), (0, -1), (-1, 0)]
    step, d = 1, 0
    while len(out) < rows * cols:
        for _ in range(2):                                   # each length is used twice
            dr, dc = dirs[d]
            for _ in range(step):
                r, c = r + dr, c + dc
                if 0 <= r < rows and 0 <= c < cols:
                    out.append([r, c])
            d = (d + 1) % 4
        step += 1
    return out

assert spiral_matrix_iii(1, 4, 0, 0) == [[0, 0], [0, 1], [0, 2], [0, 3]]
assert len(spiral_matrix_iii(5, 6, 1, 4)) == 30
```

(5) The walk leaves the grid and comes back. Only cells inside the bounds are recorded. The step lengths grow `1, 1, 2, 2, 3, 3, ...` because each pair of turns (east+south, then west+north) needs one more step to go around the previous ring.

#### 8.17 Interview questions

**Q: How do you rotate a matrix in place?** Transpose (swap `(r, c)` with `(c, r)` for `c > r`), then reverse each row. `O(n²)` time, `O(1)` space.

**Q: How do you avoid walking off the grid?** A direction list and the check `0 <= nr < rows and 0 <= nc < cols` before reading.

**Q: How do you update cells that depend on their neighbors' old values?** Record first, or work on a copy, or encode the old and new states in one cell.

**Q: How do you search a matrix with sorted rows and columns?** Start at the top-right; move left if too big, down if too small. `O(R + C)`.

**Q: How do you identify cells on the same diagonal?** They share `r − c` (down-right diagonals) or `r + c` (anti-diagonals).

#### 8.18 The ladder: from basic to advanced

| Rung | Problem | New idea | The question that unlocks it |
|---|---|---|---|
| 1 | Transpose | `(r, c) → (c, r)` | "Where does each cell go?" |
| 2 | Flipping an Image | reverse each row | "Which coordinate changes?" |
| 3 | Rotate Image | transpose + mirror | "Can I build this from two simple moves?" |
| 4 | Island Perimeter | neighbor counting | "How do shared edges change the total?" |
| 5 | Spiral Matrix | shrinking walls | "When do I turn, and when do I stop?" |
| 6 | Diagonal Traverse | `r + c` keys | "What do cells on one diagonal share?" |
| 7 | Search a 2D Matrix II | staircase | "Which corner gives a decision?" |
| 8 | Set Matrix Zeroes | record first | "Am I reading values I already changed?" |
| 9 | Game of Life | encode two states | "How do I keep the old state readable?" |
| 10 | Spiral Matrix III | walk with growing steps, record only inside | "Can the walk leave the grid?" |

#### 8.19 Pattern card and problem list

| Part | Content |
|---|---|
| **Signal** | rotate/flip; spiral; neighbors; sorted rows and columns; diagonals |
| **Idea** | think in coordinates: maps for turns, walls for orders, directions for neighbors, keys for diagonals |
| **Template** | `for dr, dc in DIRS: nr, nc = r + dr, c + dc; if 0 <= nr < R and 0 <= nc < C: ...` |
| **Invariant** | spiral: the walls enclose exactly the unread cells |
| **Traps** | shared rows; rows vs columns; negative indices; double transpose; reading updated cells |

| Problem | Difficulty | Hint 1 | Hint 2 |
|---|---|---|---|
| Valid Sudoku | medium | Sets per row, column, box | Chapter 2 |
| Rotate Image | medium | Coordinate map | Transpose + reverse rows |
| Spiral Matrix | medium | Four walls | Guards before the last two walks |
| Set Matrix Zeroes | medium | Record first | First row and column as the record |
| Game of Life | medium | Encode two states | Count with `DIRS8` |
| Number of Islands | medium | Flood each island | Book 5 |

#### 8.20 Recall quiz (close the book)

1. Write the clockwise rotation as a coordinate map, then as two in-place moves.
2. Why does the transpose loop start `c` at `r + 1`?
3. What do the four walls represent in spiral order, and why are two guards needed?
4. Why must you record zeros before applying them?
5. Why does the staircase start at the top-right and not the top-left?
6. Which key do cells on the same anti-diagonal share?

#### 8.21 Recap

- `grid[r][c]`: **row first**. Build with a comprehension. Copy with `[row[:] for row in grid]`.
- **Neighbors** = a direction list + a bounds check (remember: negative indices do not raise errors).
- **Turns and flips** are coordinate maps; clockwise rotation = transpose + reverse rows.
- **Spiral** = shrinking walls with two guards. **Diagonals** = keys `r − c`, `r + c`.
- **Record first, apply later** when new values depend on old ones. **Staircase** from a corner where the two directions disagree.

---

## Chapter 9: Mixed review, the Level 1 test, and the cheat sheet

### 9.1 The decision guide

| The problem asks for... | First idea | Chapter |
|---|---|---|
| pair/triple sum, unsorted | hash map | 2 |
| pair sum, sorted, `O(1)` space | two pointers | 4 |
| count/group/dedupe | `Counter`/set/dict | 2 |
| longest/shortest contiguous part with a rule | sliding window | 5 |
| subarray sum with negatives | prefix sums + hash map | 6 |
| many range queries | prefix sums | 6 |
| many range updates | difference array | 6 |
| overlapping / closest / merge | sort first | 3 |
| in-place filter/partition | read/write pointers | 1 |
| palindromes | expand around the center | 7 |
| matrix rotate/spiral | transpose, boundaries | 8 |

### 9.2 Mixed review: 20 unlabeled problems

For each, name the **pattern**, the **brute-force shape** (Book 1), and the **upgrade move**. Do not solve.

1. Count pairs `(i, j)` with `nums[i] + nums[j] == target`, unsorted.
2. Longest substring with all distinct characters.
3. Remove all copies of a value from an array in place.
4. Merge overlapping bookings.
5. Does a sorted list contain two numbers summing to `t`, using `O(1)` space?
6. Number of subarrays with product less than `k` (positives).
7. Sum of any rectangle of a fixed grid, many queries.
8. Group strings that are shifts of one another.
9. Longest run of ones after flipping at most `k` zeros.
10. Smallest window containing all letters of a pattern.
11. Number of subarrays whose sum is divisible by `k` (negatives allowed).
12. Does the string become a palindrome after deleting one character?
13. Rotate a list right by `k` in place.
14. Find all duplicates in `1..n` using `O(1)` extra space.
15. Maximum sum of a contiguous subarray.
16. Count the pairs of days whose temperature difference is exactly `k`.
17. Add range increments to an array, many times, then print it.
18. Longest palindromic substring.
19. The three numbers closest to a target sum.
20. Is one string a subsequence of another?

#### Answers

| # | Pattern | Shape | Move |
|---|---|---|---|
| 1 | hash map count | pair | Remember |
| 2 | variable window | subarray | Squeeze |
| 3 | read/write pointers | simulate | Squeeze |
| 4 | sort + sweep | simulate | Order |
| 5 | two pointers | pair | Squeeze (sorted) |
| 6 | variable window | subarray | Squeeze |
| 7 | 2D prefix sums | subarray | Precompute |
| 8 | canonical key + dict | simulate | Remember |
| 9 | window with a budget | subarray | Squeeze |
| 10 | window + `missing` counts | subarray | Squeeze |
| 11 | prefix mod + counter | subarray | Remember + Precompute |
| 12 | two pointers, two cases | simulate | Squeeze |
| 13 | three reversals | simulate | (trick) |
| 14 | array as hash table | pair | Remember |
| 15 | Kadane | subarray | Cache |
| 16 | set/counter lookup of `x ± k` | pair | Remember |
| 17 | difference array | simulate | Precompute |
| 18 | expand around the center | subarray | Squeeze |
| 19 | sort + two pointers | triple | Order + Squeeze |
| 20 | two pointers (two strings) | subsequence | Squeeze |

### 9.3 Flashcards

| Front | Back |
|---|---|
| Invariant of read/write pointers | `a[:w]` is the answer so far |
| Why fill from the back when merging? | The free space is at the back, so nothing unread is overwritten |
| Kadane in one line | `cur = max(x, cur + x)` |
| Two Sum rule on insertion | Check first, then insert |
| Canonical key for anagrams | sorted letters or a 26-count tuple |
| Why can two pointers discard an end? | That value can never pair with anything remaining |
| 3Sum reduces to | Two Sum II after sorting and fixing one |
| Maximize window template | Expand, shrink while invalid, record |
| Minimize window template | Expand, while valid: record and shrink |
| Why `while` not `if` | one addition may require several removals |
| `exactly(K)` | `atMost(K) - atMost(K - 1)` |
| Window fails when | validity is not monotonic (negatives with sums) |
| Subarray sum = difference of | two prefixes |
| Seed for prefix + dict | `{0: 1}` (the empty prefix) |
| Longest subarray: store | the first index of each prefix |
| Range add in `O(1)` | `diff[l] += v; diff[r + 1] -= v` |
| 2D region sum | `P[r2+1][c2+1] - P[r1][c2+1] - P[r2+1][c1] + P[r1][c1]` |
| Palindrome centers | `2n - 1` |
| Rotate clockwise | transpose, then reverse each row |
| Staircase search starts | top-right |

### 9.4 The Level 1 test

**Time:** about 2.5 hours. No notes, no hints.

**Part A: Templates from memory** (write each, explain the invariant):
1. read/write pointer filter; 2. Two Sum with a hash map; 3. opposite-ends two pointers for a sorted pair sum; 4. variable window (maximize); 5. prefix sum + hash map; 6. expand around the center.

**Part B: Trace.**

*B1.*

```python
def f(nums):
    w = 0
    for r in range(len(nums)):
        if r == 0 or nums[r] != nums[r - 1]:
            nums[w] = nums[r]
            w += 1
    return w
a = [1, 1, 2, 2, 2, 3]
print(f(a), a)
```

*B2.*

```python
def g(s):
    last = {}
    left = best = 0
    for right, ch in enumerate(s):
        if ch in last and last[ch] >= left:
            left = last[ch] + 1
        last[ch] = right
        best = max(best, right - left + 1)
    return best
print(g("abcabcbb"))
```

**Part C: Six unseen problems.** 4 of 6 alone, 25 minutes for easy, 45 for medium.

| # | Problem | Level |
|---|---|---|
| C1 | **Contains Nearby Duplicate.** Return `True` if two equal values lie within distance `k` of each other. | easy |
| C2 | **Subarray Product Less Than K.** Count contiguous subarrays of positive integers whose product is `< k`. | medium |
| C3 | **Find All Anagrams in a String.** Return the start indices of every anagram of `p` in `s`. | medium |
| C4 | **3Sum Closest.** Return the sum of three numbers closest to a target. | medium |
| C5 | **Maximum Size Subarray Sum Equals k.** Return the length of the longest subarray with sum `k` (negatives allowed), or `0`. | medium |
| C6 | **Longest Mountain.** A mountain is a subarray that strictly rises then strictly falls, with length ≥ 3. Return the longest, or `0`. | medium |

**Staged hints:**

| # | Hint 1 | Hint 2 | Hint 3 |
|---|---|---|---|
| C1 | Only the last `k` items matter | A set of the last `k` | Remove the item that falls out |
| C2 | Positives make the product monotonic | Variable window | Add `right - left + 1` per step |
| C3 | The window has fixed size `len(p)` | Compare counters | Delete zero counts |
| C4 | Sort | Fix one, two pointers | Track the best distance |
| C5 | Negatives, so no window | Prefix sums | Store the first index of each prefix |
| C6 | Find peaks | Expand left and right | Jump past the descent |

**Solutions (after your attempt).**

```python
from collections import Counter

# C1
def contains_nearby_duplicate(nums, k):
    seen = set()
    for i, x in enumerate(nums):
        if x in seen:
            return True
        seen.add(x)
        if i >= k:
            seen.remove(nums[i - k])
    return False

assert contains_nearby_duplicate([1, 2, 3, 1], 3) is True
assert contains_nearby_duplicate([1, 0, 1, 1], 1) is True
assert contains_nearby_duplicate([1, 2, 3, 1, 2, 3], 2) is False

# C2
def num_subarray_product_less_than_k(nums, k):
    if k <= 1:
        return 0
    prod, left, count = 1, 0, 0
    for right, x in enumerate(nums):
        prod *= x
        while prod >= k:
            prod //= nums[left]
            left += 1
        count += right - left + 1
    return count

assert num_subarray_product_less_than_k([10, 5, 2, 6], 100) == 8
assert num_subarray_product_less_than_k([1, 2, 3], 0) == 0

# C3
def find_anagrams(s, p):
    need = Counter(p)
    window = Counter()
    k = len(p)
    out = []
    for right, ch in enumerate(s):
        window[ch] += 1
        if right >= k:
            old = s[right - k]
            window[old] -= 1
            if window[old] == 0:
                del window[old]
        if window == need:
            out.append(right - k + 1)
    return out

assert find_anagrams("cbaebabacd", "abc") == [0, 6]
assert find_anagrams("abab", "ab") == [0, 1, 2]

# C4
def three_sum_closest_test(nums, target):
    nums = sorted(nums)
    best = nums[0] + nums[1] + nums[2]
    for i in range(len(nums) - 2):
        left, right = i + 1, len(nums) - 1
        while left < right:
            s = nums[i] + nums[left] + nums[right]
            if abs(s - target) < abs(best - target):
                best = s
            if s < target:
                left += 1
            elif s > target:
                right -= 1
            else:
                return s
    return best

assert three_sum_closest_test([-1, 2, 1, -4], 1) == 2

# C5
def max_len_sum_k(nums, k):
    first = {0: -1}
    s = best = 0
    for i, x in enumerate(nums):
        s += x
        if s - k in first:
            best = max(best, i - first[s - k])
        if s not in first:
            first[s] = i
    return best

assert max_len_sum_k([1, -1, 5, -2, 3], 3) == 4
assert max_len_sum_k([-2, -1, 2, 1], 1) == 2

# C6
def longest_mountain(a):
    n, best, i = len(a), 0, 1
    while i < n - 1:
        if a[i - 1] < a[i] > a[i + 1]:
            left = i - 1
            while left > 0 and a[left - 1] < a[left]:
                left -= 1
            right = i + 1
            while right < n - 1 and a[right] > a[right + 1]:
                right += 1
            best = max(best, right - left + 1)
            i = right
        else:
            i += 1
    return best

assert longest_mountain([2, 1, 4, 7, 3, 2, 5]) == 5
assert longest_mountain([2, 2, 2]) == 0
```

*Part B answers.* B1: it prints `3 [1, 2, 3, 2, 2, 3]`. The write pointer keeps one item per run of equal values (`1`, `2`, `3`), so it returns `3`. The slots after `w` still hold leftover values, which is why callers use only `nums[:w]`. B2: `3` (the window `"abc"`).

**Scoring.**

| Result | Action |
|---|---|
| Part A all from memory, Part B right, Part C ≥ 4 of 6 | **Pass.** Go to Book 3. |
| Part A weak | Redo the pattern cards and template sprints |
| Part B weak | Redo Book 1, Chapter 2 |
| Part C < 4 | Redo the exercises of the failed patterns, then retest with fresh problems |

### 9.5 The cheat sheet

**Arrays:** read/write pointers; back to front; Kadane `cur = max(x, cur + x)`; array as hash table.
**Hashing:** seen / count / index / group; check then insert; canonical keys; meet in the middle.
**Sorting:** sort, then look next door; intervals by start.
**Two pointers:** opposite ends (sorted, discard one end), read/write, two sequences; `k`-sum = fix + squeeze.
**Window:** expand, check, shrink with `while`, record; atMost trick; fails with negatives.
**Prefix sums:** subarray = difference of two prefixes; seed `{0: ...}`; difference array for updates.
**Strings:** `join`; expand around `2n - 1` centers; carry loops.
**Grids:** `[r][c]`; transpose + reverse rows; shrinking walls; staircase; direction list.

### 9.6 What comes next

Book 3 (stacks, queues, linked lists, recursion, binary search, sorting) is Level 2. Keep the daily blocks and the review calendar from `00-dsa-roadmap.md`, and repeat this mixed review in a week.

---

## Chapter 10: Recognition training and the problem bank

### 10.1 Why this matters

Understanding a pattern is not the same as **recognizing** it in a new problem. Experts see a problem and the pattern comes to mind within seconds, because they have stored hundreds of problems as **chunks**: a wording, a shape, and a solution idea, tied together. You build chunks by seeing many variations *with the reasoning attached*, then retrieving them under time pressure.

This chapter is that training. It has four parts:

1. **The ledger:** every problem from this book as *brute force → what it repeats → upgrade → final cost*, so you can rehearse the thinking, not just the answer.
2. **Look-alikes:** pairs of problems that sound the same but need different tools.
3. **Signal drill:** 30 new statements to classify in 30 seconds each.
4. **Extra problems:** six more, solved from brute force to optimized.

### 10.2 Try it first

Without looking back, write down for **Two Sum**, **Longest Substring Without Repeating Characters**, and **Subarray Sum Equals K**: (a) the brute force and its cost, (b) what it repeats, (c) the upgrade, (d) the final cost. Then compare with the ledger below. Where you hesitated is where the pattern is not yet a chunk.

### 10.3 The ledger: brute force to optimized

Read a row by covering the right-hand columns and predicting them.

| Problem | Brute force (shape, cost) | What it repeats | Upgrade | Final cost |
|---|---|---|---|---|
| Move Zeroes | build a new list, `O(n)` space | needs a new list | read/write pointers | `O(n)` time, `O(1)` space |
| Remove Duplicates (sorted) | `list.remove` in a loop, `O(n²)` | shifting after each removal | read/write pointers | `O(n)` |
| Merge Sorted Array | append and `sort`, `O((m+n) log)` | ignores sortedness | fill from the back | `O(m+n)` |
| Rotate Array | slice and concatenate, `O(n)` space | needs a copy | three reversals | `O(n)`, `O(1)` space |
| Maximum Subarray | every start/end, `O(n²)` | re-summing overlaps | Kadane (best ending here) | `O(n)` |
| Majority Element | count with a dict, `O(n)` space | the counter table | Boyer-Moore voting | `O(n)`, `O(1)` space |
| Find Duplicates in `1..n` | a set, `O(n)` space | the seen set | array as its own hash table | `O(n)`, `O(1)` space |
| Two Sum | every pair, `O(n²)` | searching for the partner | hash map, check then insert | `O(n)` |
| Group Anagrams | compare every pair, `O(n² L)` | pairwise comparison | canonical key (sorted/counts) | `O(n L)` |
| Top K Frequent | sort by count, `O(n log n)` | sorting everything | bucket by count | `O(n)` |
| 4Sum II | four loops, `O(n⁴)` | nested searching | meet in the middle | `O(n²)` |
| Longest Consecutive Sequence | per item, scan the list, `O(n²)` | `x in list` is `O(n)` | set + start only at run starts | `O(n)` |
| Merge Intervals | compare every pair, `O(n²)` | pairwise overlap checks | sort by start, sweep | `O(n log n)` |
| Meeting Rooms II | check every time point | scanning timelines | sort starts and ends | `O(n log n)` |
| Two Sum II (sorted) | every pair, `O(n²)` | ignores sortedness | opposite-ends pointers | `O(n)`, `O(1)` space |
| 3Sum | every triple, `O(n³)` | the inner Two Sum | sort, fix one, two pointers | `O(n²)` |
| Container With Most Water | every pair, `O(n²)` | pairs that cannot win | move the shorter side | `O(n)` |
| Trapping Rain Water | per bar, scan both sides, `O(n²)` | recomputing left/right max | two pointers with running maxes | `O(n)` |
| Longest Substring No Repeat | every substring, `O(n²)`–`O(n³)` | re-checking overlaps | window + last-seen index | `O(n)` |
| Longest K Distinct | every substring, `O(n²)` | recounting characters | window with a count dict | `O(n)` |
| Min Window Substring | every substring, `O(n²)`+ | recounting | window + `missing` counter | `O(n)` |
| Permutation in String | all permutations / sorted compare each window | rebuilding counts | fixed window + counter | `O(n)` |
| Subarrays with K Distinct | every subarray, `O(n²)` | recounting | `atMost(K) - atMost(K-1)` | `O(n)` |
| Max Consecutive Ones III | every subarray, `O(n²)` | recounting zeros | window with a zero budget | `O(n)` |
| Range Sum Query | add `nums[i..j]` per query, `O(n)` each | re-adding | prefix sums | `O(1)` per query |
| Subarray Sum Equals K | every subarray, `O(n²)` | re-summing | prefix sums + hash map | `O(n)` |
| Contiguous Array (0/1) | every subarray, `O(n²)` | recounting balance | prefix balance + first index | `O(n)` |
| Subarrays Divisible by K | every subarray, `O(n²)` | re-summing | prefix mod + counter | `O(n)` |
| Product Except Self | for each `i`, multiply the rest, `O(n²)` | recomputing products | prefix and suffix products | `O(n)` |
| Range Addition | per update, loop the range, `O(nq)` | touching each cell | difference array | `O(n + q)` |
| 2D Region Sum | loop the rectangle, `O(rc)` per query | re-adding | 2D prefix sums | `O(1)` per query |
| Longest Palindromic Substring | every substring + check, `O(n³)` | re-checking inner parts | expand around centers | `O(n²)`, `O(1)` space |
| Is Subsequence | try all subsequences | exponential | two pointers | `O(n)` |
| Add Strings | convert to `int` (not allowed) | n/a | carry loop | `O(n)` |
| Rotate Image | build a new matrix, `O(n²)` space | needs a copy | transpose + reverse rows | `O(n²)`, `O(1)` space |
| Spiral Matrix | track visited cells, `O(rc)` space | the visited set | shrinking walls | `O(rc)`, `O(1)` space |
| Search 2D Matrix II | scan every cell, `O(rc)` | ignores sortedness | staircase from a corner | `O(r + c)` |

### 10.4 Look-alikes: same words, different tool

These pairs trip people up. For each, find the **one fact** that changes the tool.

| Problem A | Problem B | The deciding fact |
|---|---|---|
| Two Sum (unsorted) → hash map | Two Sum II (sorted) → two pointers | **Sorted** lets you discard an end, saving memory. |
| Two Sum → hash map | 3Sum → sort + two pointers | Returning **all unique triples** needs sorted order to skip duplicates. |
| Longest substring **no repeats** → window, maximize | Smallest window **containing** all of T → window, minimize | Maximize shrinks while *invalid*. Minimize shrinks while *valid*. |
| Min subarray sum `>= S` (positives) → window | Subarray sum `= K` (negatives) → prefix + map | **Negatives** break the window's monotonic rule. |
| Longest subarray with sum `K` → store the **first** index | Count subarrays with sum `K` → store **counts** | The question asked decides what the map stores. |
| Subarray sum `K` (any signs) → prefix + map | Subarray with at most `K` distinct → window | One is about a **sum**; the other is a **count of distinct** (monotonic). |
| Move Zeroes → stable read/write | Sort Colors → three regions | Two values keep order; three need regions `[0s | 1s | ?? | 2s]`. |
| Remove Duplicates (sorted) → compare with the last kept | Remove Duplicates (unsorted) → set | **Sorted** means duplicates are adjacent. |
| Longest palindromic **substring** → expand centers | Longest palindromic **subsequence** → DP (Book 6) | Contiguous vs not contiguous. |
| Majority `> n/2` → one candidate | Majority `> n/3` → two candidates | The threshold sets the number of candidates (`k - 1`). |
| Merge Intervals → sort by **start** | Max non-overlapping intervals → sort by **end** | Merging extends the last one; selecting wants the earliest finish. |
| Rotate Image → in place transpose | Spiral Matrix → boundary walls | One transforms a grid, the other just reads it in an order. |
| Contains Duplicate → set | Contains **Nearby** Duplicate → set of the last `k` | A distance limit turns the set into a window. |
| Anagram of one string → counter equality | Anagrams **inside** a text → fixed window | One string vs a sliding frame over a long string. |

### 10.5 Signal drill: 30 new statements

For each, name the **pattern**, the **brute-force shape and cost**, and the **upgrade**. 30 seconds each. Do not solve. Answers follow.

1. Return the length of the longest run of equal adjacent characters.
2. Given a list and a number `k`, find the maximum sum of `k` consecutive items.
3. Count the pairs `(i, j)`, `i < j`, with equal values.
4. Is there any subarray with sum zero (negatives allowed)?
5. Remove all vowels from a string in `O(n)` with one pass.
6. Given a sorted list, return the squares in sorted order in `O(n)`.
7. Find the shortest subarray whose sum is at least `S` (all positive).
8. Check whether two strings are isomorphic (consistent character replacement).
9. Return the indices of all anagrams of `p` inside `s`.
10. Given `n` bookings `(start, end)`, what is the maximum number of simultaneous bookings?
11. Return the number of subarrays with product less than `k` (positive numbers).
12. Find the element that appears once when every other appears three times.
13. Decide whether the array is a valid mountain (strictly up, then strictly down).
14. Given `a`, `b`, `c`, `d`, count the tuples `(i, j, k, l)` with `a[i] + b[j] == c[k] + d[l]`.
15. Add `v` to every item in `[l, r]` for many `(l, r, v)`.
16. Find the longest substring with at most `k` different characters.
17. Return the first non-repeating character.
18. Given sorted intervals and a new one, insert and merge.
19. Does the string contain a palindromic substring of length at least 3?
20. Return the maximum difference `a[j] - a[i]` with `j > i`.
21. Count how many numbers are strictly smaller than each number in the list.
22. Is a string a rotation of another (`"abcde"` and `"cdeab"`)?
23. Find the pair of values with the smallest absolute difference.
24. Return the indices of three numbers summing to zero (unique triples).
25. The length of the longest **subsequence** (items need not be adjacent) in which the largest and smallest values differ by exactly 1.
26. Count subarrays whose sum is divisible by `m` (negatives allowed).
27. Partition a string into as many parts as possible so each letter appears in at most one part.
28. Number of days until each element finds a larger one to its right. (Book 3.)
29. Check if a sorted rotated array contains a value. (Book 3.)
30. Count the substrings that are palindromes.

#### Answers

| # | Pattern | Brute force | Upgrade |
|---|---|---|---|
| 1 | single pass with a run counter | n/a | one loop, `O(n)` |
| 2 | fixed window | sum each window `O(nk)` | slide: add new, drop old, `O(n)` |
| 3 | hash count | double loop `O(n²)` | `Counter`, add `c(c-1)/2` per value |
| 4 | prefix sums + set | every subarray `O(n²)` | a prefix value repeats (or is `0`), `O(n)` |
| 5 | read/write or comprehension | n/a | `join` of filtered characters |
| 6 | two pointers (ends) | square and sort `O(n log n)` | fill from the back, `O(n)` |
| 7 | variable window (minimize) | every subarray `O(n²)` | shrink while valid, `O(n)` |
| 8 | two-way hash map | n/a | `s→t` and `t→s` maps, `O(n)` |
| 9 | fixed window + counters | compare sorted window each time | counter equality, `O(n)` |
| 10 | sort starts and ends (sweep) | check every point in time | two sorted arrays, `O(n log n)` |
| 11 | variable window (counting) | every subarray `O(n²)` | add `right - left + 1`, `O(n)` |
| 12 | bit counting (Book 6) or counter | counter `O(n)` space | count bits mod 3 |
| 13 | one pass / two pointers | n/a | climb, then descend, `O(n)` |
| 14 | meet in the middle (hash) | four loops `O(n⁴)` | counter of `a+b`, lookup `c+d`, `O(n²)` |
| 15 | difference array | loop each range `O(nq)` | two writes per update, `O(n + q)` |
| 16 | variable window (maximize) | every substring `O(n²)` | count dict, `O(n)` |
| 17 | hash count | per char, scan `O(n²)` | `Counter`, then one scan, `O(n)` |
| 18 | interval sweep (three phases) | rebuild and sort | before / overlap / after, `O(n)` |
| 19 | expand around centers | every substring `O(n³)` | only length 3 and 2-centers: check `s[i]==s[i+2]` or `s[i]==s[i+1]`, `O(n)` |
| 20 | running minimum | double loop `O(n²)` | track the lowest so far, `O(n)` |
| 21 | sort + binary search (Book 3) or counting | double loop `O(n²)` | sort, then rank by first index |
| 22 | string search | try all rotations `O(n²)` | check `t in s + s` |
| 23 | sort, compare neighbors | double loop `O(n²)` | sorted neighbors, `O(n log n)` |
| 24 | sort + fix one + two pointers | triple loop `O(n³)` | `O(n²)` |
| 25 | hash count | try every pair of values and count `O(n²)` | `Counter`; for each `x` with `x + 1` present, `count[x] + count[x + 1]`, `O(n)` |
| 26 | prefix mod + counter | every subarray `O(n²)` | remainder counts, `O(n)` |
| 27 | last-occurrence map + sweep | try all cuts | extend the end to the last occurrence, `O(n)` |
| 28 | monotonic stack | double loop `O(n²)` | stack of indices, `O(n)` |
| 29 | binary search on a rotated array | linear scan `O(n)` | decide which half is sorted, `O(log n)` |
| 30 | expand around centers | every substring `O(n³)` | `2n - 1` centers, `O(n²)` |

Statement 25 shows why you must **ask whether the part must be contiguous**. A *subsequence* ignores order, so counting values works. A *subarray* must be adjacent, so you would need a window instead.

Score yourself. Below 22 of 30 at first is normal. Redo the drill with a fresh set (write your own statements from problems you solved) after one week.

### 10.6 Extra problems: brute force, bottleneck, optimized

For each: try it first, then compare with the brute force and the optimization.

#### Extra 1: Longest Subarray of 1's After Deleting One Element

*Given a binary list, delete exactly one element and return the length of the longest run of `1`s in the result.*

**Brute force.** For every deleted index, find the longest run in what remains: `O(n²)`.

**Bottleneck.** After deleting one item, the best run is a stretch with **at most one zero**, minus the deleted item. Re-scanning for each deletion repeats the same runs.

**Upgrade.** A variable window with at most one zero (squeeze). The answer is the window length minus one (we must delete something).

```python
def longest_after_deleting_brute(nums):
    best = 0
    for i in range(len(nums)):
        rest = nums[:i] + nums[i + 1:]
        run = cur = 0
        for x in rest:
            cur = cur + 1 if x == 1 else 0
            run = max(run, cur)
        best = max(best, run)
    return best

def longest_after_deleting(nums):
    left = zeros = best = 0
    for right, x in enumerate(nums):
        if x == 0:
            zeros += 1
        while zeros > 1:
            if nums[left] == 0:
                zeros -= 1
            left += 1
        best = max(best, right - left)               # window length minus the one deleted item
    return best

for data, want in [([1, 1, 0, 1], 3), ([0, 1, 1, 1, 0, 1, 1, 0, 1], 5), ([1, 1, 1], 2)]:
    assert longest_after_deleting_brute(data) == want
    assert longest_after_deleting(data) == want
```

#### Extra 2: Minimum Operations to Reduce X to Zero

*Each operation removes the first or last item. Return the fewest operations so that the removed items sum to exactly `x`, or `-1`.*

**Brute force.** Try every `i` items from the left and `j` from the right: `O(n²)`.

**Bottleneck / insight.** The items **left behind** form one contiguous subarray. Their sum is `total - x`. To use the fewest removals, keep the **longest** subarray with that sum. Because the numbers are positive, a window works.

```python
def min_operations_brute(nums, x):
    n = len(nums)
    prefix = [0]
    for v in nums:
        prefix.append(prefix[-1] + v)
    best = None
    for i in range(n + 1):                           # items taken from the left
        for j in range(n + 1 - i):                   # items taken from the right
            if prefix[i] + (prefix[n] - prefix[n - j]) == x:
                if best is None or i + j < best:
                    best = i + j
    return -1 if best is None else best

def min_operations(nums, x):
    target = sum(nums) - x
    if target < 0:
        return -1
    left = total = 0
    longest = -1
    for right, v in enumerate(nums):
        total += v
        while total > target and left <= right:
            total -= nums[left]
            left += 1
        if total == target:
            longest = max(longest, right - left + 1)
    return -1 if longest == -1 else len(nums) - longest

for data, x, want in [([1, 1, 4, 2, 3], 5, 2), ([5, 6, 7, 8, 9], 4, -1), ([3, 2, 20, 1, 1, 3], 10, 5)]:
    assert min_operations_brute(data, x) == want
    assert min_operations(data, x) == want
```

**Lesson:** "take from the ends" is often "keep a contiguous middle". Flip the question.

#### Extra 3: Number of Good Pairs

*Count pairs `i < j` with `nums[i] == nums[j]`.*

**Brute force.** Double loop, `O(n²)`.

**Bottleneck.** Comparing every pair of equal values one by one.

**Upgrade.** A value that appears `c` times forms `c(c - 1) / 2` pairs.

```python
from collections import Counter

def good_pairs_brute(nums):
    return sum(1 for i in range(len(nums)) for j in range(i + 1, len(nums)) if nums[i] == nums[j])

def good_pairs(nums):
    return sum(c * (c - 1) // 2 for c in Counter(nums).values())

assert good_pairs_brute([1, 2, 3, 1, 1, 3]) == 4
assert good_pairs([1, 2, 3, 1, 1, 3]) == 4
assert good_pairs([1, 1, 1, 1]) == 6
assert good_pairs([1, 2, 3]) == 0
```

#### Extra 4: Maximum Points You Can Obtain from Cards

*Take exactly `k` cards, each from either end. Maximize the total.*

**Brute force.** Try `i` cards from the left and `k - i` from the right, summing each time: `O(k²)`.

**Insight.** The cards **not** taken form one contiguous window of length `n - k`. Maximize what you take = minimize what you leave. A fixed sliding window finds the smallest window sum.

```python
def max_score_brute(points, k):
    n = len(points)
    best = 0
    for i in range(k + 1):
        best = max(best, sum(points[:i]) + sum(points[n - (k - i):]))
    return best

def max_score(points, k):
    n = len(points)
    m = n - k                                        # the window we leave behind
    window = sum(points[:m])
    smallest = window
    for i in range(m, n):
        window += points[i] - points[i - m]
        smallest = min(smallest, window)
    return sum(points) - smallest

for data, k, want in [([1, 2, 3, 4, 5, 6, 1], 3, 12), ([2, 2, 2], 2, 4), ([9, 7, 7, 9, 7, 7, 9], 7, 55)]:
    assert max_score_brute(data, k) == want
    assert max_score(data, k) == want
```

Careful with `points[n - 0:]` in the brute force: `points[n:]` is empty, which is correct.

#### Extra 5: Partition Labels

*Split a string into as many parts as possible so that each letter appears in at most one part. Return the part sizes.*

**Brute force idea.** For each part, start at the next index and keep extending its end to include the last occurrence of every letter seen so far, rescanning with `rindex`: `O(n²)`.

**Upgrade.** Precompute each letter's **last index** once (Precompute). Then sweep: extend the current part's end to the last index of each letter you meet. When the sweep reaches that end, cut.

```python
def partition_labels(s):
    last = {ch: i for i, ch in enumerate(s)}
    out = []
    start = end = 0
    for i, ch in enumerate(s):
        end = max(end, last[ch])                     # this part must reach the last copy of ch
        if i == end:
            out.append(end - start + 1)
            start = i + 1
    return out

assert partition_labels("ababcbacadefegdehijhklij") == [9, 7, 8]
assert partition_labels("eccbbbbdec") == [10]
assert partition_labels("") == []
```

#### Extra 6: Count Pairs Divisible by K

*Count pairs `i < j` with `(nums[i] + nums[j]) % k == 0`.*

**Brute force.** Double loop, `O(n²)`.

**Insight.** `(a + b) % k == 0` means `b % k == (k - a % k) % k`. For each item, count earlier items with the matching remainder (Remember).

```python
from collections import Counter

def pairs_div_by_k_brute(nums, k):
    return sum(1 for i in range(len(nums)) for j in range(i + 1, len(nums)) if (nums[i] + nums[j]) % k == 0)

def pairs_div_by_k(nums, k):
    seen = Counter()
    count = 0
    for x in nums:
        r = x % k
        count += seen[(k - r) % k]                   # the extra % k handles r == 0
        seen[r] += 1
    return count

data = [1, 2, 3, 4, 5, 10, 6, 7, 8, 9]
assert pairs_div_by_k_brute(data, 5) == 9
assert pairs_div_by_k(data, 5) == 9
assert pairs_div_by_k([-1, 1], 2) == 1
```

### 10.7 Variations: what changes inside each pattern

When a new problem looks like a known pattern, ask which **part of the template** was changed.

| Pattern | The parts that can change |
|---|---|
| Read/write pointers | the `keep` rule; write by swap or by copy; keep the first or last occurrence; allow up to `k` copies |
| Hash map | what the **key** is (value, sorted letters, count tuple, difference); what the **value** is (index, count, list) |
| Two pointers | which pointer moves (the side that is too small/large); `<` vs `<=`; whether duplicates are skipped |
| Window | fixed or variable; maximize or minimize; **what the state is** (counter, sum, set, zero count, product); the validity rule |
| Prefix sums | prefix of sums, XOR, counts, remainders, balances; store counts vs first index vs last index |
| Sort + sweep | sort key (start vs end); merge vs select vs count overlaps |
| Grid | direction list; boundary walls; transposed/reflected index |

A new problem is usually *one* change from a problem you know. Name it: "it's the window problem, but the validity rule counts zeros instead of distinct characters."

### 10.8 How to practice recognition

1. **Daily signal drill (10 minutes).** Five statements, 30 seconds each. Name the pattern and the word that gave it away.
2. **Write your own ledger rows.** After solving a problem, fill its row: brute force, what it repeats, upgrade, final cost. If you cannot, you have not finished the problem.
3. **Contrast pairs.** Once a week, take two look-alike problems and write the deciding fact.
4. **Redo cold.** Redo a problem on Day 2, 7, 21 and 60 from an empty file, saying the ledger row aloud before you code.
5. **Name it first.** Before writing any code, say: "This is [pattern] because [signal]. The brute force is [shape] and costs [cost]."

### 10.9 Recall quiz (close the book)

1. For Two Sum, Subarray Sum Equals K, and Min Window Substring, recite the ledger row.
2. What is the deciding fact between Two Sum and Two Sum II?
3. Maximize vs minimize window: when does each shrink?
4. What does the map store in "longest" vs "count" prefix problems?
5. Which part of the window template can change in a new problem?

### 10.10 Recap

- **Recognition is a stored chunk:** wording → pattern → brute force → upgrade.
- Fill a **ledger row** for every problem. **Contrast look-alikes** by the deciding fact.
- **Name the pattern before coding.** Always ask: "what changed from the known problem?"
- Drill signals daily, redo cold on the calendar.

---

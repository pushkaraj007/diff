# Book 6: Dynamic Programming, Greedy, Intervals, Bits, Math

*Book 6 of 7 in the DSA series. Level 5. Read Books 1 to 5 first. You need recursion and memoization (Book 3, Chapter 5), backtracking (Book 5, Chapter 6), and sorting as a technique (Book 2, Chapter 3).*

---

## How to use this book

Dynamic programming (DP) is the topic most people fear, because it is usually taught as a list of formulas. This book teaches it as **one method**: write the brute-force recursion, notice that it repeats work, remember answers, and then (optionally) fill a table. You already did the first steps in Books 3 and 5. Three chapters of DP take you from one-dimensional problems to strings, knapsacks, intervals and state machines.

Then **greedy** (when a locally best choice is provably safe), **intervals** (sweeps over sorted ranges), **bit manipulation** and the **math** that interviews and contests expect.

**By the end you will be able to:**

- Turn any "count the ways / best value" recursion into DP: define the **state**, write the **recurrence**, set the **base cases**, choose the **order**, and reduce memory.
- Recognize the main DP families: 1D sequences, grids, two strings (LCS, edit distance), knapsack (0/1, unbounded), LIS, interval DP, and state machines (stock trading).
- Decide when a greedy choice is correct, and prove it with an **exchange argument**.
- Solve interval problems with sorting and sweep lines.
- Use bit tricks (XOR, masks, `x & (x − 1)`) and core math (gcd, primes, modular arithmetic, combinations, fast power).

**How every chapter is built.**

| Part | What it does | What you do |
|---|---|---|
| **A. Understand the tool** | Builds the idea from nothing, gives the recipe, proves it is correct, states its cost | Do the warm-ups **before** reading. At each **◆ Cover** marker, cover the next paragraph and predict it |
| **B. Use the tool** | When to use it, when **not** to, the key design skill, the families, reductions | Answer the chapter's three questions in writing for each new problem |
| **C. Practice** | Worked problems with the thinking written out, variations, mistakes with failing inputs, drills, exercises, interview questions, a ladder, a recall quiz | Solve cold; hints after 25 to 30 minutes; redo on the review calendar |

**About the code.** Python 3.12+. Blocks that end in `assert` lines state what must be true. Blocks marked `# fragment` are not meant to run alone. Later blocks in a chapter may use definitions from earlier blocks in the same chapter. The code is checked by hand-tracing, not by running: if an assert fails, trust the failure and find the cause with a trace.

**Placement test (10 minutes, no notes).** 4 of 5 → skim the chapter bodies and do the pattern cards, the mixed review and the Level 5 test.

1. Write the number of ways to climb `n` stairs taking 1 or 2 steps, in `O(n)` time and `O(1)` space.
2. Fewest coins to make `amount` with unlimited coins: state, recurrence, base case.
3. The length of the longest common subsequence of two strings: what is `dp[i][j]`?
4. Why does "always take the meeting that ends first" maximize the number of meetings?
5. What does `x & (x − 1)` do, and how do you test whether `x` is a power of two?

*Answers.* (1) `a, b = 1, 1; repeat n − 1 times: a, b = b, a + b; return b` (for `n >= 1`). (2) `dp[a]` = fewest coins for amount `a`; `dp[a] = 1 + min(dp[a − c])` over coins `c <= a`; `dp[0] = 0`, unreachable = infinity. (3) The LCS length of the first `i` characters of one and the first `j` of the other; equal last characters: `1 + dp[i−1][j−1]`, else `max(dp[i−1][j], dp[i][j−1])`. (4) Exchange argument: any optimal schedule can swap its first meeting for the earliest-ending one without conflicts, so the greedy choice is never worse. (5) It clears the lowest set bit; `x > 0 and x & (x − 1) == 0`.

---

## Contents

1. Dynamic programming: from recursion to tables
2. DP on grids and strings
3. DP patterns: knapsack, subsequences, intervals, and states
4. Greedy algorithms
5. Intervals and sweep lines
6. Bit manipulation
7. Math for problem solving
8. Mixed review, the Level 5 test, and the cheat sheet
9. Recognition training

---

## Chapter 1: Dynamic programming: from recursion to tables

**How to read this chapter.** **Part A** derives DP from a recursion you can already write, by drawing its call tree, seeing the **same subproblem computed again and again**, and remembering the answers. It then turns the memoized recursion into a **table filled in order**, and shrinks the table to a few variables. **Part B** teaches the single decisive skill: **defining the state** ("what does `dp[i]` mean, in one sentence?") and **deriving the recurrence from the last choice**. **Part C** solves the classic one-dimensional problems with that method.

---

### Part A: Understand the tool

#### 1.1 What problem does this solve?

Some problems ask for **the number of ways**, **the best value**, or **whether something is possible**, where an answer is built from a sequence of choices:

- How many ways to climb `n` stairs, 1 or 2 steps at a time?
- The most money from houses on a street, never robbing two neighbors.
- The fewest coins that make an amount.
- Can a string be split into dictionary words?

Backtracking (Book 5) would try every sequence of choices: exponential. But the **future** usually depends only on a **small summary of the past** ("I am at stair `i`", "I have amount `a` left"). If many different pasts lead to the same summary, the future is the same for all of them: **compute it once**.

In one sentence: *DP solves each distinct subproblem once, remembers its answer, and builds bigger answers from smaller ones.*

#### 1.2 Try it first

Fifteen minutes, with a pencil.

> **Warm-up A: Climbing Stairs.** How many ways to climb 5 stairs taking 1 or 2 steps at a time? List them, then look for a rule. (Answer: 8.)
>
> **Warm-up B: House Robber.** Houses hold `[2, 7, 9, 3, 1]`. You may not rob two neighbors. What is the most you can take? (Answer: 12 = 2 + 9 + 1.) For the **last** house, what are your two choices, and what does each leave you with?

#### 1.3 Building the idea from nothing

##### Step 1: Think about the last step (Warm-up A)

How do you arrive at stair 5? Your **last** move was either a 1-step (from stair 4) or a 2-step (from stair 3). Every way to reach stair 5 is "a way to reach 4, then 1 step" or "a way to reach 3, then 2 steps", and these two groups do not overlap. So:

```text
ways(5) = ways(4) + ways(3)
ways(n) = ways(n − 1) + ways(n − 2),    ways(0) = 1 (stand still),  ways(1) = 1
```

```python
def ways_slow(n):
    if n <= 1:
        return 1
    return ways_slow(n - 1) + ways_slow(n - 2)

assert [ways_slow(n) for n in range(6)] == [1, 1, 2, 3, 5, 8]
```

##### Step 2: The call tree repeats itself

```text
                     ways(5)
                /              \
           ways(4)             ways(3)
          /       \            /      \
     ways(3)     ways(2)   ways(2)   ways(1)
     /     \     /    \    /    \
 ways(2) ways(1) ...  ...  ...  ...
```

**◆ Cover this. How many times is `ways(3)` computed? `ways(2)`?** `ways(3)` twice, `ways(2)` three times. For `ways(40)` the tree has about 300 million nodes, but there are only **41 different arguments** (`0..40`). Almost all the work is repetition.

**Overlapping subproblems** (the same arguments appear many times) plus **optimal substructure** (the answer for `n` is built from answers to smaller `n`) are exactly the conditions for DP.

##### Step 3: Top-down: remember each answer (memoization)

```python
from functools import cache

@cache
def ways_memo(n):
    if n <= 1:
        return 1
    return ways_memo(n - 1) + ways_memo(n - 2)

assert ways_memo(40) == 165580141                # instant: 41 distinct calls
```

`@cache` stores each result by its arguments. The tree collapses to a chain: each `n` is computed once.

##### Step 4: Bottom-up: fill a table in order (tabulation)

Every `ways(n)` needs only **smaller** `n`. So compute them **from small to large** in a list; no recursion needed.

```python
def ways_table(n):
    dp = [0] * (n + 1)
    dp[0] = 1
    if n >= 1:
        dp[1] = 1
    for i in range(2, n + 1):
        dp[i] = dp[i - 1] + dp[i - 2]            # the same rule, read from the table
    return dp[n]

assert ways_table(5) == 8 and ways_table(0) == 1
```

```text
i:     0  1  2  3  4  5
dp:    1  1  2  3  5  8
```

##### Step 5: Keep only what the recurrence needs

`dp[i]` reads only the **two previous** entries. Keep two variables instead of the table: `O(1)` space.

```python
def climb_stairs(n):
    prev, cur = 1, 1                             # ways(i − 1), ways(i)
    for _ in range(n - 1):
        prev, cur = cur, prev + cur
    return cur

assert [climb_stairs(n) for n in range(1, 7)] == [1, 2, 3, 5, 8, 13]
```

**The four forms of the same solution:**

| Form | Time | Space | When to use |
|---|---|---|---|
| plain recursion | exponential | depth | the brute force; to derive the recurrence |
| memoized recursion (top-down) | `O(states × work)` | states + depth | fastest to write; visits only needed states |
| table (bottom-up) | same | states | no recursion limit; easy to optimize space |
| rolling variables | same | what the recurrence reads | final polish |

> **The idea in plain words.** Write the answer for a problem in terms of smaller versions of the same problem, by looking at the **last choice**. Then never solve the same smaller problem twice: store it.

**One picture.** A notebook of homework answers. When an exercise needs a result you computed yesterday, you look it up instead of redoing it.

#### 1.4 The tool: the DP recipe

**Five steps. Write each one in words before coding.**

| Step | Question | Climbing Stairs |
|---|---|---|
| 1. **State** | what does `dp[i]` mean, in one sentence? | `dp[i]` = number of ways to reach stair `i` |
| 2. **Recurrence** | how is `dp[i]` built from smaller states? (look at the **last choice**) | last step 1 or 2: `dp[i] = dp[i−1] + dp[i−2]` |
| 3. **Base cases** | which states are answered directly? | `dp[0] = 1`, `dp[1] = 1` |
| 4. **Order** | in what order can I fill the table so every needed entry is ready? | `i` increasing |
| 5. **Answer** | which entry (or combination) is the final answer? | `dp[n]` |

Then optionally: **space optimization** (keep only the entries the recurrence reads).

**Worked example: House Robber (Warm-up B).**

1. *State:* `dp[i]` = the most money from the **first `i` houses** (houses `0..i−1`).
2. *Last choice:* for house `i − 1`: **rob it** (then house `i − 2` is off limits: `nums[i−1] + dp[i−2]`) or **skip it** (`dp[i−1]`). `dp[i] = max(dp[i−1], nums[i−1] + dp[i−2])`.
3. *Base:* `dp[0] = 0` (no houses), `dp[1] = nums[0]`.
4. *Order:* `i` increasing. 5. *Answer:* `dp[n]`.

```python
def rob(nums):
    prev2, prev1 = 0, 0                          # dp[i − 2], dp[i − 1]
    for x in nums:
        prev2, prev1 = prev1, max(prev1, x + prev2)    # skip it, or rob it
    return prev1

assert rob([2, 7, 9, 3, 1]) == 12
assert rob([1, 2, 3, 1]) == 4
assert rob([]) == 0
```

| house value | skip (`dp[i−1]`) | rob (`x + dp[i−2]`) | `dp[i]` |
|---|---|---|---|
| 2 | 0 | 2 | 2 |
| 7 | 2 | 7 | 7 |
| 9 | 7 | 11 | 11 |
| 3 | 11 | 10 | 11 |
| 1 | 11 | 12 | 12 |

#### 1.5 Why it is correct

By induction on the state order: the base cases are correct; if every smaller state holds its correct value, the recurrence (which considers **every possible last choice**) gives the correct value for the current state. The two conditions to check are:

- **Completeness:** the last-choice cases cover every possible solution.
- **Independence:** the best way to finish depends only on the state, not on how you got there. (If it depends on more, the state is missing information: add it.)

#### 1.6 What it costs

**Time = (number of states) × (work per state)**. **Space = number of states** (or less after optimization).

| Problem | States | Work per state | Time |
|---|---|---|---|
| Climbing Stairs | `n` | `O(1)` | `O(n)` |
| House Robber | `n` | `O(1)` | `O(n)` |
| Coin Change | `amount` | `O(coins)` | `O(amount × coins)` |
| Word Break | `n` | `O(n)` (try each split) | `O(n²)` (plus slicing) |
| LIS (simple) | `n` | `O(n)` | `O(n²)` |

---

### Part B: Use the tool

#### 1.7 When to use DP: three questions

1. **Does the question ask for a count, a best value (min/max), or yes/no possibility** over a sequence of choices?
2. **Can I write a recursion where the answer depends only on a small state** (an index, an amount left, a position)?
3. **Do the same states repeat** in the recursion tree?

**Words:** "number of ways", "how many distinct", "minimum cost", "maximum profit", "fewest", "longest", "can you reach / make / split", "at most `k`", "without two adjacent".

#### 1.8 When NOT to use DP

| Situation | Why | Use instead |
|---|---|---|
| You need to **list** every solution | the output is exponential anyway | backtracking (Book 5) |
| A locally best choice is provably safe | DP works but is overkill | greedy (Chapter 4) |
| The future depends on the whole history | no small state; states explode | a different model, or search |
| Fewest steps in an unweighted graph | DP over a graph with cycles is wrong | BFS |
| The state space is huge (`10⁹` amounts) | the table does not fit | math, greedy, or binary search |

#### 1.9 Defining the state and the recurrence (the key skill)

**The state is a sentence.** If you cannot say what `dp[i]` means in one plain sentence, you are not ready to code. Common sentence shapes:

| Shape | Meaning | Example |
|---|---|---|
| **prefix** | the answer for the first `i` items | House Robber, Decode Ways, Word Break |
| **ending here** | the best answer that **ends exactly** at item `i` | Maximum Subarray (Kadane), LIS |
| **amount / capacity** | the answer for amount `a` | Coin Change, Perfect Squares |
| **position** | the answer from cell or index `i` to the end | Jump Game, Min Cost Climbing Stairs |

**The recurrence comes from the last choice.** Ask: *"What is the last decision in a solution for this state? What are the options? What smaller state does each option leave?"* Then combine with `+` (count), `min` / `max` (optimize), or `or` (possible).

**When "prefix" does not work, try "ending here".** For Maximum Subarray, "the best subarray in the first `i` items" does not tell you whether it can be extended by item `i`. "The best subarray **ending at `i`**" does: it either extends the one ending at `i − 1` or starts fresh (Book 2's Kadane). The final answer is then the `max` over all `i`.

**Worked derivation: Coin Change.** *Fewest coins (unlimited supply) that make `amount`; −1 if impossible.*

1. *Brute force:* try every coin as the first coin, recurse on the rest: exponential, but the rest depends only on the **amount left**.
2. *State:* `dp[a]` = the fewest coins that make exactly `a`.
3. *Last choice:* the last coin is some `c <= a`. Then the rest makes `a − c` with `dp[a − c]` coins. `dp[a] = 1 + min(dp[a − c])` over all usable `c`.
4. *Base:* `dp[0] = 0`. Amounts that cannot be made: infinity.
5. *Order:* `a` from 1 to `amount`. *Answer:* `dp[amount]`.

```python
def coin_change(coins, amount):
    INF = float("inf")
    dp = [0] + [INF] * amount
    for a in range(1, amount + 1):
        for c in coins:
            if c <= a and dp[a - c] + 1 < dp[a]:
                dp[a] = dp[a - c] + 1
    return dp[amount] if dp[amount] != INF else -1

assert coin_change([1, 2, 5], 11) == 3           # 5 + 5 + 1
assert coin_change([2], 3) == -1
assert coin_change([1], 0) == 0
assert coin_change([1, 3, 4], 6) == 2            # 3 + 3: greedy (4 + 1 + 1) would give 3
```

```text
a:     0  1  2  3  4  5  6  7  8  9  10  11
dp:    0  1  1  2  2  1  2  2  3  3   2   3      (coins 1, 2, 5)
```

**◆ Cover this. Why not greedy (always take the biggest coin)?** With coins `[1, 3, 4]` and amount 6, greedy takes `4 + 1 + 1` (3 coins), but `3 + 3` uses 2. Greedy is only safe for special coin systems; DP considers every last coin.

#### 1.10 The families of 1D DP

| Family | State | Recurrence shape | Examples |
|---|---|---|---|
| **Fibonacci-like** | prefix / position | `dp[i−1] + dp[i−2]` | Climbing Stairs, Min Cost Climbing Stairs, Tribonacci |
| **Take or skip** | prefix | `max(skip, take + dp[i−2])` | House Robber, Delete and Earn |
| **Unlimited choices of a "step"** | amount | `min/sum over choices of dp[a − c]` | Coin Change, Perfect Squares, Combination Sum IV |
| **Ending here** | ends at `i` | extend or restart; or `max` over earlier `j` | Kadane, Max Product Subarray, LIS |
| **Partition a string** | prefix | `any/sum over cuts j of dp[j] and s[j:i] valid` | Word Break, Decode Ways |
| **Reachability** | position | `any(dp[j])` | Jump Game, Frog Jump |

#### 1.11 Reductions

**Delete and Earn → House Robber.** Taking value `v` earns `v × count(v)` but deletes every `v − 1` and `v + 1`. Group by value: on the sorted list of values, "taking `v` forbids its neighbors `v ± 1`" is exactly "no two adjacent houses".

```python
from collections import Counter

def delete_and_earn(nums):
    if not nums:
        return 0
    points = Counter()
    for x in nums:
        points[x] += x
    prev2 = prev1 = 0
    for v in range(min(nums), max(nums) + 1):    # values in order; missing values earn 0
        prev2, prev1 = prev1, max(prev1, points[v] + prev2)
    return prev1

assert delete_and_earn([3, 4, 2]) == 6
assert delete_and_earn([2, 2, 3, 3, 3, 4]) == 9
```

**House Robber II (a circle).** The first and last houses are neighbors. So either skip the first house or skip the last: `max(rob(nums[1:]), rob(nums[:-1]))` (and one house alone is just itself).

```python
def rob_circle(nums):
    if len(nums) == 1:
        return nums[0]
    return max(rob(nums[1:]), rob(nums[:-1]))

assert rob_circle([2, 3, 2]) == 3
assert rob_circle([1, 2, 3, 1]) == 4
assert rob_circle([5]) == 5
```

---

### Part C: Practice

#### 1.12 Worked problems, with the thinking written out

##### Problem 1: Min Cost Climbing Stairs

**Restate.** `cost[i]` is paid when you step **on** stair `i`. Start at stair 0 or 1; each move climbs 1 or 2. The top is just past the last stair. Minimum total cost?

**Think.** *State:* `dp[i]` = the minimum cost to **stand on** stair `i` (having paid it). *Last choice:* came from `i − 1` or `i − 2`. *Answer:* the top is reached from the last or second-to-last stair: `min(dp[n−1], dp[n−2])`.

```python
def min_cost_climbing_stairs(cost):
    a, b = cost[0], cost[1]                      # dp[i − 2], dp[i − 1]
    for c in cost[2:]:
        a, b = b, c + min(a, b)
    return min(a, b)

assert min_cost_climbing_stairs([10, 15, 20]) == 15
assert min_cost_climbing_stairs([1, 100, 1, 1, 1, 100, 1, 1, 100, 1]) == 6
```

##### Problem 2: Decode Ways

**Restate.** Letters map `A = 1 ... Z = 26`. How many ways to decode a digit string? `"226"` → 3 (`2 2 6`, `22 6`, `2 26`). `"06"` → 0.

**Think.**
1. *State:* `dp[i]` = number of ways to decode the first `i` digits.
2. *Last choice:* the last letter used **one** digit (`s[i−1]`, valid if it is not `'0'`) or **two** digits (`s[i−2:i]`, valid if between 10 and 26).
3. `dp[i] = (dp[i−1] if one-digit is valid) + (dp[i−2] if two-digit is valid)`.
4. *Base:* `dp[0] = 1` (the empty prefix has one decoding: nothing).

```python
def num_decodings(s):
    prev2, prev1 = 0, 1                          # dp[i − 2] (set below), dp[i − 1] = dp[0] = 1
    for i in range(1, len(s) + 1):
        cur = 0
        if s[i - 1] != "0":
            cur += prev1                         # one digit
        if i >= 2 and 10 <= int(s[i - 2:i]) <= 26:
            cur += prev2                         # two digits
        prev2, prev1 = prev1, cur
    return prev1

assert num_decodings("226") == 3
assert num_decodings("12") == 2
assert num_decodings("06") == 0
assert num_decodings("10") == 1
assert num_decodings("2101") == 1                # 2 10 1
```

| i | last digit | last two | `dp[i]` |
|---|---|---|---|
| 0 | | | 1 |
| 1 | `2` ok → +1 | | 1 |
| 2 | `2` ok → +1 | `22` ok → +1 | 2 |
| 3 | `6` ok → +2 | `26` ok → +1 | 3 |

##### Problem 3: Word Break (partition DP)

**Think.** *State:* `dp[i]` = can the first `i` characters be split into words? *Last choice:* the last word is `s[j:i]` for some `j`; `dp[i] = any(dp[j] and s[j:i] in words)`. *Base:* `dp[0] = True`.

```python
def word_break(s, word_dict):
    words = set(word_dict)
    max_len = max(map(len, words), default=0)
    dp = [True] + [False] * len(s)
    for i in range(1, len(s) + 1):
        for j in range(max(0, i - max_len), i):  # the last word is at most max_len long
            if dp[j] and s[j:i] in words:
                dp[i] = True
                break
    return dp[len(s)]

assert word_break("leetcode", ["leet", "code"]) is True
assert word_break("applepenapple", ["apple", "pen"]) is True
assert word_break("catsandog", ["cats", "dog", "sand", "and", "cat"]) is False
```

##### Problem 4: Longest Increasing Subsequence (ending here)

**Restate.** The length of the longest strictly increasing **subsequence** (not necessarily contiguous). `[10, 9, 2, 5, 3, 7, 101, 18]` → 4 (`2, 3, 7, 18`).

**Think.**
1. *"Prefix" fails:* knowing the best LIS of the first `i` items does not tell you whether `nums[i]` can extend it (you need its last value).
2. *"Ending here":* `dp[i]` = the length of the longest increasing subsequence **ending at `i`**.
3. *Last choice:* the element before `nums[i]` is some `nums[j] < nums[i]` with `j < i`. `dp[i] = 1 + max(dp[j])` over such `j` (or 1).
4. *Answer:* `max(dp)`.

```python
def length_of_lis(nums):
    dp = [1] * len(nums)
    for i in range(len(nums)):
        for j in range(i):
            if nums[j] < nums[i]:
                dp[i] = max(dp[i], dp[j] + 1)
    return max(dp, default=0)

assert length_of_lis([10, 9, 2, 5, 3, 7, 101, 18]) == 4
assert length_of_lis([0, 1, 0, 3, 2, 3]) == 4
assert length_of_lis([7, 7, 7]) == 1
```

`O(n²)`. Chapter 3 gives the `O(n log n)` version.

##### Problem 5: Perfect Squares

**Think.** Like Coin Change where the coins are `1, 4, 9, 16, ...`. `dp[a] = 1 + min(dp[a − k²])`.

```python
def num_squares(n):
    squares = [k * k for k in range(1, int(n ** 0.5) + 1)]
    dp = [0] + [float("inf")] * n
    for a in range(1, n + 1):
        for sq in squares:
            if sq > a:
                break
            dp[a] = min(dp[a], dp[a - sq] + 1)
    return dp[n]

assert num_squares(12) == 3                      # 4 + 4 + 4
assert num_squares(13) == 2                      # 4 + 9
```

##### Problem 6: Combination Sum IV (counting ordered sequences)

**Restate.** Count the **ordered** sequences of numbers from `nums` (reuse allowed) that sum to `target`.

**Think.** *State:* `dp[t]` = number of sequences summing to `t`. *Last choice:* the last number `x`: `dp[t] = sum(dp[t − x])`. Because the **amount is the outer loop**, `[1, 2]` and `[2, 1]` are counted separately: this counts **orders** (permutations).

```python
def combination_sum4(nums, target):
    dp = [1] + [0] * target
    for t in range(1, target + 1):
        for x in nums:
            if x <= t:
                dp[t] += dp[t - x]
    return dp[target]

assert combination_sum4([1, 2, 3], 4) == 7
assert combination_sum4([9], 3) == 0
```

Compare with **Coin Change II** (Chapter 3), which counts **combinations** (order ignored) by making the **coins** the outer loop. The loop order decides which one you count.

##### Problem 7: Jump Game (reachability)

**Think (DP).** `can[i]` = can you reach the end from `i`? `can[i] = any(can[j] for j in i+1 .. i+nums[i])`. That is `O(n²)`. Chapter 4 shows the greedy `O(n)`: keep the leftmost index known to reach the end (Book 1, Chapter 6).

```python
def can_jump_dp(nums):
    n = len(nums)
    can = [False] * n
    can[-1] = True
    for i in range(n - 2, -1, -1):
        can[i] = any(can[j] for j in range(i + 1, min(n, i + nums[i] + 1)))
    return can[0]

assert can_jump_dp([2, 3, 1, 1, 4]) is True
assert can_jump_dp([3, 2, 1, 0, 4]) is False
```

#### 1.13 Variations: what changes in a new problem

| Variation | What changes |
|---|---|
| Steps of 1, 2 or 3 | one more term in the recurrence |
| Some stairs are broken | `dp[i] = 0` for broken stairs |
| Count modulo `10⁹ + 7` | `% MOD` after each addition |
| Return the actual choices, not just the value | store `choice[i]` and walk back from the answer |
| Circle (first and last adjacent) | solve twice, excluding one end each time |
| Combinations vs ordered sequences | loop order (Chapter 3) |

**Reconstructing a solution.** Store which option won at each state, then walk back.

```python
def coin_change_with_coins(coins, amount):
    INF = float("inf")
    dp = [0] + [INF] * amount
    last = [None] * (amount + 1)                 # the last coin used for each amount
    for a in range(1, amount + 1):
        for c in coins:
            if c <= a and dp[a - c] + 1 < dp[a]:
                dp[a], last[a] = dp[a - c] + 1, c
    if dp[amount] == INF:
        return None
    used, a = [], amount
    while a:
        used.append(last[a])
        a -= last[a]
    return sorted(used)

assert coin_change_with_coins([1, 2, 5], 11) == [1, 5, 5]
assert coin_change_with_coins([2], 3) is None
```

#### 1.14 Mistakes, with inputs that expose them

| Mistake | Failing input | What goes wrong |
|---|---|---|
| A vague state ("dp[i] = something about i") | any | the recurrence cannot be checked |
| Missing a case in the last choice | Decode Ways `"10"` | forgets that `'0'` cannot stand alone |
| Wrong base case | `dp[0] = 0` in Climbing Stairs | everything becomes 0 |
| Filling in the wrong order | reading `dp[i + 1]` before it is computed | uses default values |
| Greedy instead of DP | Coin Change `[1, 3, 4]`, 6 | returns 3 instead of 2 |
| Unreachable states treated as 0 | Coin Change `[2]`, 3 | returns a wrong count instead of −1 |
| Off-by-one between `dp[i]` (first `i` items) and `nums[i]` | House Robber | reads the wrong house |
| Memoizing on a mutable argument | `@cache` with a list | `TypeError: unhashable` |

#### 1.15 Logic-building drills

**D1. Fill the table** for `rob([2, 1, 1, 2])`. What is the answer?
**D2. Write the state sentence and the recurrence** for: (a) "the number of ways to tile a `2 × n` board with `1 × 2` dominoes"; (b) "the number of binary strings of length `n` with no two adjacent 1s"; (c) "the minimum number of jumps to reach the end".
**D3. Spot the bug.**

```python
def coin_bad(coins, amount):
    dp = [0] * (amount + 1)
    for a in range(1, amount + 1):
        dp[a] = 1 + min(dp[a - c] for c in coins if c <= a)
    return dp[amount]
```

**D4. Rearrange** Decode Ways:

```text
A.         prev2, prev1 = prev1, cur
B.     return prev1
C.         if s[i - 1] != "0": cur += prev1
D.     for i in range(1, len(s) + 1):
E.         cur = 0
F.         if i >= 2 and 10 <= int(s[i - 2:i]) <= 26: cur += prev2
G.     prev2, prev1 = 0, 1
H. def num_decodings(s):
```

*Answers.* D1. `dp`: 0, 2, 2, 3, 4 → 4 (`2 + 2`). D2. (a) `dp[n]` = tilings of `2 × n`; the last column is one vertical domino (`dp[n−1]`) or two horizontal ones covering two columns (`dp[n−2]`); Fibonacci again. (b) `end0[n], end1[n]` (strings ending in 0 or 1): `end0 = end0 + end1`, `end1 = end0_prev`; total Fibonacci. (c) `dp[i]` = fewest jumps to reach `i`; `dp[i] = 1 + min(dp[j])` over `j` that can reach `i` (greedy BFS-levels in Chapter 4 is `O(n)`). D3. It treats amounts that cannot be made as 0 coins, and `min` of an empty sequence crashes (when no coin fits). Use infinity for unreachable and `default`. D4. H, G, D, E, C, F, A, B.

#### 1.16 Exercises with answers

**Easy.** (1) *N-th Tribonacci Number.* (2) *Counting Bits* (`dp[i] = dp[i >> 1] + (i & 1)`).
**Medium.** (3) *Maximum Product Subarray* (Book 2: two states). (4) *Minimum number of jumps* (DP, then compare with greedy). (5) *Count binary strings without consecutive 1s.*
**Hard.** (6) *Decode Ways II* (`*` can be any digit 1–9). Write the recurrence; implement it.

```python
# 1
def tribonacci(n):
    a, b, c = 0, 1, 1
    for _ in range(n):
        a, b, c = b, c, a + b + c
    return a
assert tribonacci(4) == 4 and tribonacci(25) == 1389537

# 2
def count_bits(n):
    dp = [0] * (n + 1)
    for i in range(1, n + 1):
        dp[i] = dp[i >> 1] + (i & 1)             # i has the bits of i // 2, plus its last bit
    return dp
assert count_bits(5) == [0, 1, 1, 2, 1, 2]

# 4
def jump_dp(nums):
    n = len(nums)
    dp = [0] + [float("inf")] * (n - 1)
    for i in range(n):
        for j in range(i + 1, min(n, i + nums[i] + 1)):
            dp[j] = min(dp[j], dp[i] + 1)
    return dp[-1]
assert jump_dp([2, 3, 1, 1, 4]) == 2

# 5
def count_no_consecutive_ones(n):
    end0, end1 = 1, 1                            # length 1: "0" and "1"
    for _ in range(n - 1):
        end0, end1 = end0 + end1, end0
    return end0 + end1
assert [count_no_consecutive_ones(n) for n in (1, 2, 3, 4)] == [2, 3, 5, 8]

# 6
def num_decodings_ii(s):
    MOD = 10**9 + 7
    def one(c):
        return 9 if c == "*" else (0 if c == "0" else 1)
    def two(a, b):
        if a == "*" and b == "*":
            return 15                            # 11..19 and 21..26
        if a == "*":
            return 2 if b <= "6" else 1          # 1b and 2b, or only 1b
        if b == "*":
            return 9 if a == "1" else 6 if a == "2" else 0
        return 1 if 10 <= int(a + b) <= 26 else 0
    prev2, prev1 = 1, one(s[0])
    for i in range(1, len(s)):
        prev2, prev1 = prev1, (one(s[i]) * prev1 + two(s[i - 1], s[i]) * prev2) % MOD
    return prev1
assert num_decodings_ii("*") == 9
assert num_decodings_ii("1*") == 18
assert num_decodings_ii("2*") == 15
```

#### 1.17 Interview questions

**Q: What is dynamic programming?** Solving a problem by combining answers to overlapping subproblems, computing each subproblem once (memoization or a table).

**Q: Top-down or bottom-up?** Top-down (memoized recursion) is quicker to write and visits only needed states; bottom-up avoids recursion limits and allows space optimization. Same complexity.

**Q: How do you find the recurrence?** Define the state as one sentence, then consider the **last choice** in any solution for that state and which smaller state each option leaves.

**Q: How do you compute the complexity?** Number of states × work per state.

**Q: How do you reduce memory?** Keep only the previous entries that the recurrence reads (often two variables or one row).

#### 1.18 The ladder: from basic to advanced

| Rung | Problem | New idea | The question that unlocks it |
|---|---|---|---|
| 1 | Climbing Stairs | last-step recurrence | "How did I arrive here?" |
| 2 | Min Cost Climbing Stairs | `min` instead of `+` | "Count or optimize?" |
| 3 | House Robber | take or skip | "What does taking forbid?" |
| 4 | House Robber II | split a circle into two lines | "Which end must be excluded?" |
| 5 | Delete and Earn | reduce to House Robber | "Is this a known DP in disguise?" |
| 6 | Coin Change | amount as the state | "What is left after the last coin?" |
| 7 | Decode Ways | one- or two-digit last letter | "Which last pieces are valid?" |
| 8 | Word Break | partition over cut points | "Where does the last word start?" |
| 9 | LIS | "ending here" state | "Why does prefix fail?" |
| 10 | Combination Sum IV | loop order counts orders | "Do orders count as different?" |

#### 1.19 Pattern card and problem list

| Part | Content |
|---|---|
| **Signal** | number of ways; min/max over choices; can you make/reach; small `n` with exponential brute force |
| **Idea** | state + recurrence from the last choice; compute each state once |
| **Template** | `dp[base] = ...; for state in order: dp[state] = combine(dp[smaller] for each last choice)` |
| **Invariant** | every `dp` entry read is already final |
| **Traps** | vague state; missing cases; wrong base; wrong order; unreachable as 0; greedy where DP is needed |

| Problem | Difficulty | Hint 1 | Hint 2 |
|---|---|---|---|
| Climbing Stairs | easy | last step 1 or 2 | two variables |
| House Robber | medium | take or skip | `dp[i−2]` |
| Coin Change | medium | amount state | infinity for impossible |
| Decode Ways | medium | one or two digits | `'0'` alone is invalid |
| Word Break | medium | cut points | `dp[0] = True` |
| Longest Increasing Subsequence | medium | ending at `i` | `max` over earlier smaller |

#### 1.20 Recall quiz (close the book)

1. Name the five steps of the DP recipe.
2. What are "overlapping subproblems" and "optimal substructure"?
3. Write Climbing Stairs in all four forms.
4. Why does greedy fail for Coin Change with `[1, 3, 4]`?
5. When should the state be "ending here" instead of "prefix"?
6. How do you reconstruct the actual solution from a DP table?

#### 1.21 Recap

- **DP** = recursion on a small state + never solving the same state twice. Write the brute-force recursion, see the repeated states, memoize, then (optionally) tabulate and shrink.
- **The recipe:** state (one sentence) → recurrence (the last choice) → base cases → order → answer; then space.
- **Cost** = states × work per state.
- 1D families: Fibonacci-like, take or skip, unlimited steps (coins), ending here (Kadane, LIS), partitions (Word Break, Decode Ways), reachability.

---

## Chapter 2: DP on grids and strings

**How to read this chapter.** When a state needs **two** numbers (a row and a column; a position in each of two strings), the table becomes two-dimensional. Nothing else changes: state sentence, last choice, base cases, order. **Part A** builds grid DP from "how many paths to this cell?" and string DP from "the last characters either match or they do not". **Part B** gives the standard two-string recurrences (LCS, edit distance, distinct subsequences, interleaving), the reading rule for "which cells does a cell depend on?", and space reduction to one row. **Part C** is practice.

---

### Part A: Understand the tool

#### 2.1 What problem does this solve?

- How many paths cross a grid moving only right or down? The cheapest one?
- How similar are two strings: their longest common subsequence? The fewest edits to turn one into the other (spell-checkers, DNA alignment, `diff`)?
- Does a pattern with wildcards match a string?

In one sentence: *the state is a pair `(i, j)`; the last move or the last characters decide which neighboring cells feed it; fill the table in an order where those neighbors are already done.*

#### 2.2 Try it first

Fifteen minutes, with a pencil.

> **Warm-up A: Unique Paths.** On a 3 × 4 grid, moving only right or down from the top-left to the bottom-right, how many paths are there? Write the number of paths **to every cell**. (Answer: 10.)
>
> **Warm-up B: Longest Common Subsequence.** `"abcde"` and `"ace"`. What is the longest sequence of letters appearing in both, in order (not necessarily adjacent)? (Answer: `"ace"`, length 3.) If the **last** letters of two strings are equal, what can you conclude?

#### 2.3 Building the idea from nothing

##### Step 1: Paths to every cell (Warm-up A)

You arrive at cell `(r, c)` from the cell **above** or the cell to the **left** (the last move was down or right). So:

```text
paths(r, c) = paths(r − 1, c) + paths(r, c − 1)
first row and first column: exactly 1 path (all right, or all down)

       c0  c1  c2  c3
r0      1   1   1   1
r1      1   2   3   4
r2      1   3   6  10
```

```python
def unique_paths(m, n):
    dp = [[1] * n for _ in range(m)]
    for r in range(1, m):
        for c in range(1, n):
            dp[r][c] = dp[r - 1][c] + dp[r][c - 1]      # from above + from the left
    return dp[m - 1][n - 1]

assert unique_paths(3, 4) == 10
assert unique_paths(3, 7) == 28
assert unique_paths(1, 1) == 1
```

**Order:** row by row, left to right, so the cell above and the cell to the left are always ready.

##### Step 2: The cheapest path (min instead of +)

**Minimum Path Sum:** each cell has a cost; minimize the total from the top-left to the bottom-right. Same moves, so the same neighbors; combine with `min` and add the cell's cost.

```python
def min_path_sum(grid):
    rows, cols = len(grid), len(grid[0])
    dp = [[0] * cols for _ in range(rows)]
    for r in range(rows):
        for c in range(cols):
            if r == 0 and c == 0:
                dp[r][c] = grid[0][0]
            elif r == 0:
                dp[r][c] = dp[r][c - 1] + grid[r][c]            # only from the left
            elif c == 0:
                dp[r][c] = dp[r - 1][c] + grid[r][c]            # only from above
            else:
                dp[r][c] = min(dp[r - 1][c], dp[r][c - 1]) + grid[r][c]
    return dp[-1][-1]

assert min_path_sum([[1, 3, 1], [1, 5, 1], [4, 2, 1]]) == 7      # 1 → 3 → 1 → 1 → 1
```

##### Step 3: Two strings: look at the last characters (Warm-up B)

Let `A = "abcde"`, `B = "ace"`. Define `L(i, j)` = the LCS length of the first `i` characters of `A` and the first `j` of `B`.

**◆ Cover this. Compare the last characters `A[i−1]` and `B[j−1]`. What are the two cases?**

- **They are equal.** Some longest common subsequence uses them as its last letter (if one did not, you could append it). So `L(i, j) = 1 + L(i − 1, j − 1)`.
- **They differ.** They cannot both be the last letter of a common subsequence. Drop one of them: `L(i, j) = max(L(i − 1, j), L(i, j − 1))`.

Base: an empty string has LCS 0 with anything: `L(0, j) = L(i, 0) = 0`.

```text
          ""  a   c   e
     ""    0  0   0   0
     a     0  1   1   1
     b     0  1   1   1
     c     0  1   2   2
     d     0  1   2   2
     e     0  1   2   3
```

```python
def lcs(a, b):
    m, n = len(a), len(b)
    dp = [[0] * (n + 1) for _ in range(m + 1)]   # row 0 and column 0 are the empty prefixes
    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if a[i - 1] == b[j - 1]:
                dp[i][j] = 1 + dp[i - 1][j - 1]
            else:
                dp[i][j] = max(dp[i - 1][j], dp[i][j - 1])
    return dp[m][n]

assert lcs("abcde", "ace") == 3
assert lcs("abc", "def") == 0
assert lcs("", "abc") == 0
```

**The extra row and column of zeros** stand for the empty prefixes. They remove all special cases for `i = 0` or `j = 0`, and they are why `dp[i][j]` uses `a[i − 1]` (the `i`-th character).

> **The idea in plain words.** A two-dimensional state is two positions. The last move (in a grid) or the last characters (in two strings) decide which neighboring cells a cell is built from.

**One picture.** A spreadsheet: each cell's formula reads the cell above, the cell to the left, or the cell diagonally up-left. Fill it from the top-left corner.

#### 2.4 The tool: the recipe and the dependency picture

The same five steps, plus one picture: **which neighbors does a cell read?**

```text
           (i−1, j−1)   (i−1, j)
                    ↘      ↓
           (i, j−1)  →  (i, j)
```

If a cell reads only **up**, **left** and **up-left**, filling row by row, left to right, always works.

| Problem | State `dp[i][j]` | Reads | Combine |
|---|---|---|---|
| unique paths | paths to `(i, j)` | up, left | `+` |
| minimum path sum | cheapest to `(i, j)` | up, left | `min` + cost |
| LCS | LCS of `a[:i]`, `b[:j]` | up-left (match), up, left | `1 +` or `max` |
| edit distance | edits to turn `a[:i]` into `b[:j]` | up-left, up, left | `min` + 1 |
| distinct subsequences | ways `t[:j]` appears in `s[:i]` | up-left, up | `+` |
| longest common substring | common suffix length ending at `i, j` | up-left | `1 +` or 0 |

**Space reduction:** when a row reads only the row above, keep **one row** (and one saved value for the up-left cell).

```python
def lcs_one_row(a, b):
    dp = [0] * (len(b) + 1)
    for ch in a:
        diag = 0                                 # dp[i−1][j−1] for the current j
        for j in range(1, len(b) + 1):
            above = dp[j]                        # dp[i−1][j], before overwriting
            dp[j] = diag + 1 if ch == b[j - 1] else max(dp[j], dp[j - 1])
            diag = above
    return dp[-1]

assert lcs_one_row("abcde", "ace") == 3
```

#### 2.5 Why it is correct

The last-character cases are **exhaustive** (equal or not) and each option reduces to a smaller pair of prefixes whose answer is already correct (induction over `i + j`). For grids, every path to `(r, c)` arrives from exactly one of the allowed neighbors.

#### 2.6 What it costs

**`O(m × n)` time and space** (`O(min(m, n))` space with one row). A recursion without memoization would be exponential.

---

### Part B: Use the tool

#### 2.7 When to use it: three questions

1. **Is the state naturally two positions** (a cell; a prefix of each of two strings; a range `i..j`)?
2. **Does the last move or the last characters split the problem into a few smaller states?**
3. **Is it a count, a best value, or a yes/no** (not a list of all solutions)?

**Words:** "paths in a grid", "right or down", "minimum path", "longest common subsequence", "edit distance", "delete/insert/replace", "number of distinct subsequences", "interleaving", "wildcard / regular expression matching", "longest common substring", "shortest common supersequence".

#### 2.8 When NOT to use grid/string DP

| Situation | Why | Use instead |
|---|---|---|
| Moves can go in all four directions | cycles: no fill order exists | BFS / Dijkstra (Book 5) |
| You need **all** common subsequences | exponential output | backtracking |
| Contiguous matching (substring search) | DP is `O(mn)`; better exists | KMP / Z (Book 7), or a window |
| One string, palindromes | that is interval DP | Chapter 3 |

#### 2.9 Deriving two-string recurrences (the key skill)

> **"Look at the last character of each prefix. What can happen to them in a solution? Each possibility leaves smaller prefixes."**

**Edit Distance.** *The fewest insertions, deletions or replacements to turn `a` into `b`.*

1. *State:* `dp[i][j]` = edits to turn `a[:i]` into `b[:j]`.
2. *Last characters equal:* no edit needed for them: `dp[i−1][j−1]`.
3. *Different:* the last operation is one of:
   - **replace** `a[i−1]` by `b[j−1]`: `1 + dp[i−1][j−1]`;
   - **delete** `a[i−1]`: `1 + dp[i−1][j]`;
   - **insert** `b[j−1]` at the end: `1 + dp[i][j−1]`.
4. *Base:* turning `a[:i]` into `""` takes `i` deletions; `""` into `b[:j]` takes `j` insertions.

```python
def min_distance(a, b):
    m, n = len(a), len(b)
    dp = [[0] * (n + 1) for _ in range(m + 1)]
    for i in range(m + 1):
        dp[i][0] = i
    for j in range(n + 1):
        dp[0][j] = j
    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if a[i - 1] == b[j - 1]:
                dp[i][j] = dp[i - 1][j - 1]
            else:
                dp[i][j] = 1 + min(dp[i - 1][j - 1],    # replace
                                   dp[i - 1][j],        # delete
                                   dp[i][j - 1])        # insert
    return dp[m][n]

assert min_distance("horse", "ros") == 3         # horse → rorse → rose → ros
assert min_distance("intention", "execution") == 5
assert min_distance("", "abc") == 3
```

**Distinct Subsequences.** *In how many ways does `t` appear as a subsequence of `s`?*

1. `dp[i][j]` = ways `t[:j]` appears in `s[:i]`.
2. *Last character of `s`:* either we **do not use** `s[i−1]` (`dp[i−1][j]`), or, if `s[i−1] == t[j−1]`, we **use** it to match `t[j−1]` (`dp[i−1][j−1]`). Add the two.
3. *Base:* the empty `t` appears once in anything: `dp[i][0] = 1`.

```python
def num_distinct(s, t):
    m, n = len(s), len(t)
    dp = [[0] * (n + 1) for _ in range(m + 1)]
    for i in range(m + 1):
        dp[i][0] = 1
    for i in range(1, m + 1):
        for j in range(1, n + 1):
            dp[i][j] = dp[i - 1][j]
            if s[i - 1] == t[j - 1]:
                dp[i][j] += dp[i - 1][j - 1]
    return dp[m][n]

assert num_distinct("rabbbit", "rabbit") == 3
assert num_distinct("babgbag", "bag") == 5
```

**Interleaving String.** *Is `s3` formed by interleaving `s1` and `s2` (keeping each one's order)?*

1. `dp[i][j]` = can `s1[:i]` and `s2[:j]` interleave into `s3[:i + j]`?
2. *The last character of `s3[:i + j]`* came from `s1` (if it equals `s1[i−1]` and `dp[i−1][j]`) or from `s2` (if it equals `s2[j−1]` and `dp[i][j−1]`).

```python
def is_interleave(s1, s2, s3):
    m, n = len(s1), len(s2)
    if m + n != len(s3):
        return False
    dp = [[False] * (n + 1) for _ in range(m + 1)]
    dp[0][0] = True
    for i in range(m + 1):
        for j in range(n + 1):
            if i and s1[i - 1] == s3[i + j - 1] and dp[i - 1][j]:
                dp[i][j] = True
            if j and s2[j - 1] == s3[i + j - 1] and dp[i][j - 1]:
                dp[i][j] = True
    return dp[m][n]

assert is_interleave("aabcc", "dbbca", "aadbbcbcac") is True
assert is_interleave("aabcc", "dbbca", "aadbbbaccc") is False
assert is_interleave("", "", "") is True
```

#### 2.10 The families

| Family | Examples |
|---|---|
| **Grid paths** | Unique Paths (I, II with obstacles), Minimum Path Sum, Triangle, Dungeon Game (fill backward) |
| **Grid shapes** | Maximal Square, Count Square Submatrices |
| **Two strings, compare** | LCS, Longest Common Substring, Delete Operation for Two Strings, Minimum ASCII Delete Sum |
| **Two strings, transform** | Edit Distance, Shortest Common Supersequence |
| **Two strings, count** | Distinct Subsequences, Number of matching subsequences |
| **Two strings, match** | Interleaving String, Wildcard Matching, Regular Expression Matching |

#### 2.11 Reductions

- **Delete Operation for Two Strings** (fewest deletions to make them equal) = `len(a) + len(b) − 2 × LCS(a, b)`.
- **Longest Palindromic Subsequence** = `LCS(s, reverse(s))` (Chapter 3 gives the direct interval DP).
- **Shortest Common Supersequence length** = `len(a) + len(b) − LCS(a, b)`.
- **Dungeon Game** must be filled **backward** (from the princess to the knight), because the minimum health needed at a cell depends on the cells **after** it.

---

### Part C: Practice

#### 2.12 Worked problems, with the thinking written out

##### Problem 1: Unique Paths II (obstacles)

**Think.** An obstacle cell has 0 paths. The first row/column are 1 only until the first obstacle.

```python
def unique_paths_with_obstacles(grid):
    rows, cols = len(grid), len(grid[0])
    dp = [0] * cols
    dp[0] = 1 if grid[0][0] == 0 else 0
    for r in range(rows):
        for c in range(cols):
            if grid[r][c] == 1:
                dp[c] = 0                        # blocked
            elif c > 0:
                dp[c] += dp[c - 1]               # dp[c] still holds the value from the row above
    return dp[-1]

assert unique_paths_with_obstacles([[0, 0, 0], [0, 1, 0], [0, 0, 0]]) == 2
assert unique_paths_with_obstacles([[0, 1], [0, 0]]) == 1
assert unique_paths_with_obstacles([[1]]) == 0
```

**One-row trick:** `dp[c]` before the update is "from above"; `dp[c − 1]` after its update is "from the left".

##### Problem 2: Triangle (bottom-up)

**Restate.** The minimum path sum from the top to the bottom of a triangle, moving to an adjacent number on the row below.

**Think.** Filling **from the bottom** makes it simplest: `best[j]` on row `r` = `triangle[r][j] + min(best[j], best[j + 1])` from the row below. The answer is `best[0]` at the top.

```python
def minimum_total(triangle):
    best = triangle[-1][:]
    for r in range(len(triangle) - 2, -1, -1):
        for j in range(r + 1):
            best[j] = triangle[r][j] + min(best[j], best[j + 1])
    return best[0]

assert minimum_total([[2], [3, 4], [6, 5, 7], [4, 1, 8, 3]]) == 11     # 2 + 3 + 5 + 1
assert minimum_total([[-10]]) == -10
```

##### Problem 3: Maximal Square

**Restate.** The area of the largest square of `1`s in a binary matrix.

**Think.** *State:* `dp[r][c]` = the side of the largest square of 1s whose **bottom-right corner** is `(r, c)`. *Recurrence:* a square of side `k` at `(r, c)` needs squares of side `k − 1` ending above, to the left, and diagonally up-left. So `dp[r][c] = 1 + min(up, left, up-left)` if the cell is `1`, else 0.

```python
def maximal_square(matrix):
    rows, cols = len(matrix), len(matrix[0])
    dp = [[0] * (cols + 1) for _ in range(rows + 1)]
    best = 0
    for r in range(1, rows + 1):
        for c in range(1, cols + 1):
            if matrix[r - 1][c - 1] == "1":
                dp[r][c] = 1 + min(dp[r - 1][c], dp[r][c - 1], dp[r - 1][c - 1])
                best = max(best, dp[r][c])
    return best * best

m = [list("10100"), list("10111"), list("11111"), list("10010")]
assert maximal_square(m) == 4
assert maximal_square([list("0")]) == 0
```

##### Problem 4: Longest Common Substring (contiguous)

**Think.** For a **substring**, a mismatch breaks the run: `dp[i][j]` = the length of the common substring **ending** at `a[i−1]` and `b[j−1]`. Equal: `1 + dp[i−1][j−1]`; different: `0`. The answer is the maximum cell.

```python
def longest_common_substring(a, b):
    best = 0
    prev = [0] * (len(b) + 1)
    for i in range(1, len(a) + 1):
        cur = [0] * (len(b) + 1)
        for j in range(1, len(b) + 1):
            if a[i - 1] == b[j - 1]:
                cur[j] = prev[j - 1] + 1
                best = max(best, cur[j])
        prev = cur
    return best

assert longest_common_substring("abcdxyz", "xyzabcd") == 4      # "abcd"
assert longest_common_substring("abc", "def") == 0
```

**Compare with LCS:** the only difference is "mismatch → 0" (contiguous) versus "mismatch → max of dropping one" (subsequence).

##### Problem 5: Wildcard Matching

**Restate.** `?` matches one character; `*` matches any sequence (including empty). Does pattern `p` match all of `s`?

**Think.** `dp[i][j]` = does `p[:j]` match `s[:i]`?
- `p[j−1]` is a letter or `?`: it must match `s[i−1]`, and `dp[i−1][j−1]`.
- `p[j−1]` is `*`: it matches **empty** (`dp[i][j−1]`) or **one more character** (`dp[i−1][j]`, the star keeps going).
- *Base:* `dp[0][0] = True`; `dp[0][j]` is True only while `p[:j]` is all stars.

```python
def is_match_wildcard(s, p):
    m, n = len(s), len(p)
    dp = [[False] * (n + 1) for _ in range(m + 1)]
    dp[0][0] = True
    for j in range(1, n + 1):
        dp[0][j] = dp[0][j - 1] and p[j - 1] == "*"
    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if p[j - 1] == "*":
                dp[i][j] = dp[i][j - 1] or dp[i - 1][j]
            elif p[j - 1] == "?" or p[j - 1] == s[i - 1]:
                dp[i][j] = dp[i - 1][j - 1]
    return dp[m][n]

assert is_match_wildcard("aa", "a") is False
assert is_match_wildcard("aa", "*") is True
assert is_match_wildcard("cb", "?a") is False
assert is_match_wildcard("adceb", "*a*b") is True
assert is_match_wildcard("acdcb", "a*c?b") is False
```

##### Problem 6: Regular Expression Matching (`.` and `x*`)

**Think.** `x*` means **zero or more** of the character `x`. In `dp[i][j]` with `p[j−1] == "*"`:
- **zero copies:** skip `x*`: `dp[i][j−2]`;
- **one more copy:** if `x` matches `s[i−1]` (equal or `.`), then `dp[i−1][j]` (stay on `x*`).

```python
def is_match_regex(s, p):
    m, n = len(s), len(p)
    dp = [[False] * (n + 1) for _ in range(m + 1)]
    dp[0][0] = True
    for j in range(2, n + 1):
        if p[j - 1] == "*":
            dp[0][j] = dp[0][j - 2]              # "a*b*" can match the empty string
    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if p[j - 1] == "*":
                dp[i][j] = dp[i][j - 2]          # zero copies of p[j−2]
                if p[j - 2] in (s[i - 1], "."):
                    dp[i][j] = dp[i][j] or dp[i - 1][j]      # one more copy
            elif p[j - 1] in (s[i - 1], "."):
                dp[i][j] = dp[i - 1][j - 1]
    return dp[m][n]

assert is_match_regex("aa", "a") is False
assert is_match_regex("aa", "a*") is True
assert is_match_regex("ab", ".*") is True
assert is_match_regex("aab", "c*a*b") is True
assert is_match_regex("mississippi", "mis*is*p*.") is False
```

#### 2.13 Variations: what changes in a new problem

| Variation | What changes |
|---|---|
| Paths with obstacles | obstacle cells are 0 |
| Maximize the path sum (or gold collected) | `max` instead of `min` |
| Moves right, down, and diagonal | read three neighbors |
| Edit distance with different costs | weights instead of 1 |
| Return the LCS string, not its length | walk back from `dp[m][n]` |
| Count paths modulo `10⁹ + 7` | `%` after each addition |

```python
def lcs_string(a, b):
    m, n = len(a), len(b)
    dp = [[0] * (n + 1) for _ in range(m + 1)]
    for i in range(1, m + 1):
        for j in range(1, n + 1):
            dp[i][j] = dp[i-1][j-1] + 1 if a[i-1] == b[j-1] else max(dp[i-1][j], dp[i][j-1])
    out, i, j = [], m, n
    while i and j:                               # walk back along the choices
        if a[i - 1] == b[j - 1]:
            out.append(a[i - 1]); i -= 1; j -= 1
        elif dp[i - 1][j] >= dp[i][j - 1]:
            i -= 1
        else:
            j -= 1
    return "".join(reversed(out))

assert lcs_string("abcde", "ace") == "ace"
```

#### 2.14 Mistakes, with inputs that expose them

| Mistake | Failing input | What goes wrong |
|---|---|---|
| Forgetting the empty-prefix row/column | `lcs("", "abc")` | index errors or special cases |
| Using `a[i]` instead of `a[i − 1]` with the padded table | any | off by one character |
| Edit distance base cases left at 0 | `min_distance("", "abc")` | returns 0 instead of 3 |
| One-row LCS without saving the diagonal | `lcs_one_row` | reads an overwritten value |
| Substring vs subsequence confusion | `"abcde"` / `"ace"` | the longest common subsequence is 3 (`ace`) but the longest common substring is 1 |
| Regex: treating `*` as a standalone wildcard | `"aa"`, `"a*"` | wrong semantics |
| Wildcard base row not limited to leading stars | `"" ` vs `"*a"` | returns True |
| Filling forward when the state depends on the future | Dungeon Game | wrong minimum health |

#### 2.15 Logic-building drills

**D1. Fill** the edit-distance table for `"ab"` → `"ba"`. What is the answer?
**D2. Write the state and recurrence** for: (a) "minimum ASCII sum of deleted characters to make two strings equal"; (b) "number of paths in a grid moving right, down, or diagonally down-right"; (c) "the longest subsequence common to three strings".
**D3. Spot the bug.**

```python
def lcs_bad(a, b):
    dp = [[0] * len(b) for _ in range(len(a))]
    for i in range(len(a)):
        for j in range(len(b)):
            if a[i] == b[j]:
                dp[i][j] = 1 + dp[i - 1][j - 1]
            else:
                dp[i][j] = max(dp[i - 1][j], dp[i][j - 1])
    return dp[-1][-1]
```

**D4. Rearrange** edit distance's inner step:

```text
A.             dp[i][j] = 1 + min(dp[i - 1][j - 1], dp[i - 1][j], dp[i][j - 1])
B.         if a[i - 1] == b[j - 1]:
C.         else:
D.             dp[i][j] = dp[i - 1][j - 1]
```

*Answers.* D1. Rows `""`, `a`, `ab`; columns `""`, `b`, `ba`. Row `a`: `[1, 1, 1]` (`a`→`b`: replace; `a`→`ba`: insert b). Row `ab`: `[2, 1, 2]` (`ab`→`b`: delete a; `ab`→`ba`: 2). Answer 2. D2. (a) `dp[i][j]` = minimum deleted ASCII sum for `a[:i]`, `b[:j]`; equal last → `dp[i−1][j−1]`; else `min(ord(a[i−1]) + dp[i−1][j], ord(b[j−1]) + dp[i][j−1])`; base: sums of the prefixes. (b) `dp[r][c] = up + left + up-left`. (c) `dp[i][j][k]`: equal last three → `1 + dp[i−1][j−1][k−1]`, else max of dropping one of the three. D3. With no padding, `dp[i − 1]` at `i = 0` reads `dp[-1]`, the **last** row, which Python allows silently. Pad with an empty-prefix row and column. D4. B, D, C, A.

#### 2.16 Exercises with answers

**Easy.** (1) *Pascal's Triangle* (each entry = the two above).
**Medium.** (2) *Delete Operation for Two Strings* (via LCS). (3) *Count Square Submatrices with All Ones* (sum of the Maximal Square table). (4) *Minimum Falling Path Sum.*
**Hard.** (5) *Dungeon Game* (fill backward).

```python
# 1
def generate_pascal(n):
    rows = []
    for r in range(n):
        row = [1] * (r + 1)
        for j in range(1, r):
            row[j] = rows[r - 1][j - 1] + rows[r - 1][j]
        rows.append(row)
    return rows
assert generate_pascal(5)[-1] == [1, 4, 6, 4, 1]

# 2
def min_delete_steps(a, b):
    return len(a) + len(b) - 2 * lcs(a, b)
assert min_delete_steps("sea", "eat") == 2

# 3
def count_squares(matrix):
    rows, cols = len(matrix), len(matrix[0])
    dp = [[0] * (cols + 1) for _ in range(rows + 1)]
    total = 0
    for r in range(1, rows + 1):
        for c in range(1, cols + 1):
            if matrix[r - 1][c - 1]:
                dp[r][c] = 1 + min(dp[r - 1][c], dp[r][c - 1], dp[r - 1][c - 1])
                total += dp[r][c]                # a square of side k contributes k squares ending here
    return total
assert count_squares([[0, 1, 1, 1], [1, 1, 1, 1], [0, 1, 1, 1]]) == 15

# 4
def min_falling_path_sum(matrix):
    n = len(matrix)
    prev = matrix[0][:]
    for r in range(1, n):
        cur = [0] * n
        for c in range(n):
            best_above = min(prev[max(0, c - 1):min(n, c + 2)])
            cur[c] = matrix[r][c] + best_above
        prev = cur
    return min(prev)
assert min_falling_path_sum([[2, 1, 3], [6, 5, 4], [7, 8, 9]]) == 13

# 5: need[r][c] = minimum health needed when ENTERING (r, c)
def calculate_minimum_hp(dungeon):
    rows, cols = len(dungeon), len(dungeon[0])
    INF = float("inf")
    need = [[INF] * (cols + 1) for _ in range(rows + 1)]
    need[rows][cols - 1] = need[rows - 1][cols] = 1          # just past the princess: 1 health
    for r in range(rows - 1, -1, -1):
        for c in range(cols - 1, -1, -1):
            after = min(need[r + 1][c], need[r][c + 1])
            need[r][c] = max(1, after - dungeon[r][c])
    return need[0][0]
assert calculate_minimum_hp([[-2, -3, 3], [-5, -10, 1], [10, 30, -5]]) == 7
assert calculate_minimum_hp([[0]]) == 1
```

(5) Forward does not work because the health you need **now** depends on the damage **later**. Filling backward makes "the rest of the path" the smaller subproblem.

#### 2.17 Interview questions

**Q: Explain the LCS recurrence.** Equal last characters: `1 + LCS` of both shorter prefixes. Different: the better of dropping either last character. `O(mn)`.

**Q: Explain edit distance.** Equal last characters: no cost. Otherwise `1 + min(replace, delete, insert)` from the three neighbors. Base: `i` deletions or `j` insertions.

**Q: How do you reduce a 2D DP to `O(n)` space?** Keep one row (the previous row) or update a single row in place, saving the diagonal value before it is overwritten.

**Q: Subsequence vs substring DP?** Substring: a mismatch resets to 0 (contiguous run ending here). Subsequence: a mismatch takes the max of dropping one character.

#### 2.18 The ladder: from basic to advanced

| Rung | Problem | New idea | The question that unlocks it |
|---|---|---|---|
| 1 | Unique Paths | up + left | "From where did I arrive?" |
| 2 | Minimum Path Sum | `min` + cost | "Count or optimize?" |
| 3 | Unique Paths II | blocked cells; one row | "What does an obstacle contribute?" |
| 4 | Triangle | bottom-up | "Is backward simpler?" |
| 5 | Maximal Square | bottom-right corner state | "What does a square need around it?" |
| 6 | LCS | match / drop one | "Are the last characters equal?" |
| 7 | Edit Distance | three operations | "What was the last edit?" |
| 8 | Distinct Subsequences | use or skip `s`'s last | "Count with or without this character?" |
| 9 | Interleaving String | the last character's source | "Which string did it come from?" |
| 10 | Regular Expression Matching | `x*` as zero or more | "Zero copies, or one more?" |

#### 2.19 Pattern card and problem list

| Part | Content |
|---|---|
| **Signal** | grid moving right/down; two strings: common, transform, count, match |
| **Idea** | state `(i, j)`; the last move or last characters choose the neighbors |
| **Template** | padded `(m+1) × (n+1)` table; fill row by row |
| **Invariant** | up, left and up-left are final before `(i, j)` |
| **Traps** | missing padding; `a[i]` vs `a[i−1]`; base cases; overwritten diagonal; forward fill when the future matters |

| Problem | Difficulty | Hint 1 | Hint 2 |
|---|---|---|---|
| Unique Paths | medium | up + left | |
| Minimum Path Sum | medium | `min` + cost | edges of the grid |
| Longest Common Subsequence | medium | last characters | padded table |
| Edit Distance | hard | three operations | bases `i` and `j` |
| Maximal Square | medium | bottom-right corner | `1 + min` of three |
| Regular Expression Matching | hard | `x*` zero or more | `dp[i][j−2]` |

#### 2.20 Recall quiz (close the book)

1. Write the LCS recurrence and explain both cases.
2. Write the edit-distance recurrence, naming each neighbor's operation.
3. Why pad the table with an empty-prefix row and column?
4. How do you keep only one row in LCS?
5. How do substring and subsequence DP differ?
6. Why must Dungeon Game be filled backward?

#### 2.21 Recap

- **2D DP** = a pair of positions. The last move (grids) or the last characters (strings) choose which neighbors feed a cell.
- **Pad** with empty prefixes; fill row by row; `O(mn)` time; one row of space when only the previous row is read.
- **Core recurrences:** paths (up + left), min path (min + cost), LCS (match: diagonal + 1; else max), edit distance (equal: diagonal; else 1 + min of three), distinct subsequences (skip + use), matching (`?`, `*`, `x*`).

---

## Chapter 3: DP patterns: knapsack, subsequences, intervals, and states

**How to read this chapter.** Most hard DP problems belong to four families. **Knapsack:** choose items under a capacity (each once, or unlimited). **Subsequences:** LIS and its relatives, including the `O(n log n)` trick. **Interval DP:** the answer for a range `i..j` is built from smaller ranges (palindromes, bursting balloons). **State machines:** at each step you are in one of a few *modes* (holding a stock or not, in cooldown), and the state includes the mode. **Part A** builds knapsack from Coin Change and shows why **loop order** decides between "each item once" and "unlimited". **Part B** builds the other three families. **Part C** is practice.

---

### Part A: Understand the knapsack

#### 3.1 What problem does this solve?

"Choose some items, each with a weight (or cost) and a value, so the total weight fits a capacity and the value is as large as possible." Variants: count the ways, decide if an exact sum is reachable, minimize the number of items.

- Can the array be split into two halves with equal sums? (Reach exactly `total / 2`.)
- Assign `+` or `−` to each number to reach a target.
- Coin Change (Chapter 1) is the **unbounded** knapsack (each coin unlimited).

In one sentence: *the state is "items considered so far" and "capacity used"; each item is taken or not; the loop order decides whether an item can be taken more than once.*

#### 3.2 Try it first

Fifteen minutes, with a pencil.

> **Warm-up A: Partition Equal Subset Sum.** Can `[1, 5, 11, 5]` be split into two groups with the same sum? (Yes: `{11}` and `{1, 5, 5}`.) What sum must one group reach?
>
> **Warm-up B.** Items with weights `[1, 3, 4]` and values `[15, 20, 30]`, capacity 4. Each item at most once. Best value? (Answer: 35, from the first two items: weights `1 + 3 = 4`, values `15 + 20`. The third item alone gives only 30.)

#### 3.3 Building the idea from nothing

##### Step 1: The two-dimensional state

`dp[i][w]` = the best value using **only the first `i` items** with total weight **at most `w`**.

**◆ Cover this. For item `i` (weight `wt`, value `val`), what are the two choices?**

- **Skip it:** `dp[i − 1][w]`.
- **Take it** (if `wt <= w`): `val + dp[i − 1][w − wt]`. Note `i − 1`: the item cannot be taken again.

`dp[i][w] = max(skip, take)`. Base: `dp[0][w] = 0` (no items, no value).

```text
Warm-up B (capacity 4):
            w=0  1   2   3   4
no items     0   0   0   0   0
item1 (1,15) 0  15  15  15  15
item2 (3,20) 0  15  15  20  35     ← w=4: take item2 (20) + dp[1][1] (15)
item3 (4,30) 0  15  15  20  35     ← w=4: take item3 (30) + dp[2][0] (0) = 30 < 35
```

##### Step 2: One row, and why the loop must run backward

Each row reads only the **previous** row. Keep one row `dp[w]`. But careful:

**◆ Cover this. If you update `dp[w]` from small `w` to large, what happens when you read `dp[w − wt]`?** It has **already been updated** in this same row, meaning "the best with item `i` already considered". Taking the item again on top of that **reuses it**. To use each item at most once, loop `w` **downward**: then `dp[w − wt]` still holds the previous row's value.

```python
def knapsack_01(weights, values, capacity):
    dp = [0] * (capacity + 1)
    for wt, val in zip(weights, values):
        for w in range(capacity, wt - 1, -1):    # DOWNWARD: each item at most once
            dp[w] = max(dp[w], val + dp[w - wt])
    return dp[capacity]

assert knapsack_01([1, 3, 4], [15, 20, 30], 4) == 35
assert knapsack_01([5], [10], 4) == 0
```

**Unbounded knapsack** (each item unlimited) is the same code with the loop **upward**: then `dp[w − wt]` may already include this item, which is exactly "take it again".

```python
def knapsack_unbounded(weights, values, capacity):
    dp = [0] * (capacity + 1)
    for wt, val in zip(weights, values):
        for w in range(wt, capacity + 1):        # UPWARD: reuse allowed
            dp[w] = max(dp[w], val + dp[w - wt])
    return dp[capacity]

assert knapsack_unbounded([1, 3, 4], [15, 20, 30], 4) == 60     # item1 four times
```

| Variant | Loop over `w` | Meaning |
|---|---|---|
| 0/1 (each at most once) | **downward** | `dp[w − wt]` is from before this item |
| unbounded (unlimited) | **upward** | `dp[w − wt]` may already use this item |

##### Step 3: Feasibility and counting with the same shape

**Partition Equal Subset Sum** (Warm-up A): is some subset's sum exactly `total / 2`? `dp[s]` = "is sum `s` reachable"; combine with `or`.

```python
def can_partition(nums):
    total = sum(nums)
    if total % 2:
        return False
    target = total // 2
    dp = [True] + [False] * target
    for x in nums:
        for s in range(target, x - 1, -1):       # each number at most once
            dp[s] = dp[s] or dp[s - x]
    return dp[target]

assert can_partition([1, 5, 11, 5]) is True
assert can_partition([1, 2, 3, 5]) is False
```

(A bitset version: `bits |= bits << x`, starting from `bits = 1`, then test bit `target`. Python's big integers make it a one-liner.)

**Coin Change II** (count **combinations**, order ignored): items (coins) in the **outer** loop, amounts upward (unbounded).

```python
def change(amount, coins):
    dp = [1] + [0] * amount
    for c in coins:                              # coins OUTSIDE: each combination counted once
        for a in range(c, amount + 1):
            dp[a] += dp[a - c]
    return dp[amount]

assert change(5, [1, 2, 5]) == 4                 # 5, 2+2+1, 2+1+1+1, 1+1+1+1+1
assert change(3, [2]) == 0
assert change(0, [7]) == 1
```

**◆ Cover this. Why does coins-outside count combinations, while amounts-outside (Combination Sum IV, Chapter 1) counts ordered sequences?** With coins outside, all uses of coin 1 are added before coin 2 is considered, so every combination is built in one fixed order (coins in list order). With amounts outside, at each amount every coin can be the last one, so `1 + 2` and `2 + 1` are both counted.

#### 3.4 The knapsack recipe

| Decision | Question |
|---|---|
| **Items** | what is chosen? (numbers, coins, words) |
| **Capacity** | what is limited? (sum, weight, count of 0s and 1s) |
| **Combine** | `max` (value), `min` (count), `or` (possible), `+` (ways) |
| **Reuse** | once → loop capacity downward; unlimited → upward |
| **Order matters?** | combinations → items outside; sequences → capacity outside |

#### 3.5 Why the loop direction is correct

With one row, a cell `dp[w]` at the moment it is updated must read the value that means "the right set of items". Downward iteration guarantees `dp[w − wt]` was **not** updated yet for this item (it is smaller `w`, updated later), so it reflects items before this one: 0/1. Upward iteration guarantees it **was** updated, so it may include this item: unbounded.

#### 3.6 What it costs

`O(items × capacity)` time, `O(capacity)` space. This is **pseudo-polynomial**: fine when the capacity is up to about `10⁵`–`10⁶`, impossible when it is `10¹⁸`.

---

### Part B: The other three families

#### 3.7 Subsequences: LIS and friends

**LIS in `O(n log n)`.** Keep `tails[k]` = the **smallest possible last value** of an increasing subsequence of length `k + 1` found so far.

**◆ Cover this. Why keep the *smallest* tail?** A smaller tail is easier to extend later. Among all increasing subsequences of the same length, the one ending lowest dominates.

For each `x`: find the first `tails[k] >= x` (binary search, Book 3). Replace it with `x` (a same-length subsequence with a smaller tail). If none, append `x` (a longer subsequence). `tails` stays sorted, and its length is the LIS length.

```python
from bisect import bisect_left

def length_of_lis(nums):
    tails = []
    for x in nums:
        i = bisect_left(tails, x)                # the first tail >= x
        if i == len(tails):
            tails.append(x)                      # extends the longest subsequence
        else:
            tails[i] = x                         # a better (smaller) tail for length i + 1
    return len(tails)

assert length_of_lis([10, 9, 2, 5, 3, 7, 101, 18]) == 4
assert length_of_lis([0, 1, 0, 3, 2, 3]) == 4
assert length_of_lis([7, 7, 7]) == 1
```

| x | tails after |
|---|---|
| 10 | [10] |
| 9 | [9] |
| 2 | [2] |
| 5 | [2, 5] |
| 3 | [2, 3] |
| 7 | [2, 3, 7] |
| 101 | [2, 3, 7, 101] |
| 18 | [2, 3, 7, 18] |

`tails` is **not** an actual subsequence (it can mix elements from different ones); only its length is meaningful.

**Relatives of LIS:**

| Problem | Reduction |
|---|---|
| Russian Doll Envelopes | sort by width ascending, height **descending**; LIS on heights |
| Number of LIS | `O(n²)` DP keeping `(length, count)` per index |
| Longest Divisible Subset | sort; `dp[i]` = longest chain ending at `i` with `a[i] % a[j] == 0` |
| Maximum length of pair chain | sort by end; greedy (Chapter 4) or LIS-style DP |

```python
def max_envelopes(envelopes):
    envelopes.sort(key=lambda e: (e[0], -e[1]))  # equal widths: taller first, so they cannot chain
    return length_of_lis([h for _, h in envelopes])

assert max_envelopes([[5, 4], [6, 4], [6, 7], [2, 3]]) == 3
assert max_envelopes([[1, 1], [1, 1], [1, 1]]) == 1
```

#### 3.8 Interval DP

When the answer for a **range** `i..j` is built from **smaller ranges inside it**, the state is the pair `(i, j)` and you fill by **increasing length**.

**Longest Palindromic Subsequence.**

1. *State:* `dp[i][j]` = the longest palindromic subsequence in `s[i..j]`.
2. *Ends equal:* they can be the outer pair: `2 + dp[i + 1][j − 1]`. *Ends differ:* drop one: `max(dp[i + 1][j], dp[i][j − 1])`.
3. *Base:* `dp[i][i] = 1`.
4. *Order:* `i` from right to left (so `i + 1` is ready), `j` from left to right.

```python
def longest_palindrome_subseq(s):
    n = len(s)
    dp = [[0] * n for _ in range(n)]
    for i in range(n - 1, -1, -1):
        dp[i][i] = 1
        for j in range(i + 1, n):
            if s[i] == s[j]:
                dp[i][j] = 2 + dp[i + 1][j - 1]
            else:
                dp[i][j] = max(dp[i + 1][j], dp[i][j - 1])
    return dp[0][n - 1] if n else 0

assert longest_palindrome_subseq("bbbab") == 4
assert longest_palindrome_subseq("cbbd") == 2
```

**Burst Balloons** (the classic hard interval DP). *Bursting balloon `k` earns `left × nums[k] × right`, where `left` and `right` are its current neighbors. Maximize the total.*

1. *The trap:* thinking about the **first** balloon to burst. Its neighbors change everything afterward.
2. *The insight:* think about the **last** balloon to burst in the range `(i, j)` (exclusive bounds). When `k` is last, its neighbors are exactly `i` and `j` (everything between is gone), and the two sides `(i, k)` and `(k, j)` were solved independently.
3. `dp[i][j] = max over k in (i, j) of dp[i][k] + nums[i] × nums[k] × nums[j] + dp[k][j]`, with `1`s padded at both ends.

```python
def max_coins(nums):
    a = [1] + nums + [1]
    n = len(a)
    dp = [[0] * n for _ in range(n)]
    for length in range(2, n):                   # the gap between the exclusive bounds
        for i in range(n - length):
            j = i + length
            for k in range(i + 1, j):            # k is the LAST balloon burst between i and j
                dp[i][j] = max(dp[i][j], dp[i][k] + a[i] * a[k] * a[j] + dp[k][j])
    return dp[0][n - 1]

assert max_coins([3, 1, 5, 8]) == 167
assert max_coins([1, 5]) == 10
```

`O(n³)`. **"Choose the last action"** is the key idea for many interval DPs (also Minimum Cost to Cut a Stick, matrix chain multiplication).

#### 3.9 State machines (the stock problems)

At each day you are in a **mode**: holding a stock, not holding, in cooldown... The state is `(day, mode)`, and each mode's value is computed from the previous day's modes.

**Best Time to Buy and Sell Stock with Cooldown.** After selling, you must wait one day before buying.

```text
modes:  hold  (own a share)
        sold  (sold today: tomorrow is cooldown)
        rest  (own nothing, free to buy)

hold' = max(hold, rest − price)       keep holding, or buy today
sold' = hold + price                   sell today
rest' = max(rest, sold)                stay resting, or the cooldown ends
```

```python
def max_profit_cooldown(prices):
    hold, sold, rest = float("-inf"), 0, 0
    for p in prices:
        hold, sold, rest = max(hold, rest - p), hold + p, max(rest, sold)
    return max(sold, rest)

assert max_profit_cooldown([1, 2, 3, 0, 2]) == 3        # buy, sell, cooldown, buy, sell
assert max_profit_cooldown([1]) == 0
```

**◆ Cover this. Why compute all three from the *old* values in one tuple assignment?** Each new mode must use **yesterday's** modes. Updating `hold` first and then using the new `hold` for `sold` would let you buy and sell on the same day.

| Stock variant | Modes / extra state |
|---|---|
| one transaction | min price so far (Book 2) |
| unlimited transactions | `hold`, `free` |
| with a fee | subtract the fee when selling |
| with cooldown | `hold`, `sold`, `rest` |
| at most `k` transactions | `hold[t]`, `free[t]` for `t = 1..k` |

```python
def max_profit_k(k, prices):
    hold = [float("-inf")] * (k + 1)             # hold[t]: holding, using transaction t
    free = [0] * (k + 1)                         # free[t]: not holding, after t transactions
    for p in prices:
        for t in range(1, k + 1):
            hold[t] = max(hold[t], free[t - 1] - p)       # buying starts transaction t
            free[t] = max(free[t], hold[t] + p)           # selling finishes it
    return free[k]

assert max_profit_k(2, [3, 3, 5, 0, 0, 3, 1, 4]) == 6
assert max_profit_k(2, [2, 4, 1]) == 2
assert max_profit_k(1, [7, 1, 5, 3, 6, 4]) == 5
```

(Within a day, using the just-updated `hold[t]` when computing `free[t]` means buying and selling on the same day, which gains nothing, so it is harmless here.)

#### 3.10 Choosing the family (the key skill)

> **"What is being chosen? Is there a capacity? Is it about a range? Am I in one of a few modes over time?"**

| Signal | Family | State |
|---|---|---|
| choose items under a sum/weight limit | knapsack | `dp[capacity]` (+ items) |
| "split into two equal / target sum with ±" | 0/1 knapsack feasibility or count | `dp[sum]` |
| "longest increasing / chain / nested" | LIS | `tails` or `dp[i]` ending at `i` |
| "range `i..j`", "palindrome subsequence", "burst / merge / cut" | interval DP | `dp[i][j]` by length |
| "buy/sell", "cooldown", "fee", modes that alternate | state machine | `(day, mode)` |
| a small set of used items (`n <= 20`) | bitmask DP | `dp[mask]` (Chapter 6) |

#### 3.11 Reductions

**Target Sum** (`+` or `−` before each number to reach `target`): if `P` is the sum of the `+` numbers and `N` of the `−` numbers, `P − N = target` and `P + N = total`, so `P = (total + target) / 2`. Count subsets with sum `P`: a 0/1 knapsack count.

```python
def find_target_sum_ways(nums, target):
    total = sum(nums)
    if abs(target) > total or (total + target) % 2:
        return 0
    p = (total + target) // 2
    dp = [1] + [0] * p
    for x in nums:
        for s in range(p, x - 1, -1):
            dp[s] += dp[s - x]
    return dp[p]

assert find_target_sum_ways([1, 1, 1, 1, 1], 3) == 5
assert find_target_sum_ways([1], 1) == 1
assert find_target_sum_ways([0, 0, 1], 1) == 4           # zeros double the count
```

**Last Stone Weight II** (smash stones, minimize the final weight) = split into two groups with sums as close as possible = the largest reachable subset sum `<= total / 2`.

---

### Part C: Practice

#### 3.12 Worked problems, with the thinking written out

##### Problem 1: Ones and Zeroes (two capacities)

**Restate.** Strings of `0`s and `1`s; choose as many as possible using at most `m` zeros and `n` ones.

**Think.** A 0/1 knapsack with **two** capacities: `dp[z][o]` = the most strings using at most `z` zeros and `o` ones. Loop both capacities downward.

```python
def find_max_form(strs, m, n):
    dp = [[0] * (n + 1) for _ in range(m + 1)]
    for s in strs:
        zeros, ones = s.count("0"), s.count("1")
        for z in range(m, zeros - 1, -1):
            for o in range(n, ones - 1, -1):
                dp[z][o] = max(dp[z][o], 1 + dp[z - zeros][o - ones])
    return dp[m][n]

assert find_max_form(["10", "0001", "111001", "1", "0"], 5, 3) == 4
assert find_max_form(["10", "0", "1"], 1, 1) == 2
```

##### Problem 2: Last Stone Weight II

```python
def last_stone_weight_ii(stones):
    total = sum(stones)
    reachable = 1                                # bit s is set if sum s is reachable
    for x in stones:
        reachable |= reachable << x
    half = total // 2
    best = max(s for s in range(half + 1) if reachable >> s & 1)
    return total - 2 * best

assert last_stone_weight_ii([2, 7, 4, 1, 8, 1]) == 1
assert last_stone_weight_ii([31, 26, 33, 21, 40]) == 5
```

(The bitset: shifting left by `x` adds `x` to every reachable sum; `|` keeps the old sums (not taking `x`). Each stone is used once because the shift uses the old set.)

##### Problem 3: Number of Longest Increasing Subsequences

**Think.** For each `i`, keep `length[i]` and `count[i]` (how many LIS of that length end at `i`). For `j < i` with `a[j] < a[i]`: a longer length resets the count; an equal length adds to it.

```python
def find_number_of_lis(nums):
    n = len(nums)
    length, count = [1] * n, [1] * n
    for i in range(n):
        for j in range(i):
            if nums[j] < nums[i]:
                if length[j] + 1 > length[i]:
                    length[i], count[i] = length[j] + 1, count[j]
                elif length[j] + 1 == length[i]:
                    count[i] += count[j]
    best = max(length, default=0)
    return sum(c for l, c in zip(length, count) if l == best)

assert find_number_of_lis([1, 3, 5, 4, 7]) == 2
assert find_number_of_lis([2, 2, 2, 2, 2]) == 5
```

##### Problem 4: Palindromic Substrings count and Minimum Insertions (interval DP)

**Minimum Insertion Steps to Make a String Palindrome** = `len(s) − LPS(s)`: the characters not in the longest palindromic subsequence each need a partner inserted.

```python
def min_insertions(s):
    return len(s) - longest_palindrome_subseq(s)

assert min_insertions("zzazz") == 0
assert min_insertions("mbadm") == 2
assert min_insertions("leetcode") == 5
```

##### Problem 5: Best Time to Buy and Sell with Transaction Fee

```python
def max_profit_fee(prices, fee):
    hold, free = float("-inf"), 0
    for p in prices:
        hold, free = max(hold, free - p), max(free, hold + p - fee)
    return free

assert max_profit_fee([1, 3, 2, 8, 4, 9], 2) == 8
assert max_profit_fee([1, 3, 7, 5, 10, 3], 3) == 6
```

##### Problem 6: Minimum Cost to Cut a Stick (interval DP, "last cut")

**Restate.** A stick of length `n`; cut at given positions in any order; each cut costs the current piece's length. Minimize the total.

**Think.** Like Burst Balloons, think about the **first** cut in a segment `(i, j)` between two **existing** cut points: it costs the segment's length, then splits it into independent segments. `dp[i][j] = (cuts[j] − cuts[i]) + min over k of dp[i][k] + dp[k][j]`.

```python
def min_cost_cut(n, cuts):
    c = [0] + sorted(cuts) + [n]
    m = len(c)
    dp = [[0] * m for _ in range(m)]
    for length in range(2, m):
        for i in range(m - length):
            j = i + length
            dp[i][j] = (c[j] - c[i]) + min(dp[i][k] + dp[k][j] for k in range(i + 1, j))
    return dp[0][m - 1]

assert min_cost_cut(7, [1, 3, 4, 5]) == 16
assert min_cost_cut(9, [5, 6, 1, 4, 2]) == 22
```

#### 3.13 Variations: what changes in a new problem

| Variation | What changes |
|---|---|
| Each item limited to `c` copies | split into powers of two, then 0/1 (or a loop over copies) |
| Minimize the number of items | `min` with `+ 1`, unreachable = infinity |
| Count subsets reaching a sum | `+=`, base `dp[0] = 1` |
| Two capacities | 2D `dp` (Ones and Zeroes) |
| LIS, non-decreasing | `bisect_right` instead of `bisect_left` |
| Stock with `k` transactions | arrays of size `k + 1` |

#### 3.14 Mistakes, with inputs that expose them

| Mistake | Failing input | What goes wrong |
|---|---|---|
| Upward loop in 0/1 knapsack | `can_partition([1, 2, 5])` (`target 4`) | reuses `1` or `2` and returns True |
| Downward loop for unbounded | `change(4, [2])` | counts only one use of 2 |
| Amounts outside when counting combinations | `change(3, [1, 2])` | counts `1+2` and `2+1`: 3 instead of 2 |
| LIS `tails` treated as the subsequence | `[3, 1, 2]` | `tails = [1, 2]` happens to work; `[2, 5, 1]` gives `tails [1, 5]`, not a real subsequence |
| Interval DP filled in the wrong order | Burst Balloons by `i` only | reads ranges not yet computed |
| Burst Balloons thinking "first burst" | any | the subproblems are not independent |
| Stock updates using today's new values | cooldown | buys and sells on the same day |
| Target Sum without the parity check | `[1]`, target 2 | non-integer `P` |

#### 3.15 Logic-building drills

**D1. Fill** `tails` for LIS on `[4, 10, 4, 3, 8, 9]`. What is the length?
**D2. Classify** (family, state, combine, loop direction): (a) "the fewest perfect squares summing to `n`"; (b) "can you reach exactly 15 using each of `[3, 7, 5, 9]` at most once?"; (c) "the maximum profit with at most 2 transactions"; (d) "the minimum cost to merge stones into one pile (adjacent piles only)".
**D3. Spot the bug.**

```python
def can_partition_bad(nums):
    total = sum(nums)
    if total % 2:
        return False
    t = total // 2
    dp = [True] + [False] * t
    for x in nums:
        for s in range(x, t + 1):
            dp[s] = dp[s] or dp[s - x]
    return dp[t]
```

**D4. Rearrange** the 0/1 knapsack:

```text
A.             dp[w] = max(dp[w], val + dp[w - wt])
B.     return dp[capacity]
C.         for w in range(capacity, wt - 1, -1):
D.     for wt, val in zip(weights, values):
E.     dp = [0] * (capacity + 1)
F. def knapsack_01(weights, values, capacity):
```

*Answers.* D1. `[4]`, `[4, 10]`, `[4, 10]`, `[3, 10]`, `[3, 8]`, `[3, 8, 9]` → 3. D2. (a) unbounded knapsack, `min` + 1, upward; (b) 0/1 feasibility, `or`, downward; (c) state machine with `k = 2`; (d) interval DP over `(i, j)`, choosing the split point. D3. The loop runs **upward**, so a number can be reused: `[1, 2, 5]` (total 8, target 4) becomes reachable as `2 + 2` or `1 + 1 + 2` and wrongly returns True. Loop downward. D4. F, E, D, C, A, B.

#### 3.16 Exercises with answers

**Easy.** (1) *Counting ways to make change* (Coin Change II, above).
**Medium.** (2) *Longest String Chain* (each word adds one letter). (3) *Best Time to Buy and Sell Stock II* (state machine). (4) *Longest Arithmetic Subsequence* (`dp[i][diff]`).
**Hard.** (5) *Best Time to Buy and Sell Stock III* (`k = 2`, above). (6) *Strange Printer* (interval DP; sketch the recurrence).

```python
# 2
def longest_str_chain(words):
    best = {}
    for w in sorted(words, key=len):
        best[w] = 1 + max((best.get(w[:i] + w[i + 1:], 0) for i in range(len(w))), default=0)
    return max(best.values())
assert longest_str_chain(["a", "b", "ba", "bca", "bda", "bdca"]) == 4
assert longest_str_chain(["abcd", "dbqca"]) == 1

# 3
def max_profit_unlimited(prices):
    hold, free = float("-inf"), 0
    for p in prices:
        hold, free = max(hold, free - p), max(free, hold + p)
    return free
assert max_profit_unlimited([7, 1, 5, 3, 6, 4]) == 7

# 4
def longest_arith_seq_length(nums):
    dp = [{} for _ in nums]                      # dp[i][d] = longest sequence ending at i with step d
    best = 0
    for i in range(len(nums)):
        for j in range(i):
            d = nums[i] - nums[j]
            dp[i][d] = dp[j].get(d, 1) + 1
            best = max(best, dp[i][d])
    return best
assert longest_arith_seq_length([3, 6, 9, 12]) == 4
assert longest_arith_seq_length([9, 4, 7, 2, 10]) == 3
assert longest_arith_seq_length([20, 1, 15, 3, 10, 5, 8]) == 4
```

(6) `dp[i][j]` = the fewest turns to print `s[i..j]`. Print `s[i]` alone first: `1 + dp[i+1][j]`; or, for any `k` in `(i, j]` with `s[k] == s[i]`, extend the first turn to cover `k`: `dp[i+1][k−1] + dp[k][j]`. Take the minimum. `O(n³)`.

#### 3.17 Interview questions

**Q: 0/1 versus unbounded knapsack in one array?** 0/1: iterate the capacity downward so each item is used once. Unbounded: iterate upward so the item can be reused.

**Q: How do you count combinations versus permutations of coins?** Coins in the outer loop count combinations; amounts in the outer loop count ordered sequences.

**Q: How does the `O(n log n)` LIS work?** Keep the smallest tail of each length; binary-search the position of each new value; the length of the tails list is the answer.

**Q: How do you approach Burst Balloons?** Interval DP choosing the **last** balloon to burst in each range, so its neighbors are the fixed range bounds.

**Q: How do you model stock problems?** A small state machine (holding / not holding / cooldown, transactions used), updated each day from the previous day's values.

#### 3.18 The ladder: from basic to advanced

| Rung | Problem | New idea | The question that unlocks it |
|---|---|---|---|
| 1 | Partition Equal Subset Sum | 0/1 feasibility, downward | "Can each item be reused?" |
| 2 | Coin Change II | unbounded count, coins outside | "Combinations or orders?" |
| 3 | Target Sum | algebra → subset count | "Can I rewrite ± as a subset?" |
| 4 | Ones and Zeroes | two capacities | "How many limits?" |
| 5 | LIS (`n log n`) | smallest tails | "Which tail is best to keep?" |
| 6 | Russian Doll Envelopes | sort trick + LIS | "How do equal widths break it?" |
| 7 | Stock with Cooldown | state machine | "What modes am I in?" |
| 8 | Stock III / IV | transactions as state | "How many transactions used?" |
| 9 | Longest Palindromic Subsequence | interval DP by length | "Do the ends match?" |
| 10 | Burst Balloons | the last action in a range | "Which choice makes the subproblems independent?" |

#### 3.19 Pattern card and problem list

| Part | Content |
|---|---|
| **Signal** | capacity / target sum; longest chain; range `i..j`; buy/sell modes |
| **Idea** | knapsack (take/skip under capacity), LIS (smallest tails), interval (by length, last action), state machine (modes per step) |
| **Template** | `for item: for w in range(cap, wt − 1, −1): dp[w] = best(dp[w], dp[w − wt] + val)` |
| **Invariant** | each cell reads values that mean the intended item set |
| **Traps** | loop direction; loop order; tails ≠ subsequence; interval order; same-day stock updates |

| Problem | Difficulty | Hint 1 | Hint 2 |
|---|---|---|---|
| Partition Equal Subset Sum | medium | target `total / 2` | downward |
| Coin Change II | medium | coins outside | upward |
| Target Sum | medium | `P = (total + target) / 2` | count subsets |
| LIS | medium | tails + bisect | |
| Stock with Cooldown | medium | three modes | tuple update |
| Burst Balloons | hard | last balloon | pad with 1s |

#### 3.20 Recall quiz (close the book)

1. Why does 0/1 knapsack loop the capacity downward?
2. What decides whether Coin Change counts combinations or orders?
3. Explain the `tails` array of LIS and why it stays sorted.
4. In Burst Balloons, why choose the *last* balloon?
5. Write the cooldown state machine.
6. How does Target Sum become a subset-sum count?

#### 3.21 Recap

- **Knapsack:** take or skip under a capacity; one array; **downward** = each item once, **upward** = unlimited; **items outside** = combinations, **capacity outside** = orders.
- **LIS:** `O(n²)` "ending here" or `O(n log n)` smallest tails; envelopes via sort + LIS.
- **Interval DP:** `dp[i][j]` by increasing length; choose the split or the **last action** so subproblems are independent.
- **State machines:** a few modes per step (hold / free / cooldown / transactions), updated from the previous step only.

---

## Chapter 4: Greedy algorithms

**How to read this chapter.** A greedy algorithm makes the **locally best choice** at every step and never reconsiders. It is the simplest kind of algorithm and the easiest to get **wrong**, because many natural greedy rules fail. **Part A** shows a greedy rule that works, one that fails, and the method that tells them apart: the **exchange argument**. **Part B** gives the common greedy patterns (sort then take; farthest reach; running balance; two passes; a heap of candidates) and a checklist for testing a rule before trusting it. **Part C** is practice.

---

### Part A: Understand the tool

#### 4.1 What problem does this solve?

- Attend as many meetings as possible in one room.
- Reach the end of an array of jump lengths with the fewest jumps.
- Give candy to children so higher-rated neighbors get more, using as little candy as possible.
- Find a gas station from which you can drive around a circle.

These can be solved by DP or search, but a well-chosen greedy rule solves them in one pass (often after sorting) with `O(1)` extra memory.

In one sentence: *repeatedly make the choice that looks best now, but only after proving that some optimal solution makes that same choice.*

#### 4.2 Try it first

Fifteen minutes, with a pencil.

> **Warm-up A.** Meetings `[1, 4], [3, 5], [0, 6], [5, 7], [3, 9], [5, 9], [6, 10], [8, 11], [8, 12], [2, 14], [12, 16]`. Pick as many as possible with no overlaps. Try three rules: (1) shortest first, (2) earliest start first, (3) earliest **end** first. Which wins?
>
> **Warm-up B.** Coins `[1, 3, 4]`, amount 6. "Always take the biggest coin that fits." How many coins? Is it the fewest?

#### 4.3 Building the idea from nothing

##### Step 1: A rule that works (Warm-up A)

**Earliest end first:** sort by end time; take a meeting if it starts at or after the end of the last one taken.

```python
def max_meetings(intervals):
    count, last_end = 0, float("-inf")
    for start, end in sorted(intervals, key=lambda iv: iv[1]):
        if start >= last_end:                    # fits after the last chosen meeting
            count += 1
            last_end = end
    return count

meetings = [[1, 4], [3, 5], [0, 6], [5, 7], [3, 9], [5, 9], [6, 10], [8, 11], [8, 12], [2, 14], [12, 16]]
assert max_meetings(meetings) == 4               # [1,4], [5,7], [8,11], [12,16]
```

The other rules fail on small inputs:

| Rule | Counterexample | Greedy picks | Best |
|---|---|---|---|
| earliest start | `[0, 10], [1, 2], [3, 4]` | `[0, 10]` → 1 | `[1, 2], [3, 4]` → 2 |
| shortest first | `[0, 5], [4, 7], [6, 10]` | `[4, 7]` → 1 | `[0, 5], [6, 10]` → 2 |
| **earliest end** | (none: it is always optimal) | | |

##### Step 2: A rule that fails (Warm-up B)

"Biggest coin first" for 6 with `[1, 3, 4]`: `4 + 1 + 1` = 3 coins. But `3 + 3` = 2. The greedy choice (take 4) is **not** part of any optimal solution. Coin Change needs DP (Chapter 1).

**◆ Cover this. What is the difference between the two situations?** For meetings, we can **prove** that taking the earliest-ending meeting never hurts. For coins, taking the 4 can hurt. A greedy algorithm is correct only when such a proof exists.

##### Step 3: The exchange argument

**The method:** take **any** optimal solution. Show that you can **exchange** its first choice for the greedy choice without making it worse. Then the greedy choice is part of some optimal solution, and the rest of the problem has the same shape: repeat.

**For meetings:** let `g` be the meeting that ends first overall. Let `O` be an optimal schedule, and `o` its first meeting. `g` ends no later than `o` (it ends first of all). Replace `o` by `g` in `O`: `g` ends no later than `o`, so it cannot overlap anything that came after `o`. The schedule is still valid and has the same size. So some optimal schedule starts with `g`. ∎

**Why coins fail the exchange:** an optimal solution for 6 with `[1, 3, 4]` is `{3, 3}`. Exchanging a 3 for the greedy 4 gives `{4, 3}` = 7, which is invalid; nothing fixes it with two coins. The exchange is impossible, so the greedy rule has no proof (and indeed fails).

> **The idea in plain words.** Greedy = always take the locally best option. It is correct only if you can swap any optimal solution's choice for the greedy one without losing. Test the rule on small counterexamples before trusting it.

**One picture.** Packing a day with errands: leaving each errand as early as possible keeps the most time free for the rest.

#### 4.4 The tool: the recipe

1. **Find a candidate rule** (sort by something; take the largest/smallest/earliest).
2. **Try to break it** with tiny inputs (2–4 items). Try the rules from the Warm-up table.
3. **Prove it** with an exchange argument (or "greedy stays ahead": after each step, greedy is at least as good as any other solution).
4. **Implement:** usually a sort and one pass, or a heap.
5. **If the proof fails, use DP.**

#### 4.5 Why greedy can be correct

Two standard proofs:

- **Exchange argument:** any optimal solution can be transformed, choice by choice, into the greedy one without getting worse.
- **Greedy stays ahead:** after `k` steps, the greedy partial solution is at least as good (for example, ends earlier, reaches farther) as the first `k` steps of any solution. So it finishes at least as well.

#### 4.6 What it costs

Usually **`O(n log n)`** for the sort plus `O(n)` for the pass, or `O(n log n)` with a heap. Often `O(1)` extra space.

---

### Part B: Use the tool

#### 4.7 When to use it: three questions

1. **Is there a natural ordering** (by end time, by deadline, by ratio, by size) after which a simple rule decides each item?
2. **Can I prove** (exchange / stays ahead) that the local choice is safe?
3. **Does a tiny counterexample break it?** If yes, it is DP or search.

**Words:** "maximum number of non-overlapping", "minimum number of arrows/platforms/rooms", "earliest", "assign", "schedule", "jump game", "gas station", "candy", "boats", "two city scheduling", "minimum number of operations", "largest number", "partition labels".

#### 4.8 When NOT to use greedy

| Situation | Why it fails | Use instead |
|---|---|---|
| Coin Change with arbitrary coins | biggest-first is not optimal | DP |
| 0/1 knapsack | best value/weight ratio first fails with whole items | DP |
| Longest path, most problems with "total over choices" | local choices interact | DP |
| You cannot construct a proof and a brute force disagrees on random tests | | DP / search |

**Fractional knapsack** (items can be split) **is** greedy: take items by value/weight ratio. The 0/1 version is not.

**Test a greedy rule against a brute force** on small random inputs (Book 1, Chapter 9). It is the fastest way to catch a wrong rule.

#### 4.9 The greedy patterns (the key skill)

| Pattern | Rule | Examples |
|---|---|---|
| **Sort, then take what fits** | by end time / deadline / size | non-overlapping intervals, arrows, assign cookies, boats |
| **Farthest reach** | track the farthest index reachable | Jump Game I and II, video stitching |
| **Running balance** | track a sum; reset when it fails | Gas Station, Kadane |
| **Two passes** | left-to-right rule, then right-to-left | Candy, trapping rain water |
| **Heap of candidates** | always take the best available | IPO, course schedule III, reorganize string |
| **Last occurrence** | extend to the last index of anything seen | Partition Labels |
| **Pairwise sort rule** | `a` before `b` if `a + b > b + a` | Largest Number (Book 2) |
| **Count differences** | decide per item by a cost difference | Two City Scheduling |

**Worked derivation: Jump Game II (fewest jumps, farthest reach).**
1. *Think in levels (like BFS, Book 5):* the indices reachable with 1 jump form a range; with 2 jumps a further range; and so on.
2. *Track:* `end` = the farthest index reachable with the current number of jumps, and `farthest` = the farthest reachable with one more jump.
3. *When you reach `end`, you must jump:* `jumps += 1`, `end = farthest`.

```python
def jump(nums):
    jumps = end = farthest = 0
    for i in range(len(nums) - 1):               # we never jump FROM the last index
        farthest = max(farthest, i + nums[i])
        if i == end:                             # the current level is exhausted
            jumps += 1
            end = farthest
    return jumps

assert jump([2, 3, 1, 1, 4]) == 2
assert jump([2, 3, 0, 1, 4]) == 2
assert jump([0]) == 0
```

| i | nums[i] | farthest | end before | jump? | jumps | end after |
|---|---|---|---|---|---|---|
| 0 | 2 | 2 | 0 | yes | 1 | 2 |
| 1 | 3 | 4 | 2 | | 1 | 2 |
| 2 | 1 | 4 | 2 | yes | 2 | 4 |
| 3 | 1 | 4 | 4 | | 2 | 4 |

**Why it is correct (stays ahead):** after `k` jumps, `end` is the farthest index **any** sequence of `k` jumps can reach. Reaching the last index needs the first `k` with `end >= n − 1`.

**Worked derivation: Gas Station (running balance).** *`gas[i]` is gained at station `i`, `cost[i]` spent driving to `i + 1`. Find the start station to complete the circle, or −1.*

1. *If the total gas is less than the total cost*, it is impossible.
2. *Otherwise* a solution exists. Drive from a start, keeping the tank. If the tank goes negative at station `i`, **no station between the start and `i` can be a valid start** (each of them arrives at `i` with even less fuel, since the part before them contributed a non-negative amount). So restart from `i + 1`.

```python
def can_complete_circuit(gas, cost):
    if sum(gas) < sum(cost):
        return -1
    start = tank = 0
    for i in range(len(gas)):
        tank += gas[i] - cost[i]
        if tank < 0:
            start, tank = i + 1, 0               # nothing in [start, i] can work
    return start

assert can_complete_circuit([1, 2, 3, 4, 5], [3, 4, 5, 1, 2]) == 3
assert can_complete_circuit([2, 3, 4], [3, 4, 3]) == -1
```

**Worked derivation: Candy (two passes).** *Each child gets at least 1 candy; a child with a higher rating than a neighbor gets more than that neighbor. Minimum total.*

1. *Left neighbors:* from left to right, if `rating[i] > rating[i − 1]`, give `candy[i − 1] + 1`.
2. *Right neighbors:* from right to left, if `rating[i] > rating[i + 1]`, give at least `candy[i + 1] + 1` (keep the max of both passes).
3. Each pass satisfies one side without breaking the other.

```python
def candy(ratings):
    n = len(ratings)
    c = [1] * n
    for i in range(1, n):
        if ratings[i] > ratings[i - 1]:
            c[i] = c[i - 1] + 1
    for i in range(n - 2, -1, -1):
        if ratings[i] > ratings[i + 1]:
            c[i] = max(c[i], c[i + 1] + 1)
    return sum(c)

assert candy([1, 0, 2]) == 5
assert candy([1, 2, 2]) == 4
assert candy([1, 3, 4, 5, 2]) == 11
```

#### 4.10 The families

| Family | Examples |
|---|---|
| **Interval scheduling** | Non-overlapping Intervals, Minimum Arrows, Maximum Length of Pair Chain |
| **Reach** | Jump Game, Jump Game II, Video Stitching, Minimum Taps |
| **Balance** | Gas Station, Maximum Subarray |
| **Assignment by sorting** | Assign Cookies, Boats to Save People, Two City Scheduling |
| **Two passes** | Candy, Product of Array Except Self (not greedy, but the same two-pass shape) |
| **Heap greedy** | IPO, Task Scheduler, Course Schedule III, Furthest Building |
| **String construction** | Remove K Digits, Remove Duplicate Letters, Largest Number, Partition Labels |

#### 4.11 Reductions

**Two City Scheduling.** Send `n` people to city A and `n` to city B, minimizing cost. Sort people by `cost_A − cost_B` (how much cheaper A is): the first `n` go to A.

```python
def two_city_sched_cost(costs):
    costs = sorted(costs, key=lambda c: c[0] - c[1])
    n = len(costs) // 2
    return sum(c[0] for c in costs[:n]) + sum(c[1] for c in costs[n:])

assert two_city_sched_cost([[10, 20], [30, 200], [400, 50], [30, 20]]) == 110
```

**Exchange proof:** if someone with a smaller `A − B` difference goes to B while someone with a larger difference goes to A, swapping them reduces (or keeps) the total.

---

### Part C: Practice

#### 4.12 Worked problems, with the thinking written out

##### Problem 1: Jump Game (farthest reach)

```python
def can_jump(nums):
    farthest = 0
    for i, x in enumerate(nums):
        if i > farthest:
            return False                         # this index cannot be reached
        farthest = max(farthest, i + x)
    return True

assert can_jump([2, 3, 1, 1, 4]) is True
assert can_jump([3, 2, 1, 0, 4]) is False
```

##### Problem 2: Assign Cookies

**Restate.** Child `i` is content with a cookie of size `>= g[i]`. Each child gets at most one cookie. Maximize content children.

**Think.** Sort both. Give the **smallest** cookie that satisfies the **least greedy** remaining child (two pointers). Exchange argument: using a bigger cookie than needed never helps later children.

```python
def find_content_children(g, s):
    g, s = sorted(g), sorted(s)
    child = 0
    for cookie in s:
        if child < len(g) and cookie >= g[child]:
            child += 1
    return child

assert find_content_children([1, 2, 3], [1, 1]) == 1
assert find_content_children([1, 2], [1, 2, 3]) == 2
```

##### Problem 3: Partition Labels (last occurrence)

```python
def partition_labels(s):
    last = {ch: i for i, ch in enumerate(s)}
    out, start, end = [], 0, 0
    for i, ch in enumerate(s):
        end = max(end, last[ch])
        if i == end:
            out.append(end - start + 1)
            start = i + 1
    return out

assert partition_labels("ababcbacadefegdehijhklij") == [9, 7, 8]
```

##### Problem 4: Minimum Number of Arrows (sort by end)

```python
def find_min_arrow_shots(points):
    arrows, pos = 0, float("-inf")
    for start, end in sorted(points, key=lambda p: p[1]):
        if start > pos:
            arrows += 1
            pos = end                            # shoot at the end of the earliest-ending balloon
    return arrows

assert find_min_arrow_shots([[10, 16], [2, 8], [1, 6], [7, 12]]) == 2
assert find_min_arrow_shots([[1, 2], [2, 3], [3, 4], [4, 5]]) == 2
```

##### Problem 5: Hand of Straights (smallest first)

**Restate.** Can the cards be split into groups of `w` consecutive values?

**Think.** The **smallest** remaining card must **start** a group (nothing smaller can contain it). Take it and the next `w − 1` values; repeat.

```python
from collections import Counter

def is_n_straight_hand(hand, w):
    if len(hand) % w:
        return False
    count = Counter(hand)
    for x in sorted(count):
        k = count[x]
        if k:
            for v in range(x, x + w):
                if count[v] < k:
                    return False
                count[v] -= k                    # start k groups at x at once
    return True

assert is_n_straight_hand([1, 2, 3, 6, 2, 3, 4, 7, 8], 3) is True
assert is_n_straight_hand([1, 2, 3, 4, 5], 4) is False
```

##### Problem 6: Course Schedule III (heap greedy)

**Restate.** Courses `(duration, last_day)`; take one at a time; each must finish by its last day. Maximize the number taken.

**Think.**
1. Process courses by **deadline** (earliest first).
2. Take each course. If the total time now exceeds its deadline, **drop the longest course taken so far** (a max-heap of durations): that frees the most time while keeping the count the same or better.

```python
import heapq

def schedule_course(courses):
    taken, time = [], 0                          # max-heap of durations (negated)
    for duration, last in sorted(courses, key=lambda c: c[1]):
        heapq.heappush(taken, -duration)
        time += duration
        if time > last:
            time += heapq.heappop(taken)         # drop the longest (adds a negative number)
    return len(taken)

assert schedule_course([[100, 200], [200, 1300], [1000, 1250], [2000, 3200]]) == 3
assert schedule_course([[1, 2]]) == 1
assert schedule_course([[3, 2], [4, 3]]) == 0
```

#### 4.13 Variations: what changes in a new problem

| Variation | What changes |
|---|---|
| Intervals touching count as overlapping | `>` vs `>=` in the fit test |
| Maximize the number vs minimize removals | `n − kept` |
| Jump Game with negative constraints | maybe BFS or DP |
| Gas Station returning all valid starts | usually only one exists when total `>=` 0 |
| Candy on a circle | handle the wrap separately |

#### 4.14 Mistakes, with inputs that expose them

| Mistake | Failing input | What goes wrong |
|---|---|---|
| Greedy Coin Change | `[1, 3, 4]`, 6 | 3 coins instead of 2 |
| Sorting intervals by start for "keep the most" | `[0, 10], [1, 2], [3, 4]` | keeps 1 instead of 2 |
| Jump Game II counting the jump from the last index | `[0]` | returns 1 instead of 0 |
| Gas Station checking only the local tank | `[2, 3, 4]` / `[3, 4, 3]` | returns a start though the total is short |
| Candy with only one pass | `[1, 3, 4, 5, 2]` | the right neighbor rule is broken |
| Trusting a rule without a proof or random test | any | silent wrong answers |

#### 4.15 Logic-building drills

**D1. Break these rules** with a tiny input: (a) "for interval scheduling, take the interval with the fewest overlaps first" (hard to break: try it!); (b) "for fractional knapsack, take the item with the largest value first"; (c) "for Jump Game II, always jump to the farthest index".
**D2. Prove** "Assign Cookies: give each child the smallest cookie that fits" with an exchange argument, in three sentences.
**D3. Spot the bug.**

```python
def jump_bad(nums):
    jumps, i = 0, 0
    while i < len(nums) - 1:
        i += nums[i]
        jumps += 1
    return jumps
```

**D4. Rearrange** Gas Station:

```text
A.             start, tank = i + 1, 0
B.     return start
C.         tank += gas[i] - cost[i]
D.     if sum(gas) < sum(cost): return -1
E.         if tank < 0:
F.     start = tank = 0
G.     for i in range(len(gas)):
```

*Answers.* D1. (a) "fewest overlaps first" actually fails on a carefully built input (a classic counterexample needs about 11 intervals); this is why proofs matter more than intuition. (b) items `(value 10, weight 10)` and `(value 9, weight 1)`, capacity 10: largest value takes the first (10); by ratio you take the second plus 9/10 of the first (18). (c) `[2, 3, 1, 1, 4]`: from index 0, the farthest is index 2 (value 1), then 3, then 4: 3 jumps; the answer is 2 (0 → 1 → 4). D2. Suppose an optimal assignment gives the least greedy child a cookie bigger than the smallest that fits. Swap it with the smallest fitting cookie (given to someone else or unused). The least greedy child is still content, and the other child receives a bigger cookie, so remains content; the count is unchanged. D3. It always jumps the **full** length, which can land on a 0 or miss a better path (`[2, 3, 0, 1, 4]` jumps to the 0 and loops forever). Use the farthest-reach levels. D4. D, F, G, C, E, A, B.

#### 4.16 Exercises with answers

**Easy.** (1) *Lemonade Change* (give change with 5s and 10s greedily; prefer giving a 10 + 5 over three 5s).
**Medium.** (2) *Maximum Length of Pair Chain.* (3) *Minimum Number of Taps* (Book 2, Chapter 3). (4) *Boats to Save People* (Book 2, Chapter 4).
**Hard.** (5) *Minimum Number of Refueling Stops* (heap of passed stations' fuel).

```python
# 1
def lemonade_change(bills):
    fives = tens = 0
    for b in bills:
        if b == 5:
            fives += 1
        elif b == 10:
            if not fives:
                return False
            fives -= 1; tens += 1
        else:
            if tens and fives:
                tens -= 1; fives -= 1            # keep fives: they are more flexible
            elif fives >= 3:
                fives -= 3
            else:
                return False
    return True
assert lemonade_change([5, 5, 5, 10, 20]) is True
assert lemonade_change([5, 5, 10, 10, 20]) is False

# 2
def find_longest_chain(pairs):
    count, end = 0, float("-inf")
    for a, b in sorted(pairs, key=lambda p: p[1]):
        if a > end:
            count += 1
            end = b
    return count
assert find_longest_chain([[1, 2], [2, 3], [3, 4]]) == 2
assert find_longest_chain([[1, 2], [7, 8], [4, 5]]) == 3

# 5
def min_refuel_stops(target, start_fuel, stations):
    fuel, stops, passed = start_fuel, 0, []
    stations = stations + [[target, 0]]
    for pos, gas in stations:
        while fuel < pos:                        # cannot reach the next point: refuel at the best passed station
            if not passed:
                return -1
            fuel += -heapq.heappop(passed)
            stops += 1
        heapq.heappush(passed, -gas)
    return stops
assert min_refuel_stops(1, 1, []) == 0
assert min_refuel_stops(100, 1, [[10, 100]]) == -1
assert min_refuel_stops(100, 10, [[10, 60], [20, 30], [30, 30], [60, 40]]) == 2
```

(5) The trick is to **postpone** the decision: drive as far as you can; when you run out, pretend you refueled at the best station already passed. The heap holds the passed stations' fuel. It is a greedy with a provable exchange: using the largest available fuel first never needs more stops.

#### 4.17 Interview questions

**Q: How do you know a greedy algorithm is correct?** Prove it with an exchange argument or a "greedy stays ahead" argument; also test against a brute force on small random inputs.

**Q: Why is earliest-end-first optimal for interval scheduling?** Exchanging the first meeting of any optimal schedule for the earliest-ending meeting keeps the schedule valid and the same size.

**Q: When does greedy fail?** When a local choice can block a better global solution: 0/1 knapsack, coin change with arbitrary coins, most "best total over many interacting choices" problems.

**Q: Explain Gas Station's restart rule.** If the tank goes negative at station `i`, no start between the current start and `i` can work, so start from `i + 1`; a solution exists iff total gas >= total cost.

#### 4.18 The ladder: from basic to advanced

| Rung | Problem | New idea | The question that unlocks it |
|---|---|---|---|
| 1 | Assign Cookies | sort both, smallest that fits | "Does a bigger cookie ever help?" |
| 2 | Lemonade Change | prefer the less flexible change | "Which bill is more useful later?" |
| 3 | Jump Game | farthest reach | "Can this index be reached?" |
| 4 | Jump Game II | BFS levels as reach ranges | "When must I jump?" |
| 5 | Meetings / Non-overlapping | earliest end + exchange proof | "Which choice leaves the most room?" |
| 6 | Partition Labels | last occurrence | "How far must this part extend?" |
| 7 | Gas Station | running balance + restart | "Which starts are ruled out?" |
| 8 | Candy | two passes | "Can one side be fixed at a time?" |
| 9 | Two City Scheduling | sort by difference | "What does each person save?" |
| 10 | Course Schedule III / Refueling | heap greedy, drop the worst | "Can I undo the worst choice later?" |

#### 4.19 Pattern card and problem list

| Part | Content |
|---|---|
| **Signal** | a natural order + a simple local rule; schedule, reach, balance, assign |
| **Idea** | take the locally best choice; correct only with an exchange or stays-ahead proof |
| **Template** | `for item in sorted(items, key=rule): if fits(item): take(item)` |
| **Invariant** | some optimal solution agrees with every greedy choice so far |
| **Traps** | unproved rules; wrong sort key; one-pass fixes for two-sided rules |

| Problem | Difficulty | Hint 1 | Hint 2 |
|---|---|---|---|
| Jump Game II | medium | levels | `i == end` |
| Gas Station | medium | total check | restart after negative |
| Candy | hard | two passes | max of both |
| Non-overlapping Intervals | medium | sort by end | |
| Partition Labels | medium | last index | |
| Course Schedule III | hard | sort by deadline | drop the longest |

#### 4.20 Recall quiz (close the book)

1. What is an exchange argument? Prove earliest-end-first with it.
2. Give an input that breaks greedy Coin Change.
3. Explain Jump Game II with reach levels.
4. Why does Gas Station restart from `i + 1`?
5. Why does Candy need two passes?
6. How do you test a greedy rule quickly?

#### 4.21 Recap

- **Greedy** takes the locally best choice and never looks back. It is correct only with a proof: an **exchange argument** or **greedy stays ahead**.
- **Patterns:** sort then take what fits; farthest reach; running balance; two passes; heap of candidates (drop the worst); last occurrence; sort by difference.
- **Test** every greedy rule against a brute force on small inputs. If a counterexample exists, use DP.

---

## Chapter 5: Intervals and sweep lines

**How to read this chapter.** An **interval** is a pair `[start, end]`: a meeting, a booking, a segment of road, a range of days. Interval problems look different from each other (merge, insert, rooms, skyline) but almost all of them are solved by **one move: put the intervals in order, then walk through once**. **Part A** builds that move and its two variants (sort by start, sort by end) and the **sweep line** (turn intervals into events). **Part B** gives the decision rules: which sort, which comparison (`<` or `<=`), and which tool (pointer, heap, difference array). **Part C** is practice. Do the warm-ups before reading the solutions.

---

### Part A: Understand the tool

#### 5.1 What problem does this solve?

- Merge overlapping meetings into blocks of busy time.
- Insert a new booking into a sorted calendar.
- Find the fewest meeting rooms that cover all meetings.
- Find when two people are both free.
- Find the outline (skyline) of a set of buildings.

The brute force compares **every pair** of intervals: `O(n²)`. Sorting makes overlapping intervals **neighbors**, so one pass with `O(1)` or `O(log n)` work per interval gives `O(n log n)` in total, and the sort is the only expensive step.

In one sentence: *sort so that overlap can only happen with the previous interval (or the few active ones), then sweep.*

#### 5.2 Try it first

Fifteen minutes, with a pencil. Draw a number line.

> **Warm-up A.** Intervals `[1,3], [8,10], [2,6], [15,18]`. Merge all overlapping ones by eye. Then write down the steps you used. What did you do **first**, without noticing?
>
> **Warm-up B.** Meetings `[0,30], [5,10], [15,20]`. How many rooms are needed? Walk a finger along the time line from left to right. What do you count, and when does the count change?
>
> **Warm-up C.** `[1,4]` and `[4,5]`. Do they overlap? Your answer depends on the problem statement. Write down a sentence for each answer ("touching counts as overlap" or "does not").

#### 5.3 Building the idea from nothing

##### Step 1: Two intervals overlap when...

`[a, b]` and `[c, d]` overlap when `a <= d` **and** `c <= b` (closed intervals; use `<` for half-open "end is exclusive" intervals). The pair is **disjoint** when one ends before the other starts: `b < c` or `d < a`.

Learn the **disjoint** form. It is one `or`, and its negation is the overlap test. Overlap tests written directly with four cases are where most bugs live.

##### Step 2: Why sorting by start helps (Warm-up A)

When you merged by eye you probably read the intervals **left to right**. That is the sort. After sorting by start:

```
[1,3] [2,6] [8,10] [15,18]
```

Each interval can only overlap the **block we are currently building**, because everything before the block ended earlier than the block's end, and everything after starts later than this interval's start.

**◆ Cover this. After sorting by start, what single number do you need to remember about the block you are building?** Its **end** (the farthest end so far). A new interval overlaps the block exactly when `start <= block_end`.

```python
def merge(intervals):
    intervals = sorted(intervals, key=lambda iv: iv[0])
    out = []
    for start, end in intervals:
        if out and start <= out[-1][1]:          # overlaps the current block
            out[-1][1] = max(out[-1][1], end)     # extend (the new end may be smaller: [1,10] then [2,3])
        else:
            out.append([start, end])              # a new block
    return out

assert merge([[1, 3], [2, 6], [8, 10], [15, 18]]) == [[1, 6], [8, 10], [15, 18]]
assert merge([[1, 4], [4, 5]]) == [[1, 5]]         # touching counts as overlap here
assert merge([[1, 10], [2, 3]]) == [[1, 10]]       # the max() matters
```

Trace on `[[1,3],[2,6],[8,10],[15,18]]`:

| start,end | `out` before | test `start <= out[-1][1]` | `out` after |
|---|---|---|---|
| 1,3 | `[]` | out empty | `[[1,3]]` |
| 2,6 | `[[1,3]]` | 2 <= 3 yes | `[[1,6]]` |
| 8,10 | `[[1,6]]` | 8 <= 6 no | `[[1,6],[8,10]]` |
| 15,18 | `[[1,6],[8,10]]` | 15 <= 10 no | `[[1,6],[8,10],[15,18]]` |

##### Step 3: Counting overlaps with a moving finger (Warm-up B)

For rooms you do not need the merged blocks. You need the **maximum number of meetings happening at the same time**. Move a finger along the time line. The count goes **up by 1 at every start** and **down by 1 at every end**. The answer is the highest the count ever gets.

That is a **sweep line**: turn each interval into two **events** `(time, +1)` and `(time, −1)`, sort the events, and add them up.

```python
def max_overlap(intervals):
    events = []
    for start, end in intervals:
        events.append((start, 1))
        events.append((end, -1))
    events.sort()                                  # at equal times, -1 sorts before +1
    current = best = 0
    for _, delta in events:
        current += delta
        best = max(best, current)
    return best

assert max_overlap([[0, 30], [5, 10], [15, 20]]) == 2
assert max_overlap([[7, 10], [2, 4]]) == 1
assert max_overlap([[1, 2], [2, 3]]) == 1          # touching: the end at 2 is processed first
```

The tie rule is **Warm-up C in code**. Sorting tuples puts `(2, -1)` before `(2, 1)`, so an interval ending at 2 frees the room before another starting at 2 takes it. To make touching intervals **conflict**, use `(start, 1)` and `(end + 1, -1)`, or sort with the starts first.

> **The idea in plain words.** Sort so overlap is local. Then either keep **one running block** (merging) or turn intervals into **+1/−1 events** (counting). Decide on touching intervals before you write a single comparison.

**One picture.** Cars on a road: each car enters at its start and leaves at its end. The number of cars on the road at any moment is the running sum of events.

#### 5.4 The tool: the recipe

1. **Decide the semantics.** Closed `[a, b]` or half-open `[a, b)`? Does touching count as overlap? Write it down.
2. **Choose the order:**
   - sort by **start** to merge, insert, and answer "is anything overlapping";
   - sort by **end** to pick the maximum number of non-overlapping intervals (Chapter 4);
   - make **events** to count, or to find the busiest time.
3. **Walk once**, keeping only the state you need: the current block, a heap of end times, a running count.
4. **Test the edges:** one interval, touching intervals, nested intervals (`[1,10], [2,3]`), identical intervals, unsorted input.

#### 5.5 Why it is correct

**Merge.** After sorting by start, when we reach interval `I` every earlier interval has start `<= I.start`. The last block's end is the farthest end among all earlier intervals in that block. If `I.start` is beyond it, nothing earlier can reach `I`, and nothing later (starting even later) can reach back to earlier blocks. So `I` begins a new block. Otherwise `I` overlaps the block and extends it.

**Sweep.** The running sum at time `t` equals (starts at or before `t`) − (ends before `t`), which is exactly the number of intervals active at `t`. The maximum over all event times is the maximum over all times, because the count only changes at events.

#### 5.6 What it costs

| Approach | Time | Space |
|---|---|---|
| Compare all pairs | `O(n²)` | `O(1)` |
| Sort + one pass (merge) | `O(n log n)` | `O(n)` output |
| Sort + events | `O(n log n)` | `O(n)` |
| Sort + min-heap of ends | `O(n log n)` | `O(n)` |
| Input already sorted (insert, intersections) | `O(n)` | `O(n)` output |
| Difference array on small coordinates | `O(n + R)` for coordinate range `R` | `O(R)` |

---

### Part B: Use the tool

#### 5.7 When to use it: three questions

1. **Are the items ranges** (time, position, index) rather than points?
2. **Does the question depend on overlap**: merging, counting simultaneous, finding gaps, or choosing non-overlapping?
3. **Is sorting allowed**, or is the input already sorted (then use two pointers)?

**Words:** "meetings", "merge", "overlapping", "conflict", "rooms", "free time", "busy", "insert interval", "intersection of two lists", "minimum arrows", "remove intervals", "skyline", "booking", "at most k overlapping", "car pooling", "range add".

#### 5.8 When NOT to use it

| Situation | Why it fails | Use instead |
|---|---|---|
| Queries come online and intervals must be answered between inserts (calendar booking) | you cannot re-sort cheaply | sorted list + binary search, or a balanced tree |
| The coordinates are huge but updates are many and queries are mixed with updates | a difference array does one batch of updates, then one read | Fenwick or segment tree (Book 7) |
| "Longest chain of intervals" where order of picks matters, not just non-overlap | greedy by end works only for pure non-overlap | DP (Chapter 3) |
| Items are points, not ranges | no overlap to reason about | sort + two pointers or hashing |
| The intervals are 2D (rectangles) | one dimension of sorting is not enough | sweep along x with a structure over y |

**Breaking input for "sort by end" on merge:** `[1,10], [2,3], [4,5]` sorted by end gives `[2,3], [4,5], [1,10]`. The block `[2,3]` then `[4,5]` look disjoint, and the later `[1,10]` swallows both. A single pass cannot fix it. **Merge needs sort by start.**

#### 5.9 The key design skill: choosing the sort and the state

| Question | Sort by | State to keep |
|---|---|---|
| Merge overlapping | start | the last block's end |
| Is any pair overlapping? | start | the previous end |
| Fewest rooms | start | min-heap of end times (or events) |
| Maximum overlap / busiest time | events | running count |
| Fewest to remove so none overlap | end | the last chosen end |
| Fewest arrows to burst all | end | the position of the last arrow |
| Gaps (free time) | start (all employees pooled) | the farthest end so far |
| Two sorted lists, find common time | already sorted | two pointers |

**Worked derivation: Insert Interval (the list is sorted and disjoint).**
1. *Everything that ends before the new interval starts* is untouched. Copy it.
2. *Everything that starts at or before the new interval's end* overlaps it. Absorb it: `new.start = min(...)`, `new.end = max(...)`.
3. *Everything after* is untouched. Copy it.
4. Three phases, one pointer, `O(n)`. No sort needed because the input is already sorted.

```python
def insert(intervals, new):
    out, i, n = [], 0, len(intervals)
    while i < n and intervals[i][1] < new[0]:     # entirely before
        out.append(intervals[i])
        i += 1
    start, end = new
    while i < n and intervals[i][0] <= end:       # overlaps the new interval
        start = min(start, intervals[i][0])
        end = max(end, intervals[i][1])
        i += 1
    out.append([start, end])
    out.extend(intervals[i:])                     # entirely after
    return out

assert insert([[1, 3], [6, 9]], [2, 5]) == [[1, 5], [6, 9]]
assert insert([[1, 2], [3, 5], [6, 7], [8, 10], [12, 16]], [4, 8]) == [[1, 2], [3, 10], [12, 16]]
assert insert([], [5, 7]) == [[5, 7]]
```

**Worked derivation: Meeting Rooms II with a heap.**
1. *Sort meetings by start.* Process them in the order they begin.
2. *Keep a min-heap of the end times of rooms in use.* The top is the room that frees up **soonest**.
3. *For each meeting:* if the soonest-free room is free by now (`heap[0] <= start`), reuse it (pop). Then push this meeting's end. The heap size is the number of rooms in use.
4. *The answer is the largest heap size ever seen,* which equals the final size because we only pop when we reuse.

```python
import heapq

def min_meeting_rooms(intervals):
    heap = []                                     # end times of occupied rooms
    for start, end in sorted(intervals):
        if heap and heap[0] <= start:
            heapq.heappop(heap)                   # reuse the room that frees first
        heapq.heappush(heap, end)
    return len(heap)

assert min_meeting_rooms([[0, 30], [5, 10], [15, 20]]) == 2
assert min_meeting_rooms([[7, 10], [2, 4]]) == 1
assert min_meeting_rooms([[1, 5], [5, 8]]) == 1   # touching: room is free at 5
```

Trace on `[[0,30],[5,10],[15,20]]`: push 30 (size 1). `5`: top is 30, `30 <= 5` no, push 10 (size 2). `15`: top is 10, `10 <= 15` yes, pop, push 20 (size 2). Answer 2.

**Which is better, heap or events?** Both are `O(n log n)`. Events are shorter and extend to weighted counts ("people in the room"). The heap extends when you must know **which** room is reused.

**Worked derivation: difference array (range add, then read everything).**
1. *Problem:* many "add `v` on positions `[l, r)`" updates, then you read the final array. Applying each update costs `O(length)`.
2. *Idea:* record only **where the change starts and stops**: `diff[l] += v`, `diff[r] -= v`.
3. *The prefix sum of `diff`* is the real value at each position. `O(1)` per update, one `O(R)` pass at the end.

```python
def car_pooling(trips, capacity):
    diff = [0] * 1002                              # positions are 0..1000
    for passengers, pickup, dropoff in trips:      # passengers on board for [pickup, dropoff)
        diff[pickup] += passengers
        diff[dropoff] -= passengers
    on_board = 0
    for change in diff:
        on_board += change
        if on_board > capacity:
            return False
    return True

assert car_pooling([[2, 1, 5], [3, 3, 7]], 4) is False   # 5 on board at positions 3 and 4
assert car_pooling([[2, 1, 5], [3, 3, 7]], 5) is True
```

The difference array is the sweep line on a **small, integer** coordinate range. Events are the same idea when coordinates are huge.

**Worked derivation: Interval List Intersections (two sorted disjoint lists).**
1. *Two pointers `i`, `j`.* The overlap of `A[i]` and `B[j]` is `[max(starts), min(ends)]`, valid if `lo <= hi`.
2. *Which pointer moves?* The one whose interval **ends first**. It cannot overlap anything further in the other list, because the other list's later intervals start later still.

```python
def interval_intersection(first, second):
    i = j = 0
    out = []
    while i < len(first) and j < len(second):
        lo = max(first[i][0], second[j][0])
        hi = min(first[i][1], second[j][1])
        if lo <= hi:
            out.append([lo, hi])
        if first[i][1] < second[j][1]:
            i += 1                                 # first[i] ends first: it is finished
        else:
            j += 1
    return out

A = [[0, 2], [5, 10], [13, 23], [24, 25]]
B = [[1, 5], [8, 12], [15, 24], [25, 26]]
assert interval_intersection(A, B) == [[1, 2], [5, 5], [8, 10], [15, 23], [24, 24], [25, 25]]
```

**Worked derivation: Employee Free Time.**
1. *Pool every employee's busy intervals* into one list and sort by start.
2. *Sweep, tracking `end`,* the farthest end so far. If the next interval starts after `end`, then `[end, start]` is free for **everyone**. Update `end = max(end, next_end)`.

```python
def employee_free_time(schedules):
    busy = sorted(iv for employee in schedules for iv in employee)
    free = []
    end = busy[0][1]
    for start, stop in busy[1:]:
        if start > end:
            free.append([end, start])
        end = max(end, stop)
    return free

assert employee_free_time([[[1, 2], [5, 6]], [[1, 3]], [[4, 10]]]) == [[3, 4]]
```

**Worked derivation: The Skyline Problem (events + a max-heap).**
1. *Each building `(l, r, h)` gives two events:* a start at `l` with height `h`, an end at `r`.
2. *At every event x, the skyline height is the tallest building still standing.* Use a **max-heap** of `(−height, right_edge)`. Use **lazy deletion**: pop the top while its right edge is `<= x` (it has ended).
3. *Record a key point `[x, h]` only when the height changes.*
4. *Tie-break:* at equal x, process starts (negative height, tallest first) before ends so there is no spurious dip.

```python
import heapq

def get_skyline(buildings):
    events = []
    for left, right, height in buildings:
        events.append((left, -height, right))      # start: negative height sorts tall first
        events.append((right, 0, 0))               # end marker (handled by lazy deletion)
    events.sort()
    skyline = []
    heap = [(0, float("inf"))]                     # the ground never ends
    for x, neg_h, right in events:
        while heap[0][1] <= x:                     # drop buildings that have ended
            heapq.heappop(heap)
        if neg_h:
            heapq.heappush(heap, (neg_h, right))
        height = -heap[0][0]
        if not skyline or skyline[-1][1] != height:
            skyline.append([x, height])
    return skyline

B = [[2, 9, 10], [3, 7, 15], [5, 12, 12], [15, 20, 10], [19, 24, 8]]
assert get_skyline(B) == [[2, 10], [3, 15], [7, 12], [12, 0], [15, 10], [20, 8], [24, 0]]
```

#### 5.10 The families

| Family | Core move | Examples |
|---|---|---|
| **Merge** | sort by start, extend the block | Merge Intervals, Summary Ranges, Employee Free Time |
| **Insert in sorted** | three-phase pointer | Insert Interval, Add Range |
| **Overlap test** | sort, compare to the previous end | Meeting Rooms I, Can Attend All |
| **Count simultaneous** | events or heap | Meeting Rooms II, Maximum Overlap, My Calendar III |
| **Range update, read once** | difference array | Car Pooling, Corporate Flight Bookings, Range Addition |
| **Two sorted lists** | two pointers, move the earlier end | Interval List Intersections |
| **Pick non-overlapping** | sort by end (Chapter 4) | Non-overlapping Intervals, Minimum Arrows, Pair Chain |
| **Outline** | events + heap | The Skyline Problem, Rectangle Area |

#### 5.11 Reductions

**"Minimum number of platforms" = Meeting Rooms II.** Arrival is start, departure is end.

**"Minimum number of intervals to remove so none overlap" = `n − (maximum non-overlapping set)`** (Chapter 4).

**"Is there a double booking?" = sort by start, then `any(a_start < prev_end)`.**

**"Total time covered" = merge, then sum `end − start`.**

**"Range add queries on an array" = difference array, then prefix sum.**

---

### Part C: Practice

#### 5.12 Worked problems with the thinking written out

**Problem 1: Non-overlapping Intervals.** *Return the minimum number of intervals to remove so the rest do not overlap.*
1. *Recognize:* maximize the number kept, a pure non-overlap selection. That is Chapter 4's earliest-end-first.
2. *Sort by end, keep an interval if it starts at or after the last kept end.*
3. *Answer is `n − kept`.*

```python
def erase_overlap_intervals(intervals):
    kept, last_end = 0, float("-inf")
    for start, end in sorted(intervals, key=lambda iv: iv[1]):
        if start >= last_end:
            kept += 1
            last_end = end
    return len(intervals) - kept

assert erase_overlap_intervals([[1, 2], [2, 3], [3, 4], [1, 3]]) == 1
assert erase_overlap_intervals([[1, 2], [1, 2], [1, 2]]) == 2
assert erase_overlap_intervals([[1, 2], [2, 3]]) == 0
```

**Problem 2: Minimum Number of Arrows to Burst Balloons.** *Balloons are `[x_start, x_end]`. An arrow at x bursts every balloon with `start <= x <= end`. Fewest arrows?*
1. *Sort by end.* Shoot the first arrow at the **end** of the first balloon: it is the farthest right position that still hits that balloon, so it hits the most others.
2. *Any following balloon with `start <= arrow` is already burst.* Otherwise shoot a new arrow at its end.

```python
def find_min_arrow_shots(points):
    arrows, arrow_x = 0, float("-inf")
    for start, end in sorted(points, key=lambda p: p[1]):
        if start > arrow_x:                        # not hit by the last arrow
            arrows += 1
            arrow_x = end
    return arrows

assert find_min_arrow_shots([[10, 16], [2, 8], [1, 6], [7, 12]]) == 2
assert find_min_arrow_shots([[1, 2], [3, 4], [5, 6], [7, 8]]) == 4
assert find_min_arrow_shots([[1, 2], [2, 3], [3, 4], [4, 5]]) == 2
```

Note the comparison is `start > arrow_x` (touching counts as hit). In Problem 1 it was `start >= last_end` (touching is allowed to coexist). The two comparisons differ because the **questions** differ. This is Warm-up C again.

**Problem 3: Meeting Rooms I.** *Can a person attend all meetings?* Sort by start. Any meeting that starts before the previous one ends is a conflict.

```python
def can_attend_all(intervals):
    intervals = sorted(intervals)
    return all(intervals[i][0] >= intervals[i - 1][1] for i in range(1, len(intervals)))

assert can_attend_all([[0, 30], [5, 10], [15, 20]]) is False
assert can_attend_all([[7, 10], [2, 4]]) is True
assert can_attend_all([]) is True
```

#### 5.13 Variations to try

| Variation | What changes |
|---|---|
| Intervals with weights, maximize total weight | DP with binary search on end times (Weighted Job Scheduling) |
| "Remove covered intervals" | sort by start ascending and end **descending**, then count those not covered by the farthest end |
| Merge, but touching `[1,2]`, `[3,4]` over integers should join | compare `start <= end + 1` |
| Closest free slot of length `d` | merge, then scan the gaps |
| Sweep on a circle (times wrap around midnight) | split intervals at the wrap or double the line |

#### 5.14 Common mistakes

| Mistake | Failing input | Fix |
|---|---|---|
| Sorting merge by end | `[1,10], [2,3], [4,5]` | sort by start |
| Assigning `end = new_end` instead of `max` | `[1,10], [2,3]` gives `[1,3]` | `max(out[-1][1], end)` |
| Wrong touching rule | `[1,2], [2,3]` in rooms | decide: `<=` vs `<`; sort `-1` before `+1` |
| Mutating the input list in place | the caller's list of lists changes (merge copies refs) | build new `[start, end]` lists |
| Forgetting empty input | `merge([])`, `busy[0]` | guard first |
| Insert: using `<` where `<=` is needed in phase 2 | `[1,2]` with new `[2,3]` should merge | `intervals[i][0] <= end` |
| Skyline: emitting a point at every event | duplicate heights | emit only when height changes |
| Difference array: forgetting the closing `diff[r] -= v` | all later positions keep the value | always write both ends |

#### 5.15 Drills

**Predict.** What does `merge([[2, 3], [4, 5], [6, 7], [8, 9], [1, 10]])` return? *(`[[1, 10]]`: sorted by start, `[1,10]` swallows the rest; every later end is smaller, so `max` keeps 10.)*

**Predict.** What does `max_overlap([[1, 3], [2, 4], [3, 5]])` return? *(Events: (1,+1), (2,+1), (3,−1), (3,+1), (4,−1), (5,−1). Running: 1, 2, 1, 2, 1, 0. Answer 2.)*

**Spot the bug.**

```python
def merge_bad(intervals):
    out = []
    for start, end in intervals:           # never sorted
        if out and start <= out[-1][1]:
            out[-1][1] = max(out[-1][1], end)
        else:
            out.append([start, end])
    return out
```

*(Missing sort. `merge_bad([[8,10],[1,3],[2,6]])` returns `[[8,10],[1,6]]` instead of `[[1,6],[8,10]]`.)*

**Rearrange (Parsons).** Put these lines in order to make a correct "any overlap?" check: `for i in range(1, len(a)):`, `a = sorted(intervals)`, `return False`, `if a[i][0] < a[i-1][1]: return True`. *(Order: `a = sorted(...)`, `for ...`, `if ...: return True`, `return False`.)*

#### 5.16 Exercises (with answers)

1. **Summary Ranges.** `[0,1,2,4,5,7]` → `["0->2","4->5","7"]`. *(Walk with a start pointer; close the range when `nums[i+1] != nums[i] + 1`.)*
2. **Meeting Rooms with the number of attendees.** Change the events to `(start, +p)` and `(end, −p)`. *(Same code, weighted.)*
3. **My Calendar I.** Reject a booking if it overlaps an existing one. *(Keep a sorted list; use `bisect` to find neighbors; overlap if `start < next_start_end` or `end > prev_end`.)*
4. **Corporate Flight Bookings.** `bookings[i] = [first, last, seats]` (1-indexed, inclusive). *(Difference array: `diff[first-1] += seats`, `diff[last] -= seats`, prefix sum.)*
5. **Remove Covered Intervals.** Count intervals not entirely inside another. *(Sort by start asc, end desc. Keep the farthest end; an interval is covered when `end <= farthest`.)*
6. **Data Stream as Disjoint Intervals.** *(Keep merged blocks; on each new number, binary search for neighbors and merge.)*

#### 5.17 Interview Q&A

- **Q: How do you merge intervals and why sort by start?** After sorting by start, an interval can overlap only the current block, so one comparison against the block's end decides everything.
- **Q: Minimum meeting rooms?** Sort by start, keep a min-heap of end times; reuse the room that frees first. `O(n log n)`.
- **Q: Heap or events?** Events are shorter and weighted; the heap tells you which room.
- **Q: What if the input is already sorted?** Use two pointers or the three-phase scan; `O(n)`.
- **Q: How do you handle touching intervals?** Ask. Then pick `<=` or `<` consistently and sort `−1` before `+1` when touching means "free".
- **Q: When do you prefer a difference array?** Many range updates on a small integer range, read once.
- **Q: Explain the skyline.** Events plus a max-heap with lazy deletion; emit a point only when the max height changes.

#### 5.18 The basic-to-advanced ladder

| Level | Problem | Idea | Key question |
|---|---|---|---|
| 1 | Meeting Rooms I | sort, compare to previous | "Does any start precede the previous end?" |
| 2 | Merge Intervals | sort by start, extend block | "What one number describes the block?" |
| 3 | Insert Interval | three phases | "Before, overlapping, after?" |
| 4 | Non-overlapping Intervals | sort by end, keep | "Which one ends earliest?" |
| 5 | Minimum Arrows | sort by end, shoot at end | "Where does one arrow hit most?" |
| 6 | Meeting Rooms II | heap or events | "How many at once?" |
| 7 | Interval List Intersections | two pointers, move the earlier end | "Who is finished?" |
| 8 | Employee Free Time | pooled merge, gaps | "What is the farthest end so far?" |
| 9 | Car Pooling / Flight Bookings | difference array | "Can I record only the changes?" |
| 10 | The Skyline Problem | events + max-heap, lazy delete | "What is the tallest still standing?" |

#### 5.19 Pattern card and problem list

| Part | Content |
|---|---|
| **Signal** | ranges of time or position; overlap, gaps, simultaneous, busiest |
| **Idea** | sort so overlap is local; then a block, a heap, or events |
| **Template** | `for s, e in sorted(iv): if s <= block_end: extend else: new block` |
| **Invariant** | everything before the current block is finished and cannot overlap what follows |
| **Traps** | wrong sort key; touching rule; `max` on extend; empty input |

| Problem | Difficulty | Hint 1 | Hint 2 |
|---|---|---|---|
| Merge Intervals | medium | sort by start | `max` on the end |
| Insert Interval | medium | three phases | min/max while absorbing |
| Meeting Rooms II | medium | min-heap of ends | reuse if `heap[0] <= start` |
| Non-overlapping Intervals | medium | sort by end | `n − kept` |
| Interval List Intersections | medium | `max(starts)`, `min(ends)` | advance the earlier end |
| Car Pooling | medium | difference array | `diff[r] -= v` |
| Employee Free Time | hard | pool, sort | gap when `start > end` |
| The Skyline Problem | hard | events + max-heap | emit on height change |

#### 5.20 Recall quiz (close the book)

1. Why must merge sort by start, and what breaks if you sort by end? Give an input.
2. Write the disjoint test for two closed intervals.
3. Why does a sweep sort `−1` before `+1` at equal times, and when would you reverse it?
4. How does a difference array turn many range updates into one pass?
5. In Interval Intersections, which pointer moves and why?
6. How does lazy deletion work in the skyline heap?

#### 5.21 Recap

- **Sort so overlap is local**: by start to merge, by end to select non-overlapping, or turn intervals into **events**.
- **State:** the current block's end, a heap of end times, a running count, or a difference array.
- **Decide touching first**; it decides `<` vs `<=` and the event order.
- **Already sorted** input uses two pointers in `O(n)`; **small integer range** uses a difference array.

---

## Chapter 6: Bit manipulation

**How to read this chapter.** Every integer is a row of on/off switches. Bit tricks work on all the switches at once, so they can be fast, but they are mostly useful for three things: **using an integer as a set** (a bitmask), **cancelling pairs with XOR**, and **counting or isolating bits**. **Part A** builds the operators from nothing, then the handful of identities that matter. **Part B** says when a bit trick is the right tool, and when plain code is better. **Part C** is practice. Python integers have no fixed size, so there are a few Python-specific traps; they are called out.

---

### Part A: Understand the tool

#### 6.1 What problem does this solve?

- Find the one number that appears once when every other number appears twice, in `O(1)` memory.
- Generate all `2ⁿ` subsets of a small set without recursion.
- Store "which of 20 items have I used" in **one integer**, so it can be a dictionary key or a DP index.
- Test "is this a power of two?" in one expression.
- Count the 1-bits of a number.

The plain solutions use a set, a list of booleans, or recursion. Bits compress the same information into a single machine word and combine whole sets with one operation.

In one sentence: *treat an integer as a set of small numbers (bit `i` is on means `i` is in the set), and use bitwise operators as set operations.*

#### 6.2 Try it first

Fifteen minutes, with a pencil. Write numbers in binary (8 bits is enough).

> **Warm-up A.** Write `12` and `10` in binary. Compute, bit by bit: the AND (1 only if both are 1), the OR (1 if either), and the XOR (1 if exactly one). Convert each back to decimal.
>
> **Warm-up B.** Compute `x = 12 ^ 10 ^ 12`. Then `a ^ a` for any `a`, and `a ^ 0`. What do you notice?
>
> **Warm-up C.** Take `x = 12` (`1100`). Compute `x - 1` in binary (`1011`). Compute `x & (x - 1)`. Try it for `x = 10` and `x = 8`. Which bit disappeared each time?

#### 6.3 Building the idea from nothing

##### Step 1: The six operators (Warm-up A)

```
12 = 1100          12 & 10 = 1000 = 8     (AND: both)
10 = 1010          12 | 10 = 1110 = 14    (OR: either)
                   12 ^ 10 = 0110 = 6     (XOR: exactly one)
```

| Operator | Meaning | Set view |
|---|---|---|
| `a & b` | 1 where both are 1 | intersection |
| `a \| b` | 1 where either is 1 | union |
| `a ^ b` | 1 where they differ | symmetric difference |
| `~a` | flip every bit | complement (in Python: `-a - 1`) |
| `a << k` | shift left, multiply by `2ᵏ` | |
| `a >> k` | shift right, floor-divide by `2ᵏ` | |

##### Step 2: Single bits

Bit `i` is the value `1 << i`.

```python
x = 0b1010

assert (x >> 1) & 1 == 1          # test bit 1
assert (x >> 2) & 1 == 0          # test bit 2
assert x | (1 << 2) == 0b1110     # set bit 2
assert x & ~(1 << 1) == 0b1000    # clear bit 1
assert x ^ (1 << 3) == 0b0010     # toggle bit 3
```

Memorize these four: **test** `(x >> i) & 1`, **set** `x | (1 << i)`, **clear** `x & ~(1 << i)`, **toggle** `x ^ (1 << i)`.

##### Step 3: XOR cancels pairs (Warm-up B)

`a ^ a = 0`, `a ^ 0 = a`, and XOR is commutative and associative (order does not matter). So `12 ^ 10 ^ 12 = 10 ^ (12 ^ 12) = 10 ^ 0 = 10`. **XOR of a pile of numbers is the XOR of the ones that appear an odd number of times.** Every pair vanishes.

**◆ Cover this. In `[4, 1, 2, 1, 2]`, which number is left after XOR-ing everything?** `4`. Pairs `1,1` and `2,2` cancel.

##### Step 4: Subtracting 1 flips the lowest set bit (Warm-up C)

`x - 1` turns the lowest `1` of `x` into `0` and every `0` below it into `1`. So `x & (x - 1)` **clears the lowest set bit**:

```
12 = 1100     12 - 1 = 1011     12 & 11 = 1000
10 = 1010     10 - 1 = 1001     10 & 9  = 1000
 8 = 1000      8 - 1 = 0111      8 & 7  = 0000
```

Its sibling `x & -x` **isolates** the lowest set bit (`-x` is `~x + 1`, which flips everything above the lowest 1 and keeps that 1): `12 & -12 = 4`, `10 & -10 = 2`.

> **The idea in plain words.** An integer is a set of switches. AND/OR/XOR are intersection/union/difference. XOR cancels pairs. `x & (x-1)` removes the lowest 1; `x & -x` keeps only the lowest 1.

**One picture.** A row of light switches on a panel. A bitmask is "which switches are on".

##### Step 5: The Python-specific traps

Python integers have **unlimited length**, and negative numbers behave as if they had infinitely many leading 1s.

| Expression | Value | Why |
|---|---|---|
| `~5` | `-6` | `-5 - 1` |
| `-1 >> 10` | `-1` | shifting a negative keeps the sign |
| `5 & 0xFFFFFFFF` | `5` | masking keeps the low 32 bits |
| `-1 & 0xFFFFFFFF` | `4294967295` | the way to get a "32-bit unsigned view" |
| `x & 1 == 0` | `(x & 1) == 0` in Python | In C this parses as `x & (1 == 0)`, a classic bug. Python binds `&` tighter than `==`, so it works, but `+` and `-` bind tighter than `<<`, so `1 << n - 1` means `1 << (n - 1)` |

Do not rely on operator precedence for bits. **Parenthesize every bit expression**, so the code is correct in both languages and readable.

#### 6.4 The tool: the recipe

1. **Recognize the signal.** A small set (up to about 20 items) that must be a state; pairs that cancel; "without extra space"; powers of two; "all subsets".
2. **Pick the identity:**
   - single bit: test/set/clear/toggle;
   - cancel pairs: XOR everything;
   - lowest set bit: `x & (x-1)`, `x & -x`;
   - subsets: loop `mask` over `range(1 << n)`;
   - state in DP: `dp[mask]`.
3. **Parenthesize.** Test negatives and zero.
4. **If the code is hard to read and the speed does not matter, use plain code.**

#### 6.5 Why it is correct

**XOR cancellation.** XOR works bit by bit: the result bit is the parity (odd or even) of the number of 1s in that column. For a column, equal numbers contribute equal bits twice, so their contribution is even and vanishes.

**`x & (x-1)`.** Write `x = P 1 0…0` (some prefix `P`, the lowest 1, then `k` zeros). Then `x − 1 = P 0 1…1`. ANDing keeps `P`, makes the 1 into 0, and the zeros stay 0: `P 0 0…0`.

**Subsets as masks.** Each of the `2ⁿ` integers from `0` to `2ⁿ − 1` has a different pattern of `n` bits, so each is a different subset, and every subset appears.

#### 6.6 What it costs

| Operation | Time |
|---|---|
| One bit operation on a word-size integer | `O(1)` |
| One bit operation on a big integer of `b` bits | `O(b / 64)` |
| Looping all masks | `O(2ⁿ)` times the work per mask |
| Bitmask DP over `n` items | `O(2ⁿ · n)` or `O(2ⁿ · n²)` |
| Counting 1-bits by `x &= x - 1` | `O(number of 1s)` |

Bitmask solutions are practical only for `n <= 20` or so (`2²⁰` is about a million masks).

---

### Part B: Use the tool

#### 6.7 When to use it: three questions

1. **Is the state a small subset** (at most about 20 items) that I would otherwise store as a `set` or `list` of booleans?
2. **Do pairs cancel** (everything appears twice except one or two)?
3. **Is the question about the binary representation** (powers of two, number of 1-bits, parity, highest or lowest set bit)?

**Words:** "appears twice except", "without extra space", "power of two", "number of 1 bits", "subsets", "visited all", "assign to groups", "XOR", "parity", "set of at most 20".

#### 6.8 When NOT to use it

| Situation | Why it fails | Use instead |
|---|---|---|
| More than about 25 items as a mask state | `2ⁿ` states is too many | a different DP, greedy, or meet in the middle |
| Speed is irrelevant and clarity matters | bit tricks are harder to read | plain `set`, `list` |
| Items are not small integers | you cannot index bits | map them to indices first, or hashing |
| The "cancel pairs" count is not exactly 2 (each appears 3 times except one) | plain XOR does not cancel triples | count bits per column mod 3 |
| You need ordering information | masks forget order | `dp[mask][last]` or a different state |

**Breaking input for the XOR trick:** `[2, 2, 2, 5]`. XOR gives `2 ^ 5 = 7`, not `5`. XOR cancels **pairs**, not triples.

#### 6.9 The key design skill: choosing the identity

| Question | Identity |
|---|---|
| The unique element among pairs | XOR of all |
| Two unique elements among pairs | XOR all; split by a differing bit (`x & -x`) |
| Is `n` a power of two? | `n > 0 and n & (n-1) == 0` |
| How many 1 bits? | loop `x &= x - 1`, or `x.bit_count()` |
| Is a bit set? | `(x >> i) & 1` |
| Which elements are in both sets? | `a & b` |
| Is `A` a subset of `B`? | `a & b == a` |
| Enumerate subsets of a mask `m` | `s = m; while s: ...; s = (s - 1) & m` |
| A DP over visited subsets | `dp[mask]` |

**Worked derivation: Single Number III (two numbers appear once, all others twice).**
1. *XOR everything.* The pairs vanish; the result is `a ^ b` where `a` and `b` are the two singles. It is non-zero, because `a != b`.
2. *Some bit is 1 in `a ^ b`:* `a` and `b` differ there. Pick the lowest such bit: `low = x & -x`.
3. *Split all numbers into two groups by that bit.* `a` and `b` land in different groups; each pair stays together in one group.
4. *XOR each group.* Pairs cancel; each group leaves one single.

```python
def single_number_iii(nums):
    x = 0
    for n in nums:
        x ^= n                                     # x = a ^ b
    low = x & -x                                   # a bit where a and b differ
    a = 0
    for n in nums:
        if n & low:                                # the group where that bit is 1
            a ^= n
    return sorted([a, x ^ a])

assert single_number_iii([1, 2, 1, 3, 2, 5]) == [3, 5]
assert single_number_iii([0, 1]) == [0, 1]
```

Trace: `x = 3 ^ 5 = 6` (`110`), `low = 2`. Numbers with bit 1 set: `2, 2, 3` → `a = 3`. The other single is `6 ^ 3 = 5`.

**Worked derivation: Counting Bits (the number of 1s for every number from 0 to n).**
1. *Calling a popcount for each is `O(n log n)`.* Look for a relation instead.
2. *Dropping the lowest bit:* `i & (i - 1)` has one fewer 1 than `i`, and it is a smaller number already computed.

```python
def count_bits(n):
    bits = [0] * (n + 1)
    for i in range(1, n + 1):
        bits[i] = bits[i & (i - 1)] + 1
    return bits

assert count_bits(5) == [0, 1, 1, 2, 1, 2]
assert count_bits(0) == [0]
```

This is a DP (Chapter 1) whose recurrence is a bit identity.

**Worked derivation: all subsets with a mask.**
1. *Each mask from `0` to `2ⁿ − 1` is one subset.*
2. *Bit `i` of the mask says whether `nums[i]` is included.*

```python
def subsets(nums):
    n = len(nums)
    return [[nums[i] for i in range(n) if (mask >> i) & 1] for mask in range(1 << n)]

assert subsets([1, 2]) == [[], [1], [2], [1, 2]]
assert len(subsets([1, 2, 3, 4])) == 16
```

**Worked derivation: Bitmask DP, the shortest tour (Travelling Salesman).**
1. *State:* which cities have been visited (a mask) and where we are now (`last`). `dp[mask][last]` = the shortest cost to visit exactly the cities in `mask` and end at `last`.
2. *Start:* `dp[1][0] = 0` (only city 0 visited, standing at 0).
3. *Transition:* from `(mask, last)` go to an unvisited `nxt`: `dp[mask | 1<<nxt][nxt] = min(..., dp[mask][last] + dist[last][nxt])`.
4. *Answer:* visit everything and return: `min(dp[full][i] + dist[i][0])`.
5. *Cost:* `2ⁿ · n` states, `n` transitions each: `O(2ⁿ n²)` instead of `O(n!)`.

```python
def shortest_tour(dist):
    n = len(dist)
    INF = float("inf")
    dp = [[INF] * n for _ in range(1 << n)]
    dp[1][0] = 0
    for mask in range(1 << n):
        for last in range(n):
            if dp[mask][last] == INF:
                continue
            for nxt in range(n):
                if (mask >> nxt) & 1:
                    continue                       # already visited
                new_mask = mask | (1 << nxt)
                cost = dp[mask][last] + dist[last][nxt]
                if cost < dp[new_mask][nxt]:
                    dp[new_mask][nxt] = cost
    full = (1 << n) - 1
    return min(dp[full][i] + dist[i][0] for i in range(n))

D = [[0, 10, 15, 20], [10, 0, 35, 25], [15, 35, 0, 30], [20, 25, 30, 0]]
assert shortest_tour(D) == 80                      # 0 -> 1 -> 3 -> 2 -> 0 = 10 + 25 + 30 + 15
```

Masks are processed in increasing order, and `new_mask > mask`, so every state is final before it is used.

**Worked derivation: the bitset trick for subset sum (Python big integers).**
1. *Keep one integer `bits` where bit `s` is 1 if sum `s` is reachable.*
2. *Adding an item `v`:* every reachable sum `s` gives `s + v`, which is `bits << v`. Merge with OR.

```python
def subset_sum_possible(nums, target):
    bits = 1                                       # sum 0 is reachable
    for v in nums:
        bits |= bits << v
    return ((bits >> target) & 1) == 1

assert subset_sum_possible([3, 34, 4, 12, 5, 2], 9) is True    # 4 + 5
assert subset_sum_possible([3, 34, 4, 12, 5, 2], 30) is False
```

This replaces an `O(n · target)` loop with `n` big-integer shifts, which are very fast in C. It is a Python competitive-programming staple.

#### 6.10 The families

| Family | Examples |
|---|---|
| **XOR cancellation** | Single Number I, II, III, Missing Number, Find the Difference |
| **Lowest-bit identities** | Power of Two, Number of 1 Bits, Counting Bits, Hamming Weight |
| **Bit comparison** | Hamming Distance, Total Hamming Distance, XOR of two numbers |
| **Mask enumeration** | Subsets, Subsets of a mask, Maximum Product of Word Lengths |
| **Bitmask DP** | TSP, Partition to K Equal Sum Subsets, Shortest Path Visiting All Nodes, Assignment |
| **Bit construction** | Gray Code, Reverse Bits, Add Without `+` |
| **Range** | Bitwise AND of a Range, Maximum XOR of Two Numbers (trie) |

#### 6.11 Reductions

**Bitwise AND of a range `[m, n]`.** The AND of a range is the **common binary prefix** of `m` and `n`, followed by zeros. Any bit below the point where they differ takes both values (0 and 1) somewhere in the range.

```python
def range_bitwise_and(m, n):
    shift = 0
    while m != n:
        m >>= 1
        n >>= 1
        shift += 1
    return m << shift

assert range_bitwise_and(5, 7) == 4                # 101, 110, 111 -> 100
assert range_bitwise_and(0, 0) == 0
assert range_bitwise_and(1, 2147483647) == 0
```

**Hamming distance of `x` and `y`** = number of 1s in `x ^ y`.

**Gray code** (neighboring numbers differ in one bit): `i ^ (i >> 1)`.

**Add without `+`.** XOR adds without carry; `(a & b) << 1` is the carry. Repeat until the carry is 0. In Python, mask to 32 bits to emulate fixed width.

```python
def get_sum(a, b):
    MASK, MAX = 0xFFFFFFFF, 0x7FFFFFFF
    while b:
        a, b = (a ^ b) & MASK, ((a & b) << 1) & MASK
    return a if a <= MAX else ~(a ^ MASK)           # convert back to a negative number

assert get_sum(1, 2) == 3
assert get_sum(-2, 3) == 1
assert get_sum(-1, 1) == 0
```

---

### Part C: Practice

#### 6.12 Worked problems with the thinking written out

**Problem 1: Single Number.** *Every element appears twice except one. Find it, in `O(n)` time and `O(1)` space.*
1. *Brute force:* a `Counter`, `O(n)` space.
2. *Signal:* "twice except one", "no extra space". Pairs cancel: XOR.

```python
def single_number(nums):
    x = 0
    for n in nums:
        x ^= n
    return x

assert single_number([4, 1, 2, 1, 2]) == 4
assert single_number([1]) == 1
```

**Problem 2: Missing Number.** *`nums` has `n` distinct numbers from `0..n`. Find the missing one.*
1. *Brute force:* sort, or a set.
2. *Idea:* XOR every index `0..n` with every value; each present number appears twice (once as index, once as value), the missing one appears once.

```python
def missing_number(nums):
    x = len(nums)                                  # the index n has no matching position
    for i, v in enumerate(nums):
        x ^= i ^ v
    return x

assert missing_number([3, 0, 1]) == 2
assert missing_number([0, 1]) == 2
assert missing_number([9, 6, 4, 2, 3, 5, 7, 0, 1]) == 8
```

(The sum formula `n(n+1)/2 − sum(nums)` also works in Python, where there is no overflow.)

**Problem 3: Power of Two / Number of 1 Bits.**

```python
def is_power_of_two(n):
    return n > 0 and (n & (n - 1)) == 0

def hamming_weight(n):
    count = 0
    while n:
        n &= n - 1                                 # drop the lowest 1
        count += 1
    return count

assert is_power_of_two(16) and not is_power_of_two(18) and not is_power_of_two(0)
assert hamming_weight(0b1011) == 3
assert hamming_weight(0) == 0
assert (0b1011).bit_count() == 3                   # int.bit_count() exists in Python 3.10+
```

**Problem 4: Reverse Bits (32-bit).** Build the answer by shifting it left and pushing in the low bit of `n`.

```python
def reverse_bits(n):
    result = 0
    for _ in range(32):
        result = (result << 1) | (n & 1)
        n >>= 1
    return result

assert reverse_bits(1) == 2 ** 31
assert reverse_bits(43261596) == 964176192
```

**Problem 5: Gray Code.**

```python
def gray_code(n):
    return [i ^ (i >> 1) for i in range(1 << n)]

assert gray_code(2) == [0, 1, 3, 2]
assert gray_code(3) == [0, 1, 3, 2, 6, 7, 5, 4]
```

#### 6.13 Variations to try

| Variation | What changes |
|---|---|
| Every number appears **three** times except one | count each bit column modulo 3, or use two accumulators `ones`, `twos` |
| Maximum XOR of two numbers in an array | a binary trie of the bits, from the top bit (Book 4) |
| Partition into `k` equal-sum subsets | `dp[mask]` = the sum so far modulo the target |
| Shortest path visiting every node | BFS over `(node, mask)` states (Book 5) |
| Iterate all submasks of `m` | `s = m; while s: use(s); s = (s - 1) & m` |

#### 6.14 Common mistakes

| Mistake | Failing input | Fix |
|---|---|---|
| `1 << n - 1` meaning `(1 << n) - 1` | `n = 3` gives `4`, not `7` | write `(1 << n) - 1` |
| `n & (n - 1) == 0` for power of two | `n = 0` | add `n > 0` |
| Using `^` as "power" | `2 ^ 3` is `1` | `2 ** 3` |
| Using `~x` expecting an unsigned flip | `~5` is `-6` | mask: `~x & 0xFFFFFFFF` |
| Forgetting the 32-bit mask on negatives | `get_sum(-1, 1)` loops forever | mask each step |
| XOR trick with triples | `[2,2,2,5]` | per-bit counts mod 3 |
| `1 << n` for big `n` in a loop | `n = 60` creates huge masks (fine in Python, but slow in sets) | check `n` limits |
| Bitmask DP with `n = 25` | `2²⁵ × n` states: too slow | reconsider the approach |

#### 6.15 Drills

**Predict.** `[5 & 3, 5 | 3, 5 ^ 3, ~5, 5 << 2, 5 >> 1]`. *(`[1, 7, 6, -6, 20, 2]`)*

**Predict.** `hamming_weight(255)` and `is_power_of_two(1)`. *(`8`; `True`: `1 = 2⁰`.)*

**Spot the bug.**

```python
def is_power_of_two_bad(n):
    return n & (n - 1) == 0
```

*(`n = 0` returns `True` because `0 & -1 == 0`, but 0 is not a power of two. Add `n > 0`. The missing parentheses are not a bug in Python, but they are in C, so write them anyway.)*

**Rearrange (Parsons).** Order these lines for `single_number`: `return x`, `for n in nums:`, `x ^= n`, `x = 0`. *(`x = 0`, `for ...`, `x ^= n`, `return x`.)*

#### 6.16 Exercises (with answers)

1. **Find the Difference.** `t` is `s` shuffled plus one extra letter. *(XOR all character codes of both strings.)*
2. **Total Hamming Distance.** Sum of distances over all pairs. *(For each bit column with `ones` ones, add `ones × (n − ones)`.)*
3. **Single Number II.** Others appear three times. *(For each bit, count 1s modulo 3.)*
4. **Maximum Product of Word Lengths.** No common letters. *(Mask per word with 26 bits; compatible when `mask_a & mask_b == 0`.)*
5. **Counting subsets with sum `S` for `n <= 20`.** *(Loop all masks, sum selected items; or meet in the middle.)*
6. **Is a number a power of four?** *(`n > 0`, power of two, and `n & 0x55555555 != 0`.)*

#### 6.17 Interview Q&A

- **Q: Find the single number in `O(1)` space.** XOR all values; pairs cancel.
- **Q: Why does `n & (n - 1)` clear the lowest set bit?** Subtracting 1 flips the lowest 1 and the zeros below it; ANDing keeps the prefix and clears the rest.
- **Q: How do you check if a number is a power of two?** `n > 0 and n & (n - 1) == 0`, since it has exactly one set bit.
- **Q: When is a bitmask DP appropriate?** When the state is a subset of at most about 20 items.
- **Q: How does Python differ from C for bit tricks?** Integers have unlimited size and negatives behave as infinite two's complement; mask with `& 0xFFFFFFFF` to emulate 32 bits.
- **Q: Complexity of the TSP DP?** `O(2ⁿ n²)` time, `O(2ⁿ n)` space.

#### 6.18 The basic-to-advanced ladder

| Level | Problem | Idea | Key question |
|---|---|---|---|
| 1 | Number of 1 Bits | `n &= n - 1` | "What does it remove?" |
| 2 | Power of Two | one set bit | "Exactly one 1?" |
| 3 | Single Number | XOR all | "Do pairs cancel?" |
| 4 | Missing Number | XOR with indices | "Who appears once?" |
| 5 | Counting Bits | `i & (i-1)` recurrence | "Which smaller number is related?" |
| 6 | Subsets | masks `0..2ⁿ−1` | "Is each bit a yes/no?" |
| 7 | Single Number III | split by a differing bit | "Which bit tells them apart?" |
| 8 | Range Bitwise AND | common prefix | "Which bits never change?" |
| 9 | Partition to K Equal Subsets | `dp[mask]` | "What is the state of used items?" |
| 10 | Travelling Salesman | `dp[mask][last]` | "Visited set and current city?" |

#### 6.19 Pattern card and problem list

| Part | Content |
|---|---|
| **Signal** | pairs cancel; small set as state; powers of two; counting 1s; "all subsets" |
| **Idea** | integer as a set; XOR cancels; `x & (x-1)`; masks index DP |
| **Template** | `for mask in range(1 << n): if (mask >> i) & 1: ...` |
| **Invariant** | bit `i` of the mask is 1 iff item `i` is in the set |
| **Traps** | precedence; zero and negatives; 32-bit masks; `n` too large |

| Problem | Difficulty | Hint 1 | Hint 2 |
|---|---|---|---|
| Single Number | easy | XOR | |
| Number of 1 Bits | easy | `n &= n - 1` | |
| Counting Bits | easy | `bits[i & (i-1)] + 1` | |
| Single Number III | medium | XOR then split | `x & -x` |
| Bitwise AND of Numbers Range | medium | common prefix | shift both |
| Partition to K Equal Sum Subsets | medium | `dp[mask]` | sum mod target |
| Shortest Path Visiting All Nodes | hard | BFS on `(node, mask)` | all-ones mask |
| Maximum XOR of Two Numbers | medium | trie of bits | greedy opposite bit |

#### 6.20 Recall quiz (close the book)

1. Write test, set, clear and toggle of bit `i`.
2. What are `a ^ a` and `a ^ 0`?
3. What does `x & (x - 1)` do, and what does `x & -x` do?
4. How do you find the two singles in Single Number III?
5. What is `~5` in Python and why?
6. Describe `dp[mask][last]` for TSP and its complexity.

#### 6.21 Recap

- An integer is a **set of switches**: AND, OR, XOR are intersection, union, symmetric difference.
- **XOR cancels pairs.** `x & (x-1)` clears the lowest 1; `x & -x` isolates it.
- **Masks** enumerate subsets and index DP states when `n <= 20`.
- **Parenthesize** every bit expression; mind negatives and the 32-bit mask in Python.

---

## Chapter 7: Math for problem solving

**How to read this chapter.** Interview and contest problems use a small, repeating set of math tools: **divisibility** (gcd, lcm), **primes** (sieve, factorization), **modular arithmetic** (answers "modulo 10⁹ + 7"), **fast powers**, **counting** (combinations, Pascal, Catalan), a little **geometry** (slopes, orientation), **number representation** (bases, digits) and **random sampling**. None needs more than school math, and each is a short recipe. **Part A** builds the recipes and the reason each works. **Part B** shows how to recognize which one a problem needs and how to avoid Python's few traps. **Part C** is practice.

---

### Part A: Understand the tool

#### 7.0 Notation (read first)

`a % m` is the remainder. `a ∣ b` means `a` divides `b`. `gcd(a, b)` is the greatest common divisor. A number is **prime** if it has exactly two divisors, 1 and itself (1 is not prime).

#### 7.1 What problem does this solve?

- Reduce a fraction, or find when two repeating events line up (gcd, lcm).
- List all primes up to 10⁷, or count them.
- Compute `2¹⁰⁰⁰⁰⁰⁰⁰⁰ mod 10⁹+7` instantly.
- Count paths in a grid, or arrangements, without enumerating them.
- Find the most points on one line.
- Pick a random item from a stream you can read only once.

The brute force for these is trial division, repeated multiplication, or enumeration. Each tool below replaces it with a formula or a short loop.

In one sentence: *recognize which classic formula the problem is wearing, then apply it with integer arithmetic.*

#### 7.2 Try it first

Fifteen minutes, with a pencil.

> **Warm-up A.** Find `gcd(48, 18)` by listing divisors. Then try this: `48 = 2 × 18 + 12`. What is `gcd(18, 12)`? Keep going. What do you notice about the pair at each step?
>
> **Warm-up B.** List the primes up to 30 by writing 2..30, circling the smallest unmarked number and crossing out its multiples. At what number can you stop circling and just collect the survivors?
>
> **Warm-up C.** What is `2¹⁰`? Compute it by squaring: `2¹ → 2² → 2⁴ → 2⁸`, then combine. How many multiplications did you do compared with 9?

#### 7.3 Building the idea from nothing

##### Step 1: Euclid's algorithm (Warm-up A)

`gcd(48, 18)`: `48 = 2×18 + 12`, so any common divisor of 48 and 18 also divides 12 (it divides `48 − 2×18`), and any common divisor of 18 and 12 divides 48. So `gcd(48, 18) = gcd(18, 12)`. Repeat: `gcd(18, 12) = gcd(12, 6) = gcd(6, 0) = 6`.

```python
def gcd(a, b):
    while b:
        a, b = b, a % b
    return a

def lcm(a, b):
    return a // gcd(a, b) * b                      # divide first to keep numbers small

assert gcd(48, 18) == 6
assert gcd(7, 0) == 7
assert lcm(4, 6) == 12
```

In real code use `math.gcd` and `math.lcm` (3.9+). Each step at least halves the larger number every two steps, so it takes `O(log min(a, b))`.

**◆ Cover this. Why `lcm = a * b / gcd`?** Every prime power in `a·b` is counted once too often for the shared part; dividing by the gcd removes the shared part. Check: `4 × 6 / 2 = 12`.

##### Step 2: The sieve (Warm-up B)

Crossing out multiples of 2, then 3, then 5 finds all primes up to 30. You can stop circling at **5**, because `7² = 49 > 30`: any composite `c ≤ 30` has a prime factor `p` with `p² ≤ c`, so it has been crossed out by then.

```python
def sieve(n):
    if n < 2:
        return []
    is_prime = [True] * (n + 1)
    is_prime[0] = is_prime[1] = False
    for i in range(2, int(n ** 0.5) + 1):
        if is_prime[i]:
            for j in range(i * i, n + 1, i):       # start at i*i: smaller multiples are already crossed
                is_prime[j] = False
    return [i for i, p in enumerate(is_prime) if p]

assert sieve(30) == [2, 3, 5, 7, 11, 13, 17, 19, 23, 29]
assert sieve(1) == []
assert len(sieve(100)) == 25
```

Cost `O(n log log n)` time, `O(n)` space. Testing each number by trial division would be `O(n √n)`.

##### Step 3: Fast power by squaring (Warm-up C)

`2¹⁰ = (2⁵)² = ((2²)² · 2)²`. Write the exponent in binary: `10 = 1010₂`. Square the base each step; multiply it into the answer when the exponent's current bit is 1. That is `O(log e)` multiplications instead of `e`.

```python
def mod_pow(base, exp, mod):
    result = 1
    base %= mod
    while exp:
        if exp & 1:
            result = result * base % mod
        base = base * base % mod
        exp >>= 1
    return result

assert mod_pow(2, 10, 1000) == 24
assert mod_pow(3, 200, 13) == pow(3, 200, 13)      # built-in three-argument pow does the same
```

> **The idea in plain words.** Euclid: replace the pair with (smaller, remainder). Sieve: cross out multiples starting from `p²`. Fast power: square the base, read the exponent in binary.

**One picture.** Euclid is cutting the biggest possible square tiles out of a rectangle: you keep cutting the leftover strip until it is exactly tiled; the last tile's side is the gcd.

##### Step 4: Modular arithmetic

When a problem says "return the answer modulo `10⁹ + 7`" (call it `MOD`), the true answer is too big to print. You can reduce **after every addition, subtraction and multiplication**:

```
(a + b) % m == ((a % m) + (b % m)) % m
(a * b) % m == ((a % m) * (b % m)) % m
(a - b) % m == ((a % m) - (b % m)) % m      # Python's % is never negative, so this is safe
```

**Division is different.** `a / b mod m` is `a × b⁻¹ mod m`, where `b⁻¹` is the **modular inverse**: the number `x` with `b·x ≡ 1 (mod m)`. It exists when `gcd(b, m) = 1`. For prime `m` (`10⁹ + 7` is prime), **Fermat's little theorem** gives `b⁻¹ = b^(m−2) mod m`. In Python 3.8+: `pow(b, -1, m)`.

```python
MOD = 10 ** 9 + 7
assert pow(3, -1, 7) == 5                         # 3 * 5 = 15 = 1 (mod 7)
assert 10 * pow(2, MOD - 2, MOD) % MOD == 5       # 10 / 2 mod p
```

##### Step 5: Counting formulas

- **Permutations of `n` distinct items:** `n!`.
- **Choose `r` of `n` (order ignored):** `C(n, r) = n! / (r! (n−r)!)`.
- **Pascal's rule:** `C(n, r) = C(n−1, r−1) + C(n−1, r)`: item `n` is either in the chosen group or not.
- **Grid paths:** an `m × n` grid with moves right and down has `C(m + n − 2, m − 1)` paths (choose which of the moves are "down").
- **Catalan numbers:** `C(2n, n) / (n + 1)` count balanced parentheses, binary trees with `n` nodes, and more.

```python
import math

assert math.comb(5, 2) == 10
assert math.comb(3 + 7 - 2, 3 - 1) == 28           # unique paths in a 3 x 7 grid
assert math.comb(6, 3) // 4 == 5                   # Catalan(3)
assert math.factorial(5) == 120
```

> **The idea in plain words.** Reduce big numbers early with `%`; divide by multiplying with the inverse; count by choosing positions, not by listing.

#### 7.4 The tool: the recipe

1. **Identify the family** from the words ("greatest common divisor", "primes up to", "modulo", "number of ways to arrange/choose", "points on a line", "random").
2. **Use integer arithmetic.** Avoid floats unless you must; use `//`, `%`, `divmod`, `math.isqrt`.
3. **Pre-compute** (sieve, factorials) when there are many queries.
4. **Check the edges:** 0, 1, negatives, the largest input, and the `MOD` boundary.
5. **Reduce with `% MOD` at every step** when told the answer is modular.

#### 7.5 Why it is correct

**Euclid:** `gcd(a, b) = gcd(b, a mod b)` because the set of common divisors of `(a, b)` equals that of `(b, a mod b)` (shown above). The loop ends when the second number is 0 and `gcd(a, 0) = a`.

**Sieve:** every composite `c` has a prime factor `p ≤ √c`; it is crossed out when `i = p`. Starting at `p²` is safe because `p·k` for `k < p` has a smaller prime factor and was crossed out earlier.

**Fast power:** `x^e = ∏ x^(2ʲ)` over the 1-bits `j` of `e`, and the loop builds `x^(2ʲ)` by repeated squaring.

**Modular inverse (prime `m`):** Fermat: `a^(m−1) ≡ 1 (mod m)` for `a` not divisible by `m`, so `a · a^(m−2) ≡ 1`.

#### 7.6 What it costs

| Tool | Time | Space |
|---|---|---|
| gcd | `O(log min(a, b))` | `O(1)` |
| Sieve to `n` | `O(n log log n)` | `O(n)` |
| Trial-division factorization | `O(√n)` | `O(1)` |
| Fast power | `O(log e)` | `O(1)` |
| Precomputed factorials to `n` | `O(n)` once, `O(1)` per `C(n, r)` | `O(n)` |
| Pascal's triangle row `k` | `O(k²)` | `O(k)` |

---

### Part B: Use the tool

#### 7.7 When to use it: three questions

1. **Does the problem mention divisors, multiples, repeating cycles, or "every k-th"?** gcd/lcm, sieve.
2. **Does the answer grow huge and ask for "modulo"?** modular arithmetic, fast power, inverses.
3. **Is it asking "in how many ways" with a clean structure** (choose, arrange, paths, balanced brackets)? A formula may replace DP.

**Words:** "greatest common divisor", "least common multiple", "coprime", "prime", "factor", "divisible", "modulo 10⁹ + 7", "number of ways to choose", "permutations", "paths", "balanced", "digits", "base", "points on the same line", "random", "uniformly".

#### 7.8 When NOT to use it

| Situation | Why it fails | Use instead |
|---|---|---|
| "Number of ways" with constraints that break the formula (blocked cells, limits) | formulas assume no restrictions | DP (Chapters 1–3) |
| A single primality test of one big number | the sieve wastes memory | trial division to `√n`, or Miller–Rabin (Book 7) |
| Floating point for exact answers | `0.1 + 0.2 != 0.3`, `sqrt` is inexact for large values | integers: `math.isqrt`, fractions |
| Modular inverse when `gcd(b, m) != 1` | no inverse exists | extended Euclid, or avoid dividing |
| Need all primes up to `10⁹` | memory and time | segmented sieve, or a different idea |

**Breaking input for `int(n ** 0.5)`:** `n = 10¹⁶ − 1`-style numbers can round up. Use `math.isqrt(n)`, which is exact.

#### 7.9 The key design skill: matching the problem to the tool

| Symptom | Tool |
|---|---|
| "when do two cycles meet", "split into equal groups" | `lcm`, `gcd` |
| "count / list primes up to N" | sieve |
| "prime factors of one number" | trial division to `√n` |
| "answer mod 10⁹+7", exponentiation | `pow(b, e, MOD)` |
| "a / b mod p" | `a * pow(b, -1, MOD)` |
| Many queries of `C(n, r) mod p` | precomputed `fact` and `inv_fact` |
| "paths in a grid with only right/down" | `C(m + n − 2, m − 1)` |
| "valid parentheses count", "BSTs with `n` nodes" | Catalan |
| "numbers up to `n` divisible by a or b" | inclusion–exclusion |
| "most points on a line" | slope reduced by gcd |

**Worked derivation: Count Primes (primes strictly less than `n`).**
1. *Brute force:* test each number by trial division: `O(n √n)`.
2. *Sieve* up to `n − 1`, count the survivors: `O(n log log n)`.

```python
def count_primes(n):
    if n < 3:
        return 0
    is_prime = [True] * n
    is_prime[0] = is_prime[1] = False
    for i in range(2, math.isqrt(n - 1) + 1):
        if is_prime[i]:
            is_prime[i * i:n:i] = [False] * len(range(i * i, n, i))
    return sum(is_prime)

assert count_primes(10) == 4                       # 2, 3, 5, 7
assert count_primes(2) == 0
assert count_primes(100) == 25
```

The slice assignment crosses out all multiples in one C-speed operation, a Python-specific speedup.

**Worked derivation: prime factorization.**
1. *Divide out `d = 2, 3, 4, ...` as many times as it divides `n`.* Composite `d` never divides, because its prime factors were already removed.
2. *Stop when `d·d > n`.* Whatever remains (if greater than 1) is a single prime.

```python
def factorize(n):
    factors = {}
    d = 2
    while d * d <= n:
        while n % d == 0:
            factors[d] = factors.get(d, 0) + 1
            n //= d
        d += 1
    if n > 1:
        factors[n] = factors.get(n, 0) + 1
    return factors

assert factorize(360) == {2: 3, 3: 2, 5: 1}
assert factorize(97) == {97: 1}
assert factorize(1) == {}
```

Trace for 360: `2` divides three times (360→180→90→45); `3` twice (45→15→5); `d = 4`: `16 > 5`, stop; `5 > 1` is a leftover prime.

**Worked derivation: many `C(n, r) mod p` queries.**
1. *Division by `r!` and `(n−r)!` needs modular inverses.* Computing `pow(x, p−2, p)` each time costs `O(log p)` per query.
2. *Pre-compute* `fact[i]` for all `i`, then `inv_fact[n] = pow(fact[n], p−2, p)` once, and fill downward with `inv_fact[i−1] = inv_fact[i] · i`. Each query is then three multiplications.

```python
MOD = 10 ** 9 + 7

def build_factorials(n):
    fact = [1] * (n + 1)
    for i in range(1, n + 1):
        fact[i] = fact[i - 1] * i % MOD
    inv_fact = [1] * (n + 1)
    inv_fact[n] = pow(fact[n], MOD - 2, MOD)
    for i in range(n, 0, -1):
        inv_fact[i - 1] = inv_fact[i] * i % MOD
    return fact, inv_fact

def n_choose_r(n, r, fact, inv_fact):
    if r < 0 or r > n:
        return 0
    return fact[n] * inv_fact[r] % MOD * inv_fact[n - r] % MOD

fact, inv_fact = build_factorials(100)
assert n_choose_r(5, 2, fact, inv_fact) == 10
assert n_choose_r(10, 0, fact, inv_fact) == 1
assert n_choose_r(52, 5, fact, inv_fact) == 2598960
assert n_choose_r(3, 5, fact, inv_fact) == 0
```

**Worked derivation: inclusion–exclusion (numbers ≤ `n` divisible by `a` or `b`).**
1. *Count multiples of `a`: `n // a`; of `b`: `n // b`.* Adding double counts numbers divisible by both.
2. *Both means divisible by `lcm(a, b)`:* subtract `n // lcm`.

```python
def count_divisible_by_either(n, a, b):
    return n // a + n // b - n // (a // math.gcd(a, b) * b)

assert count_divisible_by_either(15, 3, 5) == 7    # 3,5,6,9,10,12,15
```

**Worked derivation: Max Points on a Line (slopes with gcd).**
1. *Brute force:* for every triple, check collinearity: `O(n³)`.
2. *Fix a point `i`; count how many other points share each direction from `i`.* The most common direction plus `i` itself is the best line through `i`.
3. *Represent a direction exactly:* `(dx, dy)` divided by `gcd`, with a normalized sign. Floats like `dy / dx` would be inexact.

```python
from collections import Counter

def max_points(points):
    n = len(points)
    if n <= 2:
        return n
    best = 0
    for i in range(n - 1):
        slopes = Counter()
        for j in range(i + 1, n):
            dx = points[j][0] - points[i][0]
            dy = points[j][1] - points[i][1]
            g = math.gcd(dx, dy)
            dx, dy = dx // g, dy // g
            if dx < 0 or (dx == 0 and dy < 0):     # normalize direction
                dx, dy = -dx, -dy
            slopes[(dx, dy)] += 1
        best = max(best, max(slopes.values()) + 1)
    return best

assert max_points([[1, 1], [2, 2], [3, 3]]) == 3
assert max_points([[1, 1], [3, 2], [5, 3], [4, 1], [2, 3], [1, 4]]) == 4
```

Only looking at `j > i` is enough: the best line through `i` that contains an earlier point was counted from that earlier point.

#### 7.10 The families

| Family | Examples |
|---|---|
| **gcd / lcm** | GCD of Strings, Fraction Addition, Water and Jug, Nth Magical Number |
| **Primes** | Count Primes, Prime Arrangements, Ugly Number, Closest Prime Pair |
| **Digits and bases** | Excel Column Title, Add Strings, Palindrome Number, Reverse Integer, Base 7 |
| **Modular** | Pow(x, n), Super Pow, Count Good Numbers |
| **Counting** | Unique Paths, Pascal's Triangle, Catalan: Unique BSTs, Number of Ways to Arrange |
| **Geometry** | Max Points on a Line, Valid Square, Rectangle Overlap, Convex Hull |
| **Randomness** | Reservoir Sampling, Shuffle an Array, Random Pick with Weight |
| **Simulation / cycles** | Happy Number, Rotate to Cycle, Bulb Switcher |

#### 7.11 Reductions

**Digits by `divmod`.** `n % 10` is the last digit and `n // 10` removes it. This reduces digit problems to loops.

```python
def is_palindrome_number(x):
    if x < 0 or (x % 10 == 0 and x != 0):
        return False
    reversed_half = 0
    while x > reversed_half:                       # reverse only the second half
        reversed_half = reversed_half * 10 + x % 10
        x //= 10
    return x == reversed_half or x == reversed_half // 10

assert is_palindrome_number(121) is True
assert is_palindrome_number(1221) is True
assert is_palindrome_number(10) is False
assert is_palindrome_number(0) is True
```

**Bases.** The same loop with `divmod(n, base)` converts bases. **Excel column titles are a bijective base-26** (digits 1–26, no zero), so subtract 1 before each `divmod`:

```python
def column_title(n):
    letters = []
    while n:
        n, r = divmod(n - 1, 26)
        letters.append(chr(ord("A") + r))
    return "".join(reversed(letters))

assert column_title(1) == "A"
assert column_title(26) == "Z"
assert column_title(27) == "AA"
assert column_title(701) == "ZY"
```

**Reservoir sampling (uniform choice from a stream of unknown length).** Keep the current pick; when reading item number `i` (0-based), replace the pick with it with probability `1 / (i + 1)`.

*Why uniform:* item `i` is chosen at its step with probability `1/(i+1)`, and survives each later step `j` with probability `1 − 1/(j+1) = j/(j+1)`. The product telescopes: `1/(i+1) × (i+1)/(i+2) × … × (n−1)/n = 1/n`.

```python
import random

def reservoir_pick(stream):
    pick = None
    for i, item in enumerate(stream):
        if random.randrange(i + 1) == 0:           # probability 1 / (i + 1)
            pick = item
    return pick

assert reservoir_pick([7]) == 7                    # one item: always chosen
assert reservoir_pick(range(10)) in range(10)
```

**Weighted random pick:** build prefix sums of the weights, draw `r = random.randrange(total)`, and use `bisect_right(prefix, r)` to find the item (binary search, Book 3).

**Shuffle:** Fisher–Yates: for `i` from `n−1` down to 1, swap `a[i]` with `a[random.randrange(i + 1)]`. (`random.shuffle` does it.)

---

### Part C: Practice

#### 7.12 Worked problems with the thinking written out

**Problem 1: GCD of Strings.** *The largest string `x` such that both `s` and `t` are repetitions of `x`.*
1. *Brute force:* try every prefix of the shorter string.
2. *Insight:* if such `x` exists, `s + t == t + s`, and `len(x)` divides both lengths, so the best `x` has length `gcd(len(s), len(t))`.

```python
def gcd_of_strings(s, t):
    if s + t != t + s:
        return ""
    return s[:math.gcd(len(s), len(t))]

assert gcd_of_strings("ABCABC", "ABC") == "ABC"
assert gcd_of_strings("ABABAB", "ABAB") == "AB"
assert gcd_of_strings("LEET", "CODE") == ""
```

**Problem 2: Pow(x, n) with negative `n`.** *Compute `x^n`.*
1. *Brute force:* multiply `n` times: too slow for `n = 2³¹`.
2. *Fast power;* for negative `n`, compute `1 / x^|n|`.

```python
def my_pow(x, n):
    if n < 0:
        x, n = 1 / x, -n
    result = 1.0
    while n:
        if n & 1:
            result *= x
        x *= x
        n >>= 1
    return result

assert my_pow(2.0, 10) == 1024.0
assert my_pow(2.0, -2) == 0.25
assert my_pow(5.0, 0) == 1.0
```

**Problem 3: Unique Paths.** *Count paths from the top-left to the bottom-right of an `m × n` grid, moving right or down.* Chapter 2 solves it with DP in `O(mn)`. The path has `m + n − 2` moves, of which `m − 1` are down: choose their positions.

```python
def unique_paths(m, n):
    return math.comb(m + n - 2, m - 1)

assert unique_paths(3, 7) == 28
assert unique_paths(3, 2) == 3
assert unique_paths(1, 1) == 1
```

**Problem 4: Pascal's Triangle row.** *Return row `k` (0-indexed).* Each inner entry is the sum of the two above it.

```python
def pascal_row(k):
    row = [1]
    for _ in range(k):
        row = [1] + [row[i] + row[i + 1] for i in range(len(row) - 1)] + [1]
    return row

assert pascal_row(0) == [1]
assert pascal_row(4) == [1, 4, 6, 4, 1]
```

**Problem 5: Sqrt(x) without `sqrt`.** *Largest integer `r` with `r² ≤ x`.* Binary search on the answer (Book 3, Chapter 8):

```python
def int_sqrt(x):
    lo, hi = 0, x
    while lo < hi:
        mid = (lo + hi + 1) // 2                   # upper mid so the loop makes progress
        if mid * mid <= x:
            lo = mid
        else:
            hi = mid - 1
    return lo

assert int_sqrt(8) == 2
assert int_sqrt(16) == 4
assert int_sqrt(0) == 0
assert int_sqrt(10 ** 12) == math.isqrt(10 ** 12)
```

#### 7.13 Variations to try

| Variation | What changes |
|---|---|
| Count primes in a range `[L, R]` with `R` up to 10¹² | segmented sieve using primes up to `√R` |
| `n!` has how many trailing zeros? | count factors of 5: `n//5 + n//25 + ...` |
| Smallest prime factor for every number up to `n` | sieve storing the first factor, then factorize each in `O(log n)` |
| `C(n, r) mod m` with composite `m` | no inverses; use Pascal's rule DP |
| Number of divisors of `n` | from the factorization: `∏ (exponent + 1)` |

#### 7.14 Common mistakes

| Mistake | Failing input | Fix |
|---|---|---|
| `int(n ** 0.5)` for the bound | very large `n` | `math.isqrt(n)` |
| Treating 1 as prime | `sieve(1)` | `is_prime[0] = is_prime[1] = False` |
| Sieve inner loop starts at `2*i` | works, but slower | start at `i * i` |
| Forgetting `% MOD` in one product | overflow in other languages, slowness in Python | reduce after each multiply |
| Dividing under mod with `//` | `(a // b) % MOD` is wrong | multiply by the inverse |
| `int(-7 / 2)` vs `-7 // 2` | `-3` vs `-4` | decide: truncation or floor; Python `//` floors |
| Float `==` | `0.1 + 0.2 == 0.3` is `False` | integers or `math.isclose` |
| Slope as a float | big coordinates collide | reduced `(dx, dy)` pair |

#### 7.15 Drills

**Predict.** `[-7 // 2, -7 % 2, 7 // -2, divmod(-7, 2)]`. *(`[-4, 1, -4, (-4, 1)]`: floor division, remainder takes the sign of the divisor.)*

**Predict.** `factorize(84)`. *(`{2: 2, 3: 1, 7: 1}`.)*

**Spot the bug.**

```python
def sieve_bad(n):
    is_prime = [True] * (n + 1)
    for i in range(2, int(n ** 0.5) + 1):
        if is_prime[i]:
            for j in range(i * i, n + 1, i):
                is_prime[j] = False
    return [i for i in range(n + 1) if is_prime[i]]
```

*(0 and 1 stay `True`, so it returns `[0, 1, 2, 3, 5, ...]`. Set both to `False`.)*

**Rearrange (Parsons).** Order the lines of Euclid's algorithm: `return a`, `a, b = b, a % b`, `def gcd(a, b):`, `while b:`. *(`def`, `while b:`, swap line, `return a`.)*

#### 7.16 Exercises (with answers)

1. **Trailing zeros in `n!`.** *(Sum `n // 5ᵏ` for `k = 1, 2, ...` until zero.)*
2. **Happy Number.** *(Repeat sum of squared digits; detect a cycle with a set or Floyd, Book 3.)*
3. **Fraction to Recurring Decimal.** *(Long division; remember each remainder's position in a dictionary to find where the cycle starts.)*
4. **Super Pow** `a^[b1 b2 ...] mod 1337`. *(Process digits: `result = pow(result, 10, m) * pow(a, d, m) % m`.)*
5. **Number of divisors of `n`.** *(`∏ (e + 1)` over the factorization.)*
6. **Water and Jug:** can you measure `target` with jugs of size `a`, `b`? *(Possible iff `target <= a + b` and `target % gcd(a, b) == 0`.)*

#### 7.17 Interview Q&A

- **Q: How does Euclid's algorithm work and what does it cost?** Replace `(a, b)` with `(b, a % b)` until `b = 0`; `O(log min(a, b))`.
- **Q: Why does the sieve start crossing out at `i²`?** Smaller multiples have a smaller prime factor and are already crossed out.
- **Q: How do you compute `a^b mod m` for huge `b`?** Binary exponentiation, `O(log b)`; in Python `pow(a, b, m)`.
- **Q: How do you divide under a modulus?** Multiply by the modular inverse; for prime `m` it is `a^(m−2)`.
- **Q: How would you pick a random item from a stream?** Reservoir sampling: replace with probability `1/(i+1)`.
- **Q: Why avoid floats?** Rounding error; use integers and reduced fractions.

#### 7.18 The basic-to-advanced ladder

| Level | Problem | Idea | Key question |
|---|---|---|---|
| 1 | Palindrome Number | digits with `divmod` | "Can I peel digits?" |
| 2 | Fizz Buzz / Reverse Integer | `%` and `//` | "What are the edge signs?" |
| 3 | GCD of Strings | `gcd` of lengths | "Is the length a divisor?" |
| 4 | Count Primes | sieve | "Crossing out multiples?" |
| 5 | Pow(x, n) | square the base | "Read the exponent in binary?" |
| 6 | Excel Column Title | bijective base 26 | "Is there a zero digit?" |
| 7 | Max Points on a Line | reduced slope | "Exact direction?" |
| 8 | Pascal / Unique Paths | combinations | "Choose positions?" |
| 9 | Count Good Numbers / Super Pow | modular power | "Reduce each step?" |
| 10 | Random Pick, Reservoir | probability proof | "Does each item get `1/n`?" |

#### 7.19 Pattern card and problem list

| Part | Content |
|---|---|
| **Signal** | divisors, primes, "mod 10⁹+7", "number of ways", slopes, random |
| **Idea** | a named formula; integer arithmetic; reduce early |
| **Template** | `pow(b, e, MOD)`, `math.gcd`, `sieve`, `math.comb` |
| **Invariant** | every intermediate value stays reduced modulo `MOD` |
| **Traps** | floats; `1` as prime; floor vs truncation; division mod `m`; `int(n**0.5)` |

| Problem | Difficulty | Hint 1 | Hint 2 |
|---|---|---|---|
| Count Primes | medium | sieve | start at `i*i` |
| Pow(x, n) | medium | binary exponentiation | negative exponent |
| Excel Sheet Column Title | easy | `n - 1` then `divmod` | reverse the letters |
| Max Points on a Line | hard | reduced slope | normalize sign |
| Unique Paths | medium | `C(m+n-2, m-1)` | |
| Random Pick with Weight | medium | prefix sums | bisect |
| Fraction to Recurring Decimal | medium | remainder map | sign handling |
| Count Good Numbers | medium | `pow` under mod | even/odd positions |

#### 7.20 Recall quiz (close the book)

1. State Euclid's step and why it preserves the gcd.
2. Why can the sieve stop at `√n`, and why start at `i²`?
3. Explain fast exponentiation with the binary form of the exponent.
4. How do you compute `a / b mod p`?
5. Prove reservoir sampling gives probability `1/n`.
6. Why is `dy / dx` a bad slope key?

#### 7.21 Recap

- **gcd** by Euclid; **lcm** = `a // gcd * b`; **sieve** for many primes; **trial division** to `√n` for one number.
- **Modular arithmetic:** reduce after each `+`, `−`, `×`; divide by multiplying with the inverse `pow(b, -1, m)`.
- **Fast power:** square the base, read the exponent in binary, `O(log e)`.
- **Counting:** choose positions with `math.comb`; Pascal, Catalan; inclusion–exclusion.
- **Use integers.** Reduced `(dx, dy)` instead of float slopes; `math.isqrt` instead of `sqrt`.

---

## Chapter 8: Mixed review, the Level 5 test, and the cheat sheet

### 8.1 The decision guide

| The problem asks for... | First idea | Chapter |
|---|---|---|
| count / min / max over choices, with repeated subproblems | DP: state, recurrence, base, order | 1 |
| paths on a grid; two strings (edit, LCS, matching) | 2D DP on positions | 2 |
| pick items under a budget; sequences; ranges `[i, j]`; subset states | knapsack / LIS / interval DP / bitmask DP | 3 |
| a locally best choice with a proof (schedule, reach, balance) | greedy (exchange argument) | 4 |
| ranges and overlap; rooms; gaps; skyline | sort + sweep, heap, difference array | 5 |
| pairs cancel; small set as state; powers of two | XOR, masks, `x & (x-1)` | 6 |
| divisors, primes, "mod 10⁹+7", counting formulas, slopes, random | gcd, sieve, `pow`, `comb` | 7 |

```text
Counting ways / best value, choices overlap?   → DP   (write the state in words first)
   proof that the local choice is safe?          → greedy (otherwise DP)
Ranges on a line?                                → sort, then block / heap / events
Pairs cancel, or state is a small subset?        → XOR / bitmask
Huge answer "mod p"?                             → reduce each step; divide by inverse
Not sure it is greedy?                           → compare against brute force on small inputs
```

### 8.2 Mixed review: 20 unlabeled problems

Name the **pattern**, the **brute force** and the **upgrade**.

1. The fewest coins that make 11 from `[1, 2, 5]`.
2. The number of ways to climb 40 stairs, taking 1 or 2 steps.
3. The most money from a row of houses, never robbing two neighbors.
4. The minimum number of edits to turn "horse" into "ros".
5. The longest strictly increasing subsequence of 100,000 numbers.
6. The most meetings you can attend in one room.
7. The fewest rooms for a list of meetings.
8. Merge a calendar of overlapping bookings.
9. The one number that appears once while every other appears twice.
10. Is it possible to split an array into two halves with equal sum?
11. The minimum cost to cut a stick at given positions.
12. The least number of arrows to burst all balloons.
13. The number of primes below 5 million.
14. `3^(10^18) mod 10^9+7`.
15. The number of ways to choose 5 cards from 52.
16. The most points on a single line.
17. The shortest route that visits 15 cities and returns.
18. The fewest jumps to reach the end of an array of jump lengths.
19. The maximum profit from one buy and one sell.
20. The number of distinct paths in a grid with some blocked cells.

#### Answers

| # | Pattern | Brute force → upgrade |
|---|---|---|
| 1 | unbounded knapsack, `dp[a] = min(dp[a-c]) + 1` | try all combinations → `O(amount × coins)` |
| 2 | Fibonacci-style DP | exponential recursion → two variables |
| 3 | include/exclude DP | all subsets → `O(n)` |
| 4 | edit-distance 2D DP | try all edit sequences → `O(nm)` |
| 5 | LIS with a `tails` array and `bisect` | `O(n²)` DP → `O(n log n)` |
| 6 | greedy, earliest end first | all subsets → `O(n log n)` |
| 7 | sweep with a heap or events | pairwise overlap → `O(n log n)` |
| 8 | sort by start, merge | pairwise → `O(n log n)` |
| 9 | XOR of all | counter → `O(1)` space |
| 10 | subset sum to `total/2` (DP or bitset) | all subsets → `O(n × sum)` |
| 11 | interval DP over cut points | all cut orders → `O(n³)` |
| 12 | greedy, sort by end | |
| 13 | sieve | trial division → `O(n log log n)` |
| 14 | `pow(3, 10**18, MOD)` | multiply `e` times → `O(log e)` |
| 15 | `math.comb(52, 5)` | enumerate hands → formula |
| 16 | reduced-slope hash from each point | all triples → `O(n²)` |
| 17 | bitmask DP `dp[mask][last]` | `n!` tours → `O(2ⁿ n²)` |
| 18 | greedy reach levels | DP `O(n²)` → `O(n)` |
| 19 | track the minimum price so far (greedy) | all pairs → `O(n)` |
| 20 | grid DP with obstacles | recursion → `O(mn)` |

### 8.3 Flashcards

| Front | Back |
|---|---|
| The four DP steps | state in words, recurrence, base cases, order |
| Memoization vs tabulation | top-down with cache vs bottom-up table |
| When DP applies | overlapping subproblems and optimal substructure |
| Space trick for row-by-row DP | keep only the previous row (or one array) |
| 0/1 knapsack loop order | capacity **downward** (each item once) |
| Unbounded knapsack loop order | capacity **upward** (reuse allowed) |
| Combinations vs permutations in coin change | coins outer loop (combinations); amount outer loop (permutations) |
| LCS recurrence | equal → `1 + dp[i-1][j-1]`; else `max(dp[i-1][j], dp[i][j-1])` |
| LIS in `O(n log n)` | `tails` array + `bisect_left` |
| Interval DP | `dp[i][j]` by increasing length; split at `k` |
| Greedy proof | exchange argument or greedy stays ahead |
| When greedy fails | arbitrary coins, 0/1 knapsack |
| Merge intervals | sort by start; extend with `max(end)` |
| Non-overlapping selection | sort by **end** |
| Rooms | heap of end times, or +1/−1 events |
| Difference array | `diff[l] += v; diff[r] -= v`; prefix sum |
| `x & (x-1)` | clears the lowest set bit |
| `x & -x` | isolates the lowest set bit |
| XOR identities | `a ^ a = 0`, `a ^ 0 = a` |
| Subsets by mask | `for mask in range(1 << n)`, bit `i` = item `i` |
| Euclid | `gcd(a, b) = gcd(b, a % b)` |
| Sieve | cross out multiples from `p²`, `p ≤ √n` |
| Fast power | square the base, read the exponent in binary |
| Division mod prime `p` | multiply by `pow(b, p-2, p)` |
| Reservoir sampling | keep item `i` with probability `1/(i+1)` |

### 8.4 The Level 5 test

**Time:** about 3 hours. No notes, no hints.

**Part A: Templates from memory.** (1) Memoized recursion and a table for Coin Change (fewest coins). (2) LCS with a 2D table. (3) 0/1 knapsack with one array. (4) Earliest-end-first interval selection. (5) Merge intervals. (6) `x & (x-1)` popcount, and subsets by mask. (7) Fast modular power and the sieve.

**Part B: Trace.**

*B1.* Fill `dp[0..6]` for Coin Change (fewest coins) with coins `[1, 3, 4]` and amount 6.

*B2.* Run `hamming_weight(44)` with `n &= n - 1`. List `n` after each step and the count.

*B3.* Run the +1/−1 events on `[[1, 5], [2, 3], [4, 6]]`. List the running count and the maximum.

**Part C: Six unseen problems** (4 of 6 alone; 25 minutes easy, 45 medium).

| # | Problem | Level |
|---|---|---|
| C1 | **Assign Cookies.** Child `i` needs cookie size `g[i]`; cookie `j` has size `s[j]`. Each child gets at most one cookie. Maximize satisfied children. | easy |
| C2 | **Coin Change II.** Count the combinations of coins that make `amount`. | medium |
| C3 | **Longest Palindromic Subsequence** of a string. | medium |
| C4 | **Remove Covered Intervals.** Count the intervals that are not entirely inside another. | medium |
| C5 | **Maximum Product of Word Lengths.** Two words with no common letters; maximize the product of lengths. | medium |
| C6 | **Ugly Number II.** The `n`-th positive integer whose only prime factors are 2, 3, 5. | medium |

**Staged hints:**

| # | Hint 1 | Hint 2 | Hint 3 |
|---|---|---|---|
| C1 | Sort both lists | Give each cookie to the least demanding child it can satisfy | Two pointers |
| C2 | `dp[a]` = ways to make `a` | Unbounded knapsack | Coins in the **outer** loop so each combination counts once |
| C3 | Interval DP on `[i, j]` | Ends equal: `2 + inner`; else best of dropping one end | Fill by decreasing `i` |
| C4 | Sort by start ascending, end **descending** | Track the farthest end | Covered when `end <= farthest` |
| C5 | A word as a 26-bit mask | Compatible when `a & b == 0` | Compare all pairs |
| C6 | Each ugly number is an earlier one times 2, 3 or 5 | Three pointers into the list | Advance **every** pointer that matches, to skip duplicates |

**Solutions.**

```python
def find_content_children(g, s):
    g, s = sorted(g), sorted(s)
    i = 0
    for size in s:
        if i < len(g) and g[i] <= size:
            i += 1
    return i

assert find_content_children([1, 2, 3], [1, 1]) == 1
assert find_content_children([1, 2], [1, 2, 3]) == 2

def change(amount, coins):
    dp = [0] * (amount + 1)
    dp[0] = 1
    for coin in coins:                           # coins outside: each multiset counted once
        for a in range(coin, amount + 1):
            dp[a] += dp[a - coin]
    return dp[amount]

assert change(5, [1, 2, 5]) == 4
assert change(3, [2]) == 0
assert change(0, [7]) == 1

def longest_palindrome_subseq(s):
    n = len(s)
    if n == 0:
        return 0
    dp = [[0] * n for _ in range(n)]
    for i in range(n - 1, -1, -1):
        dp[i][i] = 1
        for j in range(i + 1, n):
            if s[i] == s[j]:
                dp[i][j] = dp[i + 1][j - 1] + 2
            else:
                dp[i][j] = max(dp[i + 1][j], dp[i][j - 1])
    return dp[0][n - 1]

assert longest_palindrome_subseq("bbbab") == 4
assert longest_palindrome_subseq("cbbd") == 2
assert longest_palindrome_subseq("a") == 1

def remove_covered_intervals(intervals):
    count, farthest = 0, 0
    for start, end in sorted(intervals, key=lambda iv: (iv[0], -iv[1])):
        if end > farthest:
            count += 1
            farthest = end
    return count

assert remove_covered_intervals([[1, 4], [3, 6], [2, 8]]) == 2
assert remove_covered_intervals([[1, 4], [2, 3]]) == 1

def max_product_of_word_lengths(words):
    masks = []
    for w in words:
        m = 0
        for ch in w:
            m |= 1 << (ord(ch) - ord("a"))
        masks.append(m)
    best = 0
    for i in range(len(words)):
        for j in range(i + 1, len(words)):
            if masks[i] & masks[j] == 0:
                best = max(best, len(words[i]) * len(words[j]))
    return best

assert max_product_of_word_lengths(["abcw", "baz", "foo", "bar", "xtfn", "abcdef"]) == 16
assert max_product_of_word_lengths(["a", "aa", "aaa", "aaaa"]) == 0

def nth_ugly_number(n):
    ugly = [1]
    i2 = i3 = i5 = 0
    for _ in range(n - 1):
        nxt = min(ugly[i2] * 2, ugly[i3] * 3, ugly[i5] * 5)
        ugly.append(nxt)
        if nxt == ugly[i2] * 2:
            i2 += 1
        if nxt == ugly[i3] * 3:
            i3 += 1
        if nxt == ugly[i5] * 5:
            i5 += 1
    return ugly[-1]

assert nth_ugly_number(10) == 12
assert nth_ugly_number(1) == 1
```

*Part B answers.* B1. `dp = [0, 1, 2, 1, 1, 2, 2]` (`dp[5] = min(dp[4]+1, dp[2]+1, dp[1]+1) = 2`; `dp[6] = min(dp[5]+1, dp[3]+1, dp[2]+1) = 2`, via `3 + 3`). B2. `44 = 101100`; `n` after each step: `40` (`101000`), `32` (`100000`), `0`; count 3. B3. Events sorted: `(1,+1) (2,+1) (3,−1) (4,+1) (5,−1) (6,−1)`; running `1, 2, 1, 2, 1, 0`; maximum 2.

**Scoring.** Part A from memory, Part B right, Part C at least 4 of 6: **pass, go to Book 7**. Otherwise redo the weak chapters and retest with fresh problems.

### 8.5 The cheat sheet

**DP:** write the state in words; recurrence; base cases; order of filling; memoize or tabulate; roll the array when only the previous row is needed.
**Grids and strings:** `dp[i][j]` over positions; LCS, edit distance, paths with obstacles; two strings → 2D.
**Patterns:** 0/1 knapsack (capacity down), unbounded (up), LIS (`tails` + `bisect`), interval DP (by length, split at `k`), bitmask DP (`dp[mask]`).
**Greedy:** prove with an exchange argument; sort by end for selection; reach, balance, two passes, heap; test against brute force.
**Intervals:** sort by start to merge; by end to select; events or heap for rooms; difference array for range adds; two pointers on sorted lists.
**Bits:** test/set/clear/toggle; XOR cancels pairs; `x & (x-1)`, `x & -x`; masks as subsets; parenthesize.
**Math:** `gcd`, sieve, factorization to `√n`, `pow(b, e, m)`, inverse `pow(b, -1, m)`, `math.comb`, inclusion–exclusion, reduced slopes, reservoir sampling.

---

## Chapter 9: Recognition training

### 9.1 The ledger: brute force to optimized

| Problem | Brute force (cost) | What it wastes | Upgrade | Final cost |
|---|---|---|---|---|
| Fibonacci / Climbing Stairs | recursion, `O(2ⁿ)` | recomputing | memo / two variables | `O(n)` |
| Coin Change | all combinations | repeated amounts | `dp[a]` | `O(amount × coins)` |
| House Robber | all subsets | | include/exclude DP | `O(n)` |
| Edit Distance | all edit sequences | repeated prefixes | 2D DP | `O(nm)` |
| LIS | all subsequences, `O(2ⁿ)` | | DP `O(n²)` → `tails` + `bisect` | `O(n log n)` |
| Partition Equal Subset Sum | all subsets | | subset-sum DP / bitset | `O(n × sum)` |
| Burst Balloons | all orders, `O(n!)` | | interval DP (last balloon) | `O(n³)` |
| Max meetings in one room | all subsets | | greedy by end | `O(n log n)` |
| Jump Game II | DP `O(n²)` | | greedy reach levels | `O(n)` |
| Merge Intervals | compare all pairs | | sort + one pass | `O(n log n)` |
| Meeting Rooms II | count overlaps at every point | | events / heap | `O(n log n)` |
| Range add queries | update each cell | | difference array | `O(n + q)` |
| Single Number | Counter, `O(n)` space | | XOR | `O(1)` space |
| Subsets of 20 items | recursion | | masks (compact) | `O(n 2ⁿ)` |
| Shortest tour | `O(n!)` | | bitmask DP | `O(2ⁿ n²)` |
| Count Primes | trial division `O(n√n)` | | sieve | `O(n log log n)` |
| `a^b mod m` | multiply `b` times | | binary exponentiation | `O(log b)` |
| Max Points on a Line | all triples `O(n³)` | | slope hash per point | `O(n²)` |

### 9.2 Look-alikes: same words, different tool

| Problem A | Problem B | The deciding fact |
|---|---|---|
| Fractional knapsack → greedy | 0/1 knapsack → DP | Can items be split? |
| Coin Change with canonical coins (1,5,10,25) → greedy | Coin Change with arbitrary coins → DP | Is the coin system canonical? Test small inputs |
| Coin Change (fewest) → min DP | Coin Change II (count combinations) → sum DP | Min or count? |
| Combinations of coins → coins outer | Permutations of coins → amount outer | Does order count? |
| Longest Common Subsequence → 2D DP | Longest Common Substring → DP resetting to 0 | Contiguous or not? |
| Subsequence (not contiguous) | Subarray (contiguous) | Kadane or sliding window for subarray |
| Max non-overlapping intervals → sort by end | Merge intervals → sort by start | Select or merge? |
| Meeting Rooms I (any overlap?) | Meeting Rooms II (how many at once?) | Yes/no or a count? |
| Interval scheduling (unweighted) → greedy | Weighted job scheduling → DP + binary search | Do intervals have weights? |
| Single Number (pairs) → XOR | Single Number II (triples) → bit counts mod 3 | How many times do others appear? |
| `C(n, r)` formula | Paths with obstacles → DP | Any restriction that breaks symmetry? |
| Sieve (many primes) | Trial division (one number) | One query or many? |

### 9.3 Signal drill: 20 statements

1. The minimum number of perfect squares that sum to `n`.
2. The number of distinct ways to decode a digit string into letters.
3. Whether a string can be segmented into dictionary words.
4. The largest square of 1s in a binary matrix.
5. The longest valid parentheses substring.
6. The maximum score from bursting balloons.
7. The minimum cost to paint houses so neighbors differ in color.
8. Can you reach the last index of an array of jump lengths?
9. The minimum number of platforms at a railway station.
10. Reconstruct a queue from `(height, people in front)` pairs.
11. The minimum number of intervals to remove so the rest are disjoint.
12. Check whether a number is a power of four.
13. The XOR of all numbers from `1` to `n`.
14. The smallest positive number divisible by all numbers from 1 to 20.
15. Is `n` a prime? (a single number up to 10¹²)
16. The number of binary search trees with `n` nodes.
17. Wiggle subsequence: the longest alternating up/down subsequence.
18. Minimum number of coins/stamps that never need rework (canonical system) vs arbitrary.
19. Reduce `a/b` to lowest terms and compare two fractions.
20. Choose a random node from a linked list of unknown length, uniformly.

#### Answers

| # | Pattern |
|---|---|
| 1 | unbounded knapsack DP over squares (or BFS levels) |
| 2 | 1D DP over prefixes (Fibonacci-like with validity checks) |
| 3 | 1D DP: `dp[i]` = prefix of length `i` can be segmented |
| 4 | grid DP: `dp[i][j] = 1 + min(up, left, diagonal)` |
| 5 | DP over positions, or a stack of indices |
| 6 | interval DP: choose the **last** balloon in `[i, j]` |
| 7 | DP with state (house, color) |
| 8 | greedy farthest reach |
| 9 | sweep line / heap (Meeting Rooms II) |
| 10 | sort by height descending then count; insert by index (greedy) |
| 11 | sort by end, keep greedily, `n − kept` |
| 12 | `n > 0`, power of two, and the set bit is at an even index |
| 13 | XOR prefix pattern repeating every 4 (`n % 4`) |
| 14 | `lcm` of `1..20` by folding |
| 15 | trial division to `√n` (10⁶ steps); sieve not needed |
| 16 | Catalan number `C(2n, n) / (n + 1)` |
| 17 | greedy count of direction changes, or two-state DP |
| 18 | test greedy against DP on small amounts; DP if any counterexample |
| 19 | `gcd`, then compare by cross-multiplication |
| 20 | reservoir sampling |

### 9.4 Recap

- Ask in order: **Do choices repeat subproblems (DP)? Is a local choice provably safe (greedy)? Is it ranges on a line? Is it a set-as-integer or a pair-cancelling problem? Is it a named formula?**
- Fill a ledger row for every problem; contrast look-alikes by the deciding fact; redo cold on the review calendar.

---

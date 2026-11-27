# Book 7: Competitive Programming and Logic Building

*Book 7 of 7 in the DSA series. Level 6. Read Books 1 to 6 first. This is the book for logic building, contest problems, and the harder end of interviews. It assumes you can already solve most medium problems with a known pattern; here you learn what to do when **no pattern comes to mind**.*

---

## How to use this book

Books 1 to 6 taught you patterns: when you see a signal, you reach for a tool. Contests and hard interviews also contain problems with **no familiar signal**. Those are solved by a different skill: **reasoning**. You try small cases, find what never changes, find what must be true, and build or prove an answer. The first chapter teaches that skill. The following chapters add the data structures and algorithms that contests use constantly and the earlier books did not need: **Fenwick trees, segment trees, sparse tables, binary lifting, strongly connected components, bridges, string matching, and hashing**. The last chapters teach how to run a contest, how to make Python fast, and how to practice.

**By the end you will be able to:**

- Attack an unfamiliar problem with a fixed routine: small cases, brute force, a table, a conjecture, a stress test, a proof.
- Use invariants, parity, pigeonhole, extremes, working backward, and construction.
- Answer range queries with updates in `O(log n)` using a Fenwick tree or a segment tree (including lazy propagation).
- Answer "lowest common ancestor" and "k-th ancestor" queries with binary lifting.
- Find strongly connected components, bridges and Euler paths.
- Match patterns in strings with KMP, the Z-function, hashing, and Manacher.
- Run a contest: read, estimate, choose, test, and **upsolve**.
- Read input fast in Python and know what Python can and cannot do in contests.

**How every chapter is built.**

| Part | What it does | What you do |
|---|---|---|
| **A. Understand the tool** | Builds the idea from nothing, gives the recipe, proves it is correct, states its cost | Do the warm-ups **before** reading. At each **◆ Cover** marker, cover the next paragraph and predict it |
| **B. Use the tool** | When to use it, when **not** to, the key design skill, the families, reductions | Answer the chapter's three questions in writing for each new problem |
| **C. Practice** | Worked problems with the thinking written out, variations, mistakes with failing inputs, drills, exercises, interview questions, a ladder, a recall quiz | Solve cold; hints after 25 to 30 minutes; redo on the review calendar |

**About the code.** Python 3.12+. Blocks that end in `assert` lines state what must be true. Blocks marked `# fragment` are not meant to run alone. Later blocks in a chapter may use definitions from earlier blocks in the same chapter. The code is checked by hand-tracing, not by running: if an assert fails, trust the failure and find the cause with a trace.

**An honest note on Python.** Contest judges give about one to two seconds, which is roughly `10⁷` simple Python operations (about `10⁸` in C++). Python is excellent for interviews and for problems up to about Codeforces rating 1600 to 1900, and workable beyond that only with care (Chapter 7 covers PyPy, fast input, and what to avoid). The ideas in this book are the same in any language.

**Placement test (10 minutes, no notes).** 4 of 5 → skim the chapter bodies and do the pattern cards, the mixed review and the Level 6 test.

1. A game: a pile of `n` stones, players alternately take 1, 2 or 3 stones, and the player who takes the last stone wins. For which `n` does the first player win? How would you find the rule without guessing?
2. Why must any `n` integers contain a non-empty block of consecutive numbers whose sum is divisible by `n`?
3. How can you add `v` to `a[i]` and ask for the sum of `a[0..k]` both in `O(log n)`?
4. What does the KMP failure function store for the string "abab"?
5. How do you answer "what is the 5th ancestor of node `v`" in `O(log n)` after preprocessing?

*Answers.* (1) The first player wins unless `n % 4 == 0`; find it by brute-forcing small `n` with memoization and printing the table. (2) Pigeonhole: the `n + 1` prefix sums (including the empty prefix) have only `n` possible remainders mod `n`, so two share a remainder, and the numbers between them sum to a multiple of `n`. (3) A Fenwick (binary indexed) tree. (4) For each prefix, the length of its longest proper prefix that is also a suffix: `[0, 0, 1, 2]`. (5) Binary lifting: store the `2ᵏ`-th ancestor of each node and combine jumps by the bits of 5.

---

## Contents

1. Ad hoc reasoning: how to solve problems with no pattern
2. Number theory and combinatorics for contests
3. Fenwick trees, prefix structures and sparse tables
4. Segment trees and lazy propagation
5. Advanced graphs: lifting, components, bridges and Euler paths
6. String algorithms: KMP, Z, hashing and Manacher
7. Contest strategy, fast Python, and the practice ladder
8. Mixed review, the Level 6 test, and the cheat sheet
9. Recognition training

---

## Chapter 1: Ad hoc reasoning: how to solve problems with no pattern

**How to read this chapter.** Some problems have no named technique. The answer is a formula, a construction, or a clever observation. People call them "ad hoc" or "constructive", and they are what separates a prepared candidate from a flexible one. This chapter does not teach a trick per problem. It teaches a **routine** and a set of **thinking tools** that find the observation for you. **Part A** builds the routine on a game problem. **Part B** gives the toolbox (invariants, parity, pigeonhole, extremes, working backward, construction) and when each applies. **Part C** is practice. Do the warm-ups on paper before reading.

---

### Part A: Understand the tool

#### 1.1 What problem does this solve?

- A game: who wins, and how do you find the rule?
- "Is it possible to reach this state using these moves?"
- "Construct any array/permutation/string that satisfies these conditions."
- "How many operations at least?" when the answer is a short formula.

You cannot brute-force them at full size, and no standard algorithm fits. What works is **small-case experiments plus reasoning**: let the computer find the pattern on tiny inputs, then prove or at least stress-test it.

In one sentence: *shrink the problem until you can brute-force it, print a table, find the pattern, then test it against the brute force.*

#### 1.2 Try it first

Fifteen minutes, with a pencil.

> **Warm-up A.** A pile of `n` stones. Players alternate removing 1, 2 or 3 stones. Whoever takes the last stone wins. For `n = 1` to `12`, decide who wins with perfect play. Start from `n = 0`.
>
> **Warm-up B.** A 4×4 board has two opposite corners removed. Can it be tiled with 1×2 dominoes? Color the board like a chessboard and count the squares of each color.
>
> **Warm-up C.** You have 5 integers. Prove that some non-empty group of **consecutive** ones has a sum divisible by 5. (Hint: look at the running sums modulo 5.)

#### 1.3 Building the idea from nothing

##### Step 1: Small cases (Warm-up A)

Let `W(n)` mean "the player to move wins". `W(0)` is false: the previous player took the last stone, so the player to move has lost. A position is winning if **some** move leads to a losing position for the opponent.

| n | moves to | any move to a losing position? | W(n) |
|---|---|---|---|
| 0 | none | | lose |
| 1 | 0 | yes (0) | win |
| 2 | 1, 0 | yes (0) | win |
| 3 | 2, 1, 0 | yes (0) | win |
| 4 | 3, 2, 1 | no (all winning) | **lose** |
| 5 | 4, 3, 2 | yes (4) | win |
| 6, 7 | ... 4 | yes (4) | win |
| 8 | 7, 6, 5 | no | **lose** |

The losing positions are `0, 4, 8, ...`: multiples of 4. Now let the computer produce the table so you do not make arithmetic mistakes, then compare it with the guess:

```python
from functools import cache

@cache
def wins(n):
    """True if the player to move wins with perfect play (take 1 to 3 stones)."""
    return any(not wins(n - t) for t in (1, 2, 3) if t <= n)

assert wins(0) is False
assert [n for n in range(13) if not wins(n)] == [0, 4, 8, 12]
assert all(wins(n) == (n % 4 != 0) for n in range(200))     # the conjecture, tested
```

**Why it is true (the proof).** If `n % 4 == 0`, whatever the mover takes (1 to 3), the opponent can take `4 − that`, returning to a multiple of 4; the mover eventually faces 0. If `n % 4 != 0`, the mover takes `n % 4` stones and leaves a multiple of 4. This is a **strategy-stealing / pairing** proof.

**◆ Cover this. If the allowed moves were 1, 2, 3, 4, 5, what would the losing positions be?** Multiples of 6: the pairing sums to `max_take + 1`. Test it with the brute force by changing `(1, 2, 3)`.

##### Step 2: What never changes (Warm-up B)

Color the 4×4 board like a chessboard: 8 black, 8 white. Removing two **opposite corners** removes two squares of the **same** color, leaving 8 of one color and 6 of the other. Every domino covers exactly one black and one white square. So any tiling covers equally many of each. 8 ≠ 6: **impossible**.

The quantity "number of black squares minus number of white squares covered" is an **invariant**: every domino adds exactly zero to it. A target state with a different value is unreachable.

##### Step 3: Counting boxes (Warm-up C)

Let the numbers be `a₁..a₅`. Running sums `S₀ = 0, S₁, ..., S₅` are six numbers. Each has a remainder mod 5, one of five values. Six items in five boxes: **two share a box** (pigeonhole). If `Sᵢ ≡ Sⱼ (mod 5)` with `i < j`, then `a_{i+1} + ... + a_j = Sⱼ − Sᵢ` is divisible by 5.

```python
def block_divisible_by_n(a):
    """Return (i, j) such that sum(a[i:j]) % len(a) == 0. Always exists."""
    n = len(a)
    first_seen = {0: 0}                           # remainder of prefix sum -> prefix length
    total = 0
    for j, v in enumerate(a, 1):
        total = (total + v) % n
        if total in first_seen:
            return first_seen[total], j
        first_seen[total] = j
    raise AssertionError("pigeonhole guarantees we never get here")

a = [3, 1, 4, 1, 5]
i, j = block_divisible_by_n(a)
assert (i, j) == (1, 3) and sum(a[i:j]) % 5 == 0   # [1, 4] sums to 5
```

> **The idea in plain words.** Shrink it, tabulate it, guess the rule, test the rule against a brute force. If the problem asks "is it possible", look for what the moves **cannot change** (invariant) or what **must** collide (pigeonhole).

**One picture.** Looking for a pattern is like tuning a radio: the small cases are the dial, and the pattern is the clear station.

#### 1.4 The tool: the routine

1. **Restate** the problem in your own words and write one concrete example.
2. **Brute-force small inputs** (by hand, then by code). Make the brute force obviously correct, not fast.
3. **Print a table** of answers for `n = 1, 2, 3, ...`. Look at differences, parity, remainders, powers of two, and maximum structure.
4. **Guess** a formula or rule.
5. **Stress-test** the guess against the brute force on all small inputs (Book 1, Chapter 9).
6. **Prove** it if you can, even loosely (invariant, pairing, induction, extremal argument). A proof also tells you the construction.
7. **Implement the fast version**, then stress-test it against the brute force again.

#### 1.5 Why it works

Contest and interview ad hoc problems are designed to have a short rule, because the setter must verify answers for large inputs. A short rule implies the small cases already show it. A brute force on `n ≤ 10` is enough to expose most such rules, and a stress test guards against a false pattern ("it works for 1 to 5" proves nothing, "it works for all inputs up to 12 and I can explain why" is solid).

#### 1.6 What it costs

Time spent writing a small brute force pays for itself on almost every problem where you are stuck. Typical cost: 5 to 10 minutes of code. Without it, you can lose an hour guessing.

---

### Part B: Use the tool

#### 1.7 When to use it: three questions

1. **Is there no obvious data structure or algorithm** (no graph, no sorted order, no overlapping subproblems)?
2. **Does the problem ask "is it possible", "who wins", "construct any", "minimum number of operations" with a clean answer?**
3. **Are the constraints huge (`10⁹`, `10¹⁸`)** so that only a formula can work?

**Words:** "determine whether it is possible", "construct", "any valid", "who wins", "optimal play", "minimum number of moves", "operation", "exactly `k`", `n` up to `10⁹` or more.

#### 1.8 When NOT to use it

| Situation | Why it fails | Use instead |
|---|---|---|
| The problem has a standard structure (graph, DP, sorted data) | guessing a pattern wastes time | the matching chapter |
| The small cases are too expensive to brute force | no table to read | find a smaller formulation or model it |
| You "see" a pattern in 3 data points | far too few; false patterns are common | get 10 or more, and stress-test |
| The pattern is real but not proved and the problem is "exact" | an edge case can break it | brute-force compare on all small inputs |

**Breaking input for a pattern guess:** `1, 2, 4, 8, 16, ...` suggests doubling. The number of regions of a circle cut by chords between `n` points is `1, 2, 4, 8, 16, 31`. The sixth value breaks the guess.

#### 1.9 The key design skill: the thinking tools

| Tool | Question to ask | Example |
|---|---|---|
| **Small cases** | "What is the answer for `n = 1, 2, 3, 4`?" | stone games |
| **Invariant** | "What quantity does every move leave unchanged?" | domino coloring |
| **Monovariant** | "What quantity only ever increases (or decreases)?" Then the process ends | making elements equal |
| **Parity** | "Is the count even or odd, and do moves preserve it?" | reachable positions |
| **Pigeonhole** | "More items than boxes: what must collide?" | prefix remainders |
| **Extremal** | "What happens at the largest/smallest/first/last element?" | greedy structure |
| **Working backward** | "Start from the target, undo the moves" | broken calculator |
| **Symmetry / pairing** | "Can the second player mirror the first?" | stone games |
| **Construction by cases** | "Build for small `k`, extend by a pattern" | permutation with `k` differences |
| **Count instead of simulate** | "What is each element's contribution?" | bulb switcher |

**Worked derivation: Bulb Switcher.** *`n` bulbs, all off. Round `i` toggles every `i`-th bulb. After `n` rounds, how many are on?*
1. *Small cases by brute force.* Bulb `k` is toggled once per divisor of `k`. It ends **on** if `k` has an **odd** number of divisors.
2. *Table:* bulbs on after `n = 1..10`: 1,1,1,2,2,2,2,2,3,3. It increases at `n = 1, 4, 9`.
3. *Reasoning:* divisors pair up as `d` and `k / d`, so the count is even unless `d = k / d`, i.e. `k` is a perfect square. So the answer is the number of perfect squares `≤ n`: `isqrt(n)`.

```python
import math

def bulbs_on_brute(n):
    on = 0
    for k in range(1, n + 1):
        divisors = sum(1 for d in range(1, k + 1) if k % d == 0)
        on += divisors % 2
    return on

def bulb_switch(n):
    return math.isqrt(n)

assert all(bulbs_on_brute(n) == bulb_switch(n) for n in range(1, 60))
assert bulb_switch(10 ** 18) == 10 ** 9
```

**Worked derivation: Broken Calculator (working backward).** *Start at `x`. Each step you may double the number or subtract 1. Fewest steps to reach `y`?*
1. *Forward is a branching search* (double or subtract). Backward the choices are forced.
2. *Undo the moves from `y`:* the inverse of doubling is halving (only possible if `y` is even); the inverse of subtracting 1 is adding 1.
3. *If `y > x`:* if `y` is even, halve it (one undo-step, and halving is always better than adding then halving); if odd, add 1 (we must, to make it even). *If `y <= x`:* only subtract steps remain, `x − y` of them.

```python
def broken_calc(x, y):
    steps = 0
    while y > x:
        if y % 2 == 0:
            y //= 2
        else:
            y += 1
        steps += 1
    return steps + (x - y)

assert broken_calc(2, 3) == 2        # 2 -> 4 -> 3
assert broken_calc(5, 8) == 2        # 5 -> 4 -> 8
assert broken_calc(3, 10) == 3       # 3 -> 6 -> 5 -> 10
assert broken_calc(7, 7) == 0
```

**Worked derivation: Minimum Moves to Equal Array Elements (monovariant/rephrasing).** *A move increases `n − 1` elements by 1. Fewest moves to make all equal?*
1. *Rephrase:* increasing `n − 1` elements by 1 is the same, relative to the others, as **decreasing one element by 1**.
2. *So the question becomes:* how many decrements bring everything down to the minimum? Each element needs `a[i] − min` decrements.

```python
def min_moves(nums):
    return sum(nums) - len(nums) * min(nums)

assert min_moves([1, 2, 3]) == 3
assert min_moves([1, 1, 1]) == 0
```

**Worked derivation: Construct an array with exactly `k` distinct adjacent differences.** *Build a permutation of `1..n` where the adjacent absolute differences have exactly `k` distinct values (`1 <= k < n`).*
1. *Small case:* `1, 2, ..., n` has one distinct difference (all 1).
2. *Zig-zag `1, n, 2, n−1, ...` has differences `n−1, n−2, n−3, ...`: all distinct.* So alternating low/high creates new differences one at a time.
3. *Plan:* start with the increasing run `1, 2, ..., n−k−1` (difference 1), then zig-zag the remaining `k + 1` numbers, which adds `k − 1` new differences (`k` in total counting the 1).

```python
def construct_array(n, k):
    result = list(range(1, n - k))                 # increasing run: difference 1
    low, high = n - k, n
    for i in range(k + 1):                         # zig-zag over the last k + 1 numbers
        if i % 2 == 0:
            result.append(low)
            low += 1
        else:
            result.append(high)
            high -= 1
    return result

def distinct_differences(a):
    return len({abs(a[i] - a[i - 1]) for i in range(1, len(a))})

assert construct_array(3, 1) == [1, 2, 3]
assert construct_array(5, 3) == [1, 2, 5, 3, 4]
assert all(sorted(construct_array(n, k)) == list(range(1, n + 1)) and distinct_differences(construct_array(n, k)) == k
           for n in range(2, 10) for k in range(1, n))
```

The last assert is the stress test: all `(n, k)` up to 9.

**Worked derivation: Nim (the XOR rule).** *Several piles; each move removes any positive number of stones from one pile; the player who cannot move loses.*
1. *Brute force the tiny cases* and look at which positions lose: `(0,0,0)`, `(1,1,0)`, `(1,2,3)`, `(2,2,0)`.
2. *Guess:* the losing positions are exactly those whose XOR is 0.
3. *Why:* from XOR 0, any move changes one pile, so the XOR becomes non-zero. From non-zero XOR `x`, there is always a pile whose reduction by the right amount makes the XOR 0 (pick a pile that has the top bit of `x` set). The terminal position (all zeros) has XOR 0.

```python
from functools import cache
from itertools import product

@cache
def nim_wins(piles):
    """piles: sorted tuple. True if the player to move wins."""
    for i, p in enumerate(piles):
        for take in range(1, p + 1):
            rest = tuple(sorted(piles[:i] + (p - take,) + piles[i + 1:]))
            if not nim_wins(rest):
                return True
    return False

assert all(nim_wins(tuple(sorted(t))) == ((t[0] ^ t[1] ^ t[2]) != 0)
           for t in product(range(4), repeat=3))
```

XOR (Book 6, Chapter 6) is the invariant that separates losing positions from winning ones.

#### 1.10 The families

| Family | Core tool | Examples |
|---|---|---|
| **Games** | small cases, pairing, XOR | Nim Game, Stone Game, Divisor Game, Can I Win |
| **Reachability / possibility** | invariants, parity, coloring | domino tilings, Water and Jug, sliding puzzle solvability |
| **Existence by counting** | pigeonhole | subarray sum divisible by `k`, duplicates |
| **Construction** | cases + pattern | Beautiful Array, array with `k` differences, de Bruijn |
| **Minimum operations** | rephrase, monovariant, extremes | equal array elements, bulb switcher |
| **Backward reasoning** | undo moves, forced choices | Broken Calculator, reach a number |
| **Closed forms** | brute force + table + formula | counting grid paths, squares, sums |

#### 1.11 Reductions

**"Who wins" → positions are winning or losing:** a position is winning if **some** move reaches a losing position; losing if **all** moves reach winning ones. Memoize over the state (DP). For a pile game, `n` states.

**"Can I reach X" → find an invariant.** If a candidate quantity differs between start and target, the answer is no. If it matches, search for a construction.

**"Minimum number of operations" → lower bound plus construction.** Show you cannot do better (an invariant bounds each move's progress), then show how to achieve it.

**"Exactly `k`" → build for `k = 1`, then add structure.**

---

### Part C: Practice

#### 1.12 Worked problems with the thinking written out

**Problem 1: Nim Game variant, last stone loses.** *Misère: whoever takes the last stone **loses**, moves 1 to 3.* The brute force changes only the base case: `n = 1` is now losing for the mover (they must take the last stone).

```python
@cache
def misere_wins(n):
    if n == 1:
        return False                             # forced to take the last stone
    return any(not misere_wins(n - t) for t in (1, 2, 3) if 0 < n - t)

assert [n for n in range(2, 14) if not misere_wins(n)] == [5, 9, 13]
assert all(misere_wins(n) == (n % 4 != 1) for n in range(2, 100))
```

The losing positions shift by one: `n % 4 == 1`. A small change to the rules changes the pattern, which is why you re-run the table instead of reusing the old rule.

**Problem 2: Can you reach `(x, y)` in exactly `k` unit moves (up, down, left, right)?**
1. *Lower bound:* you need at least `|x| + |y|` moves.
2. *Parity invariant:* each move changes `x + y` by ±1, so `x + y` changes parity every move. After `k` moves the parity of `x + y` equals the parity of `k`.
3. *Sufficiency:* extra moves can be wasted in pairs (step out and back).

```python
def reachable_in_exactly(x, y, k):
    d = abs(x) + abs(y)
    return d <= k and (k - d) % 2 == 0

assert reachable_in_exactly(1, 0, 1) is True
assert reachable_in_exactly(1, 0, 2) is False   # parity
assert reachable_in_exactly(1, 0, 3) is True
assert reachable_in_exactly(2, 2, 3) is False   # too few moves
```

**Problem 3: Can a number of the form `a·x + b·y` reach `target` (Water and Jug)?** *Jugs of `a` and `b` liters; can you measure exactly `t` liters in total?* Every pour changes the total by a multiple of `gcd(a, b)`, so `t` must be a multiple of `gcd(a, b)` (invariant), and `t <= a + b` (capacity). These two conditions are also sufficient (Bézout).

```python
def can_measure(a, b, t):
    return t <= a + b and t % math.gcd(a, b) == 0

assert can_measure(3, 5, 4) is True
assert can_measure(2, 6, 5) is False
assert can_measure(1, 2, 3) is True
```

#### 1.13 Variations to try

| Variation | What changes |
|---|---|
| Stone game with moves from a set `S` | rerun the brute force table; the period is not always `max + 1` |
| Nim where you take from at most two piles | brute-force the table again |
| Domino tiling of an `m × n` board with some squares removed | the color-count invariant is necessary, not always sufficient (use matching, Book 5) |
| Reach `y` from `x` with `+1`, `−1`, `×2` | BFS works for small values; backward reasoning for large |
| Minimum moves to equal array when each move changes one element by 1 | median, not minimum |

#### 1.14 Common mistakes

| Mistake | Failing input | Fix |
|---|---|---|
| Trusting a pattern from 3 values | the circle regions: 1, 2, 4, 8, 16, 31 | 10+ values and a stress test |
| A brute force that is itself wrong | wrong base case in the game | check it on cases you computed by hand |
| Using the "who wins" rule for a different move set | moves `{1, 3, 4}` | rerun the table |
| Forgetting the parity condition | `reachable_in_exactly(1, 0, 2)` | check `(k − d) % 2` |
| Forward search with a huge state space | `y = 10⁹` | go backward from the target |
| Not checking the lower bound | `reachable(2, 2, 3)` | `d <= k` |
| Constructing but never verifying | `construct_array` for edge `k` | write the verifier and test all small cases |

#### 1.15 Drills

**Predict.** `wins(n)` for `n = 7, 8, 9`. *(`True, False, True`.)*

**Predict.** `broken_calc(3, 10)` by undoing from 10. *(`10 → 5 → 6 → 3`: three steps; matches the assert.)*

**Spot the bug.**

```python
def broken_calc_bad(x, y):
    steps = 0
    while y > x:
        if y % 2:
            y -= 1
        else:
            y //= 2
        steps += 1
    return steps + (x - y)
```

*(For odd `y` it subtracts instead of adding. `broken_calc_bad(2, 3)`: `3 → 2` one step, returns 1, but the true answer is 2. Subtracting 1 from `y` is the inverse of **adding** 1, which no move does; the inverse of "subtract 1" is "add 1".)*

**Rearrange (Parsons).** Order the lines of the pigeonhole function body: `first_seen = {0: 0}`, `total = 0`, `total = (total + v) % n`, `return first_seen[total], j`, `if total in first_seen:`, `first_seen[total] = j`, `for j, v in enumerate(a, 1):`. *(`first_seen = ...`, `total = 0`, `for ...`, `total = ...`, `if ...:`, `return ...` (inside the if), `first_seen[total] = j`.)*

#### 1.16 Exercises (with answers)

1. **Divisor Game.** Alice and Bob alternately choose `x` with `0 < x < n`, `n % x == 0`, replacing `n` with `n − x`; the player who cannot move loses. Who wins? *(Brute force: Alice wins iff `n` is even. Reason: odd `n` has only odd divisors, so the move leaves an even number; even `n` can subtract 1 to leave an odd one.)*
2. **Find a duplicate** among `n + 1` numbers in `1..n`. *(Pigeonhole guarantees one; find it with Floyd's cycle detection, Book 3.)*
3. **Rotate string to match.** *(Doubling `s` contains every rotation: `t in s + s`.)*
4. **Maximum number you can make by swapping digits** (swap once). *(Greedy with last occurrence; Chapter 4 of Book 6.)*
5. **Can you partition `1..n` into two sets of equal sum?** *(Total `n(n+1)/2` must be even, i.e. `n % 4` is `0` or `3`; both are constructible.)*
6. **Number of trailing zeros of `n!`.** *(Brute force the table for `n = 1..30`, see jumps at multiples of 5, then 25.)*

#### 1.17 Interview Q&A

- **Q: You see no pattern. What do you do?** Brute-force small cases, print a table, look for a rule, stress-test it.
- **Q: How do you prove something cannot be done?** Find an invariant that the moves preserve and the target violates.
- **Q: How do you determine the winner of a two-player game?** Define winning/losing positions recursively, memoize, and look at the pattern.
- **Q: When do you work backward?** When the forward moves branch but the inverse moves are forced.
- **Q: What is pigeonhole used for in coding problems?** To prove a solution exists (so a search always succeeds), as with prefix sums mod `n`.
- **Q: How do you avoid believing a false pattern?** Check it on all small inputs against a brute force.

#### 1.18 The basic-to-advanced ladder

| Level | Problem | Idea | Key question |
|---|---|---|---|
| 1 | Nim Game | multiples of 4 | "What do small cases show?" |
| 2 | Bulb Switcher | divisor pairs | "Which numbers have an odd divisor count?" |
| 3 | Divisor Game | parity | "What does a move do to parity?" |
| 4 | Minimum Moves to Equal Elements | rephrase | "Is `+1` on others the same as `−1` on one?" |
| 5 | Broken Calculator | backward | "Are the inverse moves forced?" |
| 6 | Subarray Sum Divisible by `k` | pigeonhole | "How many remainders are there?" |
| 7 | Water and Jug | gcd invariant | "What is every move a multiple of?" |
| 8 | Array with `k` distinct differences | zig-zag construction | "Which pattern adds one difference at a time?" |
| 9 | Beautiful Array | divide and conquer parity | "Can odd and even halves never conflict?" |
| 10 | Nim with several piles | XOR | "What is the invariant on the whole position?" |

#### 1.19 Pattern card and problem list

| Part | Content |
|---|---|
| **Signal** | no standard structure; "is it possible", "who wins", "construct any", huge `n` |
| **Idea** | brute force small, find the rule, prove or stress-test |
| **Template** | `brute(n)` for `n ≤ 12` → table → guess → `assert fast(n) == brute(n)` |
| **Invariant** | a quantity unchanged by every move |
| **Traps** | patterns from few data points; wrong brute force; missing the parity or lower bound |

| Problem | Difficulty | Hint 1 | Hint 2 |
|---|---|---|---|
| Nim Game | easy | table `n = 1..12` | `n % 4` |
| Bulb Switcher | medium | divisors pair up | perfect squares |
| Broken Calculator | medium | go backward | odd: add 1 |
| Water and Jug | medium | `gcd` invariant | `t <= a + b` |
| Construct Array with `k` Differences | medium | zig-zag | verify all small |
| Beautiful Array | medium | odds and evens | recursion |
| Stone Game (even piles) | medium | first player always wins | strategy stealing |
| Can I Win | medium | bitmask memo | state = used numbers |

#### 1.20 Recall quiz (close the book)

1. State the seven-step routine for an unfamiliar problem.
2. What is an invariant? Give two examples.
3. Why can the second player win when `n % 4 == 0` in the 1-2-3 stone game?
4. How does pigeonhole prove a subarray sum divisible by `n` exists?
5. Why is "go backward" often better than forward search?
6. Why are 3 data points not enough to trust a pattern?

#### 1.21 Recap

- **Routine:** small cases, brute force, table, guess, stress-test, prove, implement.
- **Tools:** invariant, monovariant, parity, pigeonhole, extremal, backward, pairing, construction.
- **Games:** winning = some move reaches a losing position; Nim is XOR.
- **Never trust a pattern** you have not tested against a brute force.

---

## Chapter 2: Number theory and combinatorics for contests

**How to read this chapter.** Book 6, Chapter 7 gave the everyday math: gcd, sieve, fast power, `C(n, r) mod p`. Contests go further, because they ask about numbers up to `10¹⁸` and counts modulo a prime. This chapter adds the next layer: **extended Euclid** (inverses for any modulus), the **smallest-prime-factor sieve** (fast factorization), **Euler's totient**, a fast **primality test** for huge numbers, the **Chinese remainder theorem**, and the counting tools **stars and bars, inclusion–exclusion and derangements**. **Part A** builds each from a small example. **Part B** tells you which to reach for. **Part C** is practice.

---

### Part A: Understand the tool

#### 2.1 What problem does this solve?

- Divide modulo a number that is **not** prime.
- Factorize a million numbers quickly.
- Count how many numbers up to `N` are coprime with `n`.
- Decide whether a 18-digit number is prime.
- Find a number with remainder 2 mod 3 **and** remainder 3 mod 5.
- Count ways to distribute identical items, or arrangements where nobody is in their original place.

The brute force tries all candidates or enumerates all arrangements. Each tool replaces it with a formula and a short loop.

In one sentence: *a handful of classic theorems turn "huge" arithmetic and counting questions into `O(log n)` or `O(√n)` computations.*

#### 2.2 Try it first

Fifteen minutes, with a pencil.

> **Warm-up A.** Find integers `x` and `y` with `240x + 46y = gcd(240, 46)`. Do it by running Euclid's algorithm and then **back-substituting**: write each remainder as a combination of the two inputs.
>
> **Warm-up B.** Count the integers from 1 to 12 that are coprime to 12 (share no factor but 1). List them. Then compute `12 × (1 − 1/2) × (1 − 1/3)`. What do you notice?
>
> **Warm-up C.** Distribute 5 identical candies among 3 children (a child may get none). Count the ways by listing by the first child's amount. Then compute `C(5 + 3 − 1, 3 − 1)`.

#### 2.3 Building the idea from nothing

##### Step 1: Extended Euclid (Warm-up A)

Euclid on `(240, 46)`:

```
240 = 5·46 + 10      →  10 = 240 − 5·46
 46 = 4·10 + 6       →   6 = 46 − 4·10 = 46 − 4(240 − 5·46) = −4·240 + 21·46
 10 = 1·6 + 4        →   4 = 10 − 6   = (240 − 5·46) − (−4·240 + 21·46) = 5·240 − 26·46
  6 = 1·4 + 2        →   2 = 6 − 4    = (−4·240 + 21·46) − (5·240 − 26·46) = −9·240 + 47·46
  4 = 2·2 + 0        gcd = 2
```

So `240·(−9) + 46·47 = 2`. In code, the recursion returns `(g, x, y)` with `a·x + b·y = g`. If `gcd(b, a % b)` is `(g, x', y')` with `b·x' + (a % b)·y' = g`, then since `a % b = a − (a // b)·b`, we get `a·y' + b·(x' − (a // b)·y') = g`.

```python
def ext_gcd(a, b):
    if b == 0:
        return a, 1, 0
    g, x, y = ext_gcd(b, a % b)
    return g, y, x - (a // b) * y

g, x, y = ext_gcd(240, 46)
assert g == 2 and 240 * x + 46 * y == 2

def mod_inverse(a, m):
    g, x, _ = ext_gcd(a % m, m)
    if g != 1:
        raise ValueError("no inverse: gcd(a, m) != 1")
    return x % m

assert mod_inverse(3, 11) == 4                    # 3 * 4 = 12 = 1 (mod 11)
assert mod_inverse(10, 17) == 12                  # 120 = 7 * 17 + 1
assert (7 * mod_inverse(7, 26)) % 26 == 1         # composite modulus works
```

(`pow(a, -1, m)` does this for you in Python 3.8+. Know the mechanism because Bézout's identity `ax + by = g` also solves linear Diophantine equations and the Chinese remainder theorem.)

**◆ Cover this. When does `a` have an inverse mod `m`?** Exactly when `gcd(a, m) = 1`. Then Bézout gives `a·x + m·y = 1`, so `a·x ≡ 1 (mod m)`.

##### Step 2: Euler's totient (Warm-up B)

Numbers 1..12 coprime to 12: `1, 5, 7, 11`: four. And `12 × (1/2) × (2/3) = 4`. In general, for `n = p₁^a₁ ··· p_k^a_k`:

```
φ(n) = n · (1 − 1/p₁) · (1 − 1/p₂) ··· (1 − 1/p_k)
```

Each prime `p` removes the fraction `1/p` of the numbers (the multiples of `p`).

```python
def phi(n):
    result, d = n, 2
    while d * d <= n:
        if n % d == 0:
            while n % d == 0:
                n //= d
            result -= result // d                  # multiply by (1 - 1/d), exactly
        d += 1
    if n > 1:
        result -= result // n
    return result

assert phi(1) == 1
assert phi(12) == 4
assert phi(36) == 12
assert phi(97) == 96
```

Euler's theorem: if `gcd(a, n) = 1` then `a^φ(n) ≡ 1 (mod n)`. For prime `p`, `φ(p) = p − 1`, which is Fermat's little theorem.

##### Step 3: Stars and bars (Warm-up C)

Five candies as stars, two bars to separate three children: `★★|★|★★` means (2, 1, 2). An arrangement is a choice of **where the 2 bars go among 7 symbols**: `C(7, 2) = 21`. In general, the number of non-negative integer solutions of `x₁ + ... + x_k = n` is `C(n + k − 1, k − 1)`.

```python
import math
from itertools import product

def stars_and_bars(n, k):
    return math.comb(n + k - 1, k - 1)

assert stars_and_bars(5, 3) == 21
brute = sum(1 for t in product(range(6), repeat=3) if sum(t) == 5)
assert brute == 21
```

If each child must get **at least one**, give each one first: `C(n − 1, k − 1)`.

> **The idea in plain words.** Extended Euclid keeps the coefficients so you can invert numbers mod anything. `φ(n)` counts numbers coprime to `n`. Stars and bars counts splits by choosing the divider positions.

**One picture.** Stars and bars is a row of beads with dividers slid in between: each placement of dividers is one way to share.

#### 2.4 The tool: the recipe

1. **Check the modulus.** Prime → Fermat inverse. Composite (but coprime) → extended Euclid. Not coprime → rethink; no inverse exists.
2. **Many numbers to factor** → smallest-prime-factor (SPF) sieve.
3. **A single huge number** → Miller–Rabin for primality; Pollard's rho for factoring (beyond this book).
4. **Several congruences** → combine them one at a time with CRT.
5. **Counting with restrictions** → inclusion–exclusion over the restrictions (use a bitmask over subsets if there are at most about 20).
6. **Verify with a brute force** on small inputs before trusting a formula.

#### 2.5 Why it is correct

**Extended Euclid:** the recursion above preserves the identity `a·x + b·y = g` by substitution. The base case `(g, 1, 0)` satisfies `g·1 + 0·0 = g`.

**Totient:** among `1..n`, the multiples of `p` are `n/p` numbers. Inclusion–exclusion over the primes gives `n · ∏(1 − 1/p)`. Each division is exact.

**Stars and bars:** a bijection between solutions and the placements of `k − 1` dividers among `n + k − 1` positions.

#### 2.6 What it costs

| Tool | Time | Space |
|---|---|---|
| `ext_gcd` | `O(log m)` | `O(log m)` (recursion) |
| `phi(n)` by trial division | `O(√n)` | `O(1)` |
| `phi` for all `n ≤ N` (sieve) | `O(N log log N)` | `O(N)` |
| SPF sieve to `N` | `O(N log log N)` | `O(N)` |
| Factorize with SPF | `O(log x)` | `O(1)` |
| Miller–Rabin (12 bases) | `O(12 log³ n)` bit-ops | `O(1)` |
| CRT for two congruences | `O(log m)` | `O(1)` |
| Divisor-count sieve to `N` | `O(N log N)` | `O(N)` |

---

### Part B: Use the tool

#### 2.7 When to use it: three questions

1. **Does the answer involve divisibility structure** (coprime, divisors, remainders from several moduli)?
2. **Are there many queries on numbers up to about `10⁶ – 10⁷`,** so preprocessing pays?
3. **Is the count the size of a structured set** (distributions, arrangements with restrictions, subsets with a forbidden property)?

**Words:** "coprime", "gcd of all pairs", "number of divisors", "φ", "modulo `m`" with non-prime `m`, "remainder `r₁` mod `m₁` and `r₂` mod `m₂`", "primes up to `10⁷`", "is `n` prime" with `n ≤ 10¹⁸`, "distribute", "nobody in their place", "at least one of the conditions fails".

#### 2.8 When NOT to use it

| Situation | Why it fails | Use instead |
|---|---|---|
| `a` and `m` share a factor and you need `a⁻¹` | no inverse exists | cancel the common factor first, or avoid division |
| Only one small number to test | a sieve wastes memory | trial division to `√n` |
| `n ≤ 10⁹` and many queries on **different** numbers | the SPF sieve to `10⁹` does not fit | trial division per query, or a segmented approach |
| The count has dependencies between choices (not independent) | stars and bars assumes identical items, free choice | DP |
| `n > 10¹⁸` for factorization | trial division and Miller–Rabin do not factor it | Pollard's rho |

**Breaking input for the Fermat inverse:** `pow(6, 10**9 + 5, 10**9 + 6)`, since `10⁹ + 6` is not prime. The result is not the inverse. Use extended Euclid.

#### 2.9 The key design skill: mapping the problem

| Symptom | Tool |
|---|---|
| "answer mod `m`" and `m` is composite, with a division | `mod_inverse` via extended Euclid |
| Factor thousands of numbers `≤ 10⁷` | SPF sieve |
| "How many `x ≤ N` are coprime to `n`?" | inclusion–exclusion over the primes of `n` |
| "Is `n` prime", `n ≤ 10¹⁸` | Miller–Rabin |
| Simultaneous remainders | CRT |
| "Number of ways to split `n` identical items into `k` groups" | stars and bars |
| "Permutations with no fixed point" | derangements `D(n) = (n−1)(D(n−1) + D(n−2))` |
| "How many divisors / sum of divisors for all numbers up to `N`" | divisor sieve |
| "At least one of several conditions" | complement + inclusion–exclusion |

**Worked derivation: the SPF sieve (factorize fast).**
1. *Trial division per number is `O(√x)`.* For `10⁶` queries that is `10⁹`.
2. *Store for each `x` its smallest prime factor `spf[x]`.* Then `x → x / spf[x]` repeatedly gives the factorization in `O(log x)`.
3. *Build it like a sieve:* for each prime `i`, for multiples `j = i², i² + i, ...`, set `spf[j] = i` if not yet set (so the smallest prime wins, since primes are processed in increasing order).

```python
def spf_sieve(n):
    spf = list(range(n + 1))
    for i in range(2, math.isqrt(n) + 1):
        if spf[i] == i:                            # i is prime
            for j in range(i * i, n + 1, i):
                if spf[j] == j:
                    spf[j] = i
    return spf

def factor_with_spf(x, spf):
    factors = {}
    while x > 1:
        p = spf[x]
        factors[p] = factors.get(p, 0) + 1
        x //= p
    return factors

spf = spf_sieve(100)
assert factor_with_spf(84, spf) == {2: 2, 3: 1, 7: 1}
assert factor_with_spf(97, spf) == {97: 1}
assert factor_with_spf(64, spf) == {2: 6}
```

**Worked derivation: coprime count by inclusion–exclusion.** *How many integers in `1..N` are coprime to `n`?*
1. *Not coprime means divisible by at least one prime factor of `n`.* Count the complement.
2. *Let the distinct primes of `n` be `p₁..p_k`.* Count of numbers divisible by all primes in a subset `S` is `N // ∏S`.
3. *Inclusion–exclusion:* `Σ_S (−1)^|S| · (N // ∏S)` over all subsets, including the empty set (product 1, contributes `N`).
4. *Enumerate subsets by bitmask* (Book 6, Chapter 6). `n ≤ 10¹⁸` has at most 15 distinct primes, so at most `2¹⁵` subsets.

```python
def prime_factors(n):
    primes, d = [], 2
    while d * d <= n:
        if n % d == 0:
            primes.append(d)
            while n % d == 0:
                n //= d
        d += 1
    if n > 1:
        primes.append(n)
    return primes

def count_coprime_up_to(limit, n):
    primes = prime_factors(n)
    total = 0
    for mask in range(1 << len(primes)):
        product_, bits = 1, 0
        for i, p in enumerate(primes):
            if (mask >> i) & 1:
                product_ *= p
                bits += 1
        total += (-1) ** bits * (limit // product_)
    return total

assert count_coprime_up_to(10, 6) == 3             # 1, 5, 7
assert count_coprime_up_to(12, 12) == 4            # phi(12)
assert count_coprime_up_to(100, 1) == 100          # no primes: everything is coprime to 1
```

**Worked derivation: a deterministic Miller–Rabin test.**
1. *Idea (Fermat):* for prime `n` and `a` not divisible by `n`, `a^(n−1) ≡ 1 (mod n)`. Composites usually fail, but some (Carmichael numbers like 561) pass for all `a`.
2. *Strengthen:* write `n − 1 = d · 2^s` with `d` odd. For a prime `n`, the sequence `a^d, a^(2d), ..., a^(2^s d)` either starts at 1 or contains `−1` (because the only square roots of 1 mod a prime are `±1`). A composite fails this for most `a`.
3. *Deterministic:* the first twelve primes as bases are enough for every `n < 3.3 · 10²⁴`, which covers 64-bit integers.

```python
def is_prime(n):
    if n < 2:
        return False
    small = (2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37)
    for p in small:
        if n % p == 0:
            return n == p
    d, s = n - 1, 0
    while d % 2 == 0:
        d //= 2
        s += 1
    for a in small:
        x = pow(a, d, n)
        if x == 1 or x == n - 1:
            continue
        for _ in range(s - 1):
            x = x * x % n
            if x == n - 1:
                break
        else:
            return False                           # a is a witness that n is composite
    return True

assert is_prime(2) and is_prime(97) and is_prime(10 ** 9 + 7)
assert not is_prime(1) and not is_prime(561) and not is_prime(3215031751)
assert is_prime(2 ** 61 - 1)                       # a Mersenne prime
```

The `for ... else` runs `else` only if the loop did not `break` (Book 1).

**Worked derivation: Chinese Remainder Theorem for two congruences.** *Find `x ≡ r₁ (mod m₁)` and `x ≡ r₂ (mod m₂)`.*
1. *Write `x = r₁ + m₁·t`.* Then `m₁·t ≡ r₂ − r₁ (mod m₂)`.
2. *Let `g = gcd(m₁, m₂)`.* A solution exists only if `g` divides `r₂ − r₁`. Divide everything by `g`: `(m₁/g)·t ≡ (r₂−r₁)/g (mod m₂/g)`.
3. *`m₁/g` and `m₂/g` are coprime,* so `t = ((r₂−r₁)/g) · inverse(m₁/g) mod (m₂/g)`. Extended Euclid on `(m₁, m₂)` returns `p` with `m₁·p ≡ g (mod m₂)`, so `p` is that inverse.
4. *The solution is unique modulo `lcm(m₁, m₂)`.*

```python
def crt(r1, m1, r2, m2):
    g, p, _ = ext_gcd(m1, m2)
    if (r2 - r1) % g != 0:
        return None                                # no solution
    lcm = m1 // g * m2
    t = ((r2 - r1) // g * p) % (m2 // g)
    return (r1 + m1 * t) % lcm, lcm

assert crt(2, 3, 3, 5) == (8, 15)                  # x = 2 mod 3 and 3 mod 5
assert crt(1, 4, 3, 6) == (9, 12)                  # not coprime but consistent
assert crt(1, 2, 0, 2) is None                     # odd and even at once
```

To combine more than two congruences, fold: replace the first two by `(x, lcm)` and continue.

**Worked derivation: derangements.** *Permutations of `n` items where no item stays in its place.*
1. *Where does item 1 go?* To any of the other `n − 1` positions, say position `j`.
2. *Where does item `j` go?* Either to position 1 (a swap: the other `n − 2` items form a derangement, `D(n−2)`), or somewhere else (then item `j` behaves like a "new item 1" whose forbidden spot is 1: `D(n−1)` ways).
3. So `D(n) = (n − 1)(D(n − 1) + D(n − 2))` with `D(0) = 1`, `D(1) = 0`.

```python
from itertools import permutations

def derangements(n):
    if n == 0:
        return 1
    a, b = 1, 0                                    # D(0), D(1)
    for i in range(2, n + 1):
        a, b = b, (i - 1) * (a + b)
    return b

assert [derangements(n) for n in range(7)] == [1, 0, 1, 2, 9, 44, 265]
assert all(derangements(n) == sum(1 for p in permutations(range(n)) if all(p[i] != i for i in range(n)))
           for n in range(1, 7))
```

**Worked derivation: Euler's totient for every number up to `N`.**

```python
def phi_sieve(n):
    phi = list(range(n + 1))
    for i in range(2, n + 1):
        if phi[i] == i:                            # untouched so far: i is prime
            for j in range(i, n + 1, i):
                phi[j] -= phi[j] // i              # multiply by (1 - 1/i)
    return phi

table = phi_sieve(12)
assert table[10] == 4 and table[12] == 4
assert sum(table[1:11]) == 32
```

#### 2.10 The families

| Family | Core tool | Examples |
|---|---|---|
| **Inverses and Diophantine** | extended Euclid | modular division, `ax + by = c`, Water and Jug |
| **Factorization** | trial division, SPF | number of divisors, sum of divisors, square-free |
| **Totient** | `φ(n)` | counting coprime pairs, cyclic structures |
| **Primality** | sieve, Miller–Rabin | prime tests of huge numbers |
| **Congruences** | CRT | "every `a` days and every `b` days", calendar alignment |
| **Counting distributions** | stars and bars | coins/children, integer partitions into positive parts |
| **Counting with exclusions** | inclusion–exclusion, derangements | coprime counts, "no one in their place", surjections |
| **Lattice and path counts** | `comb`, reflection | grid paths with restrictions, Catalan |

#### 2.11 Reductions

**"gcd of all pairs"** → count each gcd value `g` by counting multiples: for `g` from large to small, `count_g = C(multiples of g, 2) − Σ count_{kg}`.

**"Sum of divisors / number of divisors from the factorization":** `∏ (e + 1)` and `∏ (p^(e+1) − 1) / (p − 1)`.

**"Last digit(s) of a large power"** → `pow(a, e, 10**k)`.

**"Remainders with several coprime moduli"** → CRT.

**"Indistinguishable items into bins with minimums"** → subtract the minimums first, then stars and bars.

---

### Part C: Practice

#### 2.12 Worked problems with the thinking written out

**Problem 1: Count divisors for every number up to `N`.** *Output `d(k)` for `k = 1..N`.*
1. *Brute force:* trial division per number: `O(N√N)`.
2. *Flip the loops:* each `d` contributes to every multiple of `d`. Sum over `d` of `N/d` is `O(N log N)`.

```python
def divisor_counts(n):
    count = [0] * (n + 1)
    for d in range(1, n + 1):
        for multiple in range(d, n + 1, d):
            count[multiple] += 1
    return count

c = divisor_counts(12)
assert c[12] == 6                                  # 1, 2, 3, 4, 6, 12
assert c[7] == 2 and c[1] == 1
assert sum(c[1:]) == sum(12 // d for d in range(1, 13))
```

This "iterate over the divisor, not the number" trick appears all over contests.

**Problem 2: Number of ways to pay `n` with `k` coins of any positive value (compositions).** *Positive integers `x₁..x_k` with sum `n`.* Give each at least 1 (use up `k`), then stars and bars on `n − k` remaining: `C(n − 1, k − 1)`.

```python
def compositions(n, k):
    return math.comb(n - 1, k - 1) if n >= k else 0

assert compositions(5, 3) == 6                     # 1+1+3 (3 ways) and 1+2+2 (3 ways)
assert compositions(3, 5) == 0
assert compositions(4, 1) == 1
```

**Problem 3: Meeting dates.** *Alice visits every 4 days starting at day 1; Bob every 6 days starting at day 3. When is the first day both visit?* `x ≡ 1 (mod 4)`, `x ≡ 3 (mod 6)`: CRT. The result `(9, 12)` means day 9, then every 12 days. (Problem 3 reuses `crt`.)

```python
first_day, period = crt(1, 4, 3, 6)
assert (first_day, period) == (9, 12)
assert all(d % 4 == 1 and d % 6 == 3 for d in (first_day, first_day + period))
```

**Problem 4: Modular division with a composite modulus.** *Compute `(a / b) mod m` for `m = 26`, `a = 5`, `b = 7`.*

```python
def mod_div(a, b, m):
    return a * mod_inverse(b, m) % m

assert mod_div(5, 7, 26) == 5 * mod_inverse(7, 26) % 26
assert (mod_div(5, 7, 26) * 7) % 26 == 5           # multiplying back gives a
```

#### 2.13 Variations to try

| Variation | What changes |
|---|---|
| Count of numbers in `[L, R]` coprime to `n` | `f(R) − f(L − 1)` |
| `x ≡ r₁ (mod m₁)`, `x ≡ r₂`, `x ≡ r₃` | fold CRT twice |
| Sum of `gcd(i, n)` for `i = 1..n` | group by divisors using `φ` |
| Derangements mod `p` for large `n` | the same recurrence with `% p` |
| Stars and bars with an upper bound per child | inclusion–exclusion over the violated bounds |

#### 2.14 Common mistakes

| Mistake | Failing input | Fix |
|---|---|---|
| Fermat inverse with a composite modulus | `m = 10⁹ + 6` | `ext_gcd` |
| Forgetting `a % m` before `ext_gcd` | `a` negative or `≥ m` | reduce first |
| `x % m` negative in languages other than Python | `-3 % 5` | Python is safe; elsewhere add `m` |
| SPF sieve assigning without the `if spf[j] == j` guard | `spf[12]` becomes 3, not 2 | assign only if unset |
| Using `phi(n)` formula with floats | `n * (1 - 1/p)` | `result -= result // p` |
| CRT ignoring the `g ∤ (r₂ − r₁)` case | `crt(1, 2, 0, 2)` | return `None` |
| Using `C(n, k)` for distributions with a minimum of 1 each | `n = 5`, `k = 3` | `C(n − 1, k − 1)` |
| Miller–Rabin with too few bases | `3215031751` with bases 2, 3, 5, 7 | the 12 listed primes |

#### 2.15 Drills

**Predict.** `ext_gcd(5, 3)`. *(`(1, -1, 2)`: `5·(−1) + 3·2 = 1`.)*

**Predict.** `[phi(n) for n in range(1, 11)]`. *(`[1, 1, 2, 2, 4, 2, 6, 4, 6, 4]`.)*

**Spot the bug.**

```python
def mod_inverse_bad(a, m):
    return pow(a, m - 2, m)
```

*(Correct only when `m` is prime. For `m = 26`, `a = 7`: `pow(7, 24, 26) = 1`? Compute: the result is 1, but `7 × 1 = 7 ≢ 1`. The function must use extended Euclid or check primality.)*

**Rearrange (Parsons).** Order the lines of `ext_gcd`: `return g, y, x - (a // b) * y`, `g, x, y = ext_gcd(b, a % b)`, `if b == 0:`, `return a, 1, 0`. *(`if b == 0:`, `return a, 1, 0`, `g, x, y = ...`, `return g, y, ...`.)*

#### 2.16 Exercises (with answers)

1. **Number of trailing zeros of `n!`** (revisited). *(Sum of `n // 5ᵏ`.)*
2. **How many pairs `(a, b)`, `1 ≤ a, b ≤ N`, are coprime?** *(`2·Σφ(k) − 1` for `k = 1..N`.)*
3. **Sum of divisors of `n`.** *(`∏ (p^(e+1) − 1) / (p − 1)` from the factorization.)*
4. **Last two digits of `7^(10¹⁸)`.** *(`pow(7, 10**18, 100)`.)*
5. **Number of ways to place `n` indistinguishable balls into `k` boxes, each box at most 2.** *(Inclusion–exclusion or a small DP.)*
6. **Hat check:** probability that nobody gets their own hat for `n = 10`. *(`D(10)/10! ≈ 0.3679`, near `1/e`.)*

#### 2.17 Interview Q&A

- **Q: How do you find a modular inverse for a composite modulus?** Extended Euclid; it exists iff the gcd is 1.
- **Q: How do you factor many numbers quickly?** Sieve the smallest prime factor, then divide repeatedly.
- **Q: What does `φ(n)` count and how do you compute it?** Numbers `≤ n` coprime to `n`; `n ∏ (1 − 1/p)` over its prime factors.
- **Q: How do you test primality of a 64-bit number?** Deterministic Miller–Rabin with the first 12 primes as bases.
- **Q: Combine two congruences.** Extended Euclid gives the multiplier; the result is unique modulo the lcm and exists iff the gcd divides the difference of remainders.
- **Q: Ways to split `n` identical items among `k` people?** `C(n + k − 1, k − 1)`.

#### 2.18 The basic-to-advanced ladder

| Level | Problem | Idea | Key question |
|---|---|---|---|
| 1 | Greatest common divisor | Euclid | "Replace by (b, a % b)?" |
| 2 | Count Primes | sieve | "Cross out from `p²`?" |
| 3 | Prime factorization | trial division to `√n` | "What remains is prime?" |
| 4 | Number of divisors for all `n ≤ N` | iterate over divisors | "Flip the loops?" |
| 5 | Modular inverse (composite) | extended Euclid | "Is the gcd 1?" |
| 6 | Coprime count in `[1, N]` | inclusion–exclusion by bitmask | "Subsets of the primes?" |
| 7 | Distribute candies (stars and bars) | `C(n + k − 1, k − 1)` | "Where do the dividers go?" |
| 8 | Derangements | recurrence | "Where does item 1 go, and what then?" |
| 9 | Chinese remainder | combine pairwise | "Does the gcd divide the difference?" |
| 10 | Primality of a huge number | Miller–Rabin | "Which bases suffice?" |

#### 2.19 Pattern card and problem list

| Part | Content |
|---|---|
| **Signal** | coprime, divisor counts, inverses mod composite, huge primes, simultaneous remainders, distributions |
| **Idea** | a named theorem + a loop |
| **Template** | `ext_gcd`, `spf_sieve`, `phi`, `is_prime`, `crt`, `math.comb` |
| **Invariant** | the identity `ax + by = g` is preserved through the recursion |
| **Traps** | non-prime modulus with Fermat; missing gcd condition; float arithmetic; too few Miller–Rabin bases |

| Problem | Difficulty | Hint 1 | Hint 2 |
|---|---|---|---|
| Count Primes | medium | sieve | start at `i*i` |
| Ugly Number III | medium | binary search on the answer | inclusion–exclusion with lcm |
| Nth Magical Number | hard | binary search + inclusion–exclusion | count `x // a + x // b − x // lcm` |
| Water and Jug | medium | gcd | capacity bound |
| Count Different Palindromic Subsequences | hard | DP with modular arithmetic | careful subtraction mod `p` |
| Number of Ways to Reorder Array to Get Same BST | hard | binomials mod `p` | factorials and inverse factorials |
| Count Number of Ways to Place Houses | medium | independence per side | Fibonacci squared |
| Find the Closest Prime Pair | medium | sieve then scan | neighbors |

#### 2.20 Recall quiz (close the book)

1. State Bézout's identity and show how the recursion keeps it true.
2. When does `a` have an inverse mod `m`?
3. How does the SPF sieve differ from the plain sieve?
4. Write `φ(n)` for `n = 36` using its prime factors.
5. How many solutions does `x₁ + x₂ + x₃ = 5` have in non-negative integers?
6. State the derangement recurrence and explain the two cases.

#### 2.21 Recap

- **Extended Euclid** gives inverses for any coprime modulus and solves `ax + by = g`.
- **SPF sieve** factorizes in `O(log x)`; **φ** counts coprime numbers; **Miller–Rabin** tests huge primes.
- **CRT** merges congruences (unique mod the lcm if the gcd divides the difference).
- **Count** with stars and bars, inclusion–exclusion, derangements; **iterate over divisors** to turn `O(N√N)` into `O(N log N)`.

---

## Chapter 3: Fenwick trees, prefix structures and sparse tables

**How to read this chapter.** Prefix sums (Book 2) answer "sum of `a[l..r]`" in `O(1)`, but only if the array **never changes**. This chapter solves the two natural follow-ups: "what if values change?" (a **Fenwick tree**, also called a binary indexed tree, `O(log n)` per update and query) and "what if I need the **minimum** over ranges of a fixed array?" (a **sparse table**, `O(1)` per query). **Part A** builds the Fenwick tree from the binary representation of indices. **Part B** shows the families (counting inversions, order statistics) and when to choose each structure. **Part C** is practice.

---

### Part A: Understand the tool

#### 3.1 What problem does this solve?

- A game leaderboard: scores change, and you ask "how many points in positions 3 to 7?"
- Count inversions in an array of `2 × 10⁵` numbers.
- For each element, count how many smaller numbers are to its right.
- "Minimum temperature between day `l` and day `r`" for millions of queries on fixed data.

Plain solutions: recompute the sum in `O(n)` per query, or rebuild the prefix array in `O(n)` per update. With `n, q = 10⁵` that is `10¹⁰`. A Fenwick tree makes both operations `O(log n)`.

In one sentence: *store partial sums over blocks whose sizes are powers of two, so that any prefix is the sum of at most `log n` blocks and any update touches at most `log n` blocks.*

#### 3.2 Try it first

Fifteen minutes, with a pencil.

> **Warm-up A.** Write the numbers 1 to 8 in binary. For each `i`, find the value `i & -i` (the lowest set bit, Book 6, Chapter 6). What pattern do you see?
>
> **Warm-up B.** Any prefix length can be split into blocks by its binary digits: `7 = 4 + 2 + 1`. Write `6` and `5` the same way. If you stored the sum of each block of length `4`, `2`, `1` ending at certain positions, which blocks would you add for the prefix of length 7?
>
> **Warm-up C.** For the array `[5, 2, 4, 7, 1, 3, 6]`, how would you find the minimum of positions 1 to 5 using **two overlapping** ranges of length 4, namely `[0..3]` and `[1..4]`... Check: does overlapping break a minimum? Would it break a sum?

#### 3.3 Building the idea from nothing

##### Step 1: Blocks by lowest set bit (Warm-up A and B)

| `i` | binary | `i & -i` | block covered `(i − lowbit, i]` |
|---|---|---|---|
| 1 | 0001 | 1 | `[1]` |
| 2 | 0010 | 2 | `[1, 2]` |
| 3 | 0011 | 1 | `[3]` |
| 4 | 0100 | 4 | `[1..4]` |
| 5 | 0101 | 1 | `[5]` |
| 6 | 0110 | 2 | `[5, 6]` |
| 7 | 0111 | 1 | `[7]` |
| 8 | 1000 | 8 | `[1..8]` |

Define `tree[i]` as the sum of the block of length `lowbit(i)` ending at `i`. The prefix `[1..7]` is `tree[7] + tree[6] + tree[4]`: `[7]`, then `[5, 6]`, then `[1..4]`. Each step **removes the lowest set bit**: `7 → 6 → 4 → 0`.

**◆ Cover this. Which blocks make up the prefix of length 6?** `tree[6]` covers `[5, 6]`, then `tree[4]` covers `[1..4]`: `6 → 4 → 0`.

##### Step 2: Updating (which blocks contain position `i`?)

When `a[i]` changes, every block that contains `i` must change. Starting at `i`, the next block containing `i` is at `i + lowbit(i)` (it is the next index whose block is longer and still covers `i`). For `i = 3`: `3 → 4 → 8`.

```python
class Fenwick:
    """1-indexed Fenwick tree: point update, prefix sum."""
    def __init__(self, n):
        self.n = n
        self.tree = [0] * (n + 1)

    @classmethod
    def from_list(cls, values):
        ft = cls(len(values))
        for i, v in enumerate(values, 1):
            ft.tree[i] += v
            j = i + (i & -i)                        # push the block sum to its parent
            if j <= ft.n:
                ft.tree[j] += ft.tree[i]
        return ft

    def add(self, i, delta):
        while i <= self.n:
            self.tree[i] += delta
            i += i & -i                              # next block that covers i

    def prefix(self, i):
        total = 0
        while i > 0:
            total += self.tree[i]
            i -= i & -i                              # drop the lowest set bit
        return total

    def range_sum(self, left, right):
        return self.prefix(right) - self.prefix(left - 1)

a = [3, 2, -1, 6, 5, 4, -3, 3, 7, 2, 3]
ft = Fenwick.from_list(a)
assert ft.prefix(4) == 10                            # 3 + 2 - 1 + 6
assert ft.range_sum(3, 7) == 11                      # -1 + 6 + 5 + 4 - 3
ft.add(3, 5)                                         # a[3] is now 4
assert ft.range_sum(3, 7) == 16
assert ft.range_sum(1, 11) == sum(a) + 5
```

The `from_list` build is `O(n)`: each node adds its finished block sum to its parent exactly once, processing `i` in increasing order so each block is complete before it is pushed.

##### Step 3: The overlapping-ranges trick (Warm-up C)

For the **minimum**, covering `[1..4]` with `[0..3]` and `[1..4]` doubles position 1..3, and `min(x, x) = x`: overlap is harmless. For a **sum**, overlap double counts. Operations where `f(x, x) = x` are **idempotent**: `min`, `max`, `gcd`, `and`, `or`. They allow a structure that answers every range with **two overlapping blocks** of length `2ᵏ`, in `O(1)`. That structure is the sparse table (below).

> **The idea in plain words.** Fenwick: blocks of size `lowbit(i)`; a query walks **down** by removing low bits; an update walks **up** by adding low bits. Sparse table: precompute the answer for every block of length `2ᵏ`; any range is covered by two such blocks, which may overlap if the operation is idempotent.

**One picture.** A Fenwick tree is a set of nested boxes. A query adds up the few boxes that exactly tile the prefix; an update changes the few boxes that contain the item.

#### 3.4 The tool: the recipe

1. **Decide** what you need: point update + prefix/range sum → Fenwick; static range min/max/gcd → sparse table; anything else (range update with range query, min with updates) → segment tree (Chapter 4).
2. **Use 1-indexed positions** for the Fenwick tree (index 0 loops forever, because `0 & -0 = 0`).
3. **Convert the problem** to "add `delta` at position `i`" and "prefix sum up to `i`". Range sum is `prefix(r) − prefix(l − 1)`.
4. **Compress coordinates** if values are large: replace each value by its rank.
5. **Test** with a naive array on random operations (stress test, Chapter 1).

#### 3.5 Why it is correct

**Query.** The prefix `[1..i]` equals the block ending at `i` (length `lowbit(i)`) plus the prefix ending at `i − lowbit(i)`. Repeating gives a partition of `[1..i]` into at most `log₂ n` blocks, one per set bit of `i`.

**Update.** The blocks containing position `i` are exactly those at `i, i + lowbit(i), ...`: adding the lowest bit carries into the next higher bit, producing the next, strictly longer block that still covers `i`. There are at most `log₂ n` of them.

**Sparse table.** For a range of length `L`, let `k = floor(log₂ L)`, so `2ᵏ ≤ L < 2ᵏ⁺¹`. The two blocks of length `2ᵏ` starting at `l` and ending at `r` together cover the range, overlapping in the middle.

#### 3.6 What it costs

| Structure | Build | Update | Query | Space |
|---|---|---|---|---|
| Prefix sums | `O(n)` | `O(n)` | `O(1)` | `O(n)` |
| Fenwick tree | `O(n)` | `O(log n)` | `O(log n)` | `O(n)` |
| Sparse table | `O(n log n)` | rebuild | `O(1)` (idempotent ops) | `O(n log n)` |
| Segment tree (Chapter 4) | `O(n)` | `O(log n)` | `O(log n)` | `O(n)` |

---

### Part B: Use the tool

#### 3.7 When to use it: three questions

1. **Do values change between queries?** If no, prefix sums or a sparse table; if yes, Fenwick or segment tree.
2. **Is the query a prefix/range sum (or count),** which is invertible (`prefix(r) − prefix(l − 1)`)?
3. **Could I express the problem as "count how many earlier items are smaller/larger than this one"?** Then a Fenwick tree over ranks is the tool.

**Words:** "update ... then query the sum", "number of elements less than", "inversions", "k-th smallest in a changing set", "range sum with point changes", "leaderboard", "count of smaller numbers after self", "minimum in a subarray (static)", "many range-minimum queries".

#### 3.8 When NOT to use it

| Situation | Why it fails | Use instead |
|---|---|---|
| The array never changes and you only want sums | a Fenwick tree adds `log n` for nothing | prefix sums |
| Range **minimum** with point updates | min is not invertible: no `prefix(r) − prefix(l−1)` | segment tree |
| Range **add** and range **sum** at once | needs more than one tree | two Fenwick trees, or a lazy segment tree |
| Static range min and the array is small | a sparse table's `n log n` memory may be unnecessary | prefix/suffix blocks, or a segment tree |
| `n` is tiny (`≤ 1000`) and queries few | `O(n)` per query is fine | the simple loop |

**Breaking input for the Fenwick tree with min:** replace the `+` with `min` and run `[5, 2, 7]`, then set `a[2] = 9`. Block `tree[2]` stored `min(5, 2) = 2`; after the update to 9 the true min of `[5, 9]` is 5, but you cannot recover it from the stored 2 and the old value. **Updates that increase a min break it.**

#### 3.9 The key design skill: turning a problem into counts over ranks

| Question | Plan |
|---|---|
| Count inversions | scan left to right; add each value's rank; count earlier values with greater rank |
| Smaller numbers to the right | scan right to left; count earlier (rightward) values with smaller rank |
| K-th smallest in a changing multiset | Fenwick over counts + binary descent |
| Range add, point query | Fenwick over the **difference** array |
| Count pairs `(i < j)` with `a[i] > 2 a[j]` | rank compression of both `a` and `2a`, then count |

**Worked derivation: counting inversions.** *Count pairs `i < j` with `a[i] > a[j]`.*
1. *Brute force:* all pairs: `O(n²)`.
2. *Scan left to right.* When you reach `a[j]`, the inversions ending at `j` are the earlier elements **greater** than `a[j]`.
3. *Keep a Fenwick tree of counts indexed by rank.* Earlier elements `≤ a[j]` = `prefix(rank)`. So greater ones = `j − prefix(rank)` (where `j` = number of earlier elements).
4. *Compress ranks* so values up to `10⁹` map to `1..n`.

```python
def count_inversions(a):
    ranks = {v: r for r, v in enumerate(sorted(set(a)), 1)}
    ft = Fenwick(len(ranks))
    inversions = 0
    for j, v in enumerate(a):
        r = ranks[v]
        inversions += j - ft.prefix(r)               # earlier elements strictly greater
        ft.add(r, 1)
    return inversions

assert count_inversions([2, 4, 1, 3, 5]) == 3        # (2,1), (4,1), (4,3)
assert count_inversions([5, 4, 3, 2, 1]) == 10
assert count_inversions([1, 2, 3]) == 0
assert count_inversions([2, 2, 2]) == 0              # equal values are not inversions
```

**Worked derivation: Count of Smaller Numbers After Self.** *For each `a[i]`, count `j > i` with `a[j] < a[i]`.* Scan **right to left**; before inserting `a[i]`, ask how many inserted values have a smaller rank: `prefix(rank − 1)`.

```python
def count_smaller(nums):
    ranks = {v: r for r, v in enumerate(sorted(set(nums)), 1)}
    ft = Fenwick(len(ranks))
    result = [0] * len(nums)
    for i in range(len(nums) - 1, -1, -1):
        r = ranks[nums[i]]
        result[i] = ft.prefix(r - 1)
        ft.add(r, 1)
    return result

assert count_smaller([5, 2, 6, 1]) == [2, 1, 1, 0]
assert count_smaller([-1, -1]) == [0, 0]
```

**Worked derivation: range add, point query.**
1. *Keep the difference array:* `diff[i] = a[i] − a[i − 1]`.
2. *Adding `v` to `a[l..r]`* changes only `diff[l] += v` and `diff[r + 1] −= v`.
3. *The value at position `i`* is the prefix sum of `diff` up to `i`: a Fenwick prefix query.

```python
class RangeAddPointQuery:
    def __init__(self, n):
        self.ft = Fenwick(n + 1)                     # one spare slot for r + 1
    def add_range(self, left, right, v):
        self.ft.add(left, v)
        self.ft.add(right + 1, -v)
    def value_at(self, i):
        return self.ft.prefix(i)

r = RangeAddPointQuery(10)
r.add_range(2, 5, 3)
r.add_range(4, 8, 2)
assert [r.value_at(i) for i in range(1, 10)] == [0, 3, 3, 5, 5, 2, 2, 2, 0]
```

**Worked derivation: the k-th smallest in a dynamic multiset (binary descent).**
1. *Fenwick tree over counts:* `tree` stores how many of each value in its block.
2. *We want the smallest value `v` with `prefix(v) ≥ k`.* Build `v` bit by bit from the highest power of two downward: if the whole block `[pos + 1 .. pos + step]` has fewer than `k` elements, skip over it (`pos += step`, `k −= tree[pos]`).
3. *The answer is `pos + 1`.* This is `O(log n)`, the same as a binary search over prefix sums, without the extra `log`.

```python
def find_kth(ft, k):
    """Smallest index v with prefix(v) >= k (counts must be non-negative)."""
    pos = 0
    for power in range(ft.n.bit_length(), -1, -1):
        step = 1 << power
        if pos + step <= ft.n and ft.tree[pos + step] < k:
            pos += step
            k -= ft.tree[pos]
    return pos + 1

counts = Fenwick(8)
for value in (5, 1, 3):
    counts.add(value, 1)
assert [find_kth(counts, k) for k in (1, 2, 3)] == [1, 3, 5]
```

**Worked derivation: the sparse table.**
1. *Precompute `table[k][i]` = min of `a[i .. i + 2ᵏ − 1]`.* Level `k` is built from level `k − 1` by combining two halves.
2. *Query `[l, r]`:* `k = floor(log₂(r − l + 1))`, then `min(table[k][l], table[k][r − 2ᵏ + 1])`.

```python
import math

class SparseTable:
    def __init__(self, values, func=min):
        self.func = func
        n = len(values)
        self.table = [list(values)]
        k = 1
        while (1 << k) <= n:
            prev, half = self.table[-1], 1 << (k - 1)
            self.table.append([func(prev[i], prev[i + half]) for i in range(n - (1 << k) + 1)])
            k += 1

    def query(self, left, right):                    # 0-indexed, inclusive
        k = (right - left + 1).bit_length() - 1
        return self.func(self.table[k][left], self.table[k][right - (1 << k) + 1])

st = SparseTable([5, 2, 4, 7, 1, 3, 6])
assert st.query(0, 6) == 1
assert st.query(0, 2) == 2
assert st.query(3, 3) == 7
assert st.query(1, 3) == 2

gcds = SparseTable([12, 18, 24, 36], math.gcd)
assert gcds.query(0, 3) == 6
assert gcds.query(2, 3) == 12
```

**2D prefix sums (static grids).** `P[i][j]` = sum of the sub-rectangle from the top-left to `(i − 1, j − 1)`. Any rectangle sum is four lookups.

```python
def build_2d_prefix(grid):
    m, n = len(grid), len(grid[0])
    P = [[0] * (n + 1) for _ in range(m + 1)]
    for i in range(m):
        for j in range(n):
            P[i + 1][j + 1] = grid[i][j] + P[i][j + 1] + P[i + 1][j] - P[i][j]
    return P

def rect_sum(P, r1, c1, r2, c2):                     # inclusive corners, 0-indexed
    return P[r2 + 1][c2 + 1] - P[r1][c2 + 1] - P[r2 + 1][c1] + P[r1][c1]

P = build_2d_prefix([[1, 2], [3, 4]])
assert rect_sum(P, 0, 0, 1, 1) == 10
assert rect_sum(P, 1, 1, 1, 1) == 4
assert rect_sum(P, 0, 1, 1, 1) == 6
```

#### 3.10 The families

| Family | Structure | Examples |
|---|---|---|
| **Mutable range sum** | Fenwick | Range Sum Query Mutable, Leaderboards |
| **Inversion-like counts** | Fenwick over ranks | Count Inversions, Count Smaller After Self, Reverse Pairs |
| **Dynamic order statistics** | Fenwick + descent | k-th smallest, Sliding Window Median (alternative) |
| **Range add, point query** | Fenwick on differences | Range Addition, flight bookings with queries |
| **Static range min/max/gcd** | sparse table | RMQ, LCA via Euler tour, max in many windows |
| **Static rectangle sums** | 2D prefix | Range Sum Query 2D Immutable, Matrix Block Sum |
| **LIS variants** | Fenwick of prefix max | LIS length with weights (needs a max-Fenwick: updates only increase) |

#### 3.11 Reductions

**"Number of pairs `i < j` with some relation of `a[i]`, `a[j]`"** → scan one side, keep a Fenwick tree of the other side's ranks.

**"Sum over a range with updates"** → Fenwick, or segment tree when min/max.

**"Sliding window median / k-th element"** → Fenwick of counts with `find_kth`.

**"Minimum over a range, static"** → sparse table.

**A max-Fenwick works only if values never decrease at a position** (so the stored maximum stays valid): used in `O(n log n)` LIS with weights.

---

### Part C: Practice

#### 3.12 Worked problems with the thinking written out

**Problem 1: Range Sum Query, Mutable.** *`update(i, val)` sets `a[i]` to `val`; `sumRange(l, r)`.*
1. *Convert "set" to "add":* `delta = val − a[i]`.
2. *Keep a plain copy of `a`* to compute `delta`.

```python
class NumArray:
    def __init__(self, nums):
        self.nums = list(nums)
        self.ft = Fenwick.from_list(nums)

    def update(self, index, val):
        self.ft.add(index + 1, val - self.nums[index])
        self.nums[index] = val

    def sum_range(self, left, right):
        return self.ft.range_sum(left + 1, right + 1)

na = NumArray([1, 3, 5])
assert na.sum_range(0, 2) == 9
na.update(1, 2)
assert na.sum_range(0, 2) == 8
```

**Problem 2: Reverse Pairs.** *Count `i < j` with `a[i] > 2·a[j]`.* The relation uses both `a` and `2a`, so compress **all** values `a[k]` and `2 a[k]` together; for each `j` scanning left to right, count earlier `a[i]` with rank greater than the rank of `2 a[j]`.

```python
def reverse_pairs(nums):
    values = sorted(set(nums) | {2 * v for v in nums})
    rank = {v: r for r, v in enumerate(values, 1)}
    ft = Fenwick(len(values))
    count = 0
    for j, v in enumerate(nums):
        count += j - ft.prefix(rank[2 * v])           # earlier a[i] > 2 * v
        ft.add(rank[v], 1)
    return count

assert reverse_pairs([1, 3, 2, 3, 1]) == 2
assert reverse_pairs([2, 4, 3, 5, 1]) == 3
assert reverse_pairs([]) == 0
```

**Problem 3: Sliding window median via counts.** *Median of every window of size `k`.* Keep the window in a Fenwick tree over ranks; median is `find_kth((k + 1) // 2)` for odd `k` (for even `k`, average the two middle values).

```python
def median_sliding_window_odd(nums, k):
    values = sorted(set(nums))
    rank = {v: r for r, v in enumerate(values, 1)}
    ft = Fenwick(len(values))
    out = []
    for i, v in enumerate(nums):
        ft.add(rank[v], 1)
        if i >= k:
            ft.add(rank[nums[i - k]], -1)
        if i >= k - 1:
            out.append(values[find_kth(ft, (k + 1) // 2) - 1])
    return out

assert median_sliding_window_odd([1, 3, -1, -3, 5, 3, 6, 7], 3) == [1, -1, -1, 3, 5, 6]
```

**Problem 4: Range minimum queries on static data.** *Answer many `(l, r)` minimum queries.* Sparse table, as built above.

```python
temps = [30, 25, 27, 22, 29, 31, 20, 24]
rmq = SparseTable(temps)
assert [rmq.query(l, r) for l, r in [(0, 3), (3, 5), (4, 7), (6, 6)]] == [22, 22, 20, 20]
```

#### 3.13 Variations to try

| Variation | What changes |
|---|---|
| Count inversions with merge sort instead | `O(n log n)` with `O(n)` extra space (Book 2) |
| Range sum on a **2D** grid with updates | a 2D Fenwick tree: nested loops on both indices |
| Range add **and** range sum | two Fenwick trees (`B1`, `B2`), or a lazy segment tree |
| `k`-th smallest among a range of a static array | a persistent segment tree or a wavelet tree (beyond this book) |
| Count elements in `[lo, hi]` among the first `i` | Fenwick of counts over ranks, two prefix queries |

#### 3.14 Common mistakes

| Mistake | Failing input | Fix |
|---|---|---|
| 0-indexed Fenwick | `add(0, 1)` loops forever | shift all indices by 1 |
| `range_sum(l, r)` with `prefix(l)` instead of `prefix(l − 1)` | `range_sum(3, 3)` is 0 | subtract the prefix **before** `l` |
| Forgetting rank compression | values up to `10⁹` | `ranks = {v: r ...}` |
| Using `prefix(r)` where strict `<` is needed | duplicates in inversions | `prefix(r − 1)` for strictly smaller |
| Sparse table with sum | `query(0, 2)` overlaps double counts | only idempotent operations |
| `bit_length() - 1` off by one | `query(l, l)`: length 1 gives `k = 0` | check `(1).bit_length() - 1 == 0` |
| Update with `set` semantics | `add(i, new)` | `add(i, new − old)` |
| Not sizing the tree for `r + 1` in range-add | `r = n` | allocate `n + 1` |

#### 3.15 Drills

**Predict.** `ft.prefix(8)` for `Fenwick.from_list([1, 2, 3, 4, 5, 6, 7, 8])` and the sequence of indices visited. *(`36`; indices `8` then `0`: `tree[8]` is the whole sum.)*

**Predict.** The indices that `add(5, v)` touches for `n = 16`. *(`5 → 6 → 8 → 16`.)*

**Spot the bug.**

```python
def prefix_bad(self, i):
    total = 0
    while i > 0:
        total += self.tree[i]
        i -= 1
    return total
```

*(It walks `i − 1` instead of `i − lowbit(i)`, so it adds blocks that overlap and double counts. `prefix(3)` returns `tree[3] + tree[2] + tree[1]` where `tree[2]` already includes `a[1]`.)*

**Rearrange (Parsons).** Order the lines of `add`: `i += i & -i`, `while i <= self.n:`, `self.tree[i] += delta`. *(`while`, `self.tree[i] += delta`, `i += i & -i`.)*

#### 3.16 Exercises (with answers)

1. **Range Sum Query 2D Mutable.** *(2D Fenwick: `for x in range(i, m + 1, ...)` nested with `lowbit`.)*
2. **Count of Range Sum** (number of range sums in `[lo, hi]`). *(Prefix sums, coordinate compress, and for each prefix count earlier prefixes in `[p − hi, p − lo]` with the Fenwick tree.)*
3. **Longest Increasing Subsequence** in `O(n log n)` with a Fenwick tree of prefix maximum. *(`best[r] = 1 + max(ft_max.prefix(r − 1))`; update at rank `r`.)*
4. **Maximum in every sliding window (static).** *(Deque (Book 3), or a sparse table with `max`.)*
5. **Number of "good" triplets** `i < j < k` with `a[i] < a[j] < a[k]`. *(For each `j`, (smaller to the left) × (greater to the right), each via a Fenwick tree.)*
6. **Skyline of scores:** online insert and "rank of this score". *(Fenwick of counts over compressed scores.)*

#### 3.17 Interview Q&A

- **Q: Prefix sums with updates?** A Fenwick tree: `O(log n)` for both.
- **Q: How does a Fenwick tree work?** `tree[i]` holds the sum of `lowbit(i)` elements ending at `i`; queries remove the lowest set bit, updates add it.
- **Q: Why 1-indexed?** `lowbit(0) = 0` makes the loops infinite.
- **Q: Count inversions in `O(n log n)`?** Merge sort, or a Fenwick tree over compressed ranks.
- **Q: When a sparse table over a segment tree?** Static data with an idempotent operation and many queries: `O(1)` per query.
- **Q: Why can't a sparse table do sums?** Overlapping blocks would double-count.

#### 3.18 The basic-to-advanced ladder

| Level | Problem | Idea | Key question |
|---|---|---|---|
| 1 | Range Sum Query - Immutable | prefix sums | "Does the array change?" |
| 2 | Range Sum Query 2D - Immutable | 2D prefix | "Four lookups?" |
| 3 | Range Sum Query - Mutable | Fenwick | "Set → add `delta`?" |
| 4 | Count Smaller Numbers After Self | Fenwick over ranks | "Scan right to left?" |
| 5 | Count Inversions | Fenwick or merge sort | "Count earlier greater?" |
| 6 | Reverse Pairs | compress `a` and `2a` | "Which values need ranks?" |
| 7 | Range Addition queries | Fenwick on differences | "Add at `l`, subtract at `r + 1`?" |
| 8 | Sliding Window Median | counts + `find_kth` | "Binary descent?" |
| 9 | Static RMQ | sparse table | "Idempotent?" |
| 10 | LIS with weights / Count of Range Sum | max-Fenwick / prefix counts | "Updates only increase?" |

#### 3.19 Pattern card and problem list

| Part | Content |
|---|---|
| **Signal** | updates mixed with prefix/range sums or counts; "number of earlier elements smaller/larger" |
| **Idea** | partial sums over `lowbit` blocks; query removes low bits, update adds them |
| **Template** | `while i <= n: tree[i] += d; i += i & -i` and `while i: s += tree[i]; i -= i & -i` |
| **Invariant** | `tree[i]` = sum of `a(i − lowbit(i), i]` |
| **Traps** | 0-indexing; `prefix(l)` vs `prefix(l − 1)`; no compression; min with updates |

| Problem | Difficulty | Hint 1 | Hint 2 |
|---|---|---|---|
| Range Sum Query - Mutable | medium | `delta = new − old` | 1-index |
| Count of Smaller Numbers After Self | hard | scan right to left | `prefix(rank − 1)` |
| Reverse Pairs | hard | compress `a` and `2a` | count earlier greater |
| Count of Range Sum | hard | prefix sums + compress | two prefix queries per step |
| Sliding Window Median | hard | counts by rank | `find_kth` |
| Range Sum Query 2D - Mutable | hard | 2D Fenwick | nested loops |
| Longest Increasing Subsequence II | hard | max-Fenwick or segment tree | range of allowed values |
| Maximum Sum Queries | hard | offline sort + Fenwick max | |

#### 3.20 Recall quiz (close the book)

1. What block does `tree[12]` cover, and which blocks form the prefix 13?
2. Which indices does `add(3, v)` touch for `n = 16`?
3. Why does the Fenwick tree need 1-indexing?
4. Explain how counting inversions maps to a Fenwick tree.
5. Why does a sparse table work for `min` but not for `sum`?
6. When does a Fenwick tree stop working (which operations)?

#### 3.21 Recap

- **Fenwick tree:** `tree[i]` covers `(i − lowbit(i), i]`; query by removing low bits, update by adding them; 1-indexed; `O(log n)`.
- **Counts over ranks** solve inversions, smaller-after-self, order statistics.
- **Sparse table:** `O(n log n)` build, `O(1)` query, idempotent operations only.
- **Choose** by what changes: nothing → prefix sums / sparse table; point updates + sums → Fenwick; anything richer → segment tree.

---

## Chapter 4: Segment trees and lazy propagation

**How to read this chapter.** A Fenwick tree (Chapter 3) handles sums with point updates. It cannot do range minimum with updates, and it struggles with "add `v` to every element in `[l, r]`, then ask for a range sum". The **segment tree** handles all of these. It is a binary tree in which each node stores the answer for one segment of the array. **Part A** builds it from the idea "split the array in halves", first for point updates, then adds **lazy propagation** for range updates. **Part B** says how to design the node (what to store and how to combine) and when a simpler tool is enough. **Part C** is practice.

---

### Part A: Understand the tool

#### 4.1 What problem does this solve?

- Range minimum with point updates ("the temperature at day 5 was corrected; what is the minimum in days 3 to 9?").
- Range add and range sum ("add 3 to all of positions 2 to 7; what is the sum of positions 4 to 10?").
- "Which is the first position where the prefix sum reaches `k`?"
- Longest run of equal values inside a range, with updates.

Brute force costs `O(n)` per query or update. With `n, q = 2 × 10⁵` that is `4 × 10¹⁰`. A segment tree makes each `O(log n)`.

In one sentence: *store the answer for every segment in a balanced binary tree over the array; any range is the union of `O(log n)` tree nodes, and any update changes `O(log n)` nodes.*

#### 4.2 Try it first

Fifteen minutes, with a pencil.

> **Warm-up A.** Array `[2, 5, 1, 4, 9, 3, 7, 6]`. Split it in halves, then each half in halves, down to single elements. At each node, write the **minimum** of its segment. How many nodes do you write for 8 elements?
>
> **Warm-up B.** Using your tree, find the minimum of positions 2 to 6 (0-indexed) by using **as few nodes as possible**. Which nodes did you use?
>
> **Warm-up C.** Change position 4 from 9 to 0. Which nodes must be recomputed? Why only those?

#### 4.3 Building the idea from nothing

##### Step 1: The tree (Warm-up A)

```
                [0..7]=1
          [0..3]=1        [4..7]=3
      [0..1]=2 [2..3]=1  [4..5]=3 [6..7]=6
      2   5    1   4     9   3    7   6
```

Each internal node is `min(left child, right child)`. There are `2n − 1` nodes for `n` elements; the height is `⌈log₂ n⌉`.

##### Step 2: A query uses a few whole nodes (Warm-up B)

Positions 2 to 6: `[2..3]` (min 1), `[4..5]` (min 3), `[6..6]` (min 7). The answer is `min(1, 3, 7) = 1`. At each node the rule is:

- the node's segment is **inside** the query → return its stored value;
- it is **outside** → return the identity (`inf` for min);
- it **partly overlaps** → ask both children and combine.

At most two nodes per level partly overlap, so a query visits `O(log n)` nodes.

##### Step 3: An update touches one path (Warm-up C)

Changing position 4 changes the leaf, its parent `[4..5]`, `[4..7]` and the root. Four nodes: one per level. Everything else does not contain position 4.

##### Step 4: The compact bottom-up implementation

Store the tree in an array of size `2n`. The leaves are `tree[n .. 2n − 1]`, and the parent of node `i` is `i // 2`, so `tree[i] = combine(tree[2i], tree[2i + 1])`. This version works for any associative operation, is short, and is fast in Python.

```python
class SegTree:
    """Iterative segment tree: point update, range query over [left, right)."""
    def __init__(self, values, combine=min, identity=float("inf")):
        self.n = len(values)
        self.combine = combine
        self.identity = identity
        self.tree = [identity] * self.n + list(values)
        for i in range(self.n - 1, 0, -1):
            self.tree[i] = combine(self.tree[2 * i], self.tree[2 * i + 1])

    def update(self, index, value):
        i = index + self.n
        self.tree[i] = value
        while i > 1:
            i //= 2
            self.tree[i] = self.combine(self.tree[2 * i], self.tree[2 * i + 1])

    def query(self, left, right):                    # half-open [left, right)
        result_left = result_right = self.identity
        left += self.n
        right += self.n
        while left < right:
            if left & 1:                              # left is a right child: take it, move on
                result_left = self.combine(result_left, self.tree[left])
                left += 1
            if right & 1:                             # right is exclusive: take its left neighbor
                right -= 1
                result_right = self.combine(self.tree[right], result_right)
            left //= 2
            right //= 2
        return self.combine(result_left, result_right)

st = SegTree([2, 5, 1, 4, 9, 3, 7, 6])
assert st.query(2, 7) == 1                           # positions 2..6
assert st.query(4, 8) == 3
st.update(4, 0)
assert st.query(4, 8) == 0
assert st.query(0, 4) == 1

sums = SegTree([2, 5, 1, 4, 9, 3, 7, 6], lambda a, b: a + b, 0)
assert sums.query(0, 8) == 37
assert sums.query(2, 5) == 14
```

The two result variables keep the **order** of combination (left pieces on the left, right pieces on the right), which matters for operations that are associative but not commutative (matrix product, string concatenation).

**◆ Cover this. Why `tree[i] = combine(tree[2i], tree[2i+1])` and not `tree[i + 1]`?** Children of node `i` are `2i` and `2i + 1`: the same layout as a binary heap (Book 4). Leaves start at index `n`.

##### Step 5: Range updates need laziness

Suppose "add `v` to all of `[l, r)`". Updating every leaf costs `O(n)`. Observe that if a node's whole segment is covered by the update, we can just record "pending add `v` for this whole segment" **at that node** and stop, without visiting its children. Its stored sum becomes `sum + v × length`. The pending value is a **lazy tag**. When a later operation must look inside that node, it first **pushes the tag down** to its two children, then continues.

> **The idea in plain words.** A segment tree is a hierarchy of cached answers. A query reads the few nodes that tile the range. An update rewrites one path. A lazy tag is a sticky note on a node saying "everything under here still owes `+v`", paid only when someone looks inside.

**One picture.** A company where each manager keeps the team's total. A raise for a whole team is written on the manager's desk, not on every employee file, until an auditor asks about one employee.

#### 4.4 The tool: the recipe

1. **Define the node:** what does a node store about its segment (sum, min, count, max-and-index, longest run...)?
2. **Define `combine`:** how do two child answers produce the parent's? It must be **associative**.
3. **Define the identity:** the value that does nothing (`0` for sum, `inf` for min).
4. **Choose the form:**
   - point update + range query → iterative `SegTree`;
   - range update + range query → recursive tree with lazy tags;
   - "find the first position where…" → descend from the root.
5. **For lazy:** define what a tag is, how to **apply** it to a node, how to **compose** two tags, and when to **push down**.
6. **Test** against a naive array on random operations.

#### 4.5 Why it is correct

**Query.** The set of nodes the iterative loop picks is a partition of `[left, right)` into maximal aligned blocks: at each level, an odd boundary means that node is a "stray" child whose sibling lies outside the range, so it is taken alone, and the boundary moves to the parent level. The partition has at most two nodes per level, so `O(log n)`, and combining left pieces in order gives the right answer for any associative `combine`.

**Update.** Every node whose segment contains the changed position is an ancestor of the leaf; recomputing from the leaf up fixes exactly those.

**Lazy.** Invariant: a node's stored value is correct **for its own segment, assuming tags of its ancestors are not yet applied**; a tag at a node still has to be applied to its children. Pushing down before descending restores the invariant for the children.

#### 4.6 What it costs

| Operation | Time |
|---|---|
| Build | `O(n)` |
| Point update | `O(log n)` |
| Range query | `O(log n)` |
| Range update (lazy) | `O(log n)` |
| Space | `O(n)` (`2n` iterative, `4n` recursive) |

---

### Part B: Use the tool

#### 4.7 When to use it: three questions

1. **Is the question an aggregate over a range** (sum, min, max, gcd, count, longest run) that I can combine from two halves?
2. **Do values change** (points or ranges)?
3. **Is `log n` per operation fast enough** (`n, q` up to about `2 × 10⁵` in C++; about `10⁵` in Python)?

**Words:** "range minimum/maximum with updates", "add to a range", "number of elements in a range greater than", "first index where", "longest", "update the value at index", "q queries of two kinds".

#### 4.8 When NOT to use it

| Situation | Why it fails | Use instead |
|---|---|---|
| Sums with point updates only | a segment tree works but is longer | Fenwick (Chapter 3) |
| Static data, only min/max queries | `O(n log n)` memory is fine, `O(1)` queries | sparse table |
| No updates, only sums | `O(1)` with prefix sums | prefix sums |
| The query is **not decomposable** (median of a range, mode) | you cannot combine two halves' answers | offline tricks, Mo's algorithm, persistent trees |
| Python with `n, q ≥ 5 × 10⁵` | `q log n` is about `10⁷` node visits, each many bytecodes | PyPy, or restructure offline |

**Breaking input for "range median" with a plain segment tree:** the left half `[1, 2, 9]` has median 2 and the right half `[5]` has median 5, but the whole range `[1, 2, 9, 5]` has median 3.5. Two other left halves with median 2, such as `[2, 2, 2]`, give a different combined median with the same right half. The halves' medians do not determine the whole's, so the node cannot be combined.

#### 4.9 The key design skill: choosing what a node stores

| Question | Node stores | Combine |
|---|---|---|
| range sum | `sum` | `a + b` |
| range min / max | `min` / `max` | `min` / `max` |
| gcd of a range | `gcd` | `math.gcd` |
| index of the minimum | `(value, index)` | smaller tuple |
| count of a value | a count | add |
| longest run of 1s | `(prefix_run, suffix_run, best, length)` | see below |
| max subarray sum | `(total, best_prefix, best_suffix, best)` | see below |
| first position with `value ≥ x` | `max` | descend using `max` of the left child |

**Worked derivation: maximum subarray sum in a range (Kadane as a monoid).**
1. *The node's answer cannot be just the best subarray.* Combining `[1, −2, 5]` and `[3, −1]` needs subarrays that **cross** the middle.
2. *A crossing subarray = best suffix of the left part + best prefix of the right part.* So store four numbers per segment: `total`, `best_prefix`, `best_suffix`, `best`.
3. *Combine:*
   - `total = L.total + R.total`
   - `prefix = max(L.prefix, L.total + R.prefix)`
   - `suffix = max(R.suffix, R.total + L.suffix)`
   - `best = max(L.best, R.best, L.suffix + R.prefix)`

```python
def leaf(v):
    return (v, v, v, v)                              # total, prefix, suffix, best

def merge(a, b):
    return (a[0] + b[0],
            max(a[1], a[0] + b[1]),
            max(b[2], b[0] + a[2]),
            max(a[3], b[3], a[2] + b[1]))

NEG = (0, float("-inf"), float("-inf"), float("-inf"))   # identity: contributes nothing

values = [1, -2, 5, 3, -1]
tree = SegTree([leaf(v) for v in values], merge, NEG)
assert tree.query(0, 5)[3] == 8                      # 5 + 3
assert tree.query(0, 2)[3] == 1
assert tree.query(1, 2)[3] == -2                     # a single element, must be non-empty
tree.update(1, leaf(10))
assert tree.query(0, 5)[3] == 19                     # [1, 10, 5, 3, -1]: 1 + 10 + 5 + 3
```

Check the identity `NEG`: `merge(NEG, x)` gives `total = x.total`, `prefix = max(−inf, 0 + x.prefix) = x.prefix`, `suffix = max(x.suffix, x.total + (−inf)) = x.suffix`, `best = max(−inf, x.best, −inf + x.prefix) = x.best`. It does nothing, as an identity must.

**Worked derivation: first position where the prefix sum is at least `k` (descend).**
1. *Store sums.* At the root: if the total `< k`, no answer.
2. *At a node:* if the left child's sum `≥ k`, the answer is inside it; otherwise subtract the left sum from `k` and go right.
3. *At a leaf:* that is the position. `O(log n)`.

```python
def first_prefix_at_least(values, k):
    """Recursive descent on a padded power-of-two tree of sums."""
    size = 1
    while size < len(values):
        size *= 2
    tree = [0] * (2 * size)
    for i, v in enumerate(values):
        tree[size + i] = v
    for i in range(size - 1, 0, -1):
        tree[i] = tree[2 * i] + tree[2 * i + 1]
    if tree[1] < k:
        return -1
    node = 1
    while node < size:
        if tree[2 * node] >= k:
            node = 2 * node
        else:
            k -= tree[2 * node]
            node = 2 * node + 1
    return node - size

assert first_prefix_at_least([3, 1, 4, 1, 5], 5) == 2     # 3 + 1 + 4 = 8 >= 5 first at index 2
assert first_prefix_at_least([3, 1, 4, 1, 5], 100) == -1
assert first_prefix_at_least([3, 1, 4, 1, 5], 3) == 0
```

(This requires non-negative values; with negatives the prefix is not monotone, so store prefix **maxima** instead.)

**Worked derivation: lazy propagation for range add + range sum.**
1. *Node stores* `sum` of its segment, plus `lazy` = pending add for every element under it.
2. *Apply `v` to a node of length `len`:* `sum += v × len`, `lazy += v`.
3. *Push down:* if `lazy != 0`, apply it to both children and reset to 0.
4. *Update `[l, r]` by `v`:* if the node segment is inside, apply and return; else push down, recurse, then `sum = left.sum + right.sum`.
5. *Query `[l, r]`:* if inside, return `sum`; if outside, return 0; else push down, recurse, add.

```python
class LazySegTree:
    """Range add, range sum. Recursive, 0-indexed, inclusive ranges."""
    def __init__(self, values):
        self.n = len(values)
        self.sum = [0] * (4 * self.n)
        self.lazy = [0] * (4 * self.n)
        self._build(1, 0, self.n - 1, values)

    def _build(self, node, lo, hi, values):
        if lo == hi:
            self.sum[node] = values[lo]
            return
        mid = (lo + hi) // 2
        self._build(2 * node, lo, mid, values)
        self._build(2 * node + 1, mid + 1, hi, values)
        self.sum[node] = self.sum[2 * node] + self.sum[2 * node + 1]

    def _apply(self, node, lo, hi, v):
        self.sum[node] += v * (hi - lo + 1)
        self.lazy[node] += v

    def _push(self, node, lo, hi):
        if self.lazy[node]:
            mid = (lo + hi) // 2
            self._apply(2 * node, lo, mid, self.lazy[node])
            self._apply(2 * node + 1, mid + 1, hi, self.lazy[node])
            self.lazy[node] = 0

    def add(self, left, right, v, node=1, lo=0, hi=None):
        if hi is None:
            hi = self.n - 1
        if right < lo or hi < left:
            return
        if left <= lo and hi <= right:
            self._apply(node, lo, hi, v)
            return
        self._push(node, lo, hi)
        mid = (lo + hi) // 2
        self.add(left, right, v, 2 * node, lo, mid)
        self.add(left, right, v, 2 * node + 1, mid + 1, hi)
        self.sum[node] = self.sum[2 * node] + self.sum[2 * node + 1]

    def query(self, left, right, node=1, lo=0, hi=None):
        if hi is None:
            hi = self.n - 1
        if right < lo or hi < left:
            return 0
        if left <= lo and hi <= right:
            return self.sum[node]
        self._push(node, lo, hi)
        mid = (lo + hi) // 2
        return (self.query(left, right, 2 * node, lo, mid)
                + self.query(left, right, 2 * node + 1, mid + 1, hi))

lz = LazySegTree([1, 2, 3, 4, 5])
assert lz.query(0, 4) == 15
lz.add(1, 3, 10)                                     # [1, 12, 13, 14, 5]
assert lz.query(0, 4) == 45
assert lz.query(2, 3) == 27
lz.add(0, 4, -1)                                     # [0, 11, 12, 13, 4]
assert lz.query(1, 1) == 11
assert lz.query(0, 4) == 40
```

Trace of `add(1, 3, 10)` on length 5: root `[0..4]` partly overlaps → push (nothing), recurse. Left `[0..2]` partly overlaps: its left child `[0..1]` partly overlaps (leaf `[0]` outside, leaf `[1]` inside gets `+10`); right child `[2..2]` is inside, gets `+10`. Right `[3..4]`: left child `[3..3]` inside gets `+10`; `[4..4]` outside. Each parent's sum is recomputed on the way back.

**The one rule that breaks lazy trees:** always `_push` **before** recursing into children, in both `add` and `query`. Skipping it in `query` returns stale child values.

**Why not just a Fenwick tree for range add + range sum?** It can be done with two trees, but the lazy tree generalizes to "set range to `v`", "range multiply", "range flip" by changing the tag and its composition.

#### 4.10 The families

| Family | Node / tag | Examples |
|---|---|---|
| **Point update, range aggregate** | value + combine | Range Minimum Query, Range Sum Query Mutable, gcd queries |
| **Range add, range sum / min / max** | sum or min + add tag | Range Addition queries, "add to a range" |
| **Range assign** | tag = "set to `v`" | Painting: assign color to a range |
| **Monoid nodes** | tuples (Kadane) | Max Subarray in range, longest run, bracket matching |
| **Descent search** | max / sum with descent | first index with value ≥ x, k-th one |
| **Coordinate-compressed** | tree over ranks | My Calendar III, Skyline, Count of Range Sum |
| **2D / offline** | sort queries, sweep, segment tree on one axis | Rectangle Area II, number of points in rectangles |

#### 4.11 Reductions

**"Longest run of equal values in a range"** → node stores `(prefix_len, suffix_len, best, length, left_value, right_value)`; combine like the Kadane tuple.

**"Count positions with a property in a range, with flips"** → node stores a count and a "flip" lazy tag: applying a flip turns `count` into `length − count`; two flips cancel.

**"My Calendar III (maximum overlap after each booking)"** → range add `+1` on `[start, end)` over compressed coordinates, global max at the root.

**"Rectangle area union"** → sweep over x; the segment tree over y stores covered length and a cover count (the same overlap-by-events idea as Book 6, Chapter 5).

---

### Part C: Practice

#### 4.12 Worked problems with the thinking written out

**Problem 1: Range Minimum with updates.** *Support `update(i, v)` and `min(l, r)`.* The `SegTree` above, with a convenient wrapper for inclusive ranges.

```python
def make_rmq(values):
    tree = SegTree(values)
    return tree.update, lambda l, r: tree.query(l, r + 1)

update, rmq = make_rmq([9, 4, 6, 1, 8])
assert rmq(0, 4) == 1
update(3, 7)
assert rmq(0, 4) == 4
assert rmq(2, 4) == 6
```

**Problem 2: Number of elements smaller than the current one so far (online).** *A stream of values; for each, how many earlier values are smaller?* A segment tree over counts, as with Fenwick in Chapter 3, but it also handles "how many in `[lo, hi]`".

```python
def counts_in_range_stream(stream, size):
    tree = SegTree([0] * size, lambda a, b: a + b, 0)
    out = []
    for v in stream:
        out.append(tree.query(0, v))                  # earlier values in [0, v)
        tree.update(v, tree.query(v, v + 1) + 1)
    return out

assert counts_in_range_stream([3, 1, 4, 1, 5], 10) == [0, 0, 2, 1, 4]
```

**Problem 3: Range assign (paint) and count distinct colors in a small palette.** *Colors 0 to 29. Operations: paint `[l, r]` with color `c`; query the number of distinct colors in `[l, r]`.* Store a **bitmask** of colors per node (Book 6, Chapter 6); combine with OR; a paint tag sets the node's mask to `1 << c`.

```python
class PaintTree:
    def __init__(self, n):
        self.n = n
        self.mask = [1] * (4 * n)                     # color 0 everywhere
        self.tag = [None] * (4 * n)

    def _apply(self, node, color):
        self.mask[node] = 1 << color
        self.tag[node] = color

    def _push(self, node):
        if self.tag[node] is not None:
            for child in (2 * node, 2 * node + 1):
                self._apply(child, self.tag[node])
            self.tag[node] = None

    def paint(self, l, r, color, node=1, lo=0, hi=None):
        hi = self.n - 1 if hi is None else hi
        if r < lo or hi < l:
            return
        if l <= lo and hi <= r:
            self._apply(node, color)
            return
        self._push(node)
        mid = (lo + hi) // 2
        self.paint(l, r, color, 2 * node, lo, mid)
        self.paint(l, r, color, 2 * node + 1, mid + 1, hi)
        self.mask[node] = self.mask[2 * node] | self.mask[2 * node + 1]

    def colors(self, l, r, node=1, lo=0, hi=None):
        hi = self.n - 1 if hi is None else hi
        if r < lo or hi < l:
            return 0
        if l <= lo and hi <= r:
            return self.mask[node]
        self._push(node)
        mid = (lo + hi) // 2
        return self.colors(l, r, 2 * node, lo, mid) | self.colors(l, r, 2 * node + 1, mid + 1, hi)

pt = PaintTree(8)
pt.paint(2, 5, 3)
pt.paint(4, 6, 7)
assert bin(pt.colors(0, 7)).count("1") == 3           # colors 0, 3, 7
assert bin(pt.colors(2, 3)).count("1") == 1           # only color 3
assert bin(pt.colors(5, 5)).count("1") == 1           # color 7 (second paint wins)
```

**Problem 4: Counting "visible" lights with flips.** *`n` lights off. `flip(l, r)` toggles each light in the range. `count_on(l, r)`.* Node stores `on`; the tag is a boolean "flip pending"; applying a flip sets `on = length − on` and toggles the tag.

```python
class FlipTree:
    def __init__(self, n):
        self.n = n
        self.on = [0] * (4 * n)
        self.flip_tag = [False] * (4 * n)

    def _apply(self, node, lo, hi):
        self.on[node] = (hi - lo + 1) - self.on[node]
        self.flip_tag[node] = not self.flip_tag[node]

    def _push(self, node, lo, hi):
        if self.flip_tag[node]:
            mid = (lo + hi) // 2
            self._apply(2 * node, lo, mid)
            self._apply(2 * node + 1, mid + 1, hi)
            self.flip_tag[node] = False

    def flip(self, l, r, node=1, lo=0, hi=None):
        hi = self.n - 1 if hi is None else hi
        if r < lo or hi < l:
            return
        if l <= lo and hi <= r:
            self._apply(node, lo, hi)
            return
        self._push(node, lo, hi)
        mid = (lo + hi) // 2
        self.flip(l, r, 2 * node, lo, mid)
        self.flip(l, r, 2 * node + 1, mid + 1, hi)
        self.on[node] = self.on[2 * node] + self.on[2 * node + 1]

    def count_on(self, l, r, node=1, lo=0, hi=None):
        hi = self.n - 1 if hi is None else hi
        if r < lo or hi < l:
            return 0
        if l <= lo and hi <= r:
            return self.on[node]
        self._push(node, lo, hi)
        mid = (lo + hi) // 2
        return self.count_on(l, r, 2 * node, lo, mid) + self.count_on(l, r, 2 * node + 1, mid + 1, hi)

ft = FlipTree(6)
ft.flip(1, 4)
assert ft.count_on(0, 5) == 4
ft.flip(3, 5)                                        # lights 3, 4 turn off; light 5 turns on
assert ft.count_on(0, 5) == 3
assert ft.count_on(3, 5) == 1
```

#### 4.13 Variations to try

| Variation | What changes |
|---|---|
| Range **multiply** and range sum | tag is `(mul, add)`; composing `(m1, a1)` then `(m2, a2)` gives `(m1·m2, a1·m2 + a2)` |
| Range **assign** and range sum | tag "assign `v`" overrides older add tags |
| Range max with add | node = max; applying `+v` adds `v` to the max (no length factor) |
| Segment tree with an array of up to `10⁹` positions | dynamic (sparse) tree that creates nodes on demand, or compress coordinates |
| Offline queries sorted by threshold | process in order, update the tree, answer queries (sweep, Book 6, Chapter 5) |

#### 4.14 Common mistakes

| Mistake | Failing input | Fix |
|---|---|---|
| Mixing half-open and inclusive ranges | `query(2, 5)` meaning positions 2 to 5 in an iterative tree | iterative: `[l, r)`; recursive here: inclusive; write it in a comment |
| Wrong identity | `min` with `0` instead of `inf` | identity does nothing when combined |
| No push in `query` | add then query a child | push before descending in **both** operations |
| Applying a lazy sum tag without multiplying by length | `sum += v` | `sum += v × length` |
| Combining in the wrong order (non-commutative) | string concatenation, matrix product | keep left and right accumulators |
| Tree array too small | recursive tree with `2n` | allocate `4n` |
| Lazy tag not reset after push | double application | set `lazy = 0` |
| Not testing against a naive version | everything | random-operation stress test |

#### 4.15 Drills

**Predict.** `SegTree([4, 2, 7, 1]).query(1, 3)` for `min`. *(`2`: positions 1 and 2 (values 2, 7).)*

**Predict.** After `lz = LazySegTree([0]*4); lz.add(0, 3, 5); lz.add(1, 2, -5)`, what is `lz.query(0, 3)`? *(`[5, 0, 0, 5]` → `10`.)*

**Spot the bug.**

```python
def query_bad(self, left, right, node=1, lo=0, hi=None):
    hi = self.n - 1 if hi is None else hi
    if right < lo or hi < left:
        return 0
    if left <= lo and hi <= right:
        return self.sum[node]
    mid = (lo + hi) // 2
    return (self.query_bad(left, right, 2 * node, lo, mid)
            + self.query_bad(left, right, 2 * node + 1, mid + 1, hi))
```

*(Missing `self._push(node, lo, hi)`. On a length-4 tree of zeros, `add(0, 3, 5)` covers the root entirely, so it only tags the root. `query_bad(1, 1)` then descends to the leaf without pushing, reads the stale `0`, and returns `0` instead of `5`.)*

**Rearrange (Parsons).** Order the iterative update: `self.tree[i] = value`, `i = index + self.n`, `i //= 2`, `while i > 1:`, `self.tree[i] = self.combine(self.tree[2*i], self.tree[2*i+1])`. *(`i = index + n`, `tree[i] = value`, `while i > 1:`, `i //= 2`, `tree[i] = combine(...)`.)*

#### 4.16 Exercises (with answers)

1. **My Calendar III.** Each booking adds `+1` on `[start, end)`; return the maximum overlap so far. *(Compress all coordinates offline, or use a dynamic tree; lazy add with max.)*
2. **Range Module.** Add, remove, and query ranges of covered numbers. *(Assign-tag segment tree, or a sorted list of disjoint intervals.)*
3. **Rectangle Area II.** Area of the union of rectangles. *(Sweep over x; segment tree over compressed y storing covered length and a cover count.)*
4. **Number of elements in `[lo, hi]` within positions `[l, r]` of a static array.** *(Merge-sort tree, or offline with a Fenwick tree: sort queries by `r`.)*
5. **Longest balanced parentheses substring in a range.** *(Node stores matched pairs, unmatched closes, unmatched opens; combine by matching the left's opens with the right's closes.)*
6. **Index of the minimum.** *(Store `(value, index)` tuples; combine with `min`.)*

#### 4.17 Interview Q&A

- **Q: What is a segment tree?** A binary tree where each node stores an aggregate over a segment; range queries combine `O(log n)` nodes.
- **Q: Fenwick or segment tree?** Fenwick for invertible aggregates (sums, counts) with point updates; segment tree for min/max, range updates, and custom nodes.
- **Q: What is lazy propagation?** Storing a pending update on a node covering a whole segment, and pushing it to the children only when needed.
- **Q: What must `combine` satisfy?** Associativity; an identity element; commutativity is not required if left-right order is preserved.
- **Q: Complexity?** `O(n)` build; `O(log n)` per query and update; `O(n)` space.
- **Q: How would you handle coordinates up to `10⁹`?** Coordinate compression offline, or a dynamic tree that allocates children on demand.

#### 4.18 The basic-to-advanced ladder

| Level | Problem | Idea | Key question |
|---|---|---|---|
| 1 | Range Sum Query - Immutable | prefix sums | "Any updates?" |
| 2 | Range Sum Query - Mutable | Fenwick or segment tree | "Point updates only?" |
| 3 | Range Minimum Query with updates | min tree | "Is min invertible?" |
| 4 | First index with sum ≥ k | descent | "Left child big enough?" |
| 5 | Range Add, Range Sum | lazy tags | "What does a tag mean for the sum?" |
| 6 | Range flip, count ones | flip tag | "Do two flips cancel?" |
| 7 | Max Subarray Sum in a range | 4-tuple monoid | "What crosses the middle?" |
| 8 | My Calendar III | lazy max on compressed coordinates | "Add 1 on `[s, e)`; global max?" |
| 9 | Range Module / paint | assign tag | "Does an assign override older tags?" |
| 10 | Rectangle Area II | sweep + cover-count tree | "Covered length under overlaps?" |

#### 4.19 Pattern card and problem list

| Part | Content |
|---|---|
| **Signal** | range aggregate with updates; range updates; "first position where" |
| **Idea** | tree of cached segment answers; query tiles the range; update walks one path; lazy tags defer range updates |
| **Template** | `tree[i] = combine(tree[2i], tree[2i+1])`; query with `l += n; r += n` loop |
| **Invariant** | each node holds the correct answer for its segment (given pending ancestor tags) |
| **Traps** | half-open vs inclusive; wrong identity; missing push; sum tag without length; array size |

| Problem | Difficulty | Hint 1 | Hint 2 |
|---|---|---|---|
| Range Sum Query - Mutable | medium | tree of sums | or Fenwick |
| The Skyline Problem | hard | max with range assign | compress x |
| My Calendar III | hard | lazy add, max | compress or dynamic |
| Range Module | hard | assign tag | or sorted intervals |
| Rectangle Area II | hard | sweep over x | cover count per y-segment |
| Longest Increasing Subsequence II | hard | max tree over values | query `[v − k, v − 1]` |
| Falling Squares | hard | range assign max | compress x |
| Count of Range Sum | hard | prefix sums + counts | merge sort or tree |

#### 4.20 Recall quiz (close the book)

1. Where are the leaves and parent of node `i` in the iterative layout?
2. Why does a query visit only `O(log n)` nodes?
3. What does a lazy tag mean, and when must it be pushed?
4. Which four values does the max-subarray node store, and how are they combined?
5. Why must `combine` be associative?
6. When would you prefer a Fenwick tree?

#### 4.21 Recap

- A **segment tree** caches an aggregate for every segment; **build** `O(n)`, **query/update** `O(log n)`.
- **Design the node and `combine`** (associative, with an identity). Tuples let you store "crossing" information (Kadane).
- **Lazy propagation** defers range updates with tags; always **push before descending**; apply tags with the segment length for sums.
- Choose: prefix sums (static) → Fenwick (sums + point updates) → sparse table (static min) → segment tree (everything else).

---

## Chapter 5: Advanced graphs: lifting, components, bridges and Euler paths

**How to read this chapter.** Book 5 covered traversal, shortest paths, topological sort and union-find. This chapter adds four tools that contests and senior interviews use: **binary lifting** (jump up a tree `2ᵏ` steps at a time, which gives k-th ancestor and lowest common ancestor), **strongly connected components** (the "cycles" of a directed graph), **bridges and articulation points** (the weak links of an undirected graph), and **Euler paths** (use every edge exactly once). **Part A** builds each from a small picture. **Part B** says how to recognize them and what to avoid in Python (recursion depth). **Part C** is practice. All the graph code is **iterative** where depth could be large, because Python's default recursion limit is about 1000.

---

### Part A: Understand the tool

#### 5.1 What problem does this solve?

- "Who is the lowest common ancestor of `u` and `v` in a company tree?" for a million queries.
- "What is the 7th manager above this employee?"
- Group web pages into clusters where every page can reach every other by following links.
- Which single road, if closed, disconnects the network?
- Draw a figure without lifting the pen, or reconstruct an itinerary using every ticket once.

Brute force: walk up one parent at a time (`O(n)` per query), run a search from every node (`O(V(V+E))`), remove each edge and test connectivity (`O(E(V+E))`), try all edge orders (factorial). The tools below solve each in near-linear time.

In one sentence: *add a little bookkeeping to a depth-first search (jump tables, discovery times, low-links, degrees) so that one traversal answers a structural question about the whole graph.*

#### 5.2 Try it first

Fifteen minutes, with a pencil.

> **Warm-up A.** A tree with parents `parent = [-, 0, 0, 1, 1, 2, 3]` (node 0 is the root). Find the 2nd ancestor of node 6 by walking, then write 2 in binary. Now write down, for each node, its parent (1st ancestor) and its 2nd ancestor. How could you get the 3rd ancestor of node 6 from these two tables?
>
> **Warm-up B.** Directed graph: `0→1, 1→2, 2→0, 2→3, 3→4, 4→5, 5→3, 5→6`. Group the nodes into sets where each node can reach each other node in the set. How many groups?
>
> **Warm-up C.** Undirected graph with edges `0-1, 1-2, 2-0, 1-3, 3-4`. Which single edges disconnect it if removed? Do they lie on a cycle?
>
> **Warm-up D.** Seven-bridges style: edges `0-1, 1-2, 2-0, 2-3, 3-4, 4-2`. Can you walk every edge exactly once? Count the number of edges at each node. What do you notice about nodes with an odd count?

#### 5.3 Building the idea from nothing

##### Step 1: Binary lifting (Warm-up A)

Define `up[k][v]` = the `2ᵏ`-th ancestor of `v` (use a sentinel such as `-1`, or the root itself, for "none"). Then `up[0]` is the parent array, and

```
up[k][v] = up[k-1][ up[k-1][v] ]        (two jumps of 2^(k-1) make one jump of 2^k)
```

To jump `j` steps, write `j` in binary and take the jumps for the 1-bits: `j = 5 = 101₂` → one jump of 4, one of 1.

```python
def build_lifting(parent):
    """parent[root] = -1. Returns up where up[k][v] is the 2^k-th ancestor or -1."""
    n = len(parent)
    levels = max(1, n.bit_length())
    up = [list(parent)]
    for k in range(1, levels):
        prev = up[-1]
        up.append([prev[prev[v]] if prev[v] != -1 else -1 for v in range(n)])
    return up

def kth_ancestor(up, v, k):
    bit = 0
    while k and v != -1:
        if k & 1:
            v = up[bit][v]
        k >>= 1
        bit += 1
        if bit >= len(up) and k:
            return -1                                  # k exceeds any possible depth
    return v

parent = [-1, 0, 0, 1, 1, 2, 3]
up = build_lifting(parent)
assert kth_ancestor(up, 6, 1) == 3
assert kth_ancestor(up, 6, 2) == 1
assert kth_ancestor(up, 6, 3) == 0
assert kth_ancestor(up, 6, 4) == -1                    # beyond the root
```

Build is `O(n log n)`, each query `O(log n)`.

**◆ Cover this. Why is the table built by increasing `k`?** `up[k]` needs `up[k − 1]` for **every** node, so each level must be finished before the next.

##### Step 2: Lowest common ancestor by lifting

To find the LCA of `u` and `v`:

1. **Equalize depths:** lift the deeper node by the depth difference.
2. If they are now equal, that node is the LCA.
3. Otherwise, for `k` from high to low, if `up[k][u] != up[k][v]`, jump **both**. They end as two different children of the LCA; the answer is their parent.

The jumps in step 3 never overshoot the LCA because we only jump when the ancestors **differ** (still below the LCA). It is a binary search on "how far up is the first shared ancestor".

```python
def compute_depth(parent, children_order=None):
    n = len(parent)
    depth = [-1] * n
    for start in range(n):
        if depth[start] != -1:
            continue
        chain, v = [], start
        while v != -1 and depth[v] == -1:
            chain.append(v)
            v = parent[v]
        d = -1 if v == -1 else depth[v]
        for node in reversed(chain):
            d += 1
            depth[node] = d
    return depth

def lca(up, depth, u, v):
    if depth[u] < depth[v]:
        u, v = v, u
    u = kth_ancestor(up, u, depth[u] - depth[v])
    if u == v:
        return u
    for k in range(len(up) - 1, -1, -1):
        if up[k][u] != up[k][v]:
            u, v = up[k][u], up[k][v]
    return up[0][u]

depth = compute_depth(parent)
assert depth == [0, 1, 1, 2, 2, 2, 3]
assert lca(up, depth, 6, 4) == 1
assert lca(up, depth, 5, 6) == 0
assert lca(up, depth, 3, 6) == 3                       # one is an ancestor of the other
```

Trace `lca(6, 4)`: depths 3 and 2; lift 6 by 1 → 3. `3 != 4`. Going down from the top level: `up[1][3] = 0` and `up[1][4] = 0` are equal, so skip; `up[0][3] = 1` and `up[0][4] = 1` are equal, so skip. Neither pair jumped, so `u` is still 3, and the answer is `up[0][3] = 1`.

##### Step 3: Strongly connected components (Warm-up B)

In the example, `{0, 1, 2}` form a cycle (each reaches the others), `{3, 4, 5}` form another, and `{6}` is alone: **three** components. Contracting each component to one node gives a **DAG** (here `{0,1,2} → {3,4,5} → {6}`), so the order of components is topological.

**Kosaraju's idea:** (1) run a DFS on the graph and record the **finishing order**; (2) run DFS on the **reversed** graph in **decreasing finishing time**. Each DFS in the second pass collects exactly one component. Why: the node that finishes last in pass 1 lies in a "source" component (no edges come in from other components). In the reversed graph, that component has no edges **out** to unvisited components, so the search stays inside it.

```python
def scc_kosaraju(n, edges):
    graph = [[] for _ in range(n)]
    rgraph = [[] for _ in range(n)]
    for u, v in edges:
        graph[u].append(v)
        rgraph[v].append(u)

    seen = [False] * n
    order = []
    for s in range(n):                                  # pass 1: finishing order (iterative)
        if seen[s]:
            continue
        seen[s] = True
        stack = [(s, 0)]
        while stack:
            u, i = stack.pop()
            if i < len(graph[u]):
                stack.append((u, i + 1))
                w = graph[u][i]
                if not seen[w]:
                    seen[w] = True
                    stack.append((w, 0))
            else:
                order.append(u)                         # u is finished

    comp = [-1] * n
    count = 0
    for s in reversed(order):                           # pass 2: reversed graph
        if comp[s] != -1:
            continue
        comp[s] = count
        stack = [s]
        while stack:
            u = stack.pop()
            for w in rgraph[u]:
                if comp[w] == -1:
                    comp[w] = count
                    stack.append(w)
        count += 1
    return count, comp

edges = [(0, 1), (1, 2), (2, 0), (2, 3), (3, 4), (4, 5), (5, 3), (5, 6)]
count, comp = scc_kosaraju(7, edges)
assert count == 3
assert comp[0] == comp[1] == comp[2]
assert comp[3] == comp[4] == comp[5]
assert len({comp[0], comp[3], comp[6]}) == 3
assert comp[0] < comp[3] < comp[6]                      # components come out in topological order
```

##### Step 4: Bridges and low-links (Warm-up C)

In `0-1, 1-2, 2-0, 1-3, 3-4`, the triangle `0-1-2` has no weak edge (each edge lies on a cycle). The edges `1-3` and `3-4` are **bridges**: removing either disconnects the graph. A bridge is exactly an edge **on no cycle**.

Run a DFS and record for each node `tin[v]` (discovery time) and `low[v]` = the smallest `tin` reachable from the subtree of `v` using tree edges downward and **at most one back edge**. For a tree edge `(u → v)`: if `low[v] > tin[u]`, nothing in `v`'s subtree can climb back to `u` or above, so `(u, v)` is a bridge.

```python
def find_bridges(n, edges):
    graph = [[] for _ in range(n)]
    for idx, (u, v) in enumerate(edges):
        graph[u].append((v, idx))
        graph[v].append((u, idx))
    tin = [-1] * n
    low = [0] * n
    bridges = []
    timer = 0
    for root in range(n):
        if tin[root] != -1:
            continue
        tin[root] = low[root] = timer
        timer += 1
        stack = [(root, -1, 0)]                          # node, edge index used to arrive, next neighbor
        while stack:
            u, parent_edge, i = stack.pop()
            if i < len(graph[u]):
                stack.append((u, parent_edge, i + 1))
                w, idx = graph[u][i]
                if idx == parent_edge:
                    continue                             # do not go back along the same edge
                if tin[w] == -1:
                    tin[w] = low[w] = timer
                    timer += 1
                    stack.append((w, idx, 0))
                else:
                    low[u] = min(low[u], tin[w])         # back edge
            elif stack:
                p = stack[-1][0]                         # u is finished: update its parent
                low[p] = min(low[p], low[u])
                if low[u] > tin[p]:
                    bridges.append(sorted((p, u)))
    return sorted(bridges)

assert find_bridges(5, [(0, 1), (1, 2), (2, 0), (1, 3), (3, 4)]) == [[1, 3], [3, 4]]
assert find_bridges(3, [(0, 1), (1, 2), (2, 0)]) == []
assert find_bridges(2, [(0, 1), (0, 1)]) == []          # parallel edges: neither is a bridge
```

Skipping by **edge index** (not by parent node) is what handles parallel edges correctly.

**◆ Cover this. Why `low[u] > tin[p]` and not `>=`?** `low[u] == tin[p]` means `u`'s subtree can reach `p` itself, so there is a cycle through the edge `p-u`; it is **not** a bridge. (For articulation **points** the condition is `>=`, since reaching `p` still leaves `p` removed.)

##### Step 5: Euler paths (Warm-up D)

In `0-1, 1-2, 2-0, 2-3, 3-4, 4-2`: degrees are 0:2, 1:2, 2:4, 3:2, 4:2, all even. Every time a walk enters a node it must leave it by a different edge, which pairs the edges at a node: even degree is **necessary** for a closed walk using every edge once (an **Euler circuit**), and with connectivity it is sufficient. For an open walk (**Euler path**), exactly two nodes have odd degree (start and end). For directed graphs: in-degree equals out-degree everywhere (circuit), or one node has out − in = 1 and one has in − out = 1 (path).

**Hierholzer's algorithm** builds the walk: follow unused edges until stuck (you must be back at the start), then splice in loops by backtracking, and output nodes as they are **popped**.

```python
def euler_circuit_directed(n, edges, start):
    graph = [[] for _ in range(n)]
    for u, v in edges:
        graph[u].append(v)
    ptr = [0] * n
    stack, circuit = [start], []
    while stack:
        u = stack[-1]
        if ptr[u] < len(graph[u]):
            stack.append(graph[u][ptr[u]])
            ptr[u] += 1                                  # use this edge
        else:
            circuit.append(stack.pop())                  # stuck: this node is final
    return circuit[::-1]

route = euler_circuit_directed(3, [(0, 1), (1, 2), (2, 0)], 0)
assert route == [0, 1, 2, 0]

route = euler_circuit_directed(5, [(0, 1), (1, 2), (2, 0), (2, 3), (3, 4), (4, 2)], 0)
assert len(route) == 7                                   # 6 edges -> 7 nodes
assert route[0] == route[-1] == 0                        # a circuit returns to its start
```

(Every node in the second graph has in-degree equal to out-degree, so a circuit exists. For the path version, see "Reconstruct Itinerary" below.)

> **The idea in plain words.** Lifting: precompute power-of-two jumps. SCC: two DFS passes, the second on the reversed graph. Bridges: an edge is a bridge if the subtree below it cannot climb back above it. Euler path: degrees decide possibility; Hierholzer builds it.

**One picture.** SCC condenses each cluster of mutually reachable cities into one super-city, leaving a one-way road map. A bridge is a single-lane road over a river with no other crossing.

#### 5.4 The tool: the recipe

1. **Identify what the question asks about the structure:**
   - ancestors, LCA, "path between two nodes in a tree" → lifting (or Euler tour + sparse table, Chapter 3);
   - mutual reachability, "can all nodes reach each other", condensing cycles → SCC;
   - "critical" edges/nodes in an undirected network → bridges/articulation points;
   - "use every edge once" → Euler path.
2. **Check graph type:** directed or undirected; connected or not; tree or general.
3. **Write the iterative DFS** (explicit stack with a neighbor index) when `n` can exceed about 1000.
4. **Add the bookkeeping:** `up` table; finishing order; `tin`/`low`; degrees and a pointer per node.
5. **Test** on a hand-made graph and against a brute force (remove each edge and check connectivity) for small cases.

#### 5.5 Why it is correct

**Lifting.** `up[k]` composes two jumps of `2ᵏ⁻¹`. Any `j < 2ᴸ` is a sum of distinct powers of two, so `L` jumps suffice. For LCA, the "jump only if the ancestors differ" rule keeps both nodes strictly below the LCA, and the final parent is the LCA.

**Kosaraju.** The component with the latest finishing time in pass 1 has no incoming edges from other components. In the reversed graph it has no outgoing edges to other components, so a DFS from it visits only its own component. Removing it and repeating works inductively.

**Bridges.** If `low[v] > tin[u]`, every edge leaving `v`'s subtree lands inside the subtree, so `(u, v)` is the only connection to the rest. Conversely a back edge from the subtree to `u` or above makes `low[v] ≤ tin[u]` and the edge lies on a cycle.

**Euler.** Entering a node always leaves it with an unused edge (even degree), so a walk can only get stuck at the start; the sub-circuits are spliced in by Hierholzer's backtracking.

#### 5.6 What it costs

| Tool | Preprocess | Query | Space |
|---|---|---|---|
| Binary lifting | `O(n log n)` | `O(log n)` | `O(n log n)` |
| Euler tour + sparse table (LCA) | `O(n log n)` | `O(1)` | `O(n log n)` |
| Kosaraju SCC | `O(V + E)` | n/a | `O(V + E)` |
| Bridges / articulation points | `O(V + E)` | n/a | `O(V + E)` |
| Hierholzer (Euler path) | `O(V + E)` | n/a | `O(V + E)` |

---

### Part B: Use the tool

#### 5.7 When to use it: three questions

1. **Is the graph a tree with many ancestor / path queries?** Lifting or Euler tour.
2. **Is the question about cycles or mutual reachability in a directed graph?** SCC. About weak points in an undirected one? Bridges.
3. **Must a walk use every edge exactly once?** Euler.

**Words:** "k-th ancestor", "lowest common ancestor", "distance between two nodes in a tree", "strongly connected", "can reach each other", "critical connections", "single point of failure", "articulation", "use every ticket", "traverse every road once", "Eulerian".

#### 5.8 When NOT to use it

| Situation | Why it fails | Use instead |
|---|---|---|
| One LCA query on one small tree | the table costs more than walking up | walk parents with a depth array |
| Undirected components | SCC is for directed graphs | union-find or DFS (Book 5) |
| "Visit every **node** once" | that is a Hamiltonian path: NP-hard in general | bitmask DP for small `n` (Book 6) |
| Weighted shortest path | none of these use weights | Dijkstra (Book 5) |
| The tree changes shape between queries | the table becomes stale | link-cut trees (beyond this book) or offline processing |
| Python recursion on a deep graph | `RecursionError` | iterative DFS (as above) |

**Breaking input for a recursive DFS in Python:** a path graph with 10⁵ nodes. The default recursion limit (about 1000) raises `RecursionError`; raising it with `sys.setrecursionlimit` can still crash the interpreter on deep stacks. Use an explicit stack.

#### 5.9 The key design skill: pick the representation, then the bookkeeping

| Question | Bookkeeping | Notes |
|---|---|---|
| Distance between `u` and `v` in a tree | `depth[u] + depth[v] − 2·depth[lca]` | needs LCA |
| Is `u` an ancestor of `v`? | entry/exit times: `tin[u] ≤ tin[v] < tout[u]` | no table needed |
| Max edge on a tree path | lifting table with an extra `max` per jump | combine along jumps |
| Can I reach everything from node `s`? | SCC condensation: the source component must reach all | |
| Make the graph strongly connected with fewest added edges | condense, then `max(sources, sinks)` | |
| Network with minimum single failures | bridges (edges), articulation points (nodes) | |
| Reconstruct a path using all edges | Hierholzer with sorted adjacency for lexicographic order | |

**Worked derivation: tree distance queries.**
1. *Brute force:* walk both nodes up until they meet: `O(depth)` per query.
2. *Formula:* `dist(u, v) = depth[u] + depth[v] − 2·depth[lca(u, v)]`.
3. *Use the lifting LCA.*

```python
def tree_distance(up, depth, u, v):
    w = lca(up, depth, u, v)
    return depth[u] + depth[v] - 2 * depth[w]

assert tree_distance(up, depth, 6, 4) == 3              # 6 -> 3 -> 1 -> 4
assert tree_distance(up, depth, 5, 6) == 5              # 5 -> 2 -> 0 -> 1 -> 3 -> 6
assert tree_distance(up, depth, 3, 3) == 0
```

**Worked derivation: ancestor tests with entry and exit times.**
1. *Run one DFS.* Record `tin[v]` on entry and `tout[v]` after all descendants.
2. *`u` is an ancestor of `v` iff `tin[u] ≤ tin[v] < tout[u]`:* the subtree of `u` is exactly the nodes entered in that time interval.

```python
def euler_times(n, children, root=0):
    tin, tout, timer = [0] * n, [0] * n, 0
    stack = [(root, 0)]
    while stack:
        u, i = stack.pop()
        if i == 0:
            tin[u] = timer
            timer += 1
        if i < len(children[u]):
            stack.append((u, i + 1))
            stack.append((children[u][i], 0))
        else:
            tout[u] = timer
    return tin, tout

children = [[1, 2], [3, 4], [5], [6], [], [], []]
tin, tout = euler_times(7, children)
def is_ancestor(u, v):
    return tin[u] <= tin[v] < tout[u]

assert is_ancestor(0, 6) and is_ancestor(1, 6) and is_ancestor(3, 6)
assert not is_ancestor(2, 6) and not is_ancestor(6, 3)
assert is_ancestor(5, 5)                                # a node is its own ancestor here
```

**Worked derivation: Reconstruct Itinerary (Euler path, lexicographically smallest).**
1. *Every ticket must be used once:* an Euler path from `JFK`.
2. *Hierholzer with a min-heap per airport* so the smallest destination is tried first; output in **reverse** of pop order.

```python
import heapq
from collections import defaultdict

def find_itinerary(tickets):
    graph = defaultdict(list)
    for src, dst in tickets:
        heapq.heappush(graph[src], dst)
    route, stack = [], ["JFK"]
    while stack:
        while graph[stack[-1]]:
            stack.append(heapq.heappop(graph[stack[-1]]))
        route.append(stack.pop())
    return route[::-1]

assert find_itinerary([["MUC", "LHR"], ["JFK", "MUC"], ["SFO", "SJC"], ["LHR", "SFO"]]) == ["JFK", "MUC", "LHR", "SFO", "SJC"]
assert find_itinerary([["JFK", "SFO"], ["JFK", "ATL"], ["SFO", "ATL"], ["ATL", "JFK"], ["ATL", "SFO"]]) == ["JFK", "ATL", "JFK", "SFO", "ATL", "SFO"]
```

The second case is why a plain greedy "go to the smallest" fails: from `JFK` the smallest is `ATL`, then `ATL → JFK` (smaller than `SFO`), then `JFK → SFO`, `SFO → ATL`, `ATL → SFO`. Hierholzer's stuck-and-splice step handles dead ends by placing them at the end.

**Worked derivation: Critical Connections in a Network.** That is `find_bridges` exactly: the answer is the list of bridges.

```python
assert find_bridges(4, [(0, 1), (1, 2), (2, 0), (1, 3)]) == [[1, 3]]
```

**Worked derivation: articulation points (nodes whose removal disconnects).**
1. *Same `tin`/`low`.* For a non-root `u` with child `v`: if `low[v] >= tin[u]`, removing `u` cuts `v`'s subtree off, so `u` is an articulation point.
2. *The root* is one iff it has at least two DFS children.

```python
def articulation_points(n, edges):
    graph = [[] for _ in range(n)]
    for u, v in edges:
        graph[u].append(v)
        graph[v].append(u)
    tin = [-1] * n
    low = [0] * n
    result = set()
    timer = 0
    for root in range(n):
        if tin[root] != -1:
            continue
        tin[root] = low[root] = timer
        timer += 1
        root_children = 0
        stack = [(root, -1, 0)]
        while stack:
            u, p, i = stack.pop()
            if i < len(graph[u]):
                stack.append((u, p, i + 1))
                w = graph[u][i]
                if w == p:
                    continue
                if tin[w] == -1:
                    tin[w] = low[w] = timer
                    timer += 1
                    if u == root:
                        root_children += 1
                    stack.append((w, u, 0))
                else:
                    low[u] = min(low[u], tin[w])
            elif stack:
                parent = stack[-1][0]
                low[parent] = min(low[parent], low[u])
                if parent != root and low[u] >= tin[parent]:
                    result.add(parent)
        if root_children >= 2:
            result.add(root)
    return sorted(result)

assert articulation_points(5, [(0, 1), (1, 2), (2, 0), (1, 3), (3, 4)]) == [1, 3]
assert articulation_points(3, [(0, 1), (1, 2), (2, 0)]) == []
assert articulation_points(3, [(0, 1), (0, 2)]) == [0]
```

(This version skips the parent **node**, so it is only correct for simple graphs without parallel edges. For multigraphs skip by edge index as in `find_bridges`.)

**Worked derivation: condensation and "make the graph strongly connected".**
1. *Compute SCCs, contract each to a node.* The result is a DAG.
2. *Count components with in-degree 0 (sources) and out-degree 0 (sinks).*
3. *If there is more than one component, the fewest edges to add is `max(sources, sinks)`;* if one component, 0.

```python
def edges_to_make_strongly_connected(n, edges):
    count, comp = scc_kosaraju(n, edges)
    if count == 1:
        return 0
    has_in = [False] * count
    has_out = [False] * count
    for u, v in edges:
        if comp[u] != comp[v]:
            has_out[comp[u]] = True
            has_in[comp[v]] = True
    sources = sum(1 for c in range(count) if not has_in[c])
    sinks = sum(1 for c in range(count) if not has_out[c])
    return max(sources, sinks)

assert edges_to_make_strongly_connected(4, [(0, 1), (1, 2), (2, 0), (2, 3)]) == 1
assert edges_to_make_strongly_connected(3, [(0, 1), (1, 2), (2, 0)]) == 0
assert edges_to_make_strongly_connected(4, [(0, 1), (2, 3)]) == 2
```

#### 5.10 The families

| Family | Tool | Examples |
|---|---|---|
| **Ancestors** | binary lifting | Kth Ancestor of a Tree Node, LCA queries |
| **Tree distances** | LCA + depth | Distance Between Nodes in a Tree, path max/min |
| **Subtree questions** | Euler times | is-ancestor, subtree sums via a Fenwick tree over `tin` |
| **Directed cycles / clusters** | SCC | Strongly Connected Components, condensation DP, 2-SAT |
| **Network failures** | bridges, articulation points | Critical Connections, Minimum Days to Disconnect an Island |
| **Walk every edge** | Euler path | Reconstruct Itinerary, Valid Arrangement of Pairs, Cracking the Safe |
| **Tree diameter / centers** | two BFS, rerooting | Tree Diameter, Sum of Distances in Tree |

#### 5.11 Reductions

**"Path max on a tree"** → lifting table with `mx[k][v]` = max edge on the `2ᵏ` jump.

**"2-SAT"** → implication graph on `2n` literals; SCC; unsatisfiable iff `x` and `¬x` share a component.

**"Number of nodes in the subtree of `v`"** → DFS sizes, or `tout − tin`.

**"Is the graph a single cycle through all edges?"** → connected and every degree is 2.

**"Diameter of a tree"** → BFS from any node to the farthest `a`, BFS from `a` to the farthest `b`; `dist(a, b)`.

---

### Part C: Practice

#### 5.12 Worked problems with the thinking written out

**Problem 1: Kth Ancestor of a Tree Node.** *`TreeAncestor(n, parent)` and `getKthAncestor(node, k)`.* The lifting table with `-1` for "none".

```python
class TreeAncestor:
    def __init__(self, n, parent):
        self.up = build_lifting(parent)

    def get_kth_ancestor(self, node, k):
        return kth_ancestor(self.up, node, k)

ta = TreeAncestor(7, [-1, 0, 0, 1, 2, 2, 3])
assert ta.get_kth_ancestor(3, 1) == 1
assert ta.get_kth_ancestor(5, 2) == 0
assert ta.get_kth_ancestor(6, 3) == 0
assert ta.get_kth_ancestor(6, 4) == -1
```

**Problem 2: Critical Connections.** *Return all connections that, if removed, disconnect some servers.* `find_bridges`.

**Problem 3: Number of Provinces vs Strongly Connected.** *Which tool?* Undirected "provinces" are union-find components. If the roads are one-way, "groups where everyone reaches everyone" is SCC. **Same words, different tool: ask whether the graph is directed.**

```python
count, comp = scc_kosaraju(4, [(0, 1), (1, 0), (2, 3)])
assert count == 3                                       # {0,1}, {2}, {3}
```

**Problem 4: Sum of Distances in Tree (rerooting).** *For every node, the sum of distances to all others.*
1. *Brute force:* BFS from each node, `O(n²)`.
2. *Compute the answer for the root* (`ans[0]` = sum of depths) and subtree sizes `size[v]`.
3. *Move the root from parent `p` to child `c`:* the `size[c]` nodes in `c`'s subtree get 1 closer, the other `n − size[c]` get 1 farther: `ans[c] = ans[p] − size[c] + (n − size[c])`.

```python
def sum_of_distances(n, edges):
    graph = [[] for _ in range(n)]
    for u, v in edges:
        graph[u].append(v)
        graph[v].append(u)
    parent = [-1] * n
    order = [0]
    for u in order:                                     # BFS order; the list grows as we iterate
        for w in graph[u]:
            if w != parent[u]:
                parent[w] = u
                order.append(w)
    size = [1] * n
    ans = [0] * n
    depth = [0] * n
    for u in order[1:]:
        depth[u] = depth[parent[u]] + 1
    for u in reversed(order[1:]):
        size[parent[u]] += size[u]
    ans[0] = sum(depth)
    for u in order[1:]:
        ans[u] = ans[parent[u]] - size[u] + (n - size[u])
    return ans

assert sum_of_distances(6, [(0, 1), (0, 2), (2, 3), (2, 4), (2, 5)]) == [8, 12, 6, 10, 10, 10]
assert sum_of_distances(1, []) == [0]
assert sum_of_distances(2, [(0, 1)]) == [1, 1]
```

Check `ans[1]`: `ans[0] = 8`, `size[1] = 1`, so `8 − 1 + 5 = 12`. ✔

#### 5.13 Variations to try

| Variation | What changes |
|---|---|
| LCA when the tree is given as edges, not parents | root it with a BFS first |
| Minimum edge on the path between two nodes | add a `min` per lifting entry |
| Count SCCs by Tarjan (one pass) | same result; one DFS with a stack and `low` |
| Bridge-tree (contract the 2-edge-connected components) | each bridge connects two components; the result is a tree |
| Euler path in an undirected graph | check 0 or 2 odd-degree nodes; mark each undirected edge used when taken |

#### 5.14 Common mistakes

| Mistake | Failing input | Fix |
|---|---|---|
| Recursive DFS on deep graphs | a path of `10⁵` nodes | iterative with an explicit stack |
| Not skipping the parent edge in bridges | every tree edge looks like it is on a cycle | skip the arrival **edge index** |
| Bridge test with `>=` | triangle with a tail | bridges use `>`; articulation points use `>=` |
| Lifting table with the root's parent as itself | `kth_ancestor` beyond the root returns the root | use `-1` and check |
| Building `up[k]` before `up[k − 1]` is complete | wrong answers | loop `k` upward |
| Kosaraju second pass in the wrong order | components merge | process nodes in **decreasing** finish time |
| Euler path emitted in forward pop order | reversed itinerary | reverse the popped list |
| Treating an undirected graph as directed for SCC | every edge needs both directions | SCC is for directed; use union-find for undirected |

#### 5.15 Drills

**Predict.** For `parent = [-1, 0, 0, 1, 1, 2, 3]`, what is `up[1]`? *(`[-1, -1, -1, 0, 0, 0, 1]`: the grandparent of each node.)*

**Predict.** Number of SCCs of `0→1, 1→2, 2→3`. *(4: no cycles, every node alone.)*

**Spot the bug.**

```python
def lca_bad(up, depth, u, v):
    while depth[u] > depth[v]:
        u = up[0][u]
    while depth[v] > depth[u]:
        v = up[0][v]
    while u != v:
        u, v = up[0][u], up[0][v]
    return u
```

*(Correct but `O(depth)` per query: on a path graph with `10⁵` nodes and `10⁵` queries it does `10¹⁰` steps. Use the lifting jumps.)*

**Rearrange (Parsons).** Order the lifting step: `up.append([...])`, `for k in range(1, levels):`, `prev = up[-1]`. *(`for`, `prev = up[-1]`, `up.append`.)*

#### 5.16 Exercises (with answers)

1. **Tree Diameter.** *(Two BFS passes: farthest from any node, then farthest from that.)*
2. **Minimum Number of Days to Disconnect an Island.** *(Answer is 0, 1 or 2; check 0 by counting islands, 1 by removing each land cell, else 2.)*
3. **Valid Arrangement of Pairs.** *(Euler path in a directed graph; start at the node with out − in = 1.)*
4. **Course Schedule with cycles removed.** *(SCC, then DP on the condensation DAG.)*
5. **Cracking the Safe.** *(An Euler circuit on the de Bruijn graph of `n − 1` digits.)*
6. **Maximum edge on the path between two nodes (many queries).** *(Lifting with a `mx` table.)*

#### 5.17 Interview Q&A

- **Q: How do you find the LCA fast for many queries?** Binary lifting: `O(n log n)` build, `O(log n)` per query.
- **Q: Define a bridge and how you find it.** An edge on no cycle; DFS with discovery times and low-links; `low[v] > tin[u]`.
- **Q: What is an SCC and how do you compute it?** A maximal set of nodes that all reach each other; Kosaraju or Tarjan in `O(V + E)`.
- **Q: When does an Euler circuit exist?** Connected (ignoring isolated nodes) and every node has even degree (undirected), or in-degree equals out-degree (directed).
- **Q: Why iterative DFS in Python?** The recursion limit; deep graphs crash recursive versions.
- **Q: Bridge versus articulation point?** Bridge: an **edge** whose removal disconnects; articulation point: a **node**.

#### 5.18 The basic-to-advanced ladder

| Level | Problem | Idea | Key question |
|---|---|---|---|
| 1 | Is node `u` an ancestor of `v` | entry/exit times | "Is `v` inside `u`'s time interval?" |
| 2 | Tree Diameter | two BFS | "Is the farthest node an endpoint?" |
| 3 | Kth Ancestor | binary lifting | "Which bits of `k` are set?" |
| 4 | LCA of two nodes | lifting, equalize depths | "Jump while ancestors differ?" |
| 5 | Distance in a tree | `d(u) + d(v) − 2 d(lca)` | "Where do the paths meet?" |
| 6 | Sum of Distances in Tree | rerooting | "What changes when the root moves one edge?" |
| 7 | Critical Connections | bridges | "Can the subtree climb back?" |
| 8 | SCC / Condensation | Kosaraju | "Reverse graph, decreasing finish?" |
| 9 | Reconstruct Itinerary | Hierholzer + heap | "Where do dead ends go?" |
| 10 | Make graph strongly connected | condensation sources/sinks | "How many roots and leaves in the DAG?" |

#### 5.19 Pattern card and problem list

| Part | Content |
|---|---|
| **Signal** | many tree queries; "reach each other"; "critical"; "every edge once" |
| **Idea** | DFS plus bookkeeping: jump table, finish order, `low`, degree pointers |
| **Template** | iterative DFS `stack = [(u, i)]` with a neighbor index |
| **Invariant** | `low[v]` = smallest `tin` reachable from `v`'s subtree with one back edge |
| **Traps** | recursion limit; parent-edge skip; `>` vs `>=`; order of Kosaraju pass; reversed Euler output |

| Problem | Difficulty | Hint 1 | Hint 2 |
|---|---|---|---|
| Kth Ancestor of a Tree Node | hard | `up[k][v]` | bits of `k` |
| Critical Connections in a Network | hard | `tin` and `low` | `low[v] > tin[u]` |
| Reconstruct Itinerary | hard | Hierholzer | min-heap, reverse |
| Sum of Distances in Tree | hard | rerooting | `ans[c] = ans[p] − size + (n − size)` |
| Validate Euler path existence | medium | degrees | connectivity |
| Minimum Number of Days to Disconnect Island | hard | answer ≤ 2 | try removing each cell |
| Course Schedule IV with cycles | hard | SCC | DP on the DAG |
| Cracking the Safe | hard | de Bruijn | Euler circuit |

#### 5.20 Recall quiz (close the book)

1. State the recurrence for the lifting table and its cost.
2. Walk through the LCA algorithm in three steps.
3. Why does Kosaraju's second pass use the reversed graph in decreasing finish order?
4. State the bridge condition and the articulation-point condition.
5. When does an Euler circuit exist in a directed graph?
6. Why do we use an explicit stack for DFS in Python?

#### 5.21 Recap

- **Binary lifting:** `up[k][v] = up[k−1][up[k−1][v]]`; k-th ancestor from the bits of `k`; LCA by equalizing depths then jumping while ancestors differ.
- **SCC:** DFS finish order, then DFS on the reversed graph; the components come out in topological order.
- **Bridges:** `low[v] > tin[u]`; **articulation points:** `low[v] >= tin[u]` (root: ≥ 2 children).
- **Euler path:** degree conditions + Hierholzer; output in reverse pop order.
- **Write graph DFS iteratively in Python.**

---

## Chapter 6: String algorithms: KMP, Z, hashing and Manacher

**How to read this chapter.** Finding a pattern of length `m` inside a text of length `n` by trying every start costs `O(n·m)`. This chapter gives four ways to do it, or related jobs, in `O(n + m)`: the **prefix function (KMP)**, the **Z-function**, **rolling hashes**, and **Manacher's algorithm** for palindromes. All four rest on one idea: **do not throw away what a partial match already told you**. **Part A** builds KMP from the question "after a mismatch, how far back must I go?", then shows the Z-function and hashing as two other answers to the same question. **Part B** says which to use and where each breaks. **Part C** is practice.

---

### Part A: Understand the tool

#### 6.1 What problem does this solve?

- Does the word `"abab"` occur in a long log? Where?
- What is the shortest string that, repeated, builds a given string?
- How many distinct substrings does a string have?
- Find the longest palindromic substring in `O(n)`.
- Compare two long substrings in `O(1)` after preprocessing.

Brute force compares at every start: `O(n·m)`, and `10¹⁰` for two strings of `10⁵`. After a mismatch it forgets everything it learned.

In one sentence: *when a match fails after `j` characters, the text already contains the first `j` characters of the pattern, so the pattern's own structure tells you the next place a match could start.*

#### 6.2 Try it first

Fifteen minutes, with a pencil.

> **Warm-up A.** Pattern `"abababc"`. For each prefix of the pattern (`"a"`, `"ab"`, `"aba"`, ...), find the longest **proper** prefix that is also a suffix of that prefix. Write the lengths in a row. For `"abab"` the answer is 2 (`"ab"`).
>
> **Warm-up B.** Text `"abababab"`, pattern `"ababc"`. Match left to right. When the `c` fails at text position 4, the text has just matched `"abab"`. Without re-reading the text, where can the pattern restart? Which row of your warm-up A table tells you?
>
> **Warm-up C.** Compute the hash of `"ab"` as `a·31 + b` with `a = 1`, `b = 2`. Then slide the window over `"abc"`: compute the hash of `"bc"` from the hash of `"ab"` **without** re-reading both letters. Which operations did you use?

#### 6.3 Building the idea from nothing

##### Step 1: The prefix function (Warm-up A)

`pi[i]` = the length of the longest **proper** prefix of `s[0..i]` that is also a suffix of `s[0..i]`.

```
s  = a b a b a b c
pi = 0 0 1 2 3 4 0
```

`"ababab"` has border `"abab"` (length 4), so `pi[5] = 4`. `"abababc"` has none, so `pi[6] = 0`.

**Computing it in `O(m)`.** Keep `k = pi[i − 1]`, the length of the current border. To extend to `s[i]`: if `s[i] == s[k]`, the border grows by 1. If not, **fall back** to the next shorter border, which is `pi[k − 1]`, and try again. Never move backward in `i`.

```python
def prefix_function(s):
    pi = [0] * len(s)
    k = 0
    for i in range(1, len(s)):
        while k and s[i] != s[k]:
            k = pi[k - 1]                              # fall back to the next shorter border
        if s[i] == s[k]:
            k += 1
        pi[i] = k
    return pi

assert prefix_function("abababc") == [0, 0, 1, 2, 3, 4, 0]
assert prefix_function("aaaa") == [0, 1, 2, 3]
assert prefix_function("abcd") == [0, 0, 0, 0]
assert prefix_function("abab") == [0, 0, 1, 2]
```

**Why `O(m)`:** `k` rises by at most 1 per step, and each fall-back lowers it, so total fall-backs are at most total increases: `≤ m`.

**◆ Cover this. After matching `"abab"` and failing on the next character, where does KMP restart?** At pattern index `pi[3] = 2`: the pattern's first 2 characters `"ab"` are already matched (they are a suffix of what we matched).

##### Step 2: Searching with the prefix function (Warm-up B)

Match the pattern against the text with the same fall-back logic, using `pi` of the pattern. The text index never moves back.

```python
def kmp_search(text, pattern):
    """All start indices where pattern occurs in text."""
    if not pattern:
        return list(range(len(text) + 1))
    pi = prefix_function(pattern)
    result, k = [], 0
    for i, ch in enumerate(text):
        while k and ch != pattern[k]:
            k = pi[k - 1]
        if ch == pattern[k]:
            k += 1
        if k == len(pattern):
            result.append(i - k + 1)
            k = pi[k - 1]                              # keep going: overlapping matches
    return result

assert kmp_search("abababab", "abab") == [0, 2, 4]
assert kmp_search("abababab", "ababc") == []
assert kmp_search("aaaa", "aa") == [0, 1, 2]
assert kmp_search("hello", "l") == [2, 3]
```

Another way to see the same thing: compute `prefix_function(pattern + "#" + text)`; every position with `pi == len(pattern)` is a match end. The separator `#` must not appear in either string.

##### Step 3: The Z-function

`z[i]` = the length of the longest common prefix of `s` and `s[i:]`. For `"aabxaab"`: `z = [7, 1, 0, 0, 3, 1, 0]` (conventionally `z[0] = n`, or 0).

To compute it in `O(n)`, keep a window `[l, r)` = the rightmost segment known to match a prefix of `s`. For a new `i` inside the window, `z[i]` starts from `min(r − i, z[i − l])`, because the window is a copy of the prefix. Then extend by direct comparison only beyond `r`.

```python
def z_function(s):
    n = len(s)
    z = [0] * n
    if n:
        z[0] = n
    l = r = 0
    for i in range(1, n):
        if i < r:
            z[i] = min(r - i, z[i - l])               # reuse what the window already tells us
        while i + z[i] < n and s[z[i]] == s[i + z[i]]:
            z[i] += 1
        if i + z[i] > r:
            l, r = i, i + z[i]
    return z

assert z_function("aabxaab") == [7, 1, 0, 0, 3, 1, 0]
assert z_function("aaaa") == [4, 3, 2, 1]
assert z_function("abc") == [3, 0, 0]
```

To search, compute `z_function(pattern + "#" + text)`; positions with `z == len(pattern)` are matches.

**Prefix function or Z?** Equivalent in power. The prefix function answers "borders" (period, repeat) naturally; Z answers "how long does the suffix starting at `i` match the whole string".

##### Step 4: Rolling hash (Warm-up C)

Treat a string as a number in base `B` modulo a large prime `M`: `h(s) = Σ s[i]·B^(len−1−i) mod M`. Sliding the window one step right:

```
h(new) = (h(old) − s[left]·B^(len−1)) · B + s[right+1]   (mod M)
```

Remove the leftmost digit, shift, add the new digit: `O(1)`. With **prefix hashes** `H[i]` of `s[:i]`, any substring's hash is `H[r] − H[l]·B^(r−l)`, so any two substrings compare in `O(1)`.

```python
import random

class StringHash:
    MOD = (1 << 61) - 1                                # a Mersenne prime
    BASE = random.randrange(10 ** 5, 10 ** 9)           # random base resists anti-hash tests

    def __init__(self, s):
        M, B = self.MOD, self.BASE
        n = len(s)
        self.h = [0] * (n + 1)
        self.pw = [1] * (n + 1)
        for i, ch in enumerate(s):
            self.h[i + 1] = (self.h[i] * B + ord(ch)) % M
            self.pw[i + 1] = self.pw[i] * B % M

    def get(self, left, right):                         # hash of s[left:right]
        return (self.h[right] - self.h[left] * self.pw[right - left]) % self.MOD

sh = StringHash("abcabc")
assert sh.get(0, 3) == sh.get(3, 6)                    # "abc" == "abc"
assert sh.get(0, 2) != sh.get(1, 3)                    # "ab" vs "bc"
assert sh.get(2, 2) == 0                               # empty substring
```

Equal hashes **do not prove** equal strings (a **collision**). With a 61-bit modulus and a random base, the chance for a single comparison is about `n / 2⁶¹`, which is negligible. Equal strings always have equal hashes.

##### Step 5: Palindromes and Manacher

Expanding around every center is `O(n²)` worst case (`"aaaa…"`). **Manacher** reuses the mirror: inside a known palindrome with center `c` and right edge `r`, the radius at position `i` is at least `min(r − i, radius at the mirror 2c − i)`. Only extend beyond `r`. Insert separators (`#`) between characters so odd and even palindromes are handled uniformly.

```python
def manacher(s):
    """Return the longest palindromic substring."""
    t = "#" + "#".join(s) + "#"
    n = len(t)
    radius = [0] * n
    center = right = 0
    for i in range(n):
        if i < right:
            radius[i] = min(right - i, radius[2 * center - i])
        while (i - radius[i] - 1 >= 0 and i + radius[i] + 1 < n
               and t[i - radius[i] - 1] == t[i + radius[i] + 1]):
            radius[i] += 1
        if i + radius[i] > right:
            center, right = i, i + radius[i]
    best = max(range(n), key=lambda i: radius[i])
    start = (best - radius[best]) // 2
    return s[start:start + radius[best]]

assert manacher("babad") in ("bab", "aba")
assert manacher("cbbd") == "bb"
assert manacher("a") == "a"
assert manacher("forgeeksskeegfor") == "geeksskeeg"
```

In `t`, a palindrome of radius `r` centered at `i` corresponds to a palindrome of length `r` in `s`, starting at `(i − r) // 2`.

> **The idea in plain words.** Every method reuses the work already done: KMP and Z use the pattern's own prefix structure, hashing turns a substring into a number that can slide, and Manacher uses the mirror image inside a palindrome.

**One picture.** KMP is like reading a word on a long train: when you stumble, you do not walk back to the start of the carriage; you step back only as far as the repeated part of the word allows.

#### 6.4 The tool: the recipe

1. **Say what you need:** one pattern in one text (KMP/Z); many substring comparisons (hash); palindromes (Manacher); repeats and periods (prefix function); many patterns (trie or Aho-Corasick, Book 4).
2. **Choose a separator** when concatenating pattern and text (`#`, or a character outside the alphabet).
3. **For hashing:** a 61-bit prime modulus (or two moduli), a **random base**, and prefix hashes with powers.
4. **Test** against `str.find` or a naive loop on random small strings over a tiny alphabet (`"ab"`), where borders and collisions are frequent.

#### 6.5 Why it is correct

**KMP.** At any moment `k` is the length of the longest prefix of the pattern that is a suffix of the text read so far. After a mismatch, the next candidate is the longest **border** of the matched part: that is `pi[k − 1]`, and shorter borders come from iterating it. No candidate between is skipped because a match starting there would imply a longer border.

**Z.** If `i` is inside the window `[l, r)`, then `s[i..r)` equals `s[i − l .. r − l)`, so `z[i]` starts at least at `min(r − i, z[i − l])`. Direct comparisons happen only past `r`, and `r` never moves left: `O(n)` in total.

**Hash.** Two equal strings give equal polynomials. For different strings the difference is a non-zero polynomial of degree `< n`, which has at most `n − 1` roots modulo a prime, so a random base hits one with probability at most `n / M`.

**Manacher.** Mirroring inside a palindrome is exact (the mirrored radius is already known) up to the boundary; the right edge `r` only moves right, so total extension work is `O(n)`.

#### 6.6 What it costs

| Tool | Time | Space |
|---|---|---|
| Naive search | `O(n·m)` | `O(1)` |
| Prefix function / KMP | `O(n + m)` | `O(m)` |
| Z-function | `O(n + m)` | `O(n + m)` |
| Prefix hashes | `O(n)` build, `O(1)` compare | `O(n)` |
| Manacher | `O(n)` | `O(n)` |
| Suffix array (beyond this book) | `O(n log n)` | `O(n)` |

---

### Part B: Use the tool

#### 6.7 When to use it: three questions

1. **Is the question about borders, periods, repeats, or "the pattern appears"?** Prefix function or Z.
2. **Do I need to compare many pairs of substrings, or check "does this appear twice"?** Hashing.
3. **Is it about palindromes (longest, count)?** Manacher, or expand-around-center if `n` is small.

**Words:** "occurrence", "find all", "shortest repeating unit", "period", "prefix that is also a suffix", "longest happy prefix", "rotation", "palindromic substring", "duplicate substring", "compare substrings fast", "binary search on the length".

#### 6.8 When NOT to use it

| Situation | Why it fails | Use instead |
|---|---|---|
| One search in a short text | the setup is longer than `str.find` | Python's `in` / `find` (fast C code) |
| Many patterns at once | KMP handles one | Aho-Corasick or a trie (Book 4) |
| Approximate matching (edit distance ≤ `k`) | borders need exact matches | DP (Book 6) |
| Hashing when an adversary can pick the input and your base is fixed | collisions can be built | random base + 61-bit modulus |
| Strings over huge alphabets of integers | `ord` is irrelevant; the algorithms still work, but check the separator | use a sentinel outside the value range |
| Lexicographic questions over all suffixes | needs sorting suffixes | suffix array / automaton |

**Breaking input for the naive hash `sum(ord(c))`:** `"ab"` and `"ba"` have the same sum. A polynomial hash with a base separates them; a fixed small modulus with adversarial input does not.

#### 6.9 The key design skill: translating the question into borders or hashes

| Question | Translation |
|---|---|
| Shortest string whose repetition gives `s` | `p = n − pi[n − 1]`; if `n % p == 0` the unit is `s[:p]`, else `s` itself |
| Longest prefix that is also a suffix (not whole) | `pi[n − 1]` |
| Is `t` a rotation of `s`? | `len(s) == len(t)` and `t in s + s` |
| Shortest palindrome by adding chars in front | longest palindromic **prefix** via `pi` of `s + "#" + reverse(s)` |
| Count occurrences of `p` in `t` | matches from KMP |
| Do two substrings of `s` match? | `hash.get(a, b) == hash.get(c, d)` |
| Longest repeated substring | binary search on the length; check duplicates with a set of hashes |
| Number of distinct substrings | `n(n+1)/2 − Σ LCP` (suffix array), or hashing with a set for small `n` |
| Longest palindromic substring | Manacher |

**Worked derivation: Repeated Substring Pattern.** *Is `s` made by repeating a shorter string?*
1. *Brute force:* try each divisor length `p` of `n` and test. `O(n · d(n))`.
2. *Border insight:* if `s` has period `p` then `s[p:]` equals `s[:n − p]`, i.e. a border of length `n − p`. The **smallest** period is `n − pi[n − 1]`.
3. *It is a repetition iff that period divides `n` and is less than `n`.*

```python
def repeated_substring_pattern(s):
    n = len(s)
    if n == 0:
        return False
    p = n - prefix_function(s)[-1]
    return p < n and n % p == 0

assert repeated_substring_pattern("abab") is True
assert repeated_substring_pattern("aba") is False
assert repeated_substring_pattern("abcabcabcabc") is True
assert repeated_substring_pattern("a") is False
assert repeated_substring_pattern("aabaab") is True
```

For `"aba"`, `pi[-1] = 1`, period `2`, `3 % 2 != 0`, so no. The doubling trick `s in (s + s)[1:-1]` also works.

**Worked derivation: Shortest Palindrome (add characters only at the front).**
1. *We want the longest prefix of `s` that is already a palindrome.* The rest, reversed, goes in front.
2. *Build `t = s + "#" + reversed(s)`.* The prefix function's last value is the longest prefix of `s` that equals a suffix of `reversed(s)`, i.e. a **palindromic prefix**.

```python
def shortest_palindrome(s):
    if not s:
        return s
    t = s + "#" + s[::-1]
    longest = prefix_function(t)[-1]
    return s[longest:][::-1] + s

assert shortest_palindrome("aacecaaa") == "aaacecaaa"
assert shortest_palindrome("abcd") == "dcbabcd"
assert shortest_palindrome("a") == "a"
assert shortest_palindrome("") == ""
```

**Worked derivation: Longest Duplicate Substring (binary search + hashing).**
1. *Monotonic:* if a duplicate of length `L` exists, one of length `L − 1` does too (trim a character). So binary search on `L` (Book 3).
2. *Check a given `L`:* hash all windows of length `L`; if one hash repeats, verify (or trust the 61-bit hash).

```python
def longest_duplicate_substring(s):
    sh = StringHash(s)
    n = len(s)

    def find(length):
        seen = {}
        for i in range(n - length + 1):
            h = sh.get(i, i + length)
            if h in seen and s[seen[h]:seen[h] + length] == s[i:i + length]:   # verify
                return i
            seen.setdefault(h, i)
        return -1

    lo, hi, best = 1, n - 1, ""
    while lo <= hi:
        mid = (lo + hi) // 2
        pos = find(mid)
        if pos != -1:
            best = s[pos:pos + mid]
            lo = mid + 1
        else:
            hi = mid - 1
    return best

assert longest_duplicate_substring("banana") == "ana"
assert longest_duplicate_substring("abcd") == ""
assert longest_duplicate_substring("aaaa") == "aaa"
```

Total `O(n log n)` expected. The verification makes the answer exact while keeping the hash for speed.

**Worked derivation: counting palindromic substrings with Manacher.** In the transformed string, a center with radius `r` contributes `(r + 1) // 2` palindromes.

```python
def count_palindromic_substrings(s):
    t = "#" + "#".join(s) + "#"
    n = len(t)
    radius = [0] * n
    center = right = 0
    total = 0
    for i in range(n):
        if i < right:
            radius[i] = min(right - i, radius[2 * center - i])
        while (i - radius[i] - 1 >= 0 and i + radius[i] + 1 < n
               and t[i - radius[i] - 1] == t[i + radius[i] + 1]):
            radius[i] += 1
        if i + radius[i] > right:
            center, right = i, i + radius[i]
        total += (radius[i] + 1) // 2
    return total

assert count_palindromic_substrings("abc") == 3
assert count_palindromic_substrings("aaa") == 6
assert count_palindromic_substrings("abba") == 6
```

**Worked derivation: all occurrences with the Z-function.**

```python
def z_search(text, pattern):
    combined = pattern + "\x00" + text                  # a separator that cannot occur
    z = z_function(combined)
    m = len(pattern)
    return [i - m - 1 for i in range(m + 1, len(combined)) if z[i] == m]

assert z_search("abababab", "abab") == [0, 2, 4]
assert z_search("aaaa", "aa") == [0, 1, 2]
assert z_search("xyz", "q") == []
```

#### 6.10 The families

| Family | Tool | Examples |
|---|---|---|
| **Pattern search** | KMP / Z | Find the Index of the First Occurrence, Count Occurrences |
| **Borders and periods** | prefix function | Repeated Substring Pattern, Longest Happy Prefix, Shortest Palindrome |
| **Rotation / equality** | string doubling, hashing | Rotate String, Isomorphic checks |
| **Substring comparison** | prefix hashes | Longest Duplicate Substring, Distinct Echo Substrings, Longest Common Subpath |
| **Palindromes** | Manacher, expand-around-center | Longest Palindromic Substring, Palindromic Substrings |
| **Many patterns** | trie / Aho-Corasick | Stream of Characters, Word Search II |
| **Suffix structures** | suffix array / automaton | Number of Distinct Substrings (beyond this book) |

#### 6.11 Reductions

**"Longest happy prefix"** = `s[:pi[-1]]`.

**"Rotate String"**: `len(a) == len(b) and b in a + a`.

**"Count distinct substrings of length `L`"** = size of the set of window hashes.

**"Longest common substring of two strings"** → binary search on length; hash windows of both; intersect the sets.

**"Palindromic prefix / suffix"** → prefix function on `s + "#" + reverse(s)`.

---

### Part C: Practice

#### 6.12 Worked problems with the thinking written out

**Problem 1: Find the Index of the First Occurrence.** *Return the first index of `needle` in `haystack`, or −1.*

```python
def str_str(haystack, needle):
    matches = kmp_search(haystack, needle)
    return matches[0] if matches else -1

assert str_str("sadbutsad", "sad") == 0
assert str_str("leetcode", "leeto") == -1
assert str_str("a", "") == 0
```

In real code use `haystack.find(needle)`. Know KMP for interviews and for problems that need the **structure**, not just the search.

**Problem 2: Longest Happy Prefix.** *The longest non-empty prefix that is also a suffix, not the whole string.*

```python
def longest_prefix(s):
    return s[:prefix_function(s)[-1]]

assert longest_prefix("level") == "l"
assert longest_prefix("ababab") == "abab"
assert longest_prefix("abc") == ""
```

**Problem 3: Distinct Echo Substrings.** *Count distinct non-empty substrings of the form `a + a`.* Brute force with hashing: for each even length `2L` and start `i`, compare the halves with `get`, add the hash to a set.

```python
def distinct_echo_substrings(s):
    sh = StringHash(s)
    n = len(s)
    seen = set()
    for length in range(1, n // 2 + 1):
        for i in range(n - 2 * length + 1):
            if sh.get(i, i + length) == sh.get(i + length, i + 2 * length):
                seen.add(sh.get(i, i + 2 * length))
    return len(seen)

assert distinct_echo_substrings("abcabcabc") == 3       # "abcabc", "bcabca", "cabcab"
assert distinct_echo_substrings("leetcodeleetcode") == 2   # "ee", "leetcodeleetcode"
```

`O(n²)` pairs with `O(1)` comparisons each: fine for `n ≤ 2000`.

**Problem 4: Longest Palindromic Substring.** *Manacher above gives `O(n)`.* For interviews, "expand around each center" (`O(n²)`, simple) is usually acceptable; mention Manacher as the improvement.

```python
def longest_palindrome_expand(s):
    best = ""
    for center in range(2 * len(s) - 1):
        l, r = center // 2, center // 2 + center % 2
        while l >= 0 and r < len(s) and s[l] == s[r]:
            l -= 1
            r += 1
        if r - l - 1 > len(best):
            best = s[l + 1:r]
    return best

assert longest_palindrome_expand("babad") in ("bab", "aba")
assert longest_palindrome_expand("cbbd") == "bb"
assert all(len(longest_palindrome_expand(t)) == len(manacher(t)) for t in ("abacdfgdcaba", "aaaa", "abc", "xabax"))
```

#### 6.13 Variations to try

| Variation | What changes |
|---|---|
| Count occurrences of a pattern with wildcards | FFT or bitset methods (beyond this book) |
| Pattern search in a 2D grid | hash rows, then columns (Rabin-Karp 2D) |
| Longest common prefix of every suffix with the string | the Z-function |
| Minimum rotation (lexicographically smallest) | Booth's algorithm, or the doubled-string trick with two pointers |
| Compare cyclic strings | double and use the prefix function |

#### 6.14 Common mistakes

| Mistake | Failing input | Fix |
|---|---|---|
| Falling back with `k = k − 1` instead of `pi[k − 1]` | `"aabaaab"` | use the prefix table |
| Not resetting `k = pi[k − 1]` after a full match | overlapping matches in `"aaaa"` | continue from the border |
| Concatenating without a separator | pattern `"ab"`, text `"ab"` can match across the boundary | `pattern + "#" + text` |
| Separator that appears in the strings | text containing `#` | use `"\x00"` or an out-of-alphabet value |
| Hash with a small modulus and fixed base | adversarial inputs | 61-bit prime, random base |
| Subtraction going negative in hashes | language-specific | `% MOD` (Python is safe) |
| Trusting a hash match without checking when correctness is critical | collisions | verify the strings on a match |
| Manacher without separators | even palindromes missed | insert `#` between characters |

#### 6.15 Drills

**Predict.** `prefix_function("aabaaab")`. *(`[0, 1, 0, 1, 2, 2, 3]`.)*

**Predict.** `z_function("abacaba")`. *(`[7, 0, 1, 0, 3, 0, 1]`.)*

**Spot the bug.**

```python
def prefix_function_bad(s):
    pi = [0] * len(s)
    for i in range(1, len(s)):
        k = pi[i - 1]
        if s[i] == s[k]:
            pi[i] = k + 1
    return pi
```

*(No fall-back loop. For `"aabaaab"`, at `i = 5` (`a`), `k = pi[4] = 2` and `s[2] = 'b' != 'a'`, so it leaves `pi[5] = 0`. The right answer is 2: fall back to `k = pi[1] = 1`, where `s[1] = 'a'` matches, giving 2.)*

**Rearrange (Parsons).** Order the body of the prefix function loop: `k = pi[k - 1]`, `while k and s[i] != s[k]:`, `pi[i] = k`, `if s[i] == s[k]:`, `k += 1`. *(`while`, fall-back, `if`, `k += 1`, `pi[i] = k`.)*

#### 6.16 Exercises (with answers)

1. **Rotate String.** *(`len(a) == len(b) and b in a + a`.)*
2. **Count the number of times each prefix occurs in the string.** *(From `pi`: count `pi` values and propagate: `cnt[pi[i − 1]] += cnt[i]` from the end.)*
3. **Longest Common Subpath.** *(Binary search on length; set of rolling hashes per path; intersect.)*
4. **Palindrome Pairs.** *(Hash map of reversed words plus checking palindromic prefixes and suffixes.)*
5. **Minimum characters to append to make a string a palindrome.** *(Longest palindromic suffix via the prefix function on `reverse(s) + "#" + s`.)*
6. **Check if two strings are anagrams after one rotation.** *(Sort and compare, plus `b in a + a` for a pure rotation.)*

#### 6.17 Interview Q&A

- **Q: What does the prefix function store?** For each prefix, the length of its longest proper prefix that is also a suffix.
- **Q: Why is KMP linear?** The matched length rises by at most 1 per character, and every fall-back lowers it, so total fall-backs are bounded by total increases.
- **Q: KMP vs Z vs hashing?** KMP/Z are deterministic and exact; hashing is probabilistic but compares **any** substrings in `O(1)`.
- **Q: How do you make hashing safe?** Large prime modulus, random base, and verify on match if needed.
- **Q: Longest palindromic substring?** Expand around centers `O(n²)`; Manacher `O(n)`.
- **Q: How do you test rotations?** `b in a + a`.

#### 6.18 The basic-to-advanced ladder

| Level | Problem | Idea | Key question |
|---|---|---|---|
| 1 | Rotate String | double the string | "Is every rotation inside `s + s`?" |
| 2 | Valid Palindrome | two pointers | "Do both ends match?" |
| 3 | Find the First Occurrence | KMP | "Where can I restart after a mismatch?" |
| 4 | Longest Happy Prefix | `pi[-1]` | "Longest border?" |
| 5 | Repeated Substring Pattern | period `n − pi[-1]` | "Does the period divide `n`?" |
| 6 | Longest Palindromic Substring | expand / Manacher | "Which centers?" |
| 7 | Shortest Palindrome | `pi` on `s#rev(s)` | "Longest palindromic prefix?" |
| 8 | Z-function search | Z on `p#t` | "Prefix match at each position?" |
| 9 | Longest Duplicate Substring | binary search + hash | "Is 'a duplicate of length L exists' monotone?" |
| 10 | Distinct Echo Substrings / Common Subpath | hash compare | "Can I compare in `O(1)`?" |

#### 6.19 Pattern card and problem list

| Part | Content |
|---|---|
| **Signal** | find a pattern, repeats, periods, borders, palindromes, compare many substrings |
| **Idea** | reuse partial matches: borders (KMP, Z), polynomial hashes, mirror (Manacher) |
| **Template** | `while k and s[i] != s[k]: k = pi[k-1]`; `if s[i] == s[k]: k += 1`; `pi[i] = k` |
| **Invariant** | `k` is the longest prefix of the pattern that is a suffix of the text read so far |
| **Traps** | no fall-back loop; missing separator; weak hash; Manacher without `#` |

| Problem | Difficulty | Hint 1 | Hint 2 |
|---|---|---|---|
| Find the Index of the First Occurrence | easy | `find`, or KMP | |
| Repeated Substring Pattern | easy | `n − pi[-1]` | divides `n` |
| Longest Happy Prefix | hard | `pi[-1]` | |
| Shortest Palindrome | hard | `s#rev(s)` | `pi[-1]` |
| Longest Palindromic Substring | medium | expand centers | Manacher |
| Longest Duplicate Substring | hard | binary search on length | rolling hash |
| Distinct Echo Substrings | hard | compare halves by hash | set of hashes |
| Sum of Scores of Built Strings | hard | Z-function | sum of `z` |

#### 6.20 Recall quiz (close the book)

1. Define `pi[i]` and compute it for `"abab"`.
2. Why does the fall-back use `pi[k − 1]`?
3. Why is KMP `O(n + m)`?
4. How does the Z-function reuse the window `[l, r)`?
5. Write the substring hash formula with prefix hashes.
6. Why does Manacher insert `#` between characters?

#### 6.21 Recap

- **Prefix function:** longest proper border of each prefix, `O(m)`; **KMP** reuses it to search in `O(n + m)`; the smallest period is `n − pi[n − 1]`.
- **Z-function:** longest match with the prefix at each position; window reuse, `O(n)`.
- **Rolling hash:** `H[r] − H[l]·B^(r−l)`, random base, 61-bit prime; compare any substrings in `O(1)`; binary search on length for duplicates.
- **Manacher:** palindromes in `O(n)` with separators and mirror radii.
- **Use the built-in `find`/`in`** for simple search; use these when you need the structure.

---

## Chapter 7: Contest strategy, fast Python, and the practice ladder

**How to read this chapter.** Knowing algorithms is half of contest skill. The other half is **process**: reading the statement, estimating from the constraints which complexity is allowed, choosing a method, testing before submitting, and **upsolving** (finishing what you could not solve during the contest). It also covers the Python-specific part: fast input, fast loops, and what to avoid. **Part A** builds the constraint-to-complexity habit and the fast-I/O template. **Part B** gives a routine for each stage of a contest and a plan for stuck moments. **Part C** is practice, ending with a ladder of real problem sets in order. Warm-ups are measured, so do them with a clock.

---

### Part A: Understand the tool

#### 7.1 What problem does this solve?

- You solve problems at home but time out on the judge.
- You spend 40 minutes on a problem that needed a 5-line idea.
- Your code is correct but reads `10⁶` numbers too slowly.
- You do not know what to practice next.

In one sentence: *the constraints tell you the intended complexity; the intended complexity tells you the family of methods; a stress test tells you whether you are right; upsolving turns every failure into a new pattern.*

#### 7.2 Try it first

Fifteen minutes. Use a timer and any Python.

> **Warm-up A.** Time `sum(i * i for i in range(10**7))` and the same loop written as a `for` loop with an accumulator. Which is faster, and how many seconds? From the result, estimate how many simple Python operations fit in one second.
>
> **Warm-up B.** For each constraint, write down the largest complexity that could pass in 1 to 2 seconds: (a) `n ≤ 20`, (b) `n ≤ 500`, (c) `n ≤ 5000`, (d) `n ≤ 2 × 10⁵`, (e) `n ≤ 10¹⁸`.
>
> **Warm-up C.** Generate a file of `10⁶` integers. Read it with `input()` in a loop and with `sys.stdin.buffer.read().split()`. Which is faster, and by how much?

#### 7.3 Building the idea from nothing

##### Step 1: Constraints reveal the answer (Warm-up B)

A rough budget of `10⁷` basic operations per second in plain Python (about `10⁸` in C++, and PyPy sits in between):

| `n` (typical) | Allowed complexity | Methods that fit |
|---|---|---|
| `n ≤ 10` | `O(n!)`, `O(n²·2ⁿ)` | permutations, brute force |
| `n ≤ 20` | `O(2ⁿ · n)` | bitmask enumeration, bitmask DP |
| `n ≤ 40` | `O(2^(n/2))` | meet in the middle |
| `n ≤ 500` | `O(n³)` | Floyd-Warshall, interval DP |
| `n ≤ 5000` | `O(n²)` | 2D DP, all pairs |
| `n ≤ 10⁵ – 2 × 10⁵` | `O(n log n)` | sort, heap, Fenwick, segment tree, binary search |
| `n ≤ 10⁶ – 10⁷` | `O(n)` | prefix sums, two pointers, hashing, sieve |
| `n ≤ 10¹⁸` | `O(log n)` or `O(√n)` | formula, fast power, binary search on the answer |

The same table read backward is a **filter**: "the constraint is `2 × 10⁵`, so `O(n²)` is out; I need sorting, a heap, a tree, or two pointers."

**◆ Cover this. A problem says `n ≤ 3000` and asks for a pair `(i, j)` with a property. What complexity is intended?** `O(n²)`: about `9 × 10⁶` pair checks. Do not hunt for a clever `O(n)` unless the pairs obviously collapse.

##### Step 2: Fast input (Warm-up C)

`input()` is slow for large inputs because each call does extra work. Reading everything at once and splitting is about 5 to 10 times faster.

```python
import sys

def fast_input_demo(raw):
    """What a contest solution does, with raw standing in for sys.stdin.buffer.read()."""
    data = raw.split()
    n = int(data[0])
    values = list(map(int, data[1:1 + n]))
    return n, values

assert fast_input_demo(b"3\n10 20 30\n") == (3, [10, 20, 30])

# The real pattern (fragment):
# data = sys.stdin.buffer.read().split()
# n = int(data[0]); a = list(map(int, data[1:1 + n]))
# print("\n".join(map(str, answers)))           # one write, not n prints
```

Output has the same rule: build a list of strings and write once. Thousands of `print` calls are slow.

##### Step 3: Fast loops

Python is slow per operation, so reduce the **number of Python-level operations**:

| Slow | Faster | Why |
|---|---|---|
| `for i in range(n): total += a[i]` | `sum(a)` | the loop runs in C |
| building a list with `append` in a loop | list comprehension | fewer bytecodes |
| `x in list` | `x in set` | `O(1)` vs `O(n)` |
| `list.pop(0)` | `deque.popleft()` | `O(1)` vs `O(n)` |
| string `+=` in a loop | `"".join(parts)` | avoids quadratic copying |
| recursion for DP | iterative table | no call overhead, no recursion limit |
| 2D list of lists in a hot loop | flat list, index `i * w + j` | fewer lookups |
| `min(a, b)` in the hottest loop | `a if a < b else b` | avoids a function call |
| nested Python loops over numbers | NumPy vectorization (when allowed) | the loop runs in C |

> **The idea in plain words.** Read the limits, pick the complexity they allow, write the simplest solution of that complexity, read input in bulk, and push loops into built-in functions. If it is still too slow, submit under PyPy.

**One picture.** A contest is a series of doors with a time lock. The constraints tell you which key (complexity) opens each door; the fast-I/O template is a pocket tool you always carry.

#### 7.4 The tool: the contest routine

1. **Read the whole problem** twice. Underline the constraints and the exact output format.
2. **Restate** it with your own small example, and verify the sample by hand.
3. **Estimate the complexity** from the constraints (table above).
4. **Brute force first** in your head: what is the simplest correct algorithm? What is its cost? Which step wastes work?
5. **Choose the method** from the recognition tables (this series, Books 2 to 7).
6. **Write a brute force and a fast solution** if the problem is tricky; run both on small random inputs (stress test, Chapter 1).
7. **Test edge cases:** `n = 1`, all equal, sorted, reversed, maximum values, empty answers.
8. **Submit.** If wrong: do not resubmit blindly; find a failing input with the stress test.
9. **If stuck for 20 minutes**, switch problems. Come back with fresh eyes.
10. **After the contest: upsolve** every problem you did not solve. Read the editorial **after** trying again; then code it yourself without looking.

#### 7.5 Why it works

Most lost time in contests comes from **wrong choices made early** (a method that cannot meet the constraints), **bugs found late** (no stress test), and **repeated mistakes** (no review). The routine moves each of those decisions to a cheap moment. Deliberate review of failures is also the best-supported learning method in the research on practice: retrieving and correcting your own errors beats re-reading solutions.

#### 7.6 What it costs

Writing a brute force costs 3 to 5 minutes and typically saves 20+. The review habit costs about as long as the contest itself, once a week. In return, each failed problem becomes a pattern you recognize next time.

---

### Part B: Use the tool

#### 7.7 When to use it: three questions

1. **Is the input large (`10⁵` or more)?** Fast I/O and an `O(n log n)` or better solution.
2. **Does my solution pass the samples but fail on the judge?** Stress test; check edge cases and limits.
3. **Am I stuck?** Follow the stuck routine below instead of staring.

#### 7.8 When NOT to rely on Python

| Situation | Why it fails | What to do |
|---|---|---|
| `n = 10⁶` with an `O(n log n)` segment tree in pure Python | about `10⁸` operations; too slow | PyPy; or NumPy; or reduce the constant (iterative tree) |
| Tight limit `1 s` and `O(n √n)` with `n = 10⁵` | `3 × 10⁷` Python steps is at the edge | vectorize, or choose another algorithm |
| Deep recursion (DFS on `10⁵` nodes) | `RecursionError` | iterative DFS |
| Heavy 2D DP `5000 × 5000` | `2.5 × 10⁷` cell updates in pure Python is too slow | rolling arrays with list operations, NumPy, or PyPy |
| Problems that need arrays of 64-bit integers with wraparound | Python ints do not wrap | mask with `& (2**64 - 1)` |

**Be honest about the ceiling:** with good technique, Python can solve most problems up to a rating of about 1600 to 1900 on Codeforces. Beyond that, problems are tuned for C++ speed. The **ideas** transfer; if you want to compete at the top, learn C++ as a second language for implementation. For interviews, Python is a strength.

#### 7.9 The key design skill: the stuck routine

| After | Do this |
|---|---|
| 5 minutes, no idea | write the brute force; find what it repeats; restate the problem |
| 10 minutes | solve small cases by hand; look for a pattern or invariant (Chapter 1) |
| 15 minutes | simplify: remove a constraint, fix one parameter, make it 1D |
| 20 minutes | change the viewpoint: reverse the process; think of each element's contribution; sort; binary search the answer |
| 25 minutes | switch to another problem |
| after the contest | read the **hint** (not the solution), try again, then the editorial |

**Worked derivation: choosing from the constraints.** *Given an array of `n ≤ 2 × 10⁵` integers and `q ≤ 2 × 10⁵` queries "sum of positions `l..r`".*
1. *Pairs of `(n, q)` of that size forbid `O(n)` per query* (`4 × 10¹⁰`).
2. *No updates are mentioned* → prefix sums, `O(n + q)`.
3. *If updates appeared* → Fenwick, `O((n + q) log n)` (Chapter 3).

**Worked derivation: the fast-I/O template for a typical problem.**

```python
def solve(data):
    """data: list of byte tokens. Returns the output string."""
    it = iter(data)
    t = int(next(it))                                   # number of test cases
    out = []
    for _ in range(t):
        n = int(next(it))
        a = [int(next(it)) for _ in range(n)]
        out.append(str(max(a) - min(a)))
    return "\n".join(out)

assert solve(b"2\n3\n1 5 2\n1\n7\n".split()) == "4\n0"

# main (fragment):
# import sys
# def main():
#     print(solve(sys.stdin.buffer.read().split()))
# main()
```

Putting the code inside a function matters in Python: local variables are faster than globals.

**Worked derivation: a stress-test harness.**

```python
import random

def stress(fast, brute, gen, rounds=500):
    """Run both solutions on random small inputs; return the first failing input or None."""
    for _ in range(rounds):
        case = gen()
        if fast(*case) != brute(*case):
            return case
    return None

def brute_max_pair_sum(a):
    return max(a[i] + a[j] for i in range(len(a)) for j in range(i + 1, len(a)))

def fast_max_pair_sum(a):
    b = sorted(a)
    return b[-1] + b[-2]

def gen_small_array():
    n = random.randint(2, 6)
    return ([random.randint(-5, 5) for _ in range(n)],)

assert stress(fast_max_pair_sum, brute_max_pair_sum, gen_small_array) is None
assert stress(lambda a: max(a) * 2, brute_max_pair_sum, gen_small_array) is not None   # a wrong solution is caught
```

Keep the random inputs **small and with small values**: collisions, duplicates and edge cases then occur often, so bugs surface within a few hundred rounds.

**Worked derivation: avoiding the classic Python timeouts.**

```python
import sys
from collections import deque

# 1. Queue: deque, never list.pop(0).
q = deque([1, 2, 3])
assert q.popleft() == 1

# 2. Many string pieces: join once.
parts = [str(i) for i in range(5)]
assert "".join(parts) == "01234"

# 3. Membership: set, not list.
seen = set(range(1000))
assert 999 in seen

# 4. Iterative DFS, not recursion.
def count_reachable(graph, start):
    stack, seen = [start], {start}
    while stack:
        u = stack.pop()
        for w in graph[u]:
            if w not in seen:
                seen.add(w)
                stack.append(w)
    return len(seen)

assert count_reachable({0: [1, 2], 1: [3], 2: [3], 3: []}, 0) == 4

# 5. A 1D DP with sums via accumulate (runs in C).
from itertools import accumulate
assert list(accumulate([1, 2, 3, 4])) == [1, 3, 6, 10]
```

#### 7.10 The families (of contest problems)

| Family | Typical rating (Codeforces) | Core skill |
|---|---|---|
| **Implementation / simulation** | 800 – 1200 | careful reading, clean code |
| **Math / ad hoc** | 800 – 1600 | small cases, invariants, formulas (Chapters 1–2) |
| **Greedy + sorting** | 900 – 1700 | exchange arguments (Book 6, Chapter 4) |
| **Binary search on the answer** | 1100 – 1700 | monotone check (Book 3) |
| **DP** | 1200 – 2200 | states and transitions (Book 6) |
| **Graphs** | 1200 – 2200 | BFS, DSU, Dijkstra, trees (Books 5, 7) |
| **Data structures** | 1400 – 2400 | Fenwick, segment tree, heaps (Chapters 3–4) |
| **Strings** | 1500 – 2300 | hashing, KMP, Z (Chapter 6) |
| **Number theory / combinatorics** | 1300 – 2300 | modular arithmetic, sieves (Chapter 2) |
| **Constructive** | 1200 – 2200 | pattern finding and proofs |

#### 7.11 Reductions

**"Maximize the minimum" / "minimize the maximum"** → binary search on the answer with a greedy or counting check.

**"Count pairs with a property"** → sort + two pointers, or hashing, or a Fenwick tree over ranks.

**"Query on the number of elements `≤ x` in a prefix"** → offline: sort queries, sweep, Fenwick.

**"Minimum operations to reach a state"** → BFS on states (small), or a formula (large).

**"Many test cases with a sum of `n` bounded"** → per-test work must be `O(n)`, not `O(max n)`: do not rebuild a big structure each test.

---

### Part C: Practice

#### 7.12 Worked problems with the thinking written out

**Problem 1: Binary search on the answer (Aggressive Cows / Koko).** *Place `k` cows in stalls at sorted positions; maximize the minimum distance between any two.*
1. *Brute force:* try every possible minimum distance `d` and check whether it works: each check is `O(n)`.
2. *Monotone:* if distance `d` is possible, every smaller distance is too. Binary search `d`.
3. *Check(d):* greedily place the next cow at the first stall at least `d` after the last.

```python
def max_min_distance(stalls, k):
    stalls = sorted(stalls)

    def can_place(d):
        placed, last = 1, stalls[0]
        for s in stalls[1:]:
            if s - last >= d:
                placed += 1
                last = s
        return placed >= k

    lo, hi = 1, stalls[-1] - stalls[0]
    while lo < hi:
        mid = (lo + hi + 1) // 2
        if can_place(mid):
            lo = mid
        else:
            hi = mid - 1
    return lo

assert max_min_distance([1, 2, 4, 8, 9], 3) == 3       # 1, 4, 8 (or 1, 4, 9)
assert max_min_distance([1, 2, 3, 4, 5], 5) == 1
assert max_min_distance([1, 100], 2) == 99
```

Complexity `O(n log(range))`. The constraints (`n` up to `10⁵`, positions up to `10⁹`) point straight at this.

**Problem 2: Pair with a given sum under a time limit.** *`n ≤ 2 × 10⁵`; count pairs with `a[i] + a[j] == s`.*
1. `O(n²)` is `4 × 10¹⁰`: no.
2. *Hashing:* a counter of values seen so far; for each `x`, add `count[s − x]` (Book 2).

```python
from collections import Counter

def count_pairs_with_sum(a, s):
    seen, pairs = Counter(), 0
    for x in a:
        pairs += seen[s - x]
        seen[x] += 1
    return pairs

assert count_pairs_with_sum([1, 5, 7, -1, 5], 6) == 3  # (1,5), (1,5), (7,-1)
assert count_pairs_with_sum([2, 2, 2], 4) == 3
assert count_pairs_with_sum([], 1) == 0
```

**Problem 3: Estimating from constraints.** For each, name the method:

| Statement | Constraint | Method |
|---|---|---|
| shortest path in a weighted graph | `V, E ≤ 2 × 10⁵` | Dijkstra with a heap |
| longest increasing subsequence | `n ≤ 10⁵` | `tails` + `bisect`, `O(n log n)` |
| number of subsets with sum `S` | `n ≤ 20` | bitmask or meet in the middle |
| `n`-th Fibonacci mod `10⁹ + 7` | `n ≤ 10¹⁸` | matrix power or fast doubling, `O(log n)` |
| range minimum, updates | `n, q ≤ 2 × 10⁵` | segment tree |
| count inversions | `n ≤ 2 × 10⁵` | Fenwick over ranks or merge sort |

**Problem 4: Fast doubling Fibonacci (an `O(log n)` formula).**
1. *Identities:* `F(2k) = F(k) · (2F(k+1) − F(k))` and `F(2k+1) = F(k)² + F(k+1)²`.
2. *Recurse on `n // 2`.*

```python
def fib_pair(n, mod):
    """Return (F(n), F(n+1)) modulo mod."""
    if n == 0:
        return 0, 1
    a, b = fib_pair(n // 2, mod)
    c = a * ((2 * b - a) % mod) % mod                   # F(2k)
    d = (a * a + b * b) % mod                           # F(2k+1)
    return (d, (c + d) % mod) if n & 1 else (c, d)

def fib_mod(n, mod=10 ** 9 + 7):
    return fib_pair(n, mod)[0]

assert [fib_mod(i) for i in range(10)] == [0, 1, 1, 2, 3, 5, 8, 13, 21, 34]
assert fib_mod(50) == 12586269025 % (10 ** 9 + 7)
assert fib_mod(10 ** 18) == fib_pair(10 ** 18, 10 ** 9 + 7)[0]
```

The recursion depth is `log₂ n ≈ 60`, so recursion is safe here.

#### 7.13 Variations to try

| Variation | What changes |
|---|---|
| Binary search on a real-valued answer | loop a fixed number of iterations (about 100), not `while lo < hi` |
| Many test cases | per-case cost `O(n)`; reuse precomputed tables across cases |
| Interactive problems | flush output (`sys.stdout.flush()`), read line by line |
| Memory limit tight | generators, `array` module, bitsets |
| Output is huge | build a list of strings; one `sys.stdout.write` |

#### 7.14 Common mistakes

| Mistake | Failing input | Fix |
|---|---|---|
| `input()` for `10⁶` numbers | time limit exceeded | `sys.stdin.buffer.read().split()` |
| Printing in a loop | `10⁵` lines | join once |
| Globals in hot loops | slow | put the code in a function |
| Resubmitting without a failing case | repeated wrong answers | stress test |
| Ignoring the sum of `n` over test cases | rebuilding `O(max n)` each time | size structures per test |
| Using `float` for exact answers | `0.1 + 0.2` | integers or `fractions` |
| Integer overflow assumptions from C++ | none in Python | but mask when the problem needs wraparound |
| Misreading the output format | extra spaces, wrong case (`YES`/`Yes`) | copy the sample format exactly |
| Not upsolving | the same mistake repeats | the weekly review |

#### 7.15 Drills

**Predict.** The feasible complexity for `n = 5000` in Python, and a method for "count pairs with `a[i] > a[j]`". *(`O(n²)` is `2.5 × 10⁷`, borderline in pure Python; better: Fenwick tree `O(n log n)`.)*

**Predict.** `max_min_distance([1, 2, 8, 12], 2)`. *(`11`: only one pair, `1` and `12`.)*

**Spot the bug.**

```python
def solve_bad():
    n = int(input())
    a = list(map(int, input().split()))
    for _ in range(int(input())):
        l, r = map(int, input().split())
        print(sum(a[l:r + 1]))
```

*(Two problems: `sum(a[l:r+1])` per query is `O(n)`, so `10⁵ × 10⁵` operations; and `input()` plus `print` per query is slow. Use prefix sums and one joined output.)*

**Rearrange (Parsons).** Order the binary-search-on-answer skeleton: `lo, hi = low_bound, high_bound`, `while lo < hi:`, `mid = (lo + hi + 1) // 2`, `lo = mid`, `hi = mid - 1`, `if check(mid):`, `else:`, `return lo`. *(`lo, hi`, `while`, `mid`, `if check(mid):`, `lo = mid`, `else:`, `hi = mid - 1`, `return lo`.)*

#### 7.16 Exercises (with answers)

1. **Given `n ≤ 10⁵` and queries `q ≤ 10⁵` "count of `x` in `a[l..r]`".** *(Store positions per value; binary search with `bisect`: `O(log n)` per query.)*
2. **Split the array into `k` parts to minimize the maximum part sum.** *(Binary search on the answer with a greedy check, Book 3.)*
3. **The `n`-th Fibonacci number modulo `m` for `n ≤ 10¹⁸`.** *(Fast doubling above.)*
4. **Find the number of triples `i < j < k` with `a[i] + a[j] + a[k] == 0`, `n ≤ 3000`.** *(Sort and two pointers: `O(n²)`.)*
5. **Decide the method:** "minimum time to finish `n ≤ 10⁵` jobs on `m` machines". *(Binary search on the time; check with a greedy count.)*
6. **Why is `sum(a)` faster than a `for` loop?** *(The loop runs in C inside the interpreter, with no bytecode per element.)*

#### 7.17 Interview Q&A

- **Q: How do you decide the algorithm from the constraints?** Match `n` to the allowed complexity; `2 × 10⁵` means `O(n log n)`, `20` means `2ⁿ`.
- **Q: How do you make Python fast enough?** Fast I/O, built-ins, iterative code in functions, `set`/`deque`, and PyPy if the judge allows.
- **Q: How do you debug a wrong answer on a hidden test?** Write a brute force and stress-test on small random inputs.
- **Q: What is upsolving?** Solving after the contest the problems you missed, reading only hints first.
- **Q: When is binary search on the answer applicable?** When feasibility is monotone in the answer and checkable in `O(n)`.
- **Q: What do you do when stuck?** Brute force, small cases, simplify, change viewpoint, switch problems.

#### 7.18 The basic-to-advanced ladder

A practice ladder with real problem sets, in order. Spend about two weeks per rung; do the problems cold, then upsolve.

| Rung | Where | Target | What it trains |
|---|---|---|---|
| 1 | LeetCode Easy and Medium by tag (arrays, hashing, two pointers, stack, binary search) | 100 problems | patterns from Books 2 and 3 |
| 2 | **CSES Problem Set**: Introductory Problems | all 24 | ad hoc, math, simulation (Chapters 1 and 2) |
| 3 | CSES: Sorting and Searching | all 35 | sorting, binary search, sweeps (Book 6, Chapter 5) |
| 4 | CSES: Dynamic Programming | all 19 | DP states (Book 6) |
| 5 | CSES: Graph Algorithms | all 36 | BFS, Dijkstra, DSU, SCC, Euler (Book 5, Chapter 5 here) |
| 6 | CSES: Range Queries | all 20 | Fenwick, segment trees, sparse tables (Chapters 3 and 4) |
| 7 | CSES: String Algorithms, Mathematics, Tree Algorithms | selected | KMP, Z, hashing, LCA, counting (Chapters 2, 5, 6) |
| 8 | **Codeforces** Div. 2 A and B in virtual contests | 30 contests | speed and correctness under a clock |
| 9 | Codeforces Div. 2 C and D, rated 1400 to 1900 | 100 problems | the Python ceiling; upsolve every miss |
| 10 | AtCoder Beginner Contests, problems A to E | regular | clean problem statements, standard techniques |

How to use a rung: read the statement; set a timer for 30 to 45 minutes; if not solved, read **one hint** (not the solution), try 15 more minutes, then read the editorial, close it, and code it from memory the next day. Record each problem in your ledger (Book 1, Chapter 10 style): the signal, the brute force, the upgrade.

#### 7.19 Pattern card and problem list

| Part | Content |
|---|---|
| **Signal** | a contest or time-limited setting; large input; wrong answers you cannot find |
| **Idea** | constraints → complexity → method; stress test; upsolve |
| **Template** | `data = sys.stdin.buffer.read().split()`; `solve()` in a function; `print("\n".join(out))` |
| **Invariant** | every failed problem is reviewed and added to the ledger |
| **Traps** | `input()` on large data; recursion depth; no brute force; skipping upsolving |

| Problem set | Difficulty | Hint 1 | Hint 2 |
|---|---|---|---|
| CSES Weird Algorithm | easy | simulate | `while n != 1` |
| CSES Missing Number | easy | sum or XOR | `n(n+1)/2` |
| CSES Distinct Numbers | easy | `len(set(a))` | fast input |
| CSES Static Range Sum Queries | easy | prefix sums | fast I/O |
| CSES Dynamic Range Sum Queries | medium | Fenwick | 1-indexed |
| CSES Subarray Sums II | medium | prefix sums + counter | `count[prefix − x]` |
| CSES Shortest Routes I | medium | Dijkstra with a heap | lazy deletion |
| CSES Company Queries I | medium | binary lifting | bits of `k` |

#### 7.20 Recall quiz (close the book)

1. Which complexity fits `n ≤ 20`, `n ≤ 5000`, `n ≤ 2 × 10⁵`, `n ≤ 10¹⁸`?
2. What is the fast-input line, and why is it fast?
3. Name five ways to speed up Python loops.
4. Describe a stress test and why small random inputs are the right size.
5. What do you do after 20 minutes of being stuck?
6. What is upsolving and what is the order of help (hint, editorial)?

#### 7.21 Recap

- **Constraints choose the complexity:** `20 → 2ⁿ`, `500 → n³`, `5000 → n²`, `2 × 10⁵ → n log n`, `10¹⁸ → log n`.
- **Python:** bulk input, one output write, code in functions, built-ins, iterative DFS, `deque` and `set`; PyPy when allowed. Honest ceiling: about Codeforces 1600 to 1900.
- **Process:** brute force, stress test, edge cases; stuck routine; **upsolve** every miss and record it in the ledger.
- **Practice ladder:** LeetCode patterns → CSES by topic → Codeforces virtual contests → AtCoder.

---

## Chapter 8: Mixed review, the Level 6 test, and the cheat sheet

### 8.1 The decision guide

| The problem asks for... | First idea | Chapter |
|---|---|---|
| no familiar structure; "is it possible", "who wins", "construct" | small cases, brute force, table, invariant, stress test | 1 |
| coprime, inverses mod `m`, huge primes, simultaneous remainders, distributions | ext. Euclid, SPF sieve, φ, Miller–Rabin, CRT, stars and bars | 2 |
| prefix/range sums with updates; counting earlier smaller elements; static range min | Fenwick tree; Fenwick over ranks; sparse table | 3 |
| range min/max with updates; range add; custom range aggregates | segment tree, lazy tags, monoid nodes | 4 |
| k-th ancestor, LCA, tree distance; mutual reachability; critical edges; use every edge | lifting; SCC; bridges; Euler path | 5 |
| occurrences, periods, borders, duplicate substrings, palindromes | KMP / Z; rolling hash; Manacher | 6 |
| constraints and time limits; stuck; Python speed | constraints → complexity; stress test; fast I/O | 7 |

```text
Constraint tells the complexity  → pick the method family from it
No pattern at all?               → small cases + brute force + table + invariant
Updates mixed with range queries → Fenwick (sums) or segment tree (anything else)
Static range min/max/gcd         → sparse table
Tree queries                     → lifting / Euler times
Directed cycles                  → SCC.   Undirected weak edges → bridges
Strings: borders / repeats       → prefix function.   Substring equality → hash
```

### 8.2 Mixed review: 20 unlabeled problems

Name the **pattern**, the **brute force** and the **upgrade**.

1. Who wins a game where players alternately remove 1 to 4 stones from `n ≤ 10¹⁸`?
2. Is it possible to tile a board with some squares removed using dominoes?
3. The number of integers up to `10¹²` coprime to `n = 360`.
4. `a / b mod 10⁹ + 6` (a composite modulus).
5. Is `10¹⁸ + 9` prime?
6. A leaderboard with score changes and "sum of scores of ranks 10 to 50".
7. For each element, how many smaller elements are to its right (`n = 2 × 10⁵`)?
8. Minimum temperature over many fixed ranges (`q = 10⁶`).
9. Add 5 to a range, ask for the maximum over another range (`n, q = 10⁵`).
10. The 3rd ancestor of a node, a million times.
11. Which servers can all reach each other (a one-way network)?
12. Which single cable cut disconnects the data center?
13. Use every flight ticket exactly once, lexicographically smallest.
14. All positions where a 10-character pattern occurs in a 10⁶-character log.
15. The shortest string whose repetition builds a given string.
16. Whether two substrings of a long string are equal, 10⁵ times.
17. The longest palindromic substring of a 10⁶-character string.
18. An array of `n = 3000` integers: count triples summing to zero.
19. The maximum possible minimum distance among `k` cows in stalls.
20. A contest solution passes the samples but gets "Wrong Answer" on test 7.

#### Answers

| # | Pattern | Brute force → upgrade |
|---|---|---|
| 1 | small-case table, pairing: lose iff `n % 5 == 0` | game tree → `O(1)` |
| 2 | coloring invariant (necessary), then matching | tilings → `O(1)` check |
| 3 | inclusion–exclusion over the primes of 360 (2, 3, 5), or `φ` | scan to `10¹²` → `O(2^k)` |
| 4 | extended Euclid inverse (exists iff gcd = 1) | search for the inverse → `O(log m)` |
| 5 | Miller–Rabin | trial division to `10⁹` → `O(log³ n)` |
| 6 | Fenwick: point update, range sum | recompute → `O(log n)` |
| 7 | Fenwick over ranks, scan right to left | `O(n²)` → `O(n log n)` |
| 8 | sparse table with `min` | scan each → `O(1)` per query |
| 9 | lazy segment tree: range add, range max | `O(n)` each → `O(log n)` |
| 10 | binary lifting | walk up `k` → `O(log n)` |
| 11 | SCC (Kosaraju) | DFS from each node → `O(V + E)` |
| 12 | bridges (`low[v] > tin[u]`) | remove each edge → `O(V + E)` |
| 13 | Euler path, Hierholzer with a min-heap | try all orders → `O(E log E)` |
| 14 | KMP / Z / `str.find` | `O(nm)` → `O(n + m)` |
| 15 | prefix function: `p = n − pi[-1]`, divides `n` | try each length → `O(n)` |
| 16 | prefix hashes with a random 61-bit base | compare characters → `O(1)` |
| 17 | Manacher | expand all centers `O(n²)` → `O(n)` |
| 18 | sort + two pointers | `O(n³)` → `O(n²)` |
| 19 | binary search on the answer + greedy check | try all distances → `O(n log range)` |
| 20 | brute force + random small stress test | resubmitting → a failing input |

### 8.3 Flashcards

| Front | Back |
|---|---|
| The thinking routine for no-pattern problems | brute force small, table, guess, stress-test, prove |
| Winning position | some move reaches a losing position |
| Nim | XOR of pile sizes is 0 → losing |
| Invariant | a quantity every move preserves |
| Pigeonhole for subarray sums | `n + 1` prefix sums, `n` remainders |
| Bézout | `ax + by = gcd(a, b)`, from back-substituting Euclid |
| Inverse mod `m` exists iff | `gcd(a, m) = 1` |
| Fermat inverse | `a^(p−2) mod p`, only for prime `p` |
| `φ(n)` | `n · ∏ (1 − 1/p)` |
| Stars and bars | non-negative solutions: `C(n + k − 1, k − 1)` |
| Derangements | `D(n) = (n−1)(D(n−1) + D(n−2))` |
| Fenwick query | `while i: s += t[i]; i -= i & -i` |
| Fenwick update | `while i <= n: t[i] += d; i += i & -i` |
| Fenwick indexing | 1-indexed (`lowbit(0) = 0`) |
| Sparse table works for | idempotent operations: min, max, gcd |
| Segment tree node requirements | associative `combine` + identity |
| Lazy tag meaning | pending update for the whole segment, pushed before descending |
| Lifting recurrence | `up[k][v] = up[k−1][up[k−1][v]]` |
| LCA steps | equalize depth; jump while ancestors differ; take the parent |
| Kosaraju | DFS finish order, then DFS on the reversed graph in decreasing finish |
| Bridge test | `low[v] > tin[u]` (articulation: `>=`) |
| Euler circuit | all degrees even (undirected) / in = out (directed) |
| Prefix function | longest proper border of each prefix |
| Smallest period | `n − pi[n − 1]` |
| Hash substring | `H[r] − H[l] · B^(r−l) mod M` |
| Manacher | insert `#`, reuse the mirror radius |
| Constraints → complexity | `20 → 2ⁿ`, `500 → n³`, `5000 → n²`, `2·10⁵ → n log n`, `10¹⁸ → log n` |
| After 20 stuck minutes | switch problems; upsolve later |

### 8.4 The Level 6 test

**Time:** about 3 hours. No notes, no hints.

**Part A: Templates from memory.** (1) Extended Euclid and modular inverse. (2) Fenwick tree with point update and range sum. (3) Iterative segment tree with a generic `combine`. (4) Binary lifting build and k-th ancestor. (5) Kosaraju SCC (iterative). (6) Prefix function and KMP search. (7) Prefix hashes with `get(l, r)`.

**Part B: Trace.**

*B1.* Build `Fenwick.from_list([3, 1, 4, 1, 5])`. Write `tree[1..5]`, then `prefix(5)` and `prefix(3)`.

*B2.* Compute `prefix_function("abcabcab")`.

*B3.* Run `ext_gcd(35, 15)`. Give `(g, x, y)` and check `35x + 15y = g`.

**Part C: Six unseen problems** (4 of 6 alone; 25 minutes easy, 45 medium, 60 hard).

| # | Problem | Level |
|---|---|---|
| C1 | **Minimum Moves to Equal Array Elements II.** Each move changes one element by 1. Fewest moves to make all equal. | easy |
| C2 | **Subarray Sums Divisible by K.** Count non-empty subarrays whose sum is divisible by `k`. | medium |
| C3 | **Sum of Scores of Built Strings.** The score of the suffix starting at `i` is its longest common prefix with the whole string; return the sum over all suffixes (including the whole string). | medium |
| C4 | **Tree Diameter.** The longest path (in edges) in an undirected tree. | medium |
| C5 | **Stone game with moves {1, 3}.** Does the first player win with `n` stones? Find the rule, then code it. | medium |
| C6 | **Count of Range Sum.** Count subarrays whose sum lies in `[lower, upper]`, `n ≤ 10⁵`. | hard |

**Staged hints:**

| # | Hint 1 | Hint 2 | Hint 3 |
|---|---|---|---|
| C1 | Which value minimizes the sum of absolute differences? | The median | Sort, take the middle |
| C2 | Prefix sums modulo `k` | Equal remainders give a divisible block | Count with a dictionary; Python's `%` is non-negative |
| C3 | Z-function | The score of position `i` is `z[i]` | `z[0] = n` |
| C4 | BFS from any node finds one endpoint | BFS from that endpoint | The farthest distance |
| C5 | Brute-force the table for `n = 0..12` | Look at which `n` lose | Test your rule against the brute force |
| C6 | Prefix sums turn it into counting pairs | For each `j`, count earlier prefixes in `[p_j − upper, p_j − lower]` | Compress prefixes; Fenwick tree with `bisect` |

**Solutions.**

```python
from collections import Counter, deque
from functools import cache
from bisect import bisect_left, bisect_right

def min_moves_ii(nums):
    s = sorted(nums)
    med = s[len(s) // 2]
    return sum(abs(x - med) for x in s)

assert min_moves_ii([1, 2, 3]) == 2
assert min_moves_ii([1, 10, 2, 9]) == 16

def subarrays_div_by_k(nums, k):
    count = Counter({0: 1})
    running = total = 0
    for x in nums:
        running = (running + x) % k                    # Python's % is non-negative
        total += count[running]
        count[running] += 1
    return total

assert subarrays_div_by_k([4, 5, 0, -2, -3, 1], 5) == 7
assert subarrays_div_by_k([5], 9) == 0

def sum_of_scores(s):
    return sum(z_function(s))                          # z[0] = n counts the whole string

assert sum_of_scores("babab") == 9                     # 5 + 0 + 3 + 0 + 1
assert sum_of_scores("azbazbzaz") == 14

def tree_diameter(edges):
    n = len(edges) + 1
    graph = [[] for _ in range(n)]
    for u, v in edges:
        graph[u].append(v)
        graph[v].append(u)

    def farthest(src):
        dist = [-1] * n
        dist[src] = 0
        queue = deque([src])
        last = src
        while queue:
            u = queue.popleft()
            last = u
            for w in graph[u]:
                if dist[w] == -1:
                    dist[w] = dist[u] + 1
                    queue.append(w)
        return last, dist[last]

    a, _ = farthest(0)
    _, d = farthest(a)
    return d

assert tree_diameter([[0, 1], [0, 2]]) == 2
assert tree_diameter([[0, 1], [1, 2], [2, 3], [1, 4], [4, 5]]) == 4

@cache
def wins_1_3(n):
    return any(not wins_1_3(n - t) for t in (1, 3) if t <= n)

assert [n for n in range(13) if not wins_1_3(n)] == [0, 2, 4, 6, 8, 10, 12]
assert all(wins_1_3(n) == (n % 2 == 1) for n in range(100))     # the rule: first player wins iff n is odd

def count_range_sum(nums, lower, upper):
    prefix = [0]
    for x in nums:
        prefix.append(prefix[-1] + x)
    values = sorted(set(prefix))
    ft = Fenwick(len(values))
    ft.add(bisect_left(values, prefix[0]) + 1, 1)
    total = 0
    for j in range(1, len(prefix)):
        lo = bisect_left(values, prefix[j] - upper)    # earlier prefixes < p_j - upper are too small
        hi = bisect_right(values, prefix[j] - lower)   # earlier prefixes <= p_j - lower are allowed
        total += ft.prefix(hi) - ft.prefix(lo)
        ft.add(bisect_left(values, prefix[j]) + 1, 1)
    return total

assert count_range_sum([-2, 5, -1], -2, 2) == 3
assert count_range_sum([0], 0, 0) == 1
```

*Part B answers.* B1. `tree = [_, 3, 4, 4, 9, 5]` (`tree[2] = 3 + 1`, `tree[3] = 4`, `tree[4] = 3 + 1 + 4 + 1 = 9`, `tree[5] = 5`); `prefix(5) = tree[5] + tree[4] = 14`; `prefix(3) = tree[3] + tree[2] = 8`. B2. `[0, 0, 0, 1, 2, 3, 4, 5]`. B3. `ext_gcd(35, 15)` calls `(15, 5)`, then `(5, 0)` which returns `(5, 1, 0)`. At `(15, 5)`: returns `(5, 0, 1 − 3·0) = (5, 0, 1)`. At `(35, 15)`: returns `(5, 1, 0 − 2·1) = (5, 1, −2)`. Check: `35 − 30 = 5` ✔.

**Scoring.** Part A from memory, Part B right, Part C at least 4 of 6: **pass**. You have completed the series. Next: the practice ladder in Chapter 7. Otherwise redo the weak chapters and retest with fresh problems.

### 8.5 The cheat sheet

**Ad hoc:** small cases → table → guess → stress test → prove. Tools: invariant, parity, pigeonhole, backward, pairing, construction. Games: winning = some move to losing; Nim = XOR.
**Number theory:** `ext_gcd` for inverses of any coprime modulus; SPF sieve for factorization; `φ`; Miller–Rabin (first 12 primes); CRT (gcd must divide the difference); stars and bars; inclusion–exclusion; derangements; iterate over divisors.
**Fenwick:** 1-indexed; update `i += i & -i`; query `i -= i & -i`; ranks for inversions; `find_kth` descent. **Sparse table:** idempotent only, `O(1)` queries.
**Segment tree:** node + associative `combine` + identity; iterative for point updates; lazy tags with push-before-descend; tuples for Kadane-like nodes.
**Graphs:** lifting `up[k][v]`; LCA; `dist = d(u) + d(v) − 2 d(lca)`; Kosaraju; bridges (`>`) and articulation points (`>=`); Euler (degrees + Hierholzer); iterative DFS.
**Strings:** prefix function and KMP; Z; period `n − pi[-1]`; rolling hash with a random 61-bit base; Manacher with `#`.
**Contests:** constraints → complexity; fast I/O; code in functions; stress test; upsolve; ladder LeetCode → CSES → Codeforces → AtCoder.

---

## Chapter 9: Recognition training

### 9.1 The ledger: brute force to optimized

| Problem | Brute force (cost) | What it wastes | Upgrade | Final cost |
|---|---|---|---|---|
| Stone game, `n` up to `10¹⁸` | game tree | repeated positions | table + pattern (`n % 4`) | `O(1)` |
| Subarray sum divisible by `n` | all subarrays, `O(n²)` | recomputing sums | prefix remainders + pigeonhole | `O(n)` |
| Bulb Switcher | simulate `n` rounds, `O(n²)` | | perfect squares | `O(1)` |
| Broken Calculator | forward search | branching | go backward | `O(log y)` |
| Modular inverse | test all `x < m` | | extended Euclid | `O(log m)` |
| Factor many numbers | trial division each, `O(N√N)` | repeated work | SPF sieve | `O(N log log N)` |
| Count coprime numbers ≤ `N` | gcd for each | | inclusion–exclusion over primes | `O(2^k)` |
| Is `n` prime (64-bit) | trial division to `√n` | | Miller–Rabin | `O(log³ n)` |
| Range sum with updates | recompute, `O(n)` | | Fenwick | `O(log n)` |
| Count inversions | all pairs, `O(n²)` | | Fenwick over ranks / merge sort | `O(n log n)` |
| Static range min | scan, `O(n)` per query | | sparse table | `O(1)` |
| Range add + range max | update each cell | | lazy segment tree | `O(log n)` |
| Kth ancestor | walk up, `O(n)` | | binary lifting | `O(log n)` |
| LCA | walk both up | | lifting | `O(log n)` |
| Critical connections | remove each edge, `O(E(V + E))` | | bridges via `low` | `O(V + E)` |
| Groups that reach each other | DFS from each node | | Kosaraju | `O(V + E)` |
| Reconstruct itinerary | try all orders | | Hierholzer | `O(E log E)` |
| Substring search | compare at every start, `O(nm)` | forgotten partial matches | KMP / Z | `O(n + m)` |
| Repeated pattern | try each divisor length | | `n − pi[-1]` | `O(n)` |
| Longest duplicate substring | all pairs of substrings | | binary search + hash | `O(n log n)` |
| Longest palindromic substring | expand all centers, `O(n²)` | | Manacher | `O(n)` |
| Triples summing to zero | `O(n³)` | | sort + two pointers | `O(n²)` |

### 9.2 Look-alikes: same words, different tool

| Problem A | Problem B | The deciding fact |
|---|---|---|
| Prefix sums (static) | Fenwick tree (updates) | Does the array change? |
| Fenwick tree (sums) | Segment tree (min, range updates) | Is the aggregate invertible and the update a point? |
| Sparse table (static min) | Segment tree (updates) | Are there updates? |
| Union-find (undirected components) | SCC (directed mutual reachability) | Is the graph directed? |
| Bridges (edges) | Articulation points (nodes) | Remove an edge or a vertex? |
| Euler path (every edge once) | Hamiltonian path (every node once) | Edges or nodes? (Hamiltonian is hard) |
| KMP / Z (exact, deterministic) | Hashing (any substring pairs, probabilistic) | One pattern or many comparisons? |
| Manacher (all palindromes) | Expand around center (simple) | Is `n` large? |
| Fermat inverse (prime modulus) | Extended Euclid (any coprime modulus) | Is `m` prime? |
| Stars and bars (free distribution) | DP (with dependencies) | Are choices independent? |
| Sieve (many primes) | Miller–Rabin (one huge number) | Many small or one big? |
| Binary lifting (online queries) | Offline DFS with a stack | Do queries arrive online? |
| Brute-force stress test | Proof | Do I need certainty or a quick check? |

### 9.3 Signal drill: 20 statements

1. Players remove 1 to 3 coins; the one who takes the last coin loses.
2. Tile an `8 × 8` board with two opposite corners removed.
3. Find `x` with `x ≡ 3 (mod 7)` and `x ≡ 5 (mod 11)`.
4. Count ways to give 10 identical sweets to 4 children.
5. The number of derangements of 8 items.
6. Count pairs `i < j` with `a[i] > 2·a[j]` for `n = 10⁵`.
7. Order statistics: the median of a window that slides.
8. The sum of positions `l..r` after each point update.
9. The minimum in a range, no updates, `10⁶` queries.
10. Add `v` to a range and query the maximum.
11. Longest subarray sum within a range, with updates.
12. The ancestor of a node at distance `10⁵` up, `10⁵` queries.
13. Are all computers in this one-way network mutually reachable?
14. The roads whose closure splits the country.
15. Walk every road exactly once.
16. Shortest period of a string.
17. Do `s[a:b]` and `s[c:d]` match, `10⁵` times?
18. Count the palindromic substrings of a long string.
19. `n = 4000` numbers; is there a pair with sum `x`? Many `x`.
20. A solution runs in 4 seconds in Python; the limit is 2 seconds.

#### Answers

| # | Pattern |
|---|---|
| 1 | misère game: brute-force the table; losing positions `n % 4 == 1` |
| 2 | coloring invariant: 32 − 30 imbalance → impossible |
| 3 | CRT with coprime moduli (result mod 77) |
| 4 | stars and bars: `C(13, 3)` |
| 5 | derangement recurrence: `D(8) = 14833` |
| 6 | Fenwick over compressed `a` and `2a` |
| 7 | Fenwick of counts + `find_kth` |
| 8 | Fenwick (point update, range sum) |
| 9 | sparse table |
| 10 | lazy segment tree: range add, range max |
| 11 | segment tree with the 4-tuple (`total`, `prefix`, `suffix`, `best`) |
| 12 | binary lifting |
| 13 | SCC count equals 1 |
| 14 | bridges |
| 15 | Euler path (degrees + connectivity) |
| 16 | prefix function: `n − pi[-1]` if it divides `n` |
| 17 | prefix hashes |
| 18 | Manacher: `Σ (radius + 1) // 2` |
| 19 | sort + two pointers, or hash set per query; precompute pair sums if `x` varies |
| 20 | fast I/O, built-ins, iterative loops; PyPy; else rethink the complexity |

### 9.4 Recap

- Ask in order: **What do the constraints allow? Is there a known structure (tree, graph, string, range queries)? If not, can small cases reveal the rule? Does the data change?**
- Fill a ledger row for every problem; contrast look-alikes by the deciding fact; redo cold on the review calendar; **upsolve every miss**.

---

## Where to go from here

You now have the full set: thinking and measuring (Book 1), arrays to sliding windows (Book 2), stacks to binary search (Book 3), trees, heaps and tries (Book 4), graphs and backtracking (Book 5), DP, greedy, intervals, bits and math (Book 6), and this book. Keep going with the ladder in Chapter 7, and redo the Level tests on a spaced schedule (after 1 day, 3 days, 1 week, 3 weeks). The skill that grows fastest is **recognition**: every problem you solve and record in your ledger, with its signal, brute force and upgrade, makes the next one quicker to place.

Topics this series does not teach, in case you want to go further: suffix arrays and automata, Aho-Corasick, max-flow and matching, heavy-light decomposition, persistent and wavelet trees, FFT, Pollard's rho, Mo's algorithm, game theory beyond Nim (Sprague-Grundy), and computational geometry beyond slopes.

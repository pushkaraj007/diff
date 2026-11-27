# Book 1: Python for Problem Solving

*Book 1 of 6 in the DSA series. Read this one first.*

---

## About this series

Six books take you from "I know a little Python" to "I can look at a new problem, recognize its shape, pick the right data structure, and write a correct, efficient solution."

| Book | Title | What it gives you |
|---|---|---|
| **1** | **Python for Problem Solving** (this book) | The Python you actually need, how to measure speed (Big-O), and a repeatable way to attack any problem |
| 2 | Arrays, Strings, Hashing, Two Pointers, Sliding Window | The most common interview patterns, and a method for learning patterns |
| 3 | Stacks, Queues, Linked Lists, Recursion, Binary Search, Sorting | Linear structures, recursive thinking, and searching in a smart way |
| 4 | Trees, Heaps, Tries | Hierarchical structures and priority-based problems |
| 5 | Graphs, Search, Backtracking | Networks, grids, shortest paths, and "try everything smartly" |
| 6 | Dynamic Programming, Greedy, Bits, Math, Advanced Structures, Mastery | The hardest problem families, engineering design problems, and how to think like a pro |

### How to read these books

1. **Go slowly.** Every chapter builds on the last. If something feels unclear, stop and re-read. Don't skip ahead.
2. **Type the code.** Don't copy and paste. Typing forces you to notice details.
3. **Predict before you run.** Before you read the result of an example, say what you think it will print.
4. **Do the exercises.** Each chapter ends with exercises. Try them *before* reading the answers.
5. **Keep a pattern notebook.** For each new pattern, write: *the signal* (how to recognize it), *the idea* (one sentence), *the template* (the code skeleton), and *the traps*. You will build this slowly from Book 2 on.

### Conventions

- `n` is the size of the input. `O(...)` is how the work grows with `n` (Chapter 10 explains it).
- Code blocks are self-contained. Where a block ends with `assert` lines, those lines show the expected results.
- Problems are named after the well-known LeetCode and NeetCode problems, so you can look them up. Links to LeetCode problems follow the pattern `https://leetcode.com/problems/<name-with-dashes>/`.
- Code uses modern Python (3.10 or newer). If you use an older version, only a few small things (like `list[int]` hints and `itertools.pairwise`) will differ.

---

## Contents

**Part 1: The Python you need**
1. How your solution runs
2. Names, objects, and mutability
3. Numbers and booleans
4. Control flow and functions
5. Strings
6. Lists and tuples
7. Dictionaries, sets, and the standard library toolkit
8. Comprehensions, unpacking, and idioms
9. Classes for data structures, input/output, and testing

**Part 2: Measuring and thinking**
10. Big-O: how to measure an algorithm
11. Amortized cost, recursion cost, and space
12. The problem-solving process
13. Interview communication
14. Exercises, interview questions, cheat sheet

---

# Part 1: The Python you need

You do not need all of Python for problem solving. You need a small, sharp subset, and you need to know the *cost* of each operation. Knowing that `list.pop(0)` is slow, or that `x in some_list` scans the whole list, is the difference between a solution that passes and one that times out.

---

## Chapter 1: How your solution runs

### 1.1 The shape of a problem

Every problem you meet, on LeetCode, in an interview, or at work, has the same parts:

- **Input:** what you are given (a list of numbers, a string, a tree).
- **Output:** what you must produce (a number, a list, `True` or `False`).
- **Constraints:** limits on the input (size, value range, special cases).

The **constraints** are a hint. If `n` can be 10^5, a solution that does n² work (10^10 steps) will be too slow. If `n` is at most 20, trying every subset (2^20, about a million) is fine. We will turn this into a lookup table in Chapter 10.

### 1.2 The LeetCode format

Most online judges give you a class with one method:

```python
class Solution:
    def twoSum(self, nums: list[int], target: int) -> list[int]:
        seen = {}                      # value -> index
        for i, x in enumerate(nums):
            need = target - x
            if need in seen:
                return [seen[need], i]
            seen[x] = i
        return []
```

`self` is just how Python methods work. You can ignore it. The part after `:` in the parameters (`list[int]`) is a **type hint**. Python does not enforce it. It documents what the function expects.

### 1.3 Running solutions on your own machine

Always test locally. Put the solution in a file and add `assert` lines:

```python
class Solution:
    def twoSum(self, nums: list[int], target: int) -> list[int]:
        seen = {}
        for i, x in enumerate(nums):
            if target - x in seen:
                return [seen[target - x], i]
            seen[x] = i
        return []

s = Solution()
assert s.twoSum([2, 7, 11, 15], 9) == [0, 1]
assert s.twoSum([3, 2, 4], 6) == [1, 2]
assert s.twoSum([3, 3], 6) == [0, 1]
print("all tests passed")
```

If an `assert` fails, Python stops and shows which line. That is exactly what you want: a loud, early failure.

**Tip:** Write your tests *before* your solution. Include the examples from the problem, plus your own edge cases (empty input, one element, all equal elements, negative numbers).

### 1.4 What "correct" means

A solution is correct only if it works for **all** valid inputs, not just the examples. The most common reason a solution fails is an edge case you did not think of. We will build a checklist for edge cases in Chapter 12.

---

## Chapter 2: Names, objects, and mutability

This is the most important Python idea for problem solving. Many "mysterious" bugs come from not understanding it.

### 2.1 Names are labels on objects

In Python, a variable is not a box that holds a value. It is a **name** (a label) stuck onto an **object**.

```python
a = [1, 2, 3]
b = a            # b is another label on the SAME list
b.append(4)
assert a == [1, 2, 3, 4]    # a changed too! There is only one list.
```

Picture it:

```text
a ──┐
    ├──► [1, 2, 3, 4]
b ──┘
```

To get an independent copy, you must create a new object:

```python
a = [1, 2, 3]
b = a.copy()     # or list(a), or a[:]
b.append(4)
assert a == [1, 2, 3]
assert b == [1, 2, 3, 4]
```

### 2.2 Identity vs. equality

- `==` asks: "do these have the same **value**?"
- `is` asks: "are these the **same object**?"

```python
x = [1, 2]
y = [1, 2]
assert x == y          # same value
assert x is not y      # different objects
z = x
assert z is x          # same object
```

**Rule:** use `==` to compare values. Use `is` only for `None` (`if node is None:`).

### 2.3 Mutable and immutable

| Type | Mutable? | Can be a dict key or set member? |
|---|---|---|
| `int`, `float`, `bool` | No | Yes |
| `str` | No | Yes |
| `tuple` (of immutables) | No | Yes |
| `frozenset` | No | Yes |
| `list` | **Yes** | **No** |
| `dict` | **Yes** | **No** |
| `set` | **Yes** | **No** |

**Immutable** means the object cannot change after creation. "Changing" a string creates a new string.

```python
s = "abc"
t = s + "d"       # new string; s is unchanged
assert s == "abc" and t == "abcd"
```

**Why dict keys must be immutable:** a dictionary finds keys using a *hash* computed from the key's value. If the value could change after you stored it, the stored position would no longer match, and you could never find it again. So Python refuses lists as keys:

```python
d = {}
try:
    d[[1, 2]] = "x"
except TypeError as e:
    assert "unhashable" in str(e)

d[(1, 2)] = "x"          # a tuple works
assert d[(1, 2)] == "x"
```

**A practical consequence:** when a problem needs "a set of lists" or "a dict keyed by a pair," convert to a tuple first. You will do this often: grouping anagrams uses `tuple(sorted(word))` or a tuple of counts as the key.

### 2.4 Passing objects to functions

When you pass a list to a function, the function receives a *new label on the same list*. If the function changes the list, the caller sees the change.

```python
def add_one(lst):
    lst.append(1)

data = []
add_one(data)
assert data == [1]
```

But if the function *rebinds* the name, the caller is unaffected:

```python
def reset(lst):
    lst = []          # rebinds the local name only

data = [1, 2]
reset(data)
assert data == [1, 2]
```

**This is vital in backtracking** (Book 5). You build a `path` list as you explore, and when you find an answer you must save a **copy** (`path[:]` or `list(path)`), because the same `path` object keeps changing afterward.

```python
results = []
path = []
for x in [1, 2]:
    path.append(x)
    results.append(path)        # BUG: stores the same list twice
assert results == [[1, 2], [1, 2]]

results = []
path = []
for x in [1, 2]:
    path.append(x)
    results.append(path[:])     # correct: stores a snapshot
assert results == [[1], [1, 2]]
```

### 2.5 The 2D list trap

```python
grid = [[0] * 3] * 3             # BUG: three labels on the SAME row
grid[0][0] = 1
assert grid == [[1, 0, 0], [1, 0, 0], [1, 0, 0]]

grid = [[0] * 3 for _ in range(3)]   # correct: three separate rows
grid[0][0] = 1
assert grid == [[1, 0, 0], [0, 0, 0], [0, 0, 0]]
```

`[0] * 3` is fine because integers are immutable. But `[row] * 3` repeats the *same row object*. Always build grids with a comprehension.

### 2.6 Shallow vs. deep copy

`a.copy()` makes a **shallow** copy: a new outer list that holds the *same* inner objects.

```python
import copy

a = [[1, 2], [3, 4]]
shallow = a.copy()
shallow[0].append(99)
assert a[0] == [1, 2, 99]       # inner list is shared

a = [[1, 2], [3, 4]]
deep = copy.deepcopy(a)
deep[0].append(99)
assert a[0] == [1, 2]           # fully independent
```

For a list of numbers, a shallow copy is enough. For a list of lists, you need `copy.deepcopy` or a comprehension like `[row[:] for row in a]`.

### 2.7 Truthiness

In `if` conditions, Python treats these as **False**: `False`, `None`, `0`, `0.0`, `""`, `[]`, `()`, `{}`, `set()`. Everything else is **True**.

```python
nums = []
if not nums:                # idiomatic way to check "empty"
    result = "empty"
else:
    result = "has items"
assert result == "empty"
```

**Trap:** `if x:` is False when `x == 0`. If `0` is a valid value, write `if x is not None:` instead.

### Exercises for Chapter 2

1. What does this print, and why?
   ```python
   a = [1, 2, 3]
   b = a
   b = b + [4]
   print(a)
   ```
2. Why does `{[1, 2]: "a"}` raise an error, and how would you fix it?
3. You write `dp = [[0] * m] * n` and update `dp[1][1] = 5`. What goes wrong?

*Answers.* (1) It prints `[1, 2, 3]`. `b + [4]` creates a new list, so `b` is rebound to the new object and `a` is untouched. (If it were `b.append(4)` or `b += [4]`, `a` would change too, because `+=` on a list extends it in place.) (2) Lists are mutable, so they are unhashable. Use a tuple: `{(1, 2): "a"}`. (3) All `n` rows are the same list object, so the change appears in every row. Use `[[0] * m for _ in range(n)]`.

---

## Chapter 3: Numbers and booleans

### 3.1 Integers never overflow

In C++ or Java, an `int` has a fixed size, and large results wrap around. In Python, integers grow as large as memory allows.

```python
big = 2 ** 100
assert big == 1267650600228229401496703205376
assert (10 ** 18) * (10 ** 18) == 10 ** 36
```

This removes a whole class of bugs. But when an interviewer says "assume 32-bit integers," they may want you to detect overflow yourself. In Python, you do that with an explicit comparison:

```python
INT_MAX = 2 ** 31 - 1
INT_MIN = -(2 ** 31)

def clamp32(x: int) -> int:
    return max(INT_MIN, min(INT_MAX, x))

assert clamp32(2 ** 40) == INT_MAX
assert clamp32(-5) == -5
```

### 3.2 Division: `/`, `//`, `%`

- `/` always gives a **float**: `7 / 2 == 3.5`.
- `//` is **floor division**: it rounds toward **negative infinity**.
- `%` is the remainder that matches `//`, so that `a == (a // b) * b + (a % b)`.

```python
assert 7 // 2 == 3
assert 7 % 2 == 1
assert -7 // 2 == -4        # floors toward negative infinity, NOT toward zero
assert -7 % 2 == 1          # the remainder is never negative when b > 0
assert divmod(-7, 2) == (-4, 1)
assert int(-7 / 2) == -3    # int() truncates toward zero
```

**Why this matters:** in C++ and Java, `-7 / 2` is `-3` and `-7 % 2` is `-1`. In Python they are `-4` and `1`. When a problem involves negative numbers (modular arithmetic, circular arrays, "wrap around"), Python's `%` is usually *friendlier*: `(i - 1) % n` correctly wraps index 0 to `n - 1`.

```python
n = 5
assert (0 - 1) % n == 4      # wraps around to the last index
assert (4 + 1) % n == 0      # wraps to the first index
```

### 3.3 Floats are approximate

```python
assert 0.1 + 0.2 != 0.3
import math
assert math.isclose(0.1 + 0.2, 0.3)
```

Floats store binary approximations. **Rule:** never compare floats with `==`. Use `math.isclose` or compare with a small tolerance. When you can, avoid floats: work with integers (cents instead of dollars, or cross-multiply fractions instead of dividing).

```python
# Compare a/b with c/d without floats (b, d > 0)
def frac_less(a, b, c, d):
    return a * d < c * b

assert frac_less(1, 3, 1, 2) is True
```

### 3.4 Infinity

For "the smallest so far" or "the largest so far" logic, start with infinity:

```python
import math

best = math.inf          # same as float("inf")
for x in [5, 3, 8]:
    best = min(best, x)
assert best == 3
assert -math.inf < -10 ** 100 < 0 < 10 ** 100 < math.inf
```

### 3.5 Handy math functions

```python
import math

assert math.gcd(12, 18) == 6
assert math.isqrt(17) == 4          # exact integer square root, no float error
assert math.comb(5, 2) == 10        # "5 choose 2"
assert math.factorial(5) == 120
assert pow(2, 10, 1000) == 24       # (2**10) % 1000, fast even for huge exponents
assert abs(-5) == 5
assert max(3, 9, 4) == 9
assert min([4, 1, 7]) == 1
assert sum([1, 2, 3]) == 6
```

Prefer `math.isqrt(x)` over `int(x ** 0.5)`, which can be off by one for large numbers.

### 3.6 Booleans are integers

`True == 1` and `False == 0`. You can add them, which is handy for counting.

```python
assert True + True == 2
nums = [3, 8, 2, 9]
count_big = sum(x > 5 for x in nums)    # counts how many are > 5
assert count_big == 2
```

### 3.7 Chained comparisons

Python lets you write `0 <= i < n` instead of `i >= 0 and i < n`.

```python
i, n = 3, 5
assert 0 <= i < n
```

Boundary checks in grids and arrays become short and readable.

### Exercises for Chapter 3

1. What are `-9 // 4` and `-9 % 4`? Check that `a == (a // b) * b + a % b`.
2. Write `is_perfect_square(x)` without using floats.
3. How can you compute `(a ** b) % m` quickly when `b` is huge?

*Answers.* (1) `-9 // 4 == -3` and `-9 % 4 == 3`, because `-3 * 4 + 3 == -9`. (2) `r = math.isqrt(x); return r * r == x` (for `x >= 0`). (3) Use `pow(a, b, m)`, which does modular fast exponentiation in O(log b) steps.

---

## Chapter 4: Control flow and functions

### 4.1 Loops you will use all the time

```python
# range(stop), range(start, stop), range(start, stop, step)
assert list(range(5)) == [0, 1, 2, 3, 4]
assert list(range(2, 10, 3)) == [2, 5, 8]
assert list(range(4, -1, -1)) == [4, 3, 2, 1, 0]     # counting down
```

`range` stops *before* `stop`. To count down from `n - 1` to `0`, write `range(n - 1, -1, -1)`.

**`enumerate`** gives you the index and the value together. Prefer it to `range(len(x))`.

```python
letters = ["a", "b", "c"]
pairs = []
for i, ch in enumerate(letters):
    pairs.append((i, ch))
assert pairs == [(0, "a"), (1, "b"), (2, "c")]

assert list(enumerate(letters, start=1)) == [(1, "a"), (2, "b"), (3, "c")]
```

**`zip`** walks several sequences together and stops at the shortest.

```python
a = [1, 2, 3]
b = [10, 20, 30]
assert [x + y for x, y in zip(a, b)] == [11, 22, 33]
assert list(zip("ab", [1, 2, 3])) == [("a", 1), ("b", 2)]
```

**`reversed`** walks a sequence backward without making a copy.

```python
assert list(reversed([1, 2, 3])) == [3, 2, 1]
```

**`while`** is for loops where you do not know the number of steps in advance. Two-pointer algorithms (Book 2) use `while left < right:`.

**`break`** leaves the loop. **`continue`** skips to the next iteration.

### 4.2 `for ... else`

The `else` block runs only if the loop **finished without `break`**. It is perfect for "search, and handle the not-found case."

```python
def first_negative_index(nums):
    for i, x in enumerate(nums):
        if x < 0:
            result = i
            break
    else:
        result = -1          # no break happened: nothing negative
    return result

assert first_negative_index([3, -1, 4]) == 1
assert first_negative_index([3, 1, 4]) == -1
```

### 4.3 The conditional expression

```python
x = 7
label = "odd" if x % 2 else "even"
assert label == "odd"
```

### 4.4 Functions

```python
def area(width, height=1):
    return width * height

assert area(3) == 3
assert area(3, 4) == 12
assert area(height=5, width=2) == 10      # keyword arguments
```

A function can return several values. Python packs them into a **tuple**, and you unpack them on the left:

```python
def min_and_max(nums):
    return min(nums), max(nums)

lo, hi = min_and_max([4, 1, 9])
assert (lo, hi) == (1, 9)
```

**`*args` and `**kwargs`** collect extra positional and keyword arguments:

```python
def total(*args):
    return sum(args)

assert total(1, 2, 3) == 6
assert total() == 0
```

### 4.5 The mutable default argument trap

Default values are created **once**, when the function is defined, and then shared by every call.

```python
def bad(x, acc=[]):
    acc.append(x)
    return acc

assert bad(1) == [1]
assert bad(2) == [1, 2]       # surprise: the same list is reused

def good(x, acc=None):
    if acc is None:
        acc = []
    acc.append(x)
    return acc

assert good(1) == [1]
assert good(2) == [2]
```

Use `None` as the default and create the new list inside.

### 4.6 Nested functions and `nonlocal`

You will write many **helper functions inside** your solution, especially for recursion (DFS, backtracking). The inner function can *read* variables of the outer function. To *reassign* one, declare it `nonlocal`.

```python
def count_even(nums):
    count = 0

    def visit(i):
        nonlocal count              # we are reassigning count
        if i == len(nums):
            return
        if nums[i] % 2 == 0:
            count += 1
        visit(i + 1)

    visit(0)
    return count

assert count_even([1, 2, 4, 5]) == 2
```

If the outer variable is a **list or dict that you only mutate** (not reassign), you do not need `nonlocal`:

```python
def collect_even(nums):
    out = []

    def visit(i):
        if i == len(nums):
            return
        if nums[i] % 2 == 0:
            out.append(nums[i])     # mutation: no nonlocal needed
        visit(i + 1)

    visit(0)
    return out

assert collect_even([1, 2, 4, 5]) == [2, 4]
```

### 4.7 A closure surprise

Inner functions capture **variables**, not **values**. This matters in loops:

```python
funcs = [lambda: i for i in range(3)]
assert [f() for f in funcs] == [2, 2, 2]      # all see the final i

funcs = [lambda i=i: i for i in range(3)]     # bind the current value as a default
assert [f() for f in funcs] == [0, 1, 2]
```

### 4.8 Recursion in Python

A function that calls itself is **recursive**. Python limits the depth of recursion (about 1000 calls by default), because each call uses memory.

```python
import sys

assert sys.getrecursionlimit() >= 1000

def depth(n):
    return 0 if n == 0 else 1 + depth(n - 1)

assert depth(500) == 500
```

If a problem could recurse more than about 1000 levels deep (a linked list of 10^5 nodes, or a path-shaped tree), either convert the recursion to a loop with an explicit stack (Books 3 and 4) or raise the limit with `sys.setrecursionlimit(...)` when you are sure the memory is fine. Python does **not** optimize tail calls, so "tail recursion" does not save you here.

### 4.9 Lambdas and sorting keys

A **lambda** is a tiny unnamed function: `lambda x: x * 2`. The main use is as a `key` for sorting and for `min`/`max`:

```python
words = ["pear", "fig", "banana"]
assert sorted(words, key=len) == ["fig", "pear", "banana"]
assert max(words, key=len) == "banana"
assert min(words, key=lambda w: w[-1]) == "banana"     # smallest last letter ("a")
```

### 4.10 Swapping without a temporary

```python
a, b = 1, 2
a, b = b, a
assert (a, b) == (2, 1)

arr = [10, 20, 30]
arr[0], arr[2] = arr[2], arr[0]
assert arr == [30, 20, 10]
```

The right side is fully evaluated before anything is assigned, which is why this works.

### Exercises for Chapter 4

1. Write `second_largest(nums)` that returns `None` if there are fewer than two distinct values. Use one pass.
2. What does `[f() for f in [lambda: k for k in range(3)]]` produce, and why?
3. Rewrite a search loop with `for ... else` so it returns the index of the first value over 100, or `-1`.

*Answers.* (1) Track `first` and `second` as `-inf`. For each `x`: if `x > first`, then `second, first = first, x`; elif `first > x > second`, then `second = x`. At the end, return `None` if `second` is still `-inf`. (2) `[2, 2, 2]`, because each lambda looks up `k` when called, after the loop ended with `k == 2`. (3) See Section 4.2: use `break` after setting the index, and put `-1` in the `else`.

---

## Chapter 5: Strings

Strings appear in a huge share of problems. The key facts: they are **immutable**, they are sequences of characters, and many operations copy.

### 5.1 Indexing and slicing

```python
s = "hello"
assert s[0] == "h"
assert s[-1] == "o"             # negative index counts from the end
assert s[1:3] == "el"           # start inclusive, stop exclusive
assert s[:2] == "he"
assert s[3:] == "lo"
assert s[::-1] == "olleh"       # reversed copy
assert s[::2] == "hlo"          # every second character
assert len(s) == 5
```

**Costs:** `s[i]` is O(1). A slice `s[a:b]` copies, so it is O(b - a). In a loop, slicing can secretly turn an O(n) algorithm into O(n²). Prefer passing indices.

### 5.2 Strings cannot be changed

```python
s = "cat"
try:
    s[0] = "b"
except TypeError:
    pass
else:
    raise AssertionError("strings should be immutable")

assert "b" + s[1:] == "bat"       # build a new string instead
```

### 5.3 Building strings efficiently

Repeated `+=` in a loop can be slow for big inputs, because each step may copy the whole string. Collect pieces in a **list** and `join` once:

```python
parts = []
for i in range(5):
    parts.append(str(i))
assert "".join(parts) == "01234"
assert ",".join(["a", "b", "c"]) == "a,b,c"
```

To work on characters you want to change, convert to a list, edit, and join back:

```python
chars = list("hello")
chars[0] = "j"
assert "".join(chars) == "jello"
```

### 5.4 Useful methods

```python
s = "  Hello, World  "
assert s.strip() == "Hello, World"
assert "Hello".lower() == "hello"
assert "Hello".upper() == "HELLO"
assert "a,b,,c".split(",") == ["a", "b", "", "c"]
assert "  a   b ".split() == ["a", "b"]            # no argument: splits on any whitespace
assert "hello".startswith("he") and "hello".endswith("lo")
assert "banana".count("an") == 2                   # non-overlapping count
assert "hello".find("l") == 2
assert "hello".find("z") == -1                     # find returns -1 if missing
assert "hello".replace("l", "L") == "heLLo"
assert "abc".isalpha() and "123".isdigit() and "a1".isalnum()
```

`find` returns `-1` when missing. `index` does the same search but **raises `ValueError`** when missing. Pick based on whether "missing" is normal.

### 5.5 Characters and numbers

`ord(c)` gives a character's code number. `chr(n)` goes back. Lowercase letters are consecutive, so subtracting `ord('a')` maps `a..z` to `0..25`. This lets you use a small array instead of a dictionary when the alphabet is fixed:

```python
assert ord("a") == 97
assert chr(98) == "b"

counts = [0] * 26
for ch in "banana":
    counts[ord(ch) - ord("a")] += 1
assert counts[0] == 3          # three 'a'
assert counts[1] == 1          # one 'b'
assert counts[13] == 2         # two 'n'
```

### 5.6 Comparing strings

Strings compare **character by character using code numbers** (dictionary order, with uppercase before lowercase):

```python
assert "apple" < "banana"
assert "Z" < "a"               # uppercase letters come before lowercase
assert "10" < "9"              # compares "1" with "9", not numbers
assert "ab" < "abc"            # a prefix is smaller
```

### 5.7 A typical string task

```python
def is_palindrome(s: str) -> bool:
    cleaned = [c.lower() for c in s if c.isalnum()]
    return cleaned == cleaned[::-1]

assert is_palindrome("A man, a plan, a canal: Panama")
assert not is_palindrome("race a car")
assert is_palindrome("")
```

This uses O(n) extra memory. In Book 2 you will learn the **two-pointer** version that uses O(1) extra memory.

### 5.8 String costs

| Operation | Cost |
|---|---|
| `s[i]` | O(1) |
| `len(s)` | O(1) |
| `s[a:b]` | O(b - a) |
| `s + t` | O(len(s) + len(t)) |
| `s == t` | O(min length) in the worst case |
| `x in s` (substring search) | O(n * m) worst case, usually faster |
| `s.split()`, `s.join(...)`, `s.replace(...)` | O(n) |
| `sorted(s)` | O(n log n) |

### Exercises for Chapter 5

1. Write `is_anagram(a, b)` in O(n) time using a 26-slot array.
2. Why is `result += ch` inside a loop over 10^6 characters a risk, and what is the safer way?
3. What does `"abc"[5:]` return? What does `"abc"[5]` do?

*Answers.* (1) Return `False` if lengths differ. Increment the slot for each character of `a` and decrement for `b`. All slots must end at zero. (2) It may copy the string every step (O(n²) in the worst case). Append to a list and `"".join(...)` once. (3) Slicing is forgiving and returns `""`. Indexing out of range raises `IndexError`.

---

## Chapter 6: Lists and tuples

A Python **list** is a *dynamic array*: a block of memory holding references to objects, which grows automatically. It is the most used structure in problem solving, so you need to know exactly what is cheap and what is expensive.

### 6.1 Cost table

| Operation | Cost | Notes |
|---|---|---|
| `a[i]`, `a[i] = x` | O(1) | direct jump |
| `len(a)` | O(1) | |
| `a.append(x)` | O(1) amortized | see Chapter 11 |
| `a.pop()` (last) | O(1) | |
| `a.pop(i)`, `del a[i]` | O(n) | shifts everything after `i` |
| `a.pop(0)`, `a.insert(0, x)` | **O(n)** | the classic trap: use `deque` instead |
| `a.insert(i, x)` | O(n) | |
| `x in a`, `a.index(x)`, `a.remove(x)`, `a.count(x)` | **O(n)** | scans the list |
| `a[i:j]` | O(j - i) | creates a copy |
| `a + b` | O(n + m) | new list |
| `a.extend(b)` | O(m) | |
| `a.sort()`, `sorted(a)` | O(n log n) | |
| `a.reverse()` | O(n) | |
| `min(a)`, `max(a)`, `sum(a)` | O(n) | |
| `a == b` | O(n) | |
| `a.copy()`, `a[:]` | O(n) | |

**The biggest trap:** using a list as a *queue* with `pop(0)`. Every call shifts all remaining items. Use `collections.deque` (Chapter 7).

**The second biggest trap:** `x in some_list` inside a loop. That is O(n) per check, so the loop becomes O(n²). Use a `set` for membership tests.

### 6.2 Slicing

```python
a = [10, 20, 30, 40, 50]
assert a[1:4] == [20, 30, 40]
assert a[:2] == [10, 20]
assert a[-2:] == [40, 50]
assert a[::-1] == [50, 40, 30, 20, 10]
assert a[::2] == [10, 30, 50]
```

Slices create **copies**. `b = a[:]` is a shallow copy of the entire list.

### 6.3 Sorting

```python
a = [3, 1, 2]
result = a.sort()                  # sorts IN PLACE and returns None
assert result is None and a == [1, 2, 3]

b = [3, 1, 2]
assert sorted(b) == [1, 2, 3]      # returns a NEW list
assert b == [3, 1, 2]              # original is unchanged
assert sorted(b, reverse=True) == [3, 2, 1]
```

A classic bug is writing `a = a.sort()`, which sets `a` to `None`.

**Sort keys** let you sort by anything. A tuple key sorts by the first item, then ties by the second, and so on. Use a minus sign on numbers to sort one part in descending order:

```python
people = [("ann", 30), ("bob", 25), ("cy", 30)]
people.sort(key=lambda p: (-p[1], p[0]))     # age descending, then name ascending
assert people == [("ann", 30), ("cy", 30), ("bob", 25)]
```

**Python's sort is stable:** items that compare equal keep their original relative order.

```python
words = ["bb", "a", "cc", "d"]
assert sorted(words, key=len) == ["a", "d", "bb", "cc"]    # "a" before "d", "bb" before "cc"
```

Python uses **Timsort**: O(n log n) worst case, close to O(n) on nearly sorted data.

### 6.4 Lists as stacks

A stack is "last in, first out." A list does this perfectly with `append` and `pop()` (both O(1)).

```python
stack = []
stack.append(1)
stack.append(2)
assert stack[-1] == 2          # peek at the top
assert stack.pop() == 2
assert stack == [1]
assert not []                  # an empty stack is falsy
```

### 6.5 Rotating and other slicing tricks

```python
def rotate_right(a, k):
    if not a:
        return a[:]
    k %= len(a)
    return a[-k:] + a[:-k] if k else a[:]

assert rotate_right([1, 2, 3, 4, 5], 2) == [4, 5, 1, 2, 3]
assert rotate_right([1, 2, 3, 4, 5], 7) == [4, 5, 1, 2, 3]
assert rotate_right([], 3) == []
```

### 6.6 Tuples

A tuple is an **immutable** sequence. Use it for fixed groups of values: coordinates, `(distance, node)` pairs, dictionary keys.

```python
point = (3, 4)
x, y = point                    # unpacking
assert x == 3 and y == 4
assert (1, 2) < (1, 3) < (2, 0)     # compared item by item
assert min([(2, "b"), (1, "z"), (1, "a")]) == (1, "a")

visited = {(0, 0), (0, 1)}
assert (0, 1) in visited
```

A one-element tuple needs a trailing comma: `(5,)`. Without it, `(5)` is just the number 5.

### 6.7 Building and initializing lists

```python
n = 4
zeros = [0] * n
assert zeros == [0, 0, 0, 0]
none_list = [None] * n
grid = [[0] * 3 for _ in range(2)]       # 2 rows, 3 columns
assert grid == [[0, 0, 0], [0, 0, 0]]
assert list(range(1, 4)) == [1, 2, 3]
assert list("abc") == ["a", "b", "c"]
```

### Exercises for Chapter 6

1. Why is `while a: x = a.pop(0)` risky for large lists?
2. Sort a list of `(name, score)` pairs by score descending, then name ascending.
3. What is the cost of building a list with `result = result + [x]` in a loop of `n` steps?

*Answers.* (1) `pop(0)` is O(n), so the loop is O(n²). Use `deque` and `popleft()`. (2) `pairs.sort(key=lambda p: (-p[1], p[0]))`. (3) Each `+` copies the list, so the total is O(n²). Use `append`, which makes it O(n).

---

## Chapter 7: Dictionaries, sets, and the standard library toolkit

This chapter is your toolbox. Almost every solution in the next five books uses something from it.

### 7.1 Dictionaries (hash maps)

A **dictionary** maps **keys** to **values**. Looking up a key is **O(1) on average**, no matter how large the dictionary is. This is the single most useful trick in problem solving: *trade memory for speed by remembering things you have seen.*

```python
d = {"a": 1, "b": 2}
d["c"] = 3
assert d["a"] == 1
assert "b" in d                 # O(1) membership test on keys
assert d.get("z") is None       # get returns None if missing (no error)
assert d.get("z", 0) == 0       # ... or a default you choose
assert len(d) == 3
del d["c"]
assert d.pop("b") == 2
assert d == {"a": 1}
```

Indexing a missing key with `d["z"]` raises `KeyError`. Use `get` or `in` when the key might be missing.

**Counting** with `get`:

```python
counts = {}
for ch in "banana":
    counts[ch] = counts.get(ch, 0) + 1
assert counts == {"b": 1, "a": 3, "n": 2}
```

**Iterating:**

```python
d = {"x": 1, "y": 2}
assert list(d) == ["x", "y"]                    # keys
assert list(d.values()) == [1, 2]
assert list(d.items()) == [("x", 1), ("y", 2)]
```

Since Python 3.7, dictionaries remember **insertion order**.

**Never change a dictionary's size while looping over it.** Loop over `list(d)` (a copy) if you need to delete items.

### 7.2 How a hash table works (the idea)

You do not need to build one, but you should know why it is fast and when it is not.

1. Python computes a **hash**, an integer, from the key.
2. It uses the hash to pick a **slot** in an internal array.
3. It stores or finds the key's entry in that slot.

```text
key "cat" ──hash──► 8231 ──mod array size──► slot 3 ──► ("cat", value)
```

Two different keys can land in the same slot. This is a **collision**. Python resolves collisions by probing for another free slot. When the table gets too full, Python allocates a bigger array and re-inserts everything (**resizing**). With a good hash function, collisions are rare, so operations are O(1) **on average**. In the (very unlikely) worst case, they degrade to O(n).

**Consequences you should remember:**
- Keys must be **hashable** (immutable): numbers, strings, tuples of hashables.
- Lookups do **not** depend on the order of the keys.
- Two equal keys must have equal hashes. (`1` and `1.0` and `True` are treated as the same key!)

### 7.3 `defaultdict`: no more "if key not in d"

```python
from collections import defaultdict

groups = defaultdict(list)       # missing key -> new empty list
for w in ["eat", "tea", "tan", "ate", "nat", "bat"]:
    groups[tuple(sorted(w))].append(w)

result = sorted(sorted(g) for g in groups.values())
assert result == [["ate", "eat", "tea"], ["bat"], ["nat", "tan"]]

freq = defaultdict(int)          # missing key -> 0
for x in [1, 2, 1]:
    freq[x] += 1
assert freq[1] == 2
```

Warning: *reading* a missing key from a `defaultdict` **creates** it. Use `key in d` to check without side effects.

### 7.4 `Counter`: counting made easy

```python
from collections import Counter

c = Counter("banana")
assert c["a"] == 3 and c["n"] == 2
assert c["z"] == 0                         # missing keys give 0 (and are not inserted)
assert c.most_common(1) == [("a", 3)]
assert Counter("listen") == Counter("silent")      # anagram check in one line
assert Counter([1, 1, 2]) + Counter([2, 3]) == Counter({1: 2, 2: 2, 3: 1})

c.update("aa")                             # add more counts
assert c["a"] == 5
```

`most_common(k)` costs O(n log k) (it uses a heap). For a plain "top K", see Book 4.

### 7.5 Sets

A **set** is an unordered collection of unique, hashable items with O(1) average membership tests.

```python
s = {1, 2, 3}
s.add(4)
s.discard(10)            # no error if missing
assert 2 in s            # O(1) on average
assert len(set([1, 1, 2])) == 2           # remove duplicates

a, b = {1, 2, 3}, {2, 3, 4}
assert a | b == {1, 2, 3, 4}       # union
assert a & b == {2, 3}             # intersection
assert a - b == {1}                # difference
assert a ^ b == {1, 4}             # symmetric difference
assert {1, 2} <= a                 # subset
```

`s.remove(x)` raises `KeyError` if `x` is missing. `s.discard(x)` does not.

An empty set is `set()`, not `{}` (which is an empty dictionary).

**When to use a set:** "have I seen this?", "remove duplicates", "does this value exist?", "visited nodes."

### 7.6 `deque`: a real queue

`collections.deque` ("deck") is a double-ended queue. Adding or removing at **either end** is O(1).

```python
from collections import deque

q = deque([1, 2, 3])
q.append(4)              # add to the right
q.appendleft(0)          # add to the left
assert q.popleft() == 0  # remove from the left, O(1)
assert q.pop() == 4      # remove from the right
assert list(q) == [1, 2, 3]
assert q[0] == 1         # peek at the front

window = deque(maxlen=3)   # a bounded deque drops the oldest item automatically
for x in range(5):
    window.append(x)
assert list(window) == [2, 3, 4]
```

Accessing the *middle* by index (`q[i]`) is O(n), unlike a list. Use a deque for queues (BFS) and for the monotonic-queue pattern (Book 3).

### 7.7 `heapq`: a priority queue

A **heap** keeps the *smallest* item available at index 0. Pushing and popping cost O(log n). Python's `heapq` is a **min-heap** built on a plain list.

```python
import heapq

h = []
for x in [5, 1, 4]:
    heapq.heappush(h, x)
assert h[0] == 1                   # peek at the smallest: O(1)
assert heapq.heappop(h) == 1
assert heapq.heappop(h) == 4

nums = [5, 1, 4, 2]
heapq.heapify(nums)                # turns a list into a heap in O(n)
assert nums[0] == 1

# Python has no max-heap: push negated values.
mh = []
for x in [5, 1, 4]:
    heapq.heappush(mh, -x)
assert -heapq.heappop(mh) == 5

assert heapq.nlargest(2, [5, 1, 4, 2]) == [5, 4]
assert heapq.nsmallest(2, [5, 1, 4, 2]) == [1, 2]
```

Push tuples to order by the first item: `heapq.heappush(h, (priority, item))`. Book 4 covers heaps in depth, including the tie-breaking trap in Chapter 9 below.

### 7.8 `bisect`: binary search in a sorted list

```python
import bisect

a = [1, 3, 3, 5]
assert bisect.bisect_left(a, 3) == 1     # first index where 3 could be inserted
assert bisect.bisect_right(a, 3) == 3    # index after the last 3
assert bisect.bisect_left(a, 4) == 3     # where 4 would go
bisect.insort(a, 4)                      # insert while keeping the list sorted (O(n) shift)
assert a == [1, 3, 3, 4, 5]
```

`bisect_left(a, x)` returns the first position where `a[pos] >= x`. `bisect_right(a, x)` returns the first position where `a[pos] > x`. Book 3 explains how to think about these.

### 7.9 `itertools`: loops as building blocks

```python
from itertools import accumulate, combinations, permutations, product, pairwise

assert list(accumulate([1, 2, 3, 4])) == [1, 3, 6, 10]            # running sums
assert list(accumulate([1, 2, 3], initial=0)) == [0, 1, 3, 6]     # prefix sums with a leading 0
assert list(combinations([1, 2, 3], 2)) == [(1, 2), (1, 3), (2, 3)]
assert list(permutations([1, 2, 3], 2))[:3] == [(1, 2), (1, 3), (2, 1)]
assert list(product("ab", repeat=2)) == [("a", "a"), ("a", "b"), ("b", "a"), ("b", "b")]
assert list(pairwise([1, 2, 4])) == [(1, 2), (2, 4)]              # Python 3.10+
```

`accumulate(..., initial=0)` is the fastest way to build a **prefix sum** array (Book 2). `combinations` and `permutations` are great for brute force on small inputs and for checking your fast solution.

### 7.10 `functools`: caching and custom ordering

```python
from functools import cache, cmp_to_key

@cache                      # remembers results: this turns slow recursion into fast DP
def fib(n):
    return n if n < 2 else fib(n - 1) + fib(n - 2)

assert fib(50) == 12586269025


def largest_number(nums):
    strs = [str(x) for x in nums]

    def compare(a, b):
        if a + b > b + a:
            return -1       # a should come first
        if a + b < b + a:
            return 1
        return 0

    strs.sort(key=cmp_to_key(compare))
    out = "".join(strs)
    return "0" if out[0] == "0" else out

assert largest_number([3, 30, 34, 5, 9]) == "9534330"
assert largest_number([0, 0]) == "0"
```

`@cache` (or `@lru_cache(maxsize=None)` in older versions) is your best friend for top-down dynamic programming in Book 6.

### 7.11 `OrderedDict`: remember the order for caches

```python
from collections import OrderedDict

od = OrderedDict(a=1, b=2, c=3)
od.move_to_end("a")                      # make "a" the most recent
assert list(od) == ["b", "c", "a"]
key, value = od.popitem(last=False)      # remove the oldest
assert (key, value) == ("b", 2)
```

This is the shortcut for the LRU cache problem (Book 3).

### 7.12 Cost table: which structure for which job

| Structure | Add | Remove | Lookup | Ordered? | Best for |
|---|---|---|---|---|---|
| `list` | O(1) end, O(n) middle | O(1) end, O(n) middle | O(n) search, O(1) index | by position | indexed access, stacks |
| `dict` | O(1) avg | O(1) avg | O(1) avg | insertion order | key → value, counting, memo |
| `set` | O(1) avg | O(1) avg | O(1) avg | none | membership, uniqueness |
| `deque` | O(1) both ends | O(1) both ends | O(n) middle | by position | queues, sliding windows |
| `heapq` (list) | O(log n) | O(log n) min | O(1) min only | partial (heap order) | smallest/largest first |
| sorted list + `bisect` | O(n) insert | O(n) delete | O(log n) | sorted | rank queries, static data |

### Exercises for Chapter 7

1. You loop over a list of 10^5 items and, for each, check `x in other_list`. How do you make it fast?
2. Group words by their sorted letters in O(total letters × log) time.
3. How do you emulate a max-heap with `heapq`?
4. What is the difference between `bisect_left` and `bisect_right` when the value is present?

*Answers.* (1) Convert `other_list` to a `set` once (O(m)), then each check is O(1). (2) See `defaultdict` above. (3) Push `-x` and negate on pop (or push `(-priority, item)` tuples). (4) `bisect_left` returns the index of the *first* equal item. `bisect_right` returns the index just *after the last* equal item.

---

## Chapter 8: Comprehensions, unpacking, and idioms

### 8.1 Comprehensions

A **comprehension** builds a collection in one readable line.

```python
squares = [x * x for x in range(5)]
assert squares == [0, 1, 4, 9, 16]

evens = [x for x in range(10) if x % 2 == 0]
assert evens == [0, 2, 4, 6, 8]

lookup = {w: len(w) for w in ["a", "bb"]}          # dictionary comprehension
assert lookup == {"a": 1, "bb": 2}

unique_lengths = {len(w) for w in ["a", "b", "cc"]}      # set comprehension
assert unique_lengths == {1, 2}

pairs = [(i, j) for i in range(2) for j in range(2)]      # nested loops, read left to right
assert pairs == [(0, 0), (0, 1), (1, 0), (1, 1)]

flat = [x for row in [[1, 2], [3]] for x in row]          # flatten
assert flat == [1, 2, 3]
```

If a comprehension needs more than one condition and nested levels, a normal loop is clearer. Readability wins.

### 8.2 Generator expressions

Use parentheses instead of brackets for a **lazy** version that does not build a list:

```python
total = sum(x * x for x in range(1000))      # no big list in memory
assert total == 332833500

assert any(x > 3 for x in [1, 5])
assert all(x > 0 for x in [1, 2])
assert sum(1 for c in "banana" if c == "a") == 3
```

`any` stops at the first `True`. `all` stops at the first `False`.

### 8.3 Unpacking

```python
first, *rest = [1, 2, 3, 4]
assert first == 1 and rest == [2, 3, 4]

*head, last = [1, 2, 3]
assert head == [1, 2] and last == 3

a, (b, c) = 1, (2, 3)          # nested
assert (a, b, c) == (1, 2, 3)

def add3(x, y, z):
    return x + y + z

assert add3(*[1, 2, 3]) == 6   # spread a list into arguments
```

### 8.4 `min`, `max`, and `sorted` with `key`

```python
words = ["apple", "fig", "kiwi"]
assert max(words, key=len) == "apple"
assert min(words, key=lambda w: (len(w), w)) == "fig"
assert max([], default=0) == 0                  # avoids ValueError on empty input
assert sorted([3, 1, 2], reverse=True) == [3, 2, 1]
```

### 8.5 Matrices (lists of lists)

```python
matrix = [[1, 2], [3, 4]]
transpose = [list(row) for row in zip(*matrix)]
assert transpose == [[1, 3], [2, 4]]

rotated_clockwise = [list(row) for row in zip(*matrix[::-1])]
assert rotated_clockwise == [[3, 1], [4, 2]]

rows, cols = len(matrix), len(matrix[0])
assert (rows, cols) == (2, 2)
total = sum(sum(row) for row in matrix)
assert total == 10
```

### 8.6 The four-directions idiom for grids

```python
DIRECTIONS = [(1, 0), (-1, 0), (0, 1), (0, -1)]

def neighbors(r, c, rows, cols):
    for dr, dc in DIRECTIONS:
        nr, nc = r + dr, c + dc
        if 0 <= nr < rows and 0 <= nc < cols:       # chained comparison
            yield nr, nc

assert sorted(neighbors(0, 0, 3, 3)) == [(0, 1), (1, 0)]
assert len(list(neighbors(1, 1, 3, 3))) == 4
```

### 8.7 Converting between types

```python
assert list(map(int, "123")) == [1, 2, 3]
assert int("101", 2) == 5                        # parse base 2
assert bin(5) == "0b101"
assert bin(5)[2:] == "101"
assert str(123) == "123"
assert int("  42 ") == 42                        # int() ignores surrounding spaces
assert dict(zip("abc", [1, 2, 3])) == {"a": 1, "b": 2, "c": 3}
assert sorted(set([3, 1, 3, 2])) == [1, 2, 3]
assert tuple([1, 2]) == (1, 2)
```

### 8.8 Idioms worth memorizing

| Instead of… | Write… |
|---|---|
| `for i in range(len(a)): x = a[i]` | `for x in a:` or `for i, x in enumerate(a):` |
| `if len(a) == 0:` | `if not a:` |
| `if x == None:` | `if x is None:` |
| `tmp = a; a = b; b = tmp` | `a, b = b, a` |
| `if key in d: d[key] += 1 else: d[key] = 1` | `d[key] = d.get(key, 0) + 1` or `Counter` |
| a manual loop to find the max | `max(items, key=...)` |
| `s = s + c` in a long loop | collect in a list, then `"".join(parts)` |
| `result == True` | `result` (or `result is True` if you must) |

### Exercises for Chapter 8

1. In one line, get the squares of the even numbers in `nums`.
2. Transpose a matrix, then reverse each row. What operation did you perform?
3. What does `max([], default=-1)` return?

*Answers.* (1) `[x * x for x in nums if x % 2 == 0]`. (2) A 90° clockwise rotation. (3) `-1`.

---

## Chapter 9: Classes for data structures, input/output, and testing

### 9.1 Why classes appear

Problems that give you a **linked list** or a **tree** pass you objects. Those objects are made from tiny classes. You only need to understand the shape.

```python
class ListNode:
    def __init__(self, val=0, next=None):
        self.val = val
        self.next = next

class TreeNode:
    def __init__(self, val=0, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right
```

`__init__` runs when you create an object: `ListNode(5)`. `self.val` stores data on that object.

### 9.2 Helpers you will reuse in Books 3 and 4

Testing linked-list and tree problems is painful without helpers. Build these once.

```python
from collections import deque


class ListNode:
    def __init__(self, val=0, next=None):
        self.val = val
        self.next = next


class TreeNode:
    def __init__(self, val=0, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right


def build_list(values):
    """[1, 2, 3] -> 1 -> 2 -> 3"""
    dummy = ListNode()
    tail = dummy
    for v in values:
        tail.next = ListNode(v)
        tail = tail.next
    return dummy.next


def list_to_array(head):
    out = []
    while head:
        out.append(head.val)
        head = head.next
    return out


def build_tree(values):
    """Level-order list with None for missing children, as LeetCode shows it."""
    if not values or values[0] is None:
        return None
    root = TreeNode(values[0])
    queue = deque([root])
    i = 1
    while queue and i < len(values):
        node = queue.popleft()
        if i < len(values) and values[i] is not None:
            node.left = TreeNode(values[i])
            queue.append(node.left)
        i += 1
        if i < len(values) and values[i] is not None:
            node.right = TreeNode(values[i])
            queue.append(node.right)
        i += 1
    return root


def inorder(root):
    if root is None:
        return []
    return inorder(root.left) + [root.val] + inorder(root.right)


assert list_to_array(build_list([1, 2, 3])) == [1, 2, 3]
assert list_to_array(build_list([])) == []
assert inorder(build_tree([1, 2, 3, None, 4])) == [2, 4, 1, 3]
```

Notice the **dummy node** trick in `build_list`. It avoids a special case for the first node. You will use it constantly in Book 3.

### 9.3 Dataclasses

A **dataclass** writes the boring methods for you:

```python
from dataclasses import dataclass

@dataclass(frozen=True)          # frozen -> immutable and hashable
class Point:
    x: int
    y: int

p = Point(1, 2)
assert p == Point(1, 2)           # equality is generated
assert p in {Point(1, 2)}         # hashable because frozen=True
```

### 9.4 Objects in a heap: the tie-breaking trap

When you push tuples into a heap, Python compares **item by item**. If the first items are equal, it compares the second items. If those are objects with no ordering, you get a `TypeError`.

```python
import heapq
from itertools import count

class Job:
    pass

h = []
heapq.heappush(h, (1, Job()))
try:
    heapq.heappush(h, (1, Job()))       # ties on 1, so Python tries to compare Jobs
except TypeError:
    pass
else:
    raise AssertionError("expected a TypeError")

# Fix: add a unique tie-breaker counter as the second item.
h = []
tie = count()
heapq.heappush(h, (1, next(tie), Job()))
heapq.heappush(h, (1, next(tie), Job()))
assert len(h) == 2
```

### 9.5 Custom ordering: `__lt__`

Heaps and `sorted` use `<`. You can define it on your own class:

```python
import heapq

class Task:
    def __init__(self, priority, name):
        self.priority = priority
        self.name = name

    def __lt__(self, other):
        return self.priority < other.priority

h = []
for t in [Task(3, "c"), Task(1, "a"), Task(2, "b")]:
    heapq.heappush(h, t)
assert heapq.heappop(h).name == "a"
```

### 9.6 Reading input (for contests and some interviews)

On LeetCode you never read input. On other platforms you do. Typical patterns (shown as a fragment, not a test):

```python
import sys

# One integer per line:
n = int(input())

# A line of integers: "3 1 4 1 5"
nums = list(map(int, input().split()))

# Fast input for large data:
data = sys.stdin.read().split()       # all tokens, as strings
n = int(data[0])
nums = list(map(int, data[1:1 + n]))

# Output:
print(*nums)                          # space-separated
print("\n".join(map(str, nums)))      # one per line
```

`sys.stdin` is much faster than `input()` when you read 10^5 or more lines.

### 9.7 Testing your solutions

**1. Assertions.** You have seen these. Always include edge cases:

| Category | Examples |
|---|---|
| Empty or minimal | `[]`, `""`, one element |
| Duplicates | `[2, 2, 2]` |
| Sorted / reverse sorted | `[1, 2, 3]`, `[3, 2, 1]` |
| Negatives and zeros | `[-1, 0, 1]` |
| Extremes | the largest allowed `n`, the largest values |
| Special structure | all same, alternating, a single path, a single cycle |

**2. Stress testing.** Write a slow, obviously correct (**brute force**) version and compare it with your fast version on thousands of random small inputs. This catches bugs that hand-picked examples miss.

```python
import random


def max_subarray_fast(nums):
    best = cur = nums[0]
    for x in nums[1:]:
        cur = max(x, cur + x)
        best = max(best, cur)
    return best


def max_subarray_brute(nums):
    best = nums[0]
    for i in range(len(nums)):
        total = 0
        for j in range(i, len(nums)):
            total += nums[j]
            best = max(best, total)
    return best


random.seed(1)
for _ in range(500):
    nums = [random.randint(-5, 5) for _ in range(random.randint(1, 8))]
    assert max_subarray_fast(nums) == max_subarray_brute(nums), nums
```

If the assertion fails, Python prints the failing `nums`. That is a ready-made small counterexample to debug.

**3. Timing.** Measure instead of guessing:

```python
import time

def time_it(fn, *args):
    start = time.perf_counter()
    fn(*args)
    return time.perf_counter() - start

big = list(range(20000))
as_list = big
as_set = set(big)
targets = list(range(20000, 22000))

t_list = time_it(lambda: [t in as_list for t in targets])
t_set = time_it(lambda: [t in as_set for t in targets])
assert t_set < t_list          # the set is dramatically faster (O(1) vs O(n) per check)
```

### 9.8 Debugging

- **Print the state**, not just a message: `print("i=", i, "left=", left, "right=", right)`.
- **Trace recursion** by printing with indentation to show depth:

```python
def trace(n, depth=0):
    pad = "  " * depth
    if n <= 1:
        return 1
    return trace(n - 1, depth + 1) + trace(n - 2, depth + 1)

assert trace(5) == 8
```

- Use `breakpoint()` to open the debugger at a line. Then use `n` (next), `s` (step into), `p expr` (print), and `c` (continue).
- **Shrink the failing input.** Find the smallest input that still fails. The bug is usually obvious by then.
- **Check your assumptions** with an `assert` inside your code, like `assert left <= right`.

### Exercises for Chapter 9

1. Why does `heapq.heappush(h, (2, node))` sometimes crash with a `TypeError` for tree nodes?
2. Write a stress test for a function `two_sum_fast(nums, target)` against a brute-force pair search.
3. Build the linked list `1 -> 2 -> 3` without `build_list`.

*Answers.* (1) When two priorities are equal, Python compares the second elements (nodes), which have no `<`. Add a counter, or compare using an ID. (2) Generate small random arrays and targets. Brute force checks every pair `i < j`. Compare whether each finds *a* valid pair (both `None`, or both valid pairs). Do not compare indices if several answers are allowed. (3) `head = ListNode(1, ListNode(2, ListNode(3)))`.

---

# Part 2: Measuring and thinking

You now have the Python. This part gives you the two skills that sit above any single algorithm: **measuring** how fast a solution is, and **a process** for attacking a problem you have never seen.

---

## Chapter 10: Big-O, how to measure an algorithm

### 10.1 The problem with stopwatches

You could time a program in seconds. But seconds depend on your computer, your Python version, and what else is running. And the question that matters is not "how fast is it on this input?" but "**what happens when the input gets 10 or 1000 times bigger?**"

**Big-O notation** answers that. It describes how the number of steps **grows** as the input size `n` grows. It ignores machine speed and small details, and it keeps the part that dominates for large `n`.

### 10.2 Counting steps

Let's count steps instead of seconds. This is deterministic, so we can use `assert`.

```python
def steps_linear(n):
    steps = 0
    for i in range(n):          # runs n times
        steps += 1
    return steps

def steps_quadratic(n):
    steps = 0
    for i in range(n):          # n times
        for j in range(n):      # n times for each i
            steps += 1
    return steps

def steps_log(n):
    steps = 0
    while n > 1:                # halves each time
        n //= 2
        steps += 1
    return steps

assert steps_linear(200) == 2 * steps_linear(100)            # double input -> double work
assert steps_quadratic(200) == 4 * steps_quadratic(100)      # double input -> FOUR times the work
assert steps_log(1024) == 10
assert steps_log(2048) == 11                                 # double input -> just ONE more step
```

This is the whole idea:

- **Linear** `O(n)`: doubling the input doubles the work.
- **Quadratic** `O(n²)`: doubling the input quadruples the work.
- **Logarithmic** `O(log n)`: doubling the input adds a *constant* amount of work.

### 10.3 The formal rules (in plain words)

1. **Drop constants.** `3n` and `n/2` are both `O(n)`. Constants matter in practice, but not for growth.
2. **Drop smaller terms.** `n² + 5n + 100` is `O(n²)`. When `n` is large, `n²` swamps the rest.
3. **Sequential steps add.** A loop of `n` followed by a loop of `n` is `O(n + n) = O(n)`.
4. **Nested steps multiply.** A loop of `n` containing a loop of `n` is `O(n × n) = O(n²)`.
5. **Different inputs, different letters.** If you loop over list `a` (size `a`) and, inside, over list `b` (size `b`), the cost is `O(a × b)`, not `O(n²)`.
6. **Report the worst case** unless the question says otherwise.

### 10.4 The common growth classes

| Class | Name | Intuition | Example |
|---|---|---|---|
| `O(1)` | constant | the work does not depend on `n` | `a[i]`, dictionary lookup, push/pop on a stack |
| `O(log n)` | logarithmic | you throw away half (or a fixed fraction) each step | binary search, balanced tree lookup, heap push/pop |
| `O(n)` | linear | touch each item a fixed number of times | scan a list, one pass |
| `O(n log n)` | linearithmic | split in halves, and do linear work at each level | merge sort, sorting, heap-based "top K" |
| `O(n²)` | quadratic | every pair | nested loops, brute-force pair search |
| `O(n³)` | cubic | every triple | naive 3-sum, Floyd–Warshall |
| `O(2ⁿ)` | exponential | every subset | brute-force subsets, naive recursive Fibonacci |
| `O(n!)` | factorial | every ordering | brute-force permutations |

How big do these get? Here are approximate step counts:

| `n` | `log₂ n` | `n log₂ n` | `n²` | `2ⁿ` |
|---|---|---|---|---|
| 10 | 3 | 33 | 100 | 1,024 |
| 100 | 7 | 664 | 10,000 | about 10³⁰ |
| 1,000 | 10 | 9,966 | 1,000,000 | astronomically large |
| 100,000 | 17 | 1,700,000 | 10,000,000,000 | impossible |

An `O(n²)` solution at `n = 100,000` needs about ten **billion** steps. That will not finish. An `O(n log n)` solution needs under two million.

### 10.5 Worked examples: read the code, name the cost

**Example A: a single loop with constant work inside**

```python
def total(nums):
    s = 0
    for x in nums:        # n iterations
        s += x            # O(1)
    return s              # total: O(n)

assert total([1, 2, 3]) == 6
```

**Example B: all pairs**

```python
def has_pair_with_sum(nums, target):
    for i in range(len(nums)):
        for j in range(i + 1, len(nums)):      # (n-1) + (n-2) + ... + 1 = n(n-1)/2 pairs
            if nums[i] + nums[j] == target:
                return True
    return False

assert has_pair_with_sum([1, 4, 6], 10) is True
assert has_pair_with_sum([1, 4, 6], 3) is False
```

The inner loop gets shorter, but `n(n-1)/2` is still `O(n²)`.

**Example C: same task, better data structure**

```python
def has_pair_with_sum_fast(nums, target):
    seen = set()
    for x in nums:                 # n iterations
        if target - x in seen:     # O(1) average
            return True
        seen.add(x)                # O(1) average
    return False                   # total: O(n) time, O(n) extra space

assert has_pair_with_sum_fast([1, 4, 6], 10) is True
assert has_pair_with_sum_fast([1, 4, 6], 3) is False
```

We went from `O(n²)` time and `O(1)` extra space to `O(n)` time and `O(n)` extra space. This is a **time-space trade-off**, and it is the heart of most optimizations.

**Example D: the hidden loop**

```python
def common_count_slow(a, b):
    count = 0
    for x in a:               # n iterations
        if x in b:            # b is a LIST: this scans b, O(m)
            count += 1
    return count              # O(n * m)

def common_count_fast(a, b):
    b_set = set(b)            # O(m)
    count = 0
    for x in a:               # n iterations
        if x in b_set:        # O(1)
            count += 1
    return count              # O(n + m)

assert common_count_slow([1, 2, 3], [2, 3, 4]) == 2
assert common_count_fast([1, 2, 3], [2, 3, 4]) == 2
```

The word `in` hid a loop. **Always ask what a built-in operation costs.** (The tables in Chapters 5 to 7 are your reference.)

**Example E: a loop that halves**

```python
def count_digits_binary(n):
    steps = 0
    while n > 0:
        n //= 2            # n is halved each time
        steps += 1
    return steps           # O(log n)

assert count_digits_binary(8) == 4      # 1000 in binary has 4 digits
```

**Example F: nested loops that are secretly linear**

This is the most important trap in the other direction. Two nested loops are not always `O(n²)`.

```python
def count_window_moves(nums):
    """nums is sorted. For each left, push 'right' as far as nums[right] <= nums[left] + 2."""
    moves = 0
    right = 0
    for left in range(len(nums)):                 # runs n times
        while right < len(nums) and nums[right] <= nums[left] + 2:
            right += 1                            # 'right' never goes backward
            moves += 1
    return moves

nums = [1, 2, 3, 10, 11]
assert count_window_moves(nums) <= len(nums)      # total moves of 'right' <= n
```

`right` only moves forward and never exceeds `n`, so the *total* number of moves over the whole run is at most `n`. The inner `while` loop does not restart from scratch. The whole thing is **O(n)**. This reasoning, "count the total movement instead of multiplying loops," is the key to the two-pointer and sliding-window techniques in Book 2.

### 10.6 Constraints tell you the target

Most problems state the maximum input size. You can read it as a hint about the intended solution. Python can do roughly **10 million simple operations per second**, so aim for at most a few tens of millions of steps in total.

| Largest `n` | Target complexity | What to think of |
|---|---|---|
| up to 10 | `O(n!)` or `O(2ⁿ · n)` | brute force, permutations, backtracking |
| up to 20 to 25 | `O(2ⁿ)` | subsets, bitmasks, backtracking |
| up to 100 | `O(n³)` or `O(n⁴)` | triple loops, Floyd–Warshall, interval DP |
| up to 500 | `O(n³)` | 3 nested loops, some DP |
| up to 5,000 | `O(n²)` | pair loops, 2D DP |
| up to 100,000 | `O(n log n)` or `O(n)` | sorting, heaps, binary search, hash maps, two pointers, sliding window |
| up to 1,000,000 | `O(n)` | a single pass, prefix sums |
| up to 10⁹ or more | `O(log n)` or `O(1)` | binary search, math, bit tricks |

If a problem says `n ≤ 10⁵` and your idea is `O(n²)`, you need a better idea before you write any code.

### 10.7 Best, average, and worst case

The same algorithm can behave differently on different inputs.

- **Linear search** for a value in an unsorted list: best case `O(1)` (it is first), worst case `O(n)` (it is last or missing).
- **Quicksort**: average `O(n log n)`, worst case `O(n²)` (bad pivots).
- **Hash table lookup**: average `O(1)`, worst case `O(n)` (everything collides).

Unless told otherwise, quote the **worst case**, and mention the average case when it is different and important.

### 10.8 Big-O, Big-Omega, Big-Theta (just the idea)

- `O(f)` is an **upper bound**: "no worse than f."
- `Ω(f)` is a **lower bound**: "at least f."
- `Θ(f)` is a **tight bound**: "exactly the growth of f" (both upper and lower).

In everyday interviews, people say "O" when they mean the tight bound. That is fine. Being able to say "this is tight" is a plus.

### 10.9 Python reality check

- The theory ignores constants, but Python has big ones. A tight loop of `10⁷` iterations can take a second or more.
- **Built-in functions run in C** and are much faster than a Python loop that does the same job. `sum(nums)` beats a hand-written loop. `sorted`, `max`, `min`, `Counter`, and `"".join` are fast.
- List comprehensions are usually faster than the equivalent `for` loop with `append`.
- Recursion is slower than loops (each call has overhead).
- Judge your solution mostly by its **big-O**, then use the tips above to keep the constants small.

---

## Chapter 11: Amortized cost, recursion cost, and space

### 11.1 Amortized analysis

Sometimes one operation is occasionally expensive but usually cheap. **Amortized** cost is the *average per operation over a long sequence*, in the worst case.

**The classic example: `list.append`.** A list lives in a block of memory with some spare capacity. Most appends just fill a spare slot (O(1)). When the block is full, Python allocates a bigger block and copies every item (O(n)). Because the new block is larger by a **multiplicative factor**, such expensive copies become rarer and rarer.

Let's simulate a list that doubles its capacity when full:

```python
def total_copy_cost(n):
    capacity, size, cost = 1, 0, 0
    for _ in range(n):
        if size == capacity:
            cost += size          # copy all current items to a bigger block
            capacity *= 2
        size += 1
    return cost

n = 1000
assert total_copy_cost(n) < 2 * n    # copies add up to under 2n in total
```

Total copying is `1 + 2 + 4 + ... + 512 = 1023`, less than `2n`. So `n` appends cost about `n + 2n = 3n` steps, which is `O(n)` in total, or **O(1) amortized per append**. (CPython grows lists by a smaller factor than 2, around 1.125 plus a constant, but the conclusion is the same.)

**The counting argument.** Another typical amortized proof: *"each element is pushed once and popped at most once, so all pushes and pops together are O(n), even if one step pops many items."* You will use this for monotonic stacks (Book 3), sliding windows, and BFS.

### 11.2 Cost of recursion: the tree method

For a recursive function, draw the **call tree** and count:

> total cost = (number of calls) × (work per call, not counting the recursive calls)

**Naive Fibonacci** branches twice each time, so the number of calls grows exponentially:

```python
def fib_calls(n):
    calls = 0

    def fib(k):
        nonlocal calls
        calls += 1
        return k if k < 2 else fib(k - 1) + fib(k - 2)

    fib(n)
    return calls

assert fib_calls(10) == 177
assert fib_calls(20) == 21891
```

(The count grows by about 1.6× each time `n` increases by 1, which is `O(φⁿ)`, loosely `O(2ⁿ)`.)

**Memoization** (remembering results) means each `k` is computed once:

```python
def fib_memo_calls(n):
    executions = 0
    memo = {}

    def fib(k):
        nonlocal executions
        if k in memo:
            return memo[k]
        executions += 1
        memo[k] = k if k < 2 else fib(k - 1) + fib(k - 2)
        return memo[k]

    fib(n)
    return executions

assert fib_memo_calls(10) == 11       # one execution for each of 0..10
assert fib_memo_calls(500) == 501     # linear, not exponential
```

Going from `O(2ⁿ)` to `O(n)` by caching results is the essence of **dynamic programming** (Book 6).

### 11.3 Recurrences and the common results

A **recurrence** describes the cost of a recursive algorithm in terms of smaller inputs. You do not need to solve them from scratch. Memorize these:

| Recurrence | Example | Result |
|---|---|---|
| `T(n) = T(n/2) + O(1)` | binary search | `O(log n)` |
| `T(n) = T(n-1) + O(1)` | simple recursion down a list | `O(n)` |
| `T(n) = T(n-1) + O(n)` | selection-style (nested) | `O(n²)` |
| `T(n) = 2T(n/2) + O(1)` | tree traversal (each node once) | `O(n)` |
| `T(n) = 2T(n/2) + O(n)` | merge sort, quicksort (average) | `O(n log n)` |
| `T(n) = T(n-1) + T(n-2)` | naive Fibonacci | `O(2ⁿ)` (more precisely `O(φⁿ)`) |
| `T(n) = 2T(n-1)` | subsets: include/exclude each item | `O(2ⁿ)` |
| `T(n) = n·T(n-1)` | permutations | `O(n!)` |

**The Master Theorem (the intuition).** For `T(n) = a·T(n/b) + O(nᵈ)`:

- Compare **`a`** (branches) with **`bᵈ`** (how fast the work per level shrinks).
- If `a < bᵈ`: the top level dominates, so `O(nᵈ)`.
- If `a = bᵈ`: every level costs the same, so `O(nᵈ log n)` (merge sort: `a=2, b=2, d=1`).
- If `a > bᵈ`: the bottom level dominates, so `O(n^(log_b a))`.

### 11.4 Space complexity

**Space complexity** is the extra memory your algorithm needs, as a function of `n`. We usually count **auxiliary** space (beyond the input).

What counts:
- New lists, sets, dicts, strings you create.
- The **call stack** of recursion: depth × memory per call.

| Situation | Space |
|---|---|
| A few variables | `O(1)` |
| A hash set holding up to `n` items | `O(n)` |
| Recursion `n` levels deep (linked list, skewed tree) | `O(n)` |
| Recursion on a balanced tree (depth `log n`) | `O(log n)` |
| 2D table `n × m` | `O(n·m)` |
| Output you must build (e.g., all subsets) | counted separately, or "excluding output" |

```python
def reverse_in_place(a):
    left, right = 0, len(a) - 1
    while left < right:
        a[left], a[right] = a[right], a[left]
        left += 1
        right -= 1
    return a                       # O(n) time, O(1) extra space

assert reverse_in_place([1, 2, 3, 4]) == [4, 3, 2, 1]

def reverse_copy(a):
    return a[::-1]                 # O(n) time, O(n) extra space

assert reverse_copy([1, 2, 3, 4]) == [4, 3, 2, 1]
```

Both are `O(n)` time. They differ in space. Interviewers often ask, "Can you do it in O(1) extra space?" That means "in place."

### 11.5 Time-space trade-offs: the thinking pattern

Most improvements follow one of these moves:

| Move | Typical gain |
|---|---|
| Remember what you saw (hash map/set) | `O(n²)` → `O(n)` |
| Sort first, then use order | `O(n²)` → `O(n log n)` |
| Precompute (prefix sums, lookup tables) | repeated `O(n)` queries → `O(1)` each |
| Cache repeated subproblems (memoization) | exponential → polynomial |
| Maintain two pointers / a window | `O(n²)` → `O(n)` |
| Binary search on sorted data or on the answer | `O(n)` → `O(log n)` |
| Use the right structure (heap, deque, trie) | cheaper "get min", "pop front", "prefix search" |

You will meet each of these in the coming books. Keep the table in your pattern notebook.

### Exercises for Chapters 10 and 11

State the time and space complexity of each:

1. ```python
   for i in range(n):
       for j in range(100):
           pass
   ```
2. ```python
   i = 1
   while i < n:
       i *= 2
   ```
3. `sorted(a)` followed by a single scan of `a`.
4. Checking whether a list of `n` strings has duplicates using `len(set(a)) != len(a)`. Assume the strings are short.
5. A recursive function with `T(n) = 2T(n-1) + O(1)`.

*Answers.* (1) Time `O(n)` (the inner loop is a constant 100), space `O(1)`. (2) Time `O(log n)` (doubling is the mirror of halving), space `O(1)`. (3) Time `O(n log n)` (sorting dominates), space `O(n)` for the sorted copy (or `O(1)` extra if sorted in place with `a.sort()`, ignoring the sort's internal memory). (4) Time `O(n)` on average (building the set), space `O(n)`. (5) Time `O(2ⁿ)`, space `O(n)` for the recursion depth.

---

## Chapter 12: The problem-solving process

Great problem solvers are not just faster. They **follow a process**, and the process works even when they do not see the answer immediately. Use these seven steps every time.

### 12.1 The seven steps

1. **Read and restate.** Say the problem in your own words. What is the input? What is the output? What are the constraints?
2. **Make examples and edge cases.** Work 2 or 3 small examples **by hand**, then list edge cases.
3. **Write the brute force.** Describe (or code) the simplest correct solution, even if slow. State its complexity. This is your safety net and your baseline.
4. **Find the bottleneck and the pattern.** What work is repeated? What information do you keep recomputing? Match it to a pattern.
5. **Plan the improved solution.** Choose the data structure. State the **invariant** (what is always true in your loop). Walk through an example.
6. **Code it.** Write clean code with clear names. Do not rush.
7. **Test and analyze.** Run your examples and edge cases. State the time and space complexity. Look for improvements.

### 12.2 A complete example, step by step

**Problem:** *Best Time to Buy and Sell Stock* ([LeetCode](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/)). You get a list of daily prices. Choose one day to buy and a **later** day to sell. Return the maximum profit, or `0` if no profit is possible.

**Step 1: Restate.** Find the largest `prices[j] - prices[i]` with `i < j`. If every such difference is negative, return 0.

**Step 2: Examples.**
- `[7, 1, 5, 3, 6, 4]` → buy at 1, sell at 6 → profit `5`.
- `[7, 6, 4, 3, 1]` → prices only fall → `0`.
- Edge cases: one price `[5]` → `0`. All equal `[3, 3, 3]` → `0`. Two prices `[1, 2]` → `1`.

**Step 3: Brute force.** Try every pair.

```python
def max_profit_brute(prices):
    best = 0
    for i in range(len(prices)):
        for j in range(i + 1, len(prices)):
            best = max(best, prices[j] - prices[i])
    return best                               # O(n²) time, O(1) space

assert max_profit_brute([7, 1, 5, 3, 6, 4]) == 5
assert max_profit_brute([7, 6, 4, 3, 1]) == 0
```

**Step 4: Bottleneck.** For each selling day `j`, we are searching all earlier days `i` to find the **cheapest** one. That inner search repeats work. The question we really ask for each day is: *"What is the lowest price before today?"* We can **remember** that as we go.

**Step 5: Plan.** Walk through the days once. Keep `lowest`, the minimum price seen so far. For each day, the best profit if we sell today is `price - lowest`. Update the answer, then update `lowest`.

*Invariant:* after processing day `j`, `lowest` equals `min(prices[0..j])` and `best` equals the best profit using days `0..j`.

**Step 6: Code.**

```python
def max_profit(prices):
    lowest = float("inf")
    best = 0
    for price in prices:
        best = max(best, price - lowest)      # sell today, buy at the lowest so far
        lowest = min(lowest, price)           # update after, so we never sell before buying
    return best                               # O(n) time, O(1) space

assert max_profit([7, 1, 5, 3, 6, 4]) == 5
assert max_profit([7, 6, 4, 3, 1]) == 0
assert max_profit([5]) == 0
assert max_profit([3, 3, 3]) == 0
assert max_profit([1, 2]) == 1
```

**Step 7: Test and analyze.** Compare it with the brute force on random inputs (a stress test, as in Chapter 9):

```python
import random

def max_profit_brute(prices):
    best = 0
    for i in range(len(prices)):
        for j in range(i + 1, len(prices)):
            best = max(best, prices[j] - prices[i])
    return best

def max_profit(prices):
    lowest = float("inf")
    best = 0
    for price in prices:
        best = max(best, price - lowest)
        lowest = min(lowest, price)
    return best

random.seed(7)
for _ in range(1000):
    prices = [random.randint(0, 10) for _ in range(random.randint(1, 8))]
    assert max_profit(prices) == max_profit_brute(prices), prices
```

Complexity: time `O(n)`, one pass. Space `O(1)`.

**What just happened.** We did not "see" the answer. We wrote the brute force, asked *"what do I recompute?"*, and replaced the repeated search with a remembered value. This is the pattern: **brute force → find repeated work → remember it.**

### 12.3 Questions that reveal the pattern

When you are stuck at step 4, ask yourself these questions. Each points toward a family of techniques:

| Question | If yes, think of… |
|---|---|
| Do I repeatedly look for a value I have seen before? | hash map / set |
| Is the data sorted, or would sorting help? | sort, two pointers, binary search |
| Am I working with a contiguous piece (subarray/substring)? | sliding window, prefix sums |
| Do I need the smallest/largest/next-in-order again and again? | heap, monotonic stack, sorted structure |
| Does the problem have "most recent first" or "undo" behavior? | stack |
| Does it process things "in order of arrival" or "level by level"? | queue / BFS |
| Is the input a tree or a hierarchy? | recursion / DFS, BFS |
| Are there connections or dependencies between items? | graph (BFS, DFS, topological sort, union-find) |
| Do I need all combinations, orderings, or placements? | backtracking |
| Do I count/optimize over choices with overlapping subproblems? | dynamic programming |
| Is there a safe "best local choice"? | greedy |
| Is the answer a number I can guess and verify? | binary search on the answer |
| Does it involve bits, parity, or powers of two? | bit manipulation |

### 12.4 Edge case checklist

Run through this list for **every** problem:

- Empty input, or a single element.
- All elements equal. Duplicates in general.
- Already sorted. Reverse sorted.
- Negative numbers, zero.
- Very large values, the maximum `n`.
- A target that is the first, the last, or not present.
- For strings: empty string, one character, all the same character, mixed case, spaces and punctuation.
- For linked lists and trees: `None`, a single node, a long chain (deep recursion), a perfectly balanced shape.
- For grids: 1×1, 1×n, n×1, completely blocked, completely open.
- For graphs: disconnected parts, self-loops, cycles, duplicate edges.

### 12.5 Invariants: the professional's tool

An **invariant** is a statement that is true **every time** a loop starts an iteration. If you can state it, you can prove your algorithm is correct. Writing it down also exposes off-by-one errors.

| Algorithm | Invariant |
|---|---|
| Running minimum | `lowest` is the minimum of everything processed so far |
| Binary search | the answer, if it exists, lies in `[lo, hi]` |
| Two pointers on a sorted array | no valid pair uses an index outside `[left, right]` |
| Sliding window (no repeats) | the window `[left, right]` has no duplicate characters |
| Dijkstra | every node popped from the heap has its final shortest distance |

Whenever you write a loop, ask: *"What is true at the top of each iteration? What do I do to keep it true?"*

### 12.6 More problem-solving techniques

- **Solve a smaller version.** Can you solve it for `n = 1`, `n = 2`, `n = 3`? Look for the step from `n` to `n + 1`.
- **Draw it.** Draw arrays as boxes with indices, trees as nodes, windows as brackets. Move your pencil like the algorithm moves.
- **Work backward** from the answer. What must be true just before the final step?
- **Reduce to a known problem.** "This is Two Sum, but on a sorted array." "This is BFS on a grid."
- **Look at the output size.** If you must output all combinations, no algorithm can beat the output size.
- **Change the data first.** Sorting, hashing, or building an index can turn a hard problem into an easy one.
- **Name the state.** For recursion and DP: what is the smallest set of facts you need to describe "where we are"?
- **Don't fall in love with your first idea.** If the complexity is wrong, change the idea, not the code.

---

## Chapter 13: Interview communication

Solving the problem silently is not enough. The interviewer is evaluating how you think and how you work with others. A reasonable solution explained clearly beats a perfect solution delivered in silence.

### 13.1 The script

1. **Clarify** (2 to 4 min). Ask about input size, value ranges, duplicates, sortedness, and what to return when there is no answer. *"Can the array be empty? Are the numbers all positive? Is the input already sorted?"*
2. **Examples** (2 min). Repeat the examples and add one of your own, including an edge case.
3. **Brute force** (2 min). *"A simple approach is to try every pair, which is O(n²). Let me look for something better."*
4. **Optimize** (5 to 8 min). Talk through the bottleneck and the pattern. Mention data structures and why. *"The inner search repeats work. If I store seen values in a hash set, each check is O(1)."*
5. **Agree on the plan** (1 min). *"Does this approach sound good before I code it?"*
6. **Code** (15 to 20 min). Narrate as you write. Use clear names. Keep it modular.
7. **Test** (5 min). Walk through your example **line by line** and then an edge case. Fix bugs calmly.
8. **Analyze** (2 min). State time and space complexity and why. Mention trade-offs and possible improvements.

### 13.2 A time budget for a 45-minute interview

| Phase | Minutes |
|---|---|
| Clarify and examples | 5 |
| Approach and agreement | 10 |
| Code | 20 |
| Test and fix | 7 |
| Complexity and follow-ups | 3 |

### 13.3 When you are stuck

1. Say so calmly: *"I'm thinking about the bottleneck. Let me try a small example."*
2. Go back to the brute force, and look for the repeated work.
3. Try an example by hand and notice what **you** do.
4. Ask a clarifying question (new information can unlock the path).
5. If you need a hint, ask for one, and use it well. Taking a hint gracefully is a positive signal. Ignoring it is not.

### 13.4 Habits that read as "pro"

- State assumptions out loud.
- Name variables for meaning (`left`, `right`, `seen`, `best`), not `a`, `b`, `x1`.
- Write the helper function signature first, then fill it in.
- Check boundaries (`0`, `n - 1`, empty) as you code, not at the end.
- Test with a small example by hand before saying "done."
- Mention what you would do with more time ("I'd add tests for…", "If memory mattered, I'd…").

### 13.5 Red flags to avoid

- Jumping into code without a plan.
- Silent thinking for minutes at a time.
- Arguing with the interviewer's hint.
- Declaring "done" without testing.
- Giving the complexity without explaining where it comes from.
- Copying a memorized solution without understanding it (follow-up questions expose this immediately).

---

## Chapter 14: Exercises, interview questions, and cheat sheet

### 14.1 Mixed exercises

Try each without looking back at the chapter. Write the code and tests.

1. **Count distinct.** Return the number of distinct values in a list. Give two approaches and their costs.
2. **First unique character.** Return the index of the first character that appears once in a string, or `-1`. Use `Counter`. What is the complexity?
3. **Safe average.** Write `average(nums)` that returns `None` for an empty list. Why is `None` better than `0`?
4. **Rotate.** Rotate a list right by `k` using slicing. Handle `k` larger than the length.
5. **Chunker.** Split a list into chunks of size `k`: `[1,2,3,4,5], 2 → [[1,2],[3,4],[5]]`.
6. **Flatten.** Flatten one level of a list of lists.
7. **Top two.** Return the two largest values in one pass, without sorting.
8. **Count steps.** Add a counter to a function and check that doubling the input quadruples the steps (to confirm `O(n²)`).
9. **Stress test.** Write a stress test for `max_profit` using a brute force. (Done above. Rewrite it from memory.)
10. **Explain.** In your own words, explain why `x in my_list` inside a loop is a red flag.

*Reference solutions:*

```python
from collections import Counter


def count_distinct(nums):
    return len(set(nums))                       # O(n) time, O(n) space
    # alternative: sort, then count changes: O(n log n) time, O(1) extra space if in place


def first_unique_char(s):
    counts = Counter(s)                         # O(n)
    for i, ch in enumerate(s):                  # O(n)
        if counts[ch] == 1:
            return i
    return -1                                   # total O(n) time, O(k) space for k distinct chars


def average(nums):
    return sum(nums) / len(nums) if nums else None


def rotate_right(a, k):
    if not a:
        return a[:]
    k %= len(a)
    return a[-k:] + a[:-k] if k else a[:]


def chunks(a, k):
    return [a[i:i + k] for i in range(0, len(a), k)]


def flatten(list_of_lists):
    return [x for sub in list_of_lists for x in sub]


def top_two(nums):
    first = second = float("-inf")
    for x in nums:
        if x > first:
            first, second = x, first
        elif x > second:
            second = x
    return first, second


assert count_distinct([1, 1, 2, 3, 3]) == 3
assert first_unique_char("leetcode") == 0
assert first_unique_char("aabb") == -1
assert average([]) is None and average([2, 4]) == 3
assert rotate_right([1, 2, 3], 4) == [3, 1, 2]
assert chunks([1, 2, 3, 4, 5], 2) == [[1, 2], [3, 4], [5]]
assert flatten([[1], [2, 3], []]) == [1, 2, 3]
assert top_two([5, 1, 9, 7]) == (9, 7)
assert top_two([4, 4, 1]) == (4, 4)
```

For #3: `None` means "there is no answer." `0` would be indistinguishable from a real average of zero.

### 14.2 Interview questions on Python and complexity

**1. What is the difference between a list and a tuple?**
A list is mutable. A tuple is immutable and hashable if its items are, so it can be a dictionary key or a set member. Tuples are also used to group fixed values.

**2. Why is `list.pop(0)` slow, and what do you use instead?**
It shifts every remaining element, so it costs O(n). Use `collections.deque.popleft()`, which is O(1).

**3. How does a dictionary achieve O(1) lookup?**
It hashes the key to an integer, uses that to choose a slot in an internal array, and handles collisions by probing. The table is resized as it fills, keeping the average cost per operation constant.

**4. Why can't a list be a dictionary key?**
It is mutable, so its hash could change after insertion, and the dictionary could never find the entry again. Convert to a tuple.

**5. What is the time complexity of `x in some_list` vs. `x in some_set`?**
`O(n)` for a list (linear scan). `O(1)` on average for a set.

**6. What is amortized O(1)?**
The average cost per operation over a long sequence, even though a few operations are expensive. Appending to a list is the standard example.

**7. What is the difference between `sort()` and `sorted()`?**
`sort()` sorts a list in place and returns `None`. `sorted()` returns a new sorted list from any iterable. Both are stable and `O(n log n)`.

**8. What is a stable sort, and why does it matter?**
Equal elements keep their original relative order. This lets you sort by one key and then another (sort by the secondary key first, then the primary).

**9. What is the default recursion limit, and what do you do about deep recursion?**
About 1000. Convert to an iterative solution with an explicit stack, or carefully raise the limit with `sys.setrecursionlimit`. Python does not optimize tail calls.

**10. How would you check if two strings are anagrams, and what is the complexity?**
Compare their character counts (`Counter` or a 26-slot array) in `O(n)` time. Or compare `sorted(a) == sorted(b)` in `O(n log n)`.

**11. What does `[[0] * 3] * 3` do wrong?**
It creates three references to the same row, so a change in one row appears in all. Use `[[0] * 3 for _ in range(3)]`.

**12. What is the difference between `is` and `==`?**
`==` compares values. `is` checks that two names refer to the same object. Use `is` only for `None`.

**13. State the time and space complexity of building a set from a list of n items.**
Time `O(n)` on average, space `O(n)`.

**14. What is the difference between `O(n)` time with `O(n)` space and `O(n log n)` time with `O(1)` space? When would you choose each?**
A hash-based solution is faster but uses extra memory. A sort-based in-place solution uses less memory but is slower. Choose based on memory limits, input size, and whether the data is already sorted or may not be modified.

**15. How do you decide whether a solution is fast enough?**
Look at the constraints. About `10⁷` simple operations is a comfortable budget in Python. Compare your solution's complexity with the max `n` using the table in Section 10.6.

### 14.3 Cheat sheet

**Complexity of the structures you use most**

| Structure / operation | Cost |
|---|---|
| list index, append, pop() | O(1) |
| list pop(0), insert(0), `in`, remove | O(n) |
| dict/set get, set, `in`, delete | O(1) avg |
| deque append/pop at both ends | O(1) |
| heap push / pop | O(log n) |
| heap peek (`h[0]`) | O(1) |
| heapify | O(n) |
| sort | O(n log n) |
| bisect search | O(log n) |
| string slice / concat | O(length) |

**Python one-liners to remember**

```python
# fragment, for memory (see the chapters for explanations)
counts = Counter(items)                        # frequency map
groups = defaultdict(list)                     # grouping
prefix = list(accumulate(nums, initial=0))     # prefix sums
q = deque(); q.append(x); q.popleft()          # queue
heapq.heappush(h, x); heapq.heappop(h)         # min-heap
heapq.heappush(h, -x)                          # max-heap via negation
bisect.bisect_left(a, x)                       # first index with a[i] >= x
sorted(items, key=lambda p: (-p[1], p[0]))     # custom order
a, b = b, a                                    # swap
[[0] * m for _ in range(n)]                    # n x m grid
float("inf"), -float("inf")                    # infinity
(i - 1) % n                                    # wrap around
```

**The seven-step process:** read → examples/edge cases → brute force → bottleneck/pattern → plan with invariant → code → test and analyze.

### 14.4 What to do next

1. Re-read Chapters 2, 6, and 7 in a few days. The costs and the aliasing rules need to become automatic.
2. Start your **pattern notebook** and your **practice log** (Book 2 shows the format).
3. Move on to **Book 2**, where you learn the first and most important problem-solving patterns: hashing, two pointers, sliding window, and prefix sums.

---

*End of Book 1.*

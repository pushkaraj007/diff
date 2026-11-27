# Book 3: Stacks, Queues, Linked Lists, Recursion, Binary Search, Sorting

*Book 3 of 7 in the DSA series. Level 2. Read Books 1 and 2 first. You need the thinking loop, the cost tables, two pointers, and prefix sums.*

---

## How to use this book

This book covers the structures that **control order**: the stack (last in, first out), the queue (first in, first out), the linked list (items joined by pointers), and the call stack that makes recursion work. It also covers **binary search**, which halves a problem on every step, and the sorting algorithms underneath `sorted`.

**By the end you will be able to:**

- Use a stack for nesting, undo, and "most recent first" problems, and a **monotonic stack** to find the next greater or smaller item in `O(n)`.
- Use a queue or a **monotonic deque** for first-in-first-out and sliding-window maximum.
- Manipulate linked lists with a dummy node, reverse them, detect cycles with fast and slow pointers, and merge them.
- Think recursively: base case, smaller problem, trust the call, and read a call stack.
- Write binary search with one reliable template, including on the **answer**, not just on an array.
- Write merge sort and quicksort, and use quickselect.
- Implement the classic "design" problems (`MinStack`, `LRUCache`, ...).

**How every chapter is built** (the same as Book 2). Each teaching chapter (1 to 8) has three parts, read in order:

| Part | What it does | What you do |
|---|---|---|
| **A. Understand the tool** | Builds the idea from nothing on a small example, gives the recipe, proves it is correct, states its cost | Do the warm-ups **before** reading. At each **◆ Cover** marker, cover the next paragraph and predict it |
| **B. Use the tool** | When to use it, when **not** to (with a breaking input), the key design skill, the families, reductions | For each new problem, answer the chapter's "three questions" in writing |
| **C. Practice** | Problems solved with the thinking written out, variations, mistakes with failing inputs, drills, exercises, interview questions, a basic-to-advanced ladder, a recall quiz | Solve cold; hints after 25 to 30 minutes; redo on the review calendar |

Chapter 9 is the mixed review and Level 2 test; Chapter 10 is recognition training (brute force → optimized for every problem, look-alikes, and a signal drill).

**About the code.** Python 3.12+. Blocks ending in `assert` lines state what must be true. Blocks marked `# fragment` are not meant to run alone. Later blocks in a chapter may use definitions from earlier blocks in the same chapter. The code is checked by hand-tracing, not by running; trust a failing assert over this book and find the cause with a trace table.

**Placement test (10 minutes, no notes).** 4 of 5 means you can skim the chapter bodies and do the pattern cards, the mixed review, and the Level 2 test.

1. Write the loop that checks whether a string of `()[]{}` is balanced.
2. Given daily temperatures, how do you find, for each day, how many days until a warmer one in `O(n)`?
3. Reverse a singly linked list iteratively. What are the three pointers?
4. Write `lower_bound` (first index with value `>= target`) on a sorted list.
5. Why does `list.pop(0)` hurt a BFS, and what replaces it?

*Answers.* (1) Push opening brackets; on a closing bracket, pop and compare with its partner; the string is balanced if the stack ends empty. (2) A monotonic stack of indices with decreasing temperatures; when a warmer day arrives, pop and record the distance. (3) `prev`, `cur`, `nxt`: save `cur.next`, point `cur.next` at `prev`, advance both. (4) `lo, hi = 0, len(a); while lo < hi: mid = (lo + hi) // 2; if a[mid] < t: lo = mid + 1 else: hi = mid; return lo`. (5) `pop(0)` shifts every item (`O(n)`); a `deque` pops from the left in `O(1)`.

---

## Contents

1. Stacks
2. Monotonic stacks
3. Queues, deques, and monotonic deques
4. Linked lists
5. Recursion
6. Binary search
7. Sorting algorithms
8. Design problems
9. Mixed review, the Level 2 test, and the cheat sheet
10. Recognition training (brute force to optimized, look-alikes, signal drill)

---

## Chapter 1: Stacks

**How to read this chapter.** **Part A** discovers the stack by solving bracket matching by hand and noticing one rule: *the thing that finishes next is always the most recent unfinished thing*. **Part B** teaches the decisive skill: **what to push** and **what makes you pop**, across matching, evaluating, saving context, and cancelling. **Part C** is practice. Recursion (Chapter 5) is a stack in disguise; this chapter makes that visible.

---

### Part A: Understand the tool

#### 1.1 What problem does this solve?

Some problems have things that **open** and later **close**: brackets, HTML tags, function calls, folders entered and left, operations that wait for their operands. Others have a newest item that interacts with the item **just before it**: a backspace deletes the last character, two equal neighbors cancel, a left-moving asteroid hits the nearest right-moving one.

In all of them, the item you need next is **the most recent one that is still waiting**. A stack keeps exactly those items, with the most recent on top, and gives you the top in `O(1)`.

In one sentence: *keep the unfinished items in a pile; the next thing to finish is always on top.*

#### 1.2 Try it first

Fifteen minutes, with a pencil.

> **Warm-up A: Valid Parentheses.** Which of these are correctly nested: `"([]{})"`, `"([)]"`, `"(("`, `"{[]}"`? Do it by hand, and write down **how** you decide.
>
> **Warm-up B: Decode String.** `"3[a2[c]]"` means "3 times (a, then 2 times c)". Expand it. What did you have to remember when you reached the inner `[`?

#### 1.3 Building the idea from nothing

##### Step 1: Matching brackets by hand

Take `"([]{})"`. The way most people check it: find a pair that is **directly** next to each other, `[]` or `{}`, cross it out, and repeat.

```text
( [ ] { } )
( ✗ ✗ { } )      cross out []
( ✗ ✗ ✗ ✗ )      cross out {}
✗ ✗ ✗ ✗ ✗ ✗      cross out () : everything matched → valid
```

And `"([)]"`: no adjacent pair matches (`([`, `[)`, `)]` are all mismatched). Nothing can be crossed out, so it is invalid.

##### Step 2: The rule hidden in that method

**◆ Cover this. When you read left to right and meet a closing bracket, which opening bracket must it match?**

The **most recent opening bracket that has not been closed yet**. In `"( [ ] { } )"`, the `]` closes the `[` just before it; the final `)` closes the `(`, because everything opened after it is already closed. If the most recent unclosed opener is of the wrong kind (as in `"([)"`, where `)` meets `[`), the string is invalid.

So as you read, keep the **unclosed openers in order**, and every closer looks only at **the last one**. A pile where you only add or remove at the top, and only ever look at the top, is a **stack**: **last in, first out**.

```text
read:    (      [      ]       {      }       )
stack:  [(]   [( []  [(]     [( {]   [(]     []       → empty at the end: valid
action: push  push   pop [   push    pop {   pop (
```

**One picture.** A stack of plates. You can only put a plate on top and take the top plate.

##### Step 3: A stack in Python

A Python `list` is a perfect stack: `append` pushes on top, `pop()` removes the top, `stack[-1]` reads the top, and an empty list is falsy. All `O(1)`.

```python
stack = []
stack.append("(")
stack.append("[")
assert stack[-1] == "["                         # peek at the top
assert stack.pop() == "["                       # remove the top
assert stack == ["("]
assert not []                                    # an empty stack is falsy
```

**Never use `pop(0)` or `insert(0, x)`** for a stack: those work on the bottom and cost `O(n)`.

##### Step 4: The solution and a trace

```python
def is_valid(s):
    partner = {")": "(", "]": "[", "}": "{"}
    stack = []
    for ch in s:
        if ch in partner:                                    # a closer
            if not stack or stack.pop() != partner[ch]:      # nothing open, or the wrong kind
                return False
        else:
            stack.append(ch)                                 # an opener waits on the stack
    return not stack                                         # everything opened must be closed

assert is_valid("([]{})") is True
assert is_valid("([)]") is False
assert is_valid("((") is False
assert is_valid("{[]}") is True
assert is_valid("") is True
assert is_valid(")") is False
```

| ch | kind | top before | action | stack after |
|---|---|---|---|---|
| `{` | opener | | push | `{` |
| `[` | opener | `{` | push | `{ [` |
| `]` | closer | `[` | pop `[`: matches | `{` |
| `}` | closer | `{` | pop `{`: matches | empty |

For `"(("`: both are pushed; at the end the stack is not empty, so `False`. For `")"`: a closer meets an empty stack, so `False`.

> **The idea in plain words.** Keep the unfinished things in a pile. When something finishes, it must be the top of the pile. At the end, the pile must be empty (or hold exactly what the problem allows).

#### 1.4 The tool: its parts and the recipe

| Part | Question | In Valid Parentheses |
|---|---|---|
| **What to push** | what is "waiting"? | an opening bracket |
| **What triggers a pop** | what "finishes" a waiting item? | a closing bracket |
| **What to check on pop** | does the finisher fit the top? | the brackets are partners |
| **What to do with the result** | combine, record, or discard | discard (it matched) |
| **End check** | what must the stack look like at the end? | empty |

**The recipe:**

1. Decide what a "waiting" item is, and push it when it appears.
2. Decide what finishes it. On that event, check `if stack` (never pop an empty stack), then pop and check/combine.
3. At the end, inspect what is left.

#### 1.5 Why it is correct

**Invariant.** After reading any prefix of the string, the stack holds the openers that are not yet closed, in the order they were opened (bottom = oldest, top = newest).

- A correctly nested string closes brackets in exactly the reverse of the order they opened, so each closer must match the **newest** unclosed opener: the top. If it does not, no matching exists, so returning `False` is right.
- If the whole string is read and the stack is not empty, some opener was never closed.
- If every closer matched its top and the stack ends empty, every bracket has a partner and the pairs are properly nested. ∎

#### 1.6 What it costs

Each character is pushed at most once and popped at most once: **`O(n)` time**. The stack can hold up to `n` items: **`O(n)` space** (for example, `"(((((("`).

---

### Part B: Use the tool

#### 1.7 When to use it: three questions

1. **Do things open and later close, or start and later finish?** (Brackets, tags, calls, folders, "wait for operands".)
2. **Is the thing that finishes next always the most recent unfinished one?** (If the *oldest* finishes first, you want a queue: Chapter 3.)
3. **Does each new item interact with the most recent surviving item?** (Cancel neighbors, collide, backspace, compare with the last kept.)

**Words that point to it:** "valid", "balanced", "nested", "brackets", "parentheses", "undo", "backspace", "most recent", "evaluate", "postfix", "decode", "simplify path", "collision", "remove adjacent", "calculator".

#### 1.8 When NOT to use it (and what to use instead)

| Situation | Why a stack is wrong | Use instead |
|---|---|---|
| The **oldest** item is served first | a stack serves the newest | queue / `deque` (Chapter 3) |
| You need the minimum or maximum of everything inside | a plain stack does not track it | store the running min with each item (Chapter 8), or a heap |
| You need items from the middle | only the top is reachable | a list or dict |
| "Next greater element" for every item | a plain stack works, but only with the **monotonic** rule | monotonic stack (Chapter 2) |

#### 1.9 Choosing what to push and what makes you pop (the key skill)

Ask:

> **"What is waiting for something that has not happened yet? What event finishes it? And what do I need to know when it finishes?"**

| Problem | What waits (push) | What finishes it (pop) | What you do on pop |
|---|---|---|---|
| Valid Parentheses | an opener | a closer | check they are partners |
| Evaluate Reverse Polish Notation | a number | an operator | pop two, push the result |
| Decode String | the text so far and the repeat count | `]` | `previous + current × count` |
| Simplify Path | a folder name | `..` | discard it (go up) |
| Remove Adjacent Duplicates | a character | an equal character | both vanish |
| Asteroid Collision | a right-moving asteroid | a left-moving asteroid | the smaller one explodes |
| Backspace String Compare | a typed character | `#` | delete it |
| Longest Valid Parentheses | the **index** of an unmatched character | a matching `)` | measure the length |
| Basic Calculator | the result and sign outside a `(` | `)` | combine the inner result |

**Worked derivation: Decode String (Warm-up B).**

1. *What waits?* When we meet `[`, the text **before** it and the number **in front of it** have to wait until the matching `]`. Then we can finish them: `before + inside × number`.
2. *What do we push?* That context: `(text_so_far, count)`. Then start fresh inside.
3. *What finishes it?* The matching `]`. Pop the context and combine.
4. *Nesting* works automatically, because the innermost `[` is always on top.

```python
def decode_string(s):
    stack = []
    cur, num = "", 0
    for ch in s:
        if ch.isdigit():
            num = num * 10 + int(ch)                 # numbers can have several digits
        elif ch == "[":
            stack.append((cur, num))                 # save the context
            cur, num = "", 0
        elif ch == "]":
            prev, k = stack.pop()                    # restore it
            cur = prev + cur * k
        else:
            cur += ch
    return cur

assert decode_string("3[a2[c]]") == "accaccacc"
assert decode_string("3[a]2[bc]") == "aaabcbc"
assert decode_string("2[abc]3[cd]ef") == "abcabccdcdcdef"
assert decode_string("10[a]") == "a" * 10
```

| ch | action | cur | num | stack |
|---|---|---|---|---|
| 3 | digit | `""` | 3 | |
| [ | push (`""`, 3) | `""` | 0 | (`""`, 3) |
| a | letter | `a` | 0 | (`""`, 3) |
| 2 | digit | `a` | 2 | (`""`, 3) |
| [ | push (`a`, 2) | `""` | 0 | (`""`, 3), (`a`, 2) |
| c | letter | `c` | 0 | same |
| ] | pop (`a`, 2): `a` + `c` × 2 | `acc` | 0 | (`""`, 3) |
| ] | pop (`""`, 3): `""` + `acc` × 3 | `accaccacc` | 0 | |

**"Save the context on open, restore on close"** is the template for every nested structure: nested lists, expressions with parentheses, nested folders, JSON-like data.

#### 1.10 The families: how to set each one up

| Family | Push | Pop when | Example |
|---|---|---|---|
| **Matching** | openers | a closer arrives; check partners | Valid Parentheses |
| **Evaluating** | operands | an operator arrives; pop the operands | RPN, calculators |
| **Context** | `(state before, extra info)` | the structure closes | Decode String, Basic Calculator |
| **Cancel / collide** | survivors | the new item conflicts with the top | Adjacent duplicates, Asteroids |
| **Undo** | actions or characters | an undo signal | Backspace, browser history |
| **Indices** | positions of unmatched items | a match is found; measure distance | Longest Valid Parentheses |
| **Explicit recursion** | pending work | always: pop, process, push children | iterative DFS (Chapter 5, Book 4) |

```text
Do things OPEN and CLOSE?                       → matching (or context, if you build something)
Do OPERATORS wait for values?                    → evaluating
Does the NEW item conflict with the LAST one?    → cancel / collide
Do I need DISTANCES between matched items?       → push indices
Am I turning RECURSION into a loop?              → explicit stack of pending work
```

#### 1.11 Reductions: recursion as a stack

Every recursive function uses a stack: the **call stack** of pending calls. You can always do it yourself with a list, which avoids Python's recursion limit (about 1,000 levels).

```python
def flatten_recursive(nested):
    out = []
    for x in nested:
        if isinstance(x, list):
            out.extend(flatten_recursive(x))
        else:
            out.append(x)
    return out

def flatten_with_stack(nested):
    out = []
    stack = list(reversed(nested))                   # reversed: so the first item is on top
    while stack:
        x = stack.pop()
        if isinstance(x, list):
            stack.extend(reversed(x))                # its items become pending work
        else:
            out.append(x)
    return out

data = [1, [2, [3, 4]], 5]
assert flatten_recursive(data) == [1, 2, 3, 4, 5]
assert flatten_with_stack(data) == [1, 2, 3, 4, 5]
```

---

### Part C: Practice

#### 1.12 Worked problems, with the thinking written out

##### Problem 1: Evaluate Reverse Polish Notation

**Restate.** In postfix notation, the operator comes **after** its two operands: `["2", "1", "+", "3", "*"]` means `(2 + 1) × 3 = 9`. Division truncates toward zero.

**Think.** Numbers wait for an operator (push). An operator finishes the **two most recent** numbers (pop two, push the result). **Order matters:** the first number popped is the **right** operand.

```python
def eval_rpn(tokens):
    stack = []
    for t in tokens:
        if t in ("+", "-", "*", "/"):
            b = stack.pop()                          # the right operand is on top
            a = stack.pop()
            if t == "+":
                stack.append(a + b)
            elif t == "-":
                stack.append(a - b)
            elif t == "*":
                stack.append(a * b)
            else:
                stack.append(int(a / b))             # truncate toward zero; // would floor (-7 // 2 == -4)
        else:
            stack.append(int(t))
    return stack[0]

assert eval_rpn(["2", "1", "+", "3", "*"]) == 9
assert eval_rpn(["4", "13", "5", "/", "+"]) == 6
assert eval_rpn(["7", "-2", "/"]) == -3
assert eval_rpn(["10", "6", "9", "3", "+", "-11", "*", "/", "*", "17", "+", "5", "+"]) == 22
```

| token | stack after |
|---|---|
| 4 | [4] |
| 13 | [4, 13] |
| 5 | [4, 13, 5] |
| / | 13 / 5 → 2: [4, 2] |
| + | 4 + 2 → 6: [6] |

##### Problem 2: Simplify Path

**Restate.** Turn a Unix path like `"/a/./b/../../c/"` into its simplest form `"/c"`. `.` means "here", `..` means "up one", repeated slashes count as one.

**Think.** Folder names wait on the stack (we are inside them). `..` finishes the most recent folder (we leave it). `.` and empty pieces do nothing.

```python
def simplify_path(path):
    stack = []
    for part in path.split("/"):
        if part == "..":
            if stack:
                stack.pop()                          # going above the root does nothing
        elif part and part != ".":
            stack.append(part)
    return "/" + "/".join(stack)

assert simplify_path("/home//foo/") == "/home/foo"
assert simplify_path("/../") == "/"
assert simplify_path("/a/./b/../../c/") == "/c"
assert simplify_path("/.../a") == "/.../a"           # "..." is an ordinary folder name
```

##### Problem 3: Asteroid Collision

**Restate.** Positive values move right, negative move left; the absolute value is the size. When two meet, the smaller explodes; equal sizes both explode. Which survive?

**Think.**
1. *When can two collide?* Only a right-mover **followed by** a left-mover (`→ ←`). Two left-movers, or `← →`, never meet.
2. *What waits?* Survivors so far, on a stack. A new left-mover fights the **top** right-mover, possibly several in a row.
3. *How does a fight end?* The new one is destroyed (stop), both are destroyed (stop), or the top is destroyed (keep fighting the next top).

```python
def asteroid_collision(asteroids):
    stack = []
    for a in asteroids:
        alive = True
        while alive and a < 0 and stack and stack[-1] > 0:
            if stack[-1] < -a:
                stack.pop()                          # the top is smaller: it explodes, keep fighting
            elif stack[-1] == -a:
                stack.pop()                          # equal: both explode
                alive = False
            else:
                alive = False                        # the new one is smaller: it explodes
        if alive:
            stack.append(a)
    return stack

assert asteroid_collision([5, 10, -5]) == [5, 10]
assert asteroid_collision([8, -8]) == []
assert asteroid_collision([10, 2, -5]) == [10]
assert asteroid_collision([-2, -1, 1, 2]) == [-2, -1, 1, 2]
assert asteroid_collision([1, -2, -2, -2]) == [-2, -2, -2]
```

| a | fights | result | stack |
|---|---|---|---|
| 10 | | push | [10] |
| 2 | | push | [10, 2] |
| −5 | top 2 < 5 | 2 explodes | [10] |
| −5 | top 10 > 5 | −5 explodes | [10] |

##### Problem 4: Longest Valid Parentheses (hard)

**Restate.** Return the length of the longest substring of `(` and `)` that is correctly nested. `")()())"` → `4`.

**Think.**
1. *We need lengths*, so push **indices**, not characters.
2. *What marks the start of a valid stretch?* The position just **before** it: the last unmatched character. Keep that position at the bottom of the stack as a "base". Start with base `−1` (before the string).
3. `(`: push its index (it waits).
4. `)`: pop. If the stack becomes empty, this `)` had no partner: it becomes the new base. Otherwise the valid stretch runs from just after the new top to here: length `i − stack[-1]`.

```python
def longest_valid_parentheses(s):
    stack = [-1]                                     # the base: just before the current valid stretch
    best = 0
    for i, ch in enumerate(s):
        if ch == "(":
            stack.append(i)
        else:
            stack.pop()
            if not stack:
                stack.append(i)                      # unmatched ')': the new base
            else:
                best = max(best, i - stack[-1])
    return best

assert longest_valid_parentheses(")()())") == 4
assert longest_valid_parentheses("(()") == 2
assert longest_valid_parentheses("") == 0
assert longest_valid_parentheses("()(())") == 6
```

| i | ch | action | stack after | length | best |
|---|---|---|---|---|---|
| | | | [−1] | | 0 |
| 0 | ) | pop −1; empty → push 0 | [0] | | 0 |
| 1 | ( | push 1 | [0, 1] | | 0 |
| 2 | ) | pop 1 | [0] | 2 − 0 = 2 | 2 |
| 3 | ( | push 3 | [0, 3] | | 2 |
| 4 | ) | pop 3 | [0] | 4 − 0 = 4 | 4 |
| 5 | ) | pop 0; empty → push 5 | [5] | | 4 |

##### Problem 5: Basic Calculator (`+`, `−`, parentheses)

**Think.** Without parentheses, keep a running `result` and the `sign` of the next number. A `(` opens a new, independent calculation: **save** `(result, sign)` and start fresh. A `)` finishes it: `result = saved_result + saved_sign × inner_result`. This is the "context" family again.

```python
def calculate(s):
    stack = []
    result, num, sign = 0, 0, 1
    for ch in s:
        if ch.isdigit():
            num = num * 10 + int(ch)
        elif ch in "+-":
            result += sign * num
            num = 0
            sign = 1 if ch == "+" else -1
        elif ch == "(":
            stack.append((result, sign))             # save the context outside the parentheses
            result, sign = 0, 1
        elif ch == ")":
            result += sign * num
            num = 0
            prev_result, prev_sign = stack.pop()
            result = prev_result + prev_sign * result
    return result + sign * num

assert calculate("1 + 1") == 2
assert calculate(" 2-1 + 2 ") == 3
assert calculate("(1+(4+5+2)-3)+(6+8)") == 23
assert calculate("-(2+3)") == -5
```

#### 1.13 Variations: what changes in a new problem

| Variation | What changes |
|---|---|
| Only one kind of bracket | a counter is enough (`+1` / `−1`, never below 0) |
| Minimum additions to make valid | count unmatched closers plus what remains on the stack |
| Remove the minimum to make valid | push indices of unmatched characters; delete them |
| Calculator with `*` and `/` | apply `*`/`/` immediately to the top; defer `+`/`−` |
| Browser back / forward | two stacks |
| Nested lists or expressions | save context on open, restore on close |

```python
def min_add_to_make_valid(s):
    open_count = additions = 0
    for ch in s:
        if ch == "(":
            open_count += 1
        elif open_count:
            open_count -= 1
        else:
            additions += 1                           # a ')' with nothing to match: add a '('
    return additions + open_count                    # unclosed '(' need a ')'

assert min_add_to_make_valid("())") == 1
assert min_add_to_make_valid("(((") == 3
assert min_add_to_make_valid("()))((") == 4
```

When there is only **one** kind of bracket, the stack only ever holds `(`, so a **counter** replaces it.

#### 1.14 Mistakes, with inputs that expose them

| Mistake | Failing input | What goes wrong |
|---|---|---|
| Popping an empty stack | `")"` | `IndexError` |
| Not checking the stack at the end | `"(("` | returns `True` |
| Wrong operand order | `["4", "2", "-"]` | computes `2 − 4` |
| `a // b` for truncation | `["7", "-2", "/"]` | gives −4 instead of −3 |
| Pushing characters when you need distances | Longest Valid Parentheses | cannot measure lengths |
| Reading one digit at a time as a number | `"10[a]"` | repeats 1 time and then 0 times |
| One fight per asteroid (`if` instead of `while`) | `[10, 2, −5]` | `−5` destroys `2` and survives past `10` |

#### 1.15 Logic-building drills

**D1. Predict.** `asteroid_collision([−2, 2, −1, −2])`.
**D2. Design.** What would you push, and what makes you pop, for: (a) checking that HTML-like tags `<a><b></b></a>` are properly nested; (b) "remove all adjacent groups of `k` equal characters"; (c) evaluating `"2*(3+4)"`?
**D3. Spot the bug.**

```python
def is_valid_bad(s):
    partner = {")": "(", "]": "[", "}": "{"}
    stack = []
    for ch in s:
        if ch in partner:
            if stack[-1] != partner[ch]:
                return False
            stack.pop()
        else:
            stack.append(ch)
    return True
```

Find two inputs where it is wrong.
**D4. Rearrange** to build Valid Parentheses:

```text
A.     return not stack
B.         else:
C.             if not stack or stack.pop() != partner[ch]:
D.     stack = []
E.                 return False
F.             stack.append(ch)
G.         if ch in partner:
H.     for ch in s:
I. def is_valid(s):
J.     partner = {")": "(", "]": "[", "}": "{"}
```

*Answers.* D1. `−2` pushed; `2` pushed; `−1` meets `2` (bigger): `−1` explodes; `−2` meets `2`: equal, both explode. Result `[−2]`. D2. (a) Push tag names on an opening tag; on a closing tag pop and compare names; end empty. (b) Push `[character, count]`; if the new character equals the top's, increase the count, and pop when it reaches `k`. (c) Two stacks (numbers and operators) or the context method with `*` handled immediately. D3. `")"` (`stack[-1]` on an empty list: `IndexError`) and `"(("` (returns `True` because the end check is missing). D4. I, J, D, H, G, C, E, B, F, A.

#### 1.16 Exercises with answers

**Easy.** (1) *Backspace String Compare.* (2) *Remove All Adjacent Duplicates In String.* (3) *Baseball Game* (`"+"` = sum of the last two, `"D"` = double the last, `"C"` = cancel the last).
**Medium.** (4) *Remove All Adjacent Duplicates In String II* (groups of `k`). (5) *Minimum Remove to Make Valid Parentheses.*
**Hard.** (6) *Basic Calculator II* (`+ − * /`, no parentheses).

```python
# 1
def backspace_compare(s, t):
    def build(x):
        out = []
        for ch in x:
            if ch == "#":
                if out:
                    out.pop()
            else:
                out.append(ch)
        return out
    return build(s) == build(t)
assert backspace_compare("ab#c", "ad#c") is True
assert backspace_compare("a#c", "b") is False

# 2
def remove_adjacent(s):
    stack = []
    for ch in s:
        if stack and stack[-1] == ch:
            stack.pop()
        else:
            stack.append(ch)
    return "".join(stack)
assert remove_adjacent("abbaca") == "ca"

# 3
def cal_points(ops):
    stack = []
    for op in ops:
        if op == "+":
            stack.append(stack[-1] + stack[-2])
        elif op == "D":
            stack.append(2 * stack[-1])
        elif op == "C":
            stack.pop()
        else:
            stack.append(int(op))
    return sum(stack)
assert cal_points(["5", "2", "C", "D", "+"]) == 30

# 4
def remove_duplicates_k(s, k):
    stack = []                                       # [character, count]
    for ch in s:
        if stack and stack[-1][0] == ch:
            stack[-1][1] += 1
            if stack[-1][1] == k:
                stack.pop()
        else:
            stack.append([ch, 1])
    return "".join(ch * c for ch, c in stack)
assert remove_duplicates_k("deeedbbcccbdaa", 3) == "aa"
assert remove_duplicates_k("abcd", 2) == "abcd"

# 5
def min_remove_to_make_valid(s):
    chars = list(s)
    stack = []                                       # indices of unmatched '('
    for i, ch in enumerate(chars):
        if ch == "(":
            stack.append(i)
        elif ch == ")":
            if stack:
                stack.pop()
            else:
                chars[i] = ""                        # an unmatched ')': delete it
    for i in stack:
        chars[i] = ""                                # unmatched '(': delete them
    return "".join(chars)
assert min_remove_to_make_valid("lee(t(c)o)de)") == "lee(t(c)o)de"
assert min_remove_to_make_valid("))((") == ""

# 6
def calculate_ii(s):
    stack = []
    num, op = 0, "+"
    for i, ch in enumerate(s):
        if ch.isdigit():
            num = num * 10 + int(ch)
        if ch in "+-*/" or i == len(s) - 1:
            if op == "+":
                stack.append(num)
            elif op == "-":
                stack.append(-num)
            elif op == "*":
                stack.append(stack.pop() * num)       # * and / bind tighter: apply now
            else:
                stack.append(int(stack.pop() / num))
            op, num = ch, 0
    return sum(stack)                                 # + and - were deferred: add everything
assert calculate_ii("3+2*2") == 7
assert calculate_ii(" 3/2 ") == 1
assert calculate_ii(" 3+5 / 2 ") == 5
assert calculate_ii("14-3/2") == 13
```

(6) **The idea:** `*` and `/` are applied immediately to the most recent term (the top); `+` and `−` push a signed term to be added at the end. That is how precedence is handled with one stack.

#### 1.17 Interview questions

**Q: How do you check balanced brackets?** A stack of openers. On a closer, the stack must be non-empty and its top must be the partner. At the end, the stack must be empty. `O(n)` time and space.

**Q: When is a counter enough instead of a stack?** When there is only one kind of bracket: the stack would only ever contain `(`.

**Q: How are stacks related to recursion?** The call stack holds pending calls. Any recursion can be rewritten with an explicit stack, which avoids the recursion limit.

**Q: How do you handle operator precedence with a stack?** Apply high-precedence operators immediately to the top term; push low-precedence terms and combine them at the end (or use two stacks).

#### 1.18 The ladder: from basic to advanced

| Rung | Problem | New idea | The question that unlocks it |
|---|---|---|---|
| 1 | Backspace String Compare | the top is the last typed | "What does `#` affect?" |
| 2 | Remove Adjacent Duplicates | compare with the top | "Who does the new item interact with?" |
| 3 | Valid Parentheses | match with the top | "Which opener must this closer match?" |
| 4 | Min Add to Make Valid | a counter replaces the stack | "Is there only one kind?" |
| 5 | Evaluate RPN | operands wait for operators | "Which operand is on top?" |
| 6 | Simplify Path | `..` pops | "What does going up undo?" |
| 7 | Asteroid Collision | fight the top repeatedly | "Who can collide with whom?" |
| 8 | Decode String | save and restore context | "What must wait until `]`?" |
| 9 | Basic Calculator II | precedence with one stack | "Which operators apply now?" |
| 10 | Longest Valid Parentheses | push indices, keep a base | "Where does a valid stretch start?" |

#### 1.19 Pattern card and problem list

| Part | Content |
|---|---|
| **Signal** | open/close, nested, undo, most recent, evaluate, collide, cancel |
| **Idea** | the next thing to finish is always the most recent unfinished thing |
| **Template** | `for x in data: if finishes(x): check stack; top = stack.pop(); ... else: stack.append(x)` |
| **Invariant** | the stack holds the unfinished items, oldest at the bottom |
| **Traps** | empty pops; no end check; operand order; `if` instead of `while` for repeated fights |

| Problem | Difficulty | Hint 1 | Hint 2 |
|---|---|---|---|
| Min Stack | medium | Store the min with each item | Chapter 8 |
| Daily Temperatures | medium | Monotonic stack | Chapter 2 |
| Decode String | medium | Save context on `[` | Restore on `]` |
| Basic Calculator | hard | Save `(result, sign)` on `(` | Combine on `)` |
| Score of Parentheses | medium | Push a 0 on `(` | On `)`: `max(2 × inner, 1)` added to the new top |

#### 1.20 Recall quiz (close the book)

1. In your own words: why does a closing bracket always match the top of the stack?
2. List the five parts of a stack solution.
3. In RPN, which operand is popped first?
4. What do you push in Decode String, and why a tuple?
5. Why does Longest Valid Parentheses start the stack with `−1`?
6. When can a counter replace a stack?

#### 1.21 Recap

- A **stack** is last in, first out: `append`, `pop()`, `stack[-1]`, all `O(1)`.
- Use it when **the next thing to finish is the most recent unfinished thing**, or when each new item interacts with the last survivor.
- **Design:** what waits (push), what finishes it (pop), what to check or combine, what the end state must be.
- **Families:** matching, evaluating, context (save on open, restore on close), cancel/collide, undo, indices, explicit recursion.
- Always check `if stack` before popping, and check the stack at the end.

---

## Chapter 2: Monotonic stacks

**How to read this chapter.** **Part A** discovers the monotonic stack by asking, in the middle of a scan, *"which items are still waiting for an answer?"* and noticing that they are always in sorted order. **Part B** teaches the two design decisions (**direction** and **strictness**), the four basic variants, and the powerful **contribution** trick (how many subarrays does each item decide?). **Part C** is practice. The one-line rule to remember: **"a bigger item arrives, and every smaller item waiting in front of it gets its answer and leaves."**

---

### Part A: Understand the tool

#### 2.1 What problem does this solve?

A whole family of problems asks, **for every item**: *where is the nearest item to the right (or left) that is bigger (or smaller)?*

- Daily temperatures: how many days until a warmer day?
- Stock span: how many consecutive days, ending today, had a price at most today's?
- Histogram: how far can a bar's rectangle stretch before hitting a shorter bar?

The brute force scans outward from every item: `O(n²)`. **A monotonic stack answers all of them in one pass, `O(n)`**, because each item is pushed once and popped once.

In one sentence: *keep the items that are still waiting for their answer; they are always sorted, so a new item answers a block of them from the top.*

#### 2.2 Try it first

Fifteen minutes, with a pencil.

> **Warm-up A: Daily Temperatures.** For `[73, 74, 75, 71, 69, 72, 76, 73]`, write for each day how many days you wait for a warmer one (`0` if never). (Answer: `[1, 1, 4, 2, 1, 1, 0, 0]`.)
>
> **Warm-up B.** Stop halfway: after reading the first six days (`73 74 75 71 69 72`), which days are **still waiting** for a warmer day? Write their temperatures in order. What do you notice?

#### 2.3 Building the idea from nothing

##### Step 1: The brute force, drawn as arrows

For each day, look right until you find a warmer one:

```text
day:    0    1    2    3    4    5    6    7
temp:  73   74   75   71   69   72   76   73
        └─►1 └─►2 └──────────────────►6
                       └──────►5
                            └─►5
                                 └─►6
                                          (7: none)
```

That is up to `n` steps for each of `n` days: `O(n²)`.

##### Step 2: Who is still waiting?

Read left to right. After day 5, which days have **not** been answered yet?

- Day 0 (73) was answered by day 1. Day 1 (74) by day 2. Day 4 (69) and day 3 (71) were answered by day 5 (72).
- Still waiting: **day 2 (75)** and **day 5 (72)**.

**◆ Cover this. Look at the temperatures of the waiting days, in order: 75, 72. Will the waiting days always be in decreasing order? Why?**

Yes. Suppose a waiting day `A` had a **lower** temperature than a later waiting day `B`. Then `B` would be a warmer day after `A`, so `A` would already have its answer, and would not be waiting. So, from oldest to newest, **the waiting temperatures always decrease.**

##### Step 3: What a new day does to the waiting list

Day 6 (76) arrives. Compare it with the **newest** waiting day first:

- 72 < 76: day 5's answer is day 6. Remove day 5.
- 75 < 76: day 2's answer is day 6. Remove day 2.
- Nothing is left. Day 6 starts waiting.

Because the waiting list is sorted, the days that the new day answers are **all at the newest end**, one after another. We can stop at the first waiting day that is **not** colder. The waiting list behaves like a stack (newest on top) whose values are always decreasing: a **monotonic stack**.

**One picture.** A queue outside a club, where a newcomer who is taller than the people at the back of the line makes them leave, and *is* their answer ("the first taller person after you"). Then the newcomer joins the back.

##### Step 4: The full trace

We store **indices** on the stack (so we can compute distances and look up temperatures).

| i | temp | pops (answered: day → wait) | stack after (temps) |
|---|---|---|---|
| 0 | 73 | | [73] |
| 1 | 74 | 0 → 1 | [74] |
| 2 | 75 | 1 → 1 | [75] |
| 3 | 71 | | [75, 71] |
| 4 | 69 | | [75, 71, 69] |
| 5 | 72 | 4 → 1, 3 → 2 | [75, 72] |
| 6 | 76 | 5 → 1, 2 → 4 | [76] |
| 7 | 73 | | [76, 73] |

Days still on the stack at the end (6 and 7) never found a warmer day: their answer stays `0`.

```python
def daily_temperatures(temps):
    answer = [0] * len(temps)
    stack = []                                      # indices; temperatures decreasing bottom → top
    for i, t in enumerate(temps):
        while stack and temps[stack[-1]] < t:       # t is warmer than the newest waiting day
            j = stack.pop()
            answer[j] = i - j                       # day i answers day j
        stack.append(i)                             # day i starts waiting
    return answer

assert daily_temperatures([73, 74, 75, 71, 69, 72, 76, 73]) == [1, 1, 4, 2, 1, 1, 0, 0]
assert daily_temperatures([30, 40, 50, 60]) == [1, 1, 1, 0]
assert daily_temperatures([60, 50, 40]) == [0, 0, 0]
assert daily_temperatures([]) == []
```

> **The idea in plain words.** Keep the unanswered items in a stack. They are always sorted. A new item answers every item on top that it beats, then waits itself.

#### 2.4 The tool: its parts and the recipe

| Part | Question | Daily Temperatures |
|---|---|---|
| **Store** | values or indices? | indices (we need distances) |
| **Direction** | waiting for a bigger or a smaller item? | bigger → stack values **decrease** |
| **Pop rule** | when does the new item answer the top? | `temps[top] < t` |
| **Answer** | what do we record on pop? | `i − top` |
| **Leftovers** | what does an item left at the end mean? | no answer (default 0) |

**The four basic variants.** Scan left to right. Pick the comparison by what you want.

| You want, for each item... | Pop while the top is... | The answer is found... |
|---|---|---|
| next **greater** to the right | `<` the new item | when the top is **popped** (the new item is its answer) |
| next **smaller** to the right | `>` the new item | when popped |
| previous **greater** to the left | `<=` the new item | after popping: the **remaining top** is the answer for the new item |
| previous **smaller** to the left | `>=` the new item | after popping: the remaining top |

```python
def next_greater(a):
    res = [-1] * len(a)
    stack = []
    for i, x in enumerate(a):
        while stack and a[stack[-1]] < x:
            res[stack.pop()] = x                    # answered on pop
        stack.append(i)
    return res

def previous_smaller(a):
    res = [-1] * len(a)
    stack = []
    for i, x in enumerate(a):
        while stack and a[stack[-1]] >= x:
            stack.pop()                             # these can never be anyone's previous smaller again
        res[i] = a[stack[-1]] if stack else -1      # answered by the remaining top
        stack.append(i)
    return res

assert next_greater([2, 1, 2, 4, 3]) == [4, 2, 4, -1, -1]
assert previous_smaller([3, 7, 8, 4]) == [-1, 3, 7, 3]
```

**Why the popped items can be thrown away in `previous_smaller`.** Once `x` arrives, any earlier item that is `>= x` is **dominated**: for every future item, `x` is closer *and* at least as small. So it can never be anyone's previous smaller again.

#### 2.5 Why it is correct

**Invariant (next greater).** At every moment, the stack holds exactly the indices whose next greater item has not appeared yet, in increasing index order, with **decreasing** values.

- When item `i` arrives, every waiting index with a smaller value has its **first** greater item at `i`: anything between them and `i` was not greater (otherwise they would have been popped earlier). So recording `i` on pop is correct.
- We stop at the first waiting value that is not smaller than `a[i]`; all values below it are even larger, so they are not answered by `i` either.
- Pushing `i` keeps the values decreasing. ∎

#### 2.6 What it costs

Each index is pushed once and popped at most once, so the `while` loop runs at most `n` times **in total**: **`O(n)` time**, `O(n)` space. Say this in interviews: "a loop inside a loop, but the inner loop's total work is bounded by the number of pushes."

---

### Part B: Use the tool

#### 2.7 When to use it: three questions

1. **For each item, do I need the nearest item to the left or right that is bigger or smaller?** (Or a distance, span or boundary defined by it.)
2. **Does a new item make some earlier items useless forever?** (A bigger, newer item "dominates" smaller, older ones.)
3. **Is the question about how far something stretches before it is blocked?** (Spans, widths, rectangles, "how many subarrays have this as their minimum".)

**Words that point to it:** "next greater", "next smaller", "warmer", "days until", "span", "previous", "largest rectangle", "histogram", "sum of subarray minimums/maximums", "remove k digits", "smallest number", "visible", "can see".

#### 2.8 When NOT to use it (and what to use instead)

| Situation | Why it fails | Use instead |
|---|---|---|
| The maximum of a **sliding window** | items also expire from the old end | monotonic **deque** (Chapter 3) |
| "Any" greater item, not the nearest | the stack only finds the nearest | sort, or a different structure |
| Arbitrary range-maximum queries | the stack gives nearest boundaries, not range answers | sparse table / segment tree (Book 7) |
| The second, third, ... next greater | one stack finds only the first | two stacks or a heap (advanced) |

#### 2.9 Direction, strictness, and contributions (the key skills)

**Direction.** Ask: *am I waiting for something bigger or smaller?* Waiting for bigger → the stack decreases (pop smaller tops). Waiting for smaller → the stack increases (pop bigger tops).

**Strictness.** Ask: *does an equal item count?* "Strictly warmer" → pop only on `<`. "At most today's price" (stock span) → pop on `<=`. Write a tiny test with equal values every time: `[70, 70, 71]`.

**Contributions (counting subarrays).** *Sum of Subarray Minimums:* add up the minimum of **every** contiguous subarray. There are `n(n + 1)/2` subarrays, so the brute force is `O(n²)` at best.

Turn the question around (Book 1, Chapter 6, Tool 10): **for each item, in how many subarrays is it the minimum?**

1. Item `a[i]` is the minimum of a subarray if the subarray does not reach past the nearest **smaller** item on either side.
2. If the previous smaller item is `L` places to the left and the next smaller is `R` places to the right, the subarray can start at `L` different places and end at `R` different places: `L × R` subarrays.
3. Its contribution to the total is `a[i] × L × R`.
4. **Equal values:** if two equal items are both "the minimum", a subarray containing both would be counted twice. Fix it by making one side strict and the other not (here: previous `<=`, next `<`), so each subarray is assigned to exactly one of them.

```python
def sum_subarray_mins(arr):
    n = len(arr)
    left = [0] * n                                   # choices for the start
    right = [0] * n                                  # choices for the end
    stack = []
    for i in range(n):
        while stack and arr[stack[-1]] > arr[i]:
            stack.pop()
        left[i] = i - (stack[-1] if stack else -1)   # back to the previous item <= arr[i]
        stack.append(i)
    stack = []
    for i in range(n - 1, -1, -1):
        while stack and arr[stack[-1]] >= arr[i]:
            stack.pop()
        right[i] = (stack[-1] if stack else n) - i   # forward to the next item < arr[i]
        stack.append(i)
    return sum(arr[i] * left[i] * right[i] for i in range(n))

assert sum_subarray_mins([3, 1, 2, 4]) == 17
assert sum_subarray_mins([11, 81, 94, 43, 3]) == 444
assert sum_subarray_mins([2, 2]) == 6
```

For `[3, 1, 2, 4]`:

| i | value | left (starts) | right (ends) | contribution |
|---|---|---|---|---|
| 0 | 3 | 1 | 1 | 3 |
| 1 | 1 | 2 | 3 | 6 |
| 2 | 2 | 1 | 2 | 4 |
| 3 | 4 | 1 | 1 | 4 |

Total `17`. Check by brute force: the subarrays' minimums are `3, 1, 2, 4` (length 1), `1, 1, 2` (length 2), `1, 1` (length 3), `1` (length 4), which sum to `17`.

#### 2.10 The families: how to set each one up

| Family | Stack order | Answer recorded | Example |
|---|---|---|---|
| **Next greater / smaller** | decreasing / increasing | on pop | Daily Temperatures, Next Greater Element |
| **Previous greater / smaller** | same | the remaining top, after popping | Stock Span, nearest smaller to the left |
| **Boundaries** | increasing heights | on pop: the popped item's left and right walls | Largest Rectangle in Histogram |
| **Contributions** | both directions | `value × left × right` | Sum of Subarray Minimums, Ranges |
| **Greedy removal** | increasing digits/letters | the stack itself is the answer | Remove K Digits, Remove Duplicate Letters |

```text
"For each item, the next/previous bigger/smaller"     → next/previous family
"How far can it stretch before something blocks it"   → boundaries
"Sum over all subarrays of the min (or max)"          → contributions
"Remove items to make the result as small as possible" → greedy removal
```

#### 2.11 Reductions

**Circular arrays.** The next greater may wrap around. Walk the array **twice** (indices `0 .. 2n − 1`, using `i % n`), but only push during the first pass.

**Maximal Rectangle in a 0/1 matrix.** For each row, compute the histogram of consecutive `1`s above each cell; run Largest Rectangle on it (Section 2.12, Problem 4 and Exercise 6).

**Trapping Rain Water (stack version).** Water collects in a "valley" when a taller bar arrives after a shorter one: pop the valley bottom, and the water above it is bounded by the new top (left wall) and the new bar (right wall).

---

### Part C: Practice

#### 2.12 Worked problems, with the thinking written out

##### Problem 1: Next Greater Element I

**Restate.** `nums1` is a subset of `nums2` (distinct values). For each value in `nums1`, return the next greater value to its right **in `nums2`**, or −1.

**Think.** Run "next greater" over `nums2` once, storing answers in a dict keyed by value (values are distinct). Then look up each value of `nums1`.

```python
def next_greater_element(nums1, nums2):
    nxt = {}
    stack = []
    for x in nums2:
        while stack and stack[-1] < x:
            nxt[stack.pop()] = x
        stack.append(x)
    return [nxt.get(x, -1) for x in nums1]

assert next_greater_element([4, 1, 2], [1, 3, 4, 2]) == [-1, 3, -1]
assert next_greater_element([2, 4], [1, 2, 3, 4]) == [3, -1]
```

##### Problem 2: Next Greater Element II (circular)

```python
def next_greater_circular(nums):
    n = len(nums)
    res = [-1] * n
    stack = []
    for i in range(2 * n):
        x = nums[i % n]
        while stack and nums[stack[-1]] < x:
            res[stack.pop()] = x
        if i < n:
            stack.append(i)                          # push only in the first pass
    return res

assert next_greater_circular([1, 2, 1]) == [2, -1, 2]
assert next_greater_circular([1, 2, 3, 4, 3]) == [2, 3, 4, -1, 4]
```

##### Problem 3: Online Stock Span

**Restate.** Prices arrive one at a time. For each, return how many consecutive days ending today had a price **at most** today's.

**Think.** This is "previous **greater**" (strictly): the span reaches back to the last day with a higher price. Each popped day's span is already known, so **absorb it** instead of re-counting those days.

```python
class StockSpanner:
    def __init__(self):
        self.stack = []                              # (price, span); prices strictly decreasing

    def next(self, price):
        span = 1
        while self.stack and self.stack[-1][0] <= price:     # equal prices are included in the span
            span += self.stack.pop()[1]
        self.stack.append((price, span))
        return span

sp = StockSpanner()
assert [sp.next(p) for p in [100, 80, 60, 70, 60, 75, 85]] == [1, 1, 1, 2, 1, 4, 6]
```

| price | popped (price, span) | span | stack after |
|---|---|---|---|
| 100 | | 1 | (100,1) |
| 80 | | 1 | (100,1) (80,1) |
| 60 | | 1 | ... (60,1) |
| 70 | (60,1) | 2 | (100,1) (80,1) (70,2) |
| 60 | | 1 | ... (60,1) |
| 75 | (60,1) (70,2) | 4 | (100,1) (80,1) (75,4) |
| 85 | (75,4) (80,1) | 6 | (100,1) (85,6) |

##### Problem 4: Largest Rectangle in Histogram (boundaries)

**Restate.** Bars of width 1 and heights `heights[i]`. Find the area of the largest rectangle inside the histogram.

**Think.**
1. *Brute force:* for every bar, use its height and stretch left and right while bars are at least as tall: `O(n²)`.
2. *What stops the stretch?* The nearest **shorter** bar on each side. That is "previous smaller" and "next smaller".
3. *One pass:* keep a stack of indices with **increasing** heights. When a shorter bar `i` arrives, the popped bar `j` has found its **right** wall (`i`), and the bar now on top of the stack is its **left** wall (the previous smaller). Its rectangle has width `i − left − 1`.
4. *Leftovers:* append a height-`0` sentinel at the end so that every bar gets popped.

```python
def largest_rectangle(heights):
    hs = heights + [0]                               # the sentinel flushes the stack
    stack = []                                       # indices; heights increasing
    best = 0
    for i, h in enumerate(hs):
        while stack and hs[stack[-1]] > h:
            height = hs[stack.pop()]
            left = stack[-1] if stack else -1        # the previous shorter bar
            best = max(best, height * (i - left - 1))
        stack.append(i)
    return best

assert largest_rectangle([2, 1, 5, 6, 2, 3]) == 10
assert largest_rectangle([2, 4]) == 4
assert largest_rectangle([]) == 0
assert largest_rectangle([3, 3, 3]) == 9
```

Trace `[2, 1, 5, 6, 2, 3]` (sentinel `0` at index 6):

| i | h | popped bar (height) | left wall | width | area | best |
|---|---|---|---|---|---|---|
| 0 | 2 | | | | | 0 |
| 1 | 1 | 0 (2) | −1 | 1 | 2 | 2 |
| 2 | 5 | | | | | 2 |
| 3 | 6 | | | | | 2 |
| 4 | 2 | 3 (6) | 2 | 1 | 6 | 6 |
| | | 2 (5) | 1 | 2 | 10 | 10 |
| 5 | 3 | | | | | 10 |
| 6 | 0 | 5 (3) | 4 | 1 | 3 | 10 |
| | | 4 (2) | 1 | 4 | 8 | 10 |
| | | 1 (1) | −1 | 6 | 6 | 10 |

##### Problem 5: Remove K Digits (greedy removal)

**Restate.** Remove `k` digits from a number (given as a string) to make it as small as possible.

**Think.**
1. *Which digit matters most?* The **leftmost**. A smaller digit earlier beats anything later.
2. *When should a digit be removed?* When the **next** digit is smaller: removing the bigger one moves a smaller digit left.
3. *Scan left to right with an increasing stack:* while the top is bigger than the new digit and you may still remove, pop it.
4. *Leftover removals:* if `k` is still positive, the stack is increasing, so remove from the **end**.
5. *Clean up:* strip leading zeros; an empty result is `"0"`.

```python
def remove_k_digits(num, k):
    stack = []
    for d in num:
        while k and stack and stack[-1] > d:
            stack.pop()
            k -= 1
        stack.append(d)
    if k:
        stack = stack[:-k]
    return "".join(stack).lstrip("0") or "0"

assert remove_k_digits("1432219", 3) == "1219"
assert remove_k_digits("10200", 1) == "200"
assert remove_k_digits("10", 2) == "0"
assert remove_k_digits("12345", 2) == "123"
```

##### Problem 6: Remove Duplicate Letters (greedy removal, hard)

**Restate.** Remove duplicate letters so every letter appears **once**, and the result is the **smallest** in dictionary order among all such results. `"cbacdcbc"` → `"acdb"`.

**Think.** Like Remove K Digits, keep an increasing stack, with two extra rules:
- A letter already in the stack is skipped (it must appear once).
- You may pop a bigger letter **only if it appears again later** (otherwise it would be lost). Precompute each letter's **last** index.

```python
def remove_duplicate_letters(s):
    last = {ch: i for i, ch in enumerate(s)}
    stack, in_stack = [], set()
    for i, ch in enumerate(s):
        if ch in in_stack:
            continue
        while stack and stack[-1] > ch and last[stack[-1]] > i:
            in_stack.remove(stack.pop())             # safe: it appears again later
        stack.append(ch)
        in_stack.add(ch)
    return "".join(stack)

assert remove_duplicate_letters("bcabc") == "abc"
assert remove_duplicate_letters("cbacdcbc") == "acdb"
```

#### 2.13 Variations: what changes in a new problem

| Variation | What changes |
|---|---|
| Next smaller instead of greater | the comparison `>` instead of `<` |
| Distances vs values | record `i − j` or `a[i]` |
| Equal values count | `<=` / `>=` instead of `<` / `>` |
| Circular | walk twice, push only in the first pass |
| Sum of subarray **maximums** | the same contributions with greater instead of smaller |
| Sum of subarray **ranges** | (sum of maximums) − (sum of minimums) |
| Visible people in a queue | count pops, plus one if the stack is not empty |

#### 2.14 Mistakes, with inputs that expose them

| Mistake | Failing input | What goes wrong |
|---|---|---|
| Wrong comparison direction | `daily_temperatures` with `>` | finds colder days instead of warmer |
| Strictness wrong | `[70, 70, 71]` with `<=` | the first 70 is "answered" by the second 70 |
| Storing values when you need distances | Daily Temperatures | cannot compute `i − j` |
| No sentinel / no flush | Largest Rectangle on `[1, 2, 3]` | nothing is ever popped; returns 0 |
| Strict on both sides in contributions | `[2, 2]` | counts the subarray `[2, 2]` twice: 8 instead of 6 |
| Forgetting leftover `k` | Remove K Digits `"12345"`, `k = 2` | returns `"12345"` |
| Pushing in both circular passes | Next Greater II | indices appear twice on the stack |

#### 2.15 Logic-building drills

**D1. Predict.** `next_greater([5, 4, 3, 2, 1])` and `next_greater([1, 2, 3, 4, 5])`.
**D2. Choose direction and strictness.** (a) For each person, the first taller person to the right. (b) For each day, how many previous consecutive days had a strictly lower temperature. (c) For each bar, the nearest bar to the left that is at least as tall.
**D3. Spot the bug.**

```python
def largest_rectangle_bad(heights):
    stack, best = [], 0
    for i, h in enumerate(heights):
        while stack and heights[stack[-1]] > h:
            height = heights[stack.pop()]
            left = stack[-1] if stack else -1
            best = max(best, height * (i - left - 1))
        stack.append(i)
    return best
```

What does it return for `[2, 3]`?
**D4. Rearrange** "next greater":

```text
A.         stack.append(i)
B.     return res
C.             res[stack.pop()] = x
D.     res, stack = [-1] * len(a), []
E.         while stack and a[stack[-1]] < x:
F. def next_greater(a):
G.     for i, x in enumerate(a):
```

*Answers.* D1. `[−1, −1, −1, −1, −1]` (each item waits forever; the stack grows); `[2, 3, 4, 5, −1]` (each item is answered immediately). D2. (a) Next greater, strictly: pop while `top < new`; record on pop. (b) A span with strict comparison: pop (and absorb the spans of) every earlier day with `top < new`; the first day that is at least as warm is the wall. (c) Previous greater-or-equal: pop while `top < new`; the remaining top is the answer. D3. It returns 0: no bar is ever shorter than the one before, so nothing is popped and the stack is never flushed. Add the `0` sentinel. D4. F, D, G, E, C, A, B.

#### 2.16 Exercises with answers

**Easy.** (1) *Final Prices With a Special Discount* (subtract the next smaller-or-equal price).
**Medium.** (2) *Sum of Subarray Ranges.* (3) *Number of Visible People in a Queue.* (4) *132 Pattern* (is there `i < j < k` with `a[i] < a[k] < a[j]`?).
**Hard.** (5) *Trapping Rain Water* (stack version). (6) *Maximal Rectangle.*

```python
# 1
def final_prices(prices):
    res = prices[:]
    stack = []
    for i, p in enumerate(prices):
        while stack and prices[stack[-1]] >= p:
            res[stack.pop()] -= p
        stack.append(i)
    return res
assert final_prices([8, 4, 6, 2, 3]) == [4, 2, 4, 2, 3]

# 2: sum of maximums minus sum of minimums, each by contributions
def sum_subarray_ranges(a):
    def total(better):                              # better(x, y): x beats y as the extreme
        n = len(a)
        left, right, stack = [0] * n, [0] * n, []
        for i in range(n):
            while stack and better(a[i], a[stack[-1]]):
                stack.pop()
            left[i] = i - (stack[-1] if stack else -1)
            stack.append(i)
        stack = []
        for i in range(n - 1, -1, -1):
            while stack and not better(a[stack[-1]], a[i]):
                stack.pop()
            right[i] = (stack[-1] if stack else n) - i
            stack.append(i)
        return sum(a[i] * left[i] * right[i] for i in range(n))
    return total(lambda x, y: x > y) - total(lambda x, y: x < y)
assert sum_subarray_ranges([1, 2, 3]) == 4
assert sum_subarray_ranges([1, 3, 3]) == 4
assert sum_subarray_ranges([4, -2, -3, 4, 1]) == 59

# 3
def can_see_persons_count(heights):
    res = [0] * len(heights)
    stack = []                                      # heights decreasing, scanning from the right
    for i in range(len(heights) - 1, -1, -1):
        seen = 0
        while stack and stack[-1] < heights[i]:
            stack.pop()                             # shorter people: visible, and now hidden from anyone further left
            seen += 1
        if stack:
            seen += 1                               # the first taller person is also visible
        res[i] = seen
        stack.append(heights[i])
    return res
assert can_see_persons_count([10, 6, 8, 5, 11, 9]) == [3, 1, 2, 1, 1, 0]

# 4: scan from the right; keep a decreasing stack; 'third' is the best a[k] popped so far
def find_132_pattern(nums):
    third = float("-inf")                           # the largest value that has a bigger value to its left side so far
    stack = []
    for x in reversed(nums):
        if x < third:
            return True                             # x plays a[i]: x < third < some popped-by value
        while stack and stack[-1] < x:
            third = stack.pop()                     # x plays a[j], the popped value plays a[k]
        stack.append(x)
    return False
assert find_132_pattern([1, 2, 3, 4]) is False
assert find_132_pattern([3, 1, 4, 2]) is True
assert find_132_pattern([-1, 3, 2, 0]) is True

# 5
def trap_stack(height):
    stack, water = [], 0
    for i, h in enumerate(height):
        while stack and height[stack[-1]] < h:
            bottom = stack.pop()                    # the valley floor
            if not stack:
                break                               # no left wall
            left = stack[-1]
            width = i - left - 1
            water += width * (min(height[left], h) - height[bottom])
        stack.append(i)
    return water
assert trap_stack([0, 1, 0, 2, 1, 0, 1, 3, 2, 1, 2, 1]) == 6
assert trap_stack([4, 2, 0, 3, 2, 5]) == 9

# 6
def maximal_rectangle(matrix):
    if not matrix:
        return 0
    heights = [0] * len(matrix[0])
    best = 0
    for row in matrix:
        for c, v in enumerate(row):
            heights[c] = heights[c] + 1 if v == "1" else 0
        best = max(best, largest_rectangle(heights))
    return best
assert maximal_rectangle([["1", "0", "1", "0", "0"],
                          ["1", "0", "1", "1", "1"],
                          ["1", "1", "1", "1", "1"],
                          ["1", "0", "0", "1", "0"]]) == 6
```

#### 2.17 Interview questions

**Q: Why is a monotonic stack `O(n)`?** Each index is pushed once and popped at most once; the inner `while` loop's total work over the whole run is at most `n`.

**Q: How do you choose increasing vs decreasing?** If you wait for a bigger item, keep the stack decreasing (bigger arrivals pop smaller tops). If you wait for a smaller item, keep it increasing.

**Q: How do you handle duplicates when counting subarrays?** Make one side strict and the other non-strict, so each subarray has exactly one designated extreme.

**Q: Why the sentinel in Largest Rectangle?** A final height of 0 is shorter than every bar, so it pops everything still on the stack and their rectangles get measured.

#### 2.18 The ladder: from basic to advanced

| Rung | Problem | New idea | The question that unlocks it |
|---|---|---|---|
| 1 | Next Greater Element I | answer on pop; a dict by value | "Who is still waiting?" |
| 2 | Daily Temperatures | indices → distances | "How far is the answer?" |
| 3 | Final Prices | next smaller-or-equal | "Does equal count?" |
| 4 | Next Greater II | circular: two passes | "Can the answer wrap around?" |
| 5 | Stock Span | previous greater; absorb spans | "Can I reuse popped results?" |
| 6 | Largest Rectangle | boundaries + sentinel | "What stops a bar's rectangle?" |
| 7 | Remove K Digits | greedy pops | "When does removing a digit help?" |
| 8 | Sum of Subarray Minimums | contributions + tie-breaking | "In how many subarrays is this the min?" |
| 9 | Trapping Rain Water (stack) | valleys between walls | "When does water get trapped?" |
| 10 | Remove Duplicate Letters | greedy pops with a "seen again later" rule | "Is it safe to remove this letter?" |

#### 2.19 Pattern card and problem list

| Part | Content |
|---|---|
| **Signal** | next/previous greater/smaller; span; histogram; subarray min/max sums; smallest after removals |
| **Idea** | waiting items stay sorted; a new item answers a block from the top |
| **Template** | `for i, x: while stack and a[stack[-1]] < x: res[stack.pop()] = ...; stack.append(i)` |
| **Invariant** | the stack is monotonic and holds exactly the unanswered indices |
| **Traps** | direction; strictness; storing values instead of indices; no flush; double counting ties |

| Problem | Difficulty | Hint 1 | Hint 2 |
|---|---|---|---|
| Daily Temperatures | medium | Indices | Decreasing stack |
| Online Stock Span | medium | Pop `<=` | Absorb spans |
| Largest Rectangle in Histogram | hard | Increasing stack | Sentinel `0` |
| Sum of Subarray Minimums | medium | Contributions | One side strict |
| Remove K Digits | medium | Increasing stack | Leftover `k` from the end |
| Car Fleet | medium | Sort by position | A stack of arrival times |

#### 2.20 Recall quiz (close the book)

1. Why are the waiting items always in sorted order?
2. For next greater, when is an item's answer recorded? For previous smaller?
3. Why is it `O(n)`?
4. What does the sentinel do in Largest Rectangle?
5. How do you count the subarrays in which `a[i]` is the minimum?
6. In Remove Duplicate Letters, when is it safe to pop a bigger letter?

#### 2.21 Recap

- **Monotonic stack:** keep the unanswered items; they stay sorted; a new item answers a block from the top. `O(n)`.
- **Two decisions:** direction (waiting for bigger → decreasing) and strictness (does equal count?).
- **Four variants:** next/previous × greater/smaller. Next: answer on pop. Previous: the remaining top.
- **Families:** next/previous, boundaries (histogram, with a sentinel), contributions (`value × left × right`, ties broken on one side), greedy removal.

---

## Chapter 3: Queues, deques, and monotonic deques

**How to read this chapter.** **Part A** builds the queue (first in, first out) and shows why a Python list is the wrong tool for it. **Part B** builds the **monotonic deque** from the sliding-window-maximum problem: the moment you see that items leave from **both** ends for two different reasons, the structure designs itself. **Part C** is practice. The queue is also the engine of breadth-first search (Book 5); everything here carries over.

---

### Part A: Understand the tool

#### 3.1 What problem does this solve?

A **stack** serves the newest waiting item first. Many situations need the opposite: **the oldest waiting item is served first**. A line at a shop. Requests processed in arrival order. Tasks scheduled round-robin. Cells of a grid explored ring by ring, nearest first (BFS).

A **queue** does that: items join at the **back** and leave from the **front**. A **deque** ("deck", double-ended queue) allows adding and removing at **both** ends in `O(1)`.

A deque also solves a classic hard problem: **the maximum (or minimum) of every sliding window in `O(n)`**, by keeping only the items that could still become the maximum.

In one sentence: *first in, first out; and when items can become useless at both ends, a deque removes them from both ends.*

#### 3.2 Try it first

Fifteen minutes, with a pencil.

> **Warm-up A.** People arrive in the order Ann, Bob, Cy. The shop serves one person at a time, oldest first. After Ann is served, Dee arrives. Who is served next? Write the line after every event.
>
> **Warm-up B: Sliding Window Maximum.** For `[1, 3, −1, −3, 5, 3, 6, 7]` and windows of size `3`, write the maximum of each window: `[3, 3, 5, 5, 6, 7]`. Then ask: when the window moves past the `3` at index 1, how do you know the new maximum without rescanning?

#### 3.3 Building the idea from nothing

##### Step 1: A queue, and why a list is the wrong tool

Warm-up A:

```text
event          line (front ... back)
Ann arrives    Ann
Bob arrives    Ann Bob
Cy arrives     Ann Bob Cy
serve          Bob Cy          (Ann leaves from the FRONT)
Dee arrives    Bob Cy Dee      (Dee joins at the BACK)
serve          Cy Dee          (Bob next)
```

With a Python list, joining is `append` (`O(1)`), but leaving from the front is `pop(0)`, which **shifts every remaining item** one place left: `O(n)` per service. A queue of 100,000 items served one by one costs about 5 billion shifts.

`collections.deque` keeps both ends cheap: `append`, `appendleft`, `pop`, `popleft` are all `O(1)`.

```python
from collections import deque

q = deque()
q.append("Ann"); q.append("Bob"); q.append("Cy")
assert q.popleft() == "Ann"                      # the oldest leaves first
q.append("Dee")
assert list(q) == ["Bob", "Cy", "Dee"]
assert q[0] == "Bob" and q[-1] == "Dee"          # peek at the front and the back
q.appendleft("VIP")                              # a deque can also add at the front
assert q.popleft() == "VIP"
```

| Operation | `list` | `deque` |
|---|---|---|
| add at the back | `append`: `O(1)` | `append`: `O(1)` |
| remove from the front | `pop(0)`: **`O(n)`** | `popleft`: `O(1)` |
| add at the front | `insert(0, x)`: **`O(n)`** | `appendleft`: `O(1)` |
| remove from the back | `pop()`: `O(1)` | `pop()`: `O(1)` |
| read item `i` in the middle | `O(1)` | **`O(n)`** |

**Rule:** a queue in Python is a `deque`. Never `list.pop(0)` in a loop.

##### Step 2: A queue with expiry

**Problem: Number of Recent Calls.** Each call `ping(t)` (with increasing `t`) should return how many pings happened in the last 3000 milliseconds, including this one.

**Think.** Old pings expire from the **front** (they are the oldest). New pings join at the **back**.

```python
class RecentCounter:
    def __init__(self):
        self.q = deque()

    def ping(self, t):
        self.q.append(t)
        while self.q[0] < t - 3000:                  # expired: older than the window
            self.q.popleft()
        return len(self.q)

rc = RecentCounter()
assert [rc.ping(t) for t in [1, 100, 3001, 3002]] == [1, 2, 3, 3]
```

At `t = 3002`, the window is `[2, 3002]`; the ping at `1` expires.

##### Step 3: The sliding window maximum: what makes it hard

A window of size `k` slides right. We want its maximum every time.

- A running **sum** is easy: add the entering item, subtract the leaving one (Book 2, Chapter 5).
- A running **max** is not: when the current maximum **leaves**, what is the new maximum? A single variable cannot tell you. Rescanning costs `O(k)` per window: `O(nk)`.

##### Step 4: Which items can never be the maximum?

**◆ Cover this. In the window `[3, −1, −3]`, a `5` arrives. Can `3`, `−1` or `−3` ever be the maximum of a future window?**

No. Each of them is **older** than `5` (it will leave the window first) **and smaller** than `5`. While any of them is in the window, `5` is too, and `5` is bigger. They are **useless forever**. Throw them away.

That gives the rule: **when a new item arrives, remove every older item that is smaller than (or equal to) it.** What is left, from oldest to newest, is **decreasing**: each kept item is bigger than everything kept after it. So:

- The **front** holds the maximum of the current window.
- New items enter at the **back**, after removing smaller items from the **back**.
- When the front item's position falls out of the window, remove it from the **front**.

Items leave from **both ends, for two different reasons**: from the back because they are **dominated**, from the front because they **expired**. That is exactly what a deque does.

**One picture.** A line of candidates for "tallest in the room". A tall newcomer sends home every shorter person standing at the back of the line (they can never be the tallest while the newcomer is in the room). People also leave from the front when their time is up.

##### Step 5: The trace

We store **indices** (so we can tell when an item has expired).

| i | x | remove from back (dominated) | remove from front (expired: index ≤ i − 3) | deque (values) | window max |
|---|---|---|---|---|---|
| 0 | 1 | | | [1] | |
| 1 | 3 | 1 | | [3] | |
| 2 | −1 | | | [3, −1] | **3** |
| 3 | −3 | | | [3, −1, −3] | **3** |
| 4 | 5 | −3, −1, 3 | | [5] | **5** |
| 5 | 3 | | | [5, 3] | **5** |
| 6 | 6 | 3, 5 | | [6] | **6** |
| 7 | 7 | 6 | | [7] | **7** |

(Here the expiry never happened to remove anything, because the big items were removed as dominated first. On `[9, 1, 1, 1]` with `k = 2`, the `9` expires from the front at `i = 2`.)

```python
def sliding_window_max(nums, k):
    dq = deque()                                     # indices; values decreasing front → back
    out = []
    for i, x in enumerate(nums):
        while dq and nums[dq[-1]] <= x:
            dq.pop()                                 # dominated: older and not bigger
        dq.append(i)
        if dq[0] <= i - k:
            dq.popleft()                             # expired: left the window
        if i >= k - 1:
            out.append(nums[dq[0]])                  # the front is the maximum
    return out

assert sliding_window_max([1, 3, -1, -3, 5, 3, 6, 7], 3) == [3, 3, 5, 5, 6, 7]
assert sliding_window_max([9, 1, 1, 1], 2) == [9, 1, 1]
assert sliding_window_max([1], 1) == [1]
assert sliding_window_max([4, 2], 2) == [4]
```

> **The idea in plain words.** Keep only the candidates that could still win. A newcomer removes weaker, older candidates from the back. Old candidates expire from the front. The best candidate is always at the front.

#### 3.4 The tool: its parts and the recipe

**A plain queue.**

| Part | Question |
|---|---|
| **Enter** | what joins at the back? |
| **Leave** | what is served or expires at the front, and when? |
| **Size** | what does the number of waiting items mean? |

**A monotonic deque.**

| Part | Question | Sliding Window Max |
|---|---|---|
| **Store** | indices or values? | indices (to detect expiry) |
| **Order** | which items dominate which? | newer and bigger dominates → values **decreasing** |
| **Back removal** | when is the back item useless? | `nums[back] <= x` |
| **Front removal** | when does the front expire? | index `<= i − k` |
| **Answer** | where is it? | the front |

For the **minimum** of each window, flip the order (values **increasing**, remove from the back while `nums[back] >= x`).

#### 3.5 Why it is correct

**Invariant.** After processing index `i`, the deque holds, in increasing index order, exactly the indices in the current window whose value is **greater than every value after it** in the window. Their values are therefore strictly decreasing, and the first one is the window's maximum.

- An index removed from the back had a value `<=` a newer value in the window. It cannot be the maximum of any window containing that newer item, and every future window that contains it also contains the newer one. Safe to discard.
- An index removed from the front is outside the window. Safe to discard.
- The window's maximum `m` is never dominated (nothing after it in the window is bigger), so it is in the deque; and it is bigger than everything after it, so it is at the front. ∎

#### 3.6 What it costs

Each index is pushed once and popped at most once (from one end or the other): **`O(n)` time**, `O(k)` space. Compare: rescanning every window is `O(nk)`; a heap is `O(n log n)`.

---

### Part B: Use the tool

#### 3.7 When to use it: three questions

1. **Should the oldest waiting item be handled first?** → a queue (`deque` + `popleft`).
2. **Do items expire by age or by a time window?** → a queue with expiry from the front.
3. **Do I need the max or min of a moving window, and does a new item make older, weaker items useless?** → a monotonic deque.

**Words that point to it:** "in order of arrival", "first come first served", "the last `X` seconds", "recent", "round-robin", "level by level", "nearest first", "maximum/minimum of every window", "sliding window maximum", "within `k` steps, the best previous value".

#### 3.8 When NOT to use it (and what to use instead)

| Situation | Why it is wrong | Use instead |
|---|---|---|
| The newest item is served first | that is a stack | stack (Chapter 1) |
| Serve by priority, not by age | a queue ignores priority | heap (Book 4) |
| Max of an arbitrary range `[l, r]` (not sliding) | the deque only works for windows that move forward | sparse table / segment tree (Book 7) |
| "Next greater" for every item, no window | no expiry | monotonic stack (Chapter 2) |
| Random access by position | a deque's middle is `O(n)` | a list |

#### 3.9 Deciding dominance (the key skill)

The monotonic deque works whenever you can say:

> **"Item `A` is older than item `B` and no better than `B`, so `A` can never be the answer again while `B` is around."**

Ask for your problem: *what does "better" mean, and does age matter?*

| Problem | "Better" | Order kept | Front is |
|---|---|---|---|
| window maximum | larger value | decreasing values | the max |
| window minimum | smaller value | increasing values | the min |
| best `dp[j]` among the last `k` positions (Jump Game VI) | larger `dp` | decreasing `dp` | the best previous |
| shortest subarray with sum `>= K` (negatives) | smaller prefix sum (more room) | increasing prefix sums | the best start |

**Worked derivation: Jump Game VI.** *From index 0 you may jump 1 to `k` steps forward; your score is the sum of the values you land on (including the first and last). Maximize the score at the last index.*

1. *Brute force (dynamic programming):* `dp[i] = nums[i] + max(dp[i−k .. i−1])`. Computing that max by scanning is `O(nk)`.
2. *That max is a sliding window maximum over `dp`.* An older `dp[j]` that is `<=` a newer `dp[j']` is useless: `j'` is reachable whenever `j` is (it is closer), and it is no worse.
3. *So keep a decreasing deque of indices of `dp`.*

```python
def max_result(nums, k):
    n = len(nums)
    dp = [0] * n
    dp[0] = nums[0]
    dq = deque([0])                                  # indices with decreasing dp
    for i in range(1, n):
        if dq[0] < i - k:
            dq.popleft()                             # too far back to jump from
        dp[i] = nums[i] + dp[dq[0]]                  # the best reachable previous score
        while dq and dp[dq[-1]] <= dp[i]:
            dq.pop()
        dq.append(i)
    return dp[-1]

assert max_result([1, -1, -2, 4, -7, 3], 2) == 7
assert max_result([10, -5, -2, 4, 0, 3], 3) == 17
assert max_result([1, -5, -20, 4, -1, 3, -6, -3], 2) == 0
```

#### 3.10 The families: how to set each one up

| Family | Structure | Example |
|---|---|---|
| **Plain queue** | `deque`: `append` + `popleft` | process tasks in order; BFS (Book 5) |
| **Queue with expiry** | front removal by time or count | Recent Calls, Hit Counter, Moving Average |
| **Monotonic deque (max/min)** | back removal by dominance, front removal by expiry | Sliding Window Max, Jump Game VI |
| **Two deques** | one for the max, one for the min | longest window with max − min ≤ limit |
| **Prefix sums + deque** | increasing prefix sums | shortest subarray with sum `>= K`, negatives allowed |
| **Circular buffer** | fixed array + head + count | Design Circular Queue |

```text
Oldest first?                                 → plain queue
Things expire after a time / count?          → queue with expiry
Max or min of a moving window?               → monotonic deque
Both max and min of a moving window?         → two monotonic deques
Window sums with NEGATIVE numbers?           → prefix sums + monotonic deque
```

#### 3.11 Reductions

**"Longest subarray where max − min ≤ limit"** is a **variable** sliding window (Book 2, Chapter 5) whose validity test needs the window's max and min. Two monotonic deques provide them in `O(1)`.

**"Shortest subarray with sum at least K" with negatives.** A window fails (Book 2, 5.8). With prefix sums `P`, a subarray `j..i−1` has sum `P[i] − P[j]`. For each `i` we want the **latest** `j` with `P[j] <= P[i] − K`. An earlier `j` with a **larger** prefix than a later `j'` is useless (the later one is closer and leaves more room). So keep prefix indices with **increasing** prefix sums; pop from the front while it satisfies the condition (record and discard: a later `i` would only give a longer subarray from it).

```python
def shortest_subarray(nums, k):
    prefix = [0]
    for x in nums:
        prefix.append(prefix[-1] + x)
    dq = deque()
    best = len(nums) + 1
    for i, p in enumerate(prefix):
        while dq and p - prefix[dq[0]] >= k:
            best = min(best, i - dq.popleft())       # the best this start can ever do
        while dq and prefix[dq[-1]] >= p:
            dq.pop()                                 # a larger, older prefix is never a better start
        dq.append(i)
    return -1 if best > len(nums) else best

assert shortest_subarray([1], 1) == 1
assert shortest_subarray([1, 2], 4) == -1
assert shortest_subarray([2, -1, 2], 3) == 3
assert shortest_subarray([84, -37, 32, 40, 95], 167) == 3
```

---

### Part C: Practice

#### 3.12 Worked problems, with the thinking written out

##### Problem 1: Moving Average from a Data Stream

**Think.** Keep the last `size` values in a queue and a running sum. When a value falls out of the window (front), subtract it.

```python
class MovingAverage:
    def __init__(self, size):
        self.size = size
        self.q = deque()
        self.total = 0

    def next(self, val):
        self.q.append(val)
        self.total += val
        if len(self.q) > self.size:
            self.total -= self.q.popleft()
        return self.total / len(self.q)

ma = MovingAverage(3)
assert [ma.next(v) for v in [1, 10, 3, 5]] == [1.0, 5.5, 14 / 3, 6.0]
```

##### Problem 2: Time Needed to Buy Tickets (simulation)

**Restate.** People stand in a queue; person `i` wants `tickets[i]` tickets. Each second, the front person buys one ticket and, if they need more, goes to the back. How many seconds until person `k` finishes?

**Think (simulate first).** A `deque` of `(index, remaining)` makes the simulation direct.

```python
def time_required_to_buy(tickets, k):
    q = deque(enumerate(tickets))
    seconds = 0
    while q:
        i, need = q.popleft()
        seconds += 1
        if need > 1:
            q.append((i, need - 1))                  # back to the end of the line
        elif i == k:
            return seconds
    return seconds

assert time_required_to_buy([2, 3, 2], 2) == 6
assert time_required_to_buy([5, 1, 1, 1], 0) == 8
```

**Then improve (count instead of simulate).** Person `j` before (or at) `k` buys `min(tickets[j], tickets[k])` tickets by the time `k` finishes; a person after `k` buys `min(tickets[j], tickets[k] − 1)`.

```python
def time_required_fast(tickets, k):
    t = tickets[k]
    return sum(min(x, t) if j <= k else min(x, t - 1) for j, x in enumerate(tickets))

assert time_required_fast([2, 3, 2], 2) == 6
assert time_required_fast([5, 1, 1, 1], 0) == 8
```

Simulation is a correct brute force; counting is the upgrade. Same lesson as every chapter.

##### Problem 3: Longest Continuous Subarray with Absolute Diff ≤ Limit

**Think.** Variable window, maximize (Book 2, Chapter 5). Valid when `max − min <= limit`. The state needs the window's max and min: two monotonic deques. When the window shrinks past the front of a deque, that front expires.

```python
def longest_subarray(nums, limit):
    max_q, min_q = deque(), deque()                  # indices; values decreasing / increasing
    left = best = 0
    for right, x in enumerate(nums):
        while max_q and nums[max_q[-1]] <= x:
            max_q.pop()
        max_q.append(right)
        while min_q and nums[min_q[-1]] >= x:
            min_q.pop()
        min_q.append(right)
        while nums[max_q[0]] - nums[min_q[0]] > limit:
            left += 1                                # shrink
            if max_q[0] < left:
                max_q.popleft()
            if min_q[0] < left:
                min_q.popleft()
        best = max(best, right - left + 1)
    return best

assert longest_subarray([8, 2, 4, 7], 4) == 2
assert longest_subarray([10, 1, 2, 4, 7, 2], 5) == 4
assert longest_subarray([4, 2, 2, 2, 4, 4, 2, 2], 0) == 3
```

##### Problem 4: Design Circular Queue (a fixed buffer)

**Think.** A fixed array of size `k`, the index of the front, and the count. The back is `(front + count) % k`. The `%` wraps around, so no item ever moves.

```python
class MyCircularQueue:
    def __init__(self, k):
        self.buf = [0] * k
        self.front = 0
        self.count = 0

    def en_queue(self, value):
        if self.count == len(self.buf):
            return False
        self.buf[(self.front + self.count) % len(self.buf)] = value
        self.count += 1
        return True

    def de_queue(self):
        if self.count == 0:
            return False
        self.front = (self.front + 1) % len(self.buf)
        self.count -= 1
        return True

    def get_front(self):
        return self.buf[self.front] if self.count else -1

    def get_rear(self):
        return self.buf[(self.front + self.count - 1) % len(self.buf)] if self.count else -1

cq = MyCircularQueue(3)
assert [cq.en_queue(v) for v in (1, 2, 3, 4)] == [True, True, True, False]
assert cq.get_rear() == 3
assert cq.de_queue() is True
assert cq.en_queue(4) is True
assert cq.get_rear() == 4 and cq.get_front() == 2
```

#### 3.13 Variations: what changes in a new problem

| Variation | What changes |
|---|---|
| Window minimum | increasing deque; remove `>=` from the back |
| Window max over a time window (not a count) | expire by timestamp instead of index |
| Best previous within `k` steps (DP) | the deque holds `dp` indices |
| Both max and min | two deques |
| Fixed-capacity queue | circular buffer with `%` |
| Stream of events, count recent | queue with expiry |

#### 3.14 Mistakes, with inputs that expose them

| Mistake | Failing input | What goes wrong |
|---|---|---|
| `list.pop(0)` in a loop | 10⁵ items | `O(n²)` |
| Storing values in the deque | `sliding_window_max([9, 1, 1, 1], 2)` | cannot tell that `9` expired |
| Expiry check off by one (`< i − k`) | `[9, 1, 1, 1]`, `k = 2` | reports 9 for window `[1, 1]` |
| Removing from the back with `<` and forgetting duplicates matter | (both `<` and `<=` work for max) | be deliberate: `<=` keeps the deque shorter |
| Recording before the first window is full | `i < k − 1` | outputs extra values |
| Reading `dq[0]` on an empty deque | after over-eager popping | `IndexError` |
| Indexing the middle of a deque | `dq[len(dq)//2]` in a loop | `O(n)` each time |

#### 3.15 Logic-building drills

**D1. Predict.** `sliding_window_max([4, 2, 12, 3], 2)`. Write the deque after each step.
**D2. Dominance.** For each problem, say what "older and no better" means: (a) window minimum; (b) for each day, the cheapest price in the last 7 days; (c) Jump Game VI.
**D3. Spot the bug.**

```python
def window_max_bad(nums, k):
    dq, out = deque(), []
    for i, x in enumerate(nums):
        while dq and nums[dq[-1]] <= x:
            dq.pop()
        dq.append(i)
        if i >= k - 1:
            out.append(nums[dq[0]])
    return out
```

What does it return for `[5, 1, 1]`, `k = 2`?
**D4. Rearrange** the sliding window maximum:

```text
A.         if dq[0] <= i - k:
B.             out.append(nums[dq[0]])
C.         while dq and nums[dq[-1]] <= x:
D.     for i, x in enumerate(nums):
E.             dq.popleft()
F.         dq.append(i)
G.             dq.pop()
H.         if i >= k - 1:
I.     dq, out = deque(), []
J. def window_max(nums, k):
K.     return out
```

*Answers.* D1. `i=0`: `[0]` (4). `i=1`: 2 does not dominate 4: `[0, 1]`; output 4. `i=2`: 12 removes 2 and 4: `[2]`; 0 expired anyway; output 12. `i=3`: `[2, 3]`; output 12. Result `[4, 12, 12]`. D2. (a) older and **not smaller**; (b) the same as (a) with a 7-day expiry; (c) older and with `dp` **not larger**. D3. It never expires the front: for `[5, 1, 1]` it returns `[5, 5]` instead of `[5, 1]`. D4. J, I, D, C, G, F, A, E, H, B, K.

#### 3.16 Exercises with answers

**Easy.** (1) *Implement Stack using Queues* (one queue; rotate after each push).
**Medium.** (2) *Design Hit Counter* (hits in the last 300 seconds). (3) *Sliding Window Minimum* (write it from the max version). (4) *Dota2 Senate* (two queues of indices).
**Hard.** (5) *Constrained Subsequence Sum* (like Jump Game VI, but you may skip the negative contributions: `dp[i] = nums[i] + max(0, best of the last k)`).

```python
# 1
class MyStack:
    def __init__(self):
        self.q = deque()

    def push(self, x):
        self.q.append(x)
        for _ in range(len(self.q) - 1):
            self.q.append(self.q.popleft())          # rotate so x is at the front

    def pop(self):
        return self.q.popleft()

    def top(self):
        return self.q[0]

    def empty(self):
        return not self.q

s = MyStack()
s.push(1); s.push(2)
assert s.top() == 2 and s.pop() == 2 and s.empty() is False

# 2
class HitCounter:
    def __init__(self):
        self.q = deque()

    def hit(self, t):
        self.q.append(t)

    def get_hits(self, t):
        while self.q and self.q[0] <= t - 300:
            self.q.popleft()
        return len(self.q)

hc = HitCounter()
for t in (1, 2, 3):
    hc.hit(t)
assert hc.get_hits(4) == 3
hc.hit(300)
assert hc.get_hits(300) == 4
assert hc.get_hits(301) == 3

# 3
def sliding_window_min(nums, k):
    dq, out = deque(), []
    for i, x in enumerate(nums):
        while dq and nums[dq[-1]] >= x:
            dq.pop()
        dq.append(i)
        if dq[0] <= i - k:
            dq.popleft()
        if i >= k - 1:
            out.append(nums[dq[0]])
    return out
assert sliding_window_min([1, 3, -1, -3, 5, 3, 6, 7], 3) == [-1, -3, -3, -3, 3, 3]

# 4: each senator bans the next opponent; the banned one is removed, the banner goes to the back
def predict_party_victory(senate):
    n = len(senate)
    radiant = deque(i for i, c in enumerate(senate) if c == "R")
    dire = deque(i for i, c in enumerate(senate) if c == "D")
    while radiant and dire:
        r, d = radiant.popleft(), dire.popleft()
        if r < d:
            radiant.append(r + n)                    # votes again in the next round
        else:
            dire.append(d + n)
    return "Radiant" if radiant else "Dire"
assert predict_party_victory("RD") == "Radiant"
assert predict_party_victory("RDD") == "Dire"

# 5
def constrained_subset_sum(nums, k):
    dp = nums[:]
    dq = deque()
    for i in range(len(nums)):
        if dq and dq[0] < i - k:
            dq.popleft()
        if dq:
            dp[i] = nums[i] + max(0, dp[dq[0]])
        while dq and dp[dq[-1]] <= dp[i]:
            dq.pop()
        dq.append(i)
    return max(dp)
assert constrained_subset_sum([10, 2, -10, 5, 20], 2) == 37
assert constrained_subset_sum([-1, -2, -3], 1) == -1
assert constrained_subset_sum([10, -2, -10, -5, 20], 2) == 23
```

#### 3.17 Interview questions

**Q: How do you implement a queue in Python?** `collections.deque` with `append` and `popleft`, both `O(1)`. A list's `pop(0)` is `O(n)`.

**Q: How do you find the maximum of every window of size `k` in `O(n)`?** A deque of indices with decreasing values: remove dominated items from the back, expired items from the front; the front is the max.

**Q: Why not a heap?** A heap works (with lazy deletion of expired items) in `O(n log n)`; the deque is `O(n)` because each index enters and leaves once.

**Q: Stack vs queue?** Stack: newest first (undo, nesting, DFS). Queue: oldest first (arrival order, BFS).

#### 3.18 The ladder: from basic to advanced

| Rung | Problem | New idea | The question that unlocks it |
|---|---|---|---|
| 1 | Implement a queue | `deque`, not `list.pop(0)` | "Which end do items leave from?" |
| 2 | Number of Recent Calls | expiry from the front | "When does an item stop counting?" |
| 3 | Moving Average | queue + running sum | "What leaves the window?" |
| 4 | Time to Buy Tickets | simulate, then count | "Can I count instead of simulate?" |
| 5 | Circular Queue | fixed buffer + `%` | "Can items stay where they are?" |
| 6 | Sliding Window Maximum | dominance from the back | "Which items can never win again?" |
| 7 | Longest Subarray with Limit | two deques inside a window | "How do I get max and min in `O(1)`?" |
| 8 | Jump Game VI | deque over DP values | "Is the DP max a window max?" |
| 9 | Shortest Subarray with Sum ≥ K | prefix sums + deque | "Which starts are never better?" |

#### 3.19 Pattern card and problem list

| Part | Content |
|---|---|
| **Signal** | arrival order; recent/expiring; window max/min; best within `k` steps |
| **Idea** | queue: oldest first. Monotonic deque: drop dominated items from the back, expired from the front |
| **Template** | `while dq and nums[dq[-1]] <= x: dq.pop(); dq.append(i); if dq[0] <= i - k: dq.popleft()` |
| **Invariant** | deque indices are in the window, values are monotonic, the front is the answer |
| **Traps** | `pop(0)`; storing values; expiry off by one; early output |

| Problem | Difficulty | Hint 1 | Hint 2 |
|---|---|---|---|
| Sliding Window Maximum | hard | Indices | Decreasing deque |
| Jump Game VI | medium | DP | Window max over `dp` |
| Shortest Subarray with Sum at Least K | hard | Prefix sums | Increasing deque |
| Longest Subarray with Limit | medium | Two deques | Variable window |
| Design Circular Deque | medium | Fixed buffer | `%` for both ends |
| Rotting Oranges | medium | Queue, level by level | Book 5 |

#### 3.20 Recall quiz (close the book)

1. Why is `list.pop(0)` slow, and what replaces it?
2. In sliding window maximum, why can an older, smaller item be thrown away?
3. Why must the deque store indices?
4. Where is the answer in the deque, and why?
5. Why is the whole algorithm `O(n)`?
6. How does Jump Game VI become a sliding window maximum?

#### 3.21 Recap

- **Queue:** first in, first out. Use `deque` (`append`, `popleft`). Never `list.pop(0)` in a loop.
- **Expiry:** old items leave from the front when they fall out of a time or count window.
- **Monotonic deque:** items leave the **back** when dominated (older and no better) and the **front** when expired. The front is the window's best. `O(n)`.
- **Design question:** *what makes an older item useless while a newer one is around?*
- Used inside windows (two deques), DP (best of the last `k`), and prefix sums with negatives.

---

## Chapter 4: Linked lists

**How to read this chapter.** Linked-list problems are not about clever ideas; they are about **not losing nodes**. **Part A** builds a linked list from nodes and arrows, and teaches the one discipline that prevents almost every bug: **draw the arrows, then change them in a safe order**. **Part B** gives five techniques (the dummy node, reversal, fast and slow pointers, gap pointers, and splitting and splicing) with *why* each works and *when* to use it. **Part C** is practice. Trees and graphs (Books 4 and 5) are nodes with more arrows; the habits from this chapter carry over directly.

---

### Part A: Understand the tool

#### 4.1 What problem does this solve?

An array keeps items in consecutive memory, so inserting in the middle shifts everything (`O(n)`). A **linked list** keeps each item in its own **node**, and each node holds an **arrow** (a reference) to the next node. To insert or remove, you only redirect arrows: `O(1)` once you are at the right place.

The price: there is no index arithmetic. To reach item `i` you must follow `i` arrows from the start (`O(n)`).

Interviewers use linked lists to test **pointer reasoning**: can you rearrange arrows without losing part of the list, creating a loop by accident, or dereferencing `None`?

In one sentence: *items joined by arrows; you change the structure by redirecting arrows, carefully, in the right order.*

#### 4.2 Try it first

Fifteen minutes, with a pencil. **Draw boxes and arrows.**

> **Warm-up A: Reverse a Linked List.** Turn `1 → 2 → 3 → None` into `3 → 2 → 1 → None`. Draw it after **every single** arrow change. What goes wrong if you change `1`'s arrow before remembering where it pointed?
>
> **Warm-up B: Middle of the List.** Find the middle node of `1 → 2 → 3 → 4 → 5` **in one pass**, without first counting the length.

#### 4.3 Building the idea from nothing

##### Step 1: Nodes and arrows

```python
class ListNode:
    def __init__(self, val=0, next=None):
        self.val = val
        self.next = next                     # the arrow to the next node (or None at the end)

a = ListNode(1)
b = ListNode(2)
c = ListNode(3)
a.next = b
b.next = c
head = a                                     # we only ever hold the first node: the HEAD
assert head.val == 1 and head.next.val == 2 and head.next.next.next is None
```

```text
head
 │
 ▼
┌───┬───┐   ┌───┬───┐   ┌───┬────┐
│ 1 │ ●─┼──►│ 2 │ ●─┼──►│ 3 │None│
└───┴───┘   └───┴───┘   └───┴────┘
```

Two helpers we will use throughout the chapter (converting from and to Python lists, for testing):

```python
def build_list(values):
    dummy = ListNode()
    tail = dummy
    for v in values:
        tail.next = ListNode(v)
        tail = tail.next
    return dummy.next

def to_list(head):
    out = []
    while head:
        out.append(head.val)
        head = head.next
    return out

assert to_list(build_list([1, 2, 3])) == [1, 2, 3]
assert build_list([]) is None and to_list(None) == []
```

##### Step 2: Walking

The basic move is `cur = cur.next`. The loop `while cur:` stops after the last node (when `cur` becomes `None`).

```python
def length(head):
    n = 0
    cur = head
    while cur:
        n += 1
        cur = cur.next
    return n

assert length(build_list([7, 8, 9])) == 3
assert length(None) == 0
```

**Two loop conditions, two meanings:**
- `while cur:` visits **every** node; afterwards `cur` is `None`.
- `while cur.next:` stops **at the last** node; afterwards `cur` is the tail (it fails on an empty list, so check `head` first).

##### Step 3: Inserting and deleting: redirect arrows

**Insert `X` after node `P`:**

```text
before:  P ──► Q                    1.  X.next = P.next      (X points at Q)
                                    2.  P.next = X           (P points at X)
after:   P ──► X ──► Q
```

**◆ Cover this. What happens if you do step 2 before step 1?** `P.next` now points at `X`, so step 1 makes `X.next = X`: a loop of one node, and `Q` (and everything after it) is lost. **Order matters: connect the new node first, then redirect the old arrow.**

**Delete the node after `P`:**

```text
before:  P ──► Q ──► R              P.next = P.next.next
after:   P ─────────► R             (Q is no longer reachable)
```

Deleting needs the **previous** node. That is the root of most linked-list difficulty: you often need to stop one step early.

##### Step 4: Reversing, drawn step by step (Warm-up A)

To reverse, every arrow must point backward. Walk with three names: `prev` (the reversed part), `cur` (the node being flipped), and `nxt` (a saved copy of where `cur` used to point).

```text
start:     prev = None    cur = 1 → 2 → 3 → None

step 1:    nxt = 2                     (SAVE where 1 pointed, before we cut it)
           1.next = None               (flip 1's arrow back to prev)
           prev = 1, cur = 2           None ← 1     2 → 3 → None

step 2:    nxt = 3
           2.next = 1
           prev = 2, cur = 3           None ← 1 ← 2     3 → None

step 3:    nxt = None
           3.next = 2
           prev = 3, cur = None        None ← 1 ← 2 ← 3

return prev (3)
```

**◆ Cover this. In step 1, what would happen without saving `nxt`?** After `1.next = None`, there is no arrow to `2` anywhere. The rest of the list is lost. **Save before you cut.**

```python
def reverse_list(head):
    prev, cur = None, head
    while cur:
        nxt = cur.next                       # 1. save the rest
        cur.next = prev                      # 2. flip the arrow
        prev = cur                           # 3. grow the reversed part
        cur = nxt                            # 4. move on
    return prev

assert to_list(reverse_list(build_list([1, 2, 3]))) == [3, 2, 1]
assert to_list(reverse_list(build_list([1]))) == [1]
assert reverse_list(None) is None
```

**Invariant.** At the top of each loop: `prev` is the head of the already-reversed part, `cur` is the head of the untouched part, and together they contain every node exactly once.

##### Step 5: Two runners (Warm-up B)

Start two pointers at the head. `slow` moves 1 step, `fast` moves 2 steps. When `fast` reaches the end, `slow` has gone half as far: the **middle**.

```text
1 → 2 → 3 → 4 → 5
s,f
    s       f                 after 1 move
        s           f         after 2 moves: fast is at the last node, stop
slow is at 3: the middle
```

```python
def middle_node(head):
    slow = fast = head
    while fast and fast.next:                # fast can take two steps
        slow = slow.next
        fast = fast.next.next
    return slow                              # for even length: the second of the two middles

assert middle_node(build_list([1, 2, 3, 4, 5])).val == 3
assert middle_node(build_list([1, 2, 3, 4, 5, 6])).val == 4
```

> **The idea in plain words.** A linked list is a chain of arrows. Change it by redirecting arrows in an order that never drops a reference you still need. Use two pointers moving at different speeds or with a gap to find positions in one pass.

**One picture.** A treasure hunt: each clue says where the next clue is. If you throw a clue away before reading it, the rest of the hunt is lost.

#### 4.4 The tool: the five techniques and their recipes

| Technique | Recipe | Use for |
|---|---|---|
| **Dummy node** | `dummy = ListNode(0, head)`; work from `dummy`; return `dummy.next` | any edit that may change the head |
| **Reversal** | `prev, cur = None, head`; save, flip, advance | reverse all or part of a list |
| **Fast and slow** | `slow` 1 step, `fast` 2 steps | middle, cycle, cycle start |
| **Gap pointers** | move `fast` `n` steps ahead, then move both | the `n`-th node from the end |
| **Split and splice** | cut with `x.next = None`; join with `tail.next = other` | reorder, merge, sort, rotate |

**The drawing discipline (do this for every problem):**
1. Draw 4 or 5 nodes with arrows.
2. Name every pointer you hold.
3. For each arrow change, ask: *after this line, can I still reach every node I need?*
4. Test with an **empty** list, **one** node, and **two** nodes.

#### 4.5 Why the dummy node works

**Problem: Remove Linked List Elements.** Remove every node with value `val`.

Without a dummy, the head is special: it has no previous node. If the first nodes are all `val`, you need a separate loop for them.

With a **dummy** node in front of the head, **every** real node has a previous node. One loop handles all cases.

```python
def remove_elements(head, val):
    dummy = ListNode(0, head)
    prev = dummy
    while prev.next:
        if prev.next.val == val:
            prev.next = prev.next.next       # delete: skip over it (do not move prev)
        else:
            prev = prev.next                 # keep: move on
    return dummy.next                        # the head may have changed

assert to_list(remove_elements(build_list([1, 2, 6, 3, 4, 5, 6]), 6)) == [1, 2, 3, 4, 5]
assert to_list(remove_elements(build_list([7, 7, 7]), 7)) == []
assert remove_elements(None, 1) is None
```

**Why `prev` does not move after a deletion:** the new `prev.next` has not been checked yet (it may also be `val`). Moving would skip it.

#### 4.6 What it costs

| Operation | Singly linked list | Array (Python list) |
|---|---|---|
| access item `i` | `O(i)` | `O(1)` |
| insert / delete **after a node you hold** | `O(1)` | `O(n)` (shift) |
| insert at the front | `O(1)` | `O(n)` |
| find a value | `O(n)` | `O(n)` |
| extra memory | one arrow per node | none |

Most linked-list algorithms are `O(n)` time and `O(1)` extra space, because they rearrange existing nodes instead of copying.

---

### Part B: Use the tool

#### 4.7 When to use it: three questions

1. **Am I given a linked list** (a `head` node), or do I need `O(1)` insert/delete at known positions (an LRU cache, Chapter 8)?
2. **Does the answer depend on positions I cannot index** (middle, `n`-th from the end, where two lists meet, where a cycle starts)? → two pointers with different speeds or a gap.
3. **Do I need to rearrange order** (reverse, reorder, merge, rotate, partition)? → reversal and split/splice, with a dummy.

**Words that point to it:** "head", "node", "next", "reverse", "middle", "cycle", "nth from the end", "merge two sorted lists", "reorder", "intersection", "palindrome list", "remove", "rotate".

#### 4.8 When NOT to use it (and what to use instead)

| Situation | Why it is wrong | Use instead |
|---|---|---|
| You need random access by index | each access walks the list | an array |
| You are given a list of values (not nodes) | building nodes adds work for nothing | array techniques (Book 2) |
| Sorting values | node manipulation is slower than `sorted` | `sorted` (unless you must sort the nodes in place) |
| You are tempted to copy all values into a Python list | it works, but uses `O(n)` space | often fine for a first solution; say the trade-off |

**A good brute force:** copy the values into a Python list, solve with array tools, and rebuild. It is correct, simple, and uses `O(n)` extra space. Mention it, then do the in-place version if asked for `O(1)` space.

#### 4.9 Choosing the technique (the key skill)

Ask:

> **"Can the head change?" → dummy. "Do I need a position measured from the end or the middle?" → two pointers. "Must arrows point the other way?" → reversal. "Do I need two pieces?" → split, then splice."**

**Worked derivation: Remove Nth Node From End.** *Remove the `n`-th node from the end, in one pass.*

1. *Two passes is easy:* count the length `L`, then remove node `L − n`.
2. *One pass:* if a pointer `fast` is exactly `n` nodes **ahead** of `slow`, then when `fast` reaches the end, `slow` is `n` nodes from the end.
3. *But deleting needs the node **before** the target.* So keep a gap of `n + 1` (start both at a dummy and move `fast` `n + 1` steps first).
4. *The head may be removed* (when `n` equals the length) → the dummy handles it.

```text
dummy → 1 → 2 → 3 → 4 → 5 → None,   n = 2

move fast n+1 = 3 steps:   slow = dummy,  fast = 3
move both until fast is None:
   slow = 1, fast = 4
   slow = 2, fast = 5
   slow = 3, fast = None     → slow.next (4) is the 2nd from the end: remove it
```

```python
def remove_nth_from_end(head, n):
    dummy = ListNode(0, head)
    slow = fast = dummy
    for _ in range(n + 1):
        fast = fast.next                     # open a gap of n + 1
    while fast:
        slow = slow.next
        fast = fast.next
    slow.next = slow.next.next               # slow is just before the target
    return dummy.next

assert to_list(remove_nth_from_end(build_list([1, 2, 3, 4, 5]), 2)) == [1, 2, 3, 5]
assert to_list(remove_nth_from_end(build_list([1]), 1)) == []
assert to_list(remove_nth_from_end(build_list([1, 2]), 2)) == [2]
```

**Worked derivation: Linked List Cycle, and where the cycle starts.**

1. *Is there a cycle?* Without one, `fast` reaches `None`. With one, both runners end up going around the loop; `fast` gains one node per step on `slow`, so it **must** land on `slow` eventually (it cannot jump over it, because the gap shrinks by exactly one each step).
2. *Where does it start?* Let `a` = the number of steps from the head to the cycle's start, and `c` = the cycle's length. When they meet, `slow` has walked `s` steps and `fast` `2s`. The extra `s` steps that `fast` walked are whole laps: `s` is a multiple of `c`.
3. Now put one pointer back at the head and move **both one step at a time**. After `a` steps, the head pointer is at the cycle's start. The other pointer has walked `s + a` steps in total. Since `s` is whole laps, being `s + a` steps from the head is the same as being `a` steps from the head: also the cycle's start. They meet there.

```python
def has_cycle(head):
    slow = fast = head
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
        if slow is fast:                     # compare NODES with `is`, not values
            return True
    return False

def detect_cycle(head):
    slow = fast = head
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
        if slow is fast:
            p = head
            while p is not slow:
                p = p.next
                slow = slow.next
            return p
    return None

loop = build_list([3, 2, 0, -4])
start = loop.next                            # the node with value 2
loop.next.next.next.next = start             # -4 points back to 2
assert has_cycle(loop) is True
assert detect_cycle(loop) is start
assert has_cycle(build_list([1, 2, 3])) is False
assert detect_cycle(build_list([1])) is None
```

**Note:** compare nodes with `is` (same object), not `==` and not by value: two different nodes can hold the same value.

#### 4.10 The families: how to set each one up

| Family | Pointers | Example |
|---|---|---|
| **Build / filter** | `dummy`, `tail` (or `prev`) | Merge Two Sorted Lists, Remove Elements, Partition List |
| **Reverse** | `prev`, `cur`, `nxt` | Reverse List, Reverse Between, Reverse in k-Groups |
| **Fast and slow** | `slow`, `fast` | Middle, Cycle, Cycle start, Happy Number |
| **Gap** | `slow`, `fast` with a lead of `n` | Nth From End, Rotate List |
| **Split + reverse + splice** | middle, then reverse the second half | Palindrome List, Reorder List |
| **Two lists** | one pointer per list | Merge, Add Two Numbers, Intersection |

```text
May the head change?                 → add a dummy node (almost always safe to add)
A position from the end / middle?    → gap pointers / fast and slow
Arrows must point backward?          → reversal (save, flip, advance)
Compare the two halves?              → find the middle, reverse the second half
Two input lists?                     → one pointer each, a dummy for the output
```

#### 4.11 Reductions: combining techniques

Many "hard-looking" list problems are two or three techniques in a row.

| Problem | = |
|---|---|
| Palindrome Linked List | middle + reverse the second half + compare |
| Reorder List (`1→n→2→n−1→…`) | middle + reverse the second half + interleave |
| Sort List | middle (split) + recursion + merge |
| Reverse Nodes in k-Group | count `k` + reverse a part + splice back |
| Rotate List | length + make a ring + cut at the right place |

---

### Part C: Practice

#### 4.12 Worked problems, with the thinking written out

##### Problem 1: Merge Two Sorted Lists

**Think.** Build a new chain by splicing existing nodes. A dummy gives the output a fixed starting point; `tail` is where the next node goes. Take the smaller head each time; when one list runs out, attach the rest of the other in one step.

```python
def merge_two_lists(a, b):
    dummy = ListNode()
    tail = dummy
    while a and b:
        if a.val <= b.val:
            tail.next, a = a, a.next
        else:
            tail.next, b = b, b.next
        tail = tail.next
    tail.next = a or b                       # the leftover is already sorted
    return dummy.next

assert to_list(merge_two_lists(build_list([1, 2, 4]), build_list([1, 3, 4]))) == [1, 1, 2, 3, 4, 4]
assert to_list(merge_two_lists(None, build_list([0]))) == [0]
assert merge_two_lists(None, None) is None
```

**About `tail.next, a = a, a.next`:** Python evaluates the right side first (`a` and `a.next` with the **old** `a`), then assigns. So `tail.next` gets the current node and `a` moves on. Writing it as two lines in the wrong order would lose the node.

##### Problem 2: Palindrome Linked List

**Think.** A palindrome reads the same from both ends, but we cannot walk backward. So **make** the second half walk backward: find the middle, reverse the second half, compare the halves.

```python
def is_palindrome_list(head):
    if not head or not head.next:
        return True
    slow = fast = head
    while fast.next and fast.next.next:      # slow stops at the END of the first half
        slow = slow.next
        fast = fast.next.next
    second = reverse_list(slow.next)
    p, q, ok = head, second, True
    while q:
        if p.val != q.val:
            ok = False
            break
        p, q = p.next, q.next
    slow.next = reverse_list(second)         # restore the list for the caller
    return ok

h = build_list([1, 2, 2, 1])
assert is_palindrome_list(h) is True and to_list(h) == [1, 2, 2, 1]
assert is_palindrome_list(build_list([1, 2, 3, 2, 1])) is True
assert is_palindrome_list(build_list([1, 2])) is False
```

**Why `while fast.next and fast.next.next`** (not `while fast and fast.next`)? We want `slow` to stop at the **last node of the first half**, so that `slow.next` is the start of the second half. For `1 2 2 1`, `slow` stops at the first `2`.

##### Problem 3: Reorder List

**Restate.** `L0 → L1 → … → Ln` becomes `L0 → Ln → L1 → Ln−1 → …`, in place.

**Think.** Middle, reverse the second half, then **interleave** the two halves. In the interleave, save both `next` arrows before changing anything.

```python
def reorder_list(head):
    if not head or not head.next:
        return
    slow = fast = head
    while fast.next and fast.next.next:
        slow = slow.next
        fast = fast.next.next
    second = reverse_list(slow.next)
    slow.next = None                         # CUT: otherwise the first half still points into the second
    first = head
    while second:
        f_next, s_next = first.next, second.next      # save both
        first.next = second
        second.next = f_next
        first, second = f_next, s_next

h = build_list([1, 2, 3, 4])
reorder_list(h)
assert to_list(h) == [1, 4, 2, 3]
h = build_list([1, 2, 3, 4, 5])
reorder_list(h)
assert to_list(h) == [1, 5, 2, 4, 3]
```

```text
1 2 3 4 5      middle: slow at 3
first half: 1 2 3     second half (reversed): 5 4
interleave: 1 5 2 4 3
```

##### Problem 4: Add Two Numbers

**Restate.** Two non-negative numbers are stored with digits in **reverse** order (`342` is `2 → 4 → 3`). Return their sum in the same form.

**Think.** School addition from the least significant digit, which is already first. Dummy for the output; continue while either list or the carry remains.

```python
def add_two_numbers(l1, l2):
    dummy = ListNode()
    tail = dummy
    carry = 0
    while l1 or l2 or carry:
        total = carry
        if l1:
            total += l1.val
            l1 = l1.next
        if l2:
            total += l2.val
            l2 = l2.next
        tail.next = ListNode(total % 10)
        tail = tail.next
        carry = total // 10
    return dummy.next

assert to_list(add_two_numbers(build_list([2, 4, 3]), build_list([5, 6, 4]))) == [7, 0, 8]
assert to_list(add_two_numbers(build_list([9, 9, 9]), build_list([1]))) == [0, 0, 0, 1]
assert to_list(add_two_numbers(build_list([0]), build_list([0]))) == [0]
```

##### Problem 5: Intersection of Two Linked Lists

**Restate.** Two lists may merge into a shared tail. Return the first shared node, or `None`.

**Think.** The lists may have different lengths before they meet. If pointer `a` walks list A then list B, and pointer `b` walks list B then list A, both walk `len(A) + len(B)` steps in total, so they arrive at the shared part **at the same time** (or both reach `None` together).

```python
def get_intersection(head_a, head_b):
    a, b = head_a, head_b
    while a is not b:
        a = a.next if a else head_b
        b = b.next if b else head_a
    return a

shared = build_list([8, 4, 5])
x = build_list([4, 1])
x.next.next = shared
y = build_list([5, 6, 1])
y.next.next.next = shared
assert get_intersection(x, y) is shared
assert get_intersection(build_list([1]), build_list([2])) is None
```

##### Problem 6: Reverse Linked List II (reverse a middle part)

**Restate.** Reverse the nodes from position `left` to `right` (1-based), in one pass.

**Think.** Walk to the node **before** position `left` (a dummy handles `left = 1`). Then repeatedly take the node after the reversed block's current tail and move it to the front of the block ("front insertion").

```python
def reverse_between(head, left, right):
    dummy = ListNode(0, head)
    before = dummy
    for _ in range(left - 1):
        before = before.next                 # the node just before the part to reverse
    tail = before.next                       # becomes the tail of the reversed part
    for _ in range(right - left):
        moving = tail.next                   # the next node to bring to the front
        tail.next = moving.next
        moving.next = before.next
        before.next = moving
    return dummy.next

assert to_list(reverse_between(build_list([1, 2, 3, 4, 5]), 2, 4)) == [1, 4, 3, 2, 5]
assert to_list(reverse_between(build_list([5]), 1, 1)) == [5]
assert to_list(reverse_between(build_list([3, 5]), 1, 2)) == [5, 3]
```

```text
before=1, tail=2:   1 → 2 → 3 → 4 → 5
move 3 to front:    1 → 3 → 2 → 4 → 5
move 4 to front:    1 → 4 → 3 → 2 → 5
```

#### 4.13 Variations: what changes in a new problem

| Variation | What changes |
|---|---|
| Remove duplicates (keep one) from a sorted list | compare `cur` with `cur.next`; skip equal |
| Remove **all** nodes that have duplicates | dummy + skip whole runs |
| Partition around `x` | two dummies (less, rest), then join |
| Rotate right by `k` | length, `k %= length`, make a ring, cut |
| Odd/even positions | two chains; join odd tail to even head |
| Doubly linked list | update `prev` too: four arrow changes per insertion |

```python
def partition(head, x):
    less, rest = ListNode(), ListNode()
    lt, rt = less, rest
    while head:
        if head.val < x:
            lt.next = head
            lt = lt.next
        else:
            rt.next = head
            rt = rt.next
        head = head.next
    rt.next = None                           # cut: the old next may point back into the list
    lt.next = rest.next
    return less.next

assert to_list(partition(build_list([1, 4, 3, 2, 5, 2]), 3)) == [1, 2, 2, 4, 3, 5]

def rotate_right(head, k):
    if not head or not head.next:
        return head
    n, tail = 1, head
    while tail.next:
        tail = tail.next
        n += 1
    k %= n
    if k == 0:
        return head
    tail.next = head                         # make a ring
    new_tail = head
    for _ in range(n - k - 1):
        new_tail = new_tail.next
    new_head = new_tail.next
    new_tail.next = None                     # cut the ring
    return new_head

assert to_list(rotate_right(build_list([1, 2, 3, 4, 5]), 2)) == [4, 5, 1, 2, 3]
assert to_list(rotate_right(build_list([0, 1, 2]), 4)) == [2, 0, 1]
```

#### 4.14 Mistakes, with inputs that expose them

| Mistake | Failing input | What goes wrong |
|---|---|---|
| Changing `cur.next` before saving it | reverse `1 → 2 → 3` | the rest of the list is lost |
| Insert in the wrong order (`P.next = X` first) | any insertion | `X.next = X`: a one-node loop |
| No dummy when the head can change | remove `[7, 7, 7]` value 7 | special cases, or the head is returned wrongly |
| `fast.next.next` without checking `fast.next` | middle of `[1, 2]` | `AttributeError: 'NoneType'` |
| Forgetting to cut (`x.next = None`) | Reorder List, Partition | a cycle; `to_list` never ends |
| Moving `prev` after a deletion | remove `[1, 6, 6]` value 6 | the second 6 survives |
| Comparing nodes with `==` or by value | intersection with equal values in both lists | reports a false meeting point |
| Off-by-one gap (`n` instead of `n + 1`) | Remove Nth From End | removes the wrong node |

#### 4.15 Logic-building drills

**D1. Draw and predict.** After `reverse_between(build_list([1, 2, 3, 4]), 1, 3)`, what is the list?
**D2. Choose the technique.** (a) Delete the middle node. (b) Check whether a list's values form a palindrome using `O(1)` extra space. (c) Swap every two adjacent nodes. (d) Split a list into `k` parts of nearly equal size.
**D3. Spot the bug.**

```python
def reverse_bad(head):
    prev, cur = None, head
    while cur:
        cur.next = prev
        prev = cur
        cur = cur.next
    return prev
```

**D4. Rearrange** to build `merge_two_lists`:

```text
A.     tail.next = a or b
B.         tail = tail.next
C.     dummy = ListNode(); tail = dummy
D.         if a.val <= b.val:
E.     return dummy.next
F.             tail.next, a = a, a.next
G.     while a and b:
H.         else:
I.             tail.next, b = b, b.next
J. def merge_two_lists(a, b):
```

*Answers.* D1. `[3, 2, 1, 4]`. D2. (a) Fast and slow with `slow` stopping one before the middle (start `fast` one step ahead), then `slow.next = slow.next.next`. (b) Middle + reverse the second half + compare (Problem 2). (c) A dummy and three pointers per pair: `prev → a → b → rest` becomes `prev → b → a → rest`. (d) Count the length; part sizes are `n // k` plus one extra for the first `n % k` parts; cut with `x.next = None`. D3. `cur = cur.next` runs **after** `cur.next = prev`, so `cur` moves to `prev` (backward): after the first step `cur` is `None` and the loop ends, returning just the old head. The next node was never saved. D4. J, C, G, D, F, H, I, B, A, E.

#### 4.16 Exercises with answers

**Easy.** (1) *Remove Duplicates from Sorted List.* (2) *Delete Node in a Linked List* (you are given only the node to delete, not the head; it is not the tail).
**Medium.** (3) *Swap Nodes in Pairs.* (4) *Remove Duplicates from Sorted List II* (remove every value that appears more than once). (5) *Copy List with Random Pointer* (each node also has a `random` arrow).
**Hard.** (6) *Reverse Nodes in k-Group.*

```python
# 1
def delete_duplicates(head):
    cur = head
    while cur and cur.next:
        if cur.val == cur.next.val:
            cur.next = cur.next.next
        else:
            cur = cur.next
    return head
assert to_list(delete_duplicates(build_list([1, 1, 2, 3, 3]))) == [1, 2, 3]

# 2: copy the next node's value into this node, then skip the next node
def delete_node(node):
    node.val = node.next.val
    node.next = node.next.next
h = build_list([4, 5, 1, 9])
delete_node(h.next)                          # delete the node with value 5
assert to_list(h) == [4, 1, 9]

# 3
def swap_pairs(head):
    dummy = ListNode(0, head)
    prev = dummy
    while prev.next and prev.next.next:
        a, b = prev.next, prev.next.next
        a.next = b.next                      # a now points past the pair
        b.next = a                           # b points back to a
        prev.next = b                        # the previous part points to b
        prev = a                             # a is the tail of this pair
    return dummy.next
assert to_list(swap_pairs(build_list([1, 2, 3, 4]))) == [2, 1, 4, 3]
assert to_list(swap_pairs(build_list([1, 2, 3]))) == [2, 1, 3]

# 4
def delete_all_duplicates(head):
    dummy = ListNode(0, head)
    prev = dummy
    while prev.next:
        cur = prev.next
        if cur.next and cur.next.val == cur.val:
            v = cur.val
            while cur and cur.val == v:
                cur = cur.next               # skip the whole run
            prev.next = cur
        else:
            prev = cur
    return dummy.next
assert to_list(delete_all_duplicates(build_list([1, 2, 3, 3, 4, 4, 5]))) == [1, 2, 5]
assert to_list(delete_all_duplicates(build_list([1, 1, 1, 2, 3]))) == [2, 3]

# 5
class RNode:
    def __init__(self, val, next=None, random=None):
        self.val, self.next, self.random = val, next, random

def copy_random_list(head):
    clone = {None: None}                     # old node -> new node
    cur = head
    while cur:
        clone[cur] = RNode(cur.val)
        cur = cur.next
    cur = head
    while cur:
        clone[cur].next = clone[cur.next]
        clone[cur].random = clone[cur.random]
        cur = cur.next
    return clone[head]

n1, n2 = RNode(7), RNode(13)
n1.next, n2.random = n2, n1
c = copy_random_list(n1)
assert c is not n1 and c.val == 7 and c.next.val == 13 and c.next.random is c

# 6
def reverse_k_group(head, k):
    dummy = ListNode(0, head)
    group_prev = dummy
    while True:
        kth = group_prev
        for _ in range(k):
            kth = kth.next
            if not kth:
                return dummy.next            # fewer than k nodes left: leave them
        group_next = kth.next
        prev, cur = group_next, group_prev.next
        while cur is not group_next:          # reverse this group; its tail points to group_next
            nxt = cur.next
            cur.next = prev
            prev, cur = cur, nxt
        old_first = group_prev.next          # it is now the last node of the group
        group_prev.next = kth
        group_prev = old_first
assert to_list(reverse_k_group(build_list([1, 2, 3, 4, 5]), 2)) == [2, 1, 4, 3, 5]
assert to_list(reverse_k_group(build_list([1, 2, 3, 4, 5]), 3)) == [3, 2, 1, 4, 5]
```

#### 4.17 Interview questions

**Q: Array vs linked list?** Array: `O(1)` indexing, cache-friendly, `O(n)` middle insertion. Linked list: `O(1)` insertion or deletion at a node you hold, `O(n)` indexing, extra memory for arrows.

**Q: Why use a dummy node?** It gives the head a predecessor, so insertions and deletions at the head need no special case.

**Q: How do you detect a cycle in `O(1)` space?** Floyd's fast and slow pointers: they meet if and only if there is a cycle. A set of visited nodes also works in `O(n)` space.

**Q: How do you find where the cycle starts?** After they meet, move one pointer to the head and step both one at a time; they meet at the start (the meeting point is a whole number of laps from the head's distance).

**Q: How would you reverse a list recursively?** Reverse the rest, then make the next node point back: `rest = reverse(head.next); head.next.next = head; head.next = None; return rest`. It uses `O(n)` stack space.

#### 4.18 The ladder: from basic to advanced

| Rung | Problem | New idea | The question that unlocks it |
|---|---|---|---|
| 1 | Length / print a list | walk with `cur = cur.next` | "When does the walk stop?" |
| 2 | Remove Duplicates (sorted) | skip with `cur.next = cur.next.next` | "Which node do I need to stand on?" |
| 3 | Remove Elements | dummy node | "Can the head change?" |
| 4 | Merge Two Sorted Lists | dummy + tail splicing | "Where does the next node go?" |
| 5 | Reverse List | save, flip, advance | "What must I save before cutting?" |
| 6 | Middle of the List | fast and slow | "How far has the slow runner gone?" |
| 7 | Remove Nth From End | gap of `n + 1` | "How do I stop one before the target?" |
| 8 | Linked List Cycle II | meet, then restart from the head | "Why do they meet at the start?" |
| 9 | Palindrome / Reorder List | middle + reverse + compare/interleave | "Can I make the second half walk backward?" |
| 10 | Reverse Nodes in k-Group | count, reverse a part, splice | "What are the group's new head and tail?" |

#### 4.19 Pattern card and problem list

| Part | Content |
|---|---|
| **Signal** | `head`, `next`; reverse, middle, cycle, nth from end, merge, reorder |
| **Idea** | rearrange by redirecting arrows; locate positions with two pointers |
| **Template** | `prev, cur = None, head; while cur: nxt = cur.next; cur.next = prev; prev, cur = cur, nxt` |
| **Invariant** | every node remains reachable from some pointer you hold |
| **Traps** | cutting before saving; no dummy; `None.next`; forgetting to cut; `==` on nodes |

| Problem | Difficulty | Hint 1 | Hint 2 |
|---|---|---|---|
| Reverse Linked List II | medium | Walk to the node before `left` | Front insertion |
| Sort List | medium | Split at the middle | Merge (Chapter 7) |
| Copy List with Random Pointer | medium | Map old → new | Two passes |
| Swap Nodes in Pairs | medium | Dummy | Three pointers per pair |
| Linked List Cycle II | medium | Meet | Restart from the head |
| Merge k Sorted Lists | hard | A heap of heads | Book 4 |

#### 4.20 Recall quiz (close the book)

1. State the four steps of the reversal loop and the invariant.
2. In what order do you change arrows when inserting a node after `P`, and why?
3. What problem does the dummy node solve?
4. Why must fast and slow pointers meet if there is a cycle?
5. Explain why restarting from the head finds the cycle's start.
6. Why do Palindrome List and Reorder List need `while fast.next and fast.next.next`?
7. Why cut with `x.next = None` before splicing halves?

#### 4.21 Recap

- A **linked list** is nodes and arrows. Indexing is `O(n)`; changing arrows at a known node is `O(1)`.
- **Draw it. Save before you cut. Test empty, one and two nodes.**
- **Five techniques:** dummy node; reversal (save, flip, advance); fast and slow (middle, cycle, cycle start); gap pointers (nth from the end); split and splice (reorder, merge, sort, rotate).
- Compare nodes with `is`. Cut before you splice.

---

## Chapter 5: Recursion

**How to read this chapter.** Recursion feels like magic until you see two things: **what the computer actually does** (a stack of paused calls), and **how to think so you never have to trace that stack in your head** (the "leap of faith"). **Part A** builds both. **Part B** gives the design recipe and the four shapes of recursion (linear, divide and conquer, branching, and recursion over nested data), plus how to cost each one by drawing its call tree. **Part C** is practice. Trees (Book 4), backtracking (Book 5) and dynamic programming (Book 6) are all built on this chapter. If it does not feel natural yet, do the drills twice.

---

### Part A: Understand the tool

#### 5.1 What problem does this solve?

Some problems are made of **smaller copies of themselves**:

- A folder contains files and **folders**.
- A nested list contains numbers and **nested lists**.
- `x¹⁰` is `x⁵ × x⁵`, and `x⁵` is `x² × x² × x`.
- "All subsets of `[1, 2, 3]`" = all subsets of `[2, 3]`, each with or without `1`.

Writing these with plain loops is awkward: how many nested loops do you need for a structure of unknown depth? **Recursion** lets a function solve a problem by **calling itself on a smaller copy** and combining the answer.

In one sentence: *solve the smallest case directly; for anything bigger, trust the function to solve a smaller copy, and build your answer from that.*

#### 5.2 Try it first

Fifteen minutes, with a pencil.

> **Warm-up A.** Write `total(nums)` that adds a list **without any loop**, using only: "the total of a list is its first item plus the total of the rest." What is the total of an empty list?
>
> **Warm-up B: Power.** Compute `2¹⁰` using as few multiplications as you can. How many do you need? Can you describe a rule that works for any `n`?

#### 5.3 Building the idea from nothing

##### Step 1: Define the problem in terms of a smaller copy

Warm-up A in words:

- The total of `[]` is `0`. *(This needs no further thought: the **base case**.)*
- The total of `[x, ...rest]` is `x + total(rest)`. *(The **recursive case**: a smaller copy.)*

```python
def total(nums):
    if not nums:                             # base case
        return 0
    return nums[0] + total(nums[1:])         # recursive case: a smaller list

assert total([3, 1, 4]) == 8
assert total([]) == 0
```

(Slicing `nums[1:]` copies the list each time, which makes this `O(n²)`. Section 5.4 fixes that by passing an index. Here we only care about the shape.)

##### Step 2: What the computer actually does: a stack of paused calls

When `total([3, 1, 4])` runs, it cannot finish until `total([1, 4])` returns. So it **pauses** and waits. The paused calls stack up, then the answers come back **in reverse order**.

```text
call total([3,1,4])   → needs 3 + total([1,4])        ┐ paused
  call total([1,4])   → needs 1 + total([4])          │ paused
    call total([4])   → needs 4 + total([])           │ paused
      call total([])  → base case: returns 0          ┘
    total([4])   returns 4 + 0 = 4
  total([1,4])   returns 1 + 4 = 5
total([3,1,4])   returns 3 + 5 = 8
```

This stack of paused calls is the **call stack**. It is a real stack (Chapter 1): the most recent call finishes first. Each paused call uses memory, so **the depth of the recursion is its space cost**. Python stops at a depth of about 1,000 with `RecursionError`.

| call | waiting for | returns |
|---|---|---|
| total([3, 1, 4]) | total([1, 4]) | 3 + 5 = 8 |
| total([1, 4]) | total([4]) | 1 + 4 = 5 |
| total([4]) | total([]) | 4 + 0 = 4 |
| total([]) | nothing | 0 |

##### Step 3: The leap of faith

Tracing every call is fine for tiny examples and impossible for big ones. Experts reason differently:

> **"Assume the function already works for every smaller input. Is my answer correct for this input?"**

For `total`: *assume* `total(rest)` returns the correct total of `rest`. Then `nums[0] + total(rest)` is clearly the total of `nums`. And the base case is correct. That is the whole argument.

**◆ Cover this. Why is it safe to "assume the function works" while writing the function?** Because each call is on a **smaller** input, and the smallest input is handled directly. So the correctness spreads upward: the base case is right; therefore inputs one size bigger are right; therefore the next size is right; and so on. (This is proof by **induction**.)

**One picture.** Russian nesting dolls. To count the dolls, open the outer one and say "one, plus however many are inside". You do not need to know how the inside counting works, only that it does and that the smallest doll has nothing inside.

##### Step 4: Getting smaller fast: power in `O(log n)` (Warm-up B)

Multiplying `2` ten times takes 9 multiplications. Use the structure instead:

- `x¹⁰ = (x⁵)²`, and `x⁵ = x × (x²)²`, and `x² = (x¹)²`.
- In general: if `n` is even, `xⁿ = (x^(n/2))²`; if odd, `xⁿ = x × (x^(n//2))²`.

Each call **halves** `n`, so there are about `log₂ n` calls.

```python
def power(x, n):
    if n < 0:
        return 1 / power(x, -n)
    if n == 0:
        return 1
    half = power(x, n // 2)                  # compute the smaller copy ONCE
    return half * half if n % 2 == 0 else half * half * x

assert power(2, 10) == 1024
assert power(3, 5) == 243
assert power(2, -2) == 0.25
assert power(5, 0) == 1
```

```text
power(2,10) → half = power(2,5)
  power(2,5) → half = power(2,2)
    power(2,2) → half = power(2,1)
      power(2,1) → half = power(2,0) = 1 → 1·1·2 = 2
    → 2·2 = 4
  → 4·4·2 = 32
→ 32·32 = 1024
```

**◆ Cover this. What if you wrote `power(x, n // 2) * power(x, n // 2)`?** Each call would make **two** calls, and the number of calls would double at every level: `1 + 2 + 4 + ... + n ≈ 2n` calls. The halving would be wasted. **Call the smaller problem once and reuse the result.**

#### 5.4 The tool: the recipe

**The four questions** (answer them in writing before you code):

| Question | `total` | `power` |
|---|---|---|
| 1. **What exactly does `f(args)` return?** | the sum of `nums[i:]` | `x ** n` |
| 2. **What is the smallest input, and its answer?** | `i == len(nums)` → 0 | `n == 0` → 1 |
| 3. **How do I get a smaller copy?** | `i + 1` | `n // 2` |
| 4. **How do I build my answer from the smaller answer(s)?** | `nums[i] + f(i + 1)` | square it, times `x` if odd |

**Pass indices, not slices.** `nums[1:]` copies the list on every call. Pass a position instead.

```python
def total_index(nums, i=0):
    if i == len(nums):
        return 0
    return nums[i] + total_index(nums, i + 1)

assert total_index([3, 1, 4]) == 8
assert total_index([]) == 0
```

**Helper functions.** Often the public function has the "nice" signature and an inner helper carries the extra arguments (index, partial result, accumulator).

```python
def reverse_string(s):
    def go(i):
        if i < 0:
            return ""
        return s[i] + go(i - 1)
    return go(len(s) - 1)

assert reverse_string("abc") == "cba"
assert reverse_string("") == ""
```

#### 5.5 Why it is correct

**Recipe for a correctness argument (induction):**
1. *Base case:* the function returns the right answer for the smallest inputs.
2. *Step:* if the function returns the right answer for every input smaller than `x`, then it returns the right answer for `x`.
3. *Progress:* every recursive call is on a strictly smaller input, and "smaller" cannot go on forever (it reaches a base case).

If any of the three fails, the function is wrong: a wrong base case gives wrong answers everywhere; a wrong step gives wrong answers for bigger inputs; no progress gives `RecursionError`.

#### 5.6 What it costs: draw the call tree

**Time = (number of calls) × (work per call, not counting the recursive calls).**
**Space = the maximum depth** (plus any data you build).

| Shape | Calls per call | Size goes | Call tree | Time | Depth (space) |
|---|---|---|---|---|---|
| linear | 1 | `n → n − 1` | a chain of `n` | `O(n)` × work | `O(n)` |
| halving | 1 | `n → n / 2` | a chain of `log n` | `O(log n)` × work | `O(log n)` |
| divide and conquer | 2 | `n → n / 2` | `log n` levels, `n` work per level | `O(n log n)` if the combine is `O(n)` | `O(log n)` |
| branching | 2 | `n → n − 1` | `2ⁿ` leaves | `O(2ⁿ)` | `O(n)` |
| branching with `k` choices | `k` | `n → n − 1` | `kⁿ` leaves | `O(kⁿ)` | `O(n)` |

```text
linear (factorial)     branching (naive fibonacci)
f(4)                   fib(4)
 └ f(3)                ├ fib(3)
    └ f(2)             │ ├ fib(2)
       └ f(1)          │ │ ├ fib(1)
                       │ │ └ fib(0)
                       │ └ fib(1)
                       └ fib(2)          ← fib(2) is computed TWICE
                         ├ fib(1)
                         └ fib(0)
```

**Repeated nodes in the tree** (the same arguments appearing more than once) mean wasted work. Save each result the first time (**memoization**), and the tree collapses: each distinct argument is computed once.

```python
from functools import cache

def fib_slow(n):
    return n if n < 2 else fib_slow(n - 1) + fib_slow(n - 2)

@cache
def fib(n):
    return n if n < 2 else fib(n - 1) + fib(n - 2)

assert fib_slow(20) == 6765
assert fib(90) == 2880067194370816120              # instant with the cache; hopeless without it
```

`fib_slow(30)` makes about 2.7 million calls; `fib(30)` makes 31. Memoized recursion is **top-down dynamic programming** (Book 6).

---

### Part B: Use the tool

#### 5.7 When to use it: three questions

1. **Is the input defined in terms of itself?** (Trees, nested lists, folders, expressions, a list as "first + rest".)
2. **Can the answer be built from the answers to smaller copies?** (Power, merge sort, "all subsets" from "all subsets of the rest".)
3. **Do I need to explore choices one after another, undoing each?** (Generate all combinations, permutations, paths: backtracking.)

**Words that point to it:** "nested", "tree", "all possible", "generate all", "every combination", "permutations", "subsets", "divide", "recursive structure", "depth", "number of ways" (with memoization), "flatten".

#### 5.8 When NOT to use it (and what to use instead)

| Situation | Why it is risky | Use instead |
|---|---|---|
| A simple loop does it (sum, max, count) | extra calls and a depth limit for nothing | a loop |
| Depth could exceed about 1,000 (a linked list of 10⁵ nodes, a skewed tree) | `RecursionError` | an explicit stack (Chapter 1), or iterate |
| The call tree has repeated subproblems | exponential time | memoization or bottom-up DP (Book 6) |
| You slice lists or strings on every call | `O(n)` copying per call | pass indices |

Python has **no tail-call optimization**: even "tail recursive" code uses one stack frame per call.

#### 5.9 Designing the recursion (the key skill)

The whole skill is **choosing what `f` returns**. Ask:

> **"If someone handed me the answer for a smaller piece, what piece would make my job easy?"**

**Choice 1: by the first item (linear).** `f(i)` = the answer for `nums[i:]`. Combine `nums[i]` with `f(i + 1)`. *Used for:* sums, checks, building lists.

**Choice 2: by halves (divide and conquer).** `f(lo, hi)` = the answer for `nums[lo:hi]`. Combine `f(lo, mid)` and `f(mid, hi)`. *Used for:* merge sort, counting inversions, maximum subarray (crossing the middle), building balanced trees.

**Choice 3: by a decision (branching).** At position `i`, **choose** (take or skip, which letter, which number), recurse on `i + 1`, then **undo** the choice. *Used for:* subsets, permutations, combinations, parentheses, phone letters.

**Choice 4: by structure (nested data / trees).** `f(node)` = the answer for this node's subtree. Combine the answers of the children. *Used for:* nested lists, trees, file systems.

**Worked derivation: Merge Sort (Choice 2).**
1. *What does `f` return?* `sort(a)` returns a sorted copy of `a`.
2. *Base case:* a list of length 0 or 1 is already sorted.
3. *Smaller copies:* the left half and the right half.
4. *Combine:* both halves come back sorted (leap of faith). Merging two sorted lists takes `O(n)` (two pointers, Book 2).
5. *Cost:* two calls on halves, `O(n)` combine: `O(n log n)`.

```python
def merge_sort(a):
    if len(a) <= 1:
        return a
    mid = len(a) // 2
    left, right = merge_sort(a[:mid]), merge_sort(a[mid:])     # trust both halves
    out, i, j = [], 0, 0
    while i < len(left) and j < len(right):
        if left[i] <= right[j]:
            out.append(left[i]); i += 1
        else:
            out.append(right[j]); j += 1
    return out + left[i:] + right[j:]

assert merge_sort([5, 2, 4, 6, 1, 3]) == [1, 2, 3, 4, 5, 6]
assert merge_sort([]) == []
```

**Worked derivation: Subsets (Choice 3: choose, explore, un-choose).**
1. *At each position `i`:* the item is either **in** or **out**. Two branches.
2. *State:* `current`, the items chosen so far.
3. *Base case:* `i == len(nums)`: `current` is one complete subset: **save a copy**.
4. *Explore:* skip `nums[i]` and recurse; then take it, recurse, and **remove it again** so the caller's `current` is unchanged.

```python
def subsets(nums):
    out = []
    current = []

    def go(i):
        if i == len(nums):
            out.append(current[:])               # a COPY: current keeps changing
            return
        go(i + 1)                                # without nums[i]
        current.append(nums[i])                  # choose
        go(i + 1)                                # explore
        current.pop()                            # un-choose

    go(0)
    return out

assert sorted(subsets([1, 2, 3])) == sorted([[], [1], [2], [3], [1, 2], [1, 3], [2, 3], [1, 2, 3]])
assert subsets([]) == [[]]
```

```text
                        go(0) []
             skip 1 /            \ take 1
            go(1) []              go(1) [1]
         /        \             /        \
   go(2) []    go(2) [2]   go(2) [1]   go(2) [1,2]
    /  \         /  \        /  \         /   \
  []   [3]    [2] [2,3]   [1] [1,3]   [1,2] [1,2,3]     ← 8 leaves = 8 subsets
```

**◆ Cover this. What goes wrong if you write `out.append(current)` without `[:]`?** Every saved entry is the **same list object**, which is empty when the recursion finishes. You get eight empty lists.

#### 5.10 The four families

| Family | `f` returns | Combine | Cost | Example |
|---|---|---|---|---|
| **Linear** | the answer for the rest | first item + `f(rest)` | `O(n)` calls | sum, reverse, digit sum |
| **Halving / divide and conquer** | the answer for a half | merge the halves | `O(log n)` or `O(n log n)` | power, merge sort, binary search |
| **Branching (backtracking)** | nothing; records complete answers | choose, explore, un-choose | `O(kⁿ)` | subsets, permutations, parentheses |
| **Structural** | the answer for a sub-structure | combine children | `O(size)` | nested lists, trees, folders |

```text
Is the input nested / a tree?                     → structural
Can I split it in half and combine?               → divide and conquer
Do I need EVERY combination / arrangement?        → branching (choose, explore, un-choose)
Is it "first item + the rest"?                    → linear (or just a loop)
Does the call tree repeat arguments?              → add @cache (Book 6)
```

#### 5.11 Reductions: recursion ↔ iteration

Any recursion can be turned into a loop with an **explicit stack** of pending work (Chapter 1, 1.11). Do this when the depth may be large.

```python
def nested_sum(data):                            # recursive
    return sum(nested_sum(x) if isinstance(x, list) else x for x in data)

def nested_sum_iter(data):                       # the same, with an explicit stack
    total, stack = 0, [data]
    while stack:
        item = stack.pop()
        for x in item:
            if isinstance(x, list):
                stack.append(x)
            else:
                total += x
    return total

deep = [1, [2, [3, [4]]], 5]
assert nested_sum(deep) == 15 and nested_sum_iter(deep) == 15
```

Linear recursion that only carries an accumulator is just a loop: `total(nums)` = `sum(nums)`.

---

### Part C: Practice

#### 5.12 Worked problems, with the thinking written out

##### Problem 1: Generate Parentheses

**Restate.** All valid combinations of `n` pairs of parentheses.

**Think (branching).**
1. Build the string one character at a time: at each step, add `(` or `)`.
2. *Which choices are allowed?* `(` if fewer than `n` have been used. `)` only if it would close something: `closed < opened`.
3. *Base case:* length `2n`: a complete valid string.

Pruning the invalid choices early means we never build an invalid string.

```python
def generate_parentheses(n):
    out = []

    def go(cur, opened, closed):
        if len(cur) == 2 * n:
            out.append(cur)
            return
        if opened < n:
            go(cur + "(", opened + 1, closed)
        if closed < opened:
            go(cur + ")", opened, closed + 1)

    go("", 0, 0)
    return out

assert sorted(generate_parentheses(3)) == ["((()))", "(()())", "(())()", "()(())", "()()()"]
assert generate_parentheses(1) == ["()"]
```

Here `cur + "("` builds a **new** string for each call, so there is nothing to undo. With a list you would `append` and `pop` instead.

##### Problem 2: Permutations

**Think (branching).** At each step, choose **any unused** number. Mark it used, explore, unmark it.

```python
def permutations(nums):
    out, current = [], []
    used = [False] * len(nums)

    def go():
        if len(current) == len(nums):
            out.append(current[:])
            return
        for i, x in enumerate(nums):
            if not used[i]:
                used[i] = True
                current.append(x)                # choose
                go()                             # explore
                current.pop()                    # un-choose
                used[i] = False

    go()
    return out

assert sorted(permutations([1, 2, 3])) == [[1, 2, 3], [1, 3, 2], [2, 1, 3], [2, 3, 1], [3, 1, 2], [3, 2, 1]]
assert permutations([1]) == [[1]]
```

`n!` permutations, each copied in `O(n)`: `O(n · n!)`. That is the size of the output, so no algorithm can do better.

##### Problem 3: Letter Combinations of a Phone Number

```python
def letter_combinations(digits):
    keys = {"2": "abc", "3": "def", "4": "ghi", "5": "jkl",
            "6": "mno", "7": "pqrs", "8": "tuv", "9": "wxyz"}
    if not digits:
        return []
    out, current = [], []

    def go(i):
        if i == len(digits):
            out.append("".join(current))
            return
        for ch in keys[digits[i]]:
            current.append(ch)
            go(i + 1)
            current.pop()

    go(0)
    return out

assert letter_combinations("23") == ["ad", "ae", "af", "bd", "be", "bf", "cd", "ce", "cf"]
assert letter_combinations("") == []
```

##### Problem 4: Flatten and depth of nested data (structural)

**Think.** `f(item)` = the answer for this item. A number is a base case; a list combines the answers of its elements.

```python
def max_depth(item):
    if not isinstance(item, list):
        return 0                                 # a plain value adds no depth
    return 1 + max((max_depth(x) for x in item), default=0)

assert max_depth(5) == 0
assert max_depth([]) == 1
assert max_depth([1, [2, [3]], 4]) == 3
```

##### Problem 5: Tower of Hanoi (divide and conquer on moves)

**Restate.** Move `n` disks from peg `A` to peg `C` using `B`, one disk at a time, never putting a larger disk on a smaller one.

**Think (leap of faith).** To move `n` disks from `A` to `C`: move the top `n − 1` disks to `B` (trust the function), move the biggest disk to `C`, move the `n − 1` disks from `B` to `C` (trust again).

```python
def hanoi(n, src, spare, dst, moves):
    if n == 0:
        return
    hanoi(n - 1, src, dst, spare, moves)          # clear the way
    moves.append((src, dst))                     # move the largest disk
    hanoi(n - 1, spare, src, dst, moves)          # bring the rest on top

moves = []
hanoi(3, "A", "B", "C", moves)
assert len(moves) == 7                           # 2^n - 1
assert moves[0] == ("A", "C") and moves[3] == ("A", "C")
```

You never traced the 7 moves; the leap of faith wrote them for you. That is the point of this chapter.

##### Problem 6: Count Good Numbers (fast power with a modulus)

**Restate.** A digit string of length `n` is "good" if digits at even positions are even (5 choices) and digits at odd positions are prime (4 choices). Count them modulo `10⁹ + 7`, for `n` up to `10¹⁵`.

**Think.** The count is `5^(ceil(n/2)) × 4^(floor(n/2))`. `n` is huge, so use the halving power, reducing modulo at every step.

```python
def mod_pow(x, n, m):
    if n == 0:
        return 1 % m
    half = mod_pow(x, n // 2, m)
    result = half * half % m
    return result * x % m if n % 2 else result

def count_good_numbers(n):
    MOD = 10**9 + 7
    return mod_pow(5, (n + 1) // 2, MOD) * mod_pow(4, n // 2, MOD) % MOD

assert count_good_numbers(1) == 5
assert count_good_numbers(4) == 400
assert count_good_numbers(50) == 564908303
assert mod_pow(3, 200, 13) == pow(3, 200, 13)     # Python's built-in three-argument pow does the same
```

#### 5.13 Variations: what changes in a new problem

| Variation | What changes |
|---|---|
| Subsets with duplicates | sort first; skip equal values at the same depth (Book 5) |
| Combinations of size `k` | stop when `len(current) == k`; pass a start index |
| Permutations with duplicates | sort; skip `x` if equal to the previous unused one |
| Number of ways (not the list) | return counts instead of collecting; then memoize |
| Very deep input | explicit stack |
| `n` up to `10¹⁸` | halving recursion with a modulus |

#### 5.14 Mistakes, with inputs that expose them

| Mistake | Failing input | What goes wrong |
|---|---|---|
| No base case, or one that is never reached | `total` without `if not nums` | `RecursionError` |
| No progress (`f(n)` calls `f(n)`) | `power(x, n)` calling `power(x, n)` | `RecursionError` |
| Calling the smaller problem twice | `power(x, n//2) * power(x, n//2)` | `O(n)` instead of `O(log n)` |
| Saving the shared list instead of a copy | `subsets([1, 2])` with `out.append(current)` | `[[], [], [], []]` |
| Forgetting to un-choose | subsets without `current.pop()` | subsets grow forever |
| Slicing on every call | `total(nums[1:])` for `10⁴` items | `O(n²)` time and memory |
| Deep recursion | a linked list of 10⁵ nodes | `RecursionError` |
| Mutable default argument | `def f(x, acc=[])` | results leak between calls |

#### 5.15 Logic-building drills

**D1. Trace.** Make the call table for `power(3, 4)`.
**D2. Count the calls.** How many calls does `fib_slow(5)` make? How many does `fib(5)` (with `@cache`) make?
**D3. Design `f`.** Write the four questions (returns / base / smaller / combine) for: (a) "is this string a palindrome?"; (b) "count the digits of `n`"; (c) "the maximum value in a nested list".
**D4. Spot the bug.**

```python
def combine(n, k):
    out, current = [], []
    def go(start):
        if len(current) == k:
            out.append(current)
            return
        for x in range(start, n + 1):
            current.append(x)
            go(x + 1)
    go(1)
    return out
```

**D5. Rearrange** the subsets function:

```text
A.         current.pop()
B.         go(i + 1)
C.     go(0)
D.             out.append(current[:])
E.         if i == len(nums):
F.         current.append(nums[i])
G.     def go(i):
H.             return
I.         go(i + 1)
J.     out, current = [], []
K.     return out
L. def subsets(nums):
```

*Answers.* D1. `power(3, 4)` → `half = power(3, 2)` → `half = power(3, 1)` → `half = power(3, 0) = 1` → `1·1·3 = 3` → `3·3 = 9` → `9·9 = 81`. D2. 15 calls (`calls(n) = 1 + calls(n−1) + calls(n−2)`, with `calls(0) = calls(1) = 1`: 1, 1, 3, 5, 9, 15); with the cache, 6 distinct arguments (`0..5`), each computed once. D3. (a) returns whether `s[i..j]` is a palindrome; base `i >= j` → True; smaller `(i+1, j−1)`; combine `s[i] == s[j] and f(i+1, j−1)`. (b) returns the digit count of `n`; base `n < 10` → 1; smaller `n // 10`; combine `1 + f(n // 10)`. (c) returns the max of a nested item; base: a number is itself; smaller: each element; combine: `max` of the elements' answers. D4. Two bugs: it saves `current` instead of `current[:]`, and it never pops after the recursive call. D5. L, J, G, E, D, H, I, F, B, A, C, K.

#### 5.16 Exercises with answers

**Easy.** (1) *Reverse a linked list recursively.* (2) *Is a string a palindrome* (recursive, with indices).
**Medium.** (3) *Combinations* (`n` choose `k`). (4) *K-th Symbol in Grammar* (row 1 is `0`; each `0` becomes `01`, each `1` becomes `10`; find symbol `k` of row `n` without building the rows).
**Hard.** (5) *Different Ways to Add Parentheses* (all results of inserting parentheses into `"2*3-4*5"`).

```python
class ListNode:
    def __init__(self, val=0, next=None):
        self.val, self.next = val, next

def build(values):
    head = None
    for v in reversed(values):
        head = ListNode(v, head)
    return head

def to_list(head):
    out = []
    while head:
        out.append(head.val)
        head = head.next
    return out

# 1
def reverse_recursive(head):
    if not head or not head.next:
        return head
    new_head = reverse_recursive(head.next)      # trust: the rest is reversed
    head.next.next = head                        # the old next now points back at head
    head.next = None
    return new_head
assert to_list(reverse_recursive(build([1, 2, 3]))) == [3, 2, 1]

# 2
def is_pal(s, i=0, j=None):
    if j is None:
        j = len(s) - 1
    if i >= j:
        return True
    return s[i] == s[j] and is_pal(s, i + 1, j - 1)
assert is_pal("racecar") is True and is_pal("ab") is False and is_pal("") is True

# 3
def combine(n, k):
    out, current = [], []
    def go(start):
        if len(current) == k:
            out.append(current[:])
            return
        for x in range(start, n + 1):
            current.append(x)
            go(x + 1)
            current.pop()
    go(1)
    return out
assert combine(4, 2) == [[1, 2], [1, 3], [1, 4], [2, 3], [2, 4], [3, 4]]

# 4: symbol k (1-based) of row n is either the same as, or the flip of, its parent in row n - 1
def kth_grammar(n, k):
    if n == 1:
        return 0
    parent = kth_grammar(n - 1, (k + 1) // 2)
    return parent if k % 2 == 1 else 1 - parent  # odd k: the first child (same), even k: flipped
assert [kth_grammar(4, k) for k in range(1, 9)] == [0, 1, 1, 0, 1, 0, 0, 1]

# 5: split at every operator; combine every result of the left with every result of the right
from functools import cache
def diff_ways_to_compute(expression):
    @cache
    def ways(expr):
        if expr.isdigit():
            return (int(expr),)
        out = []
        for i, ch in enumerate(expr):
            if ch in "+-*":
                for a in ways(expr[:i]):
                    for b in ways(expr[i + 1:]):
                        out.append(a + b if ch == "+" else a - b if ch == "-" else a * b)
        return tuple(out)
    return list(ways(expression))
assert sorted(diff_ways_to_compute("2-1-1")) == [0, 2]
assert sorted(diff_ways_to_compute("2*3-4*5")) == [-34, -14, -10, -10, 10]
```

#### 5.17 Interview questions

**Q: What are the parts of a recursive function?** A base case, a recursive case on a smaller input, and a way to combine. Every call must make progress toward the base case.

**Q: What is the space cost of recursion?** The maximum depth of the call stack (each paused call is a frame), plus any data you build.

**Q: How do you avoid stack overflow in Python?** Convert to iteration with an explicit stack, or reduce the depth (divide in halves). Raising `sys.setrecursionlimit` is risky.

**Q: What is memoization?** Caching each call's result by its arguments, so repeated calls return immediately. It turns exponential recursion with overlapping subproblems into polynomial time.

**Q: How do you reason about a recursive function without tracing it?** Induction: check the base case, then assume the recursive calls are correct and check the combine step.

#### 5.18 The ladder: from basic to advanced

| Rung | Problem | New idea | The question that unlocks it |
|---|---|---|---|
| 1 | Factorial / sum | base case + one smaller call | "What is the smallest input?" |
| 2 | Reverse a string | helper with an index | "Do I need extra arguments?" |
| 3 | Is palindrome | two indices moving inward | "What is the smaller copy?" |
| 4 | Power `x^n` | halving; call once | "Can the input shrink faster?" |
| 5 | Nested list depth | structural recursion | "What are the sub-structures?" |
| 6 | Merge sort | divide and conquer | "Can I combine two solved halves?" |
| 7 | Subsets | choose, explore, un-choose | "What are the choices at each step?" |
| 8 | Permutations | choices with a `used` array | "Which items are still available?" |
| 9 | Generate Parentheses | prune invalid choices | "Which choices can never lead to a valid answer?" |
| 10 | Different Ways to Add Parentheses | split at every operator + memo | "Which subproblems repeat?" |

#### 5.19 Pattern card and problem list

| Part | Content |
|---|---|
| **Signal** | nested or tree data; "all possible"; split in half; "number of ways" |
| **Idea** | solve the smallest case; trust the function on smaller copies; combine |
| **Template** | `def f(args): if base: return ...; return combine(f(smaller))` |
| **Invariant** | `f` is correct for every smaller input (induction) |
| **Traps** | missing base case; no progress; double calls; shared mutable results; deep recursion |

| Problem | Difficulty | Hint 1 | Hint 2 |
|---|---|---|---|
| Pow(x, n) | medium | Halve `n` | Call once |
| Subsets | medium | Take or skip | Copy on save |
| Permutations | medium | `used` array | Un-choose |
| Combination Sum | medium | Start index; reuse allowed | Book 5 |
| Merge Sort / Sort List | medium | Divide and conquer | Chapter 7 |
| Decode Ways | medium | Two choices per position | Memoize (Book 6) |

#### 5.20 Recall quiz (close the book)

1. What are the three requirements for a correct recursive function?
2. Explain the "leap of faith" and why it is valid.
3. What does the call stack hold, and what does its depth cost?
4. Why must `power` call `power(x, n // 2)` only once?
5. What are "choose, explore, un-choose", and why copy on save?
6. How do you estimate the time of a recursion from its call tree?
7. When should you replace recursion with an explicit stack?

#### 5.21 Recap

- **Recursion** solves a problem from smaller copies of itself. **Base case, smaller copy, combine; progress every call.**
- The computer keeps a **call stack** of paused calls: space = depth. Python limits depth to about 1,000.
- **Think by induction (the leap of faith):** assume smaller calls work; check the base case and the combine step. Never trace a big recursion in your head.
- **Four shapes:** linear, halving/divide and conquer, branching (choose, explore, un-choose), structural.
- **Cost = calls × work per call.** Repeated nodes in the call tree → `@cache`.
- Pass indices, copy results you save, undo choices, and use an explicit stack for deep inputs.

---

## Chapter 6: Binary search

**How to read this chapter.** Most people learn binary search as "look in the middle of a sorted array" and then lose hours to infinite loops and off-by-one errors. This chapter teaches it differently. **Part A** reduces every binary search to one question: **"where does a yes/no answer flip from False to True?"**, and gives one template that cannot loop forever. **Part B** shows how to turn problems that do not look like searching (eating speed, shipping capacity, square roots, rotated arrays, peaks) into that one question. **Part C** is practice. Learn the template once and you will not need another.

---

### Part A: Understand the tool

#### 6.1 What problem does this solve?

Scanning `n` items to find something costs `O(n)`. If the data has **order**, each comparison can rule out **half** of what is left. Then `1,000,000` items need about `20` comparisons, and `10¹⁸` possibilities need about `60`.

That speed applies far beyond sorted arrays. Whenever you can ask a **yes/no question whose answer is False for small values and True for large values** (or the reverse), you can find the boundary by halving. "Is speed `k` fast enough to finish in `h` hours?" is False for small `k` and True for large `k`. Find the smallest `k` that works in `O(log(max k))` checks.

In one sentence: *find the point where a yes/no answer flips, by always checking the middle and throwing away the half that cannot contain the flip.*

#### 6.2 Try it first

Fifteen minutes, with a pencil.

> **Warm-up A.** In the sorted list `[1, 3, 3, 5, 8, 9]`, find the **first position** whose value is `>= 4`. How many positions did you look at? Now do the same in your head for a list of a million sorted numbers.
>
> **Warm-up B: Koko Eating Bananas.** Piles `[3, 6, 7, 11]`, `h = 8` hours. Each hour you eat up to `k` bananas from **one** pile. What is the smallest `k` that finishes everything in time? Try `k = 1, 2, 3, ...`. When does the answer change from "too slow" to "fast enough"?

#### 6.3 Building the idea from nothing

##### Step 1: The guessing game

"I am thinking of a number from 1 to 100." Guess 50: "higher". Guess 75: "lower". Guess 62... Each answer throws away **half** of the numbers that are left. After at most 7 guesses you know it (`2⁷ = 128 > 100`).

What made this possible? Each answer told you **which side** the number is on. That needs **order**.

##### Step 2: Turn the question into a row of yes/no answers

Warm-up A: *the first position with value `>= 4`*. Ask the yes/no question at every position:

```text
position:      0    1    2    3    4    5
value:         1    3    3    5    8    9
value >= 4?    F    F    F    T    T    T
                              ↑ the first True: position 3
```

Because the list is sorted, the answers are **all False, then all True**. They flip **once**. We are looking for the **flip point**: the first True.

Warm-up B, as the same picture: *is speed `k` fast enough?*

```text
k:                 1    2    3    4    5    6 ...  11
hours needed:     27   15   10    8    8    6 ...   4
fast enough (<=8)? F    F    F    T    T    T ...   T
                                  ↑ the first True: k = 4
```

A faster speed never takes more hours, so once `k` works, every bigger `k` works too. **Again: False ... False, True ... True.** The question is different, the picture is the same.

> **The key insight.** Binary search does not need a sorted array. It needs **a yes/no question that flips exactly once** over an ordered range. Your job is to find that question.

##### Step 3: Halve the range that still contains the flip

Keep two marks, `lo` and `hi`, such that **the first True is somewhere in `[lo, hi]`**. Look at the middle `mid`:

- If `ok(mid)` is **True**, the first True is at `mid` or to its left. Keep `mid`: set `hi = mid`.
- If `ok(mid)` is **False**, the first True is to the right of `mid`. Discard `mid`: set `lo = mid + 1`.

Stop when `lo == hi`: only one candidate is left, and it is the answer.

Trace Warm-up A, searching positions `0..6` (6 means "no position works"):

| lo | hi | mid | value | `>= 4`? | new range |
|---|---|---|---|---|---|
| 0 | 6 | 3 | 5 | T | `hi = 3` → [0, 3] |
| 0 | 3 | 1 | 3 | F | `lo = 2` → [2, 3] |
| 2 | 3 | 2 | 3 | F | `lo = 3` → [3, 3] |
| 3 | 3 | | | | stop: **3** |

Three looks instead of four, and for a million items about twenty instead of a million.

##### Step 4: The template

```python
def first_true(lo, hi, ok):
    """The smallest x in [lo, hi] with ok(x) True.
    Requires: ok is False...False, True...True on [lo, hi], and ok(hi) is True."""
    while lo < hi:
        mid = (lo + hi) // 2
        if ok(mid):
            hi = mid                  # mid may be the answer: keep it
        else:
            lo = mid + 1              # mid is not the answer: drop it and everything left of it
    return lo
```

**◆ Cover this. Why can this loop never run forever?** When `lo < hi`, `mid = (lo + hi) // 2` is **strictly less than `hi`** (rounding down). So `hi = mid` shrinks the range, and `lo = mid + 1` shrinks it too. Every step shrinks the range by at least one, so the loop ends.

**◆ Cover this. Why `hi = mid` and not `hi = mid − 1`?** Because `mid` itself might be the first True. Throwing it away could lose the answer.

**Make sure the answer exists.** The template assumes `ok(hi)` is True. If "no answer" is possible, extend the range by one (for example, positions `0..n`, where `n` means "none"), or check `ok(result)` afterwards.

```python
nums = [1, 3, 3, 5, 8, 9]
assert first_true(0, len(nums), lambda i: i == len(nums) or nums[i] >= 4) == 3
assert first_true(0, len(nums), lambda i: i == len(nums) or nums[i] >= 100) == 6   # "none": n

def hours(piles, k):
    return sum((p + k - 1) // k for p in piles)          # ceiling of p / k, without floats

assert first_true(1, 11, lambda k: hours([3, 6, 7, 11], k) <= 8) == 4
```

**One picture.** Two fences closing in on the boundary between a field of "No" and a field of "Yes". Each step moves one fence to the middle.

#### 6.4 The tool: the recipe

| Part | Question | Warm-up A | Koko |
|---|---|---|---|
| **Range** | the smallest and largest possible answers | positions `0..n` | speeds `1..max(piles)` |
| **Question** | the yes/no test `ok(x)` | `nums[x] >= target` | `hours(k) <= h` |
| **Monotone?** | does it flip only once, False → True? | yes (sorted) | yes (faster never hurts) |
| **Answer** | the first True (or the last False = first True − 1) | `first_true(...)` | `first_true(...)` |

**The recipe:**
1. Write the range `[lo, hi]` of all possible answers, making sure `ok(hi)` is True.
2. Write `ok(x)`.
3. **Argue monotonicity in one sentence.** (No argument, no binary search.)
4. Call `first_true`. If you want the **last True** of a True ... True, False ... False pattern, search the first True of `not ok` and subtract one.

**Python's built-ins** for sorted lists:

```python
from bisect import bisect_left, bisect_right

a = [1, 3, 3, 5, 8]
assert bisect_left(a, 3) == 1       # first index with a[i] >= 3
assert bisect_right(a, 3) == 3      # first index with a[i] > 3
assert bisect_left(a, 4) == 3       # where 4 would be inserted
assert bisect_right(a, 3) - bisect_left(a, 3) == 2      # how many 3s
```

`bisect_left(a, x)` is `first_true` with `ok(i) = a[i] >= x`. `bisect_right(a, x)` uses `a[i] > x`.

#### 6.5 Why it is correct

**Invariant.** At the start of every loop iteration, the first True lies in `[lo, hi]`.

- *Initially:* true, because `ok(hi)` is True and the range covers all candidates.
- *If `ok(mid)` is True:* the first True is at most `mid`, so it lies in `[lo, mid]`. Setting `hi = mid` keeps the invariant.
- *If `ok(mid)` is False:* by monotonicity, everything at or left of `mid` is False, so the first True is in `[mid + 1, hi]`. Setting `lo = mid + 1` keeps the invariant.
- *At the end:* `lo == hi`, and the first True is in `[lo, lo]`. ∎

#### 6.6 What it costs

Each step halves the range: about `log₂(hi − lo + 1)` steps. **Total time = `O(log R × C)`**, where `R` is the size of the range and `C` is the cost of one `ok` check.

| Search | Range `R` | Check `C` | Total |
|---|---|---|---|
| a position in a sorted list of `n` | `n` | `O(1)` | `O(log n)` |
| Koko's speed | `max(piles)` | `O(n)` | `O(n log max)` |
| integer square root of `x` | `x` | `O(1)` | `O(log x)` |

---

### Part B: Use the tool

#### 6.7 When to use it: three questions

1. **Is there an ordered range of candidate answers** (positions, speeds, capacities, values, days)?
2. **Can I write a yes/no check that flips exactly once** over that range?
3. **Is the range too large to try every value**, or is `O(log n)` required?

**Words that point to it:** "sorted", "find the position", "first / last occurrence", "insert position", "minimum such that", "maximum such that", "smallest capacity", "least speed", "minimize the maximum", "maximize the minimum", "at least / at most k", "rotated sorted", "peak", "`n` up to `10⁹`".

#### 6.8 When NOT to use it (and what to use instead)

| Situation | Why it fails | Use instead |
|---|---|---|
| The check is **not monotone** (it flips back and forth) | discarding half may discard the answer | rethink the question; or scan |
| Unsorted data, and you search once | sorting (`O(n log n)`) costs more than a scan (`O(n)`) | a linear scan or a hash set |
| Many lookups by **exact** value, no order needed | a hash set is `O(1)` | hash set (Book 2) |
| The answer is a **real number** to some precision | integer halving does not apply directly | binary search on floats for a fixed number of iterations |
| Data changes between queries | the sorted list must be maintained | `bisect.insort` (`O(n)`), or a balanced tree / `SortedList` |

**A test that breaks it.** "Find any index where `nums[i] == 3`" in the **unsorted** `[5, 3, 9, 1]`: the middle is `9`; 3 is smaller, so you search the left... `[5, 3]`... middle `5`, go left: `[5]`: not found. But `3` is at index 1. The check "is the value `>=` 3?" gives `T, T, T, F`: it flips back, so it is not monotone.

#### 6.9 Finding the monotone question (the key skill)

Most binary-search problems do not say "binary search". You must **invent the yes/no question**. Ask:

> **"If I fix a candidate answer `x`, can I *check* whether `x` is good enough, more easily than I can *find* the best `x`?"** And then: **"If `x` is good enough, is every bigger `x` also good enough?"**

This is the upgrade for the "every possible answer value" brute-force shape (Book 1, Chapter 4).

| Problem | Range of `x` | `ok(x)` | Why it is monotone |
|---|---|---|---|
| first position `>= target` | `0..n` | `nums[x] >= target` | the list is sorted |
| integer square root of `n` (the largest `x` with `x² <= n`) | `0..n` | `x * x > n` (first True − 1) | squares grow |
| Koko's speed | `1..max(piles)` | `hours(x) <= h` | faster never takes longer |
| ship packages in `D` days | `max(w)..sum(w)` | `days_needed(x) <= D` | a bigger ship never needs more days |
| split array into `k` parts, minimize the largest sum | `max..sum` | `parts_needed(x) <= k` | a bigger limit never needs more parts |
| minimum days to make `m` bouquets | `min(bloom)..max(bloom)` | `bouquets_by_day(x) >= m` | later days never have fewer flowers |
| magnetic force: place `m` balls, maximize the minimum gap | `1..(max − min)` | `can_place_with_gap(x)` is True for small `x` | a smaller gap is always easier (so search the **last** True) |
| rotated array's minimum | positions | `nums[x] <= nums[-1]` | the rotated part is all bigger than the last element |
| peak element | positions | `nums[x] > nums[x + 1]` | not monotone overall, but halving still works (6.11) |

**Two shapes, one template:**
- **"Minimum `x` such that `ok`"** → first True.
- **"Maximum `x` such that `ok`"** → `ok` is True ... True, False ... False. Search the first True of `not ok`, then subtract one.

```python
def last_true(lo, hi, ok):
    """The largest x in [lo, hi] with ok(x) True. ok is True...True, False...False; ok(lo) is True."""
    return first_true(lo, hi + 1, lambda x: x == hi + 1 or not ok(x)) - 1

def isqrt(n):
    return last_true(0, n, lambda x: x * x <= n)

assert [isqrt(n) for n in (0, 1, 8, 9, 10, 2147395599)] == [0, 1, 2, 3, 3, 46339]
```

**Worked derivation: Capacity to Ship Packages Within D Days.**
*Packages with weights `w` must be shipped **in order**; each day the ship carries a contiguous group up to its capacity. Find the least capacity that ships everything in `D` days.*

1. *Brute force:* try capacity `1, 2, 3, ...`; simulate each. Too slow if weights are large.
2. *Fix a capacity `x` and check:* greedily fill each day until the next package does not fit: count the days. `O(n)`.
3. *Monotone:* a bigger ship never needs more days. ✓
4. *Range:* at least `max(w)` (the heaviest package must fit), at most `sum(w)` (everything in one day). `ok(sum(w))` is True.

```python
def ship_within_days(weights, days):
    def days_needed(capacity):
        d, load = 1, 0
        for w in weights:
            if load + w > capacity:
                d += 1                           # start a new day
                load = 0
            load += w
        return d
    return first_true(max(weights), sum(weights), lambda c: days_needed(c) <= days)

assert ship_within_days([1, 2, 3, 4, 5, 6, 7, 8, 9, 10], 5) == 15
assert ship_within_days([3, 2, 2, 4, 1, 4], 3) == 6
assert ship_within_days([1, 2, 3, 1, 1], 4) == 3
```

| capacity (mid) | days needed for `[1..10]` | ≤ 5? |
|---|---|---|
| 32 (range 10..55) | 2 | T → hi = 32 |
| 21 | 3 | T → hi = 21 |
| 15 | 5 | T → hi = 15 |
| 12 | 6 | F → lo = 13 |
| 14 | 6 | F → lo = 15 |
| | | answer **15** |

#### 6.10 The families: how to set each one up

| Family | Range | `ok` | Example |
|---|---|---|---|
| **Position in a sorted list** | `0..n` | `a[i] >= target` (or `>`) | Search Insert, First/Last Position |
| **Answer on a value range (minimize)** | smallest to largest possible answer | "is `x` enough?" | Koko, Ship Packages, Split Array, Bouquets |
| **Answer on a value range (maximize)** | same | "is `x` still achievable?" (last True) | Magnetic Force, Max Candies per Child |
| **Rotated / partly sorted** | positions | compare with an end of the array | Find Min in Rotated, Search in Rotated |
| **Unimodal / peak** | positions | compare `a[mid]` with `a[mid + 1]` | Find Peak Element, Mountain Array |
| **2D / flattened** | `0..R·C − 1` | `matrix[i // C][i % C] >= target` | Search a 2D Matrix |
| **Real numbers** | `[lo, hi]` floats | as usual | square root to 6 decimals; repeat ~60 times |

```text
Sorted list, find a position?                       → position family (or bisect)
"Smallest x such that ..." / "minimize the max"      → minimize family (first True)
"Largest x such that ..." / "maximize the min"       → maximize family (last True)
A sorted list that was rotated?                     → compare mid with the last element
"Any peak" / mountain?                               → compare mid with mid + 1
```

#### 6.11 Reductions: making non-monotone-looking problems searchable

**Rotated sorted array, find the minimum.** `[4, 5, 6, 7, 0, 1, 2]`. Ask at each position: *is `nums[i] <= nums[-1]`?*

```text
value:           4  5  6  7  0  1  2
<= last (2)?     F  F  F  F  T  T  T      → the first True is the minimum
```

Everything **before** the rotation point is bigger than the last element; everything from the minimum onward is at most the last element. **Monotone.**

```python
def find_min_rotated(nums):
    return nums[first_true(0, len(nums) - 1, lambda i: nums[i] <= nums[-1])]

assert find_min_rotated([4, 5, 6, 7, 0, 1, 2]) == 0
assert find_min_rotated([3, 4, 5, 1, 2]) == 1
assert find_min_rotated([11, 13, 15, 17]) == 11
assert find_min_rotated([2, 1]) == 1
```

**Search in a rotated sorted array.** Find the rotation point (the minimum) first, then do a normal binary search in the correct half.

```python
from bisect import bisect_left

def search_rotated(nums, target):
    if not nums:
        return -1
    k = first_true(0, len(nums) - 1, lambda i: nums[i] <= nums[-1])   # index of the minimum
    lo, hi = (k, len(nums)) if target <= nums[-1] else (0, k)          # which sorted half
    i = bisect_left(nums, target, lo, hi)
    return i if i < hi and nums[i] == target else -1

assert search_rotated([4, 5, 6, 7, 0, 1, 2], 0) == 4
assert search_rotated([4, 5, 6, 7, 0, 1, 2], 3) == -1
assert search_rotated([4, 5, 6, 7, 0, 1, 2], 5) == 1
assert search_rotated([1], 0) == -1
assert search_rotated([3, 1], 1) == 1
```

**Peak element.** A peak is bigger than its neighbors (imagine `−∞` outside the array). The values are **not** monotone, but this question is: *is the array going down at `i` (`nums[i] > nums[i + 1]`)?* If it is going **up** at `mid`, walking right must eventually reach a peak (the values cannot rise forever, and the end is `−∞`). If it is going **down**, there is a peak at `mid` or to its left. So "first position where the array goes down" is always a peak.

```python
def find_peak(nums):
    n = len(nums)
    return first_true(0, n - 1, lambda i: i == n - 1 or nums[i] > nums[i + 1])

assert find_peak([1, 2, 3, 1]) == 2
assert find_peak([1, 2, 1, 3, 5, 6, 4]) in (1, 5)
assert find_peak([1]) == 0
```

(Here `ok` is not monotone over the whole array, but the halving argument still holds: the kept half always contains a peak.)

**Floats.** For real-valued answers, run a fixed number of halvings (each step halves the error; 60 steps is more than enough for doubles):

```python
def cube_root(x):
    lo, hi = (0.0, max(1.0, x))
    for _ in range(60):
        mid = (lo + hi) / 2
        if mid ** 3 < x:
            lo = mid
        else:
            hi = mid
    return hi

assert abs(cube_root(27) - 3) < 1e-9
assert abs(cube_root(2) - 1.2599210498948732) < 1e-9
```

---

### Part C: Practice

#### 6.12 Worked problems, with the thinking written out

##### Problem 1: Find First and Last Position of an Element

**Think.** The first position of `target` is the first `i` with `nums[i] >= target`. The last position is (the first `i` with `nums[i] > target`) − 1. Two `first_true` calls (or `bisect_left` and `bisect_right`).

```python
def search_range(nums, target):
    n = len(nums)
    first = first_true(0, n, lambda i: i == n or nums[i] >= target)
    if first == n or nums[first] != target:
        return [-1, -1]
    after = first_true(0, n, lambda i: i == n or nums[i] > target)
    return [first, after - 1]

assert search_range([5, 7, 7, 8, 8, 10], 8) == [3, 4]
assert search_range([5, 7, 7, 8, 8, 10], 6) == [-1, -1]
assert search_range([], 0) == [-1, -1]
assert search_range([1], 1) == [0, 0]
```

##### Problem 2: Koko Eating Bananas

```python
def min_eating_speed(piles, h):
    return first_true(1, max(piles), lambda k: sum((p + k - 1) // k for p in piles) <= h)

assert min_eating_speed([3, 6, 7, 11], 8) == 4
assert min_eating_speed([30, 11, 23, 4, 20], 5) == 30
assert min_eating_speed([30, 11, 23, 4, 20], 6) == 23
```

The ceiling `(p + k − 1) // k` avoids floating point: it is the number of hours to finish a pile of `p` at speed `k`.

##### Problem 3: Split Array Largest Sum

**Restate.** Split `nums` into `k` contiguous parts so that the **largest** part sum is as small as possible.

**Think.** "Minimize the maximum" → fix the maximum `x` and ask: *can I split into at most `k` parts, each with sum `<= x`?* Greedy: extend the current part until the next number would exceed `x`. Monotone: a bigger limit never needs more parts. Range: `max(nums)..sum(nums)`. This is Ship Packages with a different story.

```python
def split_array(nums, k):
    def parts_needed(limit):
        parts, current = 1, 0
        for x in nums:
            if current + x > limit:
                parts += 1
                current = 0
            current += x
        return parts
    return first_true(max(nums), sum(nums), lambda x: parts_needed(x) <= k)

assert split_array([7, 2, 5, 10, 8], 2) == 18
assert split_array([1, 2, 3, 4, 5], 2) == 9
assert split_array([1, 4, 4], 3) == 4
```

**Recognize the family:** Ship Packages, Split Array, Painters' Partition, "allocate books" are **the same problem**.

##### Problem 4: Magnetic Force Between Two Balls (maximize the minimum)

**Restate.** Place `m` balls in baskets at the given positions so that the **minimum** distance between any two balls is as large as possible.

**Think.**
1. *Fix a gap `x`: can I place `m` balls with every gap `>= x`?* Sort the positions; greedily place a ball at the first basket, then at the next basket at least `x` further, and so on. Count.
2. *Monotone:* if gap `x` is achievable, any smaller gap is too. So the pattern is True ... True, False ... False → the **last** True.
3. *Range:* `1..(max − min)`.

```python
def max_distance(position, m):
    pos = sorted(position)

    def can_place(gap):
        count, last = 1, pos[0]
        for p in pos[1:]:
            if p - last >= gap:
                count += 1
                last = p
        return count >= m

    return last_true(1, pos[-1] - pos[0], can_place)

assert max_distance([1, 2, 3, 4, 7], 3) == 3
assert max_distance([5, 4, 3, 2, 1, 1000000000], 2) == 999999999
```

##### Problem 5: Search a 2D Matrix (flattened)

**Think.** Each row starts after the previous row ends, so reading row by row gives one sorted list of length `R·C`. Position `i` is the cell `(i // C, i % C)`.

```python
def search_matrix(matrix, target):
    if not matrix or not matrix[0]:
        return False
    R, C = len(matrix), len(matrix[0])
    n = R * C
    i = first_true(0, n, lambda i: i == n or matrix[i // C][i % C] >= target)
    return i < n and matrix[i // C][i % C] == target

grid = [[1, 3, 5, 7], [10, 11, 16, 20], [23, 30, 34, 60]]
assert search_matrix(grid, 3) is True
assert search_matrix(grid, 13) is False
assert search_matrix(grid, 60) is True
```

##### Problem 6: Median of Two Sorted Arrays (hard, `O(log min(m, n))`)

**Think.**
1. The median splits the combined data into a **left half** and a **right half** of equal size (or the left one larger by one).
2. If we take `i` items from `a` for the left half, we must take `j = half − i` items from `b`.
3. The split is correct when everything on the left is `<=` everything on the right: `a[i − 1] <= b[j]` and `b[j − 1] <= a[i]`.
4. *Monotone question on `i`:* "is `a[i] >= b[j − 1]`?" (or `i` is at the end). As `i` grows, `a[i]` grows and `b[j − 1]` shrinks, so it flips once. Search the first True; that `i` is the correct split.

```python
def find_median_sorted_arrays(a, b):
    if len(a) > len(b):
        a, b = b, a                                    # search the shorter array
    m, n = len(a), len(b)
    half = (m + n + 1) // 2
    INF = float("inf")

    def ok(i):                                         # is the split at i "far enough right"?
        j = half - i
        return i == m or j == 0 or a[i] >= b[j - 1]

    i = first_true(max(0, half - n), m, ok)
    j = half - i
    left_max = max(a[i - 1] if i > 0 else -INF, b[j - 1] if j > 0 else -INF)
    if (m + n) % 2:
        return left_max
    right_min = min(a[i] if i < m else INF, b[j] if j < n else INF)
    return (left_max + right_min) / 2

assert find_median_sorted_arrays([1, 3], [2]) == 2
assert find_median_sorted_arrays([1, 2], [3, 4]) == 2.5
assert find_median_sorted_arrays([], [1]) == 1
assert find_median_sorted_arrays([0, 0], [0, 0]) == 0
assert find_median_sorted_arrays([2], [1, 3, 4]) == 2.5
```

The lower bound `max(0, half − n)` makes sure `j <= n`. Write the `O(m + n)` merge version first in an interview, then derive this.

#### 6.13 Variations: what changes in a new problem

| Variation | What changes |
|---|---|
| Exact match | `first_true` with `>=`, then check equality |
| Count of occurrences | `bisect_right − bisect_left` |
| Last value `<= x` | `bisect_right(a, x) − 1` |
| Minimize vs maximize | first True vs last True |
| Rotated with duplicates | `nums[mid] == nums[hi]`: you cannot decide; shrink `hi` by one (worst case `O(n)`) |
| Real-valued answer | fixed number of halvings |
| The check itself costs `O(n)` | total `O(n log R)`; make the check greedy and linear |

#### 6.14 Mistakes, with inputs that expose them

| Mistake | Failing input | What goes wrong |
|---|---|---|
| `lo = mid` with `mid = (lo + hi) // 2` | `lo = 0, hi = 1` | `mid = 0` forever: infinite loop |
| `hi = mid − 1` when `mid` might be the answer | first `>= 4` in `[1, 5]` | skips index 1 |
| `ok(hi)` not guaranteed | first `>= 100` in `[1, 3]` with `hi = n − 1` | returns 1, which is wrong |
| Non-monotone check | unsorted data | discards the answer |
| Wrong range (Koko from 0) | `k = 0` | division by zero |
| Ship capacity starting below `max(w)` | `[10, 1]`, `D = 2`, starting at 1 | the check "fits" a package larger than the ship |
| `mid = (lo + hi) / 2` | any | a float index: `TypeError` |
| Searching the longer array in Median | `[1, 2, 3, 4, 5]` vs `[6]` | `j` goes negative |

#### 6.15 Logic-building drills

**D1. Trace.** `first_true(0, 10, lambda x: x * x >= 50)`: write `lo, hi, mid` each step. What does it return?
**D2. Find the question.** Write the range and `ok(x)` for: (a) "the minimum number of days to make `m` bouquets of `k` adjacent flowers" (`bloomDay[i]` is when flower `i` blooms); (b) "the maximum number of candies each child can get, if each pile can be split but not merged, and there are `k` children"; (c) "the smallest divisor so that the sum of `ceil(nums[i] / d)` is at most `threshold`".
**D3. Spot the bug.**

```python
def lower_bound_bad(a, t):
    lo, hi = 0, len(a) - 1
    while lo < hi:
        mid = (lo + hi) // 2
        if a[mid] < t:
            lo = mid + 1
        else:
            hi = mid
    return lo
```

What does it return for `a = [1, 2, 3]`, `t = 10`? What should it return?
**D4. Rearrange** `first_true`:

```text
A.             lo = mid + 1
B.     return lo
C.         mid = (lo + hi) // 2
D.     while lo < hi:
E.         else:
F. def first_true(lo, hi, ok):
G.             hi = mid
H.         if ok(mid):
```

*Answers.* D1. `(0,10)`: mid 5, 25 ≥ 50? F → lo 6. `(6,10)`: mid 8, 64 T → hi 8. `(6,8)`: mid 7, 49 F → lo 8. Returns **8**. D2. (a) range `min(bloom)..max(bloom)`; `ok(d)` = "by day `d`, the number of runs of `k` adjacent bloomed flowers is at least `m`" (and check `m·k <= n` first). (b) range `1..max(piles)`; `ok(x)` = `sum(p // x) >= k`; maximize → last True (return 0 if even `x = 1` fails). (c) range `1..max(nums)`; `ok(d)` = `sum(ceil(n/d)) <= threshold`; first True. D3. It returns `2`, but no element is `>= 10`, so it should return `3` (`len(a)`). The range must be `0..n`, not `0..n − 1`. D4. F, D, C, H, G, E, A, B.

#### 6.16 Exercises with answers

**Easy.** (1) *Search Insert Position.* (2) *First Bad Version* (an API `is_bad(v)`; find the first bad).
**Medium.** (3) *Find K Closest Elements.* (4) *Minimum Number of Days to Make m Bouquets* (D2a). (5) *Time Based Key-Value Store* (Chapter 8).
**Hard.** (6) *Find Minimum in Rotated Sorted Array II* (with duplicates).

```python
# 1
def search_insert(nums, target):
    n = len(nums)
    return first_true(0, n, lambda i: i == n or nums[i] >= target)
assert search_insert([1, 3, 5, 6], 5) == 2
assert search_insert([1, 3, 5, 6], 7) == 4
assert search_insert([1, 3, 5, 6], 0) == 0

# 2
def first_bad_version(n, is_bad):
    return first_true(1, n, is_bad)
assert first_bad_version(5, lambda v: v >= 4) == 4
assert first_bad_version(1, lambda v: True) == 1

# 3: binary search the START of the window of k
def find_closest_elements(arr, k, x):
    n = len(arr)
    start = first_true(0, n - k, lambda s: s == n - k or x - arr[s] <= arr[s + k] - x)
    return arr[start:start + k]
assert find_closest_elements([1, 2, 3, 4, 5], 4, 3) == [1, 2, 3, 4]
assert find_closest_elements([1, 2, 3, 4, 5], 4, -1) == [1, 2, 3, 4]
assert find_closest_elements([1, 1, 2, 3, 4, 5], 4, 6) == [2, 3, 4, 5]

# 4
def min_days(bloom_day, m, k):
    if m * k > len(bloom_day):
        return -1
    def bouquets(day):
        made = run = 0
        for b in bloom_day:
            if b <= day:
                run += 1
                if run == k:
                    made += 1
                    run = 0
            else:
                run = 0
        return made
    return first_true(min(bloom_day), max(bloom_day), lambda d: bouquets(d) >= m)
assert min_days([1, 10, 3, 10, 2], 3, 1) == 3
assert min_days([1, 10, 3, 10, 2], 3, 2) == -1
assert min_days([7, 7, 7, 7, 12, 7, 7], 2, 3) == 12

# 6
def find_min_with_duplicates(nums):
    lo, hi = 0, len(nums) - 1
    while lo < hi:
        mid = (lo + hi) // 2
        if nums[mid] > nums[hi]:
            lo = mid + 1                      # the minimum is to the right
        elif nums[mid] < nums[hi]:
            hi = mid                          # the minimum is at mid or to the left
        else:
            hi -= 1                           # cannot tell; nums[hi] has a copy at mid, so drop it
    return nums[lo]
assert find_min_with_duplicates([2, 2, 2, 0, 1]) == 0
assert find_min_with_duplicates([1, 3, 5]) == 1
assert find_min_with_duplicates([3, 1, 3]) == 1
```

(3) The window `[s, s + k)` should move right exactly when the element just after it (`arr[s + k]`) is closer to `x` than the element at its start. "Is `x − arr[s] <= arr[s + k] − x`?" is False then True as `s` grows: monotone.

#### 6.17 Interview questions

**Q: When can you use binary search?** When there is an ordered range of candidates and a yes/no check that flips exactly once. A sorted array is the special case where the check is `a[i] >= target`.

**Q: What is binary search on the answer?** Searching the range of possible answers (speeds, capacities, days) with a feasibility check, instead of searching an array.

**Q: How do you avoid infinite loops?** Use `while lo < hi`, `mid = (lo + hi) // 2`, and update with `hi = mid` or `lo = mid + 1`. If you need `lo = mid`, round `mid` **up**.

**Q: What is the complexity of binary search on the answer?** `O(log R × C)`: `R` is the range size, `C` the cost of one check.

**Q: How do you find the minimum of a rotated sorted array?** First position with `nums[i] <= nums[−1]`.

#### 6.18 The ladder: from basic to advanced

| Rung | Problem | New idea | The question that unlocks it |
|---|---|---|---|
| 1 | Binary Search / Search Insert | first True on positions | "Where does `>= target` begin?" |
| 2 | First Bad Version | `ok` is an API call | "Is it monotone?" |
| 3 | First and Last Position | `>=` vs `>` | "Where does the next value begin?" |
| 4 | Sqrt(x) | last True | "Is it 'smallest such that' or 'largest such that'?" |
| 5 | Find Min in Rotated | compare with the last element | "What separates the two sorted parts?" |
| 6 | Search in Rotated | find the pivot, then search a half | "Which half holds the target?" |
| 7 | Koko Eating Bananas | search the answer, greedy check | "Can I check a speed?" |
| 8 | Ship Packages / Split Array | range `max..sum` | "What are the smallest and largest possible answers?" |
| 9 | Magnetic Force | maximize the minimum | "Is smaller always easier?" |
| 10 | Median of Two Sorted Arrays | search a split point | "What makes a split correct?" |

#### 6.19 Pattern card and problem list

| Part | Content |
|---|---|
| **Signal** | sorted; first/last; minimum/maximum such that; minimize the max; rotated; huge ranges |
| **Idea** | find where a monotone yes/no answer flips, halving the range each step |
| **Template** | `while lo < hi: mid = (lo + hi) // 2; if ok(mid): hi = mid else: lo = mid + 1` |
| **Invariant** | the first True is always inside `[lo, hi]` |
| **Traps** | `lo = mid` loops; `ok(hi)` not True; non-monotone checks; wrong range |

| Problem | Difficulty | Hint 1 | Hint 2 |
|---|---|---|---|
| Find Peak Element | medium | Compare with `mid + 1` | Walk uphill |
| Capacity To Ship Packages | medium | Range `max..sum` | Greedy days |
| Koko Eating Bananas | medium | Range `1..max` | Ceiling division |
| Split Array Largest Sum | hard | Same as shipping | Parts `<= k` |
| Magnetic Force | medium | Last True | Greedy placement |
| Median of Two Sorted Arrays | hard | Search a split of the shorter array | `a[i] >= b[j − 1]` |

#### 6.20 Recall quiz (close the book)

1. State the single question every binary search answers.
2. Write `first_true` and explain why it cannot loop forever.
3. Why `hi = mid` and not `hi = mid − 1`?
4. How do you search for the **last** True?
5. Give the range and the check for Ship Packages, and argue monotonicity.
6. How do you find the minimum of a rotated sorted array with one `first_true`?
7. What is the total cost of binary search on the answer?

#### 6.21 Recap

- Binary search finds **where a yes/no answer flips** over an ordered range. A sorted array is only one case.
- **One template:** `while lo < hi`, `mid = (lo + hi) // 2`, `ok → hi = mid`, else `lo = mid + 1`. Make sure `ok(hi)` is True.
- **The skill:** invent the monotone question. "Minimum such that" → first True; "maximum such that" → last True.
- **Binary search on the answer:** range of answers + an `O(n)` greedy check: `O(n log R)`. Ship Packages, Split Array, Koko and Painters are one problem.
- Rotated arrays: compare with the last element. Peaks: compare with the next element.

---

## Chapter 7: Sorting algorithms

**How to read this chapter.** In real code you call `sorted`. You still need to know how sorting works, for three reasons: interviewers ask, the **steps inside** sorting algorithms (the *merge* and the *partition*) solve many other problems, and knowing the costs tells you when sorting is worth it. **Part A** builds the two great ideas from nothing: **merge** two sorted piles (merge sort) and **partition** around a pivot (quicksort). **Part B** shows how to reuse those steps: counting inversions while merging, finding the `k`-th largest by partitioning, sorting linked lists, and sorting in linear time when values are small. **Part C** is practice.

---

### Part A: Understand the tool

#### 7.1 What problem does this solve?

Sorting puts items in order. The simple methods (insertion, selection, bubble) compare items near each other and need `O(n²)` steps. For `n = 100,000` that is about 5 billion steps.

**Divide and conquer** sorts in `O(n log n)` (about 1.7 million steps for the same `n`) by splitting the problem in two:

- **Merge sort:** split in half, sort each half, then **merge** the two sorted halves. The work is in the *merge*.
- **Quicksort:** pick a pivot, **partition** the items into "smaller" and "bigger", then sort each side. The work is in the *partition*.

In one sentence: *split the problem into halves that are easier to solve, and do the hard work either when joining them (merge) or when splitting them (partition).*

#### 7.2 Try it first

Fifteen minutes, with a pencil.

> **Warm-up A.** You have two sorted piles of cards: `[2, 5, 9]` and `[1, 6, 7, 10]`. Combine them into one sorted pile, looking only at the **top card** of each pile. How many comparisons did you make?
>
> **Warm-up B: Count Inversions.** An inversion is a pair `i < j` with `a[i] > a[j]` (a pair "out of order"). How many does `[2, 4, 1, 3, 5]` have? Is there a faster way than checking all pairs?

#### 7.3 Building the idea from nothing

##### Step 1: The slow sorts, and what they waste

**Insertion sort** grows a sorted prefix one item at a time, sliding each new item left until it fits (like sorting cards in your hand).

```python
def insertion_sort(a):
    a = a[:]
    for i in range(1, len(a)):
        x, j = a[i], i - 1
        while j >= 0 and a[j] > x:
            a[j + 1] = a[j]                      # shift bigger items right
            j -= 1
        a[j + 1] = x
    return a

assert insertion_sort([4, 3, 2, 10, 12, 1, 5, 6]) == [1, 2, 3, 4, 5, 6, 10, 12]
```

Each new item may slide past every earlier item: `O(n²)` in the worst case. **But on nearly sorted data it is almost `O(n)`**, because each item slides only a little. That is why Python's own sort uses it for short pieces.

The waste: each comparison moves an item **one place**. To do better, each step must settle **many** relationships at once.

##### Step 2: Merging two sorted piles (Warm-up A)

Look only at the two top cards. The smaller one is the smallest card overall (each pile is sorted, so its top is its smallest). Take it. Repeat.

```text
left: 2 5 9          right: 1 6 7 10          out:
      ↑                     ↑                 compare 2 vs 1 → take 1
      2 5 9                 6 7 10            compare 2 vs 6 → take 2
        5 9                 6 7 10            compare 5 vs 6 → take 5
          9                 6 7 10            compare 9 vs 6 → take 6
          9                   7 10            compare 9 vs 7 → take 7
          9                     10            compare 9 vs 10 → take 9
                                10            left is empty → take the rest: 10
out: 1 2 5 6 7 9 10
```

Each comparison places **one item for good**, so merging piles of total size `n` takes at most `n − 1` comparisons: **`O(n)`**. This is two pointers (Book 2, Chapter 4), one per pile.

##### Step 3: Merge sort: where do sorted piles come from?

**◆ Cover this. If you could merge two sorted halves in `O(n)`, how would you get the two sorted halves?** By sorting each half the same way: split it, sort the quarters, merge them... down to piles of one item, which are already sorted. (This is the recursion "leap of faith", Chapter 5.)

```text
            [5 2 4 6 1 3]
           /             \
      [5 2 4]           [6 1 3]           split
      /     \           /     \
    [5]   [2 4]       [6]   [1 3]
          /   \             /   \
        [2]   [4]         [1]   [3]       single items: sorted
          \   /             \   /
          [2 4]             [1 3]         merge
      \     /           \     /
      [2 4 5]           [1 3 6]           merge
           \             /
            [1 2 3 4 5 6]                 merge
```

**Cost.** The splitting goes `log₂ n` levels deep. On each level, the merges together handle all `n` items: `O(n)` per level. **Total `O(n log n)`, always**, whatever the input.

##### Step 4: Partitioning around a pivot (quicksort's idea)

A different way to split: pick one item, the **pivot**. Move everything smaller to its left and everything bigger to its right. Now the pivot is in its **final sorted position**, and the two sides can be sorted separately: they never need to be merged.

```text
[3 6 8 10 1 2 1], pivot = 3 (say)
after partition: [1 2 1] 3 [6 8 10]       → 3 is final; sort each side
```

If pivots split the data roughly in half, there are about `log n` levels of `O(n)` partitioning work: `O(n log n)` **on average**. If the pivot is always the smallest or largest item (for example, the first item of an already sorted list), one side is empty every time: `n` levels, **`O(n²)`**. A **random** pivot makes that extremely unlikely.

**One picture.** Merge sort: two sorted decks zipped together by always taking the smaller top card. Quicksort: a referee (the pivot) sends shorter people left and taller people right, then each side picks its own referee.

#### 7.4 The tool: the algorithms

**Merge sort.**

```python
def merge(left, right):
    out, i, j = [], 0, 0
    while i < len(left) and j < len(right):
        if left[i] <= right[j]:                  # <= keeps equal items in their original order: STABLE
            out.append(left[i]); i += 1
        else:
            out.append(right[j]); j += 1
    out.extend(left[i:])
    out.extend(right[j:])
    return out

def merge_sort(a):
    if len(a) <= 1:
        return a[:]
    mid = len(a) // 2
    return merge(merge_sort(a[:mid]), merge_sort(a[mid:]))

assert merge([2, 5, 9], [1, 6, 7, 10]) == [1, 2, 5, 6, 7, 9, 10]
assert merge_sort([5, 2, 4, 6, 1, 3]) == [1, 2, 3, 4, 5, 6]
assert merge_sort([]) == [] and merge_sort([3, 3, 1]) == [1, 3, 3]
```

**Partition (Lomuto) and quicksort.** Move the pivot to the end. Walk with `j`; keep everything smaller than the pivot packed at the front, before position `i` (read/write pointers, Book 2). Finally put the pivot at `i`.

```python
import random

def partition(a, lo, hi):
    p = random.randint(lo, hi)
    a[p], a[hi] = a[hi], a[p]                    # the pivot goes to the end
    pivot = a[hi]
    i = lo                                       # a[lo:i] < pivot
    for j in range(lo, hi):
        if a[j] < pivot:
            a[i], a[j] = a[j], a[i]
            i += 1
    a[i], a[hi] = a[hi], a[i]                    # the pivot lands between the two parts
    return i                                     # its final position

def quicksort(a, lo=0, hi=None):
    if hi is None:
        hi = len(a) - 1
    if lo < hi:
        p = partition(a, lo, hi)
        quicksort(a, lo, p - 1)
        quicksort(a, p + 1, hi)

data = [3, 6, 8, 10, 1, 2, 1]
quicksort(data)
assert data == [1, 1, 2, 3, 6, 8, 10]
```

**Trace of one partition** of `[3, 6, 8, 10, 1, 2, 1]` with pivot `2` (moved to the end):

| j | a[j] | `< 2`? | action | i | list |
|---|---|---|---|---|---|
| | | | pivot 2 at the end | 0 | `[3, 6, 8, 10, 1, 1, 2]` |
| 0 | 3 | no | | 0 | same |
| 1 | 6 | no | | 0 | same |
| 2 | 8 | no | | 0 | same |
| 3 | 10 | no | | 0 | same |
| 4 | 1 | yes | swap slots 0, 4 | 1 | `[1, 6, 8, 10, 3, 1, 2]` |
| 5 | 1 | yes | swap slots 1, 5 | 2 | `[1, 1, 8, 10, 3, 6, 2]` |
| end | | | swap pivot into slot 2 | | `[1, 1, 2, 10, 3, 6, 8]` |

The pivot `2` is at index 2: everything before it is smaller, everything after is at least as big.

#### 7.5 Why they are correct

**Merge.** *Invariant:* `out` holds the smallest `len(out)` items of both piles, in order. The next smallest item is one of the two current fronts (each pile is sorted), and we take the smaller. ∎

**Merge sort.** By induction (Chapter 5): one-item lists are sorted; if both halves come back sorted, merging them gives a sorted list.

**Partition.** *Invariant:* `a[lo:i]` are `< pivot`, `a[i:j]` are `>= pivot`, `a[j:hi]` are not yet examined. Each step keeps it. At the end, placing the pivot at `i` puts every smaller item before it and every other item after it. ∎

#### 7.6 What it costs

| Algorithm | Best | Average | Worst | Extra space | Stable? | Notes |
|---|---|---|---|---|---|---|
| insertion sort | `O(n)` | `O(n²)` | `O(n²)` | `O(1)` | yes | great for small or nearly sorted data |
| selection sort | `O(n²)` | `O(n²)` | `O(n²)` | `O(1)` | no | few swaps |
| merge sort | `O(n log n)` | `O(n log n)` | `O(n log n)` | `O(n)` | yes | predictable; good for linked lists |
| quicksort | `O(n log n)` | `O(n log n)` | `O(n²)` | `O(log n)` stack | no | fast in practice; random pivot |
| heap sort | `O(n log n)` | `O(n log n)` | `O(n log n)` | `O(1)` | no | Book 4 |
| counting sort | `O(n + k)` | `O(n + k)` | `O(n + k)` | `O(k)` | yes (if done carefully) | integer values in `0..k` |
| Python `sorted` (Timsort) | `O(n)` | `O(n log n)` | `O(n log n)` | `O(n)` | yes | merge sort + insertion sort, uses existing runs |

**Stable** means items with equal keys keep their original order. It matters when you sort records by one field after another.

**Can comparison sorting beat `O(n log n)`?** No. There are `n!` possible orders, and each comparison has two outcomes, so you need at least `log₂(n!) ≈ n log₂ n` comparisons in the worst case. Counting sort escapes this limit because it does not compare: it uses the values as positions.

---

### Part B: Use the tool

#### 7.7 When to use it: three questions

1. **Do I need the merge step itself?** Counting pairs between two sorted halves (inversions, "smaller after self", reverse pairs), merging sorted lists, sorting a linked list.
2. **Do I need only part of the sorted order?** The `k`-th largest, the median, the top `k` → **partition** (quickselect) instead of a full sort.
3. **Are the values small integers, or is there a fixed set of keys?** → **counting / bucket sort** in `O(n + k)`.

Otherwise, just call `sorted`.

**Words that point to it:** "inversions", "pairs where `i < j` and `a[i] > a[j]`", "count smaller after self", "k-th largest", "median", "sort a linked list", "sort colors", "values in range `0..k`", "implement sort", "in place".

#### 7.8 When NOT to write your own sort

| Situation | Why | Use |
|---|---|---|
| You just need sorted data | the library is faster and tested | `sorted` / `.sort()` |
| You need the top `k` from a stream | items keep arriving | a heap of size `k` (Book 4) |
| You need the `k`-th largest once, `k` small | a heap is simple | `heapq.nlargest(k, a)[-1]` |
| Quicksort on data with many equal values | Lomuto degrades toward `O(n²)` | three-way partition, or `sorted` |
| Sorting very large data that does not fit in memory | needs disk-based merging | external merge sort |

#### 7.9 Reusing the merge and the partition (the key skill)

**The merge step counts "cross pairs".** While merging, the two halves are sorted, so when you take `right[j]` before the remaining `left[i:]`, you know **right now** that `right[j]` is smaller than **all** of `left[i:]`. That is `len(left) − i` pairs at once.

**Worked derivation: Count Inversions (Warm-up B).**
1. *Brute force:* check every pair: `O(n²)`.
2. *Divide:* inversions = inversions inside the left half + inside the right half + **cross** inversions (one item in each half).
3. *Conquer:* the first two come from recursion.
4. *Cross inversions:* a pair `(x in left, y in right)` is an inversion when `x > y`. Sorting each half does not change this count (sorting inside one half does not move items between halves). During the merge, each time we take `y` from the right, every item still waiting in the left is bigger: add `len(left) − i`.

```python
def count_inversions(a):
    def sort(x):
        if len(x) <= 1:
            return x, 0
        mid = len(x) // 2
        left, cl = sort(x[:mid])
        right, cr = sort(x[mid:])
        out, count, i, j = [], cl + cr, 0, 0
        while i < len(left) and j < len(right):
            if left[i] <= right[j]:
                out.append(left[i]); i += 1
            else:
                out.append(right[j]); j += 1
                count += len(left) - i           # right[j] is smaller than every remaining left item
        out += left[i:] + right[j:]
        return out, count
    return sort(a)[1]

assert count_inversions([2, 4, 1, 3, 5]) == 3
assert count_inversions([5, 4, 3, 2, 1]) == 10
assert count_inversions([1, 2, 3]) == 0
```

Final merge for `[2, 4, 1, 3, 5]`: left `[2, 4]`, right `[1, 3, 5]`.

| compare | take | cross inversions added | why |
|---|---|---|---|
| 2 vs 1 | 1 (right) | 2 | 1 is smaller than 2 and 4 |
| 2 vs 3 | 2 (left) | | |
| 4 vs 3 | 3 (right) | 1 | 3 is smaller than 4 |
| 4 vs 5 | 4 (left) | | |

Cross inversions: 3. The halves `[2, 4]` and `[1, 3, 5]` had none inside them. Total `3`.

**The partition step finds the `k`-th element.** After one partition, the pivot is at its final sorted index `p`. If `p` is the index you want, you are done. Otherwise continue on **one** side only.

**Worked derivation: Kth Largest Element (quickselect).**
1. The `k`-th largest is at index `n − k` in sorted order.
2. Partition; compare `p` with `n − k`; keep only the side that contains it.
3. *Average cost:* `n + n/2 + n/4 + ... ≈ 2n` → **`O(n)`**. Worst case `O(n²)` (rare with random pivots).

```python
def kth_largest(nums, k):
    a = nums[:]
    target = len(a) - k
    lo, hi = 0, len(a) - 1
    while True:
        p = partition(a, lo, hi)
        if p == target:
            return a[p]
        if p < target:
            lo = p + 1                           # the answer is to the right
        else:
            hi = p - 1                           # the answer is to the left

assert kth_largest([3, 2, 1, 5, 6, 4], 2) == 5
assert kth_largest([3, 2, 3, 1, 2, 4, 5, 5, 6], 4) == 4
assert kth_largest([7], 1) == 7
```

| Method for the `k`-th largest | Time | Space |
|---|---|---|
| sort, then index | `O(n log n)` | `O(n)` |
| min-heap of size `k` (Book 4) | `O(n log k)` | `O(k)` |
| quickselect | `O(n)` average, `O(n²)` worst | `O(1)` extra |

#### 7.10 The families: how to set each one up

| Family | Core step | Example |
|---|---|---|
| **Merge** | merge two sorted lists | Merge Sorted Array, Merge Two Lists, Sort List |
| **Merge + count** | count cross pairs during the merge | Inversions, Reverse Pairs, Count Smaller After Self |
| **Partition** | split around a pivot | Quicksort, Sort Colors (three-way) |
| **Quickselect** | partition, keep one side | Kth Largest, K Closest Points, Top K |
| **Counting / bucket** | values (or counts) as indices | Sort Colors, Top K Frequent, Maximum Gap |
| **Custom order** | a comparison rule | Largest Number (Book 2), sort by several keys |

```text
Counting pairs out of order?                   → merge + count
The k-th / top k without a full sort?          → quickselect (or a heap)
Linked list to sort?                           → merge sort on nodes
Small integer values?                          → counting sort
Many equal values to partition?                → three-way partition
Otherwise                                       → sorted()
```

#### 7.11 Reductions

**Three-way partition (Dutch national flag).** When values repeat a lot, split into `< pivot`, `== pivot`, `> pivot` in one pass. Sort Colors (only `0`, `1`, `2`) is exactly this with pivot `1`.

```python
def sort_colors(a):
    low, mid, high = 0, 0, len(a) - 1            # a[:low] = 0, a[low:mid] = 1, a[high+1:] = 2
    while mid <= high:
        if a[mid] == 0:
            a[low], a[mid] = a[mid], a[low]
            low += 1
            mid += 1
        elif a[mid] == 1:
            mid += 1
        else:
            a[mid], a[high] = a[high], a[mid]
            high -= 1                            # do not advance mid: the swapped-in item is unknown

c = [2, 0, 2, 1, 1, 0]
sort_colors(c)
assert c == [0, 0, 1, 1, 2, 2]
```

**Counting sort** (values in `0..k`):

```python
def counting_sort(nums, k):
    counts = [0] * (k + 1)
    for x in nums:
        counts[x] += 1
    out = []
    for value, c in enumerate(counts):
        out.extend([value] * c)
    return out

assert counting_sort([3, 1, 2, 3, 0, 1], 3) == [0, 1, 1, 2, 3, 3]
```

**Bucket sort by frequency** (Top K Frequent, Book 2, Chapter 2) is counting sort on the counts.

---

### Part C: Practice

#### 7.12 Worked problems, with the thinking written out

##### Problem 1: Sort List (merge sort on a linked list)

**Think.** Linked lists have no random access, so quicksort's partition is awkward, but **merging** needs only the fronts. Split at the middle (fast and slow pointers, Chapter 4), **cut**, sort each half, merge.

```python
class ListNode:
    def __init__(self, val=0, next=None):
        self.val, self.next = val, next

def build(values):
    head = None
    for v in reversed(values):
        head = ListNode(v, head)
    return head

def to_list(head):
    out = []
    while head:
        out.append(head.val)
        head = head.next
    return out

def merge_lists(a, b):
    dummy = tail = ListNode()
    while a and b:
        if a.val <= b.val:
            tail.next, a = a, a.next
        else:
            tail.next, b = b, b.next
        tail = tail.next
    tail.next = a or b
    return dummy.next

def sort_list(head):
    if not head or not head.next:
        return head
    slow, fast = head, head.next                 # slow stops at the end of the first half
    while fast and fast.next:
        slow, fast = slow.next, fast.next.next
    second = slow.next
    slow.next = None                             # cut
    return merge_lists(sort_list(head), sort_list(second))

assert to_list(sort_list(build([4, 2, 1, 3]))) == [1, 2, 3, 4]
assert to_list(sort_list(build([-1, 5, 3, 4, 0]))) == [-1, 0, 3, 4, 5]
assert sort_list(None) is None
```

##### Problem 2: Reverse Pairs (merge + a separate counting pass)

**Restate.** Count pairs `i < j` with `a[i] > 2 × a[j]`.

**Think.** Same divide and conquer as inversions, but the condition `x > 2y` is not the condition the merge uses (`x > y`). So, **before** merging, count with a separate two-pointer pass over the two sorted halves: for each `x` in the left (increasing), move `j` forward while `x > 2 × right[j]`. Because the left is increasing, `j` never moves back: `O(n)` per level.

```python
def reverse_pairs(nums):
    def sort(x):
        if len(x) <= 1:
            return x, 0
        mid = len(x) // 2
        left, cl = sort(x[:mid])
        right, cr = sort(x[mid:])
        count, j = cl + cr, 0
        for v in left:
            while j < len(right) and v > 2 * right[j]:
                j += 1
            count += j                           # right[0..j-1] all satisfy v > 2 * right[k]
        return sorted(left + right), count       # merging; sorted() on two runs is fine here
    return sort(nums)[1]

assert reverse_pairs([1, 3, 2, 3, 1]) == 2
assert reverse_pairs([2, 4, 3, 5, 1]) == 3
```

(`sorted(left + right)` is a shortcut: Timsort detects the two sorted runs and merges them in linear time. Use the `merge` function if asked to do it by hand.)

##### Problem 3: Count of Smaller Numbers After Self

**Restate.** For each `i`, count how many `j > i` have `nums[j] < nums[i]`.

**Think.** That is "inversions, per item". Sort **indices** with merge sort. When an item from the **left** half is placed, every right-half item already placed before it is smaller and comes after it: add that number to its count.

```python
def count_smaller(nums):
    counts = [0] * len(nums)

    def sort(idx):
        if len(idx) <= 1:
            return idx
        mid = len(idx) // 2
        left, right = sort(idx[:mid]), sort(idx[mid:])
        out, i, j = [], 0, 0
        while i < len(left) or j < len(right):
            if j == len(right) or (i < len(left) and nums[left[i]] <= nums[right[j]]):
                counts[left[i]] += j             # j right-half items are smaller and come later
                out.append(left[i]); i += 1
            else:
                out.append(right[j]); j += 1
        return out

    sort(list(range(len(nums))))
    return counts

assert count_smaller([5, 2, 6, 1]) == [2, 1, 1, 0]
assert count_smaller([-1, -1]) == [0, 0]
assert count_smaller([]) == []
```

##### Problem 4: K Closest Points to Origin (quickselect by distance)

```python
def k_closest(points, k):
    pts = points[:]
    def dist(p):
        return p[0] * p[0] + p[1] * p[1]
    lo, hi = 0, len(pts) - 1
    while lo < hi:
        p = random.randint(lo, hi)
        pts[p], pts[hi] = pts[hi], pts[p]
        pivot, i = dist(pts[hi]), lo
        for j in range(lo, hi):
            if dist(pts[j]) < pivot:
                pts[i], pts[j] = pts[j], pts[i]
                i += 1
        pts[i], pts[hi] = pts[hi], pts[i]
        if i == k - 1:
            break
        if i < k - 1:
            lo = i + 1
        else:
            hi = i - 1
    return pts[:k]

assert sorted(k_closest([[1, 3], [-2, 2]], 1)) == [[-2, 2]]
assert sorted(k_closest([[3, 3], [5, -1], [-2, 4]], 2)) == [[-2, 4], [3, 3]]
```

##### Problem 5: Maximum Gap (bucket idea, `O(n)`)

**Restate.** The largest difference between successive values in sorted order, in linear time.

**Think.** With `n` values between `lo` and `hi`, the average gap is `(hi − lo) / (n − 1)`, so the maximum gap is **at least** that. Make buckets narrower than the average gap: the maximum gap can then never be **inside** one bucket; it lies between the max of one non-empty bucket and the min of the next. Keep only each bucket's min and max.

```python
def maximum_gap(nums):
    if len(nums) < 2:
        return 0
    lo, hi = min(nums), max(nums)
    if lo == hi:
        return 0
    n = len(nums)
    size = max(1, (hi - lo) // (n - 1))          # bucket width <= the average gap
    count = (hi - lo) // size + 1
    mins, maxs = [None] * count, [None] * count
    for x in nums:
        b = (x - lo) // size
        mins[b] = x if mins[b] is None else min(mins[b], x)
        maxs[b] = x if maxs[b] is None else max(maxs[b], x)
    best, prev = 0, lo
    for b in range(count):
        if mins[b] is not None:
            best = max(best, mins[b] - prev)
            prev = maxs[b]
    return best

assert maximum_gap([3, 6, 9, 1]) == 3
assert maximum_gap([10]) == 0
assert maximum_gap([1, 10000000]) == 9999999
assert maximum_gap([1, 1, 1, 1]) == 0
```

#### 7.13 Variations: what changes in a new problem

| Variation | What changes |
|---|---|
| Count `a[i] > a[j]` | merge + `len(left) − i` |
| Count `a[i] > 2 a[j]` | a separate two-pointer count before merging |
| Count per item | sort indices; credit each left item |
| `k`-th smallest vs largest | the target index `k − 1` vs `n − k` |
| Many duplicates | three-way partition |
| Sort stably by several keys | sort by the minor key, then the major key (stable) |

#### 7.14 Mistakes, with inputs that expose them

| Mistake | Failing input | What goes wrong |
|---|---|---|
| Using `<` in the merge for equal items | records with equal keys | not stable |
| Fixed pivot (first or last) | an already sorted list of 10⁴ items | `O(n²)` and deep recursion |
| Lomuto with many duplicates | `[1] * 10**4` | `O(n²)` |
| Quickselect target `k` instead of `n − k` | `kth_largest([3, 2, 1], 1)` | returns 1 instead of 3 |
| Counting inversions after merging | count step placed after the halves are combined | the halves are no longer separate |
| Not cutting the list in Sort List | any | infinite recursion |
| Forgetting `high` does not advance `mid` in Dutch flag | `[2, 0, 1]` | an unchecked item is skipped |

#### 7.15 Logic-building drills

**D1. Trace** `merge([1, 4, 7], [2, 3, 8])`, counting comparisons.
**D2. Predict.** `count_inversions([3, 1, 2])`. `count_smaller([2, 0, 1])`.
**D3. Choose.** (a) "Find the median of an unsorted array" (b) "Sort 10⁷ ages (0..120)" (c) "Sort a linked list in `O(n log n)` with `O(1)` extra space" (d) "Count pairs with `a[i] > a[j]` and `i < j`".
**D4. Spot the bug.**

```python
def merge_bad(a, b):
    out, i, j = [], 0, 0
    while i < len(a) and j < len(b):
        if a[i] < b[j]:
            out.append(a[i]); i += 1
        else:
            out.append(b[j]); j += 1
    return out
```

**D5. Rearrange** the partition:

```text
A.     a[i], a[hi] = a[hi], a[i]
B.             i += 1
C.     pivot, i = a[hi], lo
D.     return i
E.         if a[j] < pivot:
F.     for j in range(lo, hi):
G.             a[i], a[j] = a[j], a[i]
H. def partition(a, lo, hi):
```

*Answers.* D1. 1 vs 2 → 1; 4 vs 2 → 2; 4 vs 3 → 3; 4 vs 8 → 4; 7 vs 8 → 7; left empty → 8. Five comparisons; `[1, 2, 3, 4, 7, 8]`. D2. 2 (`(3,1)`, `(3,2)`). `[2, 0, 0]`. D3. (a) quickselect for index `n // 2` (and `n // 2 − 1` for even `n`); (b) counting sort; (c) merge sort on nodes (bottom-up merge sort achieves `O(1)` extra; the recursive version uses `O(log n)` stack); (d) merge sort with counting. D4. It forgets the leftovers: `out` must be extended with `a[i:]` and `b[j:]`. D5. H, C, F, E, G, B, A, D.

#### 7.16 Exercises with answers

**Easy.** (1) *Merge Sorted Array* (Book 2, fill from the back). (2) *Sort an array* with insertion sort; when is it the right choice?
**Medium.** (3) *Sort an Array* in `O(n log n)` without `sorted`. (4) *Wiggle Sort* (`a[0] <= a[1] >= a[2] <= a[3] ...`, in one pass).
**Hard.** (5) *Count of Range Sum:* the number of subarray sums in `[lower, upper]` (merge sort on prefix sums).

```python
# 2: right choice for tiny or nearly sorted inputs
assert insertion_sort([1, 2, 4, 3, 5]) == [1, 2, 3, 4, 5]

# 3
assert merge_sort([5, 1, 1, 2, 0, 0]) == [0, 0, 1, 1, 2, 5]

# 4: at each i, swap if the pair breaks the required direction
def wiggle_sort(a):
    for i in range(len(a) - 1):
        if (i % 2 == 0 and a[i] > a[i + 1]) or (i % 2 == 1 and a[i] < a[i + 1]):
            a[i], a[i + 1] = a[i + 1], a[i]
    return a
w = wiggle_sort([3, 5, 2, 1, 6, 4])
assert all((w[i] <= w[i + 1]) if i % 2 == 0 else (w[i] >= w[i + 1]) for i in range(len(w) - 1))

# 5: count pairs of prefix sums P[i] < P[j] with lower <= P[j] - P[i] <= upper
def count_range_sum(nums, lower, upper):
    prefix = [0]
    for x in nums:
        prefix.append(prefix[-1] + x)

    def sort(p):
        if len(p) <= 1:
            return p, 0
        mid = len(p) // 2
        left, cl = sort(p[:mid])
        right, cr = sort(p[mid:])
        count, lo_ptr, hi_ptr = cl + cr, 0, 0
        for v in left:                           # for each earlier prefix, count later ones in range
            while lo_ptr < len(right) and right[lo_ptr] - v < lower:
                lo_ptr += 1
            while hi_ptr < len(right) and right[hi_ptr] - v <= upper:
                hi_ptr += 1
            count += hi_ptr - lo_ptr
        return sorted(left + right), count

    return sort(prefix)[1]

assert count_range_sum([-2, 5, -1], -2, 2) == 3
assert count_range_sum([0], 0, 0) == 1
```

(5) A subarray sum is `P[j] − P[i]` (Book 2, Chapter 6). Counting pairs `i < j` with that difference in range is a "cross pairs" count, so merge sort on the prefix sums handles it in `O(n log n)`.

#### 7.17 Interview questions

**Q: Merge sort or quicksort?** Merge sort: always `O(n log n)`, stable, `O(n)` extra space, good for linked lists. Quicksort: in place, usually faster in practice, `O(n²)` worst case (made unlikely by a random pivot), not stable.

**Q: What does Python use?** Timsort: a stable merge sort that finds existing sorted runs and uses insertion sort on short pieces. `O(n)` on sorted input, `O(n log n)` worst case.

**Q: Why can't comparison sorts beat `O(n log n)`?** There are `n!` orders, each comparison gives one bit, so at least `log₂ n!` ≈ `n log n` comparisons are needed.

**Q: How do you find the `k`-th largest element?** Quickselect (average `O(n)`), a size-`k` min-heap (`O(n log k)`), or sorting (`O(n log n)`).

**Q: How do you count inversions in `O(n log n)`?** Merge sort; when taking from the right half, add the number of items left in the left half.

#### 7.18 The ladder: from basic to advanced

| Rung | Problem | New idea | The question that unlocks it |
|---|---|---|---|
| 1 | Insertion sort | grow a sorted prefix | "Where does this item belong?" |
| 2 | Merge two sorted lists | take the smaller front | "Which item is certainly next?" |
| 3 | Merge sort | divide, sort halves, merge | "Where do sorted halves come from?" |
| 4 | Partition / quicksort | pivot in its final place | "What does one partition settle?" |
| 5 | Sort Colors | three-way partition | "What if many items equal the pivot?" |
| 6 | Kth Largest (quickselect) | keep one side | "Which side contains the answer?" |
| 7 | Sort List | merge sort on nodes | "Which step needs no random access?" |
| 8 | Count Inversions | count during the merge | "What does the merge know about pairs?" |
| 9 | Count Smaller After Self | sort indices, credit per item | "Whose count does this pair add to?" |
| 10 | Count of Range Sum | merge sort on prefix sums | "Is this a cross-pair count in disguise?" |

#### 7.19 Pattern card and problem list

| Part | Content |
|---|---|
| **Signal** | inversions/cross pairs; `k`-th element; sort a list; small integer values |
| **Idea** | divide and conquer: merge (work when joining) or partition (work when splitting) |
| **Template** | `merge(sort(left), sort(right))`; `p = partition(a, lo, hi)` |
| **Invariant** | merge: `out` is the smallest items so far, in order; partition: `a[lo:i] < pivot` |
| **Traps** | fixed pivots; duplicates; `k` vs `n − k`; missing leftovers; not cutting lists |

| Problem | Difficulty | Hint 1 | Hint 2 |
|---|---|---|---|
| Sort an Array | medium | Merge sort | Avoid quicksort's worst case |
| Kth Largest Element | medium | Quickselect | Or a heap (Book 4) |
| Sort Colors | medium | Three pointers | Do not advance `mid` after a swap with `high` |
| Sort List | medium | Fast/slow split | Merge |
| Count of Smaller Numbers After Self | hard | Sort indices | Credit left items |
| Reverse Pairs | hard | Count before merging | Two pointers on sorted halves |

#### 7.20 Recall quiz (close the book)

1. Why is merging two sorted lists `O(n)`?
2. Draw the merge sort split tree for 8 items. How many levels? How much work per level?
3. What does one partition guarantee about the pivot?
4. Why is quicksort `O(n²)` in the worst case, and how do you avoid it?
5. How does the merge step count inversions?
6. Why is quickselect `O(n)` on average?
7. When does counting sort beat `O(n log n)`?

#### 7.21 Recap

- **Merge sort:** split, sort halves, **merge** (`O(n)` per level, `log n` levels): `O(n log n)` always, stable, `O(n)` space.
- **Quicksort:** **partition** around a random pivot (the pivot lands in its final place), sort each side: `O(n log n)` average.
- **Reuse the steps:** the merge counts cross pairs (inversions, smaller after self, range sums); the partition finds the `k`-th element (quickselect, `O(n)` average).
- **No comparisons:** counting and bucket sorts run in `O(n + k)` when values are small.
- In everyday code, use `sorted`. Know these algorithms for their steps and their costs.

---

## Chapter 8: Design problems

**How to read this chapter.** A "design" problem gives you an **interface** (a class with methods) and a **cost target** for each method, usually `O(1)` or `O(log n)`. No single data structure meets every target, so you **combine** two or three and keep them in agreement. **Part A** builds the method on the LRU cache, the most famous design problem. **Part B** gives the recipe, a table of "which structure makes which operation cheap", and the common combinations. **Part C** works through the classic problems. This is also how real systems are built.

---

### Part A: Understand the tool

#### 8.1 What problem does this solve?

Interviewers often say: *"Implement a class that supports `get` and `put` in `O(1)`"*, or *"a stack that also returns its minimum in `O(1)`"*, or *"a set with insert, delete and random-element, all `O(1)`"*.

Each single structure is fast at some operations and slow at others:

| Structure | Fast | Slow |
|---|---|---|
| list (array) | index, append, pop at the end, random choice | search by value, insert/delete in the middle |
| dict / set | lookup, insert, delete by key | order, min/max, random choice |
| linked list (doubly) | insert/delete at a node you hold, move a node to the front | finding a node by key |
| heap | min/max, push, pop the min | search, delete arbitrary items |
| sorted list + `bisect` | search by value, rank, range queries | insertion (`O(n)` shift) |
| deque | both ends | the middle |

**The trick is to use two structures that cover each other's weaknesses**, and to update both on every operation so they always describe the same data.

In one sentence: *list every operation and its cost target; give each operation a structure that makes it cheap; link the structures; and keep them in sync.*

#### 8.2 Try it first

Fifteen minutes, with a pencil.

> **Warm-up: LRU Cache.** A cache holds at most `capacity` keys. `get(key)` returns the value (or `−1`) and marks the key as **most recently used**. `put(key, value)` inserts or updates and marks it most recent; if the cache is over capacity, it evicts the **least recently used** key. Both must be `O(1)`.
>
> Try each single structure: a dict, a list ordered by recency, a linked list. Which operation is slow in each?

#### 8.3 Building the idea from nothing

##### Step 1: List the operations and their costs

| Operation needed | Inside `get` / `put` | Target |
|---|---|---|
| A. find the value for a key | `get`, `put` (update) | `O(1)` |
| B. mark a key as most recent | `get`, `put` | `O(1)` |
| C. find the least recently used key | `put` (evict) | `O(1)` |
| D. remove a key | `put` (evict) | `O(1)` |

##### Step 2: Try one structure at a time

| Attempt | A: find | B: move to most recent | C: find the oldest | D: remove |
|---|---|---|---|---|
| dict only | `O(1)` ✓ | no order at all ✗ | ✗ | `O(1)` ✓ |
| list ordered by recency | `O(n)` search ✗ | `O(n)` (remove + append) ✗ | `O(1)` (the front) ✓ | `O(n)` shift ✗ |
| doubly linked list ordered by recency | `O(n)` walk ✗ | `O(1)` if you **hold** the node ✓ | `O(1)` (the tail) ✓ | `O(1)` if you hold the node ✓ |

**◆ Cover this. The linked list is good at everything except one thing. Which, and which structure fixes it?** It cannot **find** the node for a key without walking. A **dict** can: map each key directly to its **node**. Then:

- `get`: dict → node (`O(1)`); unlink the node and put it at the front (`O(1)`).
- `put` (new key): create a node at the front, add it to the dict; if over capacity, take the **tail** node, unlink it, and delete its key from the dict.

```text
dict:   key → node                          (finds a node in O(1))
list:   head ⇄ [most recent] ⇄ ... ⇄ [least recent] ⇄ tail     (keeps the order)
```

##### Step 3: Why doubly linked, and why the node stores its key

- To remove a node in `O(1)`, you must reach its **previous** node. A singly linked list would need a walk. A **doubly** linked list stores `prev` too.
- When evicting the tail node, you must also delete its entry from the dict. The node must know its **key** to do that.

##### Step 4: Dummy head and tail

Inserting at the front, or removing the last real node, are special cases (the list could become empty). Two **dummy** nodes, one at each end, make every real node have a neighbor on both sides. Then there are no special cases at all.

```text
empty:   head ⇄ tail
one key: head ⇄ [k1] ⇄ tail
```

##### Step 5: The invariant

> **The dict and the list always contain exactly the same keys. The list is ordered from most recently used (next to `head`) to least recently used (next to `tail`). The number of keys never exceeds the capacity after a `put` finishes.**

Every method must leave this true.

**One picture.** A librarian with a card index (the dict: "where is this book?") and a shelf in order of last use (the list). Each card says exactly where its book sits on the shelf.

#### 8.4 The tool: the LRU cache, built

```python
class _Node:
    __slots__ = ("key", "val", "prev", "next")
    def __init__(self, key=0, val=0):
        self.key, self.val = key, val
        self.prev = self.next = None

class LRUCache:
    def __init__(self, capacity):
        self.capacity = capacity
        self.map = {}                            # key -> node
        self.head, self.tail = _Node(), _Node()  # dummies: head.next is the most recent
        self.head.next, self.tail.prev = self.tail, self.head

    def _unlink(self, node):                     # O(1): needs prev and next
        node.prev.next = node.next
        node.next.prev = node.prev

    def _push_front(self, node):                 # O(1): right after the head dummy
        node.prev, node.next = self.head, self.head.next
        self.head.next.prev = node
        self.head.next = node

    def get(self, key):
        node = self.map.get(key)
        if node is None:
            return -1
        self._unlink(node)
        self._push_front(node)                   # now the most recent
        return node.val

    def put(self, key, value):
        node = self.map.get(key)
        if node:
            node.val = value
            self._unlink(node)
            self._push_front(node)
            return
        if len(self.map) == self.capacity:
            lru = self.tail.prev                 # the least recently used
            self._unlink(lru)
            del self.map[lru.key]                # the node knows its key
        node = _Node(key, value)
        self.map[key] = node
        self._push_front(node)

cache = LRUCache(2)
cache.put(1, 1)
cache.put(2, 2)
assert cache.get(1) == 1                         # order now: 1, 2
cache.put(3, 3)                                  # evicts 2
assert cache.get(2) == -1
cache.put(4, 4)                                  # evicts 1
assert cache.get(1) == -1
assert cache.get(3) == 3 and cache.get(4) == 4
cache.put(4, 40)                                 # update an existing key
assert cache.get(4) == 40 and len(cache.map) == 2
```

**Trace** with capacity 2 (the list from most to least recent):

| call | list after | dict keys | note |
|---|---|---|---|
| put(1, 1) | 1 | {1} | |
| put(2, 2) | 2, 1 | {1, 2} | |
| get(1) → 1 | 1, 2 | {1, 2} | 1 moves to the front |
| put(3, 3) | 3, 1 | {1, 3} | full: evict the tail, 2 |
| get(2) → −1 | 3, 1 | | |
| put(4, 4) | 4, 3 | {3, 4} | evict 1 |

**The Python shortcut.** `collections.OrderedDict` is exactly "a dict plus a doubly linked list of its keys", with `move_to_end` and `popitem(last=False)` in `O(1)`. Use it in practice; build the manual version when the interviewer asks you to.

```python
from collections import OrderedDict

class LRUCacheOD:
    def __init__(self, capacity):
        self.capacity, self.data = capacity, OrderedDict()

    def get(self, key):
        if key not in self.data:
            return -1
        self.data.move_to_end(key)               # most recent at the END here
        return self.data[key]

    def put(self, key, value):
        if key in self.data:
            self.data.move_to_end(key)
        self.data[key] = value
        if len(self.data) > self.capacity:
            self.data.popitem(last=False)        # the oldest is at the FRONT

c = LRUCacheOD(2)
c.put(1, 1); c.put(2, 2); c.get(1); c.put(3, 3)
assert c.get(2) == -1 and c.get(1) == 1 and c.get(3) == 3
```

#### 8.5 The recipe

1. **Write the interface** and the **cost target** of every method.
2. **Break each method into primitive operations** (find, insert, delete, move, min, random, order...).
3. **For each primitive, pick a structure** that does it within the target (use the table in 8.1).
4. **Link the structures**: the dict usually maps a key to a position or node in the other structure.
5. **Write the invariant** that ties them together.
6. **Write each method** so that it updates **every** structure.
7. **Test with a script**: a sequence of calls with expected results, including empty, full, existing-key and single-item cases.

#### 8.6 What it costs

Each method's cost is the **sum** of its primitive operations. Space is usually `O(n)` per structure, so the combination is still `O(n)`, with a constant factor for the extra copies or pointers. Say both in an interview.

---

### Part B: Use the tool

#### 8.7 When to use it: three questions

1. **Is the problem "implement a class" with several methods and stated costs?**
2. **Does any single structure miss one of the targets?** (If one structure meets them all, use it.)
3. **Can a dict give me a direct handle (index or node) into the second structure?** That handle is usually the link.

**Words that point to it:** "design", "implement", "data structure", "all operations in `O(1)`", "average `O(1)`", "LRU", "LFU", "getRandom", "getMin", "snapshot", "time-based", "browser history", "hit counter", "leaderboard".

#### 8.8 Common combinations

| Need | Combination | Link | Example |
|---|---|---|---|
| key lookup + recency order | dict + doubly linked list | key → node | LRU Cache |
| key lookup + frequency, then recency | dict + dict of `freq → OrderedDict` + `min_freq` | key → freq | LFU Cache |
| membership + random element | list + dict | value → index in the list | Insert Delete GetRandom |
| a stack + its minimum | stack of `(value, min so far)` | none | Min Stack |
| a queue from stacks | two stacks | lazy transfer | Queue using Stacks |
| values by time | dict of sorted lists | `bisect` on timestamps | Time Based Key-Value Store |
| a running median | two heaps | balance their sizes | Find Median from Data Stream (Book 4) |
| back / forward | a list + a cursor (or two stacks) | cut the forward part on a new visit | Browser History |

#### 8.9 Choosing the link (the key skill)

The link answers the question:

> **"When one structure finds the item, how do I find the same item in the other structure in `O(1)`?"**

**Worked derivation: Insert Delete GetRandom O(1).**
1. *Operations:* insert a value; remove a value; return a uniformly random value. All average `O(1)`.
2. *Random needs indexing:* `random.choice(list)` is `O(1)`. A set cannot do it.
3. *Removing from a list is `O(n)`*, unless you remove the **last** item. And order does not matter here...
4. *So:* to remove `x`, **move the last item into `x`'s slot**, then pop the end. That needs `x`'s **index**: a dict `value → index` (the link).
5. *Invariant:* `items[index[v]] == v` for every stored `v`, and `len(items) == len(index)`.

```python
import random

class RandomizedSet:
    def __init__(self):
        self.items = []
        self.index = {}                          # value -> position in items

    def insert(self, val):
        if val in self.index:
            return False
        self.index[val] = len(self.items)
        self.items.append(val)
        return True

    def remove(self, val):
        if val not in self.index:
            return False
        i = self.index[val]
        last = self.items[-1]
        self.items[i] = last                     # move the last item into the hole
        self.index[last] = i
        self.items.pop()
        del self.index[val]                      # do this AFTER the line above, in case last == val
        return True

    def get_random(self):
        return random.choice(self.items)

rs = RandomizedSet()
assert rs.insert(1) is True and rs.insert(1) is False
assert rs.insert(2) is True
assert rs.remove(1) is True and rs.remove(1) is False
assert rs.get_random() == 2
assert rs.insert(3) and rs.remove(3) and rs.items == [2] and rs.index == {2: 0}
```

**◆ Cover this. Why must `del self.index[val]` come after `self.index[last] = i`?** When `val` is itself the last item, `last == val`. The line `self.index[last] = i` re-adds it; deleting afterwards removes it for good. In the other order, the entry would come back.

**Worked derivation: Min Stack.**
1. *Operations:* push, pop, top, get_min, all `O(1)`.
2. *A plain variable for the minimum fails on pop:* if you pop the minimum, what is the new one?
3. *Store the minimum **at the time of each push**:* each entry is `(value, min of everything at or below it)`. Popping restores the previous minimum automatically.

```python
class MinStack:
    def __init__(self):
        self.stack = []                          # (value, minimum so far)

    def push(self, x):
        m = min(x, self.stack[-1][1]) if self.stack else x
        self.stack.append((x, m))

    def pop(self):
        self.stack.pop()

    def top(self):
        return self.stack[-1][0]

    def get_min(self):
        return self.stack[-1][1]

ms = MinStack()
for x in (-2, 0, -3):
    ms.push(x)
assert ms.get_min() == -3
ms.pop()
assert ms.top() == 0 and ms.get_min() == -2
```

#### 8.10 The families

| Family | Core trick |
|---|---|
| **Cache** (LRU, LFU) | dict + linked order (per frequency for LFU) |
| **Augmented stack/queue** (Min Stack, Max Queue) | store extra facts with each item, or a monotonic deque |
| **Random access set** | list + value → index, swap with last |
| **Time-indexed** (TimeMap, Snapshot Array) | per-key sorted history + `bisect` |
| **Counters over time** (Hit Counter, Recent Calls) | queue with expiry |
| **History** (Browser) | list + cursor |
| **Streaming statistics** (median, top `k`) | heaps (Book 4) |

---

### Part C: Practice

#### 8.11 Worked problems, with the thinking written out

##### Problem 1: Implement Queue using Stacks (amortized `O(1)`)

**Think.** A stack reverses order. Two reversals restore it. Push onto an `inbox` stack. To pop, if the `outbox` is empty, pour the whole inbox into it (reversing it); then pop the outbox.

**Why amortized `O(1)`:** each item is moved from inbox to outbox **at most once** in its life. Over `n` operations, at most `n` moves in total.

```python
class MyQueue:
    def __init__(self):
        self.inbox, self.outbox = [], []

    def push(self, x):
        self.inbox.append(x)

    def _shift(self):
        if not self.outbox:
            while self.inbox:
                self.outbox.append(self.inbox.pop())

    def pop(self):
        self._shift()
        return self.outbox.pop()

    def peek(self):
        self._shift()
        return self.outbox[-1]

    def empty(self):
        return not self.inbox and not self.outbox

q = MyQueue()
q.push(1); q.push(2)
assert q.peek() == 1 and q.pop() == 1
q.push(3)
assert q.pop() == 2 and q.pop() == 3 and q.empty()
```

**The pitfall:** pouring when the outbox is **not** empty would put newer items on top of older ones and break the order. Pour only when it is empty.

##### Problem 2: Time Based Key-Value Store

**Restate.** `set(key, value, timestamp)` (timestamps for a key arrive in increasing order). `get(key, timestamp)` returns the value set at the **latest time `<= timestamp`**, or `""`.

**Think.** Per key, keep two parallel lists (times and values), automatically sorted because times increase. "Latest time `<= t`" is `bisect_right(times, t) − 1` (Chapter 6).

```python
from bisect import bisect_right
from collections import defaultdict

class TimeMap:
    def __init__(self):
        self.times = defaultdict(list)
        self.values = defaultdict(list)

    def set(self, key, value, timestamp):
        self.times[key].append(timestamp)
        self.values[key].append(value)

    def get(self, key, timestamp):
        times = self.times.get(key, [])
        i = bisect_right(times, timestamp) - 1
        return self.values[key][i] if i >= 0 else ""

tm = TimeMap()
tm.set("foo", "bar", 1)
assert tm.get("foo", 1) == "bar" and tm.get("foo", 3) == "bar"
tm.set("foo", "bar2", 4)
assert tm.get("foo", 4) == "bar2" and tm.get("foo", 5) == "bar2"
assert tm.get("foo", 0) == "" and tm.get("nope", 1) == ""
```

`set` is `O(1)`, `get` is `O(log n)`. Note `self.times.get(key, [])` instead of `self.times[key]` in `get`: reading a `defaultdict` would silently create empty entries for unknown keys.

##### Problem 3: Design Browser History

**Think.** A list of visited pages and a cursor. `visit` cuts off any "forward" pages after the cursor, then appends. `back` / `forward` move the cursor within bounds.

```python
class BrowserHistory:
    def __init__(self, homepage):
        self.pages = [homepage]
        self.cur = 0

    def visit(self, url):
        del self.pages[self.cur + 1:]            # a new visit erases the forward history
        self.pages.append(url)
        self.cur += 1

    def back(self, steps):
        self.cur = max(0, self.cur - steps)
        return self.pages[self.cur]

    def forward(self, steps):
        self.cur = min(len(self.pages) - 1, self.cur + steps)
        return self.pages[self.cur]

b = BrowserHistory("leetcode.com")
for u in ("google.com", "facebook.com", "youtube.com"):
    b.visit(u)
assert b.back(1) == "facebook.com" and b.back(1) == "google.com"
assert b.forward(1) == "facebook.com"
b.visit("linkedin.com")
assert b.forward(2) == "linkedin.com"
assert b.back(2) == "google.com" and b.back(7) == "leetcode.com"
```

(`del self.pages[...]` is `O(k)` for the `k` removed pages; each page is removed at most once, so it is amortized `O(1)`. For strict `O(1)`, keep the list and a separate `end` index instead of deleting.)

##### Problem 4: Snapshot Array

**Restate.** An array of length `n` starting at 0. `set(i, v)`, `snap()` returns a snapshot id (0, 1, 2, ...), `get(i, snap_id)` returns the value of index `i` at that snapshot. Copying the array on every snap would be `O(n)` per snap.

**Think.** Store, **per index**, only the changes: a list of `(snap_id, value)`, in increasing snap order. `get` = the last change with `snap_id <= requested` (binary search). Same idea as TimeMap.

```python
from bisect import bisect_right

class SnapshotArray:
    def __init__(self, length):
        self.history = [[(-1, 0)] for _ in range(length)]   # (snap_id, value); initial value 0
        self.snap_id = 0

    def set(self, index, val):
        h = self.history[index]
        if h[-1][0] == self.snap_id:
            h[-1] = (self.snap_id, val)          # several sets in the same snapshot: keep the last
        else:
            h.append((self.snap_id, val))

    def snap(self):
        self.snap_id += 1
        return self.snap_id - 1

    def get(self, index, snap_id):
        h = self.history[index]
        i = bisect_right(h, (snap_id, float("inf"))) - 1
        return h[i][1]

sa = SnapshotArray(3)
sa.set(0, 5)
assert sa.snap() == 0
sa.set(0, 6)
assert sa.get(0, 0) == 5
assert sa.get(1, 0) == 0
assert sa.snap() == 1 and sa.get(0, 1) == 6
```

##### Problem 5: LFU Cache (hard)

**Restate.** Like LRU, but evict the key used the **fewest times**; among ties, the least recently used. `O(1)` per operation.

**Think.**
1. *Operations:* find a key's value and frequency; increase its frequency; find the **lowest frequency**; among keys with that frequency, find the **oldest**.
2. *Structures:* `key → (value, freq)`; `freq → OrderedDict of keys` (recency within one frequency); and `min_freq`.
3. *Why `min_freq` is easy to maintain in `O(1)`:* when a key's frequency goes from `f` to `f + 1`, `min_freq` only changes if the bucket `f` was the minimum and became empty: then it becomes `f + 1`. A **new** key always has frequency 1, so `min_freq = 1`.

```python
from collections import defaultdict, OrderedDict

class LFUCache:
    def __init__(self, capacity):
        self.capacity = capacity
        self.val, self.freq = {}, {}
        self.buckets = defaultdict(OrderedDict)  # freq -> keys, oldest first
        self.min_freq = 0

    def _touch(self, key):
        f = self.freq[key]
        del self.buckets[f][key]
        if not self.buckets[f]:
            del self.buckets[f]
            if self.min_freq == f:
                self.min_freq = f + 1
        self.freq[key] = f + 1
        self.buckets[f + 1][key] = None

    def get(self, key):
        if key not in self.val:
            return -1
        self._touch(key)
        return self.val[key]

    def put(self, key, value):
        if self.capacity == 0:
            return
        if key in self.val:
            self.val[key] = value
            self._touch(key)
            return
        if len(self.val) == self.capacity:
            old, _ = self.buckets[self.min_freq].popitem(last=False)   # least frequent, then oldest
            if not self.buckets[self.min_freq]:
                del self.buckets[self.min_freq]
            del self.val[old], self.freq[old]
        self.val[key], self.freq[key] = value, 1
        self.buckets[1][key] = None
        self.min_freq = 1

lfu = LFUCache(2)
lfu.put(1, 1); lfu.put(2, 2)
assert lfu.get(1) == 1                           # freq: 1 → 2, 2 → 1
lfu.put(3, 3)                                    # evicts key 2 (lowest frequency)
assert lfu.get(2) == -1 and lfu.get(3) == 3       # freq: 1 → 2, 3 → 2
lfu.put(4, 4)                                    # tie at freq 2: evict the older, key 1
assert lfu.get(1) == -1 and lfu.get(3) == 3 and lfu.get(4) == 4
```

#### 8.12 Variations: what changes in a new problem

| Variation | What changes |
|---|---|
| LRU with a time-to-live | also store the expiry time; treat expired keys as missing |
| Max Stack | store the running max; or (to pop the max) a heap + lazy deletion |
| Random with duplicates allowed | `value → set of indices` |
| Max frequency stack | `freq → stack of values` plus the current max frequency |
| Thread-safe cache | wrap every method in a lock (mention throughput trade-offs) |

#### 8.13 Mistakes, with inputs that expose them

| Mistake | Failing input | What goes wrong |
|---|---|---|
| Forgetting to update one structure | `put` on an existing key in LRU | the dict and list disagree; capacity miscounted |
| Not storing the key in the node | eviction | cannot delete the dict entry |
| Singly linked list for LRU | any `get` | removing a node needs a walk |
| No dummies | the first `put` or the last eviction | `None.next` errors |
| `del index[val]` before `index[last] = i` | remove the last item | a removed value reappears |
| Pouring into a non-empty outbox | push 1, push 2, pop, push 3, pop | returns 3 before 2 |
| `defaultdict` read in `get` | `get("unknown", t)` | silently creates entries |
| LFU `min_freq` not reset to 1 on insert | insert after many gets | evicts the wrong key |

#### 8.14 Logic-building drills

**D1. Trace** `LRUCache(1)`: `put(1, 1)`, `put(2, 2)`, `get(1)`, `get(2)`.
**D2. Design.** List the operations and pick structures for: (a) "a leaderboard: add score to a player, top `k` sum, reset a player"; (b) "an underground system: check in, check out, average travel time between two stations"; (c) "a max stack with `pop_max`".
**D3. Spot the bug.**

```python
class MinStackBad:
    def __init__(self):
        self.stack, self.min = [], float("inf")
    def push(self, x):
        self.stack.append(x)
        self.min = min(self.min, x)
    def pop(self):
        self.stack.pop()
    def get_min(self):
        return self.min
```

**D4. Rearrange** `RandomizedSet.remove`:

```text
A.         self.items.pop()
B.         last = self.items[-1]
C.         del self.index[val]
D.         i = self.index[val]
E.         self.index[last] = i
F.         self.items[i] = last
G.         return True
```

*Answers.* D1. put(1): `[1]`. put(2): full, evict 1: `[2]`. get(1) → −1. get(2) → 2. D2. (a) dict `player → score` + `heapq.nlargest(k, scores)` per query (`O(n log k)`) or a sorted container; (b) dict `id → (station, time)` for check-ins, and dict `(start, end) → [total_time, count]`; (c) a stack + a max-heap of `(−value, −push_order)` with lazy deletion (or a doubly linked list + sorted container). D3. After popping the minimum, `self.min` still holds the popped value. D4. D, B, F, E, A, C, G.

#### 8.15 Exercises with answers

**Easy.** (1) *Design HashSet* (buckets and chaining, to see how hashing works).
**Medium.** (2) *Design Underground System* (D2b). (3) *Design Hit Counter* (queue with expiry, Chapter 3). (4) *Max Stack* with `push`, `pop`, `top`, `peek_max` in `O(1)` (no `pop_max`).
**Hard.** (5) *Maximum Frequency Stack* (`pop` removes the most frequent; ties: the most recent).

```python
# 1
class MyHashSet:
    SIZE = 1009
    def __init__(self):
        self.buckets = [[] for _ in range(self.SIZE)]
    def _b(self, key):
        return self.buckets[key % self.SIZE]
    def add(self, key):
        b = self._b(key)
        if key not in b:
            b.append(key)
    def remove(self, key):
        b = self._b(key)
        if key in b:
            b.remove(key)
    def contains(self, key):
        return key in self._b(key)
hs = MyHashSet()
hs.add(1); hs.add(1010)                          # same bucket: a collision
assert hs.contains(1) and hs.contains(1010) and not hs.contains(2)
hs.remove(1)
assert not hs.contains(1) and hs.contains(1010)

# 2
class UndergroundSystem:
    def __init__(self):
        self.checked_in = {}
        self.trips = {}                          # (start, end) -> [total_time, count]
    def check_in(self, pid, station, t):
        self.checked_in[pid] = (station, t)
    def check_out(self, pid, station, t):
        start, t0 = self.checked_in.pop(pid)
        rec = self.trips.setdefault((start, station), [0, 0])
        rec[0] += t - t0
        rec[1] += 1
    def get_average_time(self, start, end):
        total, count = self.trips[(start, end)]
        return total / count
u = UndergroundSystem()
u.check_in(45, "A", 3); u.check_in(32, "B", 8); u.check_out(45, "C", 15); u.check_out(32, "C", 22)
assert u.get_average_time("A", "C") == 12.0 and u.get_average_time("B", "C") == 14.0

# 4
class MaxStack:
    def __init__(self):
        self.stack = []                          # (value, max so far)
    def push(self, x):
        self.stack.append((x, max(x, self.stack[-1][1]) if self.stack else x))
    def pop(self):
        return self.stack.pop()[0]
    def top(self):
        return self.stack[-1][0]
    def peek_max(self):
        return self.stack[-1][1]
mx = MaxStack()
for x in (5, 1, 7, 3):
    mx.push(x)
assert mx.peek_max() == 7
mx.pop(); mx.pop()
assert mx.peek_max() == 5 and mx.top() == 1

# 5
from collections import defaultdict
class FreqStack:
    def __init__(self):
        self.freq = defaultdict(int)
        self.group = defaultdict(list)           # freq -> stack of values pushed at that frequency
        self.max_freq = 0
    def push(self, x):
        self.freq[x] += 1
        f = self.freq[x]
        self.max_freq = max(self.max_freq, f)
        self.group[f].append(x)
    def pop(self):
        x = self.group[self.max_freq].pop()      # the most recent among the most frequent
        self.freq[x] -= 1
        if not self.group[self.max_freq]:
            self.max_freq -= 1
        return x
fs = FreqStack()
for x in (5, 7, 5, 7, 4, 5):
    fs.push(x)
assert [fs.pop() for _ in range(4)] == [5, 7, 5, 4]
```

(5) **Why `max_freq − 1` is right:** a value at frequency `f` was also pushed into every group `1..f − 1` earlier, so when group `f` empties, group `f − 1` is not empty.

#### 8.16 Interview questions

**Q: How do you design an LRU cache with `O(1)` operations?** A dict from key to node, and a doubly linked list ordered by recency with dummy head and tail. `get` moves the node to the front; `put` inserts at the front and evicts from the back; nodes store their keys so the dict entry can be deleted.

**Q: Why a doubly linked list?** Removing a node in `O(1)` needs its predecessor; `prev` gives it directly.

**Q: How do you remove from a list in `O(1)` when order does not matter?** Swap the item with the last one and pop the end, updating the index map.

**Q: How would you make the cache thread-safe?** A lock around each method is simplest. Mention lock striping or a concurrent design if throughput matters.

**Q: How do you test a design?** A script of calls with expected outputs covering empty, full, existing-key and eviction cases; then check the invariant after each call.

#### 8.17 The ladder: from basic to advanced

| Rung | Problem | New idea | The question that unlocks it |
|---|---|---|---|
| 1 | Design HashSet | buckets and chaining | "What happens on a collision?" |
| 2 | Min Stack | store a fact with each item | "What must be restored on pop?" |
| 3 | Queue using Stacks | two reversals, lazy transfer | "When is it safe to pour?" |
| 4 | Browser History | list + cursor | "What does a new visit erase?" |
| 5 | Time Based Key-Value Store | per-key history + `bisect` | "Latest time `<= t`?" |
| 6 | Insert Delete GetRandom | list + index map, swap with last | "How do I delete from a list in `O(1)`?" |
| 7 | Snapshot Array | store only changes | "Must I copy everything on a snap?" |
| 8 | LRU Cache | dict + doubly linked list | "Which structure finds, which orders?" |
| 9 | Maximum Frequency Stack | groups by frequency | "What does popping restore?" |
| 10 | LFU Cache | buckets by frequency + `min_freq` | "How does `min_freq` change?" |

#### 8.18 Pattern card and problem list

| Part | Content |
|---|---|
| **Signal** | "design", "implement", per-method cost targets |
| **Idea** | one structure per primitive; a dict links them; keep them in sync |
| **Template** | list ops → choose structures → link → invariant → update all in every method |
| **Invariant** | every structure describes the same items |
| **Traps** | partial updates; missing keys in nodes; no dummies; deletion order; `defaultdict` reads |

| Problem | Difficulty | Hint 1 | Hint 2 |
|---|---|---|---|
| LRU Cache | medium | dict + doubly linked list | Dummies |
| Insert Delete GetRandom O(1) | medium | list + index map | Swap with last |
| Min Stack | medium | `(value, min)` pairs | |
| Time Based Key-Value Store | medium | per-key history | `bisect_right − 1` |
| LFU Cache | hard | freq → OrderedDict | `min_freq` |
| Find Median from Data Stream | hard | two heaps | Book 4 |

#### 8.19 Recall quiz (close the book)

1. List the four primitive operations an LRU cache needs and the structure for each.
2. Why does the list node store its key?
3. What problem do the dummy head and tail solve?
4. In RandomizedSet, why delete the index entry last?
5. Why is the two-stack queue amortized `O(1)`?
6. How does LFU keep `min_freq` correct in `O(1)`?

#### 8.20 Recap

- **Design problems:** list each method's primitive operations and cost targets; choose a structure for each primitive; **link** them (usually a dict to an index or node); state the **invariant**; update **every** structure in every method.
- **Classic combinations:** dict + doubly linked list (LRU), list + index map (random set), `(value, min)` pairs (Min Stack), two stacks (queue), per-key sorted history (TimeMap, Snapshot), frequency buckets (LFU, FreqStack).
- Test with a script of calls, including empty, full, update and eviction cases.

---

## Chapter 9: Mixed review, the Level 2 test, and the cheat sheet

### 9.1 The decision guide

| The problem asks for... | First idea | Chapter |
|---|---|---|
| balanced / nested / undo | stack | 1 |
| next greater/smaller, spans, histogram | monotonic stack | 2 |
| first in first out, recent requests | queue / deque | 3 |
| window maximum | monotonic deque | 3 |
| reverse / merge / reorder a list | pointers + dummy | 4 |
| cycle / middle / n-th from end | fast and slow, gap | 4 |
| all subsets/permutations, trees of choices | recursion (backtracking) | 5 |
| repeated subproblems | recursion + `@cache` | 5 |
| sorted data, first/last, boundary | `first_true` | 6 |
| "smallest value that works" | binary search on the answer | 6 |
| inversions, k-th element, sort a list | merge sort / quickselect | 7 |
| "implement a structure, all `O(1)`" | combine map + list | 8 |

### 9.2 Mixed review: 20 unlabeled problems

For each, name the **pattern**, the **brute-force shape**, and the **upgrade move**. Do not solve.

1. For each day, how many days until a warmer one.
2. Is a sequence of brackets balanced.
3. Maximum of every window of size `k`.
4. Does a linked list have a cycle.
5. The smallest capacity to ship all packages in `D` days.
6. The `k`-th largest element of an unsorted list, average `O(n)`.
7. Reverse the nodes of a list in groups of `k`.
8. Count the pairs `i < j` with `a[i] > a[j]`.
9. All permutations of a list.
10. The first and last position of a value in a sorted list.
11. A cache that evicts the least recently used item in `O(1)`.
12. The largest rectangle in a histogram.
13. The middle node of a list in one pass.
14. The smallest `x` with `x * x >= n`.
15. Evaluate a postfix expression.
16. The minimum of a rotated sorted array.
17. Sort a linked list in `O(n log n)`.
18. A stack that returns its minimum in `O(1)`.
19. Number of recent requests in the last 3000 ms.
20. The sum of the minimum of every subarray.

#### Answers

| # | Pattern | Shape | Move |
|---|---|---|---|
| 1 | monotonic stack | pair | Squeeze (resolve on pop) |
| 2 | stack | simulate | Remember |
| 3 | monotonic deque | subarray | Squeeze |
| 4 | fast and slow pointers | simulate | Squeeze |
| 5 | binary search on the answer | answer value | Halve |
| 6 | quickselect | ordering | Halve |
| 7 | pointer reversal in groups | simulate | (technique) |
| 8 | merge sort counting | pair | Order + divide |
| 9 | backtracking | ordering | (the brute force is the answer) |
| 10 | `lower_bound` twice | simulate | Halve |
| 11 | map + doubly linked list | simulate | Remember + Order |
| 12 | monotonic stack | subarray | Squeeze |
| 13 | fast and slow pointers | simulate | Squeeze |
| 14 | binary search on the answer | answer value | Halve |
| 15 | stack | simulate | Remember |
| 16 | binary search (compare with `hi`) | simulate | Halve |
| 17 | merge sort on nodes | ordering | Order + divide |
| 18 | stack of (value, min) | simulate | Precompute |
| 19 | queue with expiry | subarray | Squeeze |
| 20 | monotonic stack contributions | subarray | Count contributions |

### 9.3 Flashcards

| Front | Back |
|---|---|
| Stack invariant for brackets | holds the unclosed openers, outermost first |
| Monotonic stack, next greater | keep decreasing values; pop and resolve when a bigger one arrives |
| Why monotonic stack is `O(n)` | each item pushed and popped at most once |
| Histogram trick | append `0` to flush the stack |
| Sliding window max: where do items leave? | dominated from the back, expired from the front |
| Linked list reversal steps | save `nxt`, point back, advance `prev`, advance `cur` |
| Why a dummy node | the head gets a predecessor; no special cases |
| Find middle | `while fast and fast.next` |
| Cycle start | meet, reset one pointer to head, move both one step |
| n-th from the end | gap of `n + 1` from a dummy |
| Recursion needs | base case, smaller problem, progress |
| Backtracking shape | choose, explore, un-choose (copy on save) |
| Binary search template | `while lo < hi: mid; ok → hi = mid; else lo = mid + 1` |
| Binary search on the answer needs | a monotone `can(x)` and a range |
| Ship packages range | `max(weights) .. sum(weights)` |
| Rotated array: how to decide a side | `nums[lo] <= nums[mid]` means the left is sorted |
| Merge sort cost | `O(n log n)`, `O(n)` space, stable |
| Quickselect average | `O(n)` |
| LRU structure | hash map + doubly linked list with dummy ends |
| `MinStack` trick | store the minimum with each item |

### 9.4 The Level 2 test

**Time:** about 2.5 hours. No notes, no hints.

**Part A: Templates from memory** (write each, state the invariant):
1. balanced brackets; 2. monotonic stack (next greater); 3. reverse a linked list; 4. fast and slow pointers (cycle); 5. `first_true`; 6. merge two sorted lists or the merge step of merge sort.

**Part B: Trace.**

*B1.*

```python
def f(nums):
    stack, out = [], []
    for x in nums:
        while stack and stack[-1] < x:
            out.append(stack.pop())
        stack.append(x)
    return out, stack
print(f([5, 2, 6, 1, 7]))
```

*B2.*

```python
def g(n):
    lo, hi = 0, n
    while lo < hi:
        mid = (lo + hi) // 2
        if mid * mid >= n:
            hi = mid
        else:
            lo = mid + 1
    return lo
print(g(10))
```

**Part C: Six unseen problems.** 4 of 6 alone: 25 minutes easy, 45 medium.

| # | Problem | Level |
|---|---|---|
| C1 | **Backspace String Compare.** `#` is a backspace. Do two strings equal each other after typing? | easy |
| C2 | **Car Fleet.** Cars at positions `position[i]` with `speed[i]` drive toward `target`. A car cannot pass another. Return the number of fleets that arrive. | medium |
| C3 | **Odd Even Linked List.** Group all odd-position nodes, then the even-position nodes, keeping relative order, in `O(1)` space. | medium |
| C4 | **Find K Closest Elements.** Return the `k` values closest to `x` in a sorted list, in sorted order. | medium |
| C5 | **Sort List.** Sort a linked list in `O(n log n)`. | medium |
| C6 | **Longest Valid Parentheses.** Return the length of the longest valid `()` substring. | hard |

**Staged hints:**

| # | Hint 1 | Hint 2 | Hint 3 |
|---|---|---|---|
| C1 | What does `#` undo? | A stack | Build both and compare |
| C2 | A faster car behind a slower one joins its fleet | Sort by position, compute arrival times | Stack of times |
| C3 | Two pointers, `odd` and `even` | Keep the head of the even chain | Link odd tail to even head |
| C4 | The answer is a window of length `k` | Binary search the window start | Compare `x - arr[mid]` with `arr[mid + k] - x` |
| C5 | Merge sort | Fast and slow to split | Cut before the recursive calls |
| C6 | Stack of indices | Start with `-1` as a base | `i - stack[-1]` on a match |

**Solutions (after your attempt).** Definitions from the chapters (`build_list`, `to_list`, `ListNode`, `partition`) are reused.

```python
# C1
def backspace_compare_test(s, t):
    def build(x):
        out = []
        for ch in x:
            if ch == "#":
                if out:
                    out.pop()
            else:
                out.append(ch)
        return out
    return build(s) == build(t)

assert backspace_compare_test("ab#c", "ad#c") is True
assert backspace_compare_test("a#c", "b") is False

# C2
def car_fleet(target, position, speed):
    cars = sorted(zip(position, speed), reverse=True)        # closest to the target first
    stack = []                                                # arrival times of fleets
    for pos, spd in cars:
        t = (target - pos) / spd
        if not stack or t > stack[-1]:                        # slower than the fleet ahead: a new fleet
            stack.append(t)
    return len(stack)

assert car_fleet(12, [10, 8, 0, 5, 3], [2, 4, 1, 1, 3]) == 3
assert car_fleet(10, [3], [3]) == 1
assert car_fleet(100, [0, 2, 4], [4, 2, 1]) == 1

# C3
def odd_even_test(head):
    if not head:
        return head
    odd, even = head, head.next
    even_head = even
    while even and even.next:
        odd.next = even.next
        odd = odd.next
        even.next = odd.next
        even = even.next
    odd.next = even_head
    return head

assert to_list(odd_even_test(build_list([1, 2, 3, 4, 5]))) == [1, 3, 5, 2, 4]

# C4
def k_closest(arr, k, x):
    lo, hi = 0, len(arr) - k
    while lo < hi:
        mid = (lo + hi) // 2
        if x - arr[mid] > arr[mid + k] - x:
            lo = mid + 1
        else:
            hi = mid
    return arr[lo:lo + k]

assert k_closest([1, 2, 3, 4, 5], 4, 3) == [1, 2, 3, 4]
assert k_closest([1, 2, 3, 4, 5], 4, -1) == [1, 2, 3, 4]

# C5
assert _to_list(sort_list(_build([4, 2, 1, 3]))) == [1, 2, 3, 4]

# C6
def longest_valid_test(s):
    stack = [-1]
    best = 0
    for i, ch in enumerate(s):
        if ch == "(":
            stack.append(i)
        else:
            stack.pop()
            if not stack:
                stack.append(i)
            else:
                best = max(best, i - stack[-1])
    return best

assert longest_valid_test("(()") == 2
assert longest_valid_test(")()())") == 4
assert longest_valid_test("") == 0
```

*Part B answers.* B1: `([2, 5, 1, 6], [7])`. Trace: `5` is pushed; `2` is pushed (`stack = [5, 2]`); `6` pops `2` then `5` (`out = [2, 5]`) and is pushed; `1` is pushed (`[6, 1]`); `7` pops `1` then `6` (`out = [2, 5, 1, 6]`) and is pushed. B2: `g(10)` is the smallest `mid` with `mid * mid >= 10`, which is `4`.

**Scoring.**

| Result | Action |
|---|---|
| Part A all from memory, Part B right, Part C ≥ 4 of 6 | **Pass.** Go to Book 4. |
| Part A weak | Redo the pattern cards and template sprints |
| Part B weak | Redo Book 1, Chapter 2 |
| Part C < 4 | Redo exercises for the failed patterns, then retest with fresh problems |

### 9.5 The cheat sheet

**Stack:** push the waiting, pop the finishing; save context on open, restore on close; check empty.
**Monotonic stack:** bigger arrives, smaller leaves; resolve on pop; push indices; sentinel.
**Queue / deque:** `deque`, `popleft`; dominated leave the back, expired leave the front.
**Linked list:** save, cut, point, advance; dummy node; fast and slow; gap pointers.
**Recursion:** base case, trust, combine; copy mutable results; memoize repeated calls; depth = space.
**Binary search:** `first_true`; `hi = mid` or `lo = mid + 1`; on the answer needs a monotone check.
**Sorting:** merge sort (stable, `O(n)` space), quicksort (partition), quickselect (`O(n)` average), counting.
**Design:** combine structures; state the invariant; dummy nodes; swap with last.

### 9.6 What comes next

Book 4 (trees, heaps, tries) is Level 3. Trees are recursion on a structure with two pointers per node. Review Chapter 5 (recursion) and Chapter 4 (pointers) first. Keep the daily blocks and the review calendar, and repeat this mixed review in a week.

---

## Chapter 10: Recognition training

### 10.1 Why this matters

Knowing a tool and **recognizing** when a new problem needs it are different skills. Recognition comes from having stored many problems as **chunks**: the wording, the brute force, what it wastes, and the upgrade, tied together. This chapter is that training for Book 3.

### 10.2 The ledger: brute force to optimized

Cover the right-hand columns and predict them.

| Problem | Brute force (cost) | What it wastes | Upgrade | Final cost |
|---|---|---|---|---|
| Valid Parentheses | repeatedly delete adjacent pairs, `O(n²)` | rescanning the string | stack of openers | `O(n)` |
| Evaluate RPN | n/a (it is a simulation) | | stack of operands | `O(n)` |
| Decode String | expand the innermost bracket repeatedly, many rescans | rescanning | stack of `(text, count)` | `O(output)` |
| Asteroid Collision | simulate step by step | many passes | stack of survivors | `O(n)` |
| Longest Valid Parentheses | check every substring, `O(n³)` | re-validating overlaps | stack of indices with a base | `O(n)` |
| Daily Temperatures | scan right from each day, `O(n²)` | rescanning | monotonic decreasing stack | `O(n)` |
| Largest Rectangle | each bar stretches both ways, `O(n²)` | rescanning | increasing stack + sentinel | `O(n)` |
| Sum of Subarray Minimums | every subarray, `O(n²)` | recomputing minimums | contributions with two stacks | `O(n)` |
| Remove K Digits | try all removals | exponential | greedy increasing stack | `O(n)` |
| Sliding Window Maximum | max of each window, `O(nk)` | rescanning the window | monotonic deque | `O(n)` |
| Shortest Subarray Sum ≥ K (negatives) | every subarray, `O(n²)` | re-summing | prefix sums + increasing deque | `O(n)` |
| Reverse a Linked List | copy values to a list and rebuild, `O(n)` space | the copy | three pointers | `O(n)`, `O(1)` space |
| Middle of the List | count, then walk, two passes | the counting pass | fast and slow | one pass |
| Linked List Cycle | set of visited nodes, `O(n)` space | the set | Floyd | `O(1)` space |
| Remove Nth From End | count, then walk | two passes | gap of `n + 1` | one pass |
| Palindrome List | copy to an array, `O(n)` space | the copy | middle + reverse + compare | `O(1)` space |
| Subsets / Permutations | (the output is exponential) | | backtracking | `O(2ⁿ · n)` / `O(n! · n)` |
| Power `x^n` | multiply `n` times | one step at a time | halving recursion | `O(log n)` |
| Fibonacci | naive recursion `O(2ⁿ)` | repeated calls | memoization | `O(n)` |
| Search in a sorted list | linear scan | ignores order | binary search | `O(log n)` |
| Koko / Ship Packages | try every candidate | linear in the answer range | binary search on the answer | `O(n log R)` |
| Rotated array minimum | scan | ignores order | first `nums[i] <= nums[−1]` | `O(log n)` |
| Median of Two Sorted Arrays | merge, `O(m + n)` | merging everything | binary search on the split | `O(log min)` |
| Sort | insertion sort `O(n²)` | one place per step | merge sort / quicksort | `O(n log n)` |
| Count Inversions | every pair, `O(n²)` | pairwise checks | merge sort counting | `O(n log n)` |
| Kth Largest | sort, `O(n log n)` | sorting everything | quickselect | `O(n)` average |
| LRU Cache | list ordered by recency, `O(n)` ops | searching the list | dict + doubly linked list | `O(1)` |
| GetRandom set | set + convert to list for random, `O(n)` | conversion | list + index map, swap with last | `O(1)` |

### 10.3 Look-alikes: same words, different tool

| Problem A | Problem B | The deciding fact |
|---|---|---|
| Next greater element → monotonic **stack** | Window maximum → monotonic **deque** | A window means items **expire** from the old end. |
| Valid Parentheses (3 kinds) → stack | Valid Parentheses (1 kind) → counter | One kind: the stack only holds `(`, so count. |
| Window max → deque | Range max for arbitrary queries → sparse table (Book 7) | Windows move forward; arbitrary ranges do not. |
| Shortest subarray sum ≥ K (positives) → window | (with negatives) → prefix + deque | Negatives break the window's monotonicity. |
| Search sorted array → binary search on positions | Koko → binary search on **values** | The range is the answer, not the array. |
| Find min in rotated → compare with `nums[−1]` | Find peak → compare with `nums[mid + 1]` | Rotated has two sorted parts; a peak is local. |
| Kth largest once → quickselect | Kth largest in a stream → heap | Streams cannot be partitioned. |
| Sort an array → `sorted` | Sort a linked list → merge sort on nodes | No random access in lists. |
| Count inversions (`a[i] > a[j]`) → count during merge | Reverse pairs (`a[i] > 2a[j]`) → count before merging | The count condition differs from the merge condition. |
| LRU → evict least **recent** | LFU → evict least **frequent**, ties by recency | Frequency needs buckets and `min_freq`. |
| Min Stack → `(value, min)` pairs | Max Stack with `pop_max` → heap + lazy deletion | Popping the max from the middle breaks the pairs. |
| Subsets (distinct) | Subsets II (duplicates) | Sort, then skip equal values at the same depth. |

### 10.4 Signal drill: 30 statements

Name the **pattern**, the **brute force** and the **upgrade** in 30 seconds each.

1. Remove the outermost parentheses of every primitive group in a valid string.
2. For each element, the number of consecutive previous elements that are smaller or equal.
3. The minimum of every window of size `k`.
4. Find the start of a cycle in a linked list.
5. The minimum speed so that a set of trains arrives within `h` hours.
6. Reverse every group of `k` nodes.
7. Merge `k` sorted lists.
8. Return all combinations of `k` numbers from `1..n`.
9. The `k`-th smallest element in a sorted matrix.
10. Check if a string of `(`, `)` and `*` (wildcard) can be valid.
11. Design a stack whose `pop` removes the most frequent element.
12. Count pairs `i < j` with `a[i] > a[j]`.
13. The largest rectangle of 1s in a binary matrix.
14. Find a peak in a mountain array.
15. Implement a queue with two stacks.
16. The smallest number after removing `k` digits.
17. The position to insert a value in a sorted list.
18. Rotate a linked list right by `k`.
19. Evaluate an expression with `+ − * /` and no parentheses.
20. Decide whether a linked list is a palindrome in `O(1)` space.
21. Generate all valid parenthesis strings of `n` pairs.
22. Allocate books to `k` students minimizing the maximum pages.
23. The number of people each person can see in a queue.
24. The `k` closest points to the origin.
25. A cache that evicts the least recently used item.
26. Compute `x^n mod m` for `n` up to `10¹⁸`.
27. Sum of subarray ranges (max − min) over all subarrays.
28. Copy a linked list with random pointers.
29. Simplify a Unix path.
30. Median of two sorted arrays.

#### Answers

| # | Pattern | Brute force → upgrade |
|---|---|---|
| 1 | depth counter (one bracket kind) | rebuild repeatedly → one pass with a counter |
| 2 | monotonic stack (stock span) | scan back `O(n²)` → absorb spans `O(n)` |
| 3 | monotonic deque (increasing) | `O(nk)` → `O(n)` |
| 4 | fast and slow, then restart | set of nodes → `O(1)` space |
| 5 | binary search on the answer | try every speed → `O(n log R)` |
| 6 | linked-list reversal in groups | copy to an array → in place |
| 7 | heap of heads (Book 4) or divide and conquer merges | merge one by one `O(nk²)` → `O(n log k)` |
| 8 | backtracking with a start index | (output-sized) |
| 9 | binary search on the value + count `<= x` per row | flatten and sort → `O(n log R)` |
| 10 | greedy range of open counts (low/high) | try all `*` choices `3ⁿ` → `O(n)` |
| 11 | design: freq → stack groups | (Chapter 8) |
| 12 | merge sort counting | all pairs → `O(n log n)` |
| 13 | histogram per row + monotonic stack | every rectangle → `O(R·C)` |
| 14 | binary search, compare with `mid + 1` | scan → `O(log n)` |
| 15 | two stacks, lazy transfer | amortized `O(1)` |
| 16 | greedy increasing stack | try all removals → `O(n)` |
| 17 | `bisect_left` / `first_true` | scan → `O(log n)` |
| 18 | length + ring + cut | rotate one step `k` times → `O(n)` |
| 19 | stack: apply `* /` now, defer `+ −` | (Chapter 1) |
| 20 | middle + reverse + compare | copy → `O(1)` space |
| 21 | backtracking with pruning | generate all `2²ⁿ` strings and filter → prune |
| 22 | binary search on the answer (max pages) | try every limit → `O(n log sum)` |
| 23 | monotonic stack from the right | scan → `O(n)` |
| 24 | quickselect or heap | sort → `O(n)` average |
| 25 | dict + doubly linked list | list → `O(1)` |
| 26 | halving recursion with `% m` | `n` multiplications → `O(log n)` |
| 27 | contributions (max and min) | every subarray → `O(n)` |
| 28 | dict old → new, two passes | (or interleave copies for `O(1)` space) |
| 29 | stack of folder names | (Chapter 1) |
| 30 | binary search on the split | merge → `O(log min)` |

Below 22 of 30 is normal at first. Redo the drill in a week.

### 10.5 How to practice recognition

1. **Name it before coding:** "This is [pattern] because [signal]. The brute force is [shape], costing [cost]. It wastes [what]. The upgrade is [tool]."
2. **Write a ledger row** for every problem you solve.
3. **Contrast pairs** weekly (Section 10.3).
4. **Redo cold** on Days 2, 7, 21, 60.

### 10.6 Recap

- Recognition = wording → pattern → brute force → waste → upgrade, stored as one chunk.
- Fill a ledger row for every problem; contrast look-alikes by the deciding fact; drill signals daily.

---

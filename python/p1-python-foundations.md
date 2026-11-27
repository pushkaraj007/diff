# Book P1: Python Foundations

*Book P1 of 4 in the Python series. Read this first. Every other book builds on it.*

---

## How to use this book

This book teaches you Python **and** how to think with it. Many people learn syntax and then freeze in front of a real problem. The goal here is the opposite: when you finish, you can look at a problem you have never seen, break it into steps, write the first version, test it, and fix it.

**How each chapter works**

1. **Why this matters.** Where the idea shows up in real work.
2. **Try it first.** A small question to attempt *before* the explanation. Spend 5 to 15 minutes. Getting it wrong is fine and useful, because the explanation then answers a question you already have.
3. **The idea in plain words**, with one picture to remember it by.
4. **Step by step.** Small ideas in order, each with a short example.
5. **How to recognize it.** The signals that tell you to use this tool.
6. **How to think.** The reasoning an experienced programmer uses.
7. **Tips, tricks, and memory hooks.** Short rules you can say out loud.
8. **Traps and debugging.** The mistakes people really make.
9. **Logic-building drills.** Predict, trace, fix, and write from a description.
10. **Exercises with answers.** Try them before you read the answers.
11. **Interview questions with answers.**
12. **AI engineering corner.** Why this topic matters when you build AI systems.
13. **Recap.** A short summary for revision.

**How to study**

- **Type every example.** Do not copy and paste. Typing makes you notice details.
- **Predict before you run.** Write down what you think the code prints. Then run it. A wrong prediction is the most valuable thing that can happen, because it shows you exactly what you misunderstand.
- **Do the drills with pen and paper first.** Tracing code by hand builds the mental model that debugging needs later.
- **Keep a "mistakes notebook".** Every time Python surprises you, write the surprise and the rule behind it.
- **Revisit.** Come back to a chapter after 3 days and again after 2 weeks. Redo the exercises you got wrong.

**A note on the examples.** Code blocks show their results in comments such as `# prints: 7`. Lines starting with `assert` are checks: if the statement were false, Python would stop with an `AssertionError`. They are a way of saying "this is true", and they let you confirm your understanding by running the code.

**What you need:** Python 3.12 or newer. On Windows, if `python` is not found in the terminal, try `py`. Chapter 19 shows how to set up projects with `uv`, but you can start with the plain `python` command.

---

## Contents

**Part 1: Starting out**
1. How Python runs and how to work with it
2. Thinking like a programmer
3. Values, types, and names
4. Mutability and identity
5. Operators and logic

**Part 2: Control and functions**
6. Strings
7. Making decisions
8. Loops and loop patterns
9. Functions
10. Scope and closures
11. Recursion basics

**Part 3: Collections**
12. Lists and tuples
13. Dictionaries and sets
14. Comprehensions, unpacking, and iteration tools

**Part 4: The outside world**
15. Files and paths
16. JSON and CSV
17. Exceptions
18. Modules and packages
19. Virtual environments and `uv`
20. A tour of the standard library
21. Regular expressions
22. Dates and times

**Part 5: Putting it together**
23. The logic-building workshop
24. Mixed review and mastery checklist

---

# Part 1: Starting out

---

## Chapter 1: How Python runs and how to work with it

### 1.1 Why this matters

Before you can think in Python, you need to know what happens when you press "run", how to read the error Python gives you, and how to experiment quickly. Beginners treat error messages as a wall. Professionals treat them as the most useful information on the screen. This chapter turns you into the second kind of person.

### 1.2 Try it first

Do not run this yet. Read it and answer: **what will it print, and on which line will it fail?**

```python
# fragment
prices = [10, 20, 30]
total = 0
for p in prices:
    total = total + p
print("Total:", total)
print("Average:", total / len(prices))
print("Last:", prices[3])
```

Write down your answer, then continue. We will come back to it in Section 1.7.

### 1.3 The idea in plain words

> **Picture: a recipe and a cook.** Your Python file is a recipe. The Python interpreter is a cook who reads the recipe one step at a time, from top to bottom, and does exactly what each step says. The cook never guesses what you meant. If a step makes no sense, the cook stops and tells you which line failed and why.

Three consequences follow from this picture, and they explain most beginner confusion:

1. **Order matters.** The cook reads from the top. A name must be created *before* the line that uses it.
2. **The cook is literal.** `Total` and `total` are different names. A missing colon is a missing instruction.
3. **When the cook stops, read the message.** It tells you the line, and the kind of problem.

### 1.4 Step by step

#### Running Python in three ways

**1. The REPL** (Read, Evaluate, Print, Loop). Type `python` in a terminal. You get a prompt `>>>` where you type one line and see the result at once. It is the best place to test a small idea.

```text
>>> 2 + 3
5
>>> name = "Ada"
>>> name.upper()
'ADA'
>>> len(name)
3
>>> _ * 2
6
```

The single underscore `_` holds the last result. Press `Ctrl+Z` then Enter on Windows (or `Ctrl+D` on Mac and Linux) to leave.

**2. A script.** Save code in a file, such as `hello.py`, and run `python hello.py`.

```python
# hello.py
print("Hello, world")
name = "Ada"
print("Nice to meet you,", name)
# prints: Hello, world
# prints: Nice to meet you, Ada
```

**3. A notebook** (Jupyter or the notebook feature in your editor). Good for data exploration, which you will use in Book P4. Avoid it while learning fundamentals, because notebooks let you run cells out of order, and that hides the "order matters" rule.

#### How the cook actually works (a little deeper)

When you run `python hello.py`, three things happen:

```text
your code (hello.py)
      │  1. compile
      ▼
bytecode (a simplified list of instructions, stored in __pycache__)
      │  2. run
      ▼
the Python virtual machine executes the instructions, one at a time
```

You do not need to manage this. Two facts are useful, though:

- Python checks your **syntax** (the grammar) first, before running anything. A `SyntaxError` means nothing ran at all.
- Everything else (wrong types, missing names, bad indexes) is found **while running**, when the cook reaches that line. This is why a script may print a few lines and then crash.

#### `print` is your first debugging tool

```python
x = 5
print(x)                   # prints: 5
print("x is", x)           # prints: x is 5
print(f"x is {x}")         # prints: x is 5     (an f-string, explained in Chapter 6)
print("a", "b", sep="-")   # prints: a-b
print("no newline", end="")
print(" ...continued")     # prints: no newline ...continued
```

`print` shows a *friendly* form of a value. `repr` shows the *exact* form, which reveals hidden things like quotes and spaces:

```python
s = "hello "
print(s)          # prints: hello 
print(repr(s))    # prints: 'hello '     <- now you can see the trailing space
print(repr(5), repr("5"))   # prints: 5 '5'
```

When you debug, `print(repr(value))` often shows the problem immediately: a stray space, a newline, or a string that looks like a number.

#### Reading a traceback

When Python crashes, it prints a **traceback**. Read it like this:

```text
Traceback (most recent call last):
  File "demo.py", line 6, in <module>
    print(average([]))
  File "demo.py", line 3, in average
    return total / len(numbers)
ZeroDivisionError: division by zero
```

**The rule: read from the bottom up.**

1. **Last line first.** It names the error type (`ZeroDivisionError`) and the reason (`division by zero`).
2. **The line above it** is the exact line that failed (`return total / len(numbers)`), inside the function `average`.
3. **The lines above that** show who called it: `print(average([]))` on line 6.

The top-to-bottom order is the chain of calls, so the *bottom* is where the problem happened and the *top* is where it started.

#### The errors you will see most often

| Error | Plain meaning | Typical cause |
|---|---|---|
| `SyntaxError` | The grammar is wrong, so nothing ran | Missing `:`, bracket, or quote |
| `IndentationError` | The spacing is wrong | Mixed tabs and spaces, or a missing indent after `:` |
| `NameError` | The name does not exist (yet) | Typo, or used before it was created |
| `TypeError` | The wrong kind of value for this operation | `"5" + 3`, calling a function with the wrong number of arguments |
| `ValueError` | Right type, unacceptable value | `int("abc")` |
| `IndexError` | The position does not exist | `prices[3]` in a list of 3 |
| `KeyError` | The dictionary has no such key | `d["missing"]` |
| `AttributeError` | The object has no such attribute | `"abc".push("d")`, or calling a method on `None` |
| `ZeroDivisionError` | Division by zero | `10 / 0` |
| `ModuleNotFoundError` | The package is not installed | Missing `pip install` or wrong environment |
| `RecursionError` | A function called itself too deeply | A recursive function with no stopping case |

### 1.5 How to recognize it

You are looking at a **bug you can find by reading** when:

- The message names a line and a name. Go to that line and look at the names on it.
- The error type tells you the family of problem (see the table). That alone narrows your search by 90%.

### 1.6 How to think: the debugging loop

When something is wrong, resist the urge to change things randomly. Follow this loop:

1. **Read** the last line of the error. Say it in your own words.
2. **Locate** the line. Look at every name on that line.
3. **Guess** one cause. Write the guess down.
4. **Test** the guess with `print(repr(...))` or in the REPL.
5. **Fix one thing**, run again.
6. **Explain** why the fix works. If you cannot, you got lucky, and the bug may return.

**The shrink trick.** If the bug hides in a big program, delete code until the smallest example that still fails remains. In that small version, the bug is usually obvious.

### 1.7 Back to the "Try it first" question

```python
# fragment
prices = [10, 20, 30]
total = 0
for p in prices:
    total = total + p
print("Total:", total)
print("Average:", total / len(prices))
print("Last:", prices[3])
```

It prints `Total: 60` and `Average: 20.0`, then fails on the last line with `IndexError: list index out of range`. A list of 3 items has positions `0, 1, 2`. Position `3` does not exist. The last item is `prices[2]` or `prices[-1]`.

Two lessons: the first lines **did run** (the cook works top to bottom until a step fails), and `20.0` is a **float** because `/` always gives a float. Both come up again soon.

### 1.8 Tips, tricks, and memory hooks

- **"Bottom line first."** Always start reading a traceback from the last line.
- **"Name, line, type."** Three facts in every error: the error type, the line, and the names involved.
- **"Print the repr."** When a value surprises you, `print(repr(x))` and `print(type(x))`.
- **Use the REPL like a notepad** to test a function before putting it in a file.
- **`help(thing)`** shows documentation. Try `help(str.split)`. Press `q` to leave. `dir(thing)` lists what you can do with it.
- **Run often.** Write 3 to 5 lines, run, then continue. Large untested blocks hide many bugs at once.

### 1.9 Traps and debugging

- **Editing the file and forgetting to save** before running, so the old code runs.
- **Running a different Python than you think** (many installs on one machine). Check with `python --version`, and in Python itself: `import sys; print(sys.executable)`.
- **Naming your file after a module**, such as `random.py` or `json.py`. Python then imports *your* file instead of the library, causing confusing errors. Never name files like standard modules.
- **Fixing the symptom.** If you see `IndexError`, adding a `try/except` that hides it does not fix a wrong loop.

### 1.10 Logic-building drills

**Drill 1: Predict the line.** On which line does each fail, and with which error?

```python
# fragment
a = 5
b = "5"
print(a + b)
```

```python
# fragment
numbers = [1, 2, 3]
print(numbers[len(numbers)])
```

```python
# fragment
print(totl)
total = 10
```

**Drill 2: Read the traceback.** Without running it, say which function has the problem and what the error means:

```text
Traceback (most recent call last):
  File "shop.py", line 12, in <module>
    print(discount(100, "10"))
  File "shop.py", line 5, in discount
    return price - price * percent / 100
TypeError: can't multiply sequence by non-int of type 'float'
```

**Drill 3: Fix it.** There are two bugs.

```python
# fragment
def greet(name)
    print("Hello, " name)
greet("Ada")
```

*Answers.* (1) First: line 3, `TypeError` (you cannot add an int and a string). Second: line 2, `IndexError` (position 3 does not exist in a list of length 3). Third: line 1, `NameError` (the name `totl` is a typo and was never created; also `total` is created after use). (2) The function `discount` on line 5. The argument `"10"` is a string. `price * percent` gives the string `"10"` repeated 100 times, and then `/ 100` fails. The caller passed text where a number was expected, so convert with `float("10")`. (3) The function definition line needs a colon (`def greet(name):`), and the `print` needs a comma or `+` between the pieces: `print("Hello, " + name)`.

### 1.11 Exercises

1. Start the REPL. Compute `17 // 5`, `17 % 5`, and `2 ** 8`. What do you notice about `17 // 5` and `17 % 5` together?
2. Write a script that prints your name, then a line of 20 dashes (use `"-" * 20`).
3. Trigger on purpose: a `NameError`, a `TypeError`, a `ValueError`, an `IndexError`, and a `KeyError`. Write one line for each, and note the exact wording of each message.
4. Take a traceback from one of your own past errors and explain each line to a friend.

*Answers.* (1) `17 // 5 == 3` and `17 % 5 == 2`: quotient and remainder, and `3 * 5 + 2 == 17`. (2) `print("Ada")` then `print("-" * 20)`. (3) For example: `print(xyz)`, `"a" + 1`, `int("abc")`, `[1, 2][5]`, `{"a": 1}["b"]`.

### 1.12 Interview questions

**Q: What is the difference between a compiled and an interpreted language? Where does Python fit?**
A compiled language is translated to machine code before running. An interpreted language is executed by another program step by step. CPython (the standard Python) does both: it compiles your source to *bytecode*, then a virtual machine interprets that bytecode.

**Q: What is a traceback and how do you read it?**
It is the chain of function calls that led to an error, printed from the oldest call to the newest. Read the last line first for the error and reason, then the line above it for the exact failing code, then go up the stack to see how execution got there.

**Q: What is the difference between a syntax error and a runtime error?**
A syntax error is found while compiling, before any code runs. A runtime error happens while running, when a specific line fails (for example, dividing by zero).

**Q: What does `if __name__ == "__main__":` do?** *(You will meet it in Chapter 18.)* It runs a block only when the file is executed directly, not when imported.

### 1.13 AI engineering corner

In AI work, the error you meet most is not a syntax error. It is a **bad value arriving from outside**: an API that returned `None`, JSON missing a key, a model reply that is not valid JSON, or a string where a number was expected. The skills of this chapter apply directly:

- **Read the error from the bottom.** API client errors are long tracebacks that end with a clear reason (for example, a rate limit or a bad key).
- **`repr` and `type` everything** that comes from a model or an API when debugging. The thing you see printed is often not the exact thing you have.
- **Keep scripts small and runnable.** A 20-line script that reproduces a problem is how you ask for help, or ask an AI assistant for help, effectively.

### 1.14 Recap

- Python is a literal cook reading your recipe from top to bottom.
- Syntax errors stop everything before the run. Everything else fails at the line where it happens.
- **Read tracebacks from the bottom up**: error type, then line, then the chain of calls.
- `print(repr(x))` and `type(x)` show you what a value really is.
- Debugging loop: read, locate, guess, test, fix one thing, explain.

---

## Chapter 2: Thinking like a programmer

### 2.1 Why this matters

This is the most important chapter in the book, and it contains almost no new syntax. Programming is not typing code. It is **breaking a problem into steps small enough that a very literal cook can follow them**. People who struggle with programming usually do not lack syntax knowledge. They try to write code before they understand the problem.

### 2.2 Try it first

Solve this **on paper**, in plain English, without writing any Python:

> You are given a list of exam scores. Print how many students scored **above the class average**.

Write the steps you would follow if you had to do it by hand with a calculator and a pen. Then compare with Section 2.5.

### 2.3 The idea in plain words

> **Picture: a recipe for someone who has never cooked.** If you tell a new cook "make a nice sauce," they are stuck. If you say "chop one onion into small cubes, heat two spoons of oil, add the onion, stir for three minutes," they can do it. Programming is writing that second kind of recipe.

Every program, however large, has the same shape:

```text
INPUT  ──►  PROCESS  ──►  OUTPUT
(what you get)  (the steps)   (what you must produce)
```

Your job is to define the input and the output exactly, then fill in the steps in between.

### 2.4 Step by step: the five-step method

Use these five steps on every problem. They are the foundation of the whole book (and of the DSA books).

**Step 1: Restate the problem in your own words.** Say what comes in, what must come out, and what the rules are. If you cannot restate it, you do not understand it yet.

**Step 2: Work small examples by hand.** Pick two or three tiny inputs, including a strange one (empty, one item, all equal). Write the answer you expect for each. These become your tests.

**Step 3: Write the steps in plain English (pseudocode).** No Python yet. Short numbered steps. Each step should be so small that it is obvious.

**Step 4: Translate each step into code.** One step, a few lines. Run after every translation.

**Step 5: Test with your examples, then try to break it.** Check the expected answers from Step 2. Then try inputs that might make it fail.

### 2.5 A complete worked example

**Problem.** Given a list of exam scores, count how many are strictly above the average.

**Step 1: Restate.** Input: a list of numbers. Output: one whole number, the count of scores greater than the average of all scores.

**Step 2: Small examples.**

| Input | Average | Above average | Answer |
|---|---|---|---|
| `[50, 60, 70]` | 60 | only 70 | `1` |
| `[80, 80, 80]` | 80 | none (equal is not above) | `0` |
| `[10]` | 10 | none | `0` |
| `[]` | undefined! | | ? |

The empty list shows we must decide what to do. The average of nothing does not exist (dividing by zero). We decide: the answer is `0`. Writing this decision down *before* coding is a professional habit.

**Step 3: Pseudocode.**

```text
1. If there are no scores, the answer is 0.
2. Add up all the scores to get the total.
3. Divide the total by how many scores there are. That is the average.
4. Start a counter at 0.
5. For each score:
      if the score is greater than the average, add 1 to the counter.
6. The answer is the counter.
```

**Step 4: Translate.**

```python
def count_above_average(scores):
    if len(scores) == 0:                 # step 1
        return 0
    total = 0                            # step 2
    for score in scores:
        total = total + score
    average = total / len(scores)        # step 3
    count = 0                            # step 4
    for score in scores:                 # step 5
        if score > average:
            count = count + 1
    return count                         # step 6

assert count_above_average([50, 60, 70]) == 1
assert count_above_average([80, 80, 80]) == 0
assert count_above_average([10]) == 0
assert count_above_average([]) == 0
```

**Step 5: Try to break it.** What about negative scores, `[-5, 5, 10]` (average `3.33`, above: `5` and `10`, so `2`)? What about floats? Add:

```python
# fragment (continues the code above)
assert count_above_average([-5, 5, 10]) == 2
assert count_above_average([1.5, 2.5, 3.5]) == 1
```

Notice that you could replace the first loop with `sum(scores)` once you know that function. The method matters more than the shortcut. Get the logic right first with simple tools, then make it shorter.

### 2.6 How to recognize what kind of problem you have

Most beginner problems are one of a few types. Learn to name them. Naming the type tells you the shape of the solution.

| The problem says… | Type | Shape of the solution |
|---|---|---|
| "how many…", "count…" | counting | counter starting at 0, `+= 1` in a loop with a condition |
| "total…", "sum…" | accumulating | total starting at 0, `+=` value in a loop |
| "largest…", "smallest…", "best…" | finding an extreme | keep a "best so far" variable, update when something beats it |
| "is there…", "does any…", "are all…" | checking | loop that returns early, or `any`/`all` |
| "find the first…" | searching | loop that stops (`return` or `break`) when found |
| "keep only…", "remove…" | filtering | build a new list with only the items you want |
| "change each…", "convert all…" | transforming | build a new list with one result per item |
| "group by…", "how often does each…" | grouping / frequency | dictionary from key to list or count |
| "in order", "sorted" | ordering | `sorted(...)` with a `key` |
| "do this N times", "until…" | repeating | `for` with `range`, or `while` with a stop condition |

You will see each of these shapes again and again, in Chapter 8 ("loop patterns") and throughout the DSA books.

### 2.7 How to think when you are stuck

1. **Make it smaller.** Solve the problem for 1 item, then 2, then 3. What do you do each time? That repeated action is your loop.
2. **Do it by hand and watch yourself.** Write down what your eyes and hands do. "I look at each score… I keep a running total…". Those words become the code.
3. **Draw it.** Draw the list as boxes. Move a finger along it as the loop would.
4. **Name your variables as roles:** `total`, `count`, `best`, `current`, `result`. A variable should answer "what does this hold?"
5. **Write the answer you want first, then fill in the rest.** (For example, write `return count` first, then ask "what do I need to compute `count`?")
6. **Ask what could be empty, zero, or negative.** That finds half of all bugs before they appear.
7. **Solve a simpler version first,** then add the hard rule.

### 2.8 The trace table: your best debugging picture

A trace table follows variables as the code runs, one step at a time. It shows what the cook is really doing.

Code:

```python
# fragment
total = 0
for n in [3, 5, 2]:
    total = total + n
```

Trace:

| Step | `n` | `total` before | `total` after |
|---|---|---|---|
| start | – | – | 0 |
| 1 | 3 | 0 | 3 |
| 2 | 5 | 3 | 8 |
| 3 | 2 | 8 | 10 |

If your code gives a wrong answer, write the trace table by hand and compare it with what you expect. The first row where they differ is the bug.

### 2.9 Tips, tricks, and memory hooks

- **"Example before code."** Never start typing until you can say the answer for one small example.
- **"Say it in English first."** If you can't explain the steps in plain words, code won't help.
- **"One job per step."** If a step contains "and", split it.
- **"Make it work, make it right, make it short."** In that order.
- **"The empty case is a real case."** Decide what happens with nothing.
- **Rubber duck.** Explain your code, line by line, to an object (or a friend). You will often find the bug while speaking.
- **Test as you go:** after every few lines, print something and look.

### 2.10 Traps and debugging

- **Starting to code before understanding.** The most common cause of long, painful debugging.
- **Solving a different problem than the one asked.** Re-read the statement after you finish. "Strictly above" is not "above or equal".
- **Trying to hold everything in your head.** Write it down. A trace table is cheaper than a headache.
- **Changing many things at once** so you cannot tell what fixed it.
- **Not testing the boundary:** first item, last item, one item, none.

### 2.11 Logic-building drills

**Drill 1: Write the pseudocode.** For each task, write numbered plain-English steps (no code):

1. Count how many words in a list are longer than 5 letters.
2. Find the largest number in a list.
3. Decide whether a number is prime.
4. Print the numbers from 1 to 20, but print "Fizz" for multiples of 3.

**Drill 2: Trace.** Fill in a trace table for this code:

```python
# fragment
best = 0
for n in [4, 9, 2, 9, 7]:
    if n > best:
        best = n
```

**Drill 3: Spot the bug in the idea.** A friend writes this "find the largest" logic: *"Set best to 0. For each number, if it is bigger than best, set best to it."* What input breaks it? How do you fix the first step?

**Drill 4: Edge cases.** For "return the average of a list", list five inputs worth testing.

*Answers.* (1) "Set count to 0. For each word, if its length is more than 5, add 1 to count. Answer is count." (2) "Take the first number as best. For each remaining number, if bigger than best, replace best. Answer is best." (3) "If the number is less than 2, it is not prime. For each d from 2 up to number-1, if number divides evenly by d, it is not prime. If none divide it, it is prime." (4) "For n from 1 to 20: if n is divisible by 3, print Fizz, else print n." Drill 2 trace: `best` goes `0 → 4 → 9`, stays `9` for the next 2 (not bigger), stays `9` for the second 9 (not strictly bigger), stays `9` for 7. Final `best = 9`. Drill 3: a list of all negative numbers, such as `[-5, -2]`, returns `0`, which is not in the list. Fix: start `best` with the **first element** of the list (or with `float("-inf")`). Drill 4: an empty list, one item, all equal items, negative numbers, floats such as `[0.1, 0.2]`.

### 2.12 Exercises

1. Write the five-step method (restate, examples, pseudocode, code, test) for: "Return the sum of the even numbers in a list."
2. Use the problem-type table to name the shape of each: (a) "how many times does 'a' appear in the word?", (b) "the oldest person in the list", (c) "is every score at least 40?", (d) "double each price".
3. Write `average(numbers)` that returns `None` for an empty list.
4. Write `second_largest(numbers)`. Decide what to do if there are fewer than 2 distinct values, and write that decision down first.

*Answers.* (1) Examples: `[1, 2, 3, 4] → 6`, `[1, 3] → 0`, `[] → 0`. Steps: total = 0; for each n, if n is even (`n % 2 == 0`), add to total; return total. (2) (a) counting, (b) finding an extreme, (c) checking ("all"), (d) transforming. (3) `def average(numbers): return sum(numbers) / len(numbers) if numbers else None`. (4) Decision: return `None` if fewer than two distinct values. Keep `first` and `second` as `None` or `-inf`; walk the list; update `first` and `second` on each number that is larger than them (and not equal to `first`).

### 2.13 Interview questions

**Q: You're given a problem you've never seen. What do you do first?**
Restate it in my own words, ask clarifying questions about input and edge cases, work small examples by hand, and describe the approach in plain steps before coding. I start with a simple correct solution and improve it only if needed.

**Q: How do you make sure your code is correct?**
I decide expected results for small and edge-case examples before writing code, then check the code against them, including empty, single-item, and unusual inputs. I read the code line by line against a trace table when something fails.

**Q: What is pseudocode and why use it?**
Plain-language steps that describe an algorithm without language syntax. It separates *thinking* about the solution from *typing* it, so you do not mix logic errors with syntax errors.

**Q: How do you debug a function that returns the wrong answer?**
Pick the smallest input that fails, trace the variables by hand or with `print`, find the first point where the actual value differs from what I expect, then fix that one cause.

### 2.14 AI engineering corner

This chapter is also the core skill for working with AI coding tools. An AI assistant writes good code from a **good description**, and bad code from a vague one. The five steps are exactly what to give it:

- A **restated problem** with inputs and outputs.
- **Examples** with expected answers (these become tests that check the AI's code).
- **Edge cases** you decided in advance.

And when an assistant returns code, your job is **Step 5**: run the examples and try to break it. If you cannot explain a line of the code it wrote, you do not own that code yet. This is the difference between using AI as a crutch and using it as a power tool.

### 2.15 Recap

- Programming = breaking a problem into steps small enough for a literal cook.
- Every problem: **input → process → output.**
- **Five steps:** restate, small examples, pseudocode, code, test and break it.
- Name the **problem type** (count, accumulate, extreme, check, search, filter, transform, group). It tells you the shape of the solution.
- When stuck: make it smaller, do it by hand, draw it, use a trace table.
- Decide about the **empty case** before you write code.

---

## Chapter 3: Values, types, and names

### 3.1 Why this matters

Every program is made of **values** (numbers, text, true/false, nothing) and **names** that refer to them. Most beginner bugs come from not knowing which *type* a value has, such as treating the text `"5"` as the number `5`. In AI work this happens constantly, because data arrives as text from files, forms, and APIs.

### 3.2 Try it first

Predict each result. Write them down before reading on:

```python
# fragment
print("5" + "3")
print(5 + 3)
print("5" * 3)
print(10 / 4)
print(10 // 4)
print(int("7") + 1)
print(bool(""), bool("0"), bool(0.0))
```

### 3.3 The idea in plain words

> **Picture: sticky notes and objects.** A value is an object sitting somewhere in memory (the number `5`, the text `"hello"`). A *name* is a sticky note you put on it. Writing `x = 5` does not put 5 "inside" a box called `x`. It sticks the label `x` onto the object `5`. You can move a sticky note to another object at any time, and you can stick two notes on the same object.

```text
x = 5          x ──► 5
y = x          x ──► 5 ◄── y        (two labels, one object)
x = "hi"       x ──► "hi"           y ──► 5   (x moved, y did not)
```

This picture matters a lot in Chapter 4, when objects can change.

### 3.4 Step by step

#### Names and assignment

```python
age = 30                   # stick the name "age" on the object 30
age = age + 1              # compute 31, then move the label to it
assert age == 31

a, b = 1, 2                # two names at once
a, b = b, a                # swap in one line
assert (a, b) == (2, 1)

x = y = 0                  # both names on the same object 0 (safe for numbers)
```

**Naming rules.** Names use letters, digits, and `_`; cannot start with a digit; are case-sensitive; and cannot be reserved words such as `for`, `if`, `class`, `None`.

**Naming style (PEP 8, the community style guide).**

| What | Style | Example |
|---|---|---|
| variables, functions | `snake_case` | `total_price`, `count_words` |
| classes | `PascalCase` | `ShoppingCart` |
| constants | `UPPER_SNAKE` | `MAX_RETRIES` |
| "private by convention" | leading underscore | `_cache` |

Good names answer "what is this?": `prices`, `user_count`, `is_valid`. Avoid `x`, `data`, `temp`, `l`, `O` (too vague or confusing), except tiny loop counters like `i`.

#### The five basic types

| Type | Meaning | Examples |
|---|---|---|
| `int` | whole numbers, any size | `0`, `-7`, `10**30` |
| `float` | numbers with a decimal point | `3.14`, `-0.5`, `1e-3` |
| `str` | text | `"hello"`, `'a'`, `""` |
| `bool` | truth values | `True`, `False` |
| `NoneType` | "nothing" | `None` |

```python
assert type(5) is int
assert type(5.0) is float
assert type("5") is str
assert type(True) is bool
assert type(None).__name__ == "NoneType"

assert isinstance(5, int)
assert isinstance(True, int)       # a bool IS an int (True == 1, False == 0)
assert not isinstance("5", int)
```

`isinstance(x, SomeType)` is the preferred way to test types, because it respects inheritance (you will meet this in Book P2).

#### Integers and floats

```python
assert 2 ** 100 == 1267650600228229401496703205376    # ints never overflow
assert 10 / 4 == 2.5          # "/" always gives a float
assert 10 // 4 == 2           # floor division: whole part, rounds DOWN
assert 10 % 4 == 2            # remainder
assert -7 // 2 == -4          # floors toward negative infinity
assert divmod(17, 5) == (3, 2)  # quotient and remainder together
assert 2 ** 10 == 1024        # power
assert abs(-4) == 4
```

**Floats are approximate.** They store binary fractions, so many decimals are slightly off:

```python
assert 0.1 + 0.2 != 0.3
import math
assert math.isclose(0.1 + 0.2, 0.3)       # compare floats with isclose, never ==
assert round(2.5) == 2                    # rounds to the nearest EVEN number on ties
assert round(3.5) == 4
assert round(3.14159, 2) == 3.14
```

For money, use whole numbers of cents (`1999` for 19.99) or the `decimal` module (Chapter 20). `round()` using "banker's rounding" (ties go to the even number) surprises many people, so remember it.

#### Strings (a first look; Chapter 6 goes deeper)

```python
name = "Ada"
greeting = "Hello, " + name           # concatenation
assert greeting == "Hello, Ada"
assert "ab" * 3 == "ababab"           # repetition
assert len(name) == 3
assert f"Hi {name}, 2+2={2 + 2}" == "Hi Ada, 2+2=4"      # f-string
```

Single or double quotes both work. Triple quotes (`"""..."""`) allow several lines.

#### Booleans and `None`

```python
is_open = True
is_closed = not is_open
assert is_closed is False

result = None              # "no value yet" / "no answer"
assert result is None      # compare to None with "is", not "=="
```

`None` is how Python says "nothing here". A function that does not `return` anything gives back `None`. A search that finds nothing often returns `None`. Always check for it before using the value.

#### Converting between types

Data from files, keyboards, and APIs is usually **text**. Convert it deliberately:

```python
assert int("42") == 42
assert float("3.5") == 3.5
assert str(42) == "42"
assert int(3.9) == 3              # int() cuts off the decimal part (towards zero)
assert int(-3.9) == -3
assert int("101", 2) == 5         # parse base 2
assert bool(0) is False and bool(1) is True

try:
    int("abc")
except ValueError:
    pass                          # "abc" is not a whole number
try:
    int("12.5")
except ValueError:
    pass                          # int() cannot parse "12.5"; use int(float("12.5"))
```

`input()` always returns a **string**, even if the user types a number:

```python
# fragment
age = input("Age? ")        # user types 30 -> age is the TEXT "30"
age = int(age)              # now it is the number 30
```

#### Truthiness

In an `if`, values are treated as true or false:

| Falsy | Truthy |
|---|---|
| `False`, `None`, `0`, `0.0`, `""`, `[]`, `{}`, `()`, `set()` | everything else, including `"0"`, `"False"`, `[0]` |

```python
assert bool("") is False
assert bool("0") is True          # a non-empty string, even "0", is truthy
assert bool([]) is False
assert bool([0]) is True
```

#### Checking and displaying types while debugging

```python
value = "42"
print(type(value))          # prints: <class 'str'>
print(repr(value))          # prints: '42'
print(isinstance(value, str))   # prints: True
```

### 3.5 How to recognize it

You have a **type problem** when:

- You get `TypeError` mentioning two different types.
- Math gives text like `"55"` instead of `10` (you added strings).
- A comparison is always `False` even though values "look" equal (`"5" == 5` is `False`).
- A value you expected to be a number prints with quotes in `repr`.
- Something is `None` and the next line fails with `AttributeError` or `TypeError`.

### 3.6 How to think

**Before using a value, ask: what type is it, and what type do I need?** This one question prevents a large share of bugs.

- Data from **outside** (input, files, JSON, APIs) is untrusted: check or convert it at the border.
- Data you **create yourself** inside the program is already the type you made it.
- If a function can return `None` ("not found"), the caller must handle that case.

### 3.7 Tips, tricks, and memory hooks

- **"Text in, convert, then compute."** Convert as soon as data arrives.
- **"`/` gives a float, `//` gives a floor."**
- **"Compare floats with `isclose`."**
- **"`is` for `None`, `==` for values."**
- **"`input()` is always a string."**
- **Underscores in numbers** make them readable: `1_000_000`.
- **Scientific notation:** `1e6` is `1000000.0`. It is a float.
- **Chained assignment is safe for numbers and strings** (immutable), but not for lists (Chapter 4).
- **Swap with tuple assignment:** `a, b = b, a`.

### 3.8 Traps and debugging

- **`"5" + 3`** is a `TypeError`. **`"5" + "3"`** is `"53"`, not 8.
- **`input()` and comparisons:** `if input() > 10` fails because it compares text with a number.
- **`int("3.7")`** fails. Use `int(float("3.7"))`, which gives `3`.
- **`0.1 + 0.2 == 0.3`** is `False`.
- **`round(2.5)`** is `2`, not `3`.
- **`bool("False")`** is `True`.
- **`None + 1`** is a `TypeError`.
- **Shadowing built-ins:** naming a variable `list`, `str`, `sum`, `max`, `id`, `input`, or `type` hides the real function. After `list = [1, 2]`, calling `list("abc")` fails. Pick other names (`items`, `total`).

### 3.9 Logic-building drills

**Drill 1: Predict (use the "Try it first" block).** Answers are in 3.10.

**Drill 2: What type is it?** Give the type of each:

```python
# fragment
a = 3 / 1
b = 3 // 1
c = "3" * 2
d = 3 > 2
e = print("hi")
f = [1, 2, 3]
g = (1)
h = (1,)
```

**Drill 3: Find the bug.**

```python
# fragment
age = input("Age: ")
if age >= 18:
    print("Adult")
```

**Drill 4: Convert safely.** Write a function `to_int_or_none(text)` that returns an int when the text is a whole number and `None` otherwise. (Hint: you will need `try/except`, previewed here and taught in Chapter 17.)

### 3.10 Answers

**"Try it first":**

```text
53          <- "5" + "3" joins text
8           <- 5 + 3 adds numbers
555         <- "5" * 3 repeats text
2.5         <- "/" gives a float
2           <- "//" floors
8           <- int("7") + 1
False True False
```

The last line prints `False True False`: `bool("")` is `False` (empty text), `bool("0")` is `True` (non-empty text, even though it looks like zero), and `bool(0.0)` is `False`.

**Drill 2:** `a` is `float` (`3.0`), `b` is `int`, `c` is `str` (`"33"`), `d` is `bool`, `e` is `NoneType` (`print` returns `None`), `f` is `list`, `g` is `int` (just parentheses), `h` is `tuple` (the comma makes it a tuple).

**Drill 3:** `age` is a string, so `age >= 18` raises `TypeError` (comparing `str` with `int`). Fix: `age = int(input("Age: "))`.

**Drill 4:**

```python
def to_int_or_none(text):
    try:
        return int(text)
    except ValueError:
        return None

assert to_int_or_none("42") == 42
assert to_int_or_none("-7") == -7
assert to_int_or_none("abc") is None
assert to_int_or_none("3.5") is None
assert to_int_or_none("  12 ") == 12       # int() ignores surrounding spaces
```

### 3.11 Exercises

1. What are `7 // 2`, `-7 // 2`, `7 % 2`, `-7 % 2`, `7 / 2`, and `2 ** -1`?
2. Write code that converts the text `"19.99"` to cents (an integer, `1999`) without float problems. (Hint: think about `round`.)
3. Explain why `type(True)` is `bool` yet `isinstance(True, int)` is `True`.
4. Swap two variables without a temporary variable.
5. A function returns `None` when a user is not found. What goes wrong if you write `user = find("x")` and then `print(user.name)`? How do you protect against it?

*Answers.* (1) `3`, `-4`, `1`, `1`, `3.5`, `0.5`. (2) `cents = round(float("19.99") * 100)`, which gives `1999`. Multiply, then round, rather than truncating with `int`, because `19.99 * 100` is `1998.9999999999998` in floating point. (3) `bool` is a subclass of `int`: `True` behaves like `1` and `False` like `0`. `type()` gives the exact type, `isinstance` also accepts parent types. (4) `a, b = b, a`. (5) You get `AttributeError: 'NoneType' object has no attribute 'name'`. Check first: `if user is not None: print(user.name)`.

### 3.12 Interview questions

**Q: Python is dynamically typed. What does that mean?**
Names have no fixed type. The *object* a name points to has a type, and the same name can point to different types over time. Types are checked when operations run, not before. (You can add optional type hints, covered in Book P2.)

**Q: What is the difference between `==` and `is`?**
`==` compares values. `is` compares identity, whether both names refer to the very same object. Use `is` for `None` (`if x is None`).

**Q: Why does `0.1 + 0.2 != 0.3`?**
Floats use binary fractions, and 0.1 and 0.2 cannot be represented exactly. The tiny error shows up in the sum. Compare with `math.isclose`, or use `decimal`/integers for exact money values.

**Q: What is the difference between `int` and `float`? What happens with very large ints?**
`int` is exact and has no size limit in Python. `float` is a 64-bit approximation.

**Q: What are falsy values in Python?**
`False`, `None`, zero of any numeric type, and empty containers and strings (`""`, `[]`, `{}`, `()`, `set()`).

**Q: What is `None`?**
The single object of type `NoneType`, representing "no value". Check for it using `is None`.

### 3.13 AI engineering corner

Almost every AI data bug in the first month is a type bug:

- A JSON field that is the string `"0.7"` when you needed the float `0.7` for `temperature`.
- A token count of `None` because the API did not return usage.
- A model reply that is a string containing JSON, not a Python dictionary (you must parse it, Chapter 16).
- Environment variables are **always strings**, so `MAX_TOKENS = os.environ["MAX_TOKENS"]` needs `int(...)`.

Get into the habit of converting and validating data **at the border** where it enters your program. In Book P2 you will learn Pydantic, which automates exactly that.

### 3.14 Recap

- A name is a **label** on an object, not a box.
- Basic types: `int`, `float`, `str`, `bool`, `None`. Check with `type()` and `isinstance()`.
- Data from outside is text. **Convert at the border.**
- `/` gives a float, `//` floors, `%` is the remainder. Compare floats with `isclose`.
- Truthiness: empty and zero are falsy.
- `is None`, never `== None`.
- Do not name variables after built-ins (`list`, `str`, `max`, `sum`).

---

## Chapter 4: Mutability and identity

### 4.1 Why this matters

This chapter explains the single biggest source of "impossible" bugs in Python: *"I changed one variable and a different one changed too."* It also explains why some things can be dictionary keys and others cannot. If you understand this chapter well, you will avoid weeks of confusion.

### 4.2 Try it first

Predict what each block prints. Write your answers down.

```python
# fragment
a = [1, 2, 3]
b = a
b.append(4)
print(a)
```

```python
# fragment
s = "abc"
t = s
t += "d"
print(s)
```

```python
# fragment
def add_item(lst):
    lst.append(1)

box = []
add_item(box)
add_item(box)
print(box)
```

```python
# fragment
grid = [[0] * 2] * 2
grid[0][0] = 9
print(grid)
```

### 4.3 The idea in plain words

Remember the sticky-note picture from Chapter 3: names are labels on objects. Now we add one question: **can the object itself change?**

> **Picture: a whiteboard and a printed card.**
> A **mutable** object is a *whiteboard*. Everyone who holds a label on it sees the same board. If one person writes on it, everyone sees the change.
> An **immutable** object is a *printed card*. You cannot write on it. To "change" it, you print a **new** card and move your label to that one. Other people's labels still point to the old card.

```text
MUTABLE (list)                      IMMUTABLE (string)
a = [1,2,3]                         s = "abc"
b = a                               t = s
b.append(4)                         t = t + "d"      # makes a NEW string

a ──┐                               s ──► "abc"
    ├──► [1,2,3,4]                  t ──► "abcd"     # t moved. s did not change.
b ──┘
```

| Immutable (printed cards) | Mutable (whiteboards) |
|---|---|
| `int`, `float`, `bool`, `None` | `list` |
| `str` | `dict` |
| `tuple` (of immutables) | `set` |
| `frozenset`, `bytes` | most objects you define yourself (classes) |

### 4.4 Step by step

#### Identity versus equality

```python
x = [1, 2]
y = [1, 2]
z = x

assert x == y          # same VALUE
assert x is not y      # different OBJECTS
assert x is z          # same object, two labels
assert id(x) == id(z)  # id() is the object's identity number
assert id(x) != id(y)
```

- `==` asks "do they have equal values?"
- `is` asks "are they the very same object?"

Use `is` only for `None` (and `True`/`False` when needed). Never use `is` to compare numbers or strings. Python sometimes reuses small numbers and strings internally, which can make `is` give surprising answers.

#### Aliasing: two labels, one whiteboard

```python
a = [1, 2, 3]
b = a                # NOT a copy. Just another label.
b.append(4)
assert a == [1, 2, 3, 4]
```

Immutable objects cannot show this problem, because nobody can write on a printed card:

```python
s = "abc"
t = s
t += "d"             # builds a new string, moves the label t
assert s == "abc"
assert t == "abcd"
```

#### `+=` and `+` on lists are different

```python
a = [1, 2]
b = a
b += [3]             # in place: writes on the same whiteboard
assert a == [1, 2, 3]

a = [1, 2]
b = a
b = b + [3]          # makes a new list, moves the label b
assert a == [1, 2]
assert b == [1, 2, 3]
```

This trips up experienced programmers too. `x += y` on a list *modifies the list*. `x = x + y` *creates a new list*.

#### Making a copy

```python
a = [1, 2, 3]
b = a.copy()         # or list(a), or a[:]
b.append(4)
assert a == [1, 2, 3]
assert b == [1, 2, 3, 4]
```

All three copy styles are **shallow**: they copy the outer list, but the items inside are shared. For numbers and strings that is fine. For lists inside lists, it is not:

```python
a = [[1, 2], [3, 4]]
shallow = a.copy()
shallow[0].append(99)
assert a[0] == [1, 2, 99]          # the inner list is shared

import copy
a = [[1, 2], [3, 4]]
deep = copy.deepcopy(a)
deep[0].append(99)
assert a[0] == [1, 2]              # fully independent
```

```text
shallow copy                         deep copy
a ──► [ ●, ● ]                       a    ──► [ ●, ● ]
        │   │                                   │   │
        ▼   ▼                                   ▼   ▼
      [1,2] [3,4]  ◄── shallow shares      [1,2]  [3,4]
        ▲   ▲         the inner lists      [1,2]' [3,4]'  ◄── deep gets new inner ones
shallow ──► [ ●, ● ]
```

#### Passing mutables to functions

When you pass an object to a function, the function receives **another label on the same object**.

```python
def add_item(lst):
    lst.append(1)         # writes on the shared whiteboard

box = []
add_item(box)
add_item(box)
assert box == [1, 1]


def reset(lst):
    lst = []              # moves the LOCAL label only. The caller's list is untouched.

data = [1, 2]
reset(data)
assert data == [1, 2]
```

**Rule:** *mutating* an argument affects the caller. *Rebinding* the name does not.

#### The mutable default argument trap

Default values are created **once**, when the function is defined, not each time it is called:

```python
def bad(item, bucket=[]):
    bucket.append(item)
    return bucket

assert bad(1) == [1]
assert bad(2) == [1, 2]      # surprise: the same list is reused across calls


def good(item, bucket=None):
    if bucket is None:
        bucket = []
    bucket.append(item)
    return bucket

assert good(1) == [1]
assert good(2) == [2]
```

Use `None` as the default and create the real list inside the function.

#### The 2D list trap

```python
grid = [[0] * 3] * 2             # BUG: both rows are the SAME list
grid[0][0] = 9
assert grid == [[9, 0, 0], [9, 0, 0]]

grid = [[0] * 3 for _ in range(2)]   # correct: two separate rows
grid[0][0] = 9
assert grid == [[9, 0, 0], [0, 0, 0]]
```

`[0] * 3` is fine, because numbers are immutable. `[[0] * 3] * 2` repeats the *label*, not the row.

#### Tuples: immutable, but they can hold mutable things

```python
t = ([1, 2], 3)
t[0].append(99)                  # the list inside can still change
assert t == ([1, 2, 99], 3)

try:
    t[1] = 5                     # but you cannot replace an item of the tuple
except TypeError:
    pass
```

The tuple promises that its *slots* will always point to the same objects. It does not promise that those objects never change.

#### Why dictionary keys must be immutable

A dictionary stores each key by a number computed from its value (a *hash*). If the key could change, its hash would change, and the dictionary would never find it again. So Python only allows **hashable** keys, which in practice means immutable ones.

```python
d = {}
try:
    d[[1, 2]] = "x"              # list: not hashable
except TypeError:
    pass

d[(1, 2)] = "x"                  # tuple of immutables: fine
assert d[(1, 2)] == "x"
```

### 4.5 How to recognize it

Suspect an aliasing problem when:

- A value changes "by itself", somewhere you did not write.
- Two variables always seem to be equal after one of them changes.
- A function seems to remember things from earlier calls.
- A grid, matrix, or list of lists behaves as if all rows are one row.
- You get `TypeError: unhashable type: 'list'` (or `'dict'`/`'set'`).

### 4.6 How to think

Before you assign, pass, or store a mutable object, ask three questions:

1. **Who else holds a label on this object?**
2. **Do I want a shared whiteboard or my own copy?**
3. **If I want a copy, is it deep enough?** (A list of numbers: shallow is enough. A list of lists: you need `deepcopy`, or build the copy with a comprehension.)

And the reverse when you write a function: **should this function change its argument?** If not, it should work on a copy, or build a new object and return it. Functions that quietly change their inputs cause hard bugs.

### 4.7 Tips, tricks, and memory hooks

- **"`=` never copies."** Assignment only moves a label.
- **"Whiteboard or card?"** Ask it of every type you use.
- **"`+=` on a list writes. `+` makes a new list."**
- **"Default arguments are made once."** Use `None`.
- **"`[x] * n` repeats the label, not the object."** Fine for numbers, a trap for lists.
- **A function that returns a new list is easier to reason about** than one that changes its argument. Prefer returning new objects unless in-place is the goal (for example `list.sort()` vs `sorted()`).
- Use `copy.deepcopy` sparingly. It is slow for big structures. Often a comprehension is clearer: `[row[:] for row in grid]`.

### 4.8 Traps and debugging

| Symptom | Likely cause | Fix |
|---|---|---|
| Original list changed after "copying" | `b = a` (alias) | `b = a.copy()` |
| All rows of a grid change together | `[[0]*m]*n` | `[[0]*m for _ in range(n)]` |
| Function remembers old data | mutable default argument | default `None`, create inside |
| Inner lists changed after `.copy()` | shallow copy | `copy.deepcopy` or copy each inner list |
| `unhashable type` | list/dict/set used as dict key or set item | convert to `tuple` / `frozenset` |
| A "results" list holds the same list repeated | appended the same mutable object many times | append a copy: `results.append(path[:])` |

**Debugging tool:** compare `id(a)` and `id(b)`, or use `a is b`. If they are the same object, you have an alias.

### 4.9 Logic-building drills

**Drill 1: Draw the picture.** For each snippet, draw labels and objects, then give the final values.

```python
# fragment
a = [1, 2]
b = a
a = a + [3]
print(a, b)
```

```python
# fragment
a = [1, 2]
b = a
a += [3]
print(a, b)
```

**Drill 2: Spot the bug.**

```python
# fragment
def collect(item, seen=[]):
    if item not in seen:
        seen.append(item)
    return seen

print(collect("a"))
print(collect("b"))
```

**Drill 3: Fix it.** This function should return a *new* sorted list and leave the input alone, but it changes the input:

```python
# fragment
def sorted_copy(nums):
    nums.sort()
    return nums
```

**Drill 4: Collect paths.** This should return `[[1], [1, 2], [1, 2, 3]]` but does not. Why?

```python
# fragment
path = []
results = []
for x in [1, 2, 3]:
    path.append(x)
    results.append(path)
print(results)
```

*Answers.* (1) First snippet prints `[1, 2, 3] [1, 2]`: `a + [3]` builds a new list, so `a` moves and `b` stays. Second prints `[1, 2, 3] [1, 2, 3]`: `+=` writes into the shared list. (2) It prints `['a']` then `['a', 'b']`. The default list is created once and shared by all calls. Fix with `seen=None`. (3) `return sorted(nums)` (or copy first with `nums = nums.copy()`). (4) `results` holds three labels for the *same* `path` list, so it prints `[[1, 2, 3], [1, 2, 3], [1, 2, 3]]`. Append a snapshot: `results.append(path[:])`.

### 4.10 Exercises

1. Write `remove_duplicates(items)` that returns a new list and does **not** change the input. Keep the original order.
2. Write `add_to_front(item, lst)` that returns a *new* list with `item` first.
3. Why can you use `(2, 3)` but not `[2, 3]` as a dictionary key? Give two ways to use the pair `[2, 3]` as a key.
4. Make a 3×4 grid of zeros, set the middle cell to `5`, and show that no other cell changed.
5. Explain why `x = [1, 2]; y = x; y = y * 2` leaves `x` unchanged, but `y *= 2` changes `x`.

*Answers.* (1) `seen = set(); out = []; for x in items: if x not in seen: seen.add(x); out.append(x); return out`. (2) `return [item] + lst`. (3) A tuple is immutable and hashable; a list is mutable and not. Use `tuple([2, 3])` or `(2, 3)`. You could also use a string such as `"2,3"`. (4) `g = [[0] * 4 for _ in range(3)]; g[1][1] = 5` then `sum(sum(r) for r in g) == 5`. (5) `y * 2` creates a new list, so `y` moves. `y *= 2` modifies the list in place, and `x` is another label on it.

### 4.11 Interview questions

**Q: What is the difference between mutable and immutable objects? Give examples.**
Immutable objects cannot be changed after creation: `int`, `float`, `str`, `tuple`, `frozenset`. Mutable objects can be changed in place: `list`, `dict`, `set`. "Changing" an immutable value creates a new object.

**Q: Why does `def f(x, items=[])` cause bugs?**
Defaults are evaluated once at definition time, so every call that uses the default shares the same list. Use `None` and create a new list inside.

**Q: Explain shallow copy versus deep copy.**
A shallow copy duplicates the outer container, but its items are the same objects as the original. A deep copy recursively duplicates everything, so the copy shares nothing with the original.

**Q: What is the difference between `is` and `==`?**
`is` checks object identity, `==` checks value equality. Use `is` for `None`.

**Q: Why must dictionary keys be hashable?**
The dictionary finds entries using the key's hash. If a key could change, its hash would change and the entry would be lost. Immutable objects have stable hashes.

**Q: Is Python pass-by-value or pass-by-reference?**
Neither exactly. Python passes *object references by value*: the function gets a new label on the same object. Mutating the object is visible to the caller. Rebinding the local name is not.

**Q: What does `a += b` do for lists versus `a = a + b`?**
`a += b` extends the list in place (the same object). `a = a + b` creates a new list and rebinds `a`.

### 4.12 AI engineering corner

This chapter prevents some of the nastiest bugs in AI applications:

- **Shared chat history.** `def chat(user_msg, history=[])` makes every user share one conversation. Another user's messages leak into your prompt. This is both a bug and a privacy problem. Always default to `None`.
- **Prompt templates and message lists.** If you build `messages = base_messages` and then append the user's message, you modify the base. Build a new list: `messages = [*base_messages, user_message]`.
- **Caching and configs.** A shared mutable config dictionary changed by one request affects all later requests. Copy before you modify.
- **Evaluation results.** The "append the same list" bug from Drill 4 happens when you collect model outputs in a loop. Append copies.

### 4.13 Recap

- A name is a label. `=` moves a label, it never copies.
- **Mutable** (list, dict, set) objects can change in place, and every label sees it. **Immutable** (int, str, tuple) objects never change.
- `==` compares values, `is` compares identity (use `is` for `None` only).
- Copies are shallow by default. Use `deepcopy`, or copy inner containers, when needed.
- Mutable default arguments and `[[0]*m]*n` are the classic traps.
- Only immutable (hashable) objects can be dictionary keys or set items.

---

## Chapter 5: Operators and logic

### 5.1 Why this matters

Programs make decisions, and decisions are built from **conditions**: expressions that are true or false. Turning a rule written in English ("a year is a leap year if…") into a correct condition is one of the most common logic skills, and one of the places people make quiet mistakes. This chapter gives you a reliable method.

### 5.2 Try it first

A **leap year** follows these rules: a year is a leap year if it is divisible by 4, *except* years divisible by 100 are not leap years, *except* years divisible by 400 are leap years.

Without searching for the answer, write a single condition `is_leap(year)` and test it by hand on `2024`, `1900`, `2000`, and `2023`. Then continue.

### 5.3 The idea in plain words

> **Picture: a gate with switches.** A condition is a gate that opens only when its switches are in the right positions. `and` means *all* switches must be on in series. `or` means *at least one* switch in parallel is on. `not` flips a switch.

Every condition is built from three kinds of pieces:

1. **Comparisons** that produce `True` or `False`: `x > 3`, `name == "Ada"`.
2. **Membership and identity tests**: `x in items`, `x is None`.
3. **Combiners**: `and`, `or`, `not`.

### 5.4 Step by step

#### Arithmetic operators

| Operator | Meaning | Example | Result |
|---|---|---|---|
| `+` `-` `*` | add, subtract, multiply | `7 * 3` | `21` |
| `/` | divide (always a float) | `7 / 2` | `3.5` |
| `//` | floor divide | `7 // 2` | `3` |
| `%` | remainder | `7 % 2` | `1` |
| `**` | power | `2 ** 5` | `32` |

```python
assert 7 // 2 == 3 and 7 % 2 == 1
assert (7 // 2) * 2 + 7 % 2 == 7        # the division rule: q * d + r == n
assert -7 // 2 == -4 and -7 % 2 == 1    # floor division goes DOWN, remainder stays >= 0
assert -2 ** 2 == -4                    # ** binds tighter than unary minus
assert (-2) ** 2 == 4
```

**Augmented assignment** is a shorthand: `x += 1` means `x = x + 1`. It works with every arithmetic operator: `-=`, `*=`, `/=`, `//=`, `%=`, `**=`.

#### Comparison operators

`==`, `!=`, `<`, `<=`, `>`, `>=`. They produce booleans.

**Chained comparisons** read like math:

```python
x = 7
assert 0 < x < 10                 # means: 0 < x and x < 10
assert 1 <= x <= 7
i, n = 3, 5
assert 0 <= i < n                 # the classic "valid index" check
assert 1 == 1 == 1
```

#### Boolean operators

```python
assert (True and False) is False
assert (True or False) is True
assert (not True) is False
```

**Truth tables** show every combination:

| `A` | `B` | `A and B` | `A or B` | `not A` |
|---|---|---|---|---|
| T | T | T | T | F |
| T | F | F | T | F |
| F | T | F | T | T |
| F | F | F | F | T |

#### Short-circuit evaluation

`and` and `or` stop as soon as the answer is known:

- `A and B`: if `A` is false, `B` is **never evaluated**.
- `A or B`: if `A` is true, `B` is **never evaluated**.

This lets you write *guards*:

```python
def safe_ratio(a, b):
    return b != 0 and a / b > 1       # if b is 0, the division never happens

assert safe_ratio(5, 0) is False
assert safe_ratio(5, 2) is True

items = []
assert (len(items) > 0 and items[0] == "x") is False   # no IndexError: items[0] is not evaluated
```

#### `and` / `or` return one of their operands

They do not always return `True`/`False`. They return the operand that decided the result:

```python
assert (0 or "default") == "default"     # or: first truthy, else the last
assert ("hi" or "default") == "hi"
assert (5 and 7) == 7                    # and: first falsy, else the last
assert (0 and 7) == 0
```

This gives a common idiom for defaults: `name = given or "guest"`. But be careful, because **`0` and `""` are falsy**, so `count = given or 10` replaces a valid `0`. When `0` is valid, write `10 if given is None else given`.

#### Membership and identity

```python
assert 3 in [1, 2, 3]
assert "ell" in "hello"                  # substring test for strings
assert "a" in {"a": 1}                   # checks the KEYS of a dictionary
assert 5 not in {1, 2}
x = None
assert x is None and x is not 5
```

`in` on a list scans every item (slow for large lists). On a set or dictionary it is fast. You will use that in the DSA books.

#### Precedence (who goes first)

From strongest to weakest:

| Level | Operators |
|---|---|
| 1 | `**` |
| 2 | unary `-x`, `+x` |
| 3 | `*`, `/`, `//`, `%` |
| 4 | `+`, `-` |
| 5 | comparisons: `<`, `<=`, `>`, `>=`, `==`, `!=`, `in`, `not in`, `is`, `is not` |
| 6 | `not` |
| 7 | `and` |
| 8 | `or` |

```python
assert (1 + 2 * 3) == 7
assert (not False and False) is False       # not binds first: (not False) and False
assert (True or False and False) is True    # and binds before or: True or (False and False)
```

**When in doubt, use parentheses.** They cost nothing and make your meaning clear.

#### De Morgan's laws: negating a condition

To negate a combined condition, flip each part and swap `and` / `or`:

```text
not (A and B)   ==   (not A) or (not B)
not (A or B)    ==   (not A) and (not B)
```

```python
for A in (False, True):
    for B in (False, True):
        assert (not (A and B)) == ((not A) or (not B))
        assert (not (A or B)) == ((not A) and (not B))
```

Example: "NOT (age ≥ 18 and has_id)" means "age < 18 or no id".

#### Bitwise operators (a short preview)

They work on the binary digits of integers. You need them for flags and some DSA problems (Book DSA 6):

```python
assert 5 & 3 == 1        # AND:  101 & 011 = 001
assert 5 | 3 == 7        # OR:   101 | 011 = 111
assert 5 ^ 3 == 6        # XOR:  101 ^ 011 = 110
assert 1 << 3 == 8       # shift left: multiply by 2**3
assert 16 >> 2 == 4      # shift right: divide by 2**2
assert bin(10) == "0b1010"
```

### 5.5 How to recognize it

Reach for careful condition-building when the problem says:

- "if … and …", "either … or …", "unless", "except", "only when", "at least", "no more than", "between".
- Rules with **exceptions** (like the leap year), which are usually written as *nested* or *combined* conditions.
- "all of these must hold" (use `and`), "any of these is enough" (use `or`).

### 5.6 How to think: from English to a condition

Use this method on any rule:

1. **Split the rule into small statements**, each one a simple true/false question.
2. **Name each statement** with a variable, so the final condition reads like English.
3. **Combine them** with `and`, `or`, `not`. Add parentheses.
4. **Test with a truth table or boundary values**, including the values right at the edges (`<` vs `<=`).

**Words that cause mistakes:**

| English | Python | Watch out |
|---|---|---|
| "at least 18" | `age >= 18` | not `> 18` |
| "more than 18" | `age > 18` | |
| "at most 5" | `n <= 5` | |
| "less than 5" | `n < 5` | |
| "between 10 and 20" | `10 <= x <= 20` | ask: inclusive or not? |
| "neither A nor B" | `not A and not B` | same as `not (A or B)` |
| "A or B but not both" | `A != B` (for booleans) | or `A ^ B` |
| "not in the range 10 to 20" | `x < 10 or x > 20` | `or`, not `and` |

**Solving the leap year (the "Try it first" problem):**

1. Statements: `div4 = year % 4 == 0`, `div100 = year % 100 == 0`, `div400 = year % 400 == 0`.
2. Rule: leap if `div4` and (not `div100` or `div400`).
3. Code:

```python
def is_leap(year):
    div4 = year % 4 == 0
    div100 = year % 100 == 0
    div400 = year % 400 == 0
    return div4 and (not div100 or div400)

assert is_leap(2024) is True      # divisible by 4, not by 100
assert is_leap(1900) is False     # divisible by 100, not by 400
assert is_leap(2000) is True      # divisible by 400
assert is_leap(2023) is False     # not divisible by 4
```

Naming the pieces made the rule readable, and a short test table (`2024, 1900, 2000, 2023`) covered every branch of the rule. That is the technique: **choose one test value for each branch of the logic.**

### 5.7 Tips, tricks, and memory hooks

- **"Name the pieces."** `is_adult = age >= 18` reads better than a long one-line condition.
- **"Test the edges."** For `x >= 18`, test 17, 18, 19.
- **Use `not` with parentheses** and apply De Morgan to make it positive when possible.
- **Guard before you use:** `if items and items[0] > 5:`.
- **`if not items:`** is the idiomatic way to check "empty".
- **Return the condition itself** instead of `if cond: return True else: return False`. Write `return cond`.
- **`all(...)` and `any(...)`** express "all of these" and "at least one of these" over a collection (Chapter 14).
- **`x % 2 == 0`** tests even. **`x % n == 0`** tests "divisible by n".
- **`==` for comparing, `=` for assigning.** Writing `if x = 5` is a `SyntaxError`, which at least protects you.

### 5.8 Traps and debugging

- **`if x == 1 or 2:`** is always true, because it means `(x == 1) or (2)`, and `2` is truthy. Write `x == 1 or x == 2`, or `x in (1, 2)`.
- **Using `and` where you mean `or`** for "not between": `x < 10 and x > 20` is never true.
- **`is` with numbers or strings** (`if x is 5`). Use `==`.
- **Off-by-one in comparisons:** `<` vs `<=` is a real bug source. Test the boundary value.
- **`0` or an empty string treated as "missing"** when it is valid, in `value or default`.
- **Float comparisons with `==`.**
- **Chaining that reads wrong:** `a < b > c` is legal but means `a < b and b > c`. Don't write it unless you want exactly that.

### 5.9 Logic-building drills

**Drill 1: Predict.**

```python
# fragment
print(1 < 2 < 3)
print(1 < 3 < 2)
print(not 0 and 5)
print(0 or [] or "x")
print(3 and 4 or 5)
print("a" in "banana", "ab" in "banana")
```

**Drill 2: Translate to a condition.**

1. A ticket is free if the person is under 5 or at least 65.
2. A password is acceptable if it has at least 8 characters, and it is not equal to the username.
3. The number is not between 1 and 10 (inclusive).
4. Exactly one of `has_card` and `has_cash` is true.

**Drill 3: Simplify with De Morgan.** Rewrite `not (a > 0 and b > 0)` and `not (x == 1 or x == 2)` without the outer `not`.

**Drill 4: Fix it.**

```python
# fragment
if color == "red" or "blue":
    print("primary")
```

*Answers.*

**Drill 1.** The output is `True`, `False`, `5`, `x`, `4`, `True False`.
- `not 0 and 5` is `(not 0) and 5`, which is `True and 5`, and `and` returns its last operand when everything is truthy, so the result is `5`.
- `0 or [] or "x"` returns the first truthy value, `"x"`.
- `3 and 4 or 5` is `(3 and 4) or 5`, which is `4 or 5`, so the result is `4`.
- `"ab" in "banana"` is `False` because the letters `a` then `b` never appear next to each other.

**Drill 2.**
1. `age < 5 or age >= 65`
2. `len(password) >= 8 and password != username`
3. `x < 1 or x > 10` (or `not (1 <= x <= 10)`)
4. `has_card != has_cash` (or `has_card ^ has_cash`)

**Drill 3.** `a <= 0 or b <= 0`, and `x != 1 and x != 2`.

**Drill 4.** `x == 1 or 2` means `(x == 1) or 2`, and `2` is truthy, so it is always true. Write `if color == "red" or color == "blue":` or `if color in ("red", "blue"):`.

### 5.10 Exercises

1. Write `is_valid_age(age)` that accepts whole numbers from 0 to 120 inclusive. Test the boundary values `-1, 0, 120, 121`.
2. Write `classify(n)` returning `"negative"`, `"zero"`, or `"positive"` using `if/elif/else` (you may peek at Chapter 7).
3. Write `fizzbuzz_word(n)` that returns `"FizzBuzz"` for multiples of 15, `"Fizz"` for multiples of 3, `"Buzz"` for multiples of 5, and the number as text otherwise. Think about which test must come first.
4. Prove with a loop that `not (A or B) == (not A) and (not B)` for all booleans.
5. Write `is_triangle(a, b, c)`: three sides form a triangle when each side is positive and each side is smaller than the sum of the other two.

*Answers.* (1) `isinstance(age, int) and 0 <= age <= 120`; test with `-1 → False`, `0 → True`, `120 → True`, `121 → False`. (3) Test 15 first (`n % 15 == 0`), or check both `n % 3 == 0 and n % 5 == 0` first, otherwise the multiple-of-3 branch would catch 15. (4) See the De Morgan loop in Section 5.4. (5) `a > 0 and b > 0 and c > 0 and a < b + c and b < a + c and c < a + b`.

### 5.11 Interview questions

**Q: What is short-circuit evaluation?**
`and` and `or` evaluate left to right and stop when the result is decided. In `A and B`, if `A` is false, `B` is not evaluated. It is used for guards, like `x and x.attr`, and for avoiding errors, like `b != 0 and a / b`.

**Q: What does `[] or "default"` return?**
`"default"`. `or` returns the first truthy operand, or the last operand if none is truthy.

**Q: What is the difference between `x == None` and `x is None`?**
`is None` checks identity with the single `None` object and cannot be overridden. `== None` calls a method that a class could redefine. `is None` is the standard.

**Q: State De Morgan's laws.**
`not (A and B) == (not A) or (not B)` and `not (A or B) == (not A) and (not B)`.

**Q: What does `1 < x < 5` mean?**
`1 < x and x < 5`, with `x` evaluated once.

**Q: What is the bug in `if x == 3 or 4:`?**
It parses as `(x == 3) or 4`. Since `4` is truthy, the condition is always true. Use `x in (3, 4)`.

### 5.12 AI engineering corner

Conditions are how you make AI systems safe and predictable:

- **Guards on model output.** `if reply and reply.strip():` before using a reply that could be empty or `None`.
- **Rules for routing and limits.** "Use the large model when the question is long *or* the user is on the paid plan, *and* the budget is not exhausted." The method in 5.6 (name the pieces, then combine) keeps such rules correct and readable.
- **Short-circuit protects expensive calls.** `cache_hit or call_model(prompt)` only calls the model when there is no cached answer. (Remember: `or` returns the first truthy value, so this works only if a cache hit is truthy.)
- **Boundary tests.** Rate limits and token limits are `<` vs `<=` problems. Test the exact edge.

### 5.13 Recap

- Conditions are built from comparisons, membership/identity tests, and `and`/`or`/`not`.
- `and`/`or` short-circuit and return an operand, not always a boolean.
- Precedence: `**`, unary minus, `* / // %`, `+ -`, comparisons, `not`, `and`, `or`. Use parentheses.
- **Method:** split the English rule into pieces, name them, combine, and test one value per branch plus the edges.
- De Morgan: flip each part and swap `and`/`or`.
- `x == 1 or 2` is a classic bug. Use `x in (1, 2)`.

---

# Part 2: Control and functions

---

## Chapter 6: Strings

### 6.1 Why this matters

Text is everywhere: names, files, URLs, logs, and above all the prompts and replies of AI systems. Almost every program you will write cleans, splits, searches, or builds text. In DSA interviews, strings are among the most common topics. The key facts are small: strings are **sequences of characters**, they are **immutable**, and most operations create new strings.

### 6.2 Try it first

Predict each result, then check in Section 6.4:

```python
# fragment
s = "python"
print(s[1:4])
print(s[-2:])
print(s[::-1])
print(s[::2])
print(s[10:])
print("a-b-c".split("-"))
print("-".join(["x", "y", "z"]))
```

### 6.3 The idea in plain words

> **Picture: a row of numbered mailboxes holding single letters.** A string is a fixed row of boxes. Box numbers start at `0` from the left, and also at `-1` from the right. You can look inside a box, or copy a stretch of boxes (a slice). You cannot swap a letter in place. To "change" the text you build a new row.

```text
  p   y   t   h   o   n
  0   1   2   3   4   5      <- positions from the left
 -6  -5  -4  -3  -2  -1      <- positions from the right
```

### 6.4 Step by step

#### Creating strings

```python
a = "double quotes"
b = 'single quotes'
c = "it's easy"                # use the other quote type to include a quote
d = 'say "hi"'
e = """line one
line two"""                     # triple quotes allow several lines
assert len(e.splitlines()) == 2
assert "a\tb" == "a" + "\t" + "b"        # \t is a tab
assert len("a\nb") == 3                  # \n is ONE character (a newline)
assert len(r"a\nb") == 4                 # r"..." is raw: backslashes are kept as they are
```

Use raw strings (`r"..."`) for Windows paths and regular expressions, where backslashes are common.

#### Indexing and slicing

```python
s = "python"
assert s[0] == "p"
assert s[-1] == "n"
assert s[1:4] == "yth"        # start included, stop EXCLUDED
assert s[:2] == "py"          # from the start
assert s[2:] == "thon"        # to the end
assert s[-2:] == "on"
assert s[::-1] == "nohtyp"    # step -1: reversed
assert s[::2] == "pto"        # every second character
assert s[10:] == ""           # slices never raise errors; they return less or nothing
assert len(s) == 6
```

**The slice rule:** `s[start:stop:step]` takes positions `start, start+step, ...` up to but **not including** `stop`. The number of items in `s[a:b]` is `b - a`. Memorize this: *"start in, stop out."*

Indexing a position that does not exist raises `IndexError`:

```python
try:
    "abc"[5]
except IndexError:
    pass
```

#### Strings are immutable

```python
s = "cat"
try:
    s[0] = "b"
except TypeError:
    pass

s = "b" + s[1:]               # build a new string instead
assert s == "bat"
```

#### Looping over a string

```python
vowels = 0
for ch in "education":
    if ch in "aeiou":
        vowels += 1
assert vowels == 5

for i, ch in enumerate("abc"):       # index and character together
    assert "abc"[i] == ch
```

#### Essential methods

```python
s = "  Hello, World  "
assert s.strip() == "Hello, World"          # remove spaces at both ends
assert s.lstrip() == "Hello, World  "
assert s.rstrip() == "  Hello, World"
assert "Hello".lower() == "hello"
assert "Hello".upper() == "HELLO"
assert "hello world".title() == "Hello World"
assert "hello".capitalize() == "Hello"
assert "hello".replace("l", "L") == "heLLo"
assert "banana".count("an") == 2
assert "banana".find("na") == 2             # first position, or -1 if missing
assert "banana".find("z") == -1
assert "banana".rfind("na") == 4            # last position
assert "hello".startswith("he") and "hello".endswith("lo")
assert "hello".startswith(("he", "xy"))      # a tuple means "any of these"
assert "42".zfill(5) == "00042"
assert "x".center(5, "*") == "**x**"
```

`find` returns `-1` when the text is missing. `index` does the same search but **raises `ValueError`** instead. Choose based on whether "missing" is normal.

#### Splitting and joining

These two are the most useful string tools.

```python
assert "a,b,c".split(",") == ["a", "b", "c"]
assert "a,b,,c".split(",") == ["a", "b", "", "c"]       # empty pieces are kept
assert "  a   b  c ".split() == ["a", "b", "c"]          # no argument: split on any whitespace, drop empties
assert "k=v=w".split("=", 1) == ["k", "v=w"]             # at most 1 split
assert "line1\nline2\n".splitlines() == ["line1", "line2"]
assert "hello world".partition(" ") == ("hello", " ", "world")

assert "-".join(["x", "y", "z"]) == "x-y-z"
assert "".join(["a", "b"]) == "ab"
assert " ".join("the quick fox".split()[::-1]) == "fox quick the"
```

`join` is called on the **separator**, and it takes a list of strings: `"sep".join(list_of_strings)`. If the list contains numbers, convert first: `",".join(str(n) for n in numbers)`.

#### Testing the content

```python
assert "123".isdigit()
assert "abc".isalpha()
assert "abc123".isalnum()
assert "   ".isspace()
assert "abc".islower() and "ABC".isupper()
assert not "".isdigit()                # empty string: all of these are False
```

#### Formatting with f-strings

An **f-string** puts values inside text. Anything in `{ }` is Python code.

```python
name, score = "Ada", 91.456
assert f"{name} scored {score}" == "Ada scored 91.456"
assert f"{score:.1f}" == "91.5"                  # 1 decimal place
assert f"{2 + 3}" == "5"                         # any expression
assert f"{name!r}" == "'Ada'"                    # !r shows repr
assert f"{score=}" == "score=91.456"             # debugging shortcut

assert f"{42:5d}" == "   42"                     # width 5, right aligned for numbers
assert f"{42:<5d}|" == "42   |"                  # left align
assert f"{42:^6d}" == "  42  "                   # centered
assert f"{42:05d}" == "00042"                    # zero padded
assert f"{1234567:,}" == "1,234,567"             # thousands separator
assert f"{0.256:.1%}" == "25.6%"                 # percent
assert f"{255:x}" == "ff" and f"{5:b}" == "101"  # hex, binary
assert f"{'hi':>5}" == "   hi"                   # width for text
```

Use f-strings for most formatting. Avoid building text by chaining `+` with `str()` calls.

#### Characters and numbers

```python
assert ord("A") == 65 and ord("a") == 97
assert chr(66) == "B"
assert ord("c") - ord("a") == 2            # position of a letter in the alphabet (0-based)
```

#### Comparing strings

Strings compare **character by character using character codes**:

```python
assert "apple" < "banana"
assert "ab" < "abc"               # a shorter prefix is smaller
assert "B" < "a"                  # uppercase letters come BEFORE lowercase ones
assert "10" < "9"                 # compares "1" with "9", not the numbers
assert "Hello".lower() == "hello"        # compare case-insensitively by lowering both
assert "straße".casefold() == "STRASSE".casefold()   # casefold handles more languages
```

#### Unicode and bytes (the short version)

Python strings hold **Unicode** text, so they handle any language and emoji. **Bytes** are the raw data that goes into files and over networks. The conversion is called **encoding** (text to bytes) and **decoding** (bytes to text). The standard encoding is UTF-8.

```python
assert len("héllo") == 5                         # 5 characters
assert len("héllo".encode("utf-8")) == 6         # but 6 bytes: "é" takes two
assert "héllo".encode("utf-8").decode("utf-8") == "héllo"
assert isinstance(b"abc", bytes)
```

When you read or write files, always say `encoding="utf-8"` (Chapter 15).

### 6.5 How to recognize it

A string technique is likely when the problem mentions: words, characters, letters, a "sentence", "palindrome", "anagram", "substring", "prefix/suffix", parsing, cleaning, formatting, or "text".

| The task | The tool |
|---|---|
| Break text into words or fields | `split()` |
| Build text from pieces | `"sep".join(pieces)` |
| Clean up spaces and case | `strip()`, `lower()` |
| Does it contain / start with / end with? | `in`, `startswith`, `endswith` |
| Where is it? | `find`, `index` |
| Replace parts | `replace` |
| Reverse text | `s[::-1]` |
| Count characters | loop with a counter, or `Counter` (Chapter 20) |
| Insert values into a message | f-string |
| Look at every character | `for ch in s` |

### 6.6 How to think

Strings are sequences, so **every list technique from Chapters 8 and 12 applies**: counting, searching for the first match, building a filtered copy, comparing two ends. Use these ideas:

1. **Normalize first.** Convert to lowercase, strip spaces, and remove punctuation *before* comparing. Most "text equality" bugs vanish.
2. **Build a result list and `join` once.** Never build a long string with repeated `+=` inside a loop (it can copy over and over). Collect pieces in a list and call `"".join(...)` at the end.
3. **Think in positions.** "Compare first and last, then the second and second-to-last" is the heart of palindrome checks, and the beginning of the two-pointer technique (DSA Book 2).
4. **Count with a dictionary** when you need frequencies (Chapter 13).
5. **Test the empty string and one-character strings.**

**Worked example: is it a palindrome?** A palindrome reads the same forward and backward, ignoring case and punctuation (`"A man, a plan, a canal: Panama"`).

1. *Normalize:* keep only letters and digits, lowercase.
2. *Compare:* the cleaned text must equal its reverse.

```python
def is_palindrome(text):
    cleaned = "".join(ch.lower() for ch in text if ch.isalnum())
    return cleaned == cleaned[::-1]

assert is_palindrome("A man, a plan, a canal: Panama") is True
assert is_palindrome("race a car") is False
assert is_palindrome("") is True            # empty text: we decide it counts as a palindrome
assert is_palindrome("x") is True
```

### 6.7 Tips, tricks, and memory hooks

- **"Start in, stop out."** For slices.
- **"Reverse with `[::-1]`."**
- **"Split with no argument splits on any whitespace and drops empties."** Best for words.
- **"`join` lives on the separator."** `", ".join(items)`.
- **"Strings are cards."** Build new ones. Don't try to edit.
- **`in` is the simplest way to test "contains."**
- **`str.maketrans` and `translate`** remove or replace many characters at once:

```python
table = str.maketrans("", "", "aeiou")           # delete these characters
assert "education".translate(table) == "dctn"
```

- **Triple-quoted strings with `textwrap.dedent`** keep long prompts neat (Chapter 20).
- **`sorted(text)` returns a list of characters.** Join it back with `"".join(sorted(text))`.

### 6.8 Traps and debugging

- **`s[i] = "x"`** raises `TypeError`. Strings are immutable.
- **`"5" + 5`** is a `TypeError`. Use `"5" + str(5)` or an f-string.
- **`"".join([1, 2])`** fails. `join` needs strings.
- **Forgetting `strip()`** after reading a line, so `"yes\n" == "yes"` is `False`. Use `repr` to see hidden characters.
- **Calling a method but not using the result.** `s.upper()` does not change `s`. Write `s = s.upper()`.
- **`find` returns `0` for a match at the start**, and `0` is falsy. Never write `if s.find("a"):`. Write `if s.find("a") != -1:` or just `if "a" in s:`.
- **Slicing with `[::-1]` on a big string in a loop** creates copies each time.
- **Comparing with different case or spacing.** Normalize first.

### 6.9 Logic-building drills

**Drill 1: Predict** the "Try it first" block. Answers in Drill answers below.

**Drill 2: Trace.** What does this return for `"hello world"`? Write the intermediate values.

```python
def mystery(text):
    words = text.split()
    result = []
    for w in words:
        result.append(w[0].upper() + w[1:])
    return " ".join(result)
```

**Drill 3: Fix the bug.**

```python
# fragment
def count_a(text):
    count = 0
    for ch in text:
        if ch == "a":
            count + 1
    return count
```

**Drill 4: Write from a description.**
1. `count_vowels(text)`: how many vowels, ignoring case.
2. `reverse_words(text)`: `"the sky is blue"` → `"blue is sky the"`.
3. `is_anagram(a, b)`: same letters, ignoring case and spaces.
4. `first_unique(text)`: the first character that appears only once, or `None`.
5. `caesar(text, k)`: shift letters by `k` places in the alphabet, wrapping around, leaving other characters alone.

```python
def count_vowels(text):
    return sum(1 for ch in text.lower() if ch in "aeiou")

def reverse_words(text):
    return " ".join(text.split()[::-1])

def is_anagram(a, b):
    clean = lambda t: sorted(t.replace(" ", "").lower())
    return clean(a) == clean(b)

def first_unique(text):
    for ch in text:
        if text.count(ch) == 1:
            return ch
    return None

def caesar(text, k):
    out = []
    for ch in text:
        if "a" <= ch <= "z":
            out.append(chr((ord(ch) - ord("a") + k) % 26 + ord("a")))
        elif "A" <= ch <= "Z":
            out.append(chr((ord(ch) - ord("A") + k) % 26 + ord("A")))
        else:
            out.append(ch)
    return "".join(out)

assert count_vowels("Hello World") == 3
assert reverse_words("the sky is blue") == "blue is sky the"
assert is_anagram("Dormitory", "Dirty room") is True
assert first_unique("swiss") == "w"
assert first_unique("aabb") is None
assert caesar("abc xyz", 3) == "def abc"
assert caesar("def abc", -3) == "abc xyz"
```

*Answers.* (1) Prints `yth`, `on`, `nohtyp`, `pto`, an empty line (`""`), `['a', 'b', 'c']`, `x-y-z`. (2) For `"hello world"`: `words = ["hello", "world"]`, each word becomes `"Hello"` and `"World"`, result `"Hello World"` (it capitalizes each word). (3) `count + 1` computes a value and throws it away. Write `count += 1`.

### 6.10 Exercises

1. Write `clean(text)` that strips spaces, lowercases, and collapses runs of spaces into single spaces.
2. Write `is_title_case(text)` without using `str.istitle`.
3. Write `compress(text)` so `"aaabbc"` becomes `"a3b2c1"`. Think about how to detect when a run ends.
4. Write `most_common_char(text)` that returns the most frequent letter (ignore case). Decide what happens on ties.
5. Write `mask_email("ada@example.com")` → `"a**@example.com"`.
6. Why is `result += ch` inside a loop over a million characters a risk? What is the safer pattern?

*Answers.* (1) `" ".join(text.split()).lower()`. (3) Walk the string, keep the current character and its run length. When the next character differs, append `ch + str(count)` and restart the count. Do not forget to append the final run after the loop. (5) `name, domain = email.split("@")`, then `name[0] + "*" * (len(name) - 1) + "@" + domain`. (6) Each `+=` may copy the whole string, so the total work can grow like n². Append to a list and `"".join` once.

### 6.11 Interview questions

**Q: Are strings mutable in Python? What follows from that?**
No. Every "change" makes a new string. So build text with a list and `join` instead of many `+=`, and remember that `s.upper()` returns a new value.

**Q: What is the time complexity of slicing and concatenation?**
Both copy characters, so they take time proportional to the length of the result (O(k) for a slice of k characters).

**Q: How do you reverse a string?**
`s[::-1]`. (Or `"".join(reversed(s))`.) Time O(n), space O(n).

**Q: How would you check if two strings are anagrams?**
Compare sorted characters (O(n log n)), or compare character counts using a dictionary or `Counter` (O(n)).

**Q: What is the difference between `str`, `bytes`, and encoding?**
`str` is Unicode text. `bytes` is raw binary data. Encoding converts `str` to `bytes` (for example UTF-8), decoding converts back. Always specify the encoding when reading or writing files.

**Q: What is the difference between `split()` and `split(" ")`?**
`split()` splits on any run of whitespace and drops empty parts. `split(" ")` splits on every single space and keeps empty strings between consecutive spaces.

**Q: How do you check whether a substring exists, and what does `find` return when it is not found?**
Use `in`. `find` returns `-1`, `index` raises `ValueError`.

### 6.12 AI engineering corner

Prompts and replies are strings, so this chapter is daily work:

- **Build prompts with f-strings and `join`.** For long prompts use triple-quoted templates. Join document chunks with `"\n\n".join(chunks)`.
- **Clean model output.** `reply.strip()` removes the stray newline. Models often wrap JSON in code fences, so you strip those before parsing (Chapter 16).
- **Tokens are not characters.** `len(text)` counts characters. An LLM bills in *tokens* (roughly 3 to 4 characters of English each). Use a tokenizer to count tokens when you manage the context window. Do not use `len` for that.
- **Normalize before matching.** When you compare a model's label with an expected label, use `.strip().lower()`.
- **Encoding.** Files and APIs use UTF-8. Reading with the wrong encoding corrupts non-English text.
- **Sanitize what you put in a prompt.** Text from users or documents can contain instructions. Treat it as data, and keep it clearly separated from your own instructions (you will study prompt injection in the AI books).

### 6.13 Recap

- A string is an **immutable** row of characters, indexed from `0` (or `-1` from the right).
- **Slicing:** `s[start:stop:step]`, "start in, stop out", never an error.
- Key methods: `strip`, `lower`, `split`, `join`, `replace`, `find`, `startswith`, `endswith`, `isdigit`.
- **`"sep".join(list)`** to build, **`split`** to break apart, **f-strings** to format.
- Normalize before you compare. Use a list and `join` to build long text.
- Strings compare by character codes. Text is Unicode, files are bytes, UTF-8 is the standard.

---

## Chapter 7: Making decisions

### 7.1 Why this matters

A program that cannot decide anything is a calculator. Decisions (`if`, `elif`, `else`) are how code reacts to its input: reject bad data, choose a model, retry or give up, route a request. Beginners write decisions that work for the examples and fail at the edges. This chapter shows how to build decisions that are correct *everywhere*.

### 7.2 Try it first

Here is a grading function. Find the bug **without running it**. Which input shows it?

```python
# fragment
def grade(score):
    if score >= 60:
        return "D"
    elif score >= 70:
        return "C"
    elif score >= 80:
        return "B"
    elif score >= 90:
        return "A"
    else:
        return "F"
```

Try `grade(95)` by hand, then read on.

### 7.3 The idea in plain words

> **Picture: a sorting hall with doors in a row.** A person walks down the hall and opens the first door whose sign matches them. They go through it and never see the other doors. `if/elif/else` works the same way: **Python checks the conditions top to bottom and runs the first one that is true, then skips the rest.**

Two consequences matter every time you write a chain:

1. **Order matters.** The first matching door wins.
2. **`else` is the last door.** It catches everyone who matched nothing above.

In the "Try it first" code, every score of 60 or more matches the first door, so `grade(95)` returns `"D"`. The doors were in the wrong order. Put the **most specific** (or highest) condition first, or the checks that are mutually exclusive in any order.

### 7.4 Step by step

#### The basic forms

```python
def sign(n):
    if n > 0:
        return "positive"
    elif n < 0:
        return "negative"
    else:
        return "zero"

assert sign(5) == "positive"
assert sign(-2) == "negative"
assert sign(0) == "zero"
```

- `if` starts a chain. `elif` ("else if") adds more doors. `else` is optional and last.
- Each condition line ends with a colon `:`. The code under it is **indented** (4 spaces is the standard). Indentation is not decoration. It *is* the structure.

The fixed grading function checks from the top grade down:

```python
def grade(score):
    if score >= 90:
        return "A"
    elif score >= 80:
        return "B"
    elif score >= 70:
        return "C"
    elif score >= 60:
        return "D"
    else:
        return "F"

assert grade(95) == "A"
assert grade(90) == "A"       # boundary
assert grade(89) == "B"       # boundary
assert grade(60) == "D"
assert grade(59) == "F"
assert grade(0) == "F"
```

Because each `elif` is reached only when the earlier conditions failed, `elif score >= 80` really means "between 80 and 89". You do not have to write `score >= 80 and score < 90`.

#### A chain of separate `if`s is not the same

```python
def two_ifs(n):
    result = []
    if n > 0:
        result.append("positive")
    if n % 2 == 0:
        result.append("even")
    return result

assert two_ifs(4) == ["positive", "even"]      # both doors ran
assert two_ifs(-2) == ["even"]
```

Use **`elif`** when the options are mutually exclusive (exactly one outcome). Use **separate `if`s** when several things can be true at once.

#### Guard clauses: handle the bad cases first and return early

Deeply nested `if`s are hard to read:

```python
# fragment: nested style (harder to read)
def discount(price, is_member):
    if price > 0:
        if is_member:
            return price * 0.9
        else:
            return price
    else:
        return 0
```

A **guard clause** deals with the unusual cases at the top, so the main logic stays flat:

```python
def discount(price, is_member):
    if price <= 0:
        return 0
    if not is_member:
        return price
    return price * 0.9

assert discount(100, True) == 90.0
assert discount(100, False) == 100
assert discount(-5, True) == 0
```

**Rule of thumb:** if you are indenting more than 2 or 3 levels, flatten with early returns.

#### The conditional expression (one-line choice)

```python
age = 20
label = "adult" if age >= 18 else "minor"
assert label == "adult"

def abs_value(n):
    return n if n >= 0 else -n

assert abs_value(-3) == 3
```

Use it for simple choices between two values. Use a normal `if` once it needs more than one line to read.

#### `pass`, and the empty branch

`pass` means "do nothing here". It fills a block that Python requires:

```python
def maybe(n):
    if n < 0:
        pass          # TODO: handle negatives later
    return n
```

#### Checking several values with `in`

```python
def is_weekend(day):
    return day in ("sat", "sun")

assert is_weekend("sun") is True
assert is_weekend("mon") is False
```

#### Dictionary dispatch: a table instead of a long chain

When the decision is "pick an action by name", a dictionary is shorter and easier to extend:

```python
def calculate(op, a, b):
    actions = {
        "add": lambda: a + b,
        "sub": lambda: a - b,
        "mul": lambda: a * b,
    }
    if op not in actions:
        raise ValueError(f"unknown operation: {op}")
    return actions[op]()

assert calculate("add", 2, 3) == 5
assert calculate("mul", 4, 5) == 20
```

(`lambda` is a tiny unnamed function, covered in Chapter 9.)

#### The `match` statement (structural pattern matching)

`match` compares a value against **patterns**. It is useful when you decide based on the *shape* of data (commands, tuples, messages):

```python
def describe(command):
    match command.split():
        case ["go", direction]:
            return f"going {direction}"
        case ["quit"]:
            return "bye"
        case [verb, *rest]:
            return f"unknown {verb} with {len(rest)} args"
        case _:
            return "empty"

assert describe("go north") == "going north"
assert describe("quit") == "bye"
assert describe("jump high now") == "unknown jump with 2 args"
assert describe("") == "empty"


def http_status(code):
    match code:
        case 200 | 201:
            return "ok"
        case 404:
            return "not found"
        case c if 500 <= c < 600:        # a guard: extra condition on the pattern
            return "server error"
        case _:
            return "other"

assert http_status(201) == "ok"
assert http_status(503) == "server error"
assert http_status(302) == "other"
```

`_` is the "match anything" pattern (the last door). `|` means "or". `case x if condition` adds a guard. A name in a pattern (like `direction`) **captures** the value.

### 7.5 How to recognize it

Use a decision when the problem says: "if", "otherwise", "when", "depending on", "classify", "validate", "choose", "unless", or lists **ranges** or **categories** (grades, price tiers, status codes).

| The shape of the rule | The tool |
|---|---|
| Two outcomes | `if/else`, or a conditional expression |
| Many exclusive outcomes | `if/elif/else`, or `match` |
| Several independent checks | separate `if`s |
| Bad input must be rejected first | guard clauses with early `return` or `raise` |
| Pick an action from a name | dictionary dispatch |
| React to the shape of a message | `match` |

### 7.6 How to think

**Method for any multi-way decision:**

1. **List the outcomes.** What are all the possible results?
2. **List the conditions** that lead to each. Are they exclusive, or can several be true?
3. **Order them.** For exclusive ranges, go from the extreme end. For overlapping rules, put the most specific rule first.
4. **Decide the `else`.** What should happen for something unexpected? Silently doing nothing is often wrong. Sometimes raising an error is right.
5. **Test with one value per branch plus every boundary.** For `grade`, that is 100, 90, 89, 80, 79, 70, 69, 60, 59, 0 (and a negative if it matters).

A **decision table** keeps you honest:

| Condition | Outcome |
|---|---|
| score ≥ 90 | A |
| 80 ≤ score < 90 | B |
| 70 ≤ score < 80 | C |
| 60 ≤ score < 70 | D |
| score < 60 | F |

Check that the table has **no gaps** (every possible score has an outcome) and **no overlaps** (no score has two). Gaps and overlaps are where most decision bugs hide.

### 7.7 Tips, tricks, and memory hooks

- **"First door wins."** Order your `elif`s on purpose.
- **"Most specific first."**
- **"Bad cases out early."** Use guard clauses.
- **"`elif` for exclusive, `if` for independent."**
- **Return the condition directly:** write `return n % 2 == 0`, not `if n % 2 == 0: return True else: return False`.
- **Test the boundaries,** where `>=` and `>` differ.
- **Avoid comparing a boolean to `True`.** Write `if is_ready:`, not `if is_ready == True:`.
- **Don't repeat a long condition.** Store it in a named variable: `is_valid = ...`.
- **Beware of an `else` that hides errors.** If only `"red"` and `"blue"` are valid, handle those, and `raise ValueError` for anything else.

### 7.8 Traps and debugging

- **Wrong order** (the grading bug).
- **Missing colon** or **inconsistent indentation** (`IndentationError`).
- **`if x = 5`** (assignment) instead of `==`. That is a `SyntaxError`.
- **A gap in the conditions:** a value matches nothing and the function silently returns `None`. If the end of a function can be reached without a `return`, you get `None`. Add an `else`, or end with a deliberate `return`/`raise`.
- **Overlapping conditions with `if` instead of `elif`,** so two branches run.
- **Float equality** in a condition (`if total == 0.3`).
- **Confusing `and` / `or`** in compound conditions. Name the pieces.
- **Debugging approach:** print which branch ran, or add a temporary `print("branch A")`. Better, test each branch with a tiny example.

### 7.9 Logic-building drills

**Drill 1: Find the gap.** Which input makes this return `None`?

```python
# fragment
def size(n):
    if n < 10:
        return "small"
    elif n > 10:
        return "large"
```

**Drill 2: Write the decision table first,** then the code, for shipping cost: orders under 50 pay 7; orders from 50 up to (but not including) 100 pay 3; orders of 100 or more ship free; a negative total is invalid (raise `ValueError`).

**Drill 3: Flatten.** Rewrite with guard clauses:

```python
# fragment
def can_vote(age, is_citizen):
    if age is not None:
        if age >= 18:
            if is_citizen:
                return True
            else:
                return False
        else:
            return False
    else:
        return False
```

**Drill 4: Triangle type.** Given three side lengths known to form a triangle, return `"equilateral"`, `"isosceles"`, or `"scalene"`. Which check must come first, and why?

*Answers.* (1) `n == 10` matches neither branch, so the function returns `None`. Fix: use `else:` for the second branch (`else: return "large"`) or `elif n >= 10`. (2)

```python
def shipping(total):
    if total < 0:
        raise ValueError("total cannot be negative")
    if total < 50:
        return 7
    if total < 100:
        return 3
    return 0

assert shipping(0) == 7
assert shipping(49.99) == 7
assert shipping(50) == 3
assert shipping(99.99) == 3
assert shipping(100) == 0
```

(3)

```python
def can_vote(age, is_citizen):
    if age is None:
        return False
    if age < 18:
        return False
    return bool(is_citizen)
```

(4) Check equilateral first, because an equilateral triangle also has two equal sides, so it would otherwise be reported as isosceles. `if a == b == c: ... elif a == b or b == c or a == c: ... else: ...`.

### 7.10 Exercises

1. Write `is_leap(year)` again from Chapter 5, using `if/elif/else` instead of one boolean expression. Which version do you find clearer?
2. Write `bmi_category(bmi)`: under 18.5 underweight, 18.5 up to 25 normal, 25 up to 30 overweight, 30 or more obese.
3. Write `fizzbuzz(n)` returning a list of results for `1..n`.
4. Write `route(request)` with `match` for a tuple like `("GET", "/home")`, `("POST", "/login")`, and a default.
5. Write `clamp(x, low, high)` returning `low` if `x < low`, `high` if `x > high`, else `x`. Test it at the boundaries. What if `low > high`?

*Answers.* (3) For each `i` in `range(1, n + 1)`, test `i % 15 == 0` first, then `% 3`, then `% 5`, else `str(i)`. (4) `match request: case ("GET", "/home"): ...; case ("POST", "/login"): ...; case _: ...`. (5) `return max(low, min(x, high))`. If `low > high` the inputs are invalid: raise `ValueError` first.

### 7.11 Interview questions

**Q: What is the difference between a chain of `if`s and `if/elif/else`?**
In `if/elif/else`, at most one branch runs (the first true one). Separate `if` statements are each evaluated independently, so several can run.

**Q: What are guard clauses and why use them?**
Early returns (or raises) at the top of a function that handle invalid or special cases first. They reduce nesting and keep the main logic at one indentation level.

**Q: What is the difference between `match` and an `if/elif` chain?**
`match` compares a value against *patterns* and can destructure sequences, dictionaries, and classes, bind names, and add guards. An `if/elif` chain evaluates arbitrary boolean expressions.

**Q: What does a Python function return if no `return` is executed?**
`None`.

**Q: How would you replace a long `if/elif` chain of string comparisons?**
With a dictionary mapping names to functions or values (dispatch table), or a `match` statement.

### 7.12 AI engineering corner

Decisions are the skeleton of every AI workflow:

- **Routing:** choose a cheap model for short questions and a strong model for hard ones, based on rules you can test.
- **Validation guards:** reject empty prompts, oversized inputs, or missing API keys at the top of the function.
- **Retry logic:** "if the error is a rate limit, wait and retry; if it is a bad request, stop; otherwise raise."
- **Output handling:** "if the reply is valid JSON, use it; elif it is wrapped in a code fence, strip it and retry; else raise."
- **`match` on structured replies:** tool calls, message types (`"text"`, `"tool_use"`), and event streams are exactly the "shape of data" that `match` handles well.
- **The decision table habit:** write down every outcome of a policy ("what do we do when the model returns nothing?") before coding. Unhandled branches become production incidents.

### 7.13 Recap

- `if/elif/else` runs the **first** true branch. **Order matters.**
- `elif` for exclusive options, separate `if`s for independent ones.
- **Guard clauses** keep code flat.
- Build a **decision table**, check for gaps and overlaps, and test every boundary.
- Return conditions directly. Use `in` for several values. Use a dictionary for name-to-action tables.
- `match` is for the shape of data.
- A function with a path that never returns gives you `None`.

---

## Chapter 8: Loops and loop patterns

### 8.1 Why this matters

Computers are good at repeating things. Loops let you process a million items with the same few lines. They are also where most logic is: counting, searching, filtering, accumulating. This chapter gives you **a small set of reusable patterns**. Once you know them, a new problem is rarely new. It is a pattern you have used before.

### 8.2 Try it first

Predict the output, writing out a trace table if you need to:

```python
# fragment
total = 0
for i in range(1, 5):
    total += i
print(total)

n = 10
while n > 0:
    n -= 3
print(n)
```

Then write, in plain English, the steps to find **the largest number in a list without using `max`**. Compare with Section 8.4.

### 8.3 The idea in plain words

> **Picture: a conveyor belt and a worker.** Items roll past on a belt. The worker looks at each item, one at a time, and does the same small job: add it to a pile, compare it to the best so far, drop it in a bin. When the belt is empty, the worker reports what is in the pile.

Every loop has the same four parts. **Ask these four questions** whenever you write one:

| Question | Meaning |
|---|---|
| 1. **What do I keep track of?** | The variable(s) that carry information across items |
| 2. **What is its starting value?** | Before the first item arrives |
| 3. **What do I do for each item?** | The body of the loop |
| 4. **What do I return when the belt is empty?** | The result |

### 8.4 Step by step

#### `for` loops

`for` goes through every item of a sequence (a list, a string, a `range`, a dictionary, a file):

```python
total = 0
for n in [3, 5, 2]:
    total += n
assert total == 10

letters = []
for ch in "abc":
    letters.append(ch.upper())
assert letters == ["A", "B", "C"]
```

#### `range`

```python
assert list(range(5)) == [0, 1, 2, 3, 4]              # stop is excluded
assert list(range(2, 6)) == [2, 3, 4, 5]
assert list(range(0, 10, 3)) == [0, 3, 6, 9]          # step
assert list(range(5, 0, -1)) == [5, 4, 3, 2, 1]       # counting down
assert len(range(3, 10)) == 7                         # stop - start items
```

`range(a, b)` gives `b - a` numbers, from `a` up to **but not including** `b`. This "start in, stop out" rule is the same as in slicing, and it avoids most off-by-one errors.

#### `enumerate`, `zip`, `reversed`

```python
names = ["Ada", "Bob", "Cy"]

for i, name in enumerate(names):                 # index AND value
    assert names[i] == name

assert list(enumerate(names, start=1)) == [(1, "Ada"), (2, "Bob"), (3, "Cy")]

ages = [30, 25, 41]
assert list(zip(names, ages)) == [("Ada", 30), ("Bob", 25), ("Cy", 41)]   # walk in parallel

assert list(reversed([1, 2, 3])) == [3, 2, 1]
```

Prefer `for item in items` over `for i in range(len(items))`. Use `enumerate` when you need the position too.

#### `while` loops

`while` repeats as long as a condition is true. Use it when you **do not know in advance** how many steps there will be:

```python
n = 10
while n > 0:
    n -= 3
assert n == -2          # 10 -> 7 -> 4 -> 1 -> -2
```

Every `while` loop needs **progress**: something inside must move toward making the condition false. If not, you have an infinite loop. Before running a `while`, ask: *"what changes each time, and why will it eventually stop?"*

A common pattern is `while True` with a `break`:

```python
def first_power_of_two_at_least(n):
    p = 1
    while True:
        if p >= n:
            break
        p *= 2
    return p

assert first_power_of_two_at_least(100) == 128
assert first_power_of_two_at_least(1) == 1
```

#### `break`, `continue`, and `else`

```python
# break: leave the loop now
for n in [4, 8, 15, 16]:
    if n % 5 == 0:
        found = n
        break
assert found == 15

# continue: skip to the next item
odd_sum = 0
for n in range(10):
    if n % 2 == 0:
        continue
    odd_sum += n
assert odd_sum == 25          # 1 + 3 + 5 + 7 + 9

# for ... else: the else runs only if the loop finished WITHOUT break
def is_prime(n):
    if n < 2:
        return False
    for d in range(2, int(n ** 0.5) + 1):
        if n % d == 0:
            break
    else:
        return True
    return False

assert [n for n in range(15) if is_prime(n)] == [2, 3, 5, 7, 11, 13]
```

#### Nested loops

A loop inside a loop runs the inner loop completely for each outer item:

```python
pairs = []
for a in [1, 2]:
    for b in ["x", "y"]:
        pairs.append((a, b))
assert pairs == [(1, "x"), (1, "y"), (2, "x"), (2, "y")]
```

The total work is (outer count) × (inner count). Two nested loops over `n` items do about `n²` steps. That is fine for 1,000 items and too slow for a million.

### 8.5 The loop pattern library

These twelve patterns cover most loops you will ever write. For each: the **signal** (what the problem says), the **four answers**, and the code.

#### Pattern 1: Counting

*Signal:* "how many…". *Track:* `count`. *Start:* `0`. *Each item:* if it qualifies, `count += 1`. *Return:* `count`.

```python
def count_evens(nums):
    count = 0
    for n in nums:
        if n % 2 == 0:
            count += 1
    return count

assert count_evens([1, 2, 3, 4, 6]) == 3
assert count_evens([]) == 0
```

#### Pattern 2: Accumulating (sum, product, joining)

*Signal:* "total", "sum of", "product". *Track:* `total`. *Start:* `0` for sums, **`1` for products**, `""` for text.

```python
def product(nums):
    result = 1                    # not 0! 0 would make everything 0
    for n in nums:
        result *= n
    return result

assert product([2, 3, 4]) == 24
assert product([]) == 1           # the "empty product" is 1 by convention
```

#### Pattern 3: Finding the extreme (max, min)

*Signal:* "largest", "smallest", "best", "cheapest". *Track:* `best`. *Start:* **the first item** (not `0`). *Each item:* if it beats `best`, replace.

```python
def largest(nums):
    if not nums:
        return None
    best = nums[0]
    for n in nums[1:]:
        if n > best:
            best = n
    return best

assert largest([3, 9, 2]) == 9
assert largest([-5, -2, -9]) == -2     # starting from 0 would wrongly give 0
assert largest([]) is None
```

#### Pattern 4: Checking (any / all) with early exit

*Signal:* "is there any…", "are all…". *Idea:* stop as soon as the answer is known.

```python
def has_negative(nums):
    for n in nums:
        if n < 0:
            return True           # found one: no need to look further
    return False                  # the loop ended: none found

def all_positive(nums):
    for n in nums:
        if n <= 0:
            return False          # one failure is enough
    return True

assert has_negative([3, -1, 4]) is True
assert has_negative([]) is False
assert all_positive([1, 2]) is True
assert all_positive([]) is True     # "all of nothing" is true
```

**Important:** `return False` belongs **after** the loop, not inside it. Placing it inside would decide after looking at only the first item.

#### Pattern 5: Searching (the first match)

*Signal:* "find the first…", "position of…". *Idea:* return as soon as you find it. Decide what "not found" returns.

```python
def index_of(items, target):
    for i, item in enumerate(items):
        if item == target:
            return i
    return -1

assert index_of(["a", "b", "c"], "c") == 2
assert index_of(["a", "b"], "z") == -1
```

#### Pattern 6: Filtering

*Signal:* "keep only…", "remove…", "those that…". *Idea:* build a **new list** with items that pass.

```python
def keep_long_words(words, min_len):
    result = []
    for w in words:
        if len(w) >= min_len:
            result.append(w)
    return result

assert keep_long_words(["a", "bbb", "cc", "dddd"], 3) == ["bbb", "dddd"]
```

#### Pattern 7: Transforming (mapping)

*Signal:* "convert each…", "double every…". *Idea:* one result per input item.

```python
def to_celsius(fahrenheit_list):
    out = []
    for f in fahrenheit_list:
        out.append(round((f - 32) * 5 / 9, 1))
    return out

assert to_celsius([32, 212, 98.6]) == [0.0, 100.0, 37.0]
```

#### Pattern 8: Counting by category (frequency)

*Signal:* "how many of each", "most common". *Track:* a dictionary from item to count.

```python
def frequency(items):
    counts = {}
    for item in items:
        counts[item] = counts.get(item, 0) + 1
    return counts

assert frequency("banana") == {"b": 1, "a": 3, "n": 2}
assert frequency([]) == {}
```

#### Pattern 9: Running totals

*Signal:* "cumulative", "balance after each", "prefix". *Idea:* keep a running value, and record it after each item.

```python
def running_totals(nums):
    out = []
    total = 0
    for n in nums:
        total += n
        out.append(total)
    return out

assert running_totals([1, 2, 3, 4]) == [1, 3, 6, 10]
```

#### Pattern 10: Looking at neighbors (the "previous item" pattern)

*Signal:* "sorted?", "increasing", "consecutive", "differences". *Idea:* compare each item to the one before it, with `range(1, len(items))`.

```python
def is_sorted(nums):
    for i in range(1, len(nums)):
        if nums[i - 1] > nums[i]:
            return False
    return True

assert is_sorted([1, 2, 2, 5]) is True
assert is_sorted([3, 1]) is False
assert is_sorted([]) is True
assert is_sorted([7]) is True
```

#### Pattern 11: Looking at all pairs

*Signal:* "any two items", "pairs that…". *Idea:* a nested loop where the inner loop starts after the outer index, so each pair is seen once and no item pairs with itself.

```python
def count_pairs_with_sum(nums, target):
    count = 0
    for i in range(len(nums)):
        for j in range(i + 1, len(nums)):
            if nums[i] + nums[j] == target:
                count += 1
    return count

assert count_pairs_with_sum([1, 2, 3, 4, 5], 6) == 2    # (1,5) and (2,4)
```

This is `O(n²)`. It is the **brute force** for a whole family of problems. In the DSA books you will learn faster replacements.

#### Pattern 12: A `while` loop that changes a number

*Signal:* "digits of a number", "repeat until it becomes…". *Idea:* each step moves the state closer to the end.

```python
def digit_sum(n):
    n = abs(n)
    total = 0
    while n > 0:
        total += n % 10       # the last digit
        n //= 10              # drop the last digit
    return total

def gcd(a, b):
    while b != 0:
        a, b = b, a % b       # Euclid's algorithm
    return a

def collatz_steps(n):
    steps = 0
    while n != 1:
        n = n // 2 if n % 2 == 0 else 3 * n + 1
        steps += 1
    return steps

assert digit_sum(1234) == 10
assert digit_sum(0) == 0
assert gcd(48, 18) == 6
assert collatz_steps(6) == 8     # 6 3 10 5 16 8 4 2 1
assert collatz_steps(1) == 0
```

### 8.6 How to recognize it

| The problem says… | The pattern |
|---|---|
| "how many", "count" | 1: counting |
| "sum", "total", "product", "combine" | 2: accumulating |
| "biggest", "smallest", "best", "worst" | 3: extreme |
| "is there any", "does it contain", "are all" | 4: checking |
| "first", "position of", "find" | 5: searching |
| "keep", "only", "remove", "exclude" | 6: filtering |
| "convert", "double", "for each, compute" | 7: transforming |
| "how often", "group by", "count of each" | 8: frequency |
| "running", "cumulative", "balance after each" | 9: running totals |
| "sorted", "increasing", "difference between consecutive" | 10: neighbors |
| "any two", "every pair", "combinations of two" | 11: pairs |
| "digits", "until", "repeat while" | 12: `while` with state |

### 8.7 How to think

**The four-question recipe** (from Section 8.3) is your reliable starting point. Then:

1. **Say it as a person doing it by hand.** "I look at each score. I remember the biggest one so far. If a new score is bigger, I replace my memory." Your memory is the loop variable.
2. **Write down the starting value and ask "is that safe for empty input, negatives, one item?"** (For the max, starting at `0` fails on all-negative lists.)
3. **State the invariant.** An *invariant* is a sentence that is true at the top of every iteration. For the max loop: "`best` is the largest among the items I have already looked at." If you can say it, you can trust the loop.
4. **Check both ends:** the first iteration and the last.
5. **Decide whether you need the index.** If not, loop over items directly.
6. **For a `while`, prove it stops.** Name the quantity that gets smaller.
7. **Combine patterns.** Real problems are usually two patterns together. "The average of the positive numbers" = filtering + accumulating + dividing. "The longest word" = extreme with `len` as the measure.

**Worked example: combine patterns.** *Return the longest word in a sentence (the first one if there is a tie).*

- Split into words (a string tool from Chapter 6).
- Extreme pattern, measuring `len`. Use `>` (not `>=`) so ties keep the first one.

```python
def longest_word(sentence):
    words = sentence.split()
    if not words:
        return None
    best = words[0]
    for w in words[1:]:
        if len(w) > len(best):      # ">" not ">=": on a tie the first word stays
            best = w
    return best

assert longest_word("a quick brown fox") == "quick"     # "quick" and "brown" tie: the first wins
assert longest_word("") is None
```

### 8.8 Tips, tricks, and memory hooks

- **"Four questions: track, start, each, return."**
- **"Max starts from the first item, not zero."** **"Product starts at one."**
- **"`return False` after the loop, not inside it."**
- **"Start in, stop out."** For `range` and slices.
- **"Pairs: inner loop starts at `i + 1`."**
- **Don't change a list while looping over it.** Loop over a copy (`for x in items[:]`), or build a new list.
- **Use `enumerate` instead of a manual counter,** and `zip` to walk two lists together.
- **Name the loop variable for what it is:** `for score in scores`, not `for x in scores`.
- **A loop that builds a list with one `append` per item is a comprehension in disguise** (Chapter 14).
- **Debug with a trace table** and `print(i, item, total)` inside the loop.

### 8.9 Traps and debugging

- **Off-by-one errors:** `range(n)` stops at `n - 1`. `range(1, n)` skips index `0`. Test the first and last item.
- **Wrong starting value:** `best = 0`, or `total = 1` for a sum.
- **Return inside the loop** when it belongs after.
- **Modifying a list while iterating** (items get skipped).
- **Infinite `while`:** nothing changes the condition. Print the variable to see it.
- **Forgetting the empty input:** `nums[0]` on an empty list is an `IndexError`.
- **Shadowing:** using `i` for both loops in a nested loop.
- **Reusing a variable** from an earlier loop by accident. Initialize it right before the loop that uses it.
- **`for i in range(len(x))` and then `x[i+1]`** goes out of range on the last step. Use `range(len(x) - 1)`.

### 8.10 Logic-building drills

**Drill 1: Trace.** Fill in a trace table for:

```python
# fragment
count = 0
for ch in "banana":
    if ch == "a":
        count += 1
```

**Drill 2: Find the bug** in each:

```python
# fragment
def all_even(nums):
    for n in nums:
        if n % 2 == 0:
            return True
    return False
```

```python
# fragment
def total_prices(prices):
    total = 0
    for p in prices:
        total = p
    return total
```

```python
# fragment
def second_item_onward(items):
    for i in range(1, len(items) + 1):
        print(items[i])
```

**Drill 3: Name the pattern(s)** and write the four answers for each:

1. The average of the positive numbers in a list.
2. The first repeated character in a string.
3. Are there two numbers in the list that add up to 10?

**Drill 4: Write them.**

1. `count_vowels(text)`
2. `second_largest(nums)`, returning `None` if there are fewer than two distinct values.
3. `longest_streak(nums)`: the longest run of equal consecutive values, such as `[1, 1, 2, 2, 2, 3]` → `3`.
4. `reverse_digits(n)`: `1234` → `4321`, using `while`.
5. `print_multiplication_table(n)`: return a list of strings, one per row.

*Answers.* (1) Trace for `"banana"`:

| `ch` | `count` after |
|---|---|
| b | 0 |
| a | 1 |
| n | 1 |
| a | 2 |
| n | 2 |
| a | 3 |

(2) First: it returns `True` at the first even number, so it answers "is *any* even?" rather than "are *all* even?". Fix: `if n % 2 != 0: return False` inside the loop and `return True` after it. Second: `total = p` overwrites instead of adding. Use `total += p`. Third: `range(1, len(items) + 1)` goes one past the end, so `items[len(items)]` raises `IndexError`. Use `range(1, len(items))`, or better, `for item in items[1:]`. (3) (1) filter + accumulate + count + divide (guard against an empty result). (2) searching, with a `seen` set: return the first character already seen. (3) pairs, nested loop with `i < j`, return `True` as soon as a pair sums to 10 (a fast version with a set comes in DSA Book 2).

(4)

```python
def count_vowels(text):
    count = 0
    for ch in text.lower():
        if ch in "aeiou":
            count += 1
    return count


def second_largest(nums):
    first = second = None
    for n in nums:
        if first is None or n > first:
            if first is not None and n != first:
                second = first
            first = n
        elif n != first and (second is None or n > second):
            second = n
    return second


def longest_streak(nums):
    if not nums:
        return 0
    best = current = 1
    for i in range(1, len(nums)):
        if nums[i] == nums[i - 1]:
            current += 1
        else:
            current = 1
        if current > best:
            best = current
    return best


def reverse_digits(n):
    sign = -1 if n < 0 else 1
    n = abs(n)
    result = 0
    while n > 0:
        result = result * 10 + n % 10
        n //= 10
    return sign * result


def multiplication_table(n):
    rows = []
    for i in range(1, n + 1):
        row = []
        for j in range(1, n + 1):
            row.append(str(i * j))
        rows.append(" ".join(row))
    return rows


assert count_vowels("Education") == 5
assert second_largest([5, 1, 9, 7]) == 7
assert second_largest([4, 4, 1]) == 1
assert second_largest([3, 3]) is None
assert second_largest([]) is None
assert longest_streak([1, 1, 2, 2, 2, 3]) == 3
assert longest_streak([]) == 0
assert longest_streak([7]) == 1
assert reverse_digits(1234) == 4321
assert reverse_digits(-120) == -21
assert multiplication_table(3) == ["1 2 3", "2 4 6", "3 6 9"]
```

### 8.11 Exercises

1. Write `count_words_longer_than(text, n)`.
2. Write `average_of_positives(nums)`; return `None` if there are none.
3. Write `remove_adjacent_duplicates(nums)`: `[1, 1, 2, 2, 2, 3, 1]` → `[1, 2, 3, 1]`.
4. Write `is_palindrome_number(n)` with a `while` loop and no strings.
5. Write `two_sum_brute(nums, target)` returning the indices `(i, j)` of the first pair that sums to `target`, or `None`.
6. Write `pascal_row(n)` that returns row `n` of Pascal's triangle by building from the previous row.
7. Write a loop that prints a right triangle of stars with `n` rows. (Return it as a list of strings.)
8. **Challenge:** write `compress(text)` so `"aaabcc"` becomes `"a3b1c2"`. Use the "previous item" and "running count" patterns together.

*Answers.* (3) Start with an empty result. Append `n` only if the result is empty or `n != result[-1]`. (4) Reverse the digits as in `reverse_digits` and compare with the original. (5) Pairs pattern with an early `return (i, j)`. After the loops, `return None`. (6) Row `0` is `[1]`. Each next row starts and ends with `1`, and each middle item is `prev[i - 1] + prev[i]`. (7) `["*" * i for i in range(1, n + 1)]`. (8) Keep `current` and `count`. When the next character differs (or the text ends), append `current + str(count)` and reset. Remember to flush the last run after the loop.

### 8.12 Interview questions

**Q: When do you use `for` and when `while`?**
`for` when you iterate over a known sequence or a fixed number of times. `while` when the number of steps is not known in advance and depends on a condition that changes inside the loop.

**Q: What is the difference between `break`, `continue`, and `pass`?**
`break` leaves the loop. `continue` skips to the next iteration. `pass` does nothing and is just a placeholder.

**Q: What does the `else` clause on a loop do?**
It runs only if the loop finished normally, without hitting `break`. It is useful for "search, and handle not found".

**Q: What is a loop invariant?**
A condition that is true before and after each iteration. It helps prove that a loop is correct.

**Q: What is the time complexity of a nested loop over the same list?**
`O(n²)` for two nested loops, because the inner loop runs `n` times for each of the `n` outer iterations.

**Q: Why is it dangerous to modify a list while iterating over it?**
The iterator tracks positions. Removing or inserting shifts items, so it can skip some or process some twice. Build a new list, or iterate over a copy.

**Q: How would you find the maximum of a list without `max()`?**
Start with the first element, scan the rest, and replace the current best whenever a larger element appears. Handle the empty list explicitly.

### 8.13 AI engineering corner

Loops are the backbone of AI pipelines:

- **Batch processing:** "for each document: clean, split into chunks, embed". This is the *transform* pattern, repeated over thousands of items.
- **Retry loops:** `while attempts < 3:` try the call, `break` on success, and wait longer after each failure. The progress rule is "attempts increases".
- **Streaming:** model replies arrive as chunks. `for chunk in stream:` appends each piece (accumulate text with a list, then `join`).
- **Agent loops:** an AI agent is, at heart, a `while` loop: ask the model, run the tool it requests, add the result, repeat until the model answers **or a step limit is reached.** Without the limit, you have an infinite loop that spends money. The "prove it stops" habit from this chapter becomes a safety rule.
- **Evaluation:** "for each test case: run the system, compare to expected, count passes" is the *counting* pattern with a nested function call.
- **Pairs and costs:** a nested loop over 10,000 documents is 100 million comparisons. Knowing `O(n²)` early saves you from slow similarity searches (the later AI books show the fix).

### 8.14 Recap

- A loop is a **conveyor belt**. Ask four questions: track what, start where, do what per item, return what.
- `range(a, b)` is "start in, stop out". Prefer `for item in items`, `enumerate`, `zip`.
- `while` needs **progress**. `break`, `continue`, and loop `else` control the flow.
- Twelve patterns: count, accumulate, extreme, check, search, filter, transform, frequency, running total, neighbors, pairs, `while` on a number.
- Max starts from the first item. Product starts at 1. `return False` goes after the loop.
- State the **invariant**, check the first and last iteration, and test empty input.

---

## Chapter 9: Functions

### 9.1 Why this matters

A function is a named, reusable piece of logic. It is the main tool for managing complexity: instead of one long script that does everything, you write small functions that each do one thing, give them clear names, and combine them. Every library you will use is a collection of functions. Every AI agent tool is a function. If you learn one thing well in this book, make it this chapter.

### 9.2 Try it first

Predict what each call returns or prints:

```python
# fragment
def power(base, exponent=2):
    return base ** exponent

def shout(text):
    print(text.upper())

print(power(3))
print(power(2, 5))
print(power(exponent=3, base=2))
result = shout("hi")
print(result)
```

### 9.3 The idea in plain words

> **Picture: a vending machine.** You put in something (the arguments), the machine does a fixed job inside, and something comes out (the return value). You do not need to know how the inside works to use it, only what goes in and what comes out. And the machine does not care who is using it.

A function has four parts:

```text
def  name ( parameters ) :        <- the signature: what goes in
        body                       <- the steps
        return value               <- what comes out
```

- **Parameters** are the names in the definition (`base`, `exponent`).
- **Arguments** are the actual values you pass in a call (`3`, `5`).

### 9.4 Step by step

#### Defining and calling

```python
def add(a, b):
    return a + b

assert add(2, 3) == 5
```

A function **does nothing until it is called.** `def` only stores the recipe.

#### `return` versus `print`

This is the most common beginner mix-up.

```python
def add_print(a, b):
    print(a + b)           # shows the value on the screen, returns None

def add_return(a, b):
    return a + b           # hands the value back to the caller

x = add_print(2, 3)        # prints 5, but x is None
y = add_return(2, 3)       # prints nothing, y is 5
assert x is None
assert y == 5
```

- **`print`** is for humans to read.
- **`return`** is for other code to use.

Functions you can test and reuse **return** values. They do not print them. When a function reaches `return`, it stops immediately. A function with no `return` gives back `None`.

#### Returning several values

```python
def min_max(nums):
    return min(nums), max(nums)      # really one tuple: (min, max)

low, high = min_max([4, 1, 9])       # unpacking
assert (low, high) == (1, 9)
```

#### Parameter styles

```python
# 1. Default values
def greet(name, greeting="Hello"):
    return f"{greeting}, {name}!"

assert greet("Ada") == "Hello, Ada!"
assert greet("Ada", "Hi") == "Hi, Ada!"

# 2. Keyword arguments: pass by name, in any order
assert greet(greeting="Hey", name="Bob") == "Hey, Bob!"

# 3. *args: collect extra positional arguments into a tuple
def total(*numbers):
    return sum(numbers)

assert total(1, 2, 3) == 6
assert total() == 0

# 4. **kwargs: collect extra keyword arguments into a dictionary
def describe(**fields):
    return sorted(fields.items())

assert describe(b=2, a=1) == [("a", 1), ("b", 2)]

# 5. Keyword-only (after *): the caller MUST name them
def connect(host, *, port=80, secure=False):
    return (host, port, secure)

assert connect("x.com", port=443, secure=True) == ("x.com", 443, True)
try:
    connect("x.com", 443)          # TypeError: port must be named
except TypeError:
    pass

# 6. Positional-only (before /)
def double(x, /):
    return x * 2

assert double(4) == 8
```

**Order of parameters:** normal, then defaults, then `*args`, then keyword-only, then `**kwargs`.

**Spreading a list or dictionary into a call:**

```python
args = (2, 5)
kwargs = {"exponent": 3}
def power(base, exponent=2):
    return base ** exponent

assert power(*args) == 32           # power(2, 5)
assert power(2, **kwargs) == 8      # power(2, exponent=3)
```

#### Docstrings and type hints

A **docstring** describes what a function does. A **type hint** says what types it expects and returns. Python does not enforce hints, but your editor and tools use them, and they are excellent documentation.

```python
def average(numbers: list[float]) -> float | None:
    """Return the mean of numbers, or None if the list is empty."""
    if not numbers:
        return None
    return sum(numbers) / len(numbers)

assert average([2, 4]) == 3.0
assert average([]) is None
assert average.__doc__.startswith("Return the mean")
```

#### Functions are values

In Python a function is an object like any other. You can store it in a variable, put it in a list or dictionary, pass it to another function, or return it from one.

```python
def square(x):
    return x * x

f = square                       # no parentheses: the function itself, not a call
assert f(4) == 16

def apply_twice(func, value):
    return func(func(value))

assert apply_twice(square, 3) == 81        # square(square(3))

operations = {"square": square, "negate": lambda x: -x}
assert operations["negate"](5) == -5
```

A **lambda** is a tiny function written in one expression: `lambda x: x * 2`. Use it for short throwaway functions, especially as a `key`:

```python
words = ["pear", "fig", "banana"]
assert sorted(words, key=len) == ["fig", "pear", "banana"]                      # by length: 3, 4, 6
assert sorted(words, key=lambda w: w[-1]) == ["banana", "fig", "pear"]          # by last letter: a, g, r
```

**`map`, `filter`** apply functions to sequences. Comprehensions (Chapter 14) are usually clearer, but you will see these:

```python
assert list(map(str.upper, ["a", "b"])) == ["A", "B"]
assert list(filter(lambda n: n > 2, [1, 2, 3, 4])) == [3, 4]
```

#### Pure functions and side effects

A **pure function** returns a result that depends only on its arguments, and changes nothing else. A **side effect** is anything else a function does: printing, changing a list you passed in, writing a file, calling a network service.

```python
def add_pure(items, x):
    return items + [x]            # new list. The input is untouched.

def add_impure(items, x):
    items.append(x)               # changes the caller's list

a = [1]
assert add_pure(a, 2) == [1, 2] and a == [1]
add_impure(a, 2)
assert a == [1, 2]
```

Prefer pure functions where you can. They are easy to test, easy to reason about, and safe to run twice. Keep side effects in a few clearly named places.

#### Calling functions from functions (decomposition)

Big problems become small functions that call each other:

```python
def clean_words(text):
    return [w.strip(".,!?").lower() for w in text.split()]

def count_words(words):
    counts = {}
    for w in words:
        counts[w] = counts.get(w, 0) + 1
    return counts

def top_word(text):
    counts = count_words(clean_words(text))
    if not counts:
        return None
    return max(counts, key=counts.get)

assert top_word("The cat and the dog. The end!") == "the"
assert top_word("") is None
```

Each piece does one thing, can be tested alone, and has a name that says what it does.

### 9.5 How to recognize it

Write a function when:

- You copy and paste the same lines a second time.
- A block of code has a clear name, such as "clean the text" or "check if valid".
- You want to test a piece of logic by itself.
- A long script is becoming hard to read.
- An outside tool (a test, an AI agent, a web framework) needs something it can call.

### 9.6 How to think: the function recipe

1. **Name it** with a verb phrase that says what it does: `count_vowels`, `is_valid_email`, `build_prompt`. If you cannot name it, you do not know yet what it does.
2. **Decide the inputs and the output** (the signature). What types? What is returned for "nothing" cases?
3. **Write examples as `assert`s first.** (Chapter 2: example before code.)
4. **Write the body** with the loop patterns and decisions you know.
5. **One job per function.** If your description contains "and", split it.
6. **Keep it short.** If it does not fit on one screen, find a part that deserves its own name.
7. **Return, don't print**, unless printing *is* the job.
8. **Decide what bad input does:** return `None`, return a default, or `raise` an error (Chapter 17). Be consistent.

### 9.7 Tips, tricks, and memory hooks

- **"Return it, don't print it."**
- **"Verb names for actions, `is_`/`has_` for yes/no."** (`is_empty`, `has_access`)
- **"Defaults are made once"** (Chapter 4): never `=[]`.
- **"No parentheses = the function itself. Parentheses = call it."** (`f` vs `f()`)
- **Keyword-only parameters (`*`) make calls readable** and prevent mixed-up argument order: `connect(host, port=443)`.
- **Few parameters.** More than 4 or 5 is a sign to group them or split the function.
- **Write the docstring's first line as a command:** "Return the average of…".
- **`help(func)`** shows the docstring.
- **A function that always returns the same type is easier to use** than one that returns a number sometimes and a string other times.

### 9.8 Traps and debugging

- **Forgetting `return`:** the call gives `None`. If a result is `None` unexpectedly, check for a missing `return`.
- **Returning too early:** a `return` inside a loop ends the whole function.
- **`print` instead of `return`:** works on the screen, fails in the next function.
- **Mutable default arguments.**
- **Changing the argument by accident** (a list parameter). Copy first, or return a new list.
- **Calling without parentheses:** `result = compute` stores the function. `result = compute()` calls it.
- **Wrong number of arguments:** `TypeError: add() takes 2 positional arguments but 3 were given`. Read it literally.
- **Recursion without a stopping case** (Chapter 11).
- **Name collisions:** defining a function called `sum` or `max` hides the built-in.

### 9.9 Logic-building drills

**Drill 1: Predict** the "Try it first" block. Answers below.

**Drill 2: Spot the bug.**

```python
# fragment
def total(prices):
    sum = 0
    for p in prices:
        sum += p
    return sum

def is_even(n):
    if n % 2 == 0:
        return True
    return False

def add_tax(price):
    price * 1.2

print(total([1, 2, 3]))
print(add_tax(100))
```

**Drill 3: Decompose.** You are asked: "Given a list of order totals, print a report showing the number of orders, the total revenue, the average order, and the largest order." Name the small functions you would write and what each returns.

**Drill 4: Write them (with examples first).**

1. `is_even(n)` and `is_odd(n)`, written without `if`.
2. `clamp(x, low, high)`.
3. `word_lengths(text)` returning a dictionary from word to length.
4. `make_greeter(greeting)`... (preview of Chapter 10) a function that *returns* a function.
5. `apply_n_times(func, x, n)`.

*Answers.* (1) Prints `9`, `32`, `8`, then `HI` (from inside `shout`), then `None`: `power(3)` is `3 ** 2`; `power(2, 5)` is `2 ** 5`; `power(exponent=3, base=2)` is `2 ** 3`; `shout` prints and returns `None`, so `result` is `None`. (2) First: `sum` shadows the built-in `sum`. Rename it `total`. Second: not a bug, but it can be written `return n % 2 == 0`. Third: `price * 1.2` computes a value and throws it away. `add_tax(100)` returns `None`. Write `return price * 1.2`. (3) `count_orders(orders)` → `len(orders)`; `total_revenue(orders)` → `sum(orders)`; `average_order(orders)` → total divided by count, or `None` if empty; `largest_order(orders)` → `max(...)` or `None`; `format_report(orders)` → builds the text from the results of the four; the `print` happens only in the last step. (4)

```python
def is_even(n):
    return n % 2 == 0

def is_odd(n):
    return not is_even(n)

def clamp(x, low, high):
    if low > high:
        raise ValueError("low must not be greater than high")
    return max(low, min(x, high))

def word_lengths(text):
    return {w: len(w) for w in text.split()}

def apply_n_times(func, x, n):
    for _ in range(n):
        x = func(x)
    return x

assert is_even(4) and is_odd(7)
assert clamp(15, 0, 10) == 10 and clamp(-3, 0, 10) == 0 and clamp(5, 0, 10) == 5
assert word_lengths("hi there") == {"hi": 2, "there": 5}
assert apply_n_times(lambda v: v * 2, 1, 5) == 32
```

### 9.10 Exercises

1. Write `is_palindrome(text)`, using a helper `normalize(text)`.
2. Write `fizzbuzz(n)` returning a list, and separately a function that prints it. Why is that split useful?
3. Write `compose(f, g)` that returns a function computing `f(g(x))`.
4. Write `retry(func, attempts)` that calls `func()` up to `attempts` times and returns the first result that does not raise an exception. Preview: you need `try/except` from Chapter 17.
5. Write `describe_person(name, age, *, city="unknown")`. Call it three different ways.
6. What is the difference between `def f(x, y=[])` and `def f(x, y=None)`? Show with a test.

*Answers.* (2) The returning function can be tested with `assert`. The printing function is a thin wrapper. (3) `def compose(f, g): return lambda x: f(g(x))`. (4) Loop `for attempt in range(attempts)`; `try: return func()` / `except Exception: if attempt == attempts - 1: raise`. (6) See Section 4.4.

### 9.11 Interview questions

**Q: What is the difference between parameters and arguments?**
Parameters are the names in the function definition. Arguments are the values passed in a call.

**Q: What does a function return if there is no `return`?**
`None`.

**Q: What are `*args` and `**kwargs`?**
`*args` collects extra positional arguments into a tuple. `**kwargs` collects extra keyword arguments into a dictionary.

**Q: What does it mean that functions are first-class objects?**
Functions can be assigned to variables, stored in data structures, passed as arguments, and returned from other functions.

**Q: What is a pure function?**
One whose result depends only on its arguments and which has no side effects. Pure functions are easy to test and reason about.

**Q: What is the difference between `return` and `print`?**
`return` gives a value back to the caller. `print` sends text to the screen and returns `None`.

**Q: What is a lambda and when is it appropriate?**
An anonymous one-expression function. Use for short throwaway functions such as sort keys. Use a normal `def` when it needs a name, several statements, or documentation.

**Q: Why avoid mutable default arguments?**
Defaults are evaluated once, so the same object is shared across calls.

### 9.12 AI engineering corner

Functions are the units everything else is built from:

- **A model call wrapper.** One function `ask_model(prompt, *, temperature=0.0, max_tokens=500)` hides the provider details. Keyword-only parameters stop you from mixing up settings. Swap providers in one place.
- **Prompt builders as pure functions.** `build_prompt(question, context_chunks)` returns a string and touches nothing else, so you can unit test prompts without calling a model.
- **Tools for agents are functions.** An AI agent is given a list of functions (`search_docs(query)`, `get_weather(city)`) with names, parameters, and docstrings, and it asks to call them. A *clear name, clear parameters, and a clear docstring* are literally what the model reads to decide how to use your tool.
- **Type hints become schemas.** Libraries read your hints and docstring to produce the description sent to the model, and validate the arguments it returns.
- **Small functions are testable with a fake model.** If the call to the model is a separate function, tests can replace it with a fake that returns a fixed reply.

### 9.13 Recap

- A function is a **vending machine**: arguments in, return value out.
- **Return, don't print.** No `return` means `None`.
- Parameters: defaults, keyword arguments, `*args`, `**kwargs`, keyword-only (`*`), positional-only (`/`).
- Functions are **values**: store, pass, return them. `lambda` is a tiny function.
- Prefer **pure** functions. Keep side effects in a few places.
- **Recipe:** name, signature, examples first, body, one job, test.

---

## Chapter 10: Scope and closures

### 10.1 Why this matters

*Which* variable does a name refer to, at *this* line? The answer is **scope**. Getting it wrong causes `NameError` and bugs where a variable changes in a function but not outside it. Closures, functions that remember the variables around them, are the basis of decorators (Book P2), callbacks, and many async patterns.

### 10.2 Try it first

Predict, without running:

```python
# fragment
x = "outside"

def show():
    print(x)

def change():
    x = "inside"
    print(x)

show()
change()
print(x)
```

and:

```python
# fragment
count = 0

def increment():
    count += 1

increment()
```

### 10.3 The idea in plain words

> **Picture: nested rooms, each with its own whiteboard.** When code asks for a name, Python looks on the whiteboard in the *current* room first. If the name isn't there, it checks the room that *contains* this one, then the one outside that, and so on. The first board that has the name wins.

Python's lookup order is called **LEGB**:

| Letter | Scope | Meaning |
|---|---|---|
| **L** | Local | names created inside the current function |
| **E** | Enclosing | names in any function that contains this one |
| **G** | Global | names at the top level of the file (module) |
| **B** | Built-in | names Python provides: `len`, `print`, `sum`, ... |

### 10.4 Step by step

#### Reading versus assigning

```python
x = "outside"

def show():
    print(x)              # no local x: look outward, find the global x

def change():
    x = "inside"          # ASSIGNING creates a NEW local x
    return x

show()                    # prints: outside
assert change() == "inside"
assert x == "outside"     # the global is untouched
```

**The key rule:** *reading* a name looks outward. *Assigning* a name creates it in the **current** scope (unless you declare otherwise).

#### The `UnboundLocalError`

```python
count = 0

def increment():
    count += 1            # means count = count + 1. That is an assignment, so count is LOCAL here...
                          # ...but it has no value yet. Python raises UnboundLocalError.

try:
    increment()
except UnboundLocalError:
    pass
```

Because the function assigns to `count`, Python decides `count` is local **for the whole function**, including the line before the assignment.

#### `global` and `nonlocal`

```python
counter = 0

def bump():
    global counter        # "I mean the module-level one"
    counter += 1

bump(); bump()
assert counter == 2
```

`global` works but is usually a **bad design**: anything can change the value, and functions become hard to test. Prefer passing values in and returning results.

`nonlocal` is for a name in an *enclosing function*:

```python
def make_counter():
    count = 0
    def step():
        nonlocal count     # the count from make_counter
        count += 1
        return count
    return step

c = make_counter()
assert (c(), c(), c()) == (1, 2, 3)
```

#### Closures

A **closure** is an inner function that **remembers** the variables of the function that created it, even after that outer function has finished.

```python
def make_multiplier(factor):
    def multiply(x):
        return x * factor          # "factor" is remembered
    return multiply

double = make_multiplier(2)
triple = make_multiplier(3)
assert double(5) == 10
assert triple(5) == 15
assert double.__closure__ is not None      # Python stores the remembered values here
```

```text
make_multiplier(2) ──► returns multiply   (carrying: factor = 2)
make_multiplier(3) ──► returns multiply   (carrying: factor = 3)   <- a separate copy
```

Each call to `make_multiplier` builds a separate "room" with its own `factor`, so `double` and `triple` do not interfere. That is a **function factory**.

A closure can hold private state without a class:

```python
def make_account(balance=0):
    def deposit(amount):
        nonlocal balance
        balance += amount
        return balance
    def get():
        return balance
    return deposit, get

deposit, get_balance = make_account(100)
deposit(50)
assert get_balance() == 150
```

#### Closures capture variables, not values (the late-binding trap)

```python
funcs = [lambda: i for i in range(3)]
assert [f() for f in funcs] == [2, 2, 2]       # all three see the SAME i, which ended at 2

funcs = [lambda i=i: i for i in range(3)]      # bind the current value as a default argument
assert [f() for f in funcs] == [0, 1, 2]
```

A closure looks up the variable **when it is called**, not when it was created. In a loop, every function shares the one loop variable. Fix it by binding the value at creation (as a default argument, or by calling a factory function).

#### Shadowing built-ins

```python
def bad(items):
    list = [x for x in items]      # hides the built-in list inside this function
    return list

assert bad([1, 2]) == [1, 2]
```

It works here, but after `list = ...` you can no longer call `list(...)` in that scope. Choose other names.

#### Why globals are risky, and what to do instead

| Problem with a global | Better |
|---|---|
| Any function can change it, so bugs are far from their cause | Pass values as arguments, return results |
| Tests affect each other through it | Keep state in an object or closure |
| Hidden dependency: a function's behavior depends on something not in its signature | Make the dependency a parameter |

**Constants are fine as globals** (`MAX_RETRIES = 3`), because they never change. Write them in `UPPER_CASE`.

### 10.5 How to recognize it

- `NameError: name 'x' is not defined`: you are looking for a name from the wrong room.
- `UnboundLocalError`: you assigned to a name you also read.
- A function "forgets" or "remembers" values it should not.
- A list of lambdas or callbacks all return the last value.
- You need "a function with some settings baked in" (use a closure or `functools.partial`).

### 10.6 How to think

When a name behaves strangely, **walk outward from the line** and ask, room by room, "is this name assigned here?" Remember that *any assignment* in a function makes that name local to the whole function.

For design: **inputs come in as parameters, outputs go out as return values.** If a function needs configuration that many functions share, pass it explicitly, or build a closure/object that holds it. This makes every function understandable by reading only its signature.

### 10.7 Tips, tricks, and memory hooks

- **"LEGB: Local, Enclosing, Global, Built-in."**
- **"Reading looks outward. Assigning makes a local."**
- **"Every assignment in a function makes the name local for the whole function."**
- **"Closures capture variables, not values."**
- **"`nonlocal` for the function around me. `global` for the file. Avoid both when you can."**
- **A function factory is a closure that takes settings and returns a configured function.**
- **`functools.partial(func, arg)`** creates a pre-filled version of a function without writing a closure:

```python
from functools import partial

def power(base, exponent):
    return base ** exponent

square = partial(power, exponent=2)
assert square(7) == 49
```

### 10.8 Traps and debugging

- **Assigning to a global inside a function** without `global` creates a new local and leaves the global alone.
- **`UnboundLocalError`** from `x += 1` on an outer variable.
- **The loop-variable closure trap.**
- **Relying on globals for state** (hard to test, easy to corrupt).
- **Using the same name for different things** at different levels.
- **Debug:** print `locals()` or `globals().keys()` to see what each room holds.

### 10.9 Logic-building drills

**Drill 1: Predict** the two "Try it first" snippets. Answers below.

**Drill 2: Trace.**

```python
# fragment
def outer():
    x = 1
    def inner():
        return x + 1
    x = 10
    return inner()

print(outer())
```

**Drill 3: Write.**

1. `make_adder(n)` returning a function that adds `n`.
2. `make_counter(start=0, step=1)` with `nonlocal`.
3. `make_logger(prefix)` that returns a function which appends `f"{prefix}: {message}"` to a list that you can read.
4. Three functions in a list that return `0`, `1`, `2` (fix the loop trap).

*Answers.* (1) First snippet prints `outside`, `inside`, `outside`. The second raises `UnboundLocalError`: `count += 1` makes `count` local, but it has no value yet. (2) It prints `11`: closures look up `x` when `inner()` is called, and by then `x` is `10`. (3)

```python
def make_adder(n):
    return lambda x: x + n

def make_counter(start=0, step=1):
    value = start - step
    def next_value():
        nonlocal value
        value += step
        return value
    return next_value

def make_logger(prefix):
    lines = []
    def log(message):
        lines.append(f"{prefix}: {message}")
        return lines
    return log

add5 = make_adder(5)
assert add5(10) == 15

c = make_counter(10, 5)
assert (c(), c(), c()) == (10, 15, 20)

log = make_logger("app")
log("start")
assert log("stop") == ["app: start", "app: stop"]

funcs = [(lambda i=i: i) for i in range(3)]
assert [f() for f in funcs] == [0, 1, 2]
```

### 10.10 Exercises

1. Explain why `def f(): print(y); y = 2` fails when `y` is also defined globally.
2. Write `make_rate_limiter(max_calls)` that returns a function `allow()`, which returns `True` the first `max_calls` times and `False` afterward.
3. Write `memoize(func)` that returns a version of `func` that caches results in a dictionary (preview of decorators).
4. Rewrite a function that uses a global counter so that it uses a closure.
5. When would you choose `partial` over a closure? Over a class?

*Answers.* (1) Assigning `y` makes it local for the whole function, so `print(y)` runs before it has a value. (2) Keep `calls = 0`; `allow()` does `nonlocal calls; if calls < max_calls: calls += 1; return True; return False`. (3) `cache = {}; def wrapper(*args): if args not in cache: cache[args] = func(*args); return cache[args]; return wrapper`. (5) `partial` for pre-filling arguments of an existing function. A closure when you also need private changing state. A class when the state and behavior grow, or when you need several related functions.

### 10.11 Interview questions

**Q: Explain Python's scoping rules (LEGB).**
Names are looked up in the Local scope, then Enclosing function scopes, then Global (module) scope, then Built-ins.

**Q: What is a closure?**
A function that keeps references to variables from the scope in which it was defined, even after that scope has finished.

**Q: What is the difference between `global` and `nonlocal`?**
`global` refers to a module-level name. `nonlocal` refers to a name in the nearest enclosing function scope (not global).

**Q: Why does `[lambda: i for i in range(3)]` give three functions that all return 2?**
The lambdas close over the variable `i`, not its value at the time of creation. By the time they are called, `i` is `2`. Bind the value with a default argument: `lambda i=i: i`.

**Q: Why is it a good idea to avoid global state?**
It creates hidden dependencies and makes code harder to test and reason about.

### 10.12 AI engineering corner

- **Configured clients as closures.** `make_model_caller(api_key, model, temperature)` returns a function `ask(prompt)`. Your application passes `ask` around without knowing the details.
- **Callbacks for streaming.** You pass a function to be called with each chunk of a streamed reply. If it needs to remember state (the text so far), a closure holds it.
- **Decorators** (Book P2) such as retry, cache, and timing wrappers are closures. You are about to see why they work.
- **Avoid module-level mutable state in services.** A global "current conversation" shared across requests is a classic concurrency and privacy bug.

### 10.13 Recap

- Python looks up names **L → E → G → B**.
- **Reading looks outward. Assigning creates a local**, unless `global`/`nonlocal` says otherwise.
- `UnboundLocalError` means you assigned to a name you also tried to read first.
- A **closure** remembers the variables around where it was defined. Closures capture *variables*, not values.
- Prefer parameters and return values over globals. Constants may be global.
- `partial` and closures create configured functions.

---

## Chapter 11: Recursion basics

### 11.1 Why this matters

Recursion is a function solving a problem by calling itself on a **smaller piece of the same problem**. It is the natural way to handle nested data (folders inside folders, JSON inside JSON, trees), and it is the core of many algorithms. Many people find it confusing at first. It becomes easy once you learn one trick: **trust the smaller answer.**

### 11.2 Try it first

What does this print? Write the output order down.

```python
# fragment
def countdown(n):
    if n == 0:
        print("liftoff")
        return
    print(n)
    countdown(n - 1)
    print("back", n)

countdown(3)
```

### 11.3 The idea in plain words

> **Picture: Russian nesting dolls.** To find out how many dolls there are, you open the biggest one. If it is empty, the answer is 0. Otherwise the answer is 1 plus the number of dolls inside. You don't need to know how many are inside, you only need to ask the same question of the smaller doll. And when you reach the tiny solid doll, you stop.

Every recursive function needs exactly two things:

1. **A base case:** the smallest version of the problem, answered directly, with no recursion. This is what stops the process.
2. **A recursive case:** a way to express the problem in terms of a **smaller** version of itself, and a way to combine that result.

```text
solve(problem):
    if the problem is tiny:        <- BASE CASE
        return the direct answer
    smaller = make the problem smaller
    answer_for_smaller = solve(smaller)       <- trust this!
    return combine(answer_for_smaller, the part I handled)
```

### 11.4 Step by step

#### Your first recursive function

```python
def factorial(n):
    if n == 0:                       # base case: 0! is 1
        return 1
    return n * factorial(n - 1)      # recursive case: n! = n * (n-1)!

assert factorial(0) == 1
assert factorial(5) == 120
```

**How it runs: the call stack.** Each call waits for the call inside it. The calls pile up (like plates), then finish from the top down:

```text
factorial(4)
  = 4 * factorial(3)
          = 3 * factorial(2)
                  = 2 * factorial(1)
                          = 1 * factorial(0)
                                  = 1          <- base case reached
                          = 1 * 1  = 1
                  = 2 * 1  = 2
          = 3 * 2  = 6
  = 4 * 6  = 24
```

#### Why the "Try it first" prints in that order

Work done **before** the recursive call happens on the way **down**. Work done **after** it happens on the way **back up**:

```python
def countdown(n, out):
    if n == 0:
        out.append("liftoff")
        return
    out.append(n)                  # before: going down
    countdown(n - 1, out)
    out.append(f"back {n}")        # after: coming back up

log = []
countdown(3, log)
assert log == [3, 2, 1, "liftoff", "back 1", "back 2", "back 3"]
```

#### The three-question method

For any recursive problem, answer these:

1. **What is the smallest case**, and what is its answer? *(base case)*
2. **How do I make the problem smaller?** *(the step)*
3. **If I magically had the answer to the smaller problem, how would I build the answer to the full problem?** *(combine)*

**Example: sum of a list.**

1. Smallest: an empty list sums to `0`.
2. Smaller: everything except the first item.
3. Combine: first item + sum of the rest.

```python
def total(nums):
    if not nums:
        return 0
    return nums[0] + total(nums[1:])

assert total([1, 2, 3, 4]) == 10
assert total([]) == 0
```

**Example: reverse a string.** Smallest: `""` or one character reverses to itself. Smaller: drop the first character. Combine: reversed rest + first character.

```python
def reverse(s):
    if len(s) <= 1:
        return s
    return reverse(s[1:]) + s[0]

assert reverse("abc") == "cba"
assert reverse("") == ""
```

**Example: power by repeated squaring.** `x^n = (x^(n/2))²`. Each step halves the exponent, so it needs only about `log n` calls instead of `n`.

```python
def power(base, exp):
    if exp == 0:
        return 1
    half = power(base, exp // 2)
    if exp % 2 == 0:
        return half * half
    return half * half * base

assert power(2, 10) == 1024
assert power(3, 5) == 243
assert power(5, 0) == 1
```

**Example: palindrome check.** Smallest: 0 or 1 character, so yes. Step: compare the ends, then check the inside.

```python
def is_pal(s):
    if len(s) <= 1:
        return True
    return s[0] == s[-1] and is_pal(s[1:-1])

assert is_pal("racecar") is True
assert is_pal("abca") is False
```

**Example: nested data.** Recursion is the natural tool for lists inside lists, or JSON inside JSON:

```python
def flatten(x):
    if not isinstance(x, list):
        return [x]                       # base case: a single item
    out = []
    for item in x:
        out.extend(flatten(item))        # trust the recursive call for each piece
    return out

assert flatten([1, [2, [3, 4]], 5]) == [1, 2, 3, 4, 5]
assert flatten([]) == []


def sum_nested(data):
    if isinstance(data, (int, float)):
        return data
    if isinstance(data, list):
        return sum(sum_nested(x) for x in data)
    if isinstance(data, dict):
        return sum(sum_nested(v) for v in data.values())
    return 0

assert sum_nested({"a": 1, "b": [2, 3, {"c": 4}], "d": "x"}) == 10
```

#### When recursion repeats work: Fibonacci

```python
def fib(n):
    return n if n < 2 else fib(n - 1) + fib(n - 2)

assert fib(10) == 55
```

This is correct but slow, because it recomputes the same values again and again:

```text
                 fib(5)
              /          \
         fib(4)          fib(3)
        /     \          /    \
    fib(3)  fib(2)    fib(2) fib(1)
    ...      ...
   (fib(3) is computed twice, fib(2) three times, ...)
```

```python
def fib_calls(n):
    calls = 0
    def fib(k):
        nonlocal calls
        calls += 1
        return k if k < 2 else fib(k - 1) + fib(k - 2)
    fib(n)
    return calls

assert fib_calls(5) == 15
assert fib_calls(20) == 21891          # the number of calls explodes
```

**Fix: remember answers (memoization).**

```python
from functools import cache

@cache                       # stores each result after computing it once
def fib_fast(n):
    return n if n < 2 else fib_fast(n - 1) + fib_fast(n - 2)

assert fib_fast(30) == 832040
assert fib_fast(80) == 23416728348467685
```

`@cache` is a decorator (Book P2). For now, read it as "remember results". This is the core idea of dynamic programming in the DSA books.

#### Recursion limits

Each pending call uses memory. Python stops you at about 1,000 nested calls:

```python
import sys

assert sys.getrecursionlimit() >= 1000

def depth(n):
    return 0 if n == 0 else 1 + depth(n - 1)

assert depth(500) == 500
try:
    depth(10**6)
except RecursionError:
    pass
```

Python does **not** optimize tail calls. If recursion could go thousands of levels deep, convert it to a loop (with an explicit stack if needed).

#### Recursion versus loops

Anything recursive can be written with a loop and a stack, and many loops can be written recursively. Choose by clarity:

- **Loops** for straight-line repetition (sum, count, search).
- **Recursion** when the problem has a nested or branching structure: trees, nested data, "try each option, then recurse on the rest" (backtracking).

### 11.5 How to recognize it

Think recursively when the problem:

- Is defined in terms of **a smaller copy of itself** ("the factorial of n is n times the factorial of n-1").
- Has **nested** or **tree-like** data (folders, JSON, an organization chart).
- Asks for **all** combinations, arrangements, or paths (backtracking, DSA Book 5).
- Can be **split into independent halves** (divide and conquer, such as merge sort and binary search).
- Says "and so on" or "repeat for each of those".

### 11.6 How to think

1. **Write the base case first.** Always. It is the part that stops the process, and writing it first prevents infinite recursion.
2. **Make sure each call gets strictly smaller.** If the input does not shrink toward the base case, it never ends.
3. **Trust the recursive call.** Don't trace the whole stack in your head. Assume `solve(smaller)` returns the right answer, and only check that your combine step builds the right answer from it.
4. **Check the base case again.** What if the input is already at the base case or smaller (empty, negative)?
5. **Test with the smallest inputs first:** `n = 0`, `1`, `2`.
6. **If it is slow, draw the call tree** and look for repeated subproblems. Add memoization.
7. **Think about depth.** Could recursion go deeper than about 1,000? Convert to a loop.

**Induction habit** (why trusting works): *if the base case is right, and the step is right **assuming** the smaller case is right, then every case is right.* This is the same as proving the dominoes fall.

### 11.7 Tips, tricks, and memory hooks

- **"Base case first."**
- **"Smaller each time."**
- **"Trust the smaller answer."**
- **"Before = going down, after = coming back up."**
- **"If the same call repeats, remember it."** Use `@cache`.
- **Slicing (`nums[1:]`) copies,** so recursion on slices does extra work. Pass an index when the list is large: `total(nums, i)`.
- **Print with indentation** to see the call tree:

```python
def trace(n, depth=0):
    pad = "  " * depth
    if n <= 1:
        return n
    return trace(n - 1, depth + 1) + trace(n - 2, depth + 1)
```

(Add `print(pad + f"trace({n})")` as the first line to watch it.)

- **Add an accumulator parameter** when you need to carry something down the calls (`out` in `countdown`).

### 11.8 Traps and debugging

- **No base case, or a base case that is never reached** → `RecursionError`.
- **The argument does not shrink** (`f(n)` calls `f(n)`).
- **Wrong base case value** (`factorial(0)` returning 0 makes everything 0).
- **Forgetting to `return` the recursive call:** `countdown(n - 1)` instead of `return countdown(n - 1)` in a function that should return a value gives `None`.
- **Exponential slowdown** from overlapping subproblems.
- **Mutable arguments shared across calls** (the same list modified at every level). Copy, or undo your change after the call (the backtracking trick).
- **Deep recursion** over big inputs.

### 11.9 Logic-building drills

**Drill 1: Predict** the "Try it first" output. Answer: `3`, `2`, `1`, `liftoff`, `back 1`, `back 2`, `back 3`.

**Drill 2: Trace.** Write the stack for `total([2, 5, 1])` in the style of the factorial diagram.

**Drill 3: Find the bug.**

```python
# fragment
def count_down(n):
    print(n)
    count_down(n - 1)
```

```python
# fragment
def sum_to(n):
    if n == 1:
        return 1
    return n + sum_to(n - 1)

print(sum_to(0))
```

**Drill 4: Write** with the three-question method, giving the base case, step, and combine for each:

1. `count_digits(n)` for a non-negative integer.
2. `max_of(nums)` for a non-empty list.
3. `binary(n)` that returns the binary string of a non-negative integer.
4. `gcd(a, b)` recursively (Euclid).
5. `depth(data)`: the nesting depth of a list, `depth([1, [2, [3]]]) == 3`, `depth([]) == 1`.

```python
def count_digits(n):
    if n < 10:
        return 1
    return 1 + count_digits(n // 10)

def max_of(nums):
    if len(nums) == 1:
        return nums[0]
    rest = max_of(nums[1:])
    return nums[0] if nums[0] > rest else rest

def binary(n):
    if n < 2:
        return str(n)
    return binary(n // 2) + str(n % 2)

def gcd(a, b):
    if b == 0:
        return a
    return gcd(b, a % b)

def depth(data):
    if not isinstance(data, list):
        return 0
    deepest = 0
    for item in data:
        deepest = max(deepest, depth(item))
    return 1 + deepest

assert count_digits(0) == 1 and count_digits(12345) == 5
assert max_of([3, 9, 2]) == 9
assert binary(10) == "1010" and binary(0) == "0"
assert gcd(48, 18) == 6
assert depth([1, [2, [3]]]) == 3
assert depth([]) == 1
assert depth(5) == 0
```

*Answers.* (2) `total([2,5,1]) = 2 + total([5,1]) = 2 + (5 + total([1])) = 2 + (5 + (1 + total([]))) = 2 + (5 + (1 + 0)) = 8`. (3) First: no base case, so it prints forever until `RecursionError`. Add `if n < 0: return` (or whatever the stop condition should be). Second: `sum_to(0)` never hits the base case `n == 1`, because it goes `0, -1, -2, ...` and raises `RecursionError`. Use `if n <= 0: return 0`.

### 11.10 Exercises

1. Write `fib` with a loop and compare it to the recursive version. When is each better?
2. Write `count_occurrences(nums, target)` recursively.
3. Write `is_sorted(nums)` recursively, without creating slices (use an index).
4. Write `hanoi(n, source, target, spare)` that returns the list of moves for the Tower of Hanoi. How many moves for `n = 3`?
5. Write `permutations(items)` recursively for a short list (preview of backtracking).
6. Write `sum_digits(n)` recursively.
7. **Challenge:** write `list_files(tree)` for a nested dictionary like `{"src": {"a.py": None, "lib": {"b.py": None}}, "README": None}`, returning paths such as `"src/lib/b.py"`.

*Answers.* (4) Move `n-1` disks to the spare, move the biggest disk to the target, move `n-1` disks from the spare to the target. That is `2**n - 1` moves, so `7` for `n = 3`. (5) For each item, choose it first and recurse on the rest: `[[x] + p for i, x in enumerate(items) for p in permutations(items[:i] + items[i+1:])]`, with `[[]]` as the base case. (7) For each `name, sub` in the dictionary: if `sub` is `None`, yield `name`; otherwise recurse on `sub` and prefix each result with `name + "/"`.

### 11.11 Interview questions

**Q: What are the two essential parts of a recursive function?**
A base case that stops the recursion, and a recursive case that moves toward the base case by solving a smaller version of the problem.

**Q: What is the call stack?**
The memory structure that records active function calls. Each recursive call adds a frame, and frames are removed when calls return. Too many frames cause `RecursionError`.

**Q: What is Python's recursion limit and how do you deal with it?**
About 1000 by default. Convert deep recursion to iteration with an explicit stack, or raise the limit carefully with `sys.setrecursionlimit`. Python has no tail-call optimization.

**Q: Why is naive recursive Fibonacci slow? How do you fix it?**
It recomputes overlapping subproblems, so the number of calls grows exponentially. Memoize (`@cache`) to make it linear, or compute iteratively.

**Q: When would you prefer recursion over iteration?**
For naturally recursive structures (trees, nested data, divide and conquer, backtracking), where recursion mirrors the structure of the problem.

**Q: What is the time and space complexity of `factorial(n)` recursively?**
Time `O(n)`, space `O(n)` for the call stack.

### 11.12 AI engineering corner

- **Nested data everywhere.** JSON from APIs, tool-call arguments, and document structures are nested. Recursive functions walk them: find all `"text"` fields, redact every email in a nested structure, flatten a nested config.
- **Document splitting.** Recursive text splitters try to split on paragraphs, then sentences, then words, until each piece is small enough. This is recursion with a "too big, so go smaller" step.
- **Agent loops look recursive** ("think, act, observe, think again…"). Implement them as loops with a **step limit**, because Python has no tail-call optimization and an unbounded recursion burns memory and money.
- **Caching model calls** with `@cache` or a dictionary follows the same idea as memoization: do not pay twice for the same answer.

### 11.13 Recap

- Recursion = a function that solves a smaller version of the same problem. It needs a **base case** and a **step that shrinks**.
- Three questions: smallest case? how to shrink? how to combine?
- **Trust the smaller answer.** Work before the call happens going down. Work after the call happens coming back.
- Overlapping subproblems → memoize with `@cache`.
- Python's limit is about 1,000 frames, with no tail-call optimization.
- Use recursion for nested and branching structures.

---

# Part 3: Collections

A single value is rarely enough. Real data comes in groups: a list of prices, a record with named fields, a lookup table, a set of unique ids. Python's four built-in collections cover almost every need. Learning **which one to pick** is a skill that decides whether your code is simple or painful.

| Collection | One-line description | Typical use |
|---|---|---|
| `list` | an ordered, changeable sequence | a list of items you loop over, index, sort |
| `tuple` | an ordered, **fixed** sequence | a record, a pair, a dictionary key |
| `dict` | a changeable lookup table from keys to values | find a value by name or id, count, group |
| `set` | an unordered bag of **unique** items | "have I seen this?", remove duplicates, compare groups |

---

## Chapter 12: Lists and tuples

### 12.1 Why this matters

Lists are the workhorse of Python. Almost every program holds data in a list at some point: rows from a file, search results, messages in a chat, document chunks. Knowing what a list can do, what it costs, and where it surprises you makes everything else easier.

### 12.2 Try it first

Predict the output:

```python
# fragment
nums = [1, 2, 3, 4, 6]
for n in nums:
    if n % 2 == 0:
        nums.remove(n)
print(nums)

a = [3, 1, 2]
b = a.sort()
print(a, b)
```

Does the first loop really remove all even numbers? Write your prediction down, then read on.

### 12.3 The idea in plain words

> **Picture: a row of numbered lockers.** Each locker has a position number starting at `0`. You can open any locker instantly if you know its number, add a new locker at the end, or squeeze one into the middle (which forces everything after it to shuffle along). Each locker holds a *reference* to something, not the thing itself. That is why two lists can share the same inner objects (Chapter 4).

```text
index:    0      1      2      3
        ┌──────┬──────┬──────┬──────┐
 nums = │  10  │  20  │  30  │  40  │
        └──────┴──────┴──────┴──────┘
negative: -4     -3     -2     -1
```

### 12.4 Step by step

#### Creating and reading

```python
nums = [10, 20, 30, 40]
assert nums[0] == 10
assert nums[-1] == 40
assert nums[1:3] == [20, 30]          # slice: start in, stop out
assert len(nums) == 4
assert 30 in nums

empty = []
zeros = [0] * 5
assert zeros == [0, 0, 0, 0, 0]
assert list("abc") == ["a", "b", "c"]
assert list(range(3)) == [0, 1, 2]
```

A list can hold mixed types (`[1, "a", None]`), but in practice keep a list to **one kind of thing**. Code that loops over it then stays simple.

#### Changing a list

```python
nums = [10, 20, 30]
nums.append(40)               # add one item at the end
nums.extend([50, 60])         # add several at the end
nums.insert(1, 15)            # insert at a position (everything after shifts right)
assert nums == [10, 15, 20, 30, 40, 50, 60]

assert nums.pop() == 60       # remove and return the last item
assert nums.pop(0) == 10      # remove and return the item at position 0
nums.remove(15)               # remove the first item EQUAL to 15
del nums[0]                   # remove by position (no return value)
assert nums == [30, 40, 50]

nums[0] = 99                  # replace by position
assert nums == [99, 40, 50]
```

Reading a position that does not exist raises `IndexError`. `remove` of a missing value raises `ValueError`.

#### Searching

```python
nums = [5, 3, 8, 3]
assert nums.index(3) == 1         # position of the FIRST 3 (ValueError if absent)
assert nums.count(3) == 2
assert 8 in nums
assert min(nums) == 3 and max(nums) == 8 and sum(nums) == 19
```

`in`, `index`, `count`, and `remove` all **scan the list**, which costs time proportional to its length.

#### Slicing in depth

```python
a = [0, 1, 2, 3, 4, 5]
assert a[2:] == [2, 3, 4, 5]
assert a[:2] == [0, 1]
assert a[-2:] == [4, 5]
assert a[::2] == [0, 2, 4]
assert a[::-1] == [5, 4, 3, 2, 1, 0]
assert a[10:] == []                 # slices never raise IndexError

b = a[:]                            # a shallow copy of the whole list
b[0] = 99
assert a[0] == 0

a[1:3] = [9]                        # replace a slice (it can change the length)
assert a == [0, 9, 3, 4, 5]
del a[1:3]
assert a == [0, 4, 5]
```

#### Sorting and ordering

```python
a = [3, 1, 2]
result = a.sort()                    # sorts IN PLACE and returns None
assert result is None and a == [1, 2, 3]

b = [3, 1, 2]
assert sorted(b) == [1, 2, 3]        # returns a NEW list
assert b == [3, 1, 2]
assert sorted(b, reverse=True) == [3, 2, 1]

words = ["banana", "fig", "apple"]
assert sorted(words, key=len) == ["fig", "apple", "banana"]       # sort by a computed key
assert sorted(words, key=str.lower) == ["apple", "banana", "fig"]

people = [("ann", 30), ("bob", 25), ("cy", 30)]
people.sort(key=lambda p: (-p[1], p[0]))     # age descending, then name ascending
assert people == [("ann", 30), ("cy", 30), ("bob", 25)]

a.reverse()                          # reverses in place
assert a == [3, 2, 1]
```

- **`key=` takes a function** that turns each item into the value to compare. A tuple key sorts by the first part, then breaks ties with the next.
- **Sorting is stable:** equal items keep their original order. So you can sort twice: first by the secondary key, then by the primary.
- Sorting a list that mixes incomparable types (`[1, "a"]`) raises `TypeError`.
- Python's sort takes `O(n log n)` time.

#### Combining and repeating

```python
assert [1, 2] + [3] == [1, 2, 3]       # a new list
assert [0] * 3 == [0, 0, 0]
assert [1, 2] < [1, 3]                 # lists compare item by item
assert [1, 2] == [1, 2]
```

#### Lists of lists (grids)

```python
grid = [[1, 2, 3],
        [4, 5, 6]]
assert grid[1][2] == 6                          # row 1, column 2
assert len(grid) == 2 and len(grid[0]) == 3     # rows, columns

for row in grid:
    for value in row:
        pass

transposed = [list(col) for col in zip(*grid)]
assert transposed == [[1, 4], [2, 5], [3, 6]]

flat = [v for row in grid for v in row]
assert flat == [1, 2, 3, 4, 5, 6]

blank = [[0] * 3 for _ in range(2)]              # NOT [[0] * 3] * 2 (Chapter 4)
blank[0][0] = 7
assert blank == [[7, 0, 0], [0, 0, 0]]
```

#### Lists as stacks and queues

A **stack** is "last in, first out" (like plates). A list does this well:

```python
stack = []
stack.append("a")
stack.append("b")
assert stack[-1] == "b"          # peek
assert stack.pop() == "b"
assert stack == ["a"]
```

A **queue** is "first in, first out" (like a line). A list is **slow** at the front (`pop(0)` shifts everything). Use `collections.deque`:

```python
from collections import deque

q = deque()
q.append("first")
q.append("second")
assert q.popleft() == "first"      # fast: O(1)
assert list(q) == ["second"]
```

#### Cost table

| Operation | Cost | Note |
|---|---|---|
| `a[i]`, `a[i] = x` | O(1) | jump straight to it |
| `len(a)` | O(1) | |
| `a.append(x)`, `a.pop()` | O(1) amortized | at the end |
| `a.insert(i, x)`, `a.pop(i)`, `del a[i]` | O(n) | later items shift |
| `a.pop(0)`, `a.insert(0, x)` | **O(n)** | use `deque` for queues |
| `x in a`, `a.index(x)`, `a.count(x)`, `a.remove(x)` | **O(n)** | scans the list |
| `a[i:j]`, `a.copy()`, `a + b` | O(length) | creates a new list |
| `a.sort()`, `sorted(a)` | O(n log n) | |
| `min(a)`, `max(a)`, `sum(a)` | O(n) | |

(*Amortized* means "averaged over many operations": an `append` is occasionally slower when the list grows, but on average it is fast.)

#### Useful list recipes

```python
# remove duplicates, keep order
assert list(dict.fromkeys([3, 1, 3, 2, 1])) == [3, 1, 2]

# rotate right by k
def rotate(a, k):
    if not a:
        return a[:]
    k %= len(a)
    return a[-k:] + a[:-k] if k else a[:]
assert rotate([1, 2, 3, 4, 5], 2) == [4, 5, 1, 2, 3]

# split into chunks
def chunks(a, size):
    return [a[i:i + size] for i in range(0, len(a), size)]
assert chunks([1, 2, 3, 4, 5], 2) == [[1, 2], [3, 4], [5]]

# position of the largest item
nums = [4, 9, 2, 9]
assert nums.index(max(nums)) == 1          # the first one
assert max(range(len(nums)), key=lambda i: nums[i]) == 1
```

#### Tuples

A **tuple** is like a list that cannot change. Use it for **a fixed group of related values** and for **dictionary keys**.

```python
point = (3, 4)
x, y = point                        # unpacking
assert (x, y) == (3, 4)
assert point[0] == 3
assert len(point) == 2
assert (1, 2) < (1, 3) < (2, 0)     # compared item by item
assert (5,) != 5 and type((5,)) is tuple     # one-item tuple needs the comma
assert type(()) is tuple             # empty tuple

try:
    point[0] = 9                    # tuples cannot change
except TypeError:
    pass

def min_max(nums):
    return min(nums), max(nums)     # returning several values really returns a tuple
lo, hi = min_max([4, 1, 9])
assert (lo, hi) == (1, 9)

visited = {(0, 0), (0, 1)}          # tuples as set members or dict keys
assert (0, 1) in visited
```

**Named tuples** give the fields names, so code reads clearly:

```python
from collections import namedtuple

Point = namedtuple("Point", ["x", "y"])
p = Point(3, 4)
assert p.x == 3 and p[1] == 4
assert p == (3, 4)
x, y = p
```

(Dataclasses, in Book P2, are the modern, more flexible alternative.)

**Tuple versus list:** use a tuple when the items are *one record of different things* (`("Ada", 30, "London")`) and a list when they are *many of the same kind* (`[price1, price2, price3]`).

### 12.5 How to recognize it

- "A collection of items I will loop over" → list.
- "Order matters" and "I need positions" → list.
- "Add and remove at the end" → list as a stack.
- "A pair or a fixed record that should never change" → tuple.
- "A group that must be a dictionary key or set member" → tuple.
- "First in, first out" → `deque`.
- "A table of rows and columns" → a list of lists.

### 12.6 How to think

1. **What will I do most often with this data?** Index it, loop over it, search it, or add to the end? The answer picks the structure.
2. **Am I searching with `in` inside a loop?** If so, the list is the wrong structure (use a set or dict).
3. **Am I removing from the front?** Use `deque`.
4. **Do I need a copy or the same list?** Decide before you assign (Chapter 4).
5. **Am I modifying the list while looping over it?** Don't. Build a new list.
6. **To change every item:** transform into a new list (comprehension). **To remove some:** filter into a new list.

**The safe way to remove items while looping:**

```python
nums = [1, 2, 3, 4, 6]
nums = [n for n in nums if n % 2 != 0]       # keep the odd ones: build a new list
assert nums == [1, 3]
```

### 12.7 Tips, tricks, and memory hooks

- **"`sort()` changes and returns `None`. `sorted()` returns a new list."**
- **"Slices copy. Slices never raise."**
- **"`append` adds one thing. `extend` adds many."** `a.append([1, 2])` adds *one list* as an item.
- **"`in` on a list is a scan."**
- **"End is cheap, front is expensive."**
- **"Don't edit a list you're looping over."**
- **Use `enumerate` instead of `range(len(a))`.**
- **`a[-1]`** is the last item, but an empty list raises `IndexError`. Guard with `if a:`.
- **Swap with `a[i], a[j] = a[j], a[i]`.**
- **`sum(flags)`** counts the `True` values.
- **Unpack with a star:** `first, *rest = items`.

### 12.8 Traps and debugging

| Trap | What happens | Fix |
|---|---|---|
| Removing while looping | skips items | build a new list |
| `a = a.sort()` | `a` becomes `None` | `a.sort()` or `a = sorted(a)` |
| `b = a` then change `b` | changes `a` | `b = a.copy()` |
| `[[0]*n]*m` | all rows are one list | comprehension |
| `a.append(b)` vs `a.extend(b)` | nested list vs flattened | choose deliberately |
| `a.pop(0)` in a big loop | `O(n²)` | `deque.popleft()` |
| `x in a` in a big loop | `O(n²)` | a set |
| `a[len(a)]` | `IndexError` | last is `a[len(a) - 1]` or `a[-1]` |
| `a.remove(x)` for missing `x` | `ValueError` | check `in` first |
| Sorting mixed types | `TypeError` | clean the data first |

### 12.9 Logic-building drills

**Drill 1: Predict** the "Try it first" snippet. *Answer:* the first prints `[1, 3, 6]`, not `[1, 3]`, because removing items shifts the list under the loop and `6` is skipped. The second prints `[1, 2, 3] None`.

**Drill 2: Trace** this and give the final list:

```python
# fragment
a = [1, 2, 3, 4, 5]
a[1:3] = [9, 9, 9]
a.append(a.pop(0))
del a[-2:]
```

*Answer:* after the slice assignment `[1, 9, 9, 9, 4, 5]`; `a.pop(0)` returns `1` and leaves `[9, 9, 9, 4, 5]`, and `append` puts `1` at the end: `[9, 9, 9, 4, 5, 1]`; `del a[-2:]` removes the last two: `[9, 9, 9, 4]`.

**Drill 3: Write.**

1. `second_smallest(nums)` without sorting the whole list.
2. `merge_sorted(a, b)` merging two sorted lists into a sorted list using two indices.
3. `rotate_left(a, k)`.
4. `transpose(grid)` without `zip`.
5. `running_max(nums)`: `[3, 1, 4, 1, 5]` → `[3, 3, 4, 4, 5]`.

```python
def second_smallest(nums):
    smallest = second = float("inf")
    for n in nums:
        if n < smallest:
            second, smallest = smallest, n
        elif smallest < n < second:
            second = n
    return None if second == float("inf") else second

def merge_sorted(a, b):
    i = j = 0
    out = []
    while i < len(a) and j < len(b):
        if a[i] <= b[j]:
            out.append(a[i]); i += 1
        else:
            out.append(b[j]); j += 1
    out.extend(a[i:])
    out.extend(b[j:])
    return out

def rotate_left(a, k):
    if not a:
        return []
    k %= len(a)
    return a[k:] + a[:k]

def transpose(grid):
    rows, cols = len(grid), len(grid[0])
    return [[grid[r][c] for r in range(rows)] for c in range(cols)]

def running_max(nums):
    out, best = [], None
    for n in nums:
        best = n if best is None or n > best else best
        out.append(best)
    return out

assert second_smallest([5, 2, 8, 2, 9]) == 5
assert second_smallest([1, 1]) is None
assert merge_sorted([1, 4, 9], [2, 3, 10, 11]) == [1, 2, 3, 4, 9, 10, 11]
assert rotate_left([1, 2, 3, 4], 1) == [2, 3, 4, 1]
assert transpose([[1, 2, 3], [4, 5, 6]]) == [[1, 4], [2, 5], [3, 6]]
assert running_max([3, 1, 4, 1, 5]) == [3, 3, 4, 4, 5]
```

### 12.10 Exercises

1. Write `remove_all(nums, value)` that returns a new list without any `value`.
2. Write `interleave(a, b)`: `[1, 2, 3]`, `["a", "b"]` → `[1, "a", 2, "b", 3]`.
3. Write `matrix_sum(grid)` and `diagonal_sum(grid)` for a square grid.
4. Sort a list of words by length, then alphabetically for ties.
5. Explain what is wrong with `grid = [[0] * 3] * 3`.
6. Write `is_rotation(a, b)`: is `b` a rotation of `a`? (Hint: lengths equal, and `b` appears in `a + a`. Do it with lists of characters or with strings.)

*Answers.* (1) `[n for n in nums if n != value]`. (2) Use `zip` for the common length, then append the leftovers from the longer one. (3) `sum(sum(row) for row in grid)` and `sum(grid[i][i] for i in range(len(grid)))`. (4) `sorted(words, key=lambda w: (len(w), w))`. (6) `len(a) == len(b) and b in a + a` for strings.

### 12.11 Interview questions

**Q: What is the difference between a list and a tuple?**
Lists are mutable, tuples are immutable. Tuples are hashable when their items are, so they can be dictionary keys or set members. Use tuples for fixed records and lists for collections that change.

**Q: What is the difference between `append` and `extend`?**
`append` adds one item (which could itself be a list). `extend` adds each item from an iterable.

**Q: What is the time complexity of common list operations?**
Index and `append`/`pop()` at the end: `O(1)`. `insert`, `pop(0)`, `in`, `remove`: `O(n)`. Sort: `O(n log n)`.

**Q: How would you implement a queue in Python?**
`collections.deque` with `append` and `popleft`, both `O(1)`. A list would make `pop(0)` `O(n)`.

**Q: How do you remove duplicates from a list while keeping the order?**
`list(dict.fromkeys(items))`, or loop with a `seen` set.

**Q: How do you copy a list? What is the catch?**
`a.copy()`, `list(a)`, or `a[:]`. These are shallow copies: nested objects are shared. Use `copy.deepcopy` for nested structures.

**Q: What does `sort()` return?**
`None`. It sorts in place.

### 12.12 AI engineering corner

- **Chat history is a list of messages:** `[{"role": "user", "content": "..."}, ...]`. Appending to it is how a conversation grows. Be careful with sharing and mutating it (Chapter 4).
- **Chunks of a document** are a list of strings. Retrieval returns a **list of top results**. Sorting by score uses `key=` with a tuple for tie-breaking.
- **Batches:** a list of 1,000 inputs split into chunks of 50 for API calls (the `chunks` recipe above).
- **Top-k:** `sorted(items, key=score, reverse=True)[:k]`. For huge lists, `heapq.nlargest` is better (DSA Book 4).
- **Memory:** a list of 1 million long strings is a lot of memory. Process in a stream when you can (Chapter 14, generators).

### 12.13 Recap

- A list is a row of numbered lockers: indexable, changeable, ordered.
- `append`/`pop()` at the end are cheap. Front operations and `in` are `O(n)`.
- `sort()` is in place and returns `None`. `sorted()` returns a new list. `key=` customizes.
- Slicing copies and never raises. Copies are shallow.
- Don't change a list while looping over it. Build a new one.
- Tuples are fixed records and valid dictionary keys. `deque` is the fast queue.

---

## Chapter 13: Dictionaries and sets

### 13.1 Why this matters

If lists are lockers you open by number, **dictionaries are lookup tables you open by name**: find a user by id, a price by product, a count by word. The fact that a dictionary answers "what is the value for this key?" almost instantly, no matter how large it is, makes many slow programs fast. Dictionaries and sets are the single most powerful tools for turning a slow solution into a fast one.

### 13.2 Try it first

You have a list of 100,000 user ids and you need to check, for each of 100,000 incoming ids, whether it is in the list.

```python
# fragment
valid_ids = [...]          # 100,000 ids
for incoming in incoming_ids:          # 100,000 ids
    if incoming in valid_ids:
        ...
```

Roughly how many comparisons might this do in the worst case? How could you change **one line** to make it fast? Think before reading on. (Answer in 13.4.)

### 13.3 The idea in plain words

> **Picture: a coat check.** You hand over your coat and get a numbered ticket. Later, you show the ticket and the attendant brings your coat immediately, without searching every coat in the room. A dictionary is the coat check: the **key** is the ticket, the **value** is the coat.

How does the attendant find it instantly? The ticket number points straight at a hook. Python does something similar: it turns a key into a number (a *hash*) and uses that number to jump to the right spot. That is why:

- Looking up, adding, and deleting a key all take about the same tiny time (`O(1)` on average), however large the dictionary is.
- **Keys must be hashable** (immutable): numbers, strings, tuples of those.
- The values can be anything, including lists and other dictionaries.

A **set** is a dictionary with only keys: an unordered bag of unique, hashable items.

### 13.4 Step by step

#### Dictionary basics

```python
user = {"name": "Ada", "age": 30}
assert user["name"] == "Ada"
user["city"] = "London"               # add
user["age"] = 31                      # change
assert user == {"name": "Ada", "age": 31, "city": "London"}
assert len(user) == 3
assert "age" in user                  # checks KEYS
assert "Ada" not in user              # not the values!

del user["city"]
assert user.pop("age") == 31          # remove and return
assert user.pop("missing", None) is None     # a default avoids KeyError
assert user == {"name": "Ada"}
```

Reading a missing key with `d["x"]` raises `KeyError`. `d.get("x")` returns `None` instead, and `d.get("x", default)` returns your default:

```python
d = {"a": 1}
assert d.get("a") == 1
assert d.get("z") is None
assert d.get("z", 0) == 0
try:
    d["z"]
except KeyError:
    pass
```

#### Looping over a dictionary

```python
d = {"x": 1, "y": 2, "z": 3}
assert list(d) == ["x", "y", "z"]                       # keys
assert list(d.keys()) == ["x", "y", "z"]
assert list(d.values()) == [1, 2, 3]
assert list(d.items()) == [("x", 1), ("y", 2), ("z", 3)]

total = 0
for key, value in d.items():                             # the usual way
    total += value
assert total == 6
```

Dictionaries remember **insertion order** (since Python 3.7).

**Do not add or remove keys while looping over the dictionary.** Loop over a copy of the keys:

```python
d = {"a": 1, "b": 2}
try:
    for k in d:
        d[k + "x"] = 0
except RuntimeError:
    pass                        # "dictionary changed size during iteration"

for k in list(d):               # safe: loop over a copy of the keys
    if d[k] == 0:
        del d[k]
```

#### Merging and updating

```python
a = {"x": 1, "y": 2}
b = {"y": 20, "z": 30}
assert {**a, **b} == {"x": 1, "y": 20, "z": 30}      # later wins
assert a | b == {"x": 1, "y": 20, "z": 30}           # Python 3.9+
a.update(b)
assert a == {"x": 1, "y": 20, "z": 30}
```

#### Counting, the pattern you will use constantly

```python
def count_chars(text):
    counts = {}
    for ch in text:
        counts[ch] = counts.get(ch, 0) + 1
    return counts

assert count_chars("banana") == {"b": 1, "a": 3, "n": 2}
```

`collections.Counter` does exactly this:

```python
from collections import Counter, defaultdict

c = Counter("banana")
assert c["a"] == 3
assert c["z"] == 0                      # missing keys count as 0
assert c.most_common(1) == [("a", 3)]
assert c.most_common(2) == [("a", 3), ("n", 2)]
c.update("aa")
assert c["a"] == 5
```

#### Grouping, the other pattern you will use constantly

```python
words = ["apple", "avocado", "banana", "blueberry", "cherry"]

groups = {}
for w in words:
    groups.setdefault(w[0], []).append(w)     # "if the key is missing, start with []"
assert groups == {"a": ["apple", "avocado"],
                  "b": ["banana", "blueberry"],
                  "c": ["cherry"]}

by_len = defaultdict(list)                    # missing keys create an empty list
for w in words:
    by_len[len(w)].append(w)
assert by_len[5] == ["apple"]
assert by_len[6] == ["banana", "cherry"]
```

`defaultdict(int)` starts missing keys at `0` (counting). `defaultdict(list)` starts them at `[]` (grouping). Reading a missing key in a `defaultdict` **creates** it.

#### Sorting and choosing from a dictionary

```python
scores = {"ann": 90, "bob": 72, "cy": 90}
ranked = sorted(scores.items(), key=lambda kv: (-kv[1], kv[0]))
assert ranked == [("ann", 90), ("cy", 90), ("bob", 72)]
assert max(scores, key=scores.get) == "ann"          # the key with the largest value
assert sum(scores.values()) == 252
```

#### Dictionary comprehensions and inverting

```python
squares = {n: n * n for n in range(4)}
assert squares == {0: 0, 1: 1, 2: 4, 3: 9}

inverted = {v: k for k, v in {"a": 1, "b": 2}.items()}
assert inverted == {1: "a", 2: "b"}

assert dict(zip(["a", "b"], [1, 2])) == {"a": 1, "b": 2}
```

#### Nested dictionaries and records

```python
users = {
    "ada": {"age": 30, "langs": ["python", "c"]},
    "bob": {"age": 25, "langs": []},
}
assert users["ada"]["langs"][0] == "python"
assert users.get("zed", {}).get("age") is None          # safe chain when parts may be missing

users["bob"]["langs"].append("go")
assert users["bob"]["langs"] == ["go"]
```

A dictionary is the natural way to represent **one record with named fields**. A list of such dictionaries is a table.

#### Sets

```python
s = {1, 2, 3}
s.add(3)                           # adding an existing item changes nothing
s.add(4)
assert s == {1, 2, 3, 4}
s.discard(10)                      # no error if missing
try:
    s.remove(10)                   # KeyError if missing
except KeyError:
    pass
assert 2 in s                      # fast membership test
assert len({1, 1, 2, 2}) == 2      # duplicates vanish

assert type({}) is dict            # {} is an empty DICT
assert type(set()) is set          # an empty set is set()
```

**Set algebra** (comparing groups):

```python
a, b = {1, 2, 3}, {3, 4}
assert a | b == {1, 2, 3, 4}       # union: in either
assert a & b == {3}                # intersection: in both
assert a - b == {1, 2}             # difference: in a but not b
assert a ^ b == {1, 2, 4}          # symmetric difference: in exactly one
assert {1, 2} <= a                 # subset
assert a.isdisjoint({7, 8})        # nothing in common
```

A set has **no order and no index** (`s[0]` fails). If you need a set as a dictionary key or inside another set, use `frozenset`:

```python
fs = frozenset({1, 2})
d = {fs: "pair"}
assert d[frozenset({2, 1})] == "pair"
```

#### Answer to the "Try it first" question

`incoming in valid_ids` scans a list, so each check can do up to 100,000 comparisons. For 100,000 incoming ids that is up to **10 billion** comparisons. Change one line:

```python
# fragment
valid_ids = set(valid_ids)       # now each "in" check is O(1) on average
```

Total work drops from `n × m` to about `n + m`. **When you check membership repeatedly, use a set (or dictionary).**

#### Patterns with dictionaries and sets

**First repeated item** (the "seen" pattern):

```python
def first_repeat(items):
    seen = set()
    for item in items:
        if item in seen:
            return item
        seen.add(item)
    return None

assert first_repeat([2, 5, 1, 5, 2]) == 5
assert first_repeat([1, 2, 3]) is None
```

**Two numbers that add to a target** (remember what you've seen, with its position):

```python
def two_sum(nums, target):
    seen = {}                                  # value -> index
    for i, n in enumerate(nums):
        if target - n in seen:                 # have I seen the partner?
            return seen[target - n], i
        seen[n] = i
    return None

assert two_sum([2, 7, 11, 15], 9) == (0, 1)
assert two_sum([3, 3], 6) == (0, 1)
assert two_sum([1, 2], 10) is None
```

This turns the `O(n²)` pair loop from Chapter 8 into `O(n)`. It is the most famous speed-up in interviews: **trade memory for time by remembering what you have seen.**

**Group anagrams** (a canonical key):

```python
def group_anagrams(words):
    groups = defaultdict(list)
    for w in words:
        groups["".join(sorted(w))].append(w)       # same letters -> same key
    return list(groups.values())

assert group_anagrams(["eat", "tea", "tan", "ate", "nat", "bat"]) == \
    [["eat", "tea", "ate"], ["tan", "nat"], ["bat"]]
```

**An inverted index** (word → documents). This is how search engines begin:

```python
docs = {1: "red apple", 2: "green apple", 3: "red car"}
index = {}
for doc_id, text in docs.items():
    for word in text.split():
        index.setdefault(word, set()).add(doc_id)

assert index["apple"] == {1, 2}
assert index["red"] & index["apple"] == {1}        # documents containing both words
```

**Remove duplicates, compare lists:**

```python
assert sorted(set([3, 1, 3, 2])) == [1, 2, 3]
assert set([1, 2, 3]) & set([2, 3, 4]) == {2, 3}          # common items
assert set("listen") == set("silent")                      # same LETTERS (but not the same counts!)
```

#### Cost table

| Operation | `dict` | `set` |
|---|---|---|
| lookup / `in` | O(1) avg | O(1) avg |
| add / set | O(1) avg | O(1) avg |
| delete | O(1) avg | O(1) avg |
| loop over all | O(n) | O(n) |
| union / intersection | – | O(len(a) + len(b)) |

"Average" because very unlucky collisions can slow a lookup, but with Python's hashing this is rare.

### 13.5 How to recognize it

| The problem says… | Use |
|---|---|
| "find by id/name/key", "look up" | dict |
| "count how many of each", "frequency" | dict / `Counter` |
| "group by…", "organize by…" | dict of lists / `defaultdict(list)` |
| "have I seen this before?", "duplicates", "first repeated" | set |
| "unique", "distinct" | set |
| "common to both", "only in one", "missing from" | set operations |
| "pair that adds to…", "complement" | dict from value to index |
| "is it valid?" against a big list of valid things | set |
| a record with named fields | dict (or dataclass) |
| "map each X to Y" | dict |

### 13.6 How to think

**The core question: "What do I need to ask quickly?"**

- *"Is X present?"* → set.
- *"What is the value for X?"* → dict.
- *"How many X?"* → counting dict.
- *"Which items share a property?"* → grouping dict (the property is the key).

**The speed-up recipe** (use it on any slow loop):

1. Find the inner loop or the `in` check that scans a list.
2. Ask: *what am I really searching for?*
3. Build a dictionary or set **once, before the loop**, that answers that question in one step.
4. Replace the scan with a lookup.

**Choosing the key** is the creative step. The key is "what I will search by". For anagrams the key is the sorted letters. For two-sum the key is the value, and the dictionary stores the index. For a spreadsheet lookup the key is the id.

**Choosing the right structure, summary:**

| Need | List | Tuple | Dict | Set |
|---|---|---|---|---|
| Order and positions | yes | yes | insertion order only | no |
| Change it | yes | no | yes | yes |
| Duplicates allowed | yes | yes | keys unique | unique |
| Fast "is it in here?" | no (O(n)) | no | yes (keys) | yes |
| Can be a dict key / set member | no | yes | no | no (use `frozenset`) |

### 13.7 Tips, tricks, and memory hooks

- **"Repeated `in` on a list? Make it a set."**
- **"Count with `Counter`, group with `defaultdict(list)`."**
- **"Dictionary key is the ticket."** What would you search by?
- **"`get` for safe reading."**
- **"`{}` is a dictionary. `set()` is the empty set."**
- **"Loop `items()` for key and value."**
- **Sets lose order and duplicates, so don't use them when order or counts matter.**
- **`dict.fromkeys(items)`** gives order-preserving unique keys.
- **`d.setdefault(k, []).append(v)`** groups in one line.
- **`max(d, key=d.get)`** finds the key with the largest value.
- **`sorted(d.items(), key=lambda kv: kv[1], reverse=True)`** ranks a dictionary.
- **Use tuples as multi-part keys:** `grid_value[(row, col)]`.

### 13.8 Traps and debugging

- **`KeyError`:** use `get`, `in`, `setdefault`, or `defaultdict`.
- **Using `d[k]` for a missing key in a `defaultdict`** silently creates it, so `len(d)` grows.
- **Changing a dictionary's size while looping.**
- **Mutable keys:** `{[1, 2]: "x"}` → `TypeError: unhashable type: 'list'`.
- **Expecting a set to keep order or duplicates.**
- **`1`, `1.0`, and `True` are the same key** (they are equal and hash alike).
- **Checking values with `in d`:** it checks keys. Use `value in d.values()` (slow) or keep a second structure.
- **Shared mutable values:** `dict.fromkeys(keys, [])` makes every key share the **same** list. Use a comprehension: `{k: [] for k in keys}`.

```python
shared = dict.fromkeys(["a", "b"], [])
shared["a"].append(1)
assert shared == {"a": [1], "b": [1]}          # surprise: one list shared

separate = {k: [] for k in ["a", "b"]}
separate["a"].append(1)
assert separate == {"a": [1], "b": []}
```

### 13.9 Logic-building drills

**Drill 1: Predict.**

```python
# fragment
d = {"a": 1}
d["b"] = d.get("b", 0) + 5
d["a"] += 1
print(d)
print({1, 2, 2, 3} - {2})
print(len({"x": 1, "x": 2}))
```

*Answer:* `{'a': 2, 'b': 5}`, `{1, 3}`, `1` (the second `"x"` overwrites the first).

**Drill 2: Choose the structure.** For each, say list, tuple, dict, or set, and why:

1. The ids of users who have logged in today, checked for each new request.
2. The (x, y) positions of cells you have visited in a maze.
3. Product names with their prices.
4. The ordered steps of a recipe.
5. How many times each word appears.

*Answers.* (1) set (fast membership). (2) set of tuples. (3) dict (name → price). (4) list (order matters). (5) dict / `Counter`.

**Drill 3: Speed it up.** This is `O(n × m)`. Rewrite it in `O(n + m)`:

```python
# fragment
def common(a, b):
    result = []
    for x in a:
        if x in b and x not in result:
            result.append(x)
    return result
```

*Answer:*

```python
def common(a, b):
    b_set = set(b)
    seen = set()
    result = []
    for x in a:
        if x in b_set and x not in seen:
            seen.add(x)
            result.append(x)
    return result

assert common([1, 2, 2, 3, 4], [2, 4, 6]) == [2, 4]
```

**Drill 4: Write.**

1. `char_frequency(text)` ignoring spaces and case.
2. `most_common_word(text)` (lowercase, no punctuation); ties go to the word that appears first.
3. `has_duplicates(nums)` in `O(n)`.
4. `intersection(a, b)` of two lists keeping unique values.
5. `invert(d)` that handles duplicate values by grouping keys into lists.
6. `first_unique_char(text)` returning the index of the first character that appears once, else `-1`.

```python
def char_frequency(text):
    counts = {}
    for ch in text.lower():
        if ch != " ":
            counts[ch] = counts.get(ch, 0) + 1
    return counts

def most_common_word(text):
    words = ["".join(c for c in w if c.isalnum()).lower() for w in text.split()]
    words = [w for w in words if w]
    if not words:
        return None
    counts = Counter(words)
    best = max(counts.values())
    for w in words:                      # first in order of appearance
        if counts[w] == best:
            return w

def has_duplicates(nums):
    return len(set(nums)) != len(nums)

def intersection(a, b):
    b_set = set(b)                                    # build the lookup ONCE, before the loop
    return list(dict.fromkeys(x for x in a if x in b_set))

def invert(d):
    out = {}
    for k, v in d.items():
        out.setdefault(v, []).append(k)
    return out

def first_unique_char(text):
    counts = Counter(text)
    for i, ch in enumerate(text):
        if counts[ch] == 1:
            return i
    return -1

assert char_frequency("A b a") == {"a": 2, "b": 1}
assert most_common_word("the cat and The dog and the bird") == "the"
assert most_common_word("") is None
assert has_duplicates([1, 2, 1]) is True and has_duplicates([1, 2]) is False
assert intersection([1, 2, 2, 3], [2, 3, 4]) == [2, 3]
assert invert({"a": 1, "b": 2, "c": 1}) == {1: ["a", "c"], 2: ["b"]}
assert first_unique_char("leetcode") == 0
assert first_unique_char("loveleetcode") == 2
assert first_unique_char("aabb") == -1
```

### 13.10 Exercises

1. Write `word_count(text)` returning a dictionary of word frequencies. Then print the top three words.
2. Write `group_by_length(words)`.
3. Write `is_subset(a, b)`: every item of `a` is in `b`.
4. Write `anagram_groups(words)`.
5. Write `merge_dicts(a, b)` where values for shared keys are added.
6. Given a list of `(student, subject, score)` tuples, build a dictionary `{student: {subject: score}}`.
7. Write `longest_consecutive(nums)`: the length of the longest run of consecutive integers (`[100, 4, 200, 1, 3, 2]` → `4`). A set makes it `O(n)`. Hint: only start counting from numbers whose predecessor is *not* in the set.
8. Write `two_sum_count(nums, target)` counting pairs `(i < j)` that add up to `target`, in `O(n)` using a dictionary of counts.

*Answers.* (5) `result = dict(a); for k, v in b.items(): result[k] = result.get(k, 0) + v`. (6) `table.setdefault(student, {})[subject] = score`. (7)

```python
def longest_consecutive(nums):
    s = set(nums)
    best = 0
    for n in s:
        if n - 1 not in s:              # n starts a run
            length = 1
            while n + length in s:
                length += 1
            best = max(best, length)
    return best

assert longest_consecutive([100, 4, 200, 1, 3, 2]) == 4
assert longest_consecutive([]) == 0
```

(8)

```python
def two_sum_count(nums, target):
    seen = {}
    count = 0
    for n in nums:
        count += seen.get(target - n, 0)     # earlier items that pair with n
        seen[n] = seen.get(n, 0) + 1
    return count

assert two_sum_count([1, 2, 3, 4, 3], 6) == 2        # (2,4) and (3,3)
```

### 13.11 Interview questions

**Q: How does a dictionary work internally? Why is lookup `O(1)`?**
It is a hash table. Python computes the key's hash, uses it to choose a slot in an internal array, and handles collisions by probing. The table resizes as it fills, so operations are `O(1)` on average (worst case `O(n)`).

**Q: Why must dictionary keys be hashable?**
The hash decides where the entry lives. An object that could change would change its hash and become unfindable. Immutable objects have stable hashes.

**Q: Are dictionaries ordered?**
Yes, they preserve insertion order (guaranteed since Python 3.7).

**Q: What is the difference between a list and a set for membership tests?**
List `in` is `O(n)`. Set `in` is `O(1)` on average. A set also removes duplicates and has no order.

**Q: How do you count items in a list?**
`collections.Counter(items)`, or a dictionary with `counts[x] = counts.get(x, 0) + 1`.

**Q: What does `defaultdict` do?**
It creates a default value (via a factory like `list` or `int`) when you read a missing key, avoiding explicit `if key not in d` checks.

**Q: How do you solve Two Sum in `O(n)`?**
Keep a dictionary from value to index. For each number, check whether `target - number` is already in the dictionary. If it is, return the stored index and the current one. Otherwise store the current number.

**Q: What is the difference between `d.get(k)` and `d[k]`?**
`d[k]` raises `KeyError` if missing. `d.get(k)` returns `None` (or a default you give).

**Q: How do you merge two dictionaries?**
`{**a, **b}`, `a | b` (3.9+), or `a.update(b)` (in place). Later values win.

### 13.12 AI engineering corner

- **JSON is dictionaries and lists.** Every API response, every tool call, every model configuration is nested dictionaries. Reading them safely (`get`, defaults) is daily work.
- **Retrieval starts with an inverted index** like the one above (word → documents). Vector search generalizes it, but keyword search (BM25) works exactly this way.
- **Caching:** `cache[(model, prompt)] = reply` avoids paying for the same call twice. The key is a tuple.
- **Deduplicating documents or chunks:** a set of hashes.
- **Counting tokens, errors, or labels:** `Counter`. Evaluation reports are mostly counting.
- **Routing tables:** a dictionary from intent name to handler function.
- **Access control:** a set of allowed user ids, checked for each request in `O(1)`.
- **Never use a model's raw string as a dictionary key without normalizing it** (`strip().lower()`).

### 13.13 Recap

- A dictionary is a **coat check**: key → value, found in `O(1)` on average. Keys must be hashable.
- A set is a bag of unique hashable items with fast membership and set algebra (`| & - ^`).
- Patterns: **counting** (`Counter`, `get`), **grouping** (`defaultdict(list)`, `setdefault`), **seen** (set), **complement lookup** (dict of value → index), **inverted index** (word → set of ids).
- **Speed-up recipe:** replace a repeated scan with a lookup structure built once.
- `{}` is a dict, `set()` is an empty set. `d[k]` raises, `d.get(k)` doesn't.
- Don't change a dictionary's size while looping. Don't share one mutable value across keys.

---

## Chapter 14: Comprehensions, unpacking, and iteration tools

### 14.1 Why this matters

Chapters 8, 12, and 13 had you write many loops that build a list, filter it, or transform it. Python has a compact, readable form for exactly these loops: the **comprehension**. It also has a set of **iteration tools** (`zip`, `enumerate`, `any`, `all`, `sorted`, `itertools`) that replace whole loops with one clear line. Experienced Python programmers use these constantly, and interviewers expect them.

### 14.2 Try it first

Rewrite this loop as **one line** and predict the result. Then predict what the *second* line gives:

```python
# fragment
nums = [3, -1, 4, -5, 9]

result = []
for n in nums:
    if n > 0:
        result.append(n * n)

other = [n if n > 0 else 0 for n in nums]
```

### 14.3 The idea in plain words

> **Picture: an assembly line with a quality gate.** Raw items come in. A gate rejects some (the `if`). A machine reshapes the rest (the expression). A box collects the output (the brackets decide whether it is a list, dictionary, or set).

```text
[  n * n   for n in nums   if n > 0  ]
   ───┬───  ───────┬──────  ────┬────
   the machine   the belt      the gate
   (what to make) (where from)  (what to keep)
```

**Read it as English:** *"make `n * n` for each `n` in `nums` if `n` is positive."*

### 14.4 Step by step

#### List comprehensions

```python
nums = [3, -1, 4, -5, 9]

squares = [n * n for n in nums]
assert squares == [9, 1, 16, 25, 81]

positives = [n for n in nums if n > 0]                 # filter
assert positives == [3, 4, 9]

squares_of_positives = [n * n for n in nums if n > 0]  # filter, then transform
assert squares_of_positives == [9, 16, 81]

clipped = [n if n > 0 else 0 for n in nums]            # if/else goes BEFORE the "for"
assert clipped == [3, 0, 4, 0, 9]
```

**Where does the `if` go?**

- A **filter** (`if` with no `else`) goes **at the end**: `[x for x in items if cond]`.
- A **choice between two values** (`a if cond else b`) goes **at the front**: `[a if cond else b for x in items]`.

**Converting a loop to a comprehension (the recipe):**

1. The list you `append` to becomes the brackets.
2. The thing you `append` becomes the first part.
3. The `for` line stays.
4. An `if` around the `append` becomes the filter at the end.

```python
# loop version
result = []
for w in ["Ada", "bob", "Cy"]:
    if w[0].isupper():
        result.append(w.lower())

# comprehension version
result2 = [w.lower() for w in ["Ada", "bob", "Cy"] if w[0].isupper()]
assert result == result2 == ["ada", "cy"]
```

#### Nested loops in a comprehension

Read the `for` parts **left to right, in the same order as nested loops**:

```python
pairs = [(a, b) for a in [1, 2] for b in ["x", "y"]]
assert pairs == [(1, "x"), (1, "y"), (2, "x"), (2, "y")]

grid = [[1, 2, 3], [4, 5, 6]]
flat = [v for row in grid for v in row]                # outer loop first, then inner
assert flat == [1, 2, 3, 4, 5, 6]

doubled_grid = [[v * 2 for v in row] for row in grid]  # a comprehension inside a comprehension
assert doubled_grid == [[2, 4, 6], [8, 10, 12]]
```

#### Dictionary and set comprehensions

```python
words = ["apple", "fig", "banana"]
lengths = {w: len(w) for w in words}
assert lengths == {"apple": 5, "fig": 3, "banana": 6}

unique_first_letters = {w[0] for w in ["apple", "avocado", "banana"]}
assert unique_first_letters == {"a", "b"}

users = [{"id": 7, "name": "Ada"}, {"id": 9, "name": "Bob"}]
by_id = {u["id"]: u for u in users}                    # index a list of records by id
assert by_id[9]["name"] == "Bob"
```

#### Generator expressions (lazy comprehensions)

Parentheses instead of brackets give a **generator**: it produces items one at a time and never builds the whole list in memory.

```python
total = sum(n * n for n in range(1000))          # no list is created
assert total == 332833500

assert any(n > 3 for n in [1, 5])                # stops at the first True
assert all(n > 0 for n in [1, 2, 3])
assert any([]) is False and all([]) is True      # "any of nothing" is False; "all of nothing" is True
assert max((len(w) for w in ["a", "bbb", "cc"]), default=0) == 3
assert sum(1 for ch in "banana" if ch == "a") == 3          # a counting idiom
```

Use a generator expression when you only need to loop over the results once, especially with `sum`, `min`, `max`, `any`, `all`, `join`, or when the data is large.

#### The walrus operator `:=` (assign inside an expression)

```python
data = ["1", "x", "3"]

def to_int_or_none(s):
    return int(s) if s.isdigit() else None

# compute once, use twice (in the filter and in the result)
clean = [y for x in data if (y := to_int_or_none(x)) is not None]
assert clean == [1, 3]
```

Use it sparingly. It shines in comprehensions and `while` conditions.

#### When *not* to use a comprehension

- The logic needs **several statements** or **side effects** (printing, writing, changing something).
- It needs **more than two `for` parts** or conditions. Use a loop.
- You want to **stop early** (`break`).
- It makes the line hard to read. **Readability beats cleverness.**

A comprehension is for *building a collection*. Do not use it just to run a function on each item (`[print(x) for x in xs]` builds a pointless list).

#### Unpacking

Unpacking splits a collection into named pieces:

```python
x, y = (3, 4)
first, second, third = "abc"
assert (x, y) == (3, 4) and third == "c"

first, *rest = [1, 2, 3, 4]
assert first == 1 and rest == [2, 3, 4]

*head, last = [1, 2, 3]
assert head == [1, 2] and last == 3

first, *middle, last = [1, 2, 3, 4, 5]
assert middle == [2, 3, 4]

(a, b), c = (1, 2), 3                         # nested
assert (a, b, c) == (1, 2, 3)

_, second_item, _ = ("skip", "keep", "skip")  # underscore means "I don't need this"
assert second_item == "keep"

for key, value in {"a": 1}.items():           # unpacking in a for loop
    assert (key, value) == ("a", 1)

for i, (name, age) in enumerate([("Ada", 30), ("Bob", 25)]):
    assert name in ("Ada", "Bob")
```

**Spreading into calls and literals:**

```python
def volume(w, h, d):
    return w * h * d

dims = [2, 3, 4]
assert volume(*dims) == 24                       # spread a list into arguments

options = {"w": 2, "h": 3, "d": 4}
assert volume(**options) == 24                   # spread a dict into keyword arguments

assert [*[1, 2], 3, *[4]] == [1, 2, 3, 4]
assert {**{"a": 1}, "b": 2} == {"a": 1, "b": 2}
```

Unpacking with the wrong number of items raises `ValueError` (`not enough values to unpack`).

#### Iteration tools (replace loops with one clear line)

```python
names = ["Ada", "Bob", "Cy"]
ages = [30, 25, 41]

# enumerate: index + item
assert list(enumerate(names, start=1)) == [(1, "Ada"), (2, "Bob"), (3, "Cy")]

# zip: walk several sequences together (stops at the shortest)
assert list(zip(names, ages)) == [("Ada", 30), ("Bob", 25), ("Cy", 41)]
assert dict(zip(names, ages)) == {"Ada": 30, "Bob": 25, "Cy": 41}
try:
    list(zip([1, 2], [1], strict=True))          # strict=True raises if lengths differ
except ValueError:
    pass

# unzip with zip(*...)
pairs = [(1, "a"), (2, "b")]
numbers, letters = zip(*pairs)
assert numbers == (1, 2) and letters == ("a", "b")

# reversed, sorted
assert list(reversed([1, 2, 3])) == [3, 2, 1]
assert sorted("cab") == ["a", "b", "c"]

# min / max / sum with a key or default
assert max(names, key=len) == "Ada"              # first one with the longest length
assert min(ages) == 25 and sum(ages) == 96
assert max([], default=None) is None             # avoids ValueError on empty input

# map and filter (comprehensions are usually clearer)
assert list(map(len, names)) == [3, 3, 2]
assert list(filter(str.isalpha, ["a", "1", "b"])) == ["a", "b"]
```

#### `itertools`: building blocks for loops

```python
from itertools import chain, islice, accumulate, product, combinations, permutations, groupby, zip_longest

assert list(chain([1, 2], [3], [4, 5])) == [1, 2, 3, 4, 5]           # join iterables
assert list(islice(range(100), 3)) == [0, 1, 2]                      # take the first n (also works on generators)
assert list(accumulate([1, 2, 3, 4])) == [1, 3, 6, 10]               # running totals
assert list(combinations("abc", 2)) == [("a", "b"), ("a", "c"), ("b", "c")]       # unordered pairs
assert len(list(permutations([1, 2, 3]))) == 6                                    # all orderings
assert list(product([0, 1], repeat=2)) == [(0, 0), (0, 1), (1, 0), (1, 1)]        # every combination
assert list(zip_longest([1, 2, 3], [9], fillvalue=0)) == [(1, 9), (2, 0), (3, 0)]

words = sorted(["apple", "avocado", "banana", "blueberry", "cherry"])
grouped = {k: list(g) for k, g in groupby(words, key=lambda w: w[0])}
assert grouped == {"a": ["apple", "avocado"], "b": ["banana", "blueberry"], "c": ["cherry"]}
```

**`groupby` only groups *adjacent* items**, so sort by the same key first (as above). Otherwise you get repeated groups.

`combinations` and `permutations` are the **brute force** tools when a problem asks "try every pair/arrangement" on a small input.

#### Iterables, iterators, and generators

An **iterable** is anything you can loop over (list, string, dict, file, range). An **iterator** is the object that remembers *where you are* in the loop. `for` asks the iterable for an iterator and repeatedly calls `next` on it.

```python
it = iter([10, 20])
assert next(it) == 10
assert next(it) == 20
try:
    next(it)
except StopIteration:                  # the iterator is used up
    pass
```

**A generator is a lazy iterator.** It is *used up after one pass*:

```python
gen = (n * n for n in range(3))
assert list(gen) == [0, 1, 4]
assert list(gen) == []                 # a second pass finds nothing: it is exhausted!
```

A **generator function** uses `yield` to produce a value, pause, and resume later:

```python
def gen_countdown(n):
    while n > 0:
        yield n                        # hand back n, then pause here
        n -= 1

assert list(gen_countdown(3)) == [3, 2, 1]

def read_in_pairs(items):
    for i in range(0, len(items) - 1, 2):
        yield items[i], items[i + 1]

assert list(read_in_pairs([1, 2, 3, 4, 5])) == [(1, 2), (3, 4)]
```

Generators let you process **huge or endless data without holding it all in memory**: read a 10 GB file line by line, stream tokens from a model, page through API results. Chain them into pipelines:

```python
def numbers():
    for n in range(1, 11):
        yield n

def evens(source):
    return (n for n in source if n % 2 == 0)

def squared(source):
    return (n * n for n in source)

assert list(squared(evens(numbers()))) == [4, 16, 36, 64, 100]
```

Each stage handles one item at a time. (Book P2 goes deeper into iterators and generators.)

### 14.5 How to recognize it

| Problem phrasing | Tool |
|---|---|
| "a new list where each item is…" | list comprehension |
| "only the items that…" | comprehension with a filter |
| "a dictionary from X to Y" | dict comprehension |
| "unique values of…" | set comprehension |
| "is there any…", "are all…" | `any(...)`, `all(...)` |
| "the sum/count/max of… (no list needed)" | generator expression |
| "pair up two lists", "walk in parallel" | `zip` |
| "with position numbers" | `enumerate` |
| "every pair / arrangement / combination" | `itertools.combinations/permutations/product` |
| "group equal neighbors" | `groupby` (after sorting) |
| "process a huge file or stream" | generator |
| "split a record into parts" | unpacking |

### 14.6 How to think

1. **Write the loop first** when you are not sure. Then convert it using the recipe. You are never wrong to write the loop.
2. **Say it in English:** "for each X in Y, if Z, make W." If that sentence is short, a comprehension fits.
3. **Pick the output type:** `[]` list, `{k: v}` dictionary, `{x}` set, `()` generator.
4. **Ask whether you need the whole list at once.** If you will only loop once or feed it to `sum`/`max`/`any`, a generator saves memory.
5. **Replace index juggling with `zip` and `enumerate`.**
6. **Stop at readability.** Two levels of `for` is the most that stays clear. After that, name the intermediate steps.

### 14.7 Tips, tricks, and memory hooks

- **"Make X for each X in Y if Z."**
- **"Filter at the end, choose at the front."**
- **"Brackets list, braces dict/set, parentheses generator."**
- **"`for` parts read in the same order as nested loops."**
- **"A generator can be read once."**
- **"Sort before `groupby`."**
- **"`sum(flag for ...)` counts."**
- **Use `any`/`all` over a generator to stop early** instead of building a full list of booleans.
- **`dict(zip(keys, values))`** builds a dictionary from two lists.
- **`zip(*matrix)`** transposes a matrix.
- **`next(iter(x), default)`** gets the first item or a default.

```python
assert next((n for n in [1, 4, 9] if n > 3), None) == 4       # the first match, or None
assert next((n for n in [1, 2] if n > 3), None) is None
```

That last idiom is the compact form of the "search for the first match" pattern from Chapter 8.

### 14.8 Traps and debugging

- **Overlong comprehensions** nobody can read. Split them or use a loop.
- **Using a comprehension for side effects.**
- **Reusing an exhausted generator.** It silently gives nothing.
- **`if/else` in the wrong place:** `[x for x in xs if c else y]` is a `SyntaxError`. Put the choice at the front.
- **`zip` silently drops extra items.** Use `strict=True` when the lengths must match.
- **`groupby` without sorting.**
- **Unpacking the wrong number of values:** `ValueError: too many values to unpack`.
- **Late binding in lambdas inside comprehensions** (Chapter 10).
- **Memory:** a list comprehension over a million items builds all of them. Use a generator when you only iterate.
- **Debugging:** convert the generator to a list temporarily (`list(gen)`) to look at it, then remember it is now used up.

### 14.9 Logic-building drills

**Drill 1: Predict** the "Try it first" snippet. *Answer:* `result` is `[9, 16, 81]` (`result = [n * n for n in nums if n > 0]`) and `other` is `[3, 0, 4, 0, 9]`.

**Drill 2: Convert** each loop to a comprehension:

```python
# fragment
out = []
for w in words:
    out.append(len(w))
```

```python
# fragment
out = {}
for name, age in people:
    if age >= 18:
        out[name] = age
```

```python
# fragment
out = []
for row in grid:
    for v in row:
        if v % 2 == 0:
            out.append(v)
```

*Answers.* `[len(w) for w in words]`; `{name: age for name, age in people if age >= 18}`; `[v for row in grid for v in row if v % 2 == 0]`.

**Drill 3: Spot the problem.**

```python
# fragment
squares = (n * n for n in range(5))
print(sum(squares))
print(sum(squares))
```

*Answer:* the first prints `30`, the second prints `0`, because the generator is used up after the first pass.

**Drill 4: Write them in one line each.**

1. All the uppercase words in a list.
2. A dictionary from each word to its length, only for words longer than 3.
3. The sum of the digits of a number given as a string, `"4821"`.
4. The first word in a list that starts with `"b"`, or `None`.
5. The transpose of a matrix.
6. Every pair of distinct items from a list, as tuples.
7. Whether all the numbers in a list are positive.

```python
words = ["Ada", "BOB", "carol", "DAN"]
assert [w for w in words if w.isupper()] == ["BOB", "DAN"]
assert {w: len(w) for w in words if len(w) > 3} == {"carol": 5}
assert sum(int(d) for d in "4821") == 15
assert next((w for w in ["apple", "banana", "blue"] if w.startswith("b")), None) == "banana"
matrix = [[1, 2, 3], [4, 5, 6]]
assert [list(r) for r in zip(*matrix)] == [[1, 4], [2, 5], [3, 6]]
from itertools import combinations
assert list(combinations([1, 2, 3], 2)) == [(1, 2), (1, 3), (2, 3)]
assert all(n > 0 for n in [3, 1, 4])
```

### 14.10 Exercises

1. Build `{n: n % 2 == 0 for n in range(5)}` and say what it holds.
2. From `["a=1", "b=2", "c=3"]` build `{"a": 1, "b": 2, "c": 3}` in one line.
3. Flatten `[[1, 2], [3], [], [4, 5]]` two ways: a comprehension and `itertools.chain.from_iterable`.
4. Given two lists `names` and `scores`, build a list of names whose score is above the average.
5. Write a generator `fibonacci()` that yields forever, and take the first 10 values with `islice`.
6. Write `chunked(items, n)` as a generator that yields lists of size `n`.
7. Write `read_lines(path)` as a generator that yields stripped, non-empty lines of a file (preview of Chapter 15).
8. Explain why `max(len(w) for w in words)` raises `ValueError` for an empty list, and how to fix it.

*Answers.* (2) `{k: int(v) for k, v in (item.split("=") for item in items)}`. (3) `[v for sub in data for v in sub]` and `list(chain.from_iterable(data))`. (4) `avg = sum(scores) / len(scores); [n for n, s in zip(names, scores) if s > avg]`. (5)

```python
from itertools import islice

def fibonacci():
    a, b = 0, 1
    while True:
        yield a
        a, b = b, a + b

assert list(islice(fibonacci(), 10)) == [0, 1, 1, 2, 3, 5, 8, 13, 21, 34]


def chunked(items, n):
    for i in range(0, len(items), n):
        yield items[i:i + n]

assert list(chunked([1, 2, 3, 4, 5], 2)) == [[1, 2], [3, 4], [5]]
```

(8) `max` of an empty sequence has no answer. Use `max(..., default=0)`.

### 14.11 Interview questions

**Q: What is a list comprehension and why use it?**
A concise syntax for building a list from an iterable with an optional filter. It is usually shorter and faster than the equivalent loop with `append`, and states the intent clearly.

**Q: What is the difference between a list comprehension and a generator expression?**
A list comprehension builds the whole list in memory. A generator expression produces items lazily, one at a time, and can be consumed only once.

**Q: What does `zip` do when the lists have different lengths?**
It stops at the shortest (unless you pass `strict=True`, which raises an error, or use `zip_longest`).

**Q: Explain `yield`.**
It turns a function into a generator function. Each `yield` hands back a value and pauses the function, keeping its local state until the next value is requested.

**Q: What is the difference between an iterable and an iterator?**
An iterable can produce an iterator (via `iter()`). An iterator produces items one at a time (`next()`) and remembers its position.

**Q: How do you transpose a matrix in Python?**
`[list(r) for r in zip(*matrix)]`.

**Q: How would you process a file that is larger than memory?**
Iterate over it line by line (files are lazy iterators), or use a generator pipeline, so only one item is in memory at a time.

### 14.12 AI engineering corner

- **Streaming replies are generators.** `for chunk in stream:` receives pieces of the answer as they arrive. Write consumers that handle one chunk at a time.
- **Pipelines over documents.** `read → clean → split → embed` as chained generators keeps memory low for large corpora.
- **Batching:** the `chunked` generator is how you send 10,000 texts to an embedding API in groups of 100.
- **Dictionary comprehensions** reshape API data: `{item["id"]: item for item in results}`.
- **`any`/`all`** express safety checks cleanly: `any(term in reply for term in BANNED_TERMS)`.
- **`zip`** pairs predictions with expected answers in evaluation code: `for pred, truth in zip(predictions, answers, strict=True)`.

### 14.13 Recap

- Comprehension = **make X for each X in Y if Z.** Brackets list, braces dict/set, parentheses generator.
- Filter goes at the end. A two-way choice goes at the front.
- Use generators for single-pass, large, or endless data. They can be used only once.
- Unpacking: `a, b = ...`, `first, *rest = ...`, `*args`, `**kwargs`.
- Tools: `enumerate`, `zip`, `any`, `all`, `sorted`, `min`/`max` with `key`, `itertools`.
- Stop when the line stops being easy to read.

---

# Part 4: The outside world

So far your programs have lived entirely in memory. Real programs read files, parse formats like JSON and CSV, handle things that go wrong, and use code written by other people. This part is where your code starts touching the world.

---

## Chapter 15: Files and paths

### 15.1 Why this matters

Data lives in files: logs, configuration, documents, datasets, saved results. An AI engineer reads documents to index, writes outputs to disk, loads prompts from files, and saves experiment results. Doing this *safely* (closing files, handling missing ones, using the right encoding) is part of writing programs that work outside your own laptop.

### 15.2 Try it first

What can go wrong with this code? List at least three problems.

```python
# fragment
f = open("C:\\data\\notes.txt")
text = f.read()
print(len(text))
```

(Think about: what if the file doesn't exist? What if it holds non-English text? What if an error happens before the last line? Is there a close? Does the path work on another computer?)

### 15.3 The idea in plain words

> **Picture: borrowing a book from a library.** You ask the librarian for a book by its location (the **path**), you open it, read or write, and then you **must return it**. If you forget to return it, nobody else can use it. If you ask for a book that is not on the shelf, you get an error.

Two ideas to hold:

1. **A path says where a file is.** Use `pathlib.Path` to build and inspect paths in a way that works on every operating system.
2. **Open files with `with`.** The `with` block returns the book for you automatically, even if an error happens in the middle.

### 15.4 Step by step

All examples below use a **temporary folder** so they leave nothing behind. In your own programs you would use real paths.

#### Paths with `pathlib`

```python
from pathlib import Path, PurePosixPath

p = PurePosixPath("data/reports/q1.final.csv")      # PurePosixPath keeps this example identical on every OS
assert p.name == "q1.final.csv"
assert p.stem == "q1.final"          # the name without the last suffix
assert p.suffix == ".csv"
assert p.parent == PurePosixPath("data/reports")
assert p.parts == ("data", "reports", "q1.final.csv")
assert p.with_suffix(".json").name == "q1.final.json"

base = PurePosixPath("data")
assert str(base / "reports" / "q1.csv") == "data/reports/q1.csv"     # build paths with "/"
```

In real code use `Path(...)`, which behaves the same way but also touches the actual file system:

```python
# fragment
Path.cwd()                 # the current working directory
Path.home()                # the user's home folder
Path("notes.txt").resolve()  # the absolute path
Path("notes.txt").exists()   # does it exist?
```

**Relative vs. absolute paths.** A *relative* path (`data/notes.txt`) depends on the **current working directory**, which is where you started the program, not where the script file lives. An *absolute* path (`/home/ada/notes.txt` or `C:\Users\ada\notes.txt`) is complete. To find files next to your script, use:

```python
# fragment
HERE = Path(__file__).resolve().parent
config_path = HERE / "config.json"
```

**Never build paths by gluing strings together** with `"\\"` or `"/"`. Use `Path` and `/`, so your code works on Windows, Mac, and Linux.

#### Reading and writing a file

```python
import tempfile
from pathlib import Path

with tempfile.TemporaryDirectory() as tmp:
    folder = Path(tmp)
    path = folder / "notes.txt"

    # write (this replaces any existing content)
    path.write_text("first\nsecond\nthird\n", encoding="utf-8")
    assert path.exists() and path.is_file()

    # read everything
    text = path.read_text(encoding="utf-8")
    assert text == "first\nsecond\nthird\n"
    assert text.splitlines() == ["first", "second", "third"]

    # open() gives more control
    with open(path, "a", encoding="utf-8") as f:       # "a" appends
        f.write("fourth\n")

    with open(path, encoding="utf-8") as f:            # default mode is "r" (read text)
        lines = [line.rstrip("\n") for line in f]      # loop over the file line by line
    assert lines == ["first", "second", "third", "fourth"]
```

**File modes:**

| Mode | Meaning |
|---|---|
| `"r"` | read text (default). Error if the file is missing |
| `"w"` | write text. **Creates or erases** the file |
| `"a"` | append to the end. Creates the file if missing |
| `"x"` | create only. Error if the file exists (a safe way to avoid overwriting) |
| `"rb"` / `"wb"` | read or write **bytes** (images, PDFs, anything not text) |

**Always give `encoding="utf-8"`** for text. Without it, Python uses the system default, which differs between machines and corrupts non-English text.

#### Why `with`?

```python
# fragment (the risky way)
f = open("notes.txt")
data = f.read()          # if this raises, the next line never runs...
f.close()                # ...and the file stays open
```

```python
# fragment (the safe way)
with open("notes.txt", encoding="utf-8") as f:
    data = f.read()
# the file is closed here, even if an error happened inside the block
```

`with` is a **context manager**: it runs setup on entry and cleanup on exit. You will build your own in Book P2.

#### Reading large files line by line

```python
# fragment
with open("big.log", encoding="utf-8") as f:
    for line in f:                      # reads one line at a time: tiny memory use
        if "ERROR" in line:
            print(line.rstrip())
```

`f.read()` loads the **whole file** into memory. For large files, loop over the file instead. A file object is a lazy iterator (Chapter 14).

#### Folders

```python
import tempfile
from pathlib import Path

with tempfile.TemporaryDirectory() as tmp:
    root = Path(tmp)
    (root / "docs" / "2026").mkdir(parents=True, exist_ok=True)   # create nested folders, no error if present
    (root / "docs" / "a.txt").write_text("A", encoding="utf-8")
    (root / "docs" / "b.txt").write_text("B", encoding="utf-8")
    (root / "docs" / "c.md").write_text("C", encoding="utf-8")
    (root / "docs" / "2026" / "d.txt").write_text("D", encoding="utf-8")

    docs = root / "docs"
    assert sorted(p.name for p in docs.glob("*.txt")) == ["a.txt", "b.txt"]       # this folder only
    assert sorted(p.name for p in docs.rglob("*.txt")) == ["a.txt", "b.txt", "d.txt"]   # also subfolders
    assert sorted(p.name for p in docs.iterdir()) == ["2026", "a.txt", "b.txt", "c.md"]
    assert (docs / "2026").is_dir()

    (docs / "c.md").unlink()                      # delete a file
    assert not (docs / "c.md").exists()
```

#### What goes wrong: file errors

```python
from pathlib import Path

try:
    Path("/definitely/not/here.txt").read_text(encoding="utf-8")
except FileNotFoundError:
    pass                            # the file does not exist

import tempfile
with tempfile.TemporaryDirectory() as tmp:
    try:
        (Path(tmp) / "folder_not_made" / "x.txt").write_text("hi", encoding="utf-8")
    except FileNotFoundError:
        pass                        # the parent folder does not exist
```

| Error | Meaning |
|---|---|
| `FileNotFoundError` | the path (or its folder) does not exist |
| `PermissionError` | you may not read or write there |
| `IsADirectoryError` | you opened a folder as if it were a file |
| `UnicodeDecodeError` | the file's bytes do not match the encoding you told Python to use |

#### Atomic writes (a safe habit)

If a program crashes halfway through writing a file, you can be left with half a file. A safe pattern is to write to a temporary file and then **rename** it over the real one, which is a single step:

```python
import tempfile
from pathlib import Path

def safe_write(path, text):
    path = Path(path)
    tmp_path = path.with_suffix(path.suffix + ".tmp")
    tmp_path.write_text(text, encoding="utf-8")
    tmp_path.replace(path)             # atomic on the same disk

with tempfile.TemporaryDirectory() as tmp:
    target = Path(tmp) / "result.txt"
    safe_write(target, "v1")
    safe_write(target, "v2")
    assert target.read_text(encoding="utf-8") == "v2"
    assert not (Path(tmp) / "result.txt.tmp").exists()
```

### 15.5 How to recognize it

- "Read a file", "load a dataset", "save the results", "process every file in a folder".
- Logs, configuration, documents, prompts stored outside the code.
- "Keep this between runs" (persistence).
- Data too large to fit in memory (read line by line).

### 15.6 How to think

1. **Where is the file, and relative to what?** Is it next to the script, or relative to the working directory? Use `Path(__file__).parent` for files that ship with your code.
2. **Text or bytes?** Text → give an encoding. Binary → `"rb"`/`"wb"`.
3. **How big is it?** Small: `read_text()`. Large: iterate line by line.
4. **What if it is missing, or unreadable?** Decide: raise a clear error, use a default, or create it.
5. **Am I about to overwrite something?** `"w"` erases. Use `"x"` or an atomic write when losing data would hurt.
6. **Who closes it?** Always `with`.

### 15.7 Tips, tricks, and memory hooks

- **"`with` returns the book."**
- **"`pathlib` and `/`, never string gluing."**
- **"Always say `encoding='utf-8'`."**
- **"`'w'` erases."**
- **"Big file? Loop over it."**
- **`Path.read_text()` and `Path.write_text()`** are the shortest way for small files.
- **Test with `tempfile`** so your tests never touch real data.
- **`line.rstrip("\n")`** or `line.strip()` removes the line ending.
- **`str(path)`** converts a `Path` to a string when a library needs one.
- **Don't hard-code absolute paths.** Take a path as a parameter or from configuration.

### 15.8 Traps and debugging

- **Relative path surprises:** it works in your editor and fails from another folder. Print `Path.cwd()` and `Path(path).resolve()`.
- **Windows backslashes in strings:** `"C:\new\table"` contains a newline and a tab. Use raw strings, `Path`, or forward slashes.
- **Forgetting the encoding,** then a `UnicodeDecodeError`, or silent garbled text on another computer.
- **Reading the file twice:** after you loop over a file object once, it is at the end. Re-open or `seek(0)`.
- **Opening in `"w"` mode on a file you meant to read,** and erasing it.
- **Leaving files open** (no `with`).
- **Reading a huge file with `read()`.**
- **Missing parent folders:** create them with `mkdir(parents=True, exist_ok=True)`.
- **Debug:** `print(repr(line))` to reveal `\n` and `\r\n` line endings.

### 15.9 Logic-building drills

**Drill 1: Answer the "Try it first" question.** Problems: (1) the file might not exist (`FileNotFoundError`); (2) no `encoding`, so non-English text may break; (3) no `with` or `close()`, so the file stays open if an error happens; (4) the hard-coded Windows path will not work elsewhere (and the backslashes are fragile); (5) `read()` loads the whole file into memory.

**Drill 2: Write the safe version.**

```python
from pathlib import Path

def read_text_or_default(path, default=""):
    try:
        return Path(path).read_text(encoding="utf-8")
    except FileNotFoundError:
        return default

assert read_text_or_default("/no/such/file.txt", "n/a") == "n/a"
```

**Drill 3: Write these** (test them with a temporary folder):

1. `count_lines(path)`: the number of lines, reading line by line.
2. `word_frequencies(path)`: a `Counter` of lowercase words.
3. `grep(path, needle)`: the list of line numbers (starting at 1) that contain `needle`.
4. `copy_without_blank_lines(src, dst)`.
5. `list_files_with_suffix(folder, suffix)`: sorted names, including subfolders.

```python
import tempfile
from collections import Counter
from pathlib import Path


def count_lines(path):
    with open(path, encoding="utf-8") as f:
        return sum(1 for _ in f)


def word_frequencies(path):
    counts = Counter()
    with open(path, encoding="utf-8") as f:
        for line in f:
            counts.update(line.lower().split())
    return counts


def grep(path, needle):
    hits = []
    with open(path, encoding="utf-8") as f:
        for number, line in enumerate(f, start=1):
            if needle in line:
                hits.append(number)
    return hits


def copy_without_blank_lines(src, dst):
    with open(src, encoding="utf-8") as fin, open(dst, "w", encoding="utf-8") as fout:
        for line in fin:
            if line.strip():
                fout.write(line)


def list_files_with_suffix(folder, suffix):
    return sorted(p.name for p in Path(folder).rglob(f"*{suffix}"))


with tempfile.TemporaryDirectory() as tmp:
    root = Path(tmp)
    log = root / "app.log"
    log.write_text("INFO start\n\nERROR boom\nINFO end\nERROR again\n", encoding="utf-8")

    assert count_lines(log) == 5
    assert grep(log, "ERROR") == [3, 5]
    assert word_frequencies(log)["info"] == 2

    clean = root / "clean.log"
    copy_without_blank_lines(log, clean)
    assert count_lines(clean) == 4

    assert list_files_with_suffix(root, ".log") == ["app.log", "clean.log"]
```

### 15.10 Exercises

1. Write `read_lines(path)` returning the non-empty, stripped lines as a list.
2. Write `append_log(path, message)` that adds a line to a log file, creating it if needed.
3. Write `find_large_files(folder, min_bytes)` using `Path.stat().st_size`.
4. Write `read_numbers(path)` that reads one number per line and skips lines that are not numbers.
5. Write `save_lines(path, lines)` using the atomic-write idea.
6. Explain the difference between `"w"`, `"a"`, and `"x"`.
7. A script works when run from its own folder but fails when run from elsewhere. Give two reasons and a fix.

*Answers.* (4) `try: numbers.append(float(line)) except ValueError: continue`. (7) The relative path depends on the working directory. Another reason: it opens a file that is not there. Fix: build the path from `Path(__file__).resolve().parent`.

### 15.11 Interview questions

**Q: Why use `with open(...)`?**
It guarantees the file is closed when the block ends, even if an exception occurs, avoiding leaked file handles and data not being flushed.

**Q: What is the difference between `read()`, `readline()`, and iterating over the file?**
`read()` returns the whole content. `readline()` returns one line. Iterating yields lines lazily. Iterating is best for large files.

**Q: What is the difference between `"w"` and `"a"` modes?**
`"w"` truncates (erases) the file and writes from the start. `"a"` appends to the end.

**Q: Why specify `encoding="utf-8"`?**
The default encoding depends on the operating system. Specifying UTF-8 makes behavior consistent and correct for non-English text.

**Q: What is `pathlib` and why prefer it to `os.path`?**
`pathlib` provides an object-oriented way to work with paths that is portable, readable (`/` for joining), and rich in methods (`read_text`, `glob`, `exists`).

**Q: How would you process a 50 GB log file on a laptop?**
Stream it line by line (or in chunks), keep only the aggregates you need in memory, and avoid `read()`.

### 15.12 AI engineering corner

- **Loading prompts and configs from files** keeps code clean. Store prompts as text files you can version and test.
- **Indexing documents:** walk a folder with `rglob("*.md")`, read each with an explicit encoding, split into chunks, embed.
- **Saving outputs:** write results (model replies, eval scores) as JSON Lines, one record per line, so a crash does not lose everything. Append mode is perfect.
- **Never commit secrets** (API keys) in files. Load them from environment variables or a secrets file that is ignored by Git (Chapter 20, `os.environ`).
- **Large datasets:** stream line by line. A generator that yields records keeps memory flat.
- **Atomic writes** protect caches and checkpoints from being half-written when a long job is interrupted.

### 15.13 Recap

- A **path** says where; use `pathlib.Path` and `/`. Relative paths depend on the **working directory**.
- **Always `with open(...)`** and **always `encoding="utf-8"`.**
- Modes: `r` read, `w` erase and write, `a` append, `x` create-only, `b` bytes.
- Small files: `read_text`/`write_text`. Large files: loop line by line.
- Handle `FileNotFoundError` deliberately. Test with `tempfile`.

---

## Chapter 16: JSON and CSV

### 16.1 Why this matters

Programs talk to each other in agreed text formats. **JSON** is the language of web APIs, configuration files, and almost every AI service: your prompts go out as JSON, and replies, tool calls, and logs come back as JSON. **CSV** is the language of spreadsheets and simple datasets. If you can read and write these two reliably, you can exchange data with nearly anything.

### 16.2 Try it first

Which of these are valid JSON? Decide before you read on.

```text
{"name": "Ada", "age": 30}
{'name': 'Ada', 'age': 30}
{"name": "Ada", "age": 30,}
{"active": True}
{"active": true, "boss": null}
```

### 16.3 The idea in plain words

> **Picture: a shipping box with a standard label.** Your program's data (dictionaries, lists, numbers) lives in memory in Python's own shape. To send it somewhere, you pack it into a box with a standard layout that any language can unpack. **Serializing** (`dumps`) is packing. **Parsing** (`loads`) is unpacking. The box is just text.

**JSON's building blocks map to Python like this:**

| JSON | Python |
|---|---|
| object `{ }` | `dict` |
| array `[ ]` | `list` |
| string `"..."` (double quotes only) | `str` |
| number | `int` or `float` |
| `true` / `false` | `True` / `False` |
| `null` | `None` |

That is *all* JSON has. No sets, no tuples, no dates, no comments, no trailing commas, no single quotes.

Answer to the opening question: only #1 and #5 are valid. #2 uses single quotes. #3 has a trailing comma. #4 uses Python's `True` (JSON says `true`).

### 16.4 Step by step

#### Packing and unpacking JSON

```python
import json

data = {"name": "Ada", "age": 30, "langs": ["py", "c"], "active": True, "boss": None}

text = json.dumps(data)                    # Python -> JSON text
assert text == '{"name": "Ada", "age": 30, "langs": ["py", "c"], "active": true, "boss": null}'

back = json.loads(text)                    # JSON text -> Python
assert back == data
assert back["active"] is True and back["boss"] is None
```

Remember the letters: **`s` = string.** `dumps` and `loads` work on **strings**. `dump` and `load` (no `s`) work on **file objects**.

#### Formatting options

```python
import json

assert json.dumps({"a": 1}, indent=2) == '{\n  "a": 1\n}'                 # pretty
assert json.dumps({"b": 1, "a": 2}, sort_keys=True) == '{"a": 2, "b": 1}'     # stable order
assert json.dumps({"a": 1, "b": 2}, separators=(",", ":")) == '{"a":1,"b":2}'  # compact
assert json.dumps("é") == '"\\u00e9"'                                       # escapes non-ASCII by default
assert json.dumps("é", ensure_ascii=False) == '"é"'                          # keep real characters
```

#### What does *not* survive a round trip

```python
import json

assert json.dumps((1, 2)) == "[1, 2]"                           # tuples become lists
assert json.loads(json.dumps({1: "a"})) == {"1": "a"}           # dict keys become strings
assert json.loads(json.dumps(3.0)) == 3.0

try:
    json.dumps({"s": {1, 2}})                                   # sets are not JSON
except TypeError:
    pass

from datetime import date
assert json.dumps({"d": date(2026, 1, 2)}, default=str) == '{"d": "2026-01-02"}'   # default= converts unknown types
assert json.dumps({"s": {1}}, default=list) == '{"s": [1]}'
```

The `default=` argument is a function JSON calls for anything it does not understand. Use it to convert dates, sets, and custom objects.

#### Reading and writing JSON files

```python
import json
import tempfile
from pathlib import Path

with tempfile.TemporaryDirectory() as tmp:
    path = Path(tmp) / "config.json"

    config = {"model": "small", "temperature": 0.2, "tags": ["a", "b"]}
    with open(path, "w", encoding="utf-8") as f:
        json.dump(config, f, indent=2)

    with open(path, encoding="utf-8") as f:
        loaded = json.load(f)
    assert loaded == config
```

#### JSON Lines: one record per line

For logs and big datasets, store **one JSON object per line** (the `.jsonl` format). You can append safely, and read the file one record at a time:

```python
import json
import tempfile
from pathlib import Path

with tempfile.TemporaryDirectory() as tmp:
    path = Path(tmp) / "results.jsonl"

    records = [{"id": 1, "score": 0.9}, {"id": 2, "score": 0.4}]
    with open(path, "a", encoding="utf-8") as f:
        for rec in records:
            f.write(json.dumps(rec) + "\n")

    with open(path, encoding="utf-8") as f:
        loaded = [json.loads(line) for line in f if line.strip()]
    assert loaded == records
```

If a job crashes after 1,000 records, those 1,000 are safely on disk. A single big JSON array would be lost.

#### When JSON is bad

```python
import json

for bad in ["{bad}", "{'a': 1}", '{"a": 1,}', ""]:
    try:
        json.loads(bad)
    except json.JSONDecodeError:                  # a subclass of ValueError
        pass
    else:
        raise AssertionError("expected a failure for " + repr(bad))
```

Always handle `JSONDecodeError` when the text comes from outside (a file, a user, an API, a model).

#### Reaching into nested data safely

```python
data = {"user": {"profile": {"name": "Ada"}}, "items": []}

assert data["user"]["profile"]["name"] == "Ada"                    # fine when everything exists
assert data.get("account", {}).get("id", "unknown") == "unknown"   # safe when parts may be missing

def dig(obj, *path, default=None):
    """Follow a path of keys/indexes; return default if any step is missing."""
    for step in path:
        try:
            obj = obj[step]
        except (KeyError, IndexError, TypeError):
            return default
    return obj

assert dig(data, "user", "profile", "name") == "Ada"
assert dig(data, "items", 0, "id", default="none") == "none"
assert dig(data, "nope", "x") is None
```

#### Parsing JSON from an AI model's reply

Models often wrap JSON in a Markdown code fence or add chatter around it. A robust reader cleans first, then parses, and fails *loudly* if it cannot:

```python
import json

FENCE = "`" * 3          # three backticks, built here so this example stays readable

def parse_json_reply(text):
    text = text.strip()
    if text.startswith(FENCE):                      # drop an opening fence line such as json-tagged
        lines = text.splitlines()[1:]
        if lines and lines[-1].strip() == FENCE:    # and a closing fence line
            lines = lines[:-1]
        text = "\n".join(lines)
    return json.loads(text)

def extract_json(text):
    """Fallback: find the first '{' and the last '}' and parse what is between."""
    start, end = text.find("{"), text.rfind("}")
    if start == -1 or end <= start:
        raise ValueError("no JSON object found")
    return json.loads(text[start:end + 1])

fenced = FENCE + 'json\n{"a": 1}\n' + FENCE
assert parse_json_reply(fenced) == {"a": 1}
assert parse_json_reply('{"b": [1, 2]}') == {"b": [1, 2]}
assert extract_json('Sure! Here it is: {"a": 1} Hope this helps.') == {"a": 1}
```

After parsing, **validate** the result: are the keys you need there, with the types you expect? (Pydantic does this for you in Book P2.)

#### CSV

CSV is rows of values separated by commas. Never split lines with `line.split(",")`: real CSV has quoted fields that contain commas and newlines. Use the `csv` module.

```python
import csv
import io

text = "name,age\nAda,30\nBob,25\n"

rows = list(csv.reader(io.StringIO(text)))             # a list of lists
assert rows == [["name", "age"], ["Ada", "30"], ["Bob", "25"]]

records = list(csv.DictReader(io.StringIO(text)))      # a list of dicts, using the header row
assert records == [{"name": "Ada", "age": "30"}, {"name": "Bob", "age": "25"}]

assert sum(int(r["age"]) for r in records) == 55       # EVERYTHING is a string: convert it
```

(`io.StringIO` is a fake file made from a string. It lets us show the code without creating files. For a real file, use `open(path, newline="", encoding="utf-8")`.)

**Writing CSV:**

```python
import csv
import io

out = io.StringIO()
writer = csv.DictWriter(out, fieldnames=["name", "age"])
writer.writeheader()
writer.writerow({"name": "Ada", "age": 30})
writer.writerow({"name": 'Bob, "the builder"', "age": 25})
assert out.getvalue() == 'name,age\r\nAda,30\r\n"Bob, ""the builder""",25\r\n'
```

Notice the quoting: the comma and the quotes inside the name are handled for you. When writing to a real file, open it with `newline=""` so line endings are not doubled on Windows.

```python
# fragment
with open("people.csv", "w", newline="", encoding="utf-8") as f:
    writer = csv.writer(f)
    writer.writerow(["name", "age"])
    writer.writerows([["Ada", 30], ["Bob", 25]])
```

#### Other formats you will meet

| Format | Use | In Python |
|---|---|---|
| **TOML** | configuration (`pyproject.toml`) | `tomllib` (reading, in the standard library from 3.11) |
| **YAML** | configuration, prompts | third-party `PyYAML` |
| **XML / HTML** | older APIs, web pages | `xml.etree`, third-party parsers |
| **Pickle** | saving Python objects | `pickle`. **Never load pickle data you did not create.** It can run code |
| **Parquet** | large tables | `pandas`/`pyarrow` (Book P4) |

```python
import tomllib

config = tomllib.loads('name = "demo"\nretries = 3\n[model]\ntemperature = 0.2')
assert config == {"name": "demo", "retries": 3, "model": {"temperature": 0.2}}
```

### 16.5 How to recognize it

- "Call this web API", "the response contains…", "save the settings", "export to a spreadsheet".
- Data that must be shared between programs written in different languages.
- Configuration, prompts, tool definitions, and results.
- "One record per line", "append as we go" → JSON Lines.
- A table of simple values → CSV (or Parquet for big data).

### 16.6 How to think

1. **Treat outside data as untrusted.** It may be missing keys, have wrong types, or not even parse. Wrap parsing in `try/except` and validate.
2. **Convert at the border.** CSV values are strings. JSON numbers may be ints or floats. Convert into the types your program wants as soon as the data comes in.
3. **Pick the right shape.** One small structure → JSON. Many records → JSON Lines or CSV.
4. **Decide the failure policy.** If a record is bad: skip it and log, stop with an error, or use a default? Make that choice explicitly.
5. **Keep the round trip in mind.** Tuples become lists, keys become strings. Test a "dump then load" cycle if exactness matters.
6. **Keep secrets out of files you share.**

### 16.7 Tips, tricks, and memory hooks

- **"`s` means string."** `dumps`/`loads` for text, `dump`/`load` for files.
- **"JSON is strict: double quotes, no trailing commas, `true`/`false`/`null`."**
- **"CSV: everything is a string."**
- **"Use the `csv` module, never `split(',')`."**
- **"Append JSON Lines for logs."**
- **`indent=2`** when a human will read it. Compact separators when size matters.
- **`sort_keys=True`** when you compare or hash JSON text.
- **`ensure_ascii=False`** to keep non-English text readable.
- **`default=str`** is a quick way to dump dates, but it hides type information. Prefer explicit conversion for important data.
- **Validate the shape after parsing,** not just the syntax.

### 16.8 Traps and debugging

- **Python literal vs. JSON:** `{'a': True}` is a Python dict, not JSON. `json.loads` cannot read it. (`ast.literal_eval` can parse Python literals.)
- **Trailing commas, comments, single quotes** in hand-edited JSON.
- **`json.load(path_string)`** fails. `load` needs a file object. Use `loads` for strings.
- **Numbers as strings in CSV:** `"10" < "9"`.
- **A missing header or extra spaces** in CSV (`" age"` is not `"age"`).
- **Big integers or `NaN`:** JSON has no `NaN` or `Infinity` in the standard, though Python's module allows them by default.
- **Encoding problems:** open files with `encoding="utf-8"`. (Excel sometimes writes `utf-8-sig` with a byte-order mark. Use that encoding to read such files.)
- **Dumping data you later cannot load** (sets, custom objects).
- **Debug:** `print(json.dumps(data, indent=2, default=str))` shows the structure.

### 16.9 Logic-building drills

**Drill 1: Predict.**

```python
# fragment
import json
print(json.dumps({"a": (1, 2), "b": None, "c": True}))
print(json.loads("[1, 2.0, \"3\", null]"))
```

*Answers.* `{"a": [1, 2], "b": null, "c": true}` and `[1, 2.0, '3', None]`.

**Drill 2: Fix the JSON.**

```text
{'name': 'Ada', 'langs': ['py', 'c',], 'active': True}
```

*Answer:* `{"name": "Ada", "langs": ["py", "c"], "active": true}`.

**Drill 3: Write** (and test) these:

```python
import csv
import io
import json


def load_config(text, defaults):
    """Parse JSON text and fill missing keys from defaults. Raise ValueError on bad JSON."""
    try:
        data = json.loads(text)
    except json.JSONDecodeError as exc:
        raise ValueError(f"invalid config: {exc.msg}") from exc
    if not isinstance(data, dict):
        raise ValueError("config must be a JSON object")
    return {**defaults, **data}


def read_people(csv_text):
    people = []
    for row in csv.DictReader(io.StringIO(csv_text)):
        people.append({"name": row["name"].strip(), "age": int(row["age"])})
    return people


def average_age(people):
    return sum(p["age"] for p in people) / len(people) if people else None


def to_jsonl(records):
    return "".join(json.dumps(r, ensure_ascii=False) + "\n" for r in records)


def from_jsonl(text):
    return [json.loads(line) for line in text.splitlines() if line.strip()]


assert load_config('{"model": "big"}', {"model": "small", "temperature": 0.0}) == \
    {"model": "big", "temperature": 0.0}
try:
    load_config("{oops}", {})
except ValueError as e:
    assert "invalid config" in str(e)

people = read_people("name,age\nAda, 30\nBob,25\n")
assert people == [{"name": "Ada", "age": 30}, {"name": "Bob", "age": 25}]
assert average_age(people) == 27.5
assert average_age([]) is None

records = [{"id": 1, "text": "héllo"}, {"id": 2, "text": "ok"}]
assert from_jsonl(to_jsonl(records)) == records
```

(`int(" 30")` works, because `int` ignores surrounding spaces, so the stray space in the CSV is harmless here.)

**Drill 4: Design.** An API returns `{"results": [{"id": 1, "tags": ["a"]}, ...]}`. Some results have no `"tags"`. Write the expression that collects every tag across all results into one sorted list of unique values.

*Answer:* `sorted({t for r in data.get("results", []) for t in r.get("tags", [])})`.

### 16.10 Exercises

1. Write `save_json(path, obj)` using an atomic write (Chapter 15) and `indent=2`.
2. Write `merge_configs(base, override)` that merges **nested** dictionaries recursively (a recursion exercise from Chapter 11).
3. Write `csv_to_json(csv_text)` returning a JSON string of a list of records, converting numeric-looking fields to numbers.
4. Write `validate_reply(data)` that checks a dict has `"answer"` (a string) and `"confidence"` (a number from 0 to 1), raising `ValueError` with a clear message otherwise.
5. Explain why `json.dumps(json.loads(text)) == text` is not always true.
6. Write `flatten_json(obj)` that turns `{"a": {"b": 1}, "c": [2, 3]}` into `{"a.b": 1, "c.0": 2, "c.1": 3}`.

*Answers.* (2)

```python
def merge_configs(base, override):
    result = dict(base)
    for key, value in override.items():
        if isinstance(value, dict) and isinstance(result.get(key), dict):
            result[key] = merge_configs(result[key], value)
        else:
            result[key] = value
    return result

assert merge_configs({"a": {"x": 1, "y": 2}, "b": 1}, {"a": {"y": 9}, "c": 3}) == \
    {"a": {"x": 1, "y": 9}, "b": 1, "c": 3}
```

(5) Whitespace, key order options, number formatting (`1.0` vs `1`), and non-ASCII escaping can differ. (6)

```python
def flatten_json(obj, prefix=""):
    out = {}
    if isinstance(obj, dict):
        for k, v in obj.items():
            out.update(flatten_json(v, f"{prefix}{k}."))
    elif isinstance(obj, list):
        for i, v in enumerate(obj):
            out.update(flatten_json(v, f"{prefix}{i}."))
    else:
        out[prefix[:-1]] = obj
    return out

assert flatten_json({"a": {"b": 1}, "c": [2, 3]}) == {"a.b": 1, "c.0": 2, "c.1": 3}
```

### 16.11 Interview questions

**Q: What is the difference between `json.load` and `json.loads`?**
`load` reads from a file object. `loads` parses a string. Likewise `dump` writes to a file and `dumps` returns a string.

**Q: What Python types can JSON represent natively?**
`dict`, `list`, `str`, `int`, `float`, `bool`, `None`. Tuples become lists, dict keys become strings, and other types need a custom `default` function.

**Q: Why not parse CSV with `split(",")`?**
Fields can be quoted and contain commas, quotes, or newlines. The `csv` module handles the format's rules.

**Q: How do you safely read a field that may be missing from a nested dictionary?**
Use `get` with defaults, or a helper that follows a path and catches `KeyError`/`IndexError`/`TypeError`.

**Q: What is JSON Lines and why use it?**
One JSON object per line. It supports append-only writes, streaming reads, and partial recovery after crashes.

**Q: Is it safe to `pickle.load` a file from the internet?**
No. Unpickling can execute arbitrary code. Use a data format like JSON for untrusted input.

**Q: How do you handle an API that returns malformed JSON?**
Catch `json.JSONDecodeError`, log the raw text (carefully, without secrets), and decide whether to retry, repair, or fail.

### 16.12 AI engineering corner

JSON is the main interface between your code and AI models:

- **Structured output:** you ask the model for JSON that follows a schema, then parse and **validate** it. Models sometimes return near-JSON (a fence, a comment, a missing bracket), so the cleaning step and the validation step both matter.
- **Tool calls arrive as JSON:** a tool name plus an arguments object. You parse it, check the arguments, run the function, and send the result back, as JSON.
- **JSON Lines for traces and datasets:** log every request, response, token count, and latency, one line each. Evaluation datasets are usually `.jsonl`.
- **Never trust the shape.** `reply["answer"]` can raise `KeyError`. Wrap parsing and validation, and have a retry or fallback policy.
- **Pydantic** (Book P2) turns "validate and convert JSON" into a few lines. Everything in this chapter is what it automates.
- **Do not log secrets or personal data** in the JSON you store.

### 16.13 Recap

- JSON ⇄ Python: object↔`dict`, array↔`list`, string↔`str`, `true/false/null`↔`True/False/None`.
- `dumps`/`loads` for strings, `dump`/`load` for files. Strict syntax: double quotes, no trailing commas.
- Tuples become lists, keys become strings. Use `default=` for unknown types.
- **JSON Lines** for logs and big datasets. **CSV** via the `csv` module, and every value is a string.
- Outside data is untrusted: parse in `try/except`, validate the shape, convert types at the border.

---

## Chapter 17: Exceptions

### 17.1 Why this matters

Things go wrong: files go missing, networks drop, users type nonsense, models return garbage. An **exception** is Python's way of saying "I cannot continue here." How you handle exceptions separates a script that crashes from a program that behaves well. This chapter is about **deciding what to do** when things fail, which is a design skill as much as a syntax skill.

### 17.2 Try it first

What does this print, in order?

```python
# fragment
def risky(x):
    try:
        print("trying")
        result = 10 / x
    except ZeroDivisionError:
        print("zero!")
        return "error"
    else:
        print("no error")
        return result
    finally:
        print("cleanup")

print(risky(2))
print(risky(0))
```

### 17.3 The idea in plain words

> **Picture: a safety net under a trapeze.** The performer (your code) works normally. If they fall (an error), instead of hitting the floor and ending the show, they land in the net (the `except` block), and you decide what happens next: try again, carry on a different way, or report the problem and stop politely.

```text
try:         # attempt this
    ...
except SomeError:     # if THIS kind of error happens, do this instead
    ...
else:        # if NO error happened, do this
    ...
finally:     # ALWAYS do this at the end (cleanup)
    ...
```

Without a net, an exception travels **up** the chain of function calls until something catches it, or the program stops and prints a traceback (Chapter 1).

### 17.4 Step by step

#### Catching an exception

```python
def safe_int(text):
    try:
        return int(text)
    except ValueError:
        return None

assert safe_int("42") == 42
assert safe_int("abc") is None
```

**Catch specific exceptions.** `except ValueError:` handles only that. A bare `except:` or `except Exception:` catches everything, including bugs you did not expect, and hides them.

#### The full structure, and the answer to "Try it first"

```python
log = []

def risky(x):
    try:
        log.append("trying")
        result = 10 / x
    except ZeroDivisionError:
        log.append("zero!")
        return "error"
    else:
        log.append("no error")
        return result
    finally:
        log.append("cleanup")

assert risky(2) == 5.0
assert risky(0) == "error"
assert log == ["trying", "no error", "cleanup", "trying", "zero!", "cleanup"]
```

- `else` runs only if **no** exception happened. Put the code that should run on success there, so the `try` block holds only the risky line.
- `finally` **always** runs, even when the block `return`s or raises. Use it for cleanup (closing, unlocking, restoring).

#### Catching several kinds

```python
def parse_age(text):
    try:
        age = int(text)
        return 100 // age                  # (a silly calculation, to show two possible errors)
    except ValueError:
        return "not a number"
    except ZeroDivisionError:
        return "zero is not allowed"

assert parse_age("abc") == "not a number"
assert parse_age("0") == "zero is not allowed"
assert parse_age("5") == 20

def read_number(text):
    try:
        return float(text)
    except (ValueError, TypeError):        # one handler for several types
        return None

assert read_number("1.5") == 1.5
assert read_number(None) is None
```

#### Getting the details: `as e`

```python
try:
    int("abc")
except ValueError as e:
    assert "invalid literal" in str(e)
    assert type(e).__name__ == "ValueError"
```

#### Raising your own exceptions

When *your* function receives something it cannot work with, **raise** an exception with a clear message:

```python
def parse_age(text):
    try:
        age = int(text)
    except ValueError:
        raise ValueError(f"age must be a whole number, got {text!r}") from None
    if not 0 <= age <= 120:
        raise ValueError(f"age out of range: {age}")
    return age

def raises(exc_type, func, *args):
    """Small test helper: does func(*args) raise exc_type?"""
    try:
        func(*args)
    except exc_type:
        return True
    return False

assert parse_age("30") == 30
assert raises(ValueError, parse_age, "abc")
assert raises(ValueError, parse_age, "200")
```

**Choose the right built-in exception:**

| Situation | Raise |
|---|---|
| A value of the right type but unacceptable | `ValueError` |
| The wrong type | `TypeError` |
| A missing key | `KeyError` |
| A bad index | `IndexError` |
| A feature not written yet | `NotImplementedError` |
| A condition your program should never allow | `AssertionError` (via `assert`) |
| Something failed while running (a call, a service) | `RuntimeError` |

#### Custom exceptions

Define your own exception types so callers can handle *your* errors specifically:

```python
class InsufficientFunds(Exception):
    """Raised when a withdrawal is larger than the balance."""
    def __init__(self, balance, needed):
        super().__init__(f"balance {balance} is less than {needed}")
        self.balance = balance
        self.needed = needed


def withdraw(balance, amount):
    if amount > balance:
        raise InsufficientFunds(balance, amount)
    return balance - amount

assert withdraw(100, 30) == 70
try:
    withdraw(10, 50)
except InsufficientFunds as e:
    assert e.balance == 10 and e.needed == 50
```

(You will learn classes properly in Book P2. For now: `class Name(Exception):` defines a new kind of error.)

#### Exception chaining: keep the original cause

```python
def load_age(text):
    try:
        return int(text)
    except ValueError as exc:
        raise RuntimeError("could not load age") from exc     # "this happened BECAUSE of exc"

try:
    load_age("x")
except RuntimeError as e:
    assert isinstance(e.__cause__, ValueError)
```

`raise NewError(...) from original` keeps the full story in the traceback. `from None` hides the original when it is just noise.

#### Re-raising

Sometimes you want to *record* an error and let it continue upward:

```python
def process(item, errors):
    try:
        return 10 // item
    except ZeroDivisionError:
        errors.append(item)
        raise                              # re-raise the SAME exception

errors = []
try:
    process(0, errors)
except ZeroDivisionError:
    pass
assert errors == [0]
```

#### The exception family tree

All exceptions inherit from `BaseException`. Almost everything you catch inherits from `Exception`:

```text
BaseException
 ├── KeyboardInterrupt      (Ctrl+C: don't swallow)
 ├── SystemExit
 └── Exception
      ├── ArithmeticError ── ZeroDivisionError, OverflowError
      ├── LookupError ── IndexError, KeyError
      ├── ValueError ── UnicodeError, json.JSONDecodeError
      ├── TypeError
      ├── AttributeError, NameError
      ├── OSError ── FileNotFoundError, PermissionError, ConnectionError, TimeoutError
      └── RuntimeError ── RecursionError, NotImplementedError
```

Catching a parent catches all its children: `except LookupError` handles both `KeyError` and `IndexError`; `except OSError` handles file and network errors. **Never catch `BaseException`** or use a bare `except:`, because it also swallows `Ctrl+C`.

#### Look before you leap vs. ask forgiveness (LBYL vs. EAFP)

Two styles for handling risk:

```python
# LBYL: check first
def get_price_lbyl(prices, item):
    if item in prices:
        return prices[item]
    return None

# EAFP: try, and handle the failure
def get_price_eafp(prices, item):
    try:
        return prices[item]
    except KeyError:
        return None

prices = {"apple": 3}
assert get_price_lbyl(prices, "apple") == get_price_eafp(prices, "apple") == 3
assert get_price_lbyl(prices, "pear") is None and get_price_eafp(prices, "pear") is None
```

Python code often prefers **EAFP** ("it is easier to ask forgiveness than permission") because it avoids a race between "check" and "use" (a file can disappear between `exists()` and `open()`), and it keeps the normal path clean. For dictionaries, `get` is the shortest of all.

#### A retry pattern (for flaky networks and APIs)

```python
import time

def retry(func, attempts=3, delay=0.0, sleep=time.sleep):
    """Call func(); on failure wait (doubling each time) and try again; re-raise on the last failure."""
    for attempt in range(1, attempts + 1):
        try:
            return func()
        except Exception:
            if attempt == attempts:
                raise
            sleep(delay * 2 ** (attempt - 1))       # exponential backoff: delay, 2*delay, 4*delay...

calls = {"n": 0}

def flaky():
    calls["n"] += 1
    if calls["n"] < 3:
        raise ConnectionError("temporary failure")
    return "ok"

assert retry(flaky, attempts=3, sleep=lambda seconds: None) == "ok"      # a fake sleep keeps the test instant
assert calls["n"] == 3
```

**Retry only errors that can fix themselves** (timeouts, rate limits, dropped connections). Retrying a `ValueError` from bad input just repeats the failure. The `sleep` parameter lets tests replace the real delay.

#### `assert`

`assert condition, "message"` checks something that **must** be true. If not, it raises `AssertionError`. Use it to catch your own programming mistakes, **not** for validating user input (assertions can be switched off with `python -O`).

```python
def average(nums):
    assert nums, "average() needs at least one number"
    return sum(nums) / len(nums)

assert average([2, 4]) == 3.0
```

#### Cleanup with `with` (a preview)

`finally` is one way to guarantee cleanup. `with` is a tidier way for resources (files, locks, connections). You have used it already (Chapter 15).

```python
log = []

class Resource:
    def __enter__(self):
        log.append("open")
        return self
    def __exit__(self, exc_type, exc, tb):
        log.append("close")
        return False                    # False: do not hide the exception

try:
    with Resource():
        log.append("work")
        raise ValueError("boom")
except ValueError:
    log.append("handled")

assert log == ["open", "work", "close", "handled"]
```

### 17.5 How to recognize it

You need exception handling when:

- You call something that can fail for reasons outside your control: files, network, user input, parsing, external services, models.
- A function receives input it cannot handle and must reject it clearly.
- You need to **clean up** no matter what.
- You must **retry**, **fall back**, or **report** instead of crashing.

### 17.6 How to think: the failure-policy questions

For each risky operation, answer these before you write the `try`:

1. **What can fail, and with which exception?** (Read the docs, or try it in the REPL.)
2. **Can I do anything useful about it here?** If yes (default value, retry, skip), handle it here. If no, let it travel upward to the code that *can* decide.
3. **What should the caller see?** `None`, a default, or an exception? Be consistent: do not return `None` in some failures and raise in others.
4. **Is the error transient?** Retry with backoff. Is it permanent (bad input)? Don't retry.
5. **What must be cleaned up?** Use `finally` or `with`.
6. **What information will help the person debugging?** Include the bad value in the message (`{text!r}`), and keep the original cause (`from exc`).
7. **Keep the `try` block small:** wrap *only* the line that can fail. A big block catches errors from unrelated lines and hides bugs.

**The golden rule: never silently swallow an exception.** `except: pass` turns a loud, fixable bug into a quiet, mysterious one. If you must ignore one, catch the *specific* type and write a comment explaining why it is safe.

### 17.7 Tips, tricks, and memory hooks

- **"Catch specific, raise clear."**
- **"`else` for success, `finally` for cleanup."**
- **"Small `try` blocks."**
- **"Never `except: pass`."**
- **"Keep the cause: `raise X from e`."**
- **"Retry the transient, not the permanent."**
- **"`assert` is for bugs, `raise` is for bad input."**
- **Include the bad value in the message.** `f"expected a positive number, got {n!r}"`.
- **Exceptions are for *exceptional* situations.** Don't use them for normal control flow if a simple `if` is clearer.
- **Log exceptions with the traceback** using the `logging` module's `logger.exception(...)` (Chapter 20).
- **Fail early and loudly** at the boundary where bad data enters.

### 17.8 Traps and debugging

- **Bare `except:` / `except Exception: pass`** hides bugs and swallows `Ctrl+C`.
- **A giant `try` block** that catches the wrong thing.
- **Catching too early:** converting every error to `None` loses information the caller needed.
- **Raising `Exception("something")`:** use a specific type, or a custom one.
- **Returning an error code or `None` *and* raising** in different paths.
- **Forgetting that `finally` runs even with `return`.**
- **Order of `except` clauses:** the first match wins. Put specific ones before general ones, or the general one hides them.
- **Using an exception variable after the block:** `e` is deleted when the `except` block ends.
- **Retrying forever.** Always cap attempts, and add a delay.
- **Debug:** read the traceback bottom-up (Chapter 1), reproduce with the smallest input, and add `print(repr(value))` just before the failing line.

### 17.9 Logic-building drills

**Drill 1: Predict** the "Try it first" output. *Answer:*

```text
trying
no error
cleanup
5.0
trying
zero!
cleanup
error
```

**Drill 2: What is wrong?**

```python
# fragment
def read_age(text):
    try:
        age = int(text)
        if age < 0:
            raise ValueError("negative")
        return age
    except:
        return 0
```

*Answer:* the bare `except:` catches *everything*, including the deliberate `ValueError("negative")` and even `Ctrl+C`, and turns all failures into `0`, which is also a valid age. The caller can no longer tell "bad input" from "age is zero". Catch `ValueError` specifically and decide on a clear policy.

**Drill 3: Order of handlers.** Which handler runs?

```python
# fragment
try:
    {}["x"]
except LookupError:
    print("lookup")
except KeyError:
    print("key")
```

*Answer:* `lookup`. `KeyError` is a child of `LookupError`, and the first matching handler wins, so the second can never run. Put `KeyError` first.

**Drill 4: Write** (with tests):

```python
import json


def raises(exc_type, func, *args):
    """Small test helper: does func(*args) raise exc_type?"""
    try:
        func(*args)
    except exc_type:
        return True
    return False


def to_positive_int(value):
    """Return value as a positive int, or raise ValueError with a helpful message."""
    try:
        number = int(value)
    except (TypeError, ValueError):
        raise ValueError(f"expected a whole number, got {value!r}") from None
    if number <= 0:
        raise ValueError(f"expected a positive number, got {number}")
    return number


def safe_json(text, default=None):
    try:
        return json.loads(text)
    except json.JSONDecodeError:
        return default


def first_valid(values, check):
    """Return the first value for which check(value) does not raise, else None."""
    for value in values:
        try:
            return check(value)
        except ValueError:
            continue
    return None


assert to_positive_int("5") == 5
assert raises(ValueError, to_positive_int, "x")
assert raises(ValueError, to_positive_int, None)
assert raises(ValueError, to_positive_int, -3)
assert safe_json('{"a": 1}') == {"a": 1}
assert safe_json("{bad", default={}) == {}
assert first_valid(["a", "b", "7", "8"], to_positive_int) == 7
assert first_valid(["a"], to_positive_int) is None
```

### 17.10 Exercises

1. Write `divide(a, b)` that raises `ValueError("cannot divide by zero")` instead of `ZeroDivisionError`.
2. Write `read_json_file(path)` that returns the parsed data, raises `FileNotFoundError` if the file is missing, and raises `ValueError` with the file name if the JSON is bad.
3. Write `retry_on(exceptions, attempts)` returning a function that retries only on the given exception types.
4. Write a custom `ValidationError` carrying a list of problems, and `validate_user(data)` that collects *all* problems before raising.
5. Explain when `finally` runs if the `try` block `return`s.
6. Write `parse_ints(lines)` returning `(good, bad)`: the integers parsed and the lines that failed. Never crash.

*Answers.* (5) Always, right before the function actually returns. (6)

```python
def parse_ints(lines):
    good, bad = [], []
    for line in lines:
        try:
            good.append(int(line))
        except ValueError:
            bad.append(line)
    return good, bad

assert parse_ints(["1", "x", "3"]) == ([1, 3], ["x"])
```

### 17.11 Interview questions

**Q: What is the difference between `try/except/else/finally`?**
`try` holds the risky code, `except` handles specific errors, `else` runs only if no exception occurred, and `finally` always runs (cleanup).

**Q: Why is a bare `except:` a bad idea?**
It catches every exception, including `KeyboardInterrupt` and programming bugs, hiding real problems.

**Q: What is the difference between `raise` and `raise ... from ...`?**
Plain `raise` inside an `except` block re-raises the current exception. `raise New from original` raises a new exception while recording the original as its cause, keeping the full error chain.

**Q: What is EAFP?**
"Easier to ask forgiveness than permission": try the operation and handle exceptions, instead of checking conditions first. It avoids races and keeps the normal path simple.

**Q: How do you create a custom exception?**
Subclass `Exception` (or a more specific built-in): `class MyError(Exception): ...`. Add fields or a custom message if useful.

**Q: When should you use `assert` versus raising an exception?**
`assert` is for internal sanity checks and can be disabled. Raise exceptions to validate inputs and report expected error conditions.

**Q: How would you design retry logic for an API call?**
Retry only transient errors (timeouts, rate limits, 5xx), cap the number of attempts, use exponential backoff with jitter, respect `Retry-After`, and re-raise after the final failure. Make sure the operation is idempotent.

**Q: What happens to an exception that no one catches?**
It travels up the call stack. If it reaches the top, the program stops and prints a traceback.

### 17.12 AI engineering corner

Exception handling decides whether your AI application is reliable:

- **Model and API calls fail all the time:** rate limits (429), timeouts, overloaded servers (5xx), invalid requests (4xx). The retry pattern in this chapter (transient only, capped, backoff) is a core production tool. Bad requests are *not* retried.
- **Model output fails in a different way:** it may not be valid JSON, may miss fields, or may be empty. Treat "the model's reply did not match what I asked for" as an *expected* failure with a policy: retry once with the error message fed back, then fall back or raise a clear error.
- **Cost protection:** a `finally` or `with` that records token usage even when the call fails keeps your cost tracking honest.
- **Tools for agents must never crash the loop.** Catch the tool's exceptions and **return the error text to the model** so it can adjust, while the *agent loop itself* still enforces step limits.
- **Use specific exceptions.** `except Exception` around a model call also hides bugs in your own code.
- **Log failures with context** (request id, model, input size), but not secrets or raw personal data.
- **Never swallow errors in evaluations.** A failed test case must count as a failure, not disappear.

### 17.13 Recap

- `try` / `except` / `else` / `finally`: attempt, handle, on success, always cleanup.
- **Catch specific** exceptions. Keep `try` blocks small. **Never `except: pass`.**
- **Raise** clear, specific exceptions with the bad value in the message. Use `from` to keep the cause. Custom exceptions subclass `Exception`.
- The first matching `except` wins: put specific before general.
- Decide a **failure policy**: handle here, or let it travel up; retry only transient errors, with a cap and backoff.
- `assert` is for bugs, `raise` for bad input. `with` and `finally` guarantee cleanup.

---

## Chapter 18: Modules and packages

### 18.1 Why this matters

A real program is never one file. You split code into **modules** (files) and **packages** (folders of modules), import code written by others, and keep each piece small enough to understand. Import errors (`ModuleNotFoundError`, circular imports, "my file shadows a library") waste hours for beginners. After this chapter you will know exactly how Python finds code, and how to organize your own.

### 18.2 Try it first

You create a file named `random.py` next to your script and write `import random; print(random.randint(1, 6))`. It fails with an error that makes no sense: `AttributeError: module 'random' has no attribute 'randint'`. **What happened?** (Answer in 18.4.)

### 18.3 The idea in plain words

> **Picture: a toolbox with labeled drawers.** A **module** is one drawer: a `.py` file holding related functions and values. A **package** is a cabinet of drawers: a folder of modules. `import` means "go and get that drawer, so I can use what is inside." Python looks for drawers in a fixed list of places, **in order**, and uses the first match.

### 18.4 Step by step

#### Importing

```python
import math                          # get the whole module; use math.sqrt(...)
from math import sqrt, pi            # get specific names; use sqrt(...)
from math import floor as fl         # rename with "as"
import collections.abc               # a submodule of a package

assert math.sqrt(16) == 4.0
assert sqrt(25) == 5.0
assert fl(2.7) == 2
assert round(pi, 2) == 3.14
```

| Style | Use it when |
|---|---|
| `import module` | You want clear origin: `json.loads(...)` tells the reader where `loads` came from. The default choice |
| `from module import name` | A few names, used a lot (`from pathlib import Path`) |
| `import module as short` | A long or conventional name (`import numpy as np`) |
| `from module import *` | **Almost never.** It dumps unknown names into your file and hides where things come from |

**Put imports at the top of the file**, in three groups separated by blank lines: standard library, third-party packages, your own modules. (The tool Ruff can order them for you.)

#### Writing your own module

Any `.py` file is a module. Save this as `greetings.py`:

```python
# greetings.py
GREETING = "Hello"

def hello(name):
    return f"{GREETING}, {name}!"
```

Another file next to it can `import greetings` and call `greetings.hello("Ada")`. The example below does exactly that, using a temporary folder so you can run it as-is:

```python
import importlib
import sys
import tempfile
from pathlib import Path

with tempfile.TemporaryDirectory() as tmp:
    (Path(tmp) / "greetings.py").write_text(
        'GREETING = "Hello"\n\ndef hello(name):\n    return f"{GREETING}, {name}!"\n',
        encoding="utf-8",
    )
    sys.path.insert(0, tmp)                       # tell Python to also look in this folder
    try:
        greetings = importlib.import_module("greetings")
        assert greetings.hello("Ada") == "Hello, Ada!"
        assert greetings.__name__ == "greetings"
    finally:
        sys.path.remove(tmp)
        sys.modules.pop("greetings", None)
```

#### How Python finds a module

When you write `import something`, Python checks, in order:

1. **Already imported?** (`sys.modules`, a cache). If so, it reuses it. **A module runs only once**, the first time it is imported.
2. **Built-in modules** (a few compiled into Python).
3. **Each folder in `sys.path`**, in order: first the folder of the script you ran, then the standard library, then installed packages (`site-packages`).

```python
import sys

assert isinstance(sys.path, list)       # the list of places Python looks, in order
assert all(isinstance(folder, str) for folder in sys.path)
assert "sys" in sys.modules             # modules already imported are cached here
```

**Answer to "Try it first":** the folder of your script is **first** in `sys.path`, so `import random` found *your* `random.py` instead of the real one from the standard library. Your file has no `randint`, hence the error. **Never name your files after standard-library or installed modules** (`random.py`, `json.py`, `test.py`, `email.py`, `typing.py`, `requests.py`). To find which file got imported, print `module.__file__`.

#### `__name__` and `if __name__ == "__main__"`

Every module has a built-in name `__name__`. It is the module's name when imported, and the special string `"__main__"` when the file is run directly (`python file.py`).

```python
# calculator.py
def add(a, b):
    return a + b

def main():
    print(add(2, 3))

if __name__ == "__main__":
    main()          # runs only when you execute this file directly, NOT when it is imported
```

This guard lets a file be **both** a reusable module and a runnable script. Without it, importing the file would run `main()` as a side effect.

#### Packages

A **package** is a folder containing modules, usually with an `__init__.py` file:

```text
shop/
    __init__.py       # runs when you import shop; can re-export names
    prices.py
    cart.py
```

```python
import importlib
import sys
import tempfile
from pathlib import Path

with tempfile.TemporaryDirectory() as tmp:
    pkg = Path(tmp) / "shop"
    pkg.mkdir()
    (pkg / "__init__.py").write_text("from .prices import total\n", encoding="utf-8")
    (pkg / "prices.py").write_text("def total(items):\n    return sum(items)\n", encoding="utf-8")

    sys.path.insert(0, tmp)
    try:
        shop = importlib.import_module("shop")
        assert shop.total([1, 2, 3]) == 6             # re-exported by __init__.py
        assert shop.prices.total([4]) == 4            # the submodule is also reachable
    finally:
        sys.path.remove(tmp)
        for name in [n for n in sys.modules if n == "shop" or n.startswith("shop.")]:
            del sys.modules[name]
```

Inside a package, import siblings with a **relative import** (a leading dot) or an **absolute import** (the full package name):

```python
# fragment, inside shop/cart.py
from .prices import total          # relative: "from the same package"
from shop.prices import total      # absolute: the full path (usually preferred for clarity)
```

Relative imports work only inside a package, not in a script you run directly.

#### A sensible project layout

```text
myproject/
    pyproject.toml            # project metadata and dependencies (Chapter 19)
    README.md
    src/
        myapp/
            __init__.py
            cli.py
            text_tools.py
    tests/
        test_text_tools.py
```

Put your code in a package (`myapp`), tests in `tests/`, and run your program with `python -m myapp.cli` (the `-m` flag runs a module by its package name and sets paths correctly).

#### Circular imports

If `a.py` imports `b.py` and `b.py` imports `a.py`, one of them runs while the other is only half-loaded, and you get confusing `ImportError`/`AttributeError`. Fixes, in order of preference:

1. **Move the shared code** into a third module that both import.
2. **Import inside the function** that needs it (a *late import*).
3. **Redesign** so the dependency goes one way only.

#### Controlling what a module exposes

```python
# fragment
__all__ = ["hello", "GREETING"]       # what "from greetings import *" would give; also documents the public API
```

A name starting with an underscore (`_helper`) signals "internal, not part of the public interface."

#### Useful tools for modules

```python
import math

assert math.__name__ == "math"
assert callable(math.sqrt)
assert "sqrt" in dir(math)               # dir() lists what a module offers
assert math.sqrt.__doc__ is not None     # docstrings: help(math.sqrt) shows them
```

`python -c "import json; print(json.__file__)"` shows where a module lives. `pip list` (or `uv pip list`) shows installed packages.

### 18.5 How to recognize it

- Your file is getting long, and you can name two or three separate topics inside it.
- You copy code between projects.
- `ModuleNotFoundError: No module named 'x'` (not installed, wrong environment, or wrong working directory).
- An import works in one place and fails in another (a path or environment issue).
- "It uses my file instead of the library" (shadowing).

### 18.6 How to think

1. **One module, one topic.** `text_tools.py`, `database.py`, `prompts.py`. Names that say what is inside.
2. **Dependencies point one way.** Low-level modules (utilities) do not import high-level ones (the app). If two modules need each other, extract the shared part.
3. **Public vs. internal.** Name the functions others should use plainly; prefix internal helpers with `_`.
4. **Imports at the top, grouped:** standard library, third-party, your own.
5. **No work at import time** except defining things. Do not connect to a database or call an API when a module is imported. Put such work in functions.
6. **When an import fails,** ask: Is it installed (*in this environment*)? Is the file name right? Is the folder on `sys.path`? Did my own file shadow it?

### 18.7 Tips, tricks, and memory hooks

- **"`import x` for clarity, `from x import y` for a few names."**
- **"Never `import *`."**
- **"Never name a file like a library."**
- **"A module runs once, when first imported."**
- **"Guard scripts with `if __name__ == '__main__':`."**
- **"The script's folder comes first on `sys.path`."**
- **Run packages with `python -m package.module`.**
- **`print(module.__file__)`** shows which file was imported.
- **Keep `__init__.py` small.** Re-export the public names and nothing heavy.
- **Heavy imports slow startup.** Importing a big library inside a rarely used function can help (a late import), but do it deliberately.

### 18.8 Traps and debugging

| Symptom | Likely cause | Fix |
|---|---|---|
| `ModuleNotFoundError: No module named 'requests'` | not installed in *this* environment | install in the active environment (Chapter 19) |
| `AttributeError: module 'x' has no attribute 'y'` | your own `x.py` shadows the library, or a circular import | rename your file; print `x.__file__` |
| `ImportError: cannot import name` | circular import, or the name does not exist | restructure; check the spelling |
| Import works in the IDE but not in the terminal | different working directory or interpreter | print `sys.executable` and `Path.cwd()` |
| Code runs twice or at import | no `__main__` guard | add the guard |
| `ImportError: attempted relative import with no known parent package` | ran a package file directly | run with `python -m package.module` |
| Changes to a module not picked up | already imported (cached) | restart the program (or `importlib.reload` in the REPL) |

### 18.9 Logic-building drills

**Drill 1: Predict.** A module `config.py` contains `print("loading")` and `VALUE = 5`. Another file runs `import config`, `import config`, then `from config import VALUE`. How many times is `"loading"` printed? *Answer:* once. The module runs only the first time, and later imports reuse the cached module.

**Drill 2: Where is the bug?** `tools.py` contains `from app import settings`, and `app.py` contains `from tools import helper`. Running `python app.py` fails. *Answer:* a circular import. Move what both need into a third module, or import inside the function.

**Drill 3: Fix the layout.** A 600-line `main.py` has functions for reading files, cleaning text, calling an API, and printing a report. Propose modules. *Answer (one reasonable split):* `files.py` (reading/writing), `cleaning.py` (text cleanup), `api.py` (the API calls), `report.py` (formatting), and a small `main.py` that wires them together under `if __name__ == "__main__"`.

**Drill 4: Write** a tiny package in a temporary folder with a module `stats_tools.py` containing `mean(nums)` and `median(nums)`, import it with `importlib`, and test it.

```python
import importlib
import sys
import tempfile
from pathlib import Path

source = '''
def mean(nums):
    return sum(nums) / len(nums)

def median(nums):
    s = sorted(nums)
    mid = len(s) // 2
    return s[mid] if len(s) % 2 else (s[mid - 1] + s[mid]) / 2
'''

with tempfile.TemporaryDirectory() as tmp:
    (Path(tmp) / "stats_tools.py").write_text(source, encoding="utf-8")
    sys.path.insert(0, tmp)
    try:
        stats_tools = importlib.import_module("stats_tools")
        assert stats_tools.mean([1, 2, 3, 4]) == 2.5
        assert stats_tools.median([3, 1, 2]) == 2
        assert stats_tools.median([1, 2, 3, 4]) == 2.5
    finally:
        sys.path.remove(tmp)
        sys.modules.pop("stats_tools", None)
```

### 18.10 Exercises

1. Create `text_tools.py` with `clean(text)` and `word_count(text)`, plus a `main()` guarded by `__main__`. Import it from another file.
2. Explain why `from module import *` is discouraged.
3. Draw the layout of a small project with a package, tests, and a `pyproject.toml`.
4. Why does `python -m pkg.module` succeed where `python pkg/module.py` fails, when the module uses a relative import?
5. List three ways to resolve a circular import.
6. How do you find out *which* file Python imported for `import yaml`?

*Answers.* (4) With `-m`, Python knows the module belongs to the package `pkg`, so relative imports resolve. Running the file directly makes it the top-level script with no parent package. (6) `import yaml; print(yaml.__file__)`.

### 18.11 Interview questions

**Q: What is the difference between a module and a package?**
A module is a single Python file. A package is a directory of modules (traditionally with an `__init__.py`) that can contain subpackages.

**Q: What does `if __name__ == "__main__":` do?**
It runs the block only when the file is executed directly, not when it is imported, letting a file serve as both a script and a library.

**Q: How does Python find modules?**
It checks `sys.modules` (the cache), then built-ins, then each directory in `sys.path` in order (the script's directory, the standard library, `site-packages`, and others).

**Q: What is a circular import and how do you fix it?**
Two modules importing each other, leaving one partially initialized. Extract shared code into another module, import lazily inside functions, or restructure so dependencies point one way.

**Q: What is the difference between relative and absolute imports?**
Relative imports use dots to refer to the current package (`from .utils import x`). Absolute imports use the full package path (`from myapp.utils import x`). Absolute imports are generally clearer.

**Q: Why is `from module import *` considered bad practice?**
It pollutes the namespace, hides where names come from, and can silently overwrite existing names.

### 18.12 AI engineering corner

- **Real AI projects are multiple modules:** `prompts.py` (templates), `llm.py` (the provider wrapper), `retrieval.py`, `tools.py`, `evals.py`. A clean split lets you swap a provider or test one piece alone.
- **No work at import time.** Don't create an API client or read a secret when a module is imported. Create it in a function (or a factory), so tests can import the module without credentials.
- **The "shadowing" bug appears with AI libraries too:** a file named `openai.py`, `anthropic.py`, `langchain.py`, or `test.py` in your project breaks imports in baffling ways.
- **Dependency direction:** your app imports an `llm` module that wraps the provider. The rest of your code never imports the provider's SDK directly. Switching providers then touches one file.
- **Entry points:** `python -m myapp.cli` or an API server module, started the same way in development and production.

### 18.13 Recap

- A **module** is a file. A **package** is a folder of modules. `import` fetches them.
- Python searches the cache, built-ins, then `sys.path` in order, with **your script's folder first**. A module runs **once**.
- Don't name files like libraries. Never `import *`.
- `if __name__ == "__main__":` makes a file both reusable and runnable.
- Organize by topic, keep dependencies one-directional, avoid work at import time.
- Failing imports: wrong environment, wrong path, shadowing, or circular imports.

---

## Chapter 19: Virtual environments and `uv`

### 19.1 Why this matters

Your computer has one Python, but your projects need *different* versions of the libraries they use. Project A needs `httpx` 0.24, project B needs 0.27. If everything is installed in one shared place, upgrading for one project breaks the other. A **virtual environment** gives each project its own private set of installed packages. It is also how you make a project **reproducible**: someone else (or a server) can rebuild exactly the same setup. Every professional Python project uses one.

### 19.2 Try it first

You install a library with `pip install somelibrary`, and then your script fails with `ModuleNotFoundError: No module named 'somelibrary'`. You are sure you installed it. Give **three** possible reasons. (Answer in 19.4.)

### 19.3 The idea in plain words

> **Picture: a separate toolbox for each job.** Instead of one giant shared toolbox where every project's tools are mixed up, each project gets its own small toolbox (`.venv`). You open the box for the project you are working on. Tools in one box never interfere with another.

A virtual environment is just a **folder** (conventionally named `.venv`) that contains:

- a copy of (or link to) a Python interpreter, and
- a `site-packages` folder where *this project's* libraries are installed.

When the environment is **active** (or when you run commands through `uv run`), Python and `pip` use that folder instead of the global one.

### 19.4 Step by step

#### The classic way: `venv` and `pip`

```text
python -m venv .venv                    # create the environment (a folder named .venv)

# activate it:
.venv\Scripts\Activate.ps1              # Windows PowerShell
.venv\Scripts\activate.bat              # Windows cmd
source .venv/bin/activate               # macOS / Linux / WSL

python -m pip install requests          # install into THIS environment
python -m pip list                      # what is installed here
python -m pip freeze > requirements.txt # record exact versions
python -m pip install -r requirements.txt   # recreate it elsewhere
deactivate                              # leave the environment
```

**Always use `python -m pip`**, not bare `pip`. It guarantees that the `pip` belongs to the *same* Python you are running.

**Answer to "Try it first":** (1) You installed into a *different* Python than the one running your script (the classic mix-up: `pip` and `python` point to different installs). (2) The environment was not activated when you installed or when you ran. (3) Your editor uses another interpreter than your terminal. (4) A typo in the package name or import name (they differ sometimes: you `pip install pyyaml` but `import yaml`). (5) A file in your folder shadows the library (Chapter 18). **Debug:** print `sys.executable` to see which Python is running.

```python
import sys

in_venv = sys.prefix != sys.base_prefix        # True inside a virtual environment
assert isinstance(sys.executable, str)
print("python:", sys.executable)
print("in a venv:", in_venv)
```

#### The modern way: `uv`

[`uv`](https://docs.astral.sh/uv/) is a fast, all-in-one tool that creates environments, installs packages, manages Python versions, and keeps a lock file, replacing `venv`, `pip`, and several others. You do not need to activate anything: `uv run` uses the project's environment automatically.

```text
uv init my-project              # create a project: pyproject.toml, a starter file, .python-version
cd my-project

uv add httpx pydantic           # add dependencies (installs them and records them in pyproject.toml)
uv add --dev pytest ruff        # add development-only tools
uv remove httpx                 # remove one

uv run python main.py           # run a script inside the project's environment
uv run pytest                   # run a tool inside it
uv run ruff check .

uv sync                         # make the environment exactly match pyproject.toml / uv.lock
uv lock                         # (re)write uv.lock (exact versions of everything)

uv python install 3.12          # install a Python version
uv venv                         # create just a .venv (if you want the classic style)
uv pip install requests         # a pip-compatible interface, much faster
```

**What the files mean:**

| File | Purpose | Commit to Git? |
|---|---|---|
| `pyproject.toml` | Your project's name, Python version, and **direct** dependencies | Yes |
| `uv.lock` | The **exact** versions of every package, including indirect ones | Yes (for applications) |
| `.python-version` | Which Python version the project uses | Yes |
| `.venv/` | The installed packages | **No** (add to `.gitignore`) |

A minimal `pyproject.toml`:

```toml
[project]
name = "my-project"
version = "0.1.0"
requires-python = ">=3.12"
dependencies = [
    "httpx>=0.27",
    "pydantic>=2",
]

[dependency-groups]
dev = ["pytest", "ruff"]
```

You can read it with the standard library:

```python
import tomllib

text = '''
[project]
name = "my-project"
requires-python = ">=3.12"
dependencies = ["httpx>=0.27", "pydantic>=2"]
'''
project = tomllib.loads(text)["project"]
assert project["name"] == "my-project"
assert project["dependencies"] == ["httpx>=0.27", "pydantic>=2"]
```

#### How version numbers work

A version like `2.7.1` is *major.minor.patch*. In `pyproject.toml`:

| Written as | Meaning |
|---|---|
| `httpx>=0.27` | at least 0.27 (anything newer allowed) |
| `httpx>=0.27,<1` | at least 0.27 but below 1.0 |
| `httpx==0.27.2` | exactly this version |
| `httpx~=0.27.0` | compatible release: `>=0.27.0, <0.28` |

`pyproject.toml` says what you *accept*. The **lock file** records what you *got*, so everyone, including your server, installs exactly the same versions.

#### Secrets and configuration: environment variables

API keys must not appear in your code or in Git. Put them in **environment variables**:

```python
import os

assert os.environ.get("SURELY_NOT_SET_12345") is None
assert os.getenv("SURELY_NOT_SET_12345", "fallback") == "fallback"

os.environ["DEMO_TOKEN"] = "abc"                       # set one (only for this process)
assert os.environ["DEMO_TOKEN"] == "abc"
assert int(os.getenv("DEMO_RETRIES", "3")) == 3        # environment values are ALWAYS strings: convert them
del os.environ["DEMO_TOKEN"]

def require_env(name):
    value = os.environ.get(name)
    if not value:
        raise RuntimeError(f"missing required environment variable: {name}")
    return value
```

For local development, keep keys in a **`.env` file** (listed in `.gitignore`) and load it when you run: with `uv run --env-file .env python main.py`, or with the `python-dotenv` library. Read configuration **once, at startup**, fail early with a clear message if something is missing, and pass values into functions. (In Book P2, Pydantic settings do this for you.)

#### Good hygiene

- **One environment per project.** Never install project libraries into the global Python.
- **Commit `pyproject.toml` and the lock file. Never commit `.venv` or `.env`.**
- **Pin what matters.** Use the lock file for reproducibility. Upgrade deliberately.
- **Keep dependencies few.** Every package is code you trust and must update. Check the name carefully, because *typosquatting* (a malicious package with a name close to a popular one) is a real attack. Prefer well-known, maintained packages.
- **Separate dev tools** (`pytest`, `ruff`, `mypy`) from runtime dependencies.
- **Check for known vulnerabilities** with tools like `pip-audit`.
- **Document how to run the project** in the README: `uv sync` then `uv run ...`.

### 19.5 How to recognize it

- You are starting any project that uses a third-party library.
- "It works on my machine" problems.
- `ModuleNotFoundError` after installing.
- Two projects need conflicting versions.
- You are handing the project to someone else, or deploying it.

### 19.6 How to think

1. **Every project gets an environment.** Create it first, before installing anything.
2. **Know which Python is running.** When something is odd, print `sys.executable` and `sys.path`.
3. **Install through the tool for that project** (`uv add` / `python -m pip` with the environment active), never a global `pip`.
4. **Declare, then lock.** Dependencies in `pyproject.toml`, exact versions in the lock file.
5. **Treat secrets as configuration, not code.** Environment variables or a secrets manager. Never in Git.
6. **Make setup a two-command job** that a stranger can follow from the README.

### 19.7 Tips, tricks, and memory hooks

- **"One project, one toolbox."**
- **"`python -m pip`, not `pip`."**
- **"`pyproject.toml` says what I accept; the lock file says what I got."**
- **"`.venv` and `.env` never go in Git."**
- **"Environment variables are always strings."**
- **"If an import fails, print `sys.executable`."**
- `uv run <command>` removes the need to remember activation.
- A `.gitignore` for Python projects should include `.venv/`, `__pycache__/`, `.env`.
- Set your editor's interpreter to the project's `.venv` so it understands your imports.
- **Rotate a key immediately** if it was ever committed or shared. Deleting the commit is not enough.

### 19.8 Traps and debugging

- **Installing globally by accident** (no environment active).
- **Different interpreters** in terminal and editor.
- **Forgetting to activate** (with the classic way).
- **Committing `.venv`** (huge) or **`.env`** (a security leak).
- **No lock file**, so a fresh install later gets newer versions and breaks.
- **`pip install` of a package name that is not the import name.**
- **Mixing `conda`, `pip`, and system Python** without knowing which is active.
- **Treating environment variables as numbers or booleans:** `"false"` is a non-empty string and therefore truthy. Parse explicitly.

```python
import os

os.environ["DEMO_DEBUG"] = "false"
assert bool(os.environ["DEMO_DEBUG"]) is True                       # the trap
is_debug = os.environ["DEMO_DEBUG"].lower() in ("1", "true", "yes")   # the correct way to parse a flag
assert is_debug is False
del os.environ["DEMO_DEBUG"]
```

### 19.9 Logic-building drills

**Drill 1: Diagnose.** After `pip install pandas`, `python -c "import pandas"` fails, but `python3 -c "import pandas"` works. *Answer:* `python` and `python3` are different interpreters, and `pip` installed into `python3`'s. Use `python -m pip install pandas` so the installer and the interpreter match.

**Drill 2: Decide.** For each, say whether it belongs in Git: `pyproject.toml`, `uv.lock`, `.venv/`, `.env`, `README.md`, `__pycache__/`, `data/raw_customers.csv` (contains personal data). *Answer:* yes, yes, no, no, yes, no, no (keep personal data out of Git).

**Drill 3: Write** `get_setting(name, default=None, cast=str)` that reads an environment variable and converts it, raising a clear error when the value is missing and no default is given.

```python
import os

def get_setting(name, default=None, cast=str):
    raw = os.environ.get(name)
    if raw is None:
        if default is None:
            raise RuntimeError(f"missing environment variable: {name}")
        return default
    try:
        return cast(raw)
    except ValueError as exc:
        raise RuntimeError(f"{name} has an invalid value: {raw!r}") from exc

os.environ["DEMO_RETRIES"] = "5"
assert get_setting("DEMO_RETRIES", cast=int) == 5
assert get_setting("DEMO_TIMEOUT", default=30, cast=int) == 30
try:
    get_setting("DEMO_MISSING_SETTING")
except RuntimeError:
    pass
del os.environ["DEMO_RETRIES"]
```

**Drill 4: Write the README setup section** for a project using `uv` that a new teammate can follow. *Answer:* "1. Install uv. 2. `uv sync`. 3. Copy `.env.example` to `.env` and fill in your keys. 4. `uv run pytest`. 5. `uv run python -m myapp`."

### 19.10 Exercises

1. Create a new project with `uv init`, add `httpx`, add `pytest` as a dev dependency, and run a test with `uv run pytest`.
2. Write a `.gitignore` for a Python project.
3. Write `.env.example` for a project that needs `API_KEY`, `MODEL_NAME`, and `MAX_RETRIES`, and explain why this file *is* committed while `.env` is not.
4. Parse `DEBUG` from the environment as a boolean (`"1"`, `"true"`, `"yes"` → `True`).
5. Explain the difference between `pyproject.toml` and `uv.lock`.
6. Explain what you would check if a colleague says "it works on my machine."

*Answers.* (3) `.env.example` documents which variables are needed (with fake values) and is safe to commit. (4) `os.getenv("DEBUG", "").lower() in {"1", "true", "yes"}`. (6) Python version, installed package versions (lock file), operating system, environment variables, working directory, and whether the data/config files exist.

### 19.11 Interview questions

**Q: What is a virtual environment and why use one?**
An isolated Python environment with its own installed packages. It prevents version conflicts between projects and makes setups reproducible.

**Q: What is the difference between `pip freeze`/`requirements.txt` and `pyproject.toml` with a lock file?**
`requirements.txt` is a flat list of pinned packages. `pyproject.toml` declares project metadata and direct dependency ranges, while a lock file pins the full resolved tree. Together they separate intent from exact installed versions.

**Q: How do you manage secrets in a Python application?**
Keep them out of source control. Load them from environment variables (or a secret manager) at startup, validate that they exist, and never log them. Use a `.env` file locally, ignored by Git.

**Q: Why use `python -m pip`?**
It ensures `pip` is run by the same interpreter you intend to use, avoiding installing into the wrong Python.

**Q: What is dependency pinning and why does it matter?**
Fixing exact versions so builds are reproducible. Unpinned dependencies can change under you and break the app or introduce vulnerabilities.

**Q: What is typosquatting in package registries?**
Publishing a malicious package with a name similar to a popular one, hoping people mistype the name. Check package names and maintainers before installing.

### 19.12 AI engineering corner

- **AI libraries move fast and break things.** Frameworks change APIs between versions. A lock file keeps your agent working next month.
- **Heavy dependencies:** machine learning packages can be hundreds of MB. Keep them in the projects that need them, and separate dev tools from runtime requirements so your deployed image stays small.
- **API keys are the crown jewels.** A leaked key means someone else spends your money. Load keys from the environment, rotate them if exposed, set spending limits on the provider's dashboard, and never print them in logs or paste them into prompts.
- **`.env.example` + `get_setting`** (above) give a clear failure at startup, not a mysterious `401` after the app is running.
- **Reproducible evaluations:** record the model name, library versions, and prompt version with every evaluation run. The lock file covers the libraries.
- **Containers (Book P3, Docker)** build on this: the environment you define here is what goes into the image.

### 19.13 Recap

- A virtual environment is **a private toolbox per project**. Create one before installing anything.
- Classic: `python -m venv .venv`, activate, `python -m pip install ...`. Modern: `uv init`, `uv add`, `uv run`, `uv sync`.
- `pyproject.toml` = what you accept. **Lock file** = exactly what you got. Commit both. **Never commit `.venv` or `.env`.**
- Secrets live in environment variables. They are strings: convert and validate them.
- When imports fail, print `sys.executable`.
- Fewer, trusted dependencies. Check names for typosquatting.

---

## Chapter 20: A tour of the standard library

### 20.1 Why this matters

Python's slogan is "batteries included": the standard library already contains tools for dates, math, randomness, command-line programs, logging, hashing, and much more. Before you install a package or write something yourself, **check whether Python already has it.** Knowing what exists is a large part of being productive, and many interview problems quietly depend on these modules.

### 20.2 Try it first

For each task, name the standard-library module you would use. Don't search.

1. Count how often each word appears.
2. Measure how long a function takes.
3. Pick 5 random questions from a list, reproducibly.
4. Read command-line options like `--limit 10`.
5. Compute a SHA-256 fingerprint of some text.
6. Record what your program is doing, with severity levels.
7. Add up money amounts exactly, with no float error.

*Answers:* `collections.Counter`; `time.perf_counter` or `timeit`; `random` with a seed; `argparse`; `hashlib`; `logging`; `decimal`.

### 20.3 The idea in plain words

> **Picture: a well-stocked hardware store.** The standard library is the shop around the corner that already stocks most of the tools you need. You do not need to make a screw. You need to know which aisle to walk to.

You do not memorize it. You learn **the map** (this chapter) and then use `help()`, `dir()`, and the [official library reference](https://docs.python.org/3/library/) when you need details.

### 20.4 The map (what lives where)

| Need | Module(s) |
|---|---|
| Counting, grouping, queues | `collections` (`Counter`, `defaultdict`, `deque`, `namedtuple`) |
| Loops and combinatorics | `itertools` |
| Higher-order helpers, caching | `functools` (`cache`, `partial`, `reduce`) |
| Math | `math`, `statistics`, `random`, `decimal`, `fractions` |
| Heaps and sorted insertion | `heapq`, `bisect` |
| Text | `string`, `textwrap`, `re` (Chapter 21), `difflib` |
| Dates and times | `datetime`, `zoneinfo`, `time` (Chapter 22) |
| Files and paths | `pathlib`, `shutil`, `tempfile`, `glob` |
| Data formats | `json`, `csv`, `tomllib`, `pickle`, `sqlite3`, `zipfile` |
| System and environment | `os`, `sys`, `subprocess`, `platform` |
| Command-line programs | `argparse` |
| Logging and debugging | `logging`, `pdb`, `traceback`, `timeit`, `cProfile` |
| Security and encoding | `hashlib`, `secrets`, `hmac`, `base64`, `uuid` |
| Networking and the web | `urllib`, `http`, `socket` (use `httpx`/`requests` for real work) |
| Concurrency | `threading`, `multiprocessing`, `concurrent.futures`, `asyncio` (Book P3) |
| Structure and types | `dataclasses`, `enum`, `typing`, `abc` (Book P2) |
| Testing | `unittest`, `doctest` (and `pytest`, third party) |

Below are worked examples of the modules you will use most.

#### `collections`, `itertools`, `functools` (recap)

```python
from collections import Counter, defaultdict, deque
from functools import cache, partial, reduce

assert Counter("banana").most_common(1) == [("a", 3)]
assert deque([1, 2, 3], maxlen=2) == deque([2, 3], maxlen=2)

by_len = defaultdict(list)
for w in ["a", "bb", "cc"]:
    by_len[len(w)].append(w)
assert dict(by_len) == {1: ["a"], 2: ["bb", "cc"]}

assert reduce(lambda a, b: a * b, [1, 2, 3, 4]) == 24
assert partial(int, base=2)("101") == 5

@cache
def slow_square(n):
    return n * n
assert slow_square(9) == 81
```

#### `math`

```python
import math

assert math.ceil(2.1) == 3 and math.floor(-2.1) == -3
assert math.isqrt(17) == 4                     # exact integer square root
assert math.gcd(12, 18) == 6 and math.lcm(4, 6) == 12
assert math.comb(5, 2) == 10 and math.factorial(5) == 120
assert math.prod([1, 2, 3, 4]) == 24
assert math.hypot(3, 4) == 5.0
assert math.log2(8) == 3.0
assert math.isclose(0.1 + 0.2, 0.3)
assert math.inf > 10 ** 100
```

#### `statistics`

```python
import statistics as st

assert st.mean([1, 2, 3, 4]) == 2.5
assert st.median([3, 1, 2]) == 2
assert st.median([1, 2, 3, 4]) == 2.5
assert st.mode([1, 2, 2, 3]) == 2
assert st.pstdev([2, 4, 4, 4, 5, 5, 7, 9]) == 2.0       # population standard deviation
assert round(st.stdev([2, 4, 4, 4, 5, 5, 7, 9]), 3) == 2.138   # sample standard deviation
```

#### `random`: randomness, and *reproducible* randomness

```python
import random

rng = random.Random(7)                          # your own generator with a seed
a = rng.sample(range(100), 5)
b = random.Random(7).sample(range(100), 5)
assert a == b and len(set(a)) == 5              # same seed -> same results; sample has no repeats

items = ["x", "y", "z"]
assert random.choice(items) in items
shuffled = items[:]
random.shuffle(shuffled)                        # shuffles IN PLACE
assert sorted(shuffled) == sorted(items)
assert 1 <= random.randint(1, 6) <= 6           # both ends included
assert 0.0 <= random.random() < 1.0
```

**Use a seed when you need reproducibility** (tests, experiments, evaluation sets). For anything security-related (tokens, passwords), `random` is **not** safe. Use `secrets`.

#### `decimal` and `fractions`: exact arithmetic

```python
from decimal import Decimal
from fractions import Fraction

assert 0.1 + 0.2 != 0.3                                       # floats
assert Decimal("0.1") + Decimal("0.2") == Decimal("0.3")      # exact decimals (build from STRINGS)
assert Decimal("19.99") * 3 == Decimal("59.97")
assert Fraction(1, 3) + Fraction(1, 6) == Fraction(1, 2)
```

Use `Decimal` for money. Always build it from a **string** (`Decimal("0.1")`), not a float.

#### `os`, `sys`, and `argparse`

```python
import argparse
import os
import sys

assert isinstance(os.getcwd(), str)
assert sys.version_info >= (3, 10)
assert isinstance(sys.argv, list)               # the command-line arguments; argv[0] is the script name

parser = argparse.ArgumentParser(description="Greet someone")
parser.add_argument("name")                                # a required positional argument
parser.add_argument("--times", type=int, default=1)        # an option with a default
parser.add_argument("--shout", action="store_true")        # a flag
args = parser.parse_args(["Ada", "--times", "2", "--shout"])
assert (args.name, args.times, args.shout) == ("Ada", 2, True)
```

In a real script you call `parser.parse_args()` with no list, and Python reads `sys.argv`. `argparse` also writes `--help` for you.

#### `logging`: the right way to record what happens

`print` is fine for learning. Real programs use `logging`, which adds levels, timestamps, and destinations without changing your code:

```python
import io
import logging

stream = io.StringIO()                              # we capture the output so we can check it
logger = logging.getLogger("demo")
logger.setLevel(logging.INFO)
handler = logging.StreamHandler(stream)
handler.setFormatter(logging.Formatter("%(levelname)s:%(name)s:%(message)s"))
logger.addHandler(handler)

logger.info("started %s", "job-1")                  # lazy formatting: pass values as arguments
logger.debug("this is hidden (below INFO)")
logger.warning("careful")
assert stream.getvalue() == "INFO:demo:started job-1\nWARNING:demo:careful\n"

logger.removeHandler(handler)
```

| Level | Use for |
|---|---|
| `DEBUG` | detailed diagnostic information |
| `INFO` | normal milestones ("job started", "processed 100 items") |
| `WARNING` | something unexpected, but the program continues |
| `ERROR` | an operation failed |
| `CRITICAL` | the program may not be able to continue |

In real programs, call `logging.basicConfig(level=logging.INFO, format="...")` once at startup, and use `logger = logging.getLogger(__name__)` at the top of every module. Inside an `except` block, `logger.exception("what failed")` records the message **with the traceback**. Never log secrets or personal data.

#### `time` and `timeit`: measuring speed

```python
import time
import timeit

start = time.perf_counter()                 # the right clock for measuring durations
total = sum(range(100_000))
elapsed = time.perf_counter() - start
assert elapsed >= 0

seconds = timeit.timeit("sum(range(100))", number=1000)     # runs the code 1000 times
assert seconds >= 0
```

Measure before you optimize. (`time.time()` is the wall clock, for timestamps. It can jump if the system clock changes.)

#### `hashlib`, `secrets`, `uuid`, `base64`

```python
import base64
import hashlib
import secrets
import uuid

digest = hashlib.sha256("hello".encode("utf-8")).hexdigest()       # hash BYTES, not text
assert len(digest) == 64
assert hashlib.sha256(b"abc").hexdigest().startswith("ba7816bf")
assert hashlib.sha256(b"hello").hexdigest() == digest              # same input -> same hash

assert len(secrets.token_hex(16)) == 32                           # secure random token
assert len(str(uuid.uuid4())) == 36                               # a unique id
assert base64.b64encode(b"hi").decode() == "aGk="
assert base64.b64decode("aGk=") == b"hi"
```

Hashes fingerprint data (cache keys, deduplication, change detection). **`hashlib` is not password storage.** Real password handling needs a slow, salted algorithm (bcrypt, argon2). `base64` is **encoding**, not encryption: anyone can decode it.

#### `enum`: a fixed set of named choices

```python
from enum import Enum

class Role(Enum):
    SYSTEM = "system"
    USER = "user"
    ASSISTANT = "assistant"

assert Role("user") is Role.USER
assert Role.ASSISTANT.value == "assistant"
assert [r.name for r in Role] == ["SYSTEM", "USER", "ASSISTANT"]
try:
    Role("robot")
except ValueError:
    pass                          # not one of the allowed values
```

An `Enum` stops typos (`"asistant"`) by giving each allowed value a name and rejecting everything else.

#### `textwrap`, `string`, `urllib.parse`

```python
import string
import textwrap
from urllib.parse import parse_qs, quote, urlparse

prompt = textwrap.dedent("""\
    You are a helpful assistant.
    Answer briefly.
""")
assert prompt == "You are a helpful assistant.\nAnswer briefly.\n"       # removes the common indentation
assert textwrap.shorten("Hello wonderful world", width=15, placeholder="...") == "Hello..."
assert string.ascii_lowercase.startswith("abc") and string.digits == "0123456789"

url = urlparse("https://example.com/a/b?q=1&x=2")
assert (url.scheme, url.netloc, url.path) == ("https", "example.com", "/a/b")
assert parse_qs(url.query) == {"q": ["1"], "x": ["2"]}
assert quote("a b&c") == "a%20b%26c"
```

#### `subprocess` (run other programs)

```python
# fragment
import subprocess
result = subprocess.run(["python", "--version"], capture_output=True, text=True, check=True)
print(result.stdout)
```

Pass the command as a **list**, not a single string with `shell=True`. With `shell=True`, any untrusted text in the command can inject extra commands (a serious security hole).

#### `copy`, `heapq`, `bisect` (recap)

```python
import bisect
import copy
import heapq

assert copy.deepcopy([[1], [2]]) == [[1], [2]]
h = [5, 1, 4]
heapq.heapify(h)
assert heapq.heappop(h) == 1
assert bisect.bisect_left([1, 3, 5], 4) == 2
```

#### Also worth knowing exists

`sqlite3` (a full SQL database in one file, no server), `zipfile` / `gzip` / `shutil.make_archive` (compression), `pprint` (readable printing of nested data), `difflib` (find differences between texts), `unittest` and `doctest` (testing), `traceback` (format errors), `pdb` (the debugger: `breakpoint()`), `platform`, `getpass` (read a password without echoing), `warnings`, `contextlib`, `abc`, `dataclasses`, `typing`, `asyncio`, `threading`, `concurrent.futures`.

### 20.5 How to recognize it

Before you write "a helper that…" or install a package, ask: **does Python have it?** The map in 20.4 answers most of the time. Signals:

- You are writing a loop to count, group, or cycle: `collections`, `itertools`.
- You are writing a date calculation: `datetime`.
- You are writing text-wrapping, parsing, or path-joining code: `textwrap`, `re`, `urllib.parse`, `pathlib`.
- You are using `print` for status messages in a long-running program: `logging`.
- You are checking `sys.argv[1]` by hand: `argparse`.
- You are using floats for money: `decimal`.

### 20.6 How to think

1. **Search the standard library first.** The official docs have a search box, and `help("modules")` lists what is installed.
2. **Read the docstring and the examples** before the signature: `help(thing)`.
3. **Prefer a standard-library solution** over a third-party one if it does the job. Fewer dependencies mean fewer problems.
4. **Know the traps of each tool** (see below), because the library will not warn you.
5. **Use the right tool for the *kind* of work:** `perf_counter` for durations, `secrets` for secrets, `Decimal` for money, `logging` for records.

### 20.7 Tips, tricks, and memory hooks

- **"Does Python already have it?"**
- **"`secrets` for secrets, `random` for games and experiments."**
- **"`Decimal` from strings."**
- **"`perf_counter` for timing."**
- **"Logging, not printing, in real programs."**
- **"List of arguments, never `shell=True` with untrusted text."**
- **"`hashlib` is fingerprints, not passwords."**
- **"`base64` is not encryption."**
- **Use `help()`, `dir()`, and `type()` constantly** in the REPL to explore.
- **`import this`** prints "The Zen of Python", the design principles of the language.

### 20.8 Traps and debugging

- **Seeding the global `random`** in a library affects everything else. Use your own `random.Random(seed)`.
- **Using `random` for tokens or passwords.** Predictable. Use `secrets`.
- **`Decimal(0.1)`** (from a float) carries the float's error. Use `Decimal("0.1")`.
- **`time.time()` for measuring durations.** Use `perf_counter`.
- **`hashlib.sha256("text")`** raises `TypeError`. Encode to bytes first.
- **`logging` configured twice** produces duplicate lines. Configure once, at startup.
- **`logger.info(f"...")`** formats the string even when the level is off. Prefer `logger.info("... %s", value)`.
- **`subprocess` with `shell=True` and user text.**
- **`os.environ` values are strings.**
- **`argparse` types:** `--times 2` is the string `"2"` unless you set `type=int`.
- **`copy`/`pickle` of untrusted data.** Never unpickle data you did not create.

### 20.9 Logic-building drills

**Drill 1: Which module?** For each, name the tool: (a) split a URL into parts; (b) make a hash to detect whether a document changed; (c) a unique id for a new record; (d) the median response time from a list; (e) a safe random API token; (f) wrap a long string for display.

*Answers:* (a) `urllib.parse.urlparse`; (b) `hashlib.sha256`; (c) `uuid.uuid4`; (d) `statistics.median`; (e) `secrets.token_urlsafe`; (f) `textwrap.fill`/`shorten`.

**Drill 2: Fix the problems.**

```python
# fragment
import random
token = "".join(random.choice("abcdef0123456789") for _ in range(32))
total = 0.10 + 0.20
print("elapsed", time.time() - start)
```

*Answers:* use `secrets.token_hex(16)` for the token (`random` is predictable); use `Decimal("0.10") + Decimal("0.20")` if exactness matters (for example, money); use `time.perf_counter()` for durations.

**Drill 3: Write** (with tests):

```python
import hashlib
import json
import logging
import time
from collections import Counter


def fingerprint(obj):
    """A stable hash of a JSON-serializable object, independent of key order."""
    canonical = json.dumps(obj, sort_keys=True, separators=(",", ":"), ensure_ascii=False)
    return hashlib.sha256(canonical.encode("utf-8")).hexdigest()


def timed(func, *args):
    """Return (result, seconds)."""
    start = time.perf_counter()
    result = func(*args)
    return result, time.perf_counter() - start


def top_n_words(text, n):
    words = [w.strip(".,!?;:").lower() for w in text.split()]
    return Counter(w for w in words if w).most_common(n)


assert fingerprint({"a": 1, "b": [1, 2]}) == fingerprint({"b": [1, 2], "a": 1})
assert fingerprint({"a": 1}) != fingerprint({"a": 2})

value, seconds = timed(sum, range(1000))
assert value == 499500 and seconds >= 0

assert top_n_words("the cat, the dog. The end!", 1) == [("the", 3)]
```

### 20.10 Exercises

1. Write a small command-line tool with `argparse`: `wordcount.py FILE --top 5` that prints the 5 most common words.
2. Write `make_id(prefix)` returning `prefix + "_" + 8 random hex characters` using `secrets`.
3. Use `statistics` to compute the mean, median, and standard deviation of a list of response times, and say which is most affected by one extreme value.
4. Use `Decimal` to add up `["19.99", "5.01", "0.10"]` exactly.
5. Set up `logging` in a script so messages show the time, level, and module name.
6. Use `textwrap.dedent` to write a multi-line prompt template inside an indented function.
7. Explain why `base64` does not protect secrets.

*Answers.* (2) `f"{prefix}_{secrets.token_hex(4)}"`. (3) The mean and standard deviation are pulled by outliers. The median barely moves. (4) `sum(Decimal(s) for s in [...]) == Decimal("25.10")`. (5) `logging.basicConfig(level=logging.INFO, format="%(asctime)s %(levelname)s %(name)s: %(message)s")`.

### 20.11 Interview questions

**Q: What is the difference between `random` and `secrets`?**
`random` is a fast pseudo-random generator, predictable if you know its state, so it must not be used for security. `secrets` uses the operating system's cryptographically secure source and is designed for tokens, passwords, and keys.

**Q: Why use `logging` instead of `print`?**
Levels, timestamps, formatting, destinations (files, services), and the ability to configure verbosity without changing code. It also supports structured context and logging exceptions with tracebacks.

**Q: Why use `Decimal` for money?**
Binary floats cannot represent most decimal fractions exactly, so errors accumulate. `Decimal` performs exact decimal arithmetic.

**Q: What is the difference between `time.time()` and `time.perf_counter()`?**
`time.time()` is the wall-clock time (for timestamps) and can change if the system clock is adjusted. `perf_counter()` is a high-resolution monotonic clock meant for measuring durations.

**Q: How do you run an external command safely from Python?**
`subprocess.run([...], check=True, capture_output=True, text=True)` with the command as a list, avoiding `shell=True` with untrusted input.

**Q: What does hashing do, and is it encryption?**
A hash function maps data to a fixed-size fingerprint, one way, with the same input giving the same output. It is not encryption (it cannot be reversed), and plain fast hashes are not suitable for storing passwords.

**Q: Name some useful `collections` types.**
`Counter` (counting), `defaultdict` (default values), `deque` (fast double-ended queue), `namedtuple` (tuples with named fields), `OrderedDict`.

### 20.12 AI engineering corner

- **`argparse`** gives your evaluation or ingestion script a proper command-line interface (`--model`, `--limit`, `--output`).
- **`logging`** is how you record each model call's duration, token counts, retries, and failures. Use levels: `INFO` for normal events, `WARNING` for retries, `ERROR` for failures.
- **`hashlib`** makes cache keys: `sha256(model + prompt)`, and detects changed documents so you re-embed only what changed.
- **`secrets` / `uuid`** create ids and tokens. Use request ids to tie logs and traces together.
- **`random.Random(seed)`** gives reproducible sampling of evaluation examples. Record the seed with your results.
- **`statistics`** summarizes latency and cost (median and a high percentile matter more than the mean).
- **`enum`** defines message roles, tool names, and error kinds, so typos fail loudly.
- **`textwrap.dedent`** keeps long prompts readable in code.
- **`urllib.parse`** builds and parses URLs for API calls and citations.
- **`sqlite3`** is a quick local store for experiment results and caches.
- **`time.perf_counter`** measures latency, one of the three numbers (cost, quality, latency) that decide AI product quality.

### 20.13 Recap

- Python's standard library is a hardware store. **Learn the map**, then look up details with `help()` and the docs.
- Core map: `collections`, `itertools`, `functools`, `math`, `statistics`, `random`, `decimal`, `os`/`sys`, `argparse`, `logging`, `time`/`timeit`, `hashlib`/`secrets`/`uuid`, `enum`, `textwrap`, `urllib.parse`, `subprocess`, `sqlite3`.
- Right tool for the job: `secrets` (not `random`) for secrets, `Decimal` for money, `perf_counter` for timing, `logging` for records, list arguments for `subprocess`.
- Hashes are fingerprints, `base64` is encoding, neither is encryption.
- Prefer the standard library to a new dependency when it does the job.

---

## Chapter 21: Regular expressions

### 21.1 Why this matters

Sometimes text has a **pattern**, not a fixed value: "any phone number", "a date like 2026-03-15", "an email address", "a number with an optional decimal part". String methods like `split` and `find` can't describe patterns. **Regular expressions** (regex) can. They are a small language for describing text patterns, and they appear in log analysis, data cleaning, validation, and, in AI work, in cleaning model output and redacting personal data.

Regex is powerful and easy to overuse. This chapter teaches you both **how** and **when not to**.

### 21.2 Try it first

Without regex, how would you extract every number from this text? Write the steps, and notice how awkward it is.

```text
"Order 66 shipped 3 items for 12.50 on 2026-03-15."
```

(Answer, using regex, in 21.4: one line.)

### 21.3 The idea in plain words

> **Picture: a stencil.** A regex is a stencil with cut-out shapes. You slide it along the text, and wherever the text fits through the cut-outs, you have a match. A cut-out can say "any digit", "one or more letters", "a dot", or "either of these words."

Two golden rules to keep in mind from the start:

1. **Write patterns as raw strings:** `r"\d+"`. A raw string stops Python from treating the backslash as an escape, so the regex engine sees what you typed.
2. **Build the pattern in small pieces, and test each piece.** A long regex written in one go is almost never right.

### 21.4 Step by step

#### The building blocks

| Pattern | Matches |
|---|---|
| `abc` | exactly "abc" |
| `.` | any one character (except newline) |
| `\d` | a digit `0-9` |
| `\w` | a "word" character: letter, digit, or `_` |
| `\s` | whitespace (space, tab, newline) |
| `\D` `\W` `\S` | the **opposite** of `\d`, `\w`, `\s` |
| `[abc]` | one character that is `a`, `b`, or `c` |
| `[a-z0-9]` | one character in a range |
| `[^abc]` | one character that is **not** `a`, `b`, or `c` |
| `\.` | an actual dot (escape special characters with a backslash) |

**Quantifiers** say *how many*:

| Pattern | Meaning |
|---|---|
| `x*` | zero or more `x` |
| `x+` | one or more `x` |
| `x?` | zero or one `x` (optional) |
| `x{3}` | exactly 3 |
| `x{2,5}` | between 2 and 5 |
| `x{2,}` | 2 or more |

**Anchors** say *where*:

| Pattern | Meaning |
|---|---|
| `^` | the start of the text (or of each line, with `re.M`) |
| `$` | the end of the text (or of each line, with `re.M`) |
| `\b` | a word boundary: the edge between a word character and a non-word character |

**Alternation and grouping:**

| Pattern | Meaning |
|---|---|
| `cat\|dog` | "cat" or "dog" |
| `(...)` | a **group**: treat the inside as one unit, and **capture** what it matched |
| `(?:...)` | a group that does **not** capture |
| `(?P<name>...)` | a **named** group |

#### The main functions

```python
import re

text = "Order 66 shipped 3 items for 12.50 on 2026-03-15."

# search: find the FIRST match anywhere
assert re.search(r"\d+", text).group() == "66"

# match: must match at the very START
assert re.match(r"\d+", text) is None
assert re.match(r"Order", text) is not None

# fullmatch: the WHOLE text must match
assert re.fullmatch(r"\d{3}-\d{4}", "555-1234") is not None
assert re.fullmatch(r"\d{3}-\d{4}", "555-12345") is None

# findall: ALL matches, as a list of strings
assert re.findall(r"\d+", "a1b22c333") == ["1", "22", "333"]

# the answer to "Try it first": every number, including decimals
assert re.findall(r"\d+(?:\.\d+)?", text) == ["66", "3", "12.50", "2026", "03", "15"]

# sub: replace
assert re.sub(r"\s+", " ", "a   b \n c") == "a b c"

# split: split on a pattern
assert re.split(r"[,;]\s*", "a, b;c") == ["a", "b", "c"]

# a failed search returns None: ALWAYS check before using .group()
m = re.search(r"\d+", "no digits here")
assert m is None
```

**`search` returns a match object or `None`.** Calling `.group()` on `None` raises `AttributeError`. Always check first:

```python
import re

m = re.search(r"(\d+) items", "3 items for you")
if m:
    assert m.group(1) == "3"
```

#### Groups: pulling out the parts

```python
import re

m = re.search(r"(?P<year>\d{4})-(?P<month>\d{2})-(?P<day>\d{2})", "Due 2026-03-15.")
assert m.group() == "2026-03-15"                  # the whole match
assert m.group("year") == "2026" and m["month"] == "03"
assert m.groupdict() == {"year": "2026", "month": "03", "day": "15"}
assert m.span() == (4, 14)                        # where it was found

# findall returns tuples when the pattern has groups
assert re.findall(r"(\w+)@(\w+)\.com", "a@x.com b@y.com") == [("a", "x"), ("b", "y")]

# finditer gives match objects with positions
spans = [m.span() for m in re.finditer(r"cat", "cat concat")]
assert spans == [(0, 3), (7, 10)]
```

#### Greedy versus lazy

Quantifiers are **greedy** by default: they take as much as they can. Add `?` to make them **lazy**: as little as possible.

```python
import re

html = "<a><b>"
assert re.search(r"<.+>", html).group() == "<a><b>"        # greedy: grabs to the LAST ">"
assert re.search(r"<.+?>", html).group() == "<a>"          # lazy: stops at the FIRST ">"
assert re.findall(r"<[^>]+>", html) == ["<a>", "<b>"]      # often clearest: "not a '>' repeated"
```

#### Word boundaries and flags

```python
import re

assert re.findall(r"\bcat\b", "cat concatenate cat.") == ["cat", "cat"]    # whole words only
assert re.search("HELLO", "hello", re.I) is not None                       # re.I: ignore case
assert re.findall(r"^\w+", "one\ntwo", re.M) == ["one", "two"]             # re.M: ^ and $ work per line
assert re.search(r"a.b", "a\nb", re.S) is not None                         # re.S: . also matches newline
```

#### Replacing with groups and functions

```python
import re

assert re.sub(r"(\d+)-(\d+)", r"\2-\1", "10-20") == "20-10"                     # \1, \2 refer to groups
assert re.sub(r"\d+", lambda m: str(int(m.group()) * 2), "a1 b22") == "a2 b44"  # a function decides the replacement
```

#### Compile once, reuse many times

```python
import re

PHONE = re.compile(r"\b\d{3}-\d{3}-\d{4}\b")
assert PHONE.findall("call 555-123-4567 or 555-987-6543") == ["555-123-4567", "555-987-6543"]
```

Python caches recent patterns, so compiling is mostly about **readability** and naming the pattern, plus a small speed gain in tight loops.

#### Verbose mode: write regexes you can read

```python
import re

PHONE = re.compile(r"""
    (\d{3})       # area code
    -
    (\d{4})       # line number
""", re.X)                                           # re.X ignores whitespace and allows comments

assert PHONE.fullmatch("555-1234").groups() == ("555", "1234")
```

#### Escaping text you want to match literally

```python
import re

user_input = "1+1=2"
assert re.search(re.escape(user_input), "is 1+1=2?") is not None
# Without re.escape, "+" would mean "one or more", changing the pattern.
```

#### Practical recipes

```python
import re

# 1. Redact email addresses (a simple, practical pattern: not a full email validator)
EMAIL = re.compile(r"[\w.+-]+@[\w-]+\.[\w.-]+")

def redact(text):
    return EMAIL.sub("[EMAIL]", text)

assert redact("Mail ada@example.com or bob.s+x@test.co.uk now") == "Mail [EMAIL] or [EMAIL] now"

# 2. Numbers with optional sign and decimals
assert re.findall(r"-?\d+(?:\.\d+)?", "temp -3.5 and 12, 7.25") == ["-3.5", "12", "7.25"]

# 3. Words (letters and apostrophes)
assert re.findall(r"[A-Za-z']+", "Don't stop, it's fine!") == ["Don't", "stop", "it's", "fine"]

# 4. Parse a log line with named groups
LOG = re.compile(r"(?P<level>[A-Z]+) (?P<time>\d{2}:\d{2}) (?P<msg>.*)")
m = LOG.match("ERROR 12:30 disk full")
assert m.groupdict() == {"level": "ERROR", "time": "12:30", "msg": "disk full"}

# 5. Collapse repeated whitespace and trim
def normalize_space(text):
    return re.sub(r"\s+", " ", text).strip()

assert normalize_space("  many   spaces\n here ") == "many spaces here"

# 6. Split CamelCase into words
assert re.sub(r"(?<=[a-z])(?=[A-Z])", " ", "parseJsonReply") == "parse Json Reply"
```

(Recipe 6 uses *lookbehind* `(?<=...)` and *lookahead* `(?=...)`: they check the surroundings **without consuming** characters. Don't worry about them until you need them.)

### 21.5 How to recognize it

Use regex when the thing you want is described by **a shape**, not an exact value:

- "any number", "a date in the form YYYY-MM-DD", "an id like `ORD-1234`".
- "every email/phone/URL in this text".
- "lines that start with a timestamp and contain `ERROR`".
- "replace all runs of spaces", "split on commas *or* semicolons".

And use a **simpler tool** when you can:

| If you only need… | Use instead |
|---|---|
| a fixed substring | `in`, `find`, `startswith`, `endswith` |
| a fixed separator | `split`, `partition`, `join` |
| to remove or replace fixed text | `replace`, `strip`, `translate` |
| JSON, HTML, or XML | a real **parser** (`json`, `html.parser`, BeautifulSoup). **Never parse nested formats with regex.** |

### 21.6 How to think

1. **Describe the pattern in English first.** "Four digits, a dash, two digits, a dash, two digits."
2. **Translate piece by piece**, testing each addition on real examples. `\d{4}`, then `\d{4}-\d{2}`, then the full thing.
3. **Decide the function.** Need the first match → `search`. The whole string must fit → `fullmatch`. Every match → `findall`/`finditer`. Replace → `sub`. Split → `split`.
4. **Decide what to capture.** Put parentheses (preferably named) around the parts you need.
5. **Think about edge cases:** no match (`None`), several matches, text with extra characters around, empty input, non-ASCII text, very long input.
6. **Aim for "good enough", not "perfect".** A regex that validates *every* valid email is huge. For most work, a simple pattern plus real verification (send a confirmation) is the right trade-off.
7. **If the pattern is growing hard to read,** use verbose mode, split it into named pieces, or consider writing plain code.

### 21.7 Tips, tricks, and memory hooks

- **"Raw strings for regex: `r"..."`."**
- **"`search` finds anywhere, `match` only at the start, `fullmatch` the whole thing."**
- **"Always check for `None`."**
- **"`+` one or more, `*` zero or more, `?` optional."**
- **"`.` matches almost anything: escape it as `\.` when you mean a dot."**
- **"Greedy takes the most. Add `?` for the least."**
- **"Name your groups."** `(?P<year>\d{4})` reads like documentation.
- **`[^x]` ("anything except x") is often safer than `.*?`.**
- **Test regexes with real, messy examples, not just the happy case.**
- **Use `re.escape`** when you build a pattern from user text.
- **Online testers** (regex101.com) show matches and explain each part. Use them to learn and debug.

### 21.8 Traps and debugging

- **Forgetting the raw string:** `"\d"` triggers a warning and `"\b"` becomes a backspace character. Write `r"\d"`, `r"\b"`.
- **Calling `.group()` on `None`.**
- **Greedy matching too much** (`<.+>`).
- **Not escaping the dot:** `1.5` matches `"1x5"` too. Write `1\.5`.
- **`match` when you wanted `search`.**
- **Anchors forgotten in validation:** `re.search(r"\d{4}", "x12345y")` matches. For "exactly four digits", use `re.fullmatch(r"\d{4}", ...)`.
- **`findall` with groups** returns the groups, not the whole match. Use non-capturing groups `(?:...)` if you want whole matches.
- **Catastrophic backtracking:** patterns with nested repetition such as `(a+)+$` can take exponential time on certain inputs. Avoid nested quantifiers on overlapping patterns, keep patterns simple, and be careful when matching **untrusted input** (a real denial-of-service risk).
- **Unicode:** `\w` matches letters in other alphabets too. Use `re.ASCII` if you only want `[A-Za-z0-9_]`.
- **Overusing regex** where `split` or `startswith` would do.
- **Debug:** print `m.group()`, `m.span()`, and `m.groupdict()`. Shrink the pattern until it matches, then grow it.

### 21.9 Logic-building drills

**Drill 1: Predict.**

```python
# fragment
import re
print(re.findall(r"\d+", "a1b22c333"))
print(re.search(r"b+", "aabbbcc").group())
print(re.sub(r"\s+", "-", "a  b   c"))
print(re.match(r"b", "abc"))
print(re.split(r",", "a,b,,c"))
print(re.findall(r"a.c", "abc a.c a\nc"))
```

*Answers.* `['1', '22', '333']`; `bbb`; `a-b-c`; `None` (`match` only checks the start); `['a', 'b', '', 'c']`; `['abc', 'a.c']` (`.` does not match the newline).

**Drill 2: Write the pattern** for each (then check with `fullmatch`):

1. A US-style ZIP code: 5 digits, or 5 digits, a dash, and 4 digits.
2. A hex color like `#a1B2c3`.
3. A time like `09:45` or `23:59`.
4. An id of the form `ORD-` followed by 4 to 6 digits.
5. A Python-style identifier: a letter or underscore, then letters, digits, or underscores.

```python
import re

assert re.fullmatch(r"\d{5}(?:-\d{4})?", "12345-6789")
assert re.fullmatch(r"\d{5}(?:-\d{4})?", "12345")
assert not re.fullmatch(r"\d{5}(?:-\d{4})?", "1234")

assert re.fullmatch(r"#[0-9a-fA-F]{6}", "#a1B2c3")
assert not re.fullmatch(r"#[0-9a-fA-F]{6}", "#a1B2c")

assert re.fullmatch(r"(?:[01]\d|2[0-3]):[0-5]\d", "23:59")
assert re.fullmatch(r"(?:[01]\d|2[0-3]):[0-5]\d", "09:45")
assert not re.fullmatch(r"(?:[01]\d|2[0-3]):[0-5]\d", "24:00")

assert re.fullmatch(r"ORD-\d{4,6}", "ORD-12345")
assert not re.fullmatch(r"ORD-\d{4,6}", "ORD-12")

assert re.fullmatch(r"[A-Za-z_]\w*", "_private1")
assert not re.fullmatch(r"[A-Za-z_]\w*", "1abc")
```

**Drill 3: Fix the bug.** This is supposed to find the version numbers in `"v1.2 and v10.15"`:

```python
# fragment
import re
print(re.findall(r"v(\d+).(\d+)", "v1.2 and v10.15"))
```

*Answer:* it works here, but the unescaped `.` would also match `"v1x2"`. Escape it: `r"v(\d+)\.(\d+)"`, which returns `[('1', '2'), ('10', '15')]`.

**Drill 4: Write functions** (with tests):

```python
import re
from collections import Counter

HASHTAG = re.compile(r"#(\w+)")
DATE = re.compile(r"(?P<y>\d{4})-(?P<m>\d{2})-(?P<d>\d{2})")


def hashtags(text):
    return [t.lower() for t in HASHTAG.findall(text)]


def swap_date_format(text):
    """Rewrite every 2026-03-15 as 15/03/2026."""
    return DATE.sub(lambda m: f"{m['d']}/{m['m']}/{m['y']}", text)


def mask_digits(text, keep_last=4):
    """Replace every digit with * except the last `keep_last` digits of the whole string."""
    digits = [m.start() for m in re.finditer(r"\d", text)]
    to_mask = set(digits[:-keep_last] if keep_last else digits)
    return "".join("*" if i in to_mask else ch for i, ch in enumerate(text))


def word_counts(text):
    return Counter(re.findall(r"[a-z']+", text.lower()))


assert hashtags("Loving #Python and #AI today #python") == ["python", "ai", "python"]
assert swap_date_format("Due 2026-03-15, paid 2026-03-10.") == "Due 15/03/2026, paid 10/03/2026."
assert mask_digits("4111-1111-1111-1234") == "****-****-****-1234"
assert word_counts("The cat. The dog!")["the"] == 2
```

### 21.10 Exercises

1. Write a regex that finds every URL starting with `http://` or `https://` in a piece of text (up to the next whitespace).
2. Write `is_valid_username(name)`: 3 to 16 characters, letters, digits, and underscores only.
3. Write `extract_prices(text)` that finds amounts like `$12.50` and returns floats.
4. Write `remove_html_tags(text)` with a regex. Then explain why this is **not** a safe way to clean HTML in general.
5. Write `split_sentences(text)` with a simple pattern (split after `.`, `!`, or `?` followed by whitespace). List two cases where it fails.
6. Write a log parser that extracts `(timestamp, level, message)` from lines like `2026-03-15 10:00:05 ERROR disk full`, and counts lines per level.
7. Explain greedy versus lazy matching with the pattern `".*"` on the text `"a" and "b"`.

*Answers.* (1) `re.findall(r"https?://\S+", text)`. (2) `re.fullmatch(r"\w{3,16}", name)` (note: `\w` includes non-ASCII letters; add `re.ASCII` to restrict). (3) `[float(x) for x in re.findall(r"\$(\d+(?:\.\d{2})?)", text)]`. (4) `re.sub(r"<[^>]+>", "", text)`. Not safe for general HTML (comments, scripts, attributes containing `>`, malformed markup). Use a real parser. (5) Fails on abbreviations ("Dr. Smith"), decimals ("3.14"), and quoted speech. (7) Greedy `".*"` matches `"a" and "b"` as one match. Lazy `".*?"` or `"[^"]*"` finds `"a"` and `"b"` separately.

### 21.11 Interview questions

**Q: What is the difference between `re.match`, `re.search`, and `re.fullmatch`?**
`match` checks only at the start of the string, `search` finds the first match anywhere, and `fullmatch` requires the whole string to match.

**Q: What is the difference between greedy and lazy quantifiers?**
Greedy quantifiers (`*`, `+`) match as much as possible. Lazy ones (`*?`, `+?`) match as little as possible.

**Q: What is a capturing group and how do you name one?**
Parentheses capture the matched part so you can retrieve it. Name it with `(?P<name>...)` and access it with `m.group("name")`.

**Q: What is catastrophic backtracking?**
When a pattern with nested or overlapping repetition causes the engine to try exponentially many ways to match a failing input. It can freeze a program and is a denial-of-service risk with untrusted input.

**Q: When should you not use regex?**
For structured nested formats (HTML, JSON, XML) where a parser is correct, and for simple tasks where `split`, `startswith`, or `in` are clearer.

**Q: How would you validate an email address?**
A simple regex catches obvious mistakes, but the only reliable check is to send a confirmation message. Fully validating the standard with a regex is impractical.

### 21.12 AI engineering corner

- **Redacting personal data before logging or sending text to a model:** emails, phone numbers, card numbers. A regex pass (like `redact` above) is a practical first layer. Remember it is **not** a guarantee: names and addresses need other tools.
- **Cleaning model output:** strip code fences, extract the first JSON object, pull `Answer:` lines out of a reply, remove prefixes such as "Sure! Here is…".
- **Extracting structure from text:** ids, citations like `[3]`, file paths, or tool-call markers in a reply.
- **Basic tokenization and keyword search:** `re.findall(r"[a-z0-9']+", text.lower())` is the first step of a keyword index (Chapter 23 builds one).
- **Guardrails:** simple checks (does the reply contain a forbidden pattern, a leaked key like `sk-...`) are cheap regex scans. Treat them as one layer among several.
- **Be careful with untrusted input:** model output and user text are untrusted. Avoid patterns prone to catastrophic backtracking.
- **Prefer a parser or a schema** (JSON, Pydantic) when you can ask the model for structured output. Use regex to *rescue* messy output, not as the main design.

### 21.13 Recap

- Regex is a **stencil** for text patterns. Write it as a raw string, build it in small tested pieces.
- Building blocks: `\d \w \s . [...] [^...]`, quantifiers `* + ? {m,n}`, anchors `^ $ \b`, groups `(...)`, named groups `(?P<name>...)`, alternation `|`.
- Functions: `search`, `match`, `fullmatch`, `findall`, `finditer`, `sub`, `split`, `compile`. Always check for `None`.
- Greedy takes the most, lazy (`?`) takes the least. Escape literal special characters with `re.escape`.
- Use a simpler tool when you can. **Never parse HTML or JSON with regex.** Beware of catastrophic backtracking on untrusted input.

---

## Chapter 22: Dates and times

### 22.1 Why this matters

Dates and times look simple and are famously full of traps: time zones, daylight saving, leap years, months of different lengths, and the difference between "a moment" and "a calendar date." Almost every real system stores timestamps (logs, events, messages, expiry times, billing periods). A small set of rules keeps you out of trouble.

### 22.2 Try it first

What is wrong with each of these ideas? Think before reading on.

1. "I'll store the time as the text `"03/04/2026"`."
2. "To get tomorrow, I'll add 86,400 seconds."
3. "To add one month to January 31, I'll add 30 days."
4. "I'll record when a user logged in using the server's local time."

### 22.3 The idea in plain words

> **Picture: a calendar page versus a stopwatch.** A **date** is a square on a wall calendar ("March 15"). A **time of day** is a position on a clock face ("14:30"). A **moment** is a precise point in the history of the universe ("the instant the rocket launched"). The same moment shows as *different clock readings* in different places. Most bugs come from mixing these ideas up.

The rules that save you:

1. **Store moments in UTC** (the world's reference time), and convert to a local time zone only when you *show* them to a person.
2. **Use "aware" datetimes** (they know their time zone) for moments. "Naive" datetimes (no zone) are fine only for pure local calendar concepts, and must never be mixed with aware ones.
3. **Use ISO 8601 text** (`2026-03-15T12:00:00+00:00`) when writing dates to files and APIs. It is unambiguous and sortable.
4. **Use `timedelta` for arithmetic**, not manual seconds.
5. **Never parse or format dates by hand.** Use `datetime`.

### 22.4 Step by step

#### The types

| Type | Holds | Example |
|---|---|---|
| `date` | a calendar date | `date(2026, 3, 15)` |
| `time` | a time of day | `time(14, 30)` |
| `datetime` | date + time (+ optional time zone) | `datetime(2026, 3, 15, 14, 30)` |
| `timedelta` | a **duration** (a difference) | `timedelta(days=2, hours=3)` |
| `timezone` / `ZoneInfo` | a time zone | `timezone.utc` |

#### Dates and arithmetic

```python
from datetime import date, datetime, timedelta

d = date(2026, 3, 15)
assert (d.year, d.month, d.day) == (2026, 3, 15)
assert d.weekday() == 6                 # Monday is 0 ... Sunday is 6
assert d.isoweekday() == 7              # Monday is 1 ... Sunday is 7
assert d + timedelta(days=20) == date(2026, 4, 4)
assert d - timedelta(days=15) == date(2026, 2, 28)
assert date(2026, 12, 25) - d == timedelta(days=285)
assert (date(2026, 12, 25) - d).days == 285       # subtracting dates gives a timedelta
assert d < date(2026, 4, 1)                        # dates compare naturally

assert timedelta(hours=36).total_seconds() == 129600.0
assert timedelta(days=1, hours=2) == timedelta(hours=26)
```

`date.today()` and `datetime.now()` give the current date and time, but they change every run, so examples and tests use fixed values. (In tests, pass the "current time" in as a parameter instead of calling `now()` inside a function, so you can control it.)

#### Formatting and parsing

```python
from datetime import date, datetime

d = date(2026, 3, 15)
assert d.isoformat() == "2026-03-15"
assert date.fromisoformat("2026-03-15") == d
assert d.strftime("%d %B %Y") == "15 March 2026"           # strftime: datetime -> text
assert d.strftime("%A, %b %d") == "Sunday, Mar 15"

parsed = datetime.strptime("2026-03-15 14:30", "%Y-%m-%d %H:%M")      # strptime: text -> datetime
assert parsed == datetime(2026, 3, 15, 14, 30)
assert parsed.isoformat() == "2026-03-15T14:30:00"
```

| Code | Meaning | Code | Meaning |
|---|---|---|---|
| `%Y` | 4-digit year | `%H` | hour (24h) |
| `%m` | month (01 to 12) | `%M` | minute |
| `%d` | day (01 to 31) | `%S` | second |
| `%B` / `%b` | month name / short | `%A` / `%a` | weekday name / short |
| `%y` | 2-digit year | `%I` `%p` | hour (12h) and AM/PM |

**Memory trick:** `strftime` = "string **f**rom time" (format); `strptime` = "string **p**arse time".

**Ambiguous text:** is `03/04/2026` the 3rd of April or March 4th? It depends on the country. **Never store or exchange dates in ambiguous formats.** Use ISO `YYYY-MM-DD`.

#### Time zones: naive versus aware

```python
from datetime import datetime, timedelta, timezone

utc_time = datetime(2026, 3, 15, 12, 0, tzinfo=timezone.utc)          # an AWARE datetime
ist = timezone(timedelta(hours=5, minutes=30))                          # a fixed offset zone
local = utc_time.astimezone(ist)
assert (local.hour, local.minute) == (17, 30)                          # same moment, different clock reading
assert local == utc_time                                                # they ARE the same moment
assert utc_time.isoformat() == "2026-03-15T12:00:00+00:00"
assert datetime.fromisoformat("2026-03-15T12:00:00Z") == utc_time      # "Z" means UTC (Python 3.11+)

naive = datetime(2026, 3, 15, 12, 0)                                    # NAIVE: no zone
try:
    naive < utc_time                                                    # mixing naive and aware is an error
except TypeError:
    pass

now_utc = datetime.now(timezone.utc)                                    # the right way to get "now"
assert now_utc.tzinfo is not None
```

Avoid `datetime.utcnow()`. It returns a **naive** datetime (a trap) and is deprecated. Use `datetime.now(timezone.utc)`.

**Named time zones** (with daylight saving rules) come from `zoneinfo`:

```python
# fragment
from datetime import datetime, timezone
from zoneinfo import ZoneInfo        # on Windows, also run: uv add tzdata   (the time zone database)

ny = datetime(2026, 7, 1, 9, 0, tzinfo=ZoneInfo("America/New_York"))
print(ny.astimezone(timezone.utc))   # 2026-07-01 13:00:00+00:00   (summer: New York is UTC-4)
```

A **fixed offset** such as `+05:30` knows nothing about daylight saving. A **named zone** such as `"America/New_York"` does. For anything that crosses a daylight-saving change, use the named zone.

#### Timestamps (seconds since 1970)

```python
from datetime import datetime, timezone

assert datetime.fromtimestamp(0, tz=timezone.utc) == datetime(1970, 1, 1, tzinfo=timezone.utc)
assert datetime(1970, 1, 2, tzinfo=timezone.utc).timestamp() == 86400.0
```

The "Unix timestamp" counts seconds from 1970-01-01 00:00 UTC. APIs often use it (sometimes in *milliseconds*: divide by 1000).

#### Calendar helpers

```python
import calendar
from datetime import date

assert calendar.isleap(2024) and not calendar.isleap(2100)
assert calendar.monthrange(2024, 2) == (3, 29)        # (weekday of the 1st, number of days)
assert calendar.monthrange(2026, 2)[1] == 28
```

#### Real-world date logic

**Adding months** (a `timedelta` can't do it, because months vary in length):

```python
import calendar
from datetime import date

def add_months(d, months):
    year_shift, month_index = divmod(d.month - 1 + months, 12)
    year, month = d.year + year_shift, month_index + 1
    day = min(d.day, calendar.monthrange(year, month)[1])      # clamp: Jan 31 + 1 month -> Feb 28
    return date(year, month, day)

assert add_months(date(2026, 1, 31), 1) == date(2026, 2, 28)
assert add_months(date(2026, 11, 15), 3) == date(2027, 2, 15)
assert add_months(date(2026, 3, 15), -3) == date(2025, 12, 15)
```

**Counting business days:**

```python
from datetime import date, timedelta

def business_days(start, end):
    """Weekdays from start (inclusive) up to end (exclusive)."""
    days = (end - start).days
    return sum(1 for i in range(days) if (start + timedelta(days=i)).weekday() < 5)

assert business_days(date(2026, 3, 16), date(2026, 3, 23)) == 5      # Mon..Sun week -> 5 weekdays
```

**Computing an age:**

```python
from datetime import date

def age_on(birth, on):
    return on.year - birth.year - ((on.month, on.day) < (birth.month, birth.day))

assert age_on(date(2000, 5, 20), date(2026, 5, 19)) == 25     # birthday not yet reached
assert age_on(date(2000, 5, 20), date(2026, 5, 20)) == 26
```

**Elapsed time and expiry:**

```python
from datetime import datetime, timedelta, timezone

def is_expired(created_at, ttl, now):
    return now >= created_at + ttl

created = datetime(2026, 3, 15, 12, 0, tzinfo=timezone.utc)
assert is_expired(created, timedelta(hours=1), datetime(2026, 3, 15, 13, 0, tzinfo=timezone.utc)) is True
assert is_expired(created, timedelta(hours=1), datetime(2026, 3, 15, 12, 59, tzinfo=timezone.utc)) is False
```

Notice that `now` is a **parameter**. The function is pure and testable.

### 22.5 How to recognize it

- "Expires after…", "older than 7 days", "every Monday", "the last day of the month", "how long did it take".
- Logs, events, messages, invoices, schedules, reports for a period.
- Data crossing time zones or countries.
- Text such as `2026-03-15`, `15/03/2026`, `March 15`, `1710504000`.

### 22.6 How to think

1. **What kind of thing is this: a date, a time of day, or a moment?** A birthday is a date. A meeting at "9 AM local time" is a time of day in a zone. A log entry is a moment.
2. **Moments → aware UTC datetimes in storage.** Convert to local only for display.
3. **Differences → `timedelta`.** Months and years are **not** fixed durations: use calendar logic.
4. **Parse once, at the border,** into proper objects. Format only at output.
5. **Pass "now" in** instead of calling `now()` deep inside logic.
6. **List the edge cases:** end of month, leap day (Feb 29), daylight-saving changes (a day with 23 or 25 hours), year boundaries, midnight.
7. **Use named zones** for human schedules ("every day at 9:00 New York time"), and UTC for machine timestamps.

### 22.7 Tips, tricks, and memory hooks

- **"Store UTC, show local."**
- **"Aware, not naive."**
- **"ISO 8601 for text."** `YYYY-MM-DD` and `YYYY-MM-DDTHH:MM:SS+00:00`.
- **"`strftime` formats, `strptime` parses."**
- **"A day is not always 86,400 seconds."** (Daylight saving.)
- **"Months are not durations."**
- **"Pass `now` in."**
- Use `datetime.now(timezone.utc)`, never `utcnow()`.
- Compare and sort datetimes directly. Don't convert them to text first.
- When an API gives a number, check whether it means **seconds or milliseconds**.
- For recurring schedules and complex calendars, use a library (`dateutil`, `arrow`, or `pendulum`) rather than rolling your own.

### 22.8 Traps and debugging

- **Naive/aware mix:** `TypeError: can't compare offset-naive and offset-aware datetimes`.
- **Using local time for storage:** the data becomes ambiguous (two different moments can look identical when clocks go back).
- **Adding 30 days for "one month".**
- **Feb 29:** `date(2023, 2, 29)` raises `ValueError`. Adding a year to Feb 29, 2024 needs a rule (Feb 28? Mar 1?).
- **Ambiguous formats** like `03/04/2026`.
- **Two-digit years:** `%y` interprets `69` and `68` differently (1969 vs 2068).
- **`datetime.now()` in code under test:** results change every run. Inject `now`.
- **Comparing `date` with `datetime`:** `date(2026,3,15) == datetime(2026,3,15)` is `False`, and ordering raises `TypeError`. Convert deliberately (`dt.date()`).
- **Forgetting that `strptime` is strict:** the format must match exactly.
- **Debug:** print `repr(value)` and `value.tzinfo` to see exactly what you have.

### 22.9 Logic-building drills

**Drill 1: Answer the "Try it first" questions.** (1) Ambiguous, unsortable, and a text instead of a date object. (2) Days are not always 86,400 seconds (daylight saving), so use `timedelta(days=1)` on an aware datetime in the right zone (and, for calendar days, a `date`). (3) Months have different lengths: use month arithmetic with clamping, as in `add_months`. (4) Local server time changes with the server's location and daylight saving. Store UTC.

**Drill 2: Predict.**

```python
# fragment
from datetime import date, timedelta
d = date(2024, 2, 28)
print(d + timedelta(days=1))
print(d + timedelta(days=2))
print((date(2026, 1, 1) - date(2025, 1, 1)).days)
```

*Answers.* `2024-02-29` (a leap year), `2024-03-01`, `365`.

**Drill 3: Write** (with tests):

```python
from datetime import date, datetime, timedelta, timezone


def parse_flexible(text):
    """Accept '2026-03-15', '15/03/2026' (day first) or 'Mar 15, 2026'; return a date."""
    for fmt in ("%Y-%m-%d", "%d/%m/%Y", "%b %d, %Y"):
        try:
            return datetime.strptime(text.strip(), fmt).date()
        except ValueError:
            continue
    raise ValueError(f"unrecognized date: {text!r}")


def week_start(d):
    """The Monday of the week containing d."""
    return d - timedelta(days=d.weekday())


def days_until(target, today):
    return (target - today).days


def humanize(seconds):
    """Format a duration: 3725 -> '1h 2m 5s'."""
    parts = []
    for unit, size in (("d", 86400), ("h", 3600), ("m", 60), ("s", 1)):
        count, seconds = divmod(int(seconds), size)
        if count:
            parts.append(f"{count}{unit}")
    return " ".join(parts) or "0s"


assert parse_flexible("2026-03-15") == date(2026, 3, 15)
assert parse_flexible("15/03/2026") == date(2026, 3, 15)
assert parse_flexible("Mar 15, 2026") == date(2026, 3, 15)
try:
    parse_flexible("someday")
except ValueError:
    pass

assert week_start(date(2026, 3, 15)) == date(2026, 3, 9)      # Sunday -> the Monday six days earlier
assert week_start(date(2026, 3, 16)) == date(2026, 3, 16)     # Monday stays
assert days_until(date(2026, 12, 25), date(2026, 3, 15)) == 285
assert humanize(3725) == "1h 2m 5s"
assert humanize(0) == "0s"
assert humanize(90061) == "1d 1h 1m 1s"
```

**Drill 4: Design.** Users in many countries get a daily reminder at "9:00 AM their local time." What do you store, and what do you compute? *Answer:* store each user's **named time zone** (for example `"Asia/Kolkata"`) and the **local time** `09:00`. Each day, compute the user's next reminder moment by combining today's local date with 09:00 in their zone, then convert to UTC and schedule *that* moment. Do not store a fixed UTC hour: it would drift by an hour twice a year for zones with daylight saving.

### 22.10 Exercises

1. Write `last_day_of_month(year, month)`.
2. Write `is_weekend(d)` and `next_weekday(d)`.
3. Write `parse_iso_utc(text)` that returns an aware UTC datetime for strings like `"2026-03-15T12:00:00Z"` and `"2026-03-15T17:30:00+05:30"`.
4. Write `age_in_days(birth, today)`.
5. Write `sort_events(events)` where each event has an ISO timestamp string, sorted chronologically (decide how to handle mixed time zones).
6. Explain why storing `datetime.now()` (naive local time) in a database causes trouble.
7. Write `overlaps(start1, end1, start2, end2)` for two time ranges (the building block for booking systems).

*Answers.* (1) `calendar.monthrange(year, month)[1]` gives the number of days, so `date(year, month, that)`. (3) `dt = datetime.fromisoformat(text); return dt.astimezone(timezone.utc)` (if `dt` is naive, decide on a rule, or raise). (5) Parse to aware datetimes and sort by the parsed value, not the text. (7) Two ranges overlap when `start1 < end2 and start2 < end1`.

### 22.11 Interview questions

**Q: What is the difference between naive and aware datetimes?**
A naive datetime has no time zone information, so it is ambiguous. An aware datetime carries a UTC offset or time zone and represents an exact moment. You cannot compare or subtract naive and aware ones.

**Q: How should you store timestamps?**
In UTC, as aware datetimes or ISO 8601 strings (or integer epoch timestamps), converting to the user's local zone only at display time.

**Q: Why can't you add a month with `timedelta`?**
Months have different lengths, so a month is not a fixed duration. You use calendar arithmetic and decide how to handle days that don't exist (for example, Jan 31 plus one month).

**Q: What is the Unix timestamp?**
The number of seconds elapsed since 1970-01-01 00:00:00 UTC.

**Q: What is ISO 8601 and why use it?**
An international standard for date/time text (`2026-03-15T12:00:00+00:00`). It is unambiguous, sorts correctly as text for the same zone, and is supported everywhere.

**Q: How do you make code that uses the current time testable?**
Pass the current time in as a parameter (or a clock function) rather than calling `now()` inside the logic, so tests can supply fixed values.

**Q: What problems does daylight saving time cause?**
Some local times do not exist (spring forward) or occur twice (fall back), and a "day" can be 23 or 25 hours long. Use named time zones and UTC for storage to avoid ambiguity.

### 22.12 AI engineering corner

- **Logs and traces need timestamps.** Record every model call with a UTC timestamp, then compute latency, rates, and daily cost from the data.
- **Rate limits and budgets are time windows:** "100 requests per minute", "a daily spending cap". Window logic is date/time arithmetic. Use `perf_counter` for short durations and aware UTC datetimes for calendar windows.
- **Expiry:** cache entries, tokens, and sessions all have a "created at plus time-to-live" check (see `is_expired`). Inject `now` so tests are deterministic.
- **Time-aware prompts:** if a model needs to know "today's date", **you** must tell it (it does not know). Pass the current date in the system prompt, in the user's time zone when relevant.
- **Temporal data in retrieval:** documents have dates. "The latest policy" means filtering or ranking by an aware timestamp, not by text.
- **Scheduling jobs** (nightly re-indexing, daily evals) means time zones and daylight saving. Schedule in UTC unless people depend on local times.
- **Events from APIs** may give epoch milliseconds, ISO strings with `Z`, or naive local times. Normalize everything to aware UTC at the border.

### 22.13 Recap

- A **date** is a calendar square, a **time** is a clock position, a **moment** is a precise instant. Don't mix them up.
- **Store UTC, display local.** Use **aware** datetimes. Use ISO 8601 for text. Never mix naive and aware.
- `timedelta` for durations. **Months and years are not fixed durations.** A day is not always 86,400 seconds.
- `strftime` formats, `strptime` parses, `fromisoformat`/`isoformat` for ISO.
- Use `datetime.now(timezone.utc)`, not `utcnow()`. **Pass `now` in** for testability.
- Named zones (`zoneinfo`) handle daylight saving. Fixed offsets don't.

---

# Part 5: Putting it together

You now know the language. This part is about the skill that language knowledge does **not** give you by itself: looking at a new problem and building the logic to solve it. That skill comes from deliberate practice with a method. Chapter 23 is the practice ground. Chapter 24 is the final review.

---

## Chapter 23: The logic-building workshop

### 23.1 Why this matters

Reading about programming and being able to *solve* with it are different skills, like reading about swimming and swimming. Logic is a **trained skill**: people who are good at it have solved many problems, **with a method**, and **reflected** on each one. This chapter gives you the method (in compact form), a ladder of graded problems with solutions, five mini-projects, and a practice routine.

### 23.2 Try it first

Do this cold, using the five steps from Chapter 2. Give yourself 20 minutes.

> Given a list of intervals such as `[[1, 3], [2, 6], [8, 10], [15, 18]]`, merge all overlapping intervals and return the result: `[[1, 6], [8, 10], [15, 18]]`.

Write your restatement, examples (including edge cases), brute-force idea, and then your code. Do not read on until you have tried. (A reference solution is in 23.5.)

### 23.3 The idea in plain words

> **Picture: a gym for your mind.** You do not get stronger by watching someone else lift. You get stronger by lifting, at a weight that is hard but possible, with good form, and by resting and repeating. Problems are the weights. The *method* is the form. Reflection and repetition are the rest days and the next sets.

The loop you will run for every problem in this chapter:

```text
1. COLD ATTEMPT   (15-20 min)  try it yourself, using the five steps
2. BRUTE FORCE    always write a correct slow version first
3. IMPROVE        ask "what am I repeating?" and fix that
4. TEST           examples, edge cases, a stress test against the brute force
5. COMPARE        only now read the reference solution; note what you missed
6. EXPLAIN        say the idea aloud in two sentences
7. REPEAT         redo from an empty file after 3 days, then 10 days
```

### 23.4 The method card

Keep this in your notebook.

**The five steps (Chapter 2):** restate → small examples → plan in plain steps → code → test and try to break it.

**Ten thinking tools**, for when you are stuck:

| # | Tool | The question to ask |
|---|---|---|
| 1 | **Small cases** | What is the answer for 1 item? 2 items? 3? What repeats? |
| 2 | **Draw it** | Can I sketch the data and move a finger along it as the loop would? |
| 3 | **Trace table** | What do my variables hold after each step? |
| 4 | **Brute force** | What is the dumbest correct way? How slow is it? |
| 5 | **What am I repeating?** | Which work does the brute force do over and over? Can I remember or precompute it? |
| 6 | **Change the representation** | Would sorting, a set, a dictionary, or a different key make this easy? |
| 7 | **Split into cases** | Which cases are there (empty, one item, all equal, negative)? Handle each. |
| 8 | **Work backward** | What must be true just before the final answer? |
| 9 | **Invariant** | What is true at the top of every loop iteration? |
| 10 | **Reduce to a known problem** | Have I solved something that looks like this? (counting, grouping, searching, sorting, two-sum…) |

**A very common move:** *sort first*. Many problems that look hard become one pass over a sorted list (merging intervals is one).

### 23.5 The problem ladder

For each problem: try it cold first, then compare with the reference. Each reference solution comes with tests.

#### Level 1: Warm-up (loops, conditions, strings, numbers)

| # | Problem | Tags | Hint |
|---|---|---|---|
| 1 | `is_armstrong(n)`: 153 = 1³+5³+3³ | digits, accumulate | work with the digits as a string |
| 2 | `reverse_vowels(text)`: `"hello"` → `"holle"` | strings, two views | collect the vowels, then rebuild |
| 3 | `count_bits(n)`: how many 1s in binary | loops, bit tricks | `n & 1`, then `n >>= 1` |
| 4 | `fib_up_to(limit)` | `while`, swap | `a, b = b, a + b` |
| 5 | `digital_root(n)`: keep summing digits until one digit remains | `while`, digits | repeat until `n < 10` |
| 6 | `is_pangram(text)`: contains every letter a-z | sets | set comparison |
| 7 | `sum_of_multiples(limit)`: sum of numbers below `limit` divisible by 3 or 5 | accumulate, conditions | `or` in the condition |
| 8 | `staircase(n)`: right-aligned `#` steps | strings, loops | pad with spaces |

```python
def is_armstrong(n):
    digits = str(n)
    return n == sum(int(d) ** len(digits) for d in digits)


def reverse_vowels(text):
    vowels = [c for c in text if c.lower() in "aeiou"]
    out = []
    for c in text:
        out.append(vowels.pop() if c.lower() in "aeiou" else c)
    return "".join(out)


def count_bits(n):
    count = 0
    while n:
        count += n & 1
        n >>= 1
    return count


def fib_up_to(limit):
    out, a, b = [], 0, 1
    while a <= limit:
        out.append(a)
        a, b = b, a + b
    return out


def digital_root(n):
    while n >= 10:
        n = sum(int(d) for d in str(n))
    return n


def is_pangram(text):
    return set("abcdefghijklmnopqrstuvwxyz") <= set(text.lower())


def sum_of_multiples(limit):
    return sum(n for n in range(limit) if n % 3 == 0 or n % 5 == 0)


def staircase(n):
    return [" " * (n - i) + "#" * i for i in range(1, n + 1)]


assert is_armstrong(153) and is_armstrong(9474) and not is_armstrong(154)
assert reverse_vowels("hello") == "holle"
assert reverse_vowels("leetcode") == "leotcede"
assert count_bits(11) == 3 and count_bits(0) == 0 and count_bits(255) == 8
assert fib_up_to(20) == [0, 1, 1, 2, 3, 5, 8, 13]
assert digital_root(493193) == 2
assert is_pangram("The quick brown fox jumps over the lazy dog") and not is_pangram("hello")
assert sum_of_multiples(10) == 23
assert staircase(3) == ["  #", " ##", "###"]
```

#### Level 2: Collections (lists, dictionaries, sets, grids)

| # | Problem | Tags | Hint |
|---|---|---|---|
| 1 | `rotate_matrix(grid)` 90° clockwise | grids, `zip` | reverse the rows, then transpose |
| 2 | `merge_intervals(intervals)` (the "Try it first" problem) | sorting, one pass | sort by start, then extend the last interval or start a new one |
| 3 | `top_k_words(text, k)` ties broken alphabetically | counting, sort keys | `sorted` with `(-count, word)` |
| 4 | `is_isomorphic(a, b)`: `"egg"`/`"add"` yes, `"foo"`/`"bar"` no | dictionaries | keep a map in **both** directions |
| 5 | `spiral_order(matrix)` | grids, simulation | peel the first row, rotate what remains |
| 6 | `longest_common_prefix(words)` | strings | shrink the prefix until all words start with it |
| 7 | `roman_to_int(s)` | dictionaries, neighbors | subtract when a smaller value precedes a larger one |

```python
from collections import Counter


def rotate_matrix(grid):
    return [list(r) for r in zip(*grid[::-1])]


def merge_intervals(intervals):
    merged = []
    for start, end in sorted(intervals):
        if merged and start <= merged[-1][1]:
            merged[-1][1] = max(merged[-1][1], end)
        else:
            merged.append([start, end])
    return merged


def top_k_words(text, k):
    counts = Counter(w.strip(".,!?").lower() for w in text.split())
    ranked = sorted(counts.items(), key=lambda kv: (-kv[1], kv[0]))
    return [word for word, _ in ranked[:k]]


def is_isomorphic(a, b):
    if len(a) != len(b):
        return False
    a_to_b, b_to_a = {}, {}
    for x, y in zip(a, b):
        if a_to_b.setdefault(x, y) != y or b_to_a.setdefault(y, x) != x:
            return False
    return True


def spiral_order(matrix):
    matrix = [row[:] for row in matrix]            # work on a copy: never destroy the caller's data
    out = []
    while matrix:
        out += matrix.pop(0)
        matrix = [list(r) for r in zip(*matrix)][::-1]
    return out


def longest_common_prefix(words):
    if not words:
        return ""
    prefix = words[0]
    for w in words[1:]:
        while not w.startswith(prefix):
            prefix = prefix[:-1]
    return prefix


def roman_to_int(s):
    values = {"I": 1, "V": 5, "X": 10, "L": 50, "C": 100, "D": 500, "M": 1000}
    total = 0
    for i, ch in enumerate(s):
        v = values[ch]
        if i + 1 < len(s) and v < values[s[i + 1]]:
            total -= v
        else:
            total += v
    return total


assert rotate_matrix([[1, 2], [3, 4]]) == [[3, 1], [4, 2]]
assert rotate_matrix([[1, 2, 3], [4, 5, 6]]) == [[4, 1], [5, 2], [6, 3]]
assert merge_intervals([[1, 3], [8, 10], [2, 6], [15, 18]]) == [[1, 6], [8, 10], [15, 18]]
assert merge_intervals([[1, 4], [4, 5]]) == [[1, 5]]
assert merge_intervals([]) == []
assert top_k_words("b a b c a b", 2) == ["b", "a"]
assert top_k_words("x y z", 2) == ["x", "y"]
assert is_isomorphic("egg", "add") and not is_isomorphic("foo", "bar") and not is_isomorphic("ab", "aa")
assert spiral_order([[1, 2, 3], [4, 5, 6], [7, 8, 9]]) == [1, 2, 3, 6, 9, 8, 7, 4, 5]
assert longest_common_prefix(["flower", "flow", "flight"]) == "fl"
assert longest_common_prefix(["dog", "car"]) == ""
assert roman_to_int("III") == 3 and roman_to_int("LVIII") == 58 and roman_to_int("MCMXCIV") == 1994
```

**Study the merge-intervals solution (the "Try it first" problem).** The brute force compares every pair of intervals repeatedly until nothing merges, which is slow and fiddly. The key insight is **change the representation: sort by start time**. Once sorted, an interval can only overlap the one *just before it*, so a single pass with "does this start before the last one ends?" is enough. That is the pattern "sort first, then one pass", and you will reuse it constantly.

#### Level 3: Bridge to DSA (patterns you will study properly in the DSA books)

These are the classic problems that the DSA books teach as *patterns*. Try them now as logic exercises, using the method. Do not worry about speed yet. First get a **correct** solution.

| # | Problem | Pattern you will meet later |
|---|---|---|
| 1 | `product_except_self(nums)` without division | prefix and suffix products |
| 2 | `valid_parentheses(s)` | stack |
| 3 | `max_subarray(nums)` | Kadane's algorithm (dynamic programming idea) |
| 4 | `binary_search(sorted_nums, target)` | binary search |
| 5 | `longest_unique_substring(s)` | sliding window |
| 6 | `two_sum(nums, target)` (Chapter 13) | hash map |
| 7 | `longest_consecutive(nums)` (Chapter 13) | set |

```python
def product_except_self(nums):
    n = len(nums)
    out = [1] * n
    left = 1
    for i in range(n):                  # out[i] = product of everything to the LEFT of i
        out[i] = left
        left *= nums[i]
    right = 1
    for i in range(n - 1, -1, -1):      # multiply by the product of everything to the RIGHT
        out[i] *= right
        right *= nums[i]
    return out


def valid_parentheses(s):
    closing_to_opening = {")": "(", "]": "[", "}": "{"}
    stack = []
    for ch in s:
        if ch in "([{":
            stack.append(ch)
        elif ch in closing_to_opening:
            if not stack or stack.pop() != closing_to_opening[ch]:
                return False
    return not stack


def max_subarray(nums):
    best = current = nums[0]
    for n in nums[1:]:
        current = max(n, current + n)        # extend the previous run, or start fresh here
        best = max(best, current)
    return best


def binary_search(sorted_nums, target):
    lo, hi = 0, len(sorted_nums) - 1
    while lo <= hi:
        mid = (lo + hi) // 2
        if sorted_nums[mid] == target:
            return mid
        if sorted_nums[mid] < target:
            lo = mid + 1
        else:
            hi = mid - 1
    return -1


def longest_unique_substring(s):
    last_seen = {}
    start = best = 0
    for i, ch in enumerate(s):
        if ch in last_seen and last_seen[ch] >= start:
            start = last_seen[ch] + 1
        last_seen[ch] = i
        best = max(best, i - start + 1)
    return best


assert product_except_self([1, 2, 3, 4]) == [24, 12, 8, 6]
assert product_except_self([2, 0, 3]) == [0, 6, 0]
assert valid_parentheses("()[]{}") and valid_parentheses("{[()]}")
assert not valid_parentheses("(]") and not valid_parentheses("((")
assert max_subarray([-2, 1, -3, 4, -1, 2, 1, -5, 4]) == 6
assert max_subarray([-3, -1, -2]) == -1
assert binary_search([1, 3, 5, 7, 9], 7) == 3
assert binary_search([1, 3, 5, 7, 9], 4) == -1
assert longest_unique_substring("abcabcbb") == 3
assert longest_unique_substring("pwwkew") == 3
assert longest_unique_substring("") == 0
```

### 23.6 Five mini-projects

A project joins many skills: functions, data structures, files, errors, and testing. For each, write the **spec first** (inputs, outputs, edge cases), then the functions, then the tests.

#### Project A: Expense tracker (dictionaries, JSON, dates, money)

*Spec:* store expenses as records; report totals per month and a category breakdown for a month; save and load as JSON. Keep money as **integer cents**.

```python
import json
from collections import defaultdict
from datetime import date


def add_expense(expenses, when, category, cents, note=""):
    if cents <= 0:
        raise ValueError("amount must be positive")
    expenses.append({"date": when.isoformat(), "category": category, "cents": cents, "note": note})
    return expenses


def month_of(record):
    return record["date"][:7]                          # "2026-03-15" -> "2026-03"


def totals_by_month(expenses):
    totals = defaultdict(int)
    for record in expenses:
        totals[month_of(record)] += record["cents"]
    return dict(sorted(totals.items()))


def category_breakdown(expenses, month):
    totals = defaultdict(int)
    for record in expenses:
        if month_of(record) == month:
            totals[record["category"]] += record["cents"]
    return dict(sorted(totals.items(), key=lambda kv: (-kv[1], kv[0])))


def dump_expenses(expenses):
    return json.dumps(expenses, indent=2)


def load_expenses(text):
    return json.loads(text)


expenses = []
add_expense(expenses, date(2026, 3, 1), "food", 1250)
add_expense(expenses, date(2026, 3, 5), "transport", 300)
add_expense(expenses, date(2026, 3, 9), "food", 800, "lunch")
add_expense(expenses, date(2026, 4, 2), "food", 500)

assert totals_by_month(expenses) == {"2026-03": 2350, "2026-04": 500}
assert category_breakdown(expenses, "2026-03") == {"food": 2050, "transport": 300}
assert load_expenses(dump_expenses(expenses)) == expenses
try:
    add_expense(expenses, date(2026, 4, 3), "food", -5)
except ValueError:
    pass
```

*Extend it:* add `delete_expense`, a budget per category with a warning, a CSV export, and a command-line interface with `argparse`.

#### Project B: Text statistics (strings, counting, regex, files)

*Spec:* given text, report the number of characters, words, sentences, unique words, the average word length, and the three most common words. Then wrap it in a command-line tool: `python textstats.py FILE`.

```python
import re
from collections import Counter


def text_stats(text):
    words = re.findall(r"[a-z']+", text.lower())
    sentences = [s for s in re.split(r"[.!?]+\s*", text) if s.strip()]
    return {
        "characters": len(text),
        "words": len(words),
        "sentences": len(sentences),
        "unique_words": len(set(words)),
        "average_word_length": round(sum(map(len, words)) / len(words), 2) if words else 0.0,
        "top_words": Counter(words).most_common(3),
    }


stats = text_stats("The cat sat. The cat ran! Did the dog?")
assert stats == {
    "characters": 38,
    "words": 9,
    "sentences": 3,
    "unique_words": 6,
    "average_word_length": 3.0,
    "top_words": [("the", 3), ("cat", 2), ("sat", 1)],
}
assert text_stats("")["words"] == 0 and text_stats("")["average_word_length"] == 0.0
```

*Extend it:* read the file with `Path.read_text(encoding="utf-8")`, handle a missing file with a clear message, add `--top N` with `argparse`, and print the report with f-string alignment.

#### Project C: A tiny search engine (inverted index, ranking, sorting)

*Spec:* index a dictionary of documents. `search(index, query, k)` returns the ids of the best `k` documents, ranked by how many times the query words appear. Break ties by id.

```python
import re
from collections import Counter, defaultdict


def tokenize(text):
    return re.findall(r"[a-z0-9]+", text.lower())


def build_index(docs):
    index = defaultdict(Counter)                 # word -> {doc_id: how many times}
    for doc_id, text in docs.items():
        for word in tokenize(text):
            index[word][doc_id] += 1
    return index


def search(index, query, k=3):
    scores = Counter()
    for word in tokenize(query):
        for doc_id, count in index.get(word, {}).items():
            scores[doc_id] += count
    ranked = sorted(scores.items(), key=lambda kv: (-kv[1], kv[0]))
    return [doc_id for doc_id, _ in ranked[:k]]


docs = {
    1: "Red apples are sweet",
    2: "Green apples are sour, green grapes too",
    3: "Red cars are fast",
}
index = build_index(docs)
assert search(index, "apples") == [1, 2]
assert search(index, "green apples") == [2, 1]
assert search(index, "red") == [1, 3]
assert search(index, "zebra") == []
assert search(index, "red", k=1) == [1]
```

*Why this matters:* this is the skeleton of keyword search. Real systems add better scoring (rarer words matter more: TF-IDF and BM25) and, for meaning-based search, vectors (Book P4 and the AI books). *Extend it:* ignore common stop words (`the`, `are`), support phrases, and return the matching sentence for each result.

#### Project D: Log analyzer (regex, datetime, counting, error handling)

*Spec:* parse log lines like `2026-03-15 10:00:05 ERROR disk full`. Count lines per level, collect the errors with parsed timestamps, and count lines that don't parse. Never crash on a bad line.

```python
import re
from collections import Counter
from datetime import datetime

LOG_LINE = re.compile(
    r"^(?P<ts>\d{4}-\d{2}-\d{2} \d{2}:\d{2}:\d{2}) (?P<level>[A-Z]+) (?P<msg>.*)$"
)


def analyze_log(lines):
    levels = Counter()
    errors = []
    unparsed = 0
    for line in lines:
        m = LOG_LINE.match(line)
        if not m:
            unparsed += 1
            continue
        levels[m["level"]] += 1
        if m["level"] == "ERROR":
            when = datetime.strptime(m["ts"], "%Y-%m-%d %H:%M:%S")
            errors.append((when, m["msg"]))
    return {"levels": dict(levels), "errors": errors, "unparsed": unparsed}


lines = [
    "2026-03-15 10:00:01 INFO started",
    "2026-03-15 10:00:05 ERROR disk full",
    "garbage line",
    "2026-03-15 10:01:00 INFO ok",
    "2026-03-15 10:02:00 ERROR timeout",
]
result = analyze_log(lines)
assert result["levels"] == {"INFO": 2, "ERROR": 2}
assert result["unparsed"] == 1
assert [msg for _, msg in result["errors"]] == ["disk full", "timeout"]
assert result["errors"][0][0] == datetime(2026, 3, 15, 10, 0, 5)
```

*Extend it:* stream a large file line by line, report the busiest minute, and compute the time between the first and last error.

#### Project E: Chat history trimmer (lists, dictionaries, budgets: an AI-engineering classic)

*Spec:* a model can read only so many tokens. Given a list of chat messages and a token budget, keep the system messages and the **newest** other messages that fit. Never modify the original list. (Tokens are approximated as characters ÷ 4 here. A real system uses the model's tokenizer.)

```python
def approx_tokens(text):
    return max(1, len(text) // 4)


def trim_history(messages, budget):
    system = [m for m in messages if m["role"] == "system"]
    rest = [m for m in messages if m["role"] != "system"]
    used = sum(approx_tokens(m["content"]) for m in system)
    kept = []
    for message in reversed(rest):                     # newest first
        cost = approx_tokens(message["content"])
        if used + cost > budget:
            break                                       # stop at the first message that does not fit
        kept.append(message)
        used += cost
    return system + kept[::-1]


messages = [
    {"role": "system", "content": "x" * 40},           # about 10 tokens
    {"role": "user", "content": "a" * 80},             # about 20
    {"role": "assistant", "content": "b" * 80},        # about 20
    {"role": "user", "content": "c" * 40},             # about 10
]
trimmed = trim_history(messages, budget=45)
assert [m["role"] for m in trimmed] == ["system", "assistant", "user"]
assert len(messages) == 4                               # the original is untouched
assert trim_history(messages, budget=10) == [messages[0]]      # only the system message fits
```

*Think about it:* dropping the oldest messages can lose important context. Real systems summarize old turns, or retrieve relevant ones. *Extend it:* summarize the dropped messages into one short message, and always keep the last user message even if it exceeds the budget (what should happen then?).

### 23.7 A practice routine that works

| When | What | Time |
|---|---|---|
| **Daily** | One problem from the ladder, cold attempt with the method, then compare. Write the one-sentence idea in your **notebook** | 30 to 45 min |
| **Daily** | Redo one older problem from an **empty file** (3-day and 10-day spacing) | 15 min |
| **Twice a week** | A trace-table drill: predict the output of code *before* running it | 15 min |
| **Weekly** | One mini-project step, or one problem *from a different level* (mix topics) | 1 to 2 hrs |
| **Weekly** | **Teach it back**: explain one solution aloud or in writing, without notes | 15 min |
| **Always** | Keep the **mistakes notebook**: each surprise, with the rule behind it | a few minutes |

**What to write in your notebook for each problem:** the problem type (counting, grouping, searching…), the **key insight in one sentence**, the brute force and its cost, the improvement and its cost, and the **mistake you made**. A year of these notes is worth more than a thousand unreviewed solutions.

**Mix it up.** After the first few problems of a type, shuffle problem types. Practicing the *same* pattern ten times in a row feels good but trains you to *execute*, not to *recognize*. Mixed practice trains you to pick the right tool, which is the real skill.

**Ask for help well.** If you ask a person or an AI assistant, first write: what you tried, what you expected, what happened, and the smallest example that fails. Ask for **hints, not solutions**, then try again. If an assistant gives you a full solution, close it and write it again from memory, and explain every line.

### 23.8 The debugging playbook

When your code is wrong, work down this list. Do not change code randomly.

1. **Reproduce** it with the **smallest** failing input.
2. **Read** the error (bottom-up) or compare *expected* and *actual*.
3. **Trace by hand** with a table for the smallest input. Find the **first** step where reality differs from your expectation.
4. **Print the state** at that point: `print(repr(x), type(x))`.
5. **Form one hypothesis.** Change one thing. Re-run.
6. **Check the usual suspects:**
   - off-by-one (`<` vs `<=`, `range` ends, slice ends)
   - wrong starting value (`0` vs first item, `1` for products)
   - `return` inside a loop instead of after it
   - modifying a list while looping, or aliasing (two names, one list)
   - wrong type (`"5"` vs `5`, `None`)
   - forgetting the empty input
   - using `=` where you need `==`, or `is` where you need `==`
7. **Explain** why the fix works. If you can't, you are not done.
8. **Add a test** for this bug, so it never returns.

### 23.9 How to recognize the problem type (a summary table)

| The problem asks for… | Think |
|---|---|
| a count, a total, a maximum | loop pattern (Chapter 8) |
| "have I seen it", duplicates, a complement | set or dictionary (Chapter 13) |
| groups, frequencies | `defaultdict`, `Counter` |
| order, ranking, "top k" | sort with a `key` |
| overlapping ranges | sort by start, one pass |
| pairs or combinations | nested loops (brute force) → then think faster |
| nested structure | recursion (Chapter 11) |
| text with a pattern | string methods, then regex (Chapters 6, 21) |
| a time window, an expiry | `datetime`, `timedelta` (Chapter 22) |
| "what if it fails" | exceptions with a policy (Chapter 17) |
| reading or writing data | files and JSON/CSV (Chapters 15, 16) |

### 23.10 Interview questions about problem solving

**Q: Walk me through how you approach a new problem.**
I restate it in my own words and ask about inputs, edge cases, and constraints. I work a small example by hand, describe a simple correct approach, and state its cost. Then I look for repeated work and improve it with the right data structure. I code it cleanly, test it on my examples and edge cases, and state the time and space complexity.

**Q: What do you do when you're stuck?**
I make the problem smaller, draw it, and trace an example by hand to see what *I* do. I go back to the brute force and ask what it repeats. I check whether sorting, a set, or a dictionary changes the problem. If I still can't see it, I ask for a hint rather than guessing.

**Q: How do you test your code?**
I write examples with expected results before coding, include edge cases (empty, one item, duplicates, negatives, large input), and, for tricky logic, compare against a slow, obviously correct version on random inputs.

**Q: How do you know your solution is efficient enough?**
I look at the input size limits, count how the work grows (loops and what built-ins cost), and compare with what the limits allow.

**Q: Tell me about a bug that taught you something.** *(Prepare your own story from your mistakes notebook: the symptom, how you reproduced and isolated it, the root cause, the fix, and what you changed in your process.)*

### 23.11 AI engineering corner

- **"Logic" is the part AI tools cannot do for you.** An assistant produces code quickly, but you must decide *what problem to solve*, specify examples and edge cases, and verify the result. The five-step method *is* that skill.
- **Use the examples-first habit with an assistant:** give it the restated problem and the test cases. When it returns code, run your tests, then try to break it.
- **Stress-test AI-written code** against a simple brute force. Plausible-looking code often fails on edge cases.
- **Agents are logic in a loop:** observe, decide, act, check. Designing a good agent is designing good problem-solving steps, with limits, a stopping condition, and a way to recover from errors. The skills in this chapter are the same skills.
- **Evaluation is logic too:** deciding *what counts as correct* for a model's answer, and writing the checks, is a design exercise like the ones above.

### 23.12 Recap

- Logic is **trained**: cold attempt, brute force, improve, test, compare, explain, repeat.
- Keep the **method card**: five steps and ten thinking tools. **Sort first. Change the representation. Ask what you are repeating.**
- Climb the **ladder**: warm-up → collections → DSA bridge → mini-projects.
- Practice **mixed**, redo problems after 3 and 10 days, and keep a **mistakes notebook**.
- Debug with a **playbook**: reproduce small, trace, print, one hypothesis, one change, explain, add a test.

---

## Chapter 24: Mixed review and mastery checklist

### 24.1 How to use this chapter

These questions come from **all** the chapters, in mixed order, so you must **choose the tool yourself**: the way real problems arrive. Attempt each one before reading its answer. Mark the ones you got wrong and revisit those chapters after three days.

### 24.2 Predict the output

**P1.**

```python
# fragment
a = [1, 2, 3]
b = a[:]
b[0] = 99
c = a
c.append(4)
print(a, b)
```

**P2.**

```python
# fragment
d = {}
for w in "to be or not to be".split():
    d[w] = d.get(w, 0) + 1
print(sorted(d.items(), key=lambda kv: (-kv[1], kv[0])))
```

**P3.**

```python
# fragment
def f(x, acc=[]):
    acc.append(x)
    return len(acc)

print(f(1), f(2), f(3, []))
```

**P4.**

```python
# fragment
print([i * j for i in range(1, 3) for j in range(1, 3)])
```

**P5.**

```python
# fragment
x = 10
def g():
    x = 20
    def h():
        return x
    return h()
print(g(), x)
```

**P6.**

```python
# fragment
print("a" in "banana", "ab" in "banana", [] or "none", 0 or None)
```

*Answers.* **P1:** `[1, 2, 3, 4] [99, 2, 3]` (`b` is a copy, `c` is an alias). **P2:** `[('be', 2), ('to', 2), ('not', 1), ('or', 1)]`. **P3:** `1 2 1` (the default list is shared by the first two calls; the third call passes its own list). **P4:** `[1, 2, 2, 4]`. **P5:** `20 10`. **P6:** `True False none None`.

### 24.3 Find the bug

**B1.**

```python
# fragment
def average(nums):
    total = 0
    for n in nums:
        total += n
        return total / len(nums)
```

**B2.**

```python
# fragment
def remove_negatives(nums):
    for n in nums:
        if n < 0:
            nums.remove(n)
    return nums
```

**B3.**

```python
# fragment
counts = {}
for ch in "hello":
    counts[ch] += 1
```

**B4.**

```python
# fragment
def read_config(path):
    f = open(path)
    return json.load(f)
```

*Answers.* **B1:** `return` is inside the loop, so it returns after the first item. It also divides by zero for an empty list (decide the policy: return `None` or raise a clear error). Fix: dedent the `return`, and guard `if not nums`. **B2:** it modifies the list while looping over it (skipping items) and changes the caller's list. Use `[n for n in nums if n >= 0]`. **B3:** `KeyError` on the first character, because the key does not exist yet. Use `counts[ch] = counts.get(ch, 0) + 1`, `defaultdict(int)`, or `Counter`. **B4:** the file is never closed (no `with`), no encoding is given, `json` is not imported in the snippet, and a missing or malformed file raises an unhelpful error. Use `with open(path, encoding="utf-8") as f:` and handle `FileNotFoundError` and `json.JSONDecodeError` deliberately.

### 24.4 Write it from a spec

Write each function (with tests) before reading the answers.

1. `chunk_text(text, size, overlap=0)`: split text into chunks of `size` characters, where consecutive chunks share `overlap` characters. Return `[]` for empty text. Raise `ValueError` for a bad `size` or `overlap`.
2. `parse_kv(line)`: parse `"a=1;b=two;c=3.5"` into `{"a": 1, "b": "two", "c": 3.5}`, converting numbers where possible and ignoring empty parts.
3. `dedupe(items, key=None)`: remove duplicates, keeping the first occurrence and the order. If `key` is given, compare by `key(item)`.
4. `moving_average(nums, k)`: the average of each window of `k` consecutive numbers.
5. `group_by(items, key)`: a dictionary from `key(item)` to the list of items.

```python
def chunk_text(text, size, overlap=0):
    if size <= 0:
        raise ValueError("size must be positive")
    if not 0 <= overlap < size:
        raise ValueError("overlap must satisfy 0 <= overlap < size")
    if not text:
        return []
    step = size - overlap
    return [text[i:i + size] for i in range(0, max(len(text) - overlap, 1), step)]


def parse_kv(line):
    result = {}
    for part in line.split(";"):
        if not part.strip():
            continue
        key, _, raw = part.partition("=")
        key, raw = key.strip(), raw.strip()
        for cast in (int, float):
            try:
                result[key] = cast(raw)
                break
            except ValueError:
                continue
        else:
            result[key] = raw
    return result


def dedupe(items, key=None):
    seen, out = set(), []
    for item in items:
        k = key(item) if key else item
        if k not in seen:
            seen.add(k)
            out.append(item)
    return out


def moving_average(nums, k):
    if k <= 0:
        raise ValueError("k must be positive")
    return [sum(nums[i:i + k]) / k for i in range(len(nums) - k + 1)]


def group_by(items, key):
    groups = {}
    for item in items:
        groups.setdefault(key(item), []).append(item)
    return groups


assert chunk_text("abcdefghij", 4) == ["abcd", "efgh", "ij"]
assert chunk_text("abcdefghij", 4, 1) == ["abcd", "defg", "ghij"]
assert chunk_text("abcdefghijk", 4, 1) == ["abcd", "defg", "ghij", "jk"]
assert chunk_text("abc", 10) == ["abc"]
assert chunk_text("", 4) == []

assert parse_kv("a=1;b=two;c=3.5") == {"a": 1, "b": "two", "c": 3.5}
assert parse_kv("x = 7 ; ") == {"x": 7}

assert dedupe([3, 1, 3, 2, 1]) == [3, 1, 2]
assert dedupe(["A", "a", "B"], key=str.lower) == ["A", "B"]

assert moving_average([1, 2, 3, 4, 5], 3) == [2.0, 3.0, 4.0]
assert moving_average([1, 2], 3) == []

assert group_by(["apple", "avocado", "banana"], key=lambda w: w[0]) == {
    "a": ["apple", "avocado"],
    "b": ["banana"],
}
```

### 24.5 Design questions

**D1.** You must store 1 million user ids and test membership 10 million times. Which structure, and why? *Answer:* a `set`. Membership is `O(1)` on average, so the 10 million checks take about 10 million steps. A list would need up to 10 trillion comparisons.

**D2.** You get a 5 GB log file and need the number of `ERROR` lines. What do you do? *Answer:* open it with `with` and an explicit encoding, loop over the file line by line (a lazy iterator), keep one counter, and never call `read()` on the whole file. Memory use stays tiny.

**D3.** A function sometimes can't find what it is asked for. Should it return `None`, raise, or return a default? *Answer:* decide a policy and be consistent. Return `None` or a default when "not found" is a normal, expected outcome the caller can handle (like `dict.get`). Raise a specific exception when it means the caller broke a rule or the operation cannot continue. Document the choice.

**D4.** Your script works on your laptop but fails on a colleague's machine with `ModuleNotFoundError`. What do you check? *Answer:* are they running the right interpreter (`sys.executable`)? Did they create and use the project's environment (`uv sync`, `uv run`)? Is the dependency declared in `pyproject.toml` and locked? Could a local file be shadowing a library?

**D5.** You call an API that sometimes returns a 429 (rate limit) or a 500. Design the failure handling. *Answer:* retry only transient failures (429, 5xx, timeouts), with a capped number of attempts and exponential backoff plus jitter (respecting `Retry-After` if given), re-raise after the last failure with the original cause, log each attempt, and never retry bad requests (4xx). Make sure repeating the call is safe.

### 24.6 Mastery checklist

Tick an item only if you can do it **from memory and explain it aloud**.

**Starting out**
- [ ] I can read a traceback from the bottom up and name the error type, line, and cause.
- [ ] I use the five-step method: restate, examples, plain steps, code, test and break it.
- [ ] I can explain names as labels and objects as the things they point to.
- [ ] I know the basic types and can convert them safely, and I know that input from outside is text.
- [ ] I can explain mutable vs. immutable, aliasing, shallow vs. deep copy, and the mutable default argument trap.
- [ ] I can turn an English rule into a boolean condition, using De Morgan's laws and testing the boundaries.

**Control and functions**
- [ ] I can slice, split, join, and format strings, and I know strings are immutable.
- [ ] I can build a decision chain in the right order, use guard clauses, and use `match`.
- [ ] I can write the twelve loop patterns without notes.
- [ ] I can write functions with defaults, keyword-only parameters, `*args`, and `**kwargs`, and I return rather than print.
- [ ] I can explain LEGB, `nonlocal`, and closures, including the late-binding trap.
- [ ] I can write a recursive function with a base case and a shrinking step, and add memoization.

**Collections**
- [ ] I know the cost of common list operations and can choose list, tuple, dict, or set for a task.
- [ ] I can count, group, and look up with dictionaries, `Counter`, and `defaultdict`.
- [ ] I can speed up a slow `in`-on-a-list loop with a set or dictionary.
- [ ] I can write comprehensions (list, dict, set, generator) and decide when not to.
- [ ] I can explain iterables, iterators, and generators, and why a generator is used up after one pass.

**The outside world**
- [ ] I read and write files with `with`, `pathlib`, and an explicit encoding, and stream large files.
- [ ] I can parse and write JSON and CSV safely, validate the shape, and handle bad input.
- [ ] I can write `try/except/else/finally`, raise clear exceptions, chain causes, and design a retry policy.
- [ ] I can organize code into modules and packages and explain how imports are found.
- [ ] I can create a virtual environment, manage dependencies with `uv`, and keep secrets in environment variables.
- [ ] I know which standard-library module to reach for (collections, itertools, functools, math, statistics, random, decimal, argparse, logging, hashlib, secrets, enum, textwrap, urllib.parse).
- [ ] I can write and test a regular expression with groups, and I know when not to use one.
- [ ] I can work with dates and times: aware UTC datetimes, `timedelta`, parsing and formatting, and the common traps.

**Putting it together**
- [ ] I solved the Level 1 and Level 2 ladder problems cold, and redid them from an empty file after 3 and 10 days.
- [ ] I attempted the Level 3 (DSA bridge) problems and have a correct (even if slow) solution for each.
- [ ] I built at least three of the mini-projects, with tests.
- [ ] I keep a mistakes notebook and a pattern notebook.
- [ ] I can debug with the playbook: reproduce small, trace, hypothesize, change one thing, add a test.

**Score yourself:** 0 to 15 ticks → spend another two weeks on the chapters of your unticked items and redo the exercises. 16 to 25 → you are ready to start the DSA books and Book P2, and to return to weak chapters on the side. 26 or more → move on, and keep the daily problem and redo routine alive.

### 24.7 Final cheat sheet

**Which structure?**

| Question I ask most often | Use |
|---|---|
| "what is at position `i`?", ordered, changeable | `list` |
| fixed record, pair, multi-part key | `tuple` |
| "what is the value for this key?", counting, grouping | `dict`, `Counter`, `defaultdict` |
| "is it in here?", unique items, set algebra | `set` |
| first in, first out | `collections.deque` |
| smallest or largest first | `heapq` |
| keep a sorted list, find insert positions | `bisect` |

**Costs to remember**

| | |
|---|---|
| list `append`, `pop()`, index | `O(1)` |
| list `insert(0, x)`, `pop(0)`, `x in list`, `remove` | `O(n)` |
| dict/set lookup, add, delete | `O(1)` on average |
| `sort`, `sorted` | `O(n log n)` |
| string `+` in a loop | can be `O(n²)`. Collect pieces and `"".join` |
| nested loops over `n` items | `O(n²)` |
| halve each step | `O(log n)` |

**Errors, in one line each**

| Error | Meaning |
|---|---|
| `NameError` | the name doesn't exist (yet) |
| `TypeError` | wrong kind of value for this operation |
| `ValueError` | right type, unacceptable value |
| `IndexError` / `KeyError` | position / key doesn't exist |
| `AttributeError` | the object has no such attribute (often `None`) |
| `UnboundLocalError` | assigned to a name you also read first |
| `ZeroDivisionError` | divided by zero |
| `FileNotFoundError` | wrong path or working directory |
| `ModuleNotFoundError` | wrong environment, or not installed |
| `RecursionError` | no base case, or too deep |
| `JSONDecodeError` | the text is not valid JSON |

**Golden rules**

1. Restate the problem, work examples, then code.
2. Brute force first, then ask "what am I repeating?".
3. Read tracebacks from the bottom.
4. `=` never copies. Mutable defaults are shared. Don't edit what you loop over.
5. Return, don't print. One job per function.
6. Convert and validate at the border. Outside data is untrusted.
7. Catch specific exceptions. Never `except: pass`.
8. `with` for files. Always `encoding="utf-8"`.
9. One project, one environment. Secrets never in Git.
10. Test the edges: empty, one, duplicates, negatives, the boundary.

### 24.8 What comes next

| Next | Why |
|---|---|
| **Book P2: Objects, Idioms, and Typing** | classes, iterators and generators in depth, decorators, context managers, type hints, Pydantic, `pytest` |
| **DSA Book 1: Thinking and Measuring** | the thinking loop, brute-force toolkit, Big-O, and the trigger sheet |
| **DSA Books 2 to 6** | patterns: hashing, two pointers, sliding window, stacks, trees, graphs, dynamic programming |
| **Book P3 and P4** | concurrency, performance, NumPy, pandas, and Python for AI work |

**Keep the habit going:** one problem a day, one redo a day, one note a day. The syntax in this book takes weeks to learn. The *judgment* takes months, and it comes from practice.

---

*End of Book P1.*

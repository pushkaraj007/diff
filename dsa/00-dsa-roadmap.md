# The DSA Roadmap

*This file tells you **what to do, in what order, and how to know you are ready to move on**. The seven books teach the material. This file runs your training.*

---

## 1. The idea in one page

You do not get good at problem solving by reading. The research on how people learn is consistent on this, and the whole series is built on it:

| What the research found | What this series does about it |
|---|---|
| **Practice testing** (recalling from memory) and **spaced practice** (revisiting after gaps) beat every other common study technique. Re-reading and highlighting come last. | Every chapter ends with a recall quiz. This file has a review calendar. Redo problems from an empty file. |
| **Self-explaining** a worked solution beats passively reading it. | Worked examples have blanks. You explain the next step *before* you reveal it. |
| Students who can **trace** code can usually explain it, and those who can trace and explain can usually write it. | Every pattern starts with a trace table and an "explain this code" task, before you write anything. |
| **Parsons problems** (rearrange scrambled lines) are easier and faster than writing from scratch, with equal learning. | They are the bridge between reading a solution and writing one. |
| **Trying a problem before being taught** helps the lesson stick, even if you fail. | Every chapter opens with a "Try it first" problem. |
| **Mixed practice** beats one-topic practice for choosing the right tool. | Each book ends with an unlabeled mixed review. |
| **Experts store patterns as chunks**, built by feedback-rich practice slightly beyond their level. | Signal drills, templates from memory, and problems calibrated so you solve about 60 to 70% alone. |
| Copying finished solutions raises coverage but lowers understanding. | Hints are staged. Solutions come after an attempt. The same rule applies if you use an AI assistant. |

Speed comes from *better use of hours*, not fewer hours. There is no honest shortcut around the hours.

---

## 2. The books

| File | Book | Level |
|---|---|---|
| `00-trigger-sheet.md` | Trigger Sheet | Daily reference |
| `01-thinking-and-measuring.md` | **Book 1: Thinking and Measuring** | 0 |
| `02-arrays-strings-hashing-two-pointers-sliding-window.md` | **Book 2: Arrays, Hashing, Two Pointers, Sliding Window** | 1 |
| `03-stacks-queues-linked-lists-recursion-binary-search.md` | **Book 3: Stacks, Queues, Linked Lists, Recursion, Binary Search** | 2 |
| `04-trees-heaps-tries.md` | **Book 4: Trees, Heaps, Tries** | 3 |
| `05-graphs-backtracking.md` | **Book 5: Graphs and Backtracking** | 4 |
| `06-dp-greedy-intervals-bits-math.md` | **Book 6: DP, Greedy, Intervals, Bits, Math** | 5 |
| `07-competitive-programming-and-logic.md` | **Book 7: Competitive Programming and Logic Building** | 6 to 7 |

Prerequisite: the Python books (`books/python/`). You need P1 (Python Foundations). DSA Book 1 also reviews the Python *costs* you need.

Each book is self-contained: it teaches the pattern from zero, includes full problem statements (you never need a website), has staged hints and full solutions, and gives you a way to check your own work (Book 1, Chapter 8).

---

## 3. The levels and their tests

You advance by **passing a test on problems you have not seen**, not by calendar date.

| Level | Content | Book | Rough hours |
|---|---|---|---|
| 0 | Tracing, the thinking loop, brute-force toolkit, Big-O, testing your own code | 1 | 15 to 25 |
| 1 | Arrays, hashing, two pointers, sliding window, prefix sums | 2 | 40 to 50 |
| 2 | Stacks, queues, linked lists, recursion, binary search, sorting | 3 | 25 to 35 |
| 3 | Trees, BSTs, heaps, tries | 4 | 35 to 45 |
| 4 | Graphs, backtracking | 5 | 40 to 50 |
| 5 | DP, greedy, intervals, bits, math | 6 | 50 to 60 |
| 6 | Mixed timed practice, contests, mock interviews | all | ongoing |
| 7 | Hard problems, advanced structures, contest rating | 7 | ongoing |

The hours are estimates. Levels 0 to 6 total roughly 230 to 290 hours, which is in line with commonly cited interview-readiness guides. Your own numbers will differ.

### The level test (every book ends with one)

1. **Templates.** Write every template of the level from memory in an empty file. Explain each invariant aloud.
2. **Trace.** Predict the state table of two unfamiliar snippets by hand.
3. **Unseen problems.** Solve at least **4 of 6** new problems alone. Limits: 25 minutes for easy, 45 for medium.
4. **Redos.** Re-solve 5 earlier misses correctly.

If you fail, spend 3 to 5 days on your weakest pattern and retake. Do not skip ahead. Skipping recursion is the most common reason people stall at trees and DP.

### Placement test (for experienced readers)

At the start of each book, take its **placement test** (a short timed set in the book's opening). If you pass, skip the chapter bodies and do only: the pattern cards, the advanced variations, the mixed review, and the level test. If you miss, read only the chapters you failed.

---

## 4. The daily session

Pick the pace you can sustain for months. These blocks scale from about 90 minutes to a full day.

| Block | Time | What |
|---|---|---|
| **Recall** | 15 min | Redo 1 to 3 problems from the review calendar (below), **from an empty file**, no notes. |
| **Signal drill** | 10 min | Read 5 problem statements. Name the pattern and the trigger word in 30 seconds each. Do not solve. |
| **Template sprint** | 5 min | Write one template from memory against a timer. |
| **Learn** | 30 to 60 min | Today's chapter: Try it first, trace, self-explain the worked example, Parsons, faded completion. |
| **Solve** | 45 to 180 min | New problems, cold, with the thinking loop and staged hints. |
| **Log** | 10 min | Update the practice log and notebook. Schedule redo dates. |

On a minimum day, do **Recall + Signal drill + one problem**. A short day done is worth more than a long day skipped.

**Weekly:** one timed session of 2 unseen problems (from Level 3 on, a live contest where you can). One redo-only session. One review of the mistakes notebook.

**Time split:** about 30% on drills and recall, 70% on solving.

### Pace and timeline (end of Level 6, interview-ready)

| Pace | Approx. time |
|---|---|
| About 1.5 hours a day | 6 to 7 months |
| About 3 hours a day | 3 to 4 months |
| About 6 hours a day | 2 to 3 months |

The first two rows follow figures from public study guides. The third is my estimate and only holds if you can sustain that load. Choose a pace you could hold for six months.

---

## 5. The review calendar (spaced practice)

When you solve a problem, schedule redos at these gaps. Day 0 is the day you first solved it.

| Redo | Day |
|---|---|
| 1 | Day 2 |
| 2 | Day 7 |
| 3 | Day 21 |
| 4 | Day 60 |

Rules:
- A redo means an **empty file**, the thinking loop, no hints.
- **Pass** (correct, under about 15 minutes for an easy or 25 for a medium): move to the next gap.
- **Fail:** go back to the first gap, and write down in the notebook why you failed.
- Problems you solved *with a hint* get the full schedule. Problems you could not solve get the full schedule *plus* an extra redo on Day 1.

This is the single most useful habit in the series. If you must cut something to save time, cut new problems, not redos.

---

## 6. The mistakes notebook

For every failure, write one line:

| Problem | What I did | What was wrong | The rule that would have saved me |
|---|---|---|---|
| Sliding window: longest substring | Shrunk the window with `if` | A single shrink was not enough | Shrink with `while` until valid again |

Reread the whole notebook once a week. It is your personal trap list, and it is more valuable than any pattern card because it is about *you*.

---

## 7. Hints, solutions, and AI assistants

- Wait **25 to 30 minutes** before the first hint.
- Hints come in stages: (1) nudge, (2) the pattern name, (3) the approach, (4) the code skeleton. Use the lowest stage that unblocks you.
- Read the full solution only after an honest attempt. Then close it and code it from memory.
- If you use an AI assistant, ask for a **hint at stage 1 or 2**, not the solution. Research on students found that substituting generated solutions for their own work let them cover more topics but understand each less.

---

## 8. Monthly check-up

Record these on the first of each month:

1. Percentage of last month's problems solved alone with no hint.
2. Redo success rate.
3. Result of a timed set: 2 unseen easy and 2 unseen medium problems.
4. Highest level passed.

If the numbers rise, continue. If they flatline, do fewer new problems and more redos and unseen practice.

---

## 9. What "done" means

- **Interview-ready (Level 6):** you solve most unseen medium problems in under about 40 minutes while explaining your reasoning aloud, and you can write a correct brute force for almost anything.
- **Fluent (Level 7):** a pattern usually comes to mind within minutes, and you make real progress on unseen hard problems. Plan on a year or more of continued practice.

No one reliably solves *every* problem. The goal is a toolbox, a process that works when you are stuck, and the habit of improving from every failure.

---

## 10. Honest limits

- All hour figures and rating targets here are estimates.
- Competitive programming beyond roughly Codeforces 1900 needs depth that one book cannot hold, and Python becomes a handicap at that level. Book 7 says where the edge is.
- The learning research mostly studies students in courses. Applying it to self-study is a reasonable inference, not a proven result.

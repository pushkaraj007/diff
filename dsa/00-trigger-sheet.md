# The Trigger Sheet

*One reference. Keep it open while you study. The goal is to recognize a pattern from the wording of a problem before you think about code.*

---

## 1. Words in the problem → the likely pattern

| If the problem says... | Think | Book |
|---|---|---|
| "have I seen this", duplicates, pairs, anagrams, counting | hash map or set | 2 |
| sorted array + pair or target | two pointers (opposite ends) | 2 |
| sorted + "find" or "position" | binary search | 3 |
| subarray or substring + longest, shortest, "at most K" | sliding window | 2 |
| subarray sum equals K, with negatives allowed | prefix sum + hash map | 2 |
| many range-sum queries | prefix sums | 2 |
| "add X to every item between i and j" | difference array | 2 |
| brackets, nesting, undo, "most recent first" | stack | 3 |
| next greater, previous smaller, days until warmer | monotonic stack | 3 |
| first come first served, level by level | queue | 3 |
| window maximum | monotonic deque | 3 |
| cycle in a linked list, middle node | fast and slow pointers | 3 |
| reverse a list, reorder a list | pointer rewiring | 3 |
| smallest value that works, minimize the maximum | binary search on the answer | 3 |
| top K, Kth largest, K closest, running median | heap | 4 |
| merge K sorted lists | heap (K-way merge) | 4 |
| prefix, autocomplete, dictionary of words | trie | 4 |
| tree depth, path, ancestor, "for each node" | tree recursion (DFS) | 4 |
| level order, closest layer | BFS | 4 or 5 |
| minimum steps, shortest path with no weights | BFS | 5 |
| shortest path with weights | Dijkstra | 5 |
| prerequisites, dependencies, ordering | topological sort | 5 |
| connected groups, merging accounts, "are these connected" | union-find or DFS | 5 |
| islands, flood fill, grid regions | DFS or BFS on a grid | 5 |
| all combinations, permutations, subsets, "generate all" | backtracking | 5 |
| number of ways, min cost, max profit, "can you reach", with choices at each step | dynamic programming | 6 |
| "take or skip", "use at most once" | 0/1 knapsack DP | 6 |
| longest increasing/common subsequence, edit distance | string or sequence DP | 6 |
| local best choice seems safe, schedule, intervals | greedy | 6 |
| overlapping intervals, meetings, merge ranges | sort by start, then sweep | 6 |
| appears once, XOR, power of two, bit flags | bit manipulation | 6 |
| O(1) space with values in 1..n | use the indexes as markers | 2 |

---

## 2. The constraint trick

The input size tells you the speed you need. About 10⁸ simple steps run in a few seconds in fast languages. In Python, plan for far fewer, about 10⁶ to 10⁷.

| Input size n | Aim for | Typical approaches |
|---|---|---|
| n ≤ 10 to 12 | O(n!) or O(2ⁿ · n) | permutations, brute force |
| n ≤ 20 to 25 | O(2ⁿ) | subsets, bitmask |
| n ≤ 500 | O(n³) | triple loops, Floyd-Warshall |
| n ≤ 5,000 | O(n²) | double loops, 2D DP |
| n ≤ 100,000 | O(n log n) or O(n) | sort, heap, hash, two pointers, binary search |
| n ≤ 10⁶ | O(n) | single pass, prefix sums |
| n ≥ 10⁹ | O(log n) or a formula | binary search, math |

---

## 3. One picture per pattern

| Pattern | Picture |
|---|---|
| Hash map | A guest list at the door: "Have I seen this name?" |
| Two pointers (opposite ends) | Two people walking toward each other. The one standing on the worse value steps in. |
| Sliding window | A caterpillar. The head eats to the right. The tail pulls in when the window breaks the rule. |
| Prefix sums | An odometer. Distance from A to B is reading B minus reading A. |
| Stack | A stack of plates. Only the top is reachable. |
| Monotonic stack | A queue at a club. A taller person arrives and everyone shorter in front leaves. The newcomer is their answer. |
| Fast and slow pointers | Two runners on a track. The faster one laps the slower one if there is a loop. |
| Binary search | The number-guessing game. Keep the half that can still hold the answer. |
| Heap | A hospital emergency room. The most urgent patient goes first. |
| BFS | Ripples in a pond, one ring at a time. |
| DFS | Walking a maze: go deep, then back up. |
| Backtracking | Trying on clothes: put it on, look, take it off. |
| Union-find | Friend groups with a leader. Find leaders, then merge. |
| Topological sort | Getting dressed: socks before shoes. |
| Dynamic programming | A notebook of homework answers, so you never solve the same thing twice. |
| Greedy | Always grabbing the biggest coin first, and proving it never hurts. |
| Trie | A phone book you flip letter by letter. |

---

## 4. One-line rules to say out loud

- **Thinking loop:** Understand, Match, Plan, Implement, Review, Evaluate.
- **The key question:** "What am I repeating?"
- **Backtracking:** choose, explore, un-choose.
- **Sliding window:** grow the right side, shrink the left until valid, then record.
- **Binary search:** decide which half can still hold the answer, and throw the other away.
- **Dynamic programming, "Define, Decide, Done":** define what the state means, decide the choices that give the recurrence, then set base cases and know where the answer lives.
- **Interview:** Clarify, Brute force, Better, Build, Break it (test), Big-O.

---

## 5. The seven upgrade moves

After writing a brute force, ask what it repeats, then apply one of these:

1. **Remember** what you have seen: hash map or set.
2. **Order** the data: sort.
3. **Squeeze** with two pointers or a window: no restarting.
4. **Precompute**: prefix sums, lookup tables.
5. **Halve**: binary search.
6. **Prioritize**: heap.
7. **Cache**: memoization, then dynamic programming.

---

## 6. The seven brute-force shapes

| Brute-force shape | Usual upgrade |
|---|---|
| Every pair or triple | hash map; or sort plus two pointers |
| Every subarray or substring | sliding window; prefix sums; Kadane |
| Every subset | DP; or backtracking with pruning |
| Every ordering | greedy with sorting; DP on subsets |
| Every possible answer value | binary search on the answer |
| Every path | memoization, DP, BFS |
| Simulate the rules | a better data structure (heap, stack, deque), or a formula |

---

## 7. Signal drill: 30 statements

Read each statement, name the pattern and the word that gave it away, **without solving**. Aim for 30 seconds each. Answers are below.

1. Given a sorted array and a target, return indices of two numbers that add to the target.
2. Given an unsorted array and a target, return indices of two numbers that add to the target.
3. Find the length of the longest substring with no repeated characters.
4. Given a string of brackets, decide whether they are balanced.
5. For each day's temperature, find how many days until a warmer one.
6. Return the K most frequent words in a list.
7. Count subarrays whose sum equals K (the array has negative numbers).
8. Decide whether a linked list has a cycle.
9. Find the minimum number of moves for a knight to reach a square on a chessboard.
10. Given courses and prerequisites, decide whether all courses can be finished.
11. Return all subsets of a list of distinct numbers.
12. Find the fewest coins that make an amount, with unlimited coins of each type.
13. Merge all overlapping meeting intervals.
14. Find the smallest shipping capacity that delivers all packages within D days.
15. Count the islands in a grid of land and water.
16. Find the median of a stream of numbers as they arrive.
17. Given a sorted array rotated at an unknown point, find a target.
18. Find the maximum sum of any subarray of size K.
19. Find the longest common subsequence of two strings.
20. Return the number of ways to climb N stairs taking 1 or 2 steps at a time.
21. Find the single number that appears once when all others appear twice.
22. Group a list of words so anagrams are together.
23. Given a list of words, return those that start with a given prefix, quickly, for many queries.
24. Find the shortest path in a weighted graph from one node to all others.
25. Maximum number of non-overlapping meetings you can attend in one room.
26. Reverse a linked list.
27. Find the maximum depth of a binary tree.
28. Given many queries "sum of items from i to j", answer each fast.
29. Group accounts that share any email.
30. Place N queens on an N by N board so none attack each other.

### Answers

| # | Pattern | Word that gave it away |
|---|---|---|
| 1 | two pointers (opposite ends) | "sorted" + "two numbers that add to" |
| 2 | hash map | "unsorted" + pair target: "have I seen the complement" |
| 3 | sliding window (variable) | "longest substring" + a rule (no repeats) |
| 4 | stack | "brackets", "balanced" |
| 5 | monotonic stack | "next warmer" |
| 6 | hash map count + heap | "K most frequent" |
| 7 | prefix sum + hash map | "subarray sum equals K" + negatives |
| 8 | fast and slow pointers | "cycle in a linked list" |
| 9 | BFS | "minimum number of moves", unweighted |
| 10 | topological sort | "prerequisites" |
| 11 | backtracking | "all subsets" |
| 12 | dynamic programming | "fewest", choices at each step |
| 13 | sort by start, then sweep (intervals) | "merge overlapping" |
| 14 | binary search on the answer | "smallest capacity that works" |
| 15 | DFS or BFS on a grid | "islands" |
| 16 | two heaps | "median of a stream" |
| 17 | binary search (modified) | "sorted" + "find target" |
| 18 | sliding window (fixed) | "size K" subarray |
| 19 | 2D DP | "longest common subsequence" |
| 20 | dynamic programming | "number of ways" |
| 21 | XOR | "appears once, others twice" |
| 22 | hash map with a sorted-letters key | "anagrams together" |
| 23 | trie | "prefix", "many queries" |
| 24 | Dijkstra | "weighted shortest path" |
| 25 | greedy (sort by end time) | "maximum number of non-overlapping" |
| 26 | pointer rewiring | "reverse a linked list" |
| 27 | tree recursion | "depth of a tree" |
| 28 | prefix sums | "many range-sum queries" |
| 29 | union-find | "group accounts that share" |
| 30 | backtracking | "place N queens" |

Score yourself. Below 20 of 30 on the first try is normal. Repeat the drill with a fresh set of statements as you progress through the books. Each book gives more statements.

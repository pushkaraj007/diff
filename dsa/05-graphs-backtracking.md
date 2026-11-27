# Book 5: Graphs and Backtracking

*Book 5 of 7 in the DSA series. Level 4. Read Books 1 to 4 first. You need queues and stacks (Book 3), recursion (Book 3, Chapter 5), heaps (Book 4, Chapter 5), and the habit of drawing before coding.*

---

## How to use this book

A **graph** is the most general structure in this series: things (nodes) and connections (edges). Trees are graphs with no cycles; grids are graphs where each cell connects to its neighbors; a list is a graph shaped like a line. Maps, social networks, dependencies, states of a puzzle: all graphs. **Backtracking** is the systematic way to explore a huge space of choices, which is also a graph search, over "partial solutions".

**By the end you will be able to:**

- Turn a problem into a graph: decide what the nodes and edges are, and build an adjacency list.
- Use **BFS** (shortest steps, levels, nearest first) and **DFS** (reachability, components, cycles), on graphs and grids, without visiting a node twice.
- Find **shortest paths**: BFS for unweighted, 0-1 BFS, **Dijkstra** for non-negative weights, Bellman-Ford when weights can be negative or steps are limited.
- Order tasks with dependencies (**topological sort**) and detect cycles.
- Group things into connected sets as edges arrive (**union-find**) and build **minimum spanning trees**.
- Explore every combination, permutation, subset or placement with **backtracking**, and prune it.

**How every chapter is built.**

| Part | What it does | What you do |
|---|---|---|
| **A. Understand the tool** | Builds the idea from nothing, gives the recipe, proves it is correct, states its cost | Do the warm-ups **before** reading. At each **◆ Cover** marker, cover the next paragraph and predict it |
| **B. Use the tool** | When to use it, when **not** to, the key design skill, the families, reductions | Answer the chapter's three questions in writing for each new problem |
| **C. Practice** | Worked problems with the thinking written out, variations, mistakes with failing inputs, drills, exercises, interview questions, a ladder, a recall quiz | Solve cold; hints after 25 to 30 minutes; redo on the review calendar |

**About the code.** Python 3.12+. Blocks that end in `assert` lines state what must be true. Blocks marked `# fragment` are not meant to run alone. Later blocks in a chapter may use definitions from earlier blocks in the same chapter. The code is checked by hand-tracing, not by running: if an assert fails, trust the failure and find the cause with a trace.

**Placement test (10 minutes, no notes).** 4 of 5 → skim the chapter bodies and do the pattern cards, the mixed review and the Level 4 test.

1. How do you count the islands in a grid of `'1'` (land) and `'0'` (water)?
2. What finds the fewest steps between two cells of a maze, and why?
3. Courses have prerequisites. How do you decide whether all can be finished?
4. Edges arrive one by one; after each, report the number of connected groups. What structure?
5. Write the shape of a backtracking function that generates all subsets.

*Answers.* (1) Scan every cell; for each unvisited land cell, flood it (DFS or BFS) and count one island. (2) BFS: it explores cells in order of distance, so the first time it reaches the target is the shortest. (3) Topological sort (Kahn's algorithm): if every course can be removed in an order with no remaining prerequisites, yes; a cycle means no. (4) Union-find: each union of two different groups reduces the count by one. (5) `go(i)`: if `i == n`, save a copy of `current`; else `go(i + 1)` without item `i`, then append it, `go(i + 1)`, pop it.

---

## Contents

1. Graphs: modelling, representation, and traversal
2. Grids as graphs
3. Shortest paths
4. Topological sort and cycles in directed graphs
5. Union-find and minimum spanning trees
6. Backtracking
7. Mixed review, the Level 4 test, and the cheat sheet
8. Recognition training

---

## Chapter 1: Graphs: modelling, representation, and traversal

**How to read this chapter.** **Part A** starts from a map of friendships, turns it into an **adjacency list**, and discovers BFS and DFS by asking "who can I reach?" and "what stops me from going around in circles?" (the **visited** set). **Part B** teaches the most important graph skill, which is not an algorithm at all: **modelling**: deciding what the nodes and edges are when the problem does not say "graph". **Part C** is practice.

---

### Part A: Understand the tool

#### 1.1 What problem does this solve?

Many problems are about **things and connections**:

- Cities and roads: can I drive from A to B? What is the shortest route?
- People and friendships: how many separate friend groups are there?
- Courses and prerequisites: in what order can I take them?
- Words that differ by one letter: how many changes turn `hit` into `cog`?
- Lock combinations: how many wheel turns from `0000` to `0202`?

A **graph** captures all of these: **nodes** (vertices) and **edges** (connections). Edges can be **directed** (one-way: "A is a prerequisite of B") or **undirected** (two-way: friendship), and **weighted** (a road's length) or **unweighted**.

In one sentence: *write the things as nodes and the connections as an adjacency list; then explore from a start, remembering where you have been so that cycles do not trap you.*

#### 1.2 Try it first

Fifteen minutes, with a pencil.

> **Warm-up A.** Friendships: `0–1, 1–2, 3–4`. Draw them. How many friend groups are there? Can person `0` reach person `2`? Person `4`?
>
> **Warm-up B.** A graph has edges `0–1, 1–2, 2–0, 2–3`. Starting at `0`, list every node you can reach. What happens if you "follow edges until you run out" without remembering where you have been?

#### 1.3 Building the idea from nothing

##### Step 1: Representations

The same graph, three ways:

```text
edges: 0–1, 0–2, 1–2, 2–3          (undirected)

edge list:          [(0, 1), (0, 2), (1, 2), (2, 3)]

adjacency matrix:        0 1 2 3
                     0 [ 0 1 1 0 ]
                     1 [ 1 0 1 0 ]
                     2 [ 1 1 0 1 ]
                     3 [ 0 0 1 0 ]

adjacency list:     0: [1, 2]
                    1: [0, 2]
                    2: [0, 1, 3]
                    3: [2]
```

| Representation | Space | "Is there an edge u–v?" | "Neighbors of u" | Use when |
|---|---|---|---|---|
| edge list | `O(E)` | `O(E)` | `O(E)` | input format; Kruskal (Chapter 5) |
| matrix | `O(V²)` | `O(1)` | `O(V)` | small, dense graphs |
| **adjacency list** | `O(V + E)` | `O(degree)` | `O(degree)` | **almost always** |

(`V` = number of nodes, `E` = number of edges.)

```python
from collections import defaultdict, deque

def build_graph(n, edges, directed=False):
    graph = defaultdict(list)                    # or [[] for _ in range(n)]
    for u, v in edges:
        graph[u].append(v)
        if not directed:
            graph[v].append(u)                   # undirected: add both directions
    return graph

g = build_graph(4, [(0, 1), (0, 2), (1, 2), (2, 3)])
assert sorted(g[2]) == [0, 1, 3] and g[3] == [2]
```

##### Step 2: Exploring, and why we need `visited` (Warm-up B)

From `0` in `0–1, 1–2, 2–0, 2–3`: go to `1`, then `2`, then back to `0`, then `1` again... **forever**. Trees have no cycles, so Book 4 never needed to remember anything. Graphs do.

**◆ Cover this. What is the smallest fix?** Remember every node you have already reached, in a **set**. Never enter a node twice.

**Depth-first search (DFS):** go as far as you can along one path, then back up and try the next neighbor.

```python
def dfs_reach(graph, start):
    seen = {start}
    stack = [start]
    while stack:
        node = stack.pop()
        for nb in graph[node]:
            if nb not in seen:
                seen.add(nb)                     # mark when PUSHING, so nothing is pushed twice
                stack.append(nb)
    return seen

g = build_graph(4, [(0, 1), (1, 2), (2, 0), (2, 3)])
assert dfs_reach(g, 0) == {0, 1, 2, 3}
```

The recursive form is shorter (fine when the graph is not too deep for Python's recursion limit):

```python
def dfs_recursive(graph, node, seen):
    seen.add(node)
    for nb in graph[node]:
        if nb not in seen:
            dfs_recursive(graph, nb, seen)
    return seen

assert dfs_recursive(g, 0, set()) == {0, 1, 2, 3}
```

**Breadth-first search (BFS):** explore in **rings**: first every neighbor of the start (distance 1), then their unvisited neighbors (distance 2), and so on. A **queue** gives exactly that order (Book 3, Chapter 3).

```python
def bfs_distances(graph, start):
    dist = {start: 0}
    queue = deque([start])
    while queue:
        node = queue.popleft()
        for nb in graph[node]:
            if nb not in dist:                   # dist doubles as the visited set
                dist[nb] = dist[node] + 1
                queue.append(nb)
    return dist

assert bfs_distances(g, 0) == {0: 0, 1: 1, 2: 1, 3: 2}
```

| step | dequeue | new neighbors | queue after | distances |
|---|---|---|---|---|
| 1 | 0 | 1, 2 | [1, 2] | 0:0, 1:1, 2:1 |
| 2 | 1 | (0, 2 seen) | [2] | |
| 3 | 2 | 3 | [3] | 3:2 |
| 4 | 3 | (2 seen) | [] | |

**◆ Cover this. Why does BFS give the fewest edges to every node?** It processes nodes in order of distance: every node at distance `d` is dequeued before any node at distance `d + 1`. So the first time a node is reached, it is reached by a shortest path.

##### Step 3: Connected components (Warm-up A)

A **component** is a group of nodes that can all reach each other. Count them: loop over **every** node; each time you find one not yet seen, explore from it (it starts a new component).

```python
def count_components(n, edges):
    graph = build_graph(n, edges)
    seen, count = set(), 0
    for node in range(n):
        if node not in seen:
            count += 1
            seen.add(node)
            stack = [node]
            while stack:
                cur = stack.pop()
                for nb in graph[cur]:
                    if nb not in seen:
                        seen.add(nb)
                        stack.append(nb)
    return count

assert count_components(5, [(0, 1), (1, 2), (3, 4)]) == 2
assert count_components(3, []) == 3                  # isolated nodes are components too
```

**◆ Cover this. Why loop over `range(n)` and not just over the nodes that appear in `edges`?** A node with no edges never appears in the edge list, but it is still a component.

> **The idea in plain words.** A graph is nodes plus lists of neighbors. Explore from a start, keeping a visited set. DFS goes deep with a stack; BFS goes in rings with a queue, which gives shortest step counts.

**One picture.** DFS: exploring a cave system, following each tunnel to its end before trying the next. BFS: a rumor spreading through a town, one round of conversations at a time.

#### 1.4 The tool: the templates

```python
# fragment: the two templates (graph: node -> list of neighbors)
def dfs(start):
    seen, stack = {start}, [start]
    while stack:
        node = stack.pop()
        visit(node)
        for nb in graph[node]:
            if nb not in seen:
                seen.add(nb); stack.append(nb)

def bfs(start):
    dist, queue = {start: 0}, deque([start])
    while queue:
        node = queue.popleft()
        for nb in graph[node]:
            if nb not in dist:
                dist[nb] = dist[node] + 1; queue.append(nb)
```

**Four decisions:**

| Decision | Options |
|---|---|
| Nodes and edges | what are they? (Section 1.9) |
| DFS or BFS | BFS for fewest steps / levels; DFS for reachability, components, cycles, paths |
| Where to mark visited | **when you add to the stack/queue** (avoids duplicates); recursive DFS marks on entry |
| One start or all | all nodes in a loop for components; several starts together for multi-source BFS |

#### 1.5 Why it is correct

**Reachability:** every node reachable from the start is eventually added: if `u` is reached and `u–v` is an edge, `v` is added when `u`'s neighbors are scanned (unless it was added already). Nothing is added twice, because of `seen`.

**BFS distances:** *invariant:* the queue holds nodes in order of non-decreasing distance, and their distances differ by at most one. A node's distance is set when it is first reached, from a node one step closer, so it is the shortest.

#### 1.6 What it costs

Each node is added once; each edge is examined once (twice for undirected graphs, once from each end): **`O(V + E)`** time and `O(V)` extra space. With an adjacency matrix it becomes `O(V²)`.

---

### Part B: Use the tool

#### 1.7 When to use it: three questions

1. **Are there things with connections between them**, even if the problem never says "graph"?
2. **Is the question about reaching, grouping, or the fewest steps?** → DFS/BFS, components, BFS.
3. **Can a state change into another state by one move?** → the states are nodes, the moves are edges (an implicit graph).

**Words:** "connected", "reachable", "path", "network", "friends", "islands", "provinces", "components", "shortest", "minimum number of steps/moves/transformations", "neighbors", "spread", "infect", "prerequisite", "dependency".

#### 1.8 When NOT to use plain BFS/DFS

| Situation | Why | Use instead |
|---|---|---|
| Edges have different weights | BFS counts edges, not total weight | Dijkstra (Chapter 3) |
| Order of tasks with dependencies | reachability is not an order | topological sort (Chapter 4) |
| Edges arrive over time; "are these connected now?" | re-running DFS each time is slow | union-find (Chapter 5) |
| All arrangements/choices must be generated | it is a search over partial solutions | backtracking (Chapter 6) |
| The graph is a tree | no cycles: no `visited` needed | tree recursion (Book 4) |

#### 1.9 Modelling: what are the nodes and edges? (the key skill)

Most graph problems hide the graph. Ask:

> **"What are the *things* (or *states*)? Which pairs are connected by one *move*? Is the connection one-way or two-way, and does it have a cost?"**

| Problem | Nodes | Edges | Kind |
|---|---|---|---|
| Friend groups / provinces | people | friendships | undirected |
| Course schedule | courses | prerequisite → course | directed |
| Number of islands | land cells | adjacent land cells | undirected grid |
| Word ladder | words | differ by one letter | undirected, implicit |
| Open the lock | 4-digit states | turn one wheel by one | undirected, implicit, 10⁴ nodes |
| Bus routes | **routes** (not stops!) | two routes share a stop | undirected |
| Evaluate division (`a / b = 2`) | variables | `a → b` weight 2, `b → a` weight 1/2 | weighted, directed |
| Clone a graph | nodes | given | |
| Minimum knight moves | squares | knight moves | implicit, infinite |

**Implicit graphs.** You do not need to build an adjacency list when you can **generate the neighbors** of a state on the fly. Open the Lock has 10,000 states; each has 8 neighbors (4 wheels × up or down). Generate them inside the BFS.

**Worked derivation: Open the Lock.** *A lock shows `0000`. Each move turns one wheel up or down by one (9 wraps to 0). Some states are dead ends (`deadends`). Fewest moves to reach `target`, or −1.*

1. *Nodes:* the 10,000 strings `0000`–`9999`. *Edges:* one wheel turn. *Unweighted:* each move costs 1. → **BFS**.
2. *Neighbors:* for each position, `+1` and `−1` modulo 10.
3. *Dead ends:* never enter them (put them in `seen` from the start). If `0000` is a dead end, the answer is −1.

```python
def open_lock(deadends, target):
    start = "0000"
    seen = set(deadends)
    if start in seen:
        return -1
    seen.add(start)
    queue = deque([(start, 0)])
    while queue:
        state, moves = queue.popleft()
        if state == target:
            return moves
        for i in range(4):
            d = int(state[i])
            for step in (1, -1):
                nxt = state[:i] + str((d + step) % 10) + state[i + 1:]
                if nxt not in seen:
                    seen.add(nxt)
                    queue.append((nxt, moves + 1))
    return -1

assert open_lock(["0201", "0101", "0102", "1212", "2002"], "0202") == 6
assert open_lock(["8888"], "0009") == 1
assert open_lock(["0000"], "8888") == -1
```

#### 1.10 The families

| Family | Tool | Example |
|---|---|---|
| **Reachability** | DFS/BFS | Find if a path exists, keys and rooms |
| **Components** | loop + DFS (or union-find) | Number of provinces, connected components |
| **Fewest steps (unweighted)** | BFS | Word ladder, open the lock, knight moves |
| **Multi-source** | BFS from all sources at once | Rotting oranges, walls and gates (Chapter 2) |
| **Bipartite / two-coloring** | BFS/DFS with colors | Is graph bipartite, possible bipartition |
| **Copy / clone** | DFS with a dict old → new | Clone graph |
| **Cycles (undirected)** | DFS tracking the parent, or union-find | Graph valid tree, redundant connection |

#### 1.11 Reductions

**Is the graph a tree?** A graph with `n` nodes is a tree exactly when it has `n − 1` edges **and** is connected (one component). Then it cannot contain a cycle.

**Bipartite** = "can the nodes be split into two teams so every edge joins different teams?" Color the start `0`, its neighbors `1`, their neighbors `0`... A conflict (an edge between two same-colored nodes) means no. Equivalent to "the graph has no odd cycle".

```python
def is_bipartite(graph_list):
    color = {}
    for start in range(len(graph_list)):
        if start in color:
            continue
        color[start] = 0
        queue = deque([start])
        while queue:
            u = queue.popleft()
            for v in graph_list[u]:
                if v not in color:
                    color[v] = 1 - color[u]      # the other team
                    queue.append(v)
                elif color[v] == color[u]:
                    return False                 # an edge inside one team
    return True

assert is_bipartite([[1, 3], [0, 2], [1, 3], [0, 2]]) is True        # a square
assert is_bipartite([[1, 2, 3], [0, 2], [0, 1, 3], [0, 2]]) is False  # contains a triangle
```

---

### Part C: Practice

#### 1.12 Worked problems, with the thinking written out

##### Problem 1: Number of Provinces (adjacency matrix input)

**Restate.** `is_connected[i][j] = 1` if cities `i` and `j` are directly connected. Count the groups.

**Think.** Components. The input is a matrix: the neighbors of `i` are the `j` with a `1`.

```python
def find_circle_num(is_connected):
    n = len(is_connected)
    seen, count = set(), 0
    for i in range(n):
        if i in seen:
            continue
        count += 1
        stack = [i]
        seen.add(i)
        while stack:
            u = stack.pop()
            for v in range(n):
                if is_connected[u][v] and v not in seen:
                    seen.add(v)
                    stack.append(v)
    return count

assert find_circle_num([[1, 1, 0], [1, 1, 0], [0, 0, 1]]) == 2
assert find_circle_num([[1, 0, 0], [0, 1, 0], [0, 0, 1]]) == 3
```

`O(n²)`: the matrix itself has `n²` entries.

##### Problem 2: Clone Graph

**Restate.** Deep-copy a connected undirected graph given one node.

**Think.** DFS (or BFS) with a dict `original → copy`. The dict is also the visited set: when you meet a node already copied, reuse its copy (this handles cycles).

```python
class GNode:
    def __init__(self, val, neighbors=None):
        self.val, self.neighbors = val, neighbors or []

def clone_graph(node):
    if node is None:
        return None
    copies = {node: GNode(node.val)}
    stack = [node]
    while stack:
        cur = stack.pop()
        for nb in cur.neighbors:
            if nb not in copies:
                copies[nb] = GNode(nb.val)
                stack.append(nb)
            copies[cur].neighbors.append(copies[nb])
    return copies[node]

a, b, c, d = GNode(1), GNode(2), GNode(3), GNode(4)
a.neighbors, b.neighbors, c.neighbors, d.neighbors = [b, d], [a, c], [b, d], [a, c]
ca = clone_graph(a)
assert ca is not a and ca.val == 1 and [n.val for n in ca.neighbors] == [2, 4]
assert ca.neighbors[0].neighbors[0] is ca                    # the cycle is preserved in the copy
```

##### Problem 3: Word Ladder

**Restate.** Fewest words in a transformation sequence from `begin` to `end`, changing one letter at a time, every word in `word_list`. Return the count of words (including both ends), or 0.

**Think.**
1. *Nodes:* words. *Edges:* differ in exactly one letter. *Unweighted* → BFS.
2. *Generating neighbors:* comparing every pair of words is `O(N² × L)`. Instead, for each position replace the letter with every `a..z` and check membership in a **set**: `O(26 × L)` per word.
3. Remove words from the set when visited (the set doubles as "not yet seen").

```python
def ladder_length(begin, end, word_list):
    words = set(word_list)
    if end not in words:
        return 0
    queue = deque([(begin, 1)])
    words.discard(begin)
    while queue:
        word, steps = queue.popleft()
        if word == end:
            return steps
        for i in range(len(word)):
            for ch in "abcdefghijklmnopqrstuvwxyz":
                nxt = word[:i] + ch + word[i + 1:]
                if nxt in words:
                    words.remove(nxt)            # visited
                    queue.append((nxt, steps + 1))
    return 0

assert ladder_length("hit", "cog", ["hot", "dot", "dog", "lot", "log", "cog"]) == 5
assert ladder_length("hit", "cog", ["hot", "dot", "dog", "lot", "log"]) == 0
```

`hit → hot → dot → dog → cog`: 5 words.

##### Problem 4: Graph Valid Tree

**Think.** A tree on `n` nodes has exactly `n − 1` edges and is connected.

```python
def valid_tree(n, edges):
    if len(edges) != n - 1:
        return False
    return count_components(n, edges) == 1

assert valid_tree(5, [(0, 1), (0, 2), (0, 3), (1, 4)]) is True
assert valid_tree(5, [(0, 1), (1, 2), (2, 3), (1, 3), (1, 4)]) is False
```

##### Problem 5: Keys and Rooms (reachability)

**Restate.** Room 0 is open. Each room holds keys to other rooms. Can you visit every room?

```python
def can_visit_all_rooms(rooms):
    seen, stack = {0}, [0]
    while stack:
        for key in rooms[stack.pop()]:
            if key not in seen:
                seen.add(key)
                stack.append(key)
    return len(seen) == len(rooms)

assert can_visit_all_rooms([[1], [2], [3], []]) is True
assert can_visit_all_rooms([[1, 3], [3, 0, 1], [2], [0]]) is False
```

##### Problem 6: Bus Routes (modelling the right nodes)

**Restate.** `routes[i]` is the list of stops of bus `i`. Fewest **buses** to travel from `source` to `target`.

**Think.**
1. *Stops as nodes* would count stops, not buses.
2. *Buses* are what we count, so BFS over **buses**: two buses are connected if they share a stop.
3. Build `stop → buses`. Start with every bus through `source` (1 bus); expand through shared stops; finish when a bus passes `target`.

```python
def num_buses_to_destination(routes, source, target):
    if source == target:
        return 0
    stop_to_buses = defaultdict(list)
    for bus, stops in enumerate(routes):
        for s in stops:
            stop_to_buses[s].append(bus)
    seen_bus = set(stop_to_buses[source])
    queue = deque((bus, 1) for bus in stop_to_buses[source])
    seen_stop = {source}
    while queue:
        bus, count = queue.popleft()
        for stop in routes[bus]:
            if stop == target:
                return count
            if stop in seen_stop:
                continue
            seen_stop.add(stop)
            for nxt in stop_to_buses[stop]:
                if nxt not in seen_bus:
                    seen_bus.add(nxt)
                    queue.append((nxt, count + 1))
    return -1

assert num_buses_to_destination([[1, 2, 7], [3, 6, 7]], 1, 6) == 2
assert num_buses_to_destination([[7, 12], [4, 5, 15], [6], [15, 19], [9, 12, 13]], 15, 12) == -1
```

#### 1.13 Variations: what changes in a new problem

| Variation | What changes |
|---|---|
| Directed edges | add only `u → v` |
| Return the path, not just the distance | store `parent[v] = u`; walk back from the target |
| Several start nodes | put them all in the queue at distance 0 |
| Bidirectional BFS | search from both ends; stop when the frontiers meet (much faster on huge implicit graphs) |
| States with extra information (keys held, steps left) | the node is a tuple `(position, extra)` |
| Count shortest paths | BFS keeping a count per node: add counts from every predecessor at distance `d − 1` |

```python
def shortest_path(graph, start, goal):
    parent = {start: None}
    queue = deque([start])
    while queue:
        u = queue.popleft()
        if u == goal:
            path = []
            while u is not None:
                path.append(u)
                u = parent[u]
            return path[::-1]
        for v in graph[u]:
            if v not in parent:
                parent[v] = u
                queue.append(v)
    return None

g2 = build_graph(5, [(0, 1), (1, 2), (0, 3), (3, 4), (4, 2)])
assert shortest_path(g2, 0, 2) == [0, 1, 2]
assert shortest_path(g2, 0, 4) == [0, 3, 4]
```

#### 1.14 Mistakes, with inputs that expose them

| Mistake | Failing input | What goes wrong |
|---|---|---|
| No visited set | any graph with a cycle | infinite loop |
| Marking visited when **popping** instead of when pushing | a dense graph | nodes pushed many times; slow (and wrong distances in some BFS variants) |
| Adding only one direction for undirected edges | `0–1` searched from 1 | cannot go back to 0 |
| Looping only over nodes in the edge list | isolated nodes | missed components |
| DFS for "fewest steps" | grid maze | DFS finds *a* path, not the shortest |
| Comparing all pairs to build an implicit graph | Word Ladder with 5,000 words | `O(N² L)` |
| Recursion on a long path | 10⁵ nodes in a line | `RecursionError` |

#### 1.15 Logic-building drills

**D1. Trace** BFS from `0` on `0–1, 0–2, 1–3, 2–3, 3–4`. Write the queue and distances after each step.
**D2. Model.** For each, name the nodes, edges and tool: (a) "minimum number of mutations to turn one gene string into another, using a bank of valid genes"; (b) "can you reach index `n − 1` if from `i` you may jump to `i ± arr[i]`?"; (c) "the number of groups of accounts that share an email".
**D3. Spot the bug.**

```python
def bfs_bad(graph, start):
    seen, queue = set(), deque([start])
    while queue:
        u = queue.popleft()
        seen.add(u)
        for v in graph[u]:
            if v not in seen:
                queue.append(v)
    return seen
```

**D4. Rearrange** BFS distances:

```text
A.                 dist[nb] = dist[node] + 1
B.     return dist
C.         node = queue.popleft()
D.     while queue:
E.             if nb not in dist:
F.     dist, queue = {start: 0}, deque([start])
G.         for nb in graph[node]:
H.                 queue.append(nb)
I. def bfs_distances(graph, start):
```

*Answers.* D1. Dequeue 0 → add 1, 2 (dist 1). Dequeue 1 → add 3 (dist 2). Dequeue 2 → 3 already seen. Dequeue 3 → add 4 (dist 3). Dequeue 4. Distances `{0:0, 1:1, 2:1, 3:2, 4:3}`. D2. (a) genes; differ by one character and in the bank; BFS (like Word Ladder). (b) indices; `i → i ± arr[i]` within bounds; BFS or DFS reachability. (c) accounts (or emails); share an email; union-find or DFS components (Chapter 5). D3. It marks nodes when **dequeuing**, so a node can be enqueued many times before it is first dequeued (correct reachability, but slow, and on a dense graph the queue explodes). Mark when enqueuing. D4. I, F, D, C, G, E, A, H, B.

#### 1.16 Exercises with answers

**Easy.** (1) *Find if Path Exists in Graph.* (2) *Find the Town Judge* (trusted by everyone else, trusts nobody).
**Medium.** (3) *Minimum Genetic Mutation.* (4) *Jump Game III* (D2b). (5) *Is Graph Bipartite?* (above).
**Hard.** (6) *Shortest Path Visiting All Nodes* (BFS over states `(node, visited mask)`).

```python
# 1
def valid_path(n, edges, source, destination):
    return destination in dfs_reach(build_graph(n, edges), source)
assert valid_path(3, [(0, 1), (1, 2), (2, 0)], 0, 2) is True
assert valid_path(6, [(0, 1), (0, 2), (3, 5), (5, 4), (4, 3)], 0, 5) is False

# 2: in-degree minus out-degree must be n - 1
def find_judge(n, trust):
    score = [0] * (n + 1)
    for a, b in trust:
        score[a] -= 1
        score[b] += 1
    for person in range(1, n + 1):
        if score[person] == n - 1:
            return person
    return -1
assert find_judge(3, [[1, 3], [2, 3]]) == 3
assert find_judge(3, [[1, 3], [2, 3], [3, 1]]) == -1

# 3
def min_mutation(start, end, bank):
    genes = set(bank)
    if end not in genes:
        return -1
    queue, seen = deque([(start, 0)]), {start}
    while queue:
        g, steps = queue.popleft()
        if g == end:
            return steps
        for i in range(len(g)):
            for ch in "ACGT":
                nxt = g[:i] + ch + g[i + 1:]
                if nxt in genes and nxt not in seen:
                    seen.add(nxt)
                    queue.append((nxt, steps + 1))
    return -1
assert min_mutation("AACCGGTT", "AACCGGTA", ["AACCGGTA"]) == 1
assert min_mutation("AACCGGTT", "AAACGGTA", ["AACCGGTA", "AACCGCTA", "AAACGGTA"]) == 2

# 4
def can_reach(arr, start):
    seen, stack = {start}, [start]
    while stack:
        i = stack.pop()
        if arr[i] == 0:
            return True
        for j in (i + arr[i], i - arr[i]):
            if 0 <= j < len(arr) and j not in seen:
                seen.add(j)
                stack.append(j)
    return False
assert can_reach([4, 2, 3, 0, 3, 1, 2], 5) is True
assert can_reach([3, 0, 2, 1, 2], 2) is False

# 6
def shortest_path_length(graph):
    n = len(graph)
    full = (1 << n) - 1
    queue = deque((i, 1 << i, 0) for i in range(n))       # start anywhere
    seen = {(i, 1 << i) for i in range(n)}
    while queue:
        node, mask, d = queue.popleft()
        if mask == full:
            return d
        for nb in graph[node]:
            state = (nb, mask | (1 << nb))
            if state not in seen:
                seen.add(state)
                queue.append((nb, state[1], d + 1))
    return 0
assert shortest_path_length([[1, 2, 3], [0], [0], [0]]) == 4
assert shortest_path_length([[1], [0, 2, 4], [1, 3, 4], [2], [1, 2]]) == 4
```

(6) The trick is the **state**: being at node 2 having visited `{0, 1, 2}` is different from being at node 2 having visited `{2, 3}`. A bitmask of visited nodes is part of the node. States: `n × 2ⁿ`.

#### 1.17 Interview questions

**Q: Adjacency list or matrix?** A list for most graphs (`O(V + E)` space, fast neighbor iteration); a matrix for small dense graphs or when you need `O(1)` edge checks.

**Q: BFS or DFS?** BFS for the fewest edges and level-by-level questions; DFS for reachability, components, cycles, and exploring paths. Both are `O(V + E)`.

**Q: Why mark visited when enqueuing?** So each node enters the queue once; marking on dequeue lets the same node be enqueued many times.

**Q: How do you find connected components?** Loop over all nodes; each unvisited node starts a DFS/BFS that marks its whole component.

**Q: What is an implicit graph?** One where neighbors are generated from the state (lock combinations, words) instead of stored; BFS works the same way.

#### 1.18 The ladder: from basic to advanced

| Rung | Problem | New idea | The question that unlocks it |
|---|---|---|---|
| 1 | Find if Path Exists | adjacency list + visited | "Can I reach it?" |
| 2 | Find the Town Judge | degrees | "What do edge counts tell me?" |
| 3 | Number of Provinces | components loop | "How many separate groups?" |
| 4 | Keys and Rooms | reachability as DFS | "What are the nodes?" |
| 5 | Clone Graph | old → new dict as visited | "How do I handle cycles in a copy?" |
| 6 | Is Graph Bipartite | two-coloring | "Can two teams split every edge?" |
| 7 | Open the Lock | implicit graph BFS | "What are the states and moves?" |
| 8 | Word Ladder | generate neighbors via a set | "How do I avoid comparing all pairs?" |
| 9 | Bus Routes | choose the right nodes | "What am I counting?" |
| 10 | Shortest Path Visiting All Nodes | state = (node, mask) | "What else must the node remember?" |

#### 1.19 Pattern card and problem list

| Part | Content |
|---|---|
| **Signal** | things + connections; reach; groups; fewest steps; states and moves |
| **Idea** | adjacency list + visited set; DFS (stack) goes deep, BFS (queue) goes by distance |
| **Template** | the two fragments in 1.4 |
| **Invariant** | every node is added to the stack/queue at most once |
| **Traps** | no visited; marking on pop; one-directional undirected edges; isolated nodes; DFS for shortest |

| Problem | Difficulty | Hint 1 | Hint 2 |
|---|---|---|---|
| Number of Provinces | medium | components | matrix neighbors |
| Clone Graph | medium | dict old → new | it is the visited set |
| Word Ladder | hard | BFS | `26 × L` neighbors via a set |
| Open the Lock | medium | 10⁴ states | dead ends pre-visited |
| Is Graph Bipartite | medium | two colors | check every component |
| Graph Valid Tree | medium | `n − 1` edges | connected |

#### 1.20 Recall quiz (close the book)

1. Compare the three representations and say which you use by default.
2. Why does a graph traversal need a visited set when a tree traversal does not?
3. Why does BFS find the fewest edges?
4. How do you count components, and why loop over all nodes?
5. Model Open the Lock as a graph.
6. When is a graph a tree?

#### 1.21 Recap

- A **graph** is nodes and edges (directed or not, weighted or not). Store it as an **adjacency list**.
- **Traverse** with a visited set: **DFS** (stack or recursion) for reachability, components, paths; **BFS** (queue) for the fewest steps and levels. Both `O(V + E)`.
- **Model first:** what are the nodes (things or states) and the edges (one move)? Generate neighbors on the fly for implicit graphs.
- Mark visited when pushing; loop over all nodes for components; a tree has `n − 1` edges and is connected; bipartite = two-coloring without conflict.

---

## Chapter 2: Grids as graphs

**How to read this chapter.** A grid is a graph you never have to build: each cell is a node, and its up/down/left/right neighbors are its edges. **Part A** turns Book 2's coordinate habits (direction lists, bounds checks) into **flood fill** (DFS) and **level-by-level spreading** (BFS). **Part B** teaches the three ideas that turn hard-looking grid problems into easy ones: **multi-source BFS** (start from every source at once), **reverse thinking** (search from the target or the border instead), and **adding state to a cell** (keys held, obstacles removed). **Part C** is practice.

---

### Part A: Understand the tool

#### 2.1 What problem does this solve?

Maps, mazes, images, game boards:

- How many islands are in this map?
- How many minutes until all oranges rot?
- Fewest steps from the entrance to an exit?
- Which cells can water flow from to both oceans?

Each is a graph question on the grid's implicit graph. The work is in **choosing what to search from** and **what counts as a step**.

In one sentence: *treat each cell as a node and its in-bounds neighbors as edges; flood regions with DFS, measure distances with BFS, and start the search from wherever makes the question easy.*

#### 2.2 Try it first

Fifteen minutes, with a pencil.

```text
1 1 0 0 0
1 1 0 0 0
0 0 1 0 0
0 0 0 1 1
```

> **Warm-up A: Number of Islands.** Count the islands (groups of `1`s connected up, down, left or right). (Answer: 3.)
>
> **Warm-up B: Rotting Oranges.** In `[[2, 1, 1], [1, 1, 0], [0, 1, 1]]`, `2` is rotten, `1` is fresh. Each minute, every fresh orange next to a rotten one rots. How many minutes until none are fresh? (Answer: 4.) What if there were **two** rotten oranges at the start?

#### 2.3 Building the idea from nothing

##### Step 1: The grid is a graph

Each cell `(r, c)` is a node. Its neighbors are the in-bounds cells one step up, down, left or right (Book 2, Chapter 8). No adjacency list is needed.

```python
from collections import deque

DIRS = [(1, 0), (-1, 0), (0, 1), (0, -1)]

def neighbors(r, c, rows, cols):
    for dr, dc in DIRS:
        nr, nc = r + dr, c + dc
        if 0 <= nr < rows and 0 <= nc < cols:
            yield nr, nc
```

##### Step 2: Flood fill = components (Warm-up A)

To count islands: scan every cell. At an unvisited land cell, **flood** its whole island (mark every connected land cell as visited) and count one.

**◆ Cover this. You could keep a separate `visited` set. What is a cheaper way, if you may change the grid?** Overwrite visited land with water (`'0'`), so it is never counted again. ("Sinking" the island.) If the input must not change, use a set or a copy.

```python
def num_islands(grid):
    rows, cols = len(grid), len(grid[0])
    count = 0
    for r in range(rows):
        for c in range(cols):
            if grid[r][c] == "1":
                count += 1
                grid[r][c] = "0"                     # sink it when PUSHING
                stack = [(r, c)]
                while stack:
                    cr, cc = stack.pop()
                    for nr, nc in neighbors(cr, cc, rows, cols):
                        if grid[nr][nc] == "1":
                            grid[nr][nc] = "0"
                            stack.append((nr, nc))
    return count

g = [list("11000"), list("11000"), list("00100"), list("00011")]
assert num_islands(g) == 3
assert num_islands([list("0")]) == 0
```

##### Step 3: Spreading = BFS levels (Warm-up B)

Rot spreads one ring per minute: **BFS**, where each level is one minute. With **two** rotten oranges at the start, the rot spreads from **both at once**. Do not run BFS from each one separately: put **all** of them in the queue at minute 0. This is **multi-source BFS**.

**◆ Cover this. Why is multi-source BFS correct?** Imagine an invisible "super source" connected to every rotten orange by a zero-length edge. One BFS from the super source reaches every cell at its distance to the **nearest** source. Putting all sources in the queue at distance 0 is exactly that.

```python
def oranges_rotting(grid):
    rows, cols = len(grid), len(grid[0])
    queue, fresh = deque(), 0
    for r in range(rows):
        for c in range(cols):
            if grid[r][c] == 2:
                queue.append((r, c))                 # every source starts at minute 0
            elif grid[r][c] == 1:
                fresh += 1
    minutes = 0
    while queue and fresh:
        for _ in range(len(queue)):                  # one level = one minute
            r, c = queue.popleft()
            for nr, nc in neighbors(r, c, rows, cols):
                if grid[nr][nc] == 1:
                    grid[nr][nc] = 2
                    fresh -= 1
                    queue.append((nr, nc))
        minutes += 1
    return minutes if fresh == 0 else -1

assert oranges_rotting([[2, 1, 1], [1, 1, 0], [0, 1, 1]]) == 4
assert oranges_rotting([[2, 1, 1], [0, 1, 1], [1, 0, 1]]) == -1       # the bottom-left orange is cut off
assert oranges_rotting([[0, 2]]) == 0
```

```text
minute 0      minute 1      minute 2      minute 3      minute 4
2 1 1         2 2 1         2 2 2         2 2 2         2 2 2
1 1 0         2 1 0         2 2 0         2 2 0         2 2 0
0 1 1         0 1 1         0 1 1         0 2 1         0 2 2
```

The loop condition `while queue and fresh` stops as soon as nothing is fresh, so the last level does not add an extra minute.

##### Step 4: Shortest path in a maze

Fewest steps from the top-left to the bottom-right of a 0/1 grid (`0` = open), here allowing **8 directions** (Shortest Path in Binary Matrix). BFS, counting cells on the path.

```python
def shortest_path_binary_matrix(grid):
    n = len(grid)
    if grid[0][0] or grid[n - 1][n - 1]:
        return -1
    dirs8 = [(dr, dc) for dr in (-1, 0, 1) for dc in (-1, 0, 1) if dr or dc]
    queue = deque([(0, 0, 1)])
    grid[0][0] = 1                                   # mark visited
    while queue:
        r, c, d = queue.popleft()
        if (r, c) == (n - 1, n - 1):
            return d
        for dr, dc in dirs8:
            nr, nc = r + dr, c + dc
            if 0 <= nr < n and 0 <= nc < n and grid[nr][nc] == 0:
                grid[nr][nc] = 1
                queue.append((nr, nc, d + 1))
    return -1

assert shortest_path_binary_matrix([[0, 1], [1, 0]]) == 2
assert shortest_path_binary_matrix([[0, 0, 0], [1, 1, 0], [1, 1, 0]]) == 4
assert shortest_path_binary_matrix([[1, 0, 0], [1, 1, 0], [1, 1, 0]]) == -1
```

> **The idea in plain words.** Cells are nodes, neighbors are edges. Flood regions with DFS; measure "how many steps" with BFS; put all sources in the queue at once when spreading starts in several places.

**One picture.** Ink dropped on a sheet of paper (flood fill), or several pebbles dropped into a pond at the same moment (multi-source BFS): the ripples spread together and meet.

#### 2.4 The tool: the recipe

| Decision | Question |
|---|---|
| **Cells** | which cells are nodes (land? open? any?) |
| **Neighbors** | 4 or 8 directions; any rule (height difference, same color)? |
| **Visited** | overwrite the grid, or a set, or a `dist` matrix |
| **Search** | DFS for regions; BFS for steps; multi-source BFS for spreading/nearest |
| **Start** | from every cell (components), from the sources, from the target, or from the border |

#### 2.5 Why it is correct

Flood fill visits exactly the cells reachable from the start through allowed cells (graph reachability). Multi-source BFS computes, for every cell, the distance to the nearest source: it is BFS from a virtual node joined to every source.

#### 2.6 What it costs

Each cell is visited once and has at most 4 (or 8) neighbors: **`O(R × C)`** time, `O(R × C)` space in the worst case (the queue, the stack, or the visited set). Recursive DFS on a 1000 × 1000 grid can reach depth 10⁶: use an explicit stack in Python.

---

### Part B: Use the tool

#### 2.7 When to use it: three questions

1. **Is the input a grid, and is the question about regions, reachability or steps?**
2. **Does something spread, or does each cell need the distance to the nearest of several sources?** → multi-source BFS.
3. **Is it easier to search from the target, from the border, or from the sources than from each cell?** → reverse the search.

**Words:** "islands", "regions", "connected cells", "flood fill", "surrounded", "spread", "rot", "infect", "minutes", "nearest", "distance to the closest", "shortest path in a maze", "escape", "reach the border", "flow to the ocean".

#### 2.8 When NOT to use plain BFS/DFS on the grid

| Situation | Why | Use instead |
|---|---|---|
| Moving costs differ by cell (or 0 or 1) | BFS counts steps, not cost | Dijkstra or 0-1 BFS (Chapter 3) |
| Minimize the *maximum* height difference along a path | not a sum of steps | Dijkstra with `max` or binary search + BFS (Chapter 3) |
| You may break `k` walls | the cell alone is not the whole state | BFS over `(r, c, walls_left)` |
| Dynamic water levels / islands appearing | re-running flood fill each time | union-find (Chapter 5) |

#### 2.9 Choosing where to start (the key skill)

The most common grid trick is to **turn the search around**.

> **"If I searched from every cell, what would I repeat? Is there a smaller set of starting points that answers the question for all cells at once?"**

| Problem | Search from every cell (slow) | Turn it around (fast) |
|---|---|---|
| Distance from each cell to the nearest `0` (01 Matrix) | BFS from every `1`: `O((RC)²)` | **multi-source BFS from all `0`s** |
| Walls and gates (distance to the nearest gate) | BFS from every room | multi-source from all gates |
| Surrounded regions (flip `O`s not connected to the border) | check each region for a border cell | **flood from the border `O`s**; flip everything else |
| Pacific Atlantic water flow | from each cell, can water reach both oceans? | **from each ocean's border, climb uphill**; intersect |
| Number of enclaves | each region: does it touch the border? | flood from the border; count what is left |

**Worked derivation: Pacific Atlantic Water Flow.** *Water flows from a cell to a neighbor with height `<=` its own. The Pacific touches the top and left edges, the Atlantic the bottom and right. Return the cells whose water can reach both.*

1. *Forward:* from each cell, DFS downhill and see which oceans you reach. Up to `O((RC)²)`.
2. *Reverse:* water reaches the Pacific from cell `X` exactly when, starting **from the Pacific border**, you can walk to `X` going **uphill or level** (the reverse of downhill).
3. So: one search from all Pacific border cells (uphill), one from all Atlantic border cells, and intersect the two sets. `O(RC)`.

```python
def pacific_atlantic(heights):
    rows, cols = len(heights), len(heights[0])

    def climb(starts):
        seen = set(starts)
        stack = list(starts)
        while stack:
            r, c = stack.pop()
            for nr, nc in neighbors(r, c, rows, cols):
                if (nr, nc) not in seen and heights[nr][nc] >= heights[r][c]:     # uphill or level
                    seen.add((nr, nc))
                    stack.append((nr, nc))
        return seen

    pacific = climb([(0, c) for c in range(cols)] + [(r, 0) for r in range(rows)])
    atlantic = climb([(rows - 1, c) for c in range(cols)] + [(r, cols - 1) for r in range(rows)])
    return sorted(pacific & atlantic)

h = [[1, 2, 2, 3, 5], [3, 2, 3, 4, 4], [2, 4, 5, 3, 1], [6, 7, 1, 4, 5], [5, 1, 1, 2, 4]]
assert pacific_atlantic(h) == [(0, 4), (1, 3), (1, 4), (2, 2), (3, 0), (3, 1), (4, 0)]
```

**Worked derivation: 01 Matrix.** *For each cell, the distance to the nearest `0`.*

```python
def update_matrix(mat):
    rows, cols = len(mat), len(mat[0])
    dist = [[-1] * cols for _ in range(rows)]
    queue = deque()
    for r in range(rows):
        for c in range(cols):
            if mat[r][c] == 0:
                dist[r][c] = 0
                queue.append((r, c))                 # every zero is a source
    while queue:
        r, c = queue.popleft()
        for nr, nc in neighbors(r, c, rows, cols):
            if dist[nr][nc] == -1:
                dist[nr][nc] = dist[r][c] + 1
                queue.append((nr, nc))
    return dist

assert update_matrix([[0, 0, 0], [0, 1, 0], [1, 1, 1]]) == [[0, 0, 0], [0, 1, 0], [1, 2, 1]]
```

#### 2.10 The families

| Family | Tool | Example |
|---|---|---|
| **Count / measure regions** | flood fill from every unvisited cell | Number of Islands, Max Area of Island, Island Perimeter |
| **Recolor a region** | flood fill from one cell | Flood Fill |
| **Spread over time** | multi-source BFS, levels = time | Rotting Oranges, Walls and Gates |
| **Nearest source for every cell** | multi-source BFS | 01 Matrix, As Far from Land as Possible |
| **Fewest steps** | BFS | Shortest Path in Binary Matrix, Nearest Exit from Entrance |
| **Border-connected** | flood from the border | Surrounded Regions, Number of Enclaves, Pacific Atlantic |
| **Extra state** | BFS over `(r, c, extra)` | Shortest Path with Obstacle Elimination, keys and locks |
| **Distinct shapes** | flood + record a normalized shape | Number of Distinct Islands |

#### 2.11 Reductions: cells with state

**Shortest Path in a Grid with Obstacles Elimination.** You may remove up to `k` obstacles. Two visits to the same cell are **different** if you have different numbers of removals left. So the BFS node is `(r, c, k_left)`.

```python
def shortest_path_with_k(grid, k):
    rows, cols = len(grid), len(grid[0])
    if k >= rows + cols - 2:
        return rows + cols - 2                       # enough removals to go straight
    queue = deque([(0, 0, k, 0)])
    seen = {(0, 0, k)}
    while queue:
        r, c, left, steps = queue.popleft()
        if (r, c) == (rows - 1, cols - 1):
            return steps
        for nr, nc in neighbors(r, c, rows, cols):
            nleft = left - grid[nr][nc]              # walking into an obstacle uses one removal
            if nleft >= 0 and (nr, nc, nleft) not in seen:
                seen.add((nr, nc, nleft))
                queue.append((nr, nc, nleft, steps + 1))
    return -1

assert shortest_path_with_k([[0, 0, 0], [1, 1, 0], [0, 0, 0], [0, 1, 1], [0, 0, 0]], 1) == 6
assert shortest_path_with_k([[0, 1, 1], [1, 1, 1], [1, 0, 0]], 1) == -1
```

---

### Part C: Practice

#### 2.12 Worked problems, with the thinking written out

##### Problem 1: Flood Fill

**Think.** DFS from `(sr, sc)`, recoloring cells of the starting color. **Edge case:** if the new color equals the old one, return immediately, or the "visited" test (`== old`) never becomes false and the search loops forever.

```python
def flood_fill(image, sr, sc, color):
    old = image[sr][sc]
    if old == color:
        return image
    rows, cols = len(image), len(image[0])
    image[sr][sc] = color
    stack = [(sr, sc)]
    while stack:
        r, c = stack.pop()
        for nr, nc in neighbors(r, c, rows, cols):
            if image[nr][nc] == old:
                image[nr][nc] = color
                stack.append((nr, nc))
    return image

assert flood_fill([[1, 1, 1], [1, 1, 0], [1, 0, 1]], 1, 1, 2) == [[2, 2, 2], [2, 2, 0], [2, 0, 1]]
assert flood_fill([[0, 0], [0, 0]], 0, 0, 0) == [[0, 0], [0, 0]]
```

##### Problem 2: Max Area of Island

```python
def max_area_of_island(grid):
    rows, cols, best = len(grid), len(grid[0]), 0
    for r in range(rows):
        for c in range(cols):
            if grid[r][c] == 1:
                grid[r][c] = 0
                stack, area = [(r, c)], 0
                while stack:
                    cr, cc = stack.pop()
                    area += 1
                    for nr, nc in neighbors(cr, cc, rows, cols):
                        if grid[nr][nc] == 1:
                            grid[nr][nc] = 0
                            stack.append((nr, nc))
                best = max(best, area)
    return best

assert max_area_of_island([[0, 0, 1, 0, 0], [0, 1, 1, 1, 0], [0, 0, 1, 0, 0], [1, 1, 0, 0, 0]]) == 5
assert max_area_of_island([[0, 0]]) == 0
```

##### Problem 3: Surrounded Regions

**Restate.** Flip every `O` region that is completely surrounded by `X` into `X`. Regions touching the border stay.

**Think (reverse).** Mark every `O` connected to the border as safe (`S`). Then everything still `O` is surrounded: flip it to `X`. Finally turn `S` back into `O`.

```python
def solve_surrounded(board):
    rows, cols = len(board), len(board[0])
    stack = [(r, c) for r in range(rows) for c in range(cols)
             if (r in (0, rows - 1) or c in (0, cols - 1)) and board[r][c] == "O"]
    for r, c in stack:
        board[r][c] = "S"
    while stack:
        r, c = stack.pop()
        for nr, nc in neighbors(r, c, rows, cols):
            if board[nr][nc] == "O":
                board[nr][nc] = "S"
                stack.append((nr, nc))
    for r in range(rows):
        for c in range(cols):
            board[r][c] = "O" if board[r][c] == "S" else "X"
    return board

b = [list("XXXX"), list("XOOX"), list("XXOX"), list("XOXX")]
assert solve_surrounded(b) == [list("XXXX"), list("XXXX"), list("XXXX"), list("XOXX")]
```

##### Problem 4: Nearest Exit from the Entrance

**Restate.** A maze of `.` (open) and `+` (wall). From `entrance`, the fewest steps to any **border** open cell other than the entrance itself.

```python
def nearest_exit(maze, entrance):
    rows, cols = len(maze), len(maze[0])
    er, ec = entrance
    maze[er][ec] = "+"
    queue = deque([(er, ec, 0)])
    while queue:
        r, c, d = queue.popleft()
        for nr, nc in neighbors(r, c, rows, cols):
            if maze[nr][nc] == ".":
                if nr in (0, rows - 1) or nc in (0, cols - 1):
                    return d + 1                     # a border cell that is not the entrance
                maze[nr][nc] = "+"
                queue.append((nr, nc, d + 1))
    return -1

assert nearest_exit([list("++.+"), list("...+"), list("+++.")], [1, 2]) == 1
assert nearest_exit([list("+++"), list("..."), list("+++")], [1, 0]) == 2
assert nearest_exit([list(".+")], [0, 0]) == -1
```

##### Problem 5: Number of Distinct Islands

**Restate.** Two islands are the same if one can be shifted (not rotated) onto the other. Count distinct shapes.

**Think.** Flood each island and record its cells **relative to its first cell** (the one found first in the scan). Same shape ⇒ same set of offsets. Use a frozen sorted tuple as the canonical key (Book 2, Chapter 2).

```python
def num_distinct_islands(grid):
    rows, cols = len(grid), len(grid[0])
    shapes = set()
    for r in range(rows):
        for c in range(cols):
            if grid[r][c] == 1:
                grid[r][c] = 0
                stack, cells = [(r, c)], []
                while stack:
                    cr, cc = stack.pop()
                    cells.append((cr - r, cc - c))   # offset from the island's first cell
                    for nr, nc in neighbors(cr, cc, rows, cols):
                        if grid[nr][nc] == 1:
                            grid[nr][nc] = 0
                            stack.append((nr, nc))
                shapes.add(tuple(sorted(cells)))
    return len(shapes)

assert num_distinct_islands([[1, 1, 0, 0, 0], [1, 1, 0, 0, 0], [0, 0, 0, 1, 1], [0, 0, 0, 1, 1]]) == 1
assert num_distinct_islands([[1, 1, 0, 1, 1], [1, 0, 0, 0, 0], [0, 0, 0, 0, 1], [1, 1, 0, 1, 1]]) == 3
```

##### Problem 6: As Far from Land as Possible

**Restate.** For the water cell farthest from any land (Manhattan distance), return that distance (or −1 if there is no land or no water).

**Think.** Multi-source BFS from all land cells; the last level reached is the answer.

```python
def max_distance(grid):
    n = len(grid)
    queue = deque((r, c) for r in range(n) for c in range(n) if grid[r][c] == 1)
    if len(queue) in (0, n * n):
        return -1
    dist = -1
    while queue:
        dist += 1
        for _ in range(len(queue)):
            r, c = queue.popleft()
            for nr, nc in neighbors(r, c, n, n):
                if grid[nr][nc] == 0:
                    grid[nr][nc] = 1
                    queue.append((nr, nc))
    return dist

assert max_distance([[1, 0, 1], [0, 0, 0], [1, 0, 1]]) == 2
assert max_distance([[1, 0, 0], [0, 0, 0], [0, 0, 0]]) == 4
```

#### 2.13 Variations: what changes in a new problem

| Variation | What changes |
|---|---|
| 8-directional connectivity | the direction list |
| Do not modify the input | a `seen` set or a copied grid |
| Islands that touch the border do not count | flood from the border first |
| Count islands after each new land cell | union-find (Chapter 5) |
| Path cost depends on cell values | Dijkstra (Chapter 3) |
| Teleporters / portals | extra edges in the neighbor function |

#### 2.14 Mistakes, with inputs that expose them

| Mistake | Failing input | What goes wrong |
|---|---|---|
| Recursive DFS on a big grid | 1000 × 1000 all land | `RecursionError` |
| Marking visited when popping | dense open grid | cells pushed many times |
| Flood fill when the new color equals the old | `flood_fill(..., color = old)` | infinite loop |
| BFS from each rotten orange separately | two rotten oranges | overcounts minutes |
| Counting a final empty level as a minute | Rotting Oranges | answer one too large |
| Negative indices without bounds checks | neighbors of row 0 | `grid[-1]` wraps to the last row |
| Grid cells as the only state with obstacle removal | Shortest Path with `k` | rejects better paths with more removals left |

#### 2.15 Logic-building drills

**D1. Predict.** `oranges_rotting([[2, 2], [1, 1], [0, 0], [2, 0]])`.
**D2. Choose where to start.** (a) "The distance from each room to the nearest gate"; (b) "Count land cells from which you cannot walk off the grid"; (c) "Can a ball rolling until it hits a wall reach the hole?" (what is the state?).
**D3. Spot the bug.**

```python
def rot_bad(grid):
    rows, cols = len(grid), len(grid[0])
    minutes = 0
    for r in range(rows):
        for c in range(cols):
            if grid[r][c] == 2:
                queue = deque([(r, c, 0)])
                while queue:
                    cr, cc, t = queue.popleft()
                    minutes = max(minutes, t)
                    for nr, nc in neighbors(cr, cc, rows, cols):
                        if grid[nr][nc] == 1:
                            grid[nr][nc] = 2
                            queue.append((nr, nc, t + 1))
    return minutes
```

**D4. Rearrange** `num_islands`' inner loop:

```text
A.                         grid[nr][nc] = "0"
B.                     for nr, nc in neighbors(cr, cc, rows, cols):
C.                 while stack:
D.                         stack.append((nr, nc))
E.                     cr, cc = stack.pop()
F.                         if grid[nr][nc] == "1":
G.                 stack = [(r, c)]
```

*Answers.* D1. Minute 1: the two fresh in row 1 rot. Nothing else is fresh. Answer 1. D2. (a) multi-source BFS from all gates; (b) flood from border land cells; count the rest (Number of Enclaves); (c) the state is a resting position; "neighbors" are the positions reached by rolling in each direction until a wall. D3. It runs BFS from each rotten orange **one at a time**: the first source rots everything reachable, so times measured from it are too large where a later source is nearer. Put all sources in the queue first. D4. G, C, E, B, F, A, D.

#### 2.16 Exercises with answers

**Easy.** (1) *Island Perimeter* (Book 2). (2) *Flood Fill* (above).
**Medium.** (3) *Number of Enclaves.* (4) *Walls and Gates* (`INF` rooms, `0` gates, `−1` walls). (5) *Count Sub Islands* (islands of grid 2 fully covered by land in grid 1).
**Hard.** (6) *Making a Large Island* (flip at most one `0`; label islands with ids and sizes, then try each `0`).

```python
# 3
def num_enclaves(grid):
    rows, cols = len(grid), len(grid[0])
    stack = [(r, c) for r in range(rows) for c in range(cols)
             if (r in (0, rows - 1) or c in (0, cols - 1)) and grid[r][c] == 1]
    for r, c in stack:
        grid[r][c] = 0
    while stack:
        r, c = stack.pop()
        for nr, nc in neighbors(r, c, rows, cols):
            if grid[nr][nc] == 1:
                grid[nr][nc] = 0
                stack.append((nr, nc))
    return sum(map(sum, grid))
assert num_enclaves([[0, 0, 0, 0], [1, 0, 1, 0], [0, 1, 1, 0], [0, 0, 0, 0]]) == 3

# 4
INF = 2**31 - 1
def walls_and_gates(rooms):
    rows, cols = len(rooms), len(rooms[0])
    queue = deque((r, c) for r in range(rows) for c in range(cols) if rooms[r][c] == 0)
    while queue:
        r, c = queue.popleft()
        for nr, nc in neighbors(r, c, rows, cols):
            if rooms[nr][nc] == INF:
                rooms[nr][nc] = rooms[r][c] + 1
                queue.append((nr, nc))
    return rooms
rooms = [[INF, -1, 0, INF], [INF, INF, INF, -1], [INF, -1, INF, -1], [0, -1, INF, INF]]
assert walls_and_gates(rooms) == [[3, -1, 0, 1], [2, 2, 1, -1], [1, -1, 2, -1], [0, -1, 3, 4]]

# 5
def count_sub_islands(grid1, grid2):
    rows, cols, count = len(grid2), len(grid2[0]), 0
    for r in range(rows):
        for c in range(cols):
            if grid2[r][c] == 1:
                grid2[r][c] = 0
                stack, ok = [(r, c)], True
                while stack:
                    cr, cc = stack.pop()
                    if grid1[cr][cc] == 0:
                        ok = False                   # keep flooding: the whole island must be removed
                    for nr, nc in neighbors(cr, cc, rows, cols):
                        if grid2[nr][nc] == 1:
                            grid2[nr][nc] = 0
                            stack.append((nr, nc))
                count += ok
    return count
g1 = [[1, 1, 1, 0, 0], [0, 1, 1, 1, 1], [0, 0, 0, 0, 0], [1, 0, 0, 0, 0], [1, 1, 0, 1, 1]]
g2 = [[1, 1, 1, 0, 0], [0, 0, 1, 1, 1], [0, 1, 0, 0, 0], [1, 0, 1, 1, 0], [0, 1, 0, 1, 0]]
assert count_sub_islands(g1, g2) == 3

# 6
def largest_island(grid):
    n = len(grid)
    size = {}
    label = 2
    for r in range(n):
        for c in range(n):
            if grid[r][c] == 1:
                grid[r][c] = label
                stack, area = [(r, c)], 0
                while stack:
                    cr, cc = stack.pop()
                    area += 1
                    for nr, nc in neighbors(cr, cc, n, n):
                        if grid[nr][nc] == 1:
                            grid[nr][nc] = label
                            stack.append((nr, nc))
                size[label] = area
                label += 1
    best = max(size.values(), default=0)
    for r in range(n):
        for c in range(n):
            if grid[r][c] == 0:
                touching = {grid[nr][nc] for nr, nc in neighbors(r, c, n, n) if grid[nr][nc] > 1}
                best = max(best, 1 + sum(size[t] for t in touching))
    return best
assert largest_island([[1, 0], [0, 1]]) == 3
assert largest_island([[1, 1], [1, 0]]) == 4
assert largest_island([[1, 1], [1, 1]]) == 4
assert largest_island([[0, 0], [0, 0]]) == 1
```

(5) Keep flooding even after finding a bad cell, otherwise the rest of that island is counted later as a new island. (6) The **set** `touching` avoids adding the same island twice when it borders the flipped cell on two sides.

#### 2.17 Interview questions

**Q: How do you count islands?** Scan every cell; at each unvisited land cell, flood its island (mark visited) and add one. `O(R × C)`.

**Q: What is multi-source BFS?** Starting BFS with every source in the queue at distance 0; it gives every cell its distance to the nearest source in one pass.

**Q: Why flood from the border in Surrounded Regions?** It is easier to find what is **not** surrounded (connected to the border) than to test each region.

**Q: Why might recursive DFS fail on grids?** A large connected region makes the recursion as deep as the region; Python's limit is about 1,000. Use an explicit stack.

#### 2.18 The ladder: from basic to advanced

| Rung | Problem | New idea | The question that unlocks it |
|---|---|---|---|
| 1 | Flood Fill | DFS on a grid | "When is a cell visited?" |
| 2 | Number of Islands | components loop | "How many separate regions?" |
| 3 | Max Area of Island | measure during the flood | "What do I record per region?" |
| 4 | Shortest Path in Binary Matrix | BFS steps, 8 directions | "Fewest steps → which search?" |
| 5 | Rotting Oranges | multi-source BFS, levels as time | "Do sources start together?" |
| 6 | 01 Matrix | nearest source for every cell | "Search from the zeros?" |
| 7 | Surrounded Regions | flood from the border | "What is easier to find: surrounded or not?" |
| 8 | Pacific Atlantic | reverse climbing from both oceans | "Can I search from the targets?" |
| 9 | Distinct Islands | canonical shape key | "What makes two shapes equal?" |
| 10 | Obstacle Elimination | state = `(r, c, k_left)` | "Is the cell alone the whole state?" |

#### 2.19 Pattern card and problem list

| Part | Content |
|---|---|
| **Signal** | grid + regions / spread / nearest / steps / border |
| **Idea** | cells are nodes; flood with DFS; distances with BFS; start from the best set of cells |
| **Template** | direction list + bounds check + visited (sink the cell, or a set) |
| **Invariant** | each cell enters the stack/queue at most once (per state) |
| **Traps** | recursion depth; separate BFS per source; flood fill with equal colors; extra minute |

| Problem | Difficulty | Hint 1 | Hint 2 |
|---|---|---|---|
| Number of Islands | medium | flood each | sink cells |
| Rotting Oranges | medium | multi-source | count fresh |
| Pacific Atlantic Water Flow | medium | from the oceans | uphill |
| Surrounded Regions | medium | from the border | mark safe |
| 01 Matrix | medium | from all zeros | BFS |
| Shortest Path with Obstacle Elimination | hard | state includes `k` | BFS |

#### 2.20 Recall quiz (close the book)

1. How does a grid define a graph without an adjacency list?
2. Why "sink" visited land, and when should you not?
3. Explain why multi-source BFS gives the nearest-source distance.
4. Give two problems solved by searching from the border.
5. What is the state in "remove up to `k` obstacles"?
6. Why use an explicit stack for DFS on big grids in Python?

#### 2.21 Recap

- A grid is an implicit graph: cells are nodes, the 4 (or 8) in-bounds neighbors are edges.
- **Flood fill** (DFS) for regions; **BFS** for steps; **multi-source BFS** for spreading and nearest-source distances.
- **Turn the search around:** from the sources, the targets or the border, not from every cell.
- Add to the state anything that changes what moves are possible (`k` removals, keys).

---

## Chapter 3: Shortest paths

**How to read this chapter.** BFS finds the fewest **edges**. When edges have **costs**, the fewest edges is not the cheapest route. **Part A** builds **Dijkstra's algorithm** from BFS by asking "what if the queue always handed me the *cheapest* node so far?", and explains why that is safe only when costs are never negative. **Part B** gives the full menu (BFS, 0-1 BFS, Dijkstra, Bellman-Ford, Floyd-Warshall), a rule for choosing, and the trick of **changing the cost function** (minimize the maximum, maximize a probability, limited stops). **Part C** is practice.

---

### Part A: Understand the tool

#### 3.1 What problem does this solve?

- Roads with different lengths: the shortest **distance**, not the fewest roads.
- Network delays: how long until a signal reaches every machine?
- Flights with prices: the cheapest trip with at most `k` stops.
- Climbing a mountain: the route whose **steepest** step is as gentle as possible.

In one sentence: *always expand the node with the smallest known total cost; with non-negative edges, that cost can never improve later, so it is final.*

#### 3.2 Try it first

Fifteen minutes, with a pencil.

```text
        1
   A ------- B
   |         |
 4 |         | 1
   |         |
   C ------- D
        1
   (and an edge A–C costs 4, B–D costs 1, C–D costs 1; also A–D costs 5)
```

> **Warm-up A.** From `A`, what is the cheapest cost to reach `D`? BFS would say "`A–D` is one edge". What is the actual cheapest route?
>
> **Warm-up B.** You must find the cheapest cost from `A` to **every** node. In what order would you settle them, and how do you know a node's cost will not improve later?

#### 3.3 Building the idea from nothing

```python
import heapq
from collections import defaultdict, deque

def build_weighted(edges, directed=False):
    g = defaultdict(list)
    for u, v, w in edges:
        g[u].append((v, w))
        if not directed:
            g[v].append((u, w))
    return g

warm = build_weighted([("A", "B", 1), ("B", "D", 1), ("A", "C", 4), ("C", "D", 1), ("A", "D", 5)])
```

##### Step 1: Why BFS fails with weights (Warm-up A)

BFS reaches `D` in one edge (`A–D`, cost 5). But `A → B → D` costs `1 + 1 = 2`. BFS counts edges; with weights, **more edges can be cheaper**.

##### Step 2: Settle the cheapest node first (Warm-up B)

Keep a table of the best known cost to each node (`dist`). Start with `dist[A] = 0`.

**◆ Cover this. Of all the nodes you can currently reach, which one's cost is certainly final?** The one with the **smallest** known cost. Any other route to it would have to pass through some other reachable node first, which already costs at least as much, and edges are **never negative**, so that route cannot be cheaper.

So repeat:
1. Take the unsettled node `u` with the smallest `dist[u]`. It is now **final**.
2. For each edge `u → v` with cost `w`: if `dist[u] + w < dist[v]`, improve `dist[v]` (called **relaxing** the edge).

A **min-heap** (Book 4) hands us the smallest `dist` quickly. That is **Dijkstra's algorithm**.

```python
def dijkstra(graph, start):
    dist = {start: 0}
    heap = [(0, start)]
    while heap:
        d, u = heapq.heappop(heap)
        if d > dist[u]:
            continue                             # a stale entry: u was already settled cheaper
        for v, w in graph[u]:
            nd = d + w
            if nd < dist.get(v, float("inf")):
                dist[v] = nd                     # relax
                heapq.heappush(heap, (nd, v))
    return dist

assert dijkstra(warm, "A") == {"A": 0, "B": 1, "D": 2, "C": 3}
```

| pop (cost, node) | settled | relax | heap after (cost, node) |
|---|---|---|---|
| (0, A) | A = 0 | B → 1, C → 4, D → 5 | (1,B) (4,C) (5,D) |
| (1, B) | B = 1 | D → 2 (better than 5) | (2,D) (4,C) (5,D) |
| (2, D) | D = 2 | C → 3 (better than 4) | (3,C) (4,C) (5,D) |
| (3, C) | C = 3 | nothing better | (4,C) (5,D) |
| (4, C) | stale, skip | | (5,D) |
| (5, D) | stale, skip | | |

**Lazy deletion.** When a node's cost improves, we push a **new** entry and leave the old one in the heap. When an old entry is popped, its cost is larger than `dist[node]`: skip it. (Removing it from the heap directly would be `O(n)`.)

##### Step 3: Why negative edges break it

Add an edge `C → B` with cost `−3`. Dijkstra settles `B = 1` early. But `A → C → B` costs `4 − 3 = 1`... and if it were `−4`, the route through `C` would cost `0`, **cheaper than the "final" value**. The argument in Step 2 needed "edges are never negative". With negative edges, use **Bellman-Ford** (Section 3.9).

##### Step 4: The special case of costs 0 and 1: 0-1 BFS

If every edge costs 0 or 1, a full heap is overkill. Use a **deque**: push a cost-0 neighbor to the **front** (same distance as the current node) and a cost-1 neighbor to the **back**. The deque stays sorted by distance, like BFS.

```python
def zero_one_bfs(graph, start):
    dist = {start: 0}
    dq = deque([start])
    while dq:
        u = dq.popleft()
        for v, w in graph[u]:
            nd = dist[u] + w
            if nd < dist.get(v, float("inf")):
                dist[v] = nd
                if w == 0:
                    dq.appendleft(v)             # same level: process first
                else:
                    dq.append(v)
    return dist

g01 = build_weighted([(0, 1, 1), (0, 2, 0), (2, 1, 0), (1, 3, 1)], directed=True)
assert zero_one_bfs(g01, 0) == {0: 0, 1: 0, 2: 0, 3: 1}
```

> **The idea in plain words.** Always grow from the cheapest known node; with non-negative edges its cost is final. A heap finds it; a deque is enough for 0/1 costs; plain BFS is enough for equal costs.

**One picture.** Water spreading through pipes of different lengths from a source: it reaches the nearest junction first, and once a junction is wet it cannot become "wetter sooner".

#### 3.4 The tool: the menu

| Situation | Algorithm | Cost |
|---|---|---|
| all edges equal (unweighted) | **BFS** | `O(V + E)` |
| edges cost 0 or 1 | **0-1 BFS** (deque) | `O(V + E)` |
| non-negative weights, one source | **Dijkstra** (heap) | `O((V + E) log V)` |
| negative weights allowed, or at most `k` edges | **Bellman-Ford** | `O(V × E)` (or `O(k × E)`) |
| all pairs, small `V` (≤ about 400) | **Floyd-Warshall** | `O(V³)` |
| a DAG (no cycles) | relax in **topological order** (Chapter 4) | `O(V + E)` |

#### 3.5 Why Dijkstra is correct

**Claim.** When a node `u` is popped (and not stale), `dist[u]` is the true shortest distance.

**Proof sketch.** Suppose not: some path `P` to `u` is cheaper than `dist[u]`. Let `y` be the first node on `P` that is not yet settled, and `x` the node before it (settled, with its correct distance). When `x` was settled, the edge `x → y` was relaxed, so `dist[y] <= cost of P up to y`. Edges are non-negative, so `cost of P up to y <= cost of P < dist[u]`. Then `y` has a smaller `dist` than `u` and would have been popped first, a contradiction. ∎

#### 3.6 What it costs

Each edge may push one heap entry: at most `E` entries; each push/pop is `O(log E) = O(log V)`. Total **`O((V + E) log V)`**. Space `O(V + E)`.

---

### Part B: Use the tool

#### 3.7 Choosing the algorithm: three questions

1. **Do edges have different costs?** No → BFS. Only 0 and 1 → 0-1 BFS.
2. **Can a cost be negative, or is the number of edges limited?** Yes → Bellman-Ford. No → Dijkstra.
3. **Do I need distances between all pairs on a small graph?** → Floyd-Warshall (or Dijkstra from each node on a sparse graph).

**Words:** "minimum cost", "cheapest", "shortest time", "network delay", "weighted", "at most `k` stops", "path with maximum probability", "minimum effort", "minimum weighted path", "swim in rising water".

#### 3.8 When NOT to use Dijkstra

| Situation | Why | Use instead |
|---|---|---|
| Unweighted graph | the heap is wasted | BFS |
| Negative edges | "settled" is not final | Bellman-Ford |
| "At most `k` edges" | the cheapest route may use too many edges | Bellman-Ford with `k + 1` rounds, or Dijkstra on `(node, stops)` |
| Longest path | negating weights creates negative cycles in general | DP on a DAG (Book 6) |

#### 3.9 Changing what "cost" means (the key skill)

Dijkstra works for any path cost that **never decreases when you extend a path** and where a cheaper prefix is never worse. So you can change the combine step:

> **"How does adding one edge change a path's cost? Is a path that is cheaper so far always at least as good afterward?"**

| Problem | Path cost | Combine | Best |
|---|---|---|---|
| shortest distance | sum of weights | `d + w` | smallest |
| minimum effort (max height difference along the path) | the largest step | `max(d, w)` | smallest |
| swim in rising water (max elevation on the path) | the highest cell | `max(d, height)` | smallest |
| path with maximum probability | product of probabilities ≤ 1 | `d × p` | **largest** (use a max-heap, i.e. negated keys) |
| cheapest with at most `k` stops | sum, with a stop limit | `(cost, stops)` | the state includes stops |

**Worked derivation: Path With Minimum Effort.** *In a grid of heights, the effort of a route is the **largest** absolute difference between consecutive cells. Find the minimum effort from the top-left to the bottom-right.*

1. *Cost of a path:* `max` of its steps, not the sum.
2. *Extending a path:* `new = max(old, |step|)`, which never decreases. ✓ A path with smaller effort so far is never worse. ✓ So Dijkstra works with `max` in place of `+`.

```python
def minimum_effort_path(heights):
    rows, cols = len(heights), len(heights[0])
    best = [[float("inf")] * cols for _ in range(rows)]
    best[0][0] = 0
    heap = [(0, 0, 0)]
    while heap:
        effort, r, c = heapq.heappop(heap)
        if (r, c) == (rows - 1, cols - 1):
            return effort
        if effort > best[r][c]:
            continue
        for dr, dc in ((1, 0), (-1, 0), (0, 1), (0, -1)):
            nr, nc = r + dr, c + dc
            if 0 <= nr < rows and 0 <= nc < cols:
                ne = max(effort, abs(heights[nr][nc] - heights[r][c]))     # max, not +
                if ne < best[nr][nc]:
                    best[nr][nc] = ne
                    heapq.heappush(heap, (ne, nr, nc))

assert minimum_effort_path([[1, 2, 2], [3, 8, 2], [5, 3, 5]]) == 2
assert minimum_effort_path([[1, 2, 3], [3, 8, 4], [5, 3, 5]]) == 1
assert minimum_effort_path([[5]]) == 0
```

(Another valid approach: binary search on the effort `x` and check with BFS whether a path exists using only steps `<= x` (Book 3, Chapter 6).)

**Worked derivation: Cheapest Flights Within K Stops (Bellman-Ford).**
1. *The cheapest route might use too many flights.* Dijkstra settles a city by cost alone and can miss a slightly more expensive route with fewer stops.
2. *Bellman-Ford idea:* after round `i`, `dist[v]` is the cheapest cost using **at most `i` edges**. At most `k` stops = at most `k + 1` flights → `k + 1` rounds.
3. *Each round uses the previous round's distances* (a copy), so one round never chains two flights.

```python
def find_cheapest_price(n, flights, src, dst, k):
    INF = float("inf")
    dist = [INF] * n
    dist[src] = 0
    for _ in range(k + 1):                       # at most k + 1 edges
        prev = dist[:]                           # use only last round's values
        for u, v, w in flights:
            if prev[u] + w < dist[v]:
                dist[v] = prev[u] + w
    return -1 if dist[dst] == INF else dist[dst]

flights = [[0, 1, 100], [1, 2, 100], [2, 0, 100], [1, 3, 600], [2, 3, 200]]
assert find_cheapest_price(4, flights, 0, 3, 1) == 700        # 0 → 1 → 3
assert find_cheapest_price(3, [[0, 1, 100], [1, 2, 100], [0, 2, 500]], 0, 2, 1) == 200
assert find_cheapest_price(3, [[0, 1, 100], [1, 2, 100], [0, 2, 500]], 0, 2, 0) == 500
```

**◆ Cover this. Why copy `dist` into `prev` each round?** Without the copy, in one round you could relax `0 → 1` and then `1 → 2` using the value just updated, which counts two flights in one round and breaks the "at most `i` edges" meaning.

**Detecting a negative cycle:** run Bellman-Ford for `V − 1` rounds; if a `V`-th round still improves something, a negative cycle is reachable (costs can decrease forever).

#### 3.10 The families

| Family | Algorithm | Example |
|---|---|---|
| **Single source, weights ≥ 0** | Dijkstra | Network Delay Time, path with minimum effort |
| **Edge costs 0/1** | 0-1 BFS | minimum cost to make a valid path in a grid |
| **Limited number of edges** | Bellman-Ford rounds | cheapest flights within `k` stops |
| **Negative edges / cycles** | Bellman-Ford | currency arbitrage detection |
| **All pairs, small graph** | Floyd-Warshall | find the city with the fewest neighbors within a threshold |
| **Bottleneck paths** | Dijkstra with `max` / `min` | minimum effort, swim in rising water |
| **Probability products** | Dijkstra maximizing (negate) | path with maximum probability |

#### 3.11 Reductions

**Floyd-Warshall** (all pairs): for each intermediate node `m`, try to improve every pair `(i, j)` via `m`. After considering all `m`, `d[i][j]` is the shortest using any intermediates.

```python
def floyd_warshall(n, edges):
    INF = float("inf")
    d = [[0 if i == j else INF for j in range(n)] for i in range(n)]
    for u, v, w in edges:
        d[u][v] = min(d[u][v], w)
        d[v][u] = min(d[v][u], w)                # undirected here
    for m in range(n):                           # the intermediate node must be the OUTER loop
        for i in range(n):
            for j in range(n):
                if d[i][m] + d[m][j] < d[i][j]:
                    d[i][j] = d[i][m] + d[m][j]
    return d

d = floyd_warshall(4, [(0, 1, 3), (1, 2, 1), (1, 3, 4), (2, 3, 1)])
assert d[0][3] == 5 and d[3][0] == 5 and d[0][2] == 4
```

**Shortest path on a DAG:** process nodes in topological order and relax their outgoing edges once each: `O(V + E)`, and negative weights are fine (no cycles).

---

### Part C: Practice

#### 3.12 Worked problems, with the thinking written out

##### Problem 1: Network Delay Time

**Restate.** `times[i] = (u, v, w)`: a signal from `u` reaches `v` after `w`. From node `k`, how long until **all** `n` nodes have it? `−1` if some never do.

**Think.** Dijkstra from `k`; the answer is the **largest** final distance.

```python
def network_delay_time(times, n, k):
    graph = defaultdict(list)
    for u, v, w in times:
        graph[u].append((v, w))
    dist = dijkstra(graph, k)
    return max(dist.values()) if len(dist) == n else -1

assert network_delay_time([[2, 1, 1], [2, 3, 1], [3, 4, 1]], 4, 2) == 2
assert network_delay_time([[1, 2, 1]], 2, 2) == -1
```

##### Problem 2: Path with Maximum Probability

**Think.** A path's probability is the **product** of its edges' probabilities, each `<= 1`, so extending a path never increases it. We want the **largest**: Dijkstra with a max-heap (negated keys) and `×` instead of `+`.

```python
def max_probability(n, edges, succ_prob, start, end):
    graph = defaultdict(list)
    for (u, v), p in zip(edges, succ_prob):
        graph[u].append((v, p))
        graph[v].append((u, p))
    best = [0.0] * n
    best[start] = 1.0
    heap = [(-1.0, start)]
    while heap:
        neg_p, u = heapq.heappop(heap)
        p = -neg_p
        if u == end:
            return p
        if p < best[u]:
            continue
        for v, q in graph[u]:
            if p * q > best[v]:
                best[v] = p * q
                heapq.heappush(heap, (-best[v], v))
    return 0.0

assert abs(max_probability(3, [[0, 1], [1, 2], [0, 2]], [0.5, 0.5, 0.2], 0, 2) - 0.25) < 1e-9
assert max_probability(3, [[0, 1]], [0.5], 0, 2) == 0.0
```

##### Problem 3: Swim in Rising Water

**Restate.** `grid[r][c]` is the elevation. At time `t` you can swim through cells with elevation `<= t`. The least time to reach the bottom-right from the top-left.

**Think.** The time needed for a path is its **highest** cell. Bottleneck Dijkstra with `max`.

```python
def swim_in_water(grid):
    n = len(grid)
    seen = {(0, 0)}
    heap = [(grid[0][0], 0, 0)]
    while heap:
        t, r, c = heapq.heappop(heap)
        if (r, c) == (n - 1, n - 1):
            return t
        for dr, dc in ((1, 0), (-1, 0), (0, 1), (0, -1)):
            nr, nc = r + dr, c + dc
            if 0 <= nr < n and 0 <= nc < n and (nr, nc) not in seen:
                seen.add((nr, nc))
                heapq.heappush(heap, (max(t, grid[nr][nc]), nr, nc))

assert swim_in_water([[0, 2], [1, 3]]) == 3
assert swim_in_water([[0, 1, 2, 3, 4], [24, 23, 22, 21, 5], [12, 13, 14, 15, 16],
                      [11, 17, 18, 19, 20], [10, 9, 8, 7, 6]]) == 16
```

(Here marking `seen` on push is safe because with `max`, the first time a cell is pushed from the cheapest frontier gives its best value. With sums, use the `dist` check instead.)

##### Problem 4: Minimum Cost to Make at Least One Valid Path (0-1 BFS)

**Restate.** Each cell has an arrow (1 right, 2 left, 3 down, 4 up). Following an arrow is free; changing a cell's arrow costs 1. Minimum cost to reach the bottom-right.

**Think.** Moving in the arrow's direction costs 0; any other direction costs 1. Costs 0 and 1 → 0-1 BFS.

```python
def min_cost_grid(grid):
    rows, cols = len(grid), len(grid[0])
    moves = {1: (0, 1), 2: (0, -1), 3: (1, 0), 4: (-1, 0)}
    INF = float("inf")
    dist = [[INF] * cols for _ in range(rows)]
    dist[0][0] = 0
    dq = deque([(0, 0)])
    while dq:
        r, c = dq.popleft()
        for arrow, (dr, dc) in moves.items():
            nr, nc = r + dr, c + dc
            if 0 <= nr < rows and 0 <= nc < cols:
                w = 0 if grid[r][c] == arrow else 1
                if dist[r][c] + w < dist[nr][nc]:
                    dist[nr][nc] = dist[r][c] + w
                    (dq.appendleft if w == 0 else dq.append)((nr, nc))
    return dist[rows - 1][cols - 1]

assert min_cost_grid([[1, 1, 1, 1], [2, 2, 2, 2], [1, 1, 1, 1], [2, 2, 2, 2]]) == 3
assert min_cost_grid([[1, 1, 3], [3, 2, 2], [1, 1, 4]]) == 0
```

##### Problem 5: Find the City with the Smallest Number of Neighbors (Floyd-Warshall)

```python
def find_the_city(n, edges, threshold):
    d = floyd_warshall(n, edges)
    best_city, best_count = -1, n + 1
    for i in range(n):
        reachable = sum(1 for j in range(n) if j != i and d[i][j] <= threshold)
        if reachable <= best_count:              # ties: the larger index wins
            best_city, best_count = i, reachable
    return best_city

assert find_the_city(4, [(0, 1, 3), (1, 2, 1), (1, 3, 4), (2, 3, 1)], 4) == 3
```

#### 3.13 Variations: what changes in a new problem

| Variation | What changes |
|---|---|
| Return the path | store `parent[v]` on each relaxation |
| Stop at a target | return when the target is popped |
| Shortest path with a state (fuel, stops, keys) | the heap holds `(cost, node, state)` |
| Count shortest paths | count per node; add counts on equal-cost relaxations |
| Multiple sources | push all sources with cost 0 |
| K-th shortest path | allow each node to be popped up to `k` times |

#### 3.14 Mistakes, with inputs that expose them

| Mistake | Failing input | What goes wrong |
|---|---|---|
| BFS on a weighted graph | Warm-up A | returns cost 5 instead of 2 |
| No stale-entry check | dense graph | correct but processes many stale entries (slow) |
| Marking visited on push with **sum** costs | a node first reached by an expensive route | final cost too high |
| Dijkstra with negative edges | `A→C (4), C→B (−3)` | wrong distances |
| Bellman-Ford without copying | Cheapest Flights with `k = 0` | uses two flights in one round |
| Floyd-Warshall with the intermediate loop inside | any | wrong results |
| Heap of `(cost, node)` where nodes cannot be compared | tied costs with objects | `TypeError`; add a counter |

#### 3.15 Logic-building drills

**D1. Trace** Dijkstra from `0` on directed edges `0→1 (4), 0→2 (1), 2→1 (2), 1→3 (1), 2→3 (5)`.
**D2. Choose.** (a) "minimum number of bus changes" (b) "minimum time where some roads are free and others cost 1 minute" (c) "minimum cost, roads may have negative tolls, no cycles of negative total" (d) "shortest distances between every pair of 100 cities".
**D3. Spot the bug.**

```python
def dijkstra_bad(graph, start):
    dist, heap, seen = {start: 0}, [(0, start)], set()
    while heap:
        d, u = heapq.heappop(heap)
        seen.add(u)
        for v, w in graph[u]:
            if v not in seen:
                dist[v] = d + w
                heapq.heappush(heap, (d + w, v))
    return dist
```

**D4. Rearrange** Dijkstra's loop:

```text
A.             if nd < dist.get(v, float("inf")):
B.         if d > dist[u]: continue
C.                 dist[v] = nd; heapq.heappush(heap, (nd, v))
D.         d, u = heapq.heappop(heap)
E.         for v, w in graph[u]:
F.     while heap:
G.             nd = d + w
```

*Answers.* D1. Pop 0: 1 → 4, 2 → 1. Pop (1, 2): 1 → 3 (better), 3 → 6. Pop (3, 1): 3 → 4 (better). Pop (4, 1): stale. Pop (4, 3): final. Pop (6, 3): stale. Distances `{0:0, 2:1, 1:3, 3:4}`. D2. (a) BFS over buses (Chapter 1); (b) 0-1 BFS; (c) Bellman-Ford (or topological-order relaxation if it is a DAG); (d) Floyd-Warshall (100³ = 10⁶). D3. It overwrites `dist[v]` without checking that the new cost is **smaller**, so a later, more expensive route can replace a cheaper one. D4. F, D, B, E, G, A, C.

#### 3.16 Exercises with answers

**Easy.** (1) *Network Delay Time* (above).
**Medium.** (2) *Minimum Effort Path* via binary search + BFS. (3) *Number of Ways to Arrive at Destination* (count shortest paths, modulo `10⁹ + 7`).
**Hard.** (4) *Cheapest Flights* with Dijkstra over `(cost, city, stops)`.

```python
# 2
def min_effort_binary_search(heights):
    rows, cols = len(heights), len(heights[0])
    def can(limit):
        seen, stack = {(0, 0)}, [(0, 0)]
        while stack:
            r, c = stack.pop()
            if (r, c) == (rows - 1, cols - 1):
                return True
            for dr, dc in ((1, 0), (-1, 0), (0, 1), (0, -1)):
                nr, nc = r + dr, c + dc
                if (0 <= nr < rows and 0 <= nc < cols and (nr, nc) not in seen
                        and abs(heights[nr][nc] - heights[r][c]) <= limit):
                    seen.add((nr, nc))
                    stack.append((nr, nc))
        return False
    lo, hi = 0, max(map(max, heights)) - min(map(min, heights))
    while lo < hi:
        mid = (lo + hi) // 2
        if can(mid):
            hi = mid
        else:
            lo = mid + 1
    return lo
assert min_effort_binary_search([[1, 2, 2], [3, 8, 2], [5, 3, 5]]) == 2

# 3
def count_paths(n, roads):
    MOD = 10**9 + 7
    graph = defaultdict(list)
    for u, v, w in roads:
        graph[u].append((v, w))
        graph[v].append((u, w))
    dist = [float("inf")] * n
    ways = [0] * n
    dist[0], ways[0] = 0, 1
    heap = [(0, 0)]
    while heap:
        d, u = heapq.heappop(heap)
        if d > dist[u]:
            continue
        for v, w in graph[u]:
            nd = d + w
            if nd < dist[v]:
                dist[v], ways[v] = nd, ways[u]          # a strictly better route: reset the count
                heapq.heappush(heap, (nd, v))
            elif nd == dist[v]:
                ways[v] = (ways[v] + ways[u]) % MOD     # another equally short route
    return ways[n - 1]
roads = [[0, 6, 7], [0, 1, 2], [1, 2, 3], [1, 3, 3], [6, 3, 3], [3, 5, 1], [6, 5, 1], [2, 5, 1], [0, 4, 5], [4, 6, 2]]
assert count_paths(7, roads) == 4

# 4
def cheapest_with_dijkstra(n, flights, src, dst, k):
    graph = defaultdict(list)
    for u, v, w in flights:
        graph[u].append((v, w))
    best_stops = [float("inf")] * n              # fewest flights used when reaching each city
    heap = [(0, src, 0)]                         # (cost, city, flights used)
    while heap:
        cost, u, used = heapq.heappop(heap)
        if u == dst:
            return cost
        if used >= best_stops[u] or used > k:
            continue                             # reached before with no more flights: no better
        best_stops[u] = used
        for v, w in graph[u]:
            heapq.heappush(heap, (cost + w, v, used + 1))
    return -1
assert cheapest_with_dijkstra(4, flights, 0, 3, 1) == 700
assert cheapest_with_dijkstra(3, [[0, 1, 100], [1, 2, 100], [0, 2, 500]], 0, 2, 0) == 500
```

(4) A city popped again is worth exploring only if it is reached with **fewer** flights than before (it already had a cheaper or equal cost). That is the extra state.

#### 3.17 Interview questions

**Q: Why does Dijkstra fail with negative edges?** It assumes the cheapest unsettled node's cost is final; a negative edge found later could make it cheaper.

**Q: What is the complexity of Dijkstra with a binary heap?** `O((V + E) log V)`.

**Q: When would you use Bellman-Ford?** Negative edges, negative-cycle detection, or a limit on the number of edges. `O(V × E)`.

**Q: What is 0-1 BFS?** A deque-based BFS for edge costs 0 and 1: cost-0 neighbors go to the front, cost-1 to the back. `O(V + E)`.

**Q: How do you handle "minimize the maximum edge on the path"?** Dijkstra with `max` instead of `+` (or binary search on the answer with a reachability check, or union-find in increasing edge order).

#### 3.18 The ladder: from basic to advanced

| Rung | Problem | New idea | The question that unlocks it |
|---|---|---|---|
| 1 | Shortest path, unweighted | BFS | "Are all edges equal?" |
| 2 | Network Delay Time | Dijkstra + max distance | "Is the cheapest node final?" |
| 3 | Path with Maximum Probability | products, maximize | "Does extending ever help?" |
| 4 | Minimum Effort Path | `max` instead of `+` | "What is a path's cost?" |
| 5 | Swim in Rising Water | bottleneck on cells | "Which cell limits the path?" |
| 6 | Valid Path in a Grid (0/1 costs) | 0-1 BFS | "Are the costs only 0 and 1?" |
| 7 | Cheapest Flights Within K Stops | Bellman-Ford rounds | "Is the number of edges limited?" |
| 8 | City with Fewest Neighbors | Floyd-Warshall | "All pairs on a small graph?" |
| 9 | Number of Ways to Arrive | count on equal relaxations | "How many shortest paths?" |
| 10 | Cheapest Flights via Dijkstra | state = `(city, stops)` | "What else must the state hold?" |

#### 3.19 Pattern card and problem list

| Part | Content |
|---|---|
| **Signal** | weighted edges; minimum cost/time; limited stops; bottleneck; probability |
| **Idea** | expand the cheapest known node; with non-negative edges its cost is final |
| **Template** | heap of `(cost, node)`; skip stale; relax `if nd < dist[v]` |
| **Invariant** | popped (non-stale) nodes have final distances |
| **Traps** | BFS with weights; negative edges; marking on push with sums; Bellman-Ford without copies |

| Problem | Difficulty | Hint 1 | Hint 2 |
|---|---|---|---|
| Network Delay Time | medium | Dijkstra | max of distances |
| Cheapest Flights Within K Stops | medium | Bellman-Ford `k + 1` rounds | copy each round |
| Path With Minimum Effort | medium | `max` combine | or binary search |
| Swim in Rising Water | hard | bottleneck Dijkstra | |
| Minimum Cost to Make a Valid Path | hard | 0-1 BFS | arrow = cost 0 |
| Find the City | medium | Floyd-Warshall | ties → larger index |

#### 3.20 Recall quiz (close the book)

1. Why does BFS fail on weighted graphs?
2. State and justify Dijkstra's key claim.
3. What is lazy deletion and why is it needed?
4. When do you use 0-1 BFS, Bellman-Ford, Floyd-Warshall?
5. Why copy distances each round in the `k`-stops problem?
6. Which cost functions can Dijkstra handle?

#### 3.21 Recap

- **BFS** for equal costs; **0-1 BFS** for costs 0/1; **Dijkstra** for non-negative weights (heap, lazy deletion, `O((V + E) log V)`); **Bellman-Ford** for negative edges or limited edges (`k + 1` rounds with copies); **Floyd-Warshall** for all pairs on small graphs.
- Dijkstra works whenever extending a path never makes it better and a cheaper prefix is never worse: sums, `max` (bottlenecks), products of probabilities (maximizing).
- Add state to the node (`stops`, fuel) when the cost alone does not capture what matters.

---

## Chapter 4: Topological sort and cycles in directed graphs

**How to read this chapter.** **Part A** discovers topological sort by getting dressed: some things must come before others, and you can always start with something that has **no remaining prerequisites**. That gives **Kahn's algorithm** (repeatedly remove nodes with in-degree 0). It also explains cycle detection: if you get stuck with nodes left over, they form a cycle. **Part B** gives the DFS version (three colors), and shows how to use the order for **longest paths**, **parallel scheduling**, and **ordering letters** from a sorted alien dictionary. **Part C** is practice.

---

### Part A: Understand the tool

#### 4.1 What problem does this solve?

- Courses with prerequisites: in what order can I take them? Is it even possible?
- Build systems and package managers: in what order should modules compile?
- Spreadsheet cells that refer to each other: in what order do I recompute them? Is there a circular reference?
- Recipes: some steps must come before others.

These are **directed** graphs where an edge `a → b` means "`a` must come before `b`". A **topological order** lists every node so that every edge points **forward**. It exists **if and only if** the graph has **no directed cycle** (a "DAG": directed acyclic graph).

In one sentence: *repeatedly take a task whose prerequisites are all done; if at some point none is available but tasks remain, there is a cycle.*

#### 4.2 Try it first

Fifteen minutes, with a pencil.

> **Warm-up A: Getting dressed.** Rules: underwear before trousers; trousers before shoes; socks before shoes; shirt before tie; tie before jacket; trousers before belt; shirt before belt; belt before jacket. Write one valid order. Which items could you put on **first**?
>
> **Warm-up B.** Courses: `1` needs `0`; `2` needs `1`; `0` needs `2`. Try to order them. What goes wrong?

#### 4.3 Building the idea from nothing

```python
from collections import defaultdict, deque
```

##### Step 1: Start with what has no prerequisites (Warm-up A)

Count, for each item, how many prerequisites it still has: its **in-degree** (the number of edges pointing into it).

| item | must come after | in-degree |
|---|---|---|
| underwear | | 0 |
| socks | | 0 |
| shirt | | 0 |
| trousers | underwear | 1 |
| tie | shirt | 1 |
| belt | trousers, shirt | 2 |
| shoes | trousers, socks | 2 |
| jacket | tie, belt | 2 |

Anything with in-degree **0** can go on now: underwear, socks, shirt.

**◆ Cover this. When you put on the underwear, what changes?** Every item that was waiting for it has one fewer prerequisite. Trousers drops to 0, so it becomes available.

Repeat: take any available item, output it, and decrement the in-degree of everything that depends on it. Items whose in-degree reaches 0 join the available set. This is **Kahn's algorithm**.

```python
def kahn(nodes, edges):
    graph = defaultdict(list)
    indeg = {u: 0 for u in nodes}
    for a, b in edges:                           # a must come before b
        graph[a].append(b)
        indeg[b] += 1
    queue = deque(u for u in nodes if indeg[u] == 0)
    order = []
    while queue:
        u = queue.popleft()
        order.append(u)
        for v in graph[u]:
            indeg[v] -= 1                        # one prerequisite of v is done
            if indeg[v] == 0:
                queue.append(v)
    return order if len(order) == len(nodes) else None      # None: a cycle remains

items = ["underwear", "socks", "shirt", "trousers", "tie", "belt", "shoes", "jacket"]
rules = [("underwear", "trousers"), ("trousers", "shoes"), ("socks", "shoes"), ("shirt", "tie"),
         ("tie", "jacket"), ("trousers", "belt"), ("shirt", "belt"), ("belt", "jacket")]
order = kahn(items, rules)
pos = {x: i for i, x in enumerate(order)}
assert all(pos[a] < pos[b] for a, b in rules)                # every rule points forward
```

| step | available | take | in-degrees that drop to 0 |
|---|---|---|---|
| 1 | underwear, socks, shirt | underwear | trousers |
| 2 | socks, shirt, trousers | socks | |
| 3 | shirt, trousers | shirt | tie |
| 4 | trousers, tie | trousers | shoes, belt |
| 5 | tie, shoes, belt | tie | |
| 6 | shoes, belt | shoes | |
| 7 | belt | belt | jacket |
| 8 | jacket | jacket | |

##### Step 2: When it gets stuck: a cycle (Warm-up B)

Courses `0 → 1 → 2 → 0`. Every course has in-degree 1. Nothing is available at the start, so the order is empty while three courses remain.

**◆ Cover this. Why must leftover nodes contain a cycle?** Each leftover node has in-degree at least 1 from **another leftover** node (edges from removed nodes were already subtracted). Walk backward along those incoming edges: you can keep going forever among a finite set of nodes, so you must revisit one: a cycle.

```python
assert kahn([0, 1, 2], [(0, 1), (1, 2), (2, 0)]) is None
assert kahn([0, 1, 2], [(0, 1), (1, 2)]) == [0, 1, 2]
```

##### Step 3: The DFS view: three colors

A second way: do a DFS. A node is finished only after **everything that depends on it** is finished. Listing nodes in order of **finishing**, then reversing, gives a topological order.

To detect cycles, color each node:
- **white**: not visited;
- **gray**: on the current DFS path (being explored);
- **black**: finished.

Meeting a **gray** node means you came back to a node on your own current path: a **cycle**. (Meeting a black node is fine: that part is already done.)

```python
def topo_dfs(n, edges):
    graph = defaultdict(list)
    for a, b in edges:
        graph[a].append(b)
    WHITE, GRAY, BLACK = 0, 1, 2
    color = [WHITE] * n
    finished = []

    def visit(u):
        color[u] = GRAY
        for v in graph[u]:
            if color[v] == GRAY:
                return False                     # back to the current path: a cycle
            if color[v] == WHITE and not visit(v):
                return False
        color[u] = BLACK
        finished.append(u)
        return True

    for u in range(n):
        if color[u] == WHITE and not visit(u):
            return None
    return finished[::-1]

order = topo_dfs(4, [(0, 1), (0, 2), (1, 3), (2, 3)])
assert order[0] == 0 and order[-1] == 3
assert topo_dfs(2, [(0, 1), (1, 0)]) is None
```

**◆ Cover this. Why is a two-color (visited / not visited) DFS not enough to detect a cycle in a directed graph?** In `0 → 1, 0 → 2, 1 → 3, 2 → 3`, the DFS from 0 visits 3 via 1, and later reaches 3 again via 2. Node 3 is "visited", but there is no cycle. Only meeting a node **on the current path** (gray) means a cycle.

> **The idea in plain words.** Repeatedly do a task with no unfinished prerequisites (Kahn). If you get stuck with tasks left, there is a cycle. The DFS version finishes a node only after everything after it is finished; a gray node met again means a cycle.

**One picture.** Getting dressed: you can always put on something that has nothing left to wait for. If everything is waiting on something else, you are in a loop.

#### 4.4 The tool: the recipe

| Decision | Question |
|---|---|
| **Edge direction** | `a → b` means "`a` before `b`". Read the statement carefully: `[course, prereq]` means `prereq → course` |
| **Algorithm** | Kahn (BFS, in-degrees) is iterative and gives cycle detection and "levels"; DFS three-color is short and recursive |
| **Output** | the order; or "possible?"; or the nodes on cycles; or the levels |
| **Ties** | any available node may go next; use a heap for the lexicographically smallest order |

#### 4.5 Why it is correct

**Kahn:** a node is output only when all its predecessors were output, so every edge points forward. If the graph is a DAG, there is always a node with in-degree 0 among those remaining (a DAG has a "source"), so nothing gets stuck.

**DFS:** when `u` finishes, every node reachable from `u` has already finished (otherwise we would still be inside its recursion). So in **reverse finishing order**, `u` comes before everything it points to.

#### 4.6 What it costs

Each node is added once and each edge decrements one in-degree: **`O(V + E)`** for both versions. Space `O(V + E)`.

---

### Part B: Use the tool

#### 4.7 When to use it: three questions

1. **Are there "must come before" relations** (prerequisites, dependencies, build steps, orderings)?
2. **Do I need an order, or to know whether an order exists (no cycle)?**
3. **Do I need the earliest time, the number of rounds, or the longest chain** under those relations? → process in topological order (DP on a DAG).

**Words:** "prerequisite", "depends on", "before", "order", "schedule", "build order", "course", "alien dictionary", "sequence reconstruction", "parallel courses", "minimum semesters", "longest path in a DAG", "detect cycle", "deadlock", "safe states".

#### 4.8 When NOT to use it

| Situation | Why | Use instead |
|---|---|---|
| Undirected graph | "before" has no meaning | cycle detection with union-find or DFS + parent (Chapters 1, 5) |
| Shortest path with general weights and cycles | topological order does not exist | Dijkstra / Bellman-Ford (Chapter 3) |
| Order by a numeric key | no dependencies | sorting |
| Constraints of the form "`a` and `b` must be in different groups" | that is coloring | bipartite check (Chapter 1) |

#### 4.9 Extracting the edges (the key skill)

The algorithm is short. The hard part is **getting the edges right**:

> **"What exactly must come before what? Which way does each edge point?"**

| Problem | Edge | Note |
|---|---|---|
| Course Schedule `[a, b]` = "to take `a`, take `b` first" | `b → a` | the most common direction mistake |
| Alien dictionary: sorted words `w1, w2` | first differing letters `x → y` | only the first difference counts |
| Build order: "`x` depends on `y`" | `y → x` | |
| Sequence reconstruction | consecutive pairs in each sequence | the order is unique iff the queue never has 2 items |
| Parallel courses (minimum semesters) | prerequisite → course | the answer is the number of Kahn **levels** |

**Worked derivation: Alien Dictionary.** *Words are sorted in an unknown alphabet. Return one possible order of the letters, or `""` if the input is invalid.*

1. *What does a sorted pair of words tell us?* Compare `w1` and `w2` letter by letter. At the **first** position where they differ, `w1[i]` comes before `w2[i]` in the alphabet. Nothing after that position tells us anything.
2. *Invalid case:* `w1` is longer than `w2` and `w2` is a prefix of `w1` (like `"abc"` before `"ab"`): impossible in any alphabet.
3. *Nodes:* every letter that appears (including letters with no edges).
4. *Then:* topological sort; a cycle means `""`.

```python
def alien_order(words):
    letters = {ch for w in words for ch in w}
    graph = defaultdict(set)
    indeg = {ch: 0 for ch in letters}
    for w1, w2 in zip(words, words[1:]):
        for a, b in zip(w1, w2):
            if a != b:
                if b not in graph[a]:
                    graph[a].add(b)
                    indeg[b] += 1
                break                            # only the first difference matters
        else:
            if len(w1) > len(w2):
                return ""                        # "abc" before "ab" is impossible
    queue = deque(sorted(ch for ch in letters if indeg[ch] == 0))
    order = []
    while queue:
        u = queue.popleft()
        order.append(u)
        for v in sorted(graph[u]):
            indeg[v] -= 1
            if indeg[v] == 0:
                queue.append(v)
    return "".join(order) if len(order) == len(letters) else ""

assert alien_order(["wrt", "wrf", "er", "ett", "rftt"]) == "wertf"
assert alien_order(["z", "x"]) == "zx"
assert alien_order(["z", "x", "z"]) == ""        # z < x and x < z: a cycle
assert alien_order(["abc", "ab"]) == ""
```

From `wrt, wrf`: `t → f`. From `wrf, er`: `w → e`. From `er, ett`: `r → t`. From `ett, rftt`: `e → r`. Chain: `w → e → r → t → f`.

#### 4.10 The families

| Family | Tool | Example |
|---|---|---|
| **Is it possible?** | Kahn, count output nodes | Course Schedule |
| **Give an order** | Kahn / DFS | Course Schedule II, build order |
| **Derive the edges first** | compare neighbors | Alien Dictionary |
| **Levels / rounds** | Kahn level by level | Parallel Courses, minimum height trees (on undirected trees, peel leaves) |
| **Longest path / earliest finish** | DP in topological order | Parallel Courses III, longest increasing path in a matrix |
| **Nodes not on any cycle** | reverse graph + Kahn | Find Eventual Safe States |
| **Unique order?** | the queue never holds two nodes | Sequence Reconstruction |

#### 4.11 Reductions: DP over a topological order

In a DAG, once nodes are in topological order, any "best over all paths" quantity can be computed in **one pass**: by the time you reach a node, all its predecessors are final (Book 6 builds on this).

**Parallel Courses III.** Course `i` takes `time[i]` months; prerequisites must finish first; any number can run at once. Minimum total months?

```python
def minimum_time(n, relations, time):
    graph = defaultdict(list)
    indeg = [0] * (n + 1)
    for prev, nxt in relations:                  # courses are 1-based
        graph[prev].append(nxt)
        indeg[nxt] += 1
    finish = [0] * (n + 1)                       # the earliest finish of each course
    queue = deque(i for i in range(1, n + 1) if indeg[i] == 0)
    for i in queue:
        finish[i] = time[i - 1]
    while queue:
        u = queue.popleft()
        for v in graph[u]:
            finish[v] = max(finish[v], finish[u] + time[v - 1])     # v starts after its LAST prerequisite
            indeg[v] -= 1
            if indeg[v] == 0:
                queue.append(v)
    return max(finish)

assert minimum_time(3, [[1, 3], [2, 3]], [3, 2, 5]) == 8
assert minimum_time(5, [[1, 5], [2, 5], [3, 5], [3, 4], [4, 5]], [1, 2, 3, 4, 5]) == 12
```

**Careful:** `finish[v]` is only final when its in-degree reaches 0; the `max` along the way accumulates candidates.

---

### Part C: Practice

#### 4.12 Worked problems, with the thinking written out

##### Problem 1: Course Schedule (I and II)

**Think.** `prerequisites[i] = [a, b]` means "`b` before `a`": edge `b → a`. Kahn; possible iff every course is output.

```python
def find_order(num_courses, prerequisites):
    return kahn(list(range(num_courses)), [(b, a) for a, b in prerequisites]) or []

def can_finish(num_courses, prerequisites):
    return len(find_order(num_courses, prerequisites)) == num_courses

assert can_finish(2, [[1, 0]]) is True
assert can_finish(2, [[1, 0], [0, 1]]) is False
order = find_order(4, [[1, 0], [2, 0], [3, 1], [3, 2]])
assert order[0] == 0 and order[-1] == 3
assert find_order(1, []) == [0]
```

##### Problem 2: Parallel Courses (minimum semesters)

**Think.** In each semester take **every** available course. The number of semesters is the number of Kahn **levels**.

```python
def minimum_semesters(n, relations):
    graph = defaultdict(list)
    indeg = [0] * (n + 1)
    for a, b in relations:
        graph[a].append(b)
        indeg[b] += 1
    queue = deque(i for i in range(1, n + 1) if indeg[i] == 0)
    semesters, taken = 0, 0
    while queue:
        semesters += 1
        for _ in range(len(queue)):              # one level = one semester
            u = queue.popleft()
            taken += 1
            for v in graph[u]:
                indeg[v] -= 1
                if indeg[v] == 0:
                    queue.append(v)
    return semesters if taken == n else -1

assert minimum_semesters(3, [[1, 3], [2, 3]]) == 2
assert minimum_semesters(3, [[1, 2], [2, 3], [3, 1]]) == -1
```

##### Problem 3: Find Eventual Safe States

**Restate.** A node is **safe** if every path from it ends at a terminal node (no outgoing edges): it cannot reach a cycle. Return the safe nodes, sorted.

**Think.** Terminal nodes are safe. A node is safe if **all** its out-neighbors are safe. Reverse every edge; now "out-degree 0" becomes the starting point: Kahn on the **reversed** graph with out-degrees, peeling safe nodes.

```python
def eventual_safe_nodes(graph):
    n = len(graph)
    reverse = defaultdict(list)
    out = [len(graph[u]) for u in range(n)]
    for u in range(n):
        for v in graph[u]:
            reverse[v].append(u)
    queue = deque(u for u in range(n) if out[u] == 0)
    safe = [False] * n
    while queue:
        v = queue.popleft()
        safe[v] = True
        for u in reverse[v]:
            out[u] -= 1                          # one more out-neighbor of u is known safe
            if out[u] == 0:
                queue.append(u)
    return [u for u in range(n) if safe[u]]

assert eventual_safe_nodes([[1, 2], [2, 3], [5], [0], [5], [], []]) == [2, 4, 5, 6]
```

##### Problem 4: Longest Increasing Path in a Matrix

**Restate.** The length of the longest strictly increasing path (moving up, down, left, right).

**Think.** Edges go from a smaller cell to a larger neighbor. "Strictly increasing" means **no cycles**: a DAG. Longest path in a DAG → DP. With memoized DFS: `best(r, c) = 1 + max(best of larger neighbors)`.

```python
from functools import cache

def longest_increasing_path(matrix):
    rows, cols = len(matrix), len(matrix[0])

    @cache
    def best(r, c):
        longest = 1
        for dr, dc in ((1, 0), (-1, 0), (0, 1), (0, -1)):
            nr, nc = r + dr, c + dc
            if 0 <= nr < rows and 0 <= nc < cols and matrix[nr][nc] > matrix[r][c]:
                longest = max(longest, 1 + best(nr, nc))
        return longest

    return max(best(r, c) for r in range(rows) for c in range(cols))

assert longest_increasing_path([[9, 9, 4], [6, 6, 8], [2, 1, 1]]) == 4       # 1 → 2 → 6 → 9
assert longest_increasing_path([[3, 4, 5], [3, 2, 6], [2, 2, 1]]) == 4       # 3 → 4 → 5 → 6
```

No `visited` set is needed: the strict increase makes cycles impossible. (Memoized DFS in a DAG is a topological-order DP in disguise.)

##### Problem 5: Minimum Height Trees (peeling leaves)

**Restate.** In an undirected tree, which roots give the smallest height? (There are at most 2.)

**Think.** The best roots are the **centers** of the tree. Peel all leaves (degree 1) layer by layer, like Kahn on an undirected tree; the last 1 or 2 nodes left are the centers.

```python
def find_min_height_trees(n, edges):
    if n <= 2:
        return list(range(n))
    graph = defaultdict(set)
    for a, b in edges:
        graph[a].add(b)
        graph[b].add(a)
    leaves = [u for u in range(n) if len(graph[u]) == 1]
    remaining = n
    while remaining > 2:
        remaining -= len(leaves)
        new_leaves = []
        for leaf in leaves:
            nb = graph[leaf].pop()
            graph[nb].discard(leaf)
            if len(graph[nb]) == 1:
                new_leaves.append(nb)
        leaves = new_leaves
    return sorted(leaves)

assert find_min_height_trees(4, [[1, 0], [1, 2], [1, 3]]) == [1]
assert find_min_height_trees(6, [[3, 0], [3, 1], [3, 2], [3, 4], [5, 4]]) == [3, 4]
```

#### 4.13 Variations: what changes in a new problem

| Variation | What changes |
|---|---|
| Lexicographically smallest order | a min-heap instead of a queue |
| Is the order unique? | it is unique iff the queue never holds more than one node |
| Detect a cycle in a directed graph | Kahn's leftover count, or gray nodes in DFS |
| Earliest finish / longest chain | DP along the order |
| Group by levels | process the queue level by level |

```python
import heapq

def smallest_order(n, edges):
    graph, indeg = defaultdict(list), [0] * n
    for a, b in edges:
        graph[a].append(b)
        indeg[b] += 1
    heap = [u for u in range(n) if indeg[u] == 0]
    heapq.heapify(heap)
    order = []
    while heap:
        u = heapq.heappop(heap)
        order.append(u)
        for v in graph[u]:
            indeg[v] -= 1
            if indeg[v] == 0:
                heapq.heappush(heap, v)
    return order

assert smallest_order(4, [(3, 1), (2, 1)]) == [0, 2, 3, 1]
```

#### 4.14 Mistakes, with inputs that expose them

| Mistake | Failing input | What goes wrong |
|---|---|---|
| Reversed edge direction | `[[1, 0]]` read as `1 → 0` | the order is backward |
| Forgetting nodes without edges | course 2 in `n = 3`, `[[1, 0]]` | missing from the order |
| Two-color DFS cycle detection | `0→1, 0→2, 1→3, 2→3` | reports a false cycle |
| Using every differing letter in Alien Dictionary | `["ab", "ba"]`... comparing all positions | adds wrong edges |
| Missing the prefix check in Alien Dictionary | `["abc", "ab"]` | returns an order instead of `""` |
| Duplicate edges increasing in-degree twice | repeated pairs | node never reaches 0 |
| Reading `finish[v]` before it is final | Parallel Courses III | too small |

#### 4.15 Logic-building drills

**D1. Run Kahn** on `5 → 0, 5 → 2, 4 → 0, 4 → 1, 2 → 3, 3 → 1` (nodes 0..5). Write the queue at each step.
**D2. Extract edges.** (a) "Task `x` must wait for task `y`." (b) In an alien dictionary, `["baa", "abcd", "abca", "cab", "cad"]`. (c) "Recipe `r` needs ingredient `i`; some ingredients are themselves recipes."
**D3. Spot the bug.**

```python
def has_cycle_bad(n, edges):
    graph = defaultdict(list)
    for a, b in edges:
        graph[a].append(b)
    seen = set()
    def dfs(u):
        if u in seen:
            return True
        seen.add(u)
        return any(dfs(v) for v in graph[u])
    return any(dfs(u) for u in range(n))
```

**D4. Rearrange** Kahn's loop:

```text
A.             if indeg[v] == 0: queue.append(v)
B.         order.append(u)
C.     while queue:
D.             indeg[v] -= 1
E.         u = queue.popleft()
F.         for v in graph[u]:
```

*Answers.* D1. In-degrees: 0:2, 1:2, 2:1, 3:1, 4:0, 5:0. Queue `[4, 5]`. Pop 4: 0 → 1, 1 → 1. Pop 5: 0 → 0 (push), 2 → 0 (push). Pop 0. Pop 2: 3 → 0 (push). Pop 3: 1 → 0 (push). Pop 1. Order `[4, 5, 0, 2, 3, 1]`. D2. (a) `y → x`; (b) `b → a` (baa/abcd), `d → a` (abcd/abca), `a → c` (abca/cab), `b → d` (cab/cad); (c) `i → r` for each ingredient that is a recipe (and supplies are sources). D3. It treats **any** revisited node as a cycle (two colors), so it fails on diamonds like `0→1, 0→2, 1→3, 2→3`. Use three colors. D4. C, E, B, F, D, A.

#### 4.16 Exercises with answers

**Easy.** (1) *Course Schedule* (above).
**Medium.** (2) *Find All Possible Recipes from Given Supplies.* (3) *Sequence Reconstruction* (is `nums` the only shortest supersequence of `sequences`?).
**Hard.** (4) *Sort Items by Groups Respecting Dependencies* (two-level topological sort; sketch it).

```python
# 2
def find_all_recipes(recipes, ingredients, supplies):
    graph, indeg = defaultdict(list), {r: len(ing) for r, ing in zip(recipes, ingredients)}
    for r, ing in zip(recipes, ingredients):
        for i in ing:
            graph[i].append(r)
    queue = deque(supplies)
    made = []
    while queue:
        item = queue.popleft()
        for r in graph[item]:
            indeg[r] -= 1
            if indeg[r] == 0:
                made.append(r)
                queue.append(r)                  # a made recipe is now a supply
    return made
assert find_all_recipes(["bread"], [["yeast", "flour"]], ["yeast", "flour", "corn"]) == ["bread"]
assert find_all_recipes(["bread", "sandwich"], [["yeast", "flour"], ["bread", "meat"]],
                        ["yeast", "flour", "meat"]) == ["bread", "sandwich"]

# 3
def sequence_reconstruction(nums, sequences):
    n = len(nums)
    graph, indeg = defaultdict(set), [0] * (n + 1)
    for seq in sequences:
        for a, b in zip(seq, seq[1:]):
            if b not in graph[a]:
                graph[a].add(b)
                indeg[b] += 1
    queue = deque(i for i in range(1, n + 1) if indeg[i] == 0)
    order = []
    while queue:
        if len(queue) > 1:
            return False                         # two choices: not unique
        u = queue.popleft()
        order.append(u)
        for v in graph[u]:
            indeg[v] -= 1
            if indeg[v] == 0:
                queue.append(v)
    return order == nums
assert sequence_reconstruction([1, 2, 3], [[1, 2], [1, 3]]) is False
assert sequence_reconstruction([1, 2, 3], [[1, 2], [1, 3], [2, 3]]) is True
```

(4) Topologically sort the **groups** using the cross-group dependencies, then topologically sort the items **inside** each group using within-group dependencies, and concatenate. Either sort failing means `[]`.

#### 4.17 Interview questions

**Q: What is a topological order and when does one exist?** An ordering of nodes where every edge goes forward; it exists exactly when the directed graph has no cycle.

**Q: Explain Kahn's algorithm.** Compute in-degrees; queue all in-degree-0 nodes; repeatedly output one and decrement its neighbors' in-degrees, queueing those that reach 0. If not all nodes are output, there is a cycle. `O(V + E)`.

**Q: How do you detect a cycle in a directed graph with DFS?** Three colors; reaching a gray node (on the current path) means a cycle.

**Q: How do you get the minimum number of semesters?** Run Kahn level by level; the number of levels.

#### 4.18 The ladder: from basic to advanced

| Rung | Problem | New idea | The question that unlocks it |
|---|---|---|---|
| 1 | Course Schedule | Kahn + count | "Can everything be removed?" |
| 2 | Course Schedule II | output the order | "Which edge direction?" |
| 3 | Parallel Courses | Kahn levels | "How many rounds?" |
| 4 | Find All Possible Recipes | items become supplies | "What unlocks what?" |
| 5 | Find Eventual Safe States | reverse graph peeling | "Which nodes cannot reach a cycle?" |
| 6 | Minimum Height Trees | peel leaves | "Where is the center?" |
| 7 | Alien Dictionary | derive edges + prefix check | "What does one sorted pair tell me?" |
| 8 | Sequence Reconstruction | uniqueness | "Is there ever a choice?" |
| 9 | Parallel Courses III | DP in topological order | "When is a finish time final?" |
| 10 | Longest Increasing Path | DAG + memoized DFS | "Why are there no cycles?" |

#### 4.19 Pattern card and problem list

| Part | Content |
|---|---|
| **Signal** | prerequisites, dependencies, "before", order, cycle, semesters, alien order |
| **Idea** | repeatedly take a node with no unfinished prerequisites; leftovers mean a cycle |
| **Template** | in-degrees + queue of zeros + decrement neighbors |
| **Invariant** | every output node's predecessors were all output before it |
| **Traps** | edge direction; isolated nodes; two-color cycle detection; duplicate edges |

| Problem | Difficulty | Hint 1 | Hint 2 |
|---|---|---|---|
| Course Schedule II | medium | `b → a` | Kahn |
| Alien Dictionary | hard | first differing letter | prefix check |
| Parallel Courses III | hard | DP on the order | `max` of predecessors |
| Find Eventual Safe States | medium | reverse edges | peel terminals |
| Longest Increasing Path | hard | DAG | memoized DFS |
| Minimum Height Trees | medium | peel leaves | 1 or 2 centers |

#### 4.20 Recall quiz (close the book)

1. When does a topological order exist?
2. Explain Kahn's algorithm and how it detects cycles.
3. Why does DFS cycle detection need three colors?
4. Which way does the edge point for `[course, prereq]`?
5. What edges does a pair of sorted alien words give?
6. How do you compute the earliest finish time with prerequisites?

#### 4.21 Recap

- **Topological order:** every edge points forward; exists iff there is no directed cycle.
- **Kahn:** in-degrees, a queue of zero in-degree nodes, decrement neighbors; leftovers mean a cycle; levels = rounds. **DFS:** reverse finishing order; gray = cycle.
- **The skill is extracting edges** in the right direction (prerequisites, first differing letters).
- DP along the topological order gives longest paths and earliest finish times.

---

## Chapter 5: Union-find and minimum spanning trees

**How to read this chapter.** **Part A** builds union-find (also called a **disjoint set union**, DSU) from the friend-groups question "are these two people in the same group?", asked while friendships keep being added. The idea: every group has a **leader**; two people are in the same group if they have the same leader; joining groups means making one leader follow the other. Two small tricks (**path compression** and **union by size**) make each operation almost `O(1)`. **Part B** shows where union-find beats DFS (edges arriving over time, cycle detection, grouping by equivalence) and uses it to build a **minimum spanning tree** (Kruskal). **Part C** is practice.

---

### Part A: Understand the tool

#### 5.1 What problem does this solve?

- Friendships are added one at a time. After each, how many friend groups are there? Are Ann and Bob connected yet?
- Accounts share email addresses. Merge the accounts that belong to the same person.
- Adding a road between two towns: does it create a loop?
- Connect all cities with the cheapest set of roads (a minimum spanning tree).

DFS can answer "are they connected?" but you would rerun it after every new edge: `O(V + E)` each time. **Union-find** keeps the groups up to date as edges arrive, in almost constant time per operation.

In one sentence: *each group has a leader; `find` walks up to the leader; `union` makes one group's leader point to the other's.*

#### 5.2 Try it first

Fifteen minutes, with a pencil.

> **Warm-up A.** People `0..5`. Friendships arrive: `(0, 1)`, `(2, 3)`, `(1, 2)`, `(4, 5)`, `(3, 0)`. After each, how many groups are there? Which friendship joined two people who were **already** in the same group?
>
> **Warm-up B.** Draw each group as a tree where everyone points to a "leader". When `(1, 2)` arrives, how do you merge the group `{0, 1}` with the group `{2, 3}` by changing just **one** arrow?

#### 5.3 Building the idea from nothing

##### Step 1: Everyone points to a parent; the root is the leader

Start with every person as their own leader: `parent[i] = i`.

```text
parent: [0, 1, 2, 3, 4, 5]          six groups
```

To find someone's leader, follow `parent` until you reach a person who is their own parent: `find(x)`.

##### Step 2: Union = point one leader at the other (Warm-up B)

`union(a, b)`: find both leaders. If they are different, make one leader's parent the other leader. **One arrow changes**, and the whole group follows, because everyone in it eventually walks up to that leader.

```text
union(0, 1): leaders 0 and 1 → parent[1] = 0          {0, 1}  {2}  {3}  {4}  {5}
union(2, 3): parent[3] = 2                            {0, 1}  {2, 3}  {4}  {5}
union(1, 2): leaders 0 and 2 → parent[2] = 0          {0, 1, 2, 3}  {4}  {5}
union(4, 5): parent[5] = 4                            {0, 1, 2, 3}  {4, 5}
union(3, 0): leaders find(3) = 0 and find(0) = 0 → SAME: no change, this edge closes a cycle
groups after each: 5, 4, 3, 2, 2
```

```text
        0              4
      /   \            |
     1     2           5
           |
           3
```

##### Step 3: The danger: tall trees

If you always attach in an unlucky direction, a group can become a long chain: `find` then walks the whole chain, `O(n)`.

**Trick 1: union by size.** Attach the **smaller** group under the leader of the **larger** one. A person's depth grows only when their group at least doubles in size, so depth is at most `log₂ n`.

**Trick 2: path compression.** During `find(x)`, after you discover the leader, make every node on the path point **directly** to the leader. The next `find` on any of them is one step.

**◆ Cover this. Why does path compression not break anything?** The leader of the group does not change; we only shorten the arrows to it. Every node still reaches the same leader.

With both tricks, the cost per operation is `O(α(n))`, where `α` is the inverse Ackermann function: at most 4 for any input that fits in the universe. Treat it as constant.

```python
class DSU:
    def __init__(self, n):
        self.parent = list(range(n))
        self.size = [1] * n
        self.groups = n

    def find(self, x):
        root = x
        while self.parent[root] != root:
            root = self.parent[root]
        while self.parent[x] != root:            # path compression
            self.parent[x], x = root, self.parent[x]
        return root

    def union(self, a, b):
        ra, rb = self.find(a), self.find(b)
        if ra == rb:
            return False                         # already together: this edge closes a cycle
        if self.size[ra] < self.size[rb]:
            ra, rb = rb, ra                      # ra is the larger group
        self.parent[rb] = ra
        self.size[ra] += self.size[rb]
        self.groups -= 1
        return True

d = DSU(6)
results = [d.union(a, b) for a, b in [(0, 1), (2, 3), (1, 2), (4, 5), (3, 0)]]
assert results == [True, True, True, True, False]       # (3, 0) joined people already together
assert d.groups == 2
assert d.find(3) == d.find(0) and d.find(4) != d.find(0)
```

> **The idea in plain words.** Every group has a leader. Same leader means same group. Merge groups by pointing one leader at the other; keep trees short by attaching small to large and by shortening paths after every search.

**One picture.** Companies merging: when two companies merge, one CEO reports to the other, and every employee's chain of command now ends at the same top person. Path compression is every employee learning the top person's name directly.

#### 5.4 The tool: the operations

| Operation | Meaning | Cost |
|---|---|---|
| `find(x)` | the leader of `x`'s group | `O(α(n))` amortized |
| `union(a, b)` | merge the groups; returns whether they were separate | `O(α(n))` |
| `find(a) == find(b)` | are `a` and `b` connected? | `O(α(n))` |
| `groups` | number of groups (decrement on each successful union) | `O(1)` |
| `size[find(x)]` | size of `x`'s group | `O(α(n))` |

**Keys that are not `0..n−1`** (strings, coordinates): use a dict for `parent` and add nodes on first sight.

```python
class DSUDict:
    def __init__(self):
        self.parent = {}

    def find(self, x):
        self.parent.setdefault(x, x)
        root = x
        while self.parent[root] != root:
            root = self.parent[root]
        while self.parent[x] != root:
            self.parent[x], x = root, self.parent[x]
        return root

    def union(self, a, b):
        ra, rb = self.find(a), self.find(b)
        if ra != rb:
            self.parent[rb] = ra
        return ra != rb

dd = DSUDict()
dd.union("ann", "bob"); dd.union("cy", "dee"); dd.union("bob", "dee")
assert dd.find("ann") == dd.find("cy")
```

(Without union by size, path compression alone is still fast in practice.)

#### 5.5 Why it is correct

*Invariant:* two items are in the same group (connected by the unions so far) **if and only if** they have the same root. `union` merges two groups by joining their roots, which keeps the invariant. `find` and path compression change only arrows inside a group, never the root.

#### 5.6 What it costs

`O(α(n))` per operation with both tricks, which is effectively constant; `O(log n)` with only one of them. `O(n)` space. Processing `E` edges: about `O(E)`.

---

### Part B: Use the tool

#### 5.7 When to use it: three questions

1. **Do connections arrive over time** (and I must answer questions in between)?
2. **Is the question only about grouping** (same group? how many groups? how big?), not about paths or distances?
3. **Do I need to detect the edge that creates a cycle in an undirected graph**, or add edges cheapest first?

**Words:** "connected components" (dynamic), "number of provinces", "merge accounts", "redundant connection", "union", "equivalent", "similar", "same group", "number of islands II" (land added over time), "minimum spanning tree", "connect all points with minimum cost", "satisfiability of equations", "earliest time everyone is connected".

#### 5.8 When NOT to use it

| Situation | Why | Use instead |
|---|---|---|
| Shortest paths or distances | DSU knows groups, not paths | BFS / Dijkstra |
| Directed reachability or ordering | DSU ignores direction | DFS / topological sort |
| Edges are **removed** over time | DSU cannot split groups | process the removals **in reverse** as additions, or other structures |
| A single static "count components" | DFS is just as easy | DFS (either works) |

**Reversing deletions.** If a problem removes edges or nodes one at a time and asks about groups after each removal, reverse time: start from the final state and **add** them back in reverse order with union-find. Record the answers backwards.

#### 5.9 Deciding what to union (the key skill)

> **"What are the items, and which pairs are *the same group*? Can I express 'same group' as a set of pairs to union?"**

| Problem | Items | Union |
|---|---|---|
| Number of provinces | cities | each direct connection |
| Accounts merge | emails | all emails in one account (union each with the account's first email) |
| Satisfiability of equations (`a==b`, `a!=b`) | letters | every `==`; then check that no `!=` pair shares a root |
| Redundant connection | nodes | each edge; the first edge whose ends already share a root |
| Number of islands II | land cells | a new land cell with each land neighbor |
| Most stones removed (same row or column) | stones (or rows and columns) | stones sharing a row or column |
| Similar string groups | strings | pairs that are "similar" |
| Smallest string with swaps | positions | each swap pair; then sort letters within each group |

**Worked derivation: Accounts Merge.** *Each account is `[name, email1, email2, ...]`. Two accounts belong to the same person if they share any email. Merge them.*

1. *Items:* **emails** (names can repeat across different people).
2. *Same group:* all emails in one account. Union each email with the account's first email.
3. *Output:* group emails by their root; attach the name (remember which name each email belongs to).

```python
def accounts_merge(accounts):
    dsu = DSUDict()
    owner = {}
    for name, *emails in accounts:
        for e in emails:
            owner[e] = name
            dsu.union(emails[0], e)
    groups = defaultdict(list)
    for e in owner:
        groups[dsu.find(e)].append(e)
    return sorted([owner[root]] + sorted(es) for root, es in groups.items())

accounts = [["John", "johnsmith@mail.com", "john_newyork@mail.com"],
            ["John", "johnsmith@mail.com", "john00@mail.com"],
            ["Mary", "mary@mail.com"],
            ["John", "johnnybravo@mail.com"]]
assert accounts_merge(accounts) == [
    ["John", "john00@mail.com", "john_newyork@mail.com", "johnsmith@mail.com"],
    ["John", "johnnybravo@mail.com"],
    ["Mary", "mary@mail.com"]]
```

#### 5.10 Minimum spanning trees

A **spanning tree** connects all `V` nodes with `V − 1` edges and no cycle. A **minimum spanning tree (MST)** has the smallest total weight. ("Connect all cities with the cheapest roads.")

**Kruskal's algorithm** (union-find):
1. Sort edges by weight.
2. Take each edge in order; **add it if it joins two different groups** (union returns True). Skip it if it would close a cycle.
3. Stop after `V − 1` edges.

**◆ Cover this. Why is taking the cheapest edge that does not create a cycle always safe?** Consider any cut that separates the current group of `u` from the rest. The cheapest edge crossing that cut must belong to some MST (if an MST used a more expensive crossing edge instead, swapping it for the cheaper one would reduce the total and still connect everything). This is the **cut property**, an exchange argument like Book 2, Chapter 3.

```python
def kruskal(n, edges):
    dsu = DSU(n)
    total, used = 0, 0
    for w, u, v in sorted(edges):
        if dsu.union(u, v):
            total += w
            used += 1
            if used == n - 1:
                break
    return total if used == n - 1 else None      # None: the graph is not connected

assert kruskal(4, [(1, 0, 1), (4, 0, 2), (2, 1, 2), (5, 2, 3), (3, 1, 3)]) == 6     # 1 + 2 + 3
assert kruskal(3, [(1, 0, 1)]) is None
```

**Prim's algorithm** (heap): grow one tree from a start node, always adding the cheapest edge from the tree to a node outside it (Dijkstra-like, but the key is the **edge** weight, not the path distance). Good for dense graphs and points in the plane.

```python
import heapq

def prim_points(points):
    """Min Cost to Connect All Points (Manhattan distance)."""
    n = len(points)
    in_tree = [False] * n
    best = [float("inf")] * n                    # cheapest known edge from the tree to each point
    best[0] = 0
    total = 0
    for _ in range(n):
        u = min((i for i in range(n) if not in_tree[i]), key=lambda i: best[i])     # O(n^2) overall
        in_tree[u] = True
        total += best[u]
        for v in range(n):
            if not in_tree[v]:
                d = abs(points[u][0] - points[v][0]) + abs(points[u][1] - points[v][1])
                if d < best[v]:
                    best[v] = d
    return total

assert prim_points([[0, 0], [2, 2], [3, 10], [5, 2], [7, 0]]) == 20
assert prim_points([[3, 12], [-2, 5], [-4, 1]]) == 18
```

The `O(n²)` array version is the right choice for a **complete** graph (every pair of points is an edge: `E = n²`).

#### 5.11 The families

| Family | Example |
|---|---|
| **Dynamic connectivity** | Number of Islands II, Earliest Moment When Everyone Becomes Friends |
| **Count groups** | Number of Provinces, Number of Connected Components |
| **Merge by shared keys** | Accounts Merge, Similar String Groups |
| **Cycle detection (undirected)** | Redundant Connection, Graph Valid Tree |
| **Equivalence constraints** | Satisfiability of Equality Equations |
| **Group, then process each group** | Smallest String With Swaps, Lexicographically Smallest Equivalent String |
| **Minimum spanning tree** | Min Cost to Connect All Points, Connecting Cities With Minimum Cost |
| **Union in sorted order** | Swim in Rising Water (union cells by increasing height until start and end connect) |

---

### Part C: Practice

#### 5.12 Worked problems, with the thinking written out

##### Problem 1: Redundant Connection

**Restate.** A tree with one extra edge added. Return the edge that, removed, leaves a tree (the last such edge in the input).

**Think.** Add edges one by one; the first edge whose two ends **already** share a root closes the cycle.

```python
def find_redundant_connection(edges):
    dsu = DSU(len(edges) + 1)                    # nodes are 1..n
    for a, b in edges:
        if not dsu.union(a, b):
            return [a, b]

assert find_redundant_connection([[1, 2], [1, 3], [2, 3]]) == [2, 3]
assert find_redundant_connection([[1, 2], [2, 3], [3, 4], [1, 4], [1, 5]]) == [1, 4]
```

##### Problem 2: Satisfiability of Equality Equations

**Think.** Union every `a==b`. Then every `a!=b` must have different roots. **Order matters:** process all `==` first.

```python
def equations_possible(equations):
    dsu = DSUDict()
    for eq in equations:
        if eq[1] == "=":
            dsu.union(eq[0], eq[3])
    return all(dsu.find(eq[0]) != dsu.find(eq[3]) for eq in equations if eq[1] == "!")

assert equations_possible(["a==b", "b!=a"]) is False
assert equations_possible(["b==a", "a==b"]) is True
assert equations_possible(["a==b", "b==c", "a==c"]) is True
assert equations_possible(["a==b", "b!=c", "c==a"]) is False
assert equations_possible(["c==c", "b==d", "x!=z"]) is True
```

##### Problem 3: Number of Islands II (land added over time)

**Restate.** A grid starts as water. `positions` adds land cells one at a time. After each, how many islands?

**Think.** Each new land cell is a new group (+1). Union it with each land neighbor; every successful union merges two islands (−1).

```python
def num_islands_2(m, n, positions):
    dsu = DSU(m * n)
    land = set()
    out, count = [], 0
    for r, c in positions:
        if (r, c) in land:
            out.append(count)                    # adding existing land changes nothing
            continue
        land.add((r, c))
        count += 1
        for dr, dc in ((1, 0), (-1, 0), (0, 1), (0, -1)):
            nr, nc = r + dr, c + dc
            if (nr, nc) in land and dsu.union(r * n + c, nr * n + nc):
                count -= 1
        out.append(count)
    return out

assert num_islands_2(3, 3, [[0, 0], [0, 1], [1, 2], [2, 1]]) == [1, 1, 2, 3]
assert num_islands_2(3, 3, [[0, 0], [0, 1], [1, 1], [0, 1]]) == [1, 1, 1, 1]
```

The cell `(r, c)` becomes the integer `r × n + c` (Book 2, Chapter 8).

##### Problem 4: Smallest String With Swaps

**Restate.** Pairs of indices may be swapped any number of times. Return the lexicographically smallest string reachable.

**Think.** Repeated swaps can arrange the letters in a **connected** group of positions in **any** order. So: union the pairs, then within each group, put its letters in sorted order into its sorted positions.

```python
def smallest_string_with_swaps(s, pairs):
    dsu = DSU(len(s))
    for a, b in pairs:
        dsu.union(a, b)
    groups = defaultdict(list)
    for i in range(len(s)):
        groups[dsu.find(i)].append(i)
    out = list(s)
    for idx in groups.values():
        for i, ch in zip(idx, sorted(s[i] for i in idx)):     # idx is already increasing
            out[i] = ch
    return "".join(out)

assert smallest_string_with_swaps("dcab", [[0, 3], [1, 2]]) == "bacd"
assert smallest_string_with_swaps("dcab", [[0, 3], [1, 2], [0, 2]]) == "abcd"
assert smallest_string_with_swaps("cba", [[0, 1], [1, 2]]) == "abc"
```

##### Problem 5: Most Stones Removed with Same Row or Column

**Restate.** A stone can be removed if another stone shares its row or column. Maximize removals.

**Think.** Stones sharing a row or column form groups; each group can be reduced to **one** stone. Answer = stones − groups. Trick: union the **row** `r` with the **column** `c` (as different keys) for each stone: stones sharing a row or column end up connected through those keys.

```python
def remove_stones(stones):
    dsu = DSUDict()
    for r, c in stones:
        dsu.union(("r", r), ("c", c))
    groups = {dsu.find(("r", r)) for r, _ in stones}
    return len(stones) - len(groups)

assert remove_stones([[0, 0], [0, 1], [1, 0], [1, 2], [2, 1], [2, 2]]) == 5
assert remove_stones([[0, 0], [0, 2], [1, 1], [2, 0], [2, 2]]) == 3
assert remove_stones([[0, 0]]) == 0
```

##### Problem 6: Swim in Rising Water (union in sorted order)

**Think.** Add cells in increasing order of height, uniting each with already-added neighbors. The answer is the height at which the top-left and bottom-right first share a root. (Chapter 3 solved it with Dijkstra; this is the union-find view.)

```python
def swim_dsu(grid):
    n = len(grid)
    order = sorted((grid[r][c], r, c) for r in range(n) for c in range(n))
    dsu, added = DSU(n * n), set()
    for h, r, c in order:
        added.add((r, c))
        for dr, dc in ((1, 0), (-1, 0), (0, 1), (0, -1)):
            nr, nc = r + dr, c + dc
            if (nr, nc) in added:
                dsu.union(r * n + c, nr * n + nc)
        if dsu.find(0) == dsu.find(n * n - 1):
            return h
    return 0

assert swim_dsu([[0, 2], [1, 3]]) == 3
```

#### 5.13 Variations: what changes in a new problem

| Variation | What changes |
|---|---|
| Group sizes | track `size[root]` |
| Largest group | max of sizes after each union |
| Weighted DSU (ratios, `a / b = k`) | store a weight to the parent; combine on find (Evaluate Division) |
| Remove edges over time | reverse the process into additions |
| Earliest time everyone is connected | sort events by time; union until `groups == 1` |
| MST must include / exclude a given edge | force it first, or skip it, then run Kruskal |

```python
def earliest_acq(logs, n):
    dsu = DSU(n)
    for t, a, b in sorted(logs):
        dsu.union(a, b)
        if dsu.groups == 1:
            return t
    return -1

assert earliest_acq([[20190101, 0, 1], [20190104, 3, 4], [20190107, 2, 3], [20190211, 1, 5],
                     [20190224, 2, 4], [20190301, 0, 3], [20190312, 1, 2], [20190322, 4, 5]], 6) == 20190301
```

#### 5.14 Mistakes, with inputs that expose them

| Mistake | Failing input | What goes wrong |
|---|---|---|
| Comparing `parent[a] == parent[b]` instead of roots | after a few unions | false "different groups" |
| Setting `parent[a] = b` instead of joining **roots** | `union(1, 2)` when 1 already has a parent | splits a group |
| Decrementing the group count when roots were already equal | Redundant Connection | count too low |
| Processing `!=` before all `==` | `["a!=b", "b==a"]` | passes wrongly |
| Recursive `find` on long chains without compression | 10⁵ nodes in a chain | `RecursionError` |
| Unioning names instead of emails | two different Johns | merges different people |
| Using DSU for shortest paths | | DSU has no distances |

#### 5.15 Logic-building drills

**D1. Trace** `DSU(5)` with unions `(0, 1), (1, 2), (3, 4), (2, 0), (2, 3)`. Write `parent` and `groups` after each.
**D2. What to union?** (a) "Group words that are synonyms (pairs given), then list all sentences"; (b) "Are two people related if relations are 'parent of'?"; (c) "Connect cities with roads; some roads are already built (cost 0)".
**D3. Spot the bug.**

```python
class DSUBad:
    def __init__(self, n):
        self.parent = list(range(n))
    def find(self, x):
        return self.parent[x]
    def union(self, a, b):
        self.parent[self.find(b)] = self.find(a)
```

**D4. Rearrange** Kruskal:

```text
A.             total += w; used += 1
B.     return total if used == n - 1 else None
C.     for w, u, v in sorted(edges):
D.         if dsu.union(u, v):
E.     dsu, total, used = DSU(n), 0, 0
F. def kruskal(n, edges):
```

*Answers.* D1. `(0,1)`: parent `[0,0,2,3,4]`, 4 groups. `(1,2)`: roots 0 and 2; 0 is larger → `parent[2] = 0`: `[0,0,0,3,4]`, 3 groups. `(3,4)`: `[0,0,0,3,3]`, 2 groups. `(2,0)`: same root, no change. `(2,3)`: roots 0 (size 3) and 3 (size 2) → `parent[3] = 0`: `[0,0,0,0,3]`, 1 group. D2. (a) union synonym pairs; then words in a group are interchangeable; (b) not DSU if direction matters ("ancestor of" needs a directed search); for "related at all", union each pair; (c) union the already-built roads first (cost 0), then Kruskal on the rest. D3. `find` returns the **parent**, not the **root**: after `union(0, 1)` and `union(1, 2)`, `find(2)` returns 1, not 0. It must walk up to the root. D4. F, E, C, D, A, B.

#### 5.16 Exercises with answers

**Easy.** (1) *Find if Path Exists in Graph* with DSU.
**Medium.** (2) *Number of Operations to Make Network Connected* (cables to move). (3) *Lexicographically Smallest Equivalent String*.
**Hard.** (4) *Evaluate Division* (weighted union-find).

```python
# 1
def valid_path_dsu(n, edges, s, t):
    dsu = DSU(n)
    for a, b in edges:
        dsu.union(a, b)
    return dsu.find(s) == dsu.find(t)
assert valid_path_dsu(3, [[0, 1], [1, 2], [2, 0]], 0, 2) is True

# 2: you need at least n - 1 cables; then the answer is (groups - 1)
def make_connected(n, connections):
    if len(connections) < n - 1:
        return -1
    dsu = DSU(n)
    for a, b in connections:
        dsu.union(a, b)
    return dsu.groups - 1
assert make_connected(4, [[0, 1], [0, 2], [1, 2]]) == 1
assert make_connected(6, [[0, 1], [0, 2], [0, 3], [1, 2]]) == -1

# 3: the root of each group is its smallest letter
def smallest_equivalent_string(s1, s2, base):
    parent = {ch: ch for ch in "abcdefghijklmnopqrstuvwxyz"}
    def find(x):
        while parent[x] != x:
            parent[x] = parent[parent[x]]        # path halving
            x = parent[x]
        return x
    for a, b in zip(s1, s2):
        ra, rb = find(a), find(b)
        if ra != rb:
            parent[max(ra, rb)] = min(ra, rb)    # the smaller letter leads
    return "".join(find(ch) for ch in base)
assert smallest_equivalent_string("parker", "morris", "parser") == "makkek"
assert smallest_equivalent_string("hello", "world", "hold") == "hdld"

# 4: weight[x] = value of x / value of parent[x]
def calc_equation(equations, values, queries):
    parent, weight = {}, {}

    def find(x):
        if parent[x] != x:
            root = find(parent[x])
            weight[x] *= weight[parent[x]]       # now relative to the root
            parent[x] = root
        return parent[x]

    for (a, b), k in zip(equations, values):
        for x in (a, b):
            if x not in parent:
                parent[x], weight[x] = x, 1.0
        ra, rb = find(a), find(b)
        if ra != rb:
            parent[ra] = rb
            weight[ra] = weight[b] * k / weight[a]          # a / b = k
    out = []
    for a, b in queries:
        if a not in parent or b not in parent or find(a) != find(b):
            out.append(-1.0)
        else:
            out.append(weight[a] / weight[b])
    return out

res = calc_equation([["a", "b"], ["b", "c"]], [2.0, 3.0], [["a", "c"], ["b", "a"], ["a", "e"], ["a", "a"], ["x", "x"]])
assert [round(x, 5) for x in res] == [6.0, 0.5, -1.0, 1.0, -1.0]
```

(4) After `find`, `weight[x]` is `x / root`. Then `a / b = (a / root) / (b / root)`. When joining `ra` under `rb`: we know `a / b = k`, `a = weight[a] · ra` and `b = weight[b] · rb`, so `ra / rb = k · weight[b] / weight[a]`.

#### 5.17 Interview questions

**Q: What is union-find and what are its operations?** A forest where each tree is a group with a root as leader. `find` returns the root; `union` links two roots. With path compression and union by size, both are nearly `O(1)` amortized.

**Q: Union-find or DFS for connected components?** Either for a static graph. Union-find when edges arrive over time or you must detect the edge that creates a cycle.

**Q: Explain Kruskal's algorithm.** Sort edges by weight; add each edge whose ends are in different groups (union-find); stop at `V − 1` edges. `O(E log E)`.

**Q: Kruskal or Prim?** Kruskal for sparse edge lists; Prim (heap, or `O(V²)` array) for dense graphs like all pairs of points.

#### 5.18 The ladder: from basic to advanced

| Rung | Problem | New idea | The question that unlocks it |
|---|---|---|---|
| 1 | Number of Provinces | union + count groups | "Same group?" |
| 2 | Redundant Connection | union returns False on a cycle | "Which edge closes a loop?" |
| 3 | Make Network Connected | edges available vs groups | "How many cables must move?" |
| 4 | Equality Equations | all `==` first, then check `!=` | "Does order matter?" |
| 5 | Accounts Merge | union the right items (emails) | "What is the item?" |
| 6 | Smallest String With Swaps | group, then sort within | "What can a group become?" |
| 7 | Most Stones Removed | union rows with columns | "How do I connect through shared rows?" |
| 8 | Number of Islands II | dynamic land | "What changes when land is added?" |
| 9 | Min Cost to Connect All Points | MST (Prim / Kruskal) | "Cheapest set of edges connecting all?" |
| 10 | Evaluate Division | weighted DSU | "What does each arrow mean?" |

#### 5.19 Pattern card and problem list

| Part | Content |
|---|---|
| **Signal** | groups, connected, merge, equivalent, redundant edge, connect all at minimum cost, edges over time |
| **Idea** | each group has a root; `find` walks up (compressing); `union` links roots (small under large) |
| **Template** | the `DSU` class in 5.3 |
| **Invariant** | same root ⇔ same group |
| **Traps** | comparing parents not roots; linking non-roots; `!=` before `==`; wrong items |

| Problem | Difficulty | Hint 1 | Hint 2 |
|---|---|---|---|
| Redundant Connection | medium | first failing union | |
| Accounts Merge | medium | union emails | owner map |
| Number of Islands II | hard | `+1` per land, `−1` per merge | |
| Min Cost to Connect All Points | medium | Prim `O(n²)` | or Kruskal |
| Smallest String With Swaps | medium | groups of positions | sort letters per group |
| Evaluate Division | medium | weighted DSU | or BFS on a weighted graph |

#### 5.20 Recall quiz (close the book)

1. How does `find` work, and what does path compression do?
2. Why attach the smaller group under the larger?
3. How do you detect the edge that closes a cycle?
4. State Kruskal's algorithm and the reason it is correct.
5. In Accounts Merge, why union emails and not names?
6. How do you handle edges that are removed over time?

#### 5.21 Recap

- **Union-find:** every group has a root; `find` with path compression, `union` by size: nearly `O(1)` per operation.
- Use it for **groups that grow over time**, undirected cycle detection, equivalences, and **Kruskal's MST**.
- **The skill:** choose the items and the pairs that mean "same group"; then group and process.
- MST: Kruskal (sort edges + DSU) or Prim (grow one tree with the cheapest crossing edge).

---

## Chapter 6: Backtracking

**How to read this chapter.** Backtracking is how you **generate every possibility** without missing any or repeating any, and how you **stop early** when a partial choice cannot work. **Part A** builds it as a walk through a **decision tree** (choose, explore, un-choose), using recursion from Book 3, Chapter 5. **Part B** teaches the two decisions that every backtracking problem needs: **what is a choice at each step** (and how to avoid duplicates), and **how to prune**. It gives four templates (subsets, combinations, permutations, placements) that cover almost everything. **Part C** works through the classics: Combination Sum, Palindrome Partitioning, Word Search, N-Queens, Sudoku.

---

### Part A: Understand the tool

#### 6.1 What problem does this solve?

Some questions have no clever shortcut: the answer **is** a list of all possibilities, or the only known way to decide is to try them.

- All subsets of a set; all permutations; all combinations that sum to a target.
- Place 8 queens on a chessboard so none attack each other.
- Fill a Sudoku.
- Can this word be traced in a grid of letters?
- Split a string into palindromes, in every possible way.

Trying every possibility naively often explores far more than necessary, or produces duplicates. **Backtracking** builds a solution **one choice at a time**, and as soon as a partial solution **cannot** lead to a valid answer, it **abandons** it and goes back to try the next choice.

In one sentence: *walk a tree of decisions depth-first: make a choice, explore what follows, undo the choice, try the next; prune branches that cannot succeed.*

#### 6.2 Try it first

Fifteen minutes, with a pencil.

> **Warm-up A.** Write all subsets of `[1, 2, 3]` by deciding, for each number in turn, "take it or not". Draw the decisions as a tree.
>
> **Warm-up B.** Place 4 queens on a 4×4 board so that no two share a row, column or diagonal. Try row by row. When you get stuck in a row, what do you do?

#### 6.3 Building the idea from nothing

##### Step 1: A decision tree (Warm-up A)

Each level of the tree is one decision. For subsets: level `i` decides "is `nums[i]` in?"

```text
                         []
               take 1? /     \ no
                   [1]         []
            2? /      \     /      \
           [1,2]     [1]  [2]       []
        3? / \      / \   / \      /  \
    [1,2,3][1,2] [1,3][1] [2,3][2] [3]  []      ← the 8 leaves are the 8 subsets
```

Walking this tree **depth-first** visits every leaf exactly once.

##### Step 2: Choose, explore, un-choose

We keep **one** list, `current`, for the path we are on. Going down a branch adds an item; coming back up removes it, so the list is ready for the next branch.

```python
def subsets(nums):
    out, current = [], []

    def go(i):
        if i == len(nums):                       # a leaf: one complete answer
            out.append(current[:])               # save a COPY
            return
        go(i + 1)                                # branch 1: skip nums[i]
        current.append(nums[i])                  # choose
        go(i + 1)                                # explore
        current.pop()                            # un-choose

    go(0)
    return out

assert sorted(subsets([1, 2, 3])) == sorted([[], [1], [2], [3], [1, 2], [1, 3], [2, 3], [1, 2, 3]])
```

**◆ Cover this. Why `current[:]` and not `current`?** There is only one `current` list, and it keeps changing. Saving it directly stores **the same list** eight times; after the search it is empty, so you get eight `[]`. A copy freezes it.

**◆ Cover this. Why must `pop()` come after the recursive call?** When `go(i + 1)` returns, we are back at the decision for `nums[i]`, and the parent call expects `current` to look exactly as it did before. Undoing the change restores it.

##### Step 3: Pruning (Warm-up B)

Queens row by row: in row 0 try each column; in row 1 try each column **that is not attacked**; and so on. If a row has **no** safe column, the current partial placement is hopeless: **return** and move the previous row's queen to its next column. You never complete a board that already has two queens attacking each other.

```text
row 0: Q . . .     row 1: no safe col after (0,0)? try (1,2) . . Q .
row 2: no safe column → back up; row 1 tries (1,3)
row 2: (2,1); row 3: no safe column → back up ... eventually:
. Q . .
. . . Q
Q . . .
. . Q .
```

**Pruning** is what makes backtracking practical. A full search over 8 queens' positions (one per row) is `8⁸ ≈ 16.7` million boards; with pruning, only a few thousand partial boards are explored.

> **The idea in plain words.** Build an answer one choice at a time. After each choice, explore everything that can follow, then undo it and try the next choice. Stop exploring a branch as soon as it cannot lead to a valid answer.

**One picture.** Trying on clothes: put an item on, look in the mirror, take it off, try the next. If the shirt already clashes with the trousers, you do not bother trying shoes with it.

#### 6.4 The tool: the general template

```python
# fragment
def backtrack(state):
    if is_complete(state):
        record(copy_of(state))
        return
    for choice in choices(state):
        if not is_valid(state, choice):          # PRUNE
            continue
        apply(state, choice)                     # choose
        backtrack(state)                         # explore
        undo(state, choice)                      # un-choose
```

| Part | Question |
|---|---|
| **State** | what does a partial answer look like? (a list, a board, a position in a string) |
| **Complete** | when is the state a full answer? |
| **Choices** | what can I do next from this state? |
| **Valid** | which choices can still lead to a valid answer? |
| **Undo** | how do I restore the state exactly? |

#### 6.5 Why it is correct

Every complete answer corresponds to exactly one root-to-leaf path in the decision tree (one sequence of choices). DFS visits every path that is not pruned. Pruning removes only branches that **cannot** contain a valid answer, so nothing valid is lost. Undoing restores the state, so each branch starts from the right place.

#### 6.6 What it costs

Backtracking is exponential in general; the cost is roughly **(number of nodes in the pruned tree) × (work per node)**:

| Template | Leaves | Typical cost |
|---|---|---|
| subsets | `2ⁿ` | `O(n · 2ⁿ)` (copying each) |
| combinations of size `k` | `C(n, k)` | `O(k · C(n, k))` |
| permutations | `n!` | `O(n · n!)` |
| placements (N-Queens) | far fewer than `nⁿ` because of pruning | hard to state; fast in practice for `n ≤ 12` |

When the **output itself** is exponential (all subsets), no algorithm can be faster than the output size. Use the constraint table in `00-trigger-sheet.md`: `n ≤ 20` → `2ⁿ` is fine; `n ≤ 10` → `n!` is fine.

---

### Part B: Use the tool

#### 6.7 When to use it: three questions

1. **Does the problem ask for *all* solutions** (all subsets, all paths, all arrangements), or for *any* solution in a space with no structure to exploit?
2. **Is `n` small** (about 20 for subsets, 10 for permutations)?
3. **Can a partial solution be checked early**, so that bad branches can be pruned?

**Words:** "all possible", "every combination", "generate", "list all", "permutations", "subsets", "partition into", "place", "fill the board", "word search", "N-Queens", "Sudoku", "letter combinations".

#### 6.8 When NOT to use it

| Situation | Why | Use instead |
|---|---|---|
| Count the ways, or the best value, not the list | backtracking repeats subproblems | dynamic programming (Book 6), or backtracking + memoization |
| Fewest steps between states | DFS does not find the shortest | BFS (Chapter 1) |
| `n` is large (`10⁵`) | exponential | a greedy, DP, or graph algorithm |
| Choices are independent and you need only one of each | no search needed | a loop |

**A common upgrade:** if a backtracking function's result depends **only** on a few arguments (not on the whole path), add `@cache`: that **is** top-down DP (Word Break, Decode Ways, Partition Equal Subset Sum in Book 6).

#### 6.9 Defining the choices and avoiding duplicates (the key skill)

There are four shapes. Learn to tell them apart by the question: **does order matter, and can an item be reused?**

| Shape | Order matters? | Reuse? | Choice at each step | Example |
|---|---|---|---|---|
| **Subsets** | no | no | take or skip item `i` (or: pick any later item) | Subsets |
| **Combinations** | no | no / **yes** | pick an item at index `>= start` (then `start = i + 1`, or `i` if reuse is allowed) | Combinations, Combination Sum |
| **Permutations** | **yes** | no | pick any **unused** item | Permutations |
| **Placements / partitions** | positions are fixed | | what goes in the next slot / where to cut next | N-Queens, Palindrome Partitioning, Sudoku |

**The start index prevents reordered duplicates.** In combinations, `[1, 2]` and `[2, 1]` are the same. If every choice must come **after** the previous one in the list (`for i in range(start, n)`), each combination is generated in exactly one order.

```python
def combine(n, k):
    out, current = [], []
    def go(start):
        if len(current) == k:
            out.append(current[:])
            return
        for x in range(start, n + 1):
            if len(current) + (n - x + 1) < k:
                break                            # prune: not enough numbers left to reach k
            current.append(x)
            go(x + 1)                            # the next choice must be larger
            current.pop()
    go(1)
    return out

assert combine(4, 2) == [[1, 2], [1, 3], [1, 4], [2, 3], [2, 4], [3, 4]]
assert combine(1, 1) == [[1]]
```

**Skipping equal values at the same level prevents duplicates from repeated items.** For `[1, 2, 2]`, choosing "the first 2" or "the second 2" at the same position gives the same result. **Sort first**, then at each level skip an item equal to the previous one **at the same level** (`i > start and nums[i] == nums[i − 1]`).

```python
def subsets_with_dup(nums):
    nums = sorted(nums)
    out, current = [], []
    def go(start):
        out.append(current[:])                   # every node of this tree is a subset
        for i in range(start, len(nums)):
            if i > start and nums[i] == nums[i - 1]:
                continue                         # same value at the same level: a duplicate branch
            current.append(nums[i])
            go(i + 1)
            current.pop()
    go(0)
    return out

assert sorted(subsets_with_dup([1, 2, 2])) == [[], [1], [1, 2], [1, 2, 2], [2], [2, 2]]
```

**◆ Cover this. Why `i > start` and not `i > 0`?** `i > 0` would also forbid taking the second `2` **after** the first `2` on a deeper level, losing `[2, 2]` and `[1, 2, 2]`. Duplicates are only a problem when two equal values are tried **as alternatives at the same position**.

**Permutations with a `used` array:**

```python
def permute(nums):
    out, current, used = [], [], [False] * len(nums)
    def go():
        if len(current) == len(nums):
            out.append(current[:])
            return
        for i, x in enumerate(nums):
            if used[i]:
                continue
            used[i] = True
            current.append(x)
            go()
            current.pop()
            used[i] = False
    go()
    return out

assert len(permute([1, 2, 3])) == 6 and [3, 1, 2] in permute([1, 2, 3])
```

**Pruning techniques.**

| Technique | Example |
|---|---|
| **Feasibility check** before choosing | queens: skip attacked columns |
| **Bound** (the rest cannot reach the goal) | combination sum: sorted candidates, stop when `x > remaining` |
| **Not enough items left** | `combine`: `len(current) + remaining < k` |
| **Constraint propagation** | Sudoku: track used digits per row, column, box |
| **Order the choices** | try the most constrained cell first (Sudoku) |

#### 6.10 The families

| Family | Template | Examples |
|---|---|---|
| **Subsets** | take/skip, or start index | Subsets, Subsets II, Letter Case Permutation |
| **Combinations** | start index; reuse or not | Combinations, Combination Sum I/II/III |
| **Permutations** | `used` array | Permutations, Permutations II, Next Permutation (not backtracking) |
| **Partitions** | try every cut point | Palindrome Partitioning, Restore IP Addresses, Word Break II |
| **Placements on a board** | row by row + validity sets | N-Queens, Sudoku Solver |
| **Paths in a grid/graph** | DFS marking the cell, then unmarking | Word Search, Path with Maximum Gold, all paths in a DAG |
| **Strings by rules** | build character by character | Generate Parentheses, Letter Combinations |

```text
Does order matter?            yes → permutations (used array)
                              no  → subsets / combinations (start index)
Can an item be reused?        yes → recurse with start = i
                              no  → recurse with start = i + 1
Repeated values?              sort; skip equal values at the same level
Filling fixed slots?          placements (row by row) or partitions (cut points)
```

#### 6.11 Reductions: backtracking + memo = DP

If the remaining work depends only on **where you are** (an index, a remaining sum), not on the path so far, the same subproblem is solved many times. Cache it.

```python
from functools import cache

def word_break(s, words):
    words = set(words)

    @cache
    def can(i):                                  # can s[i:] be split into dictionary words?
        if i == len(s):
            return True
        return any(s[i:j] in words and can(j) for j in range(i + 1, len(s) + 1))

    return can(0)

assert word_break("leetcode", ["leet", "code"]) is True
assert word_break("catsandog", ["cats", "dog", "sand", "and", "cat"]) is False
```

Without `@cache`, a string like `"aaaa...ab"` with words `a, aa, aaa, ...` makes this exponential. With it, `O(n²)` calls. Book 6 develops this fully.

---

### Part C: Practice

#### 6.12 Worked problems, with the thinking written out

##### Problem 1: Combination Sum (reuse allowed)

**Restate.** Distinct candidates; each may be used **any number of times**. Return all combinations that sum to `target`.

**Think.**
1. *Order does not matter* → start index. *Reuse allowed* → recurse with `start = i` (you may pick the same one again).
2. *Prune:* sort the candidates; if `x > remaining`, every later candidate is larger too: `break`.

```python
def combination_sum(candidates, target):
    candidates = sorted(candidates)
    out, current = [], []
    def go(start, remaining):
        if remaining == 0:
            out.append(current[:])
            return
        for i in range(start, len(candidates)):
            x = candidates[i]
            if x > remaining:
                break                            # sorted: nothing later fits either
            current.append(x)
            go(i, remaining - x)                 # i, not i + 1: reuse allowed
            current.pop()
    go(0, target)
    return out

assert combination_sum([2, 3, 6, 7], 7) == [[2, 2, 3], [7]]
assert combination_sum([2, 3, 5], 8) == [[2, 2, 2, 2], [2, 3, 3], [3, 5]]
assert combination_sum([2], 1) == []
```

##### Problem 2: Combination Sum II (each used once, duplicates in input)

```python
def combination_sum2(candidates, target):
    candidates = sorted(candidates)
    out, current = [], []
    def go(start, remaining):
        if remaining == 0:
            out.append(current[:])
            return
        for i in range(start, len(candidates)):
            if i > start and candidates[i] == candidates[i - 1]:
                continue                         # skip duplicates at the same level
            if candidates[i] > remaining:
                break
            current.append(candidates[i])
            go(i + 1, remaining - candidates[i])  # each used once
            current.pop()
    go(0, target)
    return out

assert combination_sum2([10, 1, 2, 7, 6, 1, 5], 8) == [[1, 1, 6], [1, 2, 5], [1, 7], [2, 6]]
assert combination_sum2([2, 5, 2, 1, 2], 5) == [[1, 2, 2], [5]]
```

Only two things changed from Combination Sum: `i + 1` and the duplicate skip. That is the point of learning the shapes.

##### Problem 3: Permutations II (duplicates)

**Think.** Sort. At each position, skip `nums[i]` if it equals `nums[i − 1]` **and** `nums[i − 1]` is not currently used (meaning it was already tried at this position).

```python
def permute_unique(nums):
    nums = sorted(nums)
    out, current, used = [], [], [False] * len(nums)
    def go():
        if len(current) == len(nums):
            out.append(current[:])
            return
        for i in range(len(nums)):
            if used[i]:
                continue
            if i > 0 and nums[i] == nums[i - 1] and not used[i - 1]:
                continue                         # an equal value was already tried in this slot
            used[i] = True
            current.append(nums[i])
            go()
            current.pop()
            used[i] = False
    go()
    return out

assert permute_unique([1, 1, 2]) == [[1, 1, 2], [1, 2, 1], [2, 1, 1]]
assert len(permute_unique([1, 2, 3])) == 6
```

##### Problem 4: Palindrome Partitioning (cut points)

**Restate.** Split `s` into pieces that are all palindromes, in every possible way.

**Think.** The state is "how much of `s` is already split" (an index `start`). The choice is **where the next piece ends**: any `end` such that `s[start:end]` is a palindrome. Complete when `start == len(s)`.

```python
def partition_palindromes(s):
    out, current = [], []
    def go(start):
        if start == len(s):
            out.append(current[:])
            return
        for end in range(start + 1, len(s) + 1):
            piece = s[start:end]
            if piece == piece[::-1]:             # prune: only palindromic pieces
                current.append(piece)
                go(end)
                current.pop()
    go(0)
    return out

assert partition_palindromes("aab") == [["a", "a", "b"], ["aa", "b"]]
assert partition_palindromes("a") == [["a"]]
```

(Precomputing "is `s[i:j]` a palindrome?" in a table makes each check `O(1)`: a DP from Book 6.)

##### Problem 5: Word Search (paths in a grid)

**Restate.** Can `word` be traced through adjacent cells, each used at most once?

**Think.** From each cell matching `word[0]`, DFS: at step `k`, the cell must equal `word[k]`. **Mark** the cell as used before exploring and **unmark** it after: this is "choose / un-choose" on the grid.

```python
def exist(board, word):
    rows, cols = len(board), len(board[0])
    def go(r, c, k):
        if k == len(word):
            return True
        if not (0 <= r < rows and 0 <= c < cols) or board[r][c] != word[k]:
            return False
        saved, board[r][c] = board[r][c], "#"    # choose: mark used
        found = any(go(r + dr, c + dc, k + 1) for dr, dc in ((1, 0), (-1, 0), (0, 1), (0, -1)))
        board[r][c] = saved                      # un-choose
        return found
    return any(go(r, c, 0) for r in range(rows) for c in range(cols))

grid = [list("ABCE"), list("SFCS"), list("ADEE")]
assert exist([row[:] for row in grid], "ABCCED") is True
assert exist([row[:] for row in grid], "SEE") is True
assert exist([row[:] for row in grid], "ABCB") is False          # cannot reuse B
```

**Pruning ideas for hard inputs:** if a letter of `word` appears more often than in the board, return False immediately; start from the end of the word if its last letter is rarer.

##### Problem 6: N-Queens (placements with validity sets)

**Think.**
1. One queen per row: place row by row (so rows never conflict).
2. A column is attacked if used. A diagonal is attacked if `r − c` is used (down-right diagonals); an anti-diagonal if `r + c` is used (Book 2, Chapter 8).
3. Keep three sets; add on choose, remove on un-choose.

```python
def solve_n_queens(n):
    out = []
    cols, diag, anti = set(), set(), set()
    placement = []                               # placement[r] = column of the queen in row r

    def go(r):
        if r == n:
            out.append(["." * c + "Q" + "." * (n - c - 1) for c in placement])
            return
        for c in range(n):
            if c in cols or (r - c) in diag or (r + c) in anti:
                continue                         # attacked: prune
            cols.add(c); diag.add(r - c); anti.add(r + c); placement.append(c)
            go(r + 1)
            cols.remove(c); diag.remove(r - c); anti.remove(r + c); placement.pop()

    go(0)
    return out

boards = solve_n_queens(4)
assert boards == [[".Q..", "...Q", "Q...", "..Q."], ["..Q.", "Q...", "...Q", ".Q.."]]
assert len(solve_n_queens(8)) == 92
assert len(solve_n_queens(1)) == 1
```

##### Problem 7: Sudoku Solver (constraint sets + most constrained first)

**Think.**
1. *State:* the board. *Choice:* a digit for an empty cell. *Valid:* not used in its row, column or box.
2. Keep `row[r]`, `col[c]`, `box[b]` sets so a validity check is `O(1)`.
3. *Pruning by ordering:* fill the empty cell with the **fewest** possible digits first. If some cell has **zero** options, fail immediately.

```python
def solve_sudoku(board):
    rows = [set() for _ in range(9)]
    cols = [set() for _ in range(9)]
    boxes = [set() for _ in range(9)]
    empty = []
    for r in range(9):
        for c in range(9):
            v = board[r][c]
            if v == ".":
                empty.append((r, c))
            else:
                rows[r].add(v); cols[c].add(v); boxes[(r // 3) * 3 + c // 3].add(v)

    def options(r, c):
        used = rows[r] | cols[c] | boxes[(r // 3) * 3 + c // 3]
        return [d for d in "123456789" if d not in used]

    def go():
        if not empty:
            return True
        i = min(range(len(empty)), key=lambda k: len(options(*empty[k])))   # most constrained cell
        r, c = empty[i]
        empty[i] = empty[-1]
        empty.pop()                              # remove it from the to-do list (swap with last)
        b = (r // 3) * 3 + c // 3
        for d in options(r, c):
            board[r][c] = d
            rows[r].add(d); cols[c].add(d); boxes[b].add(d)
            if go():
                return True
            rows[r].remove(d); cols[c].remove(d); boxes[b].remove(d)
        board[r][c] = "."
        empty.append((r, c))                     # put it back for the caller
        return False

    go()
    return board

puzzle = [list(row) for row in ["53..7....", "6..195...", ".98....6.", "8...6...3", "4..8.3..1",
                                "7...2...6", ".6....28.", "...419..5", "....8..79"]]
solved = solve_sudoku(puzzle)
assert "".join(solved[0]) == "534678912" and "".join(solved[8]) == "345286179"
assert all(sorted(row) == list("123456789") for row in solved)
```

#### 6.13 Variations: what changes in a new problem

| Variation | What changes |
|---|---|
| Subsets of size `k` | stop when `len(current) == k` (combinations) |
| Combination sum, at most `k` numbers from 1..9 (III) | extra stop condition `len(current) == k` |
| Count solutions instead of listing | return counts; often memoize (DP) |
| Find one solution | return `True` as soon as found (Sudoku) |
| Restore IP addresses | partitions with 4 pieces, each 0–255, no leading zeros |
| Letter case permutation | at each letter, two branches (lower, upper) |

```python
def restore_ip_addresses(s):
    out, parts = [], []
    def go(start):
        if len(parts) == 4:
            if start == len(s):
                out.append(".".join(parts))
            return
        for end in range(start + 1, min(start + 3, len(s)) + 1):
            piece = s[start:end]
            if (piece[0] == "0" and len(piece) > 1) or int(piece) > 255:
                continue
            if len(s) - end > 3 * (3 - len(parts)):
                continue                         # prune: too many digits left for the remaining parts
            parts.append(piece)
            go(end)
            parts.pop()
    go(0)
    return out

assert restore_ip_addresses("25525511135") == ["255.255.11.135", "255.255.111.35"]
assert restore_ip_addresses("0000") == ["0.0.0.0"]
assert restore_ip_addresses("101023") == ["1.0.10.23", "1.0.102.3", "10.1.0.23", "10.10.2.3", "101.0.2.3"]
```

#### 6.14 Mistakes, with inputs that expose them

| Mistake | Failing input | What goes wrong |
|---|---|---|
| Saving `current` instead of a copy | `subsets([1, 2])` | `[[], [], [], []]` |
| Forgetting to undo | any | the state leaks into sibling branches |
| No start index for combinations | `combine(3, 2)` | `[1, 2]` and `[2, 1]` both appear |
| `i + 1` when reuse is allowed | Combination Sum `[2], 4` | misses `[2, 2]` |
| Duplicate skip with `i > 0` | Subsets II `[2, 2]` | misses `[2, 2]` |
| No sort before skipping duplicates | `[2, 1, 2]` | duplicates are not adjacent, so they are not skipped |
| Not restoring a grid cell in Word Search | | later searches fail |
| Forgetting to remove a queen's diagonals | N-Queens | valid boards are rejected |
| Backtracking where a count is enough | Word Break count on long input | exponential time; add `@cache` |

#### 6.15 Logic-building drills

**D1. Draw** the decision tree for `combine(4, 2)` with the start index. How many leaves?
**D2. Choose the shape.** (a) "All ways to choose 3 of 10 people for a team"; (b) "All orders in which 5 runners can finish"; (c) "All ways to make 10 with coins 1, 2, 5 (order does not matter)"; (d) "All valid IP addresses from a string of digits".
**D3. Spot the bug.**

```python
def subsets_bad(nums):
    out, current = [], []
    def go(i):
        if i == len(nums):
            out.append(current[:])
            return
        current.append(nums[i])
        go(i + 1)
        go(i + 1)
        current.pop()
    go(0)
    return out
```

**D4. Rearrange** Combination Sum:

```text
A.             current.pop()
B.         for i in range(start, len(candidates)):
C.             go(i, remaining - candidates[i])
D.         if remaining == 0: out.append(current[:]); return
E.             if candidates[i] > remaining: break
F.             current.append(candidates[i])
G.     def go(start, remaining):
```

*Answers.* D1. Start 1: choose 1 → then 2, 3 or 4 (3 leaves); choose 2 → 3 or 4 (2); choose 3 → 4 (1); choose 4 → no room (pruned). 6 leaves. D2. (a) combinations (`C(10, 3) = 120`); (b) permutations (`5! = 120`); (c) combinations with reuse (Combination Sum); (d) partitions. D3. The "skip" branch runs while `nums[i]` is still in `current`, so both branches include it. Call `go(i + 1)` for "skip" **before** appending, as in Step 2. D4. G, D, B, E, F, C, A.

#### 6.16 Exercises with answers

**Easy.** (1) *Letter Case Permutation.* (2) *Binary Watch* (all times with `k` LEDs on; a counting loop is enough, but try it with backtracking).
**Medium.** (3) *Combination Sum III* (`k` distinct numbers from 1–9 summing to `n`). (4) *Matchsticks to Square* (four sides; prune by sorting descending and skipping equal side sums).
**Hard.** (5) *Word Break II* (all sentences; memoize by start index).

```python
# 1
def letter_case_permutation(s):
    out, chars = [], list(s)
    def go(i):
        if i == len(chars):
            out.append("".join(chars))
            return
        go(i + 1)
        if chars[i].isalpha():
            chars[i] = chars[i].swapcase()
            go(i + 1)
            chars[i] = chars[i].swapcase()       # undo
    go(0)
    return out
assert sorted(letter_case_permutation("a1b2")) == ["A1B2", "A1b2", "a1B2", "a1b2"]

# 3
def combination_sum3(k, n):
    out, current = [], []
    def go(start, remaining):
        if len(current) == k:
            if remaining == 0:
                out.append(current[:])
            return
        for x in range(start, 10):
            if x > remaining:
                break
            current.append(x)
            go(x + 1, remaining - x)
            current.pop()
    go(1, n)
    return out
assert combination_sum3(3, 7) == [[1, 2, 4]]
assert combination_sum3(3, 9) == [[1, 2, 6], [1, 3, 5], [2, 3, 4]]

# 4
def makesquare(matchsticks):
    total = sum(matchsticks)
    if len(matchsticks) < 4 or total % 4:
        return False
    side = total // 4
    sticks = sorted(matchsticks, reverse=True)   # big sticks first fail faster
    if sticks[0] > side:
        return False
    sides = [0] * 4
    def go(i):
        if i == len(sticks):
            return True                          # all placed; sums are all equal to side
        tried = set()
        for s in range(4):
            if sides[s] + sticks[i] <= side and sides[s] not in tried:
                tried.add(sides[s])              # two sides with the same sum are equivalent
                sides[s] += sticks[i]
                if go(i + 1):
                    return True
                sides[s] -= sticks[i]
        return False
    return go(0)
assert makesquare([1, 1, 2, 2, 2]) is True
assert makesquare([3, 3, 3, 3, 4]) is False

# 5
def word_break_ii(s, word_dict):
    words = set(word_dict)
    @cache
    def sentences(i):                            # all sentences for s[i:]
        if i == len(s):
            return [""]
        out = []
        for j in range(i + 1, len(s) + 1):
            if s[i:j] in words:
                for rest in sentences(j):
                    out.append(s[i:j] + (" " + rest if rest else ""))
        return out
    return sorted(sentences(0))
assert word_break_ii("catsanddog", ["cat", "cats", "and", "sand", "dog"]) == ["cat sand dog", "cats and dog"]
assert word_break_ii("catsandog", ["cats", "dog", "sand", "and", "cat"]) == []
```

#### 6.17 Interview questions

**Q: What is backtracking?** A depth-first search over partial solutions: make a choice, recurse, undo it, try the next; prune choices that cannot lead to a valid answer.

**Q: How do you avoid duplicate combinations?** A start index so choices are made in increasing order; with repeated values, sort and skip equal values at the same level.

**Q: How do you estimate the complexity?** Count the leaves of the (pruned) decision tree times the work per leaf: `2ⁿ` subsets, `n!` permutations, `C(n, k)` combinations.

**Q: When does backtracking become dynamic programming?** When the remaining work depends only on a small state (an index, a remaining sum), so the same subproblem repeats: memoize it.

**Q: How do you speed up N-Queens or Sudoku?** Keep sets of used columns/diagonals (or row/column/box digits) for `O(1)` checks, and pick the most constrained cell first.

#### 6.18 The ladder: from basic to advanced

| Rung | Problem | New idea | The question that unlocks it |
|---|---|---|---|
| 1 | Subsets | take/skip + copy on save | "What is the decision at each step?" |
| 2 | Letter Case Permutation | two branches per letter | "What are the branches?" |
| 3 | Combinations | start index + "not enough left" pruning | "Does order matter?" |
| 4 | Permutations | `used` array | "Which items are still free?" |
| 5 | Combination Sum | reuse with `start = i`; sorted break | "Can I reuse an item?" |
| 6 | Subsets II / Combination Sum II | skip duplicates at the same level | "Are two branches identical?" |
| 7 | Palindrome Partitioning | cut points | "Where does the next piece end?" |
| 8 | Word Search | mark / unmark grid cells | "How do I avoid reusing a cell?" |
| 9 | N-Queens | validity sets with `r − c`, `r + c` | "What is attacked?" |
| 10 | Sudoku Solver | most constrained first | "Which cell has the fewest options?" |

#### 6.19 Pattern card and problem list

| Part | Content |
|---|---|
| **Signal** | "all", "every", "generate", subsets/combinations/permutations, place, fill, partition; small `n` |
| **Idea** | DFS on a decision tree: choose, explore, un-choose; prune impossible branches |
| **Template** | the fragment in 6.4 |
| **Invariant** | after each recursive call returns, the state is exactly as before it |
| **Traps** | saving without copying; missing undo; wrong start index; duplicate skipping; no pruning |

| Problem | Difficulty | Hint 1 | Hint 2 |
|---|---|---|---|
| Subsets | medium | take/skip | copy |
| Permutations | medium | `used` | |
| Combination Sum | medium | `start = i` | sorted break |
| Subsets II | medium | sort | `i > start` skip |
| Palindrome Partitioning | medium | cut points | palindrome check |
| Word Search | medium | mark/unmark | |
| N-Queens | hard | three sets | row by row |
| Sudoku Solver | hard | constraint sets | most constrained first |

#### 6.20 Recall quiz (close the book)

1. Write the general backtracking template and name its five parts.
2. Why copy `current` when saving, and why undo after the recursive call?
3. How do the four shapes differ (subsets, combinations, permutations, placements)?
4. Why does `i > start` (not `i > 0`) skip duplicates correctly?
5. How does N-Queens check diagonals in `O(1)`?
6. When should you memoize a backtracking function?

#### 6.21 Recap

- **Backtracking** = DFS on a decision tree: **choose, explore, un-choose**, **prune** branches that cannot succeed, **copy** complete answers.
- **Four shapes:** subsets (take/skip), combinations (start index; `i` for reuse, `i + 1` otherwise), permutations (`used` array), placements/partitions (fill slots or choose cut points).
- **Duplicates:** sort, then skip equal values at the same level.
- **Costs** follow the output size: `2ⁿ`, `C(n, k)`, `n!`. If subproblems repeat, memoize: that is dynamic programming.

---

## Chapter 7: Mixed review, the Level 4 test, and the cheat sheet

### 7.1 The decision guide

| The problem asks for... | First idea | Chapter |
|---|---|---|
| reach / groups / fewest steps (unweighted) | DFS / components / BFS | 1 |
| regions, spreading, nearest source on a grid | flood fill / multi-source BFS | 2 |
| cheapest path with weights | Dijkstra (0-1 BFS, Bellman-Ford, Floyd) | 3 |
| order with prerequisites; directed cycle | topological sort | 4 |
| groups as edges arrive; undirected cycle; MST | union-find / Kruskal / Prim | 5 |
| all subsets / combinations / permutations / placements | backtracking | 6 |

```text
Things + connections?           → model a graph (nodes, edges, direction, weights)
   unweighted fewest steps      → BFS          weighted → Dijkstra (negatives → Bellman-Ford)
   must-come-before             → topological sort
   groups over time             → union-find
Need EVERY possibility?         → backtracking (memoize if subproblems repeat)
```

### 7.2 Mixed review: 20 unlabeled problems

Name the **pattern**, the **brute force** and the **upgrade**.

1. How many groups of friends given direct friendships?
2. Minimum minutes for fire to spread from several fires to every cell.
3. The cheapest flight route with at most 2 stops.
4. An order to compile modules given dependencies.
5. All ways to place 6 queens on a 6×6 board.
6. Can water at a cell reach the sea if it only flows downhill?
7. The fewest moves to solve a sliding puzzle of tiles.
8. The cheapest cost to connect all houses with pipes.
9. Is there a circular import among Python modules?
10. All palindromic partitions of a string.
11. Fewest dice rolls to reach the last square of a Snakes and Ladders board.
12. The edge that, removed, turns the graph back into a tree.
13. All combinations of 4 numbers from 1–9 that sum to 20.
14. Shortest time for a message to reach all servers, edges have delays.
15. Can the graph's nodes be split into two teams with every edge across teams?
16. Number of islands after each new land cell.
17. The longest chain of tasks where each depends on the previous one.
18. Find a word in a letter grid.
19. Distance from every cell to the nearest exit.
20. Minimum effort path in a height map.

#### Answers

| # | Pattern | Brute force → upgrade |
|---|---|---|
| 1 | components (DFS or DSU) | |
| 2 | multi-source BFS | BFS from each fire → one BFS |
| 3 | Bellman-Ford `k + 1` rounds | all paths → `O(k E)` |
| 4 | topological sort | try orders → `O(V + E)` |
| 5 | backtracking with validity sets | all `6⁶` boards → pruned |
| 6 | reverse flood from the sea | DFS from every cell → one search |
| 7 | BFS over board states | |
| 8 | MST (Kruskal / Prim) | all spanning trees → `O(E log E)` |
| 9 | directed cycle detection (Kahn / three colors) | |
| 10 | backtracking over cut points | |
| 11 | BFS on squares (with snakes/ladders as jumps) | |
| 12 | DSU: the first edge whose ends are already joined | |
| 13 | combinations with a start index and pruning | |
| 14 | Dijkstra, max of distances | |
| 15 | bipartite two-coloring | |
| 16 | DSU, dynamic | flood after each addition → `O(α)` per cell |
| 17 | DP over a topological order (longest path in a DAG) | |
| 18 | backtracking on the grid (mark/unmark) | |
| 19 | multi-source BFS from all exits | |
| 20 | Dijkstra with `max` (or binary search + BFS) | |

### 7.3 Flashcards

| Front | Back |
|---|---|
| Default graph representation | adjacency list |
| When to mark visited | when adding to the stack/queue |
| Why BFS gives fewest edges | it processes nodes in order of distance |
| Count components | loop over **all** nodes; explore each unvisited |
| Tree test | `n − 1` edges and connected |
| Bipartite test | two-color with BFS; a same-color edge means no |
| Multi-source BFS | all sources in the queue at distance 0 |
| Grid trick: reverse the search | from the targets / border / sources |
| Dijkstra's key claim | the cheapest unsettled node is final (non-negative edges) |
| Lazy deletion | skip popped entries with `d > dist[u]` |
| 0-1 BFS | deque: cost 0 to the front, cost 1 to the back |
| `k` stops | Bellman-Ford `k + 1` rounds with a copy each round |
| Bottleneck path | Dijkstra with `max` |
| Kahn's algorithm | in-degrees, queue zeros, decrement neighbors |
| Directed cycle | Kahn leftovers, or a gray node in DFS |
| `[course, prereq]` edge | `prereq → course` |
| Union-find tricks | path compression + union by size |
| Undirected cycle with DSU | union returns False |
| Kruskal | sort edges; add if it joins different groups |
| Backtracking template | choose, explore, un-choose; prune; copy |
| Combinations vs permutations | start index vs `used` array |
| Reuse allowed | recurse with `start = i` |
| Skip duplicates | sort; `i > start and a[i] == a[i − 1]` |
| N-Queens diagonals | `r − c` and `r + c` |

### 7.4 The Level 4 test

**Time:** about 2.5 hours. No notes, no hints.

**Part A: Templates from memory.** (1) BFS with distances on an adjacency list. (2) Number of islands. (3) Dijkstra with lazy deletion. (4) Kahn's algorithm with cycle detection. (5) DSU with path compression and union by size. (6) Subsets and permutations with backtracking.

**Part B: Trace.**

*B1.* Run Kahn on nodes `0..4` with edges `0→2, 1→2, 2→3, 1→4, 4→3`. What order does it produce (queue order, smallest first at the start)?

*B2.* `DSU(4)`: `union(0, 1)`, `union(2, 3)`, `union(1, 3)`, `union(0, 2)`. What does each call return, and how many groups remain?

**Part C: Six unseen problems** (4 of 6 alone; 25 minutes easy, 45 medium).

| # | Problem | Level |
|---|---|---|
| C1 | **Find Center of Star Graph.** A star graph's center is connected to every other node. Find it from the edge list. | easy |
| C2 | **Snakes and Ladders.** Fewest dice rolls (1–6) on a numbered board with snakes and ladders. | medium |
| C3 | **Count Servers that Communicate.** Two servers communicate if they share a row or column. Count servers that communicate with at least one other. | medium |
| C4 | **All Paths From Source to Target** in a DAG (node 0 to node `n − 1`). | medium |
| C5 | **Course Schedule IV.** Is course `u` a prerequisite (directly or not) of course `v`, for each query? | medium |
| C6 | **Minimum Number of Days to Eat N Oranges.** Eat 1, or `n/2` if divisible by 2, or `2n/3` if divisible by 3. Fewest days. | hard |

**Staged hints:**

| # | Hint 1 | Hint 2 | Hint 3 |
|---|---|---|---|
| C1 | The center appears in every edge | Compare the first two edges | The shared node |
| C2 | Squares are nodes | Up to 6 edges each | Convert a square number to a row and column (rows alternate direction) |
| C3 | Count servers per row and per column | A server communicates if its row or column count is > 1 | |
| C4 | Backtracking | DAG: no visited set needed | Copy the path at the target |
| C5 | Reachability for each pair | Floyd-Warshall on booleans, or DFS from each course | `n ≤ 100` |
| C6 | Eating 1 at a time is only useful to reach divisibility | `days(n) = 1 + min(n % 2 + days(n // 2), n % 3 + days(n // 3))` | Memoize |

**Solutions.**

```python
from collections import deque
from functools import cache

def find_center(edges):
    a, b = edges[0]
    return a if a in edges[1] else b

assert find_center([[1, 2], [2, 3], [4, 2]]) == 2

def snakes_and_ladders(board):
    n = len(board)
    def cell(square):                            # square 1..n*n -> (row, col)
        q, r = divmod(square - 1, n)
        row = n - 1 - q
        col = r if q % 2 == 0 else n - 1 - r     # boustrophedon: rows alternate direction
        return row, col
    seen, queue = {1}, deque([(1, 0)])
    while queue:
        s, rolls = queue.popleft()
        if s == n * n:
            return rolls
        for nxt in range(s + 1, min(s + 6, n * n) + 1):
            r, c = cell(nxt)
            if board[r][c] != -1:
                nxt = board[r][c]                # snake or ladder
            if nxt not in seen:
                seen.add(nxt)
                queue.append((nxt, rolls + 1))
    return -1

board = [[-1, -1, -1, -1, -1, -1], [-1, -1, -1, -1, -1, -1], [-1, -1, -1, -1, -1, -1],
         [-1, 35, -1, -1, 13, -1], [-1, -1, -1, -1, -1, -1], [-1, 15, -1, -1, -1, -1]]
assert snakes_and_ladders(board) == 4

def count_servers(grid):
    rows = [sum(r) for r in grid]
    cols = [sum(c) for c in zip(*grid)]
    return sum(1 for r, row in enumerate(grid) for c, v in enumerate(row)
               if v and (rows[r] > 1 or cols[c] > 1))

assert count_servers([[1, 0], [0, 1]]) == 0
assert count_servers([[1, 1, 0, 0], [0, 0, 1, 0], [0, 0, 1, 0], [0, 0, 0, 1]]) == 4

def all_paths_source_target(graph):
    out, path = [], [0]
    def go(u):
        if u == len(graph) - 1:
            out.append(path[:])
            return
        for v in graph[u]:
            path.append(v)
            go(v)
            path.pop()
    go(0)
    return out

assert all_paths_source_target([[1, 2], [3], [3], []]) == [[0, 1, 3], [0, 2, 3]]

def check_if_prerequisite(n, prerequisites, queries):
    reach = [[False] * n for _ in range(n)]
    for a, b in prerequisites:
        reach[a][b] = True
    for m in range(n):                           # Floyd-Warshall on booleans
        for i in range(n):
            if reach[i][m]:
                for j in range(n):
                    if reach[m][j]:
                        reach[i][j] = True
    return [reach[u][v] for u, v in queries]

assert check_if_prerequisite(2, [[1, 0]], [[0, 1], [1, 0]]) == [False, True]
assert check_if_prerequisite(3, [[1, 2], [1, 0], [2, 0]], [[1, 0], [1, 2]]) == [True, True]

def min_days(n):
    @cache
    def days(x):
        if x <= 1:
            return x
        return 1 + min(x % 2 + days(x // 2), x % 3 + days(x // 3))
    return days(n)

assert min_days(10) == 4
assert min_days(6) == 3
assert min_days(1) == 1
```

*Part B answers.* B1. In-degrees: 2:2, 3:2, 4:1. Queue `[0, 1]`. Pop 0 → 2:1. Pop 1 → 2:0 (push), 4:0 (push). Pop 2 → 3:1. Pop 4 → 3:0 (push). Pop 3. Order `[0, 1, 2, 4, 3]`. B2. `True, True, True, False`; 1 group.

**Scoring.** Part A from memory, Part B right, Part C at least 4 of 6: **pass, go to Book 6**. Otherwise redo the weak chapters and retest with fresh problems.

### 7.5 The cheat sheet

**Graphs:** model nodes/edges; adjacency list; visited when pushing; DFS (reach, components, paths) and BFS (fewest steps); `O(V + E)`.
**Grids:** cells are nodes; direction list + bounds; flood fill; multi-source BFS; search from the border/targets; add state to the cell when needed.
**Shortest paths:** BFS (equal) → 0-1 BFS → Dijkstra (non-negative, heap, lazy deletion) → Bellman-Ford (negative or `k` edges) → Floyd-Warshall (all pairs, small). Change the combine (`max`, `×`) for bottlenecks and probabilities.
**Topological sort:** Kahn (in-degrees, queue of zeros; leftovers = cycle; levels = rounds); DFS three colors; derive edges carefully; DP along the order.
**Union-find:** roots as leaders; path compression + union by size; dynamic groups; undirected cycles; Kruskal (sort edges + DSU); Prim for dense graphs.
**Backtracking:** choose, explore, un-choose; copy on save; prune; start index (combinations) vs used array (permutations); `i` for reuse; sort + same-level skip for duplicates; memoize when the rest depends on a small state.

---

## Chapter 8: Recognition training

### 8.1 The ledger: brute force to optimized

| Problem | Brute force (cost) | What it wastes | Upgrade | Final cost |
|---|---|---|---|---|
| Connected after each new edge | DFS after every edge, `O(E(V + E))` | re-exploring | union-find | `O(E α)` |
| Fewest steps in a maze | DFS all paths | exponential | BFS | `O(V + E)` |
| Rotting Oranges (several sources) | BFS per source | repeated spreading | multi-source BFS | `O(RC)` |
| Pacific Atlantic | DFS from every cell | repeated flows | reverse climb from both oceans | `O(RC)` |
| Word Ladder | compare all word pairs, `O(N² L)` | pairwise comparisons | 26 × L neighbors via a set | `O(N L²)`-ish |
| Weighted shortest path | try all paths | exponential | Dijkstra | `O((V + E) log V)` |
| Cheapest with `k` stops | all paths up to `k` edges | exponential | Bellman-Ford rounds | `O(k E)` |
| All-pairs reachability | DFS from each node | | Floyd-Warshall (small `V`) | `O(V³)` |
| Course order | try every permutation, `O(V!)` | | Kahn | `O(V + E)` |
| Redundant connection | remove each edge and test | `O(E(V + E))` | DSU first failing union | `O(E α)` |
| MST | all spanning trees | exponential | Kruskal / Prim | `O(E log E)` |
| Subsets | (output-sized) | | backtracking | `O(n 2ⁿ)` |
| Combination Sum | all multisets | many invalid | sorted pruning | pruned |
| N-Queens | all `nⁿ` boards | invalid partial boards | validity sets + pruning | far fewer nodes |
| Word Break (yes/no) | backtracking `O(2ⁿ)` | repeated suffixes | memoize by index | `O(n²)` |

### 8.2 Look-alikes: same words, different tool

| Problem A | Problem B | The deciding fact |
|---|---|---|
| Fewest steps (unweighted) → BFS | Cheapest path (weighted) → Dijkstra | Do edges have different costs? |
| Dijkstra | Bellman-Ford | Negative edges or a limit on edges? |
| Components, static → DFS | Components, edges arriving → DSU | Does the graph change over time? |
| Undirected cycle → DSU / DFS with parent | Directed cycle → Kahn / three colors | Is the graph directed? |
| Topological order (any) → Kahn queue | Lexicographically smallest order → Kahn heap | Is a specific order required? |
| Flood from each cell | Flood from the border / targets | Which side is the smaller set of starts? |
| Combinations (order irrelevant) → start index | Permutations (order matters) → used array | Does `[1, 2]` differ from `[2, 1]`? |
| Combination Sum (reuse) → `start = i` | Combination Sum II (no reuse) → `start = i + 1` + skip | Can an item be reused? |
| Word Search (one word) → backtracking | Word Search II (many words) → trie + backtracking | How many words? |
| Word Break (yes/no, count) → DP | Word Break II (list all) → backtracking + memo | List or count? |
| MST (connect all cheaply) | Shortest path tree (cheapest from one source) | Total weight vs distance from a source. |

### 8.3 Signal drill: 20 statements

1. The number of ways to reach a node with the shortest total distance.
2. Detect whether a directed graph of function calls contains recursion.
3. The minimum number of edges to reverse so every node can reach node 0 (tree edges are directed).
4. The time when all nodes receive a broadcast, with link delays.
5. Groups of similar strings (similar = equal after swapping two letters).
6. All valid combinations of `k` letters from a phone keypad.
7. The largest island if you can flip one water cell.
8. Gas stations: the cheapest route where fuel range limits each hop.
9. Reconstruct an itinerary from tickets using every ticket once (lexical order).
10. The minimum number of jumps through a graph of "same value" jumps (Jump Game IV).
11. Detonate the maximum number of bombs (each bomb triggers those in its radius).
12. Network delay with negative delays (no negative cycles).
13. The k-th ancestor of a node (many queries).
14. Count the ways to color a map with 3 colors so neighbors differ.
15. The order of characters given sorted words.
16. The cheapest set of wires to connect all computers, some wires pre-installed.
17. Can all rooms be visited from room 0?
18. The longest path in a weighted DAG.
19. Expression add operators: insert `+ − *` to reach a target.
20. Minimum swaps to make two strings equal by swapping characters (BFS on strings).

#### Answers

| # | Pattern |
|---|---|
| 1 | Dijkstra counting ways on equal relaxations |
| 2 | directed cycle detection |
| 3 | DFS from 0 over undirected edges; count edges that point away from 0 |
| 4 | Dijkstra; max distance |
| 5 | DSU over string pairs (or DFS) |
| 6 | backtracking (letter combinations) |
| 7 | label islands with sizes; try each water cell |
| 8 | Dijkstra over `(station, fuel)` or a heap of passed stations (greedy) |
| 9 | Hierholzer's algorithm (Eulerian path) with a min-heap per airport |
| 10 | BFS with a value → indices map (clear it after use) |
| 11 | directed graph (bomb `i` reaches bomb `j` if `j` is in `i`'s radius) + DFS from each |
| 12 | Bellman-Ford (or topological order if a DAG) |
| 13 | binary lifting (Book 7) |
| 14 | backtracking with pruning (graph coloring) |
| 15 | topological sort (Alien Dictionary) |
| 16 | Kruskal with pre-installed wires unioned first |
| 17 | DFS reachability |
| 18 | DP in topological order |
| 19 | backtracking with the running value and the last multiplied term |
| 20 | BFS over string states with pruned swaps |

### 8.4 Recap

- Ask in order: **Is it a graph (what are nodes and edges)? Directed? Weighted? Changing over time? Do I need all possibilities?**
- Fill a ledger row for every problem; contrast look-alikes by the deciding fact; redo cold on the review calendar.

---

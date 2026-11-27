# Book 4: Trees, Heaps, Tries

*Book 4 of 7 in the DSA series. Level 3. Read Books 1 to 3 first. You need recursion (Book 3, Chapter 5) above all: trees are recursion on a structure. You also need stacks and queues (Book 3, Chapters 1 and 3) and the linked-list pointer habits (Book 3, Chapter 4).*

---

## How to use this book

Trees appear in a large share of interview problems, and heaps and tries are the tools behind "top `k`", "median of a stream", "merge `k` sorted lists" and "autocomplete". This book teaches them the same way as Books 2 and 3.

**By the end you will be able to:**

- Walk any tree in four orders (preorder, inorder, postorder, level order), recursively and iteratively, and choose the right one.
- Design tree recursions using the two patterns that solve nearly everything: **return a value up** and **carry a value down**, plus the "global best" for paths.
- Build trees from traversals, find paths and lowest common ancestors, and serialize trees.
- Use the **binary search tree** property to search, validate, find the `k`-th smallest, and find successors.
- Use a **heap** for top `k`, `k`-way merge, two-heaps medians, and scheduling.
- Build and use a **trie** for prefix searches, word search, and autocomplete.

**How every chapter is built.**

| Part | What it does | What you do |
|---|---|---|
| **A. Understand the tool** | Builds the idea from nothing, gives the recipe, proves it is correct, states its cost | Do the warm-ups **before** reading. At each **◆ Cover** marker, cover the next paragraph and predict it |
| **B. Use the tool** | When to use it, when **not** to, the key design skill, the families, reductions | Answer the chapter's three questions in writing for each new problem |
| **C. Practice** | Worked problems with the thinking written out, variations, mistakes with failing inputs, drills, exercises, interview questions, a ladder, a recall quiz | Solve cold; hints after 25 to 30 minutes; redo on the review calendar |

**About the code.** Python 3.12+. Blocks that end in `assert` lines state what must be true. Blocks marked `# fragment` are not meant to run alone. Later blocks in a chapter may use definitions from earlier blocks in the same chapter; each chapter defines its own `TreeNode` and helpers at the start. The code is checked by hand-tracing, not by running: if an assert fails, trust the failure and find the cause with a trace.

**Placement test (10 minutes, no notes).** 4 of 5 → skim the chapter bodies and do the pattern cards, the mixed review and the Level 3 test.

1. Write the maximum depth of a binary tree.
2. In which traversal order does a binary search tree give its values sorted?
3. Return the values of a tree level by level. Which structure do you use?
4. Find the `k` largest numbers in a list of `10⁶` with `k = 10`. What structure, and what cost?
5. What does a trie make fast that a hash set does not?

*Answers.* (1) `0 if not root else 1 + max(depth(root.left), depth(root.right))`. (2) Inorder (left, node, right). (3) A queue (BFS), processing one level's worth of nodes at a time. (4) A min-heap of size `k`: `O(n log k)`. (5) Prefix questions: "is there any word starting with `pre`?", autocomplete, longest common prefix.

---

## Contents

1. Trees and traversals
2. Tree recursion: return up, carry down, and the global best
3. Building, paths, and lowest common ancestors
4. Binary search trees
5. Heaps and priority queues
6. Tries
7. Mixed review, the Level 3 test, and the cheat sheet
8. Recognition training

---

## Chapter 1: Trees and traversals

**How to read this chapter.** **Part A** builds the tree from nodes with two arrows, defines the vocabulary, and discovers the four ways to visit every node by asking *"when do I handle the node: before, between, or after its children, or layer by layer?"* **Part B** teaches you to choose the order for a problem and to write each one both recursively and iteratively. **Part C** is practice.

---

### Part A: Understand the tool

#### 1.1 What problem does this solve?

Many things are **hierarchies**: folders inside folders, an organization chart, an HTML page, a family tree, the possible moves in a game, an arithmetic expression. A list cannot show "this belongs under that". A **tree** can.

A **binary tree** is the most common kind in interviews: every node has a value and **at most two** children, `left` and `right`.

In one sentence: *a tree is nodes with arrows to their children; to solve a tree problem you visit the nodes in a chosen order and combine what you learn.*

#### 1.2 Try it first

Fifteen minutes, with a pencil.

```text
        1
       / \
      2   3
     / \   \
    4   5   6
```

> **Warm-up A.** Write the values in three orders: (a) each node **before** its children, left child first; (b) each node **between** its left and right subtrees; (c) each node **after** both children.
>
> **Warm-up B.** Write the values level by level: `[[1], [2, 3], [4, 5, 6]]`. What did you have to remember while reading level 2 to be able to read level 3?

#### 1.3 Building the idea from nothing

##### Step 1: Nodes with two arrows

```python
from collections import deque

class TreeNode:
    def __init__(self, val=0, left=None, right=None):
        self.val, self.left, self.right = val, left, right

def build_tree(values):
    """Build from level order with None for missing children (the format interview sites use)."""
    if not values or values[0] is None:
        return None
    root = TreeNode(values[0])
    queue, i = deque([root]), 1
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

root = build_tree([1, 2, 3, 4, 5, None, 6])
assert root.val == 1 and root.left.val == 2 and root.right.right.val == 6
assert root.right.left is None
```

**Vocabulary** (learn these words; problems use them without explaining):

| Word | Meaning | In the picture |
|---|---|---|
| root | the top node | 1 |
| child / parent | a node directly below / above | 2 and 3 are children of 1 |
| leaf | a node with no children | 4, 5, 6 |
| subtree | a node and everything below it | the subtree at 2 is {2, 4, 5} |
| depth of a node | edges from the root to it | depth(1) = 0, depth(4) = 2 |
| height / max depth of a tree | nodes on the longest root-to-leaf path | 3 (some problems count edges: 2; read the statement) |
| level | all nodes at the same depth | level 1 = {2, 3} |
| ancestor / descendant | above / below on the same path | 1 and 2 are ancestors of 4 |

**The key fact:** every subtree is itself a tree. So any tree question can ask the **same question of each child's subtree**: this is why trees and recursion fit together.

##### Step 2: When do you handle the node? (Warm-up A)

To visit everything, at each node you must do three things: handle the node, visit the left subtree, visit the right subtree. The only choice is **the order**.

| Order | At each node | Result for the picture |
|---|---|---|
| **preorder** | node, left, right | 1 2 4 5 3 6 |
| **inorder** | left, node, right | 4 2 5 1 3 6 |
| **postorder** | left, right, node | 4 5 2 6 3 1 |

```text
preorder walk (node first):
1 → go left → 2 → go left → 4 (leaf) → back → 5 (leaf) → back to 1 → go right → 3 → 6
```

These three are **depth-first** (DFS): they go as deep as possible before backing up. The recursion writes itself, because each subtree is a tree:

```python
def preorder(node, out):
    if node is None:
        return
    out.append(node.val)                     # node
    preorder(node.left, out)                 # left
    preorder(node.right, out)                # right

def inorder(node, out):
    if node is None:
        return
    inorder(node.left, out)
    out.append(node.val)
    inorder(node.right, out)

def postorder(node, out):
    if node is None:
        return
    postorder(node.left, out)
    postorder(node.right, out)
    out.append(node.val)

for fn, want in ((preorder, [1, 2, 4, 5, 3, 6]), (inorder, [4, 2, 5, 1, 3, 6]), (postorder, [4, 5, 2, 6, 3, 1])):
    out = []
    fn(root, out)
    assert out == want
```

**◆ Cover this. Why does each order exist? What is each one good for?**

- **Preorder:** you handle a node **before** its children, so you can pass information **down** (a path so far, a depth, a bound). Also good for copying or serializing a tree top-down.
- **Inorder:** in a **binary search tree** (Chapter 4), it gives the values **sorted**.
- **Postorder:** you handle a node **after** its children, so you already know their answers. Heights, sizes, sums, "is it balanced?", deleting a tree: anything that combines results **up**.

##### Step 3: Layer by layer (Warm-up B)

To read level 3, you must remember the **nodes of level 2** in order. Then, for each, add its children in order. That is "first in, first out": a **queue** (Book 3, Chapter 3). This is **breadth-first search** (BFS).

The trick to separate levels: at the start of each level, the queue holds **exactly** that level. Record its length, then pop that many nodes.

```python
def level_order(root):
    if root is None:
        return []
    out, queue = [], deque([root])
    while queue:
        level = []
        for _ in range(len(queue)):          # exactly the nodes of this level
            node = queue.popleft()
            level.append(node.val)
            if node.left:
                queue.append(node.left)
            if node.right:
                queue.append(node.right)
        out.append(level)
    return out

assert level_order(root) == [[1], [2, 3], [4, 5, 6]]
assert level_order(None) == []
```

| level | queue at the start | popped | children added | queue after |
|---|---|---|---|---|
| 0 | [1] | 1 | 2, 3 | [2, 3] |
| 1 | [2, 3] | 2, 3 | 4, 5, 6 | [4, 5, 6] |
| 2 | [4, 5, 6] | 4, 5, 6 | none | [] |

> **The idea in plain words.** Visiting a tree is deciding **when** to handle each node: before its children (to pass things down), between them (sorted order in a BST), after them (to combine their answers), or level by level (nearest first, with a queue).

**One picture.** DFS is walking a maze with one hand on the wall: go deep, then back up. BFS is ripples in a pond: one ring at a time.

#### 1.4 The tool: recursive and iterative versions

Recursion is the natural form. The **iterative** forms use an explicit stack (Book 3, Chapter 1), and you need them when the tree may be very deep (Python stops at about 1,000 levels) or when an interviewer asks.

**Preorder with a stack:** pop a node, record it, push the **right** child first so the **left** is processed first.

```python
def preorder_iter(root):
    out, stack = [], [root] if root else []
    while stack:
        node = stack.pop()
        out.append(node.val)
        if node.right:
            stack.append(node.right)         # pushed first, popped later
        if node.left:
            stack.append(node.left)
    return out

assert preorder_iter(root) == [1, 2, 4, 5, 3, 6]
```

**Inorder with a stack:** go left as far as possible, pushing nodes; pop one, record it, then go to its right child.

```python
def inorder_iter(root):
    out, stack, cur = [], [], root
    while cur or stack:
        while cur:
            stack.append(cur)                # remember the path down the left side
            cur = cur.left
        cur = stack.pop()                    # the leftmost unvisited node
        out.append(cur.val)
        cur = cur.right                      # now its right subtree
    return out

assert inorder_iter(root) == [4, 2, 5, 1, 3, 6]
```

**Postorder with a stack:** do a "node, right, left" preorder and reverse the result (reversing "node, right, left" gives "left, right, node").

```python
def postorder_iter(root):
    out, stack = [], [root] if root else []
    while stack:
        node = stack.pop()
        out.append(node.val)
        if node.left:
            stack.append(node.left)
        if node.right:
            stack.append(node.right)
    return out[::-1]

assert postorder_iter(root) == [4, 5, 2, 6, 3, 1]
```

#### 1.5 Why it is correct

Each traversal visits every node exactly once: the recursion is called once for each child arrow, and each node has exactly one parent (or none, for the root). The order follows directly from where the "handle the node" line sits. By induction: the function visits the whole subtree of `node` in the stated order if it does so for both children's subtrees.

#### 1.6 What it costs

- **Time:** `O(n)`: each node is handled once.
- **Space:** DFS uses `O(h)`, where `h` is the height (the depth of the recursion or the stack). In a balanced tree `h ≈ log₂ n`; in a "stick" (every node has one child) `h = n`. BFS uses `O(w)`, the maximum width of a level (up to about `n / 2` for the bottom level of a full tree).

---

### Part B: Use the tool

#### 1.7 Choosing the order: three questions

1. **Do I need the children's answers to answer for the node?** (height, size, sum, balanced, diameter) → **postorder**.
2. **Do I need information from above** (the path so far, a depth, allowed bounds) **to handle the node?** → **preorder** (pass it down as arguments).
3. **Is the question about levels, distances from the root, or "the nearest"?** (each level's values, the right side view, the minimum depth, connect nodes on a level) → **BFS**.

And: **is it a binary search tree and do I need sorted order?** → **inorder**.

**Words that point to each:** "height", "depth", "balanced", "diameter", "sum of subtree" → postorder. "Path", "root to leaf", "prefix so far", "within bounds" → preorder. "Level", "row", "right side view", "zigzag", "minimum depth", "nearest" → BFS. "Sorted", "k-th smallest", "valid BST" → inorder.

#### 1.8 When NOT to use a plain traversal

| Situation | Why | Use instead |
|---|---|---|
| A path can start and end anywhere | one traversal gives one answer per node | the global-best pattern (Chapter 2) |
| You need the parent of a node | trees usually have no parent arrow | store parents in a dict during a traversal (Chapter 3) |
| Very deep trees in Python | `RecursionError` | iterative traversal |
| Searching a BST for a value | visiting everything is `O(n)` | follow one path, `O(h)` (Chapter 4) |

#### 1.9 Choosing DFS or BFS (the key skill)

| Question | DFS (recursion / stack) | BFS (queue) |
|---|---|---|
| Visits | deep first | level by level |
| Natural for | combining children; paths from the root | levels; the **first** node with a property near the root |
| Minimum depth | must explore all paths | stops at the **first leaf** found |
| Memory | `O(height)` | `O(width)` |
| Code | short recursion | a loop with a queue |

**Worked derivation: Minimum Depth.** *The number of nodes on the shortest root-to-leaf path.*

- *DFS:* `1 + min(left, right)`, **but** a node with only one child is not a leaf: you must take the depth of the existing child, not `min(0, ...)`.
- *BFS:* the first **leaf** you dequeue is at the minimum depth. You can stop immediately, which is faster for deep, lopsided trees.

```python
def min_depth_dfs(node):
    if node is None:
        return 0
    if node.left is None:
        return 1 + min_depth_dfs(node.right)     # only one child: it is not a leaf
    if node.right is None:
        return 1 + min_depth_dfs(node.left)
    return 1 + min(min_depth_dfs(node.left), min_depth_dfs(node.right))

def min_depth_bfs(root):
    if root is None:
        return 0
    queue, depth = deque([root]), 1
    while queue:
        for _ in range(len(queue)):
            node = queue.popleft()
            if not node.left and not node.right:
                return depth                     # the first leaf is the nearest
            if node.left:
                queue.append(node.left)
            if node.right:
                queue.append(node.right)
        depth += 1

t = build_tree([2, None, 3, None, 4, None, 5])       # a "stick" going right
assert min_depth_dfs(t) == 4 and min_depth_bfs(t) == 4
assert min_depth_bfs(root) == 3 and min_depth_dfs(root) == 3
```

#### 1.10 The families

| Family | Order | Example |
|---|---|---|
| **Combine children** | postorder | max depth, size, sum, balanced, diameter |
| **Carry down** | preorder with arguments | path sums, depth of each node, good nodes, valid BST bounds |
| **Level work** | BFS with level size | level order, zigzag, right side view, averages per level |
| **Sorted walk** | inorder | BST validation, `k`-th smallest |
| **Serialize** | preorder with `None` markers | encode / decode a tree |

#### 1.11 Reductions: BFS level tricks

- **Right side view** = the last node of each level.
- **Zigzag** = reverse every other level.
- **Level averages** = sum / count per level.
- **Largest value per level** = max per level.
- **Connect next pointers** = link each node to the next one in its level.

---

### Part C: Practice

#### 1.12 Worked problems, with the thinking written out

##### Problem 1: Maximum Depth (postorder)

**Think.** The depth of a tree is `1` (the root) plus the depth of its **deeper** subtree. An empty tree has depth `0`. Leap of faith: trust the two recursive calls.

```python
def max_depth(node):
    if node is None:
        return 0
    return 1 + max(max_depth(node.left), max_depth(node.right))

assert max_depth(root) == 3
assert max_depth(None) == 0
assert max_depth(TreeNode(1)) == 1
```

##### Problem 2: Same Tree and Symmetric Tree

**Think.** Two trees are the same if both are empty, or both roots have the same value **and** the left subtrees are the same **and** the right subtrees are the same. A tree is symmetric if its left subtree is the **mirror** of its right: compare outer with outer (`a.left` with `b.right`) and inner with inner.

```python
def is_same(a, b):
    if a is None or b is None:
        return a is b                            # both empty → True; one empty → False
    return a.val == b.val and is_same(a.left, b.left) and is_same(a.right, b.right)

def is_symmetric(root):
    def mirror(a, b):
        if a is None or b is None:
            return a is b
        return a.val == b.val and mirror(a.left, b.right) and mirror(a.right, b.left)
    return root is None or mirror(root.left, root.right)

assert is_same(build_tree([1, 2, 3]), build_tree([1, 2, 3])) is True
assert is_same(build_tree([1, 2]), build_tree([1, None, 2])) is False
assert is_symmetric(build_tree([1, 2, 2, 3, 4, 4, 3])) is True
assert is_symmetric(build_tree([1, 2, 2, None, 3, None, 3])) is False
```

##### Problem 3: Invert a Binary Tree

**Think.** Swap the children of every node. Any order works (each node needs only its own swap); preorder is the most natural.

```python
def invert(node):
    if node:
        node.left, node.right = invert(node.right), invert(node.left)
    return node

assert level_order(invert(build_tree([4, 2, 7, 1, 3, 6, 9]))) == [[4], [7, 2], [9, 6, 3, 1]]
```

##### Problem 4: Binary Tree Right Side View (BFS)

**Think.** Standing on the right, you see the **last** node of every level.

```python
def right_side_view(root):
    if root is None:
        return []
    out, queue = [], deque([root])
    while queue:
        n = len(queue)
        for i in range(n):
            node = queue.popleft()
            if i == n - 1:
                out.append(node.val)             # the last node of this level
            if node.left:
                queue.append(node.left)
            if node.right:
                queue.append(node.right)
    return out

assert right_side_view(build_tree([1, 2, 3, None, 5, None, 4])) == [1, 3, 4]
assert right_side_view(build_tree([1, 2])) == [1, 2]
```

The second test is the trap: the right side view of `[1, 2]` includes `2`, a **left** child, because nothing on its level is further right.

##### Problem 5: Zigzag Level Order

```python
def zigzag(root):
    out = level_order(root)
    return [level if i % 2 == 0 else level[::-1] for i, level in enumerate(out)]

assert zigzag(build_tree([3, 9, 20, None, None, 15, 7])) == [[3], [20, 9], [15, 7]]
```

##### Problem 6: Serialize and Deserialize (preorder with markers)

**Think.** A preorder list of values is not enough to rebuild a tree (many shapes share it). Add a marker `#` for every **empty** child: then the shape is fully determined. To decode, read tokens in the same preorder: a value creates a node and recursively builds its left and right; `#` means empty.

```python
def serialize(root):
    out = []
    def go(node):
        if node is None:
            out.append("#")
            return
        out.append(str(node.val))
        go(node.left)
        go(node.right)
    go(root)
    return ",".join(out)

def deserialize(data):
    tokens = iter(data.split(","))
    def go():
        t = next(tokens)
        if t == "#":
            return None
        node = TreeNode(int(t))
        node.left = go()
        node.right = go()
        return node
    return go()

t = build_tree([1, 2, 3, None, None, 4, 5])
s = serialize(t)
assert s == "1,2,#,#,3,4,#,#,5,#,#"
assert level_order(deserialize(s)) == [[1], [2, 3], [4, 5]]
assert deserialize(serialize(None)) is None
```

#### 1.13 Variations: what changes in a new problem

| Variation | What changes |
|---|---|
| N-ary tree (any number of children) | loop over `node.children` instead of `left`, `right` |
| Bottom-up level order | reverse the list of levels |
| Average / max per level | aggregate inside the level loop |
| Count nodes | `1 + count(left) + count(right)` |
| Leaves only | handle nodes with no children |
| Iterative on deep trees | explicit stack |

#### 1.14 Mistakes, with inputs that expose them

| Mistake | Failing input | What goes wrong |
|---|---|---|
| No `None` check before `node.val` | an empty tree | `AttributeError` |
| Min depth with plain `min(left, right)` | `[1, 2]` | returns 1; the answer is 2 (the root is not a leaf) |
| BFS without the level size | level order | levels mixed together |
| Right side view = only right children | `[1, 2]` | misses 2 |
| Preorder iterative pushing left first | any | gives node, right, left |
| Serializing without empty markers | `[1, 2]` vs `[1, None, 2]` | both give `1,2` |
| Counting height in edges vs nodes | "height" problems | off by one; read the statement |

#### 1.15 Logic-building drills

**D1. Write all four orders** for `build_tree([5, 3, 8, 1, 4, None, 9])`.
**D2. Choose the order.** (a) "the sum of all left leaves"; (b) "the largest value in each row"; (c) "return all root-to-leaf paths"; (d) "check that every node's value equals the sum of its children".
**D3. Spot the bug.**

```python
def max_depth_bad(node):
    if node.left is None and node.right is None:
        return 1
    return 1 + max(max_depth_bad(node.left), max_depth_bad(node.right))
```

**D4. Rearrange** the iterative inorder:

```text
A.         cur = cur.right
B.         while cur:
C.     return out
D.             stack.append(cur)
E.         cur = stack.pop()
F.     while cur or stack:
G.             cur = cur.left
H.         out.append(cur.val)
I.     out, stack, cur = [], [], root
J. def inorder_iter(root):
```

*Answers.* D1. Preorder `5 3 1 4 8 9`; inorder `1 3 4 5 8 9`; postorder `1 4 3 9 8 5`; levels `[[5], [3, 8], [1, 4, 9]]`. D2. (a) any DFS, passing "am I a left child?" down; (b) BFS; (c) preorder carrying the path down; (d) postorder (or any order: each node only needs its children's values). D3. It crashes on a node with exactly one child (`max_depth_bad(None)`), and on an empty tree. Use `if node is None: return 0`. D4. J, I, F, B, D, G, E, H, A, C.

#### 1.16 Exercises with answers

**Easy.** (1) *Count Nodes.* (2) *Sum of Left Leaves.* (3) *Average of Levels.*
**Medium.** (4) *Binary Tree Level Order Traversal II* (bottom-up). (5) *Populating Next Right Pointers* (any binary tree; use BFS).
**Hard.** (6) *Vertical Order Traversal* (group by column, then row, then value).

```python
# 1
def count_nodes(node):
    return 0 if node is None else 1 + count_nodes(node.left) + count_nodes(node.right)
assert count_nodes(root) == 6

# 2
def sum_left_leaves(node, is_left=False):
    if node is None:
        return 0
    if not node.left and not node.right:
        return node.val if is_left else 0
    return sum_left_leaves(node.left, True) + sum_left_leaves(node.right, False)
assert sum_left_leaves(build_tree([3, 9, 20, None, None, 15, 7])) == 24

# 3
def average_of_levels(root):
    return [sum(level) / len(level) for level in level_order(root)]
assert average_of_levels(build_tree([3, 9, 20, None, None, 15, 7])) == [3.0, 14.5, 11.0]

# 4
assert level_order(build_tree([3, 9, 20, None, None, 15, 7]))[::-1] == [[15, 7], [9, 20], [3]]

# 5
class NNode(TreeNode):
    def __init__(self, val=0, left=None, right=None):
        super().__init__(val, left, right)
        self.next = None

def connect(root):
    if root is None:
        return root
    queue = deque([root])
    while queue:
        prev = None
        for _ in range(len(queue)):
            node = queue.popleft()
            if prev:
                prev.next = node
            prev = node
            if node.left:
                queue.append(node.left)
            if node.right:
                queue.append(node.right)
    return root

a = NNode(1, NNode(2, NNode(4), NNode(5)), NNode(3, None, NNode(7)))
connect(a)
assert a.left.next is a.right and a.left.left.next is a.left.right and a.left.right.next is a.right.right
assert a.right.next is None

# 6
from collections import defaultdict
def vertical_traversal(root):
    cols = defaultdict(list)
    def go(node, r, c):
        if node:
            cols[c].append((r, node.val))
            go(node.left, r + 1, c - 1)
            go(node.right, r + 1, c + 1)
    go(root, 0, 0)
    return [[v for _, v in sorted(cols[c])] for c in sorted(cols)]
assert vertical_traversal(build_tree([3, 9, 20, None, None, 15, 7])) == [[9], [3, 15], [20], [7]]
assert vertical_traversal(build_tree([1, 2, 3, 4, 6, 5, 7])) == [[4], [2], [1, 5, 6], [3], [7]]
```

#### 1.17 Interview questions

**Q: Name the traversals and when to use each.** Preorder (pass information down, serialize), inorder (sorted order in a BST), postorder (combine children's answers), level order with a queue (levels, nearest first).

**Q: What is the space cost of DFS vs BFS?** DFS: `O(h)` for the stack. BFS: `O(w)` for the queue. A skewed tree makes DFS deep; a full tree makes BFS wide.

**Q: How do you traverse without recursion?** With an explicit stack (DFS) or a queue (BFS). Inorder: push the left spine, pop, then go right.

**Q: How do you serialize a binary tree?** Preorder with a marker for empty children; decode by reading tokens in the same order.

#### 1.18 The ladder: from basic to advanced

| Rung | Problem | New idea | The question that unlocks it |
|---|---|---|---|
| 1 | Max Depth | postorder combine | "What do the children tell me?" |
| 2 | Same Tree | two trees at once | "When are two empty trees equal?" |
| 3 | Invert Tree | swap at every node | "Does order matter here?" |
| 4 | Symmetric Tree | compare mirrored pairs | "Which nodes must match?" |
| 5 | Level Order | queue + level size | "What does the queue hold at the start of a level?" |
| 6 | Right Side View | last node per level | "Who is visible from the right?" |
| 7 | Min Depth | leaves only; BFS stops early | "Is a one-child node a leaf?" |
| 8 | Iterative inorder | left spine on a stack | "Where do I go after a node?" |
| 9 | Serialize / Deserialize | empty markers | "What makes a shape unique?" |
| 10 | Vertical Order | coordinates + sorting | "What do I sort by?" |

#### 1.19 Pattern card and problem list

| Part | Content |
|---|---|
| **Signal** | `root`, `left`, `right`; levels; depth; paths; order of visits |
| **Idea** | choose when to handle each node: before, between, after its children, or by levels |
| **Template** | `def f(node): if not node: return base; l = f(node.left); r = f(node.right); return combine(node, l, r)` |
| **Invariant** | each node is handled exactly once, in the chosen order |
| **Traps** | `None` checks; level size in BFS; leaf definition; deep recursion |

| Problem | Difficulty | Hint 1 | Hint 2 |
|---|---|---|---|
| Maximum Depth | easy | postorder | `1 + max` |
| Invert Binary Tree | easy | swap children | any order |
| Level Order | medium | queue | level size |
| Right Side View | medium | last per level | BFS |
| Serialize and Deserialize | hard | preorder + `#` | iterator over tokens |

#### 1.20 Recall quiz (close the book)

1. Write the three DFS orders for the warm-up tree from memory.
2. Which order lets you use the children's answers? Which lets you pass information down?
3. How does BFS separate levels?
4. Why must min depth treat a one-child node specially?
5. Write iterative inorder from memory.
6. What is the space of DFS and of BFS?

#### 1.21 Recap

- A **binary tree** is nodes with `left` and `right`. Every subtree is a tree, so recursion fits.
- **Preorder** (node first: pass down), **inorder** (sorted in a BST), **postorder** (node last: combine up), **level order** (queue + level size).
- Time `O(n)`; space `O(h)` for DFS, `O(w)` for BFS. Use explicit stacks for very deep trees.
- Pick the order by asking: *do I need the children's answers, information from above, or levels?*

---

## Chapter 2: Tree recursion: return up, carry down, and the global best

**How to read this chapter.** Almost every tree problem is solved by one of **three patterns**. **Return up:** each node returns a summary of its subtree to its parent (height, size, "is it balanced?"). **Carry down:** each node receives information from above (the path so far, the allowed range, the current depth). **Global best:** each node returns one thing to its parent but updates a **different** answer that might pass through it (diameter, maximum path sum). **Part A** builds each from a problem. **Part B** teaches the decisive skill: **choosing what the function returns**. **Part C** is practice.

---

### Part A: Understand the tool

#### 2.1 What problem does this solve?

Chapter 1 visited nodes. Now we answer questions **about** the tree: Is it balanced? What is the longest path? Does a root-to-leaf path add up to 22? How many nodes are "good"?

The difficulty is never the traversal; it is **what information each node should hand to whom**. Get that right and the code is a few lines. Get it wrong and you write `O(n²)` code, or code that is simply incorrect.

In one sentence: *decide what each node must tell its parent (return up), what it must learn from its parent (carry down), and whether the real answer can pass through it (global best).*

#### 2.2 Try it first

Fifteen minutes, with a pencil.

```text
         1
        / \
       2   3
      / \
     4   5
```

> **Warm-up A: Diameter.** The diameter is the number of **edges** on the longest path between **any** two nodes. Here it is 3 (`4 → 2 → 1 → 3` or `5 → 2 → 1 → 3`). Notice: the longest path does **not** have to go through the root in other trees. How would you compute it?
>
> **Warm-up B: Path Sum.** Is there a root-to-leaf path whose values add up to `8`? (`1 + 2 + 5 = 8`: yes.) What does each node need to know to answer?

#### 2.3 Building the three patterns from nothing

```python
from collections import deque

class TreeNode:
    def __init__(self, val=0, left=None, right=None):
        self.val, self.left, self.right = val, left, right

def build_tree(values):
    if not values or values[0] is None:
        return None
    root = TreeNode(values[0])
    queue, i = deque([root]), 1
    while queue and i < len(values):
        node = queue.popleft()
        if i < len(values) and values[i] is not None:
            node.left = TreeNode(values[i]); queue.append(node.left)
        i += 1
        if i < len(values) and values[i] is not None:
            node.right = TreeNode(values[i]); queue.append(node.right)
        i += 1
    return root

warm = build_tree([1, 2, 3, 4, 5])
```

##### Pattern 1: Return up (a summary of the subtree)

**Is the tree balanced?** (For every node, the heights of its two subtrees differ by at most 1.)

*First attempt:* for each node, compute both heights with a separate function and compare. Correct, but the height function walks the subtree again **at every node**: `O(n²)` for a stick-shaped tree.

**◆ Cover this. The height of a node is computed from its children's heights. The balance check also needs those heights. Can one walk compute both?**

Yes: let each call **return its height**, and use a special value (`−1`) to mean "not balanced". The parent reads both children's returns, checks the balance **and** computes its own height in `O(1)`. One walk: `O(n)`.

```python
def is_balanced(root):
    def height(node):                            # returns the height, or -1 if unbalanced
        if node is None:
            return 0
        lh = height(node.left)
        if lh == -1:
            return -1
        rh = height(node.right)
        if rh == -1 or abs(lh - rh) > 1:
            return -1
        return 1 + max(lh, rh)
    return height(root) != -1

assert is_balanced(warm) is True
assert is_balanced(build_tree([1, 2, 2, 3, 3, None, None, 4, 4])) is False
assert is_balanced(None) is True
```

**The rule of return up:** *the function returns something the parent can combine in `O(1)`.* If the parent has to re-walk a child, you chose the wrong return value.

##### Pattern 2: Carry down (information from above)

**Path Sum** (Warm-up B): a node cannot know whether a root-to-leaf path through it sums to the target unless it knows **the sum of the path above it**. So pass that down as an argument. (Equivalently, pass the **remaining** target.)

```python
def has_path_sum(node, target):
    if node is None:
        return False
    remaining = target - node.val                # carry down: what the rest of the path must add up to
    if node.left is None and node.right is None:
        return remaining == 0                    # only a LEAF ends a root-to-leaf path
    return has_path_sum(node.left, remaining) or has_path_sum(node.right, remaining)

assert has_path_sum(warm, 8) is True             # 1 + 2 + 5
assert has_path_sum(warm, 4) is True             # 1 + 3
assert has_path_sum(warm, 3) is False            # 1 + 2 stops at node 2, which is not a leaf
assert has_path_sum(None, 0) is False
```

```text
has_path_sum(1, 8): remaining 7
  has_path_sum(2, 7): remaining 5
    has_path_sum(4, 5): leaf, remaining 1 → False
    has_path_sum(5, 5): leaf, remaining 0 → True  ✓
```

**The rule of carry down:** *anything a node needs from its ancestors becomes a parameter.* The depth, the path list, the running sum, the smallest and largest allowed values (BST validation), the maximum value seen so far ("good nodes").

##### Pattern 3: The global best (the answer passes through a node)

**Diameter** (Warm-up A). Consider the longest path. It has a **highest node** (closest to the root). At that node, the path goes **down the left** and **down the right**. So:

> diameter through node `x` = (longest downward path in the left subtree, in edges, plus 1) + (the same on the right) = `height(left) + height(right)` (heights counted in nodes).

So at **every** node, compute `height(left) + height(right)` and keep the **best seen anywhere**. But what should the node **return** to its parent? Not the diameter: the parent cannot extend a path that already bends. The parent can only extend a path that goes **straight down** through one side: the **height**.

**◆ Cover this. Why are these two different numbers?** A path can bend once, at its highest node. Through the parent, only a straight path can continue upward. So the function **returns** "the best straight path down" (height) and **records** "the best bent path" (diameter) on the side.

```python
def diameter(root):
    best = 0
    def height(node):
        nonlocal best
        if node is None:
            return 0
        lh, rh = height(node.left), height(node.right)
        best = max(best, lh + rh)                # a path that bends at this node
        return 1 + max(lh, rh)                   # the parent can only extend a straight path
    height(root)
    return best

assert diameter(warm) == 3
assert diameter(build_tree([1, 2])) == 1
assert diameter(None) == 0
skewed = build_tree([1, 2, None, 3, 4, 5, None, None, 6])      # the longest path avoids the root
assert diameter(skewed) == 4
```

| node | left height | right height | bends here (`lh + rh`) | returns | best |
|---|---|---|---|---|---|
| 4 | 0 | 0 | 0 | 1 | 0 |
| 5 | 0 | 0 | 0 | 1 | 0 |
| 2 | 1 | 1 | 2 | 2 | 2 |
| 3 | 0 | 0 | 0 | 1 | 2 |
| 1 | 2 | 1 | 3 | 3 | **3** |

> **The idea in plain words.** Each node either **reports up** a summary of its subtree, **receives down** what it needs from above, or both. When the answer can bend at a node, report up the part that can still be extended, and record the bent answer in a global best.

**One picture.** A company. Each manager collects reports from their two teams (return up). Head office sends budgets down to every manager (carry down). And an auditor watches every manager's combined numbers for the company-wide record (global best).

#### 2.4 The tool: the template

```python
# fragment
def solve(root):
    best = INITIAL                               # only if the answer can pass through a node

    def f(node, info_from_above):                # info_from_above: only if needed (carry down)
        nonlocal best
        if node is None:
            return BASE                          # the summary of an empty tree
        if is_leaf(node):
            ...                                  # some problems need a leaf case
        left = f(node.left, update(info_from_above, node))
        right = f(node.right, update(info_from_above, node))
        best = better(best, combine_through(node, left, right))      # global best
        return summary(node, left, right)        # what the parent needs (return up)

    result = f(root, START)
    return best  # or result
```

**Four decisions:**

| Decision | Question |
|---|---|
| **Return** | What does the parent need from this subtree, to compute its own return in `O(1)`? |
| **Base** | What is that value for an empty tree? (Sometimes a leaf needs its own case.) |
| **Carry** | What does this node need from its ancestors? |
| **Global** | Can the final answer pass through this node without continuing upward? |

#### 2.5 Why it is correct

By induction on the subtree size (Book 3, Chapter 5): if `f` returns the correct summary for both children (smaller trees), then the combine step computes the correct summary for the node. For the global best: every candidate answer has a highest node, and the function considers it there, so the best over all nodes is the true best.

#### 2.6 What it costs

Each node is visited once with `O(1)` work (if your return value lets the parent combine in `O(1)`): **`O(n)` time** and **`O(h)` space** for the recursion. If you find yourself calling a helper that walks a subtree from inside the recursion, you are probably at `O(n²)`: change what you return.

---

### Part B: Use the tool

#### 2.7 Choosing the pattern: three questions

1. **Can each node's answer be computed from its children's answers?** → **return up**.
2. **Does each node need something that only its ancestors know** (path so far, depth, bounds, maximum above)? → **carry down**.
3. **Can the best answer bend at a node** (a path that goes down both sides, a subtree with a property) **while the parent only needs part of it?** → **global best**, with a different return value.

**Words:** "height", "balanced", "size", "sum of subtree" → up. "Root-to-leaf", "path from the root", "depth", "good nodes", "bounds", "ancestors" → down. "Any two nodes", "any path", "diameter", "longest path", "maximum path sum", "largest subtree that..." → global best.

#### 2.8 When NOT to use these patterns as is

| Situation | Problem | Use instead |
|---|---|---|
| A path can start anywhere going **down** (not only at the root) and you count paths with a sum | carrying only the sum misses paths that start lower | carry a **prefix-sum counter** down (Section 2.11) |
| You need nodes at distance `k` from a target (up and down) | trees have no parent arrows | build a parent map, then BFS (Chapter 3) |
| The tree is huge and deep | recursion depth | iterative postorder with a stack |

#### 2.9 Choosing what to return (the key skill)

> **"What is the smallest piece of information about this subtree that lets my parent finish its own job in `O(1)`?"**

| Problem | Return value | Global best? |
|---|---|---|
| max depth | height | no |
| balanced | height, or −1 if unbalanced | no |
| diameter | height | yes: `lh + rh` |
| maximum path sum (any path) | the best **straight** downward sum (never negative) | yes: `node + left + right` |
| longest univalue path | the longest straight path of equal values going down | yes |
| subtree sum / count | the sum or count | depends on the question |
| is it a BST | `(is_bst, min, max)` of the subtree | no |
| largest BST subtree | `(is_bst, min, max, size)` | yes: the best size |
| house robber III | `(best if this node is robbed, best if not)` | no |
| count good nodes | count in the subtree, with "max so far" carried down | no |

**Worked derivation: Binary Tree Maximum Path Sum.** *A path is any sequence of connected nodes (at least one). Values can be negative. Return the largest path sum.*

1. *Highest node:* every path bends at most once, at its highest node `x`. Through `x` the sum is `x.val + (best downward from the left) + (best downward from the right)`.
2. *Negative branches:* if a branch's best downward sum is negative, **do not take it**: use 0 instead.
3. *Return value:* the parent can extend only a straight path: `x.val + max(left, right, 0)`.
4. *Global:* record `x.val + max(left, 0) + max(right, 0)` at every node.
5. *Initial best:* `−∞` (the tree may contain only negative values, and a path needs at least one node).

```python
def max_path_sum(root):
    best = float("-inf")
    def down(node):                              # the best straight path starting here and going down
        nonlocal best
        if node is None:
            return 0
        left = max(down(node.left), 0)           # drop a branch that would only lose
        right = max(down(node.right), 0)
        best = max(best, node.val + left + right)    # the path bends here
        return node.val + max(left, right)
    down(root)
    return best

assert max_path_sum(build_tree([1, 2, 3])) == 6
assert max_path_sum(build_tree([-10, 9, 20, None, None, 15, 7])) == 42    # 15 + 20 + 7
assert max_path_sum(build_tree([-3])) == -3
assert max_path_sum(build_tree([2, -1])) == 2
```

**Worked derivation: House Robber III.** *Rob houses arranged as a tree; you cannot rob both a node and its direct child. Maximize the loot.*

1. *Return up, but one number is not enough:* the parent's choice depends on whether the child was robbed.
2. *Return a pair:* `(best if I rob this node, best if I do not)`.
3. *Combine:* rob this → its children must not be robbed: `val + left_not + right_not`. Skip this → each child may or may not be robbed: `max(left) + max(right)`.

```python
def rob(root):
    def f(node):                                 # (rob this node, skip this node)
        if node is None:
            return 0, 0
        lr, ls = f(node.left)
        rr, rs = f(node.right)
        return node.val + ls + rs, max(lr, ls) + max(rr, rs)
    return max(f(root))

assert rob(build_tree([3, 2, 3, None, 3, None, 1])) == 7          # 3 + 3 + 1
assert rob(build_tree([3, 4, 5, 1, 3, None, 1])) == 9             # 4 + 5
```

Returning a **pair of states** from each subtree is dynamic programming on trees (Book 6).

#### 2.10 The families

| Family | Pattern | Example |
|---|---|---|
| **Summaries** | return up | height, size, sum, balanced, same tree |
| **Paths from the root** | carry down | path sum, all root-to-leaf paths, sum root-to-leaf numbers |
| **Constraints from ancestors** | carry down | validate BST (bounds), good nodes (max so far) |
| **Bent paths** | global best | diameter, maximum path sum, longest univalue path |
| **Subtree with a property** | return a tuple + global best | largest BST subtree, count univalue subtrees |
| **Choices per node** | return a pair of states | house robber III, binary tree cameras |

#### 2.11 Reductions: prefix sums on a tree

**Path Sum III.** *Count downward paths (starting at any node, ending at any node below it) that sum to `target`.*

This is "Subarray Sum Equals K" (Book 2, Chapter 6) on every root-to-node path. Carry **down** a counter of the prefix sums on the current path. At each node, the number of paths ending here with sum `target` is `count[running − target]`. **Undo** the node's prefix when you return (it is no longer on the path): that is backtracking.

```python
from collections import Counter

def path_sum_iii(root, target):
    seen = Counter({0: 1})                       # prefix sums on the CURRENT root-to-node path
    def go(node, running):
        if node is None:
            return 0
        running += node.val
        count = seen[running - target]           # paths ending here
        seen[running] += 1
        count += go(node.left, running) + go(node.right, running)
        seen[running] -= 1                       # leave the path: undo
        return count
    return go(root, 0)

assert path_sum_iii(build_tree([10, 5, -3, 3, 2, None, 11, 3, -2, None, 1]), 8) == 3
assert path_sum_iii(build_tree([1]), 1) == 1
```

---

### Part C: Practice

#### 2.12 Worked problems, with the thinking written out

##### Problem 1: Count Good Nodes (carry down)

**Restate.** A node is "good" if no node on the path from the root to it has a larger value.

**Think.** A node needs the **maximum value above it**: carry it down.

```python
def good_nodes(root):
    def go(node, max_above):
        if node is None:
            return 0
        good = 1 if node.val >= max_above else 0
        m = max(max_above, node.val)
        return good + go(node.left, m) + go(node.right, m)
    return go(root, float("-inf"))

assert good_nodes(build_tree([3, 1, 4, 3, None, 1, 5])) == 4
assert good_nodes(build_tree([3, 3, None, 4, 2])) == 3
```

##### Problem 2: All Root-to-Leaf Paths (carry down + backtracking)

**Think.** Carry the path list down; at a leaf, save a copy; undo when returning.

```python
def binary_tree_paths(root):
    out, path = [], []
    def go(node):
        if node is None:
            return
        path.append(str(node.val))
        if not node.left and not node.right:
            out.append("->".join(path))
        else:
            go(node.left)
            go(node.right)
        path.pop()                               # undo
    go(root)
    return out

assert binary_tree_paths(build_tree([1, 2, 3, None, 5])) == ["1->2->5", "1->3"]
```

##### Problem 3: Sum Root to Leaf Numbers (carry down a number)

**Think.** Each root-to-leaf path spells a number (`1 → 2 → 3` is 123). Carry the number so far: `number * 10 + node.val`.

```python
def sum_numbers(root):
    def go(node, number):
        if node is None:
            return 0
        number = number * 10 + node.val
        if not node.left and not node.right:
            return number
        return go(node.left, number) + go(node.right, number)
    return go(root, 0)

assert sum_numbers(build_tree([1, 2, 3])) == 25                  # 12 + 13
assert sum_numbers(build_tree([4, 9, 0, 5, 1])) == 1026           # 495 + 491 + 40
```

##### Problem 4: Longest Univalue Path (global best)

**Restate.** The longest path (in edges) where every node has the same value.

**Think.** Return the longest **straight** downward path of nodes equal to **this** node's value. A child contributes only if its value matches. Record the bent path `left + right` globally.

```python
def longest_univalue_path(root):
    best = 0
    def down(node):
        nonlocal best
        if node is None:
            return 0
        l, r = down(node.left), down(node.right)
        l = l + 1 if node.left and node.left.val == node.val else 0
        r = r + 1 if node.right and node.right.val == node.val else 0
        best = max(best, l + r)
        return max(l, r)
    down(root)
    return best

assert longest_univalue_path(build_tree([5, 4, 5, 1, 1, None, 5])) == 2
assert longest_univalue_path(build_tree([1, 4, 5, 4, 4, None, 5])) == 2
```

**Note:** the children's recursive calls run **even when their values differ**, because a better path may exist inside them.

##### Problem 5: Subtree of Another Tree

**Think.** Is `sub` identical to the subtree at **some** node of `root`? At each node, check `is_same` (Chapter 1). That is `O(n × m)`. (Comparing serializations, or hashing subtrees, gives `O(n + m)`; mention it.)

```python
def is_same(a, b):
    if a is None or b is None:
        return a is b
    return a.val == b.val and is_same(a.left, b.left) and is_same(a.right, b.right)

def is_subtree(root, sub):
    if root is None:
        return sub is None
    return is_same(root, sub) or is_subtree(root.left, sub) or is_subtree(root.right, sub)

assert is_subtree(build_tree([3, 4, 5, 1, 2]), build_tree([4, 1, 2])) is True
assert is_subtree(build_tree([3, 4, 5, 1, 2, None, None, None, None, 0]), build_tree([4, 1, 2])) is False
```

##### Problem 6: Binary Tree Cameras (states, hard)

**Restate.** A camera at a node watches itself, its parent and its children. Minimum cameras to watch every node?

**Think.** Greedy from the leaves up (postorder). Each node returns one of three states:
- `0`: not covered (its parent must put a camera on it... or on the parent);
- `1`: covered, no camera here;
- `2`: has a camera.

Rules: if any child is `0`, this node **must** have a camera (`2`). Else if any child has a camera, this node is covered (`1`). Else (children covered, no camera) this node is `0`: let its parent cover it. Empty children count as covered. At the end, if the root is `0`, add one camera.

```python
def min_camera_cover(root):
    cameras = 0
    def state(node):
        nonlocal cameras
        if node is None:
            return 1                             # empty: treat as covered
        l, r = state(node.left), state(node.right)
        if l == 0 or r == 0:
            cameras += 1
            return 2
        if l == 2 or r == 2:
            return 1
        return 0
    if state(root) == 0:
        cameras += 1
    return cameras

assert min_camera_cover(build_tree([0, 0, None, 0, 0])) == 1
assert min_camera_cover(build_tree([0, 0, None, 0, None, 0, None, None, 0])) == 2
assert min_camera_cover(build_tree([0])) == 1
```

#### 2.13 Variations: what changes in a new problem

| Variation | What changes |
|---|---|
| Path sum, return the paths | carry the path; copy at leaves |
| Paths may start anywhere (going down) | carry a prefix-sum counter; undo on return |
| Diameter in nodes instead of edges | add 1 |
| Max path sum, path must go through the root | no global best: answer at the root only |
| N-ary tree diameter | keep the two largest child heights |
| Count subtrees with a property | return a summary + a global counter |

#### 2.14 Mistakes, with inputs that expose them

| Mistake | Failing input | What goes wrong |
|---|---|---|
| Computing height inside the balance check at every node | a stick of 10⁴ nodes | `O(n²)` |
| Returning the diameter instead of the height | `diameter(warm)` | the parent extends a bent path |
| Starting `best = 0` for max path sum | `[−3]` | returns 0; the answer is −3 |
| Not dropping negative branches | `[2, −1]` | returns 1; the answer is 2 |
| Checking the target at any node, not only leaves | Path Sum `[1, 2]`, target 1 | returns True wrongly |
| Forgetting to undo in carried lists or counters | paths / Path Sum III | answers leak between branches |
| Skipping the children's recursion when values differ | Longest Univalue Path | misses paths deeper down |

#### 2.15 Logic-building drills

**D1. Trace** `max_path_sum(build_tree([-10, 9, 20, None, None, 15, 7]))`: return value and `best` at each node.
**D2. Choose.** For each, say return up / carry down / global best, and what is returned or carried: (a) "the sum of all nodes deeper than depth `d`"; (b) "the maximum difference between a node and any ancestor"; (c) "count subtrees where all values are equal"; (d) "the tilt of a tree" (sum over nodes of `|left sum − right sum|`).
**D3. Spot the bug.**

```python
def diameter_bad(root):
    if root is None:
        return 0
    def h(n):
        return 0 if n is None else 1 + max(h(n.left), h(n.right))
    return h(root.left) + h(root.right)
```

**D4. Rearrange** the diameter function:

```text
A.         best = max(best, lh + rh)
B.     height(root)
C.         nonlocal best
D.         return 1 + max(lh, rh)
E.     best = 0
F.         lh, rh = height(node.left), height(node.right)
G.     return best
H.     def height(node):
I.         if node is None: return 0
J. def diameter(root):
```

*Answers.* D1. node 9: returns 9, best 9. node 15: 15, best 15. node 7: 7. node 20: left 15, right 7: best `max(15, 42) = 42`, returns `20 + 15 = 35`. node −10: left 9, right 35: `−10 + 9 + 35 = 34 < 42`. Answer 42. D2. (a) carry the depth down; (b) carry the min and max above down, answer `max(|v − min|, |v − max|)`; (c) return `(is_univalue, value)` and count in a global; (d) return the subtree sum; add `|left − right|` to a global total. D3. It only measures paths through the **root**; in `skewed`, the longest path avoids the root. D4. J, E, H, C, I, F, A, D, B, G.

#### 2.16 Exercises with answers

**Easy.** (1) *Path Sum.* (2) *Minimum Depth* (Chapter 1).
**Medium.** (3) *Maximum Difference Between Node and Ancestor.* (4) *Binary Tree Tilt.* (5) *Count Univalue Subtrees.*
**Hard.** (6) *Largest BST Subtree* (size of the largest subtree that is a BST).

```python
# 3
def max_ancestor_diff(root):
    def go(node, lo, hi):
        if node is None:
            return hi - lo
        lo, hi = min(lo, node.val), max(hi, node.val)
        return max(go(node.left, lo, hi), go(node.right, lo, hi))
    return go(root, root.val, root.val)
assert max_ancestor_diff(build_tree([8, 3, 10, 1, 6, None, 14, None, None, 4, 7, 13])) == 7
assert max_ancestor_diff(build_tree([1, None, 2, None, 0, 3])) == 3

# 4
def find_tilt(root):
    total = 0
    def subtree_sum(node):
        nonlocal total
        if node is None:
            return 0
        l, r = subtree_sum(node.left), subtree_sum(node.right)
        total += abs(l - r)
        return node.val + l + r
    subtree_sum(root)
    return total
assert find_tilt(build_tree([1, 2, 3])) == 1
assert find_tilt(build_tree([4, 2, 9, 3, 5, None, 7])) == 15

# 5
def count_unival_subtrees(root):
    count = 0
    def is_uni(node):
        nonlocal count
        if node is None:
            return True
        l, r = is_uni(node.left), is_uni(node.right)     # always recurse into both
        if not (l and r):
            return False
        if node.left and node.left.val != node.val:
            return False
        if node.right and node.right.val != node.val:
            return False
        count += 1
        return True
    is_uni(root)
    return count
assert count_unival_subtrees(build_tree([5, 1, 5, 5, 5, None, 5])) == 4

# 6
def largest_bst_subtree(root):
    best = 0
    INF = float("inf")
    def f(node):                                 # (is_bst, min, max, size)
        nonlocal best
        if node is None:
            return True, INF, -INF, 0
        lb, lmin, lmax, ls = f(node.left)
        rb, rmin, rmax, rs = f(node.right)
        if lb and rb and lmax < node.val < rmin:
            size = ls + rs + 1
            best = max(best, size)
            return True, min(lmin, node.val), max(rmax, node.val), size
        return False, 0, 0, 0
    f(root)
    return best
assert largest_bst_subtree(build_tree([10, 5, 15, 1, 8, None, 7])) == 3
assert largest_bst_subtree(build_tree([2, 1, 3])) == 3
```

#### 2.17 Interview questions

**Q: How do you check if a tree is balanced in `O(n)`?** Return the height from each call, or −1 if a subtree is unbalanced; the parent checks both children and computes its height in `O(1)`.

**Q: Why does the diameter function return the height, not the diameter?** The parent can only extend a straight downward path. The bent path at each node is recorded separately in a global best.

**Q: How do you handle negative values in maximum path sum?** Drop a branch whose best downward sum is negative (`max(branch, 0)`), and start the global best at `−∞`.

**Q: What is "carry down"?** Passing information from ancestors as parameters (running sum, bounds, depth, maximum so far).

#### 2.18 The ladder: from basic to advanced

| Rung | Problem | New idea | The question that unlocks it |
|---|---|---|---|
| 1 | Path Sum | carry the remaining target | "What does a node need from above?" |
| 2 | Balanced Tree | return height or −1 | "Can one walk do both jobs?" |
| 3 | Good Nodes | carry the max so far | "What do ancestors tell me?" |
| 4 | All Paths | carry a path + undo | "What must be removed on return?" |
| 5 | Diameter | global best ≠ return value | "Can the answer bend here?" |
| 6 | Longest Univalue Path | conditional extension | "When can a child extend my path?" |
| 7 | Max Path Sum | drop negative branches | "Does this branch help?" |
| 8 | House Robber III | return a pair of states | "What does my parent need to know about me?" |
| 9 | Path Sum III | prefix counter carried down | "Is this Subarray Sum Equals K?" |
| 10 | Binary Tree Cameras | three states, greedy from leaves | "Who must cover whom?" |

#### 2.19 Pattern card and problem list

| Part | Content |
|---|---|
| **Signal** | height/balanced/size (up); root-to-leaf, bounds, depth (down); any path, diameter (global) |
| **Idea** | return what the parent needs in `O(1)`; pass what the node needs from above; record bent answers globally |
| **Template** | the fragment in 2.4 |
| **Invariant** | `f(node)` returns the correct summary of `node`'s subtree |
| **Traps** | `O(n²)` re-walking; wrong return value; `best = 0` with negatives; leaf vs `None`; missing undo |

| Problem | Difficulty | Hint 1 | Hint 2 |
|---|---|---|---|
| Diameter of Binary Tree | easy | return height | global `lh + rh` |
| Balanced Binary Tree | easy | height or −1 | one walk |
| Count Good Nodes | medium | carry the max | |
| Path Sum III | medium | prefix counter | undo on return |
| House Robber III | medium | return a pair | rob / skip |
| Binary Tree Maximum Path Sum | hard | drop negatives | global bend |

#### 2.20 Recall quiz (close the book)

1. Name the three patterns and give one problem for each.
2. Why does `is_balanced` return −1 instead of calling a separate height function?
3. In the diameter, what is returned and what is recorded? Why different?
4. How does maximum path sum handle negative values?
5. What does House Robber III return from each node, and why a pair?
6. How is Path Sum III related to Subarray Sum Equals K?

#### 2.21 Recap

- **Return up:** each node returns a summary that its parent can combine in `O(1)` (height, size, a tuple, a pair of states).
- **Carry down:** parameters carry what ancestors know (sums, bounds, depth, max so far, a path, a prefix counter) — undo on return when it is shared.
- **Global best:** when the answer can bend at a node, return the extendable part and record the bent answer in `best`.
- One walk, `O(n)` time, `O(h)` space. If you re-walk subtrees, change what you return.

---

## Chapter 3: Building, paths, and lowest common ancestors

**How to read this chapter.** Three kinds of problems that look different share one skill: **using where things are**. **Building a tree from traversals** uses *where the root sits* in each traversal. **Lowest common ancestor** uses *where two nodes sit* relative to each other (same side or opposite sides). **Distance problems** need to walk **up** as well as down, which trees do not allow, so we **add parent arrows** and turn the tree into a graph. **Part A** builds each. **Part B** teaches when to use which. **Part C** is practice.

---

### Part A: Understand the tool

#### 3.1 What problem does this solve?

- *"Here are the preorder and inorder traversals. Rebuild the tree."* (Serialization, compilers, interview classic.)
- *"Find the lowest common ancestor of two nodes."* (Version control: the merge base of two branches; organization charts: the closest shared manager.)
- *"Return all nodes at distance `k` from a target."* (Neighbors within `k` steps: it needs going up.)

In one sentence: *the root's position splits a traversal into its left and right subtrees; two nodes' lowest common ancestor is where they stop being on the same side; and to go up, record parents.*

#### 3.2 Try it first

Fifteen minutes, with a pencil.

> **Warm-up A.** `preorder = [3, 9, 20, 15, 7]`, `inorder = [9, 3, 15, 20, 7]`. Draw the tree. (Hint: what is the first value of a preorder? Where is it in the inorder, and what is on each side of it?)
>
> **Warm-up B.** In the tree you drew, what is the lowest common ancestor (the deepest node that has both as descendants, where a node counts as its own descendant) of `15` and `7`? Of `9` and `7`? Of `20` and `15`?

#### 3.3 Building the idea from nothing

```python
from collections import deque, defaultdict

class TreeNode:
    def __init__(self, val=0, left=None, right=None):
        self.val, self.left, self.right = val, left, right

def build_tree(values):
    if not values or values[0] is None:
        return None
    root = TreeNode(values[0])
    queue, i = deque([root]), 1
    while queue and i < len(values):
        node = queue.popleft()
        if i < len(values) and values[i] is not None:
            node.left = TreeNode(values[i]); queue.append(node.left)
        i += 1
        if i < len(values) and values[i] is not None:
            node.right = TreeNode(values[i]); queue.append(node.right)
        i += 1
    return root

def level_order(root):
    out, q = [], deque([root] if root else [])
    while q:
        out.append([])
        for _ in range(len(q)):
            n = q.popleft()
            out[-1].append(n.val)
            q.extend(c for c in (n.left, n.right) if c)
    return out

def find(root, val):
    if root is None or root.val == val:
        return root
    return find(root.left, val) or find(root.right, val)
```

##### Step 1: Rebuilding from preorder and inorder (Warm-up A)

**◆ Cover this. What is the first value of a preorder?** The **root** (preorder handles the node before its children).

Find the root `3` in the inorder: `[9 | 3 | 15, 20, 7]`. Inorder is "left, node, right", so everything **left of 3** is the left subtree (`[9]`) and everything **right of 3** is the right subtree (`[15, 20, 7]`).

The left subtree has 1 node, so in the preorder, after the root, the next **1** value is the left subtree's preorder and the rest is the right's: `preorder = [3 | 9 | 20, 15, 7]`.

Now repeat on each part (recursion: each part is a smaller copy of the same problem):

```text
preorder [3 | 9 | 20 15 7]     inorder [9 | 3 | 15 20 7]
root 3; left: pre [9], in [9]  → leaf 9
        right: pre [20 15 7], in [15 20 7]
               root 20; left: pre [15], in [15] → leaf 15
                        right: pre [7], in [7] → leaf 7

        3
       / \
      9   20
         /  \
        15   7
```

**Making it fast.** Searching for the root in the inorder each time costs `O(n)`, giving `O(n²)`. Store each value's inorder position in a dict once (values must be distinct). Instead of slicing lists (which copies), walk the preorder with one shared index and pass inorder **bounds**.

```python
def build_from_pre_in(preorder, inorder):
    pos = {v: i for i, v in enumerate(inorder)}
    nxt = iter(preorder)                         # the preorder is consumed in order: root, left..., right...

    def build(lo, hi):                           # build the subtree whose inorder is inorder[lo:hi]
        if lo >= hi:
            return None
        val = next(nxt)
        node = TreeNode(val)
        mid = pos[val]
        node.left = build(lo, mid)               # build the LEFT first: preorder lists it first
        node.right = build(mid + 1, hi)
        return node

    return build(0, len(inorder))

t = build_from_pre_in([3, 9, 20, 15, 7], [9, 3, 15, 20, 7])
assert level_order(t) == [[3], [9, 20], [15, 7]]
assert build_from_pre_in([], []) is None
```

**◆ Cover this. Why must the left subtree be built before the right?** The shared iterator gives preorder values in order: root, then the whole left subtree, then the right. Building the right first would hand it the left's values.

**Which pairs of traversals determine a tree?** Inorder plus preorder, or inorder plus postorder (with distinct values). Preorder plus postorder does **not** in general: a node with one child could have it on the left or the right.

##### Step 2: Lowest common ancestor (Warm-up B)

The **lowest common ancestor (LCA)** of `p` and `q` is the deepest node that has both in its subtree (a node is in its own subtree).

**◆ Cover this. Starting at the root, when must the LCA be the current node?** When `p` and `q` are on **different sides** of it (one in the left subtree, one in the right), or when the current node **is** `p` or `q` (and the other is below it). If both are on the **same** side, the LCA is further down that side.

That gives a postorder recursion. Each call asks: *"does this subtree contain `p` or `q`, and if both, where do they meet?"*

- If the node is `None`, return `None`.
- If the node is `p` or `q`, return it (it is either the LCA or a found target).
- Otherwise, ask both children. If **both** return something, `p` and `q` are on different sides: **this node** is the LCA. If only one returns something, pass it up.

```python
def lca(root, p, q):
    if root is None or root is p or root is q:
        return root
    left = lca(root.left, p, q)
    right = lca(root.right, p, q)
    if left and right:
        return root                              # p and q are on different sides
    return left or right                         # both (or the only one found) are on one side

t = build_tree([3, 5, 1, 6, 2, 0, 8, None, None, 7, 4])
n5, n1, n4, n6 = find(t, 5), find(t, 1), find(t, 4), find(t, 6)
assert lca(t, n5, n1).val == 3
assert lca(t, n5, n4).val == 5                   # 5 is an ancestor of 4
assert lca(t, n6, n4).val == 5
```

```text
            3
          /   \
         5     1
        / \   / \
       6   2 0   8
          / \
         7   4
lca(6, 4): at 5, left returns 6, right (subtree 2) returns 4 → both → 5
```

This assumes both nodes are in the tree. If one might be missing, count how many were found and check at the end.

##### Step 3: Going up: add parent arrows

**All Nodes Distance K.** From a target node, which nodes are exactly `k` edges away? Some are below the target; others are reached by going **up** to its parent and then down another branch. A tree node has no arrow to its parent. So:

1. One traversal to record `parent[node]`.
2. Now each node has up to three neighbors: left, right, parent. That is a **graph** (Book 5).
3. BFS from the target, `k` levels, with a `visited` set (so you do not walk back the way you came).

```python
def distance_k(root, target, k):
    parent = {}
    stack = [root]
    while stack:
        node = stack.pop()
        for child in (node.left, node.right):
            if child:
                parent[child] = node
                stack.append(child)
    seen, frontier = {target}, [target]
    for _ in range(k):
        nxt = []
        for node in frontier:
            for nb in (node.left, node.right, parent.get(node)):
                if nb and nb not in seen:
                    seen.add(nb)
                    nxt.append(nb)
        frontier = nxt
    return sorted(n.val for n in frontier)

assert distance_k(t, find(t, 5), 2) == [1, 4, 7]
assert distance_k(t, find(t, 3), 0) == [3]
```

> **The idea in plain words.** The root's position splits traversals into subtrees. The LCA is where two nodes stop sharing a side. And when a tree problem needs to go up, record parents and treat it as a graph.

**One picture.** A family tree. To find two cousins' closest common ancestor, climb from each until the lines meet. To find everyone "two steps away", you must be allowed to go up to a parent, not only down to children.

#### 3.4 The tool: recipes

| Task | Recipe | Cost |
|---|---|---|
| Build from preorder + inorder | dict of inorder positions; shared preorder iterator; bounds `[lo, hi)`; build left then right | `O(n)` |
| Build from postorder + inorder | the same, but read the postorder **backward** (root, then right subtree, then left) and build **right first** | `O(n)` |
| LCA in a binary tree | postorder: `None`/target → return it; both sides found → this node | `O(n)` |
| LCA in a BST | walk down: both smaller → go left; both larger → go right; otherwise here | `O(h)` |
| Distances / going up | parent map + BFS | `O(n)` |
| Path from root to a node | DFS carrying the path; stop when found | `O(n)` |

#### 3.5 Why the LCA recursion is correct

Each call returns: `None` if its subtree contains neither `p` nor `q`; the LCA if it contains both; otherwise whichever one it contains. By induction from the leaves: if both children return non-`None`, `p` and `q` are in different subtrees, so no deeper node contains both, and this node does. If only one side returns something, everything found is on that side, so passing it up is correct. A node equal to `p` or `q` is returned immediately: if the other is below it, it is the LCA; if not, the other is somewhere else and an ancestor will see both sides.

#### 3.6 What it costs

Building: `O(n)` with the position dict (`O(n²)` without it). LCA: `O(n)` in a general binary tree, `O(h)` in a BST. Distance-`k`: `O(n)` to build parents plus `O(n)` for BFS. Space: `O(n)` for maps, `O(h)` for recursion.

---

### Part B: Use the tool

#### 3.7 When to use which: three questions

1. **Am I given traversals and asked for the tree?** → root position splits (preorder/postorder for the root, inorder for the sides).
2. **Am I asked about the meeting point of two nodes?** → LCA (BST version if the tree is a BST).
3. **Do I need to move up, or measure distances between arbitrary nodes?** → a parent map (or LCA: `dist(p, q) = depth(p) + depth(q) − 2 · depth(lca)`).

**Words:** "construct", "from preorder and inorder", "serialize"; "lowest common ancestor", "closest shared", "merge base"; "distance `k`", "nodes at distance", "path between two nodes", "parent pointer".

#### 3.8 When NOT to use them

| Situation | Why | Use instead |
|---|---|---|
| Rebuild from preorder + postorder only | not unique in general | ask; or a full binary tree assumption |
| Values repeat in the inorder | the position dict is ambiguous | positions must be resolved differently (often not solvable) |
| Many LCA queries on a big tree | `O(n)` each | binary lifting / Euler tour (Book 7) |
| The tree is a BST | the general LCA ignores order | the BST walk, `O(h)` |

#### 3.9 Using positions (the key skill)

The same habit solves many construction problems:

> **"Where is the root in each input, and how does that split the rest?"**

| Input | Where the root is | How the rest splits |
|---|---|---|
| preorder + inorder | preorder: first | inorder: left part / right part |
| postorder + inorder | postorder: last | inorder: left / right |
| sorted array → balanced BST | the **middle** | left half / right half |
| preorder of a BST | first | the rest splits at the first value bigger than the root |
| a serialized string with `#` | the first token | recursion reads exactly the left subtree, then the right |

**Worked derivation: Convert Sorted Array to a height-balanced BST.**
1. *Balanced:* both sides should have about the same number of nodes → the root is the **middle** element.
2. *BST:* everything left of the middle is smaller; everything right is larger, which a sorted array gives for free.
3. Recurse on each half.

```python
def sorted_array_to_bst(nums):
    def build(lo, hi):                           # nums[lo:hi]
        if lo >= hi:
            return None
        mid = (lo + hi) // 2
        return TreeNode(nums[mid], build(lo, mid), build(mid + 1, hi))
    return build(0, len(nums))

b = sorted_array_to_bst([-10, -3, 0, 5, 9])
def inorder_vals(n):
    return [] if n is None else inorder_vals(n.left) + [n.val] + inorder_vals(n.right)
assert inorder_vals(b) == [-10, -3, 0, 5, 9]
assert b.val == 0
```

**Worked derivation: Build from postorder + inorder.** The postorder's **last** value is the root. Reading the postorder backward gives: root, then the **right** subtree (backward), then the left. So build the **right** child first.

```python
def build_from_post_in(inorder, postorder):
    pos = {v: i for i, v in enumerate(inorder)}
    nxt = iter(reversed(postorder))
    def build(lo, hi):
        if lo >= hi:
            return None
        val = next(nxt)
        node = TreeNode(val)
        node.right = build(pos[val] + 1, hi)     # RIGHT first when reading postorder backward
        node.left = build(lo, pos[val])
        return node
    return build(0, len(inorder))

assert level_order(build_from_post_in([9, 3, 15, 20, 7], [9, 15, 7, 20, 3])) == [[3], [9, 20], [15, 7]]
```

#### 3.10 The families

| Family | Example |
|---|---|
| **Construct from traversals** | pre+in, post+in, sorted array → BST, BST from preorder |
| **LCA** | binary tree, BST, with parent pointers, deepest leaves' LCA |
| **Paths between nodes** | path from root to node, path between two nodes, distance between two nodes |
| **Going up** | distance `k`, burning tree (time to burn from a node), parent map |
| **Flatten / restructure** | flatten to a linked list, connect siblings |

#### 3.11 Reductions

**LCA with parent pointers** = intersection of two linked lists (Book 3, Chapter 4): walk up from `p` and from `q`; switch to the other start when you reach the root.

**Distance between two nodes** = `depth(p) + depth(q) − 2 · depth(lca(p, q))`.

**Time to burn a tree from a node** = the largest BFS distance from that node in the parent-augmented graph.

---

### Part C: Practice

#### 3.12 Worked problems, with the thinking written out

##### Problem 1: LCA of a Binary Search Tree

**Think.** In a BST, everything in the left subtree is smaller and everything in the right is larger. If **both** values are smaller than the current node, the LCA is on the left; if both are larger, on the right; otherwise they **split here** (or one equals the node): this node is the LCA. No need to visit both sides.

```python
def lca_bst(root, p, q):
    node = root
    while node:
        if p.val < node.val and q.val < node.val:
            node = node.left
        elif p.val > node.val and q.val > node.val:
            node = node.right
        else:
            return node

bst = build_tree([6, 2, 8, 0, 4, 7, 9, None, None, 3, 5])
assert lca_bst(bst, find(bst, 2), find(bst, 8)).val == 6
assert lca_bst(bst, find(bst, 2), find(bst, 4)).val == 2
assert lca_bst(bst, find(bst, 3), find(bst, 5)).val == 4
```

##### Problem 2: Flatten a Binary Tree to a Linked List (preorder, in place)

**Restate.** Rearrange the tree so that each node's `right` points to the next node in preorder and every `left` is `None`.

**Think (reverse preorder).** If we visit nodes in **reverse** preorder (right, left, node), then each node's "next" in preorder is the node we visited **just before** it. Keep it in `prev`.

```python
def flatten(root):
    prev = None
    def go(node):
        nonlocal prev
        if node is None:
            return
        go(node.right)
        go(node.left)
        node.right, node.left = prev, None
        prev = node
    go(root)

f = build_tree([1, 2, 5, 3, 4, None, 6])
flatten(f)
out, cur = [], f
while cur:
    assert cur.left is None
    out.append(cur.val)
    cur = cur.right
assert out == [1, 2, 3, 4, 5, 6]
```

##### Problem 3: Construct a BST from Preorder

**Think.** The first value is the root. In a BST's preorder, all the left subtree's values (smaller than the root) come before all the right subtree's (larger). Carry down the **upper bound**: a node may take values from the preorder only while they are below its bound.

```python
def bst_from_preorder(preorder):
    i = 0
    def build(bound):
        nonlocal i
        if i == len(preorder) or preorder[i] > bound:
            return None
        node = TreeNode(preorder[i])
        i += 1
        node.left = build(node.val)              # the left subtree takes values below node.val
        node.right = build(bound)                # the right takes values up to the parent's bound
        return node
    return build(float("inf"))

assert level_order(bst_from_preorder([8, 5, 1, 7, 10, 12])) == [[8], [5, 10], [1, 7, 12]]
```

`O(n)`: each value is consumed exactly once.

##### Problem 4: Path between two nodes (as directions)

**Restate.** Return the shortest path from the node with value `s` to the node with value `t`, as a string of `U` (to the parent), `L` and `R`.

**Think.** The path goes up from `s` to the LCA, then down to `t`. Find the root-to-`s` and root-to-`t` direction strings; drop their **common prefix** (that is the part above the LCA); the rest of the `s` path becomes `U`s.

```python
def get_directions(root, s, t):
    def path(node, target, steps):
        if node is None:
            return False
        if node.val == target:
            return True
        steps.append("L")
        if path(node.left, target, steps):
            return True
        steps[-1] = "R"
        if path(node.right, target, steps):
            return True
        steps.pop()
        return False

    ps, pt = [], []
    path(root, s, ps)
    path(root, t, pt)
    i = 0
    while i < len(ps) and i < len(pt) and ps[i] == pt[i]:
        i += 1                                   # the shared prefix leads to the LCA
    return "U" * (len(ps) - i) + "".join(pt[i:])

d = build_tree([5, 1, 2, 3, None, 6, 4])
assert get_directions(d, 3, 6) == "UURL"
assert get_directions(build_tree([2, 1]), 2, 1) == "L"
```

##### Problem 5: Amount of Time for a Tree to Be Infected

**Restate.** Infection starts at the node with value `start` and spreads to neighbors (parent and children) each minute. How many minutes until all nodes are infected?

**Think.** Parent map + BFS; the answer is the number of BFS levels minus one.

```python
def amount_of_time(root, start):
    parent, stack, begin = {}, [root], None
    while stack:
        node = stack.pop()
        if node.val == start:
            begin = node
        for c in (node.left, node.right):
            if c:
                parent[c] = node
                stack.append(c)
    seen, frontier, minutes = {begin}, [begin], -1
    while frontier:
        minutes += 1
        nxt = []
        for node in frontier:
            for nb in (node.left, node.right, parent.get(node)):
                if nb and nb not in seen:
                    seen.add(nb)
                    nxt.append(nb)
        frontier = nxt
    return minutes

assert amount_of_time(build_tree([1, 5, 3, None, 4, 10, 6, 9, 2]), 3) == 4
assert amount_of_time(build_tree([1]), 1) == 0
```

#### 3.13 Variations: what changes in a new problem

| Variation | What changes |
|---|---|
| LCA when nodes may be missing | count found nodes; verify both |
| LCA of the deepest leaves | return `(depth, lca)` from each subtree |
| LCA with parent pointers | the two-pointer "switch lists" walk |
| Build from level order | a queue (Chapter 1, `build_tree`) |
| Build a max tree (root = maximum) | the root is the max; or a monotonic stack in `O(n)` |

```python
def lca_deepest_leaves(root):
    def f(node):                                 # (depth of the deepest leaf below, their LCA)
        if node is None:
            return 0, None
        ld, ll = f(node.left)
        rd, rl = f(node.right)
        if ld > rd:
            return ld + 1, ll
        if rd > ld:
            return rd + 1, rl
        return ld + 1, node                      # equal depths: the deepest leaves meet here
    return f(root)[1]

assert lca_deepest_leaves(build_tree([3, 5, 1, 6, 2, 0, 8, None, None, 7, 4])).val == 2
assert lca_deepest_leaves(build_tree([1])).val == 1
```

#### 3.14 Mistakes, with inputs that expose them

| Mistake | Failing input | What goes wrong |
|---|---|---|
| Searching the inorder each time | 10⁴ nodes | `O(n²)` |
| Building the right subtree first from preorder | Warm-up A | the subtrees receive each other's values |
| Slicing lists at each level | large inputs | `O(n²)` copying |
| Comparing nodes by value in LCA when values repeat | duplicate values | wrong node returned |
| BFS on the parent-augmented tree without `visited` | distance `k` | walks back and forth forever |
| Using the general LCA on a BST | any BST | correct but `O(n)` instead of `O(h)` |
| Pre + post order assumed unique | `[1, 2]` / `[2, 1]` | the child may be left or right |

#### 3.15 Logic-building drills

**D1. Rebuild** the tree from `preorder = [1, 2, 4, 5, 3, 6]`, `inorder = [4, 2, 5, 1, 3, 6]`.
**D2. LCA by hand.** In the tree of Step 2, find LCA(7, 8), LCA(6, 2), LCA(4, 4).
**D3. Spot the bug.**

```python
def lca_bad(root, p, q):
    if root is None:
        return None
    if root is p or root is q:
        return root
    left = lca_bad(root.left, p, q)
    right = lca_bad(root.right, p, q)
    return left or right
```

**D4. Rearrange** the construction:

```text
A.         node.right = build(mid + 1, hi)
B.     return build(0, len(inorder))
C.         val = next(nxt); node = TreeNode(val); mid = pos[val]
D.         if lo >= hi: return None
E.         node.left = build(lo, mid)
F.     def build(lo, hi):
G.         return node
H.     pos = {v: i for i, v in enumerate(inorder)}; nxt = iter(preorder)
I. def build_from_pre_in(preorder, inorder):
```

*Answers.* D1. Root 1; left (inorder `[4, 2, 5]`, preorder `[2, 4, 5]`) is 2 with children 4 and 5; right (inorder `[3, 6]`, preorder `[3, 6]`) is 3 with right child 6. D2. 3; 5; 4. D3. It never returns the current node when `p` and `q` are on **different** sides: it needs `if left and right: return root`. D4. I, H, F, D, C, E, A, G, B.

#### 3.16 Exercises with answers

**Easy.** (1) *Convert Sorted Array to BST* (done above; redo from memory).
**Medium.** (2) *Maximum Binary Tree* (root = the maximum; left and right from the parts). (3) *Lowest Common Ancestor III* (nodes have parent pointers).
**Hard.** (4) *Distance between two nodes* using the LCA formula.

```python
# 2
def construct_maximum_binary_tree(nums):
    def build(lo, hi):
        if lo >= hi:
            return None
        m = max(range(lo, hi), key=lambda i: nums[i])
        return TreeNode(nums[m], build(lo, m), build(m + 1, hi))
    return build(0, len(nums))
assert level_order(construct_maximum_binary_tree([3, 2, 1, 6, 0, 5])) == [[6], [3, 5], [2, 0], [1]]

# 3
class PNode:
    def __init__(self, val, parent=None):
        self.val, self.parent = val, parent

def lca_parent(p, q):
    a, b = p, q
    while a is not b:
        a = a.parent if a.parent else q          # switch starts, like list intersection
        b = b.parent if b.parent else p
    return a

r = PNode(3); x = PNode(5, r); y = PNode(1, r); z = PNode(4, x)
assert lca_parent(z, y) is r and lca_parent(z, x) is x

# 4
def node_distance(root, a, b):
    def depth(node, target, d):
        if node is None:
            return -1
        if node.val == target:
            return d
        left = depth(node.left, target, d + 1)
        return left if left != -1 else depth(node.right, target, d + 1)
    anc = lca(root, find(root, a), find(root, b))
    return depth(root, a, 0) + depth(root, b, 0) - 2 * depth(root, anc.val, 0)
assert node_distance(t, 7, 1) == 4                   # 7 → 2 → 5 → 3 → 1
assert node_distance(t, 6, 4) == 3
```

(3) is subtle: a pointer that reaches the root jumps to the **other** start. Both then walk the same total distance and meet at the LCA (exactly the linked-list intersection argument).

#### 3.17 Interview questions

**Q: How do you rebuild a tree from preorder and inorder?** The first preorder value is the root; its inorder position splits the left and right subtrees. Store inorder positions in a dict and consume the preorder with one index: `O(n)`.

**Q: How do you find the LCA in a binary tree?** Postorder: return the node if it is `p` or `q`; if both children return something, this node is the LCA; otherwise pass up the non-empty result.

**Q: And in a BST?** Walk down: both values smaller → left, both larger → right, else here. `O(h)`.

**Q: How do you find nodes at distance `k`?** Record parents in a map, then BFS `k` levels from the target with a visited set.

#### 3.18 The ladder: from basic to advanced

| Rung | Problem | New idea | The question that unlocks it |
|---|---|---|---|
| 1 | Sorted Array to BST | the middle is the root | "Which root keeps it balanced?" |
| 2 | LCA of a BST | compare both values with the node | "Are they on the same side?" |
| 3 | LCA of a Binary Tree | postorder: both sides found | "Where do they stop sharing a side?" |
| 4 | Build from Pre + In | root first, split by inorder | "Where is the root in each input?" |
| 5 | Build from Post + In | read backward, right first | "Which subtree comes first backward?" |
| 6 | BST from Preorder | carry the upper bound | "When does the left subtree end?" |
| 7 | Flatten to Linked List | reverse preorder with `prev` | "Who is my successor in preorder?" |
| 8 | Distance K | parent map + BFS | "How do I go up?" |
| 9 | Step-by-step Directions | paths + common prefix | "Where does the path turn around?" |
| 10 | LCA of Deepest Leaves | return `(depth, lca)` | "What must a subtree report?" |

#### 3.19 Pattern card and problem list

| Part | Content |
|---|---|
| **Signal** | construct from traversals; lowest common ancestor; distance between nodes; go up |
| **Idea** | the root's position splits inputs; LCA = where two nodes stop sharing a side; parents make a graph |
| **Template** | `pos` dict + shared iterator + bounds; postorder LCA; parent map + BFS |
| **Invariant** | `build(lo, hi)` consumes exactly the preorder of `inorder[lo:hi]` |
| **Traps** | `O(n²)` searching; build order; no visited set; BST vs general LCA |

| Problem | Difficulty | Hint 1 | Hint 2 |
|---|---|---|---|
| Construct from Preorder and Inorder | medium | root first | dict of positions |
| LCA of a Binary Tree | medium | postorder | both sides found |
| LCA of a BST | medium | compare values | `O(h)` |
| All Nodes Distance K | medium | parent map | BFS |
| Flatten Binary Tree | medium | reverse preorder | `prev` |
| Serialize and Deserialize BST | medium | preorder + bounds | no `#` needed |

#### 3.20 Recall quiz (close the book)

1. Where is the root in a preorder? In a postorder? What does the inorder tell you about it?
2. Why build the left subtree before the right when reading a preorder?
3. Write the general LCA from memory and explain each return.
4. How does the BST LCA differ, and what does it cost?
5. How do you make "go up" possible in a tree?
6. Give the distance formula using the LCA.

#### 3.21 Recap

- **Construct:** the first preorder (or last postorder) value is the root; its inorder position splits the subtrees. Use a position dict and a shared iterator: `O(n)`.
- **LCA:** postorder; a node is the LCA when `p` and `q` are found on different sides (or it is one of them). In a BST, walk down by comparing values: `O(h)`.
- **Going up:** record parents; the tree becomes a graph; BFS for distances.

---

## Chapter 4: Binary search trees

**How to read this chapter.** A binary search tree (BST) is binary search (Book 3, Chapter 6) turned into a shape. **Part A** builds it from the guessing game, proves that its **inorder walk is sorted**, and shows why every operation follows **one path** from the root. **Part B** teaches the two ways to use a BST: **walk one path** (search, insert, floor/ceiling, LCA, successor) or **walk in order** (validate, `k`-th smallest, two-sum, range sums). **Part C** is practice, including deletion, the hardest basic operation.

---

### Part A: Understand the tool

#### 4.1 What problem does this solve?

A sorted array answers "is `x` present?" and "what is the next value after `x`?" in `O(log n)` with binary search, but **inserting** keeps the array sorted only by shifting items: `O(n)`. A hash set inserts in `O(1)` but knows nothing about order.

A **BST** keeps the order **and** allows inserting and deleting by changing a few arrows. When the tree is balanced, every operation costs `O(log n)`.

**The rule:** for every node, all values in its **left** subtree are **smaller** and all values in its **right** subtree are **larger**.

In one sentence: *a BST stores sorted data as a tree; every question is answered by following one path down, going left for smaller and right for larger.*

#### 4.2 Try it first

Fifteen minutes, with a pencil.

> **Warm-up A.** Insert `8, 3, 10, 1, 6, 14, 4, 7, 13` one by one into an empty BST (each new value walks down from the root: smaller → left, larger → right, until it finds an empty spot). Draw the result. Then write its **inorder** traversal. What do you notice?
>
> **Warm-up B.** Is this a valid BST? Root `5`, left child `1`, right child `4`, and `4` has children `3` and `6`. Every node is bigger than its left child and smaller than its right child... Check again.

#### 4.3 Building the idea from nothing

```python
from collections import deque

class TreeNode:
    def __init__(self, val=0, left=None, right=None):
        self.val, self.left, self.right = val, left, right

def build_tree(values):
    if not values or values[0] is None:
        return None
    root = TreeNode(values[0])
    queue, i = deque([root]), 1
    while queue and i < len(values):
        node = queue.popleft()
        if i < len(values) and values[i] is not None:
            node.left = TreeNode(values[i]); queue.append(node.left)
        i += 1
        if i < len(values) and values[i] is not None:
            node.right = TreeNode(values[i]); queue.append(node.right)
        i += 1
    return root

def inorder(node):
    return [] if node is None else inorder(node.left) + [node.val] + inorder(node.right)
```

##### Step 1: From the guessing game to a tree

In binary search over `1..15`, the first guess is always `8`. If "lower", the next guess is `4`; if "higher", `12`. Draw every possible sequence of guesses as a tree: `8` at the top, `4` and `12` below it, and so on. That tree is a BST: each guess splits the remaining range into "smaller" (left) and "larger" (right).

##### Step 2: Insert (Warm-up A)

To insert a value, walk down as if searching for it. When you fall off the tree (`None`), that is where it goes.

```python
def insert(root, val):
    if root is None:
        return TreeNode(val)
    if val < root.val:
        root.left = insert(root.left, val)
    elif val > root.val:
        root.right = insert(root.right, val)
    return root                                  # equal values are ignored here

root = None
for v in (8, 3, 10, 1, 6, 14, 4, 7, 13):
    root = insert(root, v)
assert inorder(root) == [1, 3, 4, 6, 7, 8, 10, 13, 14]
```

```text
            8
          /   \
         3     10
        / \      \
       1   6      14
          / \    /
         4   7  13
```

**◆ Cover this. Why is the inorder sorted?** Inorder visits *left subtree, node, right subtree*. Everything in the left subtree is smaller than the node and everything in the right is larger. By induction, each subtree's inorder is sorted, so the whole sequence is sorted.

##### Step 3: Search follows one path

To find `6`: at `8`, `6 < 8`, go left; at `3`, `6 > 3`, go right; found. Each step **throws away a whole subtree**, exactly like discarding half the range in binary search.

```python
def search(root, val):
    node = root
    while node and node.val != val:
        node = node.left if val < node.val else node.right
    return node

assert search(root, 6).val == 6
assert search(root, 5) is None
```

##### Step 4: Balanced or not

The path length is the **height**. Insert `1, 2, 3, 4, 5` in increasing order and every value goes right: the tree is a "stick" of height 5, and searching is `O(n)`. Inserting the same values in a good order (`3, 1, 4, 2, 5`) gives height 3.

| Tree shape | Height | Search, insert, delete |
|---|---|---|
| balanced (bushy) | about `log₂ n` | `O(log n)` |
| a stick (sorted input) | `n` | `O(n)` |

Self-balancing trees (AVL, red-black) rotate nodes to keep the height `O(log n)`. Interviews rarely ask you to implement them, but you should know they exist and that library sorted maps use them. In Python, the third-party `sortedcontainers.SortedList` gives the same guarantees.

##### Step 5: Valid BST (Warm-up B)

Root `5`, left `1`, right `4` with children `3` and `6`. Each node is larger than its left child and smaller than its right child, but `3` is in the **right subtree of 5**, so it must be **greater than 5**. It is not. **Not a valid BST.**

**◆ Cover this. What does each node really need to be checked against?** Not just its parent: **every ancestor** sets a bound. Going left from a node sets an **upper** bound; going right sets a **lower** bound. Carry both bounds down (Chapter 2's "carry down").

```python
def is_valid_bst(root):
    def ok(node, lo, hi):                        # every value here must lie strictly in (lo, hi)
        if node is None:
            return True
        if not lo < node.val < hi:
            return False
        return ok(node.left, lo, node.val) and ok(node.right, node.val, hi)
    return ok(root, float("-inf"), float("inf"))

assert is_valid_bst(root) is True
assert is_valid_bst(build_tree([5, 1, 4, None, None, 3, 6])) is False
assert is_valid_bst(build_tree([2, 2, 2])) is False       # duplicates are not allowed here
```

> **The idea in plain words.** A BST is sorted data in tree form. Every question either follows one path (comparing with the node at each step) or walks the tree in order (getting the values sorted).

**One picture.** A library with signposts at every corner: "A–M to the left, N–Z to the right". You never walk down an aisle that cannot contain your book.

#### 4.4 The tool: one-path operations and in-order operations

**One-path operations** (`O(h)`): search, insert, delete, minimum (go left until you cannot), maximum, floor (the largest value `<= x`), ceiling, LCA (Chapter 3), successor.

```python
def floor_bst(root, x):
    best, node = None, root
    while node:
        if node.val == x:
            return x
        if node.val < x:
            best = node.val                      # a candidate; maybe a bigger one exists to the right
            node = node.right
        else:
            node = node.left
    return best

def ceiling_bst(root, x):
    best, node = None, root
    while node:
        if node.val == x:
            return x
        if node.val > x:
            best = node.val
            node = node.left
        else:
            node = node.right
    return best

assert floor_bst(root, 5) == 4 and floor_bst(root, 0) is None
assert ceiling_bst(root, 5) == 6 and ceiling_bst(root, 15) is None
```

**In-order operations** (`O(n)`, or `O(h + k)` when you stop early): validate, `k`-th smallest, convert to a sorted list, two-sum, range sum, find two swapped nodes.

```python
def kth_smallest(root, k):
    stack, node = [], root
    while stack or node:
        while node:
            stack.append(node)
            node = node.left
        node = stack.pop()
        k -= 1
        if k == 0:
            return node.val                      # stop early: O(h + k)
        node = node.right

assert kth_smallest(root, 1) == 1 and kth_smallest(root, 4) == 6
```

#### 4.5 Why it is correct

**One path:** at each node, the BST rule guarantees that the target (or the insertion spot) cannot be in the discarded subtree. **In order:** the inorder sequence is sorted (Step 2), so anything you can do on a sorted array by scanning, you can do with an inorder walk.

**Validation with bounds:** a node's value must be greater than every ancestor it lies to the right of, and smaller than every ancestor it lies to the left of. The tightest such ancestors are exactly the `lo` and `hi` passed down.

#### 4.6 What it costs

| Operation | Balanced | Worst (a stick) |
|---|---|---|
| search / insert / delete / min / floor | `O(log n)` | `O(n)` |
| inorder walk | `O(n)` | `O(n)` |
| `k`-th smallest (stop early) | `O(log n + k)` | `O(n)` |
| space for recursion | `O(log n)` | `O(n)` |

---

### Part B: Use the tool

#### 4.7 When to use it: three questions

1. **Is the input a BST** (the problem says so), and can I use the ordering to **skip** subtrees?
2. **Do I need values in sorted order** (`k`-th smallest, validate, merge two BSTs, closest value)? → inorder.
3. **Do I need a dynamic sorted collection** (insertions and "next larger" queries mixed)? → a balanced BST or `SortedList`.

**Words:** "binary search tree", "BST", "valid BST", "k-th smallest", "inorder successor", "closest value", "floor", "ceiling", "range sum of BST", "trim", "delete a node", "convert sorted array/list to BST".

#### 4.8 When NOT to use it

| Situation | Why | Use instead |
|---|---|---|
| The tree is **not** a BST | the ordering rule is false | general tree techniques (Chapters 1–3) |
| Only membership tests | ordering is unused | a hash set |
| Only the min or max repeatedly | a full ordering is more than needed | a heap (Chapter 5) |
| A static sorted list | no insertions | a sorted array + `bisect` |

#### 4.9 One path or in order? (the key skill)

> **"Does the question depend on one value's position (one path), or on the sorted sequence as a whole (in order)?"**

| Question | Kind | Why |
|---|---|---|
| Is `x` present? Insert `x`. Delete `x`. | one path | compare with each node |
| The closest value to `x` | one path | track the best on the way down |
| Inorder successor of a node | one path | the smallest value larger than it |
| LCA of two nodes | one path | split point of the two values |
| `k`-th smallest | in order | the `k`-th item of the sorted sequence |
| Validate | bounds (one path per node) or in order (strictly increasing) | both work |
| Two values summing to `k` | in order (two pointers on the sorted list) or a set | |
| Range sum `[lo, hi]` | in order **with pruning** | skip subtrees entirely outside the range |
| Recover two swapped nodes | in order | find where the sorted order breaks |

**Worked derivation: Range Sum of BST.** *Sum the values in `[low, high]`.*
1. *Plain traversal:* visit everything, `O(n)`.
2. *Pruning:* at a node with value `< low`, its **left** subtree is even smaller: skip it, go only right. With value `> high`, skip the right subtree.

```python
def range_sum_bst(node, low, high):
    if node is None:
        return 0
    if node.val < low:
        return range_sum_bst(node.right, low, high)      # the whole left subtree is too small
    if node.val > high:
        return range_sum_bst(node.left, low, high)
    return node.val + range_sum_bst(node.left, low, high) + range_sum_bst(node.right, low, high)

assert range_sum_bst(build_tree([10, 5, 15, 3, 7, None, 18]), 7, 15) == 32
assert range_sum_bst(build_tree([10, 5, 15, 3, 7, 13, 18, 1, None, 6]), 6, 10) == 23
```

**Worked derivation: Inorder Successor.** *The next larger value after node `p`.*
1. *If `p` has a right subtree,* the successor is the **leftmost** node of that subtree.
2. *Otherwise,* it is the lowest ancestor for which `p` is in the **left** subtree. Walking down from the root, every time you go **left**, that node is a candidate (it is larger than `p`); keep the last one.
3. Both cases fit one loop: walk from the root; when `node.val > p.val`, record it and go left; else go right.

```python
def inorder_successor(root, p):
    best, node = None, root
    while node:
        if node.val > p.val:
            best = node                          # larger than p: a candidate; try for a smaller one
            node = node.left
        else:
            node = node.right
    return best

assert inorder_successor(root, search(root, 7)).val == 8
assert inorder_successor(root, search(root, 4)).val == 6
assert inorder_successor(root, search(root, 14)) is None
```

#### 4.10 The families

| Family | Example |
|---|---|
| **Walk one path** | search, insert, floor, ceiling, closest value, successor, LCA |
| **Bounds carried down** | validate, BST from preorder, trim |
| **Inorder walk** | `k`-th smallest, convert to sorted list/DLL, minimum difference, recover swapped |
| **Inorder with pruning** | range sum, count nodes in range |
| **Two pointers on two inorder iterators** | two-sum in a BST, merge two BSTs |
| **Structural edits** | delete a node, trim to a range, balance a BST |

#### 4.11 Reductions

**Two Sum in a BST** = Two Sum II on the sorted inorder list (Book 2, Chapter 4). In `O(h)` extra space, use two iterators: one walking inorder forward, one backward.

**Balance a BST** = inorder to a sorted list, then "sorted array to BST" (Chapter 3).

**Minimum absolute difference in a BST** = minimum difference between neighbors in the sorted inorder.

---

### Part C: Practice

#### 4.12 Worked problems, with the thinking written out

##### Problem 1: Delete a Node in a BST

**Think.** Find the node (one path). Three cases:

1. **No children:** remove it (return `None` to the parent).
2. **One child:** replace it with that child.
3. **Two children:** it must be replaced by a value that keeps the order: its **successor** (the smallest value in its right subtree). Copy the successor's value into the node, then delete the successor from the right subtree (it has no left child, so that deletion is case 1 or 2).

```python
def delete_node(root, key):
    if root is None:
        return None
    if key < root.val:
        root.left = delete_node(root.left, key)
    elif key > root.val:
        root.right = delete_node(root.right, key)
    else:
        if root.left is None:
            return root.right                    # cases 1 and 2
        if root.right is None:
            return root.left
        succ = root.right
        while succ.left:
            succ = succ.left                     # the smallest value in the right subtree
        root.val = succ.val
        root.right = delete_node(root.right, succ.val)
    return root

t = None
for v in (5, 3, 6, 2, 4, 7):
    t = insert(t, v)
t = delete_node(t, 3)
assert inorder(t) == [2, 4, 5, 6, 7] and is_valid_bst(t)
t = delete_node(t, 5)
assert inorder(t) == [2, 4, 6, 7] and t.val == 6 and is_valid_bst(t)
assert delete_node(TreeNode(1), 1) is None
```

```text
delete 3 (two children: 2 and 4):        delete 5 (two children):
     5                5                    5             6
    / \              / \                  / \           / \
   3   6     →      4   6                4   6    →    4   7
  / \   \          /     \              /     \       /
 2   4   7        2       7            2       7     2
successor of 3 is 4                   successor of 5 is 6
```

##### Problem 2: Validate with the inorder method

**Think.** A BST's inorder is **strictly increasing**. Walk inorder and check each value against the previous one.

```python
def is_valid_bst_inorder(root):
    prev, stack, node = float("-inf"), [], root
    while stack or node:
        while node:
            stack.append(node)
            node = node.left
        node = stack.pop()
        if node.val <= prev:
            return False
        prev = node.val
        node = node.right
    return True

assert is_valid_bst_inorder(root) is True
assert is_valid_bst_inorder(build_tree([5, 1, 4, None, None, 3, 6])) is False
```

##### Problem 3: Two Sum IV in a BST

**Think.** Simplest: a set while traversing (Book 2, Chapter 2): `O(n)` time and space. Using the order: two inorder iterators (forward and backward) and the two-pointer squeeze.

```python
def find_target(root, k):
    def forward(node):
        if node:
            yield from forward(node.left)
            yield node.val
            yield from forward(node.right)

    def backward(node):
        if node:
            yield from backward(node.right)
            yield node.val
            yield from backward(node.left)

    lo_it, hi_it = forward(root), backward(root)
    lo, hi = next(lo_it, None), next(hi_it, None)
    while lo is not None and hi is not None and lo < hi:
        s = lo + hi
        if s == k:
            return True
        if s < k:
            lo = next(lo_it)
        else:
            hi = next(hi_it)
    return False

bst = build_tree([5, 3, 6, 2, 4, None, 7])
assert find_target(bst, 9) is True and find_target(bst, 28) is False
```

(The generators use `O(h)` stack space at a time, not `O(n)`.)

##### Problem 4: Recover a BST (two nodes were swapped)

**Think.** In the inorder sequence, swapping two values creates **one or two "drops"** (places where a value is smaller than the previous one). The first wrong node is the **larger** value at the first drop; the second is the **smaller** value at the last drop. Swap them back.

```text
sorted:   1 2 3 4 5
swap 2,4: 1 4 3 2 5      drops: 4→3 and 3→2 → first = 4, second = 2
swap 3,4: 1 2 4 3 5      one drop: 4→3 → first = 4, second = 3
```

```python
def recover_tree(root):
    first = second = prev = None
    stack, node = [], root
    while stack or node:
        while node:
            stack.append(node)
            node = node.left
        node = stack.pop()
        if prev and prev.val > node.val:         # a drop
            if first is None:
                first = prev
            second = node
        prev = node
        node = node.right
    first.val, second.val = second.val, first.val

r = build_tree([3, 1, 4, None, None, 2])         # 2 and 3 were swapped
recover_tree(r)
assert inorder(r) == [1, 2, 3, 4]
```

##### Problem 5: Closest value in a BST

```python
def closest_value(root, target):
    best, node = root.val, root
    while node:
        if abs(node.val - target) < abs(best - target):
            best = node.val
        node = node.left if target < node.val else node.right
    return best

assert closest_value(build_tree([4, 2, 5, 1, 3]), 3.714286) == 4
assert closest_value(build_tree([1]), 4.4) == 1
```

##### Problem 6: Trim a BST to `[low, high]`

**Think.** A node below `low` is removed along with its whole left subtree: return the trimmed **right** subtree. A node above `high`: return the trimmed left subtree. Otherwise keep the node and trim both children.

```python
def trim_bst(node, low, high):
    if node is None:
        return None
    if node.val < low:
        return trim_bst(node.right, low, high)
    if node.val > high:
        return trim_bst(node.left, low, high)
    node.left = trim_bst(node.left, low, high)
    node.right = trim_bst(node.right, low, high)
    return node

assert inorder(trim_bst(build_tree([3, 0, 4, None, 2, None, None, 1]), 1, 3)) == [1, 2, 3]
```

#### 4.13 Variations: what changes in a new problem

| Variation | What changes |
|---|---|
| Duplicates allowed (`<=` on the left) | adjust comparisons and bounds |
| `k`-th largest | reverse inorder (right, node, left) |
| BST iterator (`next`, `has_next`) | the iterative inorder stack, one step per call |
| Count nodes in a range | range sum with `1` instead of `node.val` |
| Convert BST to a greater-sum tree | reverse inorder, carrying a running sum |
| Predecessor | the mirror of the successor |

```python
class BSTIterator:
    def __init__(self, root):
        self.stack = []
        self._push_left(root)

    def _push_left(self, node):
        while node:
            self.stack.append(node)
            node = node.left

    def next(self):
        node = self.stack.pop()
        self._push_left(node.right)
        return node.val

    def has_next(self):
        return bool(self.stack)

it = BSTIterator(build_tree([7, 3, 15, None, None, 9, 20]))
assert [it.next() for _ in range(5)] == [3, 7, 9, 15, 20] and not it.has_next()

def bst_to_gst(root):
    running = 0
    def go(node):
        nonlocal running
        if node:
            go(node.right)
            running += node.val
            node.val = running
            go(node.left)
    go(root)
    return root

assert inorder(bst_to_gst(build_tree([4, 1, 6, 0, 2, 5, 7]))) == [25, 25, 24, 22, 18, 13, 7]
# values 0 1 2 4 5 6 7; each becomes itself plus everything larger: 7, 6+7=13, 5+13=18, ...
```

`next()` is amortized `O(1)`: each node is pushed and popped once over the whole iteration.

#### 4.14 Mistakes, with inputs that expose them

| Mistake | Failing input | What goes wrong |
|---|---|---|
| Validating only against the parent | `[5, 1, 4, None, None, 3, 6]` | accepts an invalid BST |
| Using `<=`/`>=` inconsistently with duplicates | `[2, 2, 2]` | accepts duplicates when they are not allowed |
| Bounds starting at 0 or a fixed number | negative values | rejects a valid BST |
| Visiting both subtrees in a one-path problem | search | `O(n)` instead of `O(h)` |
| Deleting a two-child node by attaching subtrees carelessly | delete 3 in the example | breaks the order |
| Forgetting that sorted insertions make a stick | inserting `1..10⁴` | `O(n)` operations and deep recursion |
| Not pruning in range sum | large tree, narrow range | visits everything |

#### 4.15 Logic-building drills

**D1. Insert** `50, 30, 70, 20, 40, 60, 80` and draw the tree. Delete `50`. Draw it again.
**D2. One path or in order?** (a) "the second smallest value"; (b) "does `x` exist?"; (c) "the minimum difference between any two values"; (d) "the largest value `<= x`".
**D3. Spot the bug.**

```python
def is_bst_bad(node):
    if node is None:
        return True
    if node.left and node.left.val >= node.val:
        return False
    if node.right and node.right.val <= node.val:
        return False
    return is_bst_bad(node.left) and is_bst_bad(node.right)
```

**D4. Rearrange** `kth_smallest`:

```text
A.         node = node.right
B.         node = stack.pop()
C.     while stack or node:
D.             node = node.left
E.         if k == 0: return node.val
F.         while node:
G.             stack.append(node)
H.         k -= 1
I.     stack, node = [], root
J. def kth_smallest(root, k):
```

*Answers.* D1. `50` root; `30` (children 20, 40), `70` (children 60, 80). Deleting `50`: its successor is `60`; the root becomes `60`; `70` keeps `80` as its right child and has no left child. D2. (a) in order (`k = 2`); (b) one path; (c) in order (neighbors); (d) one path (floor). D3. It checks only parent-child pairs: `[5, 1, 4, None, None, 3, 6]` passes, though `3` is in 5's right subtree. D4. J, I, C, F, G, D, B, H, E, A.

#### 4.16 Exercises with answers

**Easy.** (1) *Search in a BST.* (2) *Minimum Absolute Difference in BST.*
**Medium.** (3) *Insert into a BST* (iterative). (4) *Kth Smallest* with frequent inserts (discuss: store subtree sizes in each node).
**Hard.** (5) *Count of Smaller Numbers After Self* with a BST that stores left-subtree sizes (compare with merge sort, Book 3).

```python
# 2
def min_diff_in_bst(root):
    vals = inorder(root)
    return min(b - a for a, b in zip(vals, vals[1:]))
assert min_diff_in_bst(build_tree([4, 2, 6, 1, 3])) == 1

# 3
def insert_iter(root, val):
    new = TreeNode(val)
    if root is None:
        return new
    node = root
    while True:
        if val < node.val:
            if node.left is None:
                node.left = new
                return root
            node = node.left
        else:
            if node.right is None:
                node.right = new
                return root
            node = node.right
t = insert_iter(build_tree([4, 2, 7, 1, 3]), 5)
assert inorder(t) == [1, 2, 3, 4, 5, 7]

# 5: insert from the right; each node counts how many values went to its left
class CNode:
    def __init__(self, val):
        self.val, self.left, self.right, self.left_count = val, None, None, 0

def count_smaller_bst(nums):
    root, out = None, []
    for x in reversed(nums):
        if root is None:
            root = CNode(x)
            out.append(0)
            continue
        node, smaller = root, 0
        while True:
            if x <= node.val:
                node.left_count += 1
                if node.left is None:
                    node.left = CNode(x); break
                node = node.left
            else:
                smaller += node.left_count + 1   # everything on the left, plus this node
                if node.right is None:
                    node.right = CNode(x); break
                node = node.right
        out.append(smaller)
    return out[::-1]
assert count_smaller_bst([5, 2, 6, 1]) == [2, 1, 1, 0]
```

(4) Store in each node the size of its left subtree. To find the `k`-th smallest, compare `k` with `left_size + 1` at each node and go left or right: `O(h)` per query, and inserts update sizes along one path.

#### 4.17 Interview questions

**Q: What is a BST and why is its inorder sorted?** Every left-subtree value is smaller and every right-subtree value is larger than the node; inorder visits left, node, right, so by induction it is sorted.

**Q: What is the cost of BST operations?** `O(h)`: `O(log n)` if balanced, `O(n)` if it degenerates (sorted inserts). Self-balancing trees keep `h = O(log n)`.

**Q: How do you validate a BST?** Carry `(low, high)` bounds down, or check that the inorder is strictly increasing.

**Q: How do you delete a node with two children?** Replace its value with its inorder successor (leftmost in the right subtree), then delete the successor.

**Q: BST vs hash set?** A hash set: `O(1)` membership, no order. A balanced BST: `O(log n)` operations with order (floor, ceiling, range, `k`-th).

#### 4.18 The ladder: from basic to advanced

| Rung | Problem | New idea | The question that unlocks it |
|---|---|---|---|
| 1 | Search in a BST | one path | "Which side can contain it?" |
| 2 | Insert into a BST | fall off the tree | "Where would a search end?" |
| 3 | Validate BST | bounds from all ancestors | "Who constrains this node?" |
| 4 | Kth Smallest | inorder, stop early | "What order gives sorted values?" |
| 5 | Range Sum of BST | prune subtrees | "Can this whole subtree be skipped?" |
| 6 | Closest / Floor / Ceiling | best candidate on the path | "Is this node a candidate?" |
| 7 | Inorder Successor | last left turn | "Who is the next larger value?" |
| 8 | Delete Node | three cases, successor | "What keeps the order?" |
| 9 | Recover BST | drops in the inorder | "Where does the sorted order break?" |
| 10 | Count Smaller After Self (BST) | augmented nodes | "What extra fact must each node store?" |

#### 4.19 Pattern card and problem list

| Part | Content |
|---|---|
| **Signal** | "BST"; sorted order; k-th; floor/ceiling; successor; dynamic sorted data |
| **Idea** | left < node < right: one path for single values, inorder for the sorted sequence |
| **Template** | `while node: node = node.left if x < node.val else node.right` |
| **Invariant** | every node lies strictly between its tightest ancestor bounds |
| **Traps** | parent-only validation; duplicates; no pruning; degenerate height |

| Problem | Difficulty | Hint 1 | Hint 2 |
|---|---|---|---|
| Validate BST | medium | bounds | or strictly increasing inorder |
| Kth Smallest in BST | medium | iterative inorder | stop at `k` |
| LCA of BST | medium | compare both values | Chapter 3 |
| Delete Node in BST | medium | successor | three cases |
| BST Iterator | medium | left spine stack | amortized `O(1)` |
| Recover BST | medium | inorder drops | first larger, last smaller |

#### 4.20 Recall quiz (close the book)

1. State the BST rule and prove that the inorder is sorted.
2. Why is a BST of sorted insertions slow?
3. Why does validation need bounds from all ancestors?
4. Name three one-path operations and three in-order operations.
5. Explain the three cases of deletion.
6. How does the successor loop work without parent pointers?

#### 4.21 Recap

- **BST:** left < node < right for every node. **Inorder is sorted.** Operations follow **one path**: `O(h)`, which is `O(log n)` when balanced and `O(n)` for a stick.
- **One path:** search, insert, delete, floor, ceiling, closest, successor, LCA. **In order:** validate, `k`-th, minimum difference, recover, two-sum. **Prune** with the ordering whenever a whole subtree is out of range.
- Validate with **bounds carried down**. Delete a two-child node via its **successor**.

---

## Chapter 5: Heaps and priority queues

**How to read this chapter.** **Part A** builds a heap from a simple wish ("give me the smallest item, fast, even while items keep arriving"), shows how a heap is just a **list** with a parent-child rule, and explains why push and pop are `O(log n)`. **Part B** teaches the four uses that cover almost every heap problem: **top `k`** (keep a heap of size `k`), **`k`-way merge** (a heap of current fronts), **two heaps** (a running median), and **scheduling** (always take the most urgent next). **Part C** is practice. The hardest part is not the heap; it is choosing **what to store in it** and whether it should be a min-heap or a max-heap.

---

### Part A: Understand the tool

#### 5.1 What problem does this solve?

You often need **the smallest (or largest) item, again and again, while the collection changes**:

- An emergency room always treats the most urgent patient next, while new patients arrive.
- Dijkstra's shortest paths always expands the nearest unvisited node (Book 5).
- "The `k` largest numbers in a stream of a billion."
- "Merge 1,000 sorted files."

| Structure | Get the min | Add an item | Remove the min |
|---|---|---|---|
| unsorted list | `O(n)` scan | `O(1)` | `O(n)` |
| sorted list | `O(1)` | `O(n)` (shift) | `O(1)` from the end / `O(n)` from the front |
| **heap** | **`O(1)`** | **`O(log n)`** | **`O(log n)`** |

A **heap** gives up on keeping everything sorted. It keeps just enough order to always know the minimum, and that small amount of order is cheap to repair.

In one sentence: *a heap always keeps its smallest item on top; adding or removing an item repairs the order along one path, in `O(log n)`.*

#### 5.2 Try it first

Fifteen minutes, with a pencil.

> **Warm-up A.** Numbers arrive one at a time: `5, 3, 8, 1, 9, 2`. After each arrival, what are the **3 largest** so far? Which structure would let you answer after every arrival without re-sorting everything?
>
> **Warm-up B.** Three sorted lists: `[1, 4, 7]`, `[2, 5, 8]`, `[3, 6, 9]`. Merge them into one sorted list, looking only at the **first** remaining item of each list. At each step, which item comes next, and how do you find it quickly?

#### 5.3 Building the idea from nothing

##### Step 1: The heap rule

A **min-heap** is a binary tree where **every parent is `<=` its children**. That is all. Nothing is said about left versus right, or about cousins. So the root is the minimum, but the rest is only partly ordered.

```text
             1
          /     \
         3       2
        / \     /
       5   9   8
```

Here `1 <= 3, 2`; `3 <= 5, 9`; `2 <= 8`. Valid. (`3` and `2` are not in order with each other, and that is fine.)

##### Step 2: A heap is a list

A heap is always a **complete** tree: every level is full except possibly the last, which fills from the left. So it fits in a list with no gaps, level by level:

```text
index:   0  1  2  3  4  5
value:   1  3  2  5  9  8

parent of i:       (i - 1) // 2
children of i:     2i + 1 and 2i + 2
```

No node objects, no pointers: just index arithmetic. This is why Python's `heapq` works on a plain list.

##### Step 3: Push: add at the end, then **sift up**

To add `0`: put it at the end (index 6, the next free spot, a child of index 2). It may be smaller than its parent, breaking the rule. **Swap it with its parent** while it is smaller. It rises along **one path**: at most `log₂ n` swaps.

```text
add 0 at index 6:    [1, 3, 2, 5, 9, 8, 0]     parent of 6 is 2 (value 2): 0 < 2, swap
                     [1, 3, 0, 5, 9, 8, 2]     parent of 2 is 0 (value 1): 0 < 1, swap
                     [0, 3, 1, 5, 9, 8, 2]     at the root: stop
```

##### Step 4: Pop: take the root, move the last item up, then **sift down**

The minimum is at index 0. Remove it by moving the **last** item to the root (the list stays gap-free), then **swap it with its smaller child** while it is larger than that child.

```text
pop from [0, 3, 1, 5, 9, 8, 2]:
take 0; move the last (2) to the root:   [2, 3, 1, 5, 9, 8]
children of 0: 3 and 1 → smaller is 1:   2 > 1, swap → [1, 3, 2, 5, 9, 8]
children of 2: index 5 (8):              2 < 8, stop
```

**◆ Cover this. Why swap with the *smaller* child?** The new parent must be `<=` **both** children. If you swapped with the larger one, the larger would become the parent of the smaller one: the rule breaks.

Both repairs walk one root-to-leaf path: **`O(log n)`**.

##### Step 5: Python's `heapq`

```python
import heapq

h = []
for x in (5, 3, 8, 1, 9, 2):
    heapq.heappush(h, x)                         # O(log n)
assert h[0] == 1                                 # peek at the minimum: O(1)
assert heapq.heappop(h) == 1                     # O(log n)
assert heapq.heappop(h) == 2

data = [5, 3, 8, 1]
heapq.heapify(data)                              # turn a list into a heap in O(n)
assert data[0] == 1

assert heapq.nlargest(3, [5, 3, 8, 1, 9, 2]) == [9, 8, 5]
assert heapq.nsmallest(2, [5, 3, 8, 1, 9, 2]) == [1, 2]
```

**Python has only a min-heap.** For a max-heap, push **negated** values (`-x`) and negate again when you pop.

```python
mx = []
for x in (5, 3, 8):
    heapq.heappush(mx, -x)
assert -mx[0] == 8 and -heapq.heappop(mx) == 8
```

**Tuples** are compared element by element, so `(priority, item)` sorts by priority. If two priorities tie, Python compares the items; if they cannot be compared (for example, two node objects), it crashes. Add a **counter** as a tie-breaker: `(priority, count, item)`.

```python
from itertools import count

class Task:
    pass

tie = count()
pq = []
heapq.heappush(pq, (2, next(tie), Task()))
heapq.heappush(pq, (2, next(tie), Task()))      # same priority: the counter breaks the tie
assert len(pq) == 2
```

> **The idea in plain words.** A heap is a list where each parent is no bigger than its children. The minimum is always at index 0. Adding or removing repairs the rule along one path.

**One picture.** An emergency room. The most urgent patient is always seen next. New patients slot into the queue by urgency, but nobody bothers to sort everyone else.

#### 5.4 The tool: the four uses

| Use | Heap holds | Size | Example |
|---|---|---|---|
| **Top `k`** | the best `k` seen so far, with the **worst of them** on top | `k` | k largest, k closest, k most frequent |
| **`k`-way merge** | the current front of each list | `k` | merge `k` sorted lists, smallest range |
| **Two heaps** | the lower half (max-heap) and the upper half (min-heap) | `n` | running median |
| **Scheduling / greedy** | the available candidates by priority | varies | task scheduler, meeting rooms, IPO, Dijkstra |

##### Use 1: top `k` (Warm-up A)

**The surprising part: to keep the `k` **largest**, use a **min-heap**.** Its top is the **smallest of the `k` largest**, which is exactly the one to throw out when a bigger number arrives.

```python
def k_largest_stream(nums, k):
    h, out = [], []
    for x in nums:
        heapq.heappush(h, x)
        if len(h) > k:
            heapq.heappop(h)                     # throw out the smallest of the k + 1
        out.append(sorted(h, reverse=True))
    return out

assert k_largest_stream([5, 3, 8, 1, 9, 2], 3)[-1] == [9, 8, 5]
assert k_largest_stream([5, 3, 8, 1, 9, 2], 3)[3] == [8, 5, 3]
```

| x | heap after push | over `k`? pop | the 3 largest so far |
|---|---|---|---|
| 5 | [5] | | 5 |
| 3 | [3, 5] | | 5 3 |
| 8 | [3, 5, 8] | | 8 5 3 |
| 1 | [1, 3, 8, 5] | pop 1 | 8 5 3 |
| 9 | [3, 5, 8, 9] | pop 3 | 9 8 5 |
| 2 | [2, 5, 8, 9] | pop 2 | 9 8 5 |

**Cost:** `O(n log k)` time, `O(k)` space. For `n = 10⁹` and `k = 10`, that is about `10⁹ × 3` steps with only 10 numbers in memory. Sorting would need all `10⁹` numbers in memory.

##### Use 2: `k`-way merge (Warm-up B)

The next item overall is the **smallest of the current fronts**. Keep the fronts in a min-heap. Pop the smallest, output it, and push the **next** item from the same list.

```python
def merge_k_sorted(lists):
    h = [(lst[0], i, 0) for i, lst in enumerate(lists) if lst]     # (value, which list, position)
    heapq.heapify(h)
    out = []
    while h:
        val, i, j = heapq.heappop(h)
        out.append(val)
        if j + 1 < len(lists[i]):
            heapq.heappush(h, (lists[i][j + 1], i, j + 1))           # that list's next item
    return out

assert merge_k_sorted([[1, 4, 7], [2, 5, 8], [3, 6, 9]]) == [1, 2, 3, 4, 5, 6, 7, 8, 9]
assert merge_k_sorted([[], [1], [0, 2]]) == [0, 1, 2]
```

**Cost:** `N` items in total, each pushed and popped once in a heap of size `k`: `O(N log k)`.

#### 5.5 Why it is correct

**Heap rule:** sift-up and sift-down each restore "parent `<=` children" along the path they walk; nothing else changed. So the root is always the minimum.

**Top `k`:** *invariant:* after processing a prefix, the heap holds exactly its `k` largest values. A new value either belongs in the top `k` (then the old `k`-th largest, the heap's minimum, drops out) or it does not (then it is pushed and immediately popped).

**`k`-way merge:** the overall smallest remaining item is the front of some list, and every list's front is in the heap. So popping the heap's minimum always gives the next item in sorted order.

#### 5.6 What it costs

| Operation | Cost |
|---|---|
| peek the min | `O(1)` |
| push / pop | `O(log n)` |
| `heapify` a list | `O(n)` (not `n log n`: most nodes are near the bottom and sift down only a little) |
| `nlargest(k, data)` / `nsmallest` | `O(n log k)` |
| search for an arbitrary value | `O(n)` (a heap is not a search structure) |
| remove an arbitrary value | `O(n)` to find it (use **lazy deletion** instead: Section 5.11) |

---

### Part B: Use the tool

#### 5.7 When to use it: three questions

1. **Do I repeatedly need the smallest or largest of a changing collection?**
2. **Do I need only the top `k`, not the whole sorted order?** (Then a size-`k` heap beats sorting.)
3. **Am I merging sorted sources, or always processing "the most urgent available" item next?**

**Words:** "k largest", "k smallest", "top k", "k closest", "k most frequent", "kth largest in a stream", "median of a stream", "merge k sorted", "smallest range covering k lists", "schedule", "minimum cost to connect", "cheapest", "earliest deadline", "process in order of priority".

#### 5.8 When NOT to use it

| Situation | Why | Use instead |
|---|---|---|
| You need **all** items sorted once | sorting is simpler, same cost | `sorted` |
| The `k`-th element **once**, on static data | a heap is fine; quickselect is `O(n)` average | quickselect (Book 3) |
| Searching for or deleting arbitrary values | heaps cannot find items fast | a dict + lazy deletion, or a sorted container |
| The maximum of a **sliding window** | items expire from the old end | monotonic deque (Book 3), or a heap with lazy deletion |
| Values in a small range with counts | buckets are `O(n)` | bucket sort (Book 2) |

#### 5.9 Choosing the heap type and what to store (the key skill)

**Rule for top `k`:** use the **opposite** heap of what you want: the `k` **largest** → a **min**-heap of size `k` (its top is the weakest, to be evicted); the `k` **smallest** → a **max**-heap of size `k`.

**What to store:** the heap orders by the **first** element of a tuple. Put the **key you compare by** first, a **tie-breaker** second if needed, and the **payload** last.

| Problem | Heap | Store |
|---|---|---|
| k largest numbers | min-heap, size `k` | the number |
| k closest points to the origin | max-heap, size `k` | `(-distance², x, y)` |
| k most frequent | min-heap, size `k` | `(count, value)` |
| merge k sorted lists of nodes | min-heap | `(value, list index, node)` (the index breaks ties) |
| task scheduler / greedy by largest | max-heap | `(-count, task)` |
| meeting rooms (end times) | min-heap | end times of meetings in progress |
| Dijkstra (Book 5) | min-heap | `(distance, node)` |
| running median | max-heap (low half) + min-heap (high half) | values (negated in the max-heap) |

**Worked derivation: K Closest Points to Origin.**
1. *Closest* = smallest distance. We want the `k` **smallest** → a **max**-heap of size `k` (to evict the farthest of the current best).
2. Python has only min-heaps → store the **negated** distance.
3. Compare squared distances: no square roots needed.

```python
def k_closest(points, k):
    h = []
    for x, y in points:
        heapq.heappush(h, (-(x * x + y * y), x, y))
        if len(h) > k:
            heapq.heappop(h)                     # removes the FARTHEST (most negative key)
    return sorted([x, y] for _, x, y in h)

assert k_closest([[1, 3], [-2, 2]], 1) == [[-2, 2]]
assert k_closest([[3, 3], [5, -1], [-2, 4]], 2) == [[-2, 4], [3, 3]]
```

**Worked derivation: Find Median from Data Stream (two heaps).**
1. *The median* is the middle of the sorted values. We do not need full order, just the boundary between the **lower half** and the **upper half**.
2. Keep the lower half in a **max**-heap (its top is the largest of the low values) and the upper half in a **min**-heap (its top is the smallest of the high values).
3. *Invariants:* every low value `<=` every high value; the sizes differ by at most one (let the low half hold the extra one).
4. *Median:* if the sizes differ, the top of the low heap; otherwise the average of the two tops.
5. *Adding:* push into the low heap, then move its largest to the high heap (this keeps the order invariant), then if the high heap became bigger, move its smallest back.

```python
class MedianFinder:
    def __init__(self):
        self.low = []                            # max-heap (negated values)
        self.high = []                           # min-heap

    def add_num(self, x):
        heapq.heappush(self.low, -x)
        heapq.heappush(self.high, -heapq.heappop(self.low))      # the largest low value moves up
        if len(self.high) > len(self.low):
            heapq.heappush(self.low, -heapq.heappop(self.high))  # rebalance: low keeps the extra

    def find_median(self):
        if len(self.low) > len(self.high):
            return -self.low[0]
        return (-self.low[0] + self.high[0]) / 2

mf = MedianFinder()
mf.add_num(1); mf.add_num(2)
assert mf.find_median() == 1.5
mf.add_num(3)
assert mf.find_median() == 2
for x in (10, -5, 4):
    mf.add_num(x)
assert mf.find_median() == 2.5                   # values 1 2 3 10 -5 4 → sorted -5 1 2 3 4 10
```

| add | low (max-heap, as values) | high (min-heap) | median |
|---|---|---|---|
| 1 | [1] | [] | 1 |
| 2 | [1] | [2] | 1.5 |
| 3 | [2, 1] | [3] | 2 |

#### 5.10 The families

| Family | Example |
|---|---|
| **Top `k` / `k`-th** | Kth Largest in a Stream, Top K Frequent, K Closest Points, K Closest Elements |
| **`k`-way merge** | Merge k Sorted Lists, Kth Smallest in a Sorted Matrix, Smallest Range Covering k Lists, Find K Pairs with Smallest Sums |
| **Two heaps** | Find Median from Data Stream, Sliding Window Median, IPO |
| **Greedy scheduling** | Task Scheduler, Reorganize String, Meeting Rooms II, Last Stone Weight, Minimum Cost to Connect Sticks |
| **Graph algorithms** | Dijkstra, Prim's MST (Book 5) |

```text
"k largest / smallest / closest / most frequent"     → top k (opposite heap, size k)
"merge k sorted", "k-th smallest across sorted rows"  → k-way merge (heap of fronts)
"median", "balance two halves"                        → two heaps
"always take the biggest/cheapest/most urgent next"   → greedy with a heap
```

#### 5.11 Reductions and tricks

**Lazy deletion.** Heaps cannot remove an arbitrary item quickly. Instead, **mark** it as deleted (in a dict of counts) and skip it when it reaches the top. Used in Sliding Window Median and in Dijkstra (skip stale distances).

**Heap of pairs from two sorted arrays** (Find K Pairs with Smallest Sums): start with `(a[i] + b[0], i, 0)` for each `i`, pop the smallest, push `(a[i] + b[j + 1], i, j + 1)`. It is a `k`-way merge where each `a[i]` is a sorted list `a[i] + b[0], a[i] + b[1], ...`.

**Kth smallest in a sorted matrix** = `k`-way merge of the rows, popping `k` times (or binary search on the value, Book 3).

---

### Part C: Practice

#### 5.12 Worked problems, with the thinking written out

##### Problem 1: Kth Largest Element in a Stream

**Think.** Top `k` with a min-heap of size `k`: the top **is** the `k`-th largest.

```python
class KthLargest:
    def __init__(self, k, nums):
        self.k = k
        self.h = []
        for x in nums:
            self.add(x)

    def add(self, val):
        heapq.heappush(self.h, val)
        if len(self.h) > self.k:
            heapq.heappop(self.h)
        return self.h[0]

kl = KthLargest(3, [4, 5, 8, 2])
assert [kl.add(v) for v in (3, 5, 10, 9, 4)] == [4, 5, 5, 8, 8]
```

##### Problem 2: Top K Frequent Elements

**Think.** Count (Book 2), then keep the `k` most frequent with a min-heap keyed by count. (The bucket method in Book 2 is `O(n)`; the heap is `O(n log k)` and works for streams.)

```python
from collections import Counter

def top_k_frequent(nums, k):
    h = []
    for value, c in Counter(nums).items():
        heapq.heappush(h, (c, value))
        if len(h) > k:
            heapq.heappop(h)                     # drop the least frequent
    return [v for _, v in h]

assert sorted(top_k_frequent([1, 1, 1, 2, 2, 3], 2)) == [1, 2]
assert top_k_frequent([1], 1) == [1]
```

##### Problem 3: Merge k Sorted Lists (linked lists)

**Think.** `k`-way merge on list heads. Nodes cannot be compared, so store `(value, index, node)`: the index breaks ties.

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

def merge_k_lists(lists):
    h = [(node.val, i, node) for i, node in enumerate(lists) if node]
    heapq.heapify(h)
    dummy = tail = ListNode()
    while h:
        _, i, node = heapq.heappop(h)
        tail.next = node
        tail = node
        if node.next:
            heapq.heappush(h, (node.next.val, i, node.next))
    return dummy.next

assert to_list(merge_k_lists([build([1, 4, 5]), build([1, 3, 4]), build([2, 6])])) == [1, 1, 2, 3, 4, 4, 5, 6]
assert merge_k_lists([]) is None
```

##### Problem 4: Last Stone Weight (greedy with a max-heap)

**Restate.** Repeatedly smash the two heaviest stones; if they differ, the difference remains. Return the last weight (or 0).

```python
def last_stone_weight(stones):
    h = [-s for s in stones]
    heapq.heapify(h)
    while len(h) > 1:
        a, b = -heapq.heappop(h), -heapq.heappop(h)
        if a != b:
            heapq.heappush(h, -(a - b))
    return -h[0] if h else 0

assert last_stone_weight([2, 7, 4, 1, 8, 1]) == 1
assert last_stone_weight([1, 1]) == 0
```

##### Problem 5: Task Scheduler

**Restate.** Tasks (letters) each take one unit; the same task needs `n` idle units between runs. Minimum total time?

**Think.** Greedy: at each step, run the **available** task with the **most** remaining copies (it is the hardest to fit later). Keep available tasks in a max-heap by remaining count, and cooling tasks in a queue with the time they become available again.

```python
from collections import deque

def least_interval(tasks, n):
    h = [-c for c in Counter(tasks).values()]
    heapq.heapify(h)
    cooling = deque()                            # (time it is available again, -remaining)
    time = 0
    while h or cooling:
        time += 1
        if h:
            remaining = heapq.heappop(h) + 1     # run one copy (counts are negative)
            if remaining:
                cooling.append((time + n, remaining))
        if cooling and cooling[0][0] == time:
            heapq.heappush(h, cooling.popleft()[1])
    return time

assert least_interval(["A", "A", "A", "B", "B", "B"], 2) == 8
assert least_interval(["A", "A", "A", "B", "B", "B"], 0) == 6
assert least_interval(["A", "A", "A", "A", "A", "A", "B", "C", "D", "E", "F", "G"], 2) == 16
```

(A formula exists: `max(len(tasks), (max_count − 1) × (n + 1) + number_of_tasks_with_max_count)`. The simulation is the brute-force-first version that you can derive in an interview.)

##### Problem 6: Reorganize String

**Restate.** Rearrange the letters so no two adjacent letters are equal, or return `""`.

**Think.** Greedy with a max-heap of counts: always place the most frequent letter that is **not** the one just placed. Hold the last-used letter out of the heap for one step.

```python
def reorganize_string(s):
    h = [(-c, ch) for ch, c in Counter(s).items()]
    heapq.heapify(h)
    out, held = [], None                         # held: the letter used last, waiting to re-enter
    while h:
        c, ch = heapq.heappop(h)
        out.append(ch)
        if held:
            heapq.heappush(h, held)
        held = (c + 1, ch) if c + 1 < 0 else None
    return "".join(out) if len(out) == len(s) else ""

r = reorganize_string("aab")
assert len(r) == 3 and all(a != b for a, b in zip(r, r[1:]))
assert reorganize_string("aaab") == ""
```

#### 5.13 Variations: what changes in a new problem

| Variation | What changes |
|---|---|
| k smallest instead of largest | a max-heap (negate) of size `k` |
| kth largest of a static array once | `heapq.nlargest(k, a)[-1]`, or quickselect |
| Median of a sliding window | two heaps + lazy deletion |
| Merge `k` sorted arrays | heap of `(value, array index, position)` |
| Greedy with deadlines (course schedule III) | sort by deadline + max-heap of durations |
| Minimum cost to combine sticks | always combine the two smallest (min-heap) |

```python
def connect_sticks(sticks):
    heapq.heapify(sticks)
    cost = 0
    while len(sticks) > 1:
        a, b = heapq.heappop(sticks), heapq.heappop(sticks)
        cost += a + b
        heapq.heappush(sticks, a + b)
    return cost

assert connect_sticks([2, 4, 3]) == 14           # 2+3 = 5, then 5+4 = 9: 5 + 9
assert connect_sticks([1, 8, 3, 5]) == 30
```

#### 5.14 Mistakes, with inputs that expose them

| Mistake | Failing input | What goes wrong |
|---|---|---|
| Using a max-heap to keep the `k` largest | any stream | evicts the biggest instead of the weakest |
| Forgetting to negate for a max-heap | Last Stone Weight | smashes the lightest stones |
| Pushing objects that cannot be compared | two equal priorities with nodes | `TypeError` |
| Expecting `h` to be sorted | `print(h)` after pushes | only `h[0]` is guaranteed |
| Searching or removing items in a heap | removing an arbitrary value | `O(n)`; use lazy deletion |
| Two-heaps without rebalancing | median of `[1, 2, 3, 4]` | sizes drift; wrong median |
| Using `heappush` `n` times instead of `heapify` | building from a list | `O(n log n)` instead of `O(n)` (correct, just slower) |

#### 5.15 Logic-building drills

**D1. Trace** pushing `4, 1, 3, 2` into an empty min-heap. Write the list after each push. Then pop once and write it again.
**D2. Choose heap type and stored tuple.** (a) "the `k` largest products of pairs"; (b) "always serve the customer who arrived first among those with the highest VIP level"; (c) "the `k` words with the highest frequency, ties broken alphabetically".
**D3. Spot the bug.**

```python
def k_largest_bad(nums, k):
    h = []
    for x in nums:
        heapq.heappush(h, -x)
        if len(h) > k:
            heapq.heappop(h)
    return sorted(-x for x in h)
```

**D4. Rearrange** the median finder's `add_num`:

```text
A.         heapq.heappush(self.high, -heapq.heappop(self.low))
B.         if len(self.high) > len(self.low):
C.     def add_num(self, x):
D.             heapq.heappush(self.low, -heapq.heappop(self.high))
E.         heapq.heappush(self.low, -x)
```

*Answers.* D1. `[4]` → `[1, 4]` → `[1, 4, 3]` → `[1, 2, 3, 4]` (2 is added at index 3, its parent index 1 holds 4, swap; parent index 0 holds 1, stop). Pop: take 1, move 4 to the root `[4, 2, 3]`, swap with the smaller child 2: `[2, 4, 3]`. D2. (a) a min-heap of size `k` (top-`k` largest); (b) a min-heap of `(-vip_level, arrival_time, customer)`; (c) Push `(-count, word)` for every word into one heap (`heapify` is `O(n)`) and pop `k` times: the smallest tuple is the highest count, and among equal counts the alphabetically first word. `O(n + k log n)`. A size-`k` heap would need the **reverse** alphabetical order for ties, which plain tuples cannot express, so prefer this version (or `sorted(words, key=lambda w: (-count[w], w))[:k]`). D3. With negated values, popping removes the **largest** `x` (most negative), so it keeps the `k` **smallest**. For the largest, push `x` itself. D4. C, E, A, B, D.

#### 5.16 Exercises with answers

**Easy.** (1) *Kth largest of an array* with `heapq`. (2) *Minimum cost to connect sticks* (above).
**Medium.** (3) *Find K Pairs with Smallest Sums.* (4) *Kth Smallest Element in a Sorted Matrix* (heap of row fronts). (5) *Meeting Rooms II* with a heap of end times.
**Hard.** (6) *IPO* (two heaps: projects locked by capital, and available profits).

```python
# 1
def find_kth_largest(nums, k):
    return heapq.nlargest(k, nums)[-1]
assert find_kth_largest([3, 2, 1, 5, 6, 4], 2) == 5

# 3
def k_smallest_pairs(a, b, k):
    if not a or not b:
        return []
    h = [(a[i] + b[0], i, 0) for i in range(min(k, len(a)))]
    heapq.heapify(h)
    out = []
    while h and len(out) < k:
        _, i, j = heapq.heappop(h)
        out.append([a[i], b[j]])
        if j + 1 < len(b):
            heapq.heappush(h, (a[i] + b[j + 1], i, j + 1))
    return out
assert k_smallest_pairs([1, 7, 11], [2, 4, 6], 3) == [[1, 2], [1, 4], [1, 6]]
assert k_smallest_pairs([1, 1, 2], [1, 2, 3], 2) == [[1, 1], [1, 1]]

# 4
def kth_smallest_matrix(matrix, k):
    h = [(row[0], r, 0) for r, row in enumerate(matrix)]
    heapq.heapify(h)
    for _ in range(k - 1):
        _, r, c = heapq.heappop(h)
        if c + 1 < len(matrix[r]):
            heapq.heappush(h, (matrix[r][c + 1], r, c + 1))
    return h[0][0]
assert kth_smallest_matrix([[1, 5, 9], [10, 11, 13], [12, 13, 15]], 8) == 13

# 5
def min_meeting_rooms(intervals):
    ends = []
    for start, end in sorted(intervals):
        if ends and ends[0] <= start:
            heapq.heappop(ends)                  # a room freed up: reuse it
        heapq.heappush(ends, end)
    return len(ends)
assert min_meeting_rooms([[0, 30], [5, 10], [15, 20]]) == 2
assert min_meeting_rooms([[7, 10], [2, 4]]) == 1

# 6: repeatedly unlock every affordable project, take the most profitable
def find_maximized_capital(k, w, profits, capital):
    locked = sorted(zip(capital, profits))       # by required capital
    available, i = [], 0
    for _ in range(k):
        while i < len(locked) and locked[i][0] <= w:
            heapq.heappush(available, -locked[i][1])
            i += 1
        if not available:
            break
        w -= heapq.heappop(available)
    return w
assert find_maximized_capital(2, 0, [1, 2, 3], [0, 1, 1]) == 4
assert find_maximized_capital(3, 0, [1, 2, 3], [0, 1, 2]) == 6
```

#### 5.17 Interview questions

**Q: What is a heap and how is it stored?** A complete binary tree where every parent is `<=` its children (min-heap), stored in a list: children of `i` are at `2i + 1` and `2i + 2`.

**Q: What do push, pop and heapify cost?** Push and pop `O(log n)` (one path); peek `O(1)`; heapify `O(n)`.

**Q: How do you find the `k` largest of `n` items?** A min-heap of size `k`: `O(n log k)` time, `O(k)` space. Quickselect is `O(n)` average but needs all data in memory.

**Q: How do you maintain a running median?** Two heaps: a max-heap for the lower half and a min-heap for the upper half, balanced so their sizes differ by at most one.

**Q: How do you make a max-heap in Python?** Push negated values (or `(-priority, ...)` tuples).

#### 5.18 The ladder: from basic to advanced

| Rung | Problem | New idea | The question that unlocks it |
|---|---|---|---|
| 1 | Last Stone Weight | max-heap by negation | "Which two are needed each time?" |
| 2 | Kth Largest in a Stream | min-heap of size `k` | "Which item gets evicted?" |
| 3 | K Closest Points | opposite heap + key choice | "What do I compare by?" |
| 4 | Top K Frequent | count, then heap | "What is the key: the value or its count?" |
| 5 | Merge k Sorted Lists | heap of fronts + tie-breaker | "Which item can be next?" |
| 6 | Kth Smallest in a Sorted Matrix | merge rows, pop `k` times | "Is this a k-way merge?" |
| 7 | Meeting Rooms II | heap of end times | "When is a room free?" |
| 8 | Task Scheduler | greedy most-remaining + cooling | "Which task is hardest to place later?" |
| 9 | Find Median from Data Stream | two heaps, balanced | "Where is the boundary between halves?" |
| 10 | IPO | locked list + available heap | "What becomes affordable now?" |

#### 5.19 Pattern card and problem list

| Part | Content |
|---|---|
| **Signal** | top/kth/closest/most frequent; merge k sorted; median; "most urgent next" |
| **Idea** | a list where each parent `<=` its children; the min is at index 0; repairs follow one path |
| **Template** | `heappush(h, (key, tiebreak, item)); if len(h) > k: heappop(h)` |
| **Invariant** | the heap holds exactly the candidates still in play; `h[0]` is the best |
| **Traps** | wrong heap direction; forgetting negation; uncomparable payloads; treating the list as sorted |

| Problem | Difficulty | Hint 1 | Hint 2 |
|---|---|---|---|
| Kth Largest Element in an Array | medium | size-`k` min-heap | or quickselect |
| K Closest Points | medium | max-heap via negation | squared distances |
| Merge k Sorted Lists | hard | heap of heads | index tie-breaker |
| Find Median from Data Stream | hard | two heaps | rebalance |
| Task Scheduler | medium | greedy max-heap | cooling queue |
| Sliding Window Median | hard | two heaps | lazy deletion |

#### 5.20 Recall quiz (close the book)

1. State the min-heap rule. Where is the minimum? Where are the children of index `i`?
2. Describe sift-up and sift-down. Why swap with the smaller child?
3. Why does a **min**-heap keep the `k` **largest**?
4. How do you make a max-heap with `heapq`?
5. Explain the two-heaps median and its invariants.
6. Why might you need a tie-breaker in heap tuples?

#### 5.21 Recap

- A **heap** is a list where each parent is `<=` its children: the minimum is at index 0; push and pop are `O(log n)`; `heapify` is `O(n)`.
- **Four uses:** top `k` (opposite heap of size `k`), `k`-way merge (heap of fronts), two heaps (median), greedy scheduling (most urgent next).
- **Design:** choose min or max (negate for max); put the comparison key first and a tie-breaker second; use lazy deletion instead of arbitrary removals.

---

## Chapter 6: Tries

**How to read this chapter.** **Part A** builds a trie (a "prefix tree") by noticing that many words **share beginnings**, so they can share the first part of a path. **Part B** teaches what a trie makes fast (prefix questions, word-by-word matching, searching many words at once) and when a hash set is enough. **Part C** covers the classic problems: implement a trie, wildcard search, Word Search II, autocomplete, and the XOR trie for maximum XOR.

---

### Part A: Understand the tool

#### 6.1 What problem does this solve?

A hash set answers "is `apple` a word?" in `O(L)` (the length of the word). It cannot answer, quickly:

- "Is there **any** word that starts with `app`?"
- "List every word starting with `app`" (autocomplete).
- "Which dictionary words appear in this grid of letters?" (searching many words at once).
- "Does any word match `a.p.e`, where `.` is any letter?"

A **trie** stores words as paths of letters from a shared root, so all words with the same beginning share the same path. Every prefix question becomes "walk down the path".

In one sentence: *a tree of letters where each path from the root spells a prefix; words with the same start share their path.*

#### 6.2 Try it first

Fifteen minutes, with a pencil.

> **Warm-up A.** Draw the words `car`, `cat`, `cart`, `dog`, `do` as a tree of letters starting from one empty root, so that shared beginnings share branches. Mark where a word **ends**.
>
> **Warm-up B.** Using your drawing, answer: is `ca` a word? Is any word starting with `ca`? Is `do` a word? Which words start with `car`?

#### 6.3 Building the idea from nothing

##### Step 1: Share the beginnings (Warm-up A)

```text
               (root)
              /      \
             c        d
             |        |
             a        o ●            ● = a word ends here ("do")
           /   \       \
          r ●   t ●     g ●          "car", "cat", "dog"
          |
          t ●                        "cart"
```

Each **edge** is a letter; each **node** represents the prefix spelled by the path from the root. A node also needs a flag: **does a word end here?** (`car` ends at `r`, but `ca` does not end at `a`.)

##### Step 2: Answer the questions by walking (Warm-up B)

- *Is `ca` a word?* Walk `c → a`: the node exists, but it is not marked as an end. **No.**
- *Does any word start with `ca`?* The node for `ca` exists. **Yes.**
- *Is `do` a word?* Walk `d → o`: marked. **Yes.**
- *Words starting with `car`?* Walk to the `car` node and collect every marked node below it: `car`, `cart`.

Each walk costs one step per letter of the query, **regardless of how many words are stored**.

##### Step 3: Children as a dictionary

Each node stores its children in a dict `letter → child node` (or an array of 26 for lowercase letters) and an `is_end` flag.

```python
class TrieNode:
    __slots__ = ("children", "is_end")
    def __init__(self):
        self.children = {}
        self.is_end = False

class Trie:
    def __init__(self):
        self.root = TrieNode()

    def insert(self, word):
        node = self.root
        for ch in word:
            node = node.children.setdefault(ch, TrieNode())   # create the edge if missing
        node.is_end = True

    def _walk(self, s):
        node = self.root
        for ch in s:
            node = node.children.get(ch)
            if node is None:
                return None
        return node

    def search(self, word):
        node = self._walk(word)
        return node is not None and node.is_end

    def starts_with(self, prefix):
        return self._walk(prefix) is not None

t = Trie()
for w in ("car", "cat", "cart", "dog", "do"):
    t.insert(w)
assert t.search("car") and t.search("do") and not t.search("ca")
assert t.starts_with("ca") and not t.starts_with("cb")
assert t.starts_with("") is True
```

**◆ Cover this. Why do we need `is_end` at all? Why not just check that the node exists?** Because a node exists for every **prefix** of every word. Without the flag, `search("ca")` would say yes.

##### Step 4: Collect everything under a prefix (autocomplete)

Walk to the prefix's node, then DFS below it, building each word.

```python
def words_with_prefix(trie, prefix):
    node = trie._walk(prefix)
    out = []
    def dfs(n, path):
        if n.is_end:
            out.append(prefix + "".join(path))
        for ch in sorted(n.children):            # sorted: alphabetical results
            path.append(ch)
            dfs(n.children[ch], path)
            path.pop()
    if node:
        dfs(node, [])
    return out

assert words_with_prefix(t, "car") == ["car", "cart"]
assert words_with_prefix(t, "d") == ["do", "dog"]
assert words_with_prefix(t, "x") == []
```

> **The idea in plain words.** Store words letter by letter on shared paths. Prefix questions become a walk down one path, costing the length of the prefix.

**One picture.** A phone book flipped letter by letter: after `C`, then `A`, you are at all the names beginning with "CA", whatever their number.

#### 6.4 The tool: operations and their costs

| Operation | How | Cost |
|---|---|---|
| insert a word of length `L` | walk, creating missing nodes; mark the end | `O(L)` |
| search a word | walk; check `is_end` | `O(L)` |
| has prefix | walk | `O(P)` |
| all words with a prefix | walk, then DFS below | `O(P + size of the output subtree)` |
| delete a word | unmark the end; optionally prune empty nodes | `O(L)` |
| space | one node per distinct prefix | up to `O(total letters)` |

**Store extra facts in nodes** when the question needs them:

| Fact in each node | Lets you answer |
|---|---|
| `is_end` / the word itself | "is it a word?", and recover it without rebuilding |
| `count` of words passing through | "how many words start with `p`?" |
| `best` (e.g., top 3 suggestions) | fast autocomplete |
| the index of the word | Word Search II, palindrome pairs |

```python
class CountingTrie:
    def __init__(self):
        self.root = {"#count": 0}

    def insert(self, word):
        node = self.root
        node["#count"] += 1
        for ch in word:
            node = node.setdefault(ch, {"#count": 0})
            node["#count"] += 1

    def count_prefix(self, prefix):
        node = self.root
        for ch in prefix:
            if ch not in node:
                return 0
            node = node[ch]
        return node["#count"]

ct = CountingTrie()
for w in ("apple", "app", "apt", "bat"):
    ct.insert(w)
assert ct.count_prefix("ap") == 3 and ct.count_prefix("app") == 2 and ct.count_prefix("b") == 1
```

(Nested dicts are a compact trie in Python. The `"#count"` key cannot clash with a letter.)

#### 6.5 Why it is correct

By construction, the node reached by walking the letters of `s` exists **if and only if** some inserted word has `s` as a prefix (each insert creates exactly the nodes of its prefixes). A word was inserted **if and only if** its node is marked `is_end`.

#### 6.6 What it costs

Every operation is proportional to the **length of the query**, not the number of words. That is why a trie beats checking each word one by one (`O(n × L)`) for prefix questions over a large dictionary. The cost is **memory**: one node per distinct prefix, each with a dict.

---

### Part B: Use the tool

#### 6.7 When to use it: three questions

1. **Are there questions about prefixes** (starts with, autocomplete, longest common prefix, shortest unique prefix)?
2. **Do I match many words against one text or grid at the same time?** (Search a trie while walking the text, instead of searching each word separately.)
3. **Is the data a sequence of choices from a small alphabet** (letters, or **bits** of integers)?

**Words:** "prefix", "starts with", "autocomplete", "dictionary", "word search" with a list of words, "replace words with their root", "maximum XOR", "wildcard `.`", "longest word built one letter at a time", "search suggestions".

#### 6.8 When NOT to use it

| Situation | Why | Use instead |
|---|---|---|
| Only exact lookups | a set is simpler and uses less memory | `set` |
| One prefix question on a small list | building a trie costs more than scanning | `any(w.startswith(p) for w in words)` |
| Substring (not prefix) questions in one text | a trie of words is the wrong tool | sliding window, KMP or Z-algorithm (Book 7), or a suffix structure |
| Sorted prefix ranges on a static list | `bisect` finds the range of words starting with `p` | sorted list + `bisect` |

```python
from bisect import bisect_left

words = sorted(["apple", "app", "apt", "bat", "banana"])
lo = bisect_left(words, "ap")
hi = bisect_left(words, "aq")                    # the first word after every "ap..." word
assert words[lo:hi] == ["app", "apple", "apt"]
```

#### 6.9 Searching the trie while walking something else (the key skill)

The big win of a trie is **searching many words simultaneously**. Instead of "for each word, search the text", do "walk the text (or grid), and walk the trie **at the same time**". When the trie has no child for the next letter, **stop**: no word can continue this way.

**Worked derivation: Word Search II.** *Find every word from a list that can be traced in a grid of letters (adjacent cells, no cell reused within a word).*

1. *Brute force:* for each word, run the single-word search (Book 5, backtracking) from every cell: `O(words × cells × 4^L)`.
2. *What repeats?* Words with the same beginning (`oath`, `oat`) repeat the same grid explorations.
3. *Upgrade:* put all words in a trie. Run **one** DFS from each cell, moving down the trie as you move through the grid. If the trie node has no child for the next cell's letter, **prune** immediately. When you reach a node that ends a word, record it.
4. *Extras:* store the full word in its end node (no need to rebuild it from the path); remove it after finding it, so it is not reported twice.

```python
def find_words(board, words):
    root = {}
    for w in words:
        node = root
        for ch in w:
            node = node.setdefault(ch, {})
        node["$"] = w                            # the end node remembers its word
    rows, cols = len(board), len(board[0])
    found = []

    def dfs(r, c, parent):
        ch = board[r][c]
        node = parent[ch]
        if "$" in node:
            found.append(node.pop("$"))          # record once
        board[r][c] = "#"                        # mark as used on this path
        for dr, dc in ((1, 0), (-1, 0), (0, 1), (0, -1)):
            nr, nc = r + dr, c + dc
            if 0 <= nr < rows and 0 <= nc < cols and board[nr][nc] in node:
                dfs(nr, nc, node)
        board[r][c] = ch                         # restore (backtracking)
        if not node:
            parent.pop(ch)                       # prune a branch with no words left

    for r in range(rows):
        for c in range(cols):
            if board[r][c] in root:
                dfs(r, c, root)
    return sorted(found)

grid = [list("oaan"), list("etae"), list("ihkr"), list("iflv")]
assert find_words([row[:] for row in grid], ["oath", "pea", "eat", "rain"]) == ["eat", "oath"]
assert find_words([list("ab"), list("cd")], ["abcb"]) == []
```

The pruning line `parent.pop(ch)` removes trie branches once all their words are found, so later searches stop even earlier.

#### 6.10 The families

| Family | Example |
|---|---|
| **Basic trie** | Implement Trie, Search Suggestions, Longest Common Prefix |
| **Trie + DFS with wildcards** | Add and Search Words (`.` matches any letter) |
| **Trie + grid/text walk** | Word Search II, Stream of Characters |
| **Replace by shortest prefix** | Replace Words (roots) |
| **Counting in nodes** | prefix counts, Map Sum Pairs |
| **Bitwise trie** | Maximum XOR of Two Numbers, XOR queries |

#### 6.11 Reductions: the bitwise trie

Integers are sequences of **bits**. Insert each number's bits from the **most significant** to the least: a trie with two children (`0` and `1`).

**Maximum XOR of Two Numbers.** XOR is largest when the highest bits **differ**. For each number, walk the trie greedily: at each bit, try to go to the **opposite** bit (that makes this XOR bit 1); if not available, take the same bit.

```python
def find_maximum_xor(nums, bits=31):
    root = {}
    for x in nums:                               # insert every number's bits, high to low
        node = root
        for b in range(bits, -1, -1):
            node = node.setdefault((x >> b) & 1, {})
    best = 0
    for x in nums:
        node, cur = root, 0
        for b in range(bits, -1, -1):
            bit = (x >> b) & 1
            want = 1 - bit                       # the opposite bit makes this XOR bit 1
            if want in node:
                cur |= 1 << b
                node = node[want]
            else:
                node = node[bit]
        best = max(best, cur)
    return best

assert find_maximum_xor([3, 10, 5, 25, 2, 8]) == 28          # 5 XOR 25
assert find_maximum_xor([0]) == 0
```

**Why greedy is right:** a higher bit is worth more than all lower bits together (`2^b > 2^b − 1`), so making the highest possible bit 1 is always best.

---

### Part C: Practice

#### 6.12 Worked problems, with the thinking written out

##### Problem 1: Design Add and Search Words (wildcards)

**Restate.** `add_word(w)`; `search(p)` where `.` matches any single letter.

**Think.** Walk the trie letter by letter. A normal letter follows one child. A `.` must try **every** child: DFS with backtracking.

```python
class WordDictionary:
    def __init__(self):
        self.root = {}

    def add_word(self, word):
        node = self.root
        for ch in word:
            node = node.setdefault(ch, {})
        node["$"] = True

    def search(self, pattern):
        def dfs(node, i):
            if i == len(pattern):
                return "$" in node
            ch = pattern[i]
            if ch == ".":
                return any(dfs(child, i + 1) for key, child in node.items() if key != "$")
            return ch in node and dfs(node[ch], i + 1)
        return dfs(self.root, 0)

wd = WordDictionary()
for w in ("bad", "dad", "mad"):
    wd.add_word(w)
assert not wd.search("pad") and wd.search("bad") and wd.search(".ad") and wd.search("b..")
assert not wd.search("b...")
```

##### Problem 2: Replace Words

**Restate.** Given roots (`cat`, `bat`, `rat`) and a sentence, replace each word by the **shortest** root that is its prefix.

**Think.** Insert the roots into a trie. For each word, walk the trie and stop at the **first** end marker: that is the shortest root. If the walk falls off, keep the word.

```python
def replace_words(roots, sentence):
    trie = {}
    for r in roots:
        node = trie
        for ch in r:
            node = node.setdefault(ch, {})
        node["$"] = r

    def shortest_root(word):
        node = trie
        for ch in word:
            if ch not in node:
                return word
            node = node[ch]
            if "$" in node:
                return node["$"]
        return word

    return " ".join(shortest_root(w) for w in sentence.split())

assert replace_words(["cat", "bat", "rat"], "the cattle was rattled by the battery") == "the cat was rat by the bat"
assert replace_words(["a", "b", "c"], "aadsfasf absbs bbab cadsfafs") == "a a b c"
```

##### Problem 3: Search Suggestions System

**Restate.** After each typed character of `search_word`, return up to 3 lexicographically smallest products that start with the typed prefix.

**Think (trie version).** Store in each node the (up to) 3 smallest words passing through it. Inserting products in **sorted** order means the first 3 to pass through a node are the smallest.

```python
def suggested_products(products, search_word):
    root = {}
    for p in sorted(products):
        node = root
        for ch in p:
            node = node.setdefault(ch, {"#top": []})
            if len(node["#top"]) < 3:
                node["#top"].append(p)
    out, node = [], root
    for ch in search_word:
        node = node.get(ch) if node else None
        out.append(node["#top"] if node else [])
    return out

res = suggested_products(["mobile", "mouse", "moneypot", "monitor", "mousepad"], "mouse")
assert res[0] == ["mobile", "moneypot", "monitor"] and res[2] == ["mouse", "mousepad"]
assert res[4] == ["mouse", "mousepad"]
```

(The sorted list + `bisect` version is also good: find the first product `>= prefix` and check the next three.)

##### Problem 4: Longest Word in Dictionary (built one letter at a time)

**Restate.** The longest word whose every prefix is also a word (ties: the lexicographically smallest).

**Think.** Insert all words. DFS from the root, only moving into children that **end a word** (every prefix must be a word). Track the longest (and smallest among equals).

```python
def longest_word(words):
    root = {}
    for w in words:
        node = root
        for ch in w:
            node = node.setdefault(ch, {})
        node["$"] = w
    best = ""
    def dfs(node):
        nonlocal best
        for ch in sorted(k for k in node if k != "$"):
            child = node[ch]
            if "$" in child:                     # this prefix must itself be a word
                w = child["$"]
                if len(w) > len(best):
                    best = w
                dfs(child)
    dfs(root)
    return best

assert longest_word(["w", "wo", "wor", "worl", "world"]) == "world"
assert longest_word(["a", "banana", "app", "appl", "ap", "apply", "apple"]) == "apple"
```

Visiting children in sorted order and replacing `best` only when **strictly longer** keeps the lexicographically smallest among the longest.

##### Problem 5: Longest Common Prefix (trie view)

**Think.** Insert all words; walk from the root while the node has **exactly one** child and is not the end of a word. (Chapter 7 of Book 2 shows a simpler column-by-column scan; this shows how the trie expresses it.)

```python
def lcp_trie(words):
    if not words:
        return ""
    root = {}
    for w in words:
        node = root
        for ch in w:
            node = node.setdefault(ch, {})
        node["$"] = True
    prefix, node = [], root
    while len(node) == 1 and "$" not in node:
        (ch, child), = node.items()
        prefix.append(ch)
        node = child
    return "".join(prefix)

assert lcp_trie(["flower", "flow", "flight"]) == "fl"
assert lcp_trie(["dog", "racecar", "car"]) == ""
assert lcp_trie(["ab", "a"]) == "a"
```

#### 6.13 Variations: what changes in a new problem

| Variation | What changes |
|---|---|
| Count words with a prefix | a counter in each node |
| Delete words | decrement counters; prune empty nodes |
| Case-insensitive | lowercase on insert and search |
| Suffix questions | insert reversed words |
| Fixed alphabet, speed matters | an array of 26 children instead of a dict |
| Many numbers, XOR queries | bitwise trie (two children per node) |

#### 6.14 Mistakes, with inputs that expose them

| Mistake | Failing input | What goes wrong |
|---|---|---|
| No end marker | `search("ca")` after inserting `car` | returns True |
| Recording a word twice in Word Search II | a word reachable two ways | duplicates in the output |
| Not restoring the grid cell | Word Search II | later searches see `#` |
| Marker key that can clash with a letter | using `"e"` as the marker | confuses data with structure |
| Wildcard DFS iterating over the marker key | `search(".")` | tries to descend into `True` |
| Bitwise trie with too few bits | numbers above `2^bits` | high bits ignored |
| Building a trie for one lookup | small input | slower and heavier than a set |

#### 6.15 Logic-building drills

**D1. Draw** the trie for `tea, ten, to, inn, in`. How many nodes (excluding the root)?
**D2. Choose.** (a) "Does any word in a dictionary start with `pre`?" (asked a million times); (b) "Is `apple` in the dictionary?" (asked once); (c) "the maximum XOR of any pair"; (d) "the number of distinct substrings of a string" (preview: insert every suffix into a trie and count nodes).
**D3. Spot the bug.**

```python
class TrieBad:
    def __init__(self):
        self.root = {}
    def insert(self, w):
        node = self.root
        for ch in w:
            node[ch] = {}
            node = node[ch]
        node["$"] = True
```

**D4. Rearrange** `search` in the `Trie` class:

```text
A.     return node is not None and node.is_end
B.     node = self._walk(word)
C. def search(self, word):
```

*Answers.* D1. `t → e → a`, `t → e → n`, `t → o`, `i → n → n`: nodes `t, e, a, n, o, i, n, n` = 8 (the `in` word ends at the first `n` under `i`). D2. (a) trie (or sorted list + `bisect`); (b) a set (or just `in` on a list for a single query); (c) bitwise trie; (d) a suffix trie: the number of nodes (excluding the root) is the number of distinct substrings (`O(n²)` nodes; Book 7 has faster methods). D3. `node[ch] = {}` **overwrites** an existing child, deleting every word that shared that prefix. Use `node = node.setdefault(ch, {})`. D4. C, B, A.

#### 6.16 Exercises with answers

**Easy.** (1) *Longest Common Prefix* (Book 2's column scan, then the trie version above).
**Medium.** (2) *Map Sum Pairs* (`insert(key, val)`, `sum(prefix)` = sum of values of keys with that prefix). (3) *Implement Trie II* (count words equal to and starting with; erase).
**Hard.** (4) *Palindrome Pairs* (sketch the idea; implement the `O(n² L)` brute force).

```python
# 2
class MapSum:
    def __init__(self):
        self.root = {"#sum": 0}
        self.vals = {}

    def insert(self, key, val):
        delta = val - self.vals.get(key, 0)      # replacing a key adjusts by the difference
        self.vals[key] = val
        node = self.root
        node["#sum"] += delta
        for ch in key:
            node = node.setdefault(ch, {"#sum": 0})
            node["#sum"] += delta

    def sum(self, prefix):
        node = self.root
        for ch in prefix:
            if ch not in node:
                return 0
            node = node[ch]
        return node["#sum"]

ms = MapSum()
ms.insert("apple", 3)
assert ms.sum("ap") == 3
ms.insert("app", 2)
assert ms.sum("ap") == 5
ms.insert("apple", 1)
assert ms.sum("ap") == 3

# 3
class TrieII:
    def __init__(self):
        self.root = {"#p": 0, "#w": 0}

    def insert(self, word):
        node = self.root
        node["#p"] += 1
        for ch in word:
            node = node.setdefault(ch, {"#p": 0, "#w": 0})
            node["#p"] += 1
        node["#w"] += 1

    def _walk(self, s):
        node = self.root
        for ch in s:
            if ch not in node:
                return None
            node = node[ch]
        return node

    def count_words_equal_to(self, word):
        node = self._walk(word)
        return node["#w"] if node else 0

    def count_words_starting_with(self, prefix):
        node = self._walk(prefix)
        return node["#p"] if node else 0

    def erase(self, word):                       # assumes the word is present
        node = self.root
        node["#p"] -= 1
        for ch in word:
            node = node[ch]
            node["#p"] -= 1
        node["#w"] -= 1

t2 = TrieII()
t2.insert("apple"); t2.insert("apple")
assert t2.count_words_equal_to("apple") == 2 and t2.count_words_starting_with("app") == 2
t2.erase("apple")
assert t2.count_words_equal_to("apple") == 1 and t2.count_words_starting_with("app") == 1

# 4 (brute force: check every ordered pair)
def palindrome_pairs_brute(words):
    return sorted([i, j] for i in range(len(words)) for j in range(len(words))
                  if i != j and (words[i] + words[j]) == (words[i] + words[j])[::-1])
assert palindrome_pairs_brute(["abcd", "dcba", "lls", "s", "sssll"]) == [[0, 1], [1, 0], [2, 4], [3, 2]]
```

(4) The fast idea: insert the **reversed** words into a trie. For each word, walk it through the trie; whenever the remaining part of the word (or of the trie word) is itself a palindrome, you have a pair. That brings it to about `O(n × L²)`.

#### 6.17 Interview questions

**Q: What is a trie and when is it better than a hash set?** A tree of characters where each root-to-node path is a prefix. It answers prefix queries (starts with, autocomplete, count with prefix) in `O(prefix length)`; a hash set cannot.

**Q: What does each trie operation cost?** `O(L)` for insert and search; `O(P)` for a prefix check; space proportional to the number of distinct prefixes.

**Q: How do you find many words in a grid efficiently?** Build a trie of the words and run one DFS per cell, walking the trie alongside the grid and pruning when no word continues.

**Q: How does a trie find the maximum XOR pair?** Insert numbers bit by bit from the top; for each number, greedily follow the opposite bit at every level.

#### 6.18 The ladder: from basic to advanced

| Rung | Problem | New idea | The question that unlocks it |
|---|---|---|---|
| 1 | Implement Trie | shared prefix paths + end flag | "Why is an end marker needed?" |
| 2 | Longest Common Prefix | single-child path | "Where does the path branch?" |
| 3 | Replace Words | stop at the first end | "Which root is shortest?" |
| 4 | Map Sum / counts | facts stored in nodes | "What can each node remember?" |
| 5 | Search Suggestions | top 3 stored per node | "Can answers be precomputed per prefix?" |
| 6 | Add and Search Words | wildcards as DFS | "What does `.` do to the walk?" |
| 7 | Longest Word in Dictionary | DFS only through word ends | "Must every prefix be a word?" |
| 8 | Maximum XOR | bitwise trie + greedy | "Which bit is worth the most?" |
| 9 | Word Search II | walk the trie with the grid + prune | "Can I search all words at once?" |
| 10 | Palindrome Pairs | reversed-word trie | "What must the remainder be?" |

#### 6.19 Pattern card and problem list

| Part | Content |
|---|---|
| **Signal** | prefix, starts with, autocomplete, many words in a text/grid, wildcards, XOR |
| **Idea** | words as paths of letters from a shared root; walk to answer prefix questions |
| **Template** | `node = node.setdefault(ch, {})` to insert; `node.get(ch)` to walk; an end marker |
| **Invariant** | a node exists iff some inserted word has that prefix |
| **Traps** | no end marker; overwriting children; duplicates in Word Search II; unrestored cells |

| Problem | Difficulty | Hint 1 | Hint 2 |
|---|---|---|---|
| Implement Trie | medium | dict children | `is_end` |
| Add and Search Words | medium | DFS on `.` | skip the marker key |
| Word Search II | hard | trie + grid DFS | store the word; prune |
| Replace Words | medium | first end on the walk | |
| Maximum XOR of Two Numbers | medium | bits high to low | opposite bit greedily |
| Search Suggestions System | medium | top 3 per node | or `bisect` |

#### 6.20 Recall quiz (close the book)

1. Draw a trie for `car, cat, cart` and mark the ends.
2. Why does `search("ca")` need the end flag?
3. What do insert, search and prefix check cost?
4. Explain how Word Search II uses the trie to search all words at once.
5. Why is the greedy choice correct in the maximum XOR trie?
6. When is a set or `bisect` better than a trie?

#### 6.21 Recap

- A **trie** stores words as letter paths from a shared root, with an **end marker**. Operations cost the length of the query.
- Use it for **prefix** questions, for **matching many words at once** (walk the trie alongside a text or grid and prune), and as a **bitwise trie** for XOR.
- Store extra facts in nodes (counts, top suggestions, the word itself).
- A set is enough for exact lookups; sorted list + `bisect` handles static prefix ranges.

---

## Chapter 7: Mixed review, the Level 3 test, and the cheat sheet

### 7.1 The decision guide

| The problem asks for... | First idea | Chapter |
|---|---|---|
| visit every node; levels; depth | DFS orders or BFS with level size | 1 |
| a property computed from children (height, balanced, size) | return up | 2 |
| a property needing ancestors (path sum, bounds, max so far) | carry down | 2 |
| any path, diameter, max path sum | global best with a different return | 2 |
| rebuild from traversals | root position splits | 3 |
| meeting point of two nodes | LCA | 3 |
| distance `k`, going up | parent map + BFS | 3 |
| sorted order, `k`-th smallest, floor/ceiling in a BST | inorder / one path | 4 |
| `k` largest / smallest / closest / frequent | heap of size `k` | 5 |
| merge `k` sorted sources | heap of fronts | 5 |
| running median | two heaps | 5 |
| prefixes, autocomplete, many words at once, XOR | trie | 6 |

### 7.2 Mixed review: 20 unlabeled problems

Name the **pattern**, the **brute force**, and the **upgrade**.

1. Is a binary tree height-balanced?
2. The values visible from the left side of a tree.
3. The number of nodes whose value equals the average of their subtree.
4. The `k`-th smallest value in a BST.
5. Rebuild a tree from its inorder and postorder.
6. The lowest common ancestor of two nodes in a general tree.
7. All nodes at distance 3 from a given node.
8. The maximum sum of any path in a tree.
9. Merge 500 sorted lists.
10. The 10 most frequent words in a huge log.
11. The median after each new number.
12. Find every dictionary word in a grid.
13. Count words starting with a given prefix, asked a million times.
14. Is a tree a valid BST?
15. The largest value in each row of a tree.
16. Delete a node from a BST.
17. The maximum XOR of any two numbers in a list.
18. Two values in a BST that sum to `k`.
19. Convert a sorted array to a height-balanced BST.
20. The minimum cost to connect sticks (always combine two).

#### Answers

| # | Pattern | Brute force → upgrade |
|---|---|---|
| 1 | return up (height or −1) | height at every node `O(n²)` → `O(n)` |
| 2 | BFS, first per level | |
| 3 | return up `(sum, count)` + global counter | recompute each subtree `O(n²)` → `O(n)` |
| 4 | iterative inorder, stop at `k` | full sort `O(n log n)` → `O(h + k)` |
| 5 | postorder last = root; position dict | search inorder each time `O(n²)` → `O(n)` |
| 6 | postorder LCA | paths to both, compare `O(n)` (same order, more memory) |
| 7 | parent map + BFS | |
| 8 | global best, drop negatives | all pairs of nodes → `O(n)` |
| 9 | heap of fronts | merge one by one `O(Nk)` → `O(N log k)` |
| 10 | count + heap of size 10 | sort all counts → `O(n log k)` |
| 11 | two heaps | sort after each insert → `O(log n)` each |
| 12 | trie + grid DFS | search each word separately → shared prefixes pruned |
| 13 | trie with counts | scan all words per query → `O(P)` per query |
| 14 | bounds carried down / inorder increasing | parent-only check is **wrong** |
| 15 | BFS, max per level | |
| 16 | BST delete (successor) | rebuild from inorder → `O(h)` |
| 17 | bitwise trie | all pairs `O(n²)` → `O(n · bits)` |
| 18 | inorder + two pointers (or a set) | all pairs → `O(n)` |
| 19 | middle as root, recurse | |
| 20 | min-heap, greedy | try all orders → `O(n log n)` |

### 7.3 Flashcards

| Front | Back |
|---|---|
| Preorder / inorder / postorder | node-left-right / left-node-right / left-right-node |
| BFS level separation | `for _ in range(len(queue))` |
| DFS space / BFS space | `O(h)` / `O(w)` |
| Return up | the parent needs it to combine in `O(1)` |
| Carry down | a parameter with ancestors' information |
| Diameter: return vs record | return height; record `lh + rh` |
| Max path sum with negatives | `max(branch, 0)`; start best at `−∞` |
| Rebuild from pre + in | preorder first = root; inorder splits; build left first |
| General LCA rule | both sides found → this node |
| BST LCA | both smaller → left; both larger → right; else here |
| Going up | parent map, then BFS |
| BST inorder | sorted |
| Validate BST | bounds `(lo, hi)` carried down |
| Delete a two-child BST node | copy the successor, delete it |
| Heap rule and layout | parent `<=` children; children of `i`: `2i+1`, `2i+2` |
| Push / pop / heapify cost | `O(log n)` / `O(log n)` / `O(n)` |
| Keep the `k` largest | min-heap of size `k` |
| Max-heap in Python | negate |
| Median of a stream | max-heap low half + min-heap high half |
| Trie end marker | needed because nodes exist for every prefix |
| Word Search II | trie walked with the grid; prune |
| Maximum XOR | bitwise trie, greedy opposite bit |

### 7.4 The Level 3 test

**Time:** about 2.5 hours. No notes, no hints.

**Part A: Templates from memory.** (1) The three DFS orders and level order. (2) The diameter with a global best. (3) LCA of a binary tree. (4) Validate a BST with bounds. (5) Top-`k` with a heap. (6) Trie insert and search.

**Part B: Trace.**

*B1.* What does this return for `build_tree([1, 2, 3, 4, None, None, 5])`?

```python
def f(node):
    if node is None:
        return 0, 0
    a, b = f(node.left)
    c, d = f(node.right)
    return node.val + b + d, max(a, b) + max(c, d)
```

*B2.* Push `5, 2, 8, 1` into an empty min-heap; then pop twice. What is the list?

**Part C: Six unseen problems** (4 of 6 alone; 25 minutes easy, 45 medium).

| # | Problem | Level |
|---|---|---|
| C1 | **Leaf-Similar Trees.** Do two trees have the same leaf sequence, left to right? | easy |
| C2 | **Find Bottom Left Tree Value.** The leftmost value in the last row. | medium |
| C3 | **Count Complete Tree Nodes** faster than `O(n)`. | medium |
| C4 | **Kth Largest Element in an Array** with a heap. | medium |
| C5 | **Construct Binary Tree from Preorder and Postorder** (assume a full binary tree: every node has 0 or 2 children). | medium |
| C6 | **Maximum Width of a Binary Tree** (positions as in a complete tree; width of a level = last − first + 1). | medium |

**Staged hints:**

| # | Hint 1 | Hint 2 | Hint 3 |
|---|---|---|---|
| C1 | Collect the leaves | Any DFS order, left before right | Compare lists |
| C2 | BFS | The first node of each level | Or BFS right-to-left; the last node seen |
| C3 | Compare the leftmost and rightmost depths | Equal → perfect tree: `2^h − 1` | Otherwise recurse on both children |
| C4 | Min-heap of size `k` | The top is the answer | |
| C5 | `pre[0]` is the root; `pre[1]` is the left child's root | Find it in the postorder | Its position gives the left subtree's size |
| C6 | Number nodes: children of `i` are `2i`, `2i + 1` | BFS with positions | Width = last − first + 1 |

**Solutions.** (These use `TreeNode`, `build_tree`, `level_order` and `deque` as defined in Chapters 1 to 3.)

```python
import heapq

def leaves(node, out):
    if node:
        if not node.left and not node.right:
            out.append(node.val)
        leaves(node.left, out)
        leaves(node.right, out)
    return out

def leaf_similar(a, b):
    return leaves(a, []) == leaves(b, [])

assert leaf_similar(build_tree([3, 5, 1, 6, 2, 9, 8, None, None, 7, 4]),
                    build_tree([3, 5, 1, 6, 7, 4, 2, None, None, None, None, None, None, 9, 8])) is True

def find_bottom_left(root):
    queue = deque([root])
    while queue:
        node = queue.popleft()
        if node.right:
            queue.append(node.right)                 # right first, so the last node seen is the leftmost
        if node.left:
            queue.append(node.left)
    return node.val

assert find_bottom_left(build_tree([1, 2, 3, 4, None, 5, 6, None, None, 7])) == 7

def count_complete(root):
    if root is None:
        return 0
    lh = rh = 0
    l, r = root, root
    while l:
        lh += 1; l = l.left
    while r:
        rh += 1; r = r.right
    if lh == rh:
        return 2 ** lh - 1                          # a perfect tree
    return 1 + count_complete(root.left) + count_complete(root.right)

assert count_complete(build_tree([1, 2, 3, 4, 5, 6])) == 6
assert count_complete(None) == 0

def kth_largest_heap(nums, k):
    h = []
    for x in nums:
        heapq.heappush(h, x)
        if len(h) > k:
            heapq.heappop(h)
    return h[0]

assert kth_largest_heap([3, 2, 3, 1, 2, 4, 5, 5, 6], 4) == 4

def from_pre_post(pre, post):
    pos = {v: i for i, v in enumerate(post)}
    def build(pl, pr, ql):                          # pre[pl:pr] with its postorder starting at ql
        if pl >= pr:
            return None
        node = TreeNode(pre[pl])
        if pr - pl == 1:
            return node
        left_size = pos[pre[pl + 1]] - ql + 1       # the left child's root is last in its own postorder
        node.left = build(pl + 1, pl + 1 + left_size, ql)
        node.right = build(pl + 1 + left_size, pr, ql + left_size)
        return node
    return build(0, len(pre), 0)

assert level_order(from_pre_post([1, 2, 4, 5, 3, 6, 7], [4, 5, 2, 6, 7, 3, 1])) == [[1], [2, 3], [4, 5, 6, 7]]

def width_of_binary_tree(root):
    best, queue = 0, deque([(root, 0)])
    while queue:
        first, last = queue[0][1], queue[-1][1]
        best = max(best, last - first + 1)
        for _ in range(len(queue)):
            node, i = queue.popleft()
            i -= first                               # renumber from 0 to keep the numbers small
            if node.left:
                queue.append((node.left, 2 * i))
            if node.right:
                queue.append((node.right, 2 * i + 1))
    return best

assert width_of_binary_tree(build_tree([1, 3, 2, 5, 3, None, 9])) == 4
assert width_of_binary_tree(build_tree([1, 3, 2, 5, None, None, 9, 6, None, 7])) == 7
```

*Part B answers.* B1. The function returns `(best if this node is taken, best if not)`, which is House Robber III. Tree: `1` with children `2`, `3`; `2` has left `4`; `3` has right `5`. `f(4) = (4, 0)`, `f(5) = (5, 0)`, `f(2) = (2 + 0 + 0, 4 + 0) = (2, 4)`, `f(3) = (3, 5)`, `f(1) = (1 + 4 + 5, 4 + 5) = (10, 9)`. Returns `(10, 9)`. B2. After pushes: `[1, 2, 8, 5]`. Pop 1: move 5 up → `[5, 2, 8]` → swap with 2 → `[2, 5, 8]`. Pop 2: move 8 up → `[8, 5]` → swap → `[5, 8]`.

**Scoring.** Part A from memory, Part B correct, Part C at least 4 of 6: **pass, go to Book 5**. Otherwise redo the chapters of the patterns you missed and retest with fresh problems.

### 7.5 The cheat sheet

**Traversals:** preorder (pass down), inorder (BST sorted), postorder (combine up), BFS with `len(queue)` per level. DFS `O(h)` space, BFS `O(w)`.
**Tree recursion:** return what the parent needs in `O(1)`; carry ancestors' info as parameters (undo shared state); global best when the answer bends at a node.
**Construct / LCA / up:** root = preorder first or postorder last; inorder splits; position dict. LCA: both sides found → here. BST LCA: compare values. Parent map + BFS to go up.
**BST:** left < node < right; one path for single values; inorder for sorted order; bounds for validation; successor for deletion; prune by range.
**Heap:** list with parent `<=` children; push/pop `O(log n)`; heapify `O(n)`; opposite heap of size `k` for top `k`; heap of fronts for merges; two heaps for medians; negate for a max-heap; tie-breakers.
**Trie:** letter paths with end markers; `O(L)` operations; prefix queries; walk with a grid/text to match many words; bitwise trie for XOR.

---

## Chapter 8: Recognition training

### 8.1 The ledger: brute force to optimized

| Problem | Brute force (cost) | What it wastes | Upgrade | Final cost |
|---|---|---|---|---|
| Balanced Tree | height at every node, `O(n²)` | re-walking subtrees | return height or −1 | `O(n)` |
| Diameter | longest path from every node, `O(n²)` | re-walking | return height, record `lh + rh` | `O(n)` |
| Max Path Sum | all pairs of nodes | | global best, drop negatives | `O(n)` |
| Path Sum III | every start node × walk down, `O(n²)` | re-summing | prefix counter carried down | `O(n)` |
| Build from Pre + In | search the root in the inorder each time, `O(n²)` | linear searches | position dict + shared iterator | `O(n)` |
| LCA | root-to-node paths for both, compare | (fine, but more memory) | postorder LCA | `O(n)` |
| Distance K | | | parent map + BFS | `O(n)` |
| Validate BST | compare with the parent only | **wrong** | bounds | `O(n)` |
| Kth Smallest in BST | full inorder to a list | storing everything | stop at `k` | `O(h + k)` |
| Range Sum of BST | visit everything | out-of-range subtrees | prune | `O(n)` worst, much less typically |
| Kth Largest | sort | sorting everything | size-`k` heap / quickselect | `O(n log k)` / `O(n)` |
| Merge k Sorted Lists | merge one at a time, `O(Nk)` | repeated merging | heap of fronts | `O(N log k)` |
| Median of a Stream | sort after each insert | | two heaps | `O(log n)` per insert |
| Task Scheduler | try every order | | greedy max-heap + cooling | `O(n log 26)` |
| Starts With (many queries) | scan all words | | trie | `O(P)` |
| Word Search II | each word separately | shared prefixes | trie + one DFS per cell | far fewer paths |
| Maximum XOR | all pairs, `O(n²)` | | bitwise trie | `O(n · bits)` |

### 8.2 Look-alikes: same words, different tool

| Problem A | Problem B | The deciding fact |
|---|---|---|
| Max depth → postorder | Min depth → leaves only (BFS stops early) | A one-child node is not a leaf. |
| Diameter (any two nodes) → global best | Longest root-to-leaf path → max depth | Can the path bend? |
| Path Sum (root-to-leaf) → carry the sum | Path Sum III (any downward path) → prefix counter | Where may a path start? |
| LCA in a binary tree → postorder | LCA in a BST → compare values | Is it a BST? |
| Validate BST → bounds | Is it a complete tree → BFS, no gap before a node | Order vs shape. |
| Kth smallest in a BST → inorder | Kth smallest in an array → heap/quickselect | Is the data already ordered? |
| Top `k` largest → **min**-heap | Top `k` smallest → **max**-heap | Keep the weakest of the kept on top. |
| Merge k lists → heap of fronts | Merge 2 lists → two pointers | `k` small enough not to need a heap. |
| Exact word lookup → set | Prefix lookup → trie | Prefixes. |
| Word Search (one word) → backtracking | Word Search II (many words) → trie + backtracking | Many words share prefixes. |

### 8.3 Signal drill: 20 statements

1. The sum of the values of the deepest leaves.
2. Is a binary tree complete?
3. The second minimum value in a special tree where each node is the min of its children.
4. The closest leaf to a target node.
5. The `k` weakest rows in a binary matrix (soldiers first).
6. The smallest range that includes at least one number from each of `k` sorted lists.
7. Count good nodes in a tree.
8. The maximum product of the sums of two subtrees after removing one edge.
9. Sum of root-to-leaf binary numbers.
10. Implement an autocomplete that returns the 3 hottest sentences.
11. Flip equivalent trees (swap children any number of times).
12. Insert into a BST.
13. Furthest building you can reach with bricks and ladders.
14. The level with the maximum sum.
15. Boundary of a binary tree.
16. Kth smallest pair distance.
17. Concatenated words (words built from other words in the list).
18. Find duplicate subtrees.
19. Cousins in a binary tree (same depth, different parents).
20. Construct a string from a binary tree with parentheses.

#### Answers

| # | Pattern |
|---|---|
| 1 | BFS; sum of the last level |
| 2 | BFS; after the first missing child, no more nodes may appear |
| 3 | DFS; the root is the minimum; find the smallest value greater than it |
| 4 | parent map + BFS from the target to the first leaf |
| 5 | count soldiers (binary search per row) + heap of size `k` |
| 6 | heap of fronts, tracking the current max (`k`-way merge) |
| 7 | carry down the max so far |
| 8 | return subtree sums; global best `s × (total − s)` |
| 9 | carry down `number × 2 + bit` |
| 10 | trie with counts or top-3 per node |
| 11 | recursion: same with or without swapping children |
| 12 | one path in a BST |
| 13 | min-heap of the climbs that used ladders; replace the smallest with bricks |
| 14 | BFS with level sums |
| 15 | left boundary + leaves + reversed right boundary |
| 16 | binary search on the distance + two pointers (Book 3) |
| 17 | trie (or set) + DP over word splits (Book 6) |
| 18 | serialize each subtree (postorder) + a counter |
| 19 | BFS or DFS recording `(depth, parent)` |
| 20 | preorder with parentheses; omit an empty right child |

### 8.4 Recap

- Recognize by asking: **traversal order? up / down / global? BST order? top `k` / merge / median? prefixes?**
- Fill a ledger row for every problem; contrast look-alikes by the deciding fact; redo cold on the review calendar.

---

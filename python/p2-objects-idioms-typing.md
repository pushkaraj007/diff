# Book P2: Objects, Idioms, and Typing

*Book P2 of 4 in the Python series. Read Book P1 first. This book assumes you can write functions, loops, comprehensions, and handle exceptions.*

---

## How to use this book

In P1 you learned to solve problems with functions and built-in collections. This book teaches how to **organize code as it grows**: bundling data with behavior (classes), making your own types behave like Python's built-ins, writing the reusable tools professionals use (iterators, generators, decorators, context managers), describing your data with types, validating it with Pydantic, and proving it works with tests.

Everything in the AI books builds on this. An LLM client is an object. A tool registry is a decorator. A streamed reply is a generator. A model response is a validated Pydantic model. A test with a fake model is how you stay sane.

**How each chapter works** (the same as P1):

1. **Why this matters.**
2. **Try it first**: a small problem to attempt *before* the explanation.
3. **The idea in plain words**, with one picture.
4. **Step by step**, with short runnable examples.
5. **How to recognize it**, and 6. **how to think** about it.
7. **Tips, tricks, and memory hooks.**
8. **Traps and debugging.**
9. **Logic-building drills**, and 10. **exercises**, with answers.
11. **Interview questions.**
12. **AI engineering corner.**
13. **Recap.**

**How to study:** type every example, predict before you run, do the drills on paper first, keep your mistakes notebook, and revisit each chapter after 3 days.

**About the code.** Blocks that use only the standard library end with `assert` lines, which state what must be true. Blocks marked `# fragment` are not meant to run on their own. Blocks marked `# needs: ...` use a third-party package that you install with `uv add <name>` (for example, `pydantic` or `pytest`). Python 3.12 or newer is assumed.

---

## Contents

**Part 1: Objects**
1. Classes and objects
2. The data model: special methods
3. Properties, class methods, and encapsulation
4. Dataclasses
5. Inheritance, composition, and protocols

**Part 2: Idioms**
6. Iterators and generators
7. Decorators
8. Context managers

**Part 3: Types and validation**
9. Type hints
10. Pydantic: validating data

**Part 4: Professional practice**
11. Design patterns and clean design
12. Testing with `pytest`
13. Writing professional code
14. Mixed review and mastery checklist

---

# Part 1: Objects

---

## Chapter 1: Classes and objects

### 1.1 Why this matters

As programs grow, passing loose dictionaries and lists between functions becomes fragile: a typo in a key, a number that should never be negative, a function that forgets a rule. **Classes** let you bundle *data* and the *rules for changing it* in one place. Almost every library you use (a `Path`, a `Decimal`, a model client, a database connection) is an object. To read other people's code and to design your own, you need to understand classes clearly.

### 1.2 Try it first

You model a bank account with a dictionary and functions:

```python
# fragment
account = {"owner": "Ada", "balance": 100}

def withdraw(account, amount):
    account["balance"] -= amount
```

List **three things that can go wrong** with this design. (Hints: typos, rules, who is allowed to change what.) Compare with Section 1.4.

### 1.3 The idea in plain words

> **Picture: a cookie cutter and cookies.** A **class** is the cutter: it defines the *shape*. An **object** (an *instance*) is one cookie made with it. Every cookie has its own decorations (its own **attributes**, such as `owner` and `balance`), but they all share the same shape and the same abilities (the **methods**, such as `deposit`).

```text
class Account            <- the blueprint
   ├── account_a  owner="Ada"  balance=100      <- an object (own data)
   └── account_b  owner="Bob"  balance=20       <- another object (own data)
```

Four words to hold on to:

| Word | Meaning |
|---|---|
| **class** | the blueprint: what data an object has and what it can do |
| **object / instance** | one concrete thing built from the class |
| **attribute** | a piece of data stored on an object (`account.balance`) |
| **method** | a function that belongs to the class and works on an object (`account.deposit(50)`) |

### 1.4 Step by step

#### Your first class

```python
class Account:
    def __init__(self, owner, balance=0):
        self.owner = owner
        self.balance = balance

    def deposit(self, amount):
        if amount <= 0:
            raise ValueError("deposit must be positive")
        self.balance += amount
        return self.balance

    def withdraw(self, amount):
        if amount > self.balance:
            raise ValueError("insufficient funds")
        self.balance -= amount
        return self.balance


acct = Account("Ada", 100)
assert acct.deposit(50) == 150
assert acct.withdraw(30) == 120
assert acct.owner == "Ada"

other = Account("Bob")                 # balance defaults to 0
assert other.balance == 0
assert acct.balance == 120             # separate objects have separate data
```

**Answer to the opening question:** with a dictionary, (1) a typo (`account["balence"]`) silently creates a new key or raises later; (2) nothing stops `balance` from going negative or being set to text; (3) the functions are detached from the data, so any code anywhere can change the balance and skip the rules. The class keeps the rules next to the data.

#### `__init__` and `self`

- `__init__` is the **initializer**. Python calls it right after creating a new object, passing the arguments you gave to `Account(...)`.
- `self` is the object being worked on. It is just a *name* for the first parameter (by convention, always `self`). Python fills it in for you.

```python
acct = Account("Ada", 100)
# These two lines mean exactly the same thing:
assert acct.deposit(10) == 110
assert Account.deposit(acct, 10) == 120        # "acct.deposit(10)" is shorthand for this
```

So `acct.deposit(10)` is `Account.deposit(acct, 10)`: the object on the left becomes `self`.

#### Methods that return values versus change state

```python
class Cart:
    def __init__(self):
        self.items = {}                         # name -> (price_in_cents, quantity)

    def add(self, name, price, qty=1):
        if qty <= 0 or price < 0:
            raise ValueError("bad price or quantity")
        old_price, old_qty = self.items.get(name, (price, 0))
        self.items[name] = (price, old_qty + qty)
        return self                              # returning self allows chaining

    def total(self):
        return sum(price * qty for price, qty in self.items.values())


cart = Cart().add("pen", 150, 2).add("book", 1200)      # method chaining
assert cart.total() == 1500
```

A method that **changes** the object usually returns `None` (like `list.append`) or `self` (for chaining). A method that **computes** something returns it (like `total`). Don't mix the two confusingly.

#### Instance attributes versus class attributes

```python
class Robot:
    count = 0                      # CLASS attribute: one value shared by all robots

    def __init__(self, name):
        self.name = name           # INSTANCE attribute: each robot has its own
        Robot.count += 1


r1, r2 = Robot("R1"), Robot("R2")
assert Robot.count == 2
assert r1.name == "R1" and r2.name == "R2"
```

**How Python looks up `obj.name`:** first in the object itself, then in its class, then in the parent classes. The first match wins.

```python
class A:
    x = 1

a, b = A(), A()
a.x = 2              # creates an INSTANCE attribute on a only: it shadows the class attribute
A.x = 3              # changes the class attribute
assert (a.x, b.x) == (2, 3)
```

#### The shared-mutable-class-attribute trap

```python
class BadBag:
    items = []                         # ONE list, shared by every BadBag
    def add(self, x):
        self.items.append(x)

b1, b2 = BadBag(), BadBag()
b1.add(1)
assert b2.items == [1]                 # surprise: b2 sees b1's data


class GoodBag:
    def __init__(self):
        self.items = []                # a fresh list for each object
    def add(self, x):
        self.items.append(x)

g1, g2 = GoodBag(), GoodBag()
g1.add(1)
assert g2.items == []
```

This is the same trap as the mutable default argument (P1, Chapter 4). **Per-object data belongs in `__init__`.**

#### Looking inside objects

```python
class Point:
    def __init__(self, x, y):
        self.x, self.y = x, y

p = Point(3, 4)
assert vars(p) == {"x": 3, "y": 4}             # the object's attributes, as a dict
assert hasattr(p, "x") and not hasattr(p, "z")
assert getattr(p, "z", 0) == 0                 # safe read with a default
setattr(p, "z", 9)
assert p.z == 9
assert isinstance(p, Point)
assert type(p) is Point
```

Python lets you add attributes freely (`p.z = 9`). That flexibility is also how typos become bugs (`p.zz = 5`). Chapter 3 shows `__slots__`, and Chapter 4 shows dataclasses, which give more structure.

#### Equality and identity of objects

```python
class Tag:
    def __init__(self, name):
        self.name = name

assert Tag("a") != Tag("a")        # by default, == means "the very same object"
t = Tag("a")
assert t == t
```

To make two `Tag("a")` objects compare equal, you define `__eq__` (Chapter 2).

#### Classes, functions, or dictionaries?

| Use… | When… |
|---|---|
| a **function** | you transform inputs into an output, with no state to remember |
| a **dictionary** | you have loose, flexible key-value data (such as parsed JSON) |
| a **class** | data and the rules about it belong together, or you must keep state between calls, or several functions share the same configuration |
| a **dataclass** (Chapter 4) | the class is mostly a typed record |

Do not create a class when a function will do. A class with one method and no state is usually just a function in disguise.

### 1.5 How to recognize it

Reach for a class when you notice:

- **The same group of variables** travels together through many functions (`owner`, `balance`, `history`).
- **Rules must always hold:** a balance never negative, a queue never over capacity.
- **A function needs a lot of the same configuration** each time (a model name, a key, a timeout).
- **You keep state between calls:** a connection, a cache, a conversation.
- **Several similar things share behavior** with small differences (Chapter 5).

### 1.6 How to think: designing a class

Answer four questions:

1. **What is it?** (a noun: `Account`, `Conversation`, `Cart`)
2. **What data does it hold?** (the attributes, set in `__init__`)
3. **What can it do?** (the verbs: methods)
4. **What must always be true?** (the *invariants*: balance ≥ 0; items never empty strings; a stack never has more than its capacity)

Then:

- **One responsibility per class.** If you describe it with "and", split it.
- **Methods enforce the invariants.** Outside code should not be able to break them.
- **Tell, don't ask.** Instead of fetching an object's data and deciding for it (`if acct.balance >= x: acct.balance -= x`), tell it what to do (`acct.withdraw(x)`) and let it decide.
- **Keep `__init__` simple:** store values, validate them. Don't make network calls or read files inside `__init__`.

### 1.7 Tips, tricks, and memory hooks

- **"Class = blueprint, object = cookie."**
- **"`self` is the object on the left of the dot."**
- **"Per-object data goes in `__init__`. Shared constants go on the class."**
- **"Tell, don't ask."**
- **"Names: `PascalCase` classes, `snake_case` methods."**
- **"If a class has one method and no state, it's a function."**
- **Docstrings:** describe the class in one line under the `class` line.
- **Return `self`** from mutating methods only if chaining helps readers.
- **Use `repr`/`vars()`** to inspect an object while debugging.

### 1.8 Traps and debugging

- **Forgetting `self`** in a method definition: `TypeError: deposit() takes 1 positional argument but 2 were given`.
- **Forgetting `self.`** when using an attribute: `NameError`, or you change a local variable instead of the attribute.
- **A mutable class attribute** shared by all objects.
- **Doing heavy work in `__init__`** (network calls, big file reads), which makes objects hard to test.
- **Letting outside code change internal state** and break rules.
- **Typos in attribute names** that silently create new attributes.
- **A class used where a function would do.**
- **Debug:** `print(vars(obj))`, `print(type(obj))`, `print(obj.__class__.__mro__)`.

### 1.9 Logic-building drills

**Drill 1: Predict.**

```python
# fragment
class A:
    x = 1

a, b = A(), A()
a.x = 2
A.x = 3
print(a.x, b.x)
```

*Answer:* `2 3`.

**Drill 2: Predict.**

```python
# fragment
class Bag:
    items = []
    def add(self, x):
        self.items.append(x)

b1, b2 = Bag(), Bag()
b1.add(1)
print(b2.items)
```

*Answer:* `[1]`. The list is shared.

**Drill 3: Find the bug.**

```python
# fragment
class Stack:
    def __init__(self):
        items = []

    def push(self, x):
        self.items.append(x)
```

*Answer:* `items = []` creates a local variable that disappears. It should be `self.items = []`. Then `push` raises `AttributeError`.

**Drill 4: Design.** For a `Conversation` that stores chat messages, list the data, the methods, and one invariant. *Answer:* data: a list of messages, a maximum size; methods: `add(role, content)`, `last()`, `trim(max_messages)`, `as_list()`; invariant: every message has a non-empty `role` from an allowed set and a string `content`.

### 1.10 Exercises

1. Write a `Rectangle(width, height)` class with `area()`, `perimeter()`, and `scale(factor)`. Reject non-positive sizes.
2. Write a `Stack` class with `push`, `pop`, `peek`, `is_empty`, and a maximum capacity.
3. Write a `Counter` class that counts words (`add(word)`, `count(word)`, `most_common(n)`).
4. Write a `ShoppingCart` where prices are integer cents, with `add`, `remove`, and `total`.
5. Explain what `acct.deposit(10)` turns into. Explain why `self` appears in the definition but not in the call.
6. Write `Temperature` with `celsius` stored, and methods `to_fahrenheit()` and `to_kelvin()`. (Chapter 3 will make `celsius` safer.)

```python
class Stack:
    def __init__(self, capacity=None):
        self._items = []
        self._capacity = capacity

    def push(self, x):
        if self._capacity is not None and len(self._items) >= self._capacity:
            raise OverflowError("stack is full")
        self._items.append(x)

    def pop(self):
        if not self._items:
            raise IndexError("pop from empty stack")
        return self._items.pop()

    def peek(self):
        if not self._items:
            raise IndexError("peek at empty stack")
        return self._items[-1]

    def is_empty(self):
        return not self._items


s = Stack(capacity=2)
s.push(1); s.push(2)
assert s.peek() == 2 and s.pop() == 2 and not s.is_empty()
s.push(3)
try:
    s.push(4)
except OverflowError:
    pass
```

### 1.11 Interview questions

**Q: What is the difference between a class and an object?**
A class is a blueprint that defines attributes and methods. An object is an instance created from it, with its own data.

**Q: What does `self` mean?**
The instance on which the method is called. Python passes it automatically as the first argument.

**Q: What is the difference between an instance attribute and a class attribute?**
An instance attribute belongs to one object (set via `self.x`). A class attribute is shared by all instances (defined in the class body). Mutable class attributes are shared, which causes bugs.

**Q: What does `__init__` do? Is it a constructor?**
It initializes a newly created object. The object is actually created by `__new__`; `__init__` sets it up.

**Q: How does Python look up an attribute?**
Instance first, then the class, then parent classes (the method resolution order).

**Q: When would you use a class instead of a function?**
When data and behavior belong together, state must persist between calls, or invariants must be enforced.

### 1.12 AI engineering corner

- **An LLM client is an object:** it holds configuration (key, model, timeout) and offers methods (`complete`, `stream`). You create it once and pass it around, instead of repeating settings in every call.
- **A conversation is an object:** it holds messages and enforces rules (roles, size limits, trimming).
- **A tool registry is an object:** it maps tool names to functions and validates arguments.
- **Don't do network or file work in `__init__`:** create the client lazily or in a factory function, so tests can build the object without credentials.
- **Avoid hidden global state.** Shared mutable class attributes mean one user's conversation can leak into another's.

### 1.13 Recap

- A class is a **blueprint**, an object is a **cookie**. Attributes hold data, methods hold behavior.
- `__init__` sets up per-object data. `self` is the object on the left of the dot.
- Class attributes are shared. **Never put mutable per-object data on the class.**
- Design with four questions: what is it, what data, what can it do, what must always be true.
- Tell, don't ask. One responsibility per class. A class with no state is a function.

---

## Chapter 2: The data model: special methods

### 2.1 Why this matters

Why can you write `len(my_list)`, `a + b`, `x in items`, `for item in thing`, and `print(obj)` on built-in types, and also on *your own* classes if you want? Because Python's operations call **special methods** (also called *dunder* methods, short for "double underscore") on objects. Learn the small set that matters, and your classes will feel like built-in types: readable when printed, comparable, sortable, usable in `for` loops and as dictionary keys.

### 2.2 Try it first

```python
# fragment
class Point:
    def __init__(self, x, y):
        self.x, self.y = x, y

p = Point(1, 2)
print(p)                       # what does this show?
print(Point(1, 2) == Point(1, 2))
print(len(p))
```

What do these print, and what would you change so that the output is useful? (Compare with 2.4.)

### 2.3 The idea in plain words

> **Picture: power sockets.** Python has standard sockets: "show me as text", "are you equal to that?", "how long are you?", "can I loop over you?". If your object has a plug of the right shape (a method with the agreed name), Python plugs it in whenever that operation happens. You don't call these methods yourself. **Python calls them for you.**

```text
you write          Python actually calls
─────────────      ─────────────────────────────
len(x)             x.__len__()
x == y             x.__eq__(y)
x + y              x.__add__(y)
x[i]               x.__getitem__(i)
for a in x         iter(x), then next(...)
a in x             x.__contains__(a)
print(x)           x.__str__()
repr(x)            x.__repr__()
x(3)               x.__call__(3)
with x             x.__enter__() ... x.__exit__(...)
```

### 2.4 Step by step

#### Showing an object: `__repr__` and `__str__`

Without them, you get a useless address. With them:

```python
class Point:
    def __init__(self, x, y):
        self.x, self.y = x, y

    def __repr__(self):
        return f"Point(x={self.x!r}, y={self.y!r})"      # unambiguous, for developers

    def __str__(self):
        return f"({self.x}, {self.y})"                    # friendly, for users


p = Point(1, 2)
assert repr(p) == "Point(x=1, y=2)"
assert str(p) == "(1, 2)"
assert f"{p}" == "(1, 2)"            # f-strings use str
assert f"{p!r}" == "Point(x=1, y=2)"
assert repr([p]) == "[Point(x=1, y=2)]"      # containers show their items with repr
```

- **`__repr__`** is for *developers*: unambiguous, ideally something you could type to recreate the object. The REPL, debuggers, logs, and lists use it. **Always write at least `__repr__`.**
- **`__str__`** is for *users*. If missing, Python falls back to `__repr__`.

#### Equality and hashing: `__eq__` and `__hash__`

```python
class Point:
    def __init__(self, x, y):
        self.x, self.y = x, y

    def __eq__(self, other):
        if not isinstance(other, Point):
            return NotImplemented            # "I don't know how to compare with that"
        return (self.x, self.y) == (other.x, other.y)

    def __hash__(self):
        return hash((self.x, self.y))        # equal objects MUST have equal hashes


assert Point(1, 2) == Point(1, 2)
assert Point(1, 2) != Point(2, 1)
assert Point(1, 2) != "not a point"
assert len({Point(1, 2), Point(1, 2), Point(3, 4)}) == 2      # usable in sets
assert {Point(1, 2): "a"}[Point(1, 2)] == "a"                  # and as dictionary keys
```

**The rule:** objects that are equal **must** have equal hashes. If you define `__eq__` and not `__hash__`, Python sets `__hash__` to `None` and the object becomes unhashable:

```python
class Bare:
    def __init__(self, x):
        self.x = x
    def __eq__(self, other):
        return isinstance(other, Bare) and self.x == other.x

try:
    hash(Bare(1))
except TypeError:
    pass                                    # unhashable type
```

Only make objects hashable if they are **immutable** (their hash must never change while they sit in a set or dictionary). Chapter 4's `frozen=True` dataclasses do this correctly for you.

Returning `NotImplemented` (not raising an error) lets Python try the other side's method, or fall back to "not equal".

#### Ordering: `__lt__` and `total_ordering`

`sorted`, `min`, `max`, and `heapq` only need `<`. Define `__lt__` and use `functools.total_ordering` to get the rest from `__eq__` and `__lt__`:

```python
from functools import total_ordering

@total_ordering
class Version:
    def __init__(self, text):
        self.parts = tuple(int(p) for p in text.split("."))

    def __eq__(self, other):
        return self.parts == other.parts

    def __lt__(self, other):
        return self.parts < other.parts

    def __repr__(self):
        return f"Version('{'.'.join(map(str, self.parts))}')"


assert Version("1.10.0") > Version("1.9.9")          # numeric, not text, comparison
assert sorted([Version("2.0"), Version("1.5"), Version("1.10")])[0] == Version("1.5")
assert max(Version("1.2"), Version("1.10")) == Version("1.10")
assert Version("1.2") <= Version("1.2")
```

(`"1.10" < "1.9"` as text is `True`, which is wrong for versions. A class fixes that.)

#### Making a container: `__len__`, `__getitem__`, `__contains__`, `__iter__`

```python
class Playlist:
    def __init__(self, songs):
        self._songs = list(songs)

    def __len__(self):
        return len(self._songs)

    def __getitem__(self, index):                    # also gives slicing and iteration
        return self._songs[index]

    def __contains__(self, song):
        return song in self._songs

    def __iter__(self):
        return iter(self._songs)

    def __repr__(self):
        return f"Playlist({self._songs!r})"


pl = Playlist(["a", "b", "c"])
assert len(pl) == 3
assert pl[0] == "a" and pl[-1] == "c"
assert pl[1:] == ["b", "c"]                          # slicing works because the list handles it
assert "b" in pl
assert [s.upper() for s in pl] == ["A", "B", "C"]    # looping works
assert list(reversed(pl)) == ["c", "b", "a"]         # reversed uses __len__ and __getitem__
assert bool(Playlist([])) is False                   # truthiness: __len__ == 0 means falsy
```

Once an object has `__len__` and `__getitem__`, many built-ins work with it. Truthiness comes from `__bool__`, or, if missing, from `__len__`.

#### Arithmetic and other operators

```python
import math

class Vector:
    def __init__(self, x, y):
        self.x, self.y = x, y

    def __add__(self, other):
        return Vector(self.x + other.x, self.y + other.y)

    def __mul__(self, k):                            # vector * number
        return Vector(self.x * k, self.y * k)

    __rmul__ = __mul__                               # number * vector

    def __abs__(self):
        return math.hypot(self.x, self.y)

    def __neg__(self):
        return Vector(-self.x, -self.y)

    def __bool__(self):
        return bool(self.x or self.y)

    def __eq__(self, other):
        return isinstance(other, Vector) and (self.x, self.y) == (other.x, other.y)

    def __repr__(self):
        return f"Vector({self.x}, {self.y})"


v = Vector(3, 4)
assert v + Vector(1, 1) == Vector(4, 5)
assert v * 2 == Vector(6, 8)
assert 2 * v == Vector(6, 8)
assert abs(v) == 5.0
assert -v == Vector(-3, -4)
assert not Vector(0, 0) and v
```

`__radd__` and `__rmul__` handle "the other operand is on the left" (`2 * v`). `+=` uses `__iadd__` if present, otherwise `__add__`.

**Use operator overloading only when the meaning is obvious** (vectors, money, matrices). `cart + item` is cute but unclear, so write `cart.add(item)`.

#### Callable objects: `__call__`

```python
class Multiplier:
    def __init__(self, factor):
        self.factor = factor

    def __call__(self, x):
        return x * self.factor


double = Multiplier(2)
assert double(21) == 42
assert list(map(Multiplier(3), [1, 2])) == [3, 6]
assert callable(double)
```

A callable object is like a closure (P1, Chapter 10) that can also carry more data and methods.

#### Context managers: `__enter__` and `__exit__`

You saw a preview in P1 (Chapter 17). Chapter 8 covers them fully.

#### A tour of other special methods

| Method | Called by | Notes |
|---|---|---|
| `__setitem__`, `__delitem__` | `x[i] = v`, `del x[i]` | make a mutable container |
| `__next__` | `next(x)` | with `__iter__`: iterator protocol (Chapter 6) |
| `__getattr__` | reading a missing attribute | used for proxies and dynamic objects. Use sparingly |
| `__setattr__` | every attribute assignment | can enforce immutability |
| `__format__` | `format(x, spec)`, f-strings | custom format specs |
| `__enter__`, `__exit__` | `with` | Chapter 8 |
| `__init_subclass__` | when a subclass is defined | registries and plugin systems |
| `__del__` | object destruction | **avoid**: timing is unpredictable. Use context managers |

### 2.5 How to recognize it

- You print an object and see `<__main__.Thing object at 0x...>`: add `__repr__`.
- Two equal-looking objects are not `==`: add `__eq__` (and `__hash__` if immutable).
- You want `sorted(objects)` or `max(objects)`: add `__lt__`.
- You want `len(x)`, `x[i]`, `for a in x`, `a in x`: container methods.
- The object behaves like a number or vector: operators.
- You want to call the object like a function: `__call__`.

### 2.6 How to think

1. **What built-in operations would a user expect on this thing?** Printing, comparing, sorting, looping, measuring? Implement those, and no more.
2. **`__repr__` first.** It is the best debugging aid you can add in one line.
3. **Equality and hashing go together.** Mutable objects should normally **not** be hashable. Immutable value objects should be.
4. **Be consistent with built-ins:** `__len__` returns an `int`, `__eq__` returns a boolean or `NotImplemented`, `__lt__` implies a total order.
5. **Don't be too clever.** If an operator's meaning isn't obvious, use a named method.

### 2.7 Tips, tricks, and memory hooks

- **"`repr` for developers, `str` for users."**
- **"Equal objects must hash equal."**
- **"`NotImplemented`, not an exception, for unknown types."**
- **"`__len__` and `__getitem__` buy you a lot."**
- **"Python calls dunders. You don't."** Write `len(x)`, not `x.__len__()`.
- **`@total_ordering`** gives all comparisons from `__eq__` and one of `__lt__`, etc.
- **`isinstance(other, Point)`** in `__eq__` avoids crashes when compared with other types.
- **Dataclasses (Chapter 4) generate `__init__`, `__repr__`, `__eq__` for you.** Write them by hand to *understand* them, then let dataclasses do the work.

### 2.8 Traps and debugging

- **Defining `__eq__` without `__hash__`:** the object becomes unhashable.
- **Mutable hashable objects:** change one while it is in a set and it can never be found again.
- **`__repr__` that raises an error:** it breaks debuggers and logs.
- **`__eq__` that assumes `other` has the same attributes:** raises `AttributeError` on comparison with a different type.
- **`__str__` returning something that isn't a string.**
- **Overloading operators in surprising ways.**
- **Forgetting `__rmul__`/`__radd__`** so `2 * v` fails.
- **Infinite recursion in `__repr__`** when two objects refer to each other.
- **Debug:** `dir(obj)` lists the methods an object has, including the special ones.

### 2.9 Logic-building drills

**Drill 1: Predict** the "Try it first" snippet. *Answers:* `<__main__.Point object at 0x...>`, `False`, and `TypeError: object of type 'Point' has no len()`. Add `__repr__`, `__eq__`, and (if you want `len`) `__len__`.

**Drill 2: Which methods make this work?**

```python
# fragment
deck = Deck()
for card in deck: ...
len(deck)
deck[0]
"ace" in deck
```

*Answer:* `__len__` and `__getitem__` (iteration, `in`, and indexing all follow from those), or `__iter__` and `__contains__` explicitly.

**Drill 3: Find the bug.**

```python
# fragment
class Money:
    def __init__(self, cents):
        self.cents = cents
    def __eq__(self, other):
        return self.cents == other.cents

print(Money(5) == 5)
print({Money(5)})
```

*Answer:* `Money(5) == 5` raises `AttributeError` (an `int` has no `.cents`), so use `isinstance` and return `NotImplemented`. `{Money(5)}` raises `TypeError` (no `__hash__`). Decide whether `Money` is immutable. If so, add `__hash__`.

**Drill 4: Write** `Money` as an immutable value object:

```python
class Money:
    __slots__ = ("_cents",)

    def __init__(self, cents):
        if not isinstance(cents, int):
            raise TypeError("cents must be an int")
        object.__setattr__(self, "_cents", cents)

    @property
    def cents(self):
        return self._cents

    def __setattr__(self, name, value):
        raise AttributeError("Money is immutable")

    def __eq__(self, other):
        return isinstance(other, Money) and self._cents == other._cents

    def __hash__(self):
        return hash(self._cents)

    def __lt__(self, other):
        return self._cents < other._cents

    def __add__(self, other):
        return Money(self._cents + other._cents)

    def __repr__(self):
        return f"Money({self._cents})"

    def __str__(self):
        return f"${self._cents // 100}.{self._cents % 100:02d}"


assert Money(250) + Money(75) == Money(325)
assert str(Money(325)) == "$3.25"
assert sorted([Money(5), Money(1)])[0] == Money(1)
assert len({Money(5), Money(5)}) == 1
try:
    Money(5).cents = 9
except AttributeError:
    pass
```

### 2.10 Exercises

1. Add `__repr__` and `__eq__` to your `Rectangle` from Chapter 1.
2. Write `Matrix2` (2×2) with `+`, `*` (matrix product), `==`, `repr`.
3. Write `Deck` (a list of card strings) with `len`, indexing, iteration, `in`, and `shuffle(seed)`.
4. Write `Interval(start, end)` with `__contains__` (is a number inside), `__len__` (end - start), and `__and__` (intersection, or `None`).
5. Write `CallCounter` that wraps a function and counts how many times it was called, using `__call__`.
6. Explain why `{[1]: 2}` fails but `{Point(1, 2): 2}` works once `__hash__` is defined.

*Answers.* (5)

```python
class CallCounter:
    def __init__(self, func):
        self.func = func
        self.calls = 0

    def __call__(self, *args, **kwargs):
        self.calls += 1
        return self.func(*args, **kwargs)

counted = CallCounter(len)
assert counted("abc") == 3 and counted([1]) == 1 and counted.calls == 2
```

(6) Lists are mutable and have no hash. A `Point` with a stable `__hash__` is hashable.

### 2.11 Interview questions

**Q: What are dunder (magic) methods?**
Methods with double-underscore names that Python calls implicitly to implement built-in behavior such as printing, comparison, arithmetic, iteration, and context management.

**Q: What is the difference between `__str__` and `__repr__`?**
`__repr__` is an unambiguous developer representation (used by the REPL, logs, and containers). `__str__` is a user-friendly string used by `print` and `str()`. `__str__` defaults to `__repr__`.

**Q: If you define `__eq__`, what happens to `__hash__`?**
Python sets `__hash__` to `None` unless you also define it, making instances unhashable. Equal objects must have equal hashes, and only immutable objects should be hashable.

**Q: How do you make a class iterable?**
Define `__iter__` returning an iterator (often a generator), or define `__getitem__` with integer indexes starting at 0.

**Q: What does returning `NotImplemented` mean?**
"I don't know how to handle this operand type." Python then tries the reflected operation on the other operand, or raises `TypeError`.

**Q: What is `functools.total_ordering`?**
A class decorator that fills in the remaining comparison methods given `__eq__` and one ordering method.

### 2.12 AI engineering corner

- **`__repr__` for messages, prompts, and results** makes logs readable: `Message(role='user', content='Hi')` is far more useful than an address.
- **Hashable, immutable value objects** (a model name plus parameters) make good **cache keys**: `cache[(prompt, params)]`.
- **A client with `__call__`** lets you pass `llm` around as if it were a function, and swap in a fake with the same call signature for tests.
- **Container methods on a `Conversation`:** `len(conv)` for message count, `conv[-1]` for the latest, `for m in conv` to render the prompt.
- **`__eq__` on result objects** makes test assertions clean: `assert parse(text) == Result(...)`.
- **Avoid clever operators** in AI code. Clarity beats cuteness when you debug at 2 a.m.

### 2.13 Recap

- Python's built-in operations call **special methods**: `len` → `__len__`, `==` → `__eq__`, `for` → `__iter__`, `print` → `__str__`.
- Always write `__repr__`. Equal objects must hash equal, and only immutable objects should be hashable.
- `__lt__` (plus `total_ordering`) gives sorting. `__len__` and `__getitem__` give a container. `__call__` makes objects callable.
- Return `NotImplemented` for unknown operand types.
- Overload operators only when the meaning is obvious.

---

## Chapter 3: Properties, class methods, and encapsulation

### 3.1 Why this matters

How do you let outside code *read and write* an attribute, while still enforcing rules (a temperature can't be below absolute zero; a name can't be empty), without forcing everyone to call `get_x()` and `set_x()` like in older languages? Python's answer is the **property**. This chapter also covers alternative constructors (`@classmethod`), utility methods (`@staticmethod`), and how Python approaches privacy.

### 3.2 Try it first

You wrote a `Temperature` class that stores `celsius`. Hundreds of lines of code already use `t.celsius = 20`. You now need to reject values below -273.15, without changing any of those lines. How? (Compare with 3.4.)

### 3.3 The idea in plain words

> **Picture: a reception desk.** Visitors (other code) talk to the front desk, not to the filing cabinets behind it. The desk looks like a simple counter ("give me the temperature", "set the temperature"), but behind it, staff can check, convert, and refuse. A **property** is a method that *looks like* an attribute from the outside.

```text
t.celsius = 25     ──►   looks like plain assignment
                         actually runs the setter, which can validate
print(t.celsius)   ──►   looks like plain reading
                         actually runs the getter, which can compute
```

### 3.4 Step by step

#### Properties

```python
class Temperature:
    def __init__(self, celsius):
        self.celsius = celsius                 # goes through the setter below

    @property
    def celsius(self):
        return self._celsius

    @celsius.setter
    def celsius(self, value):
        if value < -273.15:
            raise ValueError("below absolute zero")
        self._celsius = value

    @property
    def fahrenheit(self):                      # a computed, read-only property
        return self._celsius * 9 / 5 + 32


t = Temperature(25)
assert t.celsius == 25
t.celsius = 30                                  # still looks like a plain attribute
assert t.fahrenheit == 86.0
try:
    t.celsius = -300
except ValueError:
    pass
try:
    t.fahrenheit = 100                          # no setter: read-only
except AttributeError:
    pass
```

**Answer to the opening question:** change `celsius` from a plain attribute to a property. Every existing line `t.celsius = 20` keeps working, and now it validates. This is why Python code doesn't need `get_x`/`set_x` from day one: you can start with a plain attribute and upgrade to a property later without breaking users.

Notice the **underscore** name `_celsius`: the property `celsius` is the public interface, and `_celsius` holds the real value.

#### Computed and cached properties

```python
from functools import cached_property

class Document:
    def __init__(self, text):
        self.text = text

    @property
    def word_count(self):                      # recomputed each time
        return len(self.text.split())

    @cached_property
    def unique_words(self):                    # computed once, then stored on the object
        return len(set(self.text.lower().split()))


d = Document("the cat and the hat")
assert d.word_count == 5
assert d.unique_words == 4
```

Use a plain property for cheap or always-fresh values, and `cached_property` for expensive values that don't change.

#### Privacy by convention

Python has no truly private attributes. Instead there are conventions:

| Name | Meaning |
|---|---|
| `name` | public: part of the interface |
| `_name` | "internal, please don't touch" (a convention) |
| `__name` | **name mangling**: stored as `_ClassName__name` to avoid accidental clashes in subclasses (not security) |

```python
class Secretive:
    def __init__(self):
        self._internal = 1
        self.__mangled = 2

s = Secretive()
assert s._internal == 1                       # works, but you are being rude
assert s._Secretive__mangled == 2             # the mangled name
try:
    s.__mangled
except AttributeError:
    pass
```

The Python attitude: *we are all consenting adults.* Mark internals with `_`, document the public interface, and trust users to respect it. Don't use `__name` for privacy. It exists to avoid name clashes in inheritance.

#### Class methods: alternative constructors

A `@classmethod` receives the **class** (`cls`) instead of an instance. Its classic use is a different way to build an object:

```python
class Duration:
    def __init__(self, seconds):
        if seconds < 0:
            raise ValueError("negative duration")
        self.seconds = seconds

    @classmethod
    def from_minutes(cls, minutes):
        return cls(minutes * 60)

    @classmethod
    def parse(cls, text):                       # "1h30m" or "45m" or "90s"
        total, number = 0, ""
        units = {"h": 3600, "m": 60, "s": 1}
        for ch in text:
            if ch.isdigit():
                number += ch
            elif ch in units and number:
                total += int(number) * units[ch]
                number = ""
            else:
                raise ValueError(f"bad duration: {text!r}")
        if number:
            raise ValueError(f"bad duration: {text!r}")
        return cls(total)

    def __repr__(self):
        return f"Duration({self.seconds})"


assert Duration.from_minutes(2).seconds == 120
assert Duration.parse("1h30m").seconds == 5400
assert Duration.parse("45m").seconds == 2700
try:
    Duration.parse("abc")
except ValueError:
    pass
```

Using `cls(...)` rather than `Duration(...)` means subclasses build the right type. Common names: `from_dict`, `from_json`, `from_env`, `parse`, `default`.

#### Static methods: utilities that live in the class's namespace

A `@staticmethod` gets neither `self` nor `cls`. It is a plain function placed in the class for organization:

```python
class Text:
    @staticmethod
    def is_blank(s):
        return not s or s.isspace()

assert Text.is_blank("   ") and not Text.is_blank("a")
```

If a static method does not need to live in a class, a module-level function is usually clearer.

#### Summary of the three method kinds

| Kind | First parameter | Use it for |
|---|---|---|
| instance method | `self` (the object) | working with one object's data |
| `@classmethod` | `cls` (the class) | alternative constructors, class-wide behavior |
| `@staticmethod` | nothing | a helper related to the class |

#### `__slots__`: a fixed set of attributes

```python
class Pixel:
    __slots__ = ("x", "y")                     # only these attributes allowed

    def __init__(self, x, y):
        self.x, self.y = x, y

p = Pixel(1, 2)
try:
    p.z = 3                                    # typo-protection: no new attributes
except AttributeError:
    pass
```

`__slots__` saves memory when you have millions of small objects and catches typos. Don't add it by default.

#### Constants and class-level configuration

```python
class Retry:
    MAX_ATTEMPTS = 3                            # a class-level constant (UPPER_CASE)
    DELAYS = (0.5, 1.0, 2.0)                    # a tuple: immutable, safe to share

    def delay_for(self, attempt):
        return self.DELAYS[min(attempt, len(self.DELAYS)) - 1]

assert Retry().delay_for(1) == 0.5
assert Retry().delay_for(10) == 2.0
```

#### Immutable objects by design

When an object should never change after creation (a configuration, a message, a money amount), enforce it, because immutable objects can be shared safely and used as keys. Chapter 4's `@dataclass(frozen=True)` is the easy way. You can also use a read-only property over a private attribute, as in the `Money` class from Chapter 2.

### 3.5 How to recognize it

- "Validate whenever this value is set" → property setter.
- "This value is derived from other attributes" → computed property.
- "Expensive to compute, don't repeat" → `cached_property`.
- "I need `Thing.from_xxx(...)`" → classmethod.
- "A helper that doesn't use `self`" → static method or a module function.
- "These objects must never change" → immutability.

### 3.6 How to think

1. **Public interface first.** What should callers do with this object? That is the set of methods and properties. Everything else is `_internal`.
2. **Start simple.** Use a plain attribute. Upgrade to a property **when** you need validation or computation. Callers won't notice.
3. **Make invalid states unrepresentable.** If a value can't be negative, check in the setter and in `__init__`. (Calling the setter from `__init__` means you write the check once.)
4. **One way to build, many entry points.** `__init__` takes the core data. Class methods adapt other inputs into it.
5. **A property should be cheap and not surprising.** If it takes seconds, or makes a network call, make it a method (`load()`), because a property that looks like an attribute should behave like one.

### 3.7 Tips, tricks, and memory hooks

- **"A property is an attribute with a brain."**
- **"Underscore means please don't."**
- **"`classmethod` builds, `staticmethod` helps, instance methods act."**
- **"Start plain, upgrade to a property later."**
- **"Validate in the setter, and call the setter from `__init__`."**
- **"Properties must be cheap."**
- Computed values (area, full name) are better as properties than as stored data that can fall out of sync.
- Don't write a getter and a setter that only pass the value through. Use a plain attribute.

### 3.8 Traps and debugging

- **Infinite recursion:** a property named `x` that reads `self.x` inside itself (use `self._x`).
- **Setting an attribute in `__init__` that bypasses validation** (`self._celsius = value` instead of `self.celsius = value`).
- **Expensive or side-effecting property** that surprises callers.
- **A property with no setter** raises `AttributeError` on assignment (that is the point, but surprising if you forgot).
- **`@classmethod` vs `@staticmethod` confusion:** only classmethods receive `cls` and work well with subclasses.
- **Name mangling used as "privacy":** it isn't.
- **`cached_property` on a mutable object:** the cached value goes stale when the inputs change.
- **Forgetting `@property` on one of two same-named methods** (the getter and the setter must share the name).

### 3.9 Logic-building drills

**Drill 1: Find the bug.**

```python
# fragment
class Person:
    @property
    def name(self):
        return self.name
```

*Answer:* infinite recursion (`RecursionError`): the property reads itself. Store the value in `self._name` and return that.

**Drill 2: Predict.**

```python
# fragment
class A:
    @classmethod
    def make(cls):
        return cls()

class B(A):
    pass

print(type(B.make()).__name__)
```

*Answer:* `B`. Because `make` uses `cls`, a subclass builds its own type.

**Drill 3: Write** `Percentage` with a `value` property that must stay between 0 and 100, a `fraction` read-only property (value / 100), and a classmethod `from_fraction`:

```python
class Percentage:
    def __init__(self, value):
        self.value = value

    @property
    def value(self):
        return self._value

    @value.setter
    def value(self, v):
        if not 0 <= v <= 100:
            raise ValueError("percentage must be between 0 and 100")
        self._value = v

    @property
    def fraction(self):
        return self._value / 100

    @classmethod
    def from_fraction(cls, fraction):
        return cls(fraction * 100)

    def __repr__(self):
        return f"Percentage({self._value})"


p = Percentage(25)
assert p.fraction == 0.25
assert Percentage.from_fraction(0.5).value == 50
try:
    p.value = 120
except ValueError:
    pass
assert p.value == 25
```

### 3.10 Exercises

1. Add validation to your `Rectangle` so `width` and `height` are properties that reject non-positive values, plus a computed `area` property.
2. Write `User` with `first`, `last` and a computed `full_name` property with a setter that splits a full name.
3. Write `Config.from_dict(d)` and `Config.from_env(prefix)` class methods (read from `os.environ`).
4. Write `LazyFile(path)` with a `cached_property` `lines` that reads the file once.
5. Explain when to use a property, a method, or a plain attribute.
6. Explain why a subclass of `Duration` still gets the right type from `from_minutes`.

*Answers.* (5) Plain attribute: simple data with no rules. Property: attribute-like access with validation or cheap computation. Method: an action, anything slow or with side effects, or taking arguments.

### 3.11 Interview questions

**Q: What is a property and why use it?**
A method exposed as an attribute, allowing validation and computation behind attribute-style access, and letting you change the implementation without changing the interface.

**Q: What is the difference between `@classmethod` and `@staticmethod`?**
A classmethod receives the class as `cls` and is used for alternative constructors and class-level logic. A staticmethod receives no implicit argument and is just a namespaced function.

**Q: Does Python have private attributes?**
Not enforced. A leading underscore is a convention for "internal". Double underscores trigger name mangling, which avoids accidental clashes in subclasses but isn't real privacy.

**Q: When should you use `__slots__`?**
For many small instances where memory matters, or to prevent accidental new attributes. It removes the per-instance `__dict__`.

**Q: What is `cached_property`?**
A property that computes its value once on first access and stores it on the instance.

**Q: How do you make an object immutable in Python?**
Use a frozen dataclass, a named tuple, or read-only properties with a `__setattr__` that raises. Immutability allows safe sharing and hashing.

### 3.12 AI engineering corner

- **Validation in setters** protects parameters: `temperature` between 0 and 2, `max_tokens` positive. A bad value then fails *at assignment*, not deep inside a request.
- **Class methods as constructors:** `LLMClient.from_env()` reads settings from environment variables, `Message.from_dict(data)` rebuilds a message from JSON.
- **Computed properties:** `conversation.token_estimate`, `result.cost`.
- **Immutable configuration:** a frozen settings object passed everywhere is safe to share across threads and requests.
- **Keep properties cheap:** a property that calls a model is a trap. Make that an explicit method (`complete()`).

### 3.13 Recap

- A **property** looks like an attribute but runs code: validate on set, compute on get. Start plain, upgrade later.
- `_name` means internal. Python privacy is by convention.
- `@classmethod` (gets `cls`) builds objects in alternative ways. `@staticmethod` is a namespaced helper.
- `cached_property` computes once. `__slots__` fixes the attribute set.
- Make invalid states impossible, and keep properties cheap and unsurprising.

---

## Chapter 4: Dataclasses

### 4.1 Why this matters

Many classes are just **typed records**: a few named fields and not much else (a message, a point, a configuration, a result). Writing `__init__`, `__repr__`, and `__eq__` by hand for each is boring and error-prone. The `@dataclass` decorator writes them for you from a list of annotated fields. Dataclasses are the standard way to model plain data in modern Python, and you will use them constantly for AI messages, settings, tool calls, and evaluation records.

### 4.2 Try it first

Write a `Message` class with `role` and `content` that (a) prints readably, (b) compares equal when both fields match, and (c) can be used as a dictionary key. Count how many methods you had to write by hand. Then see how short it becomes in 4.4.

### 4.3 The idea in plain words

> **Picture: a form to fill in.** You declare the boxes on the form (the fields and their types). The dataclass machine prints the form, compares two filled-in forms box by box, and copies them. You only describe *what the form contains*.

```python
# fragment: this
@dataclass
class Point:
    x: float
    y: float

# is roughly the same as writing __init__, __repr__ and __eq__ by hand.
```

### 4.4 Step by step

#### The basics

```python
from dataclasses import dataclass, field, asdict, astuple, replace, fields

@dataclass
class Point:
    x: float
    y: float = 0.0              # a field with a default value

p = Point(1.5)
assert p == Point(1.5, 0.0)                     # __eq__ compares all fields
assert repr(p) == "Point(x=1.5, y=0.0)"         # __repr__ is generated
assert p.x == 1.5
p.y = 4.0                                        # mutable by default
assert asdict(p) == {"x": 1.5, "y": 4.0}
assert astuple(p) == (1.5, 4.0)
assert [f.name for f in fields(p)] == ["x", "y"]
```

Only **annotated** class-level names become fields. `x = 5` with no annotation is just a class attribute.

#### Mutable defaults need `default_factory`

```python
from dataclasses import dataclass, field

@dataclass
class Item:
    name: str
    price_cents: int
    tags: list[str] = field(default_factory=list)       # a NEW list for each object

a, b = Item("pen", 150), Item("pen", 150)
a.tags.append("office")
assert b.tags == []
assert a != b                                             # tags differ now

try:
    @dataclass
    class Bad:
        tags: list = []                                   # dataclasses refuse this trap
except ValueError:
    pass
```

#### Frozen (immutable) and hashable

```python
from dataclasses import dataclass, FrozenInstanceError, replace

@dataclass(frozen=True)
class Coord:
    lat: float
    lon: float

c = Coord(1.0, 2.0)
try:
    c.lat = 5.0
except FrozenInstanceError:                               # a subclass of AttributeError
    pass

assert {c: "home"}[Coord(1.0, 2.0)] == "home"             # frozen + eq => hashable: usable as a key
assert replace(c, lat=9.0) == Coord(9.0, 2.0)              # make a modified COPY
```

Use `frozen=True` for values that should never change: messages, settings, cache keys. To "change" one, create a new object with `replace`.

#### Ordering, keyword-only, and slots

```python
from dataclasses import dataclass

@dataclass(order=True)
class Version:
    major: int
    minor: int

assert Version(1, 10) > Version(1, 9)                     # compares fields in order, like a tuple
assert sorted([Version(2, 0), Version(1, 5)])[0] == Version(1, 5)


@dataclass(kw_only=True)                                  # all fields must be given by name
class Options:
    model: str
    temperature: float = 0.0
    max_tokens: int = 500

opts = Options(model="small", temperature=0.2)
assert opts.max_tokens == 500
try:
    Options("small")                                      # TypeError: positional not allowed
except TypeError:
    pass


@dataclass(slots=True)                                    # less memory, no accidental attributes
class Cell:
    row: int
    col: int

cell = Cell(1, 2)
try:
    cell.value = 3
except AttributeError:
    pass
```

#### Validation and derived fields: `__post_init__`

`__post_init__` runs right after the generated `__init__`:

```python
from dataclasses import dataclass, field

@dataclass(frozen=True)
class Message:
    role: str
    content: str

    def __post_init__(self):
        if self.role not in {"system", "user", "assistant"}:
            raise ValueError(f"invalid role: {self.role!r}")
        if not self.content.strip():
            raise ValueError("content must not be empty")


assert Message("user", "Hi").role == "user"
try:
    Message("robot", "Hi")
except ValueError:
    pass


@dataclass
class Rect:
    w: float
    h: float
    area: float = field(init=False)                       # computed, not passed in

    def __post_init__(self):
        self.area = self.w * self.h

assert Rect(2, 3).area == 6
```

#### Controlling individual fields

```python
from dataclasses import dataclass, field

@dataclass
class Job:
    name: str
    secret: str = field(repr=False)                        # hidden from repr (and logs)
    attempts: int = field(default=0, compare=False)         # ignored by ==

j = Job("sync", "token-123")
assert "token-123" not in repr(j)
assert Job("sync", "token-123", attempts=5) == j
```

#### Dataclass versus the alternatives

| Tool | Best for | Validation | Mutable | Notes |
|---|---|---|---|---|
| `dict` | loose, dynamic data (parsed JSON) | none | yes | typos create silent bugs |
| `tuple` / `namedtuple` | tiny fixed records | none | no | positional, lightweight |
| **`@dataclass`** | typed records inside your program | manual (`__post_init__`) | yes (or frozen) | no automatic type checking at runtime |
| `TypedDict` | type hints for dict-shaped data | none at runtime | yes | a hint only |
| **Pydantic model** (Chapter 10) | data from **outside** (JSON, APIs, config, model replies) | **automatic** | yes (or frozen) | parses and converts types |
| plain class | real behavior and rules | manual | yes | when logic dominates |

A good rule: **dataclass for data you create yourself, Pydantic for data that arrives from outside.**

#### Dataclasses do not check types

```python
from dataclasses import dataclass

@dataclass
class P:
    x: int

assert P("not an int").x == "not an int"       # type hints are NOT enforced at runtime
```

Annotations are documentation for you and for tools such as mypy (Chapter 9). For automatic checking, use Pydantic.

#### Inheritance and field order

```python
from dataclasses import dataclass

@dataclass
class Base:
    id: int

@dataclass
class Child(Base):
    name: str = "unnamed"

assert Child(7).name == "unnamed"
assert repr(Child(7, "x")) == "Child(id=7, name='x')"

try:
    @dataclass
    class WrongOrder:
        a: int = 0
        b: int                                     # a field without a default after one with a default
except TypeError:
    pass
```

### 4.5 How to recognize it

You want a dataclass when:

- You are about to write `__init__` with nothing but `self.a = a; self.b = b`.
- You pass the same group of values around (a message, a result, a settings object).
- You need equality, readable printing, or a copy-with-changes.
- You want an immutable value (`frozen=True`).

### 4.6 How to think

1. **List the fields and their types.** That *is* the design.
2. **Mutable or frozen?** If it is a value that other code might share (settings, messages, keys), make it frozen. Frozen objects are safer to pass around and can be dictionary keys.
3. **Where do the rules go?** Simple rules in `__post_init__`. Complex validation of untrusted data → Pydantic.
4. **Defaults:** immutable defaults inline, mutable ones with `default_factory`.
5. **Keep behavior small.** If a class grows lots of logic, it is becoming a regular class that happens to use `@dataclass` for its fields. That's fine.

### 4.7 Tips, tricks, and memory hooks

- **"Annotate the fields, let `@dataclass` write the boring methods."**
- **"`default_factory` for lists and dicts."**
- **"Frozen for values. `replace` to change."**
- **"Dataclass for mine, Pydantic for theirs."**
- `field(repr=False)` keeps secrets out of logs and tracebacks.
- `kw_only=True` makes constructors with many fields readable and safe.
- `asdict` is handy for JSON: `json.dumps(asdict(obj))` (nested dataclasses convert too).
- Add `slots=True` when you create very many small objects.

### 4.8 Traps and debugging

- **A mutable default** (`= []`) raises `ValueError`. Use `default_factory`.
- **A non-default field after a default one** raises `TypeError`.
- **Expecting type enforcement.** It does not happen.
- **`frozen=True` with a list field:** the list inside can still change (the object "freezes" the attribute binding, not the list's contents). Use tuples for frozen objects.
- **Using a mutable dataclass as a dictionary key:** with `eq=True` and no `frozen`, `__hash__` is set to `None`, so it is unhashable.
- **A field with no annotation** is silently not a field.
- **`__post_init__` forgetting to call `super().__post_init__()`** in subclasses that need it.
- **Debug:** `print(obj)` is already readable. `fields(obj)` lists the fields.

### 4.9 Logic-building drills

**Drill 1: Predict.**

```python
# fragment
from dataclasses import dataclass, field

@dataclass
class Box:
    items: list = field(default_factory=list)

a, b = Box(), Box()
a.items.append(1)
print(b.items, a == b)
```

*Answer:* `[] False`.

**Drill 2: What's wrong?**

```python
# fragment
@dataclass(frozen=True)
class Config:
    models: list

c = Config(["a"])
c.models.append("b")
```

*Answer:* `append` succeeds, because freezing blocks reassignment of `c.models` but not mutation of the list. Use a tuple: `models: tuple[str, ...]`.

**Drill 3: Write** a frozen `ToolCall` with `name`, `arguments` (a dictionary), and an `id`, with validation that `name` is non-empty, plus a helper `from_dict`:

```python
from dataclasses import dataclass, field

@dataclass(frozen=True)
class ToolCall:
    name: str
    arguments: dict = field(default_factory=dict, compare=True)
    id: str = ""

    def __post_init__(self):
        if not self.name:
            raise ValueError("tool name must not be empty")

    @classmethod
    def from_dict(cls, data):
        return cls(name=data["name"], arguments=dict(data.get("arguments", {})), id=data.get("id", ""))


call = ToolCall.from_dict({"name": "search", "arguments": {"q": "cats"}, "id": "c1"})
assert call == ToolCall("search", {"q": "cats"}, "c1")
try:
    ToolCall("")
except ValueError:
    pass
```

(Note: this frozen dataclass has a dictionary field, so its generated `__hash__` would fail if hashed. Frozen does not mean hashable *content*. If you need hashing, store a tuple of items.)

### 4.10 Exercises

1. Convert your `Rectangle` and `Stack` from Chapter 1 into dataclasses where it makes sense.
2. Write `Settings` (frozen, `kw_only`) with `model`, `temperature`, `max_tokens`, `timeout`, validating ranges in `__post_init__`.
3. Write `EvalCase(question, expected, tags=())` and a function that loads a list of them from JSON.
4. Write a frozen `Money(cents, currency)` with `__add__` that rejects different currencies.
5. Explain the difference between `dataclass`, `namedtuple`, and a Pydantic model.
6. Show how to make a modified copy of a frozen dataclass.

*Answers.* (5) `namedtuple` is an immutable tuple with names (positional, tiny). `dataclass` is a regular class with generated methods and optional frozen/order/slots. A Pydantic model validates and converts data at runtime. (6) `dataclasses.replace(obj, field=new_value)`.

### 4.11 Interview questions

**Q: What does `@dataclass` generate?**
`__init__`, `__repr__`, and `__eq__` by default, with options for ordering methods, `__hash__` (with `frozen`/`unsafe_hash`), `slots`, and keyword-only parameters.

**Q: How do you give a dataclass field a mutable default?**
`field(default_factory=list)`. A literal mutable default raises `ValueError`.

**Q: What does `frozen=True` do?**
Makes instances immutable (assignment raises `FrozenInstanceError`) and, with `eq=True`, makes them hashable.

**Q: Do dataclasses validate types?**
No. Annotations are hints. Use `__post_init__` for simple checks, or Pydantic for automatic validation and conversion.

**Q: When would you pick a dataclass over a dictionary?**
When the data has a known shape: typos become errors, tools can check it, and it can carry methods.

### 4.12 AI engineering corner

- **Frozen dataclasses for messages, tool calls, and results** give you safe, comparable, printable records that are easy to assert on in tests.
- **Settings objects:** one frozen `Settings` loaded at startup and passed down, instead of reading environment variables all over the code.
- **`field(repr=False)`** keeps API keys out of logs and exception messages.
- **Evaluation records:** `EvalCase` and `EvalResult` as dataclasses, saved to JSON Lines with `asdict`.
- **Use Pydantic at the boundary:** model replies and API payloads are untrusted, so *parse and validate* them with Pydantic, then work with clean objects inside your program.

### 4.13 Recap

- `@dataclass` turns annotated fields into a class with `__init__`, `__repr__`, `__eq__`.
- `default_factory` for mutable defaults. `frozen=True` for immutable, hashable values. `replace` makes a changed copy. `kw_only=True` and `slots=True` for clarity and memory.
- `__post_init__` for validation and derived fields. Type hints are **not** enforced at runtime.
- Dataclass for your own data, Pydantic for data from outside.

---

## Chapter 5: Inheritance, composition, and protocols

### 5.1 Why this matters

Real programs have **families of similar things**: different payment methods, different language-model providers, different file formats, different tools. You need ways to say "these all do the same job in different ways" and to write code that works with any of them. Python gives you three tools: **inheritance** (a class extends another), **composition** (a class *has* other objects), and **protocols/duck typing** (anything with the right methods works). Knowing which to choose, and why "prefer composition" is such common advice, is a mark of good design.

### 5.2 Try it first

You have `OpenAIClient`, `AnthropicClient`, and a `FakeClient` for tests. Your function `summarize(client, text)` must work with all three without knowing which it got. Sketch two different ways to guarantee that all three have a `complete(prompt)` method. (Compare with 5.4.)

### 5.3 The idea in plain words

> **Picture: a family tree versus a toolbox.** **Inheritance** is a family tree: a `Dog` *is an* `Animal` and inherits its traits. **Composition** is a toolbox: a `Car` *has an* `Engine` and uses it. **Duck typing** is a job interview: "If you can do the job (you have `complete`), you are hired, whatever your family."

| Relationship | Question | Example |
|---|---|---|
| **is-a** (inheritance) | Is it truly a *kind of* the parent, usable anywhere the parent is? | `Circle` is a `Shape` |
| **has-a** (composition) | Does it *use* or *contain* another object? | `Agent` has an `llm` and a `memory` |
| **can-do** (protocol / duck typing) | Does it have the methods I need? | anything with `.complete(prompt)` |

### 5.4 Step by step

#### Inheritance and `super()`

```python
class Animal:
    def __init__(self, name):
        self.name = name

    def speak(self):
        return "..."

    def describe(self):
        return f"{self.name} says {self.speak()}"


class Dog(Animal):
    def __init__(self, name, tricks=None):
        super().__init__(name)                 # run the parent's setup first
        self.tricks = tricks or []

    def speak(self):                           # override: replace the parent's version
        return "Woof"


class Cat(Animal):
    def speak(self):
        return "Meow"


animals = [Dog("Rex"), Cat("Tom"), Animal("Thing")]
assert [a.describe() for a in animals] == ["Rex says Woof", "Tom says Meow", "Thing says ..."]
assert isinstance(animals[0], Animal)           # a Dog IS an Animal
assert issubclass(Dog, Animal)
```

- The child **inherits** every attribute and method of the parent.
- **Override** a method by defining it again. **Extend** it by calling `super().method()` inside.
- **Polymorphism:** `describe` calls `self.speak()`, and the right version runs for each kind of animal. Code written for `Animal` works with every subclass.

#### Abstract base classes: forcing the contract

An **abstract base class** (ABC) defines methods that every subclass **must** implement:

```python
import math
from abc import ABC, abstractmethod


class Shape(ABC):
    @abstractmethod
    def area(self):
        """Return the area."""

    def describe(self):                                  # shared behavior, built on the abstract part
        return f"{type(self).__name__} with area {self.area():.2f}"


class Circle(Shape):
    def __init__(self, r):
        self.r = r

    def area(self):
        return math.pi * self.r ** 2


class Square(Shape):
    def __init__(self, side):
        self.side = side

    def area(self):
        return self.side ** 2


class Broken(Shape):
    pass                                                  # forgot to implement area


assert Square(2).describe() == "Square with area 4.00"
assert round(Circle(1).area(), 4) == 3.1416
try:
    Shape()                                               # cannot create an abstract class
except TypeError:
    pass
try:
    Broken()                                              # missing the abstract method
except TypeError:
    pass
assert sum(s.area() for s in [Square(2), Square(3)]) == 13
```

The error appears **when you try to build the incomplete object**, not later, which makes it easy to catch.

#### The method resolution order (MRO)

With several parents, Python decides which method wins using a fixed order, the **MRO**. `super()` follows it:

```python
class A:
    def who(self):
        return ["A"]

class B(A):
    def who(self):
        return ["B"] + super().who()

class C(A):
    def who(self):
        return ["C"] + super().who()

class D(B, C):
    def who(self):
        return ["D"] + super().who()


assert D().who() == ["D", "B", "C", "A"]
assert [k.__name__ for k in D.__mro__] == ["D", "B", "C", "A", "object"]
```

`super()` means "the *next* class in the MRO", not "my parent". That is how cooperative multiple inheritance works. You rarely need to design this, but you must be able to read it.

#### Mixins: small reusable behaviors

A **mixin** is a small class that adds one capability and is not meant to stand alone:

```python
import json

class JsonMixin:
    def to_json(self):
        return json.dumps(vars(self), sort_keys=True)

class User(JsonMixin):
    def __init__(self, name, age):
        self.name, self.age = name, age

assert User("Ada", 30).to_json() == '{"age": 30, "name": "Ada"}'
```

Keep mixins tiny and single-purpose, or prefer composition.

#### Composition: "has-a"

Instead of *being* something, an object *holds* the pieces it needs:

```python
class FakeLLM:
    def complete(self, prompt):
        return f"echo: {prompt}"

class Memory:
    def __init__(self):
        self.turns = []
    def add(self, text):
        self.turns.append(text)

class Assistant:
    def __init__(self, llm, memory):               # the parts are passed IN ("dependency injection")
        self.llm = llm
        self.memory = memory

    def ask(self, question):
        self.memory.add(question)
        return self.llm.complete(question)


bot = Assistant(FakeLLM(), Memory())
assert bot.ask("hi") == "echo: hi"
assert bot.memory.turns == ["hi"]
```

Because `Assistant` receives its `llm`, you can give it a real client in production and a fake in tests, with no change to `Assistant`. This is **dependency injection**, and it is the single most useful design habit for testable code.

#### Duck typing and `Protocol`

> *"If it walks like a duck and quacks like a duck, it's a duck."*

Python doesn't ask what class an object has, only whether it has the methods you call. A **`Protocol`** writes that expectation down so type checkers can verify it, without forcing inheritance:

```python
from typing import Protocol


class TextModel(Protocol):
    def complete(self, prompt: str) -> str: ...


class EchoModel:                        # note: does NOT inherit from TextModel
    def complete(self, prompt: str) -> str:
        return "echo: " + prompt


def summarize(model: TextModel, text: str) -> str:
    return model.complete("Summarize: " + text)


assert summarize(EchoModel(), "cats") == "echo: Summarize: cats"
```

`EchoModel` satisfies `TextModel` because it has the right method (*structural typing*). A static checker such as mypy verifies the match. At runtime Python simply calls the method.

**The answer to the opening question:** (1) make all three inherit from an ABC with an abstract `complete`, or (2) define a `Protocol` and let any class with the right method qualify. Protocols are lighter, because the fake client and third-party classes don't need to import your base class.

#### ABC or Protocol?

| | ABC (inheritance) | Protocol (structural) |
|---|---|---|
| Subclass must inherit | yes | no |
| Can provide shared code | yes | no (only the shape) |
| Errors for missing methods | at object creation | by a type checker (and at the call) |
| Good for | a family with shared behavior you own | "anything with these methods", third-party or test fakes |

#### Prefer composition over inheritance

Inheritance ties a child tightly to its parent: change the parent and every child may break, and deep hierarchies become puzzles. Choose composition when:

- The relationship is **has-a** or **uses-a**, not truly **is-a**.
- You want to **swap behavior at runtime** (a different model, a different retry strategy).
- You would otherwise inherit just to reuse a few methods.

Use inheritance when there is a real **is-a** relationship and shared behavior, and a stable base class you control.

**The substitution test (Liskov):** a subclass must work *anywhere the parent works*, without surprises. The classic failure: a `Square` that inherits from `Rectangle` but breaks `set_width` and `set_height` (changing one must change the other), so code written for rectangles gets wrong results. If you have to say "it's a parent, except…", don't inherit.

#### Checking types at runtime

```python
assert isinstance(3, (int, float))              # a tuple means "any of these"
assert issubclass(bool, int)
assert type(True) is bool and type(True) is not int      # type() is exact, isinstance respects inheritance
```

Prefer duck typing and `try/except` over lots of `isinstance` checks in your logic. Use `isinstance` at the edges, where you decide how to handle different kinds of input.

### 5.5 How to recognize it

- **Several classes share most behavior** with small differences → a base class (or composition of strategies).
- **"Anything that can X"** → a protocol or ABC.
- **You see `if kind == "a": ... elif kind == "b": ...`** repeated in many places → polymorphism (each kind knows how to do its part).
- **A class wants to use a service** (a model, a database, a clock) → pass it in (composition and injection).
- **You want to test without the real service** → inject a fake.

### 5.6 How to think

1. **Name the relationship honestly:** is-a, has-a, or can-do?
2. **Default to composition and protocols.** Reach for inheritance when a true is-a relationship and shared code both exist.
3. **Keep hierarchies shallow:** one or two levels. Three or more is a warning sign.
4. **Program to the interface, not the class:** write `def run(model: TextModel)`, not `def run(model: OpenAIClient)`.
5. **Inject dependencies** (pass them into `__init__`) instead of creating them inside.
6. **Check the substitution test** before inheriting.

### 5.7 Tips, tricks, and memory hooks

- **"Is-a: inherit. Has-a: compose. Can-do: protocol."**
- **"Prefer composition over inheritance."**
- **"Inject, don't construct."**
- **"Program to the interface."**
- **"`super()` means the *next* class in the MRO."**
- **"If you have to say 'except…', don't inherit."**
- Call `super().__init__(...)` first in a subclass `__init__`, unless you have a reason not to.
- Use `@abstractmethod` to document and enforce what subclasses must supply.
- `print(Class.__mro__)` shows the lookup order when you are confused.

### 5.8 Traps and debugging

- **Forgetting `super().__init__()`**: the parent's attributes never get set, and you get `AttributeError` later.
- **Overriding with a different signature**, breaking code that calls the parent's version.
- **Deep or tangled hierarchies** and multiple inheritance with overlapping methods.
- **Inheriting just to reuse code** (a `Stack` that inherits from `list` exposes `insert`, `sort`, and every other list method that breaks a stack's rules). Compose instead: hold a list inside.
- **Calling `Parent.method(self)` instead of `super()`** in multiple inheritance, which skips classes in the MRO.
- **Mutable class attributes** in a base class shared by all subclasses.
- **Creating the dependency inside the class** (`self.llm = OpenAIClient()` inside `__init__`), which makes tests need the real service.
- **Debug:** `type(obj).__mro__`, `isinstance`, `hasattr(obj, "method")`.

### 5.9 Logic-building drills

**Drill 1: Predict.**

```python
# fragment
class A:
    def hello(self):
        return "A"

class B(A):
    def hello(self):
        return "B" + super().hello()

class C(B):
    pass

print(C().hello())
```

*Answer:* `BA`.

**Drill 2: Find the bug.**

```python
# fragment
class Base:
    def __init__(self, name):
        self.name = name

class Child(Base):
    def __init__(self, name, age):
        self.age = age

print(Child("Ada", 30).name)
```

*Answer:* `AttributeError`. `Child.__init__` never called `super().__init__(name)`, so `name` was never set.

**Drill 3: Redesign.** `class Stack(list): ...` adds `push`/`pop`. What is wrong, and what is the alternative? *Answer:* a `Stack` that *is a* `list` also exposes `insert`, `sort`, `remove`, slicing, etc., which break "last in, first out". Use composition: hold a private list and expose only `push`, `pop`, `peek`.

**Drill 4: Write** a payment example with polymorphism:

```python
from abc import ABC, abstractmethod


class PaymentMethod(ABC):
    @abstractmethod
    def fee(self, cents):
        """Return the fee in cents for charging `cents`."""

    def total(self, cents):
        return cents + self.fee(cents)


class Card(PaymentMethod):
    def fee(self, cents):
        return round(cents * 0.03)


class Transfer(PaymentMethod):
    def fee(self, cents):
        return 50


def cheapest(methods, cents):
    return min(methods, key=lambda m: m.total(cents))


assert Card().total(10000) == 10300
assert Transfer().total(10000) == 10050
assert isinstance(cheapest([Card(), Transfer()], 10000), Transfer)
assert isinstance(cheapest([Card(), Transfer()], 1000), Card)
```

(For 1000 cents: card fee = 30, total 1030; transfer = 1050, so the card is cheaper.)

### 5.10 Exercises

1. Write a `Shape` ABC with `area` and `perimeter`, and `Rectangle` and `Circle` subclasses. Write a function that returns the shape with the largest area.
2. Define a `Notifier` protocol with `send(message)`, then an `EmailNotifier`, a `LogNotifier`, and a function `alert(notifier, text)`.
3. Rewrite a `Stack(list)` as a composition-based `Stack`.
4. Write `LoggingMixin` that logs each call of a `run` method by wrapping it, and combine it with a class.
5. Show the MRO of a diamond hierarchy and explain what `super()` does in each class.
6. Explain the Liskov substitution principle with your own example.

*Answers.* (5) See the `A/B/C/D` example. Each `super().who()` moves to the next class in the MRO (`D → B → C → A`), so every class contributes exactly once. (6) Any: for example, a `ReadOnlyFile` subclass of `File` that raises on `write()` violates substitution, because code written for `File` would break.

### 5.11 Interview questions

**Q: What is the difference between inheritance and composition?**
Inheritance models an is-a relationship by extending a class. Composition models has-a by holding other objects and delegating to them. Composition is more flexible and loosely coupled.

**Q: What is polymorphism?**
Different classes providing the same interface, so code can call a method on any of them and the correct implementation runs.

**Q: What does `super()` do?**
It returns a proxy that looks up methods in the next class of the method resolution order, enabling cooperative inheritance.

**Q: What is an abstract base class?**
A class that cannot be instantiated and declares abstract methods that subclasses must implement.

**Q: What is duck typing, and what is a `Protocol`?**
Duck typing treats an object as suitable if it has the needed methods, regardless of class. A `Protocol` states that expectation formally so static type checkers can verify it.

**Q: What is dependency injection and why does it help?**
Passing an object's dependencies in from outside instead of creating them inside. It makes code configurable and easy to test with fakes.

**Q: What is the diamond problem and how does Python handle it?**
Ambiguity when a class inherits from two classes that share a parent. Python resolves it deterministically with C3 linearization (the MRO).

### 5.12 AI engineering corner

- **Provider interface:** define a `TextModel` protocol (`complete`, maybe `stream`). Write `OpenAIModel`, `AnthropicModel`, and a `FakeModel`. Your application depends only on the protocol, so switching providers or testing is trivial.
- **Dependency injection for agents:** `Agent(llm, tools, memory)`. Production passes real parts, tests pass fakes with scripted replies.
- **Tools as a family:** an abstract `Tool` with `name`, `description`, `schema`, and `run(args)`. Each tool class implements `run`.
- **Strategy objects:** a retry policy, a chunking strategy, a ranking function. Pass them in rather than hard-coding or subclassing.
- **Avoid deep class trees** for prompts or workflows. Plain functions and composition stay easier to read and test.

### 5.13 Recap

- **Is-a → inherit. Has-a → compose. Can-do → protocol.** Prefer composition.
- `super()` follows the MRO. ABCs enforce a contract with `@abstractmethod`. Protocols describe "anything with these methods".
- **Inject dependencies** so code is flexible and testable. Program to the interface.
- Keep hierarchies shallow. If a subclass can't stand in for its parent everywhere, it shouldn't inherit.

---

## Chapter 6: Iterators and generators

### 6.1 Why this matters

You use iteration every day (`for`, comprehensions, `sum`, `zip`), but **writing** your own iterators and generators unlocks a different way to build programs: values produced **one at a time, on demand**. That means processing a 50 GB file in a few kilobytes of memory, paging through an API without loading every page, streaming a model's reply token by token, and building data pipelines from small reusable stages. Streaming in AI code *is* generators.

### 6.2 Try it first

Write a function that returns the first 5 squares of the *infinite* sequence 1, 4, 9, 16, … . Why can't you do it by building the full list first? How would you do it with "produce the next value only when asked"? (Compare with 6.4.)

### 6.3 The idea in plain words

> **Picture: a vending machine versus a warehouse.** A **list** is a warehouse: everything is stored up front, using space. A **generator** is a vending machine: it holds a *recipe* and produces the next item only when you press the button. You can ask for as many as you like, and it never stores them all at once.

Two key words:

| Word | Meaning |
|---|---|
| **iterable** | something you can loop over (`list`, `str`, `dict`, a file, `range`). It can *give you* an iterator |
| **iterator** | the thing that remembers where you are and gives the next item each time (`next(it)`). It raises `StopIteration` when done |

A **generator** is the easiest way to *write* an iterator: a function that uses `yield`.

### 6.4 Step by step

#### What `for` really does

```python
numbers = [10, 20]

it = iter(numbers)           # ask the iterable for an iterator
assert next(it) == 10
assert next(it) == 20
try:
    next(it)                 # nothing left
except StopIteration:
    pass

# A for loop is just this, automatically:
#   it = iter(numbers)
#   while True:
#       try: item = next(it)
#       except StopIteration: break
#       ...
```

#### Writing an iterator class (the manual way)

```python
class Countdown:
    def __init__(self, start):
        self.current = start

    def __iter__(self):
        return self                      # an iterator returns itself from __iter__

    def __next__(self):
        if self.current <= 0:
            raise StopIteration
        value = self.current
        self.current -= 1
        return value


assert list(Countdown(3)) == [3, 2, 1]
assert sum(Countdown(4)) == 10
```

This works, but it is a lot of ceremony. Generators make it short.

#### Generator functions: `yield`

A function containing `yield` returns a **generator** when called. Its code does **not** run yet. Each `next()` runs it up to the next `yield`, hands back that value, and **pauses**, remembering where it was and all its local variables.

```python
def countdown(n):
    while n > 0:
        yield n                 # hand back n, then pause here
        n -= 1                  # resumes here on the next request

gen = countdown(3)
assert next(gen) == 3
assert next(gen) == 2
assert list(gen) == [1]         # the rest
assert list(gen) == []          # used up
```

**The answer to "Try it first":** an infinite sequence can't be a list, but it can be a generator:

```python
from itertools import islice

def squares():
    n = 1
    while True:                 # infinite: fine, because values are produced on demand
        yield n * n
        n += 1

assert list(islice(squares(), 5)) == [1, 4, 9, 16, 25]
```

`islice` takes the first few items from any iterator without needing the rest.

#### Generator expressions

```python
total = sum(n * n for n in range(1000))
assert total == 332833500

import sys
lazy = (i for i in range(10_000))
eager = [i for i in range(10_000)]
assert sys.getsizeof(lazy) < 1000 < sys.getsizeof(eager)     # a generator is tiny, whatever its length
```

#### Generators are single-use

```python
gen = (n for n in range(3))
assert list(gen) == [0, 1, 2]
assert list(gen) == []              # exhausted. Re-create it if you need to iterate again.
```

To iterate repeatedly, keep the *source* (a list, or a function that makes a new generator), not the generator.

#### Generators that read: files and pages

```python
def read_chunks(f, size):
    """Yield successive chunks of size `size` from a file-like object."""
    while True:
        chunk = f.read(size)
        if not chunk:
            return                  # ends the generator
        yield chunk

import io
assert list(read_chunks(io.StringIO("abcdefg"), 3)) == ["abc", "def", "g"]


def paginate(fetch_page):
    """Yield every item from a paged source. fetch_page(n) returns a list; empty means 'no more'."""
    page = 0
    while True:
        items = fetch_page(page)
        if not items:
            return
        yield from items            # hand out each item of this page
        page += 1


pages = {0: [1, 2], 1: [3], 2: []}
assert list(paginate(lambda n: pages.get(n, []))) == [1, 2, 3]
```

`yield from iterable` yields every item of another iterable (or generator) in turn.

#### Pipelines: stages that each handle one item at a time

```python
def lines(text):
    for line in text.splitlines():
        yield line

def non_blank(source):
    for line in source:
        if line.strip():
            yield line

def parse_ints(source):
    for line in source:
        try:
            yield int(line)
        except ValueError:
            continue                # skip bad lines instead of crashing

text = "1\n\nx\n3\n"
assert list(parse_ints(non_blank(lines(text)))) == [1, 3]
assert sum(parse_ints(non_blank(lines(text)))) == 4
```

Each stage pulls one item from the previous stage. Memory use is constant, and you can read the pipeline top to bottom like a recipe.

#### Sliding windows and batching

```python
from collections import deque
from itertools import batched          # Python 3.12+

def windows(iterable, size):
    window = deque(maxlen=size)
    for item in iterable:
        window.append(item)
        if len(window) == size:
            yield tuple(window)

assert list(windows([1, 2, 3, 4], 2)) == [(1, 2), (2, 3), (3, 4)]
assert list(batched("abcdefg", 3)) == [("a", "b", "c"), ("d", "e", "f"), ("g",)]
```

`batched` is the standard way to send items to an API in groups (for example, 100 texts per embedding request).

#### The return value of a generator, and `yield from`

```python
def inner():
    yield 1
    yield 2
    return "done"                   # becomes the value of the "yield from" expression

def outer():
    result = yield from inner()
    yield result

assert list(outer()) == [1, 2, "done"]
```

#### `send()`: generators that receive values (a taste)

```python
def running_average():
    total = count = 0
    average = None
    while True:
        value = yield average       # pause, hand out the average, wait to receive a value
        total += value
        count += 1
        average = total / count

avg = running_average()
next(avg)                           # "prime" it: run up to the first yield
assert avg.send(10) == 10.0
assert avg.send(20) == 15.0
```

You will rarely need `send` today (`async`/`await` replaced most uses), but you should recognize it.

#### `iter(callable, sentinel)`

```python
import io

f = io.StringIO("abcdef")
chunks = list(iter(lambda: f.read(4), ""))        # call f.read(4) repeatedly until it returns ""
assert chunks == ["abcd", "ef"]
```

#### Laziness and errors

A generator's body does not run until the first `next()`. So **errors and side effects happen late**:

```python
def gen():
    print("starting")               # nothing is printed until the first next()
    yield 1

g = gen()                           # nothing happened yet
assert next(g) == 1                 # now "starting" is printed
```

When testing a generator, wrap it in `list(...)` to force it to run completely.

### 6.5 How to recognize it

Use generators when:

- Data is **large**, **unbounded**, or **arrives over time** (files, network streams, API pages, model tokens).
- You want to **stop early** and not compute the rest (`next(...)`, `any`, `islice`).
- You are building a **pipeline** of transformations.
- A function would otherwise build a big list just to loop over it once.
- You need a **custom iteration order or filtering** for a class (`__iter__` as a generator).

Use a list when you need to index, re-iterate, sort, or know the length.

### 6.6 How to think

1. **Do I need all the results at once?** If you only loop once, a generator saves memory.
2. **Will I need to iterate twice?** Then keep a list (or a function that creates a fresh generator).
3. **Break big jobs into small stages** that each take an iterator and yield an iterator.
4. **Make stages reusable:** each one should work with *any* iterable, not just a list.
5. **Handle the end explicitly:** `return` ends a generator. `StopIteration` is how `next` reports it.
6. **Remember the laziness:** a bug in a generator may show up far from where you created it.
7. **Make `__iter__` a generator** in your own classes. It is the simplest way to make them iterable.

```python
class Playlist:
    def __init__(self, songs):
        self.songs = list(songs)

    def __iter__(self):
        for song in self.songs:             # a generator: a fresh iterator each time
            yield song

pl = Playlist(["a", "b"])
assert list(pl) == ["a", "b"] and list(pl) == ["a", "b"]    # can be looped over again and again
```

### 6.7 Tips, tricks, and memory hooks

- **"A generator is a vending machine, a list is a warehouse."**
- **"`yield` pauses. `return` ends."**
- **"Single-use. Don't loop twice."**
- **"`yield from` hands over to another iterable."**
- **"`next(it, default)`"** gets the next item or a default (no `StopIteration`).
- **"Wrap in `list()` to test."**
- `sum`, `min`, `max`, `any`, `all`, `"".join` all accept generators directly.
- A function with `yield` in it is a generator function **even if the `yield` is never reached**.
- Prefer generator expressions to `map`/`filter` for readability.
- To look at a generator's output while debugging, convert a *copy* to a list, or use `itertools.tee`.

### 6.8 Traps and debugging

- **Using a generator twice** (the second time it's empty).
- **Forgetting that nothing runs until you iterate.**
- **`len(gen)` or `gen[0]`:** generators have no length or indexing.
- **Late binding in generator expressions** that capture a loop variable.
- **Exceptions raised inside a generator** appear where you iterate, not where you created it.
- **Holding on to a huge list "just in case"** when a generator would do.
- **A `return` with a value in a generator** doesn't give that value to the loop (only to `yield from`).
- **Mixing `return` and `yield`** in a function that you expected to be a normal function.
- **Not closing a generator that holds a resource** (an open file): use `with` inside the generator, and let the generator finish or call `.close()`.

### 6.9 Logic-building drills

**Drill 1: Predict.**

```python
# fragment
def gen():
    yield 1
    yield 2
    yield 3

g = gen()
print(next(g), sum(g), list(g))
```

*Answer:* `1 5 []`. After `next` returns 1, `sum(g)` consumes 2 and 3 (= 5), leaving nothing.

**Drill 2: Predict.**

```python
# fragment
squares = (n * n for n in range(3))
print(list(squares))
print(list(squares))
```

*Answer:* `[0, 1, 4]` then `[]`.

**Drill 3: Write** these generators (with tests):

```python
def take(n, iterable):
    for i, item in enumerate(iterable):
        if i >= n:
            return
        yield item

def evens():
    n = 0
    while True:
        yield n
        n += 2

def chunked(items, size):
    chunk = []
    for item in items:
        chunk.append(item)
        if len(chunk) == size:
            yield chunk
            chunk = []
    if chunk:
        yield chunk

def flatten(nested):
    for item in nested:
        if isinstance(item, list):
            yield from flatten(item)
        else:
            yield item

def unique(items):
    seen = set()
    for item in items:
        if item not in seen:
            seen.add(item)
            yield item


assert list(take(3, evens())) == [0, 2, 4]
assert list(take(5, [1, 2])) == [1, 2]
assert list(chunked(range(5), 2)) == [[0, 1], [2, 3], [4]]
assert list(flatten([1, [2, [3, 4]], 5])) == [1, 2, 3, 4, 5]
assert list(unique([3, 1, 3, 2, 1])) == [3, 1, 2]
```

### 6.10 Exercises

1. Write `fibonacci()` as an infinite generator and take the first 10 with `islice`.
2. Write `read_lines(path)` that yields stripped, non-empty lines of a file, closing the file properly.
3. Write `pairwise_diffs(iterable)` that yields the difference between consecutive items.
4. Write `merge_sorted(a, b)` as a generator that merges two sorted iterables lazily.
5. Write a pipeline that reads log lines, keeps those containing `ERROR`, extracts the timestamp, and counts them, without building any intermediate lists.
6. Explain why `"".join(gen)` works but `len(gen)` doesn't.
7. Write a class `Tree` with a `__iter__` generator that yields node values in order (use recursion and `yield from`).

*Answers.* (2)

```python
from pathlib import Path

def read_lines(path):
    with open(path, encoding="utf-8") as f:       # the file closes when the generator finishes or is closed
        for line in f:
            line = line.strip()
            if line:
                yield line
```

(4)

```python
def merge_sorted(a, b):
    a, b = iter(a), iter(b)
    x, y = next(a, None), next(b, None)
    while x is not None and y is not None:
        if x <= y:
            yield x
            x = next(a, None)
        else:
            yield y
            y = next(b, None)
    while x is not None:
        yield x
        x = next(a, None)
    while y is not None:
        yield y
        y = next(b, None)

assert list(merge_sorted([1, 4, 9], [2, 3, 10])) == [1, 2, 3, 4, 9, 10]
```

(This simple version assumes the items are never `None`.)

### 6.11 Interview questions

**Q: What is the difference between an iterable and an iterator?**
An iterable can produce an iterator via `iter()`. An iterator implements `__next__`, remembers its position, and raises `StopIteration` when exhausted.

**Q: What is a generator and why use it?**
A function with `yield` that produces values lazily, one at a time, preserving its state between calls. It saves memory and can model infinite or streamed data.

**Q: What is the difference between a list comprehension and a generator expression?**
A list comprehension builds the whole list immediately. A generator expression is lazy, tiny in memory, and single-use.

**Q: What does `yield from` do?**
It delegates to a sub-iterator, yielding all of its values (and capturing its return value).

**Q: How would you read a huge file without loading it into memory?**
Iterate over the file object line by line, or read fixed-size chunks in a generator.

**Q: Why does a generator seem to "do nothing" when called?**
Calling a generator function only creates the generator object. The body runs when you request values with `next` or a loop.

### 6.12 AI engineering corner

- **Streaming replies are generators.** A model client's `stream(prompt)` yields text chunks as they arrive. Consumers print them live, collect them with `"".join(chunks)`, or forward them over the network.
- **Batching for APIs:** `batched(texts, 100)` sends 100 items at a time to an embedding service.
- **Document pipelines:** `read files → clean → split into chunks → embed` as chained generators, handling millions of documents with flat memory.
- **Pagination:** a `paginate` generator hides "next page" logic behind a simple `for item in ...`.
- **Early stopping:** stop reading a stream as soon as you've seen what you need (a stop word, a complete JSON object), saving time and cost.
- **Agent steps as a stream:** a generator can `yield` each step (thought, tool call, result) so a UI shows progress while the agent works.
- **Testing:** a fake `stream` that yields scripted chunks lets you test streaming code with no model at all.

### 6.13 Recap

- An **iterator** remembers its position (`next`, `StopIteration`). An **iterable** can give you one (`iter`).
- A **generator function** (with `yield`) is the easy way to write an iterator: it pauses and resumes, producing values on demand.
- Generators are **lazy** and **single-use**. Use `yield from` to delegate and `islice`/`batched` to take pieces.
- Chain small generators into **pipelines** for constant-memory processing.
- Use a list when you need indexing, length, sorting, or repeated passes.

---

# Part 2: Idioms

---

## Chapter 7: Decorators

### 7.1 Why this matters

Sometimes many functions need the same extra behavior: log each call, time it, retry on failure, cache results, check permissions, register themselves as tools. Copying that code into every function is noisy and error-prone. A **decorator** lets you write the extra behavior **once** and attach it with one line (`@retry`). Decorators are everywhere: `@property`, `@dataclass`, `@cache`, `@pytest.fixture`, web routes (`@app.get("/")`), and tool definitions for AI agents. If you can read and write them, you can read most modern Python libraries.

### 7.2 Try it first

You have three functions and you want to record how long each takes, **without changing their bodies**. Sketch how you would do it for one function by wrapping it in another function. Then think: how could you apply that wrapping to many functions with minimal typing? (Compare with 7.4.)

### 7.3 The idea in plain words

> **Picture: gift wrapping.** The gift (your function) stays exactly as it is. The wrapping paper (the decorator) goes around it and adds something: a ribbon that records the time, a card that says "retry up to 3 times". To the person receiving it, the package still has the same shape: you call it the same way and get the same kind of result.

```text
@decorator
def f(): ...

is exactly the same as

def f(): ...
f = decorator(f)
```

A decorator is just **a function that takes a function and returns a (usually new) function.** That is all. The `@` is shorthand.

### 7.4 Step by step

#### Your first decorator

```python
def shout(func):
    def wrapper(*args, **kwargs):               # accept ANY arguments
        result = func(*args, **kwargs)          # call the original
        return result.upper()                   # add behavior around it
    return wrapper


@shout
def greet(name):
    return f"hello {name}"


assert greet("ada") == "HELLO ADA"
```

Read it in order: `shout(greet)` runs once, at definition time, and returns `wrapper`. The name `greet` now refers to `wrapper`. Every later call `greet("ada")` runs `wrapper`, which calls the original and changes the result.

`*args, **kwargs` means "whatever arguments the original takes, pass them through unchanged". That makes the decorator work on *any* function.

#### Always use `functools.wraps`

```python
import functools

def shout(func):
    def wrapper(*args, **kwargs):
        return func(*args, **kwargs).upper()
    return wrapper                              # forgot @wraps


def shout2(func):
    @functools.wraps(func)                      # copies the name, docstring, etc. to the wrapper
    def wrapper(*args, **kwargs):
        return func(*args, **kwargs).upper()
    return wrapper


@shout
def a():
    """Say a."""
    return "a"

@shout2
def b():
    """Say b."""
    return "b"


assert a.__name__ == "wrapper"                  # the original's identity is lost
assert b.__name__ == "b" and b.__doc__ == "Say b."
assert b.__wrapped__() == "b"                   # wraps also keeps a link to the original
```

Without `@wraps`, debuggers, error messages, `help()`, and tools that read names or docstrings (including AI tool definitions) see `wrapper` instead of your function. **Make `@functools.wraps(func)` a reflex.**

#### A timing decorator

```python
import functools
import time

durations = []

def timed(func):
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        start = time.perf_counter()
        try:
            return func(*args, **kwargs)
        finally:                                 # runs even if func raises
            durations.append((func.__name__, time.perf_counter() - start))
    return wrapper


@timed
def add(a, b):
    return a + b


assert add(1, 2) == 3
assert len(durations) == 1 and durations[0][0] == "add" and durations[0][1] >= 0
```

#### Decorators that take arguments (decorator factories)

To write `@repeat(3)`, you need **one more layer**: a function that takes the arguments and *returns* the real decorator.

```python
import functools

def repeat(times):                               # 1. takes the settings
    def decorator(func):                         # 2. takes the function
        @functools.wraps(func)
        def wrapper(*args, **kwargs):            # 3. the replacement function
            result = None
            for _ in range(times):
                result = func(*args, **kwargs)
            return result
        return wrapper
    return decorator


calls = []

@repeat(3)
def ping():
    calls.append("ping")
    return "done"


assert ping() == "done"
assert calls == ["ping", "ping", "ping"]
```

`@repeat(3)` first calls `repeat(3)` (getting `decorator`), then applies `decorator` to the function. **Three nested functions:** settings → function → call.

#### A retry decorator (a real-world one)

```python
import functools
import time

def retry(times=3, delay=0.0, exceptions=(Exception,), sleep=time.sleep):
    def decorator(func):
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            for attempt in range(1, times + 1):
                try:
                    return func(*args, **kwargs)
                except exceptions:
                    if attempt == times:
                        raise                                    # give up: re-raise the last error
                    sleep(delay * 2 ** (attempt - 1))            # exponential backoff
        return wrapper
    return decorator


attempts = {"n": 0}

@retry(times=3, exceptions=(ConnectionError,), sleep=lambda s: None)     # no real waiting in the test
def flaky():
    attempts["n"] += 1
    if attempts["n"] < 3:
        raise ConnectionError("temporary")
    return "ok"

assert flaky() == "ok" and attempts["n"] == 3


@retry(times=3, exceptions=(ConnectionError,), sleep=lambda s: None)
def bad_input():
    raise ValueError("not retried: the exception type does not match")

try:
    bad_input()
except ValueError:
    pass
```

Retrying **only the exception types that are transient** is the key design point (P1, Chapter 17).

#### Caching: `functools.cache` and `lru_cache`

```python
import functools

@functools.lru_cache(maxsize=None)               # remember results by argument
def fib(n):
    return n if n < 2 else fib(n - 1) + fib(n - 2)

assert fib(30) == 832040
assert fib.cache_info().misses == 31             # each distinct argument computed exactly once
fib.cache_clear()
```

`maxsize=N` keeps only the N most recently used results (LRU = "least recently used" is dropped first). `functools.cache` is `lru_cache(maxsize=None)`. **Cached arguments must be hashable**, and the function should be **pure** (same inputs, same output, no side effects), otherwise stale values cause bugs.

#### A registry decorator: collecting functions

A decorator does not have to wrap. It can simply **record** the function and return it unchanged:

```python
TOOLS = {}

def tool(func):
    TOOLS[func.__name__] = func                  # register
    return func                                   # unchanged


@tool
def add(a, b):
    return a + b

@tool
def shout(text):
    return text.upper()


assert sorted(TOOLS) == ["add", "shout"]
assert TOOLS["add"](2, 3) == 5
assert TOOLS["shout"]("hi") == "HI"
```

This is how web frameworks register routes and how AI agent libraries collect the tools you define.

#### Stacking decorators

```python
import functools

def tag(name):
    def decorator(func):
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            return f"<{name}>{func(*args, **kwargs)}</{name}>"
        return wrapper
    return decorator


@tag("b")
@tag("i")
def text():
    return "hi"


assert text() == "<b><i>hi</i></b>"              # the bottom decorator is applied first, so it is innermost
```

`@a @b def f` means `f = a(b(f))`. The one closest to the function wraps it first.

#### Class-based decorators and decorating classes

A class with `__call__` can be a decorator that keeps state:

```python
import functools

class CountCalls:
    def __init__(self, func):
        functools.update_wrapper(self, func)
        self.func = func
        self.count = 0

    def __call__(self, *args, **kwargs):
        self.count += 1
        return self.func(*args, **kwargs)


@CountCalls
def hello():
    return "hi"

hello(); hello()
assert hello.count == 2
```

You can also decorate a **class** (like `@dataclass` does): the decorator receives the class and returns it, usually modified.

#### Decorating methods

`self` is just another positional argument, so `*args, **kwargs` carries it through:

```python
import functools

def log_calls(method):
    @functools.wraps(method)
    def wrapper(self, *args, **kwargs):
        self.log.append(method.__name__)
        return method(self, *args, **kwargs)
    return wrapper


class Service:
    def __init__(self):
        self.log = []

    @log_calls
    def run(self, x):
        return x * 2


s = Service()
assert s.run(4) == 8 and s.log == ["run"]
```

#### Built-in decorators you already use

| Decorator | What it does |
|---|---|
| `@property` | exposes a method as an attribute (Chapter 3) |
| `@classmethod`, `@staticmethod` | alternative constructors and helpers |
| `@functools.cache`, `@lru_cache` | caching |
| `@functools.wraps` | preserve metadata (used inside decorators) |
| `@dataclass` | generate methods (Chapter 4) |
| `@abstractmethod` | declare a required method (Chapter 5) |
| `@contextmanager` | generator-based context managers (Chapter 8) |
| `@pytest.fixture`, `@pytest.mark.parametrize` | testing (Chapter 12) |

### 7.5 How to recognize it

- **The same wrapper code in many functions:** timing, logging, retrying, checking inputs, authentication.
- **"Run this before and after the function."**
- **"Register this function somewhere."**
- **"Remember the answer for the same inputs."**
- A library tells you to put `@something` above your function.

### 7.6 How to think

1. **Decide what the decorator adds:** *around* the call (timing, retry, cache), *instead of* the call (mocking), or just *recording* the function (registry).
2. **Keep the function's shape:** accept `*args, **kwargs`, return what the original returns (or document the change), and use `@wraps`.
3. **Settings → a decorator factory** (one more layer).
4. **Keep decorators small and single-purpose.** Stack them rather than building a giant one.
5. **Think about order when stacking:** retry outside a timer or inside? (Do you want the total time or each attempt's time?)
6. **Make them testable:** inject things like `sleep` and clocks, as in `retry`.

### 7.7 Tips, tricks, and memory hooks

- **"A decorator is a function that takes a function and returns a function."**
- **"`@d` means `f = d(f)`."**
- **"Always `@wraps`."**
- **"Settings need one more layer."**
- **"`*args, **kwargs` in, same out."**
- **"Closest decorator wraps first."**
- Use `try/finally` in a timing or tracing decorator so it records even on errors.
- Don't forget the parentheses: `@retry()` (factory) versus `@retry` (plain decorator). Mixing them up is the most common bug.
- `inspect.signature(func)` works through `@wraps` (it follows `__wrapped__`).

### 7.8 Traps and debugging

- **Forgetting `return` in the wrapper** (the decorated function now returns `None`).
- **Forgetting `return wrapper`** from the decorator (the name becomes `None`).
- **No `@wraps`:** wrong `__name__` and docstring.
- **`@retry` instead of `@retry()`:** the function gets passed as `times`, producing a confusing error.
- **Caching a function with side effects or unhashable arguments.**
- **Caching forever** a result that should expire (use a time-based cache, or clear it).
- **Decorators run at definition time:** code in the outer decorator body runs when the module is imported, not when the function is called.
- **Swallowing exceptions** in the wrapper.
- **Using a decorator on a method of a class and sharing state across instances** (a cache keyed without `self`).
- **Debug:** print `func.__name__`, `func.__wrapped__`, and add a `print` at the top of the decorator and inside the wrapper to see *when* each runs.

### 7.9 Logic-building drills

**Drill 1: Predict.**

```python
# fragment
def deco(func):
    print("decorating")
    def wrapper(*a, **k):
        print("calling")
        return func(*a, **k)
    return wrapper

@deco
def f():
    return 1

print("defined")
f()
f()
```

*Answer:* `decorating`, `defined`, `calling`, `calling`. The decorator body runs **once**, at definition time. The wrapper runs on every call.

**Drill 2: Find the bug.**

```python
# fragment
def timed(func):
    def wrapper(*args, **kwargs):
        func(*args, **kwargs)
    return wrapper
```

*Answer:* the wrapper doesn't `return` the result, so decorated functions always return `None`. It also lacks `@wraps`.

**Drill 3: Write** a decorator `validate_positive` that raises `ValueError` if any positional numeric argument is negative, and `memoize` (your own cache):

```python
import functools

def validate_positive(func):
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        for value in (*args, *kwargs.values()):
            if isinstance(value, (int, float)) and value < 0:
                raise ValueError(f"negative argument: {value}")
        return func(*args, **kwargs)
    return wrapper


def memoize(func):
    cache = {}
    @functools.wraps(func)
    def wrapper(*args):
        if args not in cache:
            cache[args] = func(*args)
        return cache[args]
    return wrapper


@validate_positive
def area(w, h):
    return w * h

calls = []

@memoize
def slow_square(n):
    calls.append(n)
    return n * n


assert area(2, 3) == 6
try:
    area(-1, 3)
except ValueError:
    pass
assert slow_square(4) == 16 and slow_square(4) == 16
assert calls == [4]                              # the second call came from the cache
```

### 7.10 Exercises

1. Write `@log_call` that appends `"name(args) -> result"` to a list for each call.
2. Write `@timeout_after(seconds)`-style decorator concept: explain why a decorator alone cannot reliably stop a running function (discuss threads vs. processes later in P3), then write one that **measures** and raises if the call took too long.
3. Write `@deprecated("use new_func")` that emits a `warnings.warn` on each call.
4. Write `@rate_limit(calls, per_seconds)` using a clock you can inject.
5. Write a `@register(name)` decorator factory that stores handlers in a dictionary under a chosen name.
6. Explain the order of execution for two stacked decorators that each print "before" and "after".
7. Write `@ensure_list` that converts a single argument into a one-item list.

*Answers.* (5)

```python
HANDLERS = {}

def register(name):
    def decorator(func):
        HANDLERS[name] = func
        return func
    return decorator

@register("greet")
def greet_handler(who):
    return f"hi {who}"

assert HANDLERS["greet"]("ada") == "hi ada"
```

(6) For `@a @b def f`, calling `f()` runs: a-before, b-before, f, b-after, a-after.

### 7.11 Interview questions

**Q: What is a decorator?**
A callable that takes a function (or class) and returns a replacement, usually adding behavior. `@d` above a function is shorthand for `f = d(f)`.

**Q: Why use `functools.wraps`?**
To copy the original function's metadata (`__name__`, `__doc__`, `__wrapped__`) onto the wrapper so introspection, debugging, and documentation still work.

**Q: How do you write a decorator that takes arguments?**
Add an outer function that accepts the arguments and returns the actual decorator, giving three nested levels.

**Q: In what order are stacked decorators applied?**
From the bottom up (closest to the function first), so `@a @b def f` equals `a(b(f))`.

**Q: What is a closure and how do decorators use one?**
A function that remembers variables from its enclosing scope. The wrapper remembers `func` (and any settings) from the decorator's scope.

**Q: What are the risks of caching with `lru_cache`?**
Stale results for impure functions, memory growth if unbounded, unhashable arguments, and shared state across instances for methods.

### 7.12 AI engineering corner

- **`@retry` with backoff** around model and API calls, retrying only transient errors (rate limits, timeouts).
- **`@cache` on deterministic calls**, such as embeddings of the same text or `temperature=0` completions, saves money. Key the cache on the model name and parameters too.
- **`@traced` / `@timed` / `@log_cost`** decorators record latency, token usage, and cost for every model call without cluttering your logic.
- **A `@tool` registry** collects the functions an agent may call. A good one reads each function's **name, docstring, and type hints** (using `inspect`) to build the schema the model sees. This is how most agent libraries work. It is the reason `@wraps` matters: the model reads the name and docstring you preserved.
- **Framework decorators** (`@app.post("/chat")`) are the same pattern at scale.
- **Be careful with guards:** a `@require_login` or `@allowed_tools` decorator is a security boundary. Test it thoroughly.

### 7.13 Recap

- A decorator is **a function that takes a function and returns a function**. `@d` means `f = d(f)`.
- Template: accept `*args, **kwargs`, call the original, return its result, and use `@functools.wraps`.
- Settings need a **factory** (an extra layer). Stacked decorators apply from the bottom up.
- Common uses: timing, retry, caching, validation, logging, **registries**.
- The decorator body runs at definition time, the wrapper on every call.

---

## Chapter 8: Context managers

### 8.1 Why this matters

Many things come in pairs: **open and close** a file, **acquire and release** a lock, **begin and commit** a transaction, **start and stop** a timer, **set and restore** a setting. Forgetting the second half causes leaks and bugs, and it is easy to forget when an exception interrupts the code in between. A **context manager** guarantees the cleanup step always runs. You have used `with open(...)` since P1. Now you will understand how it works and build your own.

### 8.2 Try it first

You need to change a setting temporarily (say, a global `DEBUG` flag) and **guarantee** it is restored, even if the code in between raises an exception. Write it with `try/finally`. Then ask: how much of this will you have to repeat each time you need the same pattern? (Compare with 8.4.)

### 8.3 The idea in plain words

> **Picture: a hotel key card.** When you check in (`__enter__`), you are given the key and the room is set up. When you leave (`__exit__`), the room is cleaned and the key deactivated, **whether your stay went well or you ran out screaming.** The `with` statement is the front desk that guarantees both steps.

```text
with something as thing:        ← calls something.__enter__()  (its result becomes "thing")
    ...your code...             ← may finish normally, or raise an exception
                                ← ALWAYS calls something.__exit__(...) afterwards
```

### 8.4 Step by step

#### The pattern with `try/finally` (the manual way)

```python
state = {"debug": False}

def run_with_debug():
    old = state["debug"]
    state["debug"] = True
    try:
        return "working in debug mode"
    finally:
        state["debug"] = old          # always restore

run_with_debug()
assert state["debug"] is False
```

It works, but you repeat the same scaffolding every time. A context manager packages it.

#### A class-based context manager

```python
import time

class Timer:
    def __enter__(self):
        self.start = time.perf_counter()
        return self                       # this becomes the "as" variable

    def __exit__(self, exc_type, exc, tb):
        self.elapsed = time.perf_counter() - self.start
        return False                      # False: do not hide any exception


with Timer() as t:
    sum(range(1000))

assert t.elapsed >= 0
```

`__exit__` receives the exception details (`exc_type`, `exc`, `tb`), all `None` if there was no exception. **If it returns a truthy value, the exception is swallowed.** Return `False` (or nothing) to let exceptions propagate. Swallowing is rarely what you want.

#### Generator-based context managers: `@contextmanager`

For most cases, this is shorter. Write a generator with **one** `yield`: code before it is "enter", code after it is "exit".

```python
import os
from contextlib import contextmanager


@contextmanager
def temporary_env(name, value):
    old = os.environ.get(name)
    os.environ[name] = value
    try:
        yield                              # the body of the "with" runs here
    finally:                               # always restore, even after an exception
        if old is None:
            del os.environ[name]
        else:
            os.environ[name] = old


with temporary_env("DEMO_MODE", "test"):
    assert os.environ["DEMO_MODE"] == "test"
assert "DEMO_MODE" not in os.environ

try:
    with temporary_env("DEMO_MODE", "test"):
        raise RuntimeError("boom")
except RuntimeError:
    pass
assert "DEMO_MODE" not in os.environ        # still restored after the exception
```

To hand a value to the `as` variable, `yield` it:

```python
from contextlib import contextmanager

@contextmanager
def opened_log(lines):
    entries = []
    try:
        yield entries                       # "as entries"
    finally:
        lines.extend(entries)               # flush on exit

out = []
with opened_log(out) as log:
    log.append("a")
    log.append("b")
assert out == ["a", "b"]
```

**Important:** put the `yield` inside `try/finally` if the cleanup must run when the body raises. Without it, an exception in the body skips the cleanup.

#### A transaction: commit on success, roll back on error

```python
class Transaction:
    def __init__(self, store):
        self.store = store

    def __enter__(self):
        self.snapshot = dict(self.store)           # remember the state
        return self.store

    def __exit__(self, exc_type, exc, tb):
        if exc_type is not None:                    # something went wrong
            self.store.clear()
            self.store.update(self.snapshot)         # roll back
        return False                                 # but still let the exception propagate


data = {"balance": 100}
with Transaction(data) as d:
    d["balance"] -= 30
assert data == {"balance": 70}                       # committed (kept)

try:
    with Transaction(data) as d:
        d["balance"] -= 500
        raise ValueError("insufficient funds")
except ValueError:
    pass
assert data == {"balance": 70}                       # rolled back
```

This is exactly what database libraries do with `with connection:`.

#### Several at once, and the standard toolbox

```python
import io
from contextlib import ExitStack, closing, nullcontext, redirect_stdout, suppress

# suppress: ignore specific exceptions, deliberately
with suppress(FileNotFoundError):
    open("/definitely/not/here.txt").close()

# redirect_stdout: capture print output
buffer = io.StringIO()
with redirect_stdout(buffer):
    print("captured")
assert buffer.getvalue() == "captured\n"

# nullcontext: a "do nothing" stand-in, handy for optional behavior
def run(lock=None):
    with lock if lock is not None else nullcontext():
        return "ran"
assert run() == "ran"

# ExitStack: a dynamic number of contexts
import tempfile
from pathlib import Path
with tempfile.TemporaryDirectory() as tmp:
    paths = [Path(tmp) / f"{i}.txt" for i in range(3)]
    for p in paths:
        p.write_text("x", encoding="utf-8")
    with ExitStack() as stack:
        files = [stack.enter_context(open(p, encoding="utf-8")) for p in paths]
        assert [f.read() for f in files] == ["x", "x", "x"]
    assert all(f.closed for f in files)                 # every file was closed on exit
```

Two or more contexts in one `with` statement:

```python
# fragment
with open("in.txt", encoding="utf-8") as src, open("out.txt", "w", encoding="utf-8") as dst:
    dst.write(src.read())

# or, in Python 3.10+, with parentheses over several lines:
with (
    open("in.txt", encoding="utf-8") as src,
    open("out.txt", "w", encoding="utf-8") as dst,
):
    dst.write(src.read())
```

#### Context managers you already know

| `with ...` | Guarantees |
|---|---|
| `open(path)` | the file is closed |
| `tempfile.TemporaryDirectory()` | the directory is deleted |
| `threading.Lock()` | the lock is released |
| `sqlite3.connect(...)` (as a transaction) | commit or rollback |
| `httpx.Client()` / `Session()` | connections are closed (P3) |
| `unittest.mock.patch(...)` / `monkeypatch` | the patch is undone |
| `pytest.raises(Exception)` | asserts that an exception occurs |

### 8.5 How to recognize it

- You see a pair: **open/close, acquire/release, begin/commit, set/restore, start/stop**.
- Cleanup must happen **even on error**.
- You have a `try/finally` whose only job is cleanup.
- You want to **time**, **trace**, or **log** a block of code.
- You want to temporarily change something (the working directory, an environment variable, a setting) and put it back.

### 8.6 How to think

1. **What is the "enter" action and the matching "exit" action?** Write them as a pair first.
2. **What must always happen at the end?** That goes in `finally` (or `__exit__`).
3. **Should an exception be swallowed?** Almost always **no**. Let it propagate after cleanup, unless you deliberately handle one specific type.
4. **What does the block need from the manager?** Return it from `__enter__` (or `yield` it).
5. **Class or generator?** Use `@contextmanager` for simple cases and a class when you need to keep state, support reuse, or expose several methods.
6. **Don't hide I/O.** A context manager that opens a network connection on `__enter__` should say so in its name and docstring.

### 8.7 Tips, tricks, and memory hooks

- **"Pairs: enter and exit, always."**
- **"`yield` inside `try/finally`."**
- **"Return `False` from `__exit__`. Don't swallow errors."**
- **"`with` beats `try/finally` for cleanup."**
- **`suppress`** states clearly that you meant to ignore an error.
- **`ExitStack`** handles "a variable number of resources".
- **Name them for what they do:** `temporary_env`, `timer`, `transaction`, `cd`.
- **Test them with exceptions inside the block,** not just the happy path.

### 8.8 Traps and debugging

- **Returning `True` from `__exit__` by accident** (swallowing every error).
- **A `@contextmanager` generator without `try/finally`:** cleanup skipped on error.
- **Yielding more than once** in a `@contextmanager` generator (`RuntimeError`).
- **Using the resource after the `with` block** (a closed file).
- **Forgetting `__enter__` must return the thing** you want for `as`.
- **Nested contexts with the wrong order of cleanup:** exits run in reverse order of entry (last in, first out).
- **Doing slow or risky work in `__enter__`** with no cleanup if it fails halfway.
- **Debug:** add prints in `__enter__` and `__exit__`, and raise an exception inside the block to see the exit path.

### 8.9 Logic-building drills

**Drill 1: Predict the order.**

```python
# fragment
from contextlib import contextmanager

@contextmanager
def tag(name):
    print("enter", name)
    try:
        yield
    finally:
        print("exit", name)

with tag("a"):
    with tag("b"):
        print("body")
```

*Answer:* `enter a`, `enter b`, `body`, `exit b`, `exit a`.

**Drill 2: Find the bug.**

```python
# fragment
@contextmanager
def opened(path):
    f = open(path)
    yield f
    f.close()
```

*Answer:* if the body raises, `f.close()` is never reached. Use `try: yield f / finally: f.close()` (or just use `with open(...)` directly).

**Drill 3: Write** a `cd(path)` context manager that changes the working directory and restores it, and a `capture_logs` manager that collects messages:

```python
import os
import tempfile
from contextlib import contextmanager
from pathlib import Path


@contextmanager
def cd(path):
    old = os.getcwd()
    os.chdir(path)
    try:
        yield Path(path)
    finally:
        os.chdir(old)


@contextmanager
def capture(messages):
    messages.append("start")
    try:
        yield messages
    finally:
        messages.append("stop")


start = os.getcwd()
with tempfile.TemporaryDirectory() as tmp:
    with cd(tmp) as here:
        assert Path.cwd().resolve() == Path(tmp).resolve()
    assert os.getcwd() == start

log = []
try:
    with capture(log):
        log.append("work")
        raise RuntimeError
except RuntimeError:
    pass
assert log == ["start", "work", "stop"]
```

### 8.10 Exercises

1. Write a `timer` context manager (generator form) that stores the elapsed time in a dictionary you pass in.
2. Write `rollback_on_error(items)` that restores a list to its original contents if an exception occurs inside the block.
3. Write `retry_block(times)`: explain why a context manager **cannot** re-run its block, and what to use instead (a decorator or a function).
4. Write a class-based `Counter` context manager that counts how many times its block was entered.
5. Use `ExitStack` to open N files in a folder and read the first line of each.
6. Explain what `__exit__`'s three arguments are, and when each is `None`.

*Answers.* (3) A `with` block runs once. The manager cannot jump back to run it again. Retrying needs a function or decorator that can call the code multiple times. (6) The exception type, instance, and traceback. All three are `None` when the block finishes without an exception.

### 8.11 Interview questions

**Q: What is a context manager?**
An object that defines setup and teardown around a block of code via `__enter__` and `__exit__`, used with the `with` statement to guarantee cleanup.

**Q: What does `__exit__` receive and what does its return value mean?**
The exception type, value, and traceback (or `None`s). A truthy return value suppresses the exception. A falsy one lets it propagate.

**Q: How do you create a context manager from a generator?**
Decorate a generator function with `@contextlib.contextmanager`, put setup before a single `yield` and teardown after it (in `finally`).

**Q: Why prefer `with open(...)` over `open()` and `close()`?**
It closes the file even if an exception occurs, and it's shorter and clearer.

**Q: What does `ExitStack` do?**
It manages a dynamic collection of context managers, entering them as needed and exiting them all in reverse order.

**Q: In what order do nested `with` blocks exit?**
Reverse order of entry (last entered, first exited).

### 8.12 AI engineering corner

- **Timing and cost tracking:** `with track_usage(label) as usage:` starts a timer, and on exit records latency and tokens to your logs even if the call failed.
- **Tracing spans:** `with span("retrieve_documents"):` marks a stage so you can see where time goes in a pipeline (the idea behind OpenTelemetry).
- **Clients and sessions:** HTTP and model clients are context managers, so connections close properly.
- **Temporary state in tests:** `monkeypatch` and `patch` are context managers that undo themselves.
- **Safe agent actions:** a transaction-like context for "dry run, then apply" side effects, or a sandbox directory that is deleted afterward.
- **Budget guards:** a context manager that raises if the tokens used in the block exceed a limit.

### 8.13 Recap

- A **context manager** guarantees setup and cleanup around a block: `__enter__` / `__exit__`, or `@contextmanager` with one `yield`.
- **Put the `yield` in `try/finally`.** Don't swallow exceptions unless you mean to.
- The `as` variable is whatever `__enter__` returns or the generator yields.
- Standard tools: `suppress`, `redirect_stdout`, `nullcontext`, `ExitStack`, `closing`.
- Exit order is the reverse of entry. Test the error path too.

---

# Part 3: Types and validation

---

## Chapter 9: Type hints

### 9.1 Why this matters

Python does not require you to declare types, which keeps small scripts quick. But in larger programs, the question "what *is* this value?" becomes the main source of bugs. **Type hints** let you write the answer down: `def total(prices: list[float]) -> float`. Tools (your editor, `mypy`, `pyright`) then check your code *before* you run it, catching many mistakes. Hints also act as the best documentation, help AI assistants write correct code, and, in tools like Pydantic, FastAPI, and agent frameworks, they are read **at runtime** to validate data and build schemas. Modern professional Python is typed.

### 9.2 Try it first

What does this function accept and return? Write down all the things you are unsure about.

```python
# fragment
def find(items, key, default=None):
    ...
```

Now write a signature that removes the doubt: say the types of `items`, `key`, `default`, and the result. (Compare with 9.4.)

### 9.3 The idea in plain words

> **Picture: labels on shipping boxes.** The postal service does not open boxes. It reads the label. Type hints are labels. They do **not** change what happens when your program runs (Python ignores them), but a *checker* reads all the labels before the boxes ship and says: "this box is labeled 'fragile, glass' but you're stacking a 50 kg weight on it."

Three facts to keep in mind:

1. **Hints are not enforced at runtime** by Python itself. `def f(x: int)` still accepts `"hello"`.
2. **A static checker** (mypy, pyright) reads the hints and reports mismatches *without running the code*.
3. **Libraries can read hints at runtime** (`get_type_hints`, Pydantic, FastAPI) to validate data and generate schemas.

### 9.4 Step by step

#### The basics

```python
def greet(name: str, times: int = 1) -> str:
    return ("Hello, " + name + "! ") * times

count: int = 3                         # a variable annotation (usually unnecessary: inferred)
names: list[str] = []                  # needed when the type can't be inferred from an empty literal

def log(message: str) -> None:         # None means "returns nothing useful"
    print(message)
```

**Where to put hints:** on **function parameters and return types**, especially public functions. Let inference handle local variables.

#### Collections and unions

```python
def average(values: list[float]) -> float: ...
def lookup(table: dict[str, int], key: str) -> int | None: ...    # "int or None"
def pair() -> tuple[int, str]: ...                                  # exactly two items: an int and a str
def numbers() -> tuple[int, ...]: ...                               # any number of ints
def unique(items: set[str]) -> frozenset[str]: ...
```

- `list[int]` (lowercase, built-in) works from Python 3.9. Older code writes `List[int]` from `typing`.
- `X | None` (Python 3.10+) replaces `Optional[X]`. Both mean "either an `X` or `None`".
- `X | Y` means "either".

**Answer to the opening question:**

```python
from typing import TypeVar

T = TypeVar("T")

def find(items: list[T], key: str, default: T | None = None) -> T | None:
    ...
```

Now it is clear that `find` takes a list of some type `T`, returns a `T` or `None`, and the default must match the same `T`.

#### Narrowing: how checkers follow your logic

```python
def length_or_zero(text: str | None) -> int:
    if text is None:
        return 0
    return len(text)            # here the checker knows text is a str

def first_word(text: str | None) -> str:
    return text.split()[0]      # a checker flags this: text may be None
```

An `if x is None` check **narrows** the type in the branches. This is why types prevent real bugs: they force you to handle `None`.

#### Abstract types for parameters, concrete types for returns

```python
from collections.abc import Callable, Iterable, Iterator, Mapping, Sequence

def total(values: Iterable[float]) -> float:       # accepts a list, tuple, set, generator...
    return sum(values)

def first(items: Sequence[str]) -> str:           # needs indexing: list, tuple, str
    return items[0]

def describe(data: Mapping[str, int]) -> str:     # any dict-like, read-only
    return ", ".join(f"{k}={v}" for k, v in data.items())

def apply(func: Callable[[int], str], x: int) -> str:     # a function taking an int, returning a str
    return func(x)

def count_up(n: int) -> Iterator[int]:            # a generator is an iterator
    for i in range(n):
        yield i

assert total([1.0, 2.0]) == 3.0 and total(x * 1.0 for x in range(3)) == 3.0
assert apply(str, 5) == "5"
assert list(count_up(3)) == [0, 1, 2]
```

**Guideline:** accept the **most general** type you need (`Iterable`, `Mapping`, `Sequence`), and return a **concrete** one (`list`, `dict`). That keeps callers flexible.

#### `Any`, `object`, `Literal`, `Final`, aliases

```python
from typing import Any, Final, Literal

def parse(raw: Any) -> int: ...                       # Any: "no checking here". Use sparingly: it switches checking off
Mode = Literal["fast", "accurate"]                     # only these exact values are allowed

def run(mode: Mode) -> str:
    return f"running {mode}"

MAX_RETRIES: Final = 3                                 # a checker flags any reassignment

type UserId = int                                      # a type alias (Python 3.12+ syntax)
type Scores = dict[str, list[float]]
```

`Literal` is great for small fixed sets of options (like a role or a mode), and checkers will flag `run("slow")`.

#### `TypedDict`: describing the shape of a dictionary

```python
from typing import NotRequired, TypedDict

class Movie(TypedDict):
    title: str
    year: int
    rating: NotRequired[float]          # may be missing

def show(movie: Movie) -> str:
    return f"{movie['title']} ({movie['year']})"

m: Movie = {"title": "Heat", "year": 1995}
assert show(m) == "Heat (1995)"
```

A `TypedDict` is only a *hint*: at runtime it is still a plain `dict`, with no validation. For real validation, use Pydantic (Chapter 10).

#### Generics: functions and classes that work for any type

In Python 3.12+, type parameters go in square brackets:

```python
def first_or[T](items: list[T], default: T) -> T:
    return items[0] if items else default

assert first_or([3, 4], 0) == 3
assert first_or([], "none") == "none"


class Stack[T]:
    def __init__(self) -> None:
        self._items: list[T] = []

    def push(self, item: T) -> None:
        self._items.append(item)

    def pop(self) -> T:
        return self._items.pop()


s = Stack[int]()
s.push(1)
assert s.pop() == 1
```

The checker then knows `Stack[int].pop()` returns an `int` and flags `s.push("text")`. (Older code writes `T = TypeVar("T")` and `class Stack(Generic[T])`.)

#### Hints for decorators: keep the function's signature

```python
import functools
from collections.abc import Callable

def timed[**P, R](func: Callable[P, R]) -> Callable[P, R]:      # P = the parameters, R = the result
    @functools.wraps(func)
    def wrapper(*args: P.args, **kwargs: P.kwargs) -> R:
        return func(*args, **kwargs)
    return wrapper

@timed
def add(a: int, b: int) -> int:
    return a + b

assert add(1, 2) == 3        # a checker still knows add takes two ints and returns an int
```

`ParamSpec` (`**P`) lets a decorator preserve the exact signature of what it wraps.

#### Methods that return their own class: `Self`

```python
from typing import Self

class Builder:
    def __init__(self) -> None:
        self.parts: list[str] = []

    def add(self, part: str) -> Self:        # returns an instance of whatever class this is
        self.parts.append(part)
        return self

assert Builder().add("a").add("b").parts == ["a", "b"]
```

#### Protocols (recap) and classes as types

```python
from typing import Protocol

class Greeter(Protocol):
    def greet(self, name: str) -> str: ...

class English:
    def greet(self, name: str) -> str:
        return f"Hello, {name}"

def welcome(g: Greeter, who: str) -> str:
    return g.greet(who)

assert welcome(English(), "Ada") == "Hello, Ada"
```

#### Reading hints at runtime

```python
from typing import get_type_hints

def f(x: int, y: str | None = None) -> bool:
    return True

assert get_type_hints(f) == {"x": int, "y": str | None, "return": bool}
```

Libraries use this to build things automatically. Here is a small version of what agent frameworks do: turn a typed function into a **tool schema** for a model.

```python
import inspect
from typing import get_type_hints

JSON_TYPES = {int: "integer", float: "number", str: "string", bool: "boolean"}


def tool_schema(func):
    hints = get_type_hints(func)
    properties, required = {}, []
    for name, param in inspect.signature(func).parameters.items():
        properties[name] = {"type": JSON_TYPES[hints[name]]}
        if param.default is inspect.Parameter.empty:
            required.append(name)
    return {
        "name": func.__name__,
        "description": (func.__doc__ or "").strip(),
        "parameters": {"type": "object", "properties": properties, "required": required},
    }


def get_weather(city: str, days: int = 1) -> str:
    """Get the weather forecast for a city."""
    return "sunny"


assert tool_schema(get_weather) == {
    "name": "get_weather",
    "description": "Get the weather forecast for a city.",
    "parameters": {
        "type": "object",
        "properties": {"city": {"type": "string"}, "days": {"type": "integer"}},
        "required": ["city"],
    },
}
```

This is why a clear **name, docstring, and type hints** on a function directly improve how well a model uses it as a tool.

#### Running a type checker

```text
uv add --dev mypy          # or: uv add --dev pyright
uv run mypy .              # check the whole project
uv run mypy --strict src/  # the strictest settings
```

A checker prints messages like these (the exact wording varies):

```text
app.py:12: error: Argument 1 to "length_or_zero" has incompatible type "int"; expected "str | None"
app.py:20: error: Item "None" of "str | None" has no attribute "split"
```

**Adopt typing gradually.** Start by typing public functions and new code, and run the checker in your editor and in CI. You do not have to annotate everything on day one (*gradual typing*). Use `# type: ignore[code]` sparingly, with a reason, for a line you cannot fix yet.

#### Forward references and circular imports

A hint can refer to a class that isn't defined yet, or imported only for typing:

```python
from __future__ import annotations      # makes all annotations lazy strings (older versions; see the note below)
from typing import TYPE_CHECKING

if TYPE_CHECKING:                        # imported only for the checker: avoids circular imports at runtime
    from myapp.models import User

def owner_name(user: User) -> str:
    return user.name
```

(Python 3.14 evaluates annotations lazily by default, so quotes and `from __future__ import annotations` are needed much less. Check which version your project targets.)

### 9.5 How to recognize it

Add hints when:

- A function is **public**, used by other modules, or by other people.
- **None** is a possible value (a lookup that can fail).
- A function accepts **several kinds** of input.
- You want your **editor** to autocomplete and warn you.
- The data crosses a **boundary** (an API, a tool for a model, a configuration).
- You work with **AI coding assistants**: types are a precise specification they can follow, and a way for you to catch their mistakes.

### 9.6 How to think

1. **Type the boundaries first:** public function signatures, dataclass fields, class attributes.
2. **Ask "can this be `None`?"** If yes, write `| None` and handle it.
3. **Be general in, specific out:** `Iterable[str]` in, `list[str]` out.
4. **Use `Literal` or an `Enum`** for small fixed sets of values.
5. **Reach for `Protocol`** when you mean "anything with these methods".
6. **Avoid `Any`** unless you really have no information. Each `Any` is a hole in the safety net.
7. **Let the checker teach you:** each error is a place where your mental model and your code disagree.
8. **Don't use hints to validate untrusted data.** They don't run at runtime. That is Pydantic's job.

### 9.7 Tips, tricks, and memory hooks

- **"Hints are labels, not locks."**
- **"Type the signature, infer the locals."**
- **"`X | None` forces you to handle `None`."**
- **"General in, specific out."**
- **"Avoid `Any`."**
- **"Static checkers check; Pydantic validates."**
- Use `reveal_type(x)` (understood by checkers) to ask "what type do you think this is?".
- Treat checker errors like failing tests: fix them or explain the ignore.
- A well-typed signature is the **shortest specification** you can give an AI assistant.

### 9.8 Traps and debugging

- **Thinking hints are enforced:** they are not.
- **`Optional` confusion:** `Optional[int]` means `int | None`, **not** "an optional parameter". A parameter is optional only if it has a default.
- **Mutable defaults** are still a bug even when typed (`x: list[int] = []`).
- **Using `list` for a parameter** when `Sequence` or `Iterable` would also work.
- **Overusing `Any`** or `# type: ignore` until the checker says nothing useful.
- **Hints on `*args`** describe each item: `*args: int` means each extra argument is an `int`.
- **Circular imports** caused by importing classes only for hints (use `TYPE_CHECKING`).
- **`dict` vs `TypedDict`:** `dict[str, int]` is a dictionary with any number of string keys. A `TypedDict` has specific named keys.
- **Hints and performance:** negligible at runtime. Their cost is your time to write them, repaid in bugs avoided.

### 9.9 Logic-building drills

**Drill 1: Add hints** to each:

```python
# fragment
def mean(nums): return sum(nums) / len(nums)
def get(d, k): return d.get(k)
def shout(words): return [w.upper() for w in words]
def apply_all(funcs, x): return [f(x) for f in funcs]
```

*Answers.*

```python
from collections.abc import Callable, Iterable

def mean(nums: list[float]) -> float: ...
def get(d: dict[str, int], k: str) -> int | None: ...
def shout(words: Iterable[str]) -> list[str]: ...
def apply_all[T, R](funcs: list[Callable[[T], R]], x: T) -> list[R]: ...
```

**Drill 2: What would a checker say?**

```python
# fragment
def double(x: int) -> int:
    return x * 2

double("a")
y: str = double(3)
```

*Answer:* both lines are errors: a `str` is not an `int`, and an `int` cannot be assigned to a `str` variable. (At runtime, `double("a")` actually returns `"aa"`, and nothing fails, which is why static checking matters.)

**Drill 3: Handle `None`.** Fix the unsafe function:

```python
# fragment
def domain(email: str | None) -> str:
    return email.split("@")[1]
```

*Answer:*

```python
def domain(email: str | None) -> str:
    if email is None or "@" not in email:
        raise ValueError("not a valid email address")
    return email.split("@", 1)[1]

assert domain("ada@example.com") == "example.com"
```

**Drill 4: Write** a generic function `group_by` and a `Literal`-based function:

```python
from collections.abc import Callable, Iterable
from typing import Literal


def group_by[T, K](items: Iterable[T], key: Callable[[T], K]) -> dict[K, list[T]]:
    groups: dict[K, list[T]] = {}
    for item in items:
        groups.setdefault(key(item), []).append(item)
    return groups


Role = Literal["system", "user", "assistant"]

def make_message(role: Role, content: str) -> dict[str, str]:
    return {"role": role, "content": content}


assert group_by(["apple", "avocado", "banana"], key=lambda w: w[0]) == {
    "a": ["apple", "avocado"], "b": ["banana"],
}
assert make_message("user", "Hi") == {"role": "user", "content": "Hi"}
```

### 9.10 Exercises

1. Add full type hints to the `Account`, `Stack`, and `Shape` classes from earlier chapters.
2. Write a typed `Cache[K, V]` generic class with `get`, `set`, and a maximum size.
3. Write a `TypedDict` for a chat message and a function that converts a list of them to a single prompt string.
4. Write `Handler = Callable[[str], str]` as an alias, and a function that applies a list of handlers in order.
5. Install `mypy` in a scratch project, write three deliberate type errors, and read the messages.
6. Extend `tool_schema` to support `list[str]` and `Literal[...]` parameters.
7. Explain the difference between `Optional[int]` and a parameter with a default of `None`.

*Answers.* (7) `Optional[int]` is only a type: "an `int` or `None`". A parameter becomes optional to the caller only if it has a default value (it could be `x: int | None` with no default, which is a *required* argument that may be `None`).

### 9.11 Interview questions

**Q: Does Python enforce type hints?**
No. They are ignored at runtime by the interpreter. Static checkers (mypy, pyright) and libraries (Pydantic, FastAPI) use them.

**Q: What is the difference between `list` and `List` (or `Sequence`)?**
`list[int]` is the built-in generic (3.9+); `typing.List` is the older equivalent. `Sequence[int]` is an abstract type accepting lists, tuples, and strings-like sequences, so it is better for parameters.

**Q: What does `Optional[X]` mean?**
`X | None`. It says the value may be `None`, not that the argument may be omitted.

**Q: What is a `TypeVar` / generic?**
A placeholder type that links the types of inputs and outputs, such as "a list of `T` returns a `T`".

**Q: What is a `Protocol`?**
A structural type: any object with the specified methods and attributes matches it, with no inheritance needed.

**Q: Why use type hints in a dynamic language?**
Early bug detection, better editor support, self-documenting code, safer refactoring, and runtime tooling (validation, schemas).

**Q: What is gradual typing?**
Adding types incrementally. Untyped code is treated as `Any`, so you can adopt checking module by module.

### 9.12 AI engineering corner

- **Typed signatures are the contract for tools.** Frameworks turn `def search(query: str, limit: int = 5)` plus its docstring into the JSON schema a model reads. Good hints and docstrings mean better tool calls.
- **Types for model I/O:** `Message`, `ToolCall`, `Completion` as typed dataclasses or Pydantic models (next chapter), so every function says exactly what it takes and returns.
- **`Literal` for roles, modes, and model names** prevents typos that would only fail at the API.
- **Protocols for providers:** `class TextModel(Protocol)` lets you type your code against "any model" and pass real or fake clients.
- **A checker as a safety net for AI-written code:** assistants often produce code that "looks right" but passes the wrong type. Run `mypy`/`pyright` on everything they write.
- **Hints are not validation.** Model output is untrusted text. Parse and validate it (Pydantic), don't just annotate it.

### 9.13 Recap

- Hints are **labels**: ignored at runtime, checked by tools, read by libraries.
- Type the **signatures**. Use `list[int]`, `dict[str, int]`, `X | None`, `Callable[[A], B]`, `Literal[...]`, `TypedDict`, generics (`def f[T](...)`), `Protocol`, `Self`.
- **Be general in parameters, specific in returns.** Avoid `Any`. Handle `None` explicitly.
- Run a checker (`mypy`/`pyright`) in your editor and CI. Adopt gradually.
- For data from outside your program, **validate with Pydantic**.

---

## Chapter 10: Pydantic: validating data

*Chapters 10 to 14 are in a compact format: the same ideas, with less repetition than the earlier chapters.*

### 10.1 Why this matters

Type hints don't check anything at runtime, and dataclasses don't validate. But data from outside is **untrusted**: API JSON, user forms, environment variables, and above all **text written by a language model**. **Pydantic** parses, converts, and validates such data according to ordinary type hints, giving you a clean typed object or a precise error report. It powers FastAPI and most LLM and agent frameworks.

*Install:* `uv add pydantic` (and `uv add pydantic-settings`). This chapter uses **Pydantic v2** (old tutorials show v1 names such as `.dict()` and `@validator`).

**Try it first.** An API returns `{"name": "Ada", "age": "30", "tags": ["a"]}`. How many lines would it take to check by hand that `name` is a non-empty string, `age` converts to an int from 0 to 120, `tags` is a list of strings, and nothing is missing? (Roughly 20. The model below is five.)

> **Picture: airport security.** Everything arriving from outside is checked and converted at the checkpoint. What comes out is trusted. Inside the airport nobody re-checks.

### 10.2 Core usage

```python
# needs: pydantic
from pydantic import BaseModel, Field, ValidationError


class User(BaseModel):
    name: str
    age: int = Field(ge=0, le=120)
    tags: list[str] = Field(default_factory=list)


u = User(name="Ada", age="30")                      # "30" is converted to 30 (lax mode)
assert u.age == 30 and u.tags == []
assert u.model_dump() == {"name": "Ada", "age": 30, "tags": []}

try:
    User(name="Ada", age="abc")
except ValidationError as e:
    assert e.errors()[0]["loc"] == ("age",)         # WHERE
    assert e.errors()[0]["type"] == "int_parsing"   # WHAT

try:
    User(age=5)
except ValidationError as e:
    assert e.errors()[0]["type"] == "missing"

v = User.model_validate_json('{"name": "Bo", "age": 5}')      # parse + validate JSON text in one step
assert v.model_dump_json() == '{"name":"Bo","age":5,"tags":[]}'
```

`ValidationError` collects **all** problems. `e.errors()` is a list of dictionaries (`loc`, `type`, `msg`, `input`): show it to users, log it, or feed it back to a model.

**In/out cheat sheet:** `model_validate(dict)` and `model_validate_json(text)` in; `model_dump()` and `model_dump_json()` out; `model_json_schema()` for tool and output schemas; `model_copy(update={...})` for a changed copy.

### 10.3 Nesting, constraints, and custom validation

```python
# needs: pydantic
from typing import Annotated
from pydantic import BaseModel, Field, ValidationError, field_validator, model_validator

Percent = Annotated[float, Field(ge=0, le=100)]          # a reusable constrained type


class Address(BaseModel):
    city: str
    zip_code: str | None = None


class Customer(BaseModel):
    name: str = Field(min_length=1, max_length=80)
    address: Address                                       # nested model
    discount: Percent = 0.0


c = Customer.model_validate({"name": "Ada", "address": {"city": "London"}})
assert c.address.city == "London" and c.address.zip_code is None


class Signup(BaseModel):
    email: str
    password: str
    confirm: str

    @field_validator("email")
    @classmethod
    def clean_email(cls, v: str) -> str:
        v = v.strip().lower()
        if "@" not in v:
            raise ValueError("invalid email address")
        return v

    @model_validator(mode="after")
    def passwords_match(self):
        if self.password != self.confirm:
            raise ValueError("passwords do not match")
        return self


assert Signup(email="  ADA@Example.COM ", password="x", confirm="x").email == "ada@example.com"
try:
    Signup(email="a@b.c", password="x", confirm="y")
except ValidationError:
    pass
```

Common constraints: `gt ge lt le min_length max_length pattern`. A `ValueError` raised in a validator becomes a `ValidationError` entry.

### 10.4 Strictness, extra keys, unions, schemas

```python
# needs: pydantic
from typing import Annotated, Literal, Union
from pydantic import BaseModel, ConfigDict, Field, ValidationError


class Strict(BaseModel):
    model_config = ConfigDict(strict=True, extra="forbid", frozen=True)
    count: int


for bad in ({"count": "3"}, {"count": 3, "unknown": 1}):
    try:
        Strict(**bad)                  # a string is refused, and so is an unknown key
    except ValidationError:
        pass


class TextBlock(BaseModel):
    type: Literal["text"]
    text: str


class ToolUse(BaseModel):
    type: Literal["tool_use"]
    name: str
    input: dict


Block = Annotated[Union[TextBlock, ToolUse], Field(discriminator="type")]     # pick the model by the "type" tag


class Reply(BaseModel):
    blocks: list[Block]


r = Reply.model_validate({"blocks": [{"type": "text", "text": "hi"},
                                      {"type": "tool_use", "name": "search", "input": {"q": "x"}}]})
assert isinstance(r.blocks[1], ToolUse)


class SearchArgs(BaseModel):
    query: str = Field(description="What to search for")
    limit: int = Field(default=5, ge=1, le=20)


schema = SearchArgs.model_json_schema()
assert schema["properties"]["query"]["type"] == "string" and schema["required"] == ["query"]
```

- **Lax (default)** converts compatible values (`"30"` → `30`). **Strict** refuses.
- **Unknown keys are silently dropped** unless you set `extra="forbid"`. Forbid them where typos matter (configuration).
- `model_json_schema()` is how agent frameworks tell a model what arguments a tool takes. Then they **validate the arguments the model sends back** with `model_validate`.

### 10.5 Settings and secrets

```python
# needs: pydantic-settings
import os
from pydantic import SecretStr
from pydantic_settings import BaseSettings, SettingsConfigDict


class Settings(BaseSettings):
    model_config = SettingsConfigDict(env_prefix="APP_")
    api_key: SecretStr
    default_model: str = "small"
    max_tokens: int = 500


os.environ["APP_API_KEY"] = "sk-demo"
os.environ["APP_MAX_TOKENS"] = "1000"                      # env values are strings: converted to int
settings = Settings()
assert settings.max_tokens == 1000 and settings.api_key.get_secret_value() == "sk-demo"
assert "sk-demo" not in repr(settings)                      # SecretStr hides the key from logs
del os.environ["APP_API_KEY"], os.environ["APP_MAX_TOKENS"]
```

Settings fail **at startup** with a clear message when something is missing, which is exactly when you want to know. (Avoid field names that start with `model_`: Pydantic reserves that prefix.)

### 10.6 The key AI pattern: validate a model's reply, feed errors back, retry

```python
# needs: pydantic
from typing import Literal
from pydantic import BaseModel, Field, ValidationError


class Verdict(BaseModel):
    label: Literal["positive", "negative", "neutral"]
    confidence: float = Field(ge=0, le=1)


def ask_structured(llm, prompt, model_cls, max_attempts=3):
    messages = [prompt]
    last_error = None
    for _ in range(max_attempts):
        reply = llm(messages)
        try:
            return model_cls.model_validate_json(reply)
        except ValidationError as err:
            last_error = err
            messages = [prompt, f"Your reply was invalid: {err.errors(include_url=False)}. Reply with valid JSON only."]
    raise ValueError(f"no valid reply after {max_attempts} attempts") from last_error


replies = iter(["not json", '{"label": "positive", "confidence": 2}', '{"label": "positive", "confidence": 0.9}'])
verdict = ask_structured(lambda messages: next(replies), "Classify.", Verdict)     # a scripted fake: no real model
assert verdict.label == "positive" and verdict.confidence == 0.9
```

### 10.7 Tips and traps

- **Validate at the edge, trust inside.** Convert untrusted data to models once, as it enters.
- **Dataclass for data you create, Pydantic for data you receive.**
- **Lax coercion surprises:** `"1"`, `1.0`, and `True` may all become `1`. Use `strict` where it matters (money, tool arguments).
- **Extra keys vanish** unless `extra="forbid"`.
- **Models don't re-validate on assignment** unless `validate_assignment=True`.
- **Don't put business logic or slow calls in validators.**
- **Use `SecretStr` for keys.** v1 → v2: `.dict()` → `model_dump()`, `.json()` → `model_dump_json()`, `parse_obj` → `model_validate`, `@validator` → `@field_validator`.

### 10.8 Exercises (with answers)

1. Write an `EvalCase` model and a loader for a `.jsonl` file that returns `(cases, problems)` where `problems` holds `(line_number, error_text)`. *Answer:* loop with `enumerate(lines, start=1)`, try `EvalCase.model_validate_json(line)`, collect `(n, str(err))` on `ValidationError`.
2. Write `parse_tool_args(model_cls, raw_json)` returning `(args, None)` or `(None, error_text)` for an agent loop.

```python
# needs: pydantic
from pydantic import BaseModel, ValidationError


def parse_tool_args(model_cls, raw_json):
    try:
        return model_cls.model_validate_json(raw_json), None
    except ValidationError as err:
        return None, "; ".join(f"{'.'.join(map(str, e['loc']))}: {e['msg']}" for e in err.errors())


class Args(BaseModel):
    query: str
    limit: int = 5


args, error = parse_tool_args(Args, '{"query": "cats", "limit": 3}')
assert error is None and args.limit == 3
args, error = parse_tool_args(Args, '{"limit": "many"}')
assert args is None and "query" in error and "limit" in error
```

3. What does `Conf(retires=5)` do if `Conf` has a `retries` field and default config? *Answer:* the misspelled key is silently ignored, so `retries` keeps its default. Add `extra="forbid"`.

### 10.9 Interview questions

- **Dataclass vs Pydantic?** Dataclasses generate boilerplate and don't validate. Pydantic validates, coerces, serializes, and generates JSON Schema.
- **Lax vs strict?** Lax converts compatible inputs. Strict requires exact types.
- **How do you handle an LLM that returns bad JSON?** Validate with a model. On failure, retry a few times with the validation errors fed back, then fall back or raise. Log the raw reply.
- **How do you hide a key in logs?** `SecretStr`.

### 10.10 AI engineering corner

Validate **every** model reply and **every** tool-call argument before acting on it. A malformed or malicious argument then becomes a clean error rather than an executed action. Use one validated `Settings` at startup, and validate evaluation datasets line by line.

### 10.11 Recap

Pydantic **parses, converts, and validates** untrusted data. Define fields with hints, `Field(...)`, nesting, validators, and discriminated unions. `model_validate`/`model_dump`/`model_json_schema`. Validate at the edge, forbid unknown keys where typos matter, use `SecretStr`, and for model output: validate, feed errors back, retry, fail loudly.

---

# Part 4: Professional practice

---

## Chapter 11: Design patterns and clean design

### 11.1 Why this matters

Code that works is step one. Code that is **easy to change** is the skill. This chapter gives a few design habits and patterns, in plain Python, that keep code flexible and testable. Several (strategies, registries, adapters, state machines) are exactly the shapes of AI application code.

**Try it first.** `process(order)` has `if/elif` chains for payment types and shipping types and sends emails. Adding "bank transfer" means editing it in several places, and it is hard to test. How could adding a payment method touch **one new piece of code and no existing logic**? (See 11.3.)

> **Picture: a power strip with standard sockets.** Any device with the right plug works. To add a device you build a plug. You never rebuild the strip.

### 11.2 Principles

| Principle | Meaning in Python |
|---|---|
| **Separate what changes from what stays** | put the varying part behind a small interface (a function, a protocol) |
| **Depend on interfaces, not details** | your logic talks to "a model", not "OpenAI". Inject dependencies |
| **Pure core, I/O at the edges** | decisions are pure functions; files, network, and time sit in a thin outer layer |
| **One reason to change** | small functions and classes with one job |
| **KISS / YAGNI** | prefer a function, then a dataclass, then a class. Don't build "just in case" layers. Abstract after **two real cases** |

### 11.3 Patterns in light Python

**Strategy** (behavior you can swap) is just passing a function: `sorted(items, key=len)`.

**Registry/factory** answers the opening question:

```python
PAYMENTS = {}

def payment(name):
    def decorator(func):
        PAYMENTS[name] = func
        return func
    return decorator


@payment("card")
def pay_by_card(cents):
    return {"method": "card", "fee": round(cents * 0.03)}

@payment("transfer")
def pay_by_transfer(cents):
    return {"method": "transfer", "fee": 50}


def pay(method, cents):
    try:
        handler = PAYMENTS[method]
    except KeyError:
        raise ValueError(f"unknown payment method: {method!r}") from None
    return handler(cents)


assert pay("card", 1000)["fee"] == 30
assert pay("transfer", 1000)["fee"] == 50
```

A new method is **one new function** with `@payment("...")`. `pay` never changes (open for extension, closed for modification).

**Adapter** (make a foreign interface fit yours):

```python
class ThirdPartyClient:                                   # not yours
    def generate_text(self, text_in, max_len):
        return {"output": text_in.upper()[:max_len]}


class ModelAdapter:                                        # speaks YOUR interface
    def __init__(self, client, max_len=100):
        self.client, self.max_len = client, max_len

    def complete(self, prompt: str) -> str:
        return self.client.generate_text(prompt, self.max_len)["output"]


assert ModelAdapter(ThirdPartyClient(), max_len=5).complete("hello world") == "HELLO"
```

**Dependency injection** for time and randomness:

```python
from datetime import datetime, timezone

def is_expired(created_at, ttl_seconds, now=None):
    now = now or datetime.now(timezone.utc)
    return (now - created_at).total_seconds() >= ttl_seconds

created = datetime(2026, 1, 1, 12, 0, tzinfo=timezone.utc)
assert is_expired(created, 60, now=datetime(2026, 1, 1, 12, 2, tzinfo=timezone.utc)) is True
assert is_expired(created, 60, now=datetime(2026, 1, 1, 12, 0, 30, tzinfo=timezone.utc)) is False
```

**Repository** (hide where data lives): `greeting(repo, user_id)` calls `repo.get(user_id)`. In tests pass an in-memory repo, in production a database-backed one with the same methods.

**Middleware** (stackable layers around a call):

```python
def with_logging(call, log):
    def wrapped(prompt):
        log.append(f"in: {prompt}")
        result = call(prompt)
        log.append(f"out: {result}")
        return result
    return wrapped


def with_cache(call, cache):
    def wrapped(prompt):
        if prompt not in cache:
            cache[prompt] = call(prompt)
        return cache[prompt]
    return wrapped


calls, log, cache = [], [], {}

def core(prompt):
    calls.append(prompt)
    return prompt.upper()

model = with_logging(with_cache(core, cache), log)
assert model("hi") == "HI" and model("hi") == "HI"
assert calls == ["hi"] and len(log) == 4              # the core ran once; logging saw both calls
```

**State machine** (legal transitions as data):

```python
from enum import Enum

class State(Enum):
    PENDING = "pending"
    PAID = "paid"
    SHIPPED = "shipped"
    CANCELLED = "cancelled"

ALLOWED = {
    State.PENDING: {State.PAID, State.CANCELLED},
    State.PAID: {State.SHIPPED, State.CANCELLED},
    State.SHIPPED: set(),
    State.CANCELLED: set(),
}

def move(current, target):
    if target not in ALLOWED[current]:
        raise ValueError(f"cannot go from {current.value} to {target.value}")
    return target

assert move(move(State.PENDING, State.PAID), State.SHIPPED) is State.SHIPPED
try:
    move(State.SHIPPED, State.PENDING)
except ValueError:
    pass
```

**Functional core, imperative shell:** keep decisions pure and test them with plain asserts:

```python
def decide_retry(error_name, attempt, max_attempts=3):
    transient = {"TimeoutError", "ConnectionError", "RateLimitError"}
    if error_name in transient and attempt < max_attempts:
        return min(2 ** attempt, 30)          # seconds to wait, then retry
    return None                                # do not retry

assert decide_retry("RateLimitError", 1) == 2
assert decide_retry("RateLimitError", 3) is None
assert decide_retry("ValueError", 1) is None
```

The thin shell loops, sleeps, and calls `decide_retry`.

### 11.4 Clean-code habits

- **Names reveal intent** (`remaining_budget`, not `rb`). Verbs for functions, `is_`/`has_` for booleans.
- **Small functions** at one level of abstraction. **Guard clauses** instead of deep nesting.
- **No magic values:** named constants or an `Enum`. **No boolean flag parameters** that switch behavior: write two functions.
- **Comments explain *why*.** Delete dead code. Fail early with clear messages.
- **DRY, but don't merge things that merely look alike.**

### 11.5 Recognizing smells

| Smell | Remedy |
|---|---|
| long `if/elif` choosing behavior by name | registry / strategy / `match` |
| a feature means editing many places | isolate what varies behind an interface |
| a function that is hard to test (network, clock) | inject dependencies, split pure logic from I/O |
| a class that does everything | split by responsibility |
| the same parameters travel together | a dataclass |
| a flag argument changes behavior | split into two functions |

### 11.6 Traps

Over-engineering (five layers for a 50-line script), a base class with one subclass, god objects, hidden global state (module-level mutable singletons make tests interfere), leaky abstractions, and inheritance used for reuse.

### 11.7 Exercises (with answers)

1. Replace an `if/elif` chain choosing an output format with a registry. *Answer:* `FORMATS = {"json": to_json, "csv": to_csv}` and `FORMATS[name](data)`, with a clear error for unknown names.
2. Make this testable: `def pick(options): c = random.choice(options); time.sleep(2); return c`. *Answer:* `def pick(options, rng=random, sleep=time.sleep)`, and tests pass a fixed `rng` and a fake `sleep`.
3. Sketch a design with several model providers, optional caching, retries, and logging. *Answer:* a `TextModel` protocol; one adapter per provider; wrappers (`with_cache`, `with_retry`, `with_logging`) that take a model and return a model; configuration chooses the wrappers; a `FakeModel` for tests.

### 11.8 Interview questions

- **What is dependency injection?** Providing dependencies from outside instead of creating them inside. It decouples code and makes testing with fakes easy.
- **Strategy in Python?** Interchangeable behaviors behind a common interface, often just a function passed in.
- **Open/Closed?** Extend by adding code (a new strategy), not by editing existing logic.
- **Why avoid singletons and global state?** Hidden dependencies and shared mutable state make code hard to test.
- **Functional core, imperative shell?** Business decisions in pure functions, side effects in a thin outer layer.

### 11.9 AI engineering corner

Model providers behind a protocol with adapters. Caching, retries, rate limits, and logging as middleware around model calls. A tool registry plus Pydantic argument validation. The agent loop as an explicit state machine (bounded, loggable, testable). Repositories for conversations and documents. Pure prompt builders (`build_prompt(question, chunks) -> str`), with the model call as the only impure step.

### 11.10 Recap

Put **what changes behind an interface**. **Inject** dependencies. Keep a **pure core** and a thin **I/O shell**. Light-Python patterns: strategy (functions), registry, adapter, repository, middleware, state machine (Enum plus a table). Abstract after two real cases. Prefer the simplest tool.

---

## Chapter 12: Testing with `pytest`

### 12.1 Why this matters

Tests are how you change code without fear, and how you check code that an AI assistant wrote for you. Without tests, every change is a gamble. `pytest` is the standard tool. Its tests are plain functions with plain `assert`s.

*Install:* `uv add --dev pytest`. *Run:* `uv run pytest -q`.

**Try it first.** Write three tests for `slugify(text)`, which turns `"Hello World"` into `"hello-world"`. What edge cases would you include? (Empty string, extra spaces, punctuation.)

> **Picture: a smoke detector and a safety net.** Tests don't prevent bugs. They tell you **immediately** when something you did broke something else.

### 12.2 The basics

Layout:

```text
myproject/
    src/textutils.py
    tests/test_textutils.py       # files named test_*.py, functions named test_*
```

```python
# src/textutils.py
import re

def slugify(text: str) -> str:
    return re.sub(r"[^a-z0-9]+", "-", text.lower()).strip("-")
```

```python
# needs: pytest        (tests/test_textutils.py)
import pytest
from textutils import slugify


def test_slugify_joins_words_with_dashes():
    assert slugify("Hello World") == "hello-world"


@pytest.mark.parametrize(
    "raw, expected",
    [("  A  B  ", "a-b"), ("C++ rocks!", "c-rocks"), ("", ""), ("---", "")],
)
def test_slugify_edge_cases(raw, expected):
    assert slugify(raw) == expected


def test_float_math_uses_approx():
    assert 0.1 + 0.2 == pytest.approx(0.3)


def test_bad_input_raises():
    with pytest.raises(ValueError, match="positive"):
        raise ValueError("must be positive")
```

Useful options: `-x` (stop at the first failure), `-k name` (run matching tests), `--lf` (rerun last failures), `-vv` (more detail), `-s` (show `print` output).

**Arrange, Act, Assert:** set up the inputs, call the thing, check the result. **One behavior per test.** Name tests for the behavior: `test_<unit>_<scenario>_<expected>`.

### 12.3 Fixtures: reusable setup (and teardown)

```python
# needs: pytest
import pytest


@pytest.fixture
def sample_file(tmp_path):                      # tmp_path: a fresh temporary folder per test (built in)
    path = tmp_path / "data.txt"
    path.write_text("a\nb\n", encoding="utf-8")
    return path


def test_reads_lines(sample_file):              # request a fixture by naming it as a parameter
    assert sample_file.read_text(encoding="utf-8").splitlines() == ["a", "b"]


@pytest.fixture
def connection():
    conn = {"open": True}
    yield conn                                   # the test runs here
    conn["open"] = False                         # teardown: always runs afterward


def test_uses_connection(connection):
    assert connection["open"] is True


def test_env(monkeypatch):                       # monkeypatch undoes itself after the test
    monkeypatch.setenv("APP_MODE", "test")
    import os
    assert os.environ["APP_MODE"] == "test"
```

Put shared fixtures in `tests/conftest.py`. Built-ins worth knowing: `tmp_path`, `monkeypatch`, `capsys` (capture prints), `caplog` (capture logs).

### 12.4 Fakes beat mocks: testing code that calls a model

Design code with injected dependencies (Chapter 11), then test it with **fakes**:

```python
# src/assistant.py
class Assistant:
    def __init__(self, llm, memory):
        self.llm, self.memory = llm, memory

    def ask(self, question):
        self.memory.append(question)
        return self.llm.complete(question)
```

```python
# needs: pytest        (tests/test_assistant.py)
from assistant import Assistant


class FakeLLM:
    def __init__(self, replies):
        self.replies, self.prompts = list(replies), []

    def complete(self, prompt):
        self.prompts.append(prompt)
        return self.replies.pop(0)


def test_ask_remembers_and_returns_reply():
    memory = []
    bot = Assistant(FakeLLM(["hello!"]), memory)
    assert bot.ask("hi") == "hello!"
    assert memory == ["hi"]


def test_ask_sends_the_question_to_the_model():
    llm = FakeLLM(["x"])
    Assistant(llm, []).ask("what?")
    assert llm.prompts == ["what?"]
```

A **fake** is a simple working stand-in (a scripted model). A **mock** (`unittest.mock.Mock`) records calls and lets you assert on them: `m = Mock(return_value=1); m(2); m.assert_called_once_with(2)`. Prefer fakes with dependency injection. Use `patch` only for code you cannot change.

**What to test for LLM code:** your **parsing and validation** (feed it good, malformed, and empty replies), your **prompt building** (pure functions), your **retry and fallback logic** (fakes that fail twice, then succeed), and your **tool dispatch** (scripted tool calls). Do **not** make unit tests depend on a real model: they would be slow, costly, and non-deterministic. Real-model quality checks belong in a separate **evaluation** suite.

### 12.5 Good test habits

- **Test behavior, not implementation.** Tests that mirror the code break on every refactor.
- **Cover edge cases:** empty, one item, duplicates, negatives, boundaries, and the **error paths**.
- **Fast and isolated:** no network, no shared state, no order dependence. Use `tmp_path`, never real files.
- **Deterministic:** inject clocks and seeds. A flaky test is a bug in the test.
- **Red, green, refactor (TDD):** write a failing test, make it pass, then clean up. Even doing this for bug fixes ("first write the test that reproduces the bug") is valuable.
- **Stress-test against a brute force** for tricky logic: compare your fast version with a slow, obviously correct one on random small inputs.
- **Property-based tests** (`uv add --dev hypothesis`) generate many inputs for you:

```python
# needs: pytest, hypothesis
from hypothesis import given, strategies as st

@given(st.lists(st.integers()))
def test_sorting_twice_changes_nothing(xs):
    assert sorted(sorted(xs)) == sorted(xs)
```

- **Coverage** (`uv add --dev pytest-cov`, `uv run pytest --cov`) shows which lines ran. It does **not** show that the behavior is right. 100% coverage with weak asserts is worthless.

### 12.6 Traps

Asserting too little (a test that can never fail), testing implementation details, tests that depend on each other or on the order, real network or clock in tests, huge fixtures, over-mocking (the test passes while the real code is broken), and ignoring failing or flaky tests.

### 12.7 Exercises (with answers)

1. Write parametrized tests for `is_leap(year)` covering 1900, 2000, 2023, 2024. *Answer:* `@pytest.mark.parametrize("year, expected", [(1900, False), (2000, True), (2023, False), (2024, True)])`.
2. Write a test for a function that reads a config file, using `tmp_path`. *Answer:* write a small JSON file into `tmp_path`, call the function with its path, assert on the parsed result, and add a second test for the missing-file error with `pytest.raises(FileNotFoundError)`.
3. A function uses `time.sleep(5)` and `random.random()`. How do you test it quickly and deterministically? *Answer:* inject `sleep` and `rng` as parameters, passing a fake `sleep` that records its argument and a fixed `rng`.

### 12.8 Interview questions

- **Unit vs integration tests?** Unit tests check one piece in isolation (fast). Integration tests check pieces working together (slower, fewer).
- **What is a fixture?** Reusable setup (and optional teardown) injected into tests by name.
- **Fake vs mock?** A fake is a simple working substitute. A mock records interactions for assertions.
- **How do you test code that calls an external API?** Inject the client, use a fake or recorded responses, test parsing and error handling, and keep any live checks in a separate suite.
- **Does 100% coverage mean the code is correct?** No. It only means each line ran.

### 12.9 AI engineering corner

Tests are your **verification** layer for AI-assisted code: run them on everything an assistant writes. Write the failing test first (it doubles as a precise specification), then let the assistant make it pass. For agents, script a `FakeLLM` that returns tool calls and verify the loop dispatches them, respects step limits, and recovers from tool errors.

### 12.10 Recap

Plain functions with plain `assert`s. Parametrize for edge cases, fixtures for setup, `tmp_path` and `monkeypatch` for isolation. **Inject dependencies and use fakes.** Test behavior and error paths, keep tests fast and deterministic, and keep real-model quality checks in a separate evaluation suite.

---

## Chapter 13: Writing professional code

### 13.1 Why this matters

Working code is the minimum. Professional code is **readable, checked, reproducible, and reviewable**: someone else (or you in six months) can understand it, trust it, and change it. Most of this is cheap tooling and good habits.

### 13.2 The toolchain (all configured in `pyproject.toml`)

| Tool | Job | Command |
|---|---|---|
| **Ruff** | linting and formatting (fast, replaces flake8, isort, black) | `uv run ruff check .` / `uv run ruff format .` |
| **mypy** or **pyright** | static type checking | `uv run mypy .` |
| **pytest** | tests | `uv run pytest` |
| **pre-commit** | run the checks before each commit | `uv run pre-commit install` |
| **uv** | environments and dependencies | `uv sync`, `uv add` |

```toml
[tool.ruff]
line-length = 100
target-version = "py312"

[tool.ruff.lint]
select = ["E", "F", "I", "B", "UP", "SIM"]     # errors, pyflakes, import order, bugbear, upgrades, simplify

[tool.mypy]
python_version = "3.12"
strict = true

[tool.pytest.ini_options]
testpaths = ["tests"]
addopts = "-q"
```

A minimal CI workflow (check the current versions of the actions when you set it up):

```yaml
name: ci
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: astral-sh/setup-uv@v5
      - run: uv sync
      - run: uv run ruff check .
      - run: uv run mypy .
      - run: uv run pytest
```

**The rule:** the checks run automatically on every change. A red build blocks the merge.

### 13.3 Project layout and documentation

```text
myproject/
    pyproject.toml
    README.md                 # what it is, how to install, how to run, how to test (two or three commands)
    .gitignore                # .venv/, __pycache__/, .env
    .env.example              # documents required variables, with fake values (committed)
    src/myapp/__init__.py
    src/myapp/...
    tests/...
```

- **Docstrings:** a one-line summary in the imperative ("Return the average of..."), then details only if needed. Document **why** and surprising behavior, not the obvious.
- **README:** a stranger should get it running in a few commands.
- **Type hints** on public functions. **Logging** (not `print`) in libraries and services.
- **Configuration** from environment variables via validated settings (Chapter 10). **Secrets never in Git.**

### 13.4 Habits that make code reviewable

- **Small commits** with messages that say *why* (`fix: reject empty prompts before calling the model`).
- **Small pull requests** that do one thing. Describe what, why, how to test, and risks.
- **Read your own diff first.** Delete debug prints and dead code.
- **Review checklist:** Does it do what the description says, and only that? Edge cases and error paths handled? Tests added or updated? Names clear? Any secrets or hard-coded paths? Any new dependency (is it trustworthy)? Could I maintain this in six months?

### 13.5 Security checklist (quick)

- Never `eval`/`exec` untrusted text. Never `pickle.load` untrusted data.
- **Parameterize SQL** (placeholders), never build queries with f-strings.
- `subprocess.run([...])` with a list, never `shell=True` with user text.
- Validate and limit input size at the boundary. Check file paths from users (path traversal).
- Keep secrets in environment variables or a secret manager. Rotate leaked keys.
- Keep dependencies few and updated. Check package names.

### 13.6 A refactoring example with tests first

```python
# BEFORE: mixed jobs, a flag parameter, magic strings
def report(rows, as_text):
    out = []
    for r in rows:
        if r["status"] == "ok":
            if as_text:
                out.append(r["name"] + ": " + str(r["score"]))
            else:
                out.append({"name": r["name"], "score": r["score"]})
    return out


# AFTER: select, then format; named constants; one job each
OK = "ok"

def passing(rows):
    return [r for r in rows if r["status"] == OK]

def as_lines(rows):
    return [f"{r['name']}: {r['score']}" for r in rows]

def as_records(rows):
    return [{"name": r["name"], "score": r["score"]} for r in rows]


rows = [{"name": "a", "status": "ok", "score": 3}, {"name": "b", "status": "bad", "score": 1}]
assert report(rows, True) == as_lines(passing(rows)) == ["a: 3"]            # same behavior before and after
assert report(rows, False) == as_records(passing(rows))
```

The safe refactoring loop: **tests green → small change → tests green → commit.**

### 13.7 Working with AI coding assistants

- **Write the spec first:** inputs, outputs, examples, edge cases. Give the tests.
- **Ask for a plan**, then small steps. One change per commit.
- **Review the diff like a teammate's PR:** wrong assumptions, invented APIs, missing edge cases, deleted tests, security holes.
- **Run the checks** (ruff, mypy, pytest). If there's no test for the behavior, write one.
- **Never paste secrets or private data** into prompts.

### 13.8 Exercises (with answers)

1. Add Ruff, mypy, and pytest to a scratch project and make `uv run ruff check . && uv run mypy . && uv run pytest` pass. *Answer:* `uv add --dev ruff mypy pytest`, add the `pyproject.toml` sections above, fix what they report.
2. Write the README "Getting started" section for a `uv` project. *Answer:* "Install uv. `uv sync`. Copy `.env.example` to `.env` and fill it in. `uv run pytest`. `uv run python -m myapp`."
3. Why is `.env.example` committed but `.env` not? *Answer:* the example documents the variables with fake values and is safe. The real file holds secrets.

### 13.9 Interview questions

- **What do linters and formatters do?** Linters flag likely bugs and style problems. Formatters make layout consistent automatically, ending style debates.
- **Why run checks in CI?** So nothing unchecked reaches the main branch, regardless of who forgot to run what locally.
- **What belongs in a good pull request?** One focused change, a clear description, tests, and no unrelated edits.
- **How do you manage secrets?** Outside the code and Git, via environment variables or a secret manager, validated at startup and never logged.

### 13.10 AI engineering corner

Prompts, schemas, and evaluation datasets are **code**: version them, review them, and test them. Pin dependency versions with the lock file, because AI libraries change quickly. Record model names, prompt versions, and library versions with every evaluation run.

### 13.11 Recap

Automate the checks (Ruff, mypy, pytest, CI). Keep layout, README, docstrings, and types tidy. Small commits and PRs, review your own diff first, refactor with tests green, treat secrets and untrusted input with care, and verify everything an AI assistant writes.

---

## Chapter 14: Mixed review and mastery checklist

### 14.1 How to use this chapter

Attempt each item **before** reading its answer. Mark misses and revisit those chapters after three days.

### 14.2 Predict the output

**P1.**

```python
# fragment
class A:
    x = 1

a, b = A(), A()
a.x = 2
A.x = 3
print(a.x, b.x)
```

**P2.**

```python
# fragment
from dataclasses import dataclass, field

@dataclass
class Box:
    items: list = field(default_factory=list)

a, b = Box(), Box()
a.items.append(1)
print(b.items, a == b)
```

**P3.**

```python
# fragment
def gen():
    yield 1
    yield 2
    yield 3

g = gen()
print(next(g), sum(g), list(g))
```

**P4.**

```python
# fragment
def deco(func):
    print("decorating")
    def wrapper(*a, **k):
        print("calling")
        return func(*a, **k)
    return wrapper

@deco
def f():
    return 1

print("defined")
f()
```

*Answers.* **P1:** `2 3`. **P2:** `[] False`. **P3:** `1 5 []`. **P4:** `decorating`, `defined`, `calling` (the decorator body runs once at definition time; the wrapper on each call).

### 14.3 Find the bug

1. `class Stack: def __init__(self): items = []` then `push` uses `self.items`. *Answer:* `items = []` is a local variable. Use `self.items = []`.
2. A subclass `__init__` never calls `super().__init__(name)`, so `name` is never set. *Answer:* call `super().__init__(name)` first.
3. A decorator's wrapper calls `func(*args, **kwargs)` but doesn't `return` it. *Answer:* decorated functions return `None`. Add `return`, and `@functools.wraps(func)`.
4. `@contextmanager def opened(path): f = open(path); yield f; f.close()`. *Answer:* if the body raises, `close()` never runs. Use `try/finally` around the `yield`.
5. `class Money: def __eq__(self, other): return self.cents == other.cents`, then `{Money(5)}`. *Answer:* defining `__eq__` removes `__hash__`, so it is unhashable, and comparing with a non-`Money` raises `AttributeError`. Use `isinstance`, return `NotImplemented`, and add `__hash__` if the object is immutable.

### 14.4 Write it

1. A `@retry(times, exceptions, sleep)` decorator that retries only the listed exceptions with exponential backoff (Chapter 7).
2. A `Percentage` class whose `value` property rejects anything outside 0 to 100, with a `from_fraction` class method (Chapter 3).
3. A frozen dataclass `Message(role, content)` that rejects unknown roles and empty content (Chapter 4).
4. A generator `chunked(items, size)` that yields lists of `size` items (Chapter 6).
5. A `Protocol` `TextModel` with `complete(prompt) -> str`, a `FakeModel`, and a function that depends only on the protocol (Chapter 5).
6. A `tool_schema(func)` that builds a JSON-schema-like dictionary from a function's type hints and docstring (Chapter 9).

*Reference:* retry, `Percentage`, `Message`, `chunked`, and `tool_schema` are all worked out in Chapters 3, 4, 6, 7, and 9. If you could not write one from memory, redo its chapter exercises.

### 14.5 Design questions

1. **A list of 1 million records must be processed, but memory is tight.** *Answer:* a generator pipeline: read lazily, transform each record, batch for writing, keep only aggregates.
2. **Your agent code calls a model, tools, and the clock. How do you test it?** *Answer:* inject all three. Use a scripted `FakeModel`, fake tools, and a fixed clock. Test the loop's step limit, tool-error recovery, and parsing of bad replies.
3. **Data arrives from an API with missing and mistyped fields.** *Answer:* a Pydantic model at the boundary (`extra="forbid"` where typos matter), with structured error handling, and typed objects inside.
4. **You must support three model providers.** *Answer:* a `TextModel` protocol, one adapter per provider, middleware for retries, caching, and logging, and a fake for tests.

### 14.6 Mastery checklist

- [ ] I can design a class with invariants, and explain `self`, class vs instance attributes, and the shared-mutable-attribute trap.
- [ ] I can implement `__repr__`, `__eq__`/`__hash__`, `__lt__`, `__len__`, `__getitem__`, `__iter__`, `__call__`, and explain when Python calls them.
- [ ] I can use properties, class methods, and static methods, and keep objects valid.
- [ ] I can write dataclasses (`default_factory`, `frozen`, `__post_init__`) and choose between dataclass, `TypedDict`, and Pydantic.
- [ ] I can choose between inheritance, composition, and protocols, and use `super()` and ABCs.
- [ ] I can write iterators and generators, pipelines, and explain laziness and exhaustion.
- [ ] I can write decorators (with arguments, with `wraps`), including retry, cache, and registry.
- [ ] I can write context managers (class and `@contextmanager`) with correct cleanup.
- [ ] I can add type hints (unions, generics, `Protocol`, `Literal`, `TypedDict`) and run a type checker.
- [ ] I can validate untrusted data with Pydantic, including a model-reply retry loop and tool-argument validation.
- [ ] I can apply strategy, registry, adapter, middleware, and state-machine patterns, and inject dependencies.
- [ ] I can write pytest tests with parametrization, fixtures, and fakes.
- [ ] I can set up Ruff, mypy, pytest, and CI, and review code with a checklist.

### 14.7 What next

**Book P3** (advanced Python: performance, concurrency, `asyncio`, HTTP clients, logging, packaging, databases, security) and **Book P4** (NumPy, pandas, and Python for AI work). In parallel, continue the DSA books.

---

*End of Book P2.*

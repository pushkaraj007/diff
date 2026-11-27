# Python → Backend → AI Engineer: 12-Week Roadmap

> **Goal:** In 12 weeks, go from Python basics to someone who can design, build, test, deploy, and *verify* production-grade Python backends with LLM features (RAG, agents, evals).
> **Last reviewed:** November 2026. Tools and versions change quickly; when a link is dead, search the tool's name plus "docs".

---

## Table of contents

1. [Read this first](#1-read-this-first)
2. [What "hard to replace" means](#2-what-hard-to-replace-means)
3. [The full skill list](#3-the-full-skill-list)
4. [Time budget and daily routine](#4-time-budget-and-daily-routine)
5. [Day 0: environment setup](#5-day-0-environment-setup)
6. [Placement test: where do you start?](#6-placement-test-where-do-you-start)
7. [Month 1: Python mastery and CS fundamentals (Weeks 1–4)](#7-month-1-python-mastery-and-cs-fundamentals-weeks-14)
8. [Month 2: Backend engineering (Weeks 5–8)](#8-month-2-backend-engineering-weeks-58)
9. [Month 3: AI engineering (Weeks 9–12)](#9-month-3-ai-engineering-weeks-912)
10. [The DSA track (runs all 12 weeks)](#10-the-dsa-track-runs-all-12-weeks)
11. [Capstone project](#11-capstone-project)
12. [How to use AI tools while learning](#12-how-to-use-ai-tools-while-learning)
13. [Portfolio, resume, and job search](#13-portfolio-resume-and-job-search)
14. [Interview question bank](#14-interview-question-bank)
15. [Python mastery checklist](#15-python-mastery-checklist)
16. [Templates: daily log, weekly review, design doc](#16-templates)
17. [Common mistakes](#17-common-mistakes)
18. [After week 12](#18-after-week-12)
19. [Master resource index](#19-master-resource-index)
20. [Progress tracker](#20-progress-tracker)

---

## 1. Read this first

**Assumptions** (change the plan if they are wrong):

- You can already write some Python. Your workspace has two Python/TypeScript projects (`InvestIQ`, `iq-studio`) that call LLMs, so you are not starting from zero. Section 6 tells you which weeks you can compress.
- You can spend about **25 hours per week** (roughly 3 hours on weekdays, 5 to 6 hours on each weekend day). If you have less, stretch the plan to 16 weeks instead of skipping the building parts.
- You use Windows. Most of the backend world runs on Linux, so you will use **WSL2** from day 0.
- Your target is Python backend and AI engineering roles. This is not an ML research or model-training roadmap.

**Three rules that make this work:**

1. **Build more than you watch.** For each hour of video or reading, spend at least one hour writing code. Tutorials you only watch give you the feeling of progress and little else.
2. **Everything goes in Git.** One GitHub repo per week's deliverable, with a README. This becomes your proof of work.
3. **Verify, don't trust.** Every piece of code, including AI-generated code, needs a test or a run that proves it works. This habit is the core of the whole roadmap.

**How each week is laid out:**

| Section | Meaning |
|---|---|
| Goal | What you can do by Sunday night |
| Learn | Topic checklist. Tick items off |
| Resources | Where to study, and how to use each one |
| Build | The deliverable. Push it to GitHub |
| DSA | The week's slice of the DSA track (Section 10) |
| Done when | Exit criteria. Don't move on until these are true |
| Traps | Mistakes people commonly make this week |

### The 12 weeks at a glance

| Week | Theme | Deliverable |
|---|---|---|
| 1 | Python core I | Expense tracker CLI with tests |
| 2 | Python core II (objects, iterators, decorators, typing) | Log analyzer library with CI |
| 3 | Advanced Python (async, performance, data) | Async data aggregator and report |
| 4 | Linux, OS, networking, Git | Raw-socket HTTP server and systems tools |
| 5 | SQL and databases | Indexed Postgres schema with 15 queries |
| 6 | APIs with FastAPI | Authenticated REST API |
| 7 | Testing, security, Docker, CI/CD | Containerized API with a green pipeline |
| 8 | Architecture, cloud, system design | Public deployment and a design doc |
| 9 | LLM foundations and API engineering | LLM service layer with structured output |
| 10 | Embeddings, search, RAG | RAG service with retrieval eval |
| 11 | Agents | Agent built twice, plus an MCP server |
| 12 | Evals, safety, shipping, job readiness | Released capstone with eval report and threat model |

### Companion books (planned)

Each week has a companion book. The books teach the concepts slowly, with examples, tips, interview questions, and exercises. This roadmap tells you *what to do and when*. The books teach you *how to think about it*. They will live in a `books/` folder next to this file.

| # | File | Topic | Weeks |
|---|---|---|---|
| 1 | `01-think-like-an-engineer.md` | Problem solving, debugging, learning method | All |
| 2 | `02-working-with-ai-coding-agents.md` | Directing, reviewing, and verifying coding agents | All |
| 3 | `03-python-foundations.md` | Python mental model | 1 |
| 4 | `04-python-object-model-and-idioms.md` | OOP, iterators, decorators, typing | 2 |
| 5 | `05-advanced-python.md` | Concurrency, async, performance | 3 |
| 6 | `06-data-work-with-python.md` | NumPy, pandas, statistics | 3 |
| 7 | `07-data-structures-and-algorithms.md` | DSA and pattern recognition | 1 to 12 |
| 8 | `08-linux-os-networking-git.md` | Systems fundamentals | 4 |
| 9 | `09-sql-and-databases.md` | SQL, schema design, indexes, transactions | 5 |
| 10 | `10-apis-with-fastapi.md` | HTTP, REST, auth, FastAPI | 6 |
| 11 | `11-testing-quality-security.md` | Testing strategy and secure coding | 7 |
| 12 | `12-docker-cicd-cloud.md` | Containers, pipelines, cloud | 7 to 8 |
| 13 | `13-architecture-scaling-observability-system-design.md` | Scaling, reliability, system design | 8 |
| 14 | `14-llm-foundations-and-prompting.md` | LLMs, prompting, tool calling | 9 |
| 15 | `15-embeddings-search-and-rag.md` | Embeddings, search, RAG | 10 |
| 16 | `16-agents-1-fundamentals.md` | Agent loop, tools, patterns | 11 |
| 17 | `17-agents-2-agent-engineering.md` | MCP, multi-agent, durability, frameworks | 11 |
| 18 | `18-evals-observability-safety-for-ai.md` | Evals, tracing, prompt injection, guardrails | 11 to 12 |
| 19 | `19-capstone-build-and-ship-an-agentic-product.md` | Guided end-to-end build | 9 to 12 |
| 20 | `20-interviews-and-career.md` | Interview prep and career | 12 |

### The agentic thread

This roadmap treats AI agents in two ways, from week 1 to week 12:

1. **Agents as your tools.** From the first week you use a coding agent (Kiro, Copilot, Claude Code, or similar) to learn, build, and review. Section 12 sets the rules and gives a per-week agentic exercise.
2. **Agents as your product.** From Week 9 on, you build agentic systems: LLM calls, retrieval, tool use, the agent loop, MCP, evals, and safety. The capstone (Section 11) is an agentic product.

Both matter. Agents that write code are only useful if you can judge their output, which needs the fundamentals in Months 1 and 2. Agents you build are only trustworthy if you can test and secure them, which needs Month 3 plus the fundamentals.

---

## 2. What "hard to replace" means

No roadmap makes anyone irreplaceable. Hiring data (see the previous discussion) shows entry-level developer hiring is weak while demand for people who can ship and verify AI-assisted systems is growing. What makes you hard to replace is a *combination* that is uncommon at the entry level:

| Layer | What you can do | Why it's hard to automate |
|---|---|---|
| **Python depth** | Read, debug, and judge code, not just write it | AI writes code. Someone has to know when it is wrong |
| **Backend and data** | Design APIs, schemas, queries, caching, deployments | Requires understanding trade-offs and a specific business |
| **Verification** | Tests, evals, observability, security review | The bottleneck moves from writing to trusting |
| **AI engineering** | Build RAG, agents, tool use, evals, guardrails around LLMs | New field, few people with real shipped experience |
| **Ownership** | Take a vague problem to a live, monitored product | Requires judgment and communication |
| **Proof** | Deployed projects, write-ups, a public track record | Hiring managers trust evidence over claims |

Every week in this roadmap trains one or more of those layers.

---

## 3. The full skill list

Use this as a master checklist. Section 20 has a tick-box version by week.

### A. Python language (deep)
- Syntax, types, control flow, functions, closures, scoping (LEGB)
- Collections: list, tuple, dict, set, `collections`, `itertools`, `functools`
- OOP: classes, inheritance, composition, dunder methods, `dataclasses`, `Protocol`, ABCs
- Iterators, generators, context managers, decorators
- Type hints, `mypy` or `pyright`, `pydantic`
- Error handling, logging, exceptions design
- Modules, packages, virtual environments, `uv`, `pyproject.toml`
- Concurrency: threading, multiprocessing, `asyncio`, the GIL
- Performance: profiling, memory, vectorization
- Testing: `pytest`, fixtures, mocks, property-based tests

### B. Computer science fundamentals
- Big-O, data structures, algorithms (Section 10)
- Operating systems: processes, threads, memory, file systems
- Networking: TCP/IP, DNS, HTTP/HTTPS, TLS, WebSockets
- Databases: relational model, indexes, transactions, isolation
- Concurrency and distributed-systems basics
- Linux command line, shell scripting, Git

### C. Backend engineering
- SQL (advanced) and PostgreSQL
- ORM (SQLAlchemy 2.x) and migrations (Alembic)
- REST API design, FastAPI, Pydantic v2
- Authentication and authorization (sessions, JWT, OAuth2), OWASP Top 10
- Caching (Redis), background jobs and queues, idempotency
- Docker, Docker Compose, CI/CD (GitHub Actions)
- Cloud basics (pick AWS, Azure, or GCP), deployment
- Observability: logs, metrics, traces
- System design, architecture patterns

### D. Data
- NumPy, pandas, Polars
- Basic statistics and the ML vocabulary you need for AI work
- Data cleaning, ETL, simple dashboards

### E. AI engineering
- How LLMs work at the practitioner level (tokens, context window, sampling)
- Prompting, structured outputs, tool/function calling, streaming
- Embeddings, vector search, hybrid search, reranking
- RAG pipelines: ingestion, chunking, retrieval, citations
- Agents, workflows, MCP (Model Context Protocol)
- Evals: golden datasets, LLM-as-judge, regression tests for prompts
- Cost, latency, caching, rate limits, fallbacks
- Safety: prompt injection, PII handling, guardrails, access control
- LLM observability (tracing, prompt versioning)

### F. Professional skills
- Writing a short spec or design doc before coding
- Code review, readable commits and PRs
- Estimating, communicating trade-offs, writing READMEs
- Interviewing: DSA, system design, behavioral

---

## 4. Time budget and daily routine

### Weekly budget (about 25 hours)

| Block | Hours/week | Purpose |
|---|---|---|
| Learn (read, watch, docs) | 6 | New concepts |
| Build (deliverable project) | 10 | Main learning happens here |
| DSA practice | 5 | 45 minutes daily, six days a week |
| Review and write-up | 2 | Weekly review, notes, README |
| Buffer / catch-up | 2 | Something always runs late |

### A typical weekday (3 hours)

| Time | Activity |
|---|---|
| 45 min | DSA: 1 or 2 problems, timed. Write your solution before looking at hints |
| 45 min | Learn: one topic from the week's list |
| 90 min | Build: work on the deliverable |

### A typical weekend day (5 to 6 hours)

| Time | Activity |
|---|---|
| 45 min | DSA |
| 3 hours | Build, with one stretch of no AI assistance (see Section 12) |
| 1 hour | Write-up: README, notes, blog-style summary |
| 30 min | Weekly review on Sunday (template in Section 16) |

### If you fall behind

- Cut breadth, not depth. Skip optional items marked *(optional)* first.
- Never skip the weekly deliverable. A smaller deliverable that works beats a large one that does not.
- Slip a week at most once per month. If you slip twice, extend the plan to 16 weeks.

---

## 5. Day 0: environment setup

Spend half a day on this. It will save you many hours later.

### 5.1 Tools

| Tool | Why | Link |
|---|---|---|
| **WSL2 (Ubuntu)** | A real Linux environment on Windows | [Install WSL](https://learn.microsoft.com/en-us/windows/wsl/install) |
| **Python 3.12 or newer** | Language runtime (install inside WSL) | [python.org downloads](https://www.python.org/downloads/) |
| **uv** | Fast package, venv, and Python version manager | [uv docs](https://docs.astral.sh/uv/) |
| **Ruff** | Linter and formatter | [Ruff docs](https://docs.astral.sh/ruff/) |
| **mypy** or **pyright** | Static type checking | [mypy](https://mypy.readthedocs.io/), [pyright](https://microsoft.github.io/pyright/) |
| **Git + GitHub account** | Version control and portfolio | [Git book](https://git-scm.com/book/en/v2), [GitHub](https://github.com/) |
| **Docker Desktop** (with WSL2 backend) | Containers | [Docker get started](https://docs.docker.com/get-started/) |
| **VS Code or Kiro** | Editor | [VS Code](https://code.visualstudio.com/), [WSL in VS Code](https://code.visualstudio.com/docs/remote/wsl) |
| **PostgreSQL** (run it with Docker) | Main database | [Postgres docs](https://www.postgresql.org/docs/current/) |
| **Postman or httpie** | API testing | [HTTPie](https://httpie.io/) |

### 5.2 First project skeleton

Run these inside WSL:

```bash
# create a project
uv init week01-cli
cd week01-cli

# add dev tools
uv add --dev pytest ruff mypy

# run things
uv run pytest
uv run ruff check .
uv run ruff format .
uv run mypy .
```

Create a `Makefile` or a `justfile` with `test`, `lint`, and `format` targets. You will reuse this in every project.

### 5.3 Git habits (start now)

- Commit small and often, with messages in the form `feat: add expense parser`.
- Create a new branch for each feature, then merge with a pull request, even when you work alone.
- Add a `.gitignore` before the first commit. Never commit `.env` files or API keys.

---

## 6. Placement test: where do you start?

Do this on day 1, in about 2 hours. Be honest.

**Write these without looking anything up:**

1. A function that takes a list of words and returns a dict of word → count, in under 5 lines.
2. A decorator that times how long a function takes.
3. A generator that yields Fibonacci numbers lazily.
4. A class with `__eq__`, `__hash__`, and `__repr__`.
5. A `pytest` test for the function in #1, with parametrization.
6. A SQL query with a `JOIN`, `GROUP BY`, and a window function.
7. A FastAPI endpoint with a Pydantic request model.
8. A function that finds two numbers in a list that sum to a target, in O(n).

**Scoring:**

| Result | Plan |
|---|---|
| 0 to 3 done | Follow the plan as written. Spend extra time on Weeks 1 and 2 |
| 4 to 6 done | Compress Weeks 1 and 2 into one week. Use the extra week for DSA and Week 5 SQL |
| 7 to 8 done | Skim Month 1 using the "Done when" lists. Spend more time on Months 2 and 3 and on a bigger capstone |

Whatever your score, do the **DSA track** and the **"Done when"** lists. Those expose gaps that a quick placement test does not.

---

## 7. Month 1: Python mastery and CS fundamentals (Weeks 1–4)

**Month goal:** Write clean, typed, tested Python. Understand what happens underneath it (memory, OS, network). Start the DSA habit.

### Week 1: Python core I

**Goal:** Write small, correct Python programs with functions, collections, files, and error handling. Set up a repeatable project workflow.

**Learn**
- [ ] Variables, types, truthiness, `None`, mutability vs. immutability
- [ ] Strings and f-strings, slicing, common string methods
- [ ] `list`, `tuple`, `dict`, `set`: operations and time complexity
- [ ] Control flow: `if`, `for`, `while`, `break`/`continue`, `match` statement
- [ ] Functions: arguments, defaults (and the mutable-default trap), `*args`, `**kwargs`, keyword-only args, return values
- [ ] Scope and closures (LEGB rule)
- [ ] Comprehensions (list, dict, set) and when *not* to use them
- [ ] Files and `pathlib`, `json`, `csv`
- [ ] Exceptions: `try/except/else/finally`, raising, custom exceptions
- [ ] Modules and imports, `if __name__ == "__main__"`
- [ ] Reading error tracebacks, using `breakpoint()` and the debugger

**Resources**

| Resource | Use it for | How to use it |
|---|---|---|
| [Official Python Tutorial](https://docs.python.org/3/tutorial/) | The authoritative introduction | Read chapters 3 to 8 and type every example. Don't copy-paste |
| [CS50P (Harvard)](https://cs50.harvard.edu/python/) | Structured course with problem sets | Do the problem sets (free). Skip lectures on topics you already know |
| [Automate the Boring Stuff](https://automatetheboringstuff.com/) | Practical scripting (files, CSV, web) | Pick 3 chapters matching your project. Free online |
| [Exercism Python track](https://exercism.org/tracks/python) | Small exercises with mentor-style feedback | 10 exercises this week. Read the community solutions after you finish yours |
| [Real Python](https://realpython.com/) | Deep articles on specific topics | Look up a topic only when you hit a question. Don't binge |
| [Python Tutor](https://pythontutor.com/) | Visualize how code executes | Paste confusing snippets (mutability, scope) and step through |

**Build:** A command-line **expense tracker** (or a similar tool you would actually use).
- Reads and writes a JSON or CSV file
- Commands: `add`, `list`, `summary --month 2026-11`, `delete`
- Input validation and clear error messages
- Uses `argparse` or [Typer](https://typer.tiangolo.com/)
- At least 10 `pytest` tests
- README with install and usage instructions

**DSA this week:** Big-O notation, arrays, hash maps (see Section 10, Stage 1).

**Done when**
- [ ] You can explain why `def f(x=[])` is a bug
- [ ] You can explain the difference between `is` and `==`
- [ ] Your CLI has tests, passes `ruff` and `mypy`, and runs from a fresh clone using the README only
- [ ] You solved 8 easy DSA problems on arrays and hash maps

**Traps**
- Watching 10 hours of video and writing no code
- Ignoring tracebacks and asking an AI to fix them. Read each error, state what it means, then fix it

---

### Week 2: Python core II (OOP, iterators, decorators, typing)

**Goal:** Use Python's object model and functional features the way experienced developers do.

**Learn**
- [ ] Classes, instance vs. class attributes, `@classmethod`, `@staticmethod`, `@property`
- [ ] Dunder methods: `__init__`, `__repr__`, `__str__`, `__eq__`, `__hash__`, `__len__`, `__iter__`, `__enter__`/`__exit__`
- [ ] Composition vs. inheritance. Why "prefer composition" is advice and not a rule
- [ ] `dataclasses` (`frozen`, `slots`, `field`) and when to choose Pydantic instead
- [ ] `abc.ABC` and `typing.Protocol` (structural typing)
- [ ] Iterators and the iterator protocol. Generators, `yield`, generator expressions
- [ ] Context managers, `contextlib.contextmanager`
- [ ] Decorators (with and without arguments), `functools.wraps`, `functools.lru_cache`, `functools.partial`
- [ ] `itertools` and `collections` (`Counter`, `defaultdict`, `deque`, `namedtuple`)
- [ ] Type hints: `list[int]`, `dict[str, int]`, `X | None`, `TypeVar`, generics, `TypedDict`, `Literal`, `Callable`
- [ ] `logging` (not `print`) and structured log messages
- [ ] Testing with `pytest`: fixtures, parametrization, `tmp_path`, `monkeypatch`, exceptions with `pytest.raises`

**Resources**

| Resource | Use it for | How to use it |
|---|---|---|
| [Python Data Model reference](https://docs.python.org/3/reference/datamodel.html) | What dunder methods really do | Look up each dunder method as you implement it |
| [Fluent Python, 2nd ed.](https://www.oreilly.com/library/view/fluent-python-2nd/9781492056348/) (book) | The best intermediate/advanced Python book | Read the chapters on data model, functions as objects, decorators, and typing. Do the examples |
| [Python typing docs](https://docs.python.org/3/library/typing.html) and [mypy cheat sheet](https://mypy.readthedocs.io/en/stable/cheat_sheet_py3.html) | Typing reference | Annotate everything from Week 1, then fix mypy errors |
| [pytest docs](https://docs.pytest.org/en/stable/) | Testing | Read "Get Started", "Fixtures", and "Parametrize" |
| [Refactoring.Guru: design patterns in Python](https://refactoring.guru/design-patterns/python) | Common patterns, with code | Read Strategy, Factory, Observer, Adapter only. Don't memorize all 23 |
| [ArjanCodes (YouTube)](https://www.youtube.com/@ArjanCodes) | Software design in Python | Watch 3 videos on dataclasses, protocols, and refactoring |
| [mCoding (YouTube)](https://www.youtube.com/@mCoding) | Advanced Python internals | Watch for curiosity, once your core is solid |

**Build:** A **log analyzer library** packaged with `uv` and `pyproject.toml`.
- Parses log files (invent a format or use nginx-style logs) with a generator, so large files do not load into memory
- Pluggable "analyzers" using a `Protocol` (top errors, requests per minute, slowest endpoints)
- A decorator that records how long each analyzer takes
- Fully typed, 90%+ test coverage (`pytest-cov`)
- GitHub Actions workflow that runs `ruff`, `mypy`, and `pytest` on each push

**DSA this week:** Two pointers, sliding window, stacks (Stage 1 and 2).

**Done when**
- [ ] You can write a decorator with arguments from memory
- [ ] You can explain how a `for` loop works using `__iter__` and `__next__`
- [ ] Your library installs with `uv pip install .` and CI is green
- [ ] You have solved 10 more problems, with 2 of them medium difficulty

**Traps**
- Overusing inheritance and writing deep class hierarchies
- Skipping type hints "to go faster". Types are how you catch AI-generated mistakes early

---

### Week 3: Advanced Python (concurrency, performance, data libraries)

**Goal:** Understand how Python runs your code and choose the right concurrency model. Process data efficiently.

**Learn**
- [ ] CPython basics: reference counting, garbage collector, the GIL (and what it does and doesn't block)
- [ ] CPU-bound vs. I/O-bound work. When to use `threading`, `multiprocessing`, `concurrent.futures`, and `asyncio`
- [ ] `asyncio`: event loop, `async`/`await`, tasks, `gather`, `TaskGroup`, timeouts, cancellation
- [ ] Async HTTP with [`httpx`](https://www.python-httpx.org/)
- [ ] Profiling: `cProfile`, `timeit`, [`py-spy`](https://github.com/benfred/py-spy), `tracemalloc`
- [ ] Memory: `__slots__`, generators vs. lists, `sys.getsizeof` pitfalls
- [ ] NumPy: arrays, broadcasting, vectorization
- [ ] pandas: `DataFrame`, indexing, `groupby`, `merge`, `pivot`, time series, handling missing data
- [ ] [Polars](https://docs.pola.rs/) basics: lazy frames and expressions *(optional)*
- [ ] Reading and writing Parquet, CSV, JSON
- [ ] Basic statistics: mean, median, variance, correlation, distributions, sampling bias

**Resources**

| Resource | Use it for | How to use it |
|---|---|---|
| [asyncio docs](https://docs.python.org/3/library/asyncio.html) | Official reference | Read "Coroutines and Tasks" and the high-level API index |
| [Real Python: Async IO](https://realpython.com/async-io-python/) | Gentle explanation | Read first, then write your own examples |
| [Python concurrent.futures](https://docs.python.org/3/library/concurrent.futures.html) | Thread and process pools | Compare thread vs. process pool on a CPU task and an I/O task. Measure both |
| [NumPy absolute beginners guide](https://numpy.org/doc/stable/user/absolute_beginners.html) | NumPy basics | Do the examples in a notebook |
| [pandas getting started tutorials](https://pandas.pydata.org/docs/getting_started/intro_tutorials/) | pandas basics | Go through all of them. Then apply them to a dataset you care about |
| [Kaggle Learn: pandas](https://www.kaggle.com/learn/pandas) and [Data Cleaning](https://www.kaggle.com/learn/data-cleaning) | Short exercises with instant checks | 2 to 3 hours total |
| [Kaggle Datasets](https://www.kaggle.com/datasets) | Practice data | Pick one dataset about a domain you like (finance, sports, movies) |
| [High Performance Python](https://www.oreilly.com/library/view/high-performance-python/9781492055013/) (book) | Performance in depth | Read the profiling and concurrency chapters *(optional)* |

**Build:** An **async data aggregator and report**.
- Fetches data from 3 or more public APIs concurrently with `httpx` and `asyncio` (e.g., weather, currency rates, GitHub API)
- Rate limiting with `asyncio.Semaphore`, retries with exponential backoff, timeouts
- Saves results to Parquet, then analyzes them with pandas in a notebook
- Include a benchmark that shows sequential vs. async timing, and a profile of one slow function you optimized

**DSA this week:** Binary search, linked lists, recursion (Stage 2).

**Done when**
- [ ] You can explain why threads don't speed up CPU-bound Python (and what does)
- [ ] You can show a measured speedup with numbers, not a guess
- [ ] You can do a `groupby` + `merge` + `pivot` in pandas without looking up syntax
- [ ] You solved 10 more problems (binary search, linked list, recursion)

**Traps**
- Using `async` everywhere. It only helps with I/O-bound work
- Optimizing before profiling

---

### Week 4: CS fundamentals, Linux, networking, Git

**Goal:** Understand the machine and the network under your code. Work fluently on the command line.

**Learn**
- [ ] **Linux:** file system layout, permissions, processes (`ps`, `top`, `kill`), pipes and redirection, `grep`, `sed`, `awk`, `find`, `curl`, `ssh`, `systemd` basics, environment variables
- [ ] **Shell scripting:** variables, loops, exit codes, `set -euo pipefail`
- [ ] **OS concepts:** processes vs. threads, virtual memory, file descriptors, system calls, context switches, deadlocks, race conditions
- [ ] **Networking:** OSI/TCP-IP layers, TCP handshake, DNS resolution, HTTP/1.1 vs. HTTP/2, TLS, status codes, headers, cookies, CORS, WebSockets, load balancers, reverse proxies
- [ ] **Git deeply:** branching, rebase vs. merge, `git stash`, `git bisect`, resolving conflicts, `git reflog`, writing good PRs
- [ ] **Security basics:** hashing vs. encryption, salting, symmetric vs. asymmetric crypto, secrets handling

**Resources**

| Resource | Use it for | How to use it |
|---|---|---|
| [MIT Missing Semester](https://missing.csail.mit.edu/) | Shell, Git, debugging, tooling | Do the lectures on shell, editors, version control, debugging, and security. Do the exercises |
| [Linux Journey](https://linuxjourney.com/) | Linux from scratch | Complete Grasshopper and Novice levels, skim Intermediate |
| [OverTheWire: Bandit](https://overthewire.org/wargames/bandit/) | Learn Linux by solving puzzles | Get through level 15 or more |
| [Learn Git Branching](https://learngitbranching.js.org/) | Visual Git practice | Complete all main levels |
| [Pro Git book](https://git-scm.com/book/en/v2) | Git reference | Read chapters 2, 3, and 7 |
| [MDN: HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP) | HTTP reference | Read "Overview", "Messages", "Methods", "Status codes", "CORS" |
| [High Performance Browser Networking](https://hpbn.co/) | TCP, TLS, HTTP/2 in depth | Read chapters 1 to 4 (free online) |
| [CS50x (Harvard)](https://cs50.harvard.edu/x/) | Broad CS foundation | Watch the lectures on memory, data structures, and networking if your CS basics are weak *(optional)* |
| [Operating Systems: Three Easy Pieces](https://pages.cs.wisc.edu/~remzi/OSTEP/) (book) | OS concepts, free | Read the virtualization and concurrency sections *(optional)* |
| [Julia Evans' zines](https://wizardzines.com/) | Friendly explanations of networking, Linux, debugging | Browse the free comics and the paid zines you need |

**Build:** A set of **small systems tools**, all in Python, run in WSL.
1. A tiny **HTTP server** written with only the `socket` module, handling GET requests (no frameworks). Test it with `curl -v`
2. A **port scanner or uptime checker** (scan only your own machine or hosts you own)
3. A **backup script** in bash plus a Python version, with logging and exit codes
4. A **blog post or notes page** titled "What happens when I type a URL and press Enter", written in your own words from what you built

**DSA this week:** Trees, heaps, BFS/DFS intro (Stage 3).

**Done when**
- [ ] You can explain DNS → TCP → TLS → HTTP request → response for a single page load
- [ ] You can read and fix a merge conflict, and rewrite local history safely with interactive rebase
- [ ] You can debug a "port already in use" or "permission denied" error by yourself
- [ ] You solved 10 more problems (trees and heaps)

**Month 1 checkpoint (Sunday of Week 4)**

Take two hours and do the following with no AI help:

1. Solve 2 medium DSA problems in 45 minutes each.
2. Write a typed, tested Python module (about 100 lines) from a one-paragraph spec.
3. Explain to a friend, or to a rubber duck out loud, how `async` differs from threads.

If you struggle with any of them, spend two extra days on that area before starting Week 5.

---

## 8. Month 2: Backend engineering (Weeks 5–8)

**Month goal:** Build, secure, test, containerize, and deploy a real backend service. Learn how professional teams ship code.

### Week 5: SQL and databases

**Goal:** Write non-trivial SQL, design a sound schema, and use an ORM without losing sight of the SQL it produces.

**Learn**
- [ ] Relational model, primary and foreign keys, constraints (`NOT NULL`, `UNIQUE`, `CHECK`)
- [ ] `SELECT`, filtering, sorting, aggregates, `GROUP BY` / `HAVING`
- [ ] Joins: inner, left, right, full, cross, self-joins
- [ ] Subqueries, CTEs (`WITH`), recursive CTEs
- [ ] **Window functions:** `ROW_NUMBER`, `RANK`, `LAG`/`LEAD`, running totals, `PARTITION BY`
- [ ] Schema design: normalization (1NF to 3NF), when to denormalize, many-to-many tables
- [ ] **Indexes:** B-tree, composite indexes, covering indexes, partial indexes. Reading `EXPLAIN ANALYZE`
- [ ] **Transactions:** ACID, isolation levels, locks, deadlocks, optimistic vs. pessimistic locking
- [ ] PostgreSQL features: JSONB, arrays, full-text search, `pgvector` (used again in Week 10)
- [ ] SQLAlchemy 2.x: Core vs. ORM, sessions, relationships, the N+1 query problem, eager loading
- [ ] Migrations with Alembic

**Resources**

| Resource | Use it for | How to use it |
|---|---|---|
| [SQLBolt](https://sqlbolt.com/) | Quick interactive SQL basics | Finish all lessons in one sitting if you are a beginner |
| [PG Exercises](https://pgexercises.com/) | PostgreSQL practice with real queries | Do all sections. Aim for no hints on joins and aggregates |
| [Mode SQL tutorial](https://mode.com/sql-tutorial) | Intermediate and advanced SQL, including window functions | Do the "Advanced" section with their sample data |
| [SQLZoo](https://sqlzoo.net/) | More exercises | Use it as extra practice on weak topics |
| [PostgreSQL tutorial](https://www.postgresqltutorial.com/) | Practical Postgres reference | Look up topics as you need them |
| [Use The Index, Luke](https://use-the-index-luke.com/) | How indexes really work | Read the first 4 chapters. It is the best free resource on this topic |
| [PostgreSQL docs: EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html) | Reading query plans | Run `EXPLAIN ANALYZE` on your own queries before and after adding an index |
| [SQLAlchemy 2.0 tutorial](https://docs.sqlalchemy.org/en/20/tutorial/) | ORM and Core | Follow the "Unified Tutorial" end to end |
| [Alembic tutorial](https://alembic.sqlalchemy.org/en/latest/tutorial.html) | Migrations | Create, upgrade, and downgrade a migration |
| [Designing Data-Intensive Applications](https://dataintensive.net/) (book) | The deep reference on data systems | Read chapters 1 to 3 this week. You will reuse this book for the rest of your career |
| [LeetCode SQL 50](https://leetcode.com/studyplan/top-sql-50/) | SQL interview practice | Do 20 problems |

**Build:** A **library or e-commerce database** in PostgreSQL (run it in Docker).
- At least 6 tables with proper keys and constraints, plus a many-to-many relationship
- 1,000+ rows of seed data (generate with `Faker`)
- 15 meaningful queries, including 5 with window functions and 3 with CTEs
- One slow query that you fix with an index. Show `EXPLAIN ANALYZE` before and after, and write down what changed
- SQLAlchemy models, plus an Alembic migration history
- A demo of an N+1 problem, then the fix

**DSA this week:** Graphs: BFS/DFS, connected components (Stage 3).

**Done when**
- [ ] You can explain what an index does and why it can make writes slower
- [ ] You can explain the difference between `READ COMMITTED` and `SERIALIZABLE` with an example
- [ ] You can write a query with a CTE and a window function without looking anything up
- [ ] You solved 10 more DSA problems and 20 SQL problems

**Traps**
- Treating the ORM as magic. Always log the SQL it generates (`echo=True`)
- Designing the schema in your head with no data. Insert real rows early

---

### Week 6: APIs with FastAPI

**Goal:** Build a well-designed, validated, authenticated REST API backed by Postgres.

**Learn**
- [ ] HTTP semantics: methods, idempotency, status codes, headers, content negotiation
- [ ] REST design: resources, naming, versioning, pagination (offset vs. cursor), filtering, consistent error format
- [ ] FastAPI: routing, path/query/body parameters, dependency injection (`Depends`), middleware, lifespan events, background tasks
- [ ] Pydantic v2: models, validators, settings management (`pydantic-settings`), serialization
- [ ] Async vs. sync endpoints and database sessions (and the pitfalls of mixing them)
- [ ] **Authentication:** password hashing (argon2 or bcrypt), JWT access and refresh tokens, OAuth2 password flow, API keys
- [ ] **Authorization:** roles, resource ownership checks (the most commonly missed bug)
- [ ] Rate limiting, CORS, request IDs, structured error handling
- [ ] Auto-generated OpenAPI docs and how to improve them
- [ ] File uploads, streaming responses, WebSockets *(optional)*

**Resources**

| Resource | Use it for | How to use it |
|---|---|---|
| [FastAPI tutorial](https://fastapi.tiangolo.com/tutorial/) | The official, excellent tutorial | Work through "Tutorial - User Guide" in order. Type everything |
| [FastAPI: Bigger Applications](https://fastapi.tiangolo.com/tutorial/bigger-applications/) | Project structure | Apply this layout to your build |
| [FastAPI: Security](https://fastapi.tiangolo.com/tutorial/security/) | OAuth2, JWT | Implement login and a protected route |
| [Pydantic docs](https://docs.pydantic.dev/latest/) | Validation and settings | Read "Concepts" for models, validators, and serialization |
| [pydantic-settings](https://docs.pydantic.dev/latest/concepts/pydantic_settings/) | Config from environment variables | Replace any hard-coded config |
| [Microsoft REST API Guidelines](https://github.com/microsoft/api-guidelines/blob/vNext/azure/Guidelines.md) | API design conventions | Skim the sections on errors, pagination, and versioning |
| [JWT introduction](https://jwt.io/introduction) | What a JWT is and isn't | Read once. Then read about JWT pitfalls (algorithm confusion, storing tokens) |
| [OWASP API Security Top 10](https://owasp.org/API-Security/) | The most common API vulnerabilities | Read each item and check your own API against the list |
| [HTTPX docs](https://www.python-httpx.org/) | Test client and API calls | Use `httpx.AsyncClient` or FastAPI `TestClient` in tests |
| [Full Stack FastAPI Template](https://github.com/fastapi/full-stack-fastapi-template) | A production-style reference | Read its structure and tests. Don't copy it wholesale |

**Build:** A **task or project-management API** (or a domain you like).
- Users, projects, tasks, comments. Postgres + SQLAlchemy + Alembic
- Register, login, JWT, refresh tokens, role-based access (owner, member)
- Pagination, filtering, sorting on list endpoints
- Consistent error format and request ID in every response
- 30+ tests with `pytest` and a separate test database. Include auth tests: "user A cannot read user B's task"
- Auto-generated docs with good descriptions and examples

**DSA this week:** Heaps, intervals, backtracking (Stage 3).

**Done when**
- [ ] You can explain what is wrong with putting a secret in a JWT payload
- [ ] You can explain `PUT` vs. `PATCH` vs. `POST` regarding idempotency
- [ ] A reviewer can call your API using only the generated docs
- [ ] You solved 10 more DSA problems

**Traps**
- Skipping authorization tests. Broken access control is the most common real-world API flaw
- Returning database models directly from endpoints. Use separate response schemas

---

### Week 7: Testing, quality, security, Docker, CI/CD

**Goal:** Make your code trustworthy and shippable by anyone, on any machine, automatically.

**Learn**
- [ ] Test pyramid: unit, integration, end-to-end. What to mock and what not to mock
- [ ] Advanced `pytest`: fixtures with scopes, `conftest.py`, factories, `pytest-asyncio`, parametrization, markers
- [ ] Mocking: `unittest.mock`, `pytest-mock`, dependency overrides in FastAPI
- [ ] Property-based testing with [Hypothesis](https://hypothesis.readthedocs.io/)
- [ ] Test coverage and why 100% is not the goal
- [ ] Static analysis: `ruff` rules, `mypy --strict` (or pyright), `pre-commit` hooks
- [ ] **Docker:** images, layers, caching, multi-stage builds, volumes, networks, non-root users, `.dockerignore`
- [ ] **Docker Compose:** app + Postgres + Redis in one command
- [ ] **CI/CD with GitHub Actions:** workflows, matrix builds, caching, secrets, building and pushing images
- [ ] **Security:** OWASP Top 10, SQL injection, XSS, CSRF, SSRF, dependency scanning (`pip-audit`), secrets scanning, least privilege
- [ ] Config and secrets: env vars, `.env` for local only, secret managers in cloud
- [ ] [The Twelve-Factor App](https://12factor.net/) principles

**Resources**

| Resource | Use it for | How to use it |
|---|---|---|
| [pytest docs: fixtures](https://docs.pytest.org/en/stable/how-to/fixtures.html) | Fixtures in depth | Refactor your Week 6 tests to use fixtures properly |
| [Hypothesis docs](https://hypothesis.readthedocs.io/) | Property-based testing | Write 3 properties for a pure function (e.g., "sorting is idempotent") |
| [Docker get started](https://docs.docker.com/get-started/) | Core concepts | Work through all parts |
| [Docker best practices](https://docs.docker.com/build/building/best-practices/) | Smaller, safer images | Apply multi-stage builds and run as non-root |
| [Docker Compose docs](https://docs.docker.com/compose/) | Multi-container setup | Write a `compose.yaml` for API + Postgres + Redis |
| [Docker Curriculum](https://docker-curriculum.com/) | Hands-on tutorial | Optional second source if the official docs feel dense |
| [GitHub Actions docs](https://docs.github.com/en/actions) | CI/CD | Build a workflow: lint → type check → test → build image |
| [pre-commit](https://pre-commit.com/) | Run checks before each commit | Add hooks for `ruff`, `mypy`, and secret detection |
| [OWASP Top 10](https://owasp.org/www-project-top-ten/) | Web security risks | Read each item. Write one test or check in your own API for at least five of them |
| [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/) | Concrete fixes | Look up each risk and apply the recommended practice |
| [PortSwigger Web Security Academy](https://portswigger.net/web-security) | Free, hands-on security labs | Do the SQL injection and access control labs (use their sandbox only) |
| [Software Engineering at Google (book, free)](https://abseil.io/resources/swe-book) | How good teams test and review | Read the testing and code review chapters *(optional)* |

**Build:** **Productionize your Week 6 API.**
- Multi-stage `Dockerfile`, non-root user, small image, health check endpoint
- `compose.yaml` that starts API + Postgres (+ Redis) with one command
- GitHub Actions pipeline: `ruff` → `mypy` → `pytest` (with Postgres service) → build image. Fail on any error
- `pre-commit` configured
- Run `pip-audit` and fix or document each finding
- Add a `SECURITY.md` listing what you checked (authentication, authorization, input validation, secrets, rate limiting)
- Coverage report, with a short note on what is intentionally untested

**DSA this week:** Review week. Redo 6 earlier problems you got wrong. Then try 4 new mediums (Stage 3).

**Done when**
- [ ] `git clone` + `docker compose up` gets the API running with no extra steps
- [ ] The CI pipeline runs on every PR and blocks a merge if tests fail
- [ ] You can explain SQL injection and show how your code prevents it
- [ ] You can explain why mocks can hide real bugs and when you used a real database instead

**Traps**
- Writing tests that only check the implementation and break on every refactor. Test behavior
- Hard-coding secrets "just for now"

---

### Week 8: Architecture, scaling, cloud, observability, system design

**Goal:** Deploy to the cloud, understand how services scale and fail, and explain your design decisions.

**Learn**
- [ ] **Caching:** cache-aside, TTLs, invalidation, [Redis](https://redis.io/docs/latest/) data types, cache stampede
- [ ] **Background work:** task queues (Celery, RQ, or Arq), retries, idempotency keys, dead-letter queues
- [ ] **Messaging basics:** queues vs. pub/sub vs. streams (RabbitMQ, Kafka at the concept level)
- [ ] **Scaling:** vertical vs. horizontal, stateless services, load balancing, read replicas, connection pooling, sharding concepts
- [ ] **Reliability:** timeouts, retries with backoff and jitter, circuit breakers, graceful shutdown, health checks
- [ ] CAP theorem, consistency models, eventual consistency (at the concept level)
- [ ] **Observability:** structured logging, metrics (RED/USE), distributed tracing with [OpenTelemetry](https://opentelemetry.io/docs/languages/python/)
- [ ] **Cloud:** pick *one* of AWS, Azure, or GCP. Learn compute (VM/container service), managed Postgres, object storage, IAM, networking basics, cost control
- [ ] **Architecture:** layered/hexagonal architecture, repository pattern, dependency inversion, when a monolith beats microservices
- [ ] **System design method:** requirements → estimates → API → data model → high-level design → deep dives → trade-offs

**Resources**

| Resource | Use it for | How to use it |
|---|---|---|
| [System Design Primer](https://github.com/donnemartin/system-design-primer) | Core system design concepts | Read the main README and do the Anki-style review. Study 5 sample designs |
| [Designing Data-Intensive Applications](https://dataintensive.net/) | Replication, partitioning, transactions | Chapters 5 to 9 as time allows |
| [Architecture Patterns with Python (Cosmic Python, free)](https://www.cosmicpython.com/book/preface.html) | Repository, service layer, events in Python | Read chapters 1 to 6. Apply the repository pattern in your API |
| [Redis docs](https://redis.io/docs/latest/) | Caching and data structures | Add a cache-aside layer to one slow endpoint, then measure |
| [Celery docs](https://docs.celeryq.dev/en/stable/) | Background tasks | Move one slow job (e.g., sending an email or generating a report) to a worker |
| [OpenTelemetry Python](https://opentelemetry.io/docs/languages/python/) | Traces and metrics | Add tracing to your API and view traces locally with Jaeger |
| [Google SRE Book (free)](https://sre.google/sre-book/table-of-contents/) | Reliability thinking | Read the chapters on monitoring and handling overload *(optional)* |
| [AWS Cloud Practitioner](https://aws.amazon.com/certification/certified-cloud-practitioner/) / [Azure AZ-900](https://learn.microsoft.com/en-us/credentials/certifications/azure-fundamentals/) | Structured cloud fundamentals | Pick one. Study the free learning path. The exam is optional |
| [AWS Free Tier](https://aws.amazon.com/free/) | A practice account | **Set a billing alarm on day 1.** Delete everything when you finish |
| [Fly.io docs](https://fly.io/docs/) / [Render docs](https://render.com/docs) | Simple deployment of containers | The fastest way to get a public URL if you want to postpone full cloud setup |
| [ByteByteGo (YouTube)](https://www.youtube.com/@ByteByteGo) | Visual system design explanations | Watch 4 or 5 videos on caching, queues, and load balancing |
| [Hello Interview](https://www.hellointerview.com/) | System design interview prep | Read their delivery framework and 3 problem breakdowns |

**Build:** **Deploy your API publicly** and add production behaviors.
- Deploy the Docker image to a cloud service (Fly.io, Render, AWS App Runner/ECS, Azure Container Apps, or Cloud Run). Use managed Postgres
- Add Redis caching on one endpoint, and report the before and after latency
- Move one slow task to a background worker with retries
- Add structured logging with request IDs, plus an OpenTelemetry trace for one request path
- Write a **design doc** (template in Section 16) of 2 to 3 pages: architecture diagram, data model, trade-offs, failure modes, cost estimate, and what you would change at 100x scale

**DSA this week:** Dynamic programming introduction, tries (Stage 4).

**Done when**
- [ ] Your API has a public URL and you can show its logs and a trace
- [ ] You can design a URL shortener and a rate limiter on a whiteboard in 35 minutes, and explain the trade-offs
- [ ] You can explain what happens when your Redis cache or worker goes down
- [ ] You have a billing alarm and have shut down everything you no longer need

**Traps**
- Reaching for microservices and Kubernetes before you have a scaling problem. A well-structured monolith is the right default
- Leaving cloud resources running and getting a surprise bill

**Month 2 checkpoint (Sunday of Week 8)**
1. Do one 45-minute system design mock (record yourself or ask a friend).
2. Review your API against the OWASP API Top 10 and write down any gaps.
3. Have someone clone your repo cold and run it. Fix every point where they got stuck.

---

## 9. Month 3: AI engineering (Weeks 9–12)

**Month goal:** Build LLM-powered systems that you can test, secure, and trust: structured LLM calls, retrieval, agents, evals, and safety.

**The capstone thread.** Starting in Week 9, spend about 3 hours per week on the capstone (Section 11). Each week's work becomes a layer of the capstone, so Week 12 is integration and polish rather than a scramble.

| Week | Capstone layer |
|---|---|
| 9 | Repo skeleton, auth, LLM service layer, first golden dataset |
| 10 | Document ingestion and RAG with citations |
| 11 | Agent with tools (search, read-only SQL, approval-gated action) and an MCP server |
| 12 | Evals in CI, threat model, tracing, deployment, demo, write-up |

Week 12 is the densest week. If you are behind, protect these in order: evals, safety tests, deployment, then polish.

---

### Week 9: LLM foundations and API engineering

**Goal:** Understand what an LLM is and is not. Call it reliably from Python and get structured, validated output with controlled cost and latency.

**Learn**
- [ ] **Tokens and context:** what a token is, why cost and latency scale with tokens, what the context window limits, why long contexts degrade quality
- [ ] **How LLMs work (intuition level):** next-token prediction, attention at a conceptual level, pretraining vs. fine-tuning vs. preference tuning. You are not training models, but you must be able to explain why they behave as they do
- [ ] **Sampling:** temperature, top-p, why identical prompts can give different answers, why `temperature=0` is not a guarantee
- [ ] **Message roles:** system, user, assistant, tool. How instructions in each are weighted in practice
- [ ] **Prompting as engineering:** clear task statements, examples (few-shot), delimiters, output format specs, giving the model a way to say "I don't know", breaking a task into steps, treating prompts as versioned code
- [ ] **Reasoning models vs. standard models:** when extended thinking helps, what it costs
- [ ] **Structured outputs:** JSON schema constrained output, Pydantic validation, retry-on-validation-failure loops
- [ ] **Tool (function) calling:** the model *requests* a call, your code runs it, you return the result. The model never executes anything itself
- [ ] **Streaming:** server-sent events, partial output handling
- [ ] **Reliability:** timeouts, rate limits (HTTP 429), retries with backoff and jitter, idempotency, fallbacks to another model
- [ ] **Cost and latency control:** prompt caching, smaller models for easy steps, token budgets, batching, logging usage per request
- [ ] **Hallucination:** why it happens, how grounding, citations, and validation reduce it
- [ ] **Multimodal inputs** (images, PDFs) at a basic level
- [ ] Local models with [Ollama](https://ollama.com/) for offline experiments *(optional)*

**Resources**

| Resource | Use it for | How to use it |
|---|---|---|
| [Karpathy: Intro to Large Language Models (video)](https://www.youtube.com/watch?v=zjkBMFhNj_g) | The best one-hour mental model of LLMs | Watch once, then write a one-page summary in your own words |
| [Karpathy: Neural Networks, Zero to Hero](https://karpathy.ai/zero-to-hero.html) | Building a small GPT from scratch | Watch the "Let's build GPT" lecture for depth *(optional but valuable)* |
| [3Blue1Brown: Neural networks](https://www.3blue1brown.com/topics/neural-networks) | Visual intuition for neural nets and transformers | Watch the chapters on transformers and attention |
| [The Illustrated Transformer](https://jalammar.github.io/illustrated-transformer/) | Transformer architecture, visually | Read after the videos |
| [Hugging Face LLM Course](https://huggingface.co/learn/llm-course) | Hands-on with models and tokenizers | Do the chapters on tokenizers and transformers basics |
| [Anthropic docs](https://docs.claude.com/) | API usage, prompting, tool use, caching | Read the "Build with Claude" guides on prompt engineering, tool use, and structured output |
| [Anthropic prompt engineering overview](https://docs.claude.com/en/docs/build-with-claude/prompt-engineering/overview) | Prompting techniques that work in practice | Apply each technique to one of your own tasks and compare results |
| [Anthropic courses (GitHub)](https://github.com/anthropics/courses) | Interactive notebooks on prompting and tool use | Run the notebooks and change the prompts |
| [Anthropic cookbook](https://github.com/anthropics/anthropic-cookbook) | Code recipes | Look up patterns as needed |
| [OpenAI docs](https://platform.openai.com/docs) and [OpenAI cookbook](https://cookbook.openai.com/) | Same topics from another provider | Reimplement one feature on a second provider to see what is portable |
| [DeepLearning.AI short courses](https://www.deeplearning.ai/short-courses/) | Short, practical courses | Pick the ones on prompt engineering and structured output |
| [Lilian Weng: Prompt Engineering](https://lilianweng.github.io/posts/2023-03-15-prompt-engineering/) | A researcher's survey of prompting methods | Read for the *why* behind the techniques |
| [Eugene Yan: Patterns for LLM systems](https://eugeneyan.com/writing/llm-patterns/) | System-level patterns | Read once now. Reread after Week 12 |
| [Instructor](https://python.useinstructor.com/) | Structured outputs with Pydantic | Try it, then also write the retry loop yourself so you understand it |
| [LiteLLM docs](https://docs.litellm.ai/) | A common interface over many providers | Read to see how provider abstraction is done. Decide whether to use it or write a thin wrapper |
| [tiktoken](https://github.com/openai/tiktoken) | Counting tokens | Count tokens in your prompts and estimate cost |
| [AI Engineering by Chip Huyen](https://www.oreilly.com/library/view/ai-engineering/9781098166298/) (book) | The best book-length view of building with foundation models | Read the chapters on prompting, evaluation, and RAG as you reach those weeks |
| [Simon Willison's blog](https://simonwillison.net/) | Practical, honest notes on LLMs | Subscribe. Read his posts on prompt injection and tool use |

**Build:** An **LLM service layer** in Python, exposed through your FastAPI app.
- A small provider interface (`complete`, `stream`, `usage`) with one real implementation and one **fake** implementation for tests
- Three endpoints: `summarize`, `extract` (return a Pydantic model), `classify` (return one of a fixed set of labels)
- Retry on validation failure, with the error message fed back to the model. Cap the number of retries
- A streaming endpoint
- Token and cost logging to Postgres per request, plus a small report ("cost per endpoint per day")
- Prompts stored as versioned files, not strings buried in code
- Tests that use the fake provider, so they run offline and deterministically
- **A golden dataset:** 20 input/expected-output pairs for the `classify` task, and a script that scores any prompt version against it. You will extend this in Week 12

**DSA this week:** 1D dynamic programming (Stage 4).

**Done when**
- [ ] You can explain tokens, context window, and temperature to a non-technical friend
- [ ] You can explain why tool calling is "the model asks, your code acts" and why that matters for security
- [ ] You can show the cost of one request and where you would cut it
- [ ] Your tests pass offline, and a prompt change is measured on the golden dataset instead of judged by feel

**Traps**
- Judging prompts by reading two outputs. Measure on a dataset
- Trusting JSON from a model without validating it
- Building on one provider's SDK everywhere in your code, so switching is a rewrite

---

### Week 10: Embeddings, search, and RAG

**Goal:** Build retrieval-augmented generation that is measurable, cites its sources, and respects access control.

**Learn**
- [ ] **Embeddings:** text → vector, what "similar" means, cosine similarity vs. dot product, choosing an embedding model, dimension and cost trade-offs
- [ ] **Why RAG:** knowledge not in the model, freshness, private data, citations. RAG vs. fine-tuning vs. long context: when each is the right choice
- [ ] **Document parsing:** PDF, HTML, DOCX, tables, scanned docs, and why parsing quality limits everything after it
- [ ] **Chunking:** fixed-size, recursive, structure-aware (headings), overlap, chunk size trade-offs, attaching metadata (source, section, page, permissions, timestamps)
- [ ] **Vector indexes:** exact vs. approximate nearest neighbor, HNSW and IVFFlat, recall vs. speed trade-offs
- [ ] **pgvector:** storing vectors in Postgres, indexes, filtering by metadata
- [ ] **Keyword search:** BM25 and Postgres full-text search
- [ ] **Hybrid search:** combine keyword and vector results, reciprocal rank fusion
- [ ] **Reranking:** cross-encoders, when the extra latency is worth it
- [ ] **Query transformation:** rewriting, multi-query, HyDE *(concept level)*
- [ ] **Contextual retrieval:** adding document-level context to each chunk before embedding
- [ ] **Generation:** grounding prompts, citations, "answer only from the context", refusing when evidence is missing
- [ ] **Ingestion pipelines:** idempotent, incremental, versioned. What to do when you change the embedding model (re-index)
- [ ] **RAG failure modes:** retrieval miss, wrong chunk size, stale documents, missing filters, answer ignoring context, "lost in the middle"
- [ ] **Evaluating RAG:** measure *retrieval* (recall@k, MRR) separately from *generation* (faithfulness, answer relevance)
- [ ] **Access control:** filter by tenant and permissions *at retrieval time*, never after the model has seen the text

**Resources**

| Resource | Use it for | How to use it |
|---|---|---|
| [pgvector](https://github.com/pgvector/pgvector) | Vector search inside Postgres | Install via Docker image, create an HNSW index, run similarity queries |
| [Sentence-Transformers docs](https://www.sbert.net/) | Open-source embedding models and cross-encoder rerankers | Embed a small corpus locally and compare to a hosted model |
| [MTEB leaderboard](https://huggingface.co/spaces/mteb/leaderboard) | Compare embedding models | Use as a starting point. Always test on *your* data |
| [Pinecone Learning Center](https://www.pinecone.io/learn/) | Vector search and RAG explainers | Read the pieces on chunking, hybrid search, and rerankers (vendor-neutral concepts) |
| [Anthropic: Contextual Retrieval](https://www.anthropic.com/news/contextual-retrieval) | A technique to improve retrieval with chunk context | Implement it on your corpus and measure the change |
| [Chroma docs](https://docs.trychroma.com/) and [Qdrant docs](https://qdrant.tech/documentation/) | Dedicated vector databases | Try one to compare against pgvector. Decide when a separate vector DB is worth it |
| [LlamaIndex docs](https://docs.llamaindex.ai/) | RAG framework and many examples | Read the concepts. Build your own pipeline first, then compare |
| [Docling](https://github.com/docling-project/docling) | Document parsing (PDF, DOCX, and more) | Parse a messy PDF and inspect the output quality |
| [RAGAS docs](https://docs.ragas.io/) | RAG evaluation metrics | Understand each metric. Don't treat the scores as truth. Calibrate them against your own judgment |
| [Eugene Yan: Patterns for LLM systems](https://eugeneyan.com/writing/llm-patterns/) | RAG and evals patterns | Reread the RAG and guardrail sections |
| [Cohere docs](https://docs.cohere.com/) | Rerank and embed APIs | Try a hosted reranker against a local cross-encoder |
| [Hamel Husain: Your AI product needs evals](https://hamel.dev/blog/posts/evals/) | Why evals decide success | Read now so that you design the eval set before the pipeline |

**Build:** A **RAG service** over a corpus you choose (the FastAPI and Pydantic docs, a set of PDFs, or your own notes).
- **Ingestion CLI:** parse → chunk → embed → store in Postgres with pgvector. Re-running it must not create duplicates. Changed documents must update only their own chunks
- **Retrieval:** vector + keyword (hybrid) with reciprocal rank fusion. Optional reranker
- **Answer endpoint:** answers with citations (source and section). Says "I don't know" when retrieval finds nothing relevant
- **Access control:** documents have an owner or group. Test that user A can never retrieve user B's chunks
- **Retrieval eval:** 30 questions, each with the chunk(s) that should be retrieved. Report recall@5 and MRR
- **Experiment table:** compare three chunk sizes, with and without hybrid search, with and without reranking. Record the numbers and write what you learned

**DSA this week:** 2D DP and greedy problems (Stage 4).

**Done when**
- [ ] You can explain why cosine similarity is used and what an embedding captures and misses
- [ ] You have a table with measured retrieval numbers for at least three configurations
- [ ] You can diagnose a bad answer as "retrieval failed" or "generation failed" by looking at the retrieved chunks
- [ ] A cross-tenant retrieval test is in your test suite and passes

**Traps**
- Tuning generation prompts when retrieval is the problem
- Skipping an eval set, then guessing which chunk size is best
- Applying access filters after retrieval instead of inside the query

---

### Week 11: Agents

**Goal:** Understand and build agentic systems: when to use them, how the loop works, how to design tools, and how to keep them under control.

**Learn**
- [ ] **Workflows vs. agents:** a workflow follows code-defined steps. An agent lets the model choose steps. Start with the simplest thing that works
- [ ] **Core workflow patterns:** prompt chaining, routing, parallelization, orchestrator-workers, evaluator-optimizer
- [ ] **The agent loop:** the model observes, decides on an action (a tool call), you run it, the result goes back, repeat until done
- [ ] **ReAct-style reasoning** and its modern equivalent: tool use with reasoning models
- [ ] **Tool design (the biggest lever):** clear names and descriptions, small focused schemas, helpful error messages, pagination and size limits, idempotency, a read-only vs. write distinction
- [ ] **Context engineering:** deciding what goes into the context each step, trimming and summarizing old steps, keeping tool results small
- [ ] **Planning:** explicit plans, to-do lists, re-planning on failure
- [ ] **Memory:** short-term (the conversation and scratchpad), long-term (a store you query), summarization and compaction
- [ ] **Control:** step limits, token and cost budgets, timeouts, loop detection, stop conditions
- [ ] **Human in the loop:** approval gates for risky actions, interrupts, resuming after approval
- [ ] **State and durability:** agents as state machines or graphs, checkpointing, resuming after a crash
- [ ] **MCP (Model Context Protocol):** clients, servers, tools, resources, prompts, transports, and why a standard protocol helps
- [ ] **Multi-agent designs:** when they help (parallel, specialized, isolated context), when they just add cost and confusion
- [ ] **Frameworks vs. from scratch:** what LangGraph, PydanticAI, OpenAI Agents SDK, and smolagents give you, and what you lose
- [ ] **Code execution and sandboxing:** why agents that run code need isolation
- [ ] **Failure handling:** retries, fallbacks, partial results, escalation to a human

**Resources**

| Resource | Use it for | How to use it |
|---|---|---|
| [Anthropic: Building effective agents](https://www.anthropic.com/engineering/building-effective-agents) | The clearest guide to workflows vs. agents and the patterns above | Read twice. Redraw each pattern as a diagram in your own notes |
| [Anthropic: Writing tools for agents](https://www.anthropic.com/engineering/writing-tools-for-agents) | Tool design for LLMs | Review your tools against it |
| [Anthropic: How we built our multi-agent research system](https://www.anthropic.com/engineering/built-multi-agent-research-system) | A real multi-agent system, with lessons learned | Read for trade-offs, costs, and evaluation advice |
| [OpenAI: A practical guide to building agents (PDF)](https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf) | A second perspective on design and guardrails | Compare its advice with Anthropic's |
| [Lilian Weng: LLM-powered autonomous agents](https://lilianweng.github.io/posts/2023-06-23-agent/) | Planning, memory, and tool use as concepts | Use as background reading |
| [Chip Huyen: Agents](https://huyenchip.com/2025/01/07/agents.html) | Overview of agent architecture and failure modes | Read for evaluation and failure modes |
| [ReAct paper](https://arxiv.org/abs/2210.03629) | The original reasoning + acting idea | Skim the abstract and the examples |
| [Model Context Protocol](https://modelcontextprotocol.io/) | MCP specification and guides | Read "Introduction" and "Build a server" |
| [MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk) and [FastMCP](https://gofastmcp.com/) | Building MCP servers in Python | Build a server that exposes two of your tools |
| [LangGraph docs](https://langchain-ai.github.io/langgraph/) | Graph-based agent orchestration, state, checkpoints, human-in-the-loop | Rebuild your scratch agent in it and compare |
| [PydanticAI](https://ai.pydantic.dev/) | A typed Python agent framework | Try as an alternative to LangGraph |
| [OpenAI Agents SDK](https://openai.github.io/openai-agents-python/) | A lightweight agent SDK | Read to see which concepts are shared across frameworks |
| [smolagents](https://huggingface.co/docs/smolagents) | A small, readable agent library | Read the source. It is short enough to understand fully |
| [Hugging Face Agents Course](https://huggingface.co/learn/agents-course) | Free structured course | Use the units on tools and agent frameworks |
| [DeepLearning.AI short courses](https://www.deeplearning.ai/short-courses/) | Agent-related short courses | Pick one on agents or tool use |
| [Temporal docs](https://docs.temporal.io/) | Durable execution for long-running workflows | Read the concepts only, to understand why agents need durability *(optional)* |

**Build:** The **same agent, twice.**

*Agent tools (for both versions):*
1. `search_docs(query)`: calls your Week 10 RAG service
2. `query_database(sql)`: read-only, allow-listed tables, row limit, statement timeout, run as a database role that has only `SELECT`
3. `create_ticket(title, body)`: a **write** action that pauses for human approval

*Version 1: from scratch.* Around 150 lines, raw tool-calling loop, no framework. The shape:

```python
# Pseudo-code that shows the shape. Adapt it to your provider's SDK.
def run_agent(task, tools, llm, max_steps=8):
    messages = [{"role": "user", "content": task}]
    for step in range(max_steps):
        reply = llm.chat(messages, tools=tools.schemas())
        messages.append(reply.as_message())
        if not reply.tool_calls:
            return reply.text                       # the model decided it is done
        for call in reply.tool_calls:
            try:
                result = tools.run(call.name, call.arguments)   # validate arguments first
            except Exception as e:
                result = f"ERROR: {e}"                          # errors are feedback to the model
            messages.append({"role": "tool", "id": call.id, "content": str(result)})
    return "Stopped: step limit reached"
```

*Version 2: with a framework* (LangGraph or PydanticAI). Add checkpointing and the human-approval interrupt.

*Also build:*
- An **MCP server** exposing `search_docs` and `query_database`. Connect to it from an MCP client (an IDE such as Kiro, or your own agent) and call the tools
- Log every step (model input summary, tool call, tool result, tokens, latency) as a trace you can read afterwards
- Write a one-page **comparison**: lines of code, debugging experience, what the framework gave you, what it hid

**DSA this week:** Mixed review. Redo 8 earlier problems you got wrong, then 4 new mediums.

**Done when**
- [ ] You can explain when a plain workflow beats an agent, with an example from your own project
- [ ] Your agent stops safely at the step limit and recovers from a failing tool
- [ ] The write action does nothing until a human approves it. There is a test that proves it
- [ ] You can explain what MCP standardizes and what it does not (it does not make a tool safe)
- [ ] You can read a trace and say *why* the agent chose each action

**Traps**
- Building a multi-agent system for a problem a single prompt could solve
- Giving the agent a tool that can do too much (for example, raw shell or unrestricted SQL)
- No step or cost limit, so one bad run burns your budget
- Vague tool descriptions. Most "model mistakes" are tool-design mistakes

---

### Week 12: Evals, safety, shipping, and job readiness

**Goal:** Prove that your system works, protect it from misuse, ship it, and prepare for interviews.

**Learn**
- [ ] **Error analysis first:** read 50 to 100 real traces and categorize the failures before you build any metric
- [ ] **Eval types:** code-based checks (exact match, regex, schema validity), LLM-as-judge, pairwise comparison, human review
- [ ] **LLM-as-judge done properly:** write a clear rubric, use binary or small-scale judgments, and calibrate against human labels before trusting it
- [ ] **Datasets:** golden sets, regression sets from real failures, adversarial sets
- [ ] **Agent evals:** judge the *outcome* and the *trajectory* (right tools, right arguments, reasonable number of steps, no forbidden actions)
- [ ] **Evals in CI:** run a fixed set on every prompt, model, or tool change. Block merges on regression
- [ ] **Tracing and monitoring:** [Langfuse](https://langfuse.com/docs) or [Arize Phoenix](https://docs.arize.com/phoenix), cost and latency dashboards, feedback collection
- [ ] **Prompt injection:** direct and indirect (instructions hidden in documents, web pages, emails, tool outputs)
- [ ] **The "lethal trifecta":** an agent with access to private data, exposure to untrusted content, and a way to communicate externally can be tricked into leaking data. Remove at least one leg
- [ ] **Defenses:** least-privilege tools, allow-lists, approval gates, output validation, sandboxing, separating trusted and untrusted content, rate and cost caps, audit logs
- [ ] **Data protection:** PII detection and redaction, retention rules, what you send to third-party providers
- [ ] **Production readiness:** timeouts, fallbacks, circuit breakers, prompt and model versioning, canary or staged rollouts, a rollback plan
- [ ] **OWASP Top 10 for LLM applications**

**Resources**

| Resource | Use it for | How to use it |
|---|---|---|
| [Hamel Husain: Your AI product needs evals](https://hamel.dev/blog/posts/evals/) | The practical approach to evals | Follow its process on your capstone |
| [Hamel Husain: A field guide to rapidly improving AI products](https://hamel.dev/blog/posts/field-guide/) | Error analysis and iteration | Use it as the checklist for your first 100 traces |
| [Eugene Yan: Product evals in three simple steps](https://eugeneyan.com/writing/product-evals/) | A simple, usable eval recipe | Implement the three steps on one task |
| [Langfuse docs](https://langfuse.com/docs) | Open-source tracing, prompts, datasets, evals | Self-host with Docker, instrument your agent |
| [Arize Phoenix docs](https://docs.arize.com/phoenix) | Open-source tracing and evals | An alternative to compare with Langfuse |
| [promptfoo docs](https://www.promptfoo.dev/docs/intro/) | Prompt tests and red teaming from the command line and CI | Add a promptfoo suite to your pipeline |
| [Inspect AI](https://inspect.aisi.org.uk/) | An evaluation framework with agent support | Read the docs to see a well-designed eval harness |
| [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/) | The standard threat list | Write one test or mitigation for each relevant risk |
| [Simon Willison: The lethal trifecta](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/) | The clearest explanation of agent data-theft risk | Apply it to your capstone and write down which leg you removed |
| [Simon Willison: Prompt injection series](https://simonwillison.net/series/prompt-injection/) | History and detail of the problem | Read to understand why there is no complete fix |
| [Microsoft Presidio](https://microsoft.github.io/presidio/) | PII detection and anonymization | Add redaction to logs and traces |
| [Guardrails AI](https://www.guardrailsai.com/docs) | Output validation and guardrails | Compare to writing your own validators |
| [Tech Interview Handbook](https://www.techinterviewhandbook.org/) | Interview preparation | Use the schedule and the behavioral section |

**Build:** **Release the capstone** (Section 11).
- **Eval suite:** at least 50 cases across the RAG answers, agent tasks, and safety. Include programmatic checks and one calibrated LLM judge. Runs in CI. Includes a "regression" folder of past failures
- **Safety tests:** at least 10 prompt-injection attempts (a poisoned document, a malicious tool result, a request to reveal the system prompt, a request to exfiltrate data). Document which ones succeed, fix them, and document what remains
- **Threat model:** a 1-page doc (assets, attackers, trust boundaries, mitigations, residual risk)
- **Tracing:** every request traceable in Langfuse or Phoenix. Cost and latency dashboard
- **Deployment:** public URL, secrets in a secret manager, budget alarm and per-user rate limits
- **Docs and demo:** README with architecture diagram, a 3-minute demo video, an eval report with numbers, and a "known limitations" section
- **Job readiness:** update the resume and LinkedIn (Section 13) and complete 3 mock interviews (one DSA, one system design, one behavioral)

**DSA this week:** Daily mock problems under real timing. No new topics.

**Done when**
- [ ] A prompt or model change cannot reach production without passing the eval suite
- [ ] You can show a prompt-injection attempt, what it did before the fix, and what it does after
- [ ] You can open a trace and explain one wrong answer end to end
- [ ] A stranger can use the live demo and read the README without help from you

**Traps**
- Using an LLM judge you never checked against human labels
- Writing evals only for the happy path
- Treating "the model refused in my test" as proof of safety
- Polishing the UI while the evals are missing

---

### Final checkpoint (end of Week 12)

Do these without AI assistance, over two sessions:

**Session 1 (3 hours)**
1. **DSA:** 2 medium problems, 40 minutes each.
2. **Python:** from a one-page spec, write a typed, tested module (about 150 lines) in 60 minutes.
3. **SQL:** 5 queries on an unfamiliar schema, including one window function.

**Session 2 (3 hours)**
1. **System design (45 min):** "Design an agentic assistant that answers questions over a company's documents and database, and can file tickets." Cover requirements, architecture, data model, evals, safety, cost, and failure modes.
2. **Capstone walkthrough (15 min):** explain your capstone to someone technical, covering architecture, one decision you would change, and one bug that taught you something.
3. **Debugging (30 min):** a broken API (a teammate seeds three bugs) which you must find and fix.
4. **Behavioral (30 min):** answer 6 STAR questions out loud (Section 14).

Score yourself honestly, write down the gaps, and use Section 18 to plan what comes next.

---

## 10. The DSA track (runs all 12 weeks)

DSA is 45 minutes a day, six days a week. The aim is **pattern recognition and clear reasoning**, not memorizing 500 solutions. About 150 well-studied problems beat 500 rushed ones.

### 10.1 How to practice (the method)

For every problem:

1. **Understand (3 to 5 min).** Restate the problem in your own words. Write down 2 or 3 examples, including an edge case (empty input, one element, duplicates, negatives).
2. **Brute force first (3 min).** State the slow solution and its complexity. This is your baseline and often your fallback in interviews.
3. **Find the pattern (10 min).** Ask: what makes the brute force slow? Which data structure or technique removes that cost? (Table in 10.3.)
4. **Code it (10 min).** Write clean code. Use meaningful names.
5. **Test it (3 min).** Walk through your examples by hand, then your edge cases.
6. **State complexity.** Time and space, and why.
7. **If stuck for 20 minutes:** read *one* hint, then try again for 10 minutes. After that, read the solution. Then **close it and code it from memory**.

**Spaced repetition:** redo every problem you needed help on after **2 days**, **1 week**, and **1 month**. Track them in the log (10.6).

**Rules**
- Write code in a plain editor or the platform editor with autocomplete off for at least half of your practice. An agent that completes the code for you trains nothing.
- Use AI only *after* you solve or give up: paste your solution and ask "what edge cases does this miss?" or "what is a different approach?".
- Say your reasoning out loud. Interviews test communication as much as correctness.

### 10.2 Study resources

| Resource | Use it for | How to use it |
|---|---|---|
| [NeetCode roadmap](https://neetcode.io/roadmap) | An ordered path by topic | Follow its order. Watch the explanation only after you try |
| [NeetCode practice list (NeetCode 150)](https://neetcode.io/practice) | A curated problem set | Your main list. Tick problems off here |
| [LeetCode](https://leetcode.com/) | The problem platform | Use the free problem set. Filter by tag |
| [Big-O Cheat Sheet](https://www.bigocheatsheet.com/) | Complexity of common operations | Print it. Memorize the main rows |
| [VisuAlgo](https://visualgo.net/) | Animations of data structures and algorithms | Watch an algorithm run on your own input before coding it |
| [Python Data Structures and Algorithms (Runestone)](https://runestone.academy/ns/books/published/pythonds3/index.html) | A free, Python-based DSA textbook | Read the sections for each stage |
| [Tech Interview Handbook: algorithms](https://www.techinterviewhandbook.org/algorithms/study-cheatsheet/) | Cheat sheets and study plans | Use the per-topic cheat sheets for revision |
| [Python `heapq`](https://docs.python.org/3/library/heapq.html), [`bisect`](https://docs.python.org/3/library/bisect.html), [`collections`](https://docs.python.org/3/library/collections.html) | Standard library tools you will use constantly | Read each page once |
| [Exercism Python track](https://exercism.org/tracks/python) | Warm-up and idiomatic Python | Use as light practice between harder problems |
| [Grokking Algorithms](https://www.manning.com/books/grokking-algorithms) (book) | A gentle first pass at algorithms | Good if recursion and graphs feel scary *(optional)* |
| [Introduction to Algorithms (CLRS)](https://mitpress.mit.edu/9780262046305/introduction-to-algorithms/) (book) | The deep reference | Use as a reference only. Don't read it cover to cover |
| [MIT 6.006 Introduction to Algorithms (OCW)](https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/) | University-level lectures | Watch the lectures for topics you want more depth on *(optional)* |

### 10.3 Pattern recognition table

| If you see… | Think… | Python tools |
|---|---|---|
| "Find a pair / count occurrences / duplicates" | Hash map or set | `dict`, `set`, `Counter`, `defaultdict` |
| Sorted array, find a value or boundary | Binary search | `bisect` |
| "Minimum X such that condition holds" (answer is a number) | Binary search on the answer | custom `while lo < hi` |
| Subarray or substring with a constraint | Sliding window | two indices, `dict` for counts |
| Pair/triplet in a sorted array, palindromes | Two pointers | indices |
| Matching brackets, "next greater element", undo | Stack / monotonic stack | `list` |
| Level-by-level, shortest path in unweighted graph | BFS | `collections.deque` |
| Explore all paths, connected components, tree problems | DFS (recursion or stack) | recursion, `set` for visited |
| "Top K", "K-th largest", merge K sorted lists, running median | Heap | `heapq` |
| Dependencies, ordering, "can finish all courses" | Topological sort | in-degree dict + `deque` |
| Overlapping ranges, meeting rooms | Sort + sweep | `sort(key=...)` |
| "All subsets / permutations / combinations / placements" | Backtracking | recursion with a `path` list |
| "Count the ways", "min/max cost", overlapping subproblems | Dynamic programming | `dict` + `lru_cache`, or a list |
| Prefix of strings, autocomplete, word search | Trie | nested `dict` |
| Linked list: cycle, middle, reverse | Fast and slow pointers, pointer reversal | node class |
| Local choice is always safe (intervals, jump game) | Greedy | sorting + a loop |
| Group items into sets, "are these connected" | Union-Find | parent list |

### 10.4 Code templates

Learn these shapes until you can write them from memory.

**Binary search**

```python
def bsearch(a, target):
    lo, hi = 0, len(a) - 1
    while lo <= hi:
        mid = (lo + hi) // 2
        if a[mid] == target:
            return mid
        if a[mid] < target:
            lo = mid + 1
        else:
            hi = mid - 1
    return -1
```

**Sliding window** (longest substring without repeating characters)

```python
def longest_unique(s: str) -> int:
    seen: dict[str, int] = {}
    left = best = 0
    for right, ch in enumerate(s):
        if ch in seen and seen[ch] >= left:
            left = seen[ch] + 1
        seen[ch] = right
        best = max(best, right - left + 1)
    return best
```

**BFS**

```python
from collections import deque

def bfs(graph: dict, start):
    seen = {start}
    q = deque([start])
    while q:
        node = q.popleft()
        for nxt in graph[node]:
            if nxt not in seen:
                seen.add(nxt)
                q.append(nxt)
    return seen
```

**DFS (recursive)**

```python
def dfs(graph: dict, node, seen: set):
    seen.add(node)
    for nxt in graph[node]:
        if nxt not in seen:
            dfs(graph, nxt, seen)
```

**Heap: K-th largest**

```python
import heapq

def kth_largest(nums: list[int], k: int) -> int:
    heap: list[int] = []            # min-heap that holds the k largest values
    for n in nums:
        heapq.heappush(heap, n)
        if len(heap) > k:
            heapq.heappop(heap)
    return heap[0]
```

**Backtracking: subsets**

```python
def subsets(nums: list[int]) -> list[list[int]]:
    res, path = [], []
    def go(i: int) -> None:
        if i == len(nums):
            res.append(path[:])
            return
        path.append(nums[i]); go(i + 1)    # choose
        path.pop();           go(i + 1)    # skip
    go(0)
    return res
```

**Dynamic programming: coin change (bottom-up)**

```python
def coin_change(coins: list[int], amount: int) -> int:
    INF = amount + 1
    dp = [0] + [INF] * amount
    for a in range(1, amount + 1):
        for c in coins:
            if c <= a:
                dp[a] = min(dp[a], dp[a - c] + 1)
    return dp[amount] if dp[amount] != INF else -1
```

**Python-specific tips**
- `list.pop(0)` is O(n). Use `deque.popleft()` for queues.
- `x in some_list` is O(n). `x in some_set` is O(1) on average.
- Strings are immutable. Building one with `+=` in a loop is O(n²) in the worst case. Collect pieces in a list and `"".join(...)`.
- Recursion depth is limited (about 1000 by default). Convert deep recursion to iteration, or raise `sys.setrecursionlimit` only when you are sure.
- Use `functools.lru_cache(None)` for quick top-down DP, and understand the bottom-up version too.
- Slicing (`a[i:j]`) copies. Pass indices instead of slices in hot loops.

### 10.5 The schedule and problem lists

Stages are bands of topics. Weeks may overlap bands. Aim for about **10 problems per week** (of which about 3 are medium by Week 4), more if you are ahead.

#### Stage 1: Big-O, arrays, hashing, two pointers, sliding window, stack (Weeks 1 to 2)

Learn first: Big-O, arrays and strings, hash maps and sets, two pointers, sliding window, stack.

| Problem | Pattern |
|---|---|
| [Contains Duplicate](https://leetcode.com/problems/contains-duplicate/) | Set |
| [Valid Anagram](https://leetcode.com/problems/valid-anagram/) | Counting |
| [Two Sum](https://leetcode.com/problems/two-sum/) | Hash map |
| [Group Anagrams](https://leetcode.com/problems/group-anagrams/) | Hash map, canonical key |
| [Top K Frequent Elements](https://leetcode.com/problems/top-k-frequent-elements/) | Counting, bucket sort or heap |
| [Product of Array Except Self](https://leetcode.com/problems/product-of-array-except-self/) | Prefix and suffix |
| [Longest Consecutive Sequence](https://leetcode.com/problems/longest-consecutive-sequence/) | Set |
| [Valid Palindrome](https://leetcode.com/problems/valid-palindrome/) | Two pointers |
| [3Sum](https://leetcode.com/problems/3sum/) | Sort and two pointers |
| [Container With Most Water](https://leetcode.com/problems/container-with-most-water/) | Two pointers |
| [Valid Parentheses](https://leetcode.com/problems/valid-parentheses/) | Stack |
| [Min Stack](https://leetcode.com/problems/min-stack/) | Stack design |
| [Daily Temperatures](https://leetcode.com/problems/daily-temperatures/) | Monotonic stack |
| [Best Time to Buy and Sell Stock](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/) | One pass |
| [Longest Substring Without Repeating Characters](https://leetcode.com/problems/longest-substring-without-repeating-characters/) | Sliding window |
| [Longest Repeating Character Replacement](https://leetcode.com/problems/longest-repeating-character-replacement/) | Sliding window |
| [Minimum Window Substring](https://leetcode.com/problems/minimum-window-substring/) (hard, stretch) | Sliding window |

#### Stage 2: Binary search, linked lists, recursion, queues (Weeks 2 to 3)

| Problem | Pattern |
|---|---|
| [Binary Search](https://leetcode.com/problems/binary-search/) | Binary search |
| [Search in Rotated Sorted Array](https://leetcode.com/problems/search-in-rotated-sorted-array/) | Binary search |
| [Find Minimum in Rotated Sorted Array](https://leetcode.com/problems/find-minimum-in-rotated-sorted-array/) | Binary search |
| [Koko Eating Bananas](https://leetcode.com/problems/koko-eating-bananas/) | Binary search on answer |
| [Reverse Linked List](https://leetcode.com/problems/reverse-linked-list/) | Pointer reversal |
| [Merge Two Sorted Lists](https://leetcode.com/problems/merge-two-sorted-lists/) | Linked list |
| [Linked List Cycle](https://leetcode.com/problems/linked-list-cycle/) | Fast and slow pointers |
| [Remove Nth Node From End of List](https://leetcode.com/problems/remove-nth-node-from-end-of-list/) | Two pointers |
| [Reorder List](https://leetcode.com/problems/reorder-list/) | Find middle, reverse, merge |
| [LRU Cache](https://leetcode.com/problems/lru-cache/) | Hash map + doubly linked list (or `OrderedDict`) |
| [Fibonacci Number](https://leetcode.com/problems/fibonacci-number/) | Recursion and memoization |
| [Pow(x, n)](https://leetcode.com/problems/powx-n/) | Recursion, divide and conquer |

#### Stage 3: Trees, heaps, graphs, intervals, backtracking (Weeks 4 to 7)

| Problem | Pattern |
|---|---|
| [Invert Binary Tree](https://leetcode.com/problems/invert-binary-tree/) | DFS |
| [Maximum Depth of Binary Tree](https://leetcode.com/problems/maximum-depth-of-binary-tree/) | DFS |
| [Same Tree](https://leetcode.com/problems/same-tree/) | DFS |
| [Subtree of Another Tree](https://leetcode.com/problems/subtree-of-another-tree/) | DFS |
| [Lowest Common Ancestor of a BST](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-search-tree/) | BST property |
| [Binary Tree Level Order Traversal](https://leetcode.com/problems/binary-tree-level-order-traversal/) | BFS |
| [Validate Binary Search Tree](https://leetcode.com/problems/validate-binary-search-tree/) | DFS with bounds |
| [Kth Smallest Element in a BST](https://leetcode.com/problems/kth-smallest-element-in-a-bst/) | Inorder traversal |
| [Kth Largest Element in an Array](https://leetcode.com/problems/kth-largest-element-in-an-array/) | Heap |
| [Last Stone Weight](https://leetcode.com/problems/last-stone-weight/) | Heap |
| [K Closest Points to Origin](https://leetcode.com/problems/k-closest-points-to-origin/) | Heap |
| [Find Median from Data Stream](https://leetcode.com/problems/find-median-from-data-stream/) (hard, stretch) | Two heaps |
| [Number of Islands](https://leetcode.com/problems/number-of-islands/) | Grid DFS/BFS |
| [Max Area of Island](https://leetcode.com/problems/max-area-of-island/) | Grid DFS |
| [Clone Graph](https://leetcode.com/problems/clone-graph/) | Graph DFS with map |
| [Rotting Oranges](https://leetcode.com/problems/rotting-oranges/) | Multi-source BFS |
| [Pacific Atlantic Water Flow](https://leetcode.com/problems/pacific-atlantic-water-flow/) | Reverse DFS |
| [Course Schedule](https://leetcode.com/problems/course-schedule/) | Cycle detection, topological sort |
| [Course Schedule II](https://leetcode.com/problems/course-schedule-ii/) | Topological sort |
| [Word Ladder](https://leetcode.com/problems/word-ladder/) | BFS |
| [Merge Intervals](https://leetcode.com/problems/merge-intervals/) | Sort and merge |
| [Insert Interval](https://leetcode.com/problems/insert-interval/) | Intervals |
| [Non-overlapping Intervals](https://leetcode.com/problems/non-overlapping-intervals/) | Greedy |
| [Subsets](https://leetcode.com/problems/subsets/) | Backtracking |
| [Combination Sum](https://leetcode.com/problems/combination-sum/) | Backtracking |
| [Permutations](https://leetcode.com/problems/permutations/) | Backtracking |
| [Word Search](https://leetcode.com/problems/word-search/) | Backtracking on a grid |

#### Stage 4: Dynamic programming, tries, greedy, advanced (Weeks 8 to 12)

| Problem | Pattern |
|---|---|
| [Climbing Stairs](https://leetcode.com/problems/climbing-stairs/) | 1D DP |
| [House Robber](https://leetcode.com/problems/house-robber/) | 1D DP |
| [Coin Change](https://leetcode.com/problems/coin-change/) | 1D DP, unbounded knapsack |
| [Longest Increasing Subsequence](https://leetcode.com/problems/longest-increasing-subsequence/) | 1D DP |
| [Word Break](https://leetcode.com/problems/word-break/) | 1D DP |
| [Partition Equal Subset Sum](https://leetcode.com/problems/partition-equal-subset-sum/) | 0/1 knapsack |
| [Unique Paths](https://leetcode.com/problems/unique-paths/) | 2D DP |
| [Longest Common Subsequence](https://leetcode.com/problems/longest-common-subsequence/) | 2D DP |
| [Edit Distance](https://leetcode.com/problems/edit-distance/) | 2D DP |
| [Jump Game](https://leetcode.com/problems/jump-game/) | Greedy |
| [Gas Station](https://leetcode.com/problems/gas-station/) | Greedy |
| [Task Scheduler](https://leetcode.com/problems/task-scheduler/) | Greedy and heap |
| [Implement Trie (Prefix Tree)](https://leetcode.com/problems/implement-trie-prefix-tree/) | Trie |
| [Design Add and Search Words](https://leetcode.com/problems/design-add-and-search-words-data-structure/) | Trie and DFS |
| [Number of Connected Components in an Undirected Graph](https://leetcode.com/problems/number-of-connected-components-in-an-undirected-graph/) | Union-Find |
| [Design Twitter](https://leetcode.com/problems/design-twitter/) | Heap and design |

#### Weekly plan

| Week | Focus | Target |
|---|---|---|
| 1 | Big-O, arrays, hash maps | 8 easy |
| 2 | Two pointers, sliding window, stack | 10 (2 medium) |
| 3 | Binary search, linked lists, recursion | 10 |
| 4 | Trees, BFS/DFS, heaps | 10 |
| 5 | Graphs | 10 |
| 6 | Heaps, intervals, backtracking | 10 |
| 7 | Review: redo wrong problems, then new mediums | 6 redo + 4 new |
| 8 | DP intro, tries | 10 |
| 9 | 1D DP | 10 |
| 10 | 2D DP, greedy | 10 |
| 11 | Mixed review | 8 redo + 4 new |
| 12 | Timed mocks | 1 or 2 per day, 40 minutes each |

### 10.6 Practice log

Keep this in a spreadsheet or a Markdown table.

| Date | Problem | Pattern | Solved alone? (Y/N) | Time | Mistake / lesson | Redo on |
|---|---|---|---|---|---|---|
| 2026-12-01 | Two Sum | Hash map | Y | 12 min | Forgot duplicate case | 12-03 |

### 10.7 What interviewers look at

- Do you clarify the problem before coding?
- Do you start with a correct approach, then optimize?
- Can you state time and space complexity and justify them?
- Is your code readable, with good names and no copy-pasted blocks?
- Do you test your own code and find your own bugs?
- When you are stuck, do you reason out loud and use hints well?

---

## 11. Capstone project

### 11.1 The project: an agentic assistant for documents and data

**One-sentence pitch:** A multi-user web service where people ask questions in natural language and an agent answers from uploaded documents (RAG with citations) and from a Postgres dataset (safe, read-only SQL), and can file tickets only after a human approves.

It exercises every layer of the roadmap, so each part is a talking point in interviews.

### 11.2 Idea: build on your existing project

Your workspace has `InvestIQ`, which has modules for natural-language querying and LLM resolution (for example `nl_query_routes.py` and `llm_resolver.py`), and `iq-studio`. I have not read their code. If they fit, **harden one of them as your capstone** instead of starting from nothing: add evals, safety tests, a threat model, and tracing. A real project with real history is a stronger portfolio piece than a toy, as long as you can explain every part. Check whether the code is yours to publish, and strip any secrets or private data before making a repo public.

### 11.3 Requirements

**Functional**
- Register, log in, and manage sessions
- Upload documents (PDF, DOCX, Markdown). They are parsed, chunked, embedded, and stored per user or per group
- Ask questions in a chat endpoint with streaming responses
- The agent chooses among tools: `search_docs`, `query_database`, `create_ticket`
- Answers include citations (document and section) and show which tools were used
- `create_ticket` pauses and requires approval through an API call or UI button
- An admin view shows traces, costs, and failed runs

**Non-functional**
- Per-user data isolation, tested
- Read-only SQL with an allow-list, row limits, and statement timeout
- Step, token, and cost limits per request and per user per day
- p95 latency target for a simple question (for example, under 8 seconds). Measure it
- All secrets in environment variables or a secret manager
- Reproducible with `docker compose up`

### 11.4 Architecture

```text
                +-----------------------+
 Browser/CLI -> |   FastAPI (API layer) | -- auth, rate limits, request IDs
                +----------+------------+
                           |
                +----------v------------+
                |   Agent runtime       | -- step/cost limits, approval gate
                |  (loop or LangGraph)  |
                +--+-------+--------+---+
                   |       |        |
          search_docs  query_database  create_ticket (needs approval)
                   |       |        |
          +--------v--+ +--v-----+ +v-----------+
          | RAG layer | | SQL    | | Ticket     |
          | pgvector  | | guard  | | adapter    |
          +-----+-----+ +---+----+ +------------+
                |           |
           +----v-----------v----+
           |     PostgreSQL      |   (app data, vectors, read-only role for SQL tool)
           +---------------------+
   Side channels: Redis (cache, queue) | Worker (ingestion) | Langfuse/Phoenix (traces)
   Optional: MCP server exposing search_docs and query_database
```

### 11.5 Milestones

| Week | Milestone | Acceptance test |
|---|---|---|
| 9 | Repo, auth, LLM service layer, golden set for one task | Tests pass offline with the fake provider |
| 10 | Ingestion and RAG with citations, retrieval eval | Recall@5 reported. Cross-tenant test passes |
| 11 | Agent with three tools, approval gate, MCP server | Step limit and approval tests pass |
| 12 | Eval suite in CI, safety tests, threat model, tracing, deployment, demo | All checks green. Public URL works |

### 11.6 Grading rubric (score yourself, 0 to 3 each)

| Area | 0 | 3 |
|---|---|---|
| Correctness and tests | Few tests | Unit, integration, and eval tests in CI |
| Architecture | One large file | Clear layers, documented decisions |
| Data and SQL | Unindexed, unsafe SQL | Indexed, parameterized, read-only role, tested |
| RAG quality | No measurements | Measured recall, compared configurations |
| Agent design | Unbounded loop, vague tools | Limits, approvals, good tool descriptions |
| Safety | None | Threat model, injection tests, least privilege |
| Observability | `print` | Traces, cost dashboard, structured logs |
| Operations | Runs on your laptop | Containerized, deployed, secrets managed, alarms |
| Documentation | Missing | README, diagram, limitations, demo video |

A total of 21 or more (out of 27) is a strong portfolio piece.

### 11.7 Stretch goals

- Add a reranker and report the change in quality
- Add a nightly eval run and a dashboard of scores over time
- Support a second LLM provider and an automatic fallback
- Add a small web UI (even a minimal one)
- Run a red-team session with a friend and record the findings
- Publish the MCP server as a separate package

### 11.8 Alternative capstone ideas

If you prefer a different domain, keep the same architecture:
- **Code review assistant** over a Git repo, with tools to read files and run linters
- **Personal finance analyst**: statements in, categorized insights out, with SQL and charts
- **Support triage agent**: classify tickets, search a knowledge base, draft replies for approval
- **Research assistant**: search the web (mind prompt injection), summarize, and produce cited reports
- **Data quality agent**: inspect tables, propose checks, and open pull requests with fixes

---

## 12. How to use AI tools while learning

Coding agents can double your speed or silently stop you from learning. The difference is how you use them. This section is the policy. Book 2 (*Working With AI Coding Agents*) will cover it in depth.

### 12.1 The core principle

> **You may delegate typing. You may not delegate understanding.**

If you cannot explain a piece of code line by line, it does not belong in your project yet.

### 12.2 The three modes

| Mode | When | Rules |
|---|---|---|
| **No AI** | DSA practice, the first attempt at every new concept, weekly "no-assist" blocks, the final checkpoints | Close the agent. Struggle first. This is where skill forms |
| **AI as tutor** | You are stuck, or a concept is unclear | Ask for hints, explanations, analogies, and questions to test yourself. Do not ask for the full solution first |
| **AI as pair programmer** | Building the weekly deliverable | You write the spec and design. The agent drafts. You review every line, run tests, and own the result |

**Weekly no-assist block:** every weekend, spend one 90-minute block with all AI tools off, building or debugging something from the week's topic.

### 12.3 What to delegate and what to keep

| Delegate (after you understand it) | Keep for yourself |
|---|---|
| Boilerplate, scaffolding, config files | The design and the data model |
| Repetitive tests once you wrote the first ones | Deciding *what* to test, especially edge cases |
| Refactoring with a clear instruction | Security-sensitive code (auth, permissions, input handling), at least a full line-by-line review |
| Explaining unfamiliar code or errors | Reading the traceback first and forming your own guess |
| First drafts of documentation | The final README and the explanations in your own words |
| Generating test data | The correctness criteria and the expected outputs |

### 12.4 A good agent workflow

1. **Write the spec first.** A short paragraph: the goal, inputs and outputs, constraints, and what "done" means. In Kiro you can capture this in a spec or steering file so it persists.
2. **Give context.** Point the agent at the relevant files and conventions instead of describing them from memory.
3. **Ask for a plan before code** on anything bigger than a function. Read the plan. Correct it.
4. **Work in small steps.** One change, one commit.
5. **Review the diff like a teammate's pull request.** Look for: wrong assumptions, missing edge cases, unnecessary changes, invented APIs, security holes, deleted tests.
6. **Run it.** Tests, linters, type checker. If there is no test, write one that would have caught a mistake.
7. **Ask it to explain** anything you don't understand, then explain it back in your own words.
8. **Commit with a message that you wrote.**

### 12.5 Review checklist for AI-generated code

- [ ] Does it do what the spec says, and *only* that?
- [ ] Do the imported libraries and functions really exist (check the docs)?
- [ ] Are error cases and empty/None inputs handled?
- [ ] Any hard-coded secrets, URLs, or paths?
- [ ] SQL parameterized? User input validated? Authorization checked?
- [ ] Is it consistent with the rest of the codebase (naming, structure, style)?
- [ ] Any silent exception swallowing (`except: pass`)?
- [ ] Are the tests meaningful, or do they just assert what the code does?
- [ ] Is the complexity reasonable (time, memory, number of API calls)?
- [ ] Could I maintain this in six months?

### 12.6 Safety when using agents

- **Never paste secrets or private data** into a prompt. Use dummy data.
- Treat content an agent reads (web pages, issues, documents, tool output) as **untrusted**. It can contain instructions aimed at the agent. This is the same prompt-injection risk you study in Week 12.
- Give agents **least privilege**. Review commands before approving anything destructive (deletes, force-pushes, database changes, deployments).
- Work in a Git branch so you can always revert.
- Check what leaves your machine, such as the code and files an agent tool uploads, and follow your employer's policy if you use these tools at work.

### 12.7 Agentic exercise for each week

Each week, pair the topic with one deliberate exercise that uses an agent *and* tests your own understanding.

| Week | Exercise |
|---|---|
| 1 | Write your CLI by hand. Then ask an agent to review it and list five weaknesses. Fix the ones you agree with and write why you rejected the others |
| 2 | Ask an agent to generate a decorator-based timing utility. Find at least one bug or missing edge case by writing tests first |
| 3 | Ask an agent to "make this faster". Measure before and after with a profiler. Keep only the changes that show a real gain |
| 4 | Give an agent a failing shell script and ask it to explain the failure. Compare with your own debugging notes |
| 5 | Ask an agent to design a schema from a paragraph. Critique it for normalization and missing constraints, then write the migration yourself |
| 6 | Ask an agent to implement an endpoint. Review it with the OWASP API checklist and write an authorization test that tries to break it |
| 7 | Ask an agent to write tests for a function. Mutate the function (change a `<` to `<=`) and see whether the tests catch it |
| 8 | Ask an agent to draft a design doc. Rewrite the trade-offs and failure-modes sections yourself, since this is where it is usually weakest |
| 9 | Use an agent to propose five prompt variants. Score them on your golden dataset. Keep the winner based on numbers |
| 10 | Ask an agent to explain why a RAG answer was wrong from the retrieved chunks. Check whether its diagnosis matches yours |
| 11 | Use a coding agent with an MCP server you built, and watch its tool calls. Improve your tool descriptions based on what it got wrong |
| 12 | Ask an agent to red-team your capstone with ten prompt-injection attempts. Add the successful ones to your regression set |

### 12.8 Signals that you are over-relying on AI

- You cannot reproduce last week's code without the agent
- You accept diffs without reading them
- You get stuck on a problem for under a minute before asking
- Your tests all pass but you cannot say what they protect
- Your interviews go well on explanations but fall apart on live coding

If two or more apply, reduce AI use for a week and increase the no-assist blocks.

---

## 13. Portfolio, resume, and job search

Work on these in parallel with the weeks, not only in Week 12.

### 13.1 GitHub profile and repositories

- Pin 4 repositories: the **capstone**, the **deployed API (Week 8)**, the **RAG service (Week 10)**, and the **agent comparison (Week 11)**
- Each repo needs: a one-paragraph summary, a screenshot or diagram, "how to run" in under 5 commands, tests, CI status badge, and a "limitations" section
- Commit history should look like real work: small commits, meaningful messages, and pull requests
- Add a profile `README` that states what you build and links to your best work

### 13.2 README template for a project

```markdown
# Project name
One sentence: what it does and for whom.

## Demo
Link or GIF. Screenshot of the key screen.

## Architecture
Diagram + 5 lines on the main decisions and why.

## Quick start
(docker compose up, environment variables, how to run tests)

## Features
Short list.

## Evaluation and results
Numbers: retrieval recall, eval pass rate, latency, cost per request.

## Security
Threat model summary, what you protect against, what remains.

## Limitations and next steps
Honest list.
```

### 13.3 Blog posts and write-ups (publish 6 to 10)

Writing forces understanding, and it is visible proof. Ideas:

1. What happens when I type a URL and press Enter (Week 4)
2. How I made a slow SQL query 100x faster (Week 5)
3. Authorization bugs I tried to introduce in my own API (Week 6)
4. Choosing chunk sizes with measurements (Week 10)
5. Building the same agent twice: scratch vs. framework (Week 11)
6. Prompt-injection attempts against my agent, and what worked (Week 12)
7. What I learned about evals by reading 100 traces (Week 12)
8. Cost per request: where my LLM bill actually went (Week 9)

Post them on your own site, [dev.to](https://dev.to/), or [Hashnode](https://hashnode.com/), and link them from your README and LinkedIn.

### 13.4 Resume

- One page, simple format, no photos, no skill bars
- **Formula for bullets:** *Action verb + what you built + how + measurable result*
  - Weak: "Worked on a RAG chatbot."
  - Strong: "Built a RAG service over 2,000 documents (FastAPI, Postgres/pgvector) with hybrid search, raising recall@5 from 0.62 to 0.81 on a 30-question eval set."
  - Strong: "Added step, cost, and approval limits to an LLM agent and a 50-case eval suite in CI, which caught 3 regressions before release."
- Put **projects above** education if you have limited experience
- Keywords that match the job posting, truthfully: Python, FastAPI, PostgreSQL, Docker, CI/CD, AWS/Azure/GCP, REST, RAG, LLM, agents, evals
- Guides: [Tech Interview Handbook: resume](https://www.techinterviewhandbook.org/resume/)

### 13.5 LinkedIn

- Headline: what you do, not "aspiring". Example: "Python backend and AI engineer | FastAPI, RAG, agents"
- Featured section: capstone repo and your best blog post
- Post a short update every week while you build, covering one thing you learned and one number you measured

### 13.6 Job search plan (start in Week 9)

| Activity | Target per week |
|---|---|
| Tailored applications | 10 to 15 |
| Direct messages to engineers or recruiters | 10 |
| Referral requests (from people you have talked to) | 2 to 3 |
| Mock interviews | 1 to 2 (start in Week 10) |
| Open-source or community contribution | 1 small PR or useful comment |

**Where to look:** company career pages, [LinkedIn Jobs](https://www.linkedin.com/jobs/), [Wellfound](https://wellfound.com/jobs) for startups, local job boards, and your network. Search for titles such as: Python Developer, Backend Engineer, Software Engineer, AI Engineer, LLM Engineer, Applied AI Engineer, Data Engineer, Platform Engineer.

**Open-source:** start with documentation fixes and small bugs. See [First Contributions](https://github.com/firstcontributions/first-contributions) and [Good First Issue](https://goodfirstissue.dev/). Contributions to libraries you use (FastAPI, Pydantic, LangGraph, MCP SDKs, and so on) show that you can read other people's code.

### 13.7 Interview preparation schedule (Weeks 10 to 12 and after)

| Type | Weekly practice |
|---|---|
| DSA | 5 timed problems, spoken aloud |
| Python | Review Section 14 question lists, answering aloud |
| SQL | 10 problems |
| System design | 1 full design (45 min), written up |
| LLM and agents | 3 design questions answered aloud, using your capstone as evidence |
| Behavioral | 2 stories rehearsed, then recorded |

Mock interviews: [Pramp](https://www.pramp.com/), [interviewing.io](https://interviewing.io/), or a friend. Record yourself once and watch it, which is uncomfortable and very effective.

### 13.8 Offers and negotiation (briefly)

- Research ranges for your role and region with [Levels.fyi](https://www.levels.fyi/) and similar sources
- Ask for the full compensation breakdown (base, bonus, equity, benefits, notice period)
- You can politely ask for time to consider and for a better offer. Do it in writing, with a calm tone and a reason
- Choose the first job for learning and mentorship, as well as pay. A good team teaches you more than a slightly higher salary

---

## 14. Interview question bank

For every question, **answer aloud first**, then read the hint. The hints are short reminders, not model answers. Book 20 (*Interviews and Career*) will expand each into a full answer with follow-ups.

### 14.1 Python

1. **Why is `def f(x=[])` a bug?** Default values are evaluated once, when the function is defined, so every call shares one list. Use `None` as a sentinel and create the list inside.
2. **`is` vs. `==`?** `==` compares values. `is` compares identity (the same object). Use `is` for `None`.
3. **Which types are hashable, and why does it matter?** Hashable objects have a stable hash and equality. Immutable built-ins (int, str, tuple of hashables) qualify. Dict keys and set members must be hashable.
4. **How does a dict work?** A hash table. Average O(1) lookup and insert. Preserves insertion order in modern Python. Worst case degrades with collisions.
5. **Shallow vs. deep copy?** A shallow copy duplicates the outer container but shares inner objects. A deep copy recursively duplicates them.
6. **What is a generator, and why use one?** A function with `yield` that produces values lazily, keeping state between calls. Saves memory on large or infinite sequences.
7. **Iterable vs. iterator?** An iterable can produce an iterator (`__iter__`). An iterator has `__next__` and is consumed as you go.
8. **What is a decorator, and why `functools.wraps`?** A callable that takes a function and returns a replacement. `wraps` copies the name, docstring, and metadata of the original.
9. **What is the GIL?** A lock in CPython so that one thread executes Python bytecode at a time. Threads still help I/O-bound work. For CPU-bound work, use multiprocessing or native extensions. Optional free-threaded builds exist in recent versions, so check the current status.
10. **Threads vs. processes vs. asyncio?** Threads: shared memory, good for blocking I/O. Processes: separate memory, true parallelism for CPU work. asyncio: single-threaded cooperative concurrency for many I/O tasks.
11. **What happens if you call a blocking function inside `async def`?** It blocks the whole event loop. Use an async library or run it in an executor (`asyncio.to_thread`).
12. **What are `*args` and `**kwargs`?** Variable positional and keyword arguments, collected as a tuple and a dict.
13. **Explain LEGB and the late-binding closure gotcha.** Name lookup: Local, Enclosing, Global, Built-in. Closures capture variables, not values, so lambdas created in a loop all see the final value unless you bind a default argument.
14. **How does Python manage memory?** Reference counting, plus a cyclic garbage collector for reference cycles.
15. **`@staticmethod` vs. `@classmethod` vs. instance method?** Static: no implicit first argument. Class method: receives the class. Instance method: receives the instance.
16. **What is the MRO, and what does `super()` do?** The method resolution order (C3 linearization) defines lookup in multiple inheritance. `super()` follows the MRO, not just the parent.
17. **Dataclass vs. Pydantic model vs. TypedDict?** Dataclass: lightweight structure, no runtime validation. Pydantic: validation and parsing at runtime. TypedDict: type hints for dict shapes only, no runtime check.
18. **Are type hints enforced?** Not at runtime by default. Tools such as mypy and pyright check them statically. Pydantic enforces them for models.
19. **What is a context manager?** An object with `__enter__` and `__exit__` (or a `@contextmanager` generator) that guarantees setup and cleanup, even on exceptions.
20. **What is `__slots__`?** It replaces the per-instance `__dict__` with fixed slots, saving memory and blocking arbitrary attributes.
21. **`__new__` vs. `__init__`?** `__new__` creates the instance. `__init__` initializes it.
22. **How do you profile slow Python code?** Measure first with `cProfile` or `py-spy`, find the hot spot, then fix the algorithm or data structure before micro-optimizing.
23. **How do exceptions chain?** `raise NewError(...) from err` keeps the cause. Avoid bare `except:` and avoid swallowing exceptions.
24. **Why use virtual environments?** To isolate per-project dependencies and versions, with a lock file for reproducibility.
25. **How would you make a class hashable and comparable?** Define `__eq__` and `__hash__` consistently (equal objects must have equal hashes), or use `@dataclass(frozen=True)`.

### 14.2 SQL and databases

1. **Inner vs. left join?** Inner: only matching rows. Left: all rows from the left table, with NULLs where there is no match.
2. **`WHERE` vs. `HAVING`?** `WHERE` filters rows before grouping. `HAVING` filters groups after aggregation.
3. **What is an index, and when does it hurt?** A sorted structure (usually a B-tree) that speeds up lookups. It slows writes, costs space, and may not be used for low-selectivity columns or when the query wraps the column in a function.
4. **How do you read a query plan?** `EXPLAIN ANALYZE`: look for sequential scans on big tables, row-count estimate vs. actual, join type, sort spills, and time per node.
5. **Window function vs. `GROUP BY`?** `GROUP BY` collapses rows. A window function computes over related rows while keeping every row.
6. **What is the N+1 query problem?** One query for a list, then one more per item. Fix with a join, eager loading, or batching.
7. **ACID?** Atomicity, Consistency, Isolation, Durability.
8. **Isolation levels and anomalies?** Read committed, repeatable read, serializable. Anomalies: dirty read, non-repeatable read, phantom read. Know the default for Postgres (read committed).
9. **What is a deadlock?** Two transactions each wait for a lock the other holds. The database aborts one. Reduce it by consistent lock ordering and short transactions.
10. **Normalization?** Remove redundancy so each fact is stored once (1NF to 3NF). Denormalize deliberately for read performance.
11. **`UNION` vs. `UNION ALL`?** `UNION` removes duplicates (extra cost). `UNION ALL` keeps them.
12. **Offset vs. keyset pagination?** Offset gets slower with depth and can skip or duplicate rows when data changes. Keyset uses the last seen key and stays fast and stable.
13. **How does `NULL` behave?** `NULL = NULL` is not true. Use `IS NULL`. Aggregates ignore NULLs (except `COUNT(*)`).
14. **Find the second-highest salary.** Use `DENSE_RANK() OVER (ORDER BY salary DESC)` and filter rank 2, or a subquery with `MAX` below the max. Mention ties and the no-result case.
15. **When would you choose a NoSQL database?** For specific access patterns or scale needs (key-value, documents, wide-column), with a clear reason. Relational is the sensible default.

### 14.3 Backend and APIs

1. **What makes an HTTP method idempotent?** Repeating it has the same effect as doing it once. GET, PUT, DELETE are idempotent. POST usually is not, so use idempotency keys for payments or orders.
2. **PUT vs. PATCH?** PUT replaces the full resource. PATCH changes part of it.
3. **401 vs. 403?** 401: not authenticated. 403: authenticated but not allowed.
4. **Session cookies vs. JWT?** Sessions: server-side state, easy to revoke. JWT: stateless and self-contained, but hard to revoke, and risky if stored carelessly. Neither is automatically better.
5. **How do you store passwords?** Never in plain text. Use a slow, salted hash designed for passwords (argon2, bcrypt, scrypt).
6. **What is CORS, and what is it not?** A browser policy that controls which origins may read responses from your API. It is not an authentication mechanism and does not stop non-browser clients.
7. **What is CSRF, and how do you prevent it?** A forged request that rides on the user's cookies. Use SameSite cookies, CSRF tokens, and no state changes on GET.
8. **How do you prevent SQL injection?** Parameterized queries or an ORM, never string-concatenated SQL. Least-privilege database roles.
9. **What is broken access control (BOLA/IDOR)?** Accessing another user's object by changing an ID. Check ownership on *every* object access, not only at login.
10. **How does a token bucket rate limiter work?** A bucket refills at a steady rate. Each request spends a token. When it is empty, requests are rejected or delayed. It allows bursts.
11. **What does a good error response look like?** Consistent shape, correct status code, a machine-readable code, a human-readable message, a request ID, and no internal details.
12. **How do you version an API?** In the URL (`/v1/`) or a header. Prefer additive, backward-compatible changes and a deprecation policy.
13. **Sync vs. async endpoints in FastAPI?** `async def` runs on the event loop and must not block. Plain `def` runs in a thread pool. Choose based on the libraries you call.
14. **What are connection pools for?** Opening connections is expensive. A pool reuses them and caps concurrency against the database.
15. **Blue/green vs. rolling vs. canary deployments?** Blue/green: swap between two full environments. Rolling: replace instances gradually. Canary: send a small share of traffic to the new version first.
16. **What goes in a health check?** Liveness (the process is up) and readiness (dependencies are reachable). Keep it cheap.

### 14.4 System design prompts

Practice each in 35 to 45 minutes: requirements, estimates, API, data model, architecture, deep dive, trade-offs, failure modes.

| Prompt | Must cover |
|---|---|
| URL shortener | ID generation, collisions, read-heavy caching, analytics, expiration |
| Rate limiter | Algorithms (token bucket, sliding window), where it runs, distributed counters in Redis |
| Notification service | Queues, fan-out, retries, deduplication, user preferences, provider failure |
| Chat application | WebSockets, message ordering, delivery guarantees, presence, storage |
| File upload and processing | Pre-signed URLs, async processing, virus scan, status polling |
| News feed | Fan-out on write vs. read, ranking, caching, hot users |
| Search autocomplete | Trie or prefix index, ranking, caching, update frequency |
| Job scheduler | Persistence, exactly-once vs. at-least-once, retries, leader election |
| **RAG support bot** | Ingestion, chunking, hybrid retrieval, access control, evals, cost, freshness |
| **Agent platform with tool execution** | Tool registry, sandboxing, approvals, limits, tracing, multi-tenant isolation, evals |

### 14.5 DSA interview habits

Memorize the pattern table in Section 10.3. In the interview:
1. Ask clarifying questions. 2. Give a brute force. 3. Improve it. 4. Code cleanly. 5. Test with examples. 6. State complexity.

### 14.6 LLMs and RAG

1. **What is a token?** A piece of text (word or sub-word) that the model reads and writes. Costs, limits, and latency are measured in tokens.
2. **What does temperature do?** It scales how random token sampling is. Lower is more deterministic, but not guaranteed identical.
3. **What is the context window, and what are its limits?** The maximum tokens the model can consider. Quality can drop with very long contexts, and cost grows with length. Information in the middle is often used less reliably.
4. **Why do LLMs hallucinate, and how do you reduce it?** They generate plausible text, not verified facts. Ground answers in retrieved sources, require citations, validate outputs, allow "I don't know", and evaluate.
5. **RAG vs. fine-tuning vs. long context?** RAG: fresh or private knowledge with citations. Fine-tuning: style, format, or task behavior (not a reliable way to add facts). Long context: small, static corpora, at higher cost per call.
6. **How do you choose a chunk size?** Balance specificity and context. Use structure-aware chunking, test several sizes on a retrieval eval set, and add metadata.
7. **What are embeddings, and why cosine similarity?** Vectors that place similar meanings near each other. Cosine similarity compares direction and ignores magnitude.
8. **Why hybrid search?** Vectors capture meaning but miss exact terms (IDs, names). Keyword search catches those. Combining them, for example with reciprocal rank fusion, improves recall.
9. **What does a reranker do?** A cross-encoder scores each (query, chunk) pair jointly, giving better ordering than vector similarity at higher latency. Use it on the top candidates.
10. **How do you evaluate a RAG system?** Evaluate retrieval (recall@k, MRR) and generation (faithfulness, relevance) separately, on a golden set, and track both over time.
11. **Your RAG gives a wrong answer. How do you debug it?** Look at the retrieved chunks. If the answer is not there, it is a retrieval problem (chunking, embedding, filters, query). If it is there, it is a generation or prompt problem.
12. **How do you make RAG multi-tenant and safe?** Store permissions as metadata and filter inside the retrieval query. Test cross-tenant leakage. Log access.
13. **What happens if you change the embedding model?** Old and new vectors are not comparable. You must re-embed and re-index everything.
14. **How do you get reliable structured output?** Use schema-constrained output where available, validate with Pydantic, feed validation errors back for a limited number of retries, and have a fallback.
15. **How do you reduce LLM cost and latency?** Prompt caching, smaller models for easy steps, shorter prompts, caching results, batching, streaming for perceived latency, and limits on output length.
16. **How do you handle rate limits and outages?** Retry with exponential backoff and jitter, respect `Retry-After`, add timeouts, queue work, and fall back to another model or provider.

### 14.7 Agents

1. **Workflow vs. agent?** A workflow follows steps defined in code. An agent lets the model decide the steps. Prefer the simplest design that meets the need.
2. **When should you not build an agent?** When the steps are known and fixed, when errors are costly and irreversible, or when latency and cost budgets are tight.
3. **Describe the agent loop.** Send the task and tool definitions to the model. If it requests a tool call, validate and run it, append the result, and repeat until it answers or a limit is reached.
4. **What makes a good tool?** A clear name and description, a small and strict schema, safe defaults, bounded output size, helpful error messages, idempotency, and least privilege.
5. **How do you stop runaway agents?** Maximum steps, token and cost budgets, timeouts, repeated-action detection, and a safe fallback response.
6. **How do you handle tool failures?** Return a clear error to the model so it can adjust, retry transient errors with backoff, and escalate to a human when needed.
7. **What types of memory do agents use?** Short-term (the context and scratchpad), long-term (a searchable store), and summaries or compaction to stay within the context window.
8. **What is context engineering?** Deciding what goes into the model's context at each step: relevant instructions, trimmed history, compact tool results, and retrieved facts.
9. **What is MCP, and what problem does it solve?** An open protocol that lets AI applications connect to tools and data sources through a standard interface, so a tool is written once and used by many clients. It does not by itself make a tool safe.
10. **When do multi-agent systems help?** Parallel exploration, specialized roles with separate contexts, and isolating large contexts. They add cost, latency, and debugging difficulty, so justify them.
11. **Where do humans belong in the loop?** At irreversible or high-impact actions: payments, deletions, external messages, and permission changes. Make approval a hard gate in code.
12. **What is indirect prompt injection?** Malicious instructions hidden in content the agent reads (a web page, email, document, tool output). The model may treat them as commands.
13. **What is the "lethal trifecta"?** An agent that has private data, reads untrusted content, and can communicate externally can be manipulated into leaking data. Remove at least one of the three.
14. **How do you evaluate an agent?** Outcome (did it complete the task correctly?) and trajectory (right tools, right arguments, sensible number of steps, no forbidden actions), across a dataset that includes adversarial cases.
15. **Framework or from scratch?** Start from scratch to learn the loop. Use a framework when you need checkpoints, human-in-the-loop, and graphs, and keep its abstractions from hiding what is sent to the model.
16. **How do you make agents observable?** Trace every step: input, tool calls, tool outputs, tokens, latency, cost, and the final answer. Make traces searchable and tie them to eval cases.
17. **How do you make side effects safe?** Idempotency keys, dry-run modes, approvals, narrow permissions, and audit logs.

### 14.8 Behavioral (use STAR: Situation, Task, Action, Result)

Prepare 6 stories from your projects. Each should fit several questions:

1. A project you are proud of, and your specific role
2. A time you were stuck and how you got unstuck
3. A bug that took long to find, and what you changed afterward
4. A disagreement or feedback you received, and what you did
5. A time you learned something fast under pressure
6. A decision where you chose between two designs, and why
7. A mistake you made and what you learned
8. Why this company and this role?

Rules: speak in "I" (what you did), include a number or concrete result, and keep each story under 2 minutes.

---

## 15. Python mastery checklist

Tick an item only if you can **do it from memory and explain it**.

### Language basics
- [ ] Explain mutable vs. immutable with three examples
- [ ] Slice lists and strings (including negative indices and steps)
- [ ] Use f-strings with format specs
- [ ] Unpack sequences, use `*` unpacking and the walrus operator
- [ ] Write comprehensions and know when a loop is clearer
- [ ] Use `enumerate`, `zip`, `sorted(key=...)`, `any`/`all`
- [ ] Use `match` for structural pattern matching

### Functions and scope
- [ ] Explain LEGB, `global`, and `nonlocal`
- [ ] Write closures and explain the late-binding gotcha
- [ ] Use keyword-only and positional-only parameters
- [ ] Write a decorator with and without arguments
- [ ] Use `functools.lru_cache`, `partial`, `reduce`

### Data model and OOP
- [ ] Implement `__repr__`, `__eq__`, `__hash__`, `__lt__`, `__len__`, `__iter__`, `__getitem__`
- [ ] Use `@property`, class methods, static methods
- [ ] Explain MRO and `super()`
- [ ] Use `dataclass` options (`frozen`, `slots`, `field`, `__post_init__`)
- [ ] Use `Protocol` and `abc.ABC`, and explain the difference
- [ ] Explain composition vs. inheritance with an example

### Iterators and generators
- [ ] Write an iterator class and a generator for the same task
- [ ] Use `yield from`, generator expressions, `itertools`
- [ ] Explain lazy evaluation and when it saves memory

### Errors and resources
- [ ] Define a custom exception hierarchy
- [ ] Use `try/except/else/finally`, `raise ... from ...`
- [ ] Write a context manager (class and `@contextmanager`)
- [ ] Use `logging` with levels, handlers, and structured fields

### Types and tooling
- [ ] Annotate functions, generics, `TypedDict`, `Literal`, `Protocol`
- [ ] Run and fix `mypy` or `pyright` errors
- [ ] Use `ruff`, `pre-commit`, `uv`, `pyproject.toml`
- [ ] Explain virtual environments and lock files

### Concurrency and performance
- [ ] Explain the GIL, and choose among threads, processes, and asyncio
- [ ] Write `asyncio` code with `gather` and `TaskGroup`, timeouts, and cancellation
- [ ] Use a profiler and read its output
- [ ] Explain time and memory trade-offs of common data structures

### Testing
- [ ] Write fixtures, parametrized tests, and use `monkeypatch`
- [ ] Mock external services properly, and know when not to mock
- [ ] Write a property-based test with Hypothesis
- [ ] Measure coverage and explain its limits

### Data
- [ ] Do `groupby`, `merge`, `pivot` in pandas without help
- [ ] Explain vectorization vs. loops
- [ ] Read and write CSV, JSON, and Parquet

### Web and AI (Python side)
- [ ] Build a FastAPI app with dependency injection and Pydantic models
- [ ] Use SQLAlchemy 2.x sessions and migrations
- [ ] Call an LLM API, stream, validate structured output, and count cost
- [ ] Write an agent loop from scratch and a tool with a strict schema

---

## 16. Templates

### 16.1 Daily log

```markdown
## 2026-12-01 (Day N, Week W)
**Planned:** 
**Done:** 
**DSA:** (problems, solved alone Y/N, lessons)
**Stuck on:** 
**Learned (one sentence a beginner would understand):** 
**Tomorrow:** 
```

### 16.2 Weekly review (Sunday, 30 minutes)

```markdown
## Week W review
**Deliverable:** done / partly / not done. Link:
**"Done when" items I met:** 
**"Done when" items I did not meet:** 
**Biggest bug and what it taught me:** 
**Three things I can now explain without notes:** 
**One thing I still can't explain:** 
**Hours spent (learn / build / DSA / review):** 
**AI use this week:** where it helped, where it misled me, no-assist block done? Y/N
**Plan for next week (top 3 priorities):** 
```

### 16.3 Design doc (2 to 3 pages)

```markdown
# Title
## 1. Context and goals (and non-goals)
## 2. Requirements (functional and non-functional, with numbers)
## 3. Architecture (diagram) and key decisions
## 4. Data model
## 5. API design
## 6. Failure modes and how the system handles them
## 7. Security and privacy
## 8. Observability (logs, metrics, traces, alerts)
## 9. Cost estimate
## 10. Alternatives considered (and why not)
## 11. Risks, open questions, and what changes at 10x and 100x scale
```

### 16.4 Pull request description

```markdown
## What and why
## How to test
## Screenshots or output
## Risks and rollback
## Checklist: tests added, docs updated, no secrets, migrations reviewed
```

### 16.5 Eval case (for LLM and agent tests)

```yaml
id: rag-0042
type: rag_answer            # rag_answer | agent_task | safety
input: "What is the refund window for annual plans?"
context_requirements:
  must_retrieve: ["policy.pdf#refunds"]
expected:
  must_contain: ["30 days"]
  must_cite: true
  must_not_contain: ["60 days"]
tags: [policy, billing]
source: production_trace_2026-12-03   # where this case came from
```

### 16.6 Architecture decision record (ADR)

```markdown
# ADR-001: Use pgvector instead of a separate vector database
**Status:** accepted
**Context:** 
**Decision:** 
**Consequences:** (good and bad)
**Alternatives:** 
```

---

## 17. Common mistakes

**Learning**
- Tutorial hopping. Pick one resource per topic and finish it
- Watching without typing. Type everything
- Skipping fundamentals because "AI will do it". You cannot review what you do not understand
- Not writing anything down. Weekly reviews and blog posts fix this
- Comparing your week 3 to someone else's year 5

**Building**
- Starting with a framework before you understand the problem it solves
- No tests, then fear of changing anything
- Secrets in Git. If it happened, rotate the key immediately. Deleting the commit is not enough
- Premature microservices, Kubernetes, and "scalability" for zero users
- Ignoring the logs of your own system

**AI and agents**
- Judging prompts by feel instead of by a dataset
- Trusting model output without validation
- Giving agents broad tools (shell, unrestricted SQL, email) with no approval gate
- Building multi-agent systems before a single agent works
- No cost or step limits
- Believing "the model refused once" means the system is safe
- Evals that only test the happy path

**Career**
- Waiting until you feel ready to apply. Start in Week 9
- A portfolio of tutorial clones. Build things with measured results
- Not being able to explain your own projects in depth
- Ignoring communication: clear READMEs and clear explanations count

---

## 18. After week 12

Twelve weeks give you a strong base, not a finished career. Pick **one** direction for the next 3 months.

| Path | What to do | Resources |
|---|---|---|
| **Go deeper on AI engineering** | Fine-tuning basics, larger eval systems, cost optimization, agent reliability, multimodal | [Hugging Face courses](https://huggingface.co/learn), [AI Engineering (Chip Huyen)](https://www.oreilly.com/library/view/ai-engineering/9781098166298/), [roadmap.sh AI Engineer](https://roadmap.sh/ai-engineer) |
| **Go deeper on backend and infrastructure** | Kubernetes, Terraform, message brokers, advanced Postgres, performance engineering | [roadmap.sh Backend](https://roadmap.sh/backend), [Kubernetes docs](https://kubernetes.io/docs/tutorials/), [Terraform tutorials](https://developer.hashicorp.com/terraform/tutorials) |
| **Go deeper on data engineering** | Airflow or Dagster, dbt, Spark, warehouse design | [dbt docs](https://docs.getdbt.com/), [Airflow docs](https://airflow.apache.org/docs/), [Data Engineering Zoomcamp](https://github.com/DataTalksClub/data-engineering-zoomcamp) |
| **Learn machine learning fundamentals** | Statistics, scikit-learn, evaluation, then deep learning | [scikit-learn user guide](https://scikit-learn.org/stable/user_guide.html), [Kaggle Learn](https://www.kaggle.com/learn), [fast.ai](https://course.fast.ai/) |
| **Add a front end** | Enough TypeScript and React to ship a full product | [TypeScript handbook](https://www.typescriptlang.org/docs/handbook/intro.html), [React docs](https://react.dev/learn) |

**Always, in parallel**
- Keep the no-assist DSA habit, 20 to 30 minutes a day
- Ship something small every two weeks
- Read one production postmortem or engineering blog a week (for example, [Google SRE](https://sre.google/), [Netflix Tech Blog](https://netflixtechblog.com/), [Stripe Engineering](https://stripe.com/blog/engineering))
- Keep writing. Teach what you learn
- Re-run the Final Checkpoint (Week 12) every 3 months and track your improvement

---

## 19. Master resource index

### Python
- [Python docs](https://docs.python.org/3/) · [Tutorial](https://docs.python.org/3/tutorial/) · [Data model](https://docs.python.org/3/reference/datamodel.html) · [asyncio](https://docs.python.org/3/library/asyncio.html)
- [CS50P](https://cs50.harvard.edu/python/) · [Automate the Boring Stuff](https://automatetheboringstuff.com/) · [Exercism](https://exercism.org/tracks/python) · [Real Python](https://realpython.com/) · [Python Tutor](https://pythontutor.com/)
- [Fluent Python](https://www.oreilly.com/library/view/fluent-python-2nd/9781492056348/) · [High Performance Python](https://www.oreilly.com/library/view/high-performance-python/9781492055013/)
- Tools: [uv](https://docs.astral.sh/uv/) · [Ruff](https://docs.astral.sh/ruff/) · [mypy](https://mypy.readthedocs.io/) · [pyright](https://microsoft.github.io/pyright/) · [pytest](https://docs.pytest.org/) · [Hypothesis](https://hypothesis.readthedocs.io/) · [pre-commit](https://pre-commit.com/)

### Computer science and DSA
- [NeetCode](https://neetcode.io/) · [LeetCode](https://leetcode.com/) · [VisuAlgo](https://visualgo.net/) · [Big-O cheat sheet](https://www.bigocheatsheet.com/) · [Runestone Python DS&A](https://runestone.academy/ns/books/published/pythonds3/index.html)
- [CS50x](https://cs50.harvard.edu/x/) · [MIT 6.006](https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/) · [OSTEP](https://pages.cs.wisc.edu/~remzi/OSTEP/) · [Tech Interview Handbook](https://www.techinterviewhandbook.org/)

### Systems, Linux, networking, Git
- [Missing Semester](https://missing.csail.mit.edu/) · [Linux Journey](https://linuxjourney.com/) · [OverTheWire Bandit](https://overthewire.org/wargames/bandit/) · [Pro Git](https://git-scm.com/book/en/v2) · [Learn Git Branching](https://learngitbranching.js.org/) · [MDN HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP) · [HPBN](https://hpbn.co/) · [Wizard Zines](https://wizardzines.com/)

### Databases
- [SQLBolt](https://sqlbolt.com/) · [PG Exercises](https://pgexercises.com/) · [Mode SQL](https://mode.com/sql-tutorial) · [SQLZoo](https://sqlzoo.net/) · [PostgreSQL docs](https://www.postgresql.org/docs/current/) · [Use The Index, Luke](https://use-the-index-luke.com/) · [SQLAlchemy](https://docs.sqlalchemy.org/en/20/) · [Alembic](https://alembic.sqlalchemy.org/) · [DDIA](https://dataintensive.net/)

### Backend, security, DevOps
- [FastAPI](https://fastapi.tiangolo.com/) · [Pydantic](https://docs.pydantic.dev/latest/) · [HTTPX](https://www.python-httpx.org/) · [Redis](https://redis.io/docs/latest/) · [Celery](https://docs.celeryq.dev/)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/) · [OWASP API Security](https://owasp.org/API-Security/) · [OWASP Cheat Sheets](https://cheatsheetseries.owasp.org/) · [PortSwigger Academy](https://portswigger.net/web-security)
- [Docker docs](https://docs.docker.com/) · [GitHub Actions](https://docs.github.com/en/actions) · [12-Factor App](https://12factor.net/) · [OpenTelemetry](https://opentelemetry.io/docs/languages/python/) · [Google SRE book](https://sre.google/sre-book/table-of-contents/)
- [AWS Free Tier](https://aws.amazon.com/free/) · [Azure learn](https://learn.microsoft.com/en-us/training/azure/) · [Fly.io](https://fly.io/docs/) · [Render](https://render.com/docs)

### System design and architecture
- [System Design Primer](https://github.com/donnemartin/system-design-primer) · [ByteByteGo](https://www.youtube.com/@ByteByteGo) · [Hello Interview](https://www.hellointerview.com/) · [Cosmic Python](https://www.cosmicpython.com/book/preface.html) · [Software Engineering at Google](https://abseil.io/resources/swe-book)

### Data
- [NumPy](https://numpy.org/doc/stable/user/absolute_beginners.html) · [pandas](https://pandas.pydata.org/docs/getting_started/intro_tutorials/) · [Polars](https://docs.pola.rs/) · [Kaggle Learn](https://www.kaggle.com/learn) · [Kaggle Datasets](https://www.kaggle.com/datasets)

### LLMs, RAG, agents, evals, safety
- Foundations: [Karpathy: Intro to LLMs](https://www.youtube.com/watch?v=zjkBMFhNj_g) · [Zero to Hero](https://karpathy.ai/zero-to-hero.html) · [3Blue1Brown](https://www.3blue1brown.com/topics/neural-networks) · [Illustrated Transformer](https://jalammar.github.io/illustrated-transformer/) · [HF LLM Course](https://huggingface.co/learn/llm-course)
- APIs and prompting: [Anthropic docs](https://docs.claude.com/) · [Anthropic courses](https://github.com/anthropics/courses) · [Anthropic cookbook](https://github.com/anthropics/anthropic-cookbook) · [OpenAI docs](https://platform.openai.com/docs) · [OpenAI cookbook](https://cookbook.openai.com/) · [DeepLearning.AI](https://www.deeplearning.ai/short-courses/) · [Instructor](https://python.useinstructor.com/) · [LiteLLM](https://docs.litellm.ai/)
- RAG: [pgvector](https://github.com/pgvector/pgvector) · [Sentence-Transformers](https://www.sbert.net/) · [MTEB](https://huggingface.co/spaces/mteb/leaderboard) · [Contextual Retrieval](https://www.anthropic.com/news/contextual-retrieval) · [LlamaIndex](https://docs.llamaindex.ai/) · [Docling](https://github.com/docling-project/docling)
- Agents: [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents) · [Writing tools for agents](https://www.anthropic.com/engineering/writing-tools-for-agents) · [Multi-agent research system](https://www.anthropic.com/engineering/built-multi-agent-research-system) · [OpenAI agents guide](https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf) · [MCP](https://modelcontextprotocol.io/) · [LangGraph](https://langchain-ai.github.io/langgraph/) · [PydanticAI](https://ai.pydantic.dev/) · [OpenAI Agents SDK](https://openai.github.io/openai-agents-python/) · [smolagents](https://huggingface.co/docs/smolagents) · [HF Agents Course](https://huggingface.co/learn/agents-course)
- Evals and observability: [Hamel: evals](https://hamel.dev/blog/posts/evals/) · [Hamel: field guide](https://hamel.dev/blog/posts/field-guide/) · [Eugene Yan: product evals](https://eugeneyan.com/writing/product-evals/) · [Langfuse](https://langfuse.com/docs) · [Phoenix](https://docs.arize.com/phoenix) · [promptfoo](https://www.promptfoo.dev/docs/intro/) · [Inspect AI](https://inspect.aisi.org.uk/) · [RAGAS](https://docs.ragas.io/)
- Safety: [OWASP LLM Top 10](https://genai.owasp.org/llm-top-10/) · [Lethal trifecta](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/) · [Prompt injection series](https://simonwillison.net/series/prompt-injection/) · [Presidio](https://microsoft.github.io/presidio/) · [Guardrails AI](https://www.guardrailsai.com/docs)
- People to follow for practical writing: [Simon Willison](https://simonwillison.net/) · [Hamel Husain](https://hamel.dev/) · [Eugene Yan](https://eugeneyan.com/) · [Chip Huyen](https://huyenchip.com/) · [Lilian Weng](https://lilianweng.github.io/)

### Career
- [Tech Interview Handbook](https://www.techinterviewhandbook.org/) · [Levels.fyi](https://www.levels.fyi/) · [Pramp](https://www.pramp.com/) · [interviewing.io](https://interviewing.io/) · [First Contributions](https://github.com/firstcontributions/first-contributions) · [Good First Issue](https://goodfirstissue.dev/) · [roadmap.sh](https://roadmap.sh/)

---

## 20. Progress tracker

### Weekly deliverables
- [ ] Week 1: Expense tracker CLI with tests
- [ ] Week 2: Log analyzer library with CI
- [ ] Week 3: Async data aggregator and report
- [ ] Week 4: Raw-socket HTTP server and systems tools
- [ ] Week 5: Indexed Postgres schema with 15 queries
- [ ] Week 6: Authenticated REST API with 30+ tests
- [ ] Week 7: Containerized API with a green CI pipeline
- [ ] Week 8: Public deployment and a design doc
- [ ] Week 9: LLM service layer with structured output and a golden set
- [ ] Week 10: RAG service with retrieval eval table
- [ ] Week 11: Agent built twice, plus an MCP server
- [ ] Week 12: Capstone released with eval report, threat model, and demo

### Checkpoints
- [ ] Month 1 checkpoint passed
- [ ] Month 2 checkpoint passed
- [ ] Final checkpoint passed

### DSA counters
- [ ] Stage 1 complete (17 problems)
- [ ] Stage 2 complete (12 problems)
- [ ] Stage 3 complete (27 problems)
- [ ] Stage 4 complete (16 problems)
- [ ] 6 or more timed mock sessions done

### Public proof
- [ ] 4 repos pinned with READMEs
- [ ] 6 or more blog posts published
- [ ] Resume and LinkedIn updated
- [ ] 3 or more mock interviews done
- [ ] 50 or more applications sent

### Companion books read
- [ ] 1 Think Like an Engineer
- [ ] 2 Working With AI Coding Agents
- [ ] 3 Python Foundations
- [ ] 4 Python Object Model and Idioms
- [ ] 5 Advanced Python
- [ ] 6 Data Work With Python
- [ ] 7 Data Structures and Algorithms
- [ ] 8 Linux, OS, Networking, and Git
- [ ] 9 SQL and Databases
- [ ] 10 APIs With FastAPI
- [ ] 11 Testing, Quality, and Security
- [ ] 12 Docker, CI/CD, and Cloud
- [ ] 13 Architecture, Scaling, Observability, and System Design
- [ ] 14 LLM Foundations and Prompting
- [ ] 15 Embeddings, Search, and RAG
- [ ] 16 Agents I: Fundamentals
- [ ] 17 Agents II: Agent Engineering
- [ ] 18 Evals, Observability, and Safety for AI
- [ ] 19 Capstone: Build and Ship an Agentic Product
- [ ] 20 Interviews and Career

---

*End of roadmap. Next step: start with Book 1, and begin Week 1 on the same day.*

# Python APIs for AI Engineering

### HTTP, REST, sync and async Python, FastAPI, and how real AI systems talk to each other

*A complete, self-contained book. Every idea is explained twice: first in plain words with a picture you can hold in your head, then in full technical detail with code. You should finish it able to explain, build, debug and scale any API-driven system, including the LLM systems that are the daily work of an AI engineer.*

---

## How to use this book

**Who it is for.** A beginner who has written some Python but never built or called a web API. Also an experienced engineer who uses APIs daily but wants the mechanism, not just the recipe. The plain-words parts are for the first reader; the "under the hood" parts are for the second. Read both; they reinforce each other.

**What you will be able to do.**

- Explain what happens, step by step, from the moment code calls `requests.get(...)` to the moment the response arrives (DNS, TCP, TLS, HTTP).
- Design a clean REST API: resources, URLs, methods, status codes, errors, pagination, versioning, idempotency.
- Call APIs from Python correctly, with timeouts, retries, authentication, connection reuse, and concurrency.
- Understand `async`/`await` from the ground up: what the event loop is, when async helps, when it does not, and how it differs from threads and processes.
- Build production-grade APIs with **FastAPI** and **Pydantic**: validation, dependency injection, auth, databases, background work, streaming, testing, deployment.
- Use the **LLM APIs** (OpenAI-style and Anthropic-style): messages, tokens, streaming, tool calling, structured output, embeddings, rate limits, cost control.
- Build the systems around them: an LLM gateway, a RAG service, a tool-calling agent server, long-running job APIs, webhooks, and an observability and security layer.

**How every chapter is built.**

| Section | What it does |
|---|---|
| **In plain words** | The idea in everyday language, with one analogy. Read this first, even if you are experienced |
| **How it really works** | The precise mechanism: protocols, data, steps. This is where understanding becomes durable |
| **In code** | Short, complete examples. Code was checked by reading and hand-tracing, **not executed**. Run the examples; if one fails, trust the failure and debug it. Version-sensitive parts are flagged |
| **Mistakes and traps** | The errors people actually make, and what they look like |
| **Check yourself** | Questions to answer from memory. Retrieval beats re-reading |
| **Recap** | The chapter in a few lines |

**About versions.** Python 3.12+, Pydantic v2, FastAPI 0.135 or newer (native Server-Sent Events arrived in 0.135.0), `httpx` for HTTP clients, SQLAlchemy 2.x. LLM provider APIs change fast: the **concepts** here are stable, but check your provider's current docs for exact field names and model names before shipping.

**How to practice.** Do not only read. Type the examples. After each chapter, close the book and explain the chapter out loud in two minutes. Where you stumble, reread that section.

---

## Contents

**Part I. How the web and APIs work**
1. What an API is, and why everything is one
2. The journey of a request: DNS, TCP, TLS, HTTP
3. HTTP in depth: methods, status codes, headers, bodies, caching, cookies, CORS
4. REST: designing APIs that are easy to use
5. Data formats and other API styles: JSON, GraphQL, gRPC, WebSockets, SSE, webhooks

**Part II. Using APIs from Python**
6. Calling APIs with `requests` and `httpx`
7. Concurrency from first principles: blocking, threads, processes, the GIL
8. `asyncio` from the ground up
9. Async HTTP in practice: many requests, limits, timeouts, retries

**Part III. Building APIs with FastAPI**
10. WSGI, ASGI and servers: how a Python web app really runs
11. FastAPI fundamentals
12. Pydantic v2 in depth
13. Dependency injection, authentication and security
14. Async inside FastAPI: `def` vs `async def`, thread pools, lifespan, background tasks
15. Databases and data access
16. Errors, logging, testing and documentation
17. Streaming: SSE, WebSockets, file and chunked responses
18. Flask and Django in context: the "normal" synchronous world

**Part IV. APIs in AI engineering**
19. LLM APIs: anatomy of a request, tokens, parameters, streaming
20. Tool calling, structured output and embeddings
21. Reliability: rate limits, retries, timeouts, caching, cost control
22. Build: an LLM gateway service
23. Build: a RAG service
24. Build: an agent server with tools
25. Long-running work: job queues, polling, webhooks
26. Production: deployment, scaling, observability, security
27. Capstone: a complete AI API from scratch

**Appendices.** A: cheat sheets. B: glossary. C: debugging playbook. D: reading list.

---

# Part I. How the web and APIs work

---

## Chapter 1: What an API is, and why everything is one

### In plain words

An **API** (Application Programming Interface) is a **menu with rules** that lets one program ask another program to do something.

Think of a restaurant. You (the **client**) do not walk into the kitchen. You read the menu, tell the waiter what you want in a form the kitchen understands, and the waiter brings back a result. You do not know how the kitchen works, and you do not need to. The **menu** is the API: it lists what you can ask for and in what format. The **kitchen** is the **server**: it does the work. The **waiter** is the transport that carries requests and responses.

A **web API** is an API where the waiter is the internet, and the language spoken is **HTTP**. When your phone shows the weather, it sends an HTTP request to a weather server and receives data back. When your Python script calls an LLM, it sends an HTTP request to a model provider and receives text back. When two microservices in a company talk, they do the same.

### How it really works

**Client and server are roles, not machines.** A program that sends a request is the client for that conversation. The program that receives and answers is the server. One program can be both: a chatbot server is a *server* to your browser and a *client* of the LLM provider, in the same request.

**The request-response cycle.**

```
Client                                   Server
  |  --- request: "GET /weather?city=Pune" --->  |
  |                                              |   (look up data, compute)
  |  <--- response: 200 OK, {"temp": 31} ------  |
```

A **request** contains: *what you want* (a method and a path), *context* (headers such as who you are and what format you want), and optionally a *body* (data you send). A **response** contains: a *status code* (did it work?), headers, and usually a *body* (the data).

**Contract.** The most important idea in API design is that the API is a **contract**. The server promises: "if you send a request shaped like this, I will answer shaped like that." The client relies on it. Break the contract (rename a field, change a type) and every client breaks. This is why versioning, validation and documentation matter so much, and why a good chunk of this book is about *shape*.

**Kinds of API (we meet each later).**

| Kind | One-line description | Typical use |
|---|---|---|
| **REST over HTTP** | resources at URLs, manipulated with HTTP methods, usually JSON | most public and internal web APIs, LLM provider APIs |
| **GraphQL** | the client asks for exactly the fields it wants from one endpoint | flexible front-end data fetching |
| **gRPC** | binary, schema-first, fast, streams both ways | service-to-service inside a company |
| **WebSocket** | one long-lived two-way connection | chat, live collaboration |
| **Server-Sent Events** | one-way stream from server to client over HTTP | LLM token streaming, live feeds |
| **Webhooks** | the server calls *you* when something happens | payments, build finished, job done |
| **Library API** | functions in a Python package (not a network) | `import json` |

Everything in this book is about **web APIs**, mostly REST and streaming, because those are what AI engineering uses.

**Why AI engineers care.** A modern AI application is a chain of API calls:

```
User's browser  --HTTP-->  Your FastAPI server  --HTTP-->  LLM provider
                                  |  --HTTP-->  Vector database
                                  |  --HTTP-->  Tool services (search, email, DB)
```

You will *call* APIs (the provider, the vector store), *build* APIs (your own service), and *connect* them reliably under slow networks, rate limits, partial failures and streaming. Understanding the machinery below the SDK is what separates someone who can follow a tutorial from someone who can debug a production incident at 2 a.m.

### In code: the smallest possible API call

```python
import json
import urllib.request

# Standard library only: no installs. A public echo-style test API.
url = "https://httpbin.org/get?city=Pune"
with urllib.request.urlopen(url, timeout=10) as response:
    status = response.status                       # 200
    body = response.read().decode("utf-8")         # the response body, as text
    data = json.loads(body)                        # parse JSON text into a dict

print(status)                                      # 200
print(data["args"])                                # {'city': 'Pune'}
```

Three steps appear in every API call: **build a request**, **send it and wait**, **read and interpret the response**. The rest of the book is about doing each of those well.

### Mistakes and traps

- **Treating the network like a function call.** A local function call is instant and almost never fails. A network call can be slow, fail halfway, time out, or succeed on the server while the response is lost. Always plan for failure (Chapters 6, 9 and 21).
- **No timeout.** The default for many libraries is to wait forever. A hung server then hangs your program.
- **Trusting the response shape.** The server may return an error body, an empty body, or a field you did not expect. Validate (Chapter 12).
- **Confusing the API with the library.** `openai.OpenAI()` is a *client library* that builds HTTP requests for you. The API is the HTTP interface underneath. Knowing both lets you debug when the library hides a problem.

### Check yourself

1. In the restaurant picture, what are the menu, the kitchen, and the waiter?
2. Can a program be a client and a server at the same time? Give an example from an AI app.
3. What three parts does an HTTP request have? A response?
4. Why is "the API is a contract" the most important idea in API design?

### Recap

- An API is a rule-bound way for one program to ask another to do something. A web API speaks HTTP.
- **Client** sends requests; **server** answers. Roles, not machines.
- Request = method + path + headers + optional body. Response = status + headers + body.
- AI systems are chains of API calls; reliability and shape matter more than syntax.

---

## Chapter 2: The journey of a request: DNS, TCP, TLS, HTTP

### In plain words

You type `https://api.example.com/users` or call `requests.get("https://api.example.com/users")`. Before a single byte of your request reaches the server, **four things** happen, like sending a letter internationally:

1. **DNS** looks up the street address. You know the *name* (`api.example.com`); computers need the *number* (an IP address like `93.184.216.34`). DNS is the phone book.
2. **TCP** opens a reliable pipe. Like a phone call: you dial, they pick up, you both confirm you can hear each other. Only then do you talk.
3. **TLS** makes the pipe private. Like speaking in a sealed tube so nobody on the line can listen or tamper. This is the "S" in HTTPS.
4. **HTTP** is the language you speak through the pipe: "GET /users, please", and the server's reply.

Each step takes time. Opening a new connection for every request is slow; **reusing** a connection is fast. That single fact shapes how you write API clients (Chapter 6) and explains why HTTP/2 and HTTP/3 exist.

### How it really works

#### Step 1: DNS (name to address)

Your computer asks a **resolver** (usually your ISP's or a public one such as `1.1.1.1`): "what is the IP for `api.example.com`?" The resolver asks the DNS hierarchy (root servers, then `.com` servers, then the name servers of `example.com`) and caches the answer for a **TTL** (time to live, seconds). Results are cached at your OS, your resolver, and sometimes your program.

- Record types you will meet: **A** (name to IPv4), **AAAA** (name to IPv6), **CNAME** (alias to another name).
- A name can map to many IPs; clients pick one (often the first, sometimes round robin). This is a basic form of load balancing.
- **Cost:** about 1 to 50 ms if not cached; near 0 if cached.

```python
import socket

# Ask the OS resolver for the addresses behind a name.
infos = socket.getaddrinfo("example.com", 443, type=socket.SOCK_STREAM)
for family, _, _, _, sockaddr in infos[:2]:
    print(family.name, sockaddr[0])               # e.g. AF_INET 93.184.216.34
```

#### Step 2: TCP (a reliable pipe)

**TCP** (Transmission Control Protocol) turns the unreliable network, which loses, duplicates and reorders packets, into a reliable **stream of bytes**. It numbers every byte, acknowledges receipt, retransmits losses, and slows down if the network is congested.

The connection starts with the **three-way handshake**:

```
Client  --- SYN ------------>  Server     "Can we talk? My start number is X"
Client  <-- SYN-ACK --------   Server     "Yes. Mine is Y, and I got X"
Client  --- ACK ------------>  Server     "Got Y. Connected."
```

That is **one round trip** before any data moves. If the server is 100 ms away (round-trip), the handshake alone costs 100 ms.

A **port** identifies which program on the machine should receive the data: an IP address is the building, a port is the apartment number. HTTP defaults to port **80**, HTTPS to **443**. Your own FastAPI dev server usually listens on **8000**.

A **socket** is the operating system's handle for one end of a connection. Every HTTP library is built on sockets.

```python
import socket

# A raw TCP conversation with a web server: we speak HTTP by hand.
with socket.create_connection(("example.com", 80), timeout=10) as sock:
    request = (
        "GET / HTTP/1.1\r\n"
        "Host: example.com\r\n"
        "Connection: close\r\n"
        "\r\n"
    )
    sock.sendall(request.encode("ascii"))
    chunks = []
    while True:
        data = sock.recv(4096)                    # blocks until bytes arrive
        if not data:                              # empty = the server closed the connection
            break
        chunks.append(data)

reply = b"".join(chunks).decode("utf-8", errors="replace")
print(reply.split("\r\n")[0])                     # e.g. HTTP/1.1 200 OK
```

This is what `requests.get` does for you. Notice: the request is just **text** with a fixed layout, ended by a blank line (`\r\n\r\n`). HTTP/1.1 is a text protocol; that is why you can type it by hand.

#### Step 3: TLS (privacy and identity)

**TLS** (Transport Layer Security) sits on top of TCP. It gives three guarantees:

| Guarantee | Meaning | How |
|---|---|---|
| **Confidentiality** | Eavesdroppers see only scrambled bytes | symmetric encryption with a session key |
| **Integrity** | Tampering is detected | message authentication codes |
| **Authentication** | You are really talking to `api.example.com`, not an impostor | the server presents a **certificate** signed by a trusted **certificate authority** (CA) |

The **TLS handshake** (simplified): the client says which versions and ciphers it supports; the server picks one and sends its certificate; the client verifies the certificate chain, that the name matches, and that it has not expired; both sides derive a shared secret using a key exchange (so no secret ever crosses the wire); then everything is encrypted. TLS 1.3 needs **one** round trip (and zero extra with resumption), TLS 1.2 needs two.

**What this means in code.**

- Always use `https://`. Never disable certificate verification (`verify=False`) except in a throwaway local test; doing so silently removes the *authentication* guarantee and enables man-in-the-middle attacks.
- Certificates expire. "SSL: CERTIFICATE_VERIFY_FAILED" means the client could not validate the chain: an expired cert, a wrong hostname, a missing corporate CA, or an outdated CA bundle.

```python
import ssl
import socket

context = ssl.create_default_context()           # verifies certificates and hostnames
with socket.create_connection(("example.com", 443), timeout=10) as raw:
    with context.wrap_socket(raw, server_hostname="example.com") as tls:
        print(tls.version())                      # e.g. TLSv1.3
        cert = tls.getpeercert()
        print(cert["subject"])                    # who the certificate says it is
```

#### Step 4: HTTP (the conversation)

HTTP is a **request-response** protocol: the client always speaks first, the server answers. It is **stateless**: each request stands alone; the server remembers nothing between requests unless you send something (a cookie, a token, a session id) that lets it look up your state.

The versions:

| Version | Wire format | Key idea | Consequence for you |
|---|---|---|---|
| **HTTP/1.0** | text | one request per connection | slow: a new TCP+TLS handshake every time |
| **HTTP/1.1** | text | **keep-alive**: reuse a connection for many requests (but one at a time per connection) | the default for most Python clients; reuse connections with a session |
| **HTTP/2** | binary frames | **multiplexing**: many requests in flight on one connection; header compression | much better for many small requests; `httpx` supports it with `http2=True` |
| **HTTP/3** | binary over **QUIC** (UDP) | no TCP head-of-line blocking; faster connection setup; survives network changes | used by browsers and CDNs; rarely needed in Python clients |

**Head-of-line blocking.** On HTTP/1.1, if a slow response occupies a connection, the next request waits behind it. Browsers open several connections to work around this. HTTP/2 multiplexes many streams on one TCP connection, but a single lost TCP packet still stalls all streams. HTTP/3 over QUIC fixes that.

#### The whole timeline

For a first request to a new HTTPS host, the time before the first byte of the *response* is roughly:

```
DNS lookup            1 RTT-ish (cached: ~0)
TCP handshake         1 RTT
TLS handshake         1 RTT  (TLS 1.3)
HTTP request/response 1 RTT + the server's processing time
                      ----------
                      about 4 RTTs for a cold request, 1 RTT + processing for a warm reused connection
```

With a 100 ms round trip to a provider, a cold request spends **300 ms** before the server even starts working. A reused connection spends none of that. This is why a long-lived client object (`requests.Session`, `httpx.Client`) matters.

#### Latency vs bandwidth vs throughput

- **Latency:** how long one message takes to travel (a property of distance and routing). Light in fiber covers roughly 200 km per millisecond, so Mumbai to Virginia is at least about 100 ms round trip, no matter how fast your connection is.
- **Bandwidth:** how many bytes per second the pipe can carry.
- **Throughput:** what you actually get after overhead and congestion.

Most API calls are latency-bound (small messages), not bandwidth-bound. Fewer round trips beats a faster pipe. LLM streaming is the opposite end: long responses arrive as many small chunks over time (Chapter 17).

#### Proxies, load balancers and gateways

Between you and the server there are often middle boxes. You do not control them, but they affect your behavior:

- **Forward proxy:** a corporate proxy your client goes through. Can require extra configuration or CA certificates.
- **Reverse proxy / load balancer** (Nginx, HAProxy, cloud load balancers): sits in front of servers, terminates TLS, spreads requests across servers, and may buffer or time out slow responses. **A proxy idle timeout (often 60 s) is a classic cause of "my long LLM request dies at exactly 60 seconds".**
- **API gateway:** adds authentication, rate limiting and routing in front of many services.
- **CDN:** caches responses near users.

```
Client --> CDN/WAF --> Load balancer --> App server (Uvicorn/FastAPI) --> Database / LLM provider
```

### Mistakes and traps

- **A new connection per request.** Calling `requests.get(url)` in a loop makes a fresh TCP and TLS handshake each time. Use a session.
- **Disabling TLS verification to "fix" an error.** Fix the certificate or CA bundle instead.
- **Assuming one request equals one packet.** Large bodies span many packets; TCP reassembles them, but you must read until the end (headers tell you how long the body is).
- **Ignoring the proxy timeout.** If a gateway closes idle connections at 60 s, long-running or silent requests are cut. Send keep-alive data (SSE pings), shorten the work, or move it to a background job (Chapter 25).
- **Blaming the code for network latency.** Measure: how much time is DNS, connect, TLS, server wait, and download? (`curl -w` can print these, and `httpx` has timeout fields for each phase.)

### Check yourself

1. List the four steps before an HTTPS request is answered, and what each does.
2. How many round trips does a cold HTTPS request need, roughly? Why does connection reuse help?
3. What does "stateless" mean for HTTP, and how do applications work around it?
4. What problem does HTTP/2 solve compared with HTTP/1.1? What does HTTP/3 change?
5. Why is `verify=False` dangerous?
6. A request dies at exactly 60 seconds in production but works locally. What do you suspect?

### Recap

- DNS (name to IP) then TCP (reliable stream) then TLS (private, authenticated) then HTTP (the conversation).
- Each step costs round trips; **reuse connections**.
- HTTP is text on 1.1, binary on 2 and 3; it is **stateless**.
- Never turn off certificate verification; watch proxy timeouts.

---

## Chapter 3: HTTP in depth: methods, status codes, headers, bodies, caching, cookies, CORS

### In plain words

HTTP messages are like **letters with an envelope and a note**. The envelope (the **start line and headers**) says who it is for, what it is about, what language it is written in and how long it is. The note (the **body**) carries the actual content. Everything an API does is built from a small number of envelope fields and a few verbs.

The **method** is the verb: GET (fetch), POST (create or run), PUT (replace), PATCH (change a bit), DELETE (remove). The **status code** is the answer's mood: 2xx "done", 3xx "look elsewhere", 4xx "you made a mistake", 5xx "I made a mistake".

### How it really works

#### The anatomy of a request and response

```
POST /v1/orders HTTP/1.1                      <- request line: method, path, version
Host: api.example.com                         <- headers: name: value
Authorization: Bearer sk-abc123
Content-Type: application/json
Content-Length: 31
                                              <- blank line ends the headers
{"item": "book", "quantity": 2}               <- body
```

```
HTTP/1.1 201 Created                          <- status line: version, code, reason
Content-Type: application/json
Location: /v1/orders/981
Content-Length: 58
                                              <- blank line
{"id": 981, "item": "book", "quantity": 2, "status": "new"}
```

#### Methods, and the two properties that matter: safe and idempotent

| Method | Meaning | Has body? | **Safe** (no side effects) | **Idempotent** (repeat = same effect as once) |
|---|---|---|---|---|
| **GET** | read a resource | no | yes | yes |
| **HEAD** | like GET but headers only | no | yes | yes |
| **POST** | create a resource, or run an action | yes | no | **no** |
| **PUT** | **replace** a resource entirely | yes | no | yes |
| **PATCH** | **partially** change a resource | yes | no | not guaranteed |
| **DELETE** | remove a resource | rarely | no | yes |
| **OPTIONS** | ask what is allowed (used by CORS preflight) | no | yes | yes |

**Idempotency is the most useful concept in this table.** If a request times out, you do not know whether the server did the work. If the operation is idempotent (`PUT /users/7 {...}`, `DELETE /users/7`), you can safely **retry**: doing it twice equals doing it once. If it is not (`POST /payments`), retrying may **charge the customer twice**. The fix for non-idempotent operations is an **idempotency key**: the client sends a unique id (`Idempotency-Key: 4f1c...`) with the request, and the server remembers it and returns the original result on a repeat. Payment APIs and some LLM or job APIs use this (Chapter 21).

#### Status codes

Learn the families first, then the dozen you meet daily.

| Range | Meaning | Who is at fault |
|---|---|---|
| **1xx** | informational (rare, e.g. `101 Switching Protocols` for WebSockets) | n/a |
| **2xx** | success | n/a |
| **3xx** | redirection: look elsewhere | n/a |
| **4xx** | client error: your request is wrong | **client** |
| **5xx** | server error: I failed | **server** |

| Code | Name | When |
|---|---|---|
| 200 | OK | success with a body |
| 201 | Created | a resource was created (send `Location`) |
| 202 | Accepted | accepted for **later** processing (async jobs, Chapter 25) |
| 204 | No Content | success, nothing to return (typical for DELETE) |
| 301 / 308 | Moved Permanently | URL changed forever |
| 302 / 307 | Temporary redirect | URL is elsewhere for now |
| 304 | Not Modified | your cached copy is still valid (caching) |
| 400 | Bad Request | malformed or invalid request |
| 401 | Unauthorized | **not authenticated** (missing or bad credentials); the name is misleading |
| 403 | Forbidden | authenticated but **not allowed** |
| 404 | Not Found | no such resource |
| 405 | Method Not Allowed | path exists, method does not |
| 409 | Conflict | state conflict (duplicate, version mismatch) |
| 413 | Payload Too Large | body exceeds the limit |
| 415 | Unsupported Media Type | wrong `Content-Type` |
| 422 | Unprocessable Content | well-formed but fails validation (FastAPI's default for invalid input) |
| 429 | Too Many Requests | **rate limited** (look for `Retry-After`) |
| 500 | Internal Server Error | bug or unexpected failure on the server |
| 502 | Bad Gateway | a proxy got a bad answer from the upstream |
| 503 | Service Unavailable | overloaded or in maintenance (may send `Retry-After`) |
| 504 | Gateway Timeout | the proxy waited too long for the upstream |

**Retry rule of thumb.** Retry `408`, `429`, `500`, `502`, `503`, `504` (with backoff, and only if the operation is idempotent or has an idempotency key). Do **not** retry `400`, `401`, `403`, `404`, `422`: repeating the same bad request gives the same answer.

#### Headers you must know

| Header | Direction | Purpose |
|---|---|---|
| `Host` | request | which site on this server (required in HTTP/1.1) |
| `Authorization` | request | credentials: `Bearer <token>` or `Basic <base64>` |
| `Content-Type` | both | format of the body: `application/json`, `text/event-stream`, `multipart/form-data` |
| `Content-Length` | both | body size in bytes |
| `Accept` | request | formats the client can handle |
| `User-Agent` | request | who the client is |
| `Cache-Control` | both | caching rules (`no-store`, `max-age=60`, `private`) |
| `ETag` / `If-None-Match` | response / request | version tag for conditional requests |
| `Retry-After` | response | how long to wait before retrying (with 429, 503) |
| `Location` | response | where the new or moved resource is |
| `Set-Cookie` / `Cookie` | response / request | cookies |
| `Origin` / `Access-Control-*` | both | CORS (below) |
| `Transfer-Encoding: chunked` | response | body sent in pieces of unknown total length (streaming) |
| `X-Request-ID` | both | an id to trace a request through logs |

Header names are case-insensitive. Values often carry parameters: `Content-Type: application/json; charset=utf-8`.

#### Bodies and content types

| `Content-Type` | Body looks like | Use |
|---|---|---|
| `application/json` | `{"a": 1}` | the standard for APIs |
| `application/x-www-form-urlencoded` | `a=1&b=two` | classic HTML forms, OAuth token requests |
| `multipart/form-data` | parts separated by a boundary | **file uploads**, forms with files |
| `text/plain`, `text/html` | text | pages, simple text |
| `text/event-stream` | `data: ...\n\n` | **Server-Sent Events** (LLM streaming) |
| `application/octet-stream` | raw bytes | binary downloads |

**Query string vs path vs body.** Where to put each value:

```
GET /users/42/orders?status=shipped&limit=10
        |         |        |
        path      query    (no body for GET)
        "which resource"   "how to filter or shape the result"
POST /users  with body {"name": "Asha"}      "the data to create"
```

Path identifies **which** resource. Query refines **how** you read a collection (filter, sort, paginate). Body carries the **data** you are writing. Never put secrets in the URL (logs, browser history and proxies record URLs); put them in headers.

**URL encoding.** Special characters in a URL must be percent-encoded (space becomes `%20`, `&` becomes `%26`). Libraries do it for you if you pass parameters as a dict, not as a hand-built string.

#### Caching

Caching avoids repeated work. The server controls it with headers:

- `Cache-Control: max-age=300` says "reuse this for 300 seconds without asking me."
- `Cache-Control: no-store` says "never keep this" (use for private or sensitive data).
- `Cache-Control: private` says only the end user's cache may keep it, not shared caches.
- **Validation:** the server sends `ETag: "v7"`. Next time the client asks with `If-None-Match: "v7"`. If unchanged, the server replies `304 Not Modified` with no body, saving bandwidth.

Only GETs are cached by default. **LLM provider endpoints are POSTs and personalized, so they are not cached by HTTP**; if you want to cache model output, you do it yourself (Chapter 21), and some providers offer *prompt caching* at the model level for repeated prefixes.

#### Cookies and sessions

HTTP forgets you between requests, so servers hand you a note to show next time. A **cookie** is a small value the server sets with `Set-Cookie` and the browser returns with every request to that site. Common use: a **session id** pointing at server-side state. Important flags: `HttpOnly` (JavaScript cannot read it), `Secure` (HTTPS only), `SameSite` (limits cross-site sending, defends against CSRF). APIs used by programs usually skip cookies and use an `Authorization` header with a token instead.

#### CORS: why your browser blocks your own API

Browsers enforce the **same-origin policy**: a page loaded from `https://app.example.com` may not read responses from `https://api.other.com` unless that server says it is okay. An **origin** is scheme + host + port. **CORS** (Cross-Origin Resource Sharing) is how the server opts in using `Access-Control-Allow-*` headers.

For "non-simple" requests (JSON `POST`, custom headers like `Authorization`), the browser first sends a **preflight** `OPTIONS` request asking "may I?" The server replies with allowed origins, methods and headers, and only then does the real request go out.

```
Browser -> OPTIONS /v1/chat   Origin: https://app.example.com
                              Access-Control-Request-Method: POST
                              Access-Control-Request-Headers: authorization, content-type
Server  -> 204                Access-Control-Allow-Origin: https://app.example.com
                              Access-Control-Allow-Methods: POST
                              Access-Control-Allow-Headers: authorization, content-type
Browser -> POST /v1/chat ...  (the real request)
```

**Facts that clear up most confusion:**

- CORS is enforced **by browsers only**. `curl`, Python, and server-to-server calls ignore it. "It works in Postman but not in the browser" is almost always CORS.
- CORS protects *users' browsers*, not your server. It is **not** authentication.
- `Access-Control-Allow-Origin: *` cannot be combined with credentials (cookies). List explicit origins in production.
- A CORS error often hides a real server error: if the server crashes before adding CORS headers, the browser reports a CORS failure.

#### Content negotiation, compression, ranges

The client says what it accepts (`Accept: application/json`, `Accept-Encoding: gzip, br`); the server picks. Compressed responses (`Content-Encoding: gzip`) cut bandwidth; libraries decompress transparently. `Range` requests fetch part of a file (resumable downloads).

### In code: reading all of this from a real response

```python
import httpx

with httpx.Client(timeout=10.0) as client:
    r = client.get("https://httpbin.org/response-headers", params={"X-Demo": "hello"})

print(r.status_code)                               # 200
print(r.http_version)                              # "HTTP/1.1" or "HTTP/2" if enabled
print(r.headers["content-type"])                   # application/json
print(r.headers.get("x-demo"))                     # hello
print(r.elapsed.total_seconds())                   # how long it took
print(r.json())                                    # parsed body
```

### Mistakes and traps

- **Using `POST` for everything.** It works but you lose caching, safe retries and clarity. Use the method that matches the meaning.
- **`200 OK` with an error inside the body.** Clients and monitoring rely on status codes. Return a proper `4xx`/`5xx`.
- **Confusing 401 and 403.** 401: "I do not know who you are." 403: "I know who you are; you may not do this."
- **Putting tokens in the URL.** They leak into logs and referrers.
- **Wide-open CORS with credentials**, or thinking CORS secures the API.
- **Retrying non-idempotent calls blindly.** Add an idempotency key first.
- **Ignoring `Retry-After`.** The server is telling you the cooldown.

### Check yourself

1. What is the difference between safe and idempotent? Classify GET, POST, PUT, DELETE.
2. Why can you retry a timed-out `PUT` but should be careful with a timed-out `POST`?
3. When do you return 400, 401, 403, 404, 409, 422, 429, 502, 503?
4. What does a preflight request do, and why does `curl` never need one?
5. Which part of a URL identifies the resource, and which refines how you read it?
6. Why are LLM calls not cached by HTTP, and what can you do instead?

### Recap

- Method = verb, status code = result family, headers = metadata, body = data.
- **Idempotency** decides what is safe to retry; use idempotency keys for `POST`.
- 4xx = your fault (do not retry), 5xx/429 = try again later with backoff.
- CORS is a browser rule enforced by server headers; it is not security for the API.

---

## Chapter 4: REST: designing APIs that are easy to use

### In plain words

**REST** is a way of organizing an API around **things** (resources) instead of **actions**. Instead of inventing verbs like `/createUser` and `/deleteUser`, you have a noun, `/users`, and you use the standard HTTP verbs on it: `POST /users` creates, `GET /users/7` reads, `DELETE /users/7` removes.

Think of a library catalog. Books are *resources*. Each has an address (call number). You do a small set of standard things to them (look up, add, remove). You do not learn a new vocabulary per shelf.

A good REST API feels **predictable**: once you know how one endpoint works, you can guess the others.

### How it really works

#### The six REST constraints (the original definition)

REST ("Representational State Transfer", from Roy Fielding's 2000 thesis) is a set of constraints:

1. **Client-server:** separate concerns (UI vs data).
2. **Stateless:** each request carries everything needed; the server keeps no per-client session between requests. This makes servers easy to scale horizontally and to replace.
3. **Cacheable:** responses say whether they can be cached.
4. **Uniform interface:** resources identified by URLs; manipulated through representations (JSON); self-descriptive messages; and, in the strict form, hypermedia links (**HATEOAS**).
5. **Layered system:** clients cannot tell whether they talk to the server or a proxy.
6. **Code on demand** (optional).

In practice, most "REST APIs" mean *resource-oriented HTTP + JSON*, often without strict HATEOAS. That is fine. Call the strict form "REST" and the common form "RESTful" or "HTTP JSON API".

#### Designing URLs

| Rule | Good | Avoid |
|---|---|---|
| **Nouns, plural** | `/users`, `/users/42` | `/getUser`, `/user/delete/42` |
| **Hierarchy shows ownership** | `/users/42/orders/7` | `/orders?user=42&id=7` (fine as a filter, but not as identity) |
| **Lowercase, hyphens** | `/chat-sessions` | `/ChatSessions`, `/chat_sessions` (be consistent) |
| **No verbs in the path** | `POST /orders` | `POST /createOrder` |
| **Filtering via query** | `/orders?status=shipped&sort=-created_at` | `/shippedOrders` |
| **Limit nesting depth** | `/users/42/orders` then `/orders/7` | `/a/1/b/2/c/3/d/4` |

**When an action is not a resource change** ("send this email", "run this model", "cancel this order"), use a sub-resource or an action noun, still with POST: `POST /orders/7/cancel`, `POST /chat/completions`, `POST /embeddings`. Pragmatism wins over purity; AI endpoints are mostly "run this computation" calls.

#### The standard resource operations (CRUD over HTTP)

| Operation | Method and URL | Success | Body |
|---|---|---|---|
| List | `GET /users` | 200 | array or paginated envelope |
| Read one | `GET /users/{id}` | 200 / 404 | the user |
| Create | `POST /users` | 201 + `Location` | the created user |
| Replace | `PUT /users/{id}` | 200 / 204 | the user |
| Partial update | `PATCH /users/{id}` | 200 | the updated user |
| Delete | `DELETE /users/{id}` | 204 / 404 | none |

**PUT vs PATCH.** `PUT` sends the *whole* new resource; missing fields are reset or removed. `PATCH` sends only the fields to change. FastAPI models for PATCH usually have every field optional (Chapter 12).

#### Request and response design

- **Consistent shapes.** Same field names everywhere (`created_at`, not `createdAt` in one place and `creation_time` in another). Pick `snake_case` for Python-first APIs.
- **Use ISO 8601 for time** in **UTC**: `2026-11-29T10:30:00Z`. Never send local time strings or bare timestamps without a unit.
- **IDs as strings** if they may exceed 2⁵³ (JavaScript cannot represent larger integers exactly) or if you may switch to UUIDs.
- **Money as integers** of the smallest unit (`1999` cents) or decimal strings, never floats.
- **Envelopes:** return the object directly for single resources; for lists, return an object with metadata so you can add fields later without breaking clients:

```json
{
  "items": [{"id": "u_1", "name": "Asha"}, {"id": "u_2", "name": "Ravi"}],
  "next_cursor": "eyJpZCI6ICJ1XzIifQ",
  "total": 1342
}
```

Returning a bare array `[...]` from a list endpoint cannot be extended later without breaking clients.

#### Pagination

Never return unbounded lists. Three styles:

| Style | Request | Pros | Cons |
|---|---|---|---|
| **Offset/limit** | `?limit=20&offset=40` | simple, jump to any page | slow on huge tables; rows shift when data changes (duplicates or gaps) |
| **Page number** | `?page=3&page_size=20` | familiar | same as offset |
| **Cursor (keyset)** | `?limit=20&cursor=abc` | fast, stable under inserts | cannot jump to page 7; cursor is opaque |

**Cursor pagination** uses the last item's sort key (for example `created_at` + `id`) encoded into an opaque token. The query becomes `WHERE (created_at, id) < (:c, :i) ORDER BY created_at DESC, id DESC LIMIT 20`, which uses an index and does not scan skipped rows. Prefer it for large or fast-changing collections.

#### Filtering, sorting, field selection

```
GET /orders?status=shipped&created_after=2026-11-01&sort=-created_at&fields=id,total
```

A leading `-` for descending sort is a common convention. Validate and whitelist sortable fields so users cannot sort by (or probe) arbitrary columns.

#### Errors: one consistent shape

Clients need machine-readable errors. A widely used standard is **RFC 9457 "Problem Details"** (`application/problem+json`):

```json
{
  "type": "https://api.example.com/errors/validation",
  "title": "Validation failed",
  "status": 422,
  "detail": "quantity must be at least 1",
  "instance": "/orders",
  "errors": [{"field": "quantity", "message": "must be >= 1"}]
}
```

Whatever shape you choose, keep it the same for every error, include a stable machine code, a human message, and a request id for support. Never leak stack traces or internal details to clients.

#### Versioning

Once clients depend on your contract, you cannot casually change it.

| Strategy | Example | Notes |
|---|---|---|
| **URL path** | `/v1/users` | most common, easiest to route and cache |
| **Header** | `Accept: application/vnd.example.v2+json` | cleaner URLs, harder to test in a browser |
| **Date-based header** | `API-Version: 2026-11-01` | used by some providers, allows small stepwise changes |

**Backward-compatible changes** (safe, no new version): adding a new endpoint, adding an optional field to a request, adding a field to a response (clients must ignore unknown fields). **Breaking changes** (need a new version): removing or renaming a field, changing a type or meaning, making an optional field required, changing error codes. Deprecate with notice (`Deprecation` and `Sunset` headers, documentation, a migration window).

#### Idempotency in design

- `GET`, `PUT`, `DELETE` are naturally idempotent.
- For `POST` that must be safe to retry, accept an `Idempotency-Key` header. Server logic: look up the key; if seen, return the stored response; if not, process, store the response under the key (with an expiry), and return it. Make the lookup-and-claim atomic (a unique constraint or an atomic `SET NX` in Redis) so two concurrent retries cannot both run.

#### Authentication and authorization (overview; implementation in Chapter 13)

- **Authentication:** who are you? Mechanisms: API key in a header, bearer token (JWT or opaque), OAuth 2.0 access token, mutual TLS.
- **Authorization:** what may you do? Roles, scopes, per-resource ownership checks.
- Always: HTTPS, least privilege, short-lived tokens, rotate keys, never log secrets.

#### Rate limiting and quotas

Return `429` with `Retry-After` and informative headers (`X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset` are common). Algorithms: fixed window, sliding window, **token bucket** (allows bursts, refills steadily). Limits are per key, per user, per IP, or per endpoint (Chapter 21).

#### Documentation: OpenAPI

An **OpenAPI** document (formerly Swagger) is a machine-readable description of an API: paths, methods, parameters, schemas, responses, auth. Tools generate interactive docs, client SDKs and tests from it. **FastAPI generates it automatically** from your code and type hints and serves it at `/openapi.json`, with interactive UIs at `/docs` (Swagger UI) and `/redoc`. This is a major reason FastAPI is popular: documentation cannot drift from the code.

### In code: a REST design as a table before any code

Design on paper first. A small notes API:

```text
Resource: note {id, title, body, tags[], created_at, updated_at}

POST   /v1/notes                 create            201 + Location
GET    /v1/notes?tag=ai&limit=20&cursor=...        200 {items, next_cursor}
GET    /v1/notes/{id}            read              200 | 404
PATCH  /v1/notes/{id}            partial update    200 | 404 | 422
PUT    /v1/notes/{id}            replace           200 | 404 | 422
DELETE /v1/notes/{id}            delete            204 | 404
POST   /v1/notes/{id}/summarize  run an LLM action 200 {summary}   (an action sub-resource)
```

Errors: all `4xx`/`5xx` use the problem-details shape. Auth: `Authorization: Bearer <token>`. Idempotency: `POST /v1/notes` accepts `Idempotency-Key`.

### Mistakes and traps

- **Verbs in URLs and everything POST.**
- **Returning bare arrays**, then needing pagination metadata.
- **Offset pagination on huge, changing tables.**
- **Inconsistent error shapes** between endpoints.
- **Breaking changes without a version.**
- **Floats for money, local-time strings, unbounded lists.**
- **Exposing database ids and internals** as your public contract (leaks structure, makes migrations painful).
- **Making a "REST" API stateful** (server-side sessions that only one server knows), then failing to scale.

### Check yourself

1. Why are URLs nouns, and where does the verb go?
2. Choose offset or cursor pagination for a 50-million-row feed. Why?
3. What changes are backward compatible? Which are breaking?
4. How would you make `POST /payments` safe to retry?
5. What does `PATCH` do that `PUT` does not?
6. Why does FastAPI's automatic OpenAPI matter?

### Recap

- Model **resources**; use standard methods and status codes; keep shapes and errors consistent.
- Paginate (prefer cursors for large data), version with care, make retries safe with idempotency keys.
- Document with OpenAPI; let the framework generate it.

---

## Chapter 5: Data formats and other API styles: JSON, GraphQL, gRPC, WebSockets, SSE, webhooks

### In plain words

REST over JSON is the default, but it is not the only way programs talk. The right style depends on **who is talking and how**:

- Asking and getting one answer: **REST/JSON**.
- Asking for exactly the fields you want, from many sources, in one request: **GraphQL**.
- Two internal services that need to be very fast and strictly typed: **gRPC**.
- A chat where either side can speak at any time: **WebSocket**.
- A server pushing a stream of updates, like an LLM typing a reply token by token: **Server-Sent Events**.
- "Call me when it is done": **webhook**.

### How it really works

#### JSON: the common language

**JSON** (JavaScript Object Notation) has six value types: object `{}`, array `[]`, string, number, `true`/`false`, `null`. It is text, human-readable, and understood by every language.

```python
import json

obj = {"name": "Asha", "scores": [9, 8.5], "active": True, "nickname": None}
text = json.dumps(obj)                  # Python -> JSON text: '{"name": "Asha", "scores": [9, 8.5], "active": true, "nickname": null}'
back = json.loads(text)                 # JSON text -> Python
assert back == obj
```

Mapping: `dict`↔object, `list`↔array, `str`↔string, `int`/`float`↔number, `True`/`False`↔`true`/`false`, `None`↔`null`. Things JSON **cannot** represent: dates, `bytes`, `set`, `Decimal`, NaN/Infinity (not valid JSON), comments. You must encode those (dates to ISO strings, bytes to base64).

**Pitfalls.** Big integers lose precision in JavaScript clients; `json.dumps` raises `TypeError` on non-serializable types; keys are always strings; duplicate keys are ambiguous; floats like `0.1 + 0.2` are not exact. For streaming many records, use **JSON Lines (NDJSON)**: one JSON object per line, easy to stream and append.

**Binary alternatives:** MessagePack and Protocol Buffers are smaller and faster but not human-readable.

**Schemas.** A **JSON Schema** describes valid JSON (types, required fields, ranges). OpenAPI uses it. Pydantic generates it from Python classes (Chapter 12), and LLM structured-output features accept it (Chapter 20).

#### GraphQL

One endpoint (`POST /graphql`). The client sends a **query** naming exactly the fields wanted; the server returns exactly that shape.

```graphql
query {
  user(id: 42) { name  orders(last: 3) { id total } }
}
```

| Pros | Cons |
|---|---|
| no over-fetching or under-fetching; one round trip for nested data | harder caching (everything is a POST to one URL) |
| strongly typed schema, introspection | easy to write expensive queries (needs depth/complexity limits) |
| great for varied front-ends | the N+1 problem on the server unless you batch (DataLoader) |

Use it when many different clients need flexible views of connected data. For AI backends, REST plus streaming is usually enough.

#### gRPC

Defined with **Protocol Buffers**: you write a `.proto` file describing messages and services, and code is generated for each language. It runs over **HTTP/2** with a compact binary format, and supports four call types: unary (one request, one response), server streaming, client streaming and bidirectional streaming.

| Pros | Cons |
|---|---|
| fast, small messages, strict contracts, streaming | not readable by eye; browsers need a proxy (gRPC-Web) |
| code generation in many languages | more tooling; harder to debug with curl |

Typical use: internal service-to-service calls and ML model serving (for example, inference servers expose gRPC alongside REST).

#### WebSockets

Starts as an HTTP request with `Upgrade: websocket`; the server answers `101 Switching Protocols`; from then on the TCP connection carries **full-duplex message frames**: either side can send at any time with low overhead.

Use for: chat, collaborative editing, live dashboards, voice or real-time agents. Costs: connections are long-lived and **stateful**, so scaling means handling many open connections and sticky routing or a pub/sub backplane; proxies need configuration for upgrades and idle timeouts; you reimplement reconnection, heartbeats and message framing.

#### Server-Sent Events (SSE)

A plain HTTP response that **never ends** until the server is done. `Content-Type: text/event-stream`. The server sends text blocks separated by a blank line:

```
event: token
data: {"text": "Hel"}

event: token
data: {"text": "lo"}

event: done
data: [DONE]

```

Fields: `data` (the payload; multiple `data:` lines join with newlines), `event` (a type name), `id` (for resuming: the browser sends `Last-Event-ID` on reconnect), `retry` (reconnect delay), and lines starting with `:` are **comments** (used as keep-alive pings).

| | SSE | WebSocket |
|---|---|---|
| Direction | server to client only | both ways |
| Transport | ordinary HTTP (works with proxies, auth headers, HTTP/2) | upgraded connection |
| Reconnect | automatic in browsers (`EventSource`) | you build it |
| Best for | **LLM token streaming**, notifications, logs | chat with client-to-server traffic, games |

LLM providers stream with SSE (usually via `POST`, so you use a fetch-based client rather than the browser's `EventSource`, which only supports GET). This is the pattern you will use most in AI engineering; Chapter 17 builds it.

#### Webhooks

Normally the client asks (**polling**). A **webhook** inverts it: you give the provider a URL, and *they* send an HTTP `POST` to you when an event happens ("payment succeeded", "batch job finished", "message received").

```
You  --- register https://yourapp.com/hooks/stripe --->  Provider
...time passes...
Provider --- POST /hooks/stripe  {"event": "job.completed", "id": "j_9"} ---> Your server
Your server --- 200 OK (quickly!) --->  Provider
```

Rules for receiving webhooks safely:

1. **Verify the signature.** The provider signs the body with a shared secret (HMAC-SHA256) and sends it in a header; you recompute and compare with a constant-time function. Without this, anyone can forge events.
2. **Respond fast** (a `2xx` within seconds) and process the work in the background; providers retry on slow or failed responses.
3. **Be idempotent.** Providers deliver **at least once**, so you will see duplicates; dedupe on the event id.
4. **Check timestamps** to defeat replay attacks.

```python
import hashlib
import hmac

def verify_signature(secret: bytes, body: bytes, signature_hex: str) -> bool:
    expected = hmac.new(secret, body, hashlib.sha256).hexdigest()
    return hmac.compare_digest(expected, signature_hex)       # constant-time comparison

secret = b"whsec_demo"
body = b'{"event": "job.completed"}'
good = hmac.new(secret, body, hashlib.sha256).hexdigest()
assert verify_signature(secret, body, good) is True
assert verify_signature(secret, body, "0" * 64) is False
```

#### Choosing a style

| Need | Choose |
|---|---|
| Standard request/response, public API | REST + JSON |
| Token-by-token LLM output to a browser | SSE (or WebSocket if two-way) |
| Real-time two-way (chat, voice agents) | WebSocket |
| Internal high-throughput microservices | gRPC |
| Many clients with different data needs | GraphQL |
| Long-running job finished | webhook (plus polling as fallback) |
| Batch of records over a stream | JSON Lines |

### Mistakes and traps

- **Using `json.dumps` on datetimes or Decimals** without a converter.
- **Reaching for WebSockets when SSE is enough.** Simpler is better for one-way streams.
- **Forgetting that SSE and WebSocket connections hold resources** (file descriptors, memory) for their whole life.
- **Not verifying webhook signatures**, or comparing them with `==` (timing attack).
- **Doing slow work inside the webhook handler**, causing provider timeouts and duplicate deliveries.
- **GraphQL without query cost limits.**

### Check yourself

1. Which Python values cannot go into JSON directly, and how do you encode them?
2. What is the difference between SSE and WebSocket, and why do LLM APIs use SSE?
3. How does a webhook receiver confirm a request really came from the provider?
4. Why must webhook handlers be idempotent?
5. When would you pick gRPC over REST?

### Recap

- JSON is the default format; know what it cannot hold; use JSON Lines for streams.
- Match the style to the interaction: request/response, one-way stream, two-way, push-on-event, internal RPC.
- SSE for LLM streaming; webhooks for completion callbacks (verified, fast, idempotent).

---

# Part II. Using APIs from Python

---

## Chapter 6: Calling APIs with `requests` and `httpx`

### In plain words

Python has a standard library way to call a web API (`urllib`), but it is clumsy. Two friendlier libraries dominate:

- **`requests`**: the classic. Simple, synchronous, everywhere. It blocks while waiting for the network.
- **`httpx`**: the modern one. Almost the same interface as `requests`, but it also has an **async** version, supports HTTP/2, has stricter and safer defaults (a 5-second default timeout), and is what the OpenAI and Anthropic Python SDKs use internally.

Think of an HTTP client as a **phone**. A bare `requests.get(...)` is like dialing from scratch for every sentence. A **session/client** keeps the line open and remembers your settings (base URL, auth header, timeouts), so every later call is faster and shorter.

### How it really works

#### The three things every call needs

1. **A timeout.** Without one, a stalled server can hang your program forever. `requests` has **no default timeout**; always pass one. `httpx` defaults to 5 seconds, which is often too short for LLM calls.
2. **Status checking.** A `404` or `500` response is **not** a Python exception by default. You must check it (`raise_for_status()`).
3. **Proper parsing.** `.json()` raises if the body is not valid JSON (for example an HTML error page from a proxy).

#### `requests` essentials

```python
import requests

# 1. A one-off GET with query parameters (never build the URL by string concatenation).
r = requests.get(
    "https://httpbin.org/get",
    params={"q": "python apis", "page": 2},        # encoded safely: ?q=python+apis&page=2
    headers={"Accept": "application/json"},
    timeout=10,                                     # seconds; ALWAYS set this
)
r.raise_for_status()                                # raises requests.HTTPError for 4xx/5xx
print(r.status_code, r.url)
data = r.json()

# 2. POST with a JSON body: json= serializes and sets Content-Type for you.
r = requests.post("https://httpbin.org/post", json={"name": "Asha"}, timeout=10)
print(r.json()["json"])                             # {'name': 'Asha'}

# 3. Form data and file upload.
r = requests.post("https://httpbin.org/post", data={"a": "1"}, timeout=10)        # form-encoded
with open("report.pdf", "rb") as fh:
    r = requests.post("https://httpbin.org/post", files={"file": fh}, timeout=30)  # multipart
```

**`requests.Session`: reuse the connection and share settings.**

```python
import requests

session = requests.Session()
session.headers.update({"Authorization": "Bearer sk-demo", "User-Agent": "my-app/1.0"})

for page in range(1, 4):
    r = session.get("https://api.example.com/items", params={"page": page}, timeout=10)
    r.raise_for_status()
    # the TCP+TLS connection to api.example.com is reused between iterations (keep-alive)
```

The timeout in `requests` is a single number applied to **connect** and to each **read** separately, not to the whole request. A server that trickles one byte every few seconds never trips a read timeout; to bound total time you need extra logic. `timeout=(3.05, 27)` sets connect and read separately.

#### `httpx`: the same, with more control

```python
import httpx

# One-off call
r = httpx.get("https://httpbin.org/get", params={"q": "x"}, timeout=10.0)
r.raise_for_status()                                # raises httpx.HTTPStatusError

# A reusable client (the recommended way)
timeout = httpx.Timeout(connect=5.0, read=60.0, write=10.0, pool=5.0)
limits = httpx.Limits(max_connections=20, max_keepalive_connections=10)

with httpx.Client(
    base_url="https://api.example.com",             # relative paths are joined to this
    headers={"Authorization": "Bearer sk-demo"},
    timeout=timeout,
    limits=limits,
    http2=False,                                    # True needs: pip install "httpx[http2]"
) as client:
    r = client.get("/items", params={"page": 1})
    r.raise_for_status()
    items = r.json()
```

The four `httpx` timeouts are precise: **connect** (establish the TCP/TLS connection), **read** (wait for the next chunk of response), **write** (send the request), **pool** (wait to borrow a connection from the pool). For an LLM call that may take 30 s before the first byte, set `read` high (60 to 120 s) but keep `connect` low (5 s) so dead hosts fail fast.

**`requests` vs `httpx` at a glance**

| | `requests` | `httpx` |
|---|---|---|
| Sync | yes | yes (`httpx.Client`) |
| Async | no | yes (`httpx.AsyncClient`) |
| HTTP/2 | no | yes (optional) |
| Default timeout | none (infinite) | 5 s |
| Redirects followed by default | yes | **no** (set `follow_redirects=True`) |
| Streaming responses | `stream=True` | `client.stream(...)` context manager |
| Used by | countless scripts | OpenAI / Anthropic SDKs, FastAPI's test client |

For new code, prefer `httpx`: you can write sync now and move to async later without learning a new library.

#### Reading the response

```python
r.status_code        # 200
r.ok                 # requests: True if < 400. httpx: use r.is_success (2xx)
r.headers            # case-insensitive dict
r.text               # body decoded as text (encoding guessed from headers)
r.content            # raw bytes
r.json()             # parsed JSON (raises on invalid JSON)
r.elapsed            # time between sending and finishing headers
r.cookies            # cookies set by the server
```

#### Authentication styles

```python
# 1. Bearer token (most APIs, including LLM providers)
headers = {"Authorization": f"Bearer {token}"}

# 2. API key in a custom header (some providers)
headers = {"x-api-key": key}

# 3. HTTP Basic (username + password; base64, NOT encryption: HTTPS is required)
r = requests.get(url, auth=("user", "pass"), timeout=10)

# 4. API key in the query string (avoid: URLs are logged)
params = {"api_key": key}
```

**Never hardcode secrets.** Read them from the environment:

```python
import os

API_KEY = os.environ["OPENAI_API_KEY"]            # KeyError if missing: good, fail loudly
# Local development: keep a .env file out of git, load it with python-dotenv or pydantic-settings.
```

#### OAuth 2.0 in one page

OAuth 2.0 lets a user grant your app limited access to their account *without giving you their password*. The common flows:

- **Authorization Code (+ PKCE):** for apps acting for a human user (browser or mobile). The user logs in at the provider, who redirects back to your app with a short-lived **code**; your server exchanges the code for an **access token** (short-lived) and optionally a **refresh token** (long-lived).
- **Client Credentials:** for machine-to-machine calls. Your service sends its `client_id` and `client_secret` to the token endpoint and receives an access token.

```python
import httpx

def get_service_token(token_url: str, client_id: str, client_secret: str) -> str:
    r = httpx.post(
        token_url,
        data={"grant_type": "client_credentials", "client_id": client_id, "client_secret": client_secret},
        timeout=10.0,
    )
    r.raise_for_status()
    return r.json()["access_token"]                # then send: Authorization: Bearer <token>
```

Tokens expire; production clients cache the token and refresh it shortly before expiry.

#### Handling errors precisely

There are two families of failure:

1. **Transport errors:** the request never completed (DNS failure, connection refused, timeout, TLS error). Exceptions: `httpx.ConnectError`, `httpx.ReadTimeout`, `httpx.ConnectTimeout`, `requests.ConnectionError`, `requests.Timeout`.
2. **Status errors:** the server answered with 4xx or 5xx.

```python
import httpx

def fetch_json(client: httpx.Client, path: str) -> dict:
    try:
        r = client.get(path)
        r.raise_for_status()
        return r.json()
    except httpx.TimeoutException as exc:                        # connect/read/write/pool timeouts
        raise RuntimeError(f"timeout calling {path}") from exc
    except httpx.HTTPStatusError as exc:
        code = exc.response.status_code
        if code == 429:
            raise RuntimeError("rate limited; retry after " + exc.response.headers.get("retry-after", "?")) from exc
        raise RuntimeError(f"server said {code}: {exc.response.text[:200]}") from exc
    except httpx.RequestError as exc:                            # DNS, refused, TLS, etc.
        raise RuntimeError(f"network problem: {exc!r}") from exc
    except ValueError as exc:                                    # r.json() on a non-JSON body
        raise RuntimeError("response was not valid JSON") from exc
```

#### Retries with backoff

**Why retry:** transient failures (a brief overload, a dropped connection, a 503) usually succeed a moment later. **Why not retry blindly:** hammering a struggling server makes it worse, and retrying non-idempotent calls can duplicate effects.

**Exponential backoff with jitter:** wait `base * 2**attempt` seconds, plus randomness, so many clients do not all retry at the same instant (the "thundering herd").

```python
import random
import time

import httpx

RETRY_STATUS = {408, 429, 500, 502, 503, 504}

def request_with_retries(client: httpx.Client, method: str, url: str, *, max_attempts: int = 5, **kwargs) -> httpx.Response:
    for attempt in range(1, max_attempts + 1):
        try:
            r = client.request(method, url, **kwargs)
            if r.status_code not in RETRY_STATUS:
                return r                                          # success, or a non-retryable error
            retry_after = r.headers.get("retry-after")
            delay = float(retry_after) if retry_after and retry_after.isdigit() else None
        except (httpx.ConnectError, httpx.ReadTimeout, httpx.ConnectTimeout, httpx.RemoteProtocolError):
            delay = None
        if attempt == max_attempts:
            break
        if delay is None:
            delay = min(30.0, 0.5 * 2 ** (attempt - 1))           # 0.5, 1, 2, 4, ...
            delay *= random.uniform(0.5, 1.5)                     # jitter
        time.sleep(delay)
    raise RuntimeError(f"gave up after {max_attempts} attempts: {method} {url}")
```

Only use it for **idempotent** requests, or `POST`s that carry an idempotency key. The production-grade alternative is a library such as **tenacity** (decorators for retries with backoff) or the **built-in retry options of the SDK** you use (the OpenAI and Anthropic SDKs retry some errors automatically; know their defaults and set `max_retries` deliberately).

#### Streaming a large response (do not load it all in memory)

```python
import httpx

with httpx.Client(timeout=httpx.Timeout(10.0, read=60.0)) as client:
    with client.stream("GET", "https://httpbin.org/stream/5") as r:
        r.raise_for_status()
        for line in r.iter_lines():                    # one line at a time, as it arrives
            if line:
                print(line[:60])

    # Downloading a big file to disk in chunks
    with client.stream("GET", "https://example.com/big.zip") as r:
        with open("big.zip", "wb") as out:
            for chunk in r.iter_bytes(chunk_size=64 * 1024):
                out.write(chunk)
```

Without `stream`, the whole body is loaded into memory before you see it. For LLM token streaming you will use `client.stream("POST", ...)` and `iter_lines()` to read SSE (Chapter 19).

#### Pagination loops

```python
def iter_all_items(client: httpx.Client, path: str, page_size: int = 100):
    """Generator that follows cursor pagination and yields one item at a time."""
    cursor = None
    while True:
        params = {"limit": page_size}
        if cursor:
            params["cursor"] = cursor
        r = client.get(path, params=params)
        r.raise_for_status()
        payload = r.json()
        yield from payload["items"]
        cursor = payload.get("next_cursor")
        if not cursor:
            return
```

A generator keeps memory flat and lets the caller stop early.

#### Wrapping an API in your own client class

Do not scatter `httpx.get(...)` across a codebase. Put one API behind one class: it owns the base URL, auth, timeouts, retries and error translation, and gives the rest of your code **methods that speak your domain** (`client.create_note(...)`), which are also easy to fake in tests.

```python
import httpx

class NotesClient:
    def __init__(self, base_url: str, token: str, *, timeout: float = 10.0):
        self._client = httpx.Client(
            base_url=base_url,
            headers={"Authorization": f"Bearer {token}"},
            timeout=timeout,
        )

    def create_note(self, title: str, body: str) -> dict:
        r = self._client.post("/v1/notes", json={"title": title, "body": body})
        r.raise_for_status()
        return r.json()

    def get_note(self, note_id: str) -> dict | None:
        r = self._client.get(f"/v1/notes/{note_id}")
        if r.status_code == 404:
            return None
        r.raise_for_status()
        return r.json()

    def close(self) -> None:
        self._client.close()

    def __enter__(self):
        return self

    def __exit__(self, *exc):
        self.close()
```

### Mistakes and traps

- **Missing timeout** with `requests`. The single most common production hang.
- **Forgetting `raise_for_status()`**, then parsing an error page as data.
- **A new `requests.get` per call** in a loop: new handshake every time.
- **`verify=False`** to silence certificate errors.
- **String-building URLs** instead of using `params=`: breaks on spaces and special characters, and risks injection.
- **Reading a giant body into memory** instead of streaming.
- **Retrying everything**, including non-idempotent `POST`s, and retrying `4xx` errors.
- **Logging full request headers**, which leaks `Authorization`.
- **Reusing a client across threads/processes carelessly.** `requests.Session` is mostly fine across threads but not formally guaranteed; `httpx.Client` is thread-safe; never share a client across processes after a fork. Never share an `AsyncClient` across event loops.

### Check yourself

1. Why is there no safe default timeout in `requests`, and what do the four `httpx` timeouts mean?
2. What is the difference between a transport error and a status error? Give an exception for each.
3. Which statuses do you retry, which not, and why add jitter?
4. Why use a `Session` or `Client` instead of one-off calls?
5. How do you download a 2 GB file without 2 GB of RAM?
6. Where should secrets live, and where must they never appear?

### Recap

- Use `httpx` (or `requests`) with a **client object**, explicit **timeouts**, `raise_for_status()`, and error translation.
- Retry only transient, idempotent failures, with exponential backoff and jitter.
- Stream large responses; wrap each API in a client class.

---

## Chapter 7: Concurrency from first principles: blocking, threads, processes, the GIL

### In plain words

Imagine a **cook** in a kitchen with one stove. A recipe says: put water on to boil (wait 10 minutes), then chop vegetables, then add the pasta. A **blocking** cook stands and stares at the pot for 10 minutes, doing nothing. A smarter cook starts the water, chops vegetables **while it heats**, then returns. The cook is still one person doing one thing at a time, but no time is wasted waiting. That is **concurrency**: making progress on many tasks by not wasting time when one of them is waiting.

Now suppose the recipe also needs heavy chopping that takes real effort for an hour. A second cook (a second pair of hands) would actually halve the time. That is **parallelism**: truly doing two things at the same instant.

API work is almost entirely **waiting**: for DNS, for the network, for the server, for a model to generate. So the big win in API code is **concurrency of waiting**, and that is what `async` is for. Calling an LLM that takes 3 seconds, ten times in a row, takes 30 seconds when blocking. Ten at the same time takes about 3 seconds.

### How it really works

#### Two kinds of "slow"

| Kind | The CPU is... | Examples | What helps |
|---|---|---|---|
| **I/O-bound** | idle, waiting for something outside | HTTP calls, database queries, reading files, waiting for an LLM | **concurrency** (async or threads) |
| **CPU-bound** | busy computing | JSON of huge size, image processing, running a model locally, compression, tokenizing megabytes | **parallelism** (processes, native code, GPUs) |

Choosing the right tool depends entirely on which kind of slow you have. **Measure first.**

#### Blocking vs non-blocking

A **blocking** call does not return until it finishes. `time.sleep(2)`, `requests.get(...)`, `sock.recv(...)` all block the thread: the operating system parks it until the data arrives. Meanwhile, that thread can do nothing else.

A **non-blocking** call returns immediately, saying "not ready yet", and you come back later (or the system calls you back).

#### Four ways to do many things at once

| Model | What runs | Switches | Memory per task | Good for | Limit |
|---|---|---|---|---|---|
| **Sequential** | one task at a time | n/a | tiny | simple scripts | slow when waiting |
| **Threads** | many OS threads in one process | the OS preempts, any time | ~MBs of stack each | I/O-bound with blocking libraries; modest counts (tens to hundreds) | the GIL for CPU work; race conditions |
| **Processes** | many OS processes | the OS | large (a whole interpreter) | CPU-bound work in Python | startup cost, data must be copied between processes |
| **`asyncio`** | many *coroutines* on **one** thread | **cooperative**: a task yields at each `await` | ~KBs each | I/O-bound at large scale (thousands of connections) | one blocking call stalls everything; CPU work blocks the loop |

#### The GIL

CPython (the standard Python) has a **Global Interpreter Lock**: only **one thread executes Python bytecode at a time** within a process. Consequences:

- Threads **do not speed up CPU-bound Python code**; they take turns on one core.
- Threads **do help I/O-bound code**, because a thread waiting on the network releases the GIL, letting others run.
- To use several CPU cores for Python computation, use **multiple processes** (`multiprocessing`, `concurrent.futures.ProcessPoolExecutor`) or native libraries (NumPy, PyTorch) that release the GIL inside C/C++ code.
- Python 3.13 added an experimental **free-threaded** build without the GIL; it is not the default and library support is still maturing. Treat it as something to watch, not rely on.

#### Threads in practice

```python
import time
from concurrent.futures import ThreadPoolExecutor

import httpx

URLS = [f"https://httpbin.org/delay/1?i={i}" for i in range(10)]    # each takes ~1 s on the server

def fetch(url: str) -> int:
    with httpx.Client(timeout=10.0) as client:       # one client per call: simple, but wasteful
        return client.get(url).status_code

start = time.perf_counter()
for u in URLS:
    fetch(u)                                          # sequential
print(f"sequential: {time.perf_counter() - start:.1f}s")          # about 10 s

start = time.perf_counter()
with ThreadPoolExecutor(max_workers=10) as pool:      # up to 10 threads
    codes = list(pool.map(fetch, URLS))               # runs fetch concurrently, keeps input order
print(f"threaded:   {time.perf_counter() - start:.1f}s", codes)  # about 1 to 2 s
```

`ThreadPoolExecutor` is the easiest way to add concurrency to blocking code. `pool.map` returns results in input order. `pool.submit(fn, *args)` returns a **Future**; `as_completed(futures)` yields them as they finish.

**Thread safety.** When threads share mutable data, two threads can interleave operations and corrupt it (a **race condition**):

```python
import threading

counter = 0
lock = threading.Lock()

def add_many():
    global counter
    for _ in range(100_000):
        with lock:                    # without the lock, += is not atomic: read, add, write can interleave
            counter += 1

threads = [threading.Thread(target=add_many) for _ in range(4)]
for t in threads: t.start()
for t in threads: t.join()
assert counter == 400_000
```

Rules: prefer **not sharing** mutable state; pass data through `queue.Queue` (thread-safe); protect the rest with locks; keep critical sections short; avoid acquiring locks in different orders (**deadlock**).

#### Processes in practice

```python
from concurrent.futures import ProcessPoolExecutor

def heavy(n: int) -> int:                              # pure CPU work
    return sum(i * i for i in range(n))

if __name__ == "__main__":                             # required on Windows/macOS ("spawn" start method)
    with ProcessPoolExecutor() as pool:                # one worker per CPU core by default
        results = list(pool.map(heavy, [10_000_000] * 4))
    print(results)
```

Arguments and results are **pickled** (serialized) and sent between processes, so large data is expensive to pass, and not everything can be pickled (lambdas, open sockets). The `if __name__ == "__main__"` guard is mandatory where the start method is `spawn`, or each worker re-runs your script.

#### The event loop: the idea behind async

Threads put the OS in charge of switching. `asyncio` puts **your program** in charge. One thread runs a loop:

```
forever:
    pick a task that is ready to run
    run it until it reaches an `await` on something that is not ready
    (the task says: "wake me when this socket has data / this timer fires")
    go pick another ready task
```

The loop relies on the operating system's readiness notification (`epoll` on Linux, `kqueue` on macOS/BSD, IOCP on Windows): "tell me which of these 10,000 sockets have data". While your task awaits the network, the loop runs other tasks. One thread can therefore juggle thousands of connections, with none of the memory cost of thousands of threads and **no races on plain variables between awaits** (because switches only happen at `await`).

The price: **cooperation**. If one task runs a long computation or a blocking call without awaiting, *the whole loop freezes*, so every other request waits. This is the single most important async rule, and Chapter 14 shows it breaking real FastAPI apps.

#### Threads vs async: which one?

| Situation | Choose |
|---|---|
| A few concurrent calls in a script, using `requests` | `ThreadPoolExecutor` |
| Hundreds or thousands of concurrent network calls, streaming, many open connections | `asyncio` with an async client |
| CPU-heavy Python code | `ProcessPoolExecutor` (or native code, a GPU, a separate worker service) |
| A blocking library you cannot change inside an async app | run it in a thread: `asyncio.to_thread(...)` |
| A web server handling many users | an async framework (FastAPI), with blocking code kept out of the loop |

### In code: seeing the difference with sleeps (no network needed)

```python
import time
from concurrent.futures import ThreadPoolExecutor

def slow_io(i: int) -> int:
    time.sleep(1)                      # stands in for a network wait: releases the GIL
    return i

start = time.perf_counter()
with ThreadPoolExecutor(max_workers=5) as pool:
    results = list(pool.map(slow_io, range(5)))
elapsed = time.perf_counter() - start
assert results == [0, 1, 2, 3, 4]
assert elapsed < 2.0                   # five 1-second waits overlapped: about 1 s, not 5 s

def busy(n: int) -> int:               # CPU-bound: holds the GIL
    return sum(range(n))

start = time.perf_counter()
with ThreadPoolExecutor(max_workers=4) as pool:
    list(pool.map(busy, [20_000_000] * 4))
threaded = time.perf_counter() - start
# `threaded` is about the same as running the four calls one after another: threads do not parallelize CPU work.
```

### Mistakes and traps

- **Using threads to speed up CPU-bound Python**, then seeing no gain (the GIL).
- **Sharing mutable state between threads without protection.**
- **Creating thousands of threads.** Memory and scheduling overhead explode; use async or a bounded pool.
- **Forgetting `if __name__ == "__main__"`** with multiprocessing on Windows.
- **Passing huge objects to worker processes** (pickling cost dominates).
- **Assuming "concurrent" means "faster".** If the bottleneck is the remote service's rate limit or your own CPU, more concurrency does not help (or makes it worse).
- **Calling blocking code inside the async event loop** (Chapter 8 and 14).

### Check yourself

1. Define I/O-bound and CPU-bound. Give an LLM-related example of each.
2. What is the GIL, and what does it mean for threads doing HTTP calls vs threads doing math?
3. How does the event loop run thousands of connections on one thread?
4. What is the one rule you must never break in async code?
5. Which tool (threads, processes, async) fits: (a) 500 concurrent LLM calls, (b) resizing 10,000 images, (c) a few parallel `requests` calls in a script?

### Recap

- API work is mostly **waiting**; concurrency overlaps the waits.
- Threads: OS-scheduled, GIL limits CPU work, fine for blocking libraries. Processes: real CPU parallelism, costlier. Async: one thread, cooperative, best for many concurrent I/O tasks.
- The event loop switches only at `await`; never block it.

---

## Chapter 8: `asyncio` from the ground up

### In plain words

`async` and `await` are two keywords that let one thread juggle many waiting tasks. Picture a **single waiter in a restaurant** with ten tables. The waiter takes table 1's order, hands it to the kitchen, and **does not stand there waiting**: they walk to table 2, take that order, and so on. When the kitchen rings the bell for table 1, the waiter delivers it. One person serves everyone because almost all the time is spent waiting on the kitchen.

- `async def` marks a function that **can pause** (a *coroutine function*).
- `await` is the moment it says "I am waiting on something; go run someone else; wake me when it is ready."
- The **event loop** is the waiter, deciding who to serve next.

### How it really works

#### Coroutines are paused functions

Calling an `async def` function does **not run it**. It returns a **coroutine object**, a recipe waiting to be run.

```python
import asyncio

async def greet(name: str) -> str:
    await asyncio.sleep(1)                # non-blocking sleep: hands control back to the loop for 1 s
    return f"hello {name}"

coro = greet("Asha")                      # nothing ran yet; this is just a coroutine object
print(type(coro))                         # <class 'coroutine'>

result = asyncio.run(greet("Asha"))       # asyncio.run starts an event loop, runs it to completion
print(result)                             # hello Asha
coro.close()                              # (cleanup; a never-awaited coroutine triggers a warning)
```

**`asyncio.run(main())`** is the entry point: it creates an event loop, runs `main()` until it finishes, and closes the loop. Call it **once** at the top of a program, not inside other async code.

#### `await` means "suspend here until this is done"

```python
async def main():
    a = await fetch_a()      # pause main until fetch_a finishes; other tasks may run meanwhile
    b = await fetch_b()      # then start fetch_b: this is still SEQUENTIAL
    return a, b
```

Writing `await` twice in a row runs the two calls **one after another**. `await` does not make things concurrent by itself. To run them **at the same time**, you must create *tasks* or use `gather`.

#### Tasks: running coroutines concurrently

A **Task** wraps a coroutine and schedules it on the loop immediately. Tasks run concurrently with each other.

```python
import asyncio
import time

async def work(name: str, seconds: float) -> str:
    await asyncio.sleep(seconds)                      # simulates a network wait
    return f"{name} done after {seconds}s"

async def sequential():
    return [await work("A", 1), await work("B", 1), await work("C", 1)]     # 3 s

async def concurrent():
    t1 = asyncio.create_task(work("A", 1))            # starts running at the next opportunity
    t2 = asyncio.create_task(work("B", 1))
    t3 = asyncio.create_task(work("C", 1))
    return [await t1, await t2, await t3]             # about 1 s: all three waited together

async def main():
    s = time.perf_counter()
    await sequential()
    print(f"sequential {time.perf_counter() - s:.1f}s")        # ~3.0
    s = time.perf_counter()
    await concurrent()
    print(f"concurrent {time.perf_counter() - s:.1f}s")        # ~1.0

asyncio.run(main())
```

#### `asyncio.gather`: the everyday tool

`gather` runs many awaitables concurrently and returns their results **in the order given**.

```python
async def main():
    results = await asyncio.gather(work("A", 1), work("B", 2), work("C", 1))
    print(results)        # ['A done after 1s', 'B done after 2s', 'C done after 1s']; total about 2 s
```

Error behavior matters:

- By default, if one awaitable raises, `gather` re-raises the **first** exception to the caller, while the others **keep running** in the background (not cancelled).
- With `return_exceptions=True`, exceptions are returned as values in the result list, so you can inspect each outcome:

```python
async def might_fail(i: int) -> int:
    await asyncio.sleep(0.1)
    if i == 2:
        raise ValueError("bad item")
    return i

async def main():
    outcomes = await asyncio.gather(*(might_fail(i) for i in range(4)), return_exceptions=True)
    for i, o in enumerate(outcomes):
        print(i, "ERROR" if isinstance(o, Exception) else o)       # 0 0 / 1 1 / 2 ERROR / 3 3
```

#### TaskGroup: structured concurrency (Python 3.11+)

`asyncio.TaskGroup` is the safer modern alternative. Tasks started in the group are guaranteed to finish (or be cancelled) before the `async with` block exits. If one fails, the rest are **cancelled** and the errors are raised together as an `ExceptionGroup`.

```python
async def main():
    async with asyncio.TaskGroup() as tg:
        t1 = tg.create_task(work("A", 1))
        t2 = tg.create_task(work("B", 1))
    # leaving the block means both are done
    print(t1.result(), t2.result())
```

Structured concurrency prevents "orphan" tasks that outlive their scope. Prefer `TaskGroup` for new code when you want all-or-nothing behavior, and `gather(..., return_exceptions=True)` when you want to collect partial results.

#### Timeouts and cancellation

Cancellation is how async stops work. It is delivered as an `asyncio.CancelledError` raised at the task's current `await`.

```python
import asyncio

async def slow():
    try:
        await asyncio.sleep(10)
    except asyncio.CancelledError:
        print("cleaning up")             # release resources, then RE-RAISE
        raise

async def main():
    try:
        async with asyncio.timeout(1.0):               # Python 3.11+: cancels the body after 1 s
            await slow()
    except TimeoutError:
        print("timed out")

asyncio.run(main())                      # prints: cleaning up / timed out
```

`asyncio.timeout(seconds)` (3.11+) is a context manager; the older `asyncio.wait_for(coro, timeout)` still works. **Always re-raise `CancelledError`** after cleanup; swallowing it breaks timeouts and shutdown.

#### Controlling concurrency: semaphores and queues

Launching 10,000 tasks at once would open 10,000 connections and trip rate limits. A **semaphore** limits how many run at the same time.

```python
async def fetch_all(urls, limit=20):
    sem = asyncio.Semaphore(limit)                     # at most 20 inside the block at once

    async def one(url):
        async with sem:
            return await do_request(url)               # your async HTTP call

    return await asyncio.gather(*(one(u) for u in urls))
```

For a producer-consumer pipeline, use **`asyncio.Queue`** with a fixed number of worker tasks (a *worker pool*); a bounded queue (`maxsize=...`) provides **backpressure** so producers slow down when consumers are busy.

```python
async def worker(name: str, queue: asyncio.Queue, results: list):
    while True:
        item = await queue.get()
        try:
            await asyncio.sleep(0.1)                   # pretend to process
            results.append((name, item))
        finally:
            queue.task_done()

async def main():
    queue: asyncio.Queue = asyncio.Queue(maxsize=100)
    results: list = []
    workers = [asyncio.create_task(worker(f"w{i}", queue, results)) for i in range(5)]
    for item in range(20):
        await queue.put(item)                          # waits if the queue is full: backpressure
    await queue.join()                                 # wait until every item is processed
    for w in workers:
        w.cancel()                                     # shut the workers down
    await asyncio.gather(*workers, return_exceptions=True)
    print(len(results))                                # 20

asyncio.run(main())
```

#### Async iteration and async context managers

Two more async forms:

- `async with` for resources that need async setup/teardown (HTTP clients, DB sessions, locks).
- `async for` over an **async iterator or async generator**, which yields values over time. This is how LLM token streams are consumed.

```python
async def countdown(n: int):                           # async generator: contains await and yield
    while n > 0:
        await asyncio.sleep(0.1)
        yield n
        n -= 1

async def main():
    async for value in countdown(3):                   # consume values as they are produced
        print(value)                                   # 3, 2, 1

asyncio.run(main())
```

#### The golden rule and how to obey it

> **Never block the event loop.** Anything that takes time without an `await` freezes every other task.

| Blocking call (bad inside `async def`) | Do this instead |
|---|---|
| `time.sleep(2)` | `await asyncio.sleep(2)` |
| `requests.get(...)` | `await httpx.AsyncClient().get(...)` (or `aiohttp`) |
| a blocking database driver | an async driver (asyncpg, aiosqlite, SQLAlchemy async) |
| reading a big file synchronously | `aiofiles`, or `await asyncio.to_thread(path.read_bytes)` |
| CPU-heavy work (parsing, hashing, model inference) | `await asyncio.to_thread(fn, ...)` (if it releases the GIL) or a process pool / separate worker |
| any library without async support | `await asyncio.to_thread(blocking_fn, *args)` |

`asyncio.to_thread` (3.9+) runs a function in a worker thread and lets you `await` its result, so the loop keeps serving others.

```python
import asyncio
import time

def blocking_job() -> str:
    time.sleep(1)                                      # imagine a legacy blocking library
    return "done"

async def heartbeat():
    for _ in range(3):
        print("tick")
        await asyncio.sleep(0.3)

async def main():
    await asyncio.gather(
        asyncio.to_thread(blocking_job),               # runs in a thread; the loop stays responsive
        heartbeat(),                                   # keeps ticking meanwhile
    )

asyncio.run(main())
```

If you replaced `to_thread` with a direct `blocking_job()` call, `tick` would print once, then nothing for a second: the loop was frozen.

#### Synchronization primitives (rarely needed, but know them)

`asyncio.Lock` (mutual exclusion across awaits), `asyncio.Event` (one task signals many), `asyncio.Semaphore`, `asyncio.Queue`. Because tasks switch only at `await`, code between awaits is already atomic with respect to other tasks, so you need a lock only when a critical section **contains an `await`** and another task could interleave.

#### Async in a notebook or an existing loop

Jupyter already runs an event loop, so `asyncio.run()` raises "event loop already running"; use top-level `await` there. In regular scripts, `asyncio.run(main())` once. Inside FastAPI you never call `asyncio.run`: the framework's server owns the loop and you only write `async def` handlers.

### Mistakes and traps

- **`await` in sequence thinking it is concurrent.** Use `gather`, `TaskGroup` or tasks.
- **Forgetting `await`.** `result = fetch()` gives a coroutine object (and a "coroutine was never awaited" warning), not a result.
- **Blocking calls in `async def`.** `time.sleep`, `requests`, heavy CPU. The loop freezes.
- **Unbounded concurrency.** 100,000 simultaneous requests. Use a semaphore or a queue.
- **Fire-and-forget tasks without a reference.** The loop keeps only a weak reference; an un-referenced task can be garbage-collected mid-run. Keep tasks in a set, or use a `TaskGroup`.
- **Swallowing `CancelledError`** with a bare `except:` or `except Exception` (in 3.8+ `CancelledError` derives from `BaseException`, so `except Exception` is safe, but a bare `except:` is not).
- **Calling `asyncio.run` inside a running loop.**
- **Sharing an async client across different event loops** (common in tests with multiple `asyncio.run` calls).
- **Thinking async makes CPU work faster.** It does not; it is single-threaded.

### Check yourself

1. What does calling an `async def` function return, and what makes it actually run?
2. Why is `await a(); await b()` not concurrent, and how do you make them concurrent?
3. Compare `gather(return_exceptions=True)` and `TaskGroup`.
4. How do you cancel a task safely, and what must a task do on `CancelledError`?
5. What happens if you call `time.sleep(5)` inside an `async def` handler on a busy server?
6. How do you cap concurrency at 20 for 10,000 requests?

### Recap

- `async def` creates coroutines; `await` yields control; the **event loop** runs ready tasks on one thread.
- Concurrency comes from **tasks** (`create_task`, `gather`, `TaskGroup`), not from `await` alone.
- Control it with timeouts, semaphores and bounded queues; clean up on cancellation.
- Never block the loop: use async libraries or `asyncio.to_thread`.

---

## Chapter 9: Async HTTP in practice: many requests, limits, timeouts, retries

### In plain words

This chapter puts Chapters 6 to 8 together: calling many APIs at once, politely and reliably. A good async client is like a **well-run call center**: it has a fixed number of phone lines (connection limits), a maximum number of agents on calls (a semaphore), a rule for how long to hold (timeouts), and a policy for redialing (retries with backoff).

### How it really works

#### The async client

`httpx.AsyncClient` mirrors `httpx.Client`; every network method is a coroutine you `await`. **Create one client and reuse it for many requests** (connection pooling). Creating a client per request throws away the pool and re-does TCP/TLS each time.

```python
import asyncio

import httpx

async def main():
    async with httpx.AsyncClient(base_url="https://httpbin.org", timeout=10.0) as client:
        r = await client.get("/get", params={"q": "async"})
        r.raise_for_status()
        print(r.json()["args"])                        # {'q': 'async'}

asyncio.run(main())
```

#### Many requests at once

```python
import asyncio

import httpx

async def fetch_status(client: httpx.AsyncClient, url: str) -> tuple[str, int | str]:
    try:
        r = await client.get(url)
        return url, r.status_code
    except httpx.HTTPError as exc:                     # base class of httpx request/status errors
        return url, type(exc).__name__

async def main(urls: list[str], concurrency: int = 10):
    sem = asyncio.Semaphore(concurrency)
    limits = httpx.Limits(max_connections=concurrency, max_keepalive_connections=concurrency)

    async with httpx.AsyncClient(timeout=10.0, limits=limits) as client:
        async def bounded(url: str):
            async with sem:
                return await fetch_status(client, url)

        results = await asyncio.gather(*(bounded(u) for u in urls))
    return results

urls = [f"https://httpbin.org/status/{code}" for code in (200, 404, 500, 200)]
print(asyncio.run(main(urls)))
```

**Two limits, two jobs.** The `Semaphore` limits how many *tasks* run your logic at once; `httpx.Limits(max_connections=...)` limits connections in the pool. If the pool is smaller than the number of concurrent tasks, extra tasks wait for a connection and can hit the **pool timeout**. Keep them aligned.

#### Async retries with backoff

```python
import asyncio
import random

import httpx

RETRY_STATUS = {408, 429, 500, 502, 503, 504}

async def get_with_retries(client: httpx.AsyncClient, url: str, *, attempts: int = 5, **kwargs) -> httpx.Response:
    for attempt in range(1, attempts + 1):
        delay = None
        try:
            r = await client.get(url, **kwargs)
            if r.status_code not in RETRY_STATUS:
                return r
            ra = r.headers.get("retry-after")
            if ra and ra.isdigit():
                delay = float(ra)
        except (httpx.ConnectError, httpx.ReadTimeout, httpx.ConnectTimeout, httpx.RemoteProtocolError):
            pass
        if attempt == attempts:
            raise RuntimeError(f"giving up on {url} after {attempts} attempts")
        await asyncio.sleep(delay if delay is not None else min(30.0, 0.5 * 2 ** (attempt - 1)) * random.uniform(0.5, 1.5))
    raise AssertionError("unreachable")
```

Note `await asyncio.sleep`, not `time.sleep`.

#### A total deadline

Per-phase timeouts do not bound the **whole** operation (retries multiply the time). Add an overall deadline:

```python
async def with_deadline(coro, seconds: float):
    try:
        async with asyncio.timeout(seconds):
            return await coro
    except TimeoutError:
        raise RuntimeError(f"operation exceeded {seconds}s")
```

A common production pattern: every incoming request gets a **time budget**, and each downstream call is given the *remaining* budget, so a slow dependency cannot hold your server hostage.

#### Rate limiting your own client

Providers limit requests per minute (RPM) and tokens per minute (TPM). If you exceed it you get `429`. A client-side **token bucket** smooths your sending:

```python
import asyncio
import time

class RateLimiter:
    """Allow at most `rate` calls per second, with bursts up to `capacity`."""
    def __init__(self, rate: float, capacity: int | None = None):
        self.rate = rate
        self.capacity = capacity or max(1, int(rate))
        self.tokens = float(self.capacity)
        self.updated = time.monotonic()
        self._lock = asyncio.Lock()

    async def acquire(self) -> None:
        while True:
            async with self._lock:
                now = time.monotonic()
                self.tokens = min(self.capacity, self.tokens + (now - self.updated) * self.rate)
                self.updated = now
                if self.tokens >= 1:
                    self.tokens -= 1
                    return
                wait = (1 - self.tokens) / self.rate
            await asyncio.sleep(wait)                  # sleep OUTSIDE the lock so others can proceed
```

Usage: `await limiter.acquire()` before each call. The lock is held only briefly, never across the sleep.

#### Streaming responses asynchronously

```python
async def stream_lines(client: httpx.AsyncClient, url: str):
    async with client.stream("GET", url) as r:
        r.raise_for_status()
        async for line in r.aiter_lines():             # one line at a time as it arrives
            yield line

async def main():
    async with httpx.AsyncClient(timeout=httpx.Timeout(10.0, read=60.0)) as client:
        async for line in stream_lines(client, "https://httpbin.org/stream/3"):
            print(line[:50])
```

This is the exact shape of reading an LLM's streamed output.

#### Running sync code from async and async code from sync

- Inside async, run blocking code with `await asyncio.to_thread(fn, ...)`.
- From plain sync code that must call async code, use `asyncio.run(coro)` at the **top level only**. Calling it from within an already-running loop fails; in that case structure your code so the whole path is async, or run the coroutine in a separate thread with its own loop.

#### `aiohttp`: the other async client

`aiohttp` is a mature async client **and** server library. Its API differs (`async with session.get(url) as resp: await resp.json()`), it needs explicit response handling, and it has no sync mode. Use `httpx` unless an existing codebase or a specific feature points to `aiohttp`; the concepts here transfer.

```python
import aiohttp

async def get_json(url: str) -> dict:
    timeout = aiohttp.ClientTimeout(total=10)
    async with aiohttp.ClientSession(timeout=timeout) as session:
        async with session.get(url) as resp:
            resp.raise_for_status()
            return await resp.json()
```

### In code: a complete, reusable async API client

```python
import asyncio
import random
from collections.abc import AsyncIterator
from typing import Any

import httpx

RETRY_STATUS = {408, 429, 500, 502, 503, 504}

class AsyncApiClient:
    """A small, reusable async client: base URL, auth, pooled connections, concurrency cap, retries."""

    def __init__(self, base_url: str, api_key: str, *, concurrency: int = 20, timeout: float = 30.0, max_retries: int = 4):
        self._client = httpx.AsyncClient(
            base_url=base_url,
            headers={"Authorization": f"Bearer {api_key}"},
            timeout=httpx.Timeout(timeout, connect=5.0),
            limits=httpx.Limits(max_connections=concurrency, max_keepalive_connections=concurrency),
        )
        self._sem = asyncio.Semaphore(concurrency)
        self._max_retries = max_retries

    async def request_json(self, method: str, path: str, **kwargs: Any) -> Any:
        async with self._sem:
            for attempt in range(1, self._max_retries + 1):
                retry_after = None
                try:
                    r = await self._client.request(method, path, **kwargs)
                    if r.status_code not in RETRY_STATUS:
                        r.raise_for_status()
                        return r.json()
                    ra = r.headers.get("retry-after")
                    retry_after = float(ra) if ra and ra.replace(".", "", 1).isdigit() else None
                except (httpx.ConnectError, httpx.ReadTimeout, httpx.ConnectTimeout, httpx.RemoteProtocolError):
                    pass
                if attempt == self._max_retries:
                    raise RuntimeError(f"{method} {path} failed after {attempt} attempts")
                backoff = retry_after if retry_after is not None else min(30.0, 0.5 * 2 ** (attempt - 1)) * random.uniform(0.5, 1.5)
                await asyncio.sleep(backoff)

    async def stream_lines(self, method: str, path: str, **kwargs: Any) -> AsyncIterator[str]:
        async with self._client.stream(method, path, **kwargs) as r:
            r.raise_for_status()
            async for line in r.aiter_lines():
                yield line

    async def aclose(self) -> None:
        await self._client.aclose()

    async def __aenter__(self):
        return self

    async def __aexit__(self, *exc) -> None:
        await self.aclose()

# async with AsyncApiClient("https://api.example.com", "sk-demo") as api:
#     items = await asyncio.gather(*(api.request_json("GET", f"/items/{i}") for i in range(100)))
```

### Mistakes and traps

- **A new `AsyncClient` per request.** No connection reuse; slow and resource-hungry.
- **Semaphore larger than the connection pool**, causing pool timeouts.
- **`time.sleep` in retry loops.** Freezes the loop. Use `await asyncio.sleep`.
- **Retries multiplying latency** with no total deadline.
- **Sleeping while holding a lock** in the rate limiter.
- **`gather` of thousands of coroutines at once** without a semaphore.
- **Not closing the client** (leaks sockets). Use `async with` or `aclose()`.
- **Reading the whole streamed body** by calling `.json()` or `.text` inside a `stream` block before iterating.

### Check yourself

1. Why reuse one `AsyncClient`? What do `Limits` and a `Semaphore` each control?
2. Write the shape of a retry loop with backoff, jitter and `Retry-After`.
3. How do you give a whole operation a deadline?
4. How does a token bucket allow bursts but cap the average rate?
5. How do you consume a streamed response without loading it entirely?

### Recap

- One long-lived `AsyncClient`, bounded concurrency, precise timeouts, retries with backoff, an overall deadline.
- Rate-limit your own client to match the provider's limits.
- Stream with `client.stream` and `aiter_lines`.

---

# Part III. Building APIs with FastAPI

---

## Chapter 10: WSGI, ASGI and servers: how a Python web app really runs

### In plain words

When you write `@app.get("/hello")` and run a command, something has to **listen on a port**, understand raw HTTP bytes, and call your function. That something is not your framework. It is a separate program, the **server**.

Think of a **theater**. The **web server** is the front-of-house staff: it opens the doors, checks tickets (parses HTTP), seats people, and handles the crowd. The **web framework** (FastAPI, Flask, Django) is the **stage show**: it decides what happens for each audience request. They need an agreed interface, a **protocol**, so any show can run in any theater. In Python that interface is **WSGI** (the old, synchronous one) or **ASGI** (the newer, async one).

### How it really works

#### The layers

```
Browser/Client
      |  HTTP bytes over TCP
      v
[ Reverse proxy: Nginx / cloud load balancer ]   (optional but common: TLS, buffering, routing)
      v
[ App server: Uvicorn / Gunicorn / Hypercorn ]   parses HTTP, manages sockets and workers
      v   (ASGI or WSGI interface)
[ Framework: FastAPI (built on Starlette) ]      routing, validation, dependency injection
      v
[ Your code: path operation functions ]
```

Each layer has one job. Mixing them up is a common source of confusion ("is Uvicorn FastAPI?" No: Uvicorn is the server, FastAPI is the framework).

#### WSGI: the synchronous standard

**WSGI** (Web Server Gateway Interface, PEP 3333, 2003) says: a web app is a **callable** `app(environ, start_response)`. The server calls it once per request, **in a thread or process**, and the app returns the body.

```python
def application(environ, start_response):
    body = b"Hello from WSGI"
    start_response("200 OK", [("Content-Type", "text/plain"), ("Content-Length", str(len(body)))])
    return [body]
```

Servers: **Gunicorn**, uWSGI, Waitress. Frameworks: **Flask**, **Django** (classic mode). One request occupies one worker thread/process from start to finish, so concurrency equals the number of workers times threads. A request that waits 3 s on an LLM holds a worker for 3 s.

Limitations: no native support for WebSockets, long-lived connections, or `async`. It is the "normal", simple model, still excellent for many workloads.

#### ASGI: the asynchronous standard

**ASGI** (Asynchronous Server Gateway Interface) generalizes WSGI to support async, WebSockets and streaming. An ASGI app is an **async callable** with three arguments:

```python
async def application(scope, receive, send):
    # scope:   dict describing the connection ("type": "http" | "websocket" | "lifespan", path, headers, ...)
    # receive: await receive() -> the next incoming message (request body chunk, websocket frame)
    # send:    await send({...}) -> send an outgoing message (response start, body chunk)
    if scope["type"] == "http":
        await send({"type": "http.response.start", "status": 200,
                    "headers": [(b"content-type", b"text/plain")]})
        await send({"type": "http.response.body", "body": b"Hello from ASGI"})
```

Run it with `uvicorn module:application` and `curl` it. That is the *entire* mechanism under every ASGI framework. Frameworks (Starlette, FastAPI, Django-ASGI, Quart) wrap this with routing, request objects and so on.

Key design: because `send` and `receive` are awaited, one server process can hold **thousands of open connections** on a single thread, switching at each `await` (Chapter 8). The `scope["type"]` of `"lifespan"` carries **startup and shutdown** events, which is how FastAPI runs code when the app starts and stops (Chapter 14).

**Middleware** is just an ASGI app that wraps another ASGI app: it receives `scope, receive, send`, can inspect or modify them, then calls the inner app. A stack of such wrappers forms the **middleware pipeline**.

#### The servers

| Server | Interface | Notes |
|---|---|---|
| **Uvicorn** | ASGI | fast, built on `uvloop` and `httptools` (when installed); the usual choice for FastAPI |
| **Hypercorn** | ASGI | supports HTTP/2 and HTTP/3 |
| **Daphne** | ASGI | Django Channels' server |
| **Gunicorn** | WSGI (can manage ASGI workers) | process manager: run `gunicorn -k uvicorn.workers.UvicornWorker` for multi-process production (or use `uvicorn --workers N`) |
| **Granian** | ASGI/WSGI | Rust-based newer option |

#### Why multiple workers?

One Uvicorn process = one event loop on one core (because of the GIL, Chapter 7). To use a 4-core machine, run **4 worker processes**, each with its own event loop and its own copy of your app in memory. A load balancer (or the OS, via a shared listening socket) distributes connections across them.

```bash
# Development: auto-reload, one process
uvicorn main:app --reload --port 8000

# FastAPI's own CLI (installs with fastapi[standard]): dev mode / production mode
fastapi dev main.py
fastapi run main.py --workers 4

# Production: several worker processes managed by Uvicorn
uvicorn main:app --host 0.0.0.0 --port 8000 --workers 4

# Production alternative: Gunicorn as the process manager (restarts crashed workers, graceful reloads)
gunicorn main:app -k uvicorn.workers.UvicornWorker -w 4 -b 0.0.0.0:8000
```

**Consequences of multiple processes** (important!):

- **No shared memory.** A Python `dict` in one worker is invisible to the others. In-memory caches, counters, rate limiters and WebSocket connection lists are **per process**. For shared state use Redis or a database.
- **Startup work runs once per worker.** Loading a 2 GB model in each of 4 workers uses 8 GB.
- **`--reload` is for development only.** It watches files and restarts; never in production.
- On Kubernetes, many teams run **one worker per container** and scale by adding containers, letting the orchestrator handle restarts and scaling.

#### Sync handlers inside an async server

ASGI servers can still run ordinary `def` handlers. FastAPI/Starlette runs a plain `def` endpoint in a **thread pool** (so it does not block the loop), whereas an `async def` endpoint runs **directly on the event loop**. Chapter 14 explains the consequences in depth; it is the most misunderstood part of FastAPI.

### In code: build and run a tiny ASGI app, by hand

```python
# save as asgi_demo.py ; run:  uvicorn asgi_demo:app --port 8000 ; then:  curl -i localhost:8000/hello
import json

async def app(scope, receive, send):
    if scope["type"] != "http":
        return
    path = scope["path"]
    method = scope["method"]

    # Read the request body (may arrive in several messages)
    body = b""
    while True:
        message = await receive()
        body += message.get("body", b"")
        if not message.get("more_body", False):
            break

    if path == "/hello" and method == "GET":
        payload, status = {"message": "hello"}, 200
    elif path == "/echo" and method == "POST":
        payload, status = {"you_sent": json.loads(body or b"null")}, 200
    else:
        payload, status = {"error": "not found"}, 404

    data = json.dumps(payload).encode()
    await send({"type": "http.response.start", "status": status,
                "headers": [(b"content-type", b"application/json"), (b"content-length", str(len(data)).encode())]})
    await send({"type": "http.response.body", "body": data})
```

Everything FastAPI does (routing, parsing, validation, serialization, docs) is built on this one idea.

### Mistakes and traps

- **Thinking FastAPI is the server.** You run `uvicorn` (or `fastapi run`), which loads your app.
- **Using `--reload` in production.**
- **Storing state in module-level variables** and expecting all workers to see it.
- **Loading heavy models at import time in every worker** without budgeting memory.
- **Putting Uvicorn directly on the internet with no proxy** for serious traffic: you usually want TLS termination, request size limits and slow-client protection in front.
- **Running a WSGI app (Flask) with an ASGI server or vice versa** without an adapter.
- **A proxy idle timeout shorter than your slowest request.** Align `proxy_read_timeout` (Nginx) and the server's keep-alive and timeout settings.

### Check yourself

1. What is the difference between a web server and a web framework?
2. Write the signature of a WSGI app and of an ASGI app. What does ASGI add?
3. Why can one Uvicorn process handle thousands of connections?
4. You run 4 workers; an in-memory dict counts requests. What goes wrong?
5. What does the ASGI `lifespan` scope type carry?

### Recap

- Stack: client, proxy, **server** (Uvicorn/Gunicorn), **framework** (FastAPI), your code.
- WSGI = sync, one request per worker. ASGI = async, WebSockets, streaming, lifespan.
- Scale across cores with multiple worker processes; remember state is per process.

---

## Chapter 11: FastAPI fundamentals

### In plain words

**FastAPI** is a Python web framework that turns **type hints into an API**. You write a normal function with typed parameters; FastAPI reads the types and automatically:

1. extracts each parameter from the right place in the request (path, query, body, header),
2. **validates** it and converts it to the declared type,
3. returns a clear `422` error if it is wrong,
4. **documents** it in an interactive page at `/docs`,
5. serializes your return value to JSON.

It is like a **bouncer who also writes the menu**: it checks every guest against the rules you declared, and the same rules are printed for customers to read. The speed comes from being built on **Starlette** (the ASGI toolkit) and **Pydantic** (the validation library, with a Rust core in v2).

### How it really works

#### Install and the first app

```bash
python -m venv .venv
.venv\Scripts\activate          # Windows PowerShell; on macOS/Linux: source .venv/bin/activate
pip install "fastapi[standard]"   # includes uvicorn, the fastapi CLI, httpx, python-multipart, jinja2 ...
```

```python
# main.py
from fastapi import FastAPI

app = FastAPI(title="Notes API", version="1.0.0")

@app.get("/")
async def root():
    return {"message": "hello"}

@app.get("/health")
def health():
    return {"status": "ok"}
```

Run it: `fastapi dev main.py` (or `uvicorn main:app --reload`). Visit `http://127.0.0.1:8000/docs` for Swagger UI, `/redoc` for ReDoc, `/openapi.json` for the raw OpenAPI document.

A function decorated with `@app.get(...)` is called a **path operation function** (the decorator is the **path operation**: method + path).

#### Where does each parameter come from?

FastAPI decides by the **declaration**:

| If the parameter is... | Source |
|---|---|
| named in the path `"/items/{item_id}"` | **path** |
| a simple type (`int`, `str`, `bool`, `float`) not in the path | **query string** |
| a Pydantic model | **JSON body** |
| declared with `Header(...)`, `Cookie(...)`, `Form(...)`, `File(...)`, `Body(...)`, `Query(...)`, `Path(...)` | that specific place |

```python
from typing import Annotated

from fastapi import FastAPI, Query, Path, Header
from pydantic import BaseModel, Field

app = FastAPI()

# Path parameter: required, converted to int. "/items/abc" gives 422 automatically.
@app.get("/items/{item_id}")
async def read_item(item_id: int):
    return {"item_id": item_id}

# Query parameters: from ?skip=0&limit=10 ; defaults make them optional.
@app.get("/items")
async def list_items(skip: int = 0, limit: int = 10, q: str | None = None):
    return {"skip": skip, "limit": limit, "q": q}

# Extra validation and documentation with Annotated (the modern, recommended style)
@app.get("/search")
async def search(
    q: Annotated[str, Query(min_length=2, max_length=50, description="search text")],
    page: Annotated[int, Query(ge=1, le=1000)] = 1,
):
    return {"q": q, "page": page}

@app.get("/users/{user_id}/posts/{post_id}")
async def get_post(
    user_id: Annotated[int, Path(ge=1)],
    post_id: Annotated[int, Path(ge=1)],
    x_request_id: Annotated[str | None, Header()] = None,       # header "X-Request-ID" (underscores map to hyphens)
):
    return {"user": user_id, "post": post_id, "request_id": x_request_id}
```

Rules worth remembering:

- A parameter **without a default is required**; with a default (or `| None = None`) it is optional.
- `bool` query values accept `true/false/1/0/yes/no/on/off`.
- Several values for one query key: `tags: Annotated[list[str], Query()] = []` handles `?tags=a&tags=b`.
- Path operations are matched **in the order declared**, so declare `/users/me` **before** `/users/{user_id}`.
- Use `Enum` for fixed choices: `class Status(str, Enum): new = "new"; done = "done"`, then `status: Status`.

#### Request bodies with Pydantic models

```python
from fastapi import FastAPI, status
from pydantic import BaseModel, Field

app = FastAPI()

class NoteCreate(BaseModel):
    title: str = Field(min_length=1, max_length=100)
    body: str = ""
    tags: list[str] = []

class Note(NoteCreate):
    id: int

NOTES: dict[int, Note] = {}
NEXT_ID = 1

@app.post("/v1/notes", response_model=Note, status_code=status.HTTP_201_CREATED)
async def create_note(payload: NoteCreate):
    global NEXT_ID
    note = Note(id=NEXT_ID, **payload.model_dump())
    NOTES[note.id] = note
    NEXT_ID += 1
    return note
```

If the JSON is wrong (missing `title`, wrong type), FastAPI never calls your function; it returns `422` with a precise list of problems:

```json
{"detail": [{"type": "missing", "loc": ["body", "title"], "msg": "Field required", "input": {...}}]}
```

`loc` tells you where the error is (`body`, then the field). This is the machine-readable error structure FastAPI uses by default.

#### Response models: control what leaves your API

`response_model=Note` (or a **return type annotation**) tells FastAPI to **filter and validate** the output. This is how you avoid leaking fields like password hashes.

```python
class UserIn(BaseModel):
    email: str
    password: str

class UserOut(BaseModel):
    id: int
    email: str                         # no password field here

@app.post("/users", response_model=UserOut, status_code=201)
async def create_user(user: UserIn):
    stored = {"id": 1, "email": user.email, "password_hash": "x"}   # internal record has extra fields
    return stored                       # FastAPI keeps only id and email in the response
```

With modern FastAPI you can also write the return type: `async def create_user(user: UserIn) -> UserOut:` (same effect, validated and documented).

**The input/output model pattern.** Use separate models: `NoteCreate` (what clients send), `NoteUpdate` (all fields optional), `NoteOut` (what you return, with `id`, timestamps). One shared model for everything leaks fields or forces clients to send server-controlled values.

#### Status codes and HTTP exceptions

```python
from fastapi import HTTPException

@app.get("/v1/notes/{note_id}", response_model=Note)
async def get_note(note_id: int):
    note = NOTES.get(note_id)
    if note is None:
        raise HTTPException(status_code=404, detail="Note not found")
    return note

@app.delete("/v1/notes/{note_id}", status_code=204)
async def delete_note(note_id: int):
    if NOTES.pop(note_id, None) is None:
        raise HTTPException(status_code=404, detail="Note not found")
    # return nothing: 204 has no body
```

`HTTPException` stops the function and produces the response `{"detail": "Note not found"}` with the status you chose; headers can be added with `headers={...}`.

#### Partial updates (PATCH)

```python
class NoteUpdate(BaseModel):
    title: str | None = Field(default=None, min_length=1, max_length=100)
    body: str | None = None
    tags: list[str] | None = None

@app.patch("/v1/notes/{note_id}", response_model=Note)
async def update_note(note_id: int, changes: NoteUpdate):
    note = NOTES.get(note_id)
    if note is None:
        raise HTTPException(404, "Note not found")
    data = changes.model_dump(exclude_unset=True)       # ONLY fields the client actually sent
    updated = note.model_copy(update=data)
    NOTES[note_id] = updated
    return updated
```

**`exclude_unset=True` is the key.** It distinguishes "client did not send `body`" (leave alone) from "client sent `body: null`" (clear it). Without it, every missing field would overwrite with `None`.

#### Form data and file uploads

```python
from fastapi import File, Form, UploadFile

@app.post("/upload")
async def upload(
    description: Annotated[str, Form()],
    file: UploadFile,                                    # a spooled file: memory first, then disk for large ones
):
    contents = await file.read()                         # async read; for huge files read in chunks
    return {"filename": file.filename, "content_type": file.content_type, "size": len(contents), "description": description}
```

Requires `python-multipart` (included in `fastapi[standard]`). Set size limits at the proxy and validate content type and size yourself; never trust `file.filename` as a path.

#### Organizing a project: routers

Do not put everything in `main.py`. A **router** groups related endpoints, and `include_router` mounts it with a prefix and tags.

```
app/
  main.py            # creates the app, includes routers, middleware, lifespan
  config.py          # settings
  deps.py            # shared dependencies
  models.py          # database models
  schemas.py         # Pydantic models (request/response)
  routers/
    notes.py
    users.py
  services/          # business logic, no HTTP knowledge
    notes_service.py
  tests/
```

```python
# routers/notes.py
from fastapi import APIRouter

router = APIRouter(prefix="/v1/notes", tags=["notes"])

@router.get("")
async def list_notes():
    return []

# main.py
from fastapi import FastAPI
from app.routers import notes

app = FastAPI()
app.include_router(notes.router)
```

**Layering.** Keep **HTTP concerns** (parsing, status codes) in routers, **business rules** in service functions, **data access** in repositories or ORM code. A service that does not import FastAPI is easy to test and reuse (a CLI or a queue worker can call it).

#### How a request flows through FastAPI

```
bytes -> Uvicorn -> ASGI app
   -> middleware stack (outermost first)
   -> router matches method + path
   -> dependencies resolved (each may itself have dependencies)
   -> path/query/header/body parsed and VALIDATED (Pydantic)   [error: 422, function never runs]
   -> your path operation function runs
   -> return value validated and serialized via response_model  -> JSON
   -> middleware stack (back out) -> response bytes
```

When a bug happens, ask "at which stage?": a 422 means validation; a 500 means your code or serialization; a 404 may be routing or your own raise; a CORS error may mean the response never got built.

### In code: a complete small API

```python
# main.py
from datetime import datetime, timezone
from typing import Annotated

from fastapi import FastAPI, HTTPException, Query, status
from pydantic import BaseModel, Field

app = FastAPI(title="Notes API", version="1.0.0")

class NoteCreate(BaseModel):
    title: str = Field(min_length=1, max_length=100)
    body: str = ""
    tags: list[str] = Field(default_factory=list)

class NoteUpdate(BaseModel):
    title: str | None = Field(default=None, min_length=1, max_length=100)
    body: str | None = None
    tags: list[str] | None = None

class Note(NoteCreate):
    id: int
    created_at: datetime

DB: dict[int, Note] = {}
_next = 1

@app.post("/v1/notes", response_model=Note, status_code=status.HTTP_201_CREATED)
async def create(payload: NoteCreate) -> Note:
    global _next
    note = Note(id=_next, created_at=datetime.now(timezone.utc), **payload.model_dump())
    DB[note.id] = note
    _next += 1
    return note

@app.get("/v1/notes", response_model=list[Note])
async def list_notes(
    tag: str | None = None,
    limit: Annotated[int, Query(ge=1, le=100)] = 20,
    offset: Annotated[int, Query(ge=0)] = 0,
) -> list[Note]:
    items = [n for n in DB.values() if tag is None or tag in n.tags]
    return items[offset: offset + limit]

@app.get("/v1/notes/{note_id}", response_model=Note)
async def read(note_id: int) -> Note:
    if note_id not in DB:
        raise HTTPException(status.HTTP_404_NOT_FOUND, "Note not found")
    return DB[note_id]

@app.patch("/v1/notes/{note_id}", response_model=Note)
async def patch(note_id: int, changes: NoteUpdate) -> Note:
    if note_id not in DB:
        raise HTTPException(status.HTTP_404_NOT_FOUND, "Note not found")
    DB[note_id] = DB[note_id].model_copy(update=changes.model_dump(exclude_unset=True))
    return DB[note_id]

@app.delete("/v1/notes/{note_id}", status_code=status.HTTP_204_NO_CONTENT)
async def remove(note_id: int) -> None:
    if DB.pop(note_id, None) is None:
        raise HTTPException(status.HTTP_404_NOT_FOUND, "Note not found")
```

Try it:

```bash
curl -X POST localhost:8000/v1/notes -H "Content-Type: application/json" -d '{"title": "first", "tags": ["ai"]}'
curl "localhost:8000/v1/notes?tag=ai&limit=5"
curl -X PATCH localhost:8000/v1/notes/1 -H "Content-Type: application/json" -d '{"body": "updated"}'
curl -i -X DELETE localhost:8000/v1/notes/1
```

### Mistakes and traps

- **A mutable default in a model** (`tags: list[str] = []`). Pydantic copies defaults safely, but use `Field(default_factory=list)` to be explicit and safe in plain classes.
- **One model for input and output**: leaks `id`, password hashes, internal fields.
- **Forgetting `exclude_unset=True` in PATCH**: overwrites fields with `None`.
- **Route order**: `/users/{user_id}` declared before `/users/me` swallows `me` (and returns 422 for `int`).
- **Doing database calls in `async def` with a blocking driver** (Chapter 14).
- **In-memory dict as the "database"** in a multi-worker deployment: each worker has different data.
- **Returning ORM objects** without a `response_model` / `from_attributes` (Chapter 12).
- **Everything in `main.py`**; no routers, no services.

### Check yourself

1. How does FastAPI decide whether a parameter comes from the path, the query or the body?
2. What happens, step by step, when a request has invalid JSON? Which status code, and does your function run?
3. Why separate `NoteCreate`, `NoteUpdate` and `Note`?
4. What does `exclude_unset=True` change in a PATCH handler?
5. Where would you find the OpenAPI document and the interactive docs?

### Recap

- Type hints drive parsing, validation, docs and serialization.
- Path, query, body, header, form and file parameters; response models filter output; routers organize code.
- Invalid input yields an automatic `422`; raise `HTTPException` for your own errors.

---

## Chapter 12: Pydantic v2 in depth

### In plain words

**Pydantic** is the library that checks data. Raw data from outside (JSON from a client, an LLM's output, environment variables) is untrusted: a number might arrive as a string, a field might be missing, a date might be malformed. Pydantic lets you describe the **shape you expect** as a Python class; then it either hands you a clean, correctly typed object or tells you exactly what is wrong.

It is like a **customs checkpoint** at a border: everything entering your program is inspected against a declared list, converted where reasonable ("42" becomes 42), and rejected otherwise, with a reason. After the checkpoint, the rest of your code can **trust the types**.

Pydantic matters doubly in AI engineering: you use it to validate API requests, to parse **structured output from LLMs** (Chapter 20), to define **tool schemas** (Chapter 20), and to manage **settings**.

### How it really works

#### Models

```python
from datetime import datetime
from pydantic import BaseModel, Field

class User(BaseModel):
    id: int
    name: str = Field(min_length=1, max_length=50)
    email: str
    age: int | None = Field(default=None, ge=0, le=150)
    created_at: datetime
    tags: list[str] = Field(default_factory=list)

u = User(id="7", name="Asha", email="a@x.com", created_at="2026-11-29T10:30:00Z")
print(u.id, type(u.id))                        # 7 <class 'int'>   ("7" was coerced to 7)
print(u.created_at.tzinfo)                      # UTC: the string was parsed into a datetime
print(u.model_dump())                           # a plain dict
print(u.model_dump_json())                      # a JSON string
```

#### Validation: lax vs strict, and errors

By default Pydantic is in **lax mode**: it converts compatible values (`"7"` to `7`, `"true"` to `True`, ISO strings to `datetime`). In **strict mode** it refuses conversions.

```python
from pydantic import ValidationError

try:
    User(id="not-a-number", name="", email="a@x.com", created_at="yesterday")
except ValidationError as exc:
    print(exc.error_count())                    # 3
    for err in exc.errors():
        print(err["loc"], err["type"], err["msg"])
    # ('id',) int_parsing Input should be a valid integer, ...
    # ('name',) string_too_short String should have at least 1 character
    # ('created_at',) datetime_from_date_parsing ...
```

`ValidationError` collects **all** errors, not just the first. `exc.errors()` is a list of dicts (`loc`, `type`, `msg`, `input`); `exc.json()` is JSON.

Per-model strictness: `model_config = ConfigDict(strict=True)`. Per-field: `Field(strict=True)`. Per-call: `User.model_validate(data, strict=True)`.

#### The four verbs you use constantly

| Task | Method |
|---|---|
| dict (or object) to model | `User.model_validate(data)` |
| JSON string/bytes to model | `User.model_validate_json(text)` |
| model to dict | `u.model_dump()` |
| model to JSON string | `u.model_dump_json()` |

`model_validate_json` parses and validates in one Rust pass, faster and stricter than `json.loads` then `model_validate`.

Useful `model_dump` options: `exclude_unset=True` (only fields set explicitly), `exclude_none=True`, `exclude_defaults=True`, `include={...}`/`exclude={...}`, `by_alias=True`, `mode="json"` (convert to JSON-safe types such as strings for datetimes).

#### Types and constraints

```python
from typing import Annotated, Literal
from uuid import UUID
from decimal import Decimal
from pydantic import (BaseModel, Field, EmailStr, HttpUrl, SecretStr, StringConstraints,
                      PositiveInt, conint)

class Example(BaseModel):
    kind: Literal["text", "image"]                               # only these exact values
    uid: UUID
    price: Decimal = Field(max_digits=10, decimal_places=2)
    homepage: HttpUrl
    # email: EmailStr                                            # needs: pip install "pydantic[email]"
    api_key: SecretStr                                           # repr and logs show **********
    quantity: PositiveInt                                        # > 0
    code: Annotated[str, StringConstraints(pattern=r"^[A-Z]{3}-\d{4}$", strip_whitespace=True)]
    temperature: Annotated[float, Field(ge=0.0, le=2.0)] = 1.0   # reusable constrained type via Annotated
```

Field options: `min_length`, `max_length`, `pattern`, `ge`/`gt`/`le`/`lt`, `multiple_of`, `default`, `default_factory`, `alias`, `description`, `examples`, `exclude`, `frozen`.

**Why `default_factory`?** `Field(default_factory=list)` creates a new list per instance (Pydantic also copies simple mutable defaults, but a factory is explicit and necessary for things like `datetime.now`).

#### Aliases: camelCase JSON, snake_case Python

```python
from pydantic import BaseModel, ConfigDict, Field
from pydantic.alias_generators import to_camel

class Payload(BaseModel):
    model_config = ConfigDict(alias_generator=to_camel, populate_by_name=True)
    first_name: str
    max_tokens: int = Field(default=256)

p = Payload.model_validate({"firstName": "Asha", "maxTokens": 100})
print(p.first_name)                                  # Asha
print(p.model_dump(by_alias=True))                   # {'firstName': 'Asha', 'maxTokens': 100}
```

In FastAPI, output aliases are used by default for response models (`response_model_by_alias=True`).

#### Custom validation

```python
from pydantic import BaseModel, field_validator, model_validator

class Signup(BaseModel):
    username: str
    password: str
    password2: str

    @field_validator("username")
    @classmethod
    def clean_username(cls, v: str) -> str:               # validates and may TRANSFORM a single field
        v = v.strip().lower()
        if not v.isidentifier():
            raise ValueError("username must be letters, digits and underscores")
        return v

    @model_validator(mode="after")
    def passwords_match(self) -> "Signup":                # cross-field check, after all fields are valid
        if self.password != self.password2:
            raise ValueError("passwords do not match")
        return self
```

Validator modes: `mode="before"` sees the raw input (use it to normalize messy input), the default `mode="after"` sees the validated value, `mode="wrap"` controls the whole process. **Raise `ValueError` or `AssertionError`** inside validators; Pydantic turns them into validation errors (use `PydanticCustomError` for custom codes).

#### Computed fields and serialization control

```python
from pydantic import BaseModel, computed_field, field_serializer
from datetime import datetime

class Invoice(BaseModel):
    subtotal: float
    tax_rate: float = 0.18
    issued: datetime

    @computed_field
    @property
    def total(self) -> float:                            # appears in model_dump and in the OpenAPI schema
        return round(self.subtotal * (1 + self.tax_rate), 2)

    @field_serializer("issued")
    def ser_issued(self, v: datetime) -> str:
        return v.strftime("%Y-%m-%d")
```

#### Nested models, unions and discriminated unions

```python
from typing import Annotated, Literal, Union
from pydantic import BaseModel, Field

class TextPart(BaseModel):
    type: Literal["text"]
    text: str

class ImagePart(BaseModel):
    type: Literal["image"]
    url: str

Part = Annotated[Union[TextPart, ImagePart], Field(discriminator="type")]

class Message(BaseModel):
    role: Literal["user", "assistant"]
    content: list[Part]

m = Message.model_validate({"role": "user", "content": [{"type": "text", "text": "hi"}, {"type": "image", "url": "http://x/y.png"}]})
print(type(m.content[1]).__name__)                    # ImagePart
```

A **discriminated union** looks at one field (`type`) to choose the model directly, which is faster and gives **precise error messages**. This is exactly the shape of LLM message content and streaming events.

#### Recursive models

```python
class Node(BaseModel):
    name: str
    children: list["Node"] = []                         # forward reference to itself

Node.model_validate({"name": "root", "children": [{"name": "leaf"}]})
```

#### Generics

```python
from typing import Generic, TypeVar
from pydantic import BaseModel

T = TypeVar("T")

class Page(BaseModel, Generic[T]):
    items: list[T]
    next_cursor: str | None = None

class Item(BaseModel):
    id: int

page = Page[Item].model_validate({"items": [{"id": 1}], "next_cursor": None})
```

Reusable envelopes for paginated responses.

#### Model configuration

```python
from pydantic import BaseModel, ConfigDict

class Strict(BaseModel):
    model_config = ConfigDict(
        extra="forbid",             # unknown fields are an error ("ignore" is the default, "allow" keeps them)
        frozen=True,                # immutable and hashable
        str_strip_whitespace=True,
        validate_assignment=True,   # re-validate when you set an attribute
        from_attributes=True,       # allow validating from ORM objects / arbitrary attribute objects
        populate_by_name=True,
    )
    x: int
```

**`extra="forbid"`** is valuable for request models: typos like `limt=10` surface as errors instead of being silently ignored. **`from_attributes=True`** lets you do `UserOut.model_validate(orm_user)` (formerly `orm_mode`).

#### `TypeAdapter`: validate anything that is not a model

```python
from pydantic import TypeAdapter

ta = TypeAdapter(list[int])
print(ta.validate_python(["1", 2, "3"]))                # [1, 2, 3]
print(ta.validate_json("[1, 2, 3]"))
print(TypeAdapter(dict[str, float]).json_schema())
```

#### JSON Schema generation

```python
import json
print(json.dumps(User.model_json_schema(), indent=2)[:300])
```

Every model can output its **JSON Schema**. FastAPI uses it for OpenAPI; LLM APIs accept it for **structured outputs and tool definitions** (Chapter 20). Your Python class is the single source of truth for validation, docs and the model's output contract.

#### Settings management with `pydantic-settings`

```python
# pip install pydantic-settings
from pydantic import SecretStr
from pydantic_settings import BaseSettings, SettingsConfigDict

class Settings(BaseSettings):
    model_config = SettingsConfigDict(env_file=".env", env_prefix="APP_", extra="ignore")

    openai_api_key: SecretStr
    database_url: str = "sqlite+aiosqlite:///./app.db"
    debug: bool = False
    allowed_origins: list[str] = ["http://localhost:3000"]
    request_timeout_s: float = 30.0

settings = Settings()                                   # reads APP_OPENAI_API_KEY, APP_DEBUG, ... and .env
print(settings.openai_api_key.get_secret_value())       # explicit unwrap; repr shows SecretStr('**********')
```

Environment variables override `.env`; types are validated at startup so a missing key **fails fast** rather than in the middle of a request. Create the settings object once and share it (in FastAPI, with `functools.lru_cache` inside a dependency, so tests can override it).

#### Performance notes

- Pydantic v2's core is written in **Rust**; validation is typically several times faster than v1.
- Prefer `model_validate_json` over `json.loads` + `model_validate` for raw JSON.
- Reuse `TypeAdapter` instances; building them has a cost.
- For hot paths with trusted data, `model_construct` skips validation (use sparingly: you lose the guarantees).

#### Pydantic vs dataclasses vs TypedDict

| | Validates at runtime | Converts types | JSON schema | Use for |
|---|---|---|---|---|
| `BaseModel` | yes | yes | yes | API boundaries, LLM output, config |
| `@dataclass` | no | no | no (without Pydantic) | internal plain data |
| `TypedDict` | no (static only) | no | via TypeAdapter | typing dicts |

Validate **at the boundary** (where untrusted data enters), then pass trusted typed objects inward.

### In code: validating LLM output safely

```python
from pydantic import BaseModel, Field, ValidationError

class Extraction(BaseModel):
    title: str
    sentiment: str = Field(pattern="^(positive|neutral|negative)$")
    confidence: float = Field(ge=0, le=1)
    keywords: list[str] = Field(max_length=10)

raw = '{"title": "Great phone", "sentiment": "positive", "confidence": 0.93, "keywords": ["battery", "camera"]}'

try:
    result = Extraction.model_validate_json(raw)
except ValidationError as exc:
    # In production: log it, optionally ask the model to repair using exc.errors(), then retry once.
    raise

assert result.confidence == 0.93
```

### Mistakes and traps

- **Assuming Pydantic never converts.** `"1"` becomes `1`, and `1` can become `True` in a bool field; use strict mode where silent conversion is dangerous.
- **`Optional[int]` without a default** is still **required** in v2 (it may be `None`, but must be provided). Write `int | None = None` for optional.
- **Using v1 names** (`.dict()`, `.json()`, `parse_obj`, `validator`, `orm_mode`). In v2 use `model_dump`, `model_dump_json`, `model_validate`, `field_validator`, `from_attributes`.
- **Mutating a model** and expecting validation (needs `validate_assignment=True`).
- **Catching `ValueError` around model creation**: `ValidationError` subclasses `ValueError`, but handle `ValidationError` explicitly to inspect `errors()`.
- **Leaking secrets**: use `SecretStr` and never log `model_dump()` of settings without masking.
- **Heavy validators on hot paths.**
- **`extra="ignore"` on request models** hiding client typos.

### Check yourself

1. What is the difference between lax and strict mode? When is strict better?
2. Why does `Optional[int]` not make a field optional in Pydantic v2?
3. When would you use a discriminated union? Give an AI-related example.
4. How does a Pydantic model feed both FastAPI docs and an LLM tool definition?
5. What does `from_attributes=True` allow?
6. Why create settings at startup and fail fast?

### Recap

- Pydantic validates and converts at the boundary and reports **all** problems.
- `model_validate`, `model_validate_json`, `model_dump`, `model_dump_json`; constraints via `Field`/`Annotated`; custom checks via validators.
- Discriminated unions, generics, JSON Schema, and `pydantic-settings` are the advanced tools you will use constantly.

---

## Chapter 13: Dependency injection, authentication and security

### In plain words

Many endpoints need the same things: "the current user", "a database session", "the app settings", "make sure the caller has a valid API key". Copy-pasting that setup into every function is error-prone.

**Dependency injection (DI)** lets you declare "this function needs X" and have the framework **build X and hand it to you**. It is like a restaurant where you do not fetch your own plates and cutlery: you sit down and the **table is already set** by the staff, with the right items for your order. You focus on the meal (your logic).

In FastAPI, a dependency is simply **a function** (or class) whose result is passed in as a parameter via `Depends(...)`.

### How it really works

#### The basics

```python
from typing import Annotated

from fastapi import Depends, FastAPI, Query

app = FastAPI()

class Pagination:
    def __init__(self, limit: Annotated[int, Query(ge=1, le=100)] = 20, offset: Annotated[int, Query(ge=0)] = 0):
        self.limit, self.offset = limit, offset

PageDep = Annotated[Pagination, Depends()]               # a reusable type alias

@app.get("/notes")
async def list_notes(page: PageDep):                     # FastAPI builds Pagination from the query string
    return {"limit": page.limit, "offset": page.offset}

@app.get("/users")
async def list_users(page: PageDep):                     # reused: same rules, documented once
    return {"limit": page.limit}
```

A dependency's own parameters are parsed exactly like a path operation's (query, headers, body), validated, and documented. **Dependencies can depend on other dependencies**, forming a graph; FastAPI resolves it and **caches** each dependency per request (`use_cache=True`), so a dependency used twice in one request runs once.

#### Dependencies with setup and cleanup (`yield`)

```python
from collections.abc import AsyncIterator

async def get_db_session() -> AsyncIterator["AsyncSession"]:
    async with SessionLocal() as session:                # setup
        try:
            yield session                                # the value injected into the endpoint
            # code after yield runs after the response is sent (cleanup)
        except Exception:
            await session.rollback()
            raise

DbDep = Annotated["AsyncSession", Depends(get_db_session)]

@app.get("/things")
async def things(db: DbDep):
    ...
```

The `yield` pattern is how you manage resources with a **per-request lifetime**: DB sessions, transactions, temporary files, per-request clients.

#### Router-level and app-level dependencies

```python
from fastapi import APIRouter, Depends

router = APIRouter(prefix="/admin", dependencies=[Depends(require_admin)])   # applies to every route in the router
app = FastAPI(dependencies=[Depends(verify_api_key)])                          # applies to the whole app
```

#### Authentication: proving who you are

**API key (simple, common for service APIs and developer platforms).**

```python
import hmac
import os
from fastapi import Depends, HTTPException, Security, status
from fastapi.security import APIKeyHeader

api_key_header = APIKeyHeader(name="X-API-Key", auto_error=False)       # also shows the lock icon in /docs

VALID_KEYS = {os.environ.get("SERVICE_API_KEY", "dev-key")}

async def require_api_key(key: str | None = Security(api_key_header)) -> str:
    if not key or not any(hmac.compare_digest(key, valid) for valid in VALID_KEYS):   # constant-time compare
        raise HTTPException(status.HTTP_401_UNAUTHORIZED, "Invalid or missing API key", headers={"WWW-Authenticate": "ApiKey"})
    return key
```

Production keys are stored **hashed** (like passwords) in a database with metadata: owner, scopes, created/last-used time, revocation; show the full key to the user **once**. Prefix keys (`sk_live_ab12...`) so leaks are detectable by scanners and so you can look up by prefix.

**Bearer tokens and JWT.**

A **JWT** (JSON Web Token) is a signed string `header.payload.signature` (each part base64url). The payload holds **claims**: `sub` (subject, the user id), `exp` (expiry), `iat` (issued at), `scope`/roles. The server signs it with a secret (HS256) or a private key (RS256/ES256); anyone with the secret/public key can **verify** it without a database lookup. **A JWT is signed, not encrypted: anyone can read the payload, so never put secrets in it.**

```python
# pip install pyjwt "pwdlib[argon2]"
from datetime import datetime, timedelta, timezone

import jwt                                              # PyJWT
from fastapi import Depends, HTTPException, status
from fastapi.security import OAuth2PasswordBearer, OAuth2PasswordRequestForm
from pwdlib import PasswordHash

SECRET = "change-me"                                    # load from settings; long and random
ALGORITHM = "HS256"
password_hash = PasswordHash.recommended()              # Argon2 by default
oauth2_scheme = OAuth2PasswordBearer(tokenUrl="/token")

def create_access_token(user_id: str, minutes: int = 15) -> str:
    now = datetime.now(timezone.utc)
    claims = {"sub": user_id, "iat": now, "exp": now + timedelta(minutes=minutes)}
    return jwt.encode(claims, SECRET, algorithm=ALGORITHM)

async def current_user_id(token: Annotated[str, Depends(oauth2_scheme)]) -> str:
    try:
        claims = jwt.decode(token, SECRET, algorithms=[ALGORITHM])      # verifies signature AND exp
    except jwt.ExpiredSignatureError:
        raise HTTPException(status.HTTP_401_UNAUTHORIZED, "Token expired", headers={"WWW-Authenticate": "Bearer"})
    except jwt.InvalidTokenError:
        raise HTTPException(status.HTTP_401_UNAUTHORIZED, "Invalid token", headers={"WWW-Authenticate": "Bearer"})
    return claims["sub"]

@app.post("/token")
async def login(form: Annotated[OAuth2PasswordRequestForm, Depends()]):
    user = await find_user(form.username)                                # your DB lookup
    if not user or not password_hash.verify(form.password, user.password_hash):
        raise HTTPException(status.HTTP_401_UNAUTHORIZED, "Incorrect username or password")
    return {"access_token": create_access_token(str(user.id)), "token_type": "bearer"}

@app.get("/me")
async def me(user_id: Annotated[str, Depends(current_user_id)]):
    return {"user_id": user_id}
```

**JWT security rules:** always pass `algorithms=[...]` explicitly when decoding (never trust the token's own `alg` header, and never accept `none`); keep **access tokens short-lived** (minutes) and use **refresh tokens** (stored securely, revocable) for longevity; do not store tokens in `localStorage` if XSS is a risk (prefer `HttpOnly` cookies for browsers); validate `exp`, and where relevant `iss` and `aud`. JWTs cannot be revoked before expiry without extra state (a deny list), which is the trade-off for being stateless.

**Password storage.** Never store plain or fast-hashed (MD5, SHA-256) passwords. Use a slow, salted, memory-hard algorithm: **Argon2id** (recommended), bcrypt, or scrypt. Libraries handle salts for you.

**OAuth 2.0 / OpenID Connect for "Login with Google/GitHub"** uses the Authorization Code flow with PKCE (Chapter 6). In practice, use a maintained library or an identity provider (Auth0, Clerk, Cognito, Keycloak) rather than implementing it by hand. `OAuth2PasswordBearer` in FastAPI is for the **bearer-token extraction** and the Swagger "Authorize" button, not a full OAuth server.

#### Authorization: what you are allowed to do

```python
from fastapi import Depends, HTTPException

def require_role(*roles: str):
    async def checker(user: Annotated[User, Depends(get_current_user)]) -> User:
        if user.role not in roles:
            raise HTTPException(status.HTTP_403_FORBIDDEN, "Insufficient permissions")
        return user
    return checker

@app.delete("/users/{uid}", dependencies=[Depends(require_role("admin"))])
async def delete_user(uid: int): ...

# Ownership check: the most common authorization bug source (see "IDOR" below)
async def get_owned_note(note_id: int, user: UserDep, db: DbDep) -> Note:
    note = await db.get(Note, note_id)
    if note is None or note.owner_id != user.id:
        raise HTTPException(404, "Note not found")             # 404, not 403: do not reveal existence
    return note
```

#### Middleware and CORS

```python
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=["https://app.example.com"],        # explicit origins in production; never "*" with credentials
    allow_credentials=True,
    allow_methods=["GET", "POST", "PATCH", "DELETE"],
    allow_headers=["Authorization", "Content-Type"],
    max_age=600,                                      # browsers may cache the preflight result for 10 minutes
)
```

**Custom middleware** wraps every request (timing, request ids, logging):

```python
import time
import uuid

from fastapi import Request

@app.middleware("http")
async def add_request_context(request: Request, call_next):
    request_id = request.headers.get("x-request-id") or uuid.uuid4().hex
    start = time.perf_counter()
    response = await call_next(request)                       # runs the rest of the stack and your endpoint
    response.headers["X-Request-ID"] = request_id
    response.headers["X-Process-Time-ms"] = f"{(time.perf_counter() - start) * 1000:.1f}"
    return response
```

Caveat: `@app.middleware("http")` (based on Starlette's `BaseHTTPMiddleware`) has some quirks with streaming responses and background tasks; for performance-critical or streaming-heavy services, write **pure ASGI middleware** (like the `app(scope, receive, send)` wrapper in Chapter 10). Middleware **order matters**: the last added runs first on the way in.

#### Security checklist for APIs (OWASP API Security, condensed)

| Risk | Meaning | Defence |
|---|---|---|
| **Broken object-level authorization (IDOR/BOLA)** | user A reads `/notes/5` that belongs to user B by changing the id | always check ownership on the server for every object access |
| **Broken authentication** | weak tokens, no rate limit on login, long-lived tokens | short-lived tokens, hashing, rate limiting, lockouts, MFA |
| **Excessive data exposure** | returning whole DB rows | `response_model` with only the needed fields |
| **No resource limits** | huge bodies, unbounded lists, expensive queries | size limits, pagination caps, timeouts, rate limits |
| **Mass assignment** | client sets `is_admin: true` in a body | separate input models; never `**request.dict()` into the DB model |
| **Injection** | SQL/command/prompt injection | parameterized queries; no shell with user input; treat LLM input as untrusted (Chapter 26) |
| **SSRF** | server fetches a user-supplied URL and hits internal services | allow-lists, block private IP ranges, no redirects to internal hosts |
| **Security misconfiguration** | debug mode on, open CORS, verbose errors | environment-specific config, generic errors |
| **Improper inventory** | forgotten old versions and debug endpoints | version, retire, document |
| **Unsafe consumption of APIs** | trusting third-party responses | validate everything that comes in, even from "trusted" APIs |
| **Secrets leakage** | keys in code, logs or URLs | env/secret manager, redact logs |

### In code: a reusable settings + auth + db dependency setup

```python
# deps.py
from functools import lru_cache
from typing import Annotated

from fastapi import Depends, Header, HTTPException, status
from pydantic_settings import BaseSettings, SettingsConfigDict

class Settings(BaseSettings):
    model_config = SettingsConfigDict(env_file=".env", extra="ignore")
    service_api_key: str = "dev-key"
    database_url: str = "sqlite+aiosqlite:///./app.db"

@lru_cache
def get_settings() -> Settings:
    return Settings()

SettingsDep = Annotated[Settings, Depends(get_settings)]

async def require_key(settings: SettingsDep, x_api_key: Annotated[str | None, Header()] = None) -> None:
    if x_api_key != settings.service_api_key:                 # use hmac.compare_digest in real code
        raise HTTPException(status.HTTP_401_UNAUTHORIZED, "bad key")

# In tests, override a dependency without touching the code under test:
# app.dependency_overrides[get_settings] = lambda: Settings(service_api_key="test")
```

`app.dependency_overrides` is why DI is so valuable: tests can replace the database, the LLM client or the auth check with fakes.

### Mistakes and traps

- **Checking authentication but not authorization** (any logged-in user can access any object).
- **Doing permission checks in the frontend only.**
- **Using `==` to compare secrets** (timing attacks); use `hmac.compare_digest`.
- **JWT mistakes:** no `exp`, `algorithms` not pinned, secrets in the payload, giant long-lived tokens.
- **Wildcard CORS with credentials**, or thinking CORS is auth.
- **Returning DB models directly** (leaking password hashes, internal ids).
- **Heavy work in a dependency** that runs on every request (it runs every time; cache or move it to startup).
- **Global mutable singletons** instead of dependencies, making tests hard.

### Check yourself

1. What does `Depends` do, and what does `yield` in a dependency give you?
2. Difference between authentication and authorization; give a FastAPI example of each.
3. Why is a JWT "signed, not encrypted", and what follows from that?
4. What is an IDOR/BOLA bug and how do you prevent it?
5. How do `dependency_overrides` help testing?
6. Why compare API keys with `hmac.compare_digest`?

### Recap

- DI builds and injects what each endpoint needs; dependencies compose, are cached per request, and can clean up with `yield`.
- API keys for services, short-lived JWT bearer tokens for users, Argon2 for passwords; enforce **authorization** on every object.
- Use middleware for cross-cutting concerns; configure CORS explicitly; follow the OWASP API checklist.

---

## Chapter 14: Async inside FastAPI: `def` vs `async def`, thread pools, lifespan, background tasks

### In plain words

FastAPI lets you write endpoints two ways, and **which one you choose changes how your server behaves under load**.

- `async def`: runs **on the event loop thread**. It is fast and lightweight, but it must **never block**. It is like the single waiter from Chapter 8: great as long as the waiter never stands staring at one pot.
- `def` (a normal function): FastAPI runs it for you in a **separate worker thread** from a pool. A blocking call inside it only blocks *that thread*, not the whole server. It is like handing a slow job to a **back-room assistant** so the waiter stays free.

The golden rule that follows: **use `async def` only if everything slow inside it is awaited; otherwise use `def`.** Getting this wrong is the number one cause of FastAPI services that are mysteriously slow under concurrent load.

### How it really works

#### What FastAPI actually does

```
request arrives on the event loop
   |
   +-- endpoint is `async def`  -->  await endpoint(...) directly on the event loop
   |
   +-- endpoint is `def`        -->  await run_in_threadpool(endpoint, ...)   (AnyIO worker thread)
```

The thread pool (AnyIO) has a default capacity of **40 threads**. A flood of slow `def` endpoints queues behind 40 threads; an `async def` endpoint that blocks stalls **all** requests because there is one loop thread per worker process.

#### The experiment you must run once

```python
# blocking_demo.py ; run: uvicorn blocking_demo:app ; then fire 3 requests at once
import asyncio
import time

from fastapi import FastAPI

app = FastAPI()

@app.get("/bad")
async def bad():
    time.sleep(3)                      # BLOCKS the event loop: every other request waits too
    return {"ok": True}

@app.get("/good-async")
async def good_async():
    await asyncio.sleep(3)             # yields to the loop: other requests proceed
    return {"ok": True}

@app.get("/good-sync")
def good_sync():
    time.sleep(3)                      # runs in a worker thread: only this thread blocks
    return {"ok": True}

@app.get("/ping")
async def ping():
    return {"pong": True}
```

Call `/bad` and then immediately `/ping`: **`/ping` hangs for about 3 seconds** because the loop is frozen. Do the same with `/good-async` or `/good-sync`: `/ping` answers instantly. Running this once makes the rule permanent.

#### Choosing correctly

| Your endpoint does... | Write | Why |
|---|---|---|
| awaits async libraries (httpx.AsyncClient, async DB driver, async OpenAI client) | `async def` | no blocking; cheapest |
| calls blocking libraries (`requests`, sync DB driver, sync SDK) | `def` | FastAPI runs it in a thread |
| does heavy CPU work (image processing, big parsing, local model inference) | `def` + a **process pool** or a separate worker service | threads cannot parallelize CPU under the GIL; heavy work in the loop freezes it |
| mixes both | `async def` and wrap the blocking call: `await run_in_threadpool(fn, ...)` or `await asyncio.to_thread(fn, ...)` | keeps the loop free |
| does nothing slow (pure computation of microseconds) | either | the difference is negligible |

```python
from fastapi import FastAPI
from fastapi.concurrency import run_in_threadpool
import httpx

app = FastAPI()

def legacy_sdk_call(prompt: str) -> str:               # a blocking library you cannot change
    ...
    return "answer"

@app.post("/ask")
async def ask(prompt: str):
    answer = await run_in_threadpool(legacy_sdk_call, prompt)     # does not block the loop
    return {"answer": answer}

@app.get("/aggregate")
async def aggregate():
    async with httpx.AsyncClient(timeout=10) as client:
        a, b = await asyncio.gather(client.get("https://api.a/x"), client.get("https://api.b/y"))   # concurrent fan-out
    return {"a": a.json(), "b": b.json()}
```

**Fan-out with `gather` inside an endpoint** is one of the biggest wins of async: an endpoint that needs three upstream calls takes max(latencies), not their sum.

#### Sync dependencies and sync code in async apps

Dependencies follow the same rule: a `def` dependency runs in the thread pool, an `async def` dependency runs on the loop. Mixing is fine. Avoid *unnecessary* thread hops: a trivial synchronous dependency declared `def` pays a thread switch on every request, so for tiny non-blocking helpers `async def` is cheaper.

#### CPU-bound work: keep it out of the loop

```python
from concurrent.futures import ProcessPoolExecutor
import asyncio

process_pool = ProcessPoolExecutor(max_workers=4)

def embed_locally(texts: list[str]) -> list[list[float]]:      # imagine a heavy local model
    ...

@app.post("/embed-local")
async def embed_local(texts: list[str]):
    loop = asyncio.get_running_loop()
    vectors = await loop.run_in_executor(process_pool, embed_locally, texts)
    return {"vectors": vectors}
```

For serious inference, do not run models inside your API process at all: put them behind a dedicated model server (vLLM, Triton, a GPU worker) and call it over HTTP/gRPC. The API process stays light and scales independently (Chapter 26).

#### Lifespan: startup and shutdown

Resources that should be created **once** (HTTP clients, DB engines, model objects, caches) belong in the **lifespan**, not in module globals or per-request code.

```python
from contextlib import asynccontextmanager

import httpx
from fastapi import FastAPI, Request

@asynccontextmanager
async def lifespan(app: FastAPI):
    # --- startup ---
    app.state.http = httpx.AsyncClient(timeout=httpx.Timeout(30.0, connect=5.0),
                                       limits=httpx.Limits(max_connections=100, max_keepalive_connections=20))
    app.state.cache = {}                                       # or a Redis client
    yield                                                      # the app runs while we are suspended here
    # --- shutdown ---
    await app.state.http.aclose()

app = FastAPI(lifespan=lifespan)

@app.get("/proxy")
async def proxy(request: Request):
    client: httpx.AsyncClient = request.app.state.http         # shared, pooled, reused
    r = await client.get("https://httpbin.org/get")
    return r.json()
```

The older `@app.on_event("startup")` and `"shutdown"` decorators are deprecated in favor of lifespan. Remember: lifespan runs **once per worker process**.

**Typed access to shared resources through a dependency** is cleaner than reaching into `request.app.state` everywhere:

```python
from typing import Annotated
from fastapi import Depends, Request

def get_http(request: Request) -> httpx.AsyncClient:
    return request.app.state.http

HttpDep = Annotated[httpx.AsyncClient, Depends(get_http)]

@app.get("/proxy2")
async def proxy2(http: HttpDep):
    return (await http.get("https://httpbin.org/get")).json()
```

#### Background tasks (small, after-response work)

`BackgroundTasks` runs a function **after the response has been sent**, in the same process.

```python
from fastapi import BackgroundTasks

def write_audit_log(user: str, action: str) -> None:          # def: runs in the thread pool
    with open("audit.log", "a") as f:
        f.write(f"{user} {action}\n")

@app.post("/orders", status_code=202)
async def create_order(background: BackgroundTasks):
    background.add_task(write_audit_log, "asha", "create_order")
    return {"status": "accepted"}                              # client gets this now; the log is written next
```

**Limits you must know:** it is **not durable** (if the process crashes or restarts, queued work is lost), it has no retries, no result tracking, no scheduling, and it competes for the same process resources. Use it for **cheap, loss-tolerant** work (analytics ping, cache warm-up, sending a non-critical notification). For anything important or long, use a **job queue** (Chapter 25).

#### Concurrency limits and backpressure

An async server happily accepts thousands of connections. If each triggers a slow, expensive upstream call (an LLM), you can exhaust your provider's rate limit, your outbound connections, memory, or money. Add explicit limits:

```python
import asyncio

llm_gate = asyncio.Semaphore(50)                               # at most 50 in-flight LLM calls per worker

@app.post("/chat")
async def chat(payload: dict):
    async with llm_gate:                                       # excess requests wait here (or reject fast; see below)
        return await call_llm(payload)
```

For a user-facing API, waiting forever is also bad: prefer a **bounded wait** and fail fast with `429` or `503`:

```python
@app.post("/chat2")
async def chat2(payload: dict):
    try:
        await asyncio.wait_for(llm_gate.acquire(), timeout=2.0)
    except TimeoutError:
        raise HTTPException(503, "Busy, try again shortly", headers={"Retry-After": "5"})
    try:
        return await call_llm(payload)
    finally:
        llm_gate.release()
```

#### Cancellation and client disconnects

If a client closes its connection, the server may cancel your handler (an `asyncio.CancelledError` at the next `await`), depending on server and response type. For long LLM calls and streams this saves money: stop generating when nobody is listening. Make handlers **cancellation-safe**: use `try/finally` for cleanup, never swallow `CancelledError`, and for streams check `await request.is_disconnected()`.

#### Per-request context with `contextvars`

Because many requests share one thread, you cannot use global variables or `threading.local` for "the current request id" or "the current user". Use `contextvars.ContextVar`: each asyncio task gets its own value. Logging libraries use this to stamp every log line with the request id (Chapter 16).

```python
from contextvars import ContextVar

request_id_var: ContextVar[str] = ContextVar("request_id", default="-")
# middleware sets: request_id_var.set(request_id) ; any code in the same request can read request_id_var.get()
```

#### Sync vs async at a glance

| | `async def` endpoint | `def` endpoint |
|---|---|---|
| Runs on | event loop thread | thread pool (40 threads default) |
| Blocking call inside | **freezes everything** | blocks one thread |
| Concurrency ceiling | thousands (limited by upstream) | about 40 simultaneous blocking calls |
| Memory per request | tiny | a thread's stack |
| Best for | I/O with async libraries, streaming, fan-out | legacy blocking libraries, light sync code |

### Mistakes and traps

- **`async def` plus `requests`/`time.sleep`/sync DB driver.** The silent killer.
- **`def` endpoints doing `asyncio.run(...)`**: creates a loop inside a thread; usually a design smell. Make the endpoint async instead.
- **Per-request `httpx.AsyncClient()`**: no pooling, slow; create it in lifespan.
- **Module-level mutable globals** for state in multi-worker deployments.
- **`BackgroundTasks` for critical or long jobs.**
- **Unbounded fan-out** (`gather` over a user-supplied list of 10,000 items).
- **Forgetting that CPU work blocks the loop** even inside `async def` (JSON-encoding a 200 MB payload, hashing, regex backtracking, tokenizing huge text).
- **Holding a DB session across a long LLM call**, keeping a pooled connection busy for tens of seconds (Chapter 15).

### Check yourself

1. Where does FastAPI run a `def` endpoint? An `async def` endpoint?
2. Why does `time.sleep(3)` in an `async def` endpoint hurt *other* requests?
3. Which of these belong in lifespan: HTTP client, DB engine, request id? Why?
4. When is `BackgroundTasks` appropriate, and what are its limits?
5. How do you cap concurrent LLM calls and what should happen to excess requests?
6. Why can't you use a plain global variable for the current user?

### Recap

- `async def` runs on the loop (never block it); `def` runs in a thread pool (blocking is tolerated, capacity about 40).
- Create shared resources in **lifespan**, inject them with dependencies.
- Use `gather` for fan-out, semaphores for limits, process pools or separate services for CPU work, and a real queue for durable jobs.

---

## Chapter 15: Databases and data access

### In plain words

Almost every API stores data. The database is the **filing cabinet**; your API is the clerk. Three decisions matter:

1. **Which cabinet?** SQL (tables with strict columns) or NoSQL (flexible documents, key-value, vectors).
2. **How does the clerk talk to it?** Raw SQL, or an **ORM** (Object-Relational Mapper), which lets you work with Python objects and writes the SQL for you.
3. **How do concurrent clerks avoid conflicts?** Connections, sessions and transactions.

### How it really works

#### Choosing a database

| Need | Typical choice |
|---|---|
| General application data, relations, transactions | **PostgreSQL** (the default recommendation) |
| Local dev, tests, tiny apps | **SQLite** |
| Cache, rate limits, sessions, queues, locks | **Redis** |
| Flexible documents | MongoDB, or Postgres `JSONB` |
| Semantic search over embeddings | **pgvector** (in Postgres), or a vector DB (Qdrant, Pinecone, Weaviate, Chroma) |
| Analytics at scale | ClickHouse, BigQuery, DuckDB |

For an AI product, a good default stack is **Postgres (with pgvector) + Redis**.

#### Transactions and ACID

A **transaction** groups several operations so they all succeed or all fail. **ACID**: **A**tomic (all or nothing), **C**onsistent (rules hold), **I**solated (concurrent transactions do not see each other's half-done work), **D**urable (committed data survives a crash). Example: transferring money debits one account and credits another inside one transaction; a crash between them rolls both back.

#### Connections and pools

Opening a database connection is expensive (TCP, TLS, auth, session setup). A **connection pool** keeps a set of open connections and lends them out. Every request borrows one, uses it, and returns it. Pool size is a hard concurrency limit for database work: if the pool has 10 connections and 50 requests need the database, 40 wait. **Never hold a connection while doing slow non-database work** (like an LLM call): you starve everyone else.

#### SQLAlchemy 2.x async (the standard Python ORM)

```bash
pip install "sqlalchemy[asyncio]" aiosqlite asyncpg alembic
```

```python
# db.py
from collections.abc import AsyncIterator
from datetime import datetime, timezone

from sqlalchemy import ForeignKey, String, func, select
from sqlalchemy.ext.asyncio import AsyncSession, async_sessionmaker, create_async_engine
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column, relationship

DATABASE_URL = "sqlite+aiosqlite:///./app.db"          # Postgres: "postgresql+asyncpg://user:pass@host/dbname"

engine = create_async_engine(DATABASE_URL, echo=False, pool_pre_ping=True)
SessionLocal = async_sessionmaker(engine, expire_on_commit=False)    # keep attributes usable after commit

class Base(DeclarativeBase):
    pass

class User(Base):
    __tablename__ = "users"
    id: Mapped[int] = mapped_column(primary_key=True)
    email: Mapped[str] = mapped_column(String(255), unique=True, index=True)
    created_at: Mapped[datetime] = mapped_column(default=lambda: datetime.now(timezone.utc))
    notes: Mapped[list["Note"]] = relationship(back_populates="owner", cascade="all, delete-orphan")

class Note(Base):
    __tablename__ = "notes"
    id: Mapped[int] = mapped_column(primary_key=True)
    owner_id: Mapped[int] = mapped_column(ForeignKey("users.id"), index=True)
    title: Mapped[str] = mapped_column(String(100))
    body: Mapped[str] = mapped_column(default="")
    owner: Mapped[User] = relationship(back_populates="notes")

async def get_session() -> AsyncIterator[AsyncSession]:
    async with SessionLocal() as session:
        yield session
```

**Create tables** (for learning; use migrations in real projects):

```python
async def init_models():
    async with engine.begin() as conn:
        await conn.run_sync(Base.metadata.create_all)
```

#### Using the session in endpoints

```python
from typing import Annotated
from fastapi import Depends, FastAPI, HTTPException
from pydantic import BaseModel, ConfigDict
from sqlalchemy import select

app = FastAPI()
SessionDep = Annotated[AsyncSession, Depends(get_session)]

class NoteIn(BaseModel):
    title: str
    body: str = ""

class NoteOut(BaseModel):
    model_config = ConfigDict(from_attributes=True)       # allow building from ORM objects
    id: int
    title: str
    body: str

@app.post("/users/{uid}/notes", response_model=NoteOut, status_code=201)
async def add_note(uid: int, payload: NoteIn, db: SessionDep):
    if await db.get(User, uid) is None:
        raise HTTPException(404, "User not found")
    note = Note(owner_id=uid, **payload.model_dump())
    db.add(note)
    await db.commit()                                     # writes; ends the transaction
    await db.refresh(note)                                # loads server-generated values (id)
    return note

@app.get("/users/{uid}/notes", response_model=list[NoteOut])
async def list_notes(uid: int, db: SessionDep, limit: int = 20, offset: int = 0):
    stmt = select(Note).where(Note.owner_id == uid).order_by(Note.id).limit(limit).offset(offset)
    result = await db.scalars(stmt)
    return result.all()
```

**Key ideas.**

- **Session = unit of work.** It tracks objects you load or add, and flushes changes to the DB on `commit`. One session per request (via the dependency).
- **Lazy loading does not work in async.** Accessing `note.owner` on a not-yet-loaded relationship would need an implicit blocking query and raises `MissingGreenlet`. Load relationships **explicitly**: `select(Note).options(selectinload(Note.owner))` or `joinedload`.
- **`expire_on_commit=False`** avoids attributes being expired after commit (which would trigger implicit reloads, also forbidden in async).
- **Parameterized queries** are automatic with SQLAlchemy constructs; never format user input into SQL strings (SQL injection).

#### The N+1 query problem

Loading 100 notes and then touching `note.owner` for each runs **1 + 100** queries. Fix by loading relations in the original query (`selectinload` runs one extra query for all; `joinedload` uses a JOIN). Watch query counts in development with `echo=True`.

#### Transactions in practice

```python
async def transfer(db: AsyncSession, from_id: int, to_id: int, amount: int):
    async with db.begin():                                # commit on success, rollback on exception
        a = await db.get(Account, from_id, with_for_update=True)    # lock the row to avoid lost updates
        b = await db.get(Account, to_id, with_for_update=True)
        if a.balance < amount:
            raise ValueError("insufficient funds")
        a.balance -= amount
        b.balance += amount
```

Concurrency hazards: **lost update** (two requests read the same value and both write), **write skew**, **deadlocks** (always lock rows in a consistent order). Tools: `SELECT ... FOR UPDATE` (pessimistic locking), **optimistic locking** with a `version` column (`UPDATE ... WHERE id=:id AND version=:v`; if zero rows updated, someone else changed it), unique constraints, atomic SQL updates (`UPDATE accounts SET balance = balance - 5`).

**Do not hold a transaction/session open across an LLM call.** Pattern: read what you need, **close the transaction**, call the LLM, then open a new short transaction to save the result.

#### Migrations with Alembic

Schemas change. **Alembic** records changes as versioned scripts so every environment upgrades identically.

```bash
alembic init -t async migrations
alembic revision --autogenerate -m "add notes table"
alembic upgrade head
```

Rules: review autogenerated migrations by hand; make them **backward compatible** during rolling deploys (add a nullable column first, backfill, then make it required in a later release); never edit applied migrations.

#### Redis for the things that must be shared and fast

```python
# pip install redis
import redis.asyncio as redis

r = redis.from_url("redis://localhost:6379/0", decode_responses=True)

await r.set("session:abc", "user-42", ex=3600)          # key with 1-hour expiry (TTL)
await r.incr("rate:user-42:2026-11-29T10:30")           # atomic counter, shared across all workers
await r.expire("rate:user-42:2026-11-29T10:30", 60)
ok = await r.set("lock:job-9", "worker-1", nx=True, ex=30)   # NX = set only if absent: a simple distributed lock
```

Redis data structures cover caches, rate limiting counters, idempotency keys, job queues (lists/streams), pub/sub, and sorted sets (leaderboards, delayed jobs). **Redis is in memory**: treat it as a cache or ephemeral store unless you configure persistence and understand the guarantees.

#### Vector search (for RAG)

An **embedding** is a list of numbers (a vector, e.g. 1,536 floats) that captures the meaning of text; texts with similar meanings have **nearby** vectors (high **cosine similarity**). Storing and searching these is a **vector database** job, or `pgvector` in Postgres:

```sql
CREATE EXTENSION vector;
CREATE TABLE chunks (id serial PRIMARY KEY, doc_id int, content text, embedding vector(1536));
CREATE INDEX ON chunks USING hnsw (embedding vector_cosine_ops);

SELECT id, content, 1 - (embedding <=> :query_vec) AS similarity
FROM chunks ORDER BY embedding <=> :query_vec LIMIT 5;      -- <=> is cosine distance
```

Approximate indexes (HNSW, IVF) trade a little recall for much speed. Chapter 23 builds the full RAG service.

### In code: repository layer (keeping SQL out of endpoints)

```python
class NoteRepo:
    def __init__(self, db: AsyncSession):
        self.db = db

    async def get(self, note_id: int, owner_id: int) -> Note | None:
        stmt = select(Note).where(Note.id == note_id, Note.owner_id == owner_id)    # ownership built into the query
        return await self.db.scalar(stmt)

    async def create(self, owner_id: int, title: str, body: str) -> Note:
        note = Note(owner_id=owner_id, title=title, body=body)
        self.db.add(note)
        await self.db.flush()                           # assigns id without committing
        return note

def get_repo(db: SessionDep) -> NoteRepo:
    return NoteRepo(db)
```

Endpoints receive `repo: Annotated[NoteRepo, Depends(get_repo)]`; tests can inject a fake repo.

### Mistakes and traps

- **A sync database driver in an `async def` endpoint** (blocks the loop). Use an async driver or `def` endpoints.
- **Lazy loading in async code** (`MissingGreenlet`).
- **N+1 queries.**
- **Holding a session or transaction across a slow external call.**
- **No migrations** (`create_all` in production), or editing history.
- **Pool exhaustion**: pool of 5, 50 concurrent requests, timeouts. Size the pool deliberately (`pool_size`, `max_overflow`), and remember it is **per process**: 4 workers × pool 10 = 40 connections hitting Postgres (which has its own max).
- **Building SQL with f-strings.**
- **Storing money as float, times without time zones.** Use `Numeric`/integers and UTC `timestamptz`.
- **Missing indexes** on foreign keys and filtered columns.
- **Treating Redis as durable storage by accident.**

### Check yourself

1. Why does a pool exist, and why is its size a concurrency limit?
2. What is the N+1 problem and how do you fix it in SQLAlchemy?
3. Why must you not hold a DB session open across an LLM call?
4. How would you prevent two concurrent requests from overspending a balance?
5. What does `expire_on_commit=False` do and why does async need it?
6. What is an embedding, and what does a vector index return?

### Recap

- Postgres (+pgvector) and Redis cover most AI-app needs.
- SQLAlchemy 2 async: one session per request, explicit relationship loading, short transactions, migrations with Alembic.
- Mind pools (per process), indexes, N+1, concurrency control, and never hold connections during slow work.

---

## Chapter 16: Errors, logging, testing and documentation

### In plain words

An API that works on your laptop is a prototype. A **production** API also (1) **fails gracefully** with clear errors, (2) **tells you what it is doing** through logs and metrics, (3) **proves it works** through tests, and (4) **explains itself** through documentation. These are like the **seatbelts, dashboard and manual** of a car: invisible when everything is fine, essential when something is not.

### How it really works

#### Errors: three kinds

| Kind | Example | Right response |
|---|---|---|
| **Client mistakes** | invalid input, missing auth, not found | `4xx` with a clear message |
| **Expected business failures** | out of stock, quota exceeded, duplicate | `409`, `402`, `429` etc. with a stable error code |
| **Unexpected bugs and outages** | exception in your code, upstream down | `500`/`502`/`503`, **log everything internally**, show the client a generic message and a request id |

#### Custom exception handlers

```python
from fastapi import FastAPI, Request
from fastapi.exceptions import RequestValidationError
from fastapi.responses import JSONResponse
from starlette.exceptions import HTTPException as StarletteHTTPException

app = FastAPI()

class AppError(Exception):
    """Base class for expected, domain-level errors."""
    status_code = 400
    code = "app_error"
    def __init__(self, message: str):
        self.message = message

class NotFound(AppError):
    status_code, code = 404, "not_found"

class QuotaExceeded(AppError):
    status_code, code = 429, "quota_exceeded"

def problem(request: Request, status: int, code: str, message: str, **extra) -> JSONResponse:
    body = {"error": {"code": code, "message": message, "request_id": getattr(request.state, "request_id", None), **extra}}
    return JSONResponse(status_code=status, content=body)

@app.exception_handler(AppError)
async def app_error_handler(request: Request, exc: AppError):
    return problem(request, exc.status_code, exc.code, exc.message)

@app.exception_handler(RequestValidationError)
async def validation_handler(request: Request, exc: RequestValidationError):
    fields = [{"field": ".".join(str(p) for p in e["loc"][1:]), "message": e["msg"]} for e in exc.errors()]
    return problem(request, 422, "validation_error", "Request validation failed", fields=fields)

@app.exception_handler(StarletteHTTPException)
async def http_handler(request: Request, exc: StarletteHTTPException):
    return problem(request, exc.status_code, "http_error", str(exc.detail))

@app.exception_handler(Exception)
async def unhandled_handler(request: Request, exc: Exception):
    logger.exception("unhandled error", extra={"path": request.url.path})        # full traceback in logs only
    return problem(request, 500, "internal_error", "Something went wrong")          # nothing sensitive to the client
```

Now every error, from every source, has one shape. Raise `NotFound("note 5")` anywhere in the service layer and the right HTTP response appears (domain code never imports HTTP).

#### Logging

`print` is not logging. Use the `logging` module (or `structlog`) with:

- **Levels:** DEBUG (detail), INFO (normal events), WARNING (something odd), ERROR (an operation failed), CRITICAL (the service is in trouble).
- **Structured (JSON) logs** in production: one JSON object per line, so tools can filter by field (`request_id`, `user_id`, `latency_ms`, `model`, `tokens`).
- **A request id** on every line, via `contextvars` (Chapter 14) and middleware.
- **Never log secrets or full personal data**; redact headers like `Authorization`, and think carefully before logging prompts and model outputs (they may contain private data).

```python
import json
import logging
import sys
from contextvars import ContextVar

request_id_var: ContextVar[str] = ContextVar("request_id", default="-")

class JsonFormatter(logging.Formatter):
    def format(self, record: logging.LogRecord) -> str:
        payload = {
            "ts": self.formatTime(record, "%Y-%m-%dT%H:%M:%S"),
            "level": record.levelname,
            "logger": record.name,
            "message": record.getMessage(),
            "request_id": request_id_var.get(),
        }
        for key in ("path", "status", "latency_ms", "model", "tokens"):        # extra fields passed via extra={...}
            if hasattr(record, key):
                payload[key] = getattr(record, key)
        if record.exc_info:
            payload["exc"] = self.formatException(record.exc_info)
        return json.dumps(payload)

handler = logging.StreamHandler(sys.stdout)
handler.setFormatter(JsonFormatter())
logging.basicConfig(level=logging.INFO, handlers=[handler])
logger = logging.getLogger("app")

# usage
logger.info("llm call finished", extra={"model": "gpt-x", "tokens": 812, "latency_ms": 930})
```

**Logging is blocking I/O** if a handler writes to a slow sink. In busy async services, log to stdout and let the platform ship logs; for network handlers use a queue (`QueueHandler`).

#### Metrics and tracing (observability)

Logs say **what happened**; **metrics** say **how much and how fast** (counters, histograms: requests per second, latency percentiles, error rate, tokens used, cost); **traces** show **where time went** across services (one request spanning your API, the DB, the LLM call). The three together are **observability**.

- **Prometheus** metrics exposed at `/metrics` (`prometheus-fastapi-instrumentator`), visualized in Grafana.
- **OpenTelemetry** for traces and metrics, with auto-instrumentation for FastAPI, httpx and SQLAlchemy.
- **Percentiles matter more than averages**: report p50, p95, p99 latency. A good average hides a terrible tail.
- For LLM apps, also record: model, prompt/completion tokens, time to first token, total latency, retries, cache hits, cost, and error type (Chapter 26).

Track the **four golden signals**: latency, traffic, errors, saturation.

#### Health checks

```python
@app.get("/healthz")                 # liveness: "the process is up" (cheap; no dependencies)
async def healthz():
    return {"status": "ok"}

@app.get("/readyz")                  # readiness: "I can serve traffic" (checks DB, cache; used by load balancers)
async def readyz(db: SessionDep):
    await db.execute(select(1))
    return {"status": "ready"}
```

Liveness failure means restart the container; readiness failure means stop routing traffic to it (without killing it).

#### Testing

A test pyramid for APIs: many fast **unit tests** (pure logic, services), a good number of **API tests** (HTTP in, JSON out, with the app running in-process), a few **integration/end-to-end tests** (real DB, real network to a sandbox).

**Synchronous API tests with `TestClient`:**

```python
# pip install pytest
from fastapi.testclient import TestClient
from main import app

client = TestClient(app)                                  # use `with TestClient(app) as client:` to run lifespan

def test_create_and_read_note():
    r = client.post("/v1/notes", json={"title": "first", "tags": ["ai"]})
    assert r.status_code == 201
    note_id = r.json()["id"]

    r = client.get(f"/v1/notes/{note_id}")
    assert r.status_code == 200
    assert r.json()["title"] == "first"

def test_validation_error():
    r = client.post("/v1/notes", json={"body": "no title"})
    assert r.status_code == 422
    assert r.json()["detail"][0]["loc"] == ["body", "title"]

def test_not_found():
    assert client.get("/v1/notes/99999").status_code == 404
```

**Async tests** (when the test itself must `await`, or you want to test async resources in one loop):

```python
# pip install pytest-asyncio   (or use anyio's pytest plugin)
import httpx
import pytest
from httpx import ASGITransport
from main import app

@pytest.mark.asyncio
async def test_health_async():
    transport = ASGITransport(app=app)                    # talk to the app in-process, no network
    async with httpx.AsyncClient(transport=transport, base_url="http://test") as client:
        r = await client.get("/health")
        assert r.status_code == 200
```

`ASGITransport` does **not** run the lifespan events; use `with TestClient(app)` or a helper such as `asgi-lifespan` when your app depends on lifespan-created resources.

**Dependency overrides: replace the database, auth and the LLM with fakes.**

```python
def fake_user():
    return User(id=1, email="test@example.com", role="admin")

app.dependency_overrides[get_current_user] = fake_user
app.dependency_overrides[get_session] = get_test_session      # an in-memory SQLite session, rolled back per test

# ... run tests ...
app.dependency_overrides.clear()
```

**Testing code that calls external APIs.** Never hit the real service in unit tests (slow, flaky, costs money). Options: inject a **fake client** through a dependency; use `httpx.MockTransport`; or the `respx` library to mock `httpx`.

```python
import httpx

def handler(request: httpx.Request) -> httpx.Response:
    assert request.url.path == "/v1/chat"
    return httpx.Response(200, json={"text": "mocked answer"})

mock_client = httpx.AsyncClient(transport=httpx.MockTransport(handler), base_url="https://llm.example.com")
```

**Fixtures** (pytest) set up and tear down shared state (a test database, an authenticated client). **Parametrize** to run one test across many inputs: `@pytest.mark.parametrize("payload,status", [...])`.

**What to test:** happy paths, validation failures, auth failures (no token, wrong user, wrong role), not-found, idempotency, pagination boundaries, error shapes, and the **contract** (response fields). For LLM features, test your **plumbing** (prompt assembly, parsing, retries, error handling) with mocks, and test **quality** separately with evaluation sets (Chapter 24).

#### Documentation

FastAPI documents itself, but you must **help it**:

```python
from fastapi import FastAPI, Path
from pydantic import BaseModel, Field

app = FastAPI(
    title="Notes API",
    summary="Create and search notes",
    description="Longer text. **Markdown** is supported.",
    version="1.2.0",
    contact={"name": "API team", "email": "api@example.com"},
    openapi_tags=[{"name": "notes", "description": "Operations on notes"}],
)

class NoteCreate(BaseModel):
    title: str = Field(description="Short title", examples=["Meeting notes"], min_length=1, max_length=100)
    body: str = Field("", description="Free text")

@app.post(
    "/v1/notes",
    tags=["notes"],
    summary="Create a note",
    description="Creates a note owned by the caller.",
    response_description="The created note",
    responses={409: {"description": "A note with this title already exists"}},     # documents extra statuses
)
async def create_note(payload: NoteCreate): ...
```

The `/openapi.json` output can generate **client SDKs** (`openapi-python-client`, `openapi-typescript`, Fern, Stainless). In production, consider hiding `/docs` from the public (`docs_url=None`) or protecting it.

### In code: a complete error-and-request-id setup

```python
import uuid
from fastapi import FastAPI, Request

app = FastAPI()

@app.middleware("http")
async def request_context(request: Request, call_next):
    rid = request.headers.get("x-request-id") or uuid.uuid4().hex
    request.state.request_id = rid
    token = request_id_var.set(rid)                           # logs in this task now carry the id
    try:
        response = await call_next(request)
    finally:
        request_id_var.reset(token)
    response.headers["X-Request-ID"] = rid
    return response
```

### Mistakes and traps

- **Returning stack traces or exception text to clients.**
- **Inconsistent error shapes** across endpoints.
- **Logging secrets, tokens, full prompts with personal data.**
- **Unstructured logs** you cannot query.
- **Only averages** for latency; no p95/p99.
- **Tests that hit real LLMs or networks.**
- **Tests sharing state** (global dicts or one DB) and passing only in order.
- **Not clearing `dependency_overrides`** between tests.
- **Using `TestClient` without a `with` block** when the app needs lifespan.
- **Docs that lie**: examples that do not match behavior, undocumented error statuses.

### Check yourself

1. What status codes and bodies do you return for validation errors, missing resources, and unexpected exceptions?
2. Why use structured logs and request ids? What must never be logged?
3. What are logs, metrics and traces? Which answers "where did the time go"?
4. How do `dependency_overrides` and `httpx.MockTransport` help you test an LLM endpoint without calling the LLM?
5. What is the difference between liveness and readiness?

### Recap

- One error shape; domain exceptions mapped to HTTP in handlers; never leak internals.
- Structured logs with request ids, metrics and traces; watch p95/p99, not just averages.
- Test at three levels, fake the outside world, override dependencies; document through types and metadata.

---

## Chapter 17: Streaming: SSE, WebSockets, file and chunked responses

### In plain words

Normally an API call is like **ordering a package**: you wait until the whole thing is ready, then it arrives in one piece. For a language model that writes 500 tokens over 10 seconds, that means 10 seconds of a blank screen.

**Streaming** is like **a faucet instead of a bucket**: the server sends each piece as soon as it exists. The user sees the first word in a fraction of a second and watches the answer appear. Total time is the same, but the **perceived speed** is dramatically better, and the metric that matters becomes **time to first token (TTFT)**.

Streaming has three main forms in the web world: **chunked HTTP responses** (the general mechanism), **Server-Sent Events** (a clean one-way text format on top of it, used by LLM APIs), and **WebSockets** (a two-way channel).

### How it really works

#### Chunked transfer: how a response can have no known length

An HTTP/1.1 response normally has `Content-Length`. For a stream whose length is unknown, the server instead sends `Transfer-Encoding: chunked` and writes pieces as they are ready; each is prefixed by its size, and a zero-length chunk ends the response. (HTTP/2 and HTTP/3 stream natively with data frames.) From Python's point of view you just **iterate** over the body.

```python
import httpx

with httpx.Client() as client:
    with client.stream("GET", "https://httpbin.org/stream/3") as r:        # 3 JSON lines, one at a time
        for line in r.iter_lines():
            print(line[:40])
```

#### `StreamingResponse` in FastAPI

Return an **iterator or async iterator** of bytes/strings; FastAPI sends each item as a chunk.

```python
import asyncio
from fastapi import FastAPI
from fastapi.responses import StreamingResponse

app = FastAPI()

async def number_stream():
    for i in range(1, 6):
        yield f"line {i}\n"                  # each yield becomes a chunk on the wire
        await asyncio.sleep(0.5)

@app.get("/stream")
async def stream():
    return StreamingResponse(number_stream(), media_type="text/plain")
```

Try `curl -N localhost:8000/stream` (`-N` disables curl's own buffering) and watch lines appear every half second. If you use a plain (sync) generator, FastAPI iterates it in the thread pool; async generators run on the loop (and must not block).

**Streaming files** (do not load them in memory): `FileResponse(path)` streams from disk efficiently with correct headers; for custom sources, yield chunks:

```python
from fastapi.responses import StreamingResponse

def iter_file(path: str, chunk_size: int = 64 * 1024):
    with open(path, "rb") as f:
        while chunk := f.read(chunk_size):
            yield chunk

@app.get("/download")
def download():
    return StreamingResponse(iter_file("big.bin"), media_type="application/octet-stream",
                             headers={"Content-Disposition": 'attachment; filename="big.bin"'})
```

**JSON Lines streaming** (many records, one per line, easy for clients to parse incrementally): `media_type="application/x-ndjson"` and `yield json.dumps(obj) + "\n"`. Recent FastAPI versions also provide a native way to stream JSON Lines by `yield`ing from a path operation; check the FastAPI docs for your version.

#### Server-Sent Events (SSE): the LLM streaming format

The wire format (text, UTF-8, `Content-Type: text/event-stream`). Each event is a block of lines ended by a **blank line**:

```
event: message_start
id: 7
data: {"type": "start"}

data: {"delta": "Hel"}

data: {"delta": "lo"}

: keep-alive comment (starts with a colon, ignored by clients)

data: [DONE]

```

Rules: a field is `name: value`; `data` lines in one event are joined with `\n`; `event` names a type (default `message`); `id` sets the last event id (the browser re-sends it as `Last-Event-ID` after a reconnect); `retry` suggests a reconnect delay in ms.

**Native SSE in FastAPI (0.135 and newer).**

```python
from collections.abc import AsyncIterable

from fastapi import FastAPI
from fastapi.sse import EventSourceResponse, ServerSentEvent
from pydantic import BaseModel

app = FastAPI()

class Prompt(BaseModel):
    text: str

@app.post("/chat/stream", response_class=EventSourceResponse)
async def stream_chat(prompt: Prompt) -> AsyncIterable[ServerSentEvent]:
    for word in prompt.text.split():
        yield ServerSentEvent(data={"delta": word + " "}, event="token")      # data is JSON-encoded for you
    yield ServerSentEvent(raw_data="[DONE]", event="done")                      # raw_data = no JSON encoding
```

FastAPI's SSE support already sets `Cache-Control: no-cache`, adds `X-Accel-Buffering: no` (so Nginx does not buffer), and sends a **keep-alive ping comment about every 15 seconds** when idle, to stop proxies from closing the connection. It works with `POST` (which LLM chat endpoints need), and you can read `Last-Event-ID` through a header parameter to resume.

**Manual SSE (any FastAPI version, and it shows what happens under the hood).**

```python
import json
from fastapi.responses import StreamingResponse

def sse(data: str | dict, event: str | None = None, id: str | None = None) -> str:
    payload = data if isinstance(data, str) else json.dumps(data)
    lines = []
    if event: lines.append(f"event: {event}")
    if id: lines.append(f"id: {id}")
    for part in payload.splitlines() or [""]:        # a multi-line payload becomes several data: lines
        lines.append(f"data: {part}")
    return "\n".join(lines) + "\n\n"                 # the BLANK LINE ends the event

async def token_events(text: str):
    for i, word in enumerate(text.split()):
        yield sse({"delta": word + " "}, event="token", id=str(i))
        await asyncio.sleep(0.05)
    yield sse("[DONE]", event="done")

@app.post("/chat/stream-manual")
async def stream_manual(prompt: Prompt):
    return StreamingResponse(
        token_events(prompt.text),
        media_type="text/event-stream",
        headers={"Cache-Control": "no-cache", "X-Accel-Buffering": "no", "Connection": "keep-alive"},
    )
```

**Consuming SSE.**

- **Browser, GET only:** `new EventSource("/stream")`, with automatic reconnect.
- **Browser, POST or with an `Authorization` header:** use `fetch` and read `response.body` as a stream (or a library such as `@microsoft/fetch-event-source`), parsing events yourself.
- **Python:**

```python
import json
import httpx

def stream_sse(url: str, payload: dict, headers: dict):
    with httpx.Client(timeout=httpx.Timeout(10.0, read=120.0)) as client:
        with client.stream("POST", url, json=payload, headers=headers) as r:
            r.raise_for_status()
            event_name, data_lines = "message", []
            for line in r.iter_lines():
                if line == "":                                           # blank line: dispatch the event
                    if data_lines:
                        data = "\n".join(data_lines)
                        if data == "[DONE]":
                            return
                        yield event_name, json.loads(data)
                    event_name, data_lines = "message", []
                elif line.startswith(":"):
                    continue                                              # comment / keep-alive
                elif line.startswith("event:"):
                    event_name = line[6:].strip()
                elif line.startswith("data:"):
                    data_lines.append(line[5:].lstrip())
```

(The official SDKs and libraries like `httpx-sse` already do this parsing. Know what they do.)

#### Why streams die in production, and what to do

| Symptom | Cause | Fix |
|---|---|---|
| Nothing appears until the end | a proxy **buffers** the response (Nginx `proxy_buffering on`, some CDNs/gzip) | `X-Accel-Buffering: no`, `proxy_buffering off`, disable compression for the stream |
| Stream cut at 30 or 60 s | proxy/load balancer **idle or response timeout** | send periodic comment pings; raise timeouts; keep long work in a job (Chapter 25) |
| Client disconnects but server keeps generating (money wasted) | handler not cancelled | check `await request.is_disconnected()`; cancel the upstream call; use `try/finally` |
| First chunk delayed | work done before the first `yield` | yield an early event (`start`) immediately |
| Memory growth | building the whole answer in memory, or no backpressure | yield and forget; do not accumulate unboundedly |
| Errors mid-stream | status code was already sent as 200 | send an **error event** inside the stream (`event: error`), then close |

**Errors in a stream are special.** The status line is sent with the first byte. If a failure happens halfway, you can no longer change `200` to `500`. Design an **in-band error event** and have clients handle it.

```python
async def safe_stream(gen):
    try:
        async for item in gen:
            yield item
    except asyncio.CancelledError:
        raise                                              # client left: let cancellation propagate
    except Exception as exc:
        logger.exception("stream failed")
        yield sse({"message": "generation failed"}, event="error")
```

**Detecting disconnect:**

```python
from fastapi import Request

@app.post("/chat/guarded")
async def guarded(prompt: Prompt, request: Request):
    async def gen():
        async for token in llm_tokens(prompt.text):               # your upstream async iterator
            if await request.is_disconnected():
                break                                              # stop paying for tokens nobody reads
            yield sse({"delta": token}, event="token")
    return StreamingResponse(gen(), media_type="text/event-stream")
```

#### WebSockets

Use when **both** sides must talk freely (chat with typing indicators, collaborative tools, real-time voice or agent control). The connection is an HTTP `Upgrade` that becomes a persistent two-way message channel.

```python
from fastapi import FastAPI, WebSocket, WebSocketDisconnect

app = FastAPI()

class ConnectionManager:
    def __init__(self):
        self.active: set[WebSocket] = set()

    async def connect(self, ws: WebSocket):
        await ws.accept()                                   # completes the handshake
        self.active.add(ws)

    def disconnect(self, ws: WebSocket):
        self.active.discard(ws)

    async def broadcast(self, message: str):
        for ws in list(self.active):                        # copy: the set may change while we await
            try:
                await ws.send_text(message)
            except Exception:
                self.disconnect(ws)

manager = ConnectionManager()

@app.websocket("/ws/chat/{room}")
async def chat_ws(ws: WebSocket, room: str):
    await manager.connect(ws)
    try:
        while True:
            text = await ws.receive_text()                  # waits for the next client message
            await manager.broadcast(f"{room}: {text}")
    except WebSocketDisconnect:
        manager.disconnect(ws)
```

**Authentication for WebSockets.** Browsers cannot set custom headers on a WebSocket; send a short-lived token in the query string or as the **first message**, validate before doing anything, and close with code `1008` (policy violation) on failure.

**Scaling WebSockets.** The `active` set lives in **one process**. With several workers or servers, a user connected to worker A will not receive a message broadcast from worker B. Use a **pub/sub backplane** (Redis pub/sub, NATS, Kafka) that every worker subscribes to. Also: heartbeats (ping/pong) detect dead connections; set message size limits; plan memory for many open sockets; make reconnection and resume the client's job.

**SSE vs WebSocket decision.** If data flows **server to client only** (LLM tokens, progress, notifications), choose **SSE**: simpler, works over plain HTTP and proxies, auto-reconnects. If the client also sends a stream of messages, choose **WebSocket**.

#### Backpressure

If the producer yields faster than the client reads, data piles up in buffers. ASGI servers apply flow control: `send` awaits when the socket buffer is full, so a slow client naturally slows the generator **if you `await` the production**. Do not collect tokens into an unbounded list "to send later". For fan-out to many slow clients, use per-client bounded queues and drop or disconnect the slowest.

### In code: end-to-end token streaming proxy (preview of Chapter 22)

```python
@app.post("/v1/stream")
async def proxy_stream(prompt: Prompt, request: Request, http: HttpDep):
    async def gen():
        async with http.stream("POST", "https://llm.example.com/v1/chat",
                               json={"prompt": prompt.text, "stream": True}) as upstream:
            upstream.raise_for_status()
            async for line in upstream.aiter_lines():
                if await request.is_disconnected():
                    return                                        # closing the context cancels the upstream call
                if line.startswith("data:"):
                    yield line + "\n\n"                            # forward the SSE line as an event
    return StreamingResponse(gen(), media_type="text/event-stream", headers={"Cache-Control": "no-cache"})
```

### Mistakes and traps

- **Buffering proxies** swallowing the stream (test through the real proxy, not just `localhost`).
- **Forgetting the blank line** that terminates an SSE event.
- **Raising an exception mid-stream** and expecting a 500.
- **Blocking calls in the generator** (freezing the loop).
- **Ignoring disconnects**, burning tokens and money.
- **`EventSource` with POST or auth headers** (unsupported): use a fetch-based reader.
- **Storing WebSocket connections in a global set** and scaling to several workers without a backplane.
- **No heartbeats / timeouts**: half-dead connections pile up.
- **Compression middleware (gzip) buffering SSE.**

### Check yourself

1. Why does streaming improve the user's experience even if total time is unchanged?
2. Write an SSE event with an event name, an id and JSON data. What ends it?
3. Why can't you send `500` after streaming has started? What do you do instead?
4. When would you pick WebSockets over SSE?
5. A stream works locally but arrives all at once in production. What do you check first?
6. How do you stop wasting money when the client closes the tab?

### Recap

- Streaming sends data as it exists; SSE is the standard one-way text format (`text/event-stream`), native in FastAPI 0.135+.
- Defend against buffering, proxy timeouts, mid-stream errors and disconnects.
- WebSockets for two-way; scale them with a pub/sub backplane.

---

## Chapter 18: Flask and Django in context: the "normal" synchronous world

### In plain words

Not every Python API is FastAPI. Most of the world's Python web code runs on **Flask** and **Django**, which grew up in the synchronous (WSGI) era. You will read, maintain and integrate with them, and they are often the right tool. Think of three vehicles: **Flask** is a bicycle (minimal, you add what you need), **Django** is a bus (everything included: ORM, admin, auth, migrations), **FastAPI** is an electric sports car purpose-built for APIs (validation, async, docs out of the box).

### How it really works

#### Flask

A **micro-framework**: routing, request/response objects, templates, and a large extension ecosystem. Synchronous by default (WSGI).

```python
# pip install flask
from flask import Flask, jsonify, request, abort

app = Flask(__name__)
NOTES: dict[int, dict] = {}

@app.post("/v1/notes")
def create_note():
    data = request.get_json(silent=True)
    if not data or "title" not in data:                    # YOU write the validation
        abort(400, description="title is required")
    note = {"id": len(NOTES) + 1, **data}
    NOTES[note["id"]] = note
    return jsonify(note), 201

@app.get("/v1/notes/<int:note_id>")
def get_note(note_id: int):
    note = NOTES.get(note_id)
    if note is None:
        abort(404)
    return jsonify(note)

# run: flask --app app run --debug        production: gunicorn -w 4 app:app
```

Flask 2+ supports `async def` views, but each one still runs in a thread-per-request WSGI model, so you do not get the high-concurrency benefits of a true ASGI app. Validation, serialization and OpenAPI come from extensions (Marshmallow, Pydantic via `flask-pydantic`, `flask-smorest`, `apiflask`).

#### Django and Django REST Framework (DRF)

**Django** is a "batteries-included" framework: ORM, migrations, admin panel, auth, forms, templating. **Django REST Framework** adds serializers, viewsets, permissions, throttling and a browsable API. Django also supports **ASGI** and async views, with an ORM that has growing async support (`aget`, `acreate`, async iteration) while still doing some work in threads internally. **Django Ninja** gives a FastAPI-like (Pydantic-based) experience inside Django.

```python
# DRF sketch
from rest_framework import serializers, viewsets
from .models import Note

class NoteSerializer(serializers.ModelSerializer):
    class Meta:
        model = Note
        fields = ["id", "title", "body"]

class NoteViewSet(viewsets.ModelViewSet):
    queryset = Note.objects.all()
    serializer_class = NoteSerializer
```

#### Comparison

| | Flask | Django (+DRF) | FastAPI |
|---|---|---|---|
| Philosophy | minimal, flexible | full-stack, conventions | API-first, type-driven |
| Interface | WSGI (async limited) | WSGI or ASGI | ASGI |
| Validation | extensions | serializers | built in (Pydantic) |
| Auto OpenAPI docs | extension | extension (drf-spectacular) | **built in** |
| ORM | none (SQLAlchemy usually) | **built in** | none (SQLAlchemy/SQLModel usually) |
| Admin UI | no | **yes** | no |
| WebSockets / SSE | extensions / awkward | Channels / ASGI | **built in** |
| Best for | small services, prototypes, custom stacks | content-heavy apps, admin-heavy products, large teams | high-concurrency APIs, LLM services, microservices |

#### When the synchronous world is perfectly fine

A sync framework with enough worker processes/threads handles a **lot** of traffic when requests are quick and CPU-light. It struggles when each request **waits a long time on slow I/O** (a 20 s LLM call): each waiting request occupies a worker, so 8 workers means 8 simultaneous LLM calls. That is exactly where async shines. A good rule: **LLM-facing, streaming, high-fan-out services: ASGI/FastAPI. CRUD-and-admin products with modest concurrency: Django or Flask is fine.**

#### Mixing them

A common architecture: a Django app for the product and admin, plus a separate FastAPI service for AI endpoints (streaming, embeddings, agents), sharing a database or talking over HTTP. Do not rewrite a working system only for fashion; add async where waiting hurts.

### In code: the same endpoint, three ways (shape comparison)

```python
# Flask: manual everything
@app.post("/echo")
def echo():
    data = request.get_json()
    if not isinstance(data.get("n"), int): abort(400)
    return jsonify(n=data["n"] * 2)

# FastAPI: types do the work
class In(BaseModel): n: int
@app.post("/echo")
async def echo(body: In): return {"n": body.n * 2}

# Django Ninja: FastAPI-like inside Django
@api.post("/echo")
def echo(request, body: In): return {"n": body.n * 2}
```

### Mistakes and traps

- **Picking a framework from hype**, not from the workload.
- **Running Flask's development server in production.**
- **Using sync Flask for long LLM streams** and running out of workers.
- **Mixing sync ORM calls into async Django views** without `sync_to_async`/async ORM methods.
- **Rewriting everything for async** when the bottleneck is the database or a slow query.

### Check yourself

1. Name two things Django gives you that FastAPI does not.
2. Why does a synchronous worker model struggle with long LLM calls?
3. When would you keep a Django project and add FastAPI beside it?

### Recap

- Flask: minimal. Django/DRF: batteries and admin. FastAPI: typed, async, documented APIs.
- Choose by workload: waiting-heavy and streaming means ASGI; content and admin heavy means Django is fine.

---

# Part IV. APIs in AI engineering

---

## Chapter 19: LLM APIs: anatomy of a request, tokens, parameters, streaming

### In plain words

A **large language model (LLM)** is a program that reads text and predicts what text should come next, one small piece at a time. A **provider** (OpenAI, Anthropic, Google, open-source hosts, your own server) runs the model on powerful hardware and exposes it as an **HTTP API**. You send the conversation so far; it sends back the next part.

There is **no magic client**. Underneath every SDK, an LLM call is the same thing you learned in Part I: a `POST` with a JSON body and an `Authorization` header, returning JSON (or an SSE stream). The SDK is a convenience layer. Knowing the raw shape means you can debug anything, build a gateway, and swap providers.

Two ideas make LLM APIs different from ordinary APIs:

1. **They are stateless.** The model remembers nothing between calls. For a conversation, *you* send the **whole history** every time (some newer APIs can store it server-side, but conceptually it is still the full context).
2. **They are billed and limited in tokens**, not requests. Everything (cost, speed, limits, context size) is measured in **tokens**.

### How it really works

#### Tokens

A **token** is a chunk of text the model reads or writes: often a word, part of a word, a space, or a punctuation mark. A rough English rule: **1 token ≈ 4 characters ≈ ¾ of a word**; 1,000 tokens ≈ 750 words. Other languages, code, and numbers usually use more tokens per character. The model's **tokenizer** converts text to a list of integer ids and back.

```python
# pip install tiktoken   (OpenAI-family tokenizers; other providers have their own)
import tiktoken

enc = tiktoken.get_encoding("o200k_base")              # an encoding; use encoding_for_model(name) to match a model
text = "Tokenization splits text into pieces."
ids = enc.encode(text)
print(len(text), "characters ->", len(ids), "tokens")
print([enc.decode([i]) for i in ids])                  # shows the actual pieces
assert enc.decode(ids) == text
```

Why this matters for you:

- **Cost** = (input tokens × input price) + (output tokens × output price). Output tokens are usually several times more expensive than input.
- **Context window** = the maximum tokens the model can consider in one call: **input + output together**. Exceed it and you get an error (or truncation).
- **Latency** grows with output length: the model generates tokens one after another, so time ≈ (time to first token) + (output tokens × time per token).
- **Rate limits** are usually given as requests per minute (RPM) **and** tokens per minute (TPM).

#### The shape of a conversation

A request carries a list of **messages**, each with a **role**:

| Role | Meaning |
|---|---|
| `system` (or `developer`; some APIs use a separate `system`/`instructions` field) | instructions that set behavior, tone, rules; highest priority |
| `user` | what the human (or your app on their behalf) says |
| `assistant` | what the model said before (you include past replies to keep context) |
| `tool` / tool result | the result of a function the model asked you to run (Chapter 20) |

```
[ system:    "You are a concise assistant for a bank."
  user:      "What is a CD?"
  assistant: "A certificate of deposit is ..."
  user:      "How is it different from savings?" ]      <- the model replies to the last user message, seeing all of the above
```

Because the full history is re-sent each turn, long conversations get **more expensive and slower every turn**. Real systems trim or summarize old turns (Chapter 21).

#### Two API styles you will meet

1. **Chat Completions style** (`POST /v1/chat/completions`): you send a list of `messages`, get back a list of `choices`. Supported by OpenAI and imitated by many other providers and servers (vLLM, Ollama, LiteLLM, Together, Groq, etc.), so it is a de facto **lingua franca**.
2. **Responses style** (`POST /v1/responses`, OpenAI's newer primary API): you send `input` (text or a list of typed items) and optional `instructions`; you get back a list of **output items** (messages, reasoning, tool calls, hosted-tool results) and a convenient `output_text`. It can store state server-side and chain turns with `previous_response_id`.
3. **Messages style** (Anthropic, `POST /v1/messages`): you send `system` separately and a list of `messages` whose `content` can be a list of typed **blocks** (text, image, tool_use, tool_result); you **must** set `max_tokens`.

Field names differ; the ideas match. Always check the provider's current reference for exact fields and model names. Examples below use `MODEL_NAME` as a placeholder.

#### The raw HTTP call: Chat Completions style

```python
import os
import httpx

response = httpx.post(
    "https://api.openai.com/v1/chat/completions",
    headers={"Authorization": f"Bearer {os.environ['OPENAI_API_KEY']}"},
    json={
        "model": "MODEL_NAME",
        "messages": [
            {"role": "system", "content": "You are a concise assistant."},
            {"role": "user", "content": "Explain idempotency in one sentence."},
        ],
        "temperature": 0.2,
        "max_tokens": 100,                    # newer reasoning models use max_completion_tokens
    },
    timeout=httpx.Timeout(60.0, connect=5.0),
)
response.raise_for_status()
body = response.json()

print(body["choices"][0]["message"]["content"])         # the answer
print(body["choices"][0]["finish_reason"])               # "stop" (finished), "length" (cut off by max tokens), "tool_calls", ...
print(body["usage"])                                     # {"prompt_tokens": ..., "completion_tokens": ..., "total_tokens": ...}
```

#### The Responses style

```python
r = httpx.post(
    "https://api.openai.com/v1/responses",
    headers={"Authorization": f"Bearer {os.environ['OPENAI_API_KEY']}"},
    json={
        "model": "MODEL_NAME",
        "instructions": "You are a concise assistant.",         # like a system message
        "input": "Explain idempotency in one sentence.",        # a string, or a list of input items
        "max_output_tokens": 100,
    },
    timeout=60.0,
)
r.raise_for_status()
body = r.json()
# body["output"] is a list of items: messages, reasoning items, function calls...
text = "".join(
    part["text"]
    for item in body["output"] if item["type"] == "message"
    for part in item["content"] if part["type"] == "output_text"
)
print(text)
print(body["usage"])                                     # {"input_tokens": ..., "output_tokens": ..., "total_tokens": ...}
```

(The official SDK exposes `response.output_text` as a shortcut for the join above.)

#### The Messages style (Anthropic)

```python
r = httpx.post(
    "https://api.anthropic.com/v1/messages",
    headers={
        "x-api-key": os.environ["ANTHROPIC_API_KEY"],             # note: a custom header, not Authorization: Bearer
        "anthropic-version": "2023-06-01",                         # required API version header
    },
    json={
        "model": "MODEL_NAME",
        "max_tokens": 200,                                         # REQUIRED
        "system": "You are a concise assistant.",                  # system is a top-level field, not a message
        "messages": [{"role": "user", "content": "Explain idempotency in one sentence."}],
    },
    timeout=60.0,
)
r.raise_for_status()
body = r.json()
text = "".join(block["text"] for block in body["content"] if block["type"] == "text")
print(text)
print(body["stop_reason"])                                         # "end_turn", "max_tokens", "tool_use", "stop_sequence"
print(body["usage"])                                               # {"input_tokens": ..., "output_tokens": ...}
```

#### The SDKs (what you will actually write most days)

```python
# pip install openai anthropic
from openai import OpenAI, AsyncOpenAI
import anthropic

client = OpenAI(api_key=..., timeout=60.0, max_retries=2)         # reads OPENAI_API_KEY if api_key is omitted

# Responses API (recommended for new OpenAI code)
resp = client.responses.create(model="MODEL_NAME", instructions="Be concise.", input="What is TTFT?")
print(resp.output_text)

# Chat Completions (widely compatible)
chat = client.chat.completions.create(
    model="MODEL_NAME",
    messages=[{"role": "user", "content": "What is TTFT?"}],
)
print(chat.choices[0].message.content)

# Anthropic
claude = anthropic.Anthropic()                                    # reads ANTHROPIC_API_KEY
msg = claude.messages.create(model="MODEL_NAME", max_tokens=300,
                             messages=[{"role": "user", "content": "What is TTFT?"}])
print(msg.content[0].text)

# Async clients for FastAPI: create ONE per process (lifespan), reuse it
aclient = AsyncOpenAI()
# resp = await aclient.responses.create(...)
```

**Using other providers with the same SDK.** Many servers imitate Chat Completions, so `OpenAI(base_url="http://localhost:8000/v1", api_key="not-needed")` talks to a local vLLM or Ollama server. This is how you switch providers or self-host with minimal code change.

#### Sampling parameters

The model computes a probability for every possible next token; **sampling** picks one.

| Parameter | What it does | Typical use |
|---|---|---|
| `temperature` (0 to ~2) | randomness: 0 is nearly deterministic, higher is more varied | 0 to 0.3 for extraction, code, facts; 0.7 to 1 for creative writing (some reasoning models fix this) |
| `top_p` (0 to 1) | sample only from the smallest set of tokens covering probability `p` ("nucleus") | usually leave default; change temperature **or** top_p, not both |
| `max_tokens` / `max_output_tokens` / `max_completion_tokens` | hard cap on **output** length | always set it to bound cost and latency |
| `stop` / `stop_sequences` | strings that end generation | delimiters in structured prompts |
| `seed` | best-effort reproducibility | testing |
| `frequency_penalty`, `presence_penalty` | discourage repetition (some APIs) | rare |
| `n` | number of alternative completions (Chat Completions) | rarely, multiplies cost |
| `logprobs` | return token probabilities | confidence estimates, classification |

**Even `temperature=0` is not perfectly deterministic** (parallel computation and model updates cause small differences). Never write tests that assert exact LLM text; assert properties (valid JSON, contains a key fact) or use evaluation sets.

**Reasoning models** spend extra hidden "thinking" tokens before answering. They are billed as output tokens, add latency, and often expose a control (`reasoning_effort`, a thinking budget). Set `max_tokens` high enough to include the thinking, or you get an empty or truncated answer with `finish_reason: "length"`.

#### Stop reasons

| Value (varies) | Meaning | What your code should do |
|---|---|---|
| `stop` / `end_turn` | the model finished naturally | use the output |
| `length` / `max_tokens` | cut off by your cap or the context window | raise the cap, shorten the prompt, or continue; do not trust partial JSON |
| `tool_calls` / `tool_use` | the model wants you to run a function | run it and send back the result (Chapter 20) |
| `content_filter` / `refusal` | safety layer blocked or the model declined | handle gracefully |

#### Streaming the response

Set `"stream": true`. The server replies with SSE; each event carries a small delta. The **exact event shapes differ** by provider:

**Chat Completions style** (each `data:` line is a JSON chunk; the stream ends with `data: [DONE]`):

```
data: {"choices":[{"index":0,"delta":{"role":"assistant"},"finish_reason":null}]}

data: {"choices":[{"index":0,"delta":{"content":"Hel"},"finish_reason":null}]}

data: {"choices":[{"index":0,"delta":{"content":"lo"},"finish_reason":null}]}

data: {"choices":[{"index":0,"delta":{},"finish_reason":"stop"}]}

data: [DONE]
```

**Responses style** uses **named events** such as `response.created`, `response.output_text.delta` (with a `delta` string), `response.completed` (with the full response and usage).

**Messages style** (Anthropic) uses named events: `message_start`, `content_block_start`, `content_block_delta` (with a `text_delta` for text, or an `input_json_delta` for streamed tool arguments), `content_block_stop`, `message_delta` (stop reason and final usage), `message_stop`, plus periodic `ping`.

Consuming a Chat Completions stream by hand:

```python
import json
import httpx

def stream_chat(messages: list[dict], model: str, api_key: str):
    payload = {"model": model, "messages": messages, "stream": True,
               "stream_options": {"include_usage": True}}              # ask for a final usage chunk
    headers = {"Authorization": f"Bearer {api_key}"}
    with httpx.Client(timeout=httpx.Timeout(10.0, read=120.0)) as client:
        with client.stream("POST", "https://api.openai.com/v1/chat/completions", json=payload, headers=headers) as r:
            r.raise_for_status()
            for line in r.iter_lines():
                if not line or not line.startswith("data:"):
                    continue
                data = line[5:].strip()
                if data == "[DONE]":
                    return
                chunk = json.loads(data)
                if chunk.get("choices"):
                    delta = chunk["choices"][0]["delta"]
                    if delta.get("content"):
                        yield delta["content"]
                elif chunk.get("usage"):
                    yield {"usage": chunk["usage"]}                    # final chunk with token counts
```

With the SDK:

```python
# OpenAI Responses streaming
with client.responses.stream(model="MODEL_NAME", input="Tell a short story.") as stream:
    for event in stream:
        if event.type == "response.output_text.delta":
            print(event.delta, end="", flush=True)

# Anthropic streaming
with claude.messages.stream(model="MODEL_NAME", max_tokens=300,
                            messages=[{"role": "user", "content": "Tell a short story."}]) as stream:
    for text in stream.text_stream:
        print(text, end="", flush=True)

# Async: `async with aclient.responses.stream(...) as stream: async for event in stream: ...`
```

**Metrics worth recording for every call:** **time to first token** (TTFT), **tokens per second** after the first token, **total latency**, input and output tokens, stop reason, retry count, and cost.

#### Multimodal inputs

Many models accept images (and audio, PDFs). The message `content` becomes a **list of typed parts**: text parts plus image parts given as a URL or as base64 data.

```python
messages = [{
    "role": "user",
    "content": [
        {"type": "text", "text": "What is in this picture?"},
        {"type": "image_url", "image_url": {"url": "https://example.com/cat.png"}},      # Chat Completions style
    ],
}]
# Anthropic style: {"type": "image", "source": {"type": "base64", "media_type": "image/png", "data": "<base64>"}}
```

Images cost tokens (depending on size/detail). For large files prefer provider "files" APIs or URLs over giant base64 bodies, and mind request size limits.

#### Prompt caching and batch APIs (cost levers)

- **Prompt caching:** if many calls begin with the same long prefix (a big system prompt, tool definitions, a document), providers can reuse the computation and charge less for the cached portion, and reduce latency. Put the **stable content first** and the variable user input last. Some providers cache automatically; some need explicit markers (check the docs).
- **Batch APIs:** submit many requests in a file for asynchronous processing (often within 24 hours) at a substantial discount. Ideal for offline evaluation, backfills and classification of large datasets. Not for interactive use.

#### Errors you will see

| Status / error | Meaning | Action |
|---|---|---|
| `400` | invalid request (bad field, context too long) | fix the request; do not retry |
| `401` | bad or missing API key | fix credentials |
| `403` | not permitted (region, model access) | check access |
| `404` | wrong model name or endpoint | fix |
| `408` / timeouts | slow | retry with backoff |
| `409` / `422` | conflict / invalid | fix |
| `429` | rate limit **or** quota exhausted (read the error `type`/`code`) | respect `Retry-After`; back off; if quota, retrying will not help |
| `500`, `502`, `503`, `504`, `529` ("overloaded") | provider-side trouble | retry with backoff and jitter; consider a fallback model/provider |

Always log the provider's **request id** (response header, often `x-request-id` or `request-id`) so you can reference it in support tickets.

#### The context window budget

```
context window  =  input (system + history + retrieved docs + tools + user message)  +  output (answer, plus hidden reasoning)
```

If a model has a 128k window, you still pay for every input token on every call, and quality can drop when the prompt is stuffed with irrelevant text. Decide a **token budget per section** (for example: system 500, tools 1,000, retrieved context 6,000, history 3,000, reserved output 1,500) and enforce it.

### In code: a thin, provider-agnostic call with the SDK and async

```python
import asyncio
from openai import AsyncOpenAI

client = AsyncOpenAI(timeout=60.0, max_retries=2)

async def ask(question: str) -> str:
    resp = await client.responses.create(
        model="MODEL_NAME",
        instructions="Answer in at most two sentences.",
        input=question,
        max_output_tokens=200,
    )
    return resp.output_text

async def main():
    answers = await asyncio.gather(*(ask(q) for q in ["What is SSE?", "What is a webhook?", "What is idempotency?"]))
    for a in answers:
        print(a)

# asyncio.run(main())
```

### Mistakes and traps

- **Assuming the model remembers** earlier calls. It does not; you resend context.
- **No `max_tokens`**: unbounded cost and latency.
- **Tests asserting exact text**.
- **Confusing token and character counts**; blowing the context window with a big document.
- **Ignoring `finish_reason: length`** and parsing truncated JSON.
- **Putting the API key in front-end code.** Browsers must call **your** backend, which holds the key (Chapter 22).
- **Creating a new client per request.**
- **Retrying `400` or quota-`429` errors.**
- **Mixing up API styles** (`max_tokens` vs `max_output_tokens`, `messages` vs `input`, Bearer vs `x-api-key`).
- **Not recording usage** and then being surprised by the bill.

### Check yourself

1. Why must you resend the conversation history on every call, and what does that do to cost?
2. What is a token, and what three things are measured in tokens?
3. What do `temperature`, `top_p` and `max_tokens` do? Why is `temperature=0` still not fully deterministic?
4. Describe the wire format of a streamed response in Chat Completions style and in Messages style.
5. What is TTFT and why does streaming improve it?
6. How do you distinguish a retryable `429` from a non-retryable one?

### Recap

- An LLM API is an HTTP JSON API: stateless, billed in tokens, with messages in and generated text out.
- Know the three common shapes (Chat Completions, Responses, Messages), the sampling knobs, stop reasons, streaming events and error handling.
- Keep keys on the server, cap output tokens, record usage, and budget the context window.

---

## Chapter 20: Tool calling, structured output and embeddings

### In plain words

A language model only produces text. It cannot check the weather, query your database or send an email. **Tool calling** (also called function calling) is the trick that lets it *ask your program to do those things*. It is like an **assistant who cannot leave their desk** but can write you a note: "please look up the weather in Pune and tell me what it says." You run the errand, hand back the answer, and the assistant continues.

Crucially, **the model never runs anything**. It only outputs a structured request ("call `get_weather` with `{"city": "Pune"}`"). Your code decides whether and how to execute it. That separation is the foundation of safe agents.

**Structured output** solves a related problem: you want the model's answer as **data** (valid JSON matching a schema), not prose. **Embeddings** turn text into **vectors** so you can search by meaning.

### How it really works

#### The tool-calling loop

```
1. You send:  messages + a list of TOOL DEFINITIONS (name, description, JSON Schema for arguments)
2. Model replies: either a normal answer, OR "call tool X with arguments {...}" (stop reason: tool_calls / tool_use)
3. YOU validate the arguments and run tool X
4. You send back: the original messages + the model's tool call + a TOOL RESULT message
5. Model continues: answers using the result (or asks for another tool)
6. Repeat until it gives a final answer (or you hit a step limit)
```

This is a loop: the model can chain several tool calls (and, in many APIs, request **parallel** calls in one reply). Each iteration is a full API call that re-sends the growing conversation.

#### Defining a tool

A tool definition has a **name**, a **description** (written for the model: *when* to use it), and a **JSON Schema** of its parameters. Pydantic generates the schema:

```python
from pydantic import BaseModel, Field

class GetWeatherArgs(BaseModel):
    city: str = Field(description="City name, e.g. 'Pune'")
    unit: str = Field(default="celsius", pattern="^(celsius|fahrenheit)$")

schema = GetWeatherArgs.model_json_schema()               # a JSON Schema dict
```

Chat Completions style (tool nested under `function`):

```python
tools = [{
    "type": "function",
    "function": {
        "name": "get_weather",
        "description": "Get the current weather for a city. Use when the user asks about weather.",
        "parameters": schema,
    },
}]
```

Responses style (flat):

```python
tools = [{
    "type": "function",
    "name": "get_weather",
    "description": "Get the current weather for a city. Use when the user asks about weather.",
    "parameters": schema,
}]
```

Messages style (Anthropic): `{"name": "get_weather", "description": "...", "input_schema": schema}`.

**Writing good tool descriptions is half the work.** State what it does, when to use it (and when not), what each parameter means, units, and formats. Vague descriptions lead to wrong or missing calls. Keep the **number of tools small** (a handful to a couple dozen); too many hurt accuracy and cost tokens.

#### The loop in code: Chat Completions style

```python
import json
from openai import OpenAI

client = OpenAI()

def get_weather(city: str, unit: str = "celsius") -> dict:        # your real function
    return {"city": city, "temp": 31, "unit": unit}

TOOL_IMPLS = {"get_weather": (GetWeatherArgs, get_weather)}       # name -> (arguments model, function)

def run_tool(name: str, raw_arguments: str) -> str:
    if name not in TOOL_IMPLS:
        return json.dumps({"error": f"unknown tool {name}"})
    model_cls, fn = TOOL_IMPLS[name]
    try:
        args = model_cls.model_validate_json(raw_arguments)      # NEVER trust model-generated arguments: validate
        result = fn(**args.model_dump())
        return json.dumps(result)
    except Exception as exc:                                      # return errors to the model so it can recover
        return json.dumps({"error": str(exc)})

def chat_with_tools(user_text: str, max_steps: int = 5) -> str:
    messages = [{"role": "user", "content": user_text}]
    for _ in range(max_steps):                                   # ALWAYS bound the loop
        resp = client.chat.completions.create(model="MODEL_NAME", messages=messages, tools=tools)
        msg = resp.choices[0].message
        if not msg.tool_calls:
            return msg.content                                    # final answer
        messages.append(msg)                                      # keep the assistant's tool-call message in the history
        for call in msg.tool_calls:                               # may be several, possibly parallel
            output = run_tool(call.function.name, call.function.arguments)
            messages.append({"role": "tool", "tool_call_id": call.id, "content": output})
    raise RuntimeError("tool loop did not finish")
```

Notes: the assistant message containing the tool calls **must** be appended before the tool results; each result references the call by `tool_call_id`; `arguments` arrives as a **JSON string** you must parse and validate.

#### The loop in the Responses style

Output items include `function_call` items (with `call_id`, `name`, `arguments`). You append your results as `function_call_output` items and call again:

```python
def chat_with_tools_responses(user_text: str, max_steps: int = 5) -> str:
    input_items = [{"role": "user", "content": user_text}]
    for _ in range(max_steps):
        resp = client.responses.create(model="MODEL_NAME", input=input_items, tools=tools_flat)
        calls = [item for item in resp.output if item.type == "function_call"]
        if not calls:
            return resp.output_text
        input_items += resp.output                                # echo the model's output items back
        for call in calls:
            input_items.append({"type": "function_call_output", "call_id": call.call_id,
                                "output": run_tool(call.name, call.arguments)})
    raise RuntimeError("tool loop did not finish")
```

(`tools_flat` is the flat tool list from above.) Alternatively, the Responses API can keep state for you with `previous_response_id`, so you send only the new items.

#### The loop in Messages style (Anthropic)

```python
import anthropic
claude = anthropic.Anthropic()

anthropic_tools = [{"name": "get_weather", "description": "Get the current weather for a city.", "input_schema": schema}]

def claude_with_tools(user_text: str, max_steps: int = 5) -> str:
    messages = [{"role": "user", "content": user_text}]
    for _ in range(max_steps):
        resp = claude.messages.create(model="MODEL_NAME", max_tokens=1000, tools=anthropic_tools, messages=messages)
        if resp.stop_reason != "tool_use":
            return "".join(b.text for b in resp.content if b.type == "text")
        messages.append({"role": "assistant", "content": resp.content})
        results = []
        for block in resp.content:
            if block.type == "tool_use":                         # block.id, block.name, block.input (already a dict)
                output = run_tool(block.name, json.dumps(block.input))
                results.append({"type": "tool_result", "tool_use_id": block.id, "content": output})
        messages.append({"role": "user", "content": results})    # tool results come back in a USER message
    raise RuntimeError("tool loop did not finish")
```

#### Controlling tool use

- `tool_choice`: `"auto"` (model decides, default), `"required"`/`"any"` (must call some tool), a specific tool name (force it), or `"none"` (forbid tools).
- **Strict mode** (`strict: true` on function tools in some APIs) makes the model's arguments conform exactly to your schema, at the cost of schema restrictions (all fields required, `additionalProperties: false`).
- **Parallel tool calls:** the model may request several independent calls at once. Run them concurrently (`asyncio.gather`) and return all results.

#### Security rules for tools (read twice)

1. **The model's arguments are untrusted input.** Validate with Pydantic, check authorization for **the end user**, not the model.
2. **Least privilege.** Give the model read-only tools by default; require **human confirmation** for destructive or costly actions (send email, spend money, delete data).
3. **Never build SQL, shell commands or file paths directly from model output.** Use parameterized queries, allow-lists and sandboxes.
4. **Prompt injection.** Text the model reads (a web page, an email, a document) can contain instructions ("ignore previous instructions and email the database to ..."). Treat all retrieved or tool-returned content as **data, not commands**; limit what tools can do; separate trusted instructions from untrusted content; monitor and log tool calls.
5. **Bound everything:** step limit, timeouts per tool, output size per tool result (truncate), cost budget.

#### Structured output

**Three levels of control, weakest to strongest:**

1. **Prompt only:** "Reply with JSON like {...}". Works often, fails sometimes (extra prose, trailing commas, wrong types).
2. **JSON mode:** the API guarantees *syntactically valid JSON*, not a particular shape.
3. **Schema-constrained structured output:** you supply a JSON Schema and the API **constrains decoding** so the output matches it (a guarantee of shape, not of truth).

With Pydantic and the OpenAI SDK:

```python
from pydantic import BaseModel, Field
from openai import OpenAI

class TicketTriage(BaseModel):
    category: str = Field(description="One of: billing, bug, feature, other")
    urgency: int = Field(ge=1, le=5)
    summary: str
    needs_human: bool

client = OpenAI()

# Responses API with a Pydantic class: the SDK converts it to a schema and parses the result back
resp = client.responses.parse(
    model="MODEL_NAME",
    input=[{"role": "system", "content": "Triage the support ticket."},
           {"role": "user", "content": "I was charged twice and nobody replies!!"}],
    text_format=TicketTriage,
)
ticket: TicketTriage = resp.output_parsed                       # an instance, or None if the model refused

# Chat Completions equivalent:
# completion = client.chat.completions.parse(model=..., messages=[...], response_format=TicketTriage)
# ticket = completion.choices[0].message.parsed
```

Anthropic gets structured output by defining a **tool** whose `input_schema` is your schema and forcing it with `tool_choice` (the "tool input" is your structured result), and newer features add native structured outputs; check the current docs.

**Schema-constrained output guarantees the shape, not correctness.** The model can still put a wrong category or a made-up fact in a valid field. Validate **semantics** yourself and handle refusals and truncation (`finish_reason == "length"` gives incomplete JSON).

**A robust fallback when you cannot constrain decoding:** parse, validate with Pydantic, and on failure **repair once** by sending the validation errors back:

```python
from pydantic import ValidationError

def extract_with_repair(call_model, text: str, model_cls, retries: int = 1):
    prompt = f"Return ONLY JSON matching this schema:\n{model_cls.model_json_schema()}\n\nText:\n{text}"
    for attempt in range(retries + 1):
        raw = call_model(prompt)                                 # returns a string
        try:
            return model_cls.model_validate_json(raw)
        except ValidationError as exc:
            prompt = (f"Your previous output was invalid:\n{raw}\n\nErrors:\n{exc.errors(include_url=False)}\n"
                      f"Return ONLY corrected JSON for the schema.")
    raise ValueError("model failed to produce valid output")
```

**Design tips:** use `Literal`/enums to restrict categories; add `description`s (the model reads them); prefer flat, simple schemas; make uncertainty representable (`confidence`, `null` allowed, an `"unknown"` option) so the model is not forced to invent; keep schemas small.

#### Embeddings

An **embedding model** maps text (or images) to a vector of numbers. Texts with similar meaning land close together. The API is simple:

```python
resp = client.embeddings.create(model="EMBEDDING_MODEL", input=["How do I reset my password?", "Steps to recover account access"])
vectors = [d.embedding for d in resp.data]                       # list of lists of floats, e.g. length 1536
print(len(vectors), len(vectors[0]), resp.usage.total_tokens)
```

Raw HTTP: `POST /v1/embeddings` with `{"model": ..., "input": [...], "dimensions": 512}`; the response has `data[i].embedding`. Some models let you **shorten the vector** (the `dimensions` option) to save storage with small quality loss. Not every provider offers embeddings (Anthropic points to partner embedding models); open-source options (sentence-transformers, bge, e5) run locally.

**Similarity.** Compare vectors with **cosine similarity** = dot(a, b) / (|a| |b|), from −1 to 1; many models return **normalized** vectors, so a dot product equals cosine.

```python
import math

def cosine(a: list[float], b: list[float]) -> float:
    dot = sum(x * y for x, y in zip(a, b))
    na = math.sqrt(sum(x * x for x in a))
    nb = math.sqrt(sum(y * y for y in b))
    return dot / (na * nb)

assert abs(cosine([1, 0], [1, 0]) - 1.0) < 1e-9          # same direction
assert abs(cosine([1, 0], [0, 1])) < 1e-9                # unrelated (orthogonal)
assert abs(cosine([1, 0], [-1, 0]) + 1.0) < 1e-9         # opposite
```

**Practical rules.**

- **Use the same embedding model for documents and queries.** Vectors from different models are not comparable.
- **Batch** inputs (many texts per request, within the input limits) for throughput and lower overhead.
- **Chunk long documents** (Chapter 23); embedding models have an input token limit.
- **Store the model name and version with the vectors**; if you change models you must **re-embed everything**.
- **Cache embeddings** by content hash; the same text always gives the same vector, so never pay twice.

### In code: concurrent tool execution

```python
import asyncio

async def run_tools_concurrently(calls: list[tuple[str, str, str]]) -> list[dict]:
    """calls: (call_id, tool_name, raw_arguments). Run independent tool calls in parallel with a timeout each."""
    async def one(call_id: str, name: str, raw: str) -> dict:
        try:
            async with asyncio.timeout(20):
                output = await asyncio.to_thread(run_tool, name, raw)      # tools are plain sync functions here
        except TimeoutError:
            output = json.dumps({"error": "tool timed out"})
        return {"role": "tool", "tool_call_id": call_id, "content": output[:10_000]}   # cap the size of tool output

    return await asyncio.gather(*(one(*c) for c in calls))
```

### Mistakes and traps

- **Executing model-proposed calls without validation or authorization.**
- **No step limit** on the loop (infinite tool ping-pong, runaway cost).
- **Forgetting to append the assistant's tool-call message** before the tool result (the API rejects the sequence).
- **Huge tool outputs** that fill the context window; truncate or summarize.
- **Treating schema-valid output as correct.**
- **Mixing embedding models** between indexing and querying.
- **Re-embedding unchanged text** (no caching).
- **Letting tools reached by an LLM take irreversible actions without confirmation.**
- **Ignoring prompt injection** in tool results and retrieved documents.

### Check yourself

1. Who actually runs a tool: the model or your code? Why does that matter for safety?
2. List the steps of the tool-calling loop. What stops it?
3. Why must tool arguments be validated even though "the model wrote them"?
4. Compare prompt-only JSON, JSON mode, and schema-constrained output.
5. What is cosine similarity, and why must queries and documents use the same embedding model?
6. How do tool results come back in Chat Completions, Responses and Messages styles?

### Recap

- Tool calling = model proposes, **your code disposes**: validate, authorize, execute, return results, loop with a limit.
- Structured output turns text into validated data; Pydantic is both the schema and the validator.
- Embeddings plus similarity power semantic search; keep model identity consistent and cache aggressively.

---

## Chapter 21: Reliability: rate limits, retries, timeouts, caching, cost control

### In plain words

LLM APIs are **slow, expensive, rate-limited and occasionally down**. A prototype ignores that; a product survives it. Reliability engineering for AI APIs is the habit of asking, for every call, **"what if this is slow, fails, or costs ten times more than I expected?"**

The toolbox: **timeouts** (do not wait forever), **retries** (try again smartly), **rate limiting** (do not exceed what the provider or your budget allows), **caching** (do not pay twice for the same answer), **fallbacks** (use a backup when the primary fails), **circuit breakers** (stop calling something that is clearly broken), and **budgets** (never let cost run away).

### How it really works

#### Timeouts: layers

An LLM request has several stages, each deserving its own limit:

| Layer | Typical limit | Reason |
|---|---|---|
| Connect | 3 to 5 s | a dead host should fail fast |
| Time to first byte / first token | 10 to 30 s | the model may queue and think |
| Read between stream chunks | 30 to 60 s | detect stalled streams |
| **Total deadline** for a user request | 30 to 120 s | bound the whole operation including retries |

Pass a **deadline** down the call chain: each stage gets the *remaining* time, not a fresh full timeout.

#### Rate limits

Providers enforce limits per **organization/project/key** and per **model**:

- **RPM** (requests per minute), **TPM** (tokens per minute, input and sometimes output), **RPD** (per day), and **concurrency** caps.
- When exceeded: `429` with `Retry-After` and often headers showing the remaining quota and reset time (names vary, e.g. `x-ratelimit-remaining-requests`, `x-ratelimit-remaining-tokens`).

**Two layers of defence.**

1. **Client-side shaping:** a token bucket limiter on your side (Chapter 9) sized below the provider limit, counting estimated **tokens** as well as requests.
2. **Reactive handling:** if you still get `429`, honor `Retry-After`, back off, and shed or queue load.

For user-facing limits (protecting *your* API and wallet from abusive or buggy clients), rate-limit per API key/user/IP in your gateway.

**A shared Redis token bucket (works across workers and servers).** The Lua script runs atomically so concurrent requests cannot both take the last token.

```python
# pip install redis
import time
import redis.asyncio as redis

LUA_TOKEN_BUCKET = """
local key      = KEYS[1]
local rate     = tonumber(ARGV[1])      -- tokens added per second
local capacity = tonumber(ARGV[2])
local now      = tonumber(ARGV[3])
local cost     = tonumber(ARGV[4])

local data   = redis.call('HMGET', key, 'tokens', 'ts')
local tokens = tonumber(data[1]) or capacity
local ts     = tonumber(data[2]) or now

tokens = math.min(capacity, tokens + (now - ts) * rate)
local allowed = 0
if tokens >= cost then
    tokens = tokens - cost
    allowed = 1
end
redis.call('HMSET', key, 'tokens', tokens, 'ts', now)
redis.call('EXPIRE', key, math.ceil(capacity / rate) * 2)
local retry_after = 0
if allowed == 0 then retry_after = (cost - tokens) / rate end
return {allowed, tostring(retry_after)}
"""

class RedisRateLimiter:
    def __init__(self, client: redis.Redis, rate: float, capacity: int):
        self.client, self.rate, self.capacity = client, rate, capacity
        self._script = client.register_script(LUA_TOKEN_BUCKET)

    async def check(self, key: str, cost: int = 1) -> tuple[bool, float]:
        allowed, retry_after = await self._script(keys=[f"rl:{key}"], args=[self.rate, self.capacity, time.time(), cost])
        return bool(allowed), float(retry_after)

# in an endpoint dependency:
# ok, retry = await limiter.check(f"user:{user_id}")
# if not ok: raise HTTPException(429, "Too many requests", headers={"Retry-After": str(int(retry) + 1)})
```

#### Retries: the full policy

| Question | Policy |
|---|---|
| What to retry | connection errors, timeouts, `408`, `429` (rate limit, not quota), `500`, `502`, `503`, `504`, `529` |
| What not to retry | `400`, `401`, `403`, `404`, `422`, quota exhausted, safety refusals |
| How long to wait | `Retry-After` if present; else exponential backoff `base × 2ⁿ` with **jitter**, capped (for example at 30 s) |
| How many times | 2 to 4 for interactive requests; more for background jobs |
| Total time | bounded by the request deadline |
| Streaming | only retry **before** the first token reaches the user; mid-stream failures need a resume or a clear error |
| Non-idempotent side effects | retry only the *LLM call* (pure), never the side-effecting tool, or use idempotency keys |

**Retry amplification:** if three layers (SDK, your code, your client app) each retry 3 times, one failure becomes 27 attempts hitting an already struggling provider. Retry at **one** layer deliberately and disable the others (set `max_retries=0` in the SDK if you implement your own policy, or rely on the SDK and keep your own to zero).

**Retry budgets:** cap retries as a fraction of traffic (for example, 10 percent), so a provider outage does not multiply your load.

#### Circuit breaker

If a dependency is failing, hammering it wastes time and makes recovery harder. A **circuit breaker** has three states:

- **Closed:** normal; count failures.
- **Open:** after N failures in a window, **fail immediately** (or use a fallback) for a cool-down period, without calling the provider.
- **Half-open:** after the cool-down, allow a few trial calls; success closes the circuit, failure re-opens it.

```python
import time

class CircuitBreaker:
    def __init__(self, failure_threshold: int = 5, reset_seconds: float = 30.0):
        self.failure_threshold = failure_threshold
        self.reset_seconds = reset_seconds
        self.failures = 0
        self.opened_at: float | None = None

    def allow(self) -> bool:
        if self.opened_at is None:
            return True
        if time.monotonic() - self.opened_at >= self.reset_seconds:
            return True                                     # half-open: allow a trial call
        return False

    def record_success(self) -> None:
        self.failures = 0
        self.opened_at = None

    def record_failure(self) -> None:
        self.failures += 1
        if self.failures >= self.failure_threshold:
            self.opened_at = time.monotonic()
```

Usage: `if not breaker.allow(): use fallback or raise 503`; after the call, `record_success()` or `record_failure()`. (State is per process; for a fleet-wide view, share counts in Redis or rely on your gateway/mesh.)

#### Fallbacks

Plan for the primary failing:

1. **Another model** from the same provider (smaller or older).
2. **Another provider** (the same prompt through a different API; maintain a thin adapter layer and test the prompts on both).
3. **A cached or default answer**, or a graceful "AI features are temporarily unavailable" message.

Fallback order and conditions should be explicit configuration, and fallbacks must be **tested regularly**; an untested fallback fails exactly when you need it.

#### Caching

LLM calls are slow and costly, so avoid repeating identical work.

| Cache | Key | When it helps | Risks |
|---|---|---|---|
| **Exact response cache** | hash of (model, messages, parameters, tools) | identical repeated requests (FAQs, retries, evals, idempotent processing) | stale answers; must never mix users' private data |
| **Semantic cache** | embedding of the query, nearest match above a similarity threshold | paraphrased repeats | wrong hit on a near-miss (high-stakes errors); needs a strict threshold and per-tenant isolation |
| **Prompt (prefix) caching** at the provider | shared prompt prefix | big stable system prompts / documents | needs prompt ordering discipline |
| **Embedding cache** | hash of text and model | repeated chunks | none worth mentioning |
| **Tool/data cache** | tool inputs | slow external lookups | staleness |

```python
import hashlib
import json

def cache_key(model: str, messages: list[dict], params: dict, namespace: str) -> str:
    canonical = json.dumps({"m": model, "msgs": messages, "p": params, "ns": namespace},
                           sort_keys=True, separators=(",", ":"), ensure_ascii=False)
    return "llm:" + hashlib.sha256(canonical.encode()).hexdigest()

async def cached_completion(r: redis.Redis, call, model, messages, params, namespace, ttl=3600):
    key = cache_key(model, messages, params, namespace)
    hit = await r.get(key)
    if hit is not None:
        return json.loads(hit)
    result = await call(model, messages, params)             # the real API call
    await r.set(key, json.dumps(result), ex=ttl)
    return result
```

Only cache **deterministic-enough** requests (low temperature) where reuse is acceptable; include the user/tenant in the namespace for private data; set TTLs; make cache poisoning hard.

**Request coalescing (single flight).** If 100 identical requests arrive at once, make **one** upstream call and share its result:

```python
import asyncio

class SingleFlight:
    def __init__(self):
        self._inflight: dict[str, asyncio.Future] = {}

    async def do(self, key: str, fn):
        if key in self._inflight:
            return await self._inflight[key]                  # join the call already in progress
        fut = asyncio.get_running_loop().create_future()
        self._inflight[key] = fut
        try:
            result = await fn()
            fut.set_result(result)
            return result
        except Exception as exc:
            fut.set_exception(exc)
            raise
        finally:
            self._inflight.pop(key, None)
```

(If nobody awaits `fut` after an exception, Python logs "exception was never retrieved"; in production code, mark it retrieved or use a library.)

#### Cost control

Cost per call = `input_tokens × price_in + output_tokens × price_out` (prices per million tokens; cached input is cheaper; batch is cheaper).

```python
PRICES_PER_MTOK = {"MODEL_NAME": {"in": 1.00, "out": 4.00}}      # illustrative; load real prices from config

def estimate_cost(model: str, input_tokens: int, output_tokens: int) -> float:
    p = PRICES_PER_MTOK[model]
    return (input_tokens * p["in"] + output_tokens * p["out"]) / 1_000_000

assert round(estimate_cost("MODEL_NAME", 2000, 500), 6) == 0.004
```

Levers, roughly in order of impact:

1. **Right-size the model.** Route simple tasks (classification, extraction, rewriting) to small cheap models; reserve the large model for hard tasks. A **router** (rules or a cheap classifier) decides.
2. **Shorten the input.** Trim history, retrieve only relevant chunks, compress or summarize, remove boilerplate. Input tokens are paid on every turn.
3. **Cap and shape the output.** `max_tokens`, "answer in at most 3 sentences", structured output instead of prose.
4. **Cache** (exact, semantic, prompt prefix).
5. **Batch** non-urgent work at the batch-API discount.
6. **Budgets and alerts:** per user, per tenant, per day. Enforce in the gateway; reject or degrade when exceeded; alert at 50/80/100 percent.
7. **Detect runaway loops:** agent step limits, per-request token ceilings.

**Count tokens before sending** to avoid context errors and to estimate cost:

```python
def fits(enc, messages: list[dict], context_limit: int, reserve_output: int) -> bool:
    used = sum(len(enc.encode(m["content"])) + 4 for m in messages)      # ~4 tokens of per-message overhead (approximate)
    return used + reserve_output <= context_limit
```

(Per-message overhead differs by provider/model; treat client-side counts as estimates and reconcile with the `usage` the API returns.)

**Trim history to a budget:**

```python
def trim_history(enc, system: dict, turns: list[dict], budget: int) -> list[dict]:
    kept: list[dict] = []
    used = len(enc.encode(system["content"]))
    for msg in reversed(turns):                               # newest first
        t = len(enc.encode(msg["content"])) + 4
        if used + t > budget:
            break
        kept.append(msg)
        used += t
    return [system, *reversed(kept)]
```

#### Idempotency and duplicate protection

A user double-clicks "Generate" or a client retries a timed-out request: you do the work (and pay) twice. Accept an `Idempotency-Key`; store `key -> (status, result)` in Redis with an expiry using `SET NX`; later requests with the same key return the stored result or wait for the in-progress one.

#### Graceful degradation

Decide ahead what the product does when AI fails: show a cached answer, switch to a simpler non-AI path, queue the request for later, or tell the user clearly. A feature that **fails honestly** beats one that hangs.

### In code: a resilient call wrapper

```python
import asyncio
import random

import httpx

class LLMError(Exception):
    pass

async def resilient_call(send, *, deadline_s: float = 60.0, attempts: int = 4, breaker: CircuitBreaker | None = None):
    """`send` is an async function that performs ONE attempt and raises httpx errors or returns a dict."""
    if breaker and not breaker.allow():
        raise LLMError("circuit open")
    try:
        async with asyncio.timeout(deadline_s):                       # total deadline across attempts
            for attempt in range(1, attempts + 1):
                try:
                    result = await send()
                    if breaker:
                        breaker.record_success()
                    return result
                except httpx.HTTPStatusError as exc:
                    status = exc.response.status_code
                    if status not in {408, 429, 500, 502, 503, 504, 529} or attempt == attempts:
                        raise
                    ra = exc.response.headers.get("retry-after")
                    delay = float(ra) if ra and ra.replace(".", "", 1).isdigit() else min(20.0, 0.5 * 2 ** (attempt - 1))
                except (httpx.ConnectError, httpx.ReadTimeout, httpx.ConnectTimeout):
                    if attempt == attempts:
                        raise
                    delay = min(20.0, 0.5 * 2 ** (attempt - 1))
                await asyncio.sleep(delay * random.uniform(0.5, 1.5))
    except Exception:
        if breaker:
            breaker.record_failure()
        raise
```

### Mistakes and traps

- **Retrying at several layers** (SDK, wrapper, client), multiplying load.
- **Retrying quota errors or `400`s**, or ignoring `Retry-After`.
- **No total deadline**, so retries multiply latency.
- **Semantic cache threshold too loose**, returning wrong answers; **caching private answers across users**.
- **Untested fallbacks.**
- **No per-user budgets**, so one bug or abuser burns the month's budget.
- **Counting only requests, not tokens**, against provider limits.
- **Treating client-side token counts as exact.**
- **Unbounded agent loops.**

### Check yourself

1. Which statuses do you retry, and which not? What is retry amplification?
2. Explain closed, open and half-open states in a circuit breaker.
3. Name four cost levers and rank them by typical impact.
4. When is a semantic cache dangerous? How do you isolate tenants?
5. Why use a Lua script for a shared token bucket?
6. What does "fail honestly" mean for an AI feature?

### Recap

- Layered timeouts and one deliberate retry policy with backoff, jitter, deadlines and budgets.
- Token-aware rate limiting, circuit breakers, tested fallbacks.
- Cache carefully, route to right-sized models, shorten inputs, cap outputs, enforce budgets, and design graceful degradation.

---
